# Foundations Best Practices

## Treat React Query as async state management, not a data-fetching library

React Query does not fetch anything for you — you hand it a promise (from `fetch`, `axios`, GraphQL, IndexedDB, anything) and it manages the resulting *server state* over time: caching, deduplication, invalidation, refetching. The hard part was never the fetch; it's keeping that data correct across renders, components, and time. Frame every decision around "how is this cached state managed", not "how do I fetch".

## Separate server state from client state

Client state is yours: synchronous, instantly available, ephemeral, and only you mutate it — reach for `useState`/`useReducer`/Zustand. Server state is a remote snapshot that can be stale, is owned by many users, and persists across sessions — that is what React Query exists to manage. Don't force server state through `useState` + `useEffect`; that path leads to race conditions, duplicated data, and manual cache invalidation.

```tsx
// Server state -> React Query
const { data } = useQuery(pokemonOptions(id))

// Client state -> useState
const [isModalOpen, setIsModalOpen] = useState(false)
```

**Anti-pattern:** hand-rolling fetch-in-`useEffect` + `useState` for loading/error, then lifting it to Context to share it. You end up re-implementing a buggy cache with no subscription granularity, no dedupe, and no invalidation.

## Create the QueryClient once, outside the component tree

The `QueryClient` owns the `QueryCache` (an in-memory Map). In a client-only app, instantiate it at module scope so it stays stable across re-renders — creating it inside a component throws the cache away on every render.

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'

const queryClient = new QueryClient()

export default function Root() {
  return (
    <QueryClientProvider client={queryClient}>
      <App />
    </QueryClientProvider>
  )
}
```

**Anti-pattern:** `const queryClient = new QueryClient()` inside a component body. The `stable-query-client` lint rule catches it.

With server rendering, a module-scope client is shared between users. Use the `getQueryClient()` pattern in [`testing-and-rendering.md`](testing-and-rendering.md) instead.

## Import from `@tanstack/react-query`

The package is `@tanstack/react-query`, not the legacy `react-query`. The core is framework-agnostic; this is the React adapter. `QueryClientProvider` uses Context purely for dependency injection of the stable client — not for state distribution — so it never causes re-renders on its own.

## Always give useQuery a `queryKey` and a `queryFn`

The `queryKey` is the cache Map key (used for reads, dedupe, and invalidation) and must be unique to the data. The `queryFn` must return a promise that resolves with the data to cache, or throws. It can't resolve to `undefined`, which counts as a failure — return `null` for "nothing". Use the v5 object form.

```tsx
const { data } = useQuery({
  queryKey: ['pokemon', id],
  queryFn: () => getPokemon(id), // throws on a non-ok response
})
```

**Anti-pattern:** positional-argument form (`useQuery(key, fn)`) — removed in v5.

## Make query keys unique and serializable, and include every dependency

Because the key indexes the cache, anything the `queryFn` reads must appear in the key. Two queries with the same key share one cache entry; a key that omits a variable will serve stale data for the wrong input.

```tsx
// id is part of what we fetch, so it belongs in the key
queryOptions({ queryKey: ['pokemon', id], queryFn: () => getPokemon(id) })
```

**Anti-pattern:** `queryKey: ['pokemon']` while fetching by `id` — every id collides on one cache slot.

## Describe queries with `queryOptions`, and share those

Define the key and function together with `queryOptions`, then pass the result to `useQuery`, `useSuspenseQuery`, `useQueries`, `queryClient.query()` and `getQueryData`. A custom hook can only be used in a component; options work everywhere, and the key can't drift from its function. The docs' strict lint config enforces this with `prefer-query-options`.

```tsx
const pokemonOptions = (id: number) =>
  queryOptions({
    queryKey: ['pokemon', id],
    queryFn: () => getPokemon(id), // returns Promise<Pokemon>
  })

