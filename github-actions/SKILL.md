---
name: github-actions
description: >
  Set up or fix GitHub Actions that deploy Cloudflare Workers / Hono projects
  with the cf CLI, or with Wrangler in projects that still use it. Use when
  creating a deploy/CI workflow under `.github/workflows`, running D1 migrations
  in CI, deploying PR previews, wiring `cloudflare/wrangler-action`, or fixing
  the "Node.js 20 actions are deprecated" (Node 20 → Node 24) warning. Triggers
  on github actions, setup-vp, cf deploy, wrangler-action, wrangler deploy on
  push, node 20 deprecated.
---

# GitHub Actions — deploy Cloudflare Workers

Ship a Workers/Hono project to Cloudflare on push, on the project stack: Vite+ (`vp`) over pnpm, Node 26, `@cloudflare/vite-plugin` 2, D1 and the `cf` CLI.

**Check the config file first.** A project with `cloudflare.config.ts` uses the workflow below. A project with a `wrangler.toml` or `wrangler.jsonc` and no `cloudflare.config.ts` uses [Projects still on Wrangler](#projects-still-on-wrangler). `wrangler deploy` and `wrangler-action` can't ship a plugin 2 build.

## Current action versions

| Action | Pin | Runtime |
| --- | --- | --- |
| `actions/checkout` | `@v7` | node24 |
| `voidzero-dev/setup-vp` | `@v1.23.3` | node24 |
| `cloudflare/wrangler-action` (Wrangler projects only) | `@v4` | node24 |

_(Current as of January 2027.)_

- Pin the GitHub and Cloudflare actions to the **major tag**, so security and patch releases flow in automatically.
- Pin `setup-vp` to an **exact release**. Its `v1` tag is frozen at v1.15.0 and gets no updates.
- Check a version is still current with `gh api repos/<owner>/<repo>/releases/latest --jq .tag_name` before you write it.

`setup-vp` installs Vite+, Node and pnpm, so there is no `setup-node` or `pnpm/action-setup` step. The **Runtime** column is the Node each action runs *itself* on, set by GitHub. It is unrelated to the Node your project builds with, which comes from `.node-version` (Node 26).

## The workflow

`.github/workflows/deploy.yml` checks every pull request, and deploys on push to `main`:

```yaml
name: Deploy

on:
  pull_request:
  push:
    branches: [main]

# Cancel superseded pull request runs, but never a deploy in progress.
concurrency:
  group: deploy-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

permissions:
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-26.04
    timeout-minutes: 15
    env:
      CF_SEND_TELEMETRY: "false"
    steps:
      - uses: actions/checkout@v7

      # Installs Vite+, Node and pnpm, then runs `vp install`.
      - uses: voidzero-dev/setup-vp@v1.23.3
        with:
          node-version-file: .node-version
          cache: true

      # Env types are gitignored, so generate them before the type check.
      - run: vp exec cf workers types
      - run: vp check
      - run: vp run test
      - run: vp build

      # Validates the build. Needs no credentials and uploads nothing.
      - run: vp exec cf deploy --prebuilt --dry-run

      # Remove this step if the project has no D1 database.
      - name: Apply D1 migrations
        if: github.event_name == 'push'
        run: vp run db:migrate:remote
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}

      - name: Deploy
        if: github.event_name == 'push'
        run: vp exec cf deploy --prebuilt
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

`db:migrate:remote` is `cf d1 migrations apply <DATABASE_ID> --dir migrations` in `package.json`.

## Why the workflow is shaped this way

- **`cf` is a dev dependency, not an action.** `vp exec cf` runs the version in the lockfile, so CI and local deploys match.
- **Build once, deploy that build.** `vp build` writes `.cloudflare/output/v1`; `cf deploy --prebuilt` ships exactly that. Plain `cf deploy` would build again.
- **`vp run test`, not `vp test`.** It always uses the project's own Vite+ and its one copy of Vitest.
- **Only the last two steps get the secrets.** Pull requests from forks have no access to them, and everything before those steps works without.
- **Migrate before deploy.** Apply additive D1 migrations while the old code still runs, so the schema is ready when the new code goes live. `cf d1 migrations` targets the remote database by default; `--local` is the opt-out.
- **Every `bindings.secret()` must already be set in production**, or the deploy fails. Set it once with `vp exec cf workers secrets update <NAME> --worker <WORKER_NAME> --type secret_text`.
- **A pinned runner image.** `ubuntu-latest` changes between Ubuntu releases over several weeks, which makes a break look like flakiness.
- **Commit `cloudflare.config.ts`.** Without it, `cf` tries to configure the project by itself in CI, and stops if it finds a Wrangler config.

## Credentials

Two repo secrets under **Settings → Secrets and variables → Actions**:

- **`CLOUDFLARE_API_TOKEN`** — create at *My Profile → API Tokens*. Start from the **Edit Cloudflare Workers** template. That template does **not** include D1, so if you run migrations, add **Account → D1 → Edit** to the token. Effective scopes: `Workers Scripts:Edit`, `D1:Edit`, `Account Settings:Read`. Scope it to the one account.
- **`CLOUDFLARE_ACCOUNT_ID`** — from any Workers dashboard page. Not secret, but a repo secret keeps it out of the YAML. If `cloudflare.config.ts` sets `accountId`, the two must match or the deploy fails.

Never commit the token. `cf` and Wrangler both read these two names from the environment.

## Projects still on Wrangler

Keep `setup-vp` and the check, test and build steps. Generate types with `vp exec wrangler types`, then replace everything after the build with:

```yaml
      - name: Apply D1 migrations
        if: github.event_name == 'push'
        uses: cloudflare/wrangler-action@v4
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          command: d1 migrations apply <DB_NAME> --remote

      - name: Deploy
        if: github.event_name == 'push'
        uses: cloudflare/wrangler-action@v4
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          # command defaults to `deploy`
```

- `<DB_NAME>` is the `database_name` from `wrangler.toml`. Wrangler takes the name, where `cf` takes the id.
- `wrangler-action` only runs `wrangler <command>`. It doesn't install your dependencies or build. With `node_modules` populated, it reuses the Wrangler version in your lockfile.
- Don't migrate a project to `cf` as part of fixing its workflow. Ask first.

## Fix: "Node.js 20 actions are deprecated"

The warning means a workflow pins an action to an old major that still runs on Node 20, such as `cloudflare/wrangler-action@v3`, `actions/checkout@v3` or `actions/setup-node@v3`. GitHub [deprecated Node 20 on runners](https://github.blog/changelog/2025-09-19-deprecation-of-node-20-on-github-actions-runners/). The fix is to move each one to a version in the table above:

```diff
-      - uses: cloudflare/wrangler-action@v3
+      - uses: cloudflare/wrangler-action@v4
```

## More recipes

For anything past a single push-to-deploy, see [`references/recipes.md`](references/recipes.md): PR previews with a comment on the PR, staging/production, monorepos, SHA-pinning actions for hardening, and Cloudflare's native **Workers Builds** as an alternative to GitHub Actions.
