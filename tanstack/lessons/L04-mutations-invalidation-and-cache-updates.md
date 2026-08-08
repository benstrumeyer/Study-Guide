# Mutations, Invalidation, and Targeted Cache Updates
> **Two separate concerns**: the server round-trip and the cache reconciliation — master each independently.

**Tier:** Novice  ·  **Lesson handle:** Implement create/update/delete mutations that invalidate the right slice of the cache by partial key match, then convert one of them to a direct `setQueryData` patch and articulate the tradeoff.

---

## Intuition

Picture a whiteboard in the team kitchen. Every morning the office manager erases it and writes today's meeting schedule. During the day, anyone can walk up and read it. Now imagine you just booked a new meeting. You have two choices:

1. **Erase the whole board and write "check the calendar app."** The next person who walks by will go to the canonical source and see fresh data. Slightly slower for them, but guaranteed correct.
2. **Walk up and personally add your meeting to the board in the right slot.** Instant. But if your handwriting is wrong, or you put it in the wrong slot, the board lies until someone erases it.

That is the core tradeoff between `invalidateQueries` and `setQueryData`. Both are legitimate. Both are tools you reach for deliberately.

TanStack Query treats mutations and cache reconciliation as two completely separate concerns, and that separation is the lesson. `useMutation` handles the async server round-trip — the POST, PUT, or DELETE that changes reality on the server. What happens to the local cache *after* that is a policy decision you own. TanStack gives you two weapons: blow away the relevant cache entries and let them refetch (invalidation), or write the server response directly into the cache (surgical patch).

The key insight is that these two weapons operate on *keys*, and your keys are hierarchical arrays you designed in L02. That design pays off here: `['todos']` as a partial prefix matches `['todos', { status: 'active' }]`, `['todos', 42]`, and any other key that starts with `todos`. One invalidation call, every affected view refreshed.

---

## What's actually happening

### The useMutation lifecycle

`useMutation` is a hook that wraps a single async function — your mutation function — and tracks it through a state machine with four possible statuses: `idle`, `pending`, `success`, and `error`.

```
idle → (call mutate) → pending → success
                              ↘ error
       (call reset)  ← ──────────┘
```

```mermaid
stateDiagram-v2
  [*] --> idle
  idle --> pending: mutate called
  pending --> success: mutationFn resolves
  pending --> error: mutationFn rejects
  success --> idle: reset called
  error --> idle: reset called
```

*`reset()` is the only way back to `idle` — a settled mutation otherwise stays in `success` or `error` until the component calls `mutate` again.*

The hook returns `{ mutate, mutateAsync, status, isPending, isSuccess, isError, data, error, variables, reset }`.

- **`mutate(variables)`** fires the mutation function and is fire-and-forget from the call site. Errors are caught internally and surfaced via `isError`/`error`.
- **`mutateAsync(variables)`** returns a promise so you can `await` it and handle the result inline. Uncaught rejections become unhandled promise rejections, so wrap it in `try/catch`.
- **`variables`** — critically — is the *input* you passed to `mutate`. It is available in all lifecycle callbacks, even before the server responds. This is how optimistic updates (L05) know what was sent.

#### Lifecycle callbacks

```ts
useMutation({
  mutationFn: createTodo,
  onSuccess: (data, variables, context) => { /* server response, input, context */ },
  onError:   (error, variables, context) => { /* ... */ },
  onSettled: (data, error, variables, context) => { /* always fires */ },
})
```

`onSettled` is your `finally` block. Use it when you want to invalidate regardless of success or failure — for example, to ensure the UI syncs even if the server returned a 422 that you handled.

You can also pass per-call callbacks to `mutate` itself:

```ts
mutate(newTodo, {
  onSuccess: (data) => toast.success('Created!'),
  onError:   (err)  => toast.error(err.message),
})
```

When you do this, *both* sets of callbacks fire: the ones on `useMutation` first, then the ones on `mutate`. This matters — do not invalidate in the `useMutation`-level callback and also navigate away in the `mutate`-level callback without understanding order.

**Important:** Per-call callbacks attached to `mutate` (not `mutateAsync`) will *not* run if the component unmounts before the mutation settles. Put side-effects that must survive unmount (like cache invalidation) on the `useMutation`-level callbacks, not on the `mutate` call-site callbacks.

---

### invalidateQueries — the default sync strategy

When you call `queryClient.invalidateQueries({ queryKey: ['todos'] })`, TanStack does two things atomically:

1. Marks every query whose key starts with `['todos']` as **stale** (regardless of their configured `staleTime`).
2. For every such query that currently has an active observer (i.e., a mounted component is subscribed to it), schedules an immediate background refetch.

Queries that are stale but have no active observers are not refetched — they sit stale in cache and will refetch the next time something subscribes to them. This is efficient: if the user has navigated away from the todos list, there is nothing to refetch yet.

#### How key matching works

TanStack Query uses **prefix matching** by default. The filter `{ queryKey: ['todos'] }` matches any cached query whose key array *starts with* `'todos'`:

| Cached key | Matched? |
|---|---|
| `['todos']` | Yes |
| `['todos', { status: 'done' }]` | Yes |
| `['todos', 42]` | Yes |
| `['todos', 42, 'comments']` | Yes |
| `['users']` | No |
| `['todosExtra']` | No — it's a string comparison on array elements, not substring |

To match *only* the exact key, pass `exact: true`:

```ts
queryClient.invalidateQueries({ queryKey: ['todos'], exact: true })
// invalidates ['todos'] only — NOT ['todos', 42]
```

To use custom logic, pass a `predicate` function that receives a `Query` instance and returns `boolean`:

```ts
queryClient.invalidateQueries({
  predicate: (query) =>
    query.queryKey[0] === 'todos' && query.state.dataUpdatedAt < someTimestamp,
})
```

The `predicate` is the escape hatch. Use it when prefix matching and `exact` are both too blunt. Overusing predicates is a smell that your key structure may need rethinking.

#### Query filters more broadly

`invalidateQueries` accepts a **QueryFilter** object, which can contain:

- `queryKey` — key-based prefix (or exact) matching
- `exact` — boolean, defaults to `false`
- `type` — `'active'`, `'inactive'`, or `'all'` (default `'all'`) — filters by observer presence
- `stale` — `true` | `false` — filters by staleness
- `predicate` — custom function

These filters are also used by `removeQueries`, `cancelQueries`, `refetchQueries`, and `resetQueries`. Learn the filter shape once; it applies everywhere.

```ts
// A concrete QueryFilter, as passed to invalidateQueries
{
  queryKey: ['todos'],
  exact: false,
  type: 'active',
  stale: undefined,
}
```

---

### setQueryData — the surgical write

`queryClient.setQueryData(queryKey, updater)` writes directly into the cache without making a network request. It is synchronous — the component re-renders immediately.

The updater can be either a value or a function:

```ts
// Value form — replaces entirely
queryClient.setQueryData(['todos', 42], newTodo)

// Function form — derive from old data (prefer this)
queryClient.setQueryData(['todos', 42], (old) => ({
  ...old,
  ...updatedFields,
}))
```

The function form is safer because it handles the case where there is no existing cache entry: `old` is `undefined` in that case, and you can choose to bail out by returning `undefined` (which skips the write and does not create a cache entry).

`setQueryData` only targets *exact* keys — there is no prefix matching. If you need to update multiple cache entries, call it multiple times or use `setQueriesData` with a filter.

```ts
// Update every todos list in cache (rare, but available)
queryClient.setQueriesData({ queryKey: ['todos'] }, (old) => {
  if (!old) return old
  return old.map((t) => (t.id === updatedTodo.id ? updatedTodo : t))
})
```

---

### The read-vs-write distinction

Queries (`useQuery`) are reads: they declare a dependency on a cache key and re-render when that key's data changes. They never push data.

Mutations (`useMutation`) are writes: they change server state. They have no `queryKey` of their own — they are not in the cache. Their result can be *injected* into the cache via `setQueryData`, or the cache can be *invalidated* to go fetch the truth from the server.

This asymmetry is intentional. It means you can fire ten mutations in a row and then do one invalidation that resyncs everything. Or you can do surgical `setQueryData` updates for each mutation to keep the UI snappy. The choice is yours; TanStack imposes neither.

---

## The workflow (copy this)

Follow this sequence every time you wire up a mutation:

1. **Write the mutation function** — a plain async function that calls your API and returns the server response. Keep it outside the component.

2. **Decide the invalidation scope** — look at your query key structure and identify the *narrowest prefix* that covers all affected views. If a create-todo should refresh all todo lists (filtered or not), that prefix is `['todos']`. If it should only refresh one user's todos, it might be `['todos', userId]`.

