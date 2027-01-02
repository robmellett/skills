# Robustness Best Practices

## Always let errors reach React Query — never swallow them in the `queryFn`

Any promise rejection (a `throw`, `Promise.reject()`, or `reject`) tells React Query to set `status: 'error'`. If you `try/catch` inside the `queryFn` without re-throwing, React Query never learns the request failed, so it can't update status or trigger retries.

```ts
const reposOptions = () =>
  queryOptions({
    queryKey: ['repos'],
    queryFn: async () => {
      const response = await fetch('https://api.github.com/orgs/TanStack/repos')
      if (!response.ok) {
        throw new Error(`Request failed with status: ${response.status}`)
      }
      return response.json()
    },
  })
```

**Anti-pattern:** catching the error and only `console.log`-ing it — you silently swallow the failure and disable retries.

## Validate and parse response data inside the `queryFn`

Third-party API shapes are untrusted and can drift. Parse the response against a schema in the `queryFn` so only well-formed data ever enters the cache — then everything downstream can trust the cached data. A failed parse throws, which React Query already treats as an error state.

```ts
import { z } from 'zod'

const pokemonSchema = z.object({
  id: z.number(),
  name: z.string(),
  sprites: z.object({ front_default: z.url().nullable() }), // z.string().url() before Zod 4
})

const pokemonOptions = (id: number) =>
  queryOptions({
    queryKey: ['pokemon', id],
    queryFn: async ({ signal }) => {
      const response = await fetch(`https://pokeapi.co/api/v2/pokemon/${id}`, { signal })
      if (!response.ok) throw new Error(`Request failed: ${response.status}`)
      return pokemonSchema.parse(await response.json()) // throws on mismatch → error state
    },
  })

// TS: infer the type from the schema, don't hand-maintain it
type Pokemon = z.infer<typeof pokemonSchema>
```

Parsing also strips unknown fields, shrinking what you store in the cache. Runtime validation isn't free — skip it only for APIs you fully control where the payload cost outweighs the safety.

## Rely on the retry defaults; disable retries deliberately

By default React Query retries a failed query 3 times with exponential backoff (1s up to 30s), which absorbs transient failures for free. There are no retries on the server, and `queryClient.query()` and mutations don't retry unless told to. Override `retry`/`retryDelay` per case, but prefer setting them globally for consistency.

```ts
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      retry: (failureCount, error) =>
        error instanceof HttpError && error.status < 500
          ? false // 4xx — asking again won't help
          : failureCount < 3,
    },
  },
})
```

Set `retry: false` for queries where a retry is pointless (e.g. a 404 on a resource that doesn't exist). During retries the query stays `pending`; use `failureCount`/`failureReason` to surface "taking longer than expected" messaging.

## Use `throwOnError` + an error boundary for render-time error handling

Checking `status === 'error'` in every component couples error UI to each query. Error boundaries let a higher-level component own the fallback UI for anything below it. But boundaries only catch errors thrown *during render* — fetch errors happen outside React's render flow, so you must opt in with `throwOnError` to have React Query re-throw them.

```tsx
useQuery({
  ...todoQueries.list('id'),
  // Only throw when there's no cached data to show
  throwOnError: (_error, query) => query.state.data === undefined,
})
```

**Anti-pattern:** unconditionally throwing every error (`throwOnError: true`) — a failed *background* refetch will blow away a screen that already has good data. Gate on `query.state.data === undefined` (or `error.status >= 500`) so background failures leave the screen alone.

## Wire error-boundary reset to a query refetch

Resetting the boundary's fallback UI is only half the job — you also need React Query to refetch. Wrap the boundary in `QueryErrorResetBoundary` and pass its `reset` to the boundary's `onReset` so retrying clears both the fallback and the query error.

```tsx
import { QueryErrorResetBoundary } from '@tanstack/react-query'
import { ErrorBoundary } from 'react-error-boundary'

<QueryErrorResetBoundary>
  {({ reset }) => (
    <ErrorBoundary
      onReset={reset}
      fallbackRender={({ resetErrorBoundary }) => (
        <p>
          Something went wrong. <button onClick={resetErrorBoundary}>Try again</button>
        </p>
      )}
    >
      <TodoList />
    </ErrorBoundary>
  )}
