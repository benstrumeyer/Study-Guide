# Fetching Data and Streaming UI
> **Fetch where you render**: async Server Components own their own data — and Suspense makes slow data invisible to the user.

**Tier:** Novice  ·  **Lesson handle:** Build a dashboard that fetches from two sources, render a `loading.tsx` skeleton via streaming, and add an `error.tsx` fallback. Then refactor a sequential fetch waterfall into parallel fetches and explain the latency difference.

---

## Intuition

Imagine a restaurant where every dish comes out of the kitchen the moment it's ready, rather than holding the entire order until the slowest item is plated. The bread rolls arrive first — still warm. The salad comes next. The steak arrives last. The diner never stares at an empty table waiting for everything to be perfect before anything appears.

That's streaming in the App Router. The HTML that makes up your page arrives in chunks over a single HTTP connection. The fast parts — your navigation bar, your page shell, your headings — arrive and render in the browser immediately. The slow parts — a dashboard widget that hits a third-party API, a leaderboard backed by a heavy aggregation query — stream in whenever they're ready, slotting into the page without a full reload.

The mechanism that makes this composable is React's `<Suspense>` boundary. You wrap a slow subtree in `<Suspense fallback={<Skeleton />}>`, and React ships the fallback HTML first, then streams in the real content when the async work resolves. Next.js adds two file-system conventions on top of this — `loading.tsx` and `error.tsx` — so that most of the wiring happens automatically, just by creating files in the right folders.

The second big idea in this lesson is **co-location**: fetch data in the component that needs it, not in a parent that passes it down. Because Next.js deduplicates identical requests within a single render pass, two components that each call `fetch('/api/user')` will only cause one actual network round-trip. You get the organisational simplicity of fetching close to where the data is used, without the performance cost of duplicate requests.

---

## What's actually happening

### Async Server Components

A Server Component is just a React component that runs only on the server — no JavaScript shipped to the browser, no hooks, no event handlers. What makes them powerful in the App Router is that they can be `async` functions. You `await` a database query or a `fetch` call directly in the component body, and the returned value is available before the component renders.

```tsx
// app/dashboard/page.tsx
export default async function DashboardPage() {
  const stats = await fetchStats();          // runs on the server
  return <StatsWidget stats={stats} />;
}
```

There is no `useEffect`, no loading state managed in `useState`, no client-side fetch. The component simply does not render until the data is ready — but as you'll see, "not rendered yet" and "blocking the whole page" are two different things once you introduce Suspense.

### The Suspense boundary

React's `<Suspense>` boundary defines a unit of streaming. When React encounters a `<Suspense>` boundary while rendering:

1. It starts rendering the subtree inside the boundary.
2. If that subtree suspends (because an async Server Component is still awaiting data), React immediately renders the `fallback` instead and flushes it to the browser.
3. When the async work resolves, React streams the completed subtree HTML and a small inline script that tells the browser where to splice it in, replacing the fallback in place.

The rest of the page — everything outside that `<Suspense>` boundary — is not blocked. It renders and streams normally.

```mermaid
sequenceDiagram
    participant Browser
    participant Server as Next.js Server
    participant Stats as StatsWidget
    participant Activity as RecentActivityWidget

    Browser->>Server: GET /dashboard
    Server-->>Browser: stream shell plus Suspense fallbacks
    Server->>Stats: await fetchStats()
    Server->>Activity: await fetchActivity()
    Activity-->>Server: resolves first, 200ms
    Server-->>Browser: stream Activity chunk, replace its fallback
    Stats-->>Server: resolves second, 300ms
    Server-->>Browser: stream Stats chunk, replace its fallback
```
*Two sibling Suspense boundaries stream independently — whichever resolves first reaches the browser first.*

### `loading.tsx` — the automatic Suspense wrapper

Next.js provides a file-system shortcut: if you place a `loading.tsx` file in a route segment folder, it is automatically treated as the `fallback` for a `<Suspense>` boundary that wraps that segment's `page.tsx` (and its children). You get streaming without writing a single `<Suspense>` tag by hand for the page-level case.

```
app/
  dashboard/
    loading.tsx      ← fallback shown immediately
    page.tsx         ← async component; streams in when ready
```

For finer-grained control — streaming individual widgets within a page while the rest of the page renders synchronously — you place `<Suspense>` boundaries manually around the slow components inside `page.tsx`.

