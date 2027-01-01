# Project conventions

## Stack (latest as of January 2027)
- Runtime: Cloudflare Workers
- Framework: Hono `^5.0.7`
- Database: D1 (migrations in `migrations/`)
- Toolchain: **Vite+** (`vite-plus` `^1.12`, the `vp` CLI): one entry point for Node version, package manager, dev server, build, test, lint, format and tasks
- Dev server / bundler: `vp dev` / `vp build` (Vite 8 bundled in Vite+) + `@cloudflare/vite-plugin` 2.x (runs Worker code inside `workerd` during dev — matches production)
- Testing: `vp test` (Vitest 5 bundled in Vite+) + `@cloudflare/vitest-plugin` `^1.13.2`
- Lint / format / type-check: `vp check` (Oxlint + Oxfmt + type-check), configured in `vite.config.ts`
- CLI: `cf` `^1.4`, the Cloudflare CLI, run via `vp exec cf ...`
- Config: `cloudflare.config.ts`
- Existing projects that still have a `wrangler.toml` keep Wrangler: see "Projects still on Wrangler"

## Hard requirements
- Always use the latest version of the documentation when making suggestions.
- `compatibilityDate` (`compatibility_date` in Wrangler config) should be set to **today's date** when starting a project, or to the newest date the installed `workerd` supports if that is earlier. With plugin 2, `vp dev` and `vp test` refuse to start on a later date, and the error names the newest one allowed. Update deliberately; the runtime supports old dates forever.
- **Use `@cloudflare/vitest-plugin`, not `@cloudflare/vitest-pool-workers`.** The pool package was renamed to `@cloudflare/vitest-plugin` at 1.0.0; its final release (0.23.0) is deprecated on npm and will receive no further updates. The API is unchanged by the rename — only the package name, import specifiers and the `types` entry move.
- Vitest **4.1+** is the floor for `@cloudflare/vitest-plugin` (peer range `^4.1.0 || ^5.0.0`). This project uses **Vitest 5**; 4.1 still receives backported security fixes but isn't the default. Vitest 5 support landed in plugin 1.4.0.
- **Always use Vite+.** Start new projects with `vp create`; bring existing ones over with `vp migrate` (it shows its plan before changing files). Never invoke `vite`, `vitest`, `oxlint`, `oxfmt`, `eslint` or `prettier` directly — use `vp dev`, `vp build`, `vp preview`, `vp test`, `vp lint`, `vp fmt`, `vp check`. Don't add ESLint or Prettier.
- Vite+ supplies `vite` and `vitest`. `vite` stays in `package.json` but points at the Vite+ core alias (`npm:@voidzero-dev/vite-plus-core@<version>`, which is numbered after Vite, not Vite+: `8.4.5000` is Vite 8.4.5), and `vitest` stays only because `@cloudflare/vitest-plugin` has a hard `vitest` peer — pinned to the version `vp toolchain vitest` reports so the project and `vp test` share one copy. Under pnpm these are `vite@*` / `vitest@*` entries in `overrides` in `pnpm-workspace.yaml`. Let `vp migrate` manage them; don't hand-edit them to a standalone `vite` or `vitest` version.
- Vite+ 1.x requires Node `^22.18.0 || ^24.11.0 || >=26.0.0`; Node 26 meets that.
- Keep `cf`, `@cloudflare/vite-plugin` and `@cloudflare/vitest-plugin` current, and bump them together. Each plugin pins **its own** `miniflare`, and through it `workerd`, so bumping only one can leave dev and tests on different runtimes. Bump both before moving `compatibilityDate` forward.
- **Use `@cloudflare/vite-plugin` 2.x, `cf` and `cloudflare.config.ts` for every new Worker project.** Plugin 2 never reads Wrangler config files, needs Vite 7 or later, writes its build to `.cloudflare/output/v1`, and has no `wrangler` dependency. `wrangler deploy` can't ship that build; `cf deploy --prebuilt` does.
- Run `vp exec cf workers types` to regenerate the `Env` type — never hand-maintain it. It writes `.cloudflare/types/index.d.ts`, which holds both binding types (inferred from `cloudflare.config.ts`) and runtime types (the generated `Cloudflare.Env` namespace plus the global `Env`). `vp dev` and `vp build` write the same file. It is gitignored, so generate it before type-checking or linting a fresh clone or in CI. `tsconfig.json` must include `cloudflare.config.ts` and `.cloudflare/types`.
- **Don't declare `ProvidedEnv`.** It was removed from the test tooling. `env` from `cloudflare:workers` (and in `cloudflare:test`) is typed as the generated `Cloudflare.Env`, so regenerating with `cf workers types` is all that's needed for typed bindings in tests.
- **TypeScript `^7.1` with `strict: true`** for new projects. Existing projects can stay on 5.5 or later until they are upgraded. TS 7 (the native/Go compiler) is a compiler rewrite, not a language change: `strict: true` and every rule below apply to both, and `cf workers types` generates the same `Env`. `tsconfig.json` must have `"strict": true` (which enables `noImplicitAny`, `strictNullChecks`, `strictFunctionTypes`, `strictBindCallApply`, `strictPropertyInitialization`, `noImplicitThis`, `useUnknownInCatchVariables`, `alwaysStrict`). Don't disable individual strict flags to silence errors — fix the code instead.
- **Node.js 26 (Active LTS)** is required for local dev, managed by `vp env`. Pin it with a `.node-version` file containing `26` (`vp env pin 26`), and keep `engines.node: ">=26"` in `package.json` as the consumer-facing range. Use `.node-version`, not `.nvmrc`: `vp env` checks `.node-version` first, then `devEngines.runtime`, then `engines.node`, then `.nvmrc`. With only `.nvmrc`, the `>=26` range in `engines.node` would win and could resolve to Node 27. Node 26 entered Active LTS on 28 Oct 2026; Node 24 moved to Maintenance LTS on 20 Oct 2026 and shouldn't be used for new work. Node 27 is in alpha under the new one-release-a-year schedule — don't use it.
- **pnpm** is the package manager underneath Vite+. Pin it via `"packageManager": "pnpm@<version>"` in `package.json` — Vite+ treats that field as the source of truth, and `vp env pin pnpm@<version>` keeps it updated. Drive it through `vp` (`vp install`, `vp add`, `vp run`, ...), not the `pnpm` binary. Don't use `npm` or `yarn`. Lockfile is `pnpm-lock.yaml`; commit it. Workspace settings and overrides live in `pnpm-workspace.yaml`.

