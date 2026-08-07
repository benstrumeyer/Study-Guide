# TanStack — Query, Router, Table & the Headless Stack

TanStack is a family of headless, framework-agnostic libraries, each owning one distinct slice of the frontend problem: **Query** (server-state caching), **Router** (type-safe navigation), **Table** (data-grid logic), **Virtual** (list/grid windowing), and **Form** (form state), with **TanStack Start** emerging as a full-stack meta-framework built on Router + Query. "Headless" means each library ships pure logic — hooks, instances, state machines — and lets you supply 100% of the markup and CSS. The cores are framework-agnostic; React usage flows through thin adapter packages (`@tanstack/react-query`, `@tanstack/react-table`, etc.), so the mental models here largely transfer to Vue, Solid, Svelte, and Angular too.

By the end of this lesson you will be able to: replace `useEffect`+`useState` data fetching with a cache-backed model; tune freshness and garbage collection; wire mutations that invalidate or surgically patch the cache; build optimistic UI with real rollback; paginate and infinite-scroll with zero layout flash; drive routes with Suspense and type-safe file-based routing; hoist data fetching into parallel route loaders with the URL as source of truth; build headless, virtualized data tables; and architect the whole stack — key factories, invalidation contracts, SSR hydration — as a coherent system.

The ten levels build directly on each other: 1–2 establish the cache and its addressing scheme; 3–5 teach freshness and writing to the cache (plain and optimistic); 6–7 add pagination, infinite lists, prefetching, and Suspense; 8–9 hoist data into the router and build headless tables; 10 zooms out to system architecture. Nothing here is safe to skip — later levels assume the vocabulary of earlier ones.

**How to use this lesson:** Read it top to bottom once, then treat each level's "Prove it" line as a checklist to actually build. Ask questions out loud as you go — this document is designed to be read to you and interrupted.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Why TanStack exists & the headless mental model |
| 2 | Beginner | First queries: the cache and query keys |
| 3 | Novice | Freshness: staleTime vs. gcTime and refetch triggers |
| 4 | Novice | Mutations, invalidation, and targeted cache updates |
| 5 | Intermediate | Optimistic updates and rollback |
| 6 | Intermediate | Pagination, infinite queries, and prefetching |
| 7 | Intermediate | Suspense and the TanStack Router foundation |
| 8 | Advanced | Router loaders and search params as application state |
| 9 | Advanced | TanStack Table: headless row models and virtualization |
| 10 | Master | Architecting the composed TanStack app |

---

## Level 1 — Why TanStack Exists & the Headless Mental Model

**Capability:** Articulate why server state is a different category from client state, know what "headless" means, and name each TanStack package and the single problem it owns.

**Concepts:** server state vs. client state; why a fetch-cache layer beats `useEffect`+`useState`; what "headless" means; the TanStack family and which problem each library owns; framework-agnostic cores with thin React adapters.

### Teaching

Most React apps start by fetching inside `useEffect` and storing the result in `useState`. This works until you need loading flags, error states, deduplication of concurrent requests, background refresh, and cache invalidation — problems every real app needs solved and that raw `useEffect` solves poorly, ad hoc, in every component that fetches.

The root issue is a category error: **server state is not your state**. It's a snapshot of something living elsewhere that can go stale, be shared across components, and change without your knowledge. **Client state** — modal open/closed, form drafts, selected tabs — is authoritative the instant you set it; `useState`/`useReducer` are great fits. Server state is asynchronous, shared, and always potentially out of date. Treating a borrowed snapshot like an owned variable inherits five problems at once: staleness, duplication (each component keeps its own copy), manual loading-state choreography, race conditions (a fast second request resolving before a slow first one), and scattered invalidation logic when a mutation changes the server.

TanStack Query is a **server-state synchronization library**: it puts a typed, observable cache between your components and your data source. At its center is a `QueryClient` holding an in-memory **Query Cache** — a map from **query key** to **query entry**. Calling `useQuery` doesn't trigger a fetch directly; it **subscribes** (registers an **observer**) to a cache entry. If nobody has asked for that key yet, the cache schedules a fetch. If someone has, and data exists, it's served immediately — even if a background refetch is subsequently triggered. This is why ten components calling `useQuery` with the identical key produce exactly one network request (**request deduplication**), and why all subscribers are notified together the instant it resolves.

In v5, `useQuery` exposes a status machine with two orthogonal axes: **`status`** (`'pending' | 'success' | 'error'` — do you have data yet) and **`fetchStatus`** (`'fetching' | 'paused' | 'idle'` — is a request in flight right now). A query can be `status: 'success'` and `fetchStatus: 'fetching'` simultaneously — that's a **background refetch**: you have good-enough data showing while fresher data is quietly checked. This state is nearly impossible to represent cleanly with three independent booleans, which is exactly what the old pattern forced you into.

"**Headless**" is the architectural philosophy tying the whole family together: a library ships behavior (state management, sorting algorithms, route trees, virtualization math) and zero markup. You own 100% of the HTML/CSS; the library owns 0%. This is the opposite of a component library like Material UI, which ships pre-rendered, pre-styled components you customize within bounds. Headless means TanStack Table works equally well inside a virtualized window, a CSS Grid, or a plain `<table>`; TanStack Router works with any UI kit; you can adopt one TanStack library without disturbing your existing design system.

The **framework-agnostic core**: `@tanstack/query-core` implements the cache, the observer pattern, and the status machine independent of any UI framework. Adapters (`@tanstack/react-query`, `@tanstack/vue-query`, etc.) wire that core into each framework's reactivity system. This is why the mental model — cache, keys, staleness, observers — transfers almost entirely if you later work in Vue or Solid.

**The family, and which problem each owns:** Query (async server data — fetching, caching, sync); Router (URL-driven, type-safe navigation); Table (sorting/filtering/pagination/grouping logic for tabular data, zero markup); Virtual (windowing math for huge lists — zero DOM, pairs with Table or standalone lists); Form (headless, typed form/field state — not covered deeply in this ladder); Start (a full-stack framework wrapping Router + Query with SSR, server functions, and Vite-powered bundling — roughly the TanStack answer to Next.js/Remix).

