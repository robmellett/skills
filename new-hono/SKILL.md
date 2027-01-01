---
name: new-hono
description: >
  Scaffold a new Hono project on Cloudflare Workers with D1 + Drizzle ORM.
  Use this skill whenever the user wants to create a new Hono app, start a
  Hono project, scaffold a Hono API, or set up Hono on Cloudflare Workers.
  Triggers on new hono project, create hono app, hono cloudflare, hono d1,
  hono drizzle, scaffold hono, hono starter, or any request to initialize
  a Hono-based API.
---

# New Hono Project

Scaffolds a production-ready Hono app on Cloudflare Workers with:
- **Hono** 5: web framework
- **Cloudflare Workers**, configured in `cloudflare.config.ts` and built with `@cloudflare/vite-plugin` 2
- **`cf`**: the Cloudflare CLI, for types, D1, secrets and deploys
- **D1** with **Drizzle ORM** (~0.45.x)
- **Vite+** (`vp`): dev server, build, tests, lint, format and package management
- **Vitest 5** with `@cloudflare/vitest-plugin`, so tests run inside `workerd`
- **TypeScript 7**, `strict: true`

_(Versions current as of January 2027.)_

Don't add Wrangler, a `wrangler.toml` or a `wrangler.jsonc`. For an existing project that already uses one, this skill doesn't apply.

## Package Manager
- pnpm, always driven through `vp`: `vp install`, `vp add`, `vp add -D`, `vp exec`, `vp run`, `vp dlx`
- Never `npm`, `npx`, `yarn` or bare `pnpm`
- Lock file: `pnpm-lock.yaml`

---

## 1. Determine Project Name

Ask the user for a project name if not provided. Use `kebab-case`. Default: `my-hono-app`.

---

## 2. Scaffold

```bash
vp create hono --no-interactive -- <project-name> --template cloudflare-workers --pm pnpm --install
cd <project-name>
echo 26 > .node-version
```

This runs Hono's own `create-hono` starter and then moves it onto Vite+. It writes `cloudflare.config.ts`, `vite.config.ts`, `tsconfig.json` and the Hono entry point. Always use it; don't hand-write the scaffold.

`.node-version` pins local development and CI. Also add the consumer-facing range to `package.json`:

```json
"engines": { "node": ">=26" }
```

> Use `.node-version`, not `.nvmrc`. (`vp env pin 26` writes the same file, but only exists in the standalone `vp` install, not one from mise or npm.) Don't use Node 24 (Maintenance LTS) or Node 27 (alpha).

---

## 3. Install Dependencies

```bash
vp add hono@latest drizzle-orm
vp add -D cf@latest @cloudflare/vite-plugin@latest @cloudflare/vitest-plugin drizzle-kit typescript@latest
vp add -D --save-exact vitest@<version>   # the version `vp toolchain vitest` prints
vp migrate --no-interactive               # pins vitest in pnpm-workspace.yaml so there is one copy
```

> Do NOT install `@libsql/client` or `better-sqlite3`. D1 uses the Workers runtime binding, not a local client.

---

## 4. Create the D1 Database (One-Time)

This creates a real resource on the user's account, so confirm first. It needs `vp exec cf auth login`.

```bash
vp exec cf d1 create --name <project-name>-db
```

Use the database id it prints in the next steps. `cf` always takes the id, never the name. To start without an account, use `00000000-0000-4000-8000-000000000000` as a placeholder: local development and tests work with it. `cf` rejects anything that isn't a valid UUID. Replace it before the first deploy.

---

## 5. Configure cloudflare.config.ts

```ts
// cloudflare.config.ts
import { bindings, defineConfig } from "cf/config";

import * as entrypoint from "./src/index.ts" with { type: "cf-worker" };

export default defineConfig({
  worker: {
    name: "<project-name>",
    compatibilityDate: "2026-12-17", // keep the date the scaffold wrote
    entrypoint,
    observability: { enabled: true },
    env: {
      DB: bindings.d1({ name: "<project-name>-db", id: "<DATABASE_ID>" }),
    },
  },
});
```

- **Compatibility date:** use today's date, or the newest one the installed `workerd` supports if that is earlier. `vp dev` refuses to start on a later date and names the newest allowed.
- **`nodejs_compat`** is on by default from `2026-08-04`. Don't add the flag.
- **Secrets:** declare each one with `bindings.secret()`, put the local value in `.dev.vars`, and set the production value with `vp exec cf workers secrets update <NAME> --worker <project-name> --type secret_text` before deploying. Never put a secret in `bindings.text`.

---

## 6. Generate Env Types

After editing `cloudflare.config.ts`, always run:

```bash
vp exec cf workers types
```

This writes `.cloudflare/types/index.d.ts` so `Env` reflects the real bindings. `.cloudflare/` is gitignored. **Never hand-write the `Env` interface.**

---

## 7. Set Up Drizzle Schema

```ts
// src/db/schema.ts
import { integer, sqliteTable, text } from "drizzle-orm/sqlite-core";

// Example table: replace with your domain model
export const users = sqliteTable("users", {
  id: integer("id", { mode: "number" }).primaryKey({ autoIncrement: true }),
  name: text("name").notNull(),
  email: text("email").notNull().unique(),
  createdAt: integer("created_at", { mode: "timestamp" })
    .$defaultFn(() => new Date())
    .notNull(),
});

export type User = typeof users.$inferSelect;
export type NewUser = typeof users.$inferInsert;
```

---

## 8. Set Up Drizzle Client Helper

```ts
// src/db/index.ts
import { drizzle } from "drizzle-orm/d1";

import * as schema from "./schema.ts";

export function createDb(d1: D1Database) {
  return drizzle(d1, { schema });
}
```

> Pass the D1 binding per-request from `c.env.DB`. Never store it in module-level state.

