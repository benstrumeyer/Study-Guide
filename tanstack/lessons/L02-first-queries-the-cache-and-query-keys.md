# First Queries: The Cache and Query Keys

> **Your cache is a key-value map**: give it the right key and it gives you back the right data — status, freshness, and all.

**Tier:** Beginner · **Lesson handle:** Stand up a QueryClient, build a list+detail screen where the detail query key includes the id (`['todos', id]`), and use the Devtools to watch entries appear, become active, and go inactive.

---

## Intuition

Picture a busy reference library. The librarian (the QueryClient) manages a back room full of folders. Each folder has a label on its tab — that label is the query key. When you walk up and say "I need the folder for 'todos'", the librarian checks the back room first. If the folder is already there and the information inside is fresh enough, she hands it to you instantly. If the folder is missing, or the information is stale, she dispatches a runner (your `queryFn`) to go fetch it while you wait. The moment the runner returns, the librarian files the folder for next time and hands you a copy.

Now imagine a second desk across the room. Someone else is already reading the same folder. The librarian doesn't send a second runner — she knows the fetch is in flight and will serve both desks from the same result when it arrives. This is the fundamental behavior that makes TanStack Query worth adopting: the cache deduplates in-flight requests and makes that data available to every component that shares the same key.

The **query key** is the folder tab label. Get it right and you can address any entry in the cache precisely. Get it wrong and you either miss cached data (causing unnecessary fetches) or hit the wrong cached data (serving stale results for a different item).

The **status state machine** is the label on the folder right now:
- `pending` — the folder doesn't exist yet; a fetch is either in-flight or hasn't been triggered
- `error` — the runner came back empty-handed
- `success` — there's good data in the folder

That's the whole mental model. Everything else in this lesson is making it concrete.

---

## What's Actually Happening

### The QueryClient and QueryClientProvider

`QueryClient` is a class that owns the cache. You instantiate it once — typically at the module level in your entry file — and hand it to `QueryClientProvider`. Every component under that provider can reach the same client via the `useQueryClient()` hook, or implicitly through `useQuery`.

```tsx
// main.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'

const queryClient = new QueryClient()

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <YourRoutes />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  )
}
```

Two details matter here:

1. **Create the client outside the component.** If you write `const queryClient = new QueryClient()` inside `App`, a new cache is born on every render. The library warns about this, but the bug is subtle — everything appears to work until you notice that navigation blows away your cache.

2. **`ReactQueryDevtools` lives inside `QueryClientProvider`.** It subscribes to the same client, so it can show you every entry in real time. The `initialIsOpen={false}` prop keeps it collapsed by default; click the TanStack logo in the corner to open it.

### The Cache as a Key→Entry Map

Internally, the QueryClient holds a `QueryCache`. You can think of it as:

```
Map<serialized-key, QueryObserver[]  +  QueryState>
```

Each entry contains:
- The last successful `data`
- The `status` (`'pending'`, `'error'`, or `'success'`)
- The `fetchStatus` (`'fetching'`, `'paused'`, or `'idle'`) — a secondary dimension that tells you whether a network call is happening *right now*, independent of whether data exists
- Timestamps for when data was last fetched and when it will become stale
- A count of active observers (components currently subscribed to this key)

```ts
// Roughly what one cache entry looks like internally
{
  queryKey: ['todos', 42],
  queryHash: '["todos",42]',
  state: {
    data: { id: 42, title: 'Buy milk', completed: false },
    status: 'success',
    fetchStatus: 'idle',
    dataUpdatedAt: 1733600000000,
    error: null,
  },
  observers: 2, // two mounted components watching this key
}
```

When a component mounts and calls `useQuery`, it registers an **observer** on the matching cache entry. When the component unmounts, that observer deregisters. An entry with zero observers is **inactive** — the Devtools will shade it differently. After a configurable idle period (`gcTime`, covered in L03) the entry is garbage-collected from the cache entirely.

### Array Query Keys

Query keys must be arrays. The simplest is a one-element array:

```ts
queryKey: ['todos']
```

For a detail query that depends on an identifier, add the id as the next element:

```ts
queryKey: ['todos', id]
```

For queries that depend on filters, sorting, or pagination, objects work well as trailing elements:

```ts
queryKey: ['todos', { status: 'open', page: 2 }]
```

