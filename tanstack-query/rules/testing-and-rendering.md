# Testing & Rendering Best Practices

## Test each component with a fresh QueryClient per test

A shared client leaks cache and observers between tests, causing order-dependent flakiness. Create the client inside a render helper so every test (and every `render`) gets an isolated cache.

```tsx
function renderWithClient(ui: React.ReactElement) {
  const queryClient = new QueryClient({
    defaultOptions: { queries: { retry: false } },
  })
  return render(
    <QueryClientProvider client={queryClient}>{ui}</QueryClientProvider>
  )
}
```

**Anti-pattern:** a single module-level `const queryClient = new QueryClient()` reused across the whole test file.

## Turn off retries in tests

The default 3 retries with backoff makes error-path tests wait seconds for a failure that will never succeed, and makes them slow and flaky. Disable retries on the test client's `defaultOptions`.

```ts
new QueryClient({ defaultOptions: { queries: { retry: false } } })
```

Set it as a default (not per-`useQuery`) so it applies everywhere, and remember `defaultOptions` are ignored wherever a call site overrides the same option.

## Test the component, not the hook in isolation

Hooks like `usePosts` are implementation details; users interact with rendered UI. Testing the component that consumes the hook (with the network mocked) exercises the real loading/success/error behavior your users see.

```tsx
test('shows posts', async () => {
  const { findByRole } = renderWithClient(<Blog />)
  expect(await findByRole('link', { name: '1st Post' })).toBeInTheDocument()
})
```

## Read the client from context, never import the production one

`useQueryClient()` resolves to the nearest provider, so a test provider transparently swaps in the test client. Importing a shared production `QueryClient` singleton directly into components makes it impossible to inject a test client.

```ts
const queryClient = useQueryClient() // resolves the test client under test
```

## Mock the network with MSW, not by mocking useQuery

Intercepting at the network layer keeps the real caching, invalidation and retries under test. Mocking `useQuery` means hand-building a brittle, partial result.

```ts
import { http, HttpResponse } from 'msw/http' // from 'msw' before MSW 3
import { setupServer } from 'msw/node'

const server = setupServer(
  http.get('*/api/articles', () => HttpResponse.json([{ id: 1, title: '1st Post' }])),
)

beforeAll(() => server.listen({ onUnhandledFrame: 'error' })) // onUnhandledRequest before MSW 3
afterEach(() => server.resetHandlers())
afterAll(() => server.close())
```

## Override handlers per test, and keep state in the fake server

`server.use(...)` adds a handler that `resetHandlers()` removes afterwards, so one test can return a 500 without affecting the others.

```ts
server.use(http.get('*/api/articles', () => new HttpResponse(null, { status: 500 })))
```

To test a mutation and its invalidation, let the handlers share state. A handler that always returns the same list makes invalidation look broken, because the refetch returns the old data.

```ts
let todos: Todo[] = []

server.use(
  http.get('*/api/todos', () => HttpResponse.json(todos)),
  http.post<never, { title: string }>('*/api/todos', async ({ request }) => {
    const { title } = await request.json()
    const todo = { id: String(todos.length + 1), title, done: false }
    todos = [...todos, todo]
    return HttpResponse.json(todo, { status: 201 })
  }),
)
```

## Seed the cache for data sources you can't mock over the network

For async browser APIs (e.g. `navigator.mediaDevices`) there's no request to intercept. Pre-populate the cache with `setQueryData` before rendering and set a high `staleTime` so no refetch fires and the `queryFn` never runs.

```ts
const queryClient = new QueryClient({
  defaultOptions: { queries: { retry: false, staleTime: Infinity } },
})
queryClient.setQueryData(['mediaDevices'], [{ deviceId: 'id1' }, { deviceId: 'id2' }])
```

Trade-off: because the cache is warm, the query never enters `pending`, so you cannot assert a loading state — and a broken `queryFn` won't be caught.

## Use `findBy*` to await async query results

Query resolution is asynchronous, so synchronous `getBy*` queries run before data arrives and fail. `findBy*` returns a promise that retries until the element appears (or times out), which is the assertion equivalent of `waitFor`.

```ts
expect(await screen.findByRole('heading', { name: '1st Post' })).toBeInTheDocument()
```