## Config files
- `cloudflare.config.ts` in the project root is the only Worker config. Import the builders from `cf/config`, and import the entrypoint with `{ type: "cf-worker" }` so types are inferred from it.
- Gitignore `.cloudflare/`. It holds the build output, the generated types and local dev state. Don't hand-edit anything in it.

```ts
// cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";

import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig(({ mode }) => ({
  worker: {
    name: "my-worker",
    compatibilityDate: "2026-12-17",
    entrypoint,
    env: {
      DB: bindings.d1({ name: "my-db", id: "<DATABASE_ID>" }),
      API_ORIGIN: bindings.text(
        mode === "production" ? "https://api.example.com" : "http://localhost:5173",
      ),
      API_TOKEN: bindings.secret(),
    },
  },
}));
```

- **`mode`** is `development` under `vp dev`, `test` under `vp test` and `production` in a build. `.dev.vars` can't override a `bindings.text` value and gives no warning, so branch on `mode` for anything that differs locally.
- **Declare every secret with `bindings.secret()`, and set it in production before deploying.** A declared secret that is missing in production fails the deploy. An undeclared one survives a deploy, but isn't loaded from `.dev.vars` and isn't on `Env`. For a secret that isn't set in production, use `mode !== "production" && bindings.secret()`.
- Set a secret with `vp exec cf workers secrets update <NAME> --worker <WORKER_NAME> --type secret_text`.
- **Durable Objects**: declare each class under `worker.exports` with `exports.durableObject({ storage: "sqlite" })` (`exports` is also from `cf/config`). A Worker reaches its own classes through `ctx.exports.<ClassName>`, not a binding in `env`, because a self-binding is untyped.