### `error.tsx` — the error boundary

`error.tsx` is a **client component** (it must have `"use client"` at the top) that Next.js uses as a React error boundary for its route segment. If the async component inside that segment throws, the error boundary catches it and renders the fallback UI instead. It receives `error` and `reset` props:

- `error`: the caught `Error` object (message, possibly a digest for server errors).
- `reset()`: a function that re-renders the boundary, letting users retry without a full page reload.

```
app/
  dashboard/
    error.tsx        ← client component; catches throws in page.tsx
    page.tsx
```

`error.tsx` does **not** catch errors in the same segment's `layout.tsx`. For layout-level errors you need a `global-error.tsx` at the app root, which must include its own `<html>` and `<body>` tags because it replaces the entire layout.

### `not-found.tsx` and `notFound()`

For the specific case of a resource that simply doesn't exist — a user ID that's not in the database, a blog slug that was never published — you call the `notFound()` function from `next/navigation` inside your async Server Component. This causes Next.js to render the nearest `not-found.tsx` in the segment tree. Unlike `error.tsx`, `not-found.tsx` is a Server Component by default and does not receive props.

```tsx
import { notFound } from 'next/navigation';

export default async function PostPage({ params }: { params: { slug: string } }) {
  const post = await fetchPost(params.slug);
  if (!post) notFound();                     // renders not-found.tsx
  return <Article post={post} />;
}
```

### Request memoization — deduplication within a render pass