---

## 9. Configure drizzle.config.ts

```ts
// drizzle.config.ts
import { defineConfig } from "drizzle-kit";

export default defineConfig({
  dialect: "sqlite",
  schema: "./src/db/schema.ts",
  out: "./migrations",
});
```

Then tell Vite+ to leave the generated files alone, or `vp check` fails on them. In `vite.config.ts`, replace the scaffold's empty `fmt: {}` with:

```ts
fmt: {
  ignorePatterns: ["migrations/**"],
},
```

`drizzle-kit generate` needs no credentials. Only `studio` and `pull` read the remote database; they need `driver: "d1-http"` and `dbCredentials`, which the `drizzle-orm` skill covers.

---

## 10. Write the Hono Entry Point

```ts
// src/index.ts
import { Hono } from "hono";

import { createDb } from "./db/index.ts";
import { users } from "./db/schema.ts";

const app = new Hono<{ Bindings: Env }>()
  .get("/", (c) => c.json({ message: "Hello Hono!" }))
  .get("/users", async (c) => {
    const rows = await createDb(c.env.DB).select().from(users);

    return c.json(rows);
  })
  .post("/users", async (c) => {
    const body = await c.req.json<{ name: string; email: string }>();
    const [user] = await createDb(c.env.DB).insert(users).values(body).returning();

    return c.json(user, 201);
  });

export default app;
```

**Notes:**
- Chain the routes. The chain is what gives `testClient` and `hono/client` their typed paths.
- In Hono 5, `c.req.json()` returns `unknown`. The type argument above is not validation; use `@hono/zod-validator` and `c.req.valid("json")` for real input (see the `zod-best-practices` skill).
- Use `c.executionCtx.waitUntil()` for post-response async work.

---

## 11. Set package.json Scripts

Replace the scaffold's scripts, keeping `prepare`:

```json
{
  "scripts": {
    "dev": "vp dev",
    "build": "vp build",
    "preview": "vp preview",
    "deploy": "cf deploy --prebuilt",
    "check": "cf workers types && vp check",
    "test": "vp test run",
    "types": "cf workers types",
    "db:generate": "drizzle-kit generate",
    "db:migrate:local": "cf d1 migrations apply <DATABASE_ID> --dir migrations --local",
    "db:migrate:remote": "cf d1 migrations apply <DATABASE_ID> --dir migrations"
  }
}
```

> **`cf d1 migrations` targets the remote database unless given `--local`.** Go through the scripts.

---

## 12. Generate & Apply Migrations

```bash
vp run db:generate --name init
vp run db:migrate:local
```

Run `vp run db:migrate:remote` only when deploying, and confirm first.

---

## 13. Add Tests

```ts
// vitest.config.ts
import { cloudflareTest, readD1Migrations } from "@cloudflare/vitest-plugin";
import { defineConfig } from "vite-plus";

const migrations = await readD1Migrations("./migrations");

export default defineConfig({
  plugins: [
    cloudflareTest({
      config: true, // loads cloudflare.config.ts
      miniflare: { bindings: { TEST_MIGRATIONS: migrations } },
    }),
  ],
});
```

```ts
// test/env.d.ts
declare namespace Cloudflare {
  interface Env {
    TEST_MIGRATIONS: import("cloudflare:test").D1Migration[];
  }
}
```

```jsonc
// test/tsconfig.json
{
  "extends": "../tsconfig.json",
  "compilerOptions": {
    "types": ["@cloudflare/vitest-plugin/types"]
  },
  "include": ["./**/*.ts", "../.cloudflare/types"]
}
```

```ts
// test/users.test.ts
import { applyD1Migrations, reset } from "cloudflare:test";
import { env } from "cloudflare:workers";
import { testClient } from "hono/testing";
import { beforeEach, expect, it } from "vite-plus/test";

import app from "../src/index.ts";

// Storage is shared between tests in a file, so start each one clean.
beforeEach(async () => {
  await reset();
  await applyD1Migrations(env.DB, env.TEST_MIGRATIONS);
});

it("starts with no users", async () => {
  const res = await testClient(app, env).users.$get();

  expect(await res.json()).toEqual([]);
});

it("creates a user", async () => {
  const body = JSON.stringify({ name: "Ada", email: "ada@example.com" });
  const res = await app.request("/users", { method: "POST", body }, env);

  expect(res.status).toBe(201);
});
```

Run them with `vp run test`. A bare `vp test` can use the globally installed `vp`, which brings its own Vitest and fails every suite with "failed to find the current suite".

---

## 14. Add Sentry

Every project install gets error monitoring. Follow the `sentry-monitoring` skill: Hono on Workers needs `@sentry/cloudflare`, its Vite plugin, and a `0.1` sample rate.

---

## 15. Verify, Then Deploy

```bash
vp run check
vp run test
vp run build
vp exec cf deploy --prebuilt --dry-run   # needs no credentials, uploads nothing
```

All four must pass before you call the scaffold done. Then, when the user asks to deploy:

```bash
vp run db:migrate:remote
vp run deploy
```

For deploys from CI, follow the `github-actions` skill.

---

## Final Project Structure

```
<project-name>/
├── .cloudflare/              # generated types, build output, local state (gitignored)
├── migrations/               # generated SQL migrations
├── src/
│   ├── db/
│   │   ├── index.ts          # Drizzle client factory
│   │   └── schema.ts         # Drizzle table definitions
│   └── index.ts              # Hono app entry point
├── test/
│   ├── env.d.ts
│   ├── tsconfig.json
│   └── users.test.ts
├── .node-version
├── cloudflare.config.ts
├── drizzle.config.ts
├── package.json
├── pnpm-workspace.yaml
├── tsconfig.json
├── vite.config.ts
└── vitest.config.ts
```
