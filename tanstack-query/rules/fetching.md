# Fetching & Synchronization Best Practices

## Put every `queryFn` input in the `queryKey`

The query key *is* your dependency array. React Query re-runs the `queryFn` when a value in the key changes, and it caches each key independently — so anything the `queryFn` reads must appear in the key or you'll serve stale/wrong data and lose per-parameter caching.

```ts
const reposOptions = (sort: string) =>
  queryOptions({
    queryKey: ['repos', { sort }], // sort is used below, so it lives here
    queryFn: () => fetchRepos(sort),
  })
```

Anti-pattern — the `queryFn` uses `sort`, but the key never changes, so switching sort does nothing:

```ts
// ❌ queryKey missing sort — refetch never triggers, cache collides
useQuery({
  queryKey: ['repos'],
  queryFn: () => fetchRepos(sort),
})
```

## Drive refetches declaratively through the key, not imperatively

Calling `refetch()` from an event handler to react to changed inputs is the imperative escape hatch. Feed the input through the `queryKey` instead and let React Query refetch, cache, and de-race for you.

```tsx
// ❌ imperative
onChange={(e) => { setSort(e.target.value); refetch() }}

// ✅ declarative — key drives it
const { data } = useQuery(reposOptions(sort))
```

## Keys can hold objects and arrays — no referential stability needed

Unlike a `useEffect` dependency array, React Query hashes keys deterministically, so inline objects are fine and won't cause spurious refetches. Prefer a labeled object for parameters so the key stays self-documenting as it grows.

```ts
queryKey: ['repos', { sort, page, filters }] // hashed by value, not identity
```

## Enable the query lint rules

Tracking every `queryFn` input by hand gets error-prone. Install `@tanstack/eslint-plugin-query`; its `exhaustive-deps` rule flags anything used in the `queryFn` but absent from the key. It works in ESLint, and in Oxlint through JS plugins. With Vite+:

```ts
// vite.config.ts
import pluginQuery from '@tanstack/eslint-plugin-query'
import { defineConfig } from 'vite-plus'

export default defineConfig({
  lint: {
    jsPlugins: ['@tanstack/eslint-plugin-query'],
    rules: { ...pluginQuery.configs.recommendedStrict.rules },
  },
})
```

`recommendedStrict` is `recommended` plus `prefer-query-options`. Use `recommended` in a codebase that defines queries inline. `no-void-query-fn` needs type information, so it reports nothing under Oxlint.

## Throw in the `queryFn` on non-ok responses

`fetch` does *not* reject on 4xx/5xx — the promise resolves normally. React Query only marks a query as `error` when the `queryFn` throws, so you must check `response.ok` and throw yourself, or failures silently look like success.

```ts
queryFn: async () => {
  const response = await fetch('https://api.github.com/orgs/TanStack/repos')
  if (!response.ok) {
    throw new Error(`Request failed with status: ${response.status}`)
  }
  return response.json() // returning the promise is fine — RQ awaits it
}
```

Don't swallow the error with a local `try/catch`. Returning `undefined` from the `catch` makes the query fail with a misleading "data is undefined" error, and returning a fallback value makes it look like a success.

## Pass the `AbortSignal` from the `queryFn` context to `fetch`

React Query hands the `queryFn` a context object containing a `signal`. Forward it to `fetch`, and the request is aborted when the key changes or the last component using it unmounts. Without it, the request finishes and its result is cached, which wastes work for something like an un-debounced search.

```ts
const searchOptions = (term: string) =>
  queryOptions({
    queryKey: ['search', term],
    queryFn: async ({ signal }): Promise<Issue[]> => {
      const response = await fetch(`/api/search?q=${encodeURIComponent(term)}`, { signal })
      if (!response.ok) throw new Error(`Request failed: ${response.status}`)
      return response.json()
    },
  })
```

Cancellation doesn't work with the suspense hooks.

## Type the `queryFn` return, never the `useQuery` call site

`useQuery` has multiple type parameters; passing a generic to it wrecks inference for the others and leaves `data` weakly typed. Annotate the fetch function's return type (or assert on `response.json()`) so `data` flows through correctly.

```ts
// ✅ annotate the source of truth
async function fetchRepos(): Promise<Array<RepoData>> { /* ... */ }

// ❌ ruins inference for the other type params
useQuery<Array<RepoData>>({ queryKey, queryFn })
```

## Tune `staleTime` to match how fast the data changes

`staleTime` (default `0`) is the window during which data is served purely from cache with no refetch. The default is aggressive by design — refetching too often beats showing out-of-date data — but raise it for resources that change slowly to cut needless requests. It's the right knob for "fetch less often."

```ts
queryOptions({
  queryKey: ['exchangeRates'],
  queryFn: fetchRates,
  staleTime: 60 * 60 * 1000, // updates daily — an hour fresh is fine
})
```

Use `staleTime: Infinity` when you will invalidate the data yourself, and `staleTime: 'static'` for data that can't change while the app runs. `'static'` ignores `invalidateQueries` too, and blocks `refetchOnMount: 'always'` and similar.