Next.js (and React's built-in fetch instrumentation) memoizes `fetch` calls that share the same URL and options within a single server render pass. If `DashboardHeader` and `StatsWidget` both call `fetch('/api/me')`, only one HTTP request is made. The second call receives the cached in-memory result from the first.

For non-`fetch` data sources — ORM queries, database clients, GraphQL — you opt into the same behaviour manually using React's `cache` function:

```tsx
import { cache } from 'react';

export const getUser = cache(async (id: string) => {
  return db.users.findUnique({ where: { id } });
});
```

Any component anywhere in the tree that calls `getUser('123')` during the same render pass gets the same promise and therefore the same database round-trip.

**Scope of memoization:** this is per-request, in-memory deduplication only. It lasts for the lifetime of one server render pass and is thrown away afterward. It is not a persistent cache. Persistent caching is a separate topic (covered in L04 and L07).

### The waterfall problem

A fetch waterfall happens when one `await` must complete before the next one begins, even though the two fetches are logically independent.

```tsx
// WATERFALL — total time = A + B
const user    = await fetchUser(id);      // 200 ms
const orders  = await fetchOrders(id);   // 300 ms
// total: 500 ms
```

The fix is to fire both requests simultaneously and wait for both:

```tsx
// PARALLEL — total time = max(A, B)
const [user, orders] = await Promise.all([
  fetchUser(id),
  fetchOrders(id),
]);
// total: 300 ms
```

On a real dashboard with four or five independent data sources, this difference compounds quickly. A 2-second page load caused by sequential fetches becomes a 600 ms page load with parallel fetches — and users experience that as the difference between "fast" and "slow".

---

## The workflow (copy this)

Follow these steps to build a streaming dashboard from scratch.

**1. Scaffold the route folder.**

```
app/
  dashboard/
    page.tsx
    loading.tsx
    error.tsx
    not-found.tsx
    _components/
      StatsWidget.tsx
      RecentActivityWidget.tsx
      Skeletons.tsx
```

**2. Write the data-fetching functions.**

Put them in a `lib/data.ts` file, not in the component itself, so they're reusable and testable. Wrap with `cache` if using a non-`fetch` source.

```ts
// lib/data.ts
import { cache } from 'react';

export const fetchStats = cache(async (): Promise<Stats> => {
  const res = await fetch('https://api.example.com/stats', {
    next: { revalidate: 60 },   // revalidate every 60 s (covered in L04)
  });
  if (!res.ok) throw new Error('Failed to fetch stats');
  return res.json();
});

export const fetchActivity = cache(async (): Promise<Activity[]> => {
  const res = await fetch('https://api.example.com/activity', {
    next: { revalidate: 30 },
  });
  if (!res.ok) throw new Error('Failed to fetch activity');
  return res.json();
});
```

**3. Write individual async widget components that own their data.**

```tsx
// app/dashboard/_components/StatsWidget.tsx
import { fetchStats } from '@/lib/data';

export default async function StatsWidget() {
  const stats = await fetchStats();
  return (
    <div className="stats-grid">
      <Stat label="Revenue" value={stats.revenue} />
      <Stat label="Users"   value={stats.users} />
    </div>
  );
}
```

```tsx
// app/dashboard/_components/RecentActivityWidget.tsx
import { fetchActivity } from '@/lib/data';

export default async function RecentActivityWidget() {
  const activity = await fetchActivity();
  return (
    <ul>
      {activity.map((item) => (
        <li key={item.id}>{item.description}</li>
      ))}
    </ul>
  );
}
```

**4. Write the skeleton fallbacks.**

```tsx
// app/dashboard/_components/Skeletons.tsx
export function StatsSkeleton() {
  return <div className="stats-grid animate-pulse">{/* placeholder boxes */}</div>;
}

export function ActivitySkeleton() {
  return <ul>{Array.from({ length: 5 }).map((_, i) => (
    <li key={i} className="h-4 bg-gray-200 rounded animate-pulse mb-2" />
  ))}</ul>;
}
```

**5. Compose page.tsx with Suspense boundaries around each widget.**

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react';
import StatsWidget           from './_components/StatsWidget';
import RecentActivityWidget  from './_components/RecentActivityWidget';
import { StatsSkeleton, ActivitySkeleton } from './_components/Skeletons';

export default function DashboardPage() {
  // Note: this function is NOT async — the page shell renders immediately.
  // The async work happens inside the widgets, behind Suspense boundaries.
  return (
    <main>
      <h1>Dashboard</h1>

      <Suspense fallback={<StatsSkeleton />}>
        <StatsWidget />
      </Suspense>

      <Suspense fallback={<ActivitySkeleton />}>
        <RecentActivityWidget />
      </Suspense>
    </main>
  );
}
```

**6. Write `loading.tsx` for the page-level skeleton (optional, but good practice).**

`loading.tsx` fires before the page shell itself renders (e.g., during a navigation), making it suitable for a full-page skeleton. The per-widget `<Suspense>` boundaries you wrote in step 5 handle streaming within the page once it's mounted.

```tsx
// app/dashboard/loading.tsx
import { StatsSkeleton, ActivitySkeleton } from './_components/Skeletons';

export default function DashboardLoading() {
  return (
    <main>
      <h1>Dashboard</h1>
      <StatsSkeleton />
      <ActivitySkeleton />
    </main>
  );
}
```

**7. Write `error.tsx` with a retry button.**

```tsx
// app/dashboard/error.tsx
'use client';

export default function DashboardError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div>
      <h2>Something went wrong loading the dashboard.</h2>
      <p>{error.message}</p>
      <button onClick={reset}>Try again</button>
    </div>
  );
}
```

**8. Write `not-found.tsx` for the 404 case.**

```tsx
// app/dashboard/not-found.tsx
export default function DashboardNotFound() {
  return (
    <div>
      <h2>Dashboard not found.</h2>
      <p>The resource you were looking for does not exist.</p>
    </div>
  );
}
```

**9. Fix any waterfalls inside a single component.**

If your page (or any single component) needs data from multiple independent sources, fetch them in parallel:

```tsx
// BEFORE — waterfall
export default async function DashboardPage() {
  const stats    = await fetchStats();      // waits to finish before starting next
  const activity = await fetchActivity();  // starts only after stats resolves
  // ...
}

// AFTER — parallel
export default async function DashboardPage() {
  const [stats, activity] = await Promise.all([
    fetchStats(),
    fetchActivity(),
  ]);
  // ...
}
```

When the two widgets are in separate async components (as in steps 3 and 5 above), React renders them concurrently without any `Promise.all` needed — the parallelism is structural. `Promise.all` is the fix for waterfalls *within* a single async component.

---

## Produce the artifact

Here is a complete, working dashboard route you can drop into any App Router project. It demonstrates: async Server Components, `Suspense` streaming, `loading.tsx`, `error.tsx`, `not-found.tsx`, parallel fetches, and `React.cache` deduplication.

```
app/
  dashboard/
    page.tsx
    loading.tsx
    error.tsx
    not-found.tsx
    _components/
      StatsWidget.tsx
      RecentActivityWidget.tsx
      Skeletons.tsx
