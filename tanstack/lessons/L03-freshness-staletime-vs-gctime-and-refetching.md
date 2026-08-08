# Freshness: staleTime vs gcTime and Refetch Triggers

> **Two separate clocks, two separate jobs**: `staleTime` controls how soon cached data is considered out of date; `gcTime` controls how long unused data is kept in memory at all.

**Tier:** Novice  ·  **Lesson handle:** Tune `staleTime` and `gcTime` on two queries to produce two deliberate behaviors — one that never refetches on focus and one that always does — and narrate why each refetch did or did not fire using the Devtools timeline.

---

## Intuition

Picture a newspaper left on your kitchen table.

The moment you finish reading it, it starts aging. After a day you consider it "stale" — you wouldn't use it to check last night's sports scores without verifying first. But you don't throw it in the recycling immediately; it sits there for a few more days in case someone else wants a glance. Eventually, if nobody picks it up, it goes in the bin.

TanStack Query models data exactly this way:

- **`staleTime`** is how long the newspaper is still considered "fresh enough." While it's fresh, nobody runs to the newsstand. The moment it goes stale, TanStack is *willing* to go get a newer copy — but only when an actual trigger occurs (a window focus, a component mount, a reconnect).
- **`gcTime`** is how long the newspaper sits on the table after everyone has left the kitchen. Once a query has no active subscribers, the countdown begins. When it expires, the entry is evicted from the cache entirely.