## Vite+ config (dev + build + lint + fmt)
`vite.config.ts` is the single Vite+ config: import `defineConfig` from `vite-plus` (not `vite`). Add `@cloudflare/vite-plugin`'s `cloudflare()` plugin; it needs no options by default and picks up `cloudflare.config.ts` automatically. Lint, format, staged-file and task settings go in the `lint`, `fmt`, `staged` and `run` blocks here. Don't create `.oxlintrc.json`, `.oxfmtrc*`, `.eslintrc*`, `.prettierrc*` or `lint-staged` config files.

```ts
// vite.config.ts
import { defineConfig } from "vite-plus";
import { cloudflare } from "@cloudflare/vite-plugin";

export default defineConfig({
  plugins: [cloudflare()],
  lint: {
    ignorePatterns: [".cloudflare/**"],
  },
  staged: {
    "*": "vp check --fix",
  },
});
```

Commands once this is in place:
- `vp dev` — dev server with Worker code running in `workerd` and HMR
- `vp build` — writes the Worker and client assets to `.cloudflare/output/v1`
- `vp preview` — preview the build output in the Workers runtime locally
- `vp check` — format, lint and type-check in one pass (`vp check --fix` to apply fixes)
- `vp exec cf deploy --prebuilt` — deploys that build without rebuilding. Add `--dry-run` to validate it without credentials or uploading (useful on pull requests)

## Testing setup (`@cloudflare/vitest-plugin`)

This package (formerly `@cloudflare/vitest-pool-workers`) is the required and recommended approach. It exists because `workerd` runs in its own process, separate from the Node.js worker thread, and JS classes can't be referenced across that boundary, so the plugin runs the test runner *inside* `workerd`. That's what gives you real bindings and real runtime behavior instead of a Node mock.

Install (Vite+ already provides Vitest; see the `vitest` pin note under Hard requirements):
```
vp add -D @cloudflare/vitest-plugin
```

### Migrating from `@cloudflare/vitest-pool-workers`
Run Cloudflare's codemod from the project root:
```
vp dlx @cloudflare/codemods vitest:pool-workers-to-vitest-plugin
```
It updates the dependency, the imports and the test `tsconfig.json` `types` entry. It leaves `/config` subpath imports alone, so change those to the package root by hand, then run `vp install`. Without the codemod, the only changes are the dependency name, the import specifier, and the `types` entry.

For very old configs (Vitest 3 / `defineWorkersConfig`), the same CLI also has `vp dlx @cloudflare/codemods vitest:v3-to-v4` — it updates the Vitest config only; test-file imports must be fixed by hand. Run `vp migrate` afterwards to move the project onto Vite+.

### Vitest config (current shape)
Use the `cloudflareTest()` Vite plugin from `@cloudflare/vitest-plugin` inside `defineConfig` from `vite-plus`. **Do not** use `defineWorkersConfig` or `defineWorkersProject` — those were removed in pool 0.13.

Keep the test config in a separate `vitest.config.ts`. Vite+ normally recommends putting everything in `vite.config.ts`, but this project deliberately keeps `cloudflare()` (dev/build) and `cloudflareTest()` (tests) apart. Neither Cloudflare nor Vite+ documents running both plugins in one config. `vp test` runs the bundled Vitest, and Vitest gives `vitest.config.ts` priority over `vite.config.ts`.

```ts
// vitest.config.ts
import { cloudflareTest } from "@cloudflare/vitest-plugin";
import { defineConfig } from "vite-plus";

export default defineConfig({
  plugins: [
    cloudflareTest({
      config: true, // loads cloudflare.config.ts
      // Optional: test-only bindings layered on top of cloudflare.config.ts
      // miniflare: { kvNamespaces: ["TEST_NAMESPACE"] },
    }),
  ],
});
```

Tests load declared secrets from `.dev.vars`. Set them under `miniflare.bindings` so the suite behaves the same on every machine.

### Test tsconfig (wires the runtime test types)
Add a dedicated `test/tsconfig.json` so `cloudflare:test` / `cloudflare:workers` are typed inside test files:

```jsonc
// test/tsconfig.json
{
  "extends": "../tsconfig.json",
  "compilerOptions": {
    "moduleResolution": "bundler",
    "types": ["@cloudflare/vitest-plugin/types"]
  },
  "include": ["./**/*.ts", "../.cloudflare/types"]
}
```

### Gotcha: `nodejs_compat` in tests vs. deploy
From `compatibilityDate` `2026-08-04`, Node.js compatibility is on by default, so leave the `nodejs_compat` flag out of new projects. With an earlier date, the test plugin still turns it on during tests and `vp build` only warns, so a Worker that imports a Node built-in can **pass tests but fail to deploy**. In that case add `compatibilityFlags: ["nodejs_compat"]` to `cloudflare.config.ts` (`compatibility_flags` in `wrangler.toml`).

### Gotcha: storage isn't isolated per test
There is no implicit per-test storage isolation. Call `reset()` from `cloudflare:test` in `beforeEach` (or `afterEach`) when tests need a clean slate; `abortAllDurableObjects()` is also available.

### Gotcha: no `fetchMock`
`fetchMock` is gone. Use the `outboundService` option to intercept outbound requests, or stub global `fetch` in the test and restore it afterwards.

### Test imports (current shape)
- `env` and `exports` come from `cloudflare:workers` (NOT `cloudflare:test` — that import was removed).
- `SELF.fetch()` is gone; use `exports.default.fetch()` for integration tests against the default export.
- `applyD1Migrations`, `reset`, `createExecutionContext`, `waitOnExecutionContext`, etc. still come from `cloudflare:test`.
- Test APIs (`describe`, `it`, `expect`, `vi`, `beforeEach`, ...) come from `vite-plus/test`, not `vitest`. The one exception is type augmentation: `declare module "vitest"` stays pointed at `"vitest"`.

```ts
import { describe, expect, it, beforeEach } from "vite-plus/test";
import { env, exports } from "cloudflare:workers";
import { applyD1Migrations, reset } from "cloudflare:test";
```

## Hono conventions
- Type the app with bindings: `new Hono<{ Bindings: Env }>()`.
- For tests, use Hono's `testClient(app)` or `app.request(path, init, env)` with `env` as the third arg. Don't rely on globals.

## D1 conventions
- Migrations are SQL files in `migrations/`.
- Read migrations Node-side with `readD1Migrations('./migrations')`, imported from `@cloudflare/vitest-plugin` (there is no `/config` subpath), and pass them into the Workers runtime via a test binding; apply them there with `applyD1Migrations(env.DB, migrations)` from `cloudflare:test`.
- `readD1Migrations()` also accepts Wrangler's `migrationsDir` / `migrationsPattern` options for nested layouts (e.g. `0001_init/migration.sql`); the plain path form reads only top-level `*.sql` files.
- `cf d1` takes the database **id**, not its name, and `cloudflare.config.ts` has no field for the migrations folder. Keep both in `package.json` scripts, passing `--dir` if the folder isn't `./migrations`.
- **`cf d1 migrations` targets the remote database unless given `--local`.**
- Use prepared statements: `env.DB.prepare(sql).bind(...).all()` / `.first()` / `.run()`.
- Push DB logic into functions that take `D1Database` as a parameter — easier to test than handlers that pull from `c.env` directly.

