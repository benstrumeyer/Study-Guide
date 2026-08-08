# Why TanStack Exists & the Headless Mental Model
> **Borrow, don't own**: server state is asynchronous, shared, and never truly yours — so it needs a cache, not a variable.

**Tier:** Beginner  ·  **Lesson handle:** Write a one-page "when do I reach for which TanStack library" decision note, and refactor a single `useEffect` data-fetch into a basic `useQuery` call that shows loading and error states.

---

## Intuition

Imagine you work at a library. A patron walks up and asks for a copy of *War and Peace*. You have two strategies:

**Strategy A (useState + useEffect):** Every time someone asks, you personally walk to the warehouse, retrieve a copy, carry it back, hand it over, then throw the copy in a bin when they leave. If two patrons ask at the same time, you make two trips. If a patron asks again five minutes later, you make a third trip. The book hasn't changed. You're just walking.

**Strategy B (TanStack Query):** You keep a lending desk with a short-term shelf. First request — you walk to the warehouse, but you set the copy on the shelf with a timestamp. Second patron asks immediately — you hand them the shelf copy without walking. Third patron asks twenty minutes later — the shelf copy is probably still fine (you set a freshness window), so you hand it over and maybe send an intern to quietly check if a new edition arrived. The shelf clears itself after a configurable idle period.

That shelf is the **query cache**. The freshness window is `staleTime`. The idle-clear timer is `gcTime`. The intern checking for new editions is a **background refetch**. TanStack Query is the lending desk that manages all of this for you.

The key insight is this: **server data isn't your state.** It's a snapshot of state that lives somewhere else. You're always borrowing it. If you treat a borrowed snapshot like your own local variable — putting it in `useState` — you immediately inherit five problems:

1. **Staleness**: the snapshot ages the instant it arrives.
2. **Duplication**: two components that need the same data each keep their own stale copy.
3. **Loading choreography**: you manually juggle `isLoading`, `isError`, `data` booleans.
4. **Race conditions**: a fast second request can resolve before a slow first one, overwriting fresh data with stale data.
5. **Cache invalidation**: when a mutation changes the server, you have to remember which `useState` variables to update everywhere.

React's built-in state primitives (`useState`, `useReducer`, `useContext`) are excellent at **client state** — UI toggles, form drafts, theme preferences, things that live purely in the browser and are immediately correct the moment you set them. They are poor fits for server state, which is asynchronous by nature, shared across components, and always potentially out of date.

TanStack Query exists to fill that gap. It is a **server state synchronization library** that puts a typed, observable cache between your components and your data source.

---

## What's Actually Happening

### The two state categories

| Dimension | Client state | Server state |
|---|---|---|
| Owner | Your app | A remote system |
| Latency | Synchronous | Asynchronous |
| Source of truth | `useState` / store | The server |
| Age | Never stale | Always potentially stale |
| Sharing | Component tree / context | Global cache |
| On mutation | Update in place | Invalidate or reconcile |

The distinction matters because the right tools for each are fundamentally different. A Redux store or a `useState` variable is authoritative — when you set it, it's correct. A cached server response is a hypothesis — when you set it, it was probably correct a few hundred milliseconds ago.

### The QueryClient and the cache

At the center of TanStack Query is a `QueryClient`. It holds an in-memory store called the **Query Cache**, which is a map of **query keys** to **query entries**. Each entry records:

- The last resolved data
- The status (`pending`, `success`, `error`)
- The fetch status (`idle`, `fetching`, `paused`)
- Timestamps (when it was last fetched, when observers last looked at it)
- Observer count (how many mounted `useQuery` calls are watching it)

When you call `useQuery`, you're not triggering a fetch — you're **subscribing** to a cache entry. If nobody has subscribed to that key before, the cache schedules the fetch. If someone has and data is present, the cache gives you the data immediately (even if it subsequently decides to refetch in the background). When the query resolves, every subscriber is notified at once. This is why ten components can all call `useQuery({ queryKey: ['user', id] })` and the network tab shows exactly one request.

