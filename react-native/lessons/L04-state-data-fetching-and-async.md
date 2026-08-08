# State, Data Fetching, and Async

> **Two kinds of state, two different tools**: Ephemeral UI state lives in `useState`; server-derived state lives in a cache — confusing the two is the root of most async bugs in React Native.

**Tier:** Intermediate  ·  **Lesson handle:** Build a screen that fetches a remote list with proper loading/empty/error UI, persists the user's last filter across app restarts, and performs one mutation with an optimistic update that rolls back on failure.

---

## Intuition

Imagine you work at a library. Two very different things are happening in parallel:

1. **You** are deciding which shelf to walk to, whether to carry a basket, and how to sort the books you pick up. These decisions exist only in your head — the library doesn't care, and if you go home and come back tomorrow, you start fresh. That is **ephemeral UI state**.

2. **The catalog** — what books exist, which are checked out, what their ratings are — lives on the library's server. Your app didn't create that data, it just requested a copy. The copy might be stale; the source of truth is always the server. That is **server state** (also called remote state or cached server state).

Most beginners manage both with `useState`. That works fine until you open a second screen that needs the same list, or you background the app for ten minutes, or the network request fails halfway through an optimistic update. Then the cracks show up everywhere at once.

The mental shift: **stop thinking about fetching as "get data and put it in state."** Think about it as "subscribe to a slot in a shared cache that automatically knows when data is fresh, stale, or missing." The library catalog metaphor continues: you don't photocopy every page and manage your own filing system — you trust the card catalog and just ask for what you need.

---

## What's actually happening

### The two buckets of state

**Ephemeral UI state** is anything that only affects the current render and doesn't need to survive navigation or app restarts:
- Which tab is active
- Whether a modal is open
- What the user has typed so far in a search field
- Accordion open/closed

`useState` and `useReducer` are exactly right for these. They are fast, local, and zero-overhead. Do not reach for a global state library for things in this bucket.

**Server / cached state** has a completely different lifecycle:
- It was fetched asynchronously
- It can go stale (the server has newer data)
- It is often needed by multiple screens simultaneously
- It should survive brief navigation events but eventually expire
- Failed mutations need to be rolled back

React's built-in hooks have no concept of staleness, background refetching, deduplication, or rollback. You end up implementing those yourself, badly, in `useEffect`. That is the well-known "useEffect data-fetching" trap.

### What a server-cache library actually does

Libraries in this category (TanStack Query — formerly React Query — is the dominant choice; SWR is a lighter alternative) maintain an in-memory key/value cache. Each key is usually a tuple that describes the data: `['tasks', userId, filter]`. When any component subscribes to a key, the library:

1. Checks the cache. If fresh data exists, returns it immediately — zero network round trip.
2. If data is absent or stale, fires a background fetch.
3. Re-renders every subscriber when new data arrives.
4. Deduplicates — ten components subscribing to the same key trigger one request.
5. Automatically refetches on window focus and network reconnect (configurable).
6. Tracks `isLoading`, `isFetching`, `isError`, `data`, `error` — you get structured async state for free.

For mutations, the library gives you `useMutation`. This separates "I am sending a write to the server" from "I am reading cached data." The mutation hook handles optimistic updates with a standard pattern: snapshot the old cache, write the optimistic value immediately, fire the request, and on failure restore the snapshot.

```mermaid
sequenceDiagram
    participant C as Component
    participant Q as Query cache
    participant S as Server

    C->>Q: subscribe to key
    alt fresh data cached
        Q-->>C: return cached data, no request
    else absent or stale
        Q->>S: background fetch
        S-->>Q: response
        Q-->>C: re-render with new data
    end
```

*A subscriber gets an instant answer from the cache, or a background fetch if the data is missing or stale.*

### Local persistence: AsyncStorage and SecureStore

Cached server state lives in memory — it disappears when the app process is killed. For user preferences, filter selections, auth tokens, and onboarding flags, you need a persistent key/value store.

