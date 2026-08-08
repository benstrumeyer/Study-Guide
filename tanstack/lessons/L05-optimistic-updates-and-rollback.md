# L05 — Optimistic Updates and Rollback

> **The UI lies first, then tells the truth**: make the interface reflect the desired outcome instantly, and guarantee it self-corrects if the server disagrees.

**Tier:** Intermediate  ·  **Lesson handle:** Build an optimistic toggle two ways — once with the variables approach and once with onMutate/onError/onSettled cache snapshot-and-rollback — and force a server failure to prove the rollback restores correct state.

---

## Intuition

Imagine you're at a restaurant and you press the "like" button on a dish in the app. Two things could happen:

**Pessimistic version:** the button spins for 400 ms, the server confirms, then the heart fills in. Snappy device, slow network, sluggish experience.

**Optimistic version:** the heart fills in the instant your finger lifts. The network call happens invisibly. If the server rejects it (your session expired, the server blipped), the heart empties again — possibly with a small error toast — but 99% of the time the user never sees the correction.

That second path is *optimistic updating*: you assume the mutation will succeed, reflect the outcome immediately, and have a recovery plan ready if you're wrong.

The word "optimistic" is load-bearing. You are not faking data permanently. You are making a *bet* on the most likely outcome and keeping your chips ready to pull back.

TanStack Query gives you two betting tables:

1. **The variables table** — you never touch the cache at all. You just read `isPending` and the `variables` that the mutation received, and render a temporary item from those. Zero rollback complexity, because nothing in the cache changed.

2. **The cache table** — you reach into the cache, modify it directly with `setQueryData`, and keep a snapshot of the old value so you can restore it in `onError`. Every component subscribed to that query key sees the optimistic result immediately, and every component gets corrected on failure.

Knowing which table to sit at is most of the skill.

---

## What's actually happening

### The mutation lifecycle

Every `useMutation` call runs its callbacks in a deterministic order:

```
mutate(variables) is called
  → onMutate(variables)       fires synchronously before the network call
  → mutationFn(variables)     the actual async work begins
      if success → onSuccess(data, variables, context)
      if failure → onError(error, variables, context)
  → onSettled(data|undefined, error|null, variables, context)   always fires
```

The key insight: `onMutate` runs *before* the network call. That's your window to change the cache before the server has spoken. Whatever `onMutate` *returns* becomes the `context` argument received by `onError` and `onSettled`. This is the rollback contract: snapshot your data in `onMutate`, return it, receive it back in `onError`.

```mermaid
sequenceDiagram
  participant UI as Component
  participant Mut as useMutation
  participant Cache as Query Cache
  participant Server

  UI->>Mut: mutate()
  Mut->>Cache: cancelQueries(key)
  Mut->>Cache: getQueryData(key), snapshot saved
  Mut->>Cache: setQueryData(key, optimistic value)
  Cache-->>UI: subscribers re-render instantly
  Mut->>Server: mutationFn request
  Server-->>Mut: request fails
  Mut->>Cache: setQueryData(key, snapshot), rollback
  Mut->>Cache: invalidateQueries(key)
  Cache->>Server: background refetch
  Server-->>Cache: fresh data
  Cache-->>UI: subscribers re-render with server truth
```

*The `onMutate` → `onError` → `onSettled` sequence: optimistic write, rollback on failure, then a refetch that reconciles the cache with the server either way.*

### The in-flight refetch race

Here is the gotcha that breaks naïve optimistic code. Suppose you:

1. Set optimistic data in the cache.
2. A background refetch (triggered by window focus or `staleTime: 0`) completes while your mutation is still pending.
3. That refetch writes the old server data back over your optimistic update.
4. Your mutation eventually succeeds and the UI briefly shows the pre-optimistic value.

The fix is `cancelQueries`. You call `await queryClient.cancelQueries({ queryKey: [...] })` at the *start* of `onMutate`, which signals any in-flight requests for that key to abort. TanStack Query uses AbortController under the hood; any fetch that honors the abort signal will stop. You must `await` it — if you don't, the cancel and the optimistic write race each other and you can still get overwritten.

### Variables strategy: how it avoids the race