### The status state machine

In v5 (the current major version as of this writing), `useQuery` returns a unified status machine with two orthogonal axes:

- **`status`**: `'pending'` | `'success'` | `'error'` — describes whether you have data yet
- **`fetchStatus`**: `'fetching'` | `'paused'` | `'idle'` — describes whether a request is in flight

The convenience booleans (`isPending`, `isSuccess`, `isError`, `isFetching`) are derived from these. The important subtlety: a query can be in `status: 'success'` and `fetchStatus: 'fetching'` at the same time — this is the **background refetch** state, where you have good-enough data to show and are quietly checking for newer data. In the `useEffect+useState` world, this state is extremely hard to represent cleanly.

```mermaid
stateDiagram-v2
  [*] --> pending: useQuery mounts
  pending --> success: queryFn resolves
  pending --> error: queryFn rejects
  success --> success: background refetch, fetchStatus fetching
  error --> success: manual refetch resolves
```

*The `status` axis only moves forward once data has ever arrived — a background refetch keeps you in `success` the whole time.*

### The headless architecture

"Headless" is a design philosophy that separates **logic** from **markup**. TanStack libraries ship behavior — state management, sorting algorithms, routing trees, virtual scrolling math — without shipping a single `<div>`. You own 100% of the HTML and CSS. The library owns 0%.

This is the opposite of a component library like Material UI or Chakra. Those ship pre-rendered components that look and behave a certain way; you customize them within their allowed boundaries. A headless library gives you a bag of functions and reactive state; you decide what gets rendered.

**Why this matters in practice:**

- You can drop TanStack Query into a project using any component library, design system, or CSS methodology without conflicts.
- You can use TanStack Table inside a virtualized window, a CSS Grid, an HTML `<table>`, or a custom canvas renderer — the row model logic is the same regardless.
- You can adopt TanStack Router while keeping your existing UI components unchanged.

### The framework-agnostic core

TanStack Query's core logic (`@tanstack/query-core`) is framework-agnostic. The same cache, the same observer pattern, the same status machine runs in React, Vue, Solid, Svelte, Angular, and vanilla JavaScript. What changes is the adapter layer (`@tanstack/react-query`, `@tanstack/vue-query`, etc.) which wires the cache's reactive signals into each framework's reactivity system. This is why the mental model you build here transfers almost entirely when you work in a different framework.

---

## The Workflow (copy this)

### Step 1: Install

```bash
npm install @tanstack/react-query
# For debugging (highly recommended)
npm install @tanstack/react-query-devtools
```

### Step 2: Wrap your app in a QueryClientProvider

Create a `QueryClient` once and provide it to the component tree. This is the cache singleton for the whole application.

```tsx
// main.tsx (or index.tsx)
import { QueryClient, QueryClientProvider } from '@tanstack/react-query'
import { ReactQueryDevtools } from '@tanstack/react-query-devtools'

const queryClient = new QueryClient()

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <YourAppRoutes />
      <ReactQueryDevtools initialIsOpen={false} />
    </QueryClientProvider>
  )
}
```

Create `QueryClient` **outside** the component. If you create it inside, every render produces a new cache — you lose all cached data on re-render.

### Step 3: Write a fetch function

TanStack Query is fetch-library-agnostic. Write a plain async function that returns data or throws an error. That is the entire contract.

```ts
// api/users.ts
async function fetchUser(id: string) {
  const res = await fetch(`/api/users/${id}`)
  if (!res.ok) throw new Error(`HTTP ${res.status}`)
  return res.json() as Promise<User>
}
```

The function **must throw** on failure. If it swallows the error (returns `null` or `undefined`), the query will think it succeeded.

### Step 4: Replace useEffect+useState with useQuery