## Reach for `useSuspenseQuery` when a Suspense/error boundary owns the states

With `useSuspenseQuery`, `data` is guaranteed defined at render time and errors are thrown to the nearest error boundary, so the component carries no loading/error branches. This lifts loading UI to a higher-level, reusable boundary instead of coupling it to each component.

```tsx
function Repo({ name }: { name: string }) {
  const { data } = useSuspenseQuery(repoDataQuery(name)) // data is defined, typed non-nullable
  return <h1>{data.name}</h1>
}

<AppErrorBoundary>
  <Suspense fallback={<Loading />}>
    <Repo name="tanstack/query" />
  </Suspense>
</AppErrorBoundary>
```

**Anti-pattern:** keeping an `if (isPending)` / `if (status === 'pending')` branch inside a `useSuspenseQuery` component — it's dead code, and there is no `isPending`-style guard to write.

## One suspense query per component, or batch with `useSuspenseQueries`

A component suspends as a whole the moment it requests one resource, so two sequential `useSuspenseQuery` calls in the same component run as a waterfall (suspend, resume, suspend again). Split into separate components under the boundary, or fetch them in parallel with `useSuspenseQueries`.

```tsx
const [repo, table] = useSuspenseQueries({
  queries: [repoDataQuery('tanstack/query'), repoDataQuery('tanstack/table')],
})
```

## Don't reach for `enabled` or `placeholderData` under Suspense

`useSuspenseQuery` supports neither, by design: `enabled` would break the guarantee that `data` is always present, and `placeholderData` is redundant when the boundary's `fallback` already covers the wait. `skipToken` isn't allowed either, and cancellation through `signal` doesn't work. Dependent queries "just work" because same-component suspense queries run in series.

```tsx
// dependent data: no `enabled` needed — the second call suspends until the first resolves
const { data: movie } = useSuspenseQuery(movieQuery(title))
const { data: director } = useSuspenseQuery(directorQuery(movie.directorId))
```

## Keep previous page visible with `useTransition`, not `placeholderData`

Since Suspense drops `placeholderData`, wrap the state update that triggers a new fetch in `startTransition`. React then keeps the old content mounted (instead of unmounting to show the fallback) until the new data is ready, and `isPending` gives you the "stale" flag.

```tsx
const { data } = useSuspenseQuery(reposOptions(sort, page))
const [isPending, startTransition] = useTransition()

<ul style={{ opacity: isPending ? 0.5 : 1 }}>{/* rows */}</ul>
<button
  disabled={isPending || page === 1}
  onClick={() => startTransition(() => setPage((p) => p - 1))}
>
  Previous
</button>
```

## Prefetch above the boundary to render-as-you-fetch, not fetch-on-render

Firing the request only when the component renders creates a request waterfall. Kick off the fetch as early as possible — a route loader, an event handler, a server component, or `usePrefetchQuery` above the suspense boundary in a client-only app.

```tsx
function App() {
  usePrefetchQuery(repoDataQuery('tanstack/query'))
  return (
    <Suspense fallback={<p>...</p>}>
      <RepoData name="tanstack/query" />
    </Suspense>
  )
}
```

Share one query-options factory (e.g. `repoDataQuery(name)`) between the prefetch and the `useSuspenseQuery` so keys and `queryFn` can't drift apart.

## First decide whether a Server Components app needs React Query

The docs suggest starting with the data fetching your framework provides, and adding React Query when you need something it does better: polling, refetching, infinite lists or optimistic updates.

## Create one client per request on the server, and one in the browser

A client shared between requests leaks one user's data to another. In the browser, keep a single client outside React: if a component suspends during the first render with no boundary in between, React throws away a client held in `useState` or a ref.

```ts
// app/get-query-client.ts
import { defaultShouldDehydrateQuery, environmentManager, QueryClient } from '@tanstack/react-query'

function makeQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: { staleTime: 60_000 }, // above 0, or the browser refetches on load
      dehydrate: {
        // also send queries that are still loading, for streaming
        shouldDehydrateQuery: (query) =>
          defaultShouldDehydrateQuery(query) || query.state.status === 'pending',
        // Next.js detects dynamic pages through errors, and redacts them itself
        shouldRedactErrors: () => false,
      },
    },
  })
}

let browserClient: QueryClient | undefined

export function getQueryClient() {
  if (environmentManager.isServer()) return makeQueryClient()
  browserClient ??= makeQueryClient()
  return browserClient
}
```