The variables approach does not touch the cache, so there is no race to worry about. The mutation exposes `{ isPending, variables }` directly on the mutation object. While `isPending` is true, you synthesize a fake list item from `variables` in your render function. When `isPending` goes false (success or error), that item disappears and the real cache data takes over. Rollback is automatic: when the mutation errors, `isPending` becomes false and the fake item vanishes.

The trade-off: only the component that owns the `useMutation` call (or components that use `useMutationState` with a shared `mutationKey`) can see the optimistic item. The cache approach broadcasts to every subscriber automatically.

### Cache strategy: the four-step pattern

```
onMutate:
  1. await cancelQueries(key)         — kill in-flight refetches
  2. snapshot = getQueryData(key)     — photograph current state
  3. setQueryData(key, newState)      — write optimistic value
  4. return { snapshot }              — hand the photo to onError

onError:
  5. setQueryData(key, context.snapshot)   — restore the photo

onSettled:
  6. invalidateQueries(key)           — sync with the real server state
```

Step 6 in `onSettled` (not `onSuccess`) is deliberate. If you invalidate only in `onSuccess`, a failed mutation leaves stale data in the cache after the rollback. `onSettled` always fires, so the invalidation always fires — even after a rollback — and the server state is the final authority.

---

## The workflow (copy this)

### Choosing your strategy

| Situation | Use |
|---|---|
| One component shows the optimistic UI | Variables approach |
| Multiple components show the same data | Cache approach |
| List you're appending to | Variables or cache-append |
| Toggling a property on a single item | Cache approach (item-level key) |
| You need retry-on-error UX for free | Variables approach (variables persist on error) |

### Step-by-step for the variables approach

1. Call `useMutation` with your `mutationFn`. Add `onSettled: () => queryClient.invalidateQueries(...)`.
2. Destructure `{ mutate, isPending, variables, isError }` from the mutation.
3. In your JSX, render the real list from the query, then conditionally render one extra item derived from `variables` when `isPending` is true.
4. Optionally render an error state (with retry button) when `isError` is true. Note: `variables` persists when there's an error, so you can reuse it in the retry button.
5. Done. No cache touching, no rollback code.

### Step-by-step for the cache approach

1. Get `queryClient` from `useQueryClient()` at the top of your component.
2. Call `useMutation` with three lifecycle callbacks: `onMutate`, `onError`, `onSettled`.
3. In `onMutate`:
   - `await queryClient.cancelQueries({ queryKey: ['your', 'key'] })`
   - `const snapshot = queryClient.getQueryData(['your', 'key'])`
   - `queryClient.setQueryData(['your', 'key'], /* your optimistic value */)`
   - `return { snapshot }`
4. In `onError`:
   - `queryClient.setQueryData(['your', 'key'], context.snapshot)`
5. In `onSettled`:
   - `queryClient.invalidateQueries({ queryKey: ['your', 'key'] })`
6. To test the rollback: make your `mutationFn` throw unconditionally and click the button. The UI should flicker to the optimistic state then immediately return to the original.

---

## Produce the artifact

Below are two complete, runnable implementations of an optimistic "liked" toggle on a post. The first uses variables. The second uses the cache approach with a forced failure to demonstrate rollback.

### Setup (shared)

```tsx
// types.ts
export interface Post {
  id: number;
  title: string;
  liked: boolean;
  likeCount: number;
}

// api.ts  — replace with your real fetch
export async function fetchPost(id: number): Promise<Post> {
  const res = await fetch(`/api/posts/${id}`);
  if (!res.ok) throw new Error('Failed to fetch post');
  return res.json();
}

export async function toggleLike(id: number): Promise<Post> {
  const res = await fetch(`/api/posts/${id}/like`, { method: 'POST' });
  if (!res.ok) throw new Error('Failed to toggle like');
  return res.json();
}

// For forced-failure testing — swap in place of toggleLike
export async function toggleLikeAlwaysFails(_id: number): Promise<Post> {
  await new Promise((r) => setTimeout(r, 300)); // simulate latency
  throw new Error('Simulated server failure');
}
```

---

### Implementation A — Variables approach

