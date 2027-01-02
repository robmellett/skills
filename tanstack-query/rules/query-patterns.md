# Query Patterns Best Practices

## Prefer parallel queries over waterfalls

Independent resources have no reason to wait on each other. Fetch them concurrently so the user sees data as soon as possible, rather than serializing requests into an artificial waterfall. Simply calling `useQuery` more than once triggers the fetches simultaneously.

```tsx
// Both start at once, and each can render as soon as it resolves.
const repos = useQuery(reposOptions())
const members = useQuery(membersOptions())
```

## Only create a dependent-query waterfall when data genuinely depends on prior data

A waterfall is unavoidable when one request needs a value from another (e.g. a movie returns a `directorId` you must then fetch). Gate the second query with `skipToken` until the input exists.

```tsx
const directorOptions = (id: string | undefined) =>
  queryOptions({
    queryKey: ['director', id],
    queryFn: id ? () => fetchDirector(id) : skipToken, // waits for the movie
  })

function useMovieWithDirector(title: string) {
  const movie = useQuery(movieOptions(title))
  const director = useQuery(directorOptions(movie.data?.directorId))
  return { movie, director }
}
```

It still costs two round trips. If you control the API, one endpoint that returns both is faster.

## Look for waterfalls between parent and child components

A child with its own query doesn't start fetching until the parent renders it. If the parent returns a spinner first, the requests run one after the other even though neither needs the other. Move the child's query up, or prefetch it in the parent or the route loader.

```tsx
function Article({ id }: { id: string }) {
  usePrefetchQuery(commentsOptions(id)) // starts now, not after the article loads
  const { data } = useQuery(articleOptions(id))
  if (!data) return <Spinner />
  return <Comments id={id} />
}
```

## Keep distinct entities in separate cache entries

Bundling two unrelated fetches into one `queryFn` (via `Promise.all`) couples them: they fetch and refetch together, error together, can't have independent `staleTime`, and — the worst part — get no request de-duplication or reuse elsewhere in the app. Cache each entity under its own `queryKey` so it can be shared and invalidated independently.

```tsx
// Anti-pattern: one key for two entities — no dedup, coupled error/refetch.
queryOptions({
  queryKey: ['reposAndMembers'],
  queryFn: () => Promise.all([fetchRepos(), fetchMembers()]),
})
```

Only reach for the combined single-query form when you deliberately want one unified loading/error/data state and accept the loss of flexibility.

## Use `useQueries` for a dynamic number of parallel queries

When the number of queries depends on data (e.g. issues for every repo), map inputs to a `queries` array. Each result is cached under its own key. Pass `[]` while the input is loading, and use `combine` to derive one value from the results.

```tsx
function useIssueCount(repos: Repo[] = []) {
  return useQueries({
    queries: repos.map((repo) => issuesOptions(repo.name)),
    combine: (results) => ({
      total: results.reduce((sum, { data }) => sum + (data?.length ?? 0), 0),
      isPending: results.some((result) => result.isPending),
    }),
  })
}
```

Build the entries with `queryOptions`. An inline `select` on an inline entry can't infer its `data` argument and gets `unknown`.

## Use the helper, not a plain object, for shared options

A misspelled `staleTime` on a plain object is silently ignored. `queryOptions` checks it, and its `queryKey` carries the data type, so cache reads and writes are typed without a generic.

```ts
const postOptions = (path: string) =>
  queryOptions({
    queryKey: ['posts', path],
    queryFn: () => fetchPost(path),
    staleTime: 5000,
  })

const post = queryClient.getQueryData(postOptions('intro').queryKey) // Post | undefined
```

Use `infiniteQueryOptions` and `mutationOptions` for the other two kinds.

## Prefetch on intent with `queryClient.query()`

When a user signals interest (hover, focus), warm the cache so the data is ready on navigation. `query()` returns cached data if it is still fresh and fetches otherwise, so give it a `staleTime` or every hover sends a request.

```tsx
import { noop, useQueryClient } from '@tanstack/react-query'

function PostLink({ path, title }: { path: string; title: string }) {
  const queryClient = useQueryClient()
  const prefetch = () => {
    void queryClient.query({ ...postOptions(path), staleTime: 60_000 }).catch(noop)
  }

  return <a href={path} onMouseEnter={prefetch} onFocus={prefetch}>{title}</a>
}
```

- `query()` throws on failure and doesn't retry by default. `.catch(noop)` is right for a prefetch, because `useQuery` tries again on mount.
- In a route loader, `await` critical data without `noop` so the router's error handling sees the failure. Add `staleTime: 'static'` to use whatever is cached instead of blocking on a refetch.
- For infinite queries use `queryClient.infiniteQuery({ ...options, pages: 3 }).catch(noop)`.
- Prefetch on a real signal. Prefetching everything the user *might* need overfetches.

These are **deprecated since 5.102** and will be removed in the next major version. Keep using them only where the installed version is older.

| Deprecated | Replacement |
| --- | --- |
| `prefetchQuery(options)` | `query(options).catch(noop)` |
| `fetchQuery(options)` | `query(options)` |
| `ensureQueryData(options)` | `query({ ...options, staleTime: 'static' })` |
| `prefetchInfiniteQuery`, `fetchInfiniteQuery`, `ensureInfiniteQueryData` | `infiniteQuery(...)` in the same way |

## Never destructure the QueryClient

`QueryClient` is a class; pulling methods off it loses the `this` binding. Get it from `useQueryClient` and call methods on the instance.

```ts
const queryClient = useQueryClient()          // ✅
const { query } = useQueryClient()            // ❌ broken `this`
```

## Use `initialData` only when you have the complete, real record