**Prove it:** Write a one-page "when do I reach for which TanStack library" decision note, then refactor one `useEffect` data-fetch into a `useQuery` call exposing `isPending`, `isError`, and `data`.

---

## Level 2 — First Queries: The Cache and Query Keys

**Capability:** Wire up `QueryClientProvider`, call `useQuery({ queryKey, queryFn })`, destructure the result correctly, and use array keys as deliberate cache addresses.

**Concepts:** `useQuery` anatomy (`queryKey`, `queryFn`, returned `status`/`data`/`error`); `QueryClient` and `QueryClientProvider`; the cache as a key→entry map; array query keys as cache addresses; key hierarchy and serialization; `isPending`/`isError`/`isSuccess`; the Devtools panel.

### Teaching

`QueryClient` is a class instantiated once — at module scope, never inside a component — and handed to the whole tree via `<QueryClientProvider client={queryClient}>`. Creating it inside a component means every render spawns a fresh, empty cache, silently destroying whatever was cached before. Internally the client holds a `QueryCache`, conceptually `Map<serialized-key, observers[] + state>`. Each entry records the last resolved `data`, `status`, `fetchStatus`, timestamps for freshness bookkeeping, and an observer count. When observer count hits zero the entry becomes **inactive** and a `gcTime` countdown begins (level 3's subject).

**Query keys must be arrays.** `['todos']` is the simplest form; `['todos', id]` addresses one item; `['todos', { status: 'open', page: 2 }]` adds filter/sort/pagination context as a trailing object. Keys are serialized (conceptually via `JSON.stringify`) with one crucial twist: **object key order inside the array doesn't matter** — `['todos', {a:1,b:2}]` and `['todos', {b:2,a:1}]` are the same cache entry — but **array element order does**: `['todos', 1]` ≠ `[1, 'todos']`. This hierarchy is not just cosmetic; naming keys `['resource', id, subresource]` is what makes prefix-based invalidation (level 4) possible later.

`useQuery({ queryKey, queryFn })` — `queryFn` is any function returning a Promise; TanStack Query doesn't care if it's `fetch`, Axios, GraphQL, or tRPC, only that it resolves with data or rejects on failure. It **must throw** on failure — swallowing an error and returning `undefined` makes the query think it succeeded with garbage data. The result object gives you: `status` (`'pending'|'error'|'success'`), the convenience booleans `isPending`/`isError`/`isSuccess`, `data`, `error`, `isFetching`, `isStale`, and `refetch()`. The critical distinction: **`isPending`** means "I have no data at all yet" (use this for your skeleton/loading state); **`isFetching`** means "a request is happening right now," which can be true even while you already have data (a background refetch) — use it only for subtle, non-blocking indicators. The correct guard order is always `isPending` → `isError` → render `data` (TypeScript will then correctly narrow `data` to be defined).

This status-machine design makes "impossible states" (e.g. `loading: true` and `error: 'x'` simultaneously) structurally unrepresentable — a real improvement over three independent `useState` booleans.

The **Devtools** (`@tanstack/react-query-devtools`, mounted as a child of `QueryClientProvider`) show every cache entry live: its key, status, data, observer count, and timing. It's your primary debugging instrument — before reaching for configuration options, check what the cache is actually doing.

**Prove it:** Stand up a `QueryClient`/`QueryClientProvider`, build a list+detail screen where the detail key includes the id (`['todos', id]`), and use Devtools to watch entries go active → inactive → garbage-collected.

---

## Level 3 — Freshness: staleTime vs. gcTime and Refetch Triggers

**Capability:** Explain the fresh→stale lifecycle, tune `staleTime`/`gcTime` deliberately, and control the three automatic refetch triggers.

**Concepts:** the fresh→stale lifecycle; `staleTime` as the "don't refetch yet" window; `gcTime` as how long inactive data lingers before GC; `refetchOnWindowFocus`/`refetchOnMount`/`refetchOnReconnect`; `placeholderData`/`keepPreviousData`; stale-while-revalidate; sensible defaults.

### Teaching

Two entirely independent clocks govern every cache entry. **`staleTime`** (default `0` — stale the instant data arrives) is how long data is trusted as "fresh enough" that no automatic refetch trigger will fire. **`gcTime`** (default 5 minutes — verify in current docs, it can shift across releases) only starts counting once a query has **zero active observers**; when it expires, the entry is evicted from the cache entirely. These clocks run on different axes: a query can be stale but still cached; a query can be fresh yet garbage-collected if unmounted long enough. The classic mnemonic: **staleTime = refetch eagerness while in use; gcTime = memory retention after unused.** Keep `gcTime ≥ staleTime` as a baseline — if `gcTime` is shorter, data can be evicted before it even goes stale, turning every re-subscribe into a cold start.

Being stale is **not** the same as refetching — it only means "I'm *willing* to refetch when a trigger fires." The triggers, each accepting `true` (default)/`false`/`"always"`: **`refetchOnMount`** (a new subscribing component mounts on a stale query), **`refetchOnWindowFocus`** (tab regains focus), **`refetchOnReconnect`** (network reconnects). `"always"` bypasses the staleness check entirely and is rarely what you want, since it defeats the whole point of choosing a `staleTime`.

The payoff mechanism is **stale-while-revalidate**: when a trigger fires on stale data, TanStack does not hide the old value — it serves what it has instantly and fetches quietly in the background, updating the UI when fresh data lands. The component re-renders twice (once with stale data, once with fresh), and you should almost never show a spinner during this — guard with `isFetching && !isPending`, not `isFetching` alone, or your UI will flicker on every background refresh.

**`placeholderData`** supplies data to show while a fetch runs, without it entering the cache. In v5 the old boolean `keepPreviousData: true` was removed; the replacement is importing the `keepPreviousData` helper and passing it as the *value* of `placeholderData: keepPreviousData` (or the equivalent inline `(prev) => prev`). The companion flag renamed too: v4's `isPreviousData` became v5's `isPlaceholderData`. This is the mechanism that eliminates layout flashes in paginated UIs — covered in depth in level 6.

**Prove it:** Tune `staleTime`/`gcTime` on two queries to produce two deliberate behaviors — one that never refetches on window focus, one that always does — and narrate each using the Devtools timeline.

---

## Level 4 — Mutations, Invalidation, and Targeted Cache Updates

**Capability:** Drive `useMutation` through its full lifecycle, default to `invalidateQueries` for cache sync, and reach for `setQueryData` when you need a surgical write.

**Concepts:** `useMutation` lifecycle (`mutate`, `onSuccess`/`onError`/`onSettled`); `invalidateQueries` with partial/hierarchical key matching; `setQueryData` for surgical writes; query filters (`exact`, `predicate`); the read-vs-write distinction; when to invalidate vs. patch directly.

### Teaching

`useMutation` wraps a single async write operation (POST/PUT/PATCH/DELETE) through a state machine: `idle → pending → success | error`. It returns `{ mutate, mutateAsync, isPending, isError, data, error, variables, reset }`. `mutate(variables)` is fire-and-forget — errors surface via `isError`/`error`, not thrown exceptions. `mutateAsync(variables)` returns a Promise you can `await`/`try-catch`. **`variables`** is critically the *input* passed to `mutate`, available in every lifecycle callback even before the server responds — this is the hook optimistic updates (level 5) depend on.

The four callbacks: `onSuccess(data, variables, context)` fires on resolve; `onError(error, variables, context)` fires on reject; `onSettled(data, error, variables, context)` fires either way, like a `finally` block. Crucially, callbacks on `useMutation` itself and callbacks passed to a specific `mutate(vars, { onSuccess })` call **both** fire, `useMutation`-level first. But per-call callbacks attached to `mutate` **will not run if the component unmounts** before the mutation settles — so cache side-effects (invalidation) belong on the `useMutation`-level callbacks, not the call-site ones, which are for UI concerns (toasts, navigation, closing modals).

Mutations do not touch the cache automatically — this decoupling is deliberate. Queries are reads (declare a dependency on a key, re-render when it changes); mutations are writes with no `queryKey` of their own. You choose the reconciliation strategy:

**`invalidateQueries({ queryKey })`** marks matching entries stale and, for any with active observers, schedules an immediate background refetch. Entries with no observers stay stale until something re-subscribes (efficient — no wasted fetch for an unmounted view). Matching defaults to **prefix matching**: `{ queryKey: ['todos'] }` matches `['todos']`, `['todos', 42]`, `['todos', {status:'active'}]` — any key array that *starts with* `'todos'`. Pass `exact: true` to restrict to the literal key only, or a `predicate: (query) => boolean` function as an escape hatch for logic prefix-matching can't express (overusing predicates is a smell that your key structure needs rethinking). The same **QueryFilter** shape (`queryKey`, `exact`, `type: 'active'|'inactive'|'all'`, `stale`, `predicate`) is shared by `removeQueries`, `cancelQueries`, `refetchQueries`, and `resetQueries` — learn it once.

**`setQueryData(queryKey, updater)`** writes directly into the cache, synchronously, no network call. Prefer the function form `(old) => ({...old, ...patch})` over a raw value, since it handles the missing-entry case (`old` is `undefined`) gracefully and lets you bail by returning `undefined`. It always requires an **exact** key — no prefix matching; use `setQueriesData(filter, updater)` if you need to hit several keys. Never mutate `old` in place — TanStack detects changes by reference, so mutating and returning the same object produces no re-render.

The tradeoff, in one sentence: **invalidation** is safer/simpler (let the server be the truth, pay a round trip) and required whenever the mutation response lacks the full shape a view needs; **`setQueryData`** is faster/riskier and appropriate exactly when the server response already contains everything the cache entry needs.

**Prove it:** Implement create/update/delete mutations that invalidate the right slice via partial key match, then convert one update to a direct `setQueryData` patch and document the tradeoff in a comment.

---

## Level 5 — Optimistic Updates and Rollback

**Capability:** Implement both optimistic strategies — deriving UI from mutation variables, and the full `onMutate`/`onError`/`onSettled` cache-snapshot pattern — and choose between them.

**Concepts:** two optimistic strategies (UI-from-variables vs. cache manipulation via `onMutate`); `cancelQueries` to stop in-flight refetches; snapshotting previous cache state; rolling back in `onError`; reconciling in `onSettled`; perceived-latency UX and race conditions.

### Teaching

Optimistic updating means betting that a mutation will succeed, reflecting that outcome in the UI *before* the server confirms, and having a recovery plan ready if the bet is wrong. TanStack Query gives two strategies.

**Strategy 1 — variables approach.** Touch nothing in the cache. Read `{ isPending, variables }` off the mutation object and synthesize the display directly: while `isPending` is true, render what the UI *should* look like given `variables`; when it flips false (success or error), the synthetic display disappears and real cache data (or the rolled-back state, automatically, since nothing was ever changed) takes over. Zero rollback code needed, because nothing was mutated. The tradeoff: only the component owning the `useMutation` call sees the optimistic value, unless you broadcast it further via `useMutationState` with a shared `mutationKey` (letting other components anywhere in the tree read the same in-flight `variables`).

**Strategy 2 — cache manipulation, the four-step pattern**, executed inside `onMutate` (which fires synchronously *before* the network call):
1. `await queryClient.cancelQueries({ queryKey })` — abort in-flight refetches for that key so a slow background response can't land after your optimistic write and silently revert it. **You must `await` this** — without it, cancel and write race each other.
2. `const snapshot = queryClient.getQueryData(queryKey)` — photograph current state.
3. `queryClient.setQueryData(queryKey, optimisticValue)` — write the bet.
4. `return { snapshot }` — hand the photo forward as `context`.

In `onError(err, variables, context)`: `queryClient.setQueryData(queryKey, context.snapshot)` restores the photo. In `onSettled` (not `onSuccess` — deliberately, since it always fires): `queryClient.invalidateQueries({ queryKey })` to let the server's ground truth win, whether the mutation succeeded, failed, or was rolled back.

The race condition this pattern exists to prevent: without cancelling in-flight requests first, a background refetch triggered by focus/mount/`staleTime: 0` can complete *while your mutation is still pending*, overwrite your optimistic write with stale pre-mutation server data, and then your mutation succeeds and briefly shows the wrong (pre-optimistic) value. `cancelQueries` + snapshot eliminates this.

Choosing between the two: use variables when only one component displays the optimistic state and you want zero cache-touching complexity; use the cache approach when multiple subscribers to the same key need to see the update simultaneously (e.g., a "liked" toggle shown in both a list and a detail view), or when you're toggling a single item's property and want it visible everywhere at once.

**Prove it:** Build an optimistic toggle two ways — variables approach and onMutate/onError/onSettled snapshot-rollback — and force a server error to prove the rollback restores correct state.

---

## Level 6 — Pagination, Infinite Queries, and Prefetching

**Capability:** Ship numbered pagination with no layout flash, infinite-scroll feeds that accumulate pages, and cache-warming prefetches that eliminate request waterfalls.

**Concepts:** paginated queries with stable keys and `placeholderData`; `useInfiniteQuery` with `getNextPageParam`/`pages`/`pageParams`; flattening pages for render; `queryClient.prefetchQuery` and `usePrefetchQuery`; avoiding request waterfalls.

### Teaching

**Numbered pagination** is a normal `useQuery` whose key includes the page (`['todos', {page}]`). Changing pages changes the key, which would normally dip into `pending` and flash a spinner over perfectly good content. `placeholderData: keepPreviousData` fixes this: while the new key's fetch is in flight, TanStack keeps serving the *previous* key's cached data (marked `isPlaceholderData: true`), then atomically swaps in the fresh result the moment it arrives. The component never leaves `status: 'success'`. Always disable the "Next" control while `isPlaceholderData` is true, or rapid clicking can race multiple in-flight page fetches and land on the wrong page.

**`useInfiniteQuery`** is the accumulation engine for "append forever" UIs. Instead of replacing data on each fetch, it appends: the result shape is `{ pages: [...], pageParams: [...] }`. You must flatten before rendering: `data.pages.flatMap(page => page.items)`. Three required moving parts: **`initialPageParam`** (explicit in v5 — the value passed as `pageParam` for the very first fetch; no longer implicit as in v4), **`getNextPageParam(lastPage, allPages, lastPageParam, allPageParams)`** (your function deriving the next cursor/page from the last response — return `undefined`, *not* `null`, to signal "no more pages," since TanStack checks `!== undefined` for `hasNextPage`), and **`fetchNextPage()`** (the imperative trigger, guarded by checking both `hasNextPage` and `!isFetchingNextPage` to avoid duplicate in-flight fetches). `getPreviousPageParam`/`fetchPreviousPage` mirror this for bidirectional lists (e.g., chat history loading upward). Wire the "load more" trigger to a sentinel `<div>` at the list's bottom watched by a native `IntersectionObserver`, calling `fetchNextPage()` on intersection.

**Prefetching** warms the cache on user *intent*, before the click lands. `queryClient.prefetchQuery({ queryKey, queryFn, staleTime })` fires imperatively (e.g. on `onMouseEnter`) and writes to the cache exactly as `useQuery` would — if fresh data already exists it's a no-op. `usePrefetchQuery` is the declarative, hook-based sibling: called during a parent's render, before a Suspense boundary, purely for its side effect (it returns nothing). The practical pattern is **hover-prefetch**: attach `onMouseEnter` to list rows firing `prefetchQuery` for that row's detail key; by the time the click resolves, the detail query hits a warm cache and renders with zero loading state. A subtler pitfall: the `staleTime` used at the prefetch site must be **≥** the `staleTime` used at the eventual consumer's `useQuery` — if the prefetch used a shorter (or default `0`) staleTime, the data is already stale by the time the detail component mounts, triggering an unwanted (if invisible) background refetch.

This collapses the classic **request waterfall** (mount → fetch → wait → render) into (hover → prefetch in background) then (click → mount → cache hit → instant render) — never show a blank screen when you already know what's coming next.

**Prove it:** Ship an infinite-scroll feed with `useInfiniteQuery` + an IntersectionObserver trigger, and add hover-prefetch on rows so the detail route opens pre-cached.

---

## Level 7 — Suspense and the TanStack Router Foundation

**Capability:** Use `useSuspenseQuery` inside a Suspense + error boundary pair so `data` is guaranteed defined; set up file-based TanStack Router routing with typed links and nested layouts.

**Concepts:** `useSuspenseQuery` (data never `undefined` at the type level) with `<Suspense>` + error boundaries; `usePrefetchQuery` before a suspense boundary; file-based vs. code-based routing; the type-safe route tree and generated `routeTree.gen.ts`; typed params and `<Link>`; nested layouts and outlets.

### Teaching

React's Suspense protocol: any library signals "not ready" by **throwing a Promise**; React catches it, renders the nearest `<Suspense fallback>`, and re-renders the subtree from scratch once the promise settles. `useSuspenseQuery` implements this on top of Query's cache: on first render it checks the cache; if missing/stale it starts a fetch and *throws that Promise*; React shows the fallback; when the fetch resolves, React retries the render and this time the hook returns `{ data, status: 'success' }` without throwing. Because the component's execution literally cannot proceed past the hook call while data is absent, TypeScript narrows `data` to `T` — never `T | undefined`. No optional chaining, no early-return guard, ever.

Errors follow the same throw-and-catch mechanics, but with a real thrown `Error` instead of a Promise, caught by the nearest `<ErrorBoundary>` (which must sit **outside** the `<Suspense>` so it catches both suspension-time and post-load errors). This is why `useSuspenseQuery` has no `enabled` option — the contract is strictly "data, error, or still loading," each handled by its matching boundary type.

Suspense makes fetch waterfalls *worse* by default, because a suspended component never mounts, so any fetches its children would have kicked off are deferred until the parent resolves. **`usePrefetchQuery`**, called in a parent (or any sibling rendering earlier), fires the fetch immediately without suspending or returning data — by the time React reaches the child's `useSuspenseQuery`, the fetch is already in flight or done, and the waterfall collapses.

**TanStack Router's file-based routing**: a Vite plugin (`@tanstack/router-plugin/vite`, ordered *before* the React plugin) watches `src/routes/` and auto-generates `routeTree.gen.ts` — a typed data structure encoding every route, its params, and its parent. File → URL mapping: `__root.tsx` is the outermost layout; `index.tsx` → `/`; `posts/index.tsx` → `/posts`; `posts/$postId.tsx` → `/posts/:postId` (the `$` prefix marks a **dynamic segment**); an underscore prefix like `_layout.tsx` creates a **pathless layout route** (contributes UI wrapping without adding a URL segment). Each route file exports a `Route` constant via `createFileRoute('/posts/$postId')({ component })`; the string literal argument is what feeds the type system, ultimately powering `<Link to="/posts/$postId" params={{postId: "42"}}>` autocompletion and compile-time checking, and `Route.useParams()` returning a fully-typed `{ postId: string }` with the key name derived straight from the filename. Rename `$postId.tsx` to `$id.tsx` and every `useParams().postId` reference becomes a compile error — the file name and your code must stay in sync.

Layouts compose via **`<Outlet />`**: a layout route renders `<Outlet />` wherever it wants the matched child route's component to appear, enabling shared nav/sidebars scoped to a section without remounting on internal navigation. `createRootRouteWithContext<{ queryClient }>()` (used instead of plain `createRootRoute`) injects shared context — typically the `QueryClient` — into every route's loader (needed starting level 8).

**Prove it:** Set up file-based routing with nested layouts, render a route's data through `useSuspenseQuery` wrapped in `Suspense` + an error boundary, and add a sibling `usePrefetchQuery` to prevent a waterfall on navigation.

---

## Level 8 — Router Loaders and Search Params as Application State

**Capability:** Hoist async work into parallel route loaders integrated with the Query cache, and make filters/sort/pagination live in validated, typed URL search params.

**Concepts:** route loaders that hoist async work, run in parallel, and preload on intent; integrating loaders with Query via `ensureQueryData`/`ensureInfiniteQueryData`; `validateSearch` with a schema (e.g. Zod) for typed, validated URL state; structural sharing and type-safe search writes; URL as source of truth for filters/sort/pagination.

### Teaching

A **loader** is a function attached to a route via the `loader` property that runs **before** the component renders, at route-match time — not after the component bundle downloads and mounts. Multiple loaders across sibling/nested route segments run **in parallel** by default, structurally eliminating the sequential waterfall that plagues component-level fetching. With `defaultPreload: 'intent'` set on the router, loaders even fire on link hover/focus — before the click.

**`queryClient.ensureQueryData(queryOptions)`** is the bridge between router lifecycle and Query cache: it returns cached data immediately if fresh (respecting `staleTime`), or fetches-then-returns if stale/absent — critically, it resolves to the *actual data*, unlike `prefetchQuery` which resolves to `undefined` and always refetches regardless of freshness (only use `prefetchQuery` in a loader if you deliberately want to force a network call). Because it's idempotent with respect to cache freshness, calling it on every navigation costs nothing extra when the cache is warm. The component then calls `useSuspenseQuery` with the *same* `queryOptions` factory — since the loader already ensured the data, the hook resolves synchronously from cache with no Suspense fallback ever triggering on a warm path.

**`validateSearch`**, typically via `@tanstack/zod-adapter`'s `zodValidator(schema)`, parses and validates the raw URL query string before it reaches loaders, components, or `<Link>`. The critical companion is **`fallback(schema, default)`**: without it, an invalid value (`?page=banana`) throws a parse error that surfaces as a navigation failure; wrapped in `fallback`, both absent *and* invalid values silently substitute the default, making the app resilient to hand-edited URLs and stale bookmarks. Once validated, `Route.useSearch()` returns a fully-typed object — no `parseInt`, no `|| 'default'`, no `undefined` surprises anywhere downstream.

**`loaderDeps`** declares which parts of route state (typically selected search params) the loader depends on: `loaderDeps: ({search}) => ({page: search.page, ...})`. Without it, the router treats the loader as depending only on path params and **will not re-run it when search params change** — a common, silent bug where changing a filter or page in the URL does nothing.

**Structural sharing**: every URL change re-parses the search string; without structural sharing, each parse would produce a new object reference even for identical values, causing every `useSearch()` consumer to re-render on every navigation. TanStack Router deep-compares and reuses the previous reference when values are unchanged, so re-renders only fire on actual value changes.

Writing back to the URL uses two type-safe tools that both accept a **search update function** `prev => next` rather than requiring you to hand-construct a query string: **`useNavigate({from})`** for imperative writes (`navigate({ search: prev => ({...prev, filter: value, page: 1}) })`), and **`<Link to="." search={prev => ({...})}>`** for declarative writes. A near-universal rule: any time a filter or sort changes, reset `page` to `1` in the same navigation call, or the user lands on a page number that no longer makes sense for the new filter.

Wiring requires `context.queryClient` to actually exist — set once via `createRootRouteWithContext<{queryClient}>()` on the root route and `createRouter({routeTree, context: {queryClient}})` when constructing the router; inside loaders you access `context.queryClient` directly (hooks aren't available in loaders, so `useQueryClient()` won't work there).

**Prove it:** Drive a table's filter+sort+page state entirely through validated search params, back the route with a loader calling `ensureQueryData`, and verify no double-fetch between loader and component.

---

## Level 9 — TanStack Table: Headless Row Models and Virtualization

**Capability:** Build a headless table instance with opt-in row-model features, controlled state lifted to the URL, server-side "manual" mode, and virtualization for huge row counts.

**Concepts:** the headless table instance via `useReactTable`; column defs (`accessorKey`/`accessorFn`, `header`, `cell`); the row-model pipeline (`getCoreRowModel` + opt-in sorted/filtered/paginated); controlled state with `onSortingChange`/`onColumnFiltersChange`; `manualSorting`/`manualFiltering`/`manualPagination` for server-side operations; `flexRender`; TanStack Virtual for windowing.

### Teaching

`useReactTable({ data, columns, ...features })` returns a **table instance** — a stable object holding derived state and accessor methods. It renders nothing by itself; your JSX loops over `table.getHeaderGroups()` for `<thead>` and `table.getRowModel().rows` for `<tbody>`, invoking `flexRender(cell.column.columnDef.cell, cell.getContext())` for every header/cell/footer render, since a column def's `header`/`cell` can be a plain string *or* a component/function — `flexRender` normalizes both without you branching manually. Always use `cell.getContext()` / `header.getContext()` rather than hand-constructing a context object; the real one includes `table`, `column`, `row`, `getValue`, `renderValue`, and more that manual construction easily misses.

**Column definitions** use `createColumnHelper<TData>()` for full type inference, then either `accessorKey: 'name'` (reads a flat property directly) or `accessorFn: (row) => derived` (arbitrary/nested derivation) plus optional `header`, `cell`, `enableSorting`, `size`, etc.

The **row-model pipeline** runs in fixed order — `getCoreRowModel → getFilteredRowModel → getSortedRowModel → getPaginationRowModel` — and each stage is strictly **opt-in**: you import and pass the factory only for features you actually use, so an unused model costs zero bundle weight and zero runtime work. `table.getRowModel()` returns whatever the *last registered* stage produced; register only `getCoreRowModel` and you get raw, unprocessed rows. A common silent bug: setting `onSortingChange` and watching sorting state update in React DevTools, but rows never reorder — because `getSortedRowModel()` was never registered. No error is thrown; the state changes and nothing visibly happens.

**Controlled state** follows React's controlled-input pattern: pass `state: { sorting, columnFilters, pagination }` plus matching `onSortingChange`/`onColumnFiltersChange`/`onPaginationChange` handlers, and the table calls your handler instead of managing state internally. Wire those handlers to `useState` for client-only tables, or (following level 8's pattern) to a function that serializes the new state into a URL search param and calls `navigate`.