function Pokemon({ id }: { id: number }) {
  const { data } = useQuery(pokemonOptions(id)) // Pokemon | undefined
  return <p>{data?.name}</p>
}
```

A custom hook is still useful when it adds logic of its own. Have it call `useQuery(pokemonOptions(id))` rather than defining the query inline.

## Rely on deduplication instead of lifting or prop-drilling shared data

Any number of components calling `useQuery` with the same `queryKey` — anywhere under the same provider — share one cache entry and one in-flight request. The `queryFn` only runs when there's no fresh value. Don't hoist fetched data into a parent or Context to "share" it; just call the same hook wherever you need it.

```tsx
// Both render from a single cache entry; queryFn runs at most once
<LuckyNumber />
<LuckyNumber />
```

## Never read `data` without checking that it is there

`data` is `undefined` until the promise resolves, so `data.map(...)` crashes on first render. The result is a discriminated union, so checking `status`, a flag such as `isSuccess`, or `data` itself narrows the type.

Check `data` first. When a background refetch fails, `status` becomes `'error'` but the old data is still there, and an early `if (isError) return` would hide it.

```tsx
const { data, error, isPaused } = useQuery(todoQueries.list('id'))

if (data) return <ul>{data.map((todo) => <li key={todo.id}>{todo.title}</li>)}</ul>
if (error) return <p>Could not load todos: {error.message}</p>
return <p>{isPaused ? 'You are offline' : 'Loading...'}</p>
```

The docs' basic `isPending` → `isError` → data order is fine when replacing old data with an error screen is acceptable.

## Use v5 names: `isPending`, `gcTime`, `status`

`status: 'loading'` became `'pending'`, and `cacheTime` became `gcTime`. `isPending` means "no data yet". `isLoading` still exists with a narrower meaning: pending *and* fetching. `isInitialLoading` is deprecated in favor of `isLoading`. Pick `status` strings *or* the derived booleans and stay consistent.

## Understand `status` vs `fetchStatus` — they answer different questions

`status` describes whether you *have data* (`pending`/`success`/`error`). `fetchStatus` describes whether the `queryFn` is *running* (`fetching`/`paused`/`idle`). Either can change without the other:

| Situation | `status` | `fetchStatus` | `isPending` | `isLoading` |
| --- | --- | --- | --- | --- |
| First load | `pending` | `fetching` | `true` | `true` |
| First load while offline | `pending` | `paused` | `true` | `false` |
| Disabled, no data | `pending` | `idle` | `true` | `false` |
| Background refetch | `success` | `fetching` | `false` | `false` |
| Failed, with or without old data | `error` | `idle` | `false` | `false` |

A failed query with no data goes back to `pending` while it refetches. One that has data stays `error`.

## Tune the lifecycle with `staleTime` and `gcTime` deliberately

Fresh data is served from cache with no refetch; once past `staleTime` it becomes eligible for a background refetch on the triggers (mount, tab visible again, reconnect). `gcTime` controls how long an *unused* (no observers) entry stays in memory.

```tsx
queryOptions({
  queryKey: ['config'],
  queryFn: getConfig,
  staleTime: 5 * 60 * 1000, // fresh for 5 min — no refetch on remount/focus
  gcTime: 10 * 60 * 1000, // keep unused data 10 min before GC
})
```

| `staleTime` | Refetches on triggers | Refetches after `invalidateQueries` | Use for |
| --- | --- | --- | --- |
| `0` (default) | Always | Yes | Data that changes constantly |
| A number in ms | Once it is that old | Yes | Most data |
| `Infinity` | Never | Yes | Data you invalidate yourself |
| `'static'` (5.79+) | Never | No | Data that can't change while the app runs |

They are independent: `staleTime` governs refetching, `gcTime` governs memory.

## Let the query lifecycle handle races — don't manually cancel effects

The classic `useEffect` + `ignore`-flag dance exists only to defeat race conditions from overlapping fetches. React Query eliminates that entire class of bug: keyed caching plus observers guarantee each component renders exactly what's in the cache for its key, in order. Deleting hand-rolled fetch effects is a feature, not a regression.