</QueryErrorResetBoundary>
```

## Handle imperative error side effects once, globally, via `QueryCache({ onError })`

For side effects like a toast, don't put the logic in a per-component `useEffect` — every extra call site of the hook fires it again, so you get duplicate toasts. The `QueryCache` `onError` callback runs once *per query*, regardless of how many components observe it.

```ts
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      throwOnError: (_error, query) => query.state.data === undefined,
    },
  },
  queryCache: new QueryCache({
    onError: (error, query) => {
      // Data already on screen → toast; otherwise let the ErrorBoundary handle it
      if (query.state.data !== undefined) toast.error(error.message)
    },
  }),
})
```

This combination — throw to a boundary when there's no data, toast when there is — is a solid default you configure once.

**Anti-pattern:** per-hook `useEffect(() => { if (error) toast(...) }, [error])`. It's not deduped and multiplies with each observer.

## Understand `networkMode` — offline pauses fetches, it doesn't fail them

With the default `networkMode: 'online'`, an offline device puts the query in `fetchStatus: 'paused'` without ever running the `queryFn`; it auto-resumes on reconnect. Going offline never clears the cache, so previously fetched data stays visible.

```
{ status: 'pending', data: undefined, fetchStatus: 'paused' }
```

`isLoading` is `false` while paused, even with no data. Use `isPaused` to say that the device is offline.

## Pick the right `networkMode` for the query's needs

- `online` (default) — needs the network; pauses when offline.
- `always` — never pauses; use for queries that don't touch the network (e.g. computed/local data). Note this also disables `refetchOnReconnect`.
- `offlineFirst` — fires the first request even offline, pausing only retries; use when there's a cache layer in front of your API (e.g. the browser HTTP cache honoring `cache-control`).

```tsx
queryOptions({
  queryKey: ['luckyNumber'],
  queryFn: () => Promise.resolve(7),
  networkMode: 'always', // no network required, don't pause offline
})
```

## Trust React Query's offline mutation queue

Mutations made offline wait too. `onMutate` runs before the pause, so optimistic updates still appear. On reconnect they all start at once, in the order they were made. Give them the same `scope` if each must finish before the next starts.

When several hit the same data, invalidate only after the last one, or the UI jumps through intermediate server states. The `isMutating` check in [`mutations.md`](mutations.md) does this.

## Persist the cache for offline-first apps with `PersistQueryClientProvider`

The cache is in memory and lost on reload. To keep it, swap `QueryClientProvider` for `PersistQueryClientProvider` and give it a persister. `createAsyncStoragePersister` works with `localStorage` as well as asynchronous stores such as IndexedDB (`idb-keyval`).

```tsx
import { createAsyncStoragePersister } from '@tanstack/query-async-storage-persister'
import { PersistQueryClientProvider, removeOldestQuery } from '@tanstack/react-query-persist-client'

const DAY = 24 * 60 * 60 * 1000

const queryClient = new QueryClient({
  defaultOptions: { queries: { gcTime: DAY } }, // at least maxAge
})

const persister = createAsyncStoragePersister({
  storage: window.localStorage,
  retry: removeOldestQuery, // drop the oldest query when storage is full
})

export function PersistedApp({ children }: { children: ReactNode }) {
  return (
    <PersistQueryClientProvider
      client={queryClient}
      persistOptions={{
        persister,
        maxAge: DAY,
        buster: 'v1', // change it when the shape of the data changes
        dehydrateOptions: {
          shouldDehydrateQuery: (query) =>
            defaultShouldDehydrateQuery(query) && query.meta?.persist === true,
        },
      }}
      onSuccess={() => queryClient.resumePausedMutations()}
    >
      {children}
    </PersistQueryClientProvider>
  )
}
```

- **Choose what to save.** Mark queries with `meta: { persist: true }` and filter on it. Any script on the page can read `localStorage`, so keep private data out. Compose with `defaultShouldDehydrateQuery` so failed and pending queries aren't written.
- **Keep `gcTime` at least as long as `maxAge`** (default 24 h). An entry removed from memory is removed from storage too.
- **Handle a full store.** The cache is saved as one item and `localStorage` holds about 5 MB, so without `retry` a full store saves nothing.

`createSyncStoragePersister` is **deprecated** and will be removed in the next major version. To save queries one by one there is an experimental `experimental_createQueryPersister`; pass its `persisterFn` as a query's `persister` option. It replaces `experimental_createPersister`.

## Don't assume the cache is restored on first render

Restoring is asynchronous. Until it finishes, queries without data are `pending` and `idle` and don't fetch. Use `useIsRestoring()` if you need to tell that apart from a disabled query, and keep rendering the page so server rendering still works.

## Give persisted mutations a default function

Paused mutations are persisted too, so offline edits survive a closed tab. Functions can't be saved, so without a default one, `resumePausedMutations` fails with "No mutationFn found". Register it at startup and use the same `mutationKey` in `useMutation`.

```tsx
queryClient.setMutationDefaults(['todos', 'add'], {
  mutationFn: (title: string) => addTodo(title),
})
```

Return the promise from `onSuccess`, as above, so queries wait until the mutations have been sent.

## Build framework adapters on `@tanstack/query-core`, not by re-implementing caching

React Query is a thin layer over the core. To use another UI layer, wrap the core: one `QueryObserver` per component, `subscribe` to it, and clean up.

```ts
import { QueryObserver } from '@tanstack/query-core'
import type { QueryClient, QueryObserverOptions, QueryObserverResult } from '@tanstack/query-core'

function bindQuery<T>(
  client: QueryClient,
  options: QueryObserverOptions<T>,
  render: (result: QueryObserverResult<T>) => void,
) {
  client.mount() // listen for focus and reconnect
  const observer = new QueryObserver(client, options)
  const update = () => render(observer.trackResult(observer.getCurrentResult()))
  update() // first, so the properties it reads are known
  const unsubscribe = observer.subscribe(update)

  return {
    setOptions: (next: QueryObserverOptions<T>) => observer.setOptions(next),
    destroy() {
      unsubscribe()
      client.unmount()
    },
  }
}
```