**`manual*` flags** (`manualSorting`, `manualFiltering`, `manualPagination: true` plus a required `pageCount`) flip the table into server-side mode: it skips running the corresponding client-side row model entirely and trusts that the `data` you hand it is already sorted/filtered/paginated by the server. The `on*Change` callbacks still fire on user interaction — the expectation is you use the new state to fire a server request (typically a `useQuery` whose key includes `sorting`/`columnFilters`/`pagination`) and feed the response back as `data`. Forgetting `pageCount` under `manualPagination: true` makes `table.getPageCount()` return the `-1` sentinel, showing "Page 1 of -1" until you supply the real server count. Mixing a `manual*` flag with its corresponding row-model import is wasted bundle weight — the model will never run once manual mode is on, so remove the import when you flip the flag.

**TanStack Virtual** (`@tanstack/react-virtual`, a fully separate package with zero knowledge of "table") solves the DOM-bloat problem for thousands of rows. `useVirtualizer({ count, getScrollElement, estimateSize, overscan })` returns `getTotalSize()` (the full pixel height, used to size the scroll container so the scrollbar reads correctly) and `getVirtualItems()` (only the currently-visible items, each with `index`, `start` pixel offset, and `size`). You absolutely position each rendered row at `start` inside a container fixed at `getTotalSize()` height. The scroll container **must have an explicit fixed height** (or `max-height` + `overflow-y: auto`) — without one it expands to fit content and never actually scrolls internally. For fixed-height rows, match `estimateSize` exactly to your CSS row height or items pile up/gap; for variable-height rows, pass `measureElement` so the virtualizer corrects itself against real DOM measurements after mount (at the cost of a brief layout flash on first render). Sorting a virtualized table of 50k+ client-side rows causes a visible flicker as everything re-measures — beyond a few thousand rows, switch to server-side sort (`manualSorting: true`) and virtualize only the already-sorted page. A frequent layout mistake: putting `<thead>` inside the scrollable container so headers scroll away — split into a static header table above the scroll div and a body table/structure inside it, manually keeping column widths in sync via `getSize()`.