TanStack Query serializes keys with `JSON.stringify` before using them as map keys, with one important twist: **object key order inside a query key doesn't matter**. `['todos', { a: 1, b: 2 }]` and `['todos', { b: 2, a: 1 }]` resolve to the same cache entry. Order of *array elements* does matter though: `['todos', 1]` and `[1, 'todos']` are different entries.

The hierarchy implied by nesting is important beyond cache addressing — it's what makes *invalidation by prefix* possible (covered in L04). Naming your keys `['resource', id, subresource]` gives you a clean namespace you can invalidate at any granularity.

### `useQuery` Anatomy

```ts
const result = useQuery({
  queryKey: ['todos'],
  queryFn: fetchTodos,
})
```

`queryFn` must return a Promise. TanStack Query doesn't care whether it's `fetch`, `axios`, GraphQL, or anything else — just a function that eventually resolves to data or rejects with an error.

The returned `result` object carries everything you need:

| Property | Type | Meaning |
|---|---|---|
| `status` | `'pending' \| 'error' \| 'success'` | Primary state machine |
| `isPending` | `boolean` | `status === 'pending'` |
| `isError` | `boolean` | `status === 'error'` |
| `isSuccess` | `boolean` | `status === 'success'` |
| `data` | `TData \| undefined` | Defined when `isSuccess` is true |
| `error` | `TError \| null` | Defined when `isError` is true |
| `isFetching` | `boolean` | A network call is active *right now* |
| `isStale` | `boolean` | Cached data is older than `staleTime` |
| `refetch` | `() => Promise<...>` | Manually trigger a refetch |

**`isPending` vs `isFetching`:** `isPending` means "I have no data yet." `isFetching` means "a fetch is happening right now." These can combine in interesting ways:
- First load: `isPending = true`, `isFetching = true`
- Background revalidation: `isPending = false` (you have data), `isFetching = true`
- Disabled query: `isPending = true`, `isFetching = false`

Use `isPending` for your skeleton/loading state. Use `isFetching` for subtle background indicators (a spinner in the corner, not a full-page loader).

### The Status State Machine in Code

The correct guard pattern is to check `isPending` and `isError` first, then treat the data as defined:

```tsx
function TodoList() {
  const { data, isPending, isError, error } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  if (isPending) return <p>Loading…</p>
  if (isError) return <p>Error: {error.message}</p>

  // Here, TypeScript knows data is defined
  return (
    <ul>
      {data.map(todo => (
        <li key={todo.id}>{todo.title}</li>
      ))}
    </ul>
  )
}
```

This is a significant improvement over the classic `useState` juggling act:

```tsx
// What you used to write — avoid this
const [data, setData] = useState(null)
const [loading, setLoading] = useState(false)
const [error, setError] = useState(null)
```

Three separate booleans can get into impossible states (`loading: true` and `error: 'something'` simultaneously). The status state machine makes impossible states unrepresentable.

---

## The Workflow (copy this)

1. **Install packages.**
   ```bash
   npm install @tanstack/react-query @tanstack/react-query-devtools
   ```

2. **Create the QueryClient at module scope** in your entry file (e.g. `main.tsx`). Never inside a component.

3. **Wrap your app** with `QueryClientProvider client={queryClient}` and drop `<ReactQueryDevtools initialIsOpen={false} />` as the last child inside the provider.

4. **Verify the Devtools appear.** Run the app. You should see a small TanStack logo in the lower-right corner. Click it. The panel opens but shows no entries — that's correct, nothing has fetched yet.

5. **Write your first `useQuery` call** in a component. Give it the simplest possible key: `['todos']`. Give it a `queryFn` that hits a real or mock endpoint and returns a promise.

6. **Mount the component and watch the Devtools.** You'll see an entry named `["todos"]` appear. It starts in the `fetching` state, then transitions to `success`. Click the entry to see the cached data.

7. **Navigate away.** The entry's observer count drops to zero. The Devtools shows it as inactive (grayed out). The data is still in the cache — it's just not being observed.

8. **Navigate back.** The observer count rises again. If `staleTime` has elapsed, you'll see a background refetch fire immediately on mount.

9. **Add a detail query.** In a detail component, call `useQuery({ queryKey: ['todos', id], queryFn: () => fetchTodo(id) })`. Navigate to a few different detail pages and watch separate entries `["todos", 1]`, `["todos", 2]` etc. accumulate in the Devtools.

10. **Confirm key isolation.** Invalidate `['todos']` from the console (`window.__queryClient.invalidateQueries({ queryKey: ['todos'] })`). Watch in Devtools — all entries that start with `'todos'` become stale and refetch. This is a preview of L04's invalidation story.