React Native ships without built-in persistence (unlike the web's `localStorage`). Two options cover 95% of cases:

- **AsyncStorage** (community package `@react-native-async-storage/async-storage`): Simple string key → string value, async, not encrypted. Use for non-sensitive preferences — filter selections, theme, onboarding flags. Verify the current community package name and installation steps in the official docs before installing.

- **Expo SecureStore** (or the community equivalent for bare projects): Stores values in the device keychain/keystore, encrypted at rest. Use for auth tokens, refresh tokens, secrets. Values are per-device and not backed up by default (configurable). Verify availability and API surface against current Expo docs.

Both APIs are promise-based. Neither is fast enough to call synchronously on the critical render path — read from them once at startup, hydrate your state, then keep the in-memory value as the source of truth, writing back to storage on change.

### The JavaScript event loop and `useEffect`

React Native's JS thread runs on a single-threaded event loop (same model as the browser). Every `await` yields control back to the loop, so your fetch does not block the UI. What it does do is schedule a state update that will trigger a re-render. That re-render happens asynchronously — there is no guarantee about when, relative to user interaction.

`useEffect` runs after the component has painted. It is the right place to start a fetch *only* if you are not using a server-cache library. If you are using TanStack Query, `useEffect` for data fetching disappears almost entirely — the query hook handles it. The only legitimate `useEffect` uses in a data-fetching screen are: subscribing to a native event, starting a timer, or syncing something to storage.

---

## The workflow (copy this)

Follow these steps to build the artifact described in this lesson.

**1. Install dependencies**

```bash
# Server-cache library
npx expo install @tanstack/react-query

# Local storage
npx expo install @react-native-async-storage/async-storage
```

Always check the project's docs for the current installation command — Expo-managed projects may need `expo install` instead of `npm install` so that compatible versions are selected.

**2. Wrap the app in a QueryClient provider**

In your root file (often `App.tsx` or the root layout in Expo Router):

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 1000 * 60 * 5, // 5 minutes — tune per resource
      retry: 2,
    },
  },
});

export default function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <RootNavigator />
    </QueryClientProvider>
  );
}
```

`staleTime` is the most important tuning knob. Zero means "always refetch in the background on mount." Five minutes means "trust the cache for five minutes." Pick based on how frequently your data changes.

**3. Build a query hook**

Keep network logic out of components. One hook per resource:

```tsx
// hooks/useTasks.ts
import { useQuery } from '@tanstack/react-query';

export type Task = {
  id: string;
  title: string;
  done: boolean;
  category: string;
};