```tsx
// LikeButtonVariables.tsx
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { fetchPost, toggleLike } from './api';
import type { Post } from './types';

export function LikeButtonVariables({ postId }: { postId: number }) {
  const queryClient = useQueryClient();

  const { data: post } = useQuery<Post>({
    queryKey: ['post', postId],
    queryFn: () => fetchPost(postId),
  });

  const { mutate, isPending, variables, isError } = useMutation({
    mutationFn: () => toggleLike(postId),
    // Invalidate so the server's real state takes over after mutation settles
    onSettled: () =>
      queryClient.invalidateQueries({ queryKey: ['post', postId] }),
  });

  if (!post) return <p>Loading…</p>;

  // While pending, derive what the UI *should* look like from variables.
  // variables here is undefined (no args passed to mutate), so we derive
  // from the current post state — the toggle is deterministic.
  const displayLiked = isPending ? !post.liked : post.liked;
  const displayCount = isPending
    ? post.liked
      ? post.likeCount - 1
      : post.likeCount + 1
    : post.likeCount;

  return (
    <div>
      <h2>{post.title}</h2>
      <button
        onClick={() => mutate()}
        disabled={isPending}
        style={{ color: displayLiked ? 'red' : 'gray' }}
      >
        {displayLiked ? '♥' : '♡'} {displayCount}
      </button>
      {isError && (
        <p style={{ color: 'red' }}>
          Failed to save.{' '}
          <button onClick={() => mutate()}>Retry</button>
        </p>
      )}
    </div>
  );
}
```

**What to observe:** Click the button. The heart and count update instantly. Open the Network tab and throttle to Slow 3G. The button is disabled during the request (avoiding double-submit), the display flips immediately, and when the request completes the cache is invalidated and the real server value loads. If you swap in `toggleLikeAlwaysFails`, the heart reverts automatically when `isPending` returns to false and `isError` becomes true.

---

### Implementation B — Cache approach with forced failure

```tsx
// LikeButtonCache.tsx
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { fetchPost, toggleLikeAlwaysFails } from './api';
import type { Post } from './types';

export function LikeButtonCache({ postId }: { postId: number }) {
  const queryClient = useQueryClient();

  const { data: post } = useQuery<Post>({
    queryKey: ['post', postId],
    queryFn: () => fetchPost(postId),
  });

  const { mutate, isPending } = useMutation({
    // Deliberately always fails — proves the rollback path
    mutationFn: () => toggleLikeAlwaysFails(postId),

    onMutate: async () => {
      // Step 1: kill any in-flight refetch that could overwrite our optimistic update
      await queryClient.cancelQueries({ queryKey: ['post', postId] });

      // Step 2: photograph the current cache value
      const snapshot = queryClient.getQueryData<Post>(['post', postId]);

      // Step 3: write the optimistic value directly into the cache
      queryClient.setQueryData<Post>(['post', postId], (old) => {
        if (!old) return old;
        return {
          ...old,
          liked: !old.liked,
          likeCount: old.liked ? old.likeCount - 1 : old.likeCount + 1,
        };
      });

      // Step 4: return the snapshot so onError can restore it
      return { snapshot };
    },

    onError: (_err, _variables, context) => {
      // Step 5: restore the snapshot — the UI heals immediately
      if (context?.snapshot) {
        queryClient.setQueryData(['post', postId], context.snapshot);
      }
    },

    onSettled: () => {
      // Step 6: always re-sync with the server, success or failure
      queryClient.invalidateQueries({ queryKey: ['post', postId] });
    },
  });

  if (!post) return <p>Loading…</p>;

  return (
    <div>
      <h2>{post.title}</h2>
      <button
        onClick={() => mutate()}
        disabled={isPending}
        style={{ color: post.liked ? 'red' : 'gray' }}
      >
        {post.liked ? '♥' : '♡'} {post.likeCount}
      </button>
      <p style={{ fontSize: 12, color: '#999' }}>
        (This mutationFn always fails — watch the rollback)
      </p>
    </div>
  );
}
```

**What to observe:**

1. Click the button. The heart and count change *instantly* — `setQueryData` in `onMutate` updates every subscriber to `['post', postId]` synchronously.
2. 300 ms later the simulated failure fires.
3. `onError` calls `setQueryData` with the snapshot, restoring the original value. The heart reverts.
4. `onSettled` calls `invalidateQueries`, which triggers a real network fetch to confirm the server state.