```tsx
// Before
function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null)
  const [isLoading, setIsLoading] = useState(true)
  const [error, setError] = useState<Error | null>(null)

  useEffect(() => {
    setIsLoading(true)
    fetchUser(userId)
      .then(setUser)
      .catch(setError)
      .finally(() => setIsLoading(false))
  }, [userId])

  if (isLoading) return <Spinner />
  if (error) return <ErrorBanner message={error.message} />
  if (!user) return null
  return <div>{user.name}</div>
}

// After
function UserProfile({ userId }: { userId: string }) {
  const { data: user, isPending, isError, error } = useQuery({
    queryKey: ['users', userId],
    queryFn: () => fetchUser(userId),
  })

  if (isPending) return <Spinner />
  if (isError) return <ErrorBanner message={error.message} />
  return <div>{user.name}</div>
}
```

The "after" version is shorter, but the differences go deeper than line count:

- Two `UserProfile` instances with the same `userId` share one network request and one cache entry.
- If you navigate away and back, the cached data renders immediately while a background refetch validates it.
- If the window loses and regains focus, the query automatically refetches.
- If the network drops, the query retries with exponential backoff.
- None of that behavior required you to write a single line beyond the 5-line `useQuery` call.

### Step 5: Open the Devtools

Click the TanStack Query logo that appears in the bottom corner of your page. You'll see every cache entry, its status, its data, its observer count, and its timestamps. This is your primary instrument. Get in the habit of checking it before you add any configuration options — most problems are visible here before you know to look for them.

---

## Produce the Artifact

### Part 1: The decision note

Write this as a comment at the top of a file called `tanstack-decision.ts` (or keep it in your notes). Fill in the blanks from memory first, then verify against this lesson.

```
WHEN DO I REACH FOR WHICH TANSTACK LIBRARY?
============================================

useQuery / TanStack Query
  Reach for it when: data comes from a server (REST, GraphQL, tRPC, anything async)
  It gives you: a cache entry with status, background refetch, deduplication
  Do NOT use it for: UI state, form drafts, theme settings — those live in useState/Zustand

TanStack Router
  Reach for it when: you need URL-driven navigation with type-safe params and search params
  It gives you: a file-based or code-based route tree, typed Link and useParams
  Do NOT use it for: global data fetching (that's Query's job — Router coordinates with Query)

TanStack Table
  Reach for it when: you need sorting, filtering, pagination, grouping on tabular data
  It gives you: row models and column definitions — zero HTML
  Do NOT use it for: pre-built table UI — you supply all the markup

TanStack Virtual
  Reach for it when: you need to render thousands of rows or list items without DOM bloat
  It gives you: the math (which indices are visible, their offsets) — zero DOM
  Pair with: TanStack Table for virtualized grids, Query for paged data

TanStack Form
  Reach for it when: you need type-safe, framework-agnostic form state + validation
  It gives you: field state, validation at field/form level, submission lifecycle
  Do NOT use it for: search param state — that's Router's job

TanStack Start
  Reach for it when: you want a full-stack React framework on top of TanStack Router
  It gives you: SSR, server functions, file-based routing, Vite-powered bundling
  Think of it as: Next.js built around TanStack Router instead of Next's router
```

### Part 2: The refactored component

Take this broken `useEffect` component and rewrite it using `useQuery`. The goal is to show `isPending`, `isError`, and `data` states correctly.

**Starting point (broken — has a race condition and no cleanup):**

```tsx
function PostList() {
  const [posts, setPosts] = useState([])
  const [loading, setLoading] = useState(false)

  useEffect(() => {
    setLoading(true)
    fetch('/api/posts')
      .then(r => r.json())
      .then(data => {
        setPosts(data)
        setLoading(false)
      })
  }, [])

  if (loading) return <p>Loading...</p>
  return <ul>{posts.map(p => <li key={p.id}>{p.title}</li>)}</ul>
}
```

**Your target (fill this in):**