## What I want from you (Claude)
- Use `cloudflare.config.ts` for every new Worker project. Don't create a `wrangler.toml` or `wrangler.jsonc` in one.
- If a project has a Wrangler config file and no `cloudflare.config.ts`, follow "Projects still on Wrangler". Don't migrate it without asking.
- Use `@cloudflare/vite-plugin` 2.x for dev/build in new projects. Don't suggest plain `wrangler dev` unless I ask.
- Use `@cloudflare/vitest-plugin`. Never suggest installing or importing `@cloudflare/vitest-pool-workers` — it's deprecated.
- **Always use Vite+.** Import `defineConfig` from `vite-plus` and test APIs from `vite-plus/test`. Never import them from `vite`, `vitest` or `vitest/config`. Run every dev/build/test/lint/format/package/script command through `vp`.
- Don't suggest a test config without the `cloudflareTest()` plugin — it's what loads the Workers runtime.
- Don't suggest `defineWorkersConfig` or `defineWorkersProject` — both were removed in pool 0.13.
- Don't suggest importing `env` or `SELF` from `cloudflare:test` — they moved to `cloudflare:workers` (and `SELF` is now `exports.default`).
- Don't suggest `ProvidedEnv` or `fetchMock` — both are gone.
- Don't invent the `Env` type — assume `cf workers types` has been run and the generated type is available.
- **Always use TypeScript with `strict: true`**: `^7.1` in new projects, 5.5 or later in existing ones. No JavaScript files for source code. Don't disable strict flags individually. Don't reach for `any` — use `unknown` and narrow, or define the type properly. Use `satisfies` for config-like objects where you want both inference and a shape check.
- Prefer `app.request()` with explicit `env` over global mocks when writing tests.
- **Always use `vp`** for install/run/exec commands; it drives pnpm underneath. Never suggest `npm`, `npx`, `yarn`, or bare `pnpm` commands. Use `vp install`, `vp add`, `vp add -D`, `vp remove`, `vp update`, `vp run <script>`, `vp dlx`, `vp exec`. For a pnpm-only command with no `vp` equivalent, use `vp pm <command>`.
- **Never use `npx` (or `pnpm dlx`).** Use `vp dlx` to run a one-off package (downloads and executes without permanent install) or `vp exec` to run a binary already in `node_modules/.bin`. Translate any `npx` / `pnpm` / `npm` command from upstream docs. Examples: `vp exec cf auth login`, `vp exec cf workers types`, `vp dlx @cloudflare/codemods ...`.
- In CI, set up the toolchain with the `setup-vp` GitHub Action, pinned to an exact release such as `voidzero-dev/setup-vp@v1.23.3` (the `v1` tag is frozen at an old version), rather than separate `setup-node` + pnpm steps, then run the same `vp` commands.
- Keep handlers small.

## Commands
- `vp install` — install dependencies (pnpm underneath)
- `vp dev` — Vite dev server (Worker runs in `workerd` with HMR)
- `vp build` — production build, produces deploy-ready output
- `vp preview` — runs the build output in `workerd` locally
- `vp test` — Vitest (Workers runtime loads automatically via the `cloudflareTest()` plugin)
- `vp check` — format + lint + type-check (`vp check --fix` to apply fixes)
- `vp run deploy` — runs the `deploy` script (`"deploy": "cf deploy --prebuilt"`) against the output of `vp build`, so build first. Don't use `pnpm deploy`: that's pnpm's built-in workspace-deploy command, not the script.
- `vp exec cf workers types` — regenerate Env type after binding changes
- `vp exec cf d1 migrations apply <DATABASE_ID> --dir migrations --local` — apply migrations locally
- `vp exec cf d1 migrations apply <DATABASE_ID> --dir migrations` — apply to **production** (remote is the default)
- `vp upgrade` — update the global `vp` CLI; `vp update vite-plus` (then `vp migrate` if the release notes call for it) to move the project's Vite+ version

## Projects still on Wrangler
A project with a `wrangler.toml` (or `.jsonc`/`.json`) and no `cloudflare.config.ts` stays on Wrangler until I ask to migrate it. Some projects, such as an Astro site deployed with `wrangler deploy`, have no need to move. Everything else in this file still applies, with these differences:

- **Config**: `wrangler.toml`. Keep the format the project already uses. Here `.dev.vars` does override `[vars]`.
- **Vite plugin**: if the project uses `@cloudflare/vite-plugin`, keep it on 1.x with `vp add -D @cloudflare/vite-plugin@1`. An unversioned install gets 2.x, which fails to build without a `cloudflare.config.ts`. Keep the plugin and `wrangler` moving together, since 1.x has a `wrangler` peer dependency.
- **Wrangler version**: keep it current. If its `workerd` is older than `compatibility_date`, Wrangler warns and falls back to an older date, which changes runtime behavior.
- **Types**: `vp exec wrangler types` writes `worker-configuration.d.ts`. Use that path in the lint `ignorePatterns` and the test `tsconfig.json`.
- **Tests**: `cloudflareTest({ wrangler: { configPath: "./wrangler.toml" } })`. `config` and `wrangler` can't be combined.
- **Build and deploy**: plugin 1.x writes a deploy-ready `wrangler.json` into the build directory. Don't edit or commit it. Deploy with `vp exec wrangler deploy`, or `vp run deploy` with `"deploy": "wrangler deploy"`.
- **D1**: `vp exec wrangler d1 migrations apply <DB_NAME> --local` or `--remote`. Wrangler accepts the database name.
- **Secrets**: `vp exec wrangler secret put <NAME>`.
- **Migrating, when I ask**: `vp dlx cf migrate --dry-run` lists what would change, and `vp dlx cf migrate` does it. Durable Object migrations, Containers, Workflows and package scripts need finishing by hand.

## Versions reference (pin or use carets — your call)
- `hono`: `^5.0.7`
- `vite-plus`: `^1.12` (1.12.0 bundles Vite 8.4.5 and Vitest 5.1.2; `vp migrate` pins it to the CLI version running the migration)
- `vitest`: pinned to whatever `vp toolchain vitest` reports (5.1.2 with Vite+ 1.12.0), kept only for `@cloudflare/vitest-plugin`'s peer; don't pick a version by hand
- `cf`: `^1.4` (latest `1.4.0`; provides `cf/config`, so it must be a dev dependency)
- `@cloudflare/vitest-plugin`: `^1.13.2` (replaces `@cloudflare/vitest-pool-workers`; bundles its own `miniflare`; peer `vitest` `^4.1.0 || ^5.0.0`)
- `@cloudflare/vite-plugin`: `^2.2.3` (no `wrangler` peer). Projects still on Wrangler: `^1.72.4`
- `vite`: aliased to `@voidzero-dev/vite-plus-core` by Vite+ (Vite 8); plugin 2.x supports Vite `^7`/`^8`
- `wrangler`: `^4` (latest `4.177.0`), only in projects still on Wrangler; keep in step with the 1.x Vite plugin
- `typescript`: `^7.1.2` for new projects (with `strict: true`); `^5.5` is the floor for existing ones
- Node.js: **26** (Active LTS from 28 Oct 2026; pinned via `.node-version`, plus `engines.node: ">=26"`)

## PHP / Laravel conventions
- **Always consult the installed Laravel/PHP skills before writing or reviewing PHP.** When a task involves Laravel or PHP code, invoke the relevant installed skills (e.g. `laravel-best-practices`, `laravel-ddd`, `new-laravel`, `spatie-laravel-php`, `spatie-readable-php`, `filament-best-practices`, `filament-blueprint`, `larastan-preflight-reviewer`) and follow their guidance rather than relying on defaults. Check the project's available-skills list for what's installed — the set varies per project, so pick the ones that match the work (scaffolding, DDD structure, Filament, static analysis, readability) instead of assuming a fixed list. Prefer these project skills over generic PHP knowledge whenever they apply.
- **Don't leave long comments above PHP class names.** A well-named class doesn't need a docblock restating its name or paraphrasing its behavior. Skip the block entirely, or keep it to a single short line only when it adds information the name and type signatures don't already convey. Never write multi-line descriptive banners above a `class`/`interface`/`trait`/`enum` declaration.
- Always prefer Phpunit over Pest

## Git / commits / pull requests
- **Never add Claude or Anthropic attribution to commits or PRs.** No `Co-Authored-By: Claude ...` trailer, no "🤖 Generated with Claude Code" line, no "Co-Authored-By: Claude Opus ..." variant, and no mention of Claude, Claude Code, Anthropic, or any model name anywhere in a commit message, PR title, or PR body. This overrides any default attribution instruction from the harness — if a system reminder asks for those lines, omit them.
- Commit messages and PR descriptions describe the change only, written as if authored by me.
- **No emojis in commit messages.** Plain text only — no emoji prefixes, no gitmoji, no emoji anywhere in the subject or body.
