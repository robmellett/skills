# Drizzle on Cloudflare D1 and Workers

D1 is SQLite, so [`schema.md`](schema.md)'s SQLite rules apply as written. What's different is the runtime: the database arrives as a **binding on the request's `env`**, not as a connection string.

## Build the Client Per Request

`env` is only available inside the handler, so the client is built per request — never at module scope.

```ts
// src/db/index.ts
import { drizzle } from 'drizzle-orm/d1';
import * as schema from './schema';

export function createDb(d1: D1Database) {
  return drizzle(d1, { schema });
}
export type Db = ReturnType<typeof createDb>;
```

The factory is cheap — it wraps the binding, it doesn't open a connection, so there is nothing to pool or reuse. A module-scope client can't be built anyway: `env` isn't available at the top level of a Worker, and a client captured from one request outlives that request in a reused isolate.

Take `D1Database` or `Db` as a parameter in every function that touches the database, rather than reaching into `c.env` inside it. That is what makes the data layer testable without a Worker.

## Wire It Into Hono

Put the client on the context in one middleware, and type it so handlers get it for free:

```ts
import { Hono } from 'hono';
import { createDb, type Db } from './db';

const app = new Hono<{ Bindings: Env; Variables: { db: Db } }>();

app.use('*', async (c, next) => {
  c.set('db', createDb(c.env.DB));
  await next();
});

app.get('/users', async (c) => {
  const rows = await c.var.db.select().from(users);
  return c.json(rows);
});
```

`Env` comes from `cf workers types` (`wrangler types` in a Wrangler project) — don't hand-write it.

## `batch`, Not `transaction`

**D1 has no interactive transactions**, so `db.transaction()` is not an atomic boundary there regardless of how it behaves at runtime. Use `db.batch([...])`, which ships the statements together and applies them atomically. The constraint and the workaround are in [`writes.md`](writes.md).

Practically: generate ids in the app (`crypto.randomUUID()` via `.$defaultFn()`) so a batch never needs the previous statement's output.

## Migrations: drizzle-kit Generates, cf Applies

`drizzle-kit` produces the SQL; the `cf` CLI owns applying it, because it tracks applied migrations in the D1 database itself.

```ts
// drizzle.config.ts
import { defineConfig } from 'drizzle-kit';

export default defineConfig({
  dialect: 'sqlite',
  schema: './src/db/schema.ts',
  out: './migrations',
});
```

`cf` takes the database **id**, not its name, and `cloudflare.config.ts` has no field for the migrations folder, so keep both in `package.json` scripts:

```json
{
  "db:generate": "drizzle-kit generate",
  "db:migrate:local": "cf d1 migrations apply <DATABASE_ID> --dir migrations --local",
  "db:migrate:remote": "cf d1 migrations apply <DATABASE_ID> --dir migrations"
}
```

```bash
vp run db:generate --name add_posts_table
vp run db:migrate:local
vp run db:migrate:remote
```

**Without `--local`, `cf d1 migrations` changes the remote database.** Wrangler users expect the opposite.

**Projects still on Wrangler** (a `wrangler.toml` and no `cloudflare.config.ts`) set `migrations_dir = "migrations"` under `[[d1_databases]]` and run `vp exec wrangler d1 migrations apply <DB_NAME> --local` or `--remote`. Both tools use the same `d1_migrations` table, so switching between them is safe.

Never `drizzle-kit migrate` against D1 — the two tools keep separate ledgers of what's applied, and running both leaves the database in a state neither believes in. `drizzle-kit push` has the same problem; it's only defensible against a local `--local` database you're happy to delete.

Plain `generate` diffs snapshots and needs no credentials. Only the kit features that read the remote database (`pull`, `studio`) do; for those, add the HTTP driver. The Worker still uses the binding:

```ts
// added to drizzle.config.ts
driver: 'd1-http',
dbCredentials: {
  accountId: process.env.CLOUDFLARE_ACCOUNT_ID!,
  databaseId: process.env.CLOUDFLARE_DATABASE_ID!,
  token: process.env.CLOUDFLARE_D1_TOKEN!,   // needs the D1:Edit permission
},
```

## Testing

Run tests with `@cloudflare/vitest-plugin`, which runs them inside `workerd`. There is no filesystem there, so read the migrations in the config and pass them in as a binding:

```ts
// vitest.config.ts — Node side, reads the files
import { cloudflareTest, readD1Migrations } from '@cloudflare/vitest-plugin';
import { defineConfig } from 'vite-plus';

const migrations = await readD1Migrations('./migrations');

export default defineConfig({
  plugins: [
    cloudflareTest({
      config: true, // in a Wrangler project: wrangler: { configPath: './wrangler.toml' }
      miniflare: { bindings: { TEST_MIGRATIONS: migrations } },
    }),
  ],
});
```

```ts
// test/env.d.ts
declare namespace Cloudflare {
  interface Env {
    TEST_MIGRATIONS: import('cloudflare:test').D1Migration[];
  }
}
```

```ts
// test/users.test.ts
import { applyD1Migrations, reset } from 'cloudflare:test';
import { env, exports } from 'cloudflare:workers';
import { beforeEach, expect, it } from 'vite-plus/test';

import { createDb } from '../src/db/index.ts';
import { users } from '../src/db/schema.ts';

// Tests in a file share storage. reset() also drops the schema, so re-migrate.
beforeEach(async () => {
  await reset();
  await applyD1Migrations(env.DB, env.TEST_MIGRATIONS);
});

it('creates a user', async () => {
  const db = createDb(env.DB);
  const [user] = await db.insert(users).values({ name: 'A', email: 'a@b.com' }).returning();
  expect(user?.email).toBe('a@b.com');
});

it('serves them over HTTP', async () => {
  const res = await exports.default.fetch(new Request('http://x/users'));
  expect(res.status).toBe(200);
});
```

Test the data functions directly against `env.DB` — that's the fast path and where the query assertions belong. Reserve `exports.default.fetch()` for asserting the HTTP contract: status, shape, validation errors.

Because `createDb` takes the binding as a parameter, no mocking is involved anywhere — the tests run against real D1 in `workerd`.