lib/
  data.ts
```

### `lib/data.ts`

```ts
import { cache } from 'react';

export interface Stats {
  revenue: number;
  users: number;
  orders: number;
}

export interface ActivityItem {
  id: string;
  description: string;
  timestamp: string;
}

// cache() deduplicates calls within a single render pass.
// If StatsWidget and any other component both call fetchStats(),
// only one fetch actually runs.
export const fetchStats = cache(async (): Promise<Stats> => {
  const res = await fetch('https://jsonplaceholder.typicode.com/todos/1', {
    next: { revalidate: 60 },
  });
  if (!res.ok) throw new Error(`Stats fetch failed: ${res.status}`);
  // Shaping placeholder data into our Stats interface for demo purposes
  const data = await res.json();
  return { revenue: data.id * 1000, users: data.id * 42, orders: data.id * 7 };
});

export const fetchActivity = cache(async (): Promise<ActivityItem[]> => {
  const res = await fetch('https://jsonplaceholder.typicode.com/todos?_limit=5', {
    next: { revalidate: 30 },
  });
  if (!res.ok) throw new Error(`Activity fetch failed: ${res.status}`);
  const data: { id: number; title: string }[] = await res.json();
  return data.map((d) => ({
    id:          String(d.id),
    description: d.title,
    timestamp:   new Date().toISOString(),
  }));
});
```

### `app/dashboard/_components/Skeletons.tsx`

```tsx
export function StatsSkeleton() {
  return (
    <div className="grid grid-cols-3 gap-4 mb-8">
      {[1, 2, 3].map((i) => (
        <div key={i} className="h-24 rounded-lg bg-gray-200 animate-pulse" />
      ))}
    </div>
  );
}

export function ActivitySkeleton() {
  return (
    <div className="space-y-3">
      {[1, 2, 3, 4, 5].map((i) => (
        <div key={i} className="h-5 rounded bg-gray-200 animate-pulse" />
      ))}
    </div>
  );
}
```

### `app/dashboard/_components/StatsWidget.tsx`

```tsx
import { fetchStats } from '@/lib/data';

function StatCard({ label, value }: { label: string; value: number }) {
  return (
    <div className="rounded-lg border p-6">
      <p className="text-sm text-gray-500">{label}</p>
      <p className="text-3xl font-bold">{value.toLocaleString()}</p>
    </div>
  );
}

export default async function StatsWidget() {
  const stats = await fetchStats();
  return (
    <div className="grid grid-cols-3 gap-4 mb-8">
      <StatCard label="Revenue ($)" value={stats.revenue} />
      <StatCard label="Users"       value={stats.users} />
      <StatCard label="Orders"      value={stats.orders} />
    </div>
  );
}
```

### `app/dashboard/_components/RecentActivityWidget.tsx`

```tsx
import { fetchActivity } from '@/lib/data';