Open the TanStack Query Devtools during this. You will see the cache value toggle between the optimistic and real values — it is the clearest way to understand what these three callbacks are doing to the store.

---

### Cross-component optimistic updates (variables approach extended)

When the variables approach needs to reach beyond one component, use `useMutationState` with a shared `mutationKey`:

```tsx
// Anywhere in the tree — reads the in-flight variables of the 'like' mutation
import { useMutationState } from '@tanstack/react-query';

function LikeCountSidebar({ postId }: { postId: number }) {
  const pendingLikes = useMutationState({
    filters: { mutationKey: ['like', postId], status: 'pending' },
    select: (mutation) => mutation.state.variables,
  });

  const hasPendingLike = pendingLikes.length > 0;
  // Use hasPendingLike to adjust your sidebar display…
}

// In the component that owns the mutation:
const { mutate } = useMutation({
  mutationKey: ['like', postId],   // ← required for useMutationState to find it
  mutationFn: () => toggleLike(postId),
  onSettled: () => queryClient.invalidateQueries({ queryKey: ['post', postId] }),
});
```

---

## Pitfalls

### 1. Forgetting to `await` cancelQueries

```tsx
// WRONG — the cancel races the setQueryData
onMutate: async (newTodo) => {
  queryClient.cancelQueries({ queryKey: ['todos'] }); // no await!
  queryClient.setQueryData(['todos'], (old) => [...old, newTodo]);
},
```

```tsx
// CORRECT
onMutate: async (newTodo) => {
  await queryClient.cancelQueries({ queryKey: ['todos'] });
  queryClient.setQueryData(['todos'], (old) => [...old, newTodo]);
},
```

Without the await, an in-flight refetch can complete after your `setQueryData` and overwrite your optimistic value. You get a flash of old data, which is exactly the race condition optimistic updates are supposed to eliminate.

---

### 2. Invalidating in `onSuccess` instead of `onSettled`

```tsx
// WRONG — if mutation fails, the rolled-back data is never re-synced
onSuccess: () => queryClient.invalidateQueries({ queryKey: ['todos'] }),
onError: (err, _, context) => queryClient.setQueryData(['todos'], context.snapshot),
```

```tsx
// CORRECT — invalidate regardless of outcome
onSettled: () => queryClient.invalidateQueries({ queryKey: ['todos'] }),
```

If you only invalidate on success and the mutation fails, after the rollback your cache holds the pre-optimistic snapshot — which is correct, but it was never freshly fetched from the server. The rollback data could be stale. `onSettled` guarantees a fresh fetch after every outcome.

---

### 3. Not returning the snapshot from `onMutate`

```tsx
// WRONG — context is undefined in onError, rollback silently fails
onMutate: async (newTodo) => {
  await queryClient.cancelQueries({ queryKey: ['todos'] });
  const snapshot = queryClient.getQueryData(['todos']);
  queryClient.setQueryData(['todos'], (old) => [...old, newTodo]);
  // forgot: return { snapshot }
},
onError: (_err, _vars, context) => {
  queryClient.setQueryData(['todos'], context?.snapshot); // undefined!
},
```

```tsx
// CORRECT
onMutate: async (newTodo) => {
  await queryClient.cancelQueries({ queryKey: ['todos'] });
  const snapshot = queryClient.getQueryData(['todos']);
  queryClient.setQueryData(['todos'], (old) => [...old, newTodo]);
  return { snapshot }; // ← mandatory
},
```

This is the most common beginner mistake. The rollback will never execute, making your "optimistic" update permanent even on failure.

---

### 4. Optimistically updating the wrong key granularity

If your app uses both `['todos']` (list) and `['todos', id]` (single item) query keys, a mutation that updates one item needs to update both. Updating only the list key leaves the detail view stale; updating only the item key leaves the list stale.

