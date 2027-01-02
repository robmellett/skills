# Mutations & Optimistic Updates Best Practices

## Use `useMutation` for writes, never `useQuery`

Queries must be free of side effects because React Query runs them automatically and repeatedly. A mutation runs only when you call it, and isn't retried by default.

```tsx
function ChangeName({ id }: { id: string }) {
  const { mutate, isPending, error } = useUpdateUser()
  return (
    <form
      onSubmit={(event) => {
        event.preventDefault()
        const newName = new FormData(event.currentTarget).get('name')
        if (typeof newName === 'string') mutate({ id, newName })
      }}
    >
      <input name="name" aria-label="Name" />
      <button disabled={isPending}>Update</button>
      {error && <p>Could not save: {error.message}</p>}
    </form>
  )
}
```

## Type the `mutationFn` parameter explicitly

That is where `mutate` and every callback get their types. `mutate` takes one argument, so pass an object if you need more.

```ts
type UpdateUserInput = { id: string; newName: string }

function useUpdateUser() {
  return useMutation({
    mutationFn: (input: UpdateUserInput) => updateUser(input),
  })
}
```

## Use the current callback arguments, and take the client from `context`

Since 5.89 every callback gets a `context` with `client`, `meta` and `mutationKey` as its last argument, so a mutation doesn't need `useQueryClient`.

| Callback | Arguments |
| --- | --- |
| `onMutate` | `variables, context` |
| `onSuccess` | `data, variables, onMutateResult, context` |
| `onError` | `error, variables, onMutateResult, context` |
| `onSettled` | `data, error, variables, onMutateResult, context` |

What older code calls `context` (the value returned from `onMutate`) is now `onMutateResult`.

Keep `onMutate` above `onError` and `onSettled`. TypeScript infers the type of `onMutateResult` in that order, and the `mutation-property-order` rule checks it.

## Share a mutation with `mutationOptions`

Like `queryOptions`, it keeps the definition in one place with full inference. Give it a `mutationKey` if you need to find the mutation elsewhere with `useMutationState`, `useIsMutating` or `setMutationDefaults`.

```ts
const addTodoOptions = mutationOptions({
  mutationKey: ['todos', 'add'],
  mutationFn: (title: string) => addTodo(title),
  onSuccess: (_todo, _title, _onMutateResult, { client }) =>
    client.invalidateQueries({ queryKey: todoQueries.lists() }),
})

function useAddTodo() {
  return useMutation(addTodoOptions)
}
```

## Prefer `invalidateQueries` over manual `setQueryData` for correctness

Invalidation marks matching queries stale and refetches the ones in use, so the server works out the result. Manual cache writes re-implement server logic on the client (sorting, filtering, derived fields), and one entity often lives in many entries at once.

Use `setQueryData` when the response is the complete record, to save a request:

```ts
useMutation({
  mutationFn: (todo: Todo) => saveTodo(todo),
  onSuccess: (todo, _variables, _onMutateResult, { client }) => {
    client.setQueryData(todoQueries.detail(todo.id).queryKey, todo)
    return client.invalidateQueries({ queryKey: todoQueries.lists() })
  },
})
```

## Structure query keys generic → specific and lean on fuzzy matching

`invalidateQueries({ queryKey: ['todos', 'list'] })` invalidates every key that *starts with* that array, so one call clears all sort/filter variants. This only works if keys are ordered hierarchically from entity down to specifics.

```ts
// These are all invalidated by ['todos', 'list']:
['todos', 'list', { sort: 'id' }]
['todos', 'list', { sort: 'title' }]
// Untouched:
['todos', 'detail', '1']
['posts', 'list', { sort: 'date' }]
```

## Return the invalidation promise from `onSuccess`/`onSettled`

Returning the promise, as above, keeps the mutation `pending` until the refetch finishes, so the button doesn't re-enable before the fresh data has landed. Return a `Promise.all` for more than one.

## Refine invalidation with filters or a `predicate` when keys can't target cleanly

Beyond the key prefix you can filter by `type: 'active'`, `stale: true`, or a `predicate` for full control. Use `refetchType: 'all'` only when you deliberately want inactive queries to refetch immediately too (more consistency, more network).