export default async function RecentActivityWidget() {
  const activity = await fetchActivity();
  return (
    <section>
      <h2 className="text-xl font-semibold mb-4">Recent Activity</h2>
      <ul className="space-y-2">
        {activity.map((item) => (
          <li key={item.id} className="flex justify-between text-sm border-b pb-2">
            <span>{item.description}</span>
            <span className="text-gray-400">{item.timestamp}</span>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

### `app/dashboard/page.tsx`

```tsx
import { Suspense } from 'react';
import StatsWidget          from './_components/StatsWidget';
import RecentActivityWidget from './_components/RecentActivityWidget';
import { StatsSkeleton, ActivitySkeleton } from './_components/Skeletons';

export default function DashboardPage() {
  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-3xl font-bold mb-8">Dashboard</h1>

      {/*
        Each Suspense boundary is independent.
        StatsWidget and RecentActivityWidget fetch concurrently.
        Whichever resolves first streams in first.
      */}
      <Suspense fallback={<StatsSkeleton />}>
        <StatsWidget />
      </Suspense>

      <Suspense fallback={<ActivitySkeleton />}>
        <RecentActivityWidget />
      </Suspense>
    </main>
  );
}
```

### `app/dashboard/loading.tsx`

```tsx
import { StatsSkeleton, ActivitySkeleton } from './_components/Skeletons';

export default function DashboardLoading() {
  return (
    <main className="max-w-4xl mx-auto p-8">
      <h1 className="text-3xl font-bold mb-8">Dashboard</h1>
      <StatsSkeleton />
      <ActivitySkeleton />
    </main>
  );
}
```

### `app/dashboard/error.tsx`

```tsx
'use client';

export default function DashboardError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div className="max-w-4xl mx-auto p-8">
      <h2 className="text-xl font-semibold text-red-600 mb-2">
        Something went wrong
      </h2>
      <p className="text-gray-600 mb-4">{error.message}</p>
      {error.digest && (
        <p className="text-xs text-gray-400 mb-4">Error ID: {error.digest}</p>
      )}
      <button
        onClick={reset}
        className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700"
      >
        Try again
      </button>
    </div>
  );
}
```

### `app/dashboard/not-found.tsx`

```tsx
import Link from 'next/link';

export default function DashboardNotFound() {
  return (
    <div className="max-w-4xl mx-auto p-8 text-center">
      <h2 className="text-2xl font-bold mb-2">404 — Not Found</h2>
      <p className="text-gray-600 mb-6">
        The dashboard resource you requested does not exist.
      </p>
      <Link href="/" className="text-blue-600 underline">
        Go home
      </Link>
    </div>
  );
}
```

---

## Pitfalls

### Pitfall 1: Making `page.tsx` itself async and awaiting all data before returning

**Symptom:** The user sees nothing until all data is loaded. The loading skeleton never appears.

**Why it happens:** If `page.tsx` is `async` and `await`s data directly, the entire component suspends and no HTML is flushed until it resolves. The shell — your heading, navigation, anything before the data — is held hostage.

**Fix:** Keep `page.tsx` synchronous. Delegate async work to child components wrapped in `<Suspense>`. The page shell renders and streams immediately; the slow parts stream in when ready.

```tsx
// WRONG — page suspends entirely; shell doesn't stream
export default async function DashboardPage() {
  const stats = await fetchStats();   // ← holds up the whole page
  return <StatsWidget stats={stats} />;
}

// RIGHT — page shell streams first; widget streams in later
export default function DashboardPage() {
  return (
    <Suspense fallback={<StatsSkeleton />}>
      <StatsWidget />          {/* StatsWidget is the async one */}
    </Suspense>
  );
}
```

### Pitfall 2: Forgetting `"use client"` on `error.tsx`

**Symptom:** Build error — `error.tsx` cannot use event handlers or the `reset` prop without being a client component.

**Fix:** Always put `'use client'` as the very first line of every `error.tsx`.

### Pitfall 3: Sequential awaits inside a single component (the waterfall)

**Symptom:** Slow page loads. Network waterfall visible in DevTools — requests start one after another rather than simultaneously.

**Fix:** Use `Promise.all` for independent fetches in the same component. If the fetches are naturally in separate components, the structural concurrency of React handles it; no `Promise.all` needed.

### Pitfall 4: Relying on `loading.tsx` for widget-level granularity

**Symptom:** A heavy widget blocks the entire page even though you have `loading.tsx`.

**Why it happens:** `loading.tsx` wraps the whole segment (the whole page). If a slow widget is inside the page without its own `<Suspense>` boundary, the page won't stream it independently.

**Fix:** Wrap individual slow components in `<Suspense>` boundaries directly in `page.tsx`. `loading.tsx` handles the page-level navigation case; per-widget `<Suspense>` handles in-page streaming.

### Pitfall 5: Throwing from a Server Component and expecting `error.tsx` to handle it gracefully in production

**Symptom:** In production, error messages are not exposed in `error.digest` — only an opaque error ID appears. The human-readable message is gone.

**Why it happens:** For security, Next.js redacts server-side error messages in production builds. The `digest` is a server-side ID you can correlate with server logs.

**Fix:** Design your `error.tsx` UI to handle the absence of a human-readable message gracefully. Log the full error on the server (via your logging infrastructure), not to the client.

### Pitfall 6: Using `React.cache` instead of `fetch` deduplication and expecting cross-request caching

**Symptom:** You wrap a function in `cache()` and expect its results to persist between requests. They don't.

**Why it happens:** `React.cache` is a per-render-pass, in-memory deduplication tool. It prevents duplicate calls within one server render, but the cache is discarded when the render is complete. It is not a persistent cache layer.

**Fix:** For persistent caching, use `fetch` with `next.revalidate`, or the `cacheTag`/`cacheLife` APIs (covered in L04 and L07).

### Pitfall 7: Nesting `<Suspense>` without thinking about the fallback waterfall

**Symptom:** Inner `<Suspense>` boundaries don't show their fallbacks because an outer boundary resolves first.

**Why it happens:** React resolves Suspense boundaries from outer to inner during streaming. If an outer boundary is still pending, inner fallbacks may not appear independently.

**Fix:** Put sibling widgets in sibling `<Suspense>` boundaries, not nested ones. Nesting is appropriate when inner content depends on outer content; siblings are for independent data.

---

## Terms used

**Async Server Component**
A React Server Component whose function is declared `async`, allowing it to `await` promises (database queries, fetch calls) directly in its body before returning JSX.

**Suspense boundary**
A `<Suspense fallback={...}>` wrapper that tells React: "if the subtree inside me suspends, show the fallback HTML immediately and stream in the real subtree when it's ready."

**Streaming**
The technique by which Next.js flushes HTML to the browser incrementally over a single HTTP connection. Fast parts of the page arrive and render before slow async parts resolve.

**`loading.tsx`**
A Next.js file-system convention. A file named `loading.tsx` in a route segment folder is automatically used as the `fallback` for a `<Suspense>` boundary wrapping that segment's `page.tsx`. It gives you page-level streaming with no manual `<Suspense>` wiring.

**`error.tsx`**
A Next.js file-system convention. A client component that acts as a React error boundary for its route segment. Receives `error` and `reset` props. Must include `'use client'`.

**`not-found.tsx`**
A Next.js file-system convention. Rendered when `notFound()` is called from `next/navigation` inside the segment. A Server Component by default. Handles missing-resource 404s distinctly from unexpected errors.

**`notFound()`**
A function from `next/navigation` that, when called inside a Server Component, causes Next.js to render the nearest `not-found.tsx` and respond with a 404 status.

**Request memoization**
The automatic deduplication of identical `fetch` calls (same URL + options) within a single server render pass. Prevents redundant network requests when multiple components independently fetch the same resource. Scoped to one render; not a persistent cache.

**`React.cache`**
A React utility function that wraps any function and memoizes its results per render pass, keyed on arguments. Used to get request-memoization behaviour for non-`fetch` data sources (ORMs, database clients, etc.).

**Fetch waterfall**
A sequential pattern where `await A` must resolve before `await B` begins, even though A and B are logically independent. The total latency is A + B instead of max(A, B).

**`Promise.all`**
The JavaScript mechanism to fire multiple promises simultaneously and wait for all of them. The fix for fetch waterfalls within a single async component.

**`error.digest`**
An opaque server-generated string attached to errors thrown in Server Components. In production, Next.js redacts the human-readable error message and provides only this ID, which can be correlated with server logs.

---

## Going deeper

**What to study next:**

- **React Suspense internals** — Dan Abramov's original Suspense RFC and the React 18 streaming architecture explain the underlying mechanism that `loading.tsx` builds on. Understanding it lets you use Suspense outside of Next.js too.
- **The `cache` and `use` APIs** — React's newer `use()` hook lets you consume a promise in a Client Component, enabling client-side Suspense patterns that complement server streaming.
- **Network DevTools** — Open the Network tab and observe your page's response as a streaming HTTP response (Content-Type: `text/html; charset=utf-8` with Transfer-Encoding: `chunked`). Watch chunks arrive in real time; this makes the streaming mental model concrete.
- **JSONPlaceholder / mock-latency servers** — Practice by introducing artificial delays (`setTimeout` wrapped in a promise) to your fetch helpers to exaggerate the difference between waterfall and parallel fetching.

**Bridge to L04 — Static, Dynamic, and Revalidated Rendering:**

Right now, every component in this lesson fetches fresh data on every request. But for many pages — marketing content, documentation, product listings — the data barely changes. Fetching it fresh on every request is wasteful. L04 introduces the vocabulary and the levers (`force-static`, `force-dynamic`, `revalidate`, `cacheLife`, `cacheTag`) that let you tell Next.js exactly how fresh each page needs to be, and when to regenerate it — turning the dashboard you built here from a fully dynamic page into a strategically cached one.