`initialData` is written into the cache and treated as genuine data, fetched just now. If you seed a partial record, the missing fields stay missing until it goes stale. When the seed comes from another query, pass `initialDataUpdatedAt` so `staleTime` counts from when it was really fetched.

```tsx
// Only valid because a list entry IS a complete post.
useQuery({
  ...postOptions(path),
  initialData: () =>
    queryClient.getQueryData(postListOptions.queryKey)?.find((post) => post.path === path),
  initialDataUpdatedAt: () =>
    queryClient.getQueryState(postListOptions.queryKey)?.dataUpdatedAt,
})
```

## Use `placeholderData` for partial or temporary stand-in data

Unlike `initialData`, `placeholderData` is **not** persisted to the cache — the `queryFn` still runs and the real data replaces it when it arrives. This is the right tool for showing a partial preview (e.g. title while the body loads). Branch UI on the `isPlaceholderData` flag to show a loading indicator over the placeholder.

```tsx
function usePost(path: string) {
  const queryClient = useQueryClient()
  return useQuery({
    ...postOptions(path),
    placeholderData: () =>
      queryClient.getQueryData(postListOptions.queryKey)?.find((post) => post.path === path),
  })
}
```

For TypeScript, model partial fields as optional (`body_markdown?: string`) so the placeholder shape conforms to the `queryFn` return type.

## Paginate by putting the page in the queryKey and keep the previous page visible

Include pagination params in the `queryKey` so each page caches separately and back/forward navigation is instant. In v5, pass `placeholderData: keepPreviousData` (imported from the package) — this replaces v4's `keepPreviousData: true` boolean. The previous page stays on screen while the next loads, avoiding a jarring layout shift.

```tsx
const reposOptions = (sort: string, page: number) =>
  queryOptions({
    queryKey: ['repos', { sort, page }],
    queryFn: () => fetchRepos(sort, page),
    staleTime: 10_000,
  })

const { data, isPlaceholderData } = useQuery({
  ...reposOptions(sort, page),
  placeholderData: keepPreviousData,
})
```

`placeholderData` also accepts a function receiving the previous data (`(previousData) => previousData`) if you need custom logic; `keepPreviousData` is the idiomatic shorthand.

## Drive pagination controls off `isPlaceholderData` and page-size heuristics

Disable navigation while a new page is in flight using `isPlaceholderData`, and dim the stale list for feedback. Use the API's total or "has more" flag if there is one. Otherwise infer the end by checking whether a full page (`PAGE_SIZE` items) came back. Avoid magic numbers — export the page size as a constant shared by the fetcher and the UI.

```tsx
<ul style={{ opacity: isPlaceholderData ? 0.5 : 1 }}>{/* ... */}</ul>
<button disabled={isPlaceholderData || page === 1} onClick={() => setPage((p) => p - 1)}>
  Previous
</button>
<button
  disabled={isPlaceholderData || (data?.length ?? 0) < PAGE_SIZE}
  onClick={() => setPage((p) => p + 1)}
>
  Next
</button>
```

Prefetch the next page in an effect with `queryClient.query()` so "Next" resolves instantly.

## Use `useInfiniteQuery` for append-style lists, never a growing `useQuery`

`useQuery` only holds data for its current key, which fights against lists that must accumulate. `useInfiniteQuery` keeps one cache entry and appends pages to it. In v5 it **requires** `initialPageParam`. Return `undefined` or `null` from `getNextPageParam` when there are no more pages.

```tsx
const feedOptions = infiniteQueryOptions({
  queryKey: ['posts', 'feed'],
  queryFn: ({ pageParam, signal }) => fetchPostPage(pageParam, signal),
  initialPageParam: 0,
  getNextPageParam: (lastPage) => lastPage.nextCursor,
})
```

- For numbered pages, use `(lastPage, _allPages, lastPageParam) => lastPage.posts.length === 0 ? undefined : lastPageParam + 1`.
- Keep `queryFn` above `getPreviousPageParam` and `getNextPageParam`. TypeScript infers the page type in that order, and the `infinite-query-property-order` rule checks it.
- Give it a key that no `useQuery` uses. The data has a different shape.

## Read infinite data from `data.pages` and drive the UI off the hook's flags

The data is `{ pages, pageParams }`, one entry per page. Flatten it for rendering. Gate `fetchNextPage` on `isFetching`, not only `isFetchingNextPage`: an entry has one fetch at a time, so loading a page during a background refetch cancels the refetch.

```tsx
const { data, fetchNextPage, hasNextPage, isFetching, isFetchingNextPage } =
  useInfiniteQuery(feedOptions)
const posts = data?.pages.flatMap((page) => page.posts) ?? []

<button onClick={() => void fetchNextPage()} disabled={!hasNextPage || isFetching}>
  {isFetchingNextPage ? 'Loading...' : 'More'}
</button>
```

For infinite scroll, call `fetchNextPage` from an `IntersectionObserver` on an element at the end of the list, with the same check. Add `getPreviousPageParam` for bidirectional lists such as message threads.

## Cap infinite caches with `maxPages`

A refetch loads every page again, one after another from the first, so that no record is duplicated or skipped. With many pages this is slow. `maxPages` limits how many are kept. Set `getPreviousPageParam` as well, so the user can scroll back to pages that were dropped.

```tsx
infiniteQueryOptions({
  queryKey: ['posts', 'feed'],
  queryFn: ({ pageParam, signal }) => fetchPostPage(pageParam, signal),
  initialPageParam: 0,
  getPreviousPageParam: (firstPage) => firstPage.previousCursor,
  getNextPageParam: (lastPage) => lastPage.nextCursor,
  maxPages: 3,
})
```