```tsx
import { useQuery } from '@tanstack/react-query'

// 1. Extract the fetch function
async function fetchPosts(): Promise<Post[]> {
  // TODO: fetch and return — remember to throw on non-ok responses
}

function PostList() {
  // 2. Call useQuery with a queryKey and queryFn
  const { data: posts, isPending, isError, error } = useQuery({
    queryKey: /* TODO */,
    queryFn:  /* TODO */,
  })

  // 3. Handle each state branch
  if (isPending) return /* TODO */
  if (isError)   return /* TODO: show error.message */
  return (
    <ul>
      {posts.map(p => <li key={p.id}>{p.title}</li>)}
    </ul>
  )
}
```

**Completed solution:**

```tsx
import { useQuery } from '@tanstack/react-query'

interface Post {
  id: number
  title: string
}

async function fetchPosts(): Promise<Post[]> {
  const res = await fetch('/api/posts')
  if (!res.ok) throw new Error(`Failed to fetch posts: ${res.status}`)
  return res.json()
}

function PostList() {
  const { data: posts, isPending, isError, error } = useQuery({
    queryKey: ['posts'],
    queryFn: fetchPosts,
  })

  if (isPending) return <p>Loading posts…</p>
  if (isError)   return <p>Error: {error.message}</p>

  return (
    <ul>
      {posts.map(p => <li key={p.id}>{p.title}</li>)}
    </ul>
  )
}
```

Once this works, open the Devtools and watch what happens when you:
- Reload the page (the entry goes `pending → success`)
- Switch to another tab and come back (the entry briefly goes back to `fetching`)
- Click the "Refetch" button in Devtools manually

---

## Pitfalls

### 1. Creating QueryClient inside a component

```tsx
// WRONG — new cache on every render
function App() {
  const queryClient = new QueryClient() // ← here
  return <QueryClientProvider client={queryClient}>...</QueryClientProvider>
}

// RIGHT — stable singleton
const queryClient = new QueryClient()
function App() {
  return <QueryClientProvider client={queryClient}>...</QueryClientProvider>
}
```

If you're in a framework with SSR (Next.js, TanStack Start), you need one client per request on the server. The pattern for that is covered in the SSR lesson, not here.

### 2. Swallowing errors in the query function

```tsx
// WRONG — returns undefined on failure; query thinks it succeeded
queryFn: async () => {
  try {
    const res = await fetch('/api/data')
    return res.json()
  } catch {
    return undefined // ← query never sees the error
  }
}

// RIGHT — let it throw; TanStack Query catches and sets error state
queryFn: async () => {
  const res = await fetch('/api/data')
  if (!res.ok) throw new Error(`HTTP ${res.status}`)
  return res.json()
}
```

### 3. Using string query keys and duplicating them

```tsx
// WRONG — two different strings, two cache entries, two requests
useQuery({ queryKey: 'posts', queryFn: fetchPosts })        // component A
useQuery({ queryKey: 'posts', queryFn: fetchPosts })        // component B — actually this works
useQuery({ queryKey: 'user-posts', queryFn: fetchPosts })   // component C — separate cache entry!
```

Always use **array keys**. String keys are technically accepted in v5 but the community convention and documentation all use arrays. Arrays are mandatory once you add variables (like IDs), so build the habit now.

```tsx
// RIGHT
useQuery({ queryKey: ['posts'], queryFn: fetchPosts })
```

### 4. Putting server data back into useState

```tsx
// WRONG — creates a second copy, loses reactivity, goes stale immediately
const { data } = useQuery({ queryKey: ['user'], queryFn: fetchUser })
const [user, setUser] = useState(data) // ← this is data.snapshot at mount time

// RIGHT — use data directly from useQuery
const { data: user } = useQuery({ queryKey: ['user'], queryFn: fetchUser })
```

If you need to transform or derive from query data, use `select` (covered in a later lesson) or a plain computed variable, not `useState`.