---

## Produce the Artifact

Below is a complete mini-app with a todo list and a detail view. Fill in the `fetchTodos` and `fetchTodo` functions with your own API or a mock like `json-placeholder`.

```tsx
// main.tsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'
import { App } from './App'

const queryClient = new QueryClient()

ReactDOM.createRoot(document.getElementById('root')!).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  </React.StrictMode>
)
```

```tsx
// api.ts
export type Todo = { id: number; title: string; completed: boolean }

export async function fetchTodos(): Promise<Todo[]> {
  const res = await fetch('https://jsonplaceholder.typicode.com/todos?_limit=10')
  if (!res.ok) throw new Error('Network response was not ok')
  return res.json()
}

export async function fetchTodo(id: number): Promise<Todo> {
  const res = await fetch(`https://jsonplaceholder.typicode.com/todos/${id}`)
  if (!res.ok) throw new Error('Network response was not ok')
  return res.json()
}
```

```tsx
// TodoList.tsx
import { useState } from 'react'
import { useQuery } from '@tanstack/react-query'
import { fetchTodos } from './api'
import { TodoDetail } from './TodoDetail'

export function TodoList() {
  const [selectedId, setSelectedId] = useState<number | null>(null)

  const { data, isPending, isError, error } = useQuery({
    queryKey: ['todos'],
    queryFn: fetchTodos,
  })

  if (isPending) return <p>Loading todos…</p>
  if (isError) return <p>Error: {error.message}</p>

  return (
    <div>
      <h1>Todos</h1>
      <ul>
        {data.map(todo => (
          <li key={todo.id}>
            <button onClick={() => setSelectedId(todo.id)}>
              {todo.title}
            </button>
          </li>
        ))}
      </ul>

      {selectedId !== null && (
        <TodoDetail id={selectedId} onBack={() => setSelectedId(null)} />
      )}
    </div>
  )
}
```

```tsx
// TodoDetail.tsx
import { useQuery } from '@tanstack/react-query'
import { fetchTodo } from './api'

interface Props {
  id: number
  onBack: () => void
}

export function TodoDetail({ id, onBack }: Props) {
  const { data, isPending, isError, error } = useQuery({
    queryKey: ['todos', id],   // <-- the id is part of the key
    queryFn: () => fetchTodo(id),
  })

  if (isPending) return <p>Loading todo #{id}…</p>
  if (isError) return <p>Error: {error.message}</p>

  return (
    <div>
      <button onClick={onBack}>← Back</button>
      <h2>{data.title}</h2>
      <p>Status: {data.completed ? '✓ done' : 'pending'}</p>
    </div>
  )
}
```

```tsx
// App.tsx
import { TodoList } from './TodoList'

export function App() {
  return <TodoList />
}
```

**What to observe in Devtools as you use this app:**

- On load: `["todos"]` appears, goes `fetching` → `success`
- Click a todo: `["todos", 1]` (or whichever id) appears alongside `["todos"]`
- Click a different todo: a second detail entry appears; the first stays cached
- Click Back: the detail entry's observer count drops to 0 (inactive)
- Click the same todo again: detail renders *instantly* from cache — no spinner
- Refresh the page: the cache is gone (in-memory only); both entries start fresh

---

## Pitfalls

### 1. Creating the QueryClient inside the component

```tsx
// Wrong — new cache on every render
function App() {
  const queryClient = new QueryClient() // ❌
  return <QueryClientProvider client={queryClient}>...</QueryClientProvider>
}

// Right — created once at module scope
const queryClient = new QueryClient() // ✅
function App() {
  return <QueryClientProvider client={queryClient}>...</QueryClientProvider>
}
```

**Why it hurts:** Every render destroys the previous cache and creates a new one, so your data never survives a re-render.

### 2. Putting dynamic values in the `queryFn` without putting them in the `queryKey`

```tsx
// Wrong — key doesn't reflect the data being fetched
useQuery({
  queryKey: ['todos'],          // ❌ same key for every id
  queryFn: () => fetchTodo(id), // but different data per id
})

// Right
useQuery({
  queryKey: ['todos', id],      // ✅ key matches what's being fetched
  queryFn: () => fetchTodo(id),
})
```

**Why it hurts:** If you navigate from todo #1 to todo #2, the cache thinks `['todos']` is still fresh, serves you todo #1's data, and never fetches todo #2.

### 3. Forgetting to throw on non-2xx responses

```tsx
// Wrong — fetch doesn't throw on 404/500
queryFn: async () => {
  const res = await fetch('/api/todos')
  return res.json() // ❌ silently parses the error body as "data"
}