**Prove it:** Build a sortable/filterable/paginated grid wired to URL state from level 8, switch it to manual server-side mode, then virtualize a 50k-row variant with `useVirtualizer`, confirming no off-screen DOM nodes.

---

## Level 10 — Architecting the Composed TanStack App

**Capability:** Design query-key factories, invalidation contracts, a deliberate data-loading policy, and an SSR/hydration plan as documented, defensible architecture — not emergent per-feature choices.

**Concepts:** query-key factories and a typed `queryOptions` catalog; cache organization and invalidation contracts across features; SSR/streaming with `dehydrate`/`HydrationBoundary`; TanStack Start composition (verify current API status — Start reached RC in April 2026); fetch-on-render vs. render-as-you-fetch vs. loader-prefetch; the headless philosophy as a system-design principle; testing, retry/offline strategy, bundle/perf budgets.

### Teaching

At scale, ad-hoc query keys and scattered invalidation calls become a maintenance liability — hundreds of keys with no naming convention, invalidation logic reconstructible only by reading every `onSuccess` handler by hand. The fix is treating the data layer as designed architecture with four explicit decisions.

**1. The queryOptions catalog.** `queryOptions({ queryKey, queryFn, ...defaults })` is a v5 helper bundling a key, fetch function, and defaults (`staleTime`, `gcTime`, `retry`, `select`) into one typed object passable to `useQuery`, `useSuspenseQuery`, `prefetchQuery`, `ensureQueryData`, `getQueryData`, and `setQueryData` alike — the return type of `queryFn` propagates through every call site automatically. Architecturally, collect these into one module per domain (`src/queries/tasks.ts`) rather than co-locating with components; components and loaders import from the catalog and never write a raw key array. Inside each catalog file, a private key factory establishes the hierarchy (`keys.all() → ['tasks']`, `keys.list(filters) → [...keys.all(), 'list', filters]`, `keys.detail(id) → [...keys.all(), 'detail', id]`) and the public export exposes only typed `queryOptions(...)` bundles built from it.