### 5. Forgetting the provider

```
Error: No QueryClient set, use QueryClientProvider to set one
```

This is the most common first-contact error. `useQuery` must be called inside a component tree that has `<QueryClientProvider>` as an ancestor. Check your tree — if you have a router, the provider usually needs to be above the router.

### 6. Confusing "no data" with "error"

When a query is in `status: 'pending'`, `data` is `undefined`. When it is in `status: 'error'`, `data` is also `undefined` (or the last successful data, if `placeholderData` or `keepPreviousData` is configured). Always guard all three branches: `isPending`, `isError`, then render `data`. If you skip the `isPending` check, TypeScript will correctly warn you that `data` might be `undefined`.

---

## Terms Used

**Server state** — Data that lives on a remote server. Your app holds a snapshot that may be stale. Examples: a user record, a list of posts, an order history.

**Client state** — Data that lives entirely in the browser and is immediately authoritative. Examples: whether a modal is open, a form field's current value, the selected tab.

**QueryClient** — The singleton object that holds the Query Cache and exposes imperative methods for interacting with it (`prefetchQuery`, `invalidateQueries`, `setQueryData`, etc.).

**Query Cache** — The in-memory map inside `QueryClient` that stores query entries keyed by query key.

**Query key** — An array that uniquely identifies a cache entry. `['users', 42]` and `['users', 43]` are two separate entries. Keys must be serializable.

**Query function (queryFn)** — The async function that fetches data. It must return a promise that resolves with data or rejects (throws) on failure.

**status** — The primary state axis: `'pending'` (no data yet), `'success'` (data present), `'error'` (fetch failed).

**fetchStatus** — The secondary state axis: `'fetching'` (request in flight), `'paused'` (offline/paused), `'idle'` (no request active).

**isPending** — Convenience boolean. True when `status === 'pending'` — no data has ever resolved for this key.

**isFetching** — Convenience boolean. True when `fetchStatus === 'fetching'` — a request is currently in flight, even if data already exists (background refetch).

**Background refetch** — A fetch that runs while `status === 'success'` data is already being shown. The UI stays responsive; data updates when the new response arrives.

**Headless library** — A library that ships logic and state management but no markup or styles. You write the HTML/CSS; the library owns the behavior.

**Observer** — The internal object `useQuery` creates to subscribe to a cache entry. When a component mounts with `useQuery`, it registers an observer. When it unmounts, the observer is removed. When observer count drops to zero, the `gcTime` countdown begins.

**staleTime** — How long (in milliseconds) data is considered fresh. During the fresh window, no background refetch is triggered. Default: `0` (always stale).

**gcTime** — How long (in milliseconds) a cache entry is kept after its last observer unmounts. After this window, the entry is garbage-collected. Default: 5 minutes. (Was called `cacheTime` in v4 — the rename happened in v5.)

**Devtools** — `@tanstack/react-query-devtools`, a panel that shows the live state of every cache entry. Essential for understanding cache behavior.

---

## Going Deeper

You now understand *why* TanStack Query exists and can write a basic `useQuery` call. Three things to do before the next lesson:

1. **Install the Devtools** and watch a real `useQuery` cycle in your browser. Observe the status transitions. Notice what happens on window focus.
2. **Find one `useEffect` data-fetch** in a project you work on and refactor it. Even a toy project works.
3. **Read the v5 migration guide** if you encounter any existing React Query v4 code — the key API change is that `useQuery` now takes a single options object (no overloads), and `cacheTime` was renamed to `gcTime`.

**Bridge to L02:** You can write a query, but right now your keys are simple strings like `['posts']`. In Lesson 2 you'll learn to address the cache *deliberately* — structured array keys that let you invalidate exactly the right entries, and the Devtools as your primary instrument for seeing what the cache is actually doing. The key design you choose in lesson 2 will ripple through everything you do in lessons 3–10.