## Prefer raising `staleTime` over disabling refetch triggers

A stale query refetches in the background on four triggers: key change, a new observer mounting, the tab becoming visible again, and network reconnect. These give great UX for free. If refetches feel too frequent, increase `staleTime` rather than switching the triggers off — you keep the nice behavior while controlling frequency.

```ts
// ✅ conservative but still resyncs when it matters
useQuery({ queryKey: ['repos'], queryFn: fetchRepos, staleTime: 30_000 })

// ⚠️ only when you truly want to opt out of a trigger
useQuery({
  queryKey: ['repos'],
  queryFn: fetchRepos,
  refetchOnWindowFocus: false,
  refetchOnMount: false,
  refetchOnReconnect: false,
})
```

Remember: refetch settings never affect *delivery* — cached data is always served instantly, fresh or not. `staleTime` only governs when the background resync happens.

## Use `skipToken` to wait for an input — never call `useQuery` conditionally

You can't wrap a hook in an `if`. Pass `skipToken` in place of the function until the input exists. It disables the query *and* narrows the type inside the function, which `enabled` can't do, so there is no need for `id!`.

```ts
const issueOptions = (id: number | undefined) =>
  queryOptions({
    queryKey: ['issues', id],
    queryFn: id === undefined ? skipToken : () => fetchIssue(id), // id is a number here
  })
```

A disabled query also ignores `invalidateQueries` and `refetchQueries`.

## Use `enabled` when the condition isn't about a missing input

`enabled` takes a boolean or a function of the query. Prefer it when there is no type to narrow, or when you start the query yourself: `refetch()` works with `enabled: false` but fails with `skipToken` ("Missing queryFn").

```ts
useQuery({ ...searchOptions(term), enabled: term.length >= 3 })
```

A permanently disabled query with a `refetch()` button gives up background updates, and `refetch` takes no parameters. Usually the input belongs in state and in the key.

## Don't treat "not loading" as "has data"

`pending` only means "no data in cache", not "fetching". A disabled query sits in `pending` + `idle` and an offline one in `pending` + `paused`, so `isLoading` is `false` in both while `data` is `undefined`. Check `data` or `isSuccess`.

```tsx
function IssueList({ term }: { term: string }) {
  const { data, error, isLoading } = useQuery({
    ...searchOptions(term),
    enabled: term !== '',
  })

  if (data) return <ul>{data.map((issue) => <li key={issue.id}>{issue.title}</li>)}</ul>
  if (error) return <p>Could not load issues: {error.message}</p>
  if (isLoading) return <p>Loading...</p> // pending AND fetching
  return <p>Enter a search term</p> // disabled
}
```

## Pick the loading flag for the kind of query

- **Can be disabled:** `isLoading`. `isPending` would show a spinner before the user has done anything.
- **Always enabled:** `isPending`, with `isPaused` to say "you are offline". `isLoading` is `false` while offline.
- **Background refetch:** `isFetching`. Reading it re-renders the component on every refetch.

## Consider conditional rendering instead of `enabled` for on-demand fetches

`enabled` isn't the only tool. Moving the whole query into a child component and conditionally rendering that component is plain React — it drops the `enabled` flag and the extra `isLoading`/`success` guards, and can read cleaner when the query is only meaningful once mounted.

```tsx
{search ? <IssueResults search={search} /> : <p>Please enter a search term</p>}
```

## Set `gcTime` for how long *inactive* data should linger, not when data expires

`gcTime` (default 5 minutes) starts counting only once a query has *no observers* — i.e. after every component using it unmounts. Active queries are never garbage-collected. It controls memory retention of unused entries, which is a different concern from `staleTime` (freshness of shown data).

```ts
queryOptions({
  queryKey: ['issues', search],
  queryFn: () => fetchIssues(search),
  staleTime: 5000, // how long data stays fresh (no refetch)
  gcTime: 3000,    // how long an unobserved entry survives before removal
})
```

Don't conflate the two: a short `gcTime` means returning to a previous search after the window elapsed shows a loading spinner again; `staleTime` only decides whether a still-cached entry refetches in the background.

## Use `refetchInterval` for polling data that must stay current regardless of triggers

When data must be periodically fresh (dashboards, live metrics), poll with `refetchInterval`. It ignores `staleTime`, and the timer resets whenever the data is updated for another reason.

```ts
useQuery({
  ...todoQueries.list('id'),
  refetchInterval: 5000,
})
```

- Polling pauses while the tab is hidden. Set `refetchIntervalInBackground: true` to continue.
- Several components can poll the same query without extra requests, because each result resets every timer. If their intervals differ, the shortest one wins.

## Use the function form of `refetchInterval` for conditional polling

To poll until a job completes, pass a function that inspects query state and returns `false` to stop. This avoids hammering an endpoint after the work it reports on has finished.

```ts
queryOptions({
  queryKey: ['totalAmount'],
  queryFn: fetchTotalAmount,
  refetchInterval: (query) => (query.state.data?.finished ? false : 3000),
})
```