3. **Wire `useMutation` with `onSuccess`** — call `queryClient.invalidateQueries` in `onSuccess` (or `onSettled` if you want to sync even on failure).

4. **Test the invalidation in Devtools** — open the TanStack Query Devtools, fire the mutation, and watch which keys flip from "fresh" to "stale" and then refetch. Confirm it is exactly the set you intended — no more, no less.

5. **Decide if invalidation is fast enough** — if the round-trip causes perceptible lag and the server response contains everything you need, convert to `setQueryData`. If the server only returns `{ id, success: true }` and not the full updated object, stick with invalidation.

6. **If converting to `setQueryData`**: use the function form, handle the `undefined` case, and make sure the data shape exactly matches what `useQuery` expects for that key. Add a comment explaining why you chose surgical write over invalidation.

---

## Produce the artifact

Below is a complete, runnable skeleton. Your job is to fill in the `// TODO` sections and then convert the `updateTodo` mutation from invalidation to a `setQueryData` patch.

```tsx
// api/todos.ts
export type Todo = {
  id: number
  title: string
  completed: boolean
  userId: number
}

export const fetchTodos = async (userId: number): Promise<Todo[]> => {
  const res = await fetch(`/api/users/${userId}/todos`)
  if (!res.ok) throw new Error('Failed to fetch todos')
  return res.json()
}

export const fetchTodo = async (id: number): Promise<Todo> => {
  const res = await fetch(`/api/todos/${id}`)
  if (!res.ok) throw new Error('Failed to fetch todo')
  return res.json()
}

export const createTodo = async (payload: Omit<Todo, 'id'>): Promise<Todo> => {
  const res = await fetch('/api/todos', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(payload),
  })
  if (!res.ok) throw new Error('Failed to create todo')
  return res.json() // server returns the new todo with its id
}

export const updateTodo = async (todo: Todo): Promise<Todo> => {
  const res = await fetch(`/api/todos/${todo.id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(todo),
  })
  if (!res.ok) throw new Error('Failed to update todo')
  return res.json() // server returns the full updated todo
}

export const deleteTodo = async (id: number): Promise<void> => {
  const res = await fetch(`/api/todos/${id}`, { method: 'DELETE' })
  if (!res.ok) throw new Error('Failed to delete todo')
}
```

```tsx
// hooks/useTodoMutations.ts
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { createTodo, updateTodo, deleteTodo, type Todo } from '../api/todos'

// Key factory — same one from L02
export const todoKeys = {
  all:    ()                 => ['todos']             as const,
  byUser: (userId: number)   => ['todos', userId]     as const,
  detail: (id: number)       => ['todos', 'detail', id] as const,
}

// ─── CREATE ──────────────────────────────────────────────────────────────────
export function useCreateTodo(userId: number) {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: createTodo,
    onSuccess: () => {
      // TODO: invalidate ALL todo queries for this user
      // Hint: use todoKeys.byUser(userId) as the prefix
      queryClient.invalidateQueries({
        queryKey: todoKeys.byUser(userId),
      })
    },
  })
}

// ─── UPDATE (invalidation version — you will convert this) ───────────────────
export function useUpdateTodo() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: updateTodo,
    onSuccess: (updatedTodo) => {
      // TODO: invalidate the detail key for this specific todo
      // AND invalidate all list queries (the server may have reordered/filtered)
      queryClient.invalidateQueries({
        queryKey: todoKeys.detail(updatedTodo.id),
      })
      queryClient.invalidateQueries({
        queryKey: todoKeys.all(),
      })
    },
  })
}

// ─── UPDATE (setQueryData version — convert the above to this) ────────────────
export function useUpdateTodoSurgical() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: updateTodo,
    onSuccess: (updatedTodo) => {
      // Surgical: write the detail entry directly — no network round-trip
      queryClient.setQueryData(
        todoKeys.detail(updatedTodo.id),
        updatedTodo,          // value form is fine when server returns the full object
      )

      // Still invalidate the list queries — the list might filter/sort differently
      // and we don't have full list state here to patch it safely
      queryClient.invalidateQueries({
        queryKey: todoKeys.all(),
      })
    },
  })
}