**2. Invalidation contracts.** The naive `invalidateQueries({ queryKey: ['tasks'] })` after every mutation works but becomes untraceable at scale. Make it explicit: document, per mutation, exactly which key prefixes it invalidates and which it seeds — as a table (mutation → invalidates → seeds) living as a JSDoc comment next to the mutation or in an ADR. `createTask` might invalidate `['tasks','list']` (all filter variants, via prefix match) and seed `taskQueries.detail(id)` with `setQueryData` to avoid an immediate redundant GET after POST. Treat this table as a testable artifact, not documentation — an integration test asserting `dataUpdatedAt` advances after a mutation catches drift between the map and the actual implementation.

**3. Data-loading policy.** Two extremes: **fetch-on-render** (components call `useQuery` directly — simple, but creates parent-mounts-then-child-fetches waterfalls) versus **loader-prefetch** (the router loader fetches everything up front — no waterfall, but the loader must know every downstream query need). The practical middle path, **render-as-you-fetch**, uses `ensureQueryData` in the loader for above-the-fold, critical data (respecting `staleTime` — cache-first on back-navigation) while deferring secondary panels (comments, activity feeds) to component-level `useQuery` calls that don't block the route transition. Document this per route as a one-line comment: `// Loading policy: loader ensures taskDetail. Comments fetched on render.`