// Right
queryFn: async () => {
  const res = await fetch('/api/todos')
  if (!res.ok) throw new Error(`HTTP ${res.status}`) // ✅
  return res.json()
}
```

**Why it hurts:** TanStack Query only enters `error` state when the `queryFn` throws or returns a rejected Promise. A non-throwing fetch failure looks like a success with garbage data.

### 4. Using a flat string key instead of an array

```tsx
// Wrong — string keys were removed in v5
useQuery({ queryKey: 'todos', queryFn: fetchTodos }) // ❌ TypeScript error

// Right
useQuery({ queryKey: ['todos'], queryFn: fetchTodos }) // ✅
```

**Why it hurts:** In TanStack Query v5, `queryKey` must be an array. Strings were allowed in older versions but the type signature now enforces `ReadonlyArray<unknown>`.

### 5. Reading `data` before checking `isSuccess`

```tsx
// Risky — data is undefined during pending/error states
const { data } = useQuery({ queryKey: ['todos'], queryFn: fetchTodos })
return <ul>{data.map(...)}</ul> // ❌ runtime crash when isPending

// Safe — guard first
const { data, isPending, isError } = useQuery(...)
if (isPending) return <Skeleton />
if (isError) return <ErrorMessage />
return <ul>{data.map(...)}</ul> // ✅ data is guaranteed defined here
```

### 6. Placing `ReactQueryDevtools` outside `QueryClientProvider`

```tsx
// Wrong — Devtools can't reach the client
<>
  <QueryClientProvider client={queryClient}>
    <App />
  </QueryClientProvider>
  <ReactQueryDevtools /> {/* ❌ no client in context */}
</>

// Right — Devtools is a child of the provider
<QueryClientProvider client={queryClient}>
  <App />
  <ReactQueryDevtools initialIsOpen={false} /> {/* ✅ */}
</QueryClientProvider>
```

---

## Terms Used

**QueryClient**
The central object that owns the cache. Instantiate once at module scope; provide it via `QueryClientProvider`.

**QueryClientProvider**
A React context provider that makes one `QueryClient` available to all descendant components.

**queryKey**
An array that uniquely addresses a cache entry. Must be serializable with `JSON.stringify`. Structured as `['resource']`, `['resource', id]`, or `['resource', id, { filters }]`.

**queryFn**
An async function (returns a Promise) that TanStack Query calls when data needs to be fetched. Must throw on failure.

**QueryCache**
The internal store managed by `QueryClient`. A map from serialized query key → query state + observer list.

**Observer**
An active subscription to a cache entry, created when a component calls `useQuery`. The observer count drives activity tracking and garbage collection timing.

**status**
The primary state machine field: `'pending'` | `'error'` | `'success'`. Prefer the boolean shorthands `isPending`, `isError`, `isSuccess` in JSX guards.

**isPending**
`true` when the cache has no data for this key yet. This is the right flag to show a skeleton/loading state.

**isFetching**
`true` whenever a network call is currently in flight for this key — whether it's the first fetch or a background revalidation.

**isError / isSuccess**
Boolean shortcuts for `status === 'error'` and `status === 'success'`.

**fetchStatus**
A secondary axis alongside `status`: `'fetching'` | `'paused'` | `'idle'`. Tells you whether a network call is happening *right now*, independent of whether data exists.

**inactive entry**
A cache entry with zero observers (no component currently subscribed). It stays in the cache until `gcTime` expires, then is garbage collected.

**ReactQueryDevtools**
An optional devtools component (`@tanstack/react-query-devtools`) that shows every cache entry, its status, observer count, data, and timing in a floating panel.

---

## Going Deeper

You now know how to populate the cache and read its status. The next question is: **how long should that data be trusted?** Right now every cached entry goes stale immediately after the fetch completes (the default `staleTime` is 0), which means TanStack Query will trigger background refetches aggressively. L03 — *Freshness: staleTime vs gcTime and Refetch Triggers* — gives you the two timers that control this: `staleTime` (how long data is trusted before a background refetch happens) and `gcTime` (how long an inactive entry survives before being evicted from the cache entirely). Understanding their relationship is what lets you tune TanStack Query from "refetches constantly" to "acts like a smart local cache."