// ─── DELETE ───────────────────────────────────────────────────────────────────
export function useDeleteTodo(userId: number) {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: deleteTodo,
    onSettled: () => {
      // onSettled instead of onSuccess: if the DELETE returned 404 (already gone),
      // we still want the list to sync — treat any final state as a trigger to refresh
      queryClient.invalidateQueries({
        queryKey: todoKeys.byUser(userId),
      })
    },
  })
}
```

```tsx
// components/TodoList.tsx
import { useQuery } from '@tanstack/react-query'
import { fetchTodos } from '../api/todos'
import {
  todoKeys,
  useCreateTodo,
  useUpdateTodoSurgical,
  useDeleteTodo,
} from '../hooks/useTodoMutations'

export function TodoList({ userId }: { userId: number }) {
  const { data: todos, isPending } = useQuery({
    queryKey: todoKeys.byUser(userId),
    queryFn:  () => fetchTodos(userId),
  })

  const createMutation = useCreateTodo(userId)
  const updateMutation = useUpdateTodoSurgical()
  const deleteMutation = useDeleteTodo(userId)

  if (isPending) return <p>Loading…</p>

  return (
    <ul>
      {todos?.map((todo) => (
        <li key={todo.id}>
          <input
            type="checkbox"
            checked={todo.completed}
            onChange={() =>
              updateMutation.mutate({ ...todo, completed: !todo.completed })
            }
          />
          {todo.title}
          <button
            onClick={() => deleteMutation.mutate(todo.id)}
            disabled={deleteMutation.isPending}
          >
            Delete
          </button>
        </li>
      ))}
      <li>
        <button
          onClick={() =>
            createMutation.mutate({
              title: 'New todo',
              completed: false,
              userId,
            })
          }
          disabled={createMutation.isPending}
        >
          {createMutation.isPending ? 'Creating…' : 'Add todo'}
        </button>
      </li>
    </ul>
  )
}
```

**What to observe in Devtools after each mutation fires:**

- After create: `['todos', userId]` turns stale and then refetches. The new todo appears.
- After update (surgical): `['todos', 'detail', id]` updates instantly without a network request. The list keys go stale and refetch.
- After delete: `onSettled` fires whether the delete succeeded or failed. The list refetches.

---

## Pitfalls

### 1. Invalidating too broadly

```ts
// Bad — invalidates everything in the cache
queryClient.invalidateQueries()