**4. SSR and hydration — one cache, two runtimes.** The server executes queries into a `QueryClient`, then **`dehydrate(queryClient)`** serializes the cache to a plain JSON-safe object; the client wraps its tree in **`<HydrationBoundary state={dehydratedState}>`**, which merges the server-filled state into the client's own `QueryClient` **by update timestamp** (fresher client data from a prior navigation always wins over a stale server snapshot). The server and client must call the *identical* `queryOptions(...)` factory with identical arguments, or the client computes a different key, finds nothing cached, and silently refetches — this is precisely why the catalog is a single source of truth. A hard rule: instantiate a **new `QueryClient` per SSR request**, never a shared singleton — reusing one across requests leaks one user's cached data into another's response. TanStack Start (RC as of April 2026 — verify current stable status against the docs before committing) extends this pattern with server functions and isomorphic loaders running server-side on first load, client-side on subsequent navigation; returning an *unawaited* promise from a loader enables **streaming** — the initial HTML flushes immediately while lower-priority data arrives later, with `useSuspenseQuery` showing its fallback until the streamed value lands. Use `shouldDehydrateQuery` on `dehydrate()` to exclude sensitive per-user data from being embedded in HTML served to a CDN.

**The headless philosophy as system design.** Every TanStack library ships a *contract*, not an implementation: give the cache a key and a function, it manages lifetime; give the router a path and a loader, it manages navigation; give the table data and row models, it manages sorting/filtering/pagination. At the architecture level this means: you own the shape of your data layer (the catalog), you own the invalidation rules (the contract table), you own the loading policy (loader vs. component vs. stream) — and the library enforces the mechanics so you cannot accidentally forget to refetch or accidentally double-fetch. An architecture built this way is auditable (read `src/queries/` and `src/mutations/` to understand the whole data contract), testable (mock at the `queryFn` level so the same tests run regardless of UI framework), and safe to grow because the rules are written down rather than rediscovered per feature. Round out the system with a **retry/offline policy** (`retry`, `retryDelay`, `networkMode: 'offlineFirst'` for PWAs) and **bundle budgets** (code-split route chunks via `React.lazy`/`lazyRouteComponent`; avoid barrel-importing the whole queryOptions catalog into every route, which bloats every chunk with definitions the route never uses).