```ts
queryClient.invalidateQueries({
  predicate: (query) => query.queryKey[1] === 'detail',
})
```

## Show an optimistic update from `variables` when it appears in one place

This is the simpler of the two approaches. Nothing is written to the cache, so there is nothing to roll back: the item disappears if the request fails.

```tsx
function Todos() {
  const { data } = useQuery(todoQueries.list('id'))
  const { mutate, isPending, variables } = useAddTodo()

  return (
    <>
      <ul>
        {data?.map((todo) => <li key={todo.id}>{todo.title}</li>)}
        {isPending && <li style={{ opacity: 0.5 }}>{variables}</li>}
      </ul>
      <button onClick={() => mutate('Write docs')}>Add</button>
    </>
  )
}
```

If the mutation is in another component, read its variables with `useMutationState`. It returns an array, because several can be running.

```ts
const pendingTitles = useMutationState({
  filters: { mutationKey: ['todos', 'add'], status: 'pending' },
  select: (mutation) => mutation.state.variables as string,
})
```

## Write to the cache when it appears in several places or can be repeated quickly

Do all five steps: **cancel → snapshot → write → roll back in `onError` → invalidate in `onSettled`.** Skipping one leaves a race or stale data.

```ts
function useToggleTodo() {
  const lists = { queryKey: todoQueries.lists() }

  return useMutation({
    mutationKey: ['todos', 'toggle'],
    mutationFn: ({ id, done }: Pick<Todo, 'id' | 'done'>) => patchTodo(id, { done }),

    onMutate: async ({ id, done }, { client }) => {
      await client.cancelQueries(lists) // 1. stop refetches that would overwrite it
      const snapshot = client.getQueriesData<Todo[]>(lists) // 2. keep a copy
      // 3. write to every cached list
      client.setQueriesData<Todo[]>(lists, (todos) =>
        todos?.map((todo) => (todo.id === id ? { ...todo, done } : todo)),
      )
      return { snapshot }
    },

    onError: (_error, _variables, onMutateResult, { client }) => {
      for (const [queryKey, todos] of onMutateResult?.snapshot ?? []) {
        client.setQueryData(queryKey, todos) // 4. put the copy back
      }
    },

    onSettled: async (_data, _error, _variables, _onMutateResult, { client }) => {
      // 5. check with the server, once the last toggle is done
      if (client.isMutating({ mutationKey: ['todos', 'toggle'] }) === 1) {
        await client.invalidateQueries({ queryKey: todoQueries.all() })
      }
    },
  })
}
```

- Send the value you want (`done: true`), not "toggle". A repeated toggle request gives the wrong result.
- The `isMutating` check prevents a refetch between two quick toggles, which would briefly show older state.
- If several mutations need these steps, move them into one typed helper.

## Update the cache immutably

React Query detects changes by reference. Mutating the old value in place leaves the reference unchanged, so components never re-render. Return a new object:

```ts
queryClient.setQueryData(todoQueries.detail(id).queryKey, (todo) =>
  todo ? { ...todo, title: 'Ship it' } : undefined,
)
```

The old value is `undefined` when nothing is cached, and returning `undefined` leaves it that way. A key from `queryOptions` types the value. With a plain array it is `unknown`.

## Choose `mutate` vs `mutateAsync` deliberately

Use `mutate` with callbacks by default — it never throws. Use `mutateAsync` only when you need to await the result or coordinate several mutations. It rejects on failure, so wrap it in `try/catch`.

```ts
try {
  const todo = await mutateAsync('Write docs')
  console.log(todo.id)
} catch (error) {
  reportError(error)
}
```

## Scope callbacks correctly: hook-level for cache, call-level for component effects

- **On `useMutation`**: run for every call, even if the component has unmounted. Put cache updates and invalidation here.
- **On `mutate`**: run only if the component is still mounted, and only for the latest call. Use them for the component, such as resetting a form or navigating.

```tsx
mutate('Write docs', { onSuccess: () => form.reset() })
```

## Use `scope` to run mutations one at a time

Mutations run in parallel by default, so two quick edits to one record can reach the server out of order. Mutations with the same `scope.id` wait their turn.

```ts
useMutation({
  mutationFn: (title: string) => patchTodo('1', { title }),
  scope: { id: 'todo-1' },
})
```