// Also bad if you only intended to hit todos
queryClient.invalidateQueries({ queryKey: [] })
```

Both of these blow away *every* cached query. Fine in a toy app; catastrophic in a real app with dozens of keys. Always pass a meaningful `queryKey` prefix.

**Fix:** Use your key factory. `todoKeys.all()` returns `['todos']`, which is already as broad as you ever need to go for todos.

---

### 2. Using exact: true when you meant prefix

```ts
// Only invalidates ['todos'] — won't touch ['todos', userId] or ['todos', 'detail', id]
queryClient.invalidateQueries({ queryKey: ['todos'], exact: true })
```

If the user still sees stale list data after a mutation, this is the first thing to check.

**Fix:** Remove `exact: true` to get prefix matching, or add the specific sub-key you need.

---

### 3. Forgetting that setQueryData requires an exact key

```ts
// This does NOT update ['todos', 42, 'comments'] or ['todos'] list entries
queryClient.setQueryData(['todos', 42], updatedTodo)
```

`setQueryData` is always exact. If you need to update multiple entries, call it once per key or use `setQueriesData` with a filter.

**Fix:** Be explicit about which keys you are patching. If you find yourself calling `setQueryData` in a loop over many keys, that is a signal that invalidation might be simpler and safer.

---

### 4. Mutating the old data object inside the updater

```ts
// Bad — mutates the cached object in place; TanStack does not detect this change
queryClient.setQueryData(['todos', 42], (old) => {
  old.completed = true   // ← mutating the reference
  return old
})
```

TanStack Query detects changes by reference. Returning the same object reference means no re-render.

**Fix:** Always return a new object:

```ts
queryClient.setQueryData(['todos', 42], (old) => ({
  ...old,
  completed: true,
}))
```

---

### 5. Putting invalidation in the mutate call-site callback instead of the useMutation callback

```ts
// Fragile — won't run if the component unmounts before the mutation settles
mutate(newTodo, {
  onSuccess: () => queryClient.invalidateQueries({ queryKey: ['todos'] }),
})
```

If your form component unmounts on submit (e.g., a modal that closes on success), the per-call `onSuccess` never fires and the cache is never invalidated.

**Fix:** Put cache side-effects in the `useMutation`-level `onSuccess`/`onSettled`:

```ts
useMutation({
  mutationFn: createTodo,
  onSuccess: () => queryClient.invalidateQueries({ queryKey: ['todos'] }),
})
```

Reserve per-call callbacks for UI concerns: toasts, navigation, closing modals.

---

### 6. setQueryData with a shape mismatch

If `useQuery` for key `['todos', 42]` returns a `Todo`, and you `setQueryData` with a partial object or a differently-shaped response, every consumer of that key will see broken data until the next refetch.

**Fix:** Type your key factories and mutation functions with the same `Todo` type. TypeScript will catch shape mismatches at compile time — let it.

---

### 7. Forgetting that invalidation is async

`invalidateQueries` returns a promise. In most cases you do not need to await it, but if you want to guarantee a refetch has *completed* (not just been *triggered*) before running the next step, you must await:

```ts
onSuccess: async () => {
  await queryClient.invalidateQueries({ queryKey: ['todos'] })
  // Now the fresh data is in cache
  navigate('/todos')
}
```

Without `await`, the invalidation is scheduled but the refetch may not have completed yet.

---

## Terms used

**`useMutation`** — The TanStack Query hook for wrapping async write operations (POST/PUT/DELETE). Tracks a state machine (`idle` → `pending` → `success`/`error`) and exposes `mutate`, `mutateAsync`, and lifecycle callbacks.

**`mutate(variables)`** — Triggers the mutation function fire-and-forget. Per-call callbacks may not run if the component unmounts before the mutation settles.

**`mutateAsync(variables)`** — Triggers the mutation function and returns a promise. Wrap in `try/catch` to handle rejections.

**`variables`** — The input passed to `mutate`/`mutateAsync`. Available in all lifecycle callbacks even before the server responds.

**`onSuccess(data, variables, context)`** — Fires when the mutation function resolves. `data` is the server response.

**`onError(error, variables, context)`** — Fires when the mutation function rejects.

**`onSettled(data, error, variables, context)`** — Fires after either success or failure. Analogous to `finally`.

**`invalidateQueries(filter)`** — Marks matching cached queries as stale and triggers background refetches for any that have active observers.

**QueryFilter** — The options object accepted by `invalidateQueries` and related methods. Fields include `queryKey`, `exact`, `type`, `stale`, and `predicate`.

**Prefix matching** — The default behavior of key-based query filters: `queryKey: ['todos']` matches any cached key whose array starts with `'todos'`.

**`exact: true`** — A QueryFilter option that restricts matching to queries whose key equals the filter key exactly, disabling prefix matching.

**`predicate`** — A QueryFilter option: a function `(query: Query) => boolean` that runs against every matching query for fine-grained control.

**`setQueryData(queryKey, updater)`** — Writes directly into the cache for an exact key, synchronously, without a network request.

**`setQueriesData(filter, updater)`** — Like `setQueryData` but accepts a QueryFilter to update multiple matching keys at once.

**Read/write asymmetry** — Queries declare a dependency on cache keys and read from them; mutations change server state and then reconcile the cache separately. TanStack keeps these two concerns decoupled by design.

**Invalidation** — The strategy of marking cache entries stale and letting TanStack refetch them from the server. Preferred for correctness when the server response does not contain all the data needed to patch the cache.

**Surgical patch (setQueryData)** — The strategy of writing the server response directly into the cache. Preferred for perceived performance when the response contains exactly what the cache needs.

---

## Going deeper

**Next rung — L05: Optimistic Updates and Rollback.** Now that you know the two weapons (invalidation and `setQueryData`), L05 uses `setQueryData` *before* the server responds: you write the expected result into the cache in `onMutate`, save the old data as rollback context, and restore it in `onError` if the server disagrees. It builds directly on the surgical-write pattern you practiced here, adding the timing dimension and the race condition that breaks naive optimistic code.

**Also worth studying:**
- The [Filters reference](https://tanstack.com/query/v5/docs/framework/react/guides/filters) — the full QueryFilter and MutationFilter shape.
- The [Invalidations from Mutations guide](https://tanstack.com/query/v5/docs/framework/react/guides/invalidations-from-mutations) — the canonical docs for the pattern this lesson teaches.
- [Query Invalidation guide](https://tanstack.com/query/v5/docs/framework/react/guides/query-invalidation) — deeper coverage of prefix vs exact matching and predicate filters.
- The `QueryClient` reference for `setQueryData`, `setQueriesData`, `getQueryData`, and `getQueriesData` — the full surgical-write API surface.