async function fetchTasks(filter: string): Promise<Task[]> {
  const url = filter
    ? `https://api.example.com/tasks?category=${filter}`
    : `https://api.example.com/tasks`;

  const res = await fetch(url);
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

export function useTasks(filter: string) {
  return useQuery({
    queryKey: ['tasks', filter],   // changes in filter = new cache slot
    queryFn: () => fetchTasks(filter),
  });
}
```

Note how `queryKey` includes `filter`. Changing the filter automatically triggers a new fetch and caches results under a different key — so switching back to a previous filter is instant (cache hit).

**4. Persist the filter with AsyncStorage**

Rather than a raw `useEffect` scatter, encapsulate persistence in a hook:

```tsx
// hooks/usePersistedFilter.ts
import { useState, useEffect } from 'react';
import AsyncStorage from '@react-native-async-storage/async-storage';

const FILTER_KEY = 'tasks:filter';

export function usePersistedFilter(defaultFilter = '') {
  const [filter, setFilterState] = useState(defaultFilter);
  const [hydrated, setHydrated] = useState(false);

  // Load from storage on mount
  useEffect(() => {
    AsyncStorage.getItem(FILTER_KEY).then((stored) => {
      if (stored !== null) setFilterState(stored);
      setHydrated(true);
    });
  }, []);

  // Persist on every change (after hydration)
  function setFilter(next: string) {
    setFilterState(next);
    AsyncStorage.setItem(FILTER_KEY, next);
  }

  return { filter, setFilter, hydrated };
}
```

The `hydrated` flag is essential. Without it, the component renders with `defaultFilter` first, starts a query, then immediately changes the filter to the stored value — causing a redundant fetch and a flash of wrong content.

**5. Build a mutation hook**

```tsx
// hooks/useCompleteTask.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { Task } from './useTasks';

async function completeTask(taskId: string): Promise<Task> {
  const res = await fetch(`https://api.example.com/tasks/${taskId}/complete`, {
    method: 'POST',
  });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

export function useCompleteTask(filter: string) {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: completeTask,

    onMutate: async (taskId) => {
      // Cancel any in-flight refetches so they don't overwrite the optimistic value
      await queryClient.cancelQueries({ queryKey: ['tasks', filter] });

      // Snapshot current data for rollback
      const previous = queryClient.getQueryData<Task[]>(['tasks', filter]);

      // Optimistically mark the task done in the cache
      queryClient.setQueryData<Task[]>(['tasks', filter], (old) =>
        old?.map((t) => (t.id === taskId ? { ...t, done: true } : t)) ?? []
      );

      return { previous };
    },

    onError: (_err, _taskId, context) => {
      // Restore the snapshot
      if (context?.previous) {
        queryClient.setQueryData(['tasks', filter], context.previous);
      }
    },

    onSettled: () => {
      // Always refetch after mutation so the cache matches the server
      queryClient.invalidateQueries({ queryKey: ['tasks', filter] });
    },
  });
}
```

The three lifecycle callbacks — `onMutate`, `onError`, `onSettled` — are the full optimistic-update pattern. Every optimistic mutation should have all three.

```mermaid
sequenceDiagram
    participant U as User
    participant Cache as Query cache
    participant S as Server

    U->>Cache: mutate(taskId)
    Cache->>Cache: onMutate, cancel in-flight queries
    Cache->>Cache: snapshot previous data
    Cache->>Cache: write optimistic value
    Cache-->>U: UI updates instantly
    Cache->>S: send mutation request
    alt request fails
        S-->>Cache: error
        Cache->>Cache: onError, restore snapshot
    else request succeeds
        S-->>Cache: success
    end
    Cache->>Cache: onSettled, invalidate query
    Cache->>S: background refetch
    S-->>Cache: fresh data
```

*The UI updates before the server responds, then either keeps the optimistic value or rolls it back once the request settles.*

**6. Compose the screen**

```tsx
// screens/TaskListScreen.tsx
import { View, Text, FlatList, TouchableOpacity, ActivityIndicator, StyleSheet } from 'react-native';
import { useTasks } from '../hooks/useTasks';
import { useCompleteTask } from '../hooks/useCompleteTask';
import { usePersistedFilter } from '../hooks/usePersistedFilter';

const FILTERS = ['', 'work', 'personal', 'errands'];

