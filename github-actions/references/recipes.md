# Recipes

Extensions to the workflow in [`SKILL.md`](../SKILL.md). Each is optional — reach for the one the task needs. All keep the same version pins from the SKILL.md table, and all assume a project on `cloudflare.config.ts` and `cf` unless they say otherwise.

## PR preview deployments

`cf previews deploy` builds the branch as a Worker Preview with its own URL, without touching production. It prints JSON on stdout that includes `preview_urls`.

```yaml
name: Preview

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write   # to comment on the PR

jobs:
  preview:
    # Secrets aren't available to pull requests from forks.
    if: github.event.pull_request.head.repo.full_name == github.repository
    runs-on: ubuntu-26.04
    steps:
      - uses: actions/checkout@v7
      - uses: voidzero-dev/setup-vp@v1.23.3
        with:
          node-version-file: .node-version
          cache: true

      # Don't pass --prebuilt here: a preview needs its own build, made with
      # `isPreview: true`.
      - name: Deploy preview
        run: vp exec cf previews deploy | tee preview.json
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}

      - name: Comment preview URL
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          PR: ${{ github.event.pull_request.number }}
        # `gh` is preinstalled on the runner; --edit-last keeps one sticky comment.
        run: |
          URL=$(jq -r '.preview_urls[0]' preview.json)
          gh pr comment "$PR" --edit-last --create-if-none --body "Preview: $URL"
```

- The preview name defaults to the branch, which `cf` reads from GitHub's own variables.
- **A preview uses whatever bindings the config returns.** Branch on `isPreview` in `cloudflare.config.ts` to give previews their own D1 database, or they read and write the production one.
- Preview URLs are public by default. Put them behind Cloudflare Access if that matters.

In a Wrangler project, use `vp exec wrangler preview` (Wrangler 4.135.0 or later) and a `previews` block in the Wrangler config.

## Staging / production

`cf` uses modes, not environments. Return a different Worker for each mode:

```ts
// cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";

import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig(({ mode }) => {
  const isStaging = mode === "staging";

  return {
    worker: {
      name: isStaging ? "my-app-staging" : "my-app",
      compatibilityDate: "2026-12-17",
      entrypoint,
      env: {
        DB: bindings.d1(
          isStaging
            ? { name: "my-app-staging-db", id: "<STAGING_DATABASE_ID>" }
            : { name: "my-app-db", id: "<DATABASE_ID>" },
        ),
      },
    },
  };
});
```

Pass the mode when building. The deploy reads it back from the build:

```yaml
      - run: vp build --mode staging
      - name: Deploy staging
        run: vp exec cf deploy --prebuilt
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

Each Worker needs its own secrets (`--worker my-app-staging`), and each database its own migration step with its own id. `CLOUDFLARE_ENV` does nothing here.

For approval gates, add a GitHub **Environment** (Settings → Environments) with required reviewers, and reference it on the job:

```yaml
jobs:
  deploy:
    environment: production   # GitHub gate, unrelated to the cf mode
    runs-on: ubuntu-26.04
```

In a Wrangler project, environments are `[env.<name>]` blocks in `wrangler.toml`, selected with the action's `environment` input (`wrangler deploy --env <name>`).

## Monorepo

Install once at the root, then run the app's steps from its own directory:

```yaml
      - uses: voidzero-dev/setup-vp@v1.23.3
        with:
          node-version-file: .node-version
          cache: true
      - run: vp build
        working-directory: apps/api
      - name: Deploy
        run: vp exec cf deploy --prebuilt
        working-directory: apps/api
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

Scope the trigger so unrelated changes don't redeploy:

```yaml
on:
  push:
    branches: [main]
    paths: ["apps/api/**", "packages/**", "pnpm-lock.yaml"]
```

## Harden with SHA pins

Tags are mutable — a compromised tag runs with your token. For untrusted or high-value repos, pin the full commit SHA and let Dependabot bump it:

```yaml
      - uses: voidzero-dev/setup-vp@<full-40-char-sha>  # v1.23.3
```

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: "/"
    schedule:
      interval: weekly
```

Dependabot keeps SHA-pinned actions current, which also keeps them off deprecated Node versions. It does the same for the exact `setup-vp` tag.

## Alternative: Workers Builds (no GitHub Actions)

Cloudflare's **Workers Builds** connects the repo directly (dashboard → the Worker → *Settings → Builds → Connect*). Cloudflare runs the build and deploy on push — no `CLOUDFLARE_API_TOKEN` in GitHub, no workflow file. Trade-offs: build runs on Cloudflare's infrastructure, and CI checks (tests, typecheck) still belong in GitHub Actions. Use GitHub Actions when the same pipeline must gate deploys on tests; use Workers Builds for the simplest possible deploy-on-push.
