# Sentry — Hono and Cloudflare Workers

`@sentry/cloudflare` (latest `11.x`) covers both a Hono app and a plain Worker. Since 11.2 it instruments Hono by itself, so **don't install `@sentry/hono`**; see [Moving off `@sentry/hono`](#moving-off-sentryhono).

This guide is for projects on `cloudflare.config.ts` and `@cloudflare/vite-plugin` 2. For a `wrangler.toml` project, see [Projects still on Wrangler](#projects-still-on-wrangler).

## 1. Install

```bash
vp add @sentry/cloudflare
vp add -D @sentry/bundler-plugins
```

## 2. Vite plugins

```ts
// vite.config.ts
import { cloudflare } from "@cloudflare/vite-plugin";
import { sentryVitePlugin } from "@sentry/bundler-plugins/vite";
import { sentryCloudflareVitePlugin } from "@sentry/cloudflare/vite";
import { defineConfig, lazyPlugins } from "vite-plus";

export default defineConfig({
  plugins: lazyPlugins(() => [
    cloudflare(),
    sentryCloudflareVitePlugin(),
    // Uploads source maps. Keep it last.
    sentryVitePlugin({
      org: "<org-slug>",
      project: "<project-slug>",
      authToken: process.env.SENTRY_AUTH_TOKEN,
    }),
  ]),
});
```

- `sentryCloudflareVitePlugin()` wraps the Worker entry at build time, along with any Durable Object or Workflow class in `cloudflare.config.ts`. **Don't also call `Sentry.withSentry()` or add Sentry middleware.** It traces D1 queries too.
- `sentryVitePlugin()` only uploads when it has an auth token, so local builds just print a warning. `SENTRY_AUTH_TOKEN` is a real credential: CI secret only.

Merge these into the existing config; keep its `lint`, `fmt` and `staged` blocks.

## 3. Bindings

```ts
// cloudflare.config.ts, inside defineConfig(({ mode }) => ({ worker: { env: { … } } }))
SENTRY_DSN: bindings.secret(),
SENTRY_ENVIRONMENT: bindings.text(mode ?? "development"),
CF_VERSION_METADATA: bindings.versionMetadata(),
```

- `CF_VERSION_METADATA` is what tags each event with a release, with nothing to set in CI.
- The SDK needs `nodejs_compat`. It is on by default from `compatibilityDate` `2026-08-04`; with an earlier date, add `compatibilityFlags: ["nodejs_compat"]`.

Then regenerate `Env`:

```bash
vp exec cf workers types
```

## 4. Options

The file name is fixed, and it sits next to the Worker entry (`src/index.ts` → `src/instrument.server.ts`). The plugin finds it by itself; don't import it.

```ts
// src/instrument.server.ts
import { defineCloudflareOptions } from "@sentry/cloudflare";

// Anything that could carry a client IP or a username.
const identifying = { deny: ["forwarded", "-ip", "remote-", "via", "-user"] };

export default defineCloudflareOptions((env: Env) => ({
  dsn: env.SENTRY_DSN,
  environment: env.SENTRY_ENVIRONMENT,
  tracesSampleRate: 0.1,
  // Unset, v11 collects all of these.
  dataCollection: {
    userInfo: false,
    cookies: false,
    httpHeaders: { request: identifying, response: identifying },
    httpBodies: [],
    databaseQueryData: false,
    genAI: { inputs: false, outputs: false },
    mcp: { inputs: false, outputs: false },
    queues: false,
  },
}));
```

Nothing changes in the Hono app. Errors are captured and transactions are named after the route (`GET /users/:id`), including when a custom `app.onError` turns the error into a response. Don't add `Sentry.captureException` there as well.

Errors with a 3xx or 4xx status are skipped by default. To capture some of them, add `integrations: [Sentry.honoIntegration({ shouldHandleError })]`.

## 5. DSN

Set the production value **before** the next deploy. A secret that is declared but missing in production fails the deploy.

```bash
vp exec cf workers secrets update SENTRY_DSN --worker <WORKER_NAME> --type secret_text
```

```dotenv
# .dev.vars (gitignored)
SENTRY_DSN=
```

`.dev.vars` supplies secrets only. It can't override a `bindings.text` value, which is why the environment comes from `mode`. An empty DSN turns Sentry off locally; paste the real one in to verify the install. In tests, pin `SENTRY_DSN: ""` under `miniflare.bindings` in `vitest.config.ts`.

## 6. Verify

Add a throwaway route, hit it, confirm the event in Sentry, then delete the route:

```ts
app.get("/debug-sentry", () => {
  throw new Error("Sentry install check");
});
```

```bash
vp dev
curl http://localhost:5173/debug-sentry
```

Then check one event from a deployed build: a resolved TypeScript stack frame there is the completion criterion. A frame pointing into bundled output means source maps didn't upload — check that `SENTRY_AUTH_TOKEN` is set on the CI step that runs `vp build`.

## Moving off `@sentry/hono`

It still gets releases, but Sentry's docs now send Hono apps to the runtime SDK.

1. Follow the steps above.
2. Remove the `sentry()` middleware and any `withSentry()` wrapper around the default export, or events are handled twice.
3. Move their options into `src/instrument.server.ts`.
4. `vp remove @sentry/hono`.

Coming from v10, replace `sendDefaultPii: false` with the `dataCollection` block above.

## Projects still on Wrangler

- **With `@cloudflare/vite-plugin` 1.x:** use the same Vite plugins; see [Sentry's Vite + Wrangler guide](https://docs.sentry.io/platforms/javascript/guides/cloudflare/install/vite-plugin-wrangler.md).
- **Without Vite:** there is no build step to do the wiring. Add `app.use(Sentry.honoMiddleware(app))` as the first middleware and export `Sentry.withSentry((env) => ({ … }), app)`. A plain Worker needs only `withSentry`.
- **Secret:** declare it in `wrangler.toml`, run `vp exec wrangler types`, and set it with `vp exec wrangler secret put SENTRY_DSN`.

```toml
[secrets]
required = ["SENTRY_DSN"]
```

- **Release:** bind `[version_metadata]` with `binding = "CF_VERSION_METADATA"`.
