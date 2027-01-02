# Configuration & Performance Best Practices

## Set query defaults once on the QueryClient

Any option `useQuery` accepts (except `queryKey`) can be defaulted globally via `defaultOptions` when you construct the client. Do this instead of copy-pasting the same `staleTime`/`retry`/`gcTime` into every hook — one source of truth that scales.

```ts
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 10 * 1000,
    },
  },
})
```

## Understand the precedence order

Options resolve in layers, each overriding the previous: global `defaultOptions` → `setQueryDefaults` (per key subset) → the options passed to `useQuery`. Rely on this to keep hooks lean and only specify what deviates.

```ts
// effective options ≈ { ...clientDefaults, ...queryKeyDefaults, ...useQueryOptions }
useQuery({ ...todoQueries.list(sort), staleTime: 5000 }) // wins over defaults
```

## Scope defaults to a subset of keys with `setQueryDefaults`

When only part of your cache needs a different setting, target it by key prefix. Fuzzy matching applies the options to every query whose key starts with the given key.

```ts
// Applies only to ['todos', 'detail', ...] queries
queryClient.setQueryDefaults(['todos', 'detail'], { staleTime: 10 * 1000 })
```

## Derive the queryFn from the queryKey when all requests hit one API

You can default even the `queryFn` and build the URL from the key. A variable can't be missing from the key, and queries shrink to a `queryKey`. The cost is that `data` is `unknown`, so this suits small apps that use one API.

```ts
queryClient.setQueryDefaults(['posts'], {
  queryFn: async ({ queryKey, signal }) => {
    const response = await fetch(`/api/${queryKey.join('/')}`, { signal })
    if (!response.ok) throw new Error(`Request failed: ${response.status}`)
    return response.json()
  },
})
```

## Keep a feature's queries together in a query factory

Hand-typing the same key array in a query and again in an `invalidateQueries` call means one typo makes invalidation silently miss. Keep every query for a feature in one object, built with `queryOptions` so the key, function and types stay together. Build each key on the level above it, so the hierarchy is defined once.

```ts
export const todoQueries = {
  all: () => ['todos'] as const,
  lists: () => [...todoQueries.all(), 'list'] as const,
  list: (sort: Sort) =>
    queryOptions({
      queryKey: [...todoQueries.lists(), { sort }] as const,
      queryFn: () => fetchTodos(sort),
    }),
  details: () => [...todoQueries.all(), 'detail'] as const,
  detail: (id: string) =>
    queryOptions({
      queryKey: [...todoQueries.details(), id] as const,
      queryFn: () => fetchTodo(id),
      staleTime: 5000,
    }),
}
```

```ts
useQuery(todoQueries.list('id'))
void queryClient.query(todoQueries.detail('1')).catch(noop)
queryClient.getQueryData(todoQueries.detail('1').queryKey) // Todo | undefined
```

If the codebase has a key factory (`todoKeys`) with the functions defined elsewhere, follow it. Moving it to `queryOptions` is a separate change.

## Use hierarchical keys for targeted (fuzzy) invalidation

Matching is prefix-based, so invalidating a parent key invalidates everything under it. Use the broadest key that covers exactly what changed.

```ts
queryClient.invalidateQueries({ queryKey: todoQueries.lists() }) // every sort
queryClient.invalidateQueries({ queryKey: todoQueries.all() }) // lists and details
```

## Pass `invalidateQueries` an object, not a bare key array

An array has no `queryKey` property, so it matches **every** query in the cache. TypeScript reports it, but not when the value is `any`, such as the result of `JSON.parse`.

```ts
// ❌ invalidates everything
queryClient.invalidateQueries(todoQueries.lists())

// ✅
queryClient.invalidateQueries({ queryKey: todoQueries.lists() })
```

## Spread factory options to customize a single call

```ts
const { data } = useQuery({
  ...todoQueries.list(sort),
  refetchInterval: 10 * 1000,
})
```

## Use `select` to subscribe to a slice of the data

React Query knows when `data` changed but not *which fields* a component reads. With `select`, the component re-renders only when the selected value changes. The result is compared by content, so returning a new object is fine. The cache keeps the full data.

```ts
const selectName = (user: User) => ({ name: user.name }) // ignores updatedAt churn

const { data } = useQuery({ ...userOptions(id), select: selectName })
```

- `select` re-runs when `data` or the function itself changes, so an inline one runs on every render. Move an expensive one outside the component, or wrap it in `useCallback`.
- Throw errors in the `queryFn`, not in `select`. The cached data is fine, so there is nothing for a retry to fix.

## Rely on structural sharing — don't fight it

When a refetch returns the same content, React Query keeps the previous `data` reference, so it is safe in dependency arrays and with `memo`. This works for JSON data only. A `Date` or `Map` always counts as changed.

The object returned by `useQuery`, `useMutation` or `useQueries` is new on every render. Put `data` or `mutate` in dependency arrays, not the whole result. The `no-unstable-deps` rule catches this.

## Don't rest-destructure the useQuery result

React Query tracks which properties a component reads and re-renders only when those change. `...rest` reads every property, so every change re-renders. The `no-rest-destructuring` rule catches this.

```ts
const { data, error } = useQuery(todoQueries.list(sort)) // ✅ tracks two
```

```ts
const { data, ...rest } = useQuery(todoQueries.list(sort)) // ❌ tracks all of them
```

## Register global types once

Augment `Register` rather than repeating generics at call sites.

```ts
import '@tanstack/react-query'

declare module '@tanstack/react-query' {
  interface Register {
    queryMeta: { persist?: boolean }
  }
}
```

`defaultError: unknown` goes in the same place. It makes every use of `error` narrow first, so `error.message` stops compiling until each one is fixed. Without it `error` is typed as `Error`, which is a guess.

Passing generics to `useQuery<...>()` turns off inference for the rest. Type patches ship as patch releases, so lock the version if a type change would break your build.