export function TaskListScreen() {
  const { filter, setFilter, hydrated } = usePersistedFilter('');
  const { data: tasks, isLoading, isError, error, refetch } = useTasks(filter);
  const completeTask = useCompleteTask(filter);

  // Don't render anything until storage has been read
  if (!hydrated) return null;

  return (
    <View style={styles.container}>

      {/* Filter bar */}
      <View style={styles.filterRow}>
        {FILTERS.map((f) => (
          <TouchableOpacity
            key={f || 'all'}
            style={[styles.chip, filter === f && styles.chipActive]}
            onPress={() => setFilter(f)}
          >
            <Text style={styles.chipText}>{f || 'All'}</Text>
          </TouchableOpacity>
        ))}
      </View>

      {/* Async state branches */}
      {isLoading && (
        <View style={styles.center}>
          <ActivityIndicator size="large" />
          <Text style={styles.hint}>Loading tasks…</Text>
        </View>
      )}

      {isError && (
        <View style={styles.center}>
          <Text style={styles.errorText}>Could not load tasks.</Text>
          <Text style={styles.hint}>{(error as Error).message}</Text>
          <TouchableOpacity onPress={() => refetch()} style={styles.retryBtn}>
            <Text>Retry</Text>
          </TouchableOpacity>
        </View>
      )}

      {!isLoading && !isError && tasks?.length === 0 && (
        <View style={styles.center}>
          <Text style={styles.hint}>No tasks for this filter.</Text>
        </View>
      )}

      {!isLoading && !isError && tasks && tasks.length > 0 && (
        <FlatList
          data={tasks}
          keyExtractor={(item) => item.id}
          renderItem={({ item }) => (
            <TouchableOpacity
              style={[styles.row, item.done && styles.rowDone]}
              onPress={() => completeTask.mutate(item.id)}
              disabled={item.done}
            >
              <Text style={item.done ? styles.doneText : styles.rowText}>
                {item.title}
              </Text>
            </TouchableOpacity>
          )}
        />
      )}

    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, backgroundColor: '#fff' },
  filterRow: { flexDirection: 'row', padding: 12, gap: 8 },
  chip: { paddingHorizontal: 14, paddingVertical: 6, borderRadius: 16, backgroundColor: '#eee' },
  chipActive: { backgroundColor: '#3b82f6' },
  chipText: { fontSize: 13 },
  center: { flex: 1, alignItems: 'center', justifyContent: 'center', gap: 8 },
  hint: { color: '#888', fontSize: 14 },
  errorText: { fontSize: 16, fontWeight: '600', color: '#dc2626' },
  retryBtn: { marginTop: 8, padding: 10, backgroundColor: '#eee', borderRadius: 8 },
  row: { padding: 16, borderBottomWidth: StyleSheet.hairlineWidth, borderBottomColor: '#eee' },
  rowDone: { opacity: 0.4 },
  rowText: { fontSize: 16 },
  doneText: { fontSize: 16, textDecorationLine: 'line-through', color: '#888' },
});
```

```mermaid
flowchart TD
    A[hydrated?] -->|no| B[render null]
    A -->|yes| C[isLoading?]
    C -->|yes| D[spinner + Loading text]
    C -->|no| E[isError?]
    E -->|yes| F[error text + retry button]
    E -->|no| G["tasks.length === 0?"]
    G -->|yes| H[empty state text]
    G -->|no| I[render FlatList]
```

*The screen renders exactly one of these branches at a time, in this order.*

**7. Test the async states deliberately**

Do not just test the happy path. Exercise every branch before calling this done:

- Kill the network in the iOS/Android simulator. Does the error state render? Does retry work?
- Reduce network speed to "Slow 3G" (Xcode's Network Link Conditioner or Android Studio's emulator settings). Does the loading spinner appear long enough to be visible?
- Tap "complete" on a task. Does it update instantly (optimistic)? Restore your mock API to return an error — does the task revert?
- Close and reopen the app. Does the selected filter survive?
- Change the filter before the previous fetch completes. Does the UI stay coherent (no stale data flashing)?

---

## Produce the artifact

Below is the complete file tree for this lesson's deliverable. The implementation above already covers the code; this section shows you what a clean module boundary looks like.

```
src/
  hooks/
    useTasks.ts              ← query hook + Task type
    useCompleteTask.ts       ← mutation hook with optimistic update
    usePersistedFilter.ts    ← AsyncStorage-backed filter state
  screens/
    TaskListScreen.tsx       ← composes all three hooks
  App.tsx                    ← QueryClientProvider wraps everything