```tsx
onMutate: async (updatedTodo) => {
  await queryClient.cancelQueries({ queryKey: ['todos'] });
  await queryClient.cancelQueries({ queryKey: ['todos', updatedTodo.id] });

  const snapshotList = queryClient.getQueryData(['todos']);
  const snapshotItem = queryClient.getQueryData(['todos', updatedTodo.id]);

  queryClient.setQueryData(['todos'], (old: Todo[]) =>
    old.map((t) => (t.id === updatedTodo.id ? updatedTodo : t))
  );
  queryClient.setQueryData(['todos', updatedTodo.id], updatedTodo);

  return { snapshotList, snapshotItem };
},
onError: (_err, updatedTodo, context) => {
  queryClient.setQueryData(['todos'], context?.snapshotList);
  queryClient.setQueryData(['todos', updatedTodo.id], context?.snapshotItem);
},
```

---

### 5. Confusing `variables` availability in the variables approach

In the variables approach, `variables` is the argument you passed to `mutate(...)`. If you call `mutate()` with no argument, `variables` is `undefined`. You must derive your optimistic display from the current query data plus the known intent of the mutation (e.g., "we know this is a toggle, so flip the current value"). If you need rich optimistic display from complex arguments, pass them explicitly: `mutate({ liked: !post.liked, likeCount: post.likeCount + 1 })`.

---

### 6. Triggering multiple in-flight mutations simultaneously

The cache approach is not automatically safe when the user clicks a toggle button twice before the first request settles. The second `onMutate` will snapshot the already-optimistic value (not the real server value), and if either mutation fails, the rollback restores an already-mutated snapshot. Avoid this by disabling the trigger while `isPending` is true, or by maintaining a mutation queue.

---

## Terms used

**Optimistic update** — Writing the expected post-mutation state to the UI before the server confirms, under the assumption that the mutation will succeed.

**Rollback** — Restoring the pre-mutation state when the server returns a failure, so the UI reflects reality.

**`onMutate`** — A `useMutation` callback that fires synchronously before the `mutationFn`. Whatever it returns becomes the `context` argument in `onError` and `onSettled`.

**`cancelQueries`** — A `queryClient` method that aborts in-flight network requests for a given query key, preventing a slow refetch from overwriting optimistic data.

**`getQueryData`** — Synchronously reads the current cached value for a query key without triggering a fetch.

**`setQueryData`** — Synchronously writes a value directly into the cache for a query key, immediately notifying all subscribers. This is what makes optimistic updates propagate instantly.

**`context`** — The third argument to `onError` and `onSettled` (and the fourth in `onSuccess`). It is exactly what `onMutate` returned. The conventional use is to carry the snapshot for rollback.

**`onSettled`** — A `useMutation` callback that fires after `onError` or `onSuccess` (whichever applied). The correct place to call `invalidateQueries` because it always runs regardless of mutation outcome.

**`variables`** — In the context of `useMutation`, the argument passed to `mutate(...)`. Exposed on the mutation object as `mutation.variables`; accessible while the mutation is pending or errored.

**`isPending`** — Boolean on the mutation object; true while `mutationFn` is in flight. The signal used in the variables approach to show/hide the synthetic optimistic UI item.

**`useMutationState`** — Hook that reads mutation state (including `variables`) from anywhere in the component tree, given a `mutationKey`. Allows the variables approach to reach beyond the component that owns the mutation.

**Race condition (optimistic updates)** — The scenario where an in-flight background refetch completes after you've written optimistic data, overwriting your optimistic state with stale server data. Solved by `await cancelQueries(...)` at the top of `onMutate`.

---

## Going deeper

- **Official docs:** [Optimistic Updates — TanStack Query React](https://tanstack.com/query/v5/docs/framework/react/guides/optimistic-updates) — the authoritative source for both patterns, including `useMutationState` examples.
- **Mutation callbacks in depth:** Read the full `useMutation` reference to understand how `onSuccess`, `onError`, `onSettled` interact when you define them both on `useMutation` and on individual `mutate(...)` call sites — they stack and fire in order.
- **Devtools:** Install `@tanstack/react-query-devtools` and keep it open while practicing these patterns. Watching the cache value flip during the optimistic write and rollback is the fastest way to build an accurate mental model.

**Bridge to L06:** The next lesson covers pagination and infinite queries — two patterns that make the "keep previous data visible while new data loads" problem concrete. The `placeholderData: keepPreviousData` option you'll meet there is a read-only cousin of the optimistic-write pattern: same idea of showing something instantly while you wait, different mechanism.
