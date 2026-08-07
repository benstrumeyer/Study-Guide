# Server-state & TanStack Query

> There are two completely different kinds of state in a React app — the kind that lives on a server and needs to be fetched, and the kind that lives only in the browser — and conflating them is the root of most async data bugs.

## Intuition

Imagine a whiteboard on the wall (the **server**) and a sticky note on your desk (your **local UI state**). You can scribble on the sticky note the moment you decide something — it's instant. But the whiteboard is authoritative; anyone else in the room can change it while you're not looking. Every time you glance at it, you might see something new.

Most apps have both. Your cart count is on the whiteboard. The text you're currently typing is on the sticky note. The sticky note has no loading state, no staleness, no conflicts. The whiteboard does — and that's where most state-management libraries fail: they treat the whiteboard like a sticky note.

**TanStack Query** is purpose-built for the whiteboard. It keeps a cache keyed by `queryKey`, tracks whether the data is fresh or stale, automatically re-fetches in the background, and gives every mutation a structured rollback path when the server says no.

## What's actually happening

### Server-state vs client-state

| | Server-state | Client-state |
|---|---|---|
| Source of truth | Server / API | The browser session |
| Shared by others? | Yes | No |
| Can go stale? | Yes | No |
| Needs loading/error? | Yes | Rarely |
| Examples | Todo list, user profile | Current input value, modal open flag |

Use **TanStack Query** (or SWR) for server-state. Use `useState`/`useReducer`/Zustand for client-state. Mixing them — storing fetched data in `useState` — forces you to manually solve caching, deduplication, background refresh, and race conditions that TanStack Query already handles.

### The cache

TanStack Query maintains a shared in-memory cache keyed by `queryKey` (a serializable array). Every component that calls `useQuery(['todos'])` reads the same cached data — no prop drilling, no context boilerplate.

`staleTime` (default: 0) controls how long data counts as fresh. While fresh, no refetch happens even if you mount a new subscriber. Once stale, the next mount, window focus, or `invalidateQueries` triggers a background refetch; the old data stays visible until the new data arrives.

`gcTime` (default: 5 min) controls when a cache entry is garbage-collected after all its subscribers unmount. Data is removed from memory only after this delay, so navigating back reuses the cache rather than showing a loading spinner.

### Optimistic updates — the pattern in three moves

1. **`onMutate`** — before the request fires:
   - Call `cancelQueries` so an in-flight refetch won't overwrite you.
   - Snapshot the current cache: `prev = getQueryData(key)`.
   - Inject the optimistic item: `setQueryData(key, optimisticData)`.
   - Return `{ prev }` — TanStack Query passes this to `onError`.

2. **`onError`** — if the request fails:
   - Restore the snapshot: `setQueryData(key, ctx.prev)`.
   - The UI snaps back to what was there before. No flicker, no stale update.

3. **`onSettled`** — always (success or failure):
   - Call `invalidateQueries(key)` to trigger a real refetch, reconciling any server-side side-effects you can't predict locally.

This pattern is safe because `setQueryData` is synchronous — the cache update and the React re-render happen before the network round-trip, giving the user instant feedback.

### Mutation lifecycle hooks summary

```
mutationFn fires
  └─ onMutate  (sync: cancel, snapshot, set optimistic data)
      └─ [network request in-flight]
          ├─ onSuccess  (real data back; log, toast, etc.)
          ├─ onError    (rollback from snapshot)
          └─ onSettled  (always: invalidateQueries)
```

## Walkthrough

The demo is a todo list backed by a fake server with configurable 500–800ms latency.

**Fetching** — `useQuery(['todos'], apiFetchTodos)` loads the list. The status bar shows whether the cache is fresh or stale and whether a background refetch is running. Click **refetch** to manually invalidate and trigger one.

**Adding** — type a todo and press Add (or Enter). The item appears instantly in the list with a purple "optimistic" label and 60% opacity. That's the `onMutate` handler writing to the cache before the server responds. When the server confirms, the label disappears and the cache is invalidated — the real server list replaces the optimistic one.

**Toggling** — click the circle icon. The checkbox flips immediately (optimistic). The server is called; on success the cache refreshes.

**Deleting** — click the trash icon. The row slides out immediately (optimistic). On success the cache refreshes.

**Simulating failure** — click **fail next**, then perform any mutation. Watch the Event log on the right:
1. `⚡ Optimistic …` — the UI updates immediately.
2. `↩ Rollback …` — the server rejected the request; the snapshot is restored.

The todo you thought you added or deleted reappears or disappears, exactly as if you'd never touched it.

**Event log** — every lifecycle hook fires a timestamped entry so you can see the exact order: optimistic update → server response → invalidation → refetch.

**`staleTime`** — set to 5 seconds in this demo. Click refetch, then immediately click it again — the second click does nothing because the data is still fresh. Wait 5 seconds and click again; the refetch fires.

## Tools

- **TanStack Query `useQuery`** — subscribes a component to a cache key; handles loading/error states, deduplication, background refresh. Use whenever you fetch server data in React.
- **TanStack Query `useMutation`** — wraps an async write operation with `onMutate`/`onError`/`onSuccess`/`onSettled` lifecycle hooks. Use for any create/update/delete call that needs optimistic UI or structured error handling.
- **`queryClient.setQueryData`** — writes directly to the cache without a network call; the synchronous primitive that makes optimistic updates instant.
- **`queryClient.cancelQueries`** — aborts any in-flight query for a key, preventing a late server response from overwriting an optimistic update.
- **`queryClient.invalidateQueries`** — marks a cache entry stale and triggers a background refetch; call in `onSettled` to reconcile real server state after every mutation.
- **TanStack Query Devtools** (`@tanstack/react-query-devtools`) — a browser panel showing every cache key, its state (fresh/stale/fetching), data, and observer count. Open it when data feels out of sync or refetches seem to happen too often.
- **React DevTools → Profiler** — record renders to confirm that optimistic updates cause only one re-render (the `setQueryData` call) and that the subsequent invalidation re-render is minimal.
- **Chrome DevTools → Network tab** — verify that `cancelQueries` actually aborts the in-flight XHR/fetch before your mutation fires, and that `onSettled` triggers the reconciliation refetch exactly once.
- **SWR** (`swr`) — the lighter-weight alternative from Vercel with the same stale-while-revalidate semantics and a similar mutation API; choose it for projects that want a smaller bundle or tighter Next.js integration.