```

**Acceptance criteria for your version:**

- [ ] Loading spinner appears while data is in-flight
- [ ] Error state shows message + retry button; retry triggers a refetch
- [ ] Empty state shows when the filtered list is empty (not the error state)
- [ ] Changing the filter while a fetch is in-flight does not show stale results
- [ ] Completing a task marks it done immediately (optimistic), before the server responds
- [ ] Simulated server failure causes the task to revert to undone
- [ ] After a mutation settles, the list re-fetches silently in the background
- [ ] Closing and reopening the app restores the last selected filter
- [ ] No `useEffect` data-fetching code exists outside of the persistence hook

---

## Pitfalls

### 1. Fetching in `useEffect` with `useState`

**Mistake:**
```tsx
const [tasks, setTasks] = useState([]);
const [loading, setLoading] = useState(false);

useEffect(() => {
  setLoading(true);
  fetch('/tasks').then(r => r.json()).then(data => {
    setTasks(data);
    setLoading(false);
  });
}, [filter]);
```

This has at least four bugs: no cleanup (response can arrive after unmount), no deduplication, no error handling (`.catch` missing), and loading resets to `false` even if the component unmounted. You will rewrite this every time.

**Fix:** Use `useQuery`. The hook handles all of this. If you genuinely cannot use a library, at minimum return a cleanup flag from the effect and cancel the request with an `AbortController`.

---

### 2. Forgetting the `hydrated` guard on persisted state

**Mistake:** Rendering the query — and especially starting the network request — before AsyncStorage has resolved means your component fires a fetch with `filter = ''` (default), then immediately changes to `filter = 'work'` (stored value). You get two requests, a flicker, and potentially wrong data displayed.

**Fix:** Return `null` (or a splash screen) until `hydrated` is `true`. The delay is a single async storage read — imperceptible to users, but it prevents the double-fetch.

---

### 3. Mutable `queryKey` arrays

**Mistake:**
```tsx
// This object reference changes every render — breaks deduplication
queryKey: ['tasks', { filter, page }],
```

**Fix:** TanStack Query serializes query keys deeply, so the above actually works — but avoid putting class instances, functions, or non-serializable values in the key. Keep keys as arrays of primitives or plain objects.

---

### 4. Missing `await queryClient.cancelQueries` in `onMutate`

**Mistake:** Starting the optimistic update without canceling in-flight queries. A background refetch that was already in-flight can arrive after you write the optimistic value and overwrite it with stale server data — making it look like the mutation never happened.

**Fix:** Always `await queryClient.cancelQueries(...)` as the first line of `onMutate`. This is not optional.

---

### 5. Not invalidating after mutation settles

**Mistake:** Relying entirely on the optimistic update and never re-syncing with the server. The optimistic value might differ from what the server actually committed (e.g., server sets `completedAt` timestamp you didn't populate).

**Fix:** Always call `queryClient.invalidateQueries` in `onSettled` (not `onSuccess` — `onSettled` runs on both success and error, so you always get a clean sync).

---

### 6. Using `SecureStore` for large non-sensitive data

**Mistake:** Storing a large JSON blob (task list, user profile) in SecureStore because "it's safer."

**Fix:** SecureStore has strict size limits per value (check current docs — the limit has changed across Expo versions). It is also significantly slower than AsyncStorage because it calls into the native keychain. Use it only for secrets. Cache data belongs in TanStack Query's in-memory cache plus, if offline support is needed, a dedicated SQLite or MMKV layer.

---

### 7. Treating `isLoading` and `isFetching` as the same thing

`isLoading` is `true` only on the very first load when there is no cached data. `isFetching` is `true` any time a request is in-flight — including background refetches where you already have data.

Showing a full-screen spinner on `isFetching` causes the list to disappear and reappear every time TanStack Query does a background refresh. Show a full-screen spinner only on `isLoading`; show a subtle inline indicator (a small spinner in the header, or a progress bar) on `isFetching && !isLoading`.

---

### 8. Forgetting error boundaries

A thrown error in a render function crashes the entire screen to a white screen with no recovery path. TanStack Query catches fetch errors and surfaces them through `isError` — but if your component throws during render (bad data shape, undefined access), you need a React error boundary around the screen.

This is especially important in React Native because there is no browser dev-tools equivalent telling a user what went wrong. A good error boundary shows a friendly message and a "Reload" button.

---

## Terms used

**Ephemeral UI state** — State that only matters for the current render session: modal visibility, input values, accordion positions. `useState` / `useReducer` are the right tools.

**Server state (cached server state)** — Data that originated on a remote server, is asynchronously fetched, can go stale, and needs to be shared across multiple components. A server-cache library like TanStack Query is the right tool.

**QueryClient** — The singleton object that owns the in-memory cache. It is created once and provided to the component tree via `QueryClientProvider`.

**queryKey** — An array that uniquely identifies a cache slot. Changing any element of the key is equivalent to requesting different data.

**staleTime** — How long (in milliseconds) a cached value is considered fresh. During this window, no background refetch is triggered. After it expires, the next mount triggers a background refetch while still returning the stale value immediately.

**useQuery** — The TanStack Query hook for reading data. Returns `{ data, isLoading, isFetching, isError, error, refetch }`.

**useMutation** — The TanStack Query hook for writing data. Returns `{ mutate, mutateAsync, isPending, isError }` and accepts `onMutate`, `onError`, `onSuccess`, `onSettled` callbacks.

**Optimistic update** — Writing the expected result to the cache immediately, before the server responds, so the UI feels instant. Rolled back if the server returns an error.

**Rollback** — Restoring the cache to its pre-mutation snapshot when a mutation fails. Implemented in the `onError` callback by writing the snapshot back via `queryClient.setQueryData`.

**invalidateQueries** — Marks one or more cache keys as stale, triggering a background refetch the next time any subscriber is active.

**AsyncStorage** — Community key/value store for React Native. String keys, string values, async API, not encrypted. Suitable for non-sensitive preferences.

**SecureStore** — Encrypted key/value storage backed by the device keychain (iOS) or keystore (Android). Suitable for secrets and tokens. Has per-value size limits — verify in current docs.

**hydrated** — A boolean flag indicating that an async storage read has completed and in-memory state reflects the persisted value. Render should be gated on this.

**AbortController** — Web API available in React Native's JS environment for canceling in-flight `fetch` requests. Useful if you are doing manual fetching without a library.

**isLoading vs isFetching** — `isLoading` is true only on first load (no cached data). `isFetching` is true any time a request is in-flight, including background refreshes.

---

## Going deeper

You now have a screen that is correct under the full range of real-world conditions: slow networks, failures, app restarts, and concurrent mutations. The next pressure point is scale.

**What to study next:**

- **Infinite scroll and pagination** — TanStack Query's `useInfiniteQuery` handles paginated APIs cleanly. This connects directly to the next lesson.
- **MMKV** — A high-performance key/value store (significantly faster than AsyncStorage) backed by C++ and available as a community package. Worth knowing for preference-heavy apps or when AsyncStorage's async nature creates hydration jank.
- **Offline-first with SQLite** — For apps that must work fully offline and sync later, a SQLite layer (via `expo-sqlite` or `op-sqlite`) replaces the in-memory cache as the persistence layer, with TanStack Query sitting in front of it.
- **Zustand or Jotai for shared ephemeral state** — When ephemeral state genuinely needs to be shared across many screens (e.g., a multi-step form, a global notification count that is not from the server), a lightweight atom-based library adds less ceremony than Redux and less magic than Context.
- **React Query DevTools** — Expo-compatible flipper plugins and the `@tanstack/query-devtools` package let you inspect the cache in real time. Learn this before you need to debug a subtle stale-data bug in staging.

**Bridge to the next rung:** Now that your data layer is correct, the next performance trap is the list itself. A FlatList rendering hundreds of complex items chokes the JS thread — not because of the network, not because of state management, but because of how much work happens per frame during scroll. Lesson 5 teaches you to measure first, then fix, rather than reaching for `memo` and `useCallback` reflexively.