```tsx
// app/providers.tsx
'use client'

export function Providers({ children }: { children: ReactNode }) {
  return <QueryClientProvider client={getQueryClient()}>{children}</QueryClientProvider>
}
```

- `environmentManager` was added in 5.91. It replaces the deprecated `isServer` constant.
- Leave `gcTime` alone on the server, where it defaults to `Infinity`. A finite value, including one in shared `defaultOptions`, starts a timer per query that keeps the whole request in memory. Use `gcTime: environmentManager.isServer() ? Infinity : DAY` if the browser needs its own.

## Prefetch on the server and hand off with `dehydrate` + `HydrationBoundary`

```tsx
// app/page.tsx (Server Component)
export default async function Page() {
  const queryClient = getQueryClient()
  await queryClient.query(repoOptions).catch(noop)

  return (
    <HydrationBoundary state={dehydrate(queryClient)}>
      <RepoDetails />
    </HydrationBoundary>
  )
}
```

- `.catch(noop)` lets the browser retry a failed query. Leave it out, and handle the error, when the page should be a 404 or a 500.
- Treat Server Components as a place to prefetch. If one renders the result of `query()`, it won't change when the browser refetches, and the page shows two different values.
- Fetch in the `queryFn` from an API route, not a Server Action. Actions run one at a time. They are fine for mutations.

## Prefer hydration over `initialData` for dynamically rendered pages

`initialData` only seeds a cache entry the first time it's created, so on dynamically rendered requests a changed prop won't update an existing entry (same trap as `useState(initialValue)`). Reserve `initialData` for statically generated pages; use `dehydrate`/`HydrationBoundary` when the server renders per request.

```tsx
// fine for SSG only:
useQuery({ ...repoOptions, initialData })
```

## Stream by not awaiting the prefetch, then suspend per section

Awaiting holds back the whole page until the data arrives. Start the query without `await`, read it with `useSuspenseQuery` inside its own `Suspense`, and the rest of the page is sent immediately. This needs the `shouldDehydrateQuery` option above.

```tsx
export default function Page() {
  const queryClient = getQueryClient()
  void queryClient.query(repoOptions).catch(noop) // not awaited

  return (
    <main>
      <Navbar />
      <HydrationBoundary state={dehydrate(queryClient)}>
        <Suspense fallback={<RepoSkeleton />}>
          <RepoDetails />
        </Suspense>
      </HydrationBoundary>
    </main>
  )
}
```

The browser picks up the server's promise instead of fetching again. With `useQuery` in place of `useSuspenseQuery` that still works, but the content isn't server rendered. If you also persist the cache, keep `defaultShouldDehydrateQuery` in the persister's options so promises aren't saved.

## Prefer prefetching over the experimental streamed-hydration plugin

`ReactQueryStreamedHydration` from `@tanstack/react-query-next-experimental` streams `useSuspenseQuery` results with no prefetch or `HydrationBoundary`. The docs recommend prefetching instead, because without it later page navigations get the full request waterfall back.

## Push realtime WebSocket messages into the cache instead of polling

Polling and `staleTime` are guesses about freshness; a WebSocket tells you exactly when data changed. Have the server send the key of what changed and invalidate it, or write the record with `setQueryData` when the message contains all of it.

```tsx
const messageSchema = z.object({ queryKey: z.array(z.unknown()).min(1) })

function useLiveUpdates(socket: WebSocket) {
  const queryClient = useQueryClient()

  useEffect(() => {
    const onMessage = (event: MessageEvent<string>) => {
      const message = messageSchema.safeParse(JSON.parse(event.data))
      if (!message.success) return
      void queryClient.invalidateQueries({ queryKey: message.data.queryKey })
    }

    socket.addEventListener('message', onMessage)
    return () => socket.removeEventListener('message', onMessage)
  }, [queryClient, socket])
}
```

Validate the message. `JSON.parse` returns `any`, and a missing or empty key invalidates every query.

## Set `staleTime: Infinity` when the socket is the sole source of truth

If the socket covers every change, background refetching is redundant. Invalidate those queries when the socket reconnects, because messages sent in between are lost.