These are two entirely independent timers. A query can be stale but still in the cache. A query can be fresh and still get garbage collected if the component unmounts before `gcTime` expires (though that's rare in practice). The clocks run on different axes.

The other crucial insight is **stale-while-revalidate**: when data is stale and a trigger fires, TanStack does *not* hide the old data while it fetches. It serves what it has instantly and fetches silently in the background. Your user sees something immediately; the UI updates when the fresher data arrives. This is the whole reason cached data feels snappy.

---

## What's actually happening

### The fresh → stale transition

Every query result carries a `dataUpdatedAt` timestamp. When a fetch completes, TanStack starts an internal `staleTime` timer for that query. During this window the query is in the **fresh** state. Fresh data will not trigger a background refetch on any automatic trigger. The moment `staleTime` elapses, the query transitions to **stale**.

**Default:** `staleTime` is `0` milliseconds. This means data is considered stale the instant it arrives. That is intentional — the library's authors chose a safe default that favors correctness over performance. You opt into longer windows deliberately.

### Refetch triggers — what actually causes a fetch

Being stale is not the same as refetching. "Stale" only means "I am *willing* to refetch when a trigger fires." The triggers are:

| Trigger | Default | What it checks |
|---|---|---|
| `refetchOnMount` | `true` | Fires when a new component mounts that subscribes to a stale query |
| `refetchOnWindowFocus` | `true` | Fires when the browser tab regains focus and the query is stale |
| `refetchOnReconnect` | `true` | Fires when the browser reports it has regained a network connection |
| Manual `refetch()` | n/a | Always fetches regardless of staleness |

Each of these options accepts `true`, `false`, or `"always"`. The `"always"` value bypasses the staleness check entirely — the refetch fires even if the data is still fresh.

So the mental model for any automatic trigger is:

```
trigger fires → is the query stale? → yes → fetch in background
                                     → no  → do nothing
```

### The inactive → garbage collected transition

When every component that subscribes to a query unmounts, the query becomes **inactive**. At that moment, the `gcTime` countdown begins. If no component re-subscribes before the countdown expires, TanStack removes the query from the cache.

**Default:** `gcTime` is `5 minutes` (`1000 * 60 * 5` ms). This is long enough that navigating away and back on most apps will find the cache intact, but short enough that memory doesn't grow without bound. (Always confirm with the [current docs](https://tanstack.com/query/v5/docs/framework/react/reference/useQuery) as exact defaults can change across minor releases.)

### The interaction between the two timers

The timers do not interact at all. Here are the four states a cached entry can be in:

| State | staleTime running? | gcTime running? | What happens |
|---|---|---|---|
| Active + fresh | Yes (not expired) | No | No background refetch |
| Active + stale | Expired | No | Background refetch on next trigger |
| Inactive + fresh | Yes | Yes | Will be GC'd unless re-subscribed; no refetch if re-subscribed before stale |
| Inactive + stale | Expired | Yes | Will be GC'd; refetch fires on re-subscribe |

The key asymmetry: `gcTime` only runs while the query is *inactive*. The moment a component mounts and subscribes again, the GC countdown stops. If `staleTime` has elapsed in the meantime, a refetch fires immediately on mount.

```mermaid
stateDiagram-v2
  [*] --> Fresh: fetch resolves
  Fresh --> Stale: staleTime elapses
  Stale --> Fresh: trigger fires, refetch resolves
  Fresh --> Inactive: last observer unmounts
  Stale --> Inactive: last observer unmounts
  Inactive --> Fresh: re-subscribes, data still fresh
  Inactive --> Stale: re-subscribes, data now stale
  Inactive --> [*]: gcTime elapses, entry evicted
```

*`staleTime` governs the Fresh ↔ Stale transition while a query is active; `gcTime` only counts down once it goes inactive.*

### `placeholderData` and the `keepPreviousData` pattern

In TanStack Query v5, the old `keepPreviousData` option was removed and merged into `placeholderData`. The pattern is:

```ts
import { useQuery, keepPreviousData } from "@tanstack/react-query";

const { data, isPlaceholderData } = useQuery({
  queryKey: ["items", page],
  queryFn: () => fetchPage(page),
  placeholderData: keepPreviousData,
});
```

When `page` changes, the query key changes, which would normally cause a loading state. `placeholderData: keepPreviousData` tells TanStack to continue serving the previous page's data (as placeholder) while the new page fetches. The `isPlaceholderData` flag is `true` while you're seeing placeholder content — use it to show a subtle loading indicator without blanking the entire UI.

Note the v4→v5 rename: `isPreviousData` became `isPlaceholderData`.

### `fetchStatus` — the second axis

In v5, every query has two independent status dimensions:

- `status`: `"pending"` | `"success"` | `"error"` — describes the data
- `fetchStatus`: `"idle"` | `"fetching"` | `"paused"` — describes the network activity

A query in `status: "success"` and `fetchStatus: "fetching"` is doing a background revalidation — it has data to show but is silently refreshing. This is the stale-while-revalidate state made visible. The Devtools will display both, so you can always see what's actually happening.

---

## The workflow (copy this)

1. **Open your project from L02.** You should have a working `useQuery` call and the Devtools visible.

2. **Create two queries** in the same component (or two sibling components):
   - `queryA` — something that changes rarely (e.g., a list of product categories, site configuration)
   - `queryB` — something that changes often (e.g., a notification count, a live price)

3. **Set `staleTime` deliberately on each query:**
   ```ts
   // queryA: never refetch on focus — treat as practically static
   const categoryQuery = useQuery({
     queryKey: ["categories"],
     queryFn: fetchCategories,
     staleTime: 1000 * 60 * 10, // 10 minutes
   });

   // queryB: always refetch on focus — maximally eager
   const notifQuery = useQuery({
     queryKey: ["notifications"],
     queryFn: fetchNotifications,
     staleTime: 0, // default, shown explicitly for clarity
   });
   ```

4. **Open the Devtools.** Navigate to another browser tab and come back. Watch the Devtools timeline:
   - `["notifications"]` should show `fetching` immediately on focus.
   - `["categories"]` should stay `idle` — no refetch because it is still fresh.

5. **Wait for `staleTime` to expire on `categoryQuery`** (or temporarily set it to `5000` ms for testing). Tab away and back. Now both should refetch.

6. **Test `gcTime`** by setting a short value on `queryA`:
   ```ts
   staleTime: 1000 * 60 * 10,
   gcTime: 1000 * 10, // 10 seconds for demo
   ```
   Navigate to a route where `categoryQuery` has no subscribers. Watch the Devtools — after 10 seconds the entry disappears from the cache. Navigate back — you see a loading state because the cache is cold.

7. **Set `gcTime` back to a reasonable value** (minutes, not seconds) before committing.

8. **Add `placeholderData: keepPreviousData`** to any paginated query you built and confirm that switching pages no longer shows a full loading state.

---

## Produce the artifact

Below is the two-query component that demonstrates both timers deliberately. Fill in your own `queryFn` implementations.

```tsx
// src/components/FreshnessDemo.tsx
import {
  useQuery,
  keepPreviousData,
} from "@tanstack/react-query";

// --- Simulated fetchers ---
async function fetchCategories(): Promise<string[]> {
  // Replace with real API call
  await new Promise((r) => setTimeout(r, 300));
  return ["Electronics", "Books", "Clothing"];
}

async function fetchNotifications(): Promise<{ id: number; text: string }[]> {
  // Replace with real API call
  await new Promise((r) => setTimeout(r, 300));
  return [{ id: Date.now(), text: `Notif at ${new Date().toISOString()}` }];
}

export function FreshnessDemo() {
  // QUERY A — practically static data
  // staleTime: 10 minutes → will NOT refetch on window focus unless 10 min have elapsed
  // gcTime: default (5 min) → stays in cache for 5 minutes after unmount
  const categoryQuery = useQuery({
    queryKey: ["categories"],
    queryFn: fetchCategories,
    staleTime: 1000 * 60 * 10, // 10 minutes
    // gcTime not set → inherits the global default
  });

  // QUERY B — live data
  // staleTime: 0 (default) → stale immediately, refetches on every focus/mount/reconnect
  // gcTime: 30 seconds → evicted quickly after unmount (useful for ephemeral notifications)
  const notifQuery = useQuery({
    queryKey: ["notifications"],
    queryFn: fetchNotifications,
    staleTime: 0,
    gcTime: 1000 * 30,
  });

  return (
    <div style={{ display: "grid", gap: "2rem", padding: "1rem" }}>
      {/* --- Static data panel --- */}
      <section>
        <h2>Categories (staleTime = 10 min)</h2>
        <p style={{ fontSize: "0.8rem", color: "#888" }}>
          Tab away and come back. This query will NOT refetch.
        </p>
        {categoryQuery.isPending && <p>Loading categories…</p>}
        {categoryQuery.isError && <p>Error loading categories.</p>}
        {categoryQuery.data && (
          <ul>
            {categoryQuery.data.map((cat) => (
              <li key={cat}>{cat}</li>
            ))}
          </ul>
        )}
        {/* Background refetch indicator */}
        {categoryQuery.isFetching && !categoryQuery.isPending && (
          <p style={{ color: "blue" }}>Revalidating in background…</p>
        )}
      </section>

      {/* --- Live data panel --- */}
      <section>
        <h2>Notifications (staleTime = 0)</h2>
        <p style={{ fontSize: "0.8rem", color: "#888" }}>
          Tab away and come back. This query WILL refetch every time.
        </p>
        {notifQuery.isPending && <p>Loading notifications…</p>}
        {notifQuery.isError && <p>Error loading notifications.</p>}
        {notifQuery.data && (
          <ul>
            {notifQuery.data.map((n) => (
              <li key={n.id}>{n.text}</li>
            ))}
          </ul>
        )}
        {notifQuery.isFetching && !notifQuery.isPending && (
          <p style={{ color: "blue" }}>Revalidating in background…</p>
        )}
      </section>
    </div>
  );
}
```

### What to watch in the Devtools

After loading the page:

1. **Tab to another window, then back.** In the Devtools query list:
   - `["notifications"]` should briefly show the spinning fetch indicator.
   - `["categories"]` should stay still (no spinner, no `fetching` status).

2. **Look at `dataUpdatedAt`** for both queries. It advances on `notifications` each focus; it stays fixed on `categories` until 10 minutes pass.

3. **Unmount the component** (navigate away) and watch `["notifications"]` disappear from the Devtools after ~30 seconds as its `gcTime` expires. The default-`gcTime` `["categories"]` entry will linger for 5 minutes.

---

## Pitfalls

### Pitfall 1: Thinking `staleTime` and `gcTime` are the same timer

They are completely independent. Many developers read "the data stays cached for X" and accidentally conflate caching with freshness. The fix is to repeat the mantra: **staleTime = refetch eagerness while in use; gcTime = memory retention after unused**.

### Pitfall 2: Assuming stale data means no data

When a query is stale and a trigger fires, TanStack immediately returns the old data *and* starts a background fetch. The component re-renders twice: once with the cached (stale) data and once when fresh data arrives. You almost never want to show a loading spinner during background revalidation — check `isFetching && !isPending` to distinguish background from initial loads.

```tsx
// Correct: only show spinner on the very first load
{query.isPending && <Spinner />}

// Incorrect: spins on every background refetch
{query.isFetching && <Spinner />}
```

### Pitfall 3: Setting `staleTime: Infinity` everywhere

Some developers discover that `staleTime: Infinity` eliminates all background refetches and use it globally. This is only safe for truly immutable data (e.g., a list of countries). For anything that can change server-side, `Infinity` means your UI will silently show stale data indefinitely. Use `Infinity` deliberately and sparingly.

### Pitfall 4: Setting `gcTime` shorter than `staleTime`

If `gcTime < staleTime`, data can be evicted from the cache before it even has a chance to go stale. The query then treats every re-subscribe as a cold start. This is almost never intentional. Keep `gcTime` comfortably longer than `staleTime`.

```ts
// Bad: gcTime (10s) expires before staleTime (60s) even elapses
useQuery({ ..., staleTime: 60_000, gcTime: 10_000 });

// Good: gcTime gives the cache room to breathe
useQuery({ ..., staleTime: 60_000, gcTime: 5 * 60_000 });
```

### Pitfall 5: Forgetting that `refetchOnWindowFocus: false` disables ALL focus refetches for that query

Setting `refetchOnWindowFocus: false` on a query means it will never automatically refetch when the user returns to the tab — regardless of staleness. This is the right choice for queries where the data simply cannot change outside your app (e.g., a user's own profile while editing it), but it's too heavy-handed for shared server state.

### Pitfall 6: Confusing `keepPreviousData` (v4) with `placeholderData` (v5)

If you're on v5 and you pass `keepPreviousData: true`, it will be silently ignored (TypeScript will catch it if you're typed). The v5 pattern is:

```ts
import { keepPreviousData } from "@tanstack/react-query";

useQuery({
  placeholderData: keepPreviousData,
});
```

The `isPlaceholderData` flag replaces `isPreviousData`. Check your project's TanStack Query version if behavior seems wrong.

### Pitfall 7: Treating `"always"` on refetch triggers as a performance win

`refetchOnWindowFocus: "always"` fetches even if data is fresh. This is rarely what you want — you spent time choosing a `staleTime` window precisely to prevent unnecessary fetches. `"always"` overrides that window entirely. Use it only when you have an external reason to distrust the cache completely (e.g., a polling fallback when WebSocket updates are unreliable).

---

## Terms used

**`staleTime`**
The duration after a successful fetch during which the cached data is considered "fresh." While fresh, automatic refetch triggers (window focus, mount, reconnect) do nothing. Default: `0` ms — data is stale the instant it arrives.

**`gcTime`** (formerly `cacheTime` in v4)
The duration an *inactive* (unsubscribed) query result stays in the cache before being garbage collected. Once a query has no active subscribers, this countdown begins. Default: `5` minutes. Renamed from `cacheTime` in v5 to better reflect its purpose.

**fresh**
The state of a query result while `staleTime` has not yet elapsed. Fresh data will not trigger automatic background refetches.

**stale**
The state of a query result once `staleTime` has elapsed. Stale data will be refreshed in the background the next time a configured trigger fires. The old data is still served immediately.

**inactive**
A query with no active subscriber components. The `gcTime` countdown runs only while a query is inactive.

**garbage collection (GC)**
The eviction of an inactive query entry from the in-memory cache once `gcTime` expires.

**stale-while-revalidate**
The pattern of immediately returning cached (possibly stale) data while simultaneously fetching a fresh copy in the background. The UI shows something right away and updates silently.

**`refetchOnWindowFocus`**
Query option (`true` | `false` | `"always"`). When `true` (default), refetches stale queries when the browser tab regains focus. `"always"` refetches regardless of staleness.

**`refetchOnMount`**
Query option (`true` | `false` | `"always"`). When `true` (default), refetches stale queries when a subscribing component mounts.

**`refetchOnReconnect`**
Query option (`true` | `false` | `"always"`). When `true` (default), refetches stale queries when the browser reports a network reconnection.

**`fetchStatus`**
A secondary status field alongside `status`. Values: `"idle"` | `"fetching"` | `"paused"`. Lets you distinguish between a query that has data but is doing a background refresh (`status: "success"`, `fetchStatus: "fetching"`) and one that has never loaded.

**`placeholderData`**
Query option that provides temporary data to display while the actual data loads. Pass the `keepPreviousData` helper function from TanStack Query to replicate the old `keepPreviousData: true` v4 behavior.

**`isPlaceholderData`**
Boolean returned from `useQuery` in v5. `true` when the data currently displayed comes from `placeholderData` rather than a completed fetch. Replaced v4's `isPreviousData`.

**`isFetching`**
Boolean returned from `useQuery`. `true` whenever any fetch (including background revalidation) is in flight. Use `isFetching && !isPending` to detect background refetches specifically.

---

## Going deeper

You now understand how TanStack decides *when* to refetch. The next question is: what do you do after the user *writes* data back to the server? Writing data introduces mutations, and mutations need to reconcile the cache with the new server state.

**Next rung — L04: Mutations, Invalidation, and Targeted Cache Updates.** You'll use `useMutation` to send changes to the server, `invalidateQueries` to mark related cache entries stale on success (triggering the refetch triggers you just learned), and `setQueryData` for surgical cache patches when you already know what the new state looks like. The key mental model you're building toward: mutations and cache updates are two separate concerns, and TanStack gives you control over each independently.

**Further reading:**
- [Important Defaults — TanStack Query v5](https://tanstack.com/query/v5/docs/framework/react/guides/important-defaults)
- [Window Focus Refetching](https://tanstack.com/query/v5/docs/framework/react/guides/window-focus-refetching)
- [Caching Examples](https://tanstack.com/query/v5/docs/react/guides/caching)
- [Placeholder Query Data](https://tanstack.com/query/v5/docs/framework/react/guides/placeholder-query-data)
- [Migrating to TanStack Query v5](https://tanstack.com/query/v5/docs/react/guides/migrating-to-v5)