**Prove it:** Author an architecture decision record covering a query-key factory + `queryOptions` module for one feature domain, an invalidation map per mutation, a documented loader-vs-`useQuery` policy, and a server-rendering/hydration plan — then defend each tradeoff against the alternatives.

---

## Glossary

**accessorFn** — Column def option supplying `(row) => value` to derive a cell's value, for transformed or nested data.
**accessorKey** — Column def option naming a direct property key to read a cell's value from flat data.
**active query** — A query with at least one mounted observer; eligible for background refetch on focus/reconnect/interval.
**background refetch** — A fetch running while stale (or fresh, if forced) cached data is already displayed; delivers stale-while-revalidate with no spinner.
**built-in row models** — TanStack Table's pre-packaged row-transformation pipelines (`getCoreRowModel`, `getSortedRowModel`, etc.); you opt into only what you use.
**cacheTime** — Legacy v4 name for `gcTime`; removed in v5.
**cancelQueries** — `QueryClient` method that aborts in-flight fetches matching a filter; used before optimistic writes to prevent overwrite races.
**client state** — UI state living entirely in the browser with no server source of truth (modals, form drafts, tabs).
**code-based routing** — Defining the TanStack Router route tree explicitly in TypeScript (`createRootRoute`, `createRoute`, `createRouter`) rather than via files.
**column def** — The config object describing one table column: id/accessorKey/accessorFn plus header/cell/footer and feature flags.
**column visibility** — Runtime show/hide of table columns via `toggleVisibility()`/`columnVisibility` state.
**data transformations (select)** — Reshaping server data inside `select` rather than the component; the raw response stays cached, the transformed result is returned.
**deferred hydration** — Streaming slower data to the client after initial HTML flush via `defer()`/`Await`.
**dehydrate** — Serializes a `QueryClient`'s cache into a JSON-safe object for SSR transport to the browser.
**dependent query** — A query with `enabled` derived from another query's result, so it only fires after a prerequisite resolves.
**Devtools** — Browser overlay panels (`react-query-devtools`, `router-devtools`) visualizing cache/route state live in development.
**enabled** — `useQuery` option that, when false, prevents the query from running.
**ensureQueryData** — `QueryClient` method returning cached data if fresh, else fetching and awaiting; used in loaders because (unlike `prefetchQuery`) it resolves to actual data.
**error boundary** — A component catching descendant render-time errors; `useSuspenseQuery` throws to the nearest one.
**error state** — The state when `queryFn` throws/rejects; exposed as `{isError, error}` after configured retries are exhausted.
**file-based routing** — Route-tree generation from a `src/routes/` directory convention via a Vite plugin, producing `routeTree.gen.ts`.
**filter function** — TanStack Table function deciding row-match for a filter criterion (`includesString`, custom `filterFns`, etc.).
**flexRender** — Utility rendering a column def's header/cell/footer regardless of whether it's a string or component.
**fresh** — Cache state before `staleTime` elapses; served without triggering background refetch.
**gcTime** — How long an inactive query's data stays cached before garbage collection (default 5 min; renamed from `cacheTime` in v5).
**getCoreRowModel / getFilteredRowModel / getGroupedRowModel / getNextPageParam / getPaginationRowModel / getPreviousPageParam / getSortedRowModel** — The row-model factories (Table) and infinite-query cursor functions (Query) described in levels 6 and 9.
**global filter** — A single filter value applied across all table columns simultaneously.
**headless** — Architecture pattern: library ships logic/state/a11y, zero markup or styles; you own 100% of rendering.
**HydrationBoundary** — Component merging a `dehydrate()`-produced state into the client `QueryClient`, by update timestamp.
**inactive query** — A query with no mounted observers; stays cached until `gcTime` expires.
**infinite query** — See `useInfiniteQuery`.
**invalidateQueries** — Marks matching cached queries stale and refetches any with active observers; the default post-mutation sync strategy.
**keepPreviousData** — v4 boolean option, replaced in v5 by `placeholderData: keepPreviousData` (the exported helper function).
**Link** — Type-safe TanStack Router anchor component; `to`/`params`/`search` are compile-time checked against the route tree.
**loader / loaderDeps** — A route-level async function running before render (loader), and the option declaring which search/path state should trigger its re-run (loaderDeps).
**manual pagination / sorting / filtering** — Table modes where the server (not the table) performs the corresponding operation; the table just renders the given data.
**mutation** — A write operation managed by `useMutation`; no cache key, no automatic run, no automatic retry by default.
**network mode** — `networkMode` setting controlling offline behavior (`'online'` default, `'always'`, `'offlineFirst'`).
**nested layouts** — Parent routes rendering `<Outlet/>` for child routes to fill, enabling shared shells without remounting.
**notifyOnChangeProps** — `useQuery` option restricting which result properties trigger re-render.
**observer** — Internal object connecting a `useQuery` call to its cache entry; multiple observers on one key share one fetch (deduplication).
**onError / onMutate / onSettled / onSuccess** — `useMutation` lifecycle callbacks; `onMutate` fires before the mutation function (optimistic-write hook), `onSettled` always fires (invalidation hook), `onSuccess`/`onError` are outcome-specific. (`onSuccess`/`onError` were removed from `useQuery` in v5; they remain on `useMutation`.)
**optimistic update** — Reflecting a mutation's expected result in the UI before server confirmation.
**Outlet** — Router component marking where a parent route renders its active child.
**pageParam** — The cursor/page value passed to `queryFn` in `useInfiniteQuery`; seeded by `initialPageParam`.
**pending state** — v5 term (replacing v4 `loading`) for "no cached data yet, no fetch completed."
**placeholderData** — Option supplying substitute display data during a fetch, without caching it; v5's mechanism for the keep-previous-page pattern.
**prefetchQuery** — Fetches and caches without creating an observer; returns `Promise<void>`, not data; ignores freshness unless you pass `staleTime` explicitly.
**query / query cache / query key / query key factory** — A fetch identified by a serializable array key (levels 1–2); the in-memory store of all entries; the array itself; the pattern of centralizing key construction in one module (level 10).
**QueryClient / QueryClientProvider** — The class owning the cache and its imperative methods; the context provider making one instance available to a subtree.
**queryFn** — The async function performing the actual fetch; must throw on failure; receives `{queryKey, signal, pageParam, meta}`.
**queryOptions** — v5 helper bundling `queryKey`+`queryFn`+defaults into one reusable, typed object.
**refetchInterval / refetchOnMount / refetchOnReconnect / refetchOnWindowFocus** — The polling option and the three automatic background-refetch triggers.
**request deduplication** — Multiple simultaneous observers on one key share a single in-flight request.
**retry** — Automatic re-attempt count for a failed `queryFn` (default 3 for queries, 0 for mutations).
**rollback** — Reverting an optimistic update in `onError` using the `context` snapshot from `onMutate`.
**route tree / router context** — The generated hierarchical route data structure; data (typically the `QueryClient`) passed into `createRouter({context})` and available in loaders/components.
**search params as state / validateSearch** — Treating URL query params as typed, validated first-class app state via a schema (commonly Zod).
**select** — `useQuery` option transforming cached data for a component while the raw response stays cached; participates in structural sharing.
**server functions (TanStack Start)** — Functions decorated with `createServerFn()`, executing server-side but callable like normal client functions.
**server state** — Remote, asynchronous, shareable/staleable data — Query's core subject.
**SSR streaming** — Sending initial HTML immediately and pushing further chunks as Suspense boundaries resolve; paired with `dehydrate`/`HydrationBoundary`.
**stale / stale-while-revalidate** — Cache state after `staleTime` elapses; the pattern of serving stale data immediately while refetching in the background.
**staleTime** — How long fetched data is considered fresh (default `0`); `Infinity` disables automatic refetching.
**structural sharing** — Reusing unchanged object references between an old and new server response (or parsed search params) so `Object.is` re-render checks only fire on real changes.
**Suspense boundary** — A `<Suspense fallback>` wrapper catching thrown promises from descendants.
**TanStack Form / Query / Router / Start / Table / Virtual** — The family: headless forms; async server-state caching (formerly React Query); type-safe navigation; the full-stack meta-framework; headless data grids (formerly React Table); headless windowing (formerly React Virtual).
**type-safe params** — Router's guarantee that `params`/`search` shapes are known to TypeScript at compile time from the route definition.
**useInfiniteQuery / useMutation / usePrefetchQuery / useQuery / useReactTable / useRouterState / useSuspenseQuery / useVirtualizer / useWindowVirtualizer** — The primary hooks covered across all ten levels; see their respective level sections for full anatomy.
**validateSearch** — Route option parsing/validating raw URL search params before exposing them anywhere downstream.
**virtual item / virtualization** — One visible-range entry (`{index, start, size, key}`) from `getVirtualItems()`; the technique of rendering only in-viewport DOM nodes.
**waterfall (request waterfall)** — Sequential, avoidable fetch dependency chains; the anti-pattern that loaders and prefetching exist to eliminate.
**zombie query** — Informal term for an observer/closure outliving the data it subscribed to; mostly mitigated in v5 by structural sharing and the observer model, but still a risk in complex subscriptions.
