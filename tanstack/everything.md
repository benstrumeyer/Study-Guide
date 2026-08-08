Tanstack. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/high-level-lesson.md)
5. [Why Tanstack And The Headless Mental Model](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/lessons/L01-why-tanstack-and-the-headless-mental-model.md)
6. [First Queries The Cache And Query Keys](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/lessons/L02-first-queries-the-cache-and-query-keys.md)
7. [Freshness Staletime Vs Gctime And Refetching](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/lessons/L03-freshness-staletime-vs-gctime-and-refetching.md)
8. [Mutations Invalidation And Cache Updates](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/lessons/L04-mutations-invalidation-and-cache-updates.md)
9. [Optimistic Updates And Rollback](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/lessons/L05-optimistic-updates-and-rollback.md)
10. [Pagination Infinite Queries And Prefetching](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/lessons/L06-pagination-infinite-queries-and-prefetching.md)
11. [Suspense And The Tanstack Router Foundation](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/lessons/L07-suspense-and-the-tanstack-router-foundation.md)
12. [Router Loaders And Search Params As State](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/lessons/L08-router-loaders-and-search-params-as-state.md)
13. [Tanstack Table Headless With Row Models And Virtualization](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/lessons/L09-tanstack-table-headless-with-row-models-and-virtualization.md)
14. [Architecting The Composed Tanstack App](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/lessons/L10-architecting-the-composed-tanstack-app.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/tanstack/dictionary.md)


Part 1. Index.

TanStack, Query, Router, Table & the Headless Stack.
From "I called useQuery once" to architecting type safe data fetching, routing, and tables on the headless TanStack ecosystem.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: why tanstack and the headless mental model
L02: first queries the cache and query keys
L03: freshness staletime vs gctime and refetching
L04: mutations invalidation and cache updates
L05: optimistic updates and rollback
L06: pagination infinite queries and prefetching
L07: suspense and the tanstack router foundation
L08: router loaders and search params as state
L09: tanstack table headless with row models and virtualization
L10: architecting the composed tanstack app


Part 2. Rubric.

TanStack, Query, Router, Table & the Headless Stack.

Self Assessment Rubric (1, 10).

TanStack is a family of headless, framework agnostic libraries that each own a distinct slice of the frontend problem. "Headless" means the library ships logic, state, and data management, not markup or styles. You own the render layer completely. The rubric below is blunt: pick the highest level where every bullet is genuinely comfortable, not aspirationally familiar.

Verify exact default values, hook signatures, and TanStack Start stability status against the current official docs at tanstack.com before treating any number in this rubric as authoritative.


Part 3. Concepts.

TanStack, Query, Router, Table & the Headless Stack: CONCEPTS Ladder.

TanStack is a collection of headless, framework agnostic libraries that each own a distinct slice of the frontend problem space. "Headless" means they handle logic, state, and data flow without imposing any markup or visual opinion, you own the render layer. The stack covers server state caching (Query), type safe navigation (Router), powerful data grid primitives (Table), list/grid windowing (Virtual), and form management (Form), with TanStack Start emerging as a full stack meta framework wrapping Router and Query together. This ladder climbs from first principles to production architecture, one concept cluster at a time.

Rung 1, Beginner Why TanStack Exists & the Headless Mental Model.

Cluster: Server state vs. client state; why a fetch cache layer beats useEffect + useState; what "headless" means; the TanStack family and which problem each library owns; framework agnostic cores with thin React adapters.

Most React apps start by fetching data inside useEffect and storing it in useState. This pattern works but leaves you hand rolling loading flags, error states, deduplication, background refresh, and cache invalidation, problems every app needs and that useEffect solves poorly. TanStack Query separates server state (remote data you don't own, that can go stale) from client state (UI state you fully control), and handles the former with a dedicated fetch and cache layer. "Headless" means each TanStack library ships pure logic, hooks, instances, and utilities, and lets you supply the JSX; this makes the libraries usable across React, Vue, Solid, Angular, and Svelte via thin adapters without rewriting core logic.

Handle: Write a one page "when do I reach for which TanStack library" decision note (Query for async data, Router for navigation, Table for grids, Virtual for long lists, Form for form state), then refactor a single useEffect data fetch into a useQuery call that exposes isPending, isError, and data.

Rung 2, Beginner First Queries: The Cache and Query Keys.

Cluster: useQuery anatomy (queryKey, queryFn, returned status/data/error); QueryClient and QueryClientProvider; the cache as a key becomes entry map; array query keys as cache addresses; key hierarchy and serialization; isPending/isError/isSuccess; the Devtools panel.

In v5 useQuery takes a single options object. The queryKey is an array that acts as the cache address, and are distinct entries, and the key is serialized deterministically so order inside objects within the key matters. The QueryClient holds the in memory cache and is provided to the component tree via QueryClientProvider. The returned object gives you data, error, and a status discriminant (isPending, isError, isSuccess) that you can switch on for clean conditional rendering. The panel lets you inspect every cache entry, its status, last updated time, and observer count in real time.

Handle: Stand up a QueryClient and QueryClientProvider, build a list + detail screen where the detail query key includes the selected id, and use the Devtools panel to watch entries appear as active, become inactive on unmount, and eventually be garbage collected.

Rung 3, Novice Freshness: staleTime vs. gcTime and Refetch Triggers.

Cluster: The fresh becomes stale lifecycle; staleTime as the "don't refetch yet" window; gcTime as how long inactive data lingers before garbage collection; refetchOnWindowFocus / refetchOnMount / refetchOnReconnect; placeholderData and keepPreviousData behavior; stale while revalidate; sensible defaults.

Every cache entry moves through a lifecycle: it starts fresh, transitions to stale after staleTime elapses (default, immediately stale), and is eventually garbage collected after gcTime once all observers unmount (default 5 minutes, verify in current docs). A stale entry is still returned immediately (stale while revalidate), but a background refetch is triggered on window focus, mount, or reconnect unless you disable those flags. placeholderData lets you show previous or synthetic data while a new fetch runs, eliminating layout flashes between paginated pages; setting it to keepPreviousData (or the keepPreviousData helper in v5) preserves the last successful result while the next page loads.

Handle: Tune staleTime and gcTime on two queries to produce two deliberate behaviors, one that never refetches on window focus and one that always does, and narrate why each refetch fired or didn't using the Devtools network timeline.

Rung 4, Novice Mutations, Invalidation, and Targeted Cache Updates.

Cluster: useMutation lifecycle (mutate, onSuccess/onError/onSettled); invalidateQueries with partial/hierarchical key matching; setQueryData for surgical writes; query filters (exact, predicate); the read vs write distinction; when to invalidate vs. directly patch the cache.

useMutation wraps write operations (POST / PUT / DELETE). Its options object accepts mutationFn and callbacks: onSuccess fires after a successful server response, onError after a failure, and onSettled always, making it the right place for cleanup. The simplest post mutation strategy is, which marks all matching entries stale and triggers a background refetch for any active observer. Partial key matching means invalidates, etc. For latency sensitive flows you can skip the refetch and call queryClient.setQueryData to patch the cache directly, faster but risky if the server shape diverges from your patch.

Handle: Implement create / update / delete mutations that invalidate the right cache slice by partial key match; then convert one to a direct setQueryData patch and document the tradeoff in a code comment.

Rung 5, Intermediate Optimistic Updates and Rollback.

Cluster: Two optimistic strategies, UI from mutation variables (no rollback needed) vs. cache manipulation via onMutate; cancelQueries to stop in flight refetches; snapshotting previous cache state; rolling back in onError using the returned context; reconciling in onSettled; perceived latency UX and race conditions.

Optimistic updates make writes feel instant. Strategy one is the simplest: derive the UI change directly from the mutation's variables while the request is in flight, no cache manipulation, no rollback needed if you re fetch on settle. Strategy two mutates the cache immediately in onMutate: call cancelQueries to prevent concurrent refetches from overwriting your optimistic value, snapshot the current cache entry, apply the optimistic patch with setQueryData, and return the snapshot as context. In onError, restore the snapshot from context. In onSettled, invalidate so the server's truth eventually wins. The cancelQueries + snapshot pattern eliminates the race condition where a stale background refetch lands after your optimistic write and reverts it.

Handle: Build an optimistic toggle two ways, once with the variables approach and once with the onMutate / onError / onSettled snapshot and rollback pattern, and force a server error to prove the rollback restores correct state.

Rung 6, Intermediate Pagination, Infinite Queries, and Prefetching.

Cluster: Paginated queries with stable keys and placeholderData to avoid layout flashes; useInfiniteQuery with getNextPageParam / pages / pageParams; flattening pages for render; queryClient.prefetchQuery and usePrefetchQuery to warm the cache on intent (hover / viewport entry); avoiding request waterfalls.

Paginated queries use a page number or cursor as part of the query key  and pass so the previous page stays visible while the next loads. useInfiniteQuery extends this: queryFn receives a pageParam, and getNextPageParam extracts the next cursor from the last page's response. The result contains a pages array (all fetched pages) and pageParams; you flatten pages to a single list for rendering. Prefetching warms the cache before the user navigates: queryClient.prefetchQuery fires imperatively (e.g., on row hover), and usePrefetchQuery fires declaratively inside a component (e.g., near the viewport). Both populate the cache so the subsequent useQuery call returns instantly with no loading state.

Handle: Ship an infinite scroll feed with useInfiniteQuery and an IntersectionObserver trigger, and add hover prefetch on list rows so the detail route opens with data already cached.

Rung 7, Intermediate Suspense and the TanStack Router Foundation.

Cluster: useSuspenseQuery (data is never undefined at the type level) with + error boundaries; usePrefetchQuery before a suspense boundary; file based vs. code based routing; the type safe route tree and generated routeTree.gen.ts; typed params and; nested layouts and outlets.

useSuspenseQuery is the Suspense integrated variant of useQuery: it throws a Promise while loading (caught by the nearest boundary) and throws an error on failure (caught by the nearest error boundary), meaning the returned data is always defined, no undefined checks needed. TanStack Router reached stable v1 and supports both code based and file based routing; the file based approach generates a routeTree.gen.ts that gives you end to end TypeScript types on, useParams, and useSearch. Routes compose via nested layouts with, and each segment can independently manage its own data and error boundary, enabling fine grained loading skeletons without waterfall fetches.

Handle: Set up TanStack Router with file based routing and nested layouts, render a route's data through useSuspenseQuery wrapped in and an error boundary, and add a sibling usePrefetchQuery to prevent a fetch waterfall on navigation.

Rung 8, Advanced Router Loaders and Search Params as Application State.

Cluster: Route loaders that hoist async work, run in parallel, and preload on intent; integrating loaders with Query via ensureQueryData / ensureInfiniteQueryData so loaders only fetch what isn't cached; validateSearch with a schema (e.g., Zod) for typed, validated URL state; structural sharing and type safe search writes; URL as source of truth for filters / sort / pagination.

TanStack Router's loader function runs before a route renders, you call inside it, which resolves instantly if the cache already has fresh data and only fires a network request when it doesn't. Multiple loaders at different route segments run in parallel, eliminating the sequential waterfall inherent in component level fetching. validateSearch accepts a schema (Zod is the common choice) that parses and validates the URL search string at the type level, making filter/sort/pagination state live in the URL with full TypeScript inference. Type safe and useSearch ensure URL state writes are checked at compile time, and structural sharing prevents unnecessary re renders when search params serialize to the same value.

Handle: Drive a table's filter + sort + page state entirely through validated search params, back the route with a loader that calls ensureQueryData so navigation is instant and SSR safe, and verify there is no double fetch between the loader and the component's useQuery.

Rung 9, Advanced TanStack Table: Headless Row Models and Virtualization.

Cluster: The headless table instance via useReactTable; column defs (accessorKey / accessorFn, header, cell); the row model pipeline (getCoreRowModel + opt in getSortedRowModel / getFilteredRowModel / getPaginationRowModel); controlled state with onSortingChange / onColumnFiltersChange; manualSorting / manualFiltering / manualPagination flags for server side operations; flexRender; TanStack Virtual for windowing large row sets.

TanStack Table v8 is entirely headless: useReactTable returns a table instance but renders nothing, you map over and to produce whatever markup you want, calling to invoke the cell renderer. Row models are processed in a fixed pipeline order (core becomes filter becomes group becomes sort becomes expand becomes paginate), and you opt into each stage by passing the corresponding function. Controlled state (sorting, columnFilters, pagination) is lifted out via state + callbacks so your URL or store owns the truth. Flip on (and siblings) and send sort/filter/page params to the server instead, the table just renders what you give it. For 50k+ rows, combine TanStack Table with useVirtualizer from: getTotalSize gives the scroll container its full height and getVirtualItems gives the slice of rows to actually render.

Handle: Build a sortable, filterable, paginated data grid wired to URL state from rung 8; then switch it to manual server side mode; then virtualize a 50k row variant with useVirtualizer, confirming smooth scroll with no off screen DOM nodes.

Rung 10, Master Architecting the Composed TanStack App.

Cluster: Query key factories and a typed queryOptions catalog; cache organization and invalidation contracts across features; SSR / streaming with dehydrate / HydrationBoundary; TanStack Start composition (server functions, loaders on server + client, ensureQueryData), verify current API status in docs as Start reached RC in April 2026; choosing fetch on render vs. render as you fetch vs. loader prefetch; the headless philosophy as a system design principle; testing, error / retry / offline strategy, and bundle / perf budgets.

At scale, ad hoc query keys and mutation side effects become a maintenance burden. A query key factory centralizes key construction as plain functions, and pairing each factory with a call (a v5 helper that bundles queryKey + queryFn + defaults) lets loaders and components reference identical options objects, eliminating key drift and enabling type inference end to end. An invalidation map documents which mutations invalidate which key families, making cache contracts explicit and reviewable. For SSR, call on the server to serialize the cache, pass the frozen state to the client, and wrap the component tree in to merge it into the client QueryClient without re fetching. TanStack Start (RC as of April 2026, check current docs for stable status) builds on this by running Router loaders on the server, streaming dehydrated cache state, and hydrating on the client with zero duplicate requests. The headless philosophy carries into testing: mock at the queryFn level, not at the component level, so the same unit tests pass regardless of which UI framework is in use.

Handle: Author an architecture decision record covering: a query key factory + queryOptions module for one feature domain, an invalidation map per mutation, a documented loader vs useQuery data loading policy, and a server rendering / hydration plan, then defend each tradeoff against the alternatives.


Part 4. High Level Lesson.

TanStack, Query, Router, Table & the Headless Stack.

TanStack is a family of headless, framework agnostic libraries, each owning one distinct slice of the frontend problem: Query (server state caching), Router (type safe navigation), Table (data grid logic), Virtual (list/grid windowing), and Form (form state), with TanStack Start emerging as a full stack meta framework built on Router + Query. "Headless" means each library ships pure logic, hooks, instances, state machines, and lets you supply 100% of the markup and CSS. The cores are framework agnostic; React usage flows through thin adapter packages (, etc.), so the mental models here largely transfer to Vue, Solid, Svelte, and Angular too.

By the end of this lesson you will be able to: replace useEffect+useState data fetching with a cache backed model; tune freshness and garbage collection; wire mutations that invalidate or surgically patch the cache; build optimistic UI with real rollback; paginate and infinite scroll with zero layout flash; drive routes with Suspense and type safe file based routing; hoist data fetching into parallel route loaders with the URL as source of truth; build headless, virtualized data tables; and architect the whole stack, key factories, invalidation contracts, SSR hydration, as a coherent system.

The ten levels build directly on each other: 1, 2 establish the cache and its addressing scheme; 3, 5 teach freshness and writing to the cache (plain and optimistic); 6, 7 add pagination, infinite lists, prefetching, and Suspense; 8, 9 hoist data into the router and build headless tables; 10 zooms out to system architecture. Nothing here is safe to skip, later levels assume the vocabulary of earlier ones.

How to use this lesson: Read it top to bottom once, then treat each level's "Prove it" line as a checklist to actually build. Ask questions out loud as you go, this document is designed to be read to you and interrupted.

The 10 Level Map.

Level 1, Why TanStack Exists & the Headless Mental Model.

Capability: Articulate why server state is a different category from client state, know what "headless" means, and name each TanStack package and the single problem it owns.

Concepts: server state vs. client state; why a fetch cache layer beats useEffect+useState; what "headless" means; the TanStack family and which problem each library owns; framework agnostic cores with thin React adapters.

Teaching.

Most React apps start by fetching inside useEffect and storing the result in useState. This works until you need loading flags, error states, deduplication of concurrent requests, background refresh, and cache invalidation, problems every real app needs solved and that raw useEffect solves poorly, ad hoc, in every component that fetches.

The root issue is a category error: server state is not your state. It's a snapshot of something living elsewhere that can go stale, be shared across components, and change without your knowledge. Client state, modal open/closed, form drafts, selected tabs, is authoritative the instant you set it; useState/useReducer are great fits. Server state is asynchronous, shared, and always potentially out of date. Treating a borrowed snapshot like an owned variable inherits five problems at once: staleness, duplication (each component keeps its own copy), manual loading state choreography, race conditions (a fast second request resolving before a slow first one), and scattered invalidation logic when a mutation changes the server.

TanStack Query is a server state synchronization library: it puts a typed, observable cache between your components and your data source. At its center is a QueryClient holding an in memory Query Cache, a map from query key to query entry. Calling useQuery doesn't trigger a fetch directly; it subscribes (registers an observer) to a cache entry. If nobody has asked for that key yet, the cache schedules a fetch. If someone has, and data exists, it's served immediately, even if a background refetch is subsequently triggered. This is why ten components calling useQuery with the identical key produce exactly one network request (request deduplication), and why all subscribers are notified together the instant it resolves.

In v5, useQuery exposes a status machine with two orthogonal axes: status (, do you have data yet) and fetchStatus (, is a request in flight right now). A query can be and simultaneously, that's a background refetch: you have good enough data showing while fresher data is quietly checked. This state is nearly impossible to represent cleanly with three independent booleans, which is exactly what the old pattern forced you into.

"Headless" is the architectural philosophy tying the whole family together: a library ships behavior (state management, sorting algorithms, route trees, virtualization math) and zero markup. You own 100% of the HTML/CSS; the library owns 0%. This is the opposite of a component library like Material UI, which ships pre rendered, pre styled components you customize within bounds. Headless means TanStack Table works equally well inside a virtualized window, a CSS Grid, or a plain; TanStack Router works with any UI kit; you can adopt one TanStack library without disturbing your existing design system.

The framework agnostic core: implements the cache, the observer pattern, and the status machine independent of any UI framework. Adapters (, etc.) wire that core into each framework's reactivity system. This is why the mental model, cache, keys, staleness, observers, transfers almost entirely if you later work in Vue or Solid.

The family, and which problem each owns: Query (async server data, fetching, caching, sync); Router (URL driven, type safe navigation); Table (sorting/filtering/pagination/grouping logic for tabular data, zero markup); Virtual (windowing math for huge lists, zero DOM, pairs with Table or standalone lists); Form (headless, typed form/field state, not covered deeply in this ladder); Start (a full stack framework wrapping Router + Query with SSR, server functions, and Vite powered bundling, roughly the TanStack answer to Next.js/Remix).

Prove it: Write a one page "when do I reach for which TanStack library" decision note, then refactor one useEffect data fetch into a useQuery call exposing isPending, isError, and data.

Level 2, First Queries: The Cache and Query Keys.

Capability: Wire up QueryClientProvider, call, destructure the result correctly, and use array keys as deliberate cache addresses.

Concepts: useQuery anatomy (queryKey, queryFn, returned status/data/error); QueryClient and QueryClientProvider; the cache as a key becomes entry map; array query keys as cache addresses; key hierarchy and serialization; isPending/isError/isSuccess; the Devtools panel.

Teaching.

QueryClient is a class instantiated once, at module scope, never inside a component, and handed to the whole tree via. Creating it inside a component means every render spawns a fresh, empty cache, silently destroying whatever was cached before. Internally the client holds a QueryCache, conceptually. Each entry records the last resolved data, status, fetchStatus, timestamps for freshness bookkeeping, and an observer count. When observer count hits zero the entry becomes inactive and a gcTime countdown begins (level 3's subject).

Query keys must be arrays. is the simplest form; addresses one item; adds filter/sort/pagination context as a trailing object. Keys are serialized (conceptually via JSON.stringify) with one crucial twist: object key order inside the array doesn't matter, and are the same cache entry, but array element order does: ≠. This hierarchy is not just cosmetic; naming keys is what makes prefix based invalidation (level 4) possible later., queryFn is any function returning a Promise; TanStack Query doesn't care if it's fetch, Axios, GraphQL, or tRPC, only that it resolves with data or rejects on failure. It must throw on failure, swallowing an error and returning undefined makes the query think it succeeded with garbage data. The result object gives you: status, the convenience booleans isPending/isError/isSuccess, data, error, isFetching, isStale, and refetch. The critical distinction: isPending means "I have no data at all yet" (use this for your skeleton/loading state); isFetching means "a request is happening right now," which can be true even while you already have data (a background refetch), use it only for subtle, non blocking indicators. The correct guard order is always isPending becomes isError becomes render data (TypeScript will then correctly narrow data to be defined).

This status machine design makes "impossible states" (e.g. and simultaneously) structurally unrepresentable, a real improvement over three independent useState booleans.

The Devtools (, mounted as a child of QueryClientProvider) show every cache entry live: its key, status, data, observer count, and timing. It's your primary debugging instrument, before reaching for configuration options, check what the cache is actually doing.

Prove it: Stand up a QueryClient/QueryClientProvider, build a list+detail screen where the detail key includes the id, and use Devtools to watch entries go active becomes inactive becomes garbage collected.

Level 3, Freshness: staleTime vs. gcTime and Refetch Triggers.

Capability: Explain the fresh becomes stale lifecycle, tune staleTime/gcTime deliberately, and control the three automatic refetch triggers.

Concepts: the fresh becomes stale lifecycle; staleTime as the "don't refetch yet" window; gcTime as how long inactive data lingers before GC; refetchOnWindowFocus/refetchOnMount/refetchOnReconnect; placeholderData/keepPreviousData; stale while revalidate; sensible defaults.

Teaching.

Two entirely independent clocks govern every cache entry. staleTime (default, stale the instant data arrives) is how long data is trusted as "fresh enough" that no automatic refetch trigger will fire. gcTime (default 5 minutes, verify in current docs, it can shift across releases) only starts counting once a query has zero active observers; when it expires, the entry is evicted from the cache entirely. These clocks run on different axes: a query can be stale but still cached; a query can be fresh yet garbage collected if unmounted long enough. The classic mnemonic: staleTime = refetch eagerness while in use; gcTime = memory retention after unused. Keep as a baseline, if gcTime is shorter, data can be evicted before it even goes stale, turning every re subscribe into a cold start.

Being stale is not the same as refetching, it only means "I'm willing to refetch when a trigger fires." The triggers, each accepting true (default)/false/: refetchOnMount (a new subscribing component mounts on a stale query), refetchOnWindowFocus (tab regains focus), refetchOnReconnect (network reconnects). bypasses the staleness check entirely and is rarely what you want, since it defeats the whole point of choosing a staleTime.

The payoff mechanism is stale while revalidate: when a trigger fires on stale data, TanStack does not hide the old value, it serves what it has instantly and fetches quietly in the background, updating the UI when fresh data lands. The component re renders twice (once with stale data, once with fresh), and you should almost never show a spinner during this, guard with, not isFetching alone, or your UI will flicker on every background refresh.

placeholderData supplies data to show while a fetch runs, without it entering the cache. In v5 the old boolean was removed; the replacement is importing the keepPreviousData helper and passing it as the value of (or the equivalent inline ). The companion flag renamed too: v4's isPreviousData became v5's isPlaceholderData. This is the mechanism that eliminates layout flashes in paginated UIs, covered in depth in level 6.

Prove it: Tune staleTime/gcTime on two queries to produce two deliberate behaviors, one that never refetches on window focus, one that always does, and narrate each using the Devtools timeline.

Level 4, Mutations, Invalidation, and Targeted Cache Updates.

Capability: Drive useMutation through its full lifecycle, default to invalidateQueries for cache sync, and reach for setQueryData when you need a surgical write.

Concepts: useMutation lifecycle (mutate, onSuccess/onError/onSettled); invalidateQueries with partial/hierarchical key matching; setQueryData for surgical writes; query filters (exact, predicate); the read vs write distinction; when to invalidate vs. patch directly.

Teaching.

useMutation wraps a single async write operation (POST/PUT/PATCH/DELETE) through a state machine. It returns. is fire and forget, errors surface via isError/error, not thrown exceptions. returns a Promise you can await/. variables is critically the input passed to mutate, available in every lifecycle callback even before the server responds, this is the hook optimistic updates (level 5) depend on.

The four callbacks: fires on resolve; fires on reject; fires either way, like a finally block. Crucially, callbacks on useMutation itself and callbacks passed to a specific call both fire, useMutation level first. But per call callbacks attached to mutate will not run if the component unmounts before the mutation settles, so cache side effects (invalidation) belong on the useMutation level callbacks, not the call site ones, which are for UI concerns (toasts, navigation, closing modals).

Mutations do not touch the cache automatically, this decoupling is deliberate. Queries are reads (declare a dependency on a key, re render when it changes); mutations are writes with no queryKey of their own. You choose the reconciliation strategy:

marks matching entries stale and, for any with active observers, schedules an immediate background refetch. Entries with no observers stay stale until something re subscribes (efficient, no wasted fetch for an unmounted view). Matching defaults to prefix matching: matches, any key array that starts with. Pass to restrict to the literal key only, or a function as an escape hatch for logic prefix matching can't express (overusing predicates is a smell that your key structure needs rethinking). The same QueryFilter shape (queryKey, exact, stale, predicate) is shared by removeQueries, cancelQueries, refetchQueries, and resetQueries, learn it once.

writes directly into the cache, synchronously, no network call. Prefer the function form over a raw value, since it handles the missing entry case (old is undefined) gracefully and lets you bail by returning undefined. It always requires an exact key, no prefix matching; use if you need to hit several keys. Never mutate old in place, TanStack detects changes by reference, so mutating and returning the same object produces no re render.

The tradeoff, in one sentence: invalidation is safer/simpler (let the server be the truth, pay a round trip) and required whenever the mutation response lacks the full shape a view needs; setQueryData is faster/riskier and appropriate exactly when the server response already contains everything the cache entry needs.

Prove it: Implement create/update/delete mutations that invalidate the right slice via partial key match, then convert one update to a direct setQueryData patch and document the tradeoff in a comment.

Level 5, Optimistic Updates and Rollback.

Capability: Implement both optimistic strategies, deriving UI from mutation variables, and the full onMutate/onError/onSettled cache snapshot pattern, and choose between them.

Concepts: two optimistic strategies (UI from variables vs. cache manipulation via onMutate); cancelQueries to stop in flight refetches; snapshotting previous cache state; rolling back in onError; reconciling in onSettled; perceived latency UX and race conditions.

Teaching.

Optimistic updating means betting that a mutation will succeed, reflecting that outcome in the UI before the server confirms, and having a recovery plan ready if the bet is wrong. TanStack Query gives two strategies.

Strategy 1, variables approach. Touch nothing in the cache. Read off the mutation object and synthesize the display directly: while isPending is true, render what the UI should look like given variables; when it flips false (success or error), the synthetic display disappears and real cache data (or the rolled back state, automatically, since nothing was ever changed) takes over. Zero rollback code needed, because nothing was mutated. The tradeoff: only the component owning the useMutation call sees the optimistic value, unless you broadcast it further via useMutationState with a shared mutationKey (letting other components anywhere in the tree read the same in flight variables).

Strategy 2, cache manipulation, the four step pattern, executed inside onMutate (which fires synchronously before the network call), abort in flight refetches for that key so a slow background response can't land after your optimistic write and silently revert it. You must await this, without it, cancel and write race each other., photograph current state., write the bet., hand the photo forward as context.

In: restores the photo. In onSettled (not onSuccess, deliberately, since it always fires): to let the server's ground truth win, whether the mutation succeeded, failed, or was rolled back.

The race condition this pattern exists to prevent: without cancelling in flight requests first, a background refetch triggered by focus/mount/ can complete while your mutation is still pending, overwrite your optimistic write with stale pre mutation server data, and then your mutation succeeds and briefly shows the wrong (pre optimistic) value. cancelQueries + snapshot eliminates this.

Choosing between the two: use variables when only one component displays the optimistic state and you want zero cache touching complexity; use the cache approach when multiple subscribers to the same key need to see the update simultaneously (e.g., a "liked" toggle shown in both a list and a detail view), or when you're toggling a single item's property and want it visible everywhere at once.

Prove it: Build an optimistic toggle two ways, variables approach and onMutate/onError/onSettled snapshot rollback, and force a server error to prove the rollback restores correct state.

Level 6, Pagination, Infinite Queries, and Prefetching.

Capability: Ship numbered pagination with no layout flash, infinite scroll feeds that accumulate pages, and cache warming prefetches that eliminate request waterfalls.

Concepts: paginated queries with stable keys and placeholderData; useInfiniteQuery with getNextPageParam/pages/pageParams; flattening pages for render; queryClient.prefetchQuery and usePrefetchQuery; avoiding request waterfalls.

Teaching.

Numbered pagination is a normal useQuery whose key includes the page. Changing pages changes the key, which would normally dip into pending and flash a spinner over perfectly good content. fixes this: while the new key's fetch is in flight, TanStack keeps serving the previous key's cached data (marked ), then atomically swaps in the fresh result the moment it arrives. The component never leaves. Always disable the "Next" control while isPlaceholderData is true, or rapid clicking can race multiple in flight page fetches and land on the wrong page.

useInfiniteQuery is the accumulation engine for "append forever" UIs. Instead of replacing data on each fetch, it appends: the result shape is. You must flatten before rendering. Three required moving parts: initialPageParam (explicit in v5, the value passed as pageParam for the very first fetch; no longer implicit as in v4), (your function deriving the next cursor/page from the last response, return undefined, not null, to signal "no more pages," since TanStack checks for hasNextPage), and fetchNextPage (the imperative trigger, guarded by checking both hasNextPage and to avoid duplicate in flight fetches). getPreviousPageParam/fetchPreviousPage mirror this for bidirectional lists (e.g., chat history loading upward). Wire the "load more" trigger to a sentinel at the list's bottom watched by a native IntersectionObserver, calling fetchNextPage on intersection.

Prefetching warms the cache on user intent, before the click lands. fires imperatively (e.g. on onMouseEnter) and writes to the cache exactly as useQuery would, if fresh data already exists it's a no op. usePrefetchQuery is the declarative, hook based sibling: called during a parent's render, before a Suspense boundary, purely for its side effect (it returns nothing). The practical pattern is hover prefetch: attach onMouseEnter to list rows firing prefetchQuery for that row's detail key; by the time the click resolves, the detail query hits a warm cache and renders with zero loading state. A subtler pitfall: the staleTime used at the prefetch site must be ≥ the staleTime used at the eventual consumer's useQuery, if the prefetch used a shorter (or default ) staleTime, the data is already stale by the time the detail component mounts, triggering an unwanted (if invisible) background refetch.

This collapses the classic request waterfall (mount becomes fetch becomes wait becomes render) into (hover becomes prefetch in background) then (click becomes mount becomes cache hit becomes instant render), never show a blank screen when you already know what's coming next.

Prove it: Ship an infinite scroll feed with useInfiniteQuery + an IntersectionObserver trigger, and add hover prefetch on rows so the detail route opens pre cached.

Level 7, Suspense and the TanStack Router Foundation.

Capability: Use useSuspenseQuery inside a Suspense + error boundary pair so data is guaranteed defined; set up file based TanStack Router routing with typed links and nested layouts.

Concepts: useSuspenseQuery (data never undefined at the type level) with + error boundaries; usePrefetchQuery before a suspense boundary; file based vs. code based routing; the type safe route tree and generated routeTree.gen.ts; typed params and; nested layouts and outlets.

Teaching.

React's Suspense protocol: any library signals "not ready" by throwing a Promise; React catches it, renders the nearest, and re renders the subtree from scratch once the promise settles. useSuspenseQuery implements this on top of Query's cache: on first render it checks the cache; if missing/stale it starts a fetch and throws that Promise; React shows the fallback; when the fetch resolves, React retries the render and this time the hook returns without throwing. Because the component's execution literally cannot proceed past the hook call while data is absent, TypeScript narrows data to T, never. No optional chaining, no early return guard, ever.

Errors follow the same throw and catch mechanics, but with a real thrown Error instead of a Promise, caught by the nearest (which must sit outside the so it catches both suspension time and post load errors). This is why useSuspenseQuery has no enabled option, the contract is strictly "data, error, or still loading," each handled by its matching boundary type.

Suspense makes fetch waterfalls worse by default, because a suspended component never mounts, so any fetches its children would have kicked off are deferred until the parent resolves. usePrefetchQuery, called in a parent (or any sibling rendering earlier), fires the fetch immediately without suspending or returning data, by the time React reaches the child's useSuspenseQuery, the fetch is already in flight or done, and the waterfall collapses.

TanStack Router's file based routing: a Vite plugin (, ordered before the React plugin) watches and auto generates routeTree.gen.ts, a typed data structure encoding every route, its params, and its parent. File becomes URL mapping: root.tsx is the outermost layout; index.tsx becomes; becomes; becomes (the $ prefix marks a dynamic segment); an underscore prefix like layout.tsx creates a pathless layout route (contributes UI wrapping without adding a URL segment). Each route file exports a Route constant via; the string literal argument is what feeds the type system, ultimately powering autocompletion and compile time checking, and returning a fully typed with the key name derived straight from the filename. Rename $postId.tsx to $id.tsx and every reference becomes a compile error, the file name and your code must stay in sync.

Layouts compose via: a layout route renders wherever it wants the matched child route's component to appear, enabling shared nav/sidebars scoped to a section without remounting on internal navigation. (used instead of plain createRootRoute) injects shared context, typically the QueryClient, into every route's loader (needed starting level 8).

Prove it: Set up file based routing with nested layouts, render a route's data through useSuspenseQuery wrapped in Suspense + an error boundary, and add a sibling usePrefetchQuery to prevent a waterfall on navigation.

Level 8, Router Loaders and Search Params as Application State.

Capability: Hoist async work into parallel route loaders integrated with the Query cache, and make filters/sort/pagination live in validated, typed URL search params.

Concepts: route loaders that hoist async work, run in parallel, and preload on intent; integrating loaders with Query via ensureQueryData/ensureInfiniteQueryData; validateSearch with a schema (e.g. Zod) for typed, validated URL state; structural sharing and type safe search writes; URL as source of truth for filters/sort/pagination.

Teaching.

A loader is a function attached to a route via the loader property that runs before the component renders, at route match time, not after the component bundle downloads and mounts. Multiple loaders across sibling/nested route segments run in parallel by default, structurally eliminating the sequential waterfall that plagues component level fetching. With set on the router, loaders even fire on link hover/focus, before the click.

is the bridge between router lifecycle and Query cache: it returns cached data immediately if fresh (respecting staleTime), or fetches then returns if stale/absent, critically, it resolves to the actual data, unlike prefetchQuery which resolves to undefined and always refetches regardless of freshness (only use prefetchQuery in a loader if you deliberately want to force a network call). Because it's idempotent with respect to cache freshness, calling it on every navigation costs nothing extra when the cache is warm. The component then calls useSuspenseQuery with the same queryOptions factory, since the loader already ensured the data, the hook resolves synchronously from cache with no Suspense fallback ever triggering on a warm path.

validateSearch, typically via 's, parses and validates the raw URL query string before it reaches loaders, components, or. The critical companion is: without it, an invalid value  throws a parse error that surfaces as a navigation failure; wrapped in fallback, both absent and invalid values silently substitute the default, making the app resilient to hand edited URLs and stale bookmarks. Once validated, returns a fully typed object, no parseInt, no, no undefined surprises anywhere downstream.

loaderDeps declares which parts of route state (typically selected search params) the loader depends on. Without it, the router treats the loader as depending only on path params and will not re run it when search params change, a common, silent bug where changing a filter or page in the URL does nothing.

Structural sharing: every URL change re parses the search string; without structural sharing, each parse would produce a new object reference even for identical values, causing every useSearch consumer to re render on every navigation. TanStack Router deep compares and reuses the previous reference when values are unchanged, so re renders only fire on actual value changes.

Writing back to the URL uses two type safe tools that both accept a search update function rather than requiring you to hand construct a query string: for imperative writes, and for declarative writes. A near universal rule: any time a filter or sort changes, reset page to in the same navigation call, or the user lands on a page number that no longer makes sense for the new filter.

Wiring requires context.queryClient to actually exist, set once via on the root route and when constructing the router; inside loaders you access context.queryClient directly (hooks aren't available in loaders, so useQueryClient won't work there).

Prove it: Drive a table's filter+sort+page state entirely through validated search params, back the route with a loader calling ensureQueryData, and verify no double fetch between loader and component.

Level 9, TanStack Table: Headless Row Models and Virtualization.

Capability: Build a headless table instance with opt in row model features, controlled state lifted to the URL, server side "manual" mode, and virtualization for huge row counts.

Concepts: the headless table instance via useReactTable; column defs (accessorKey/accessorFn, header, cell); the row model pipeline (getCoreRowModel + opt in sorted/filtered/paginated); controlled state with onSortingChange/onColumnFiltersChange; manualSorting/manualFiltering/manualPagination for server side operations; flexRender; TanStack Virtual for windowing.

Teaching.

returns a table instance, a stable object holding derived state and accessor methods. It renders nothing by itself; your JSX loops over for and for, invoking for every header/cell/footer render, since a column def's header/cell can be a plain string or a component/function, flexRender normalizes both without you branching manually. Always use / rather than hand constructing a context object; the real one includes table, column, row, getValue, renderValue, and more that manual construction easily misses.

Column definitions use for full type inference, then either (reads a flat property directly) or (arbitrary/nested derivation) plus optional header, cell, enableSorting, size, etc.

The row model pipeline runs in fixed order, and each stage is strictly opt in: you import and pass the factory only for features you actually use, so an unused model costs zero bundle weight and zero runtime work. returns whatever the last registered stage produced; register only getCoreRowModel and you get raw, unprocessed rows. A common silent bug: setting onSortingChange and watching sorting state update in React DevTools, but rows never reorder, because getSortedRowModel was never registered. No error is thrown; the state changes and nothing visibly happens.

Controlled state follows React's controlled input pattern: pass plus matching onSortingChange/onColumnFiltersChange/onPaginationChange handlers, and the table calls your handler instead of managing state internally. Wire those handlers to useState for client only tables, or (following level 8's pattern) to a function that serializes the new state into a URL search param and calls navigate.

flags (manualSorting, manualFiltering, plus a required pageCount) flip the table into server side mode: it skips running the corresponding client side row model entirely and trusts that the data you hand it is already sorted/filtered/paginated by the server. The callbacks still fire on user interaction, the expectation is you use the new state to fire a server request (typically a useQuery whose key includes sorting/columnFilters/pagination) and feed the response back as data. Forgetting pageCount under makes return the sentinel, showing "Page 1 of 1" until you supply the real server count. Mixing a flag with its corresponding row model import is wasted bundle weight, the model will never run once manual mode is on, so remove the import when you flip the flag.

TanStack Virtual (, a fully separate package with zero knowledge of "table") solves the DOM bloat problem for thousands of rows. returns getTotalSize (the full pixel height, used to size the scroll container so the scrollbar reads correctly) and getVirtualItems (only the currently visible items, each with index, start pixel offset, and size). You absolutely position each rendered row at start inside a container fixed at getTotalSize height. The scroll container must have an explicit fixed height (or + ), without one it expands to fit content and never actually scrolls internally. For fixed height rows, match estimateSize exactly to your CSS row height or items pile up/gap; for variable height rows, pass measureElement so the virtualizer corrects itself against real DOM measurements after mount (at the cost of a brief layout flash on first render). Sorting a virtualized table of 50k+ client side rows causes a visible flicker as everything re measures, beyond a few thousand rows, switch to server side sort  and virtualize only the already sorted page. A frequent layout mistake: putting inside the scrollable container so headers scroll away, split into a static header table above the scroll div and a body table/structure inside it, manually keeping column widths in sync via getSize.

Prove it: Build a sortable/filterable/paginated grid wired to URL state from level 8, switch it to manual server side mode, then virtualize a 50k row variant with useVirtualizer, confirming no off screen DOM nodes.

Level 10, Architecting the Composed TanStack App.

Capability: Design query key factories, invalidation contracts, a deliberate data loading policy, and an SSR/hydration plan as documented, defensible architecture, not emergent per feature choices.

Concepts: query key factories and a typed queryOptions catalog; cache organization and invalidation contracts across features; SSR/streaming with dehydrate/HydrationBoundary; TanStack Start composition (verify current API status, Start reached RC in April 2026); fetch on render vs. render as you fetch vs. loader prefetch; the headless philosophy as a system design principle; testing, retry/offline strategy, bundle/perf budgets.

Teaching.

At scale, ad hoc query keys and scattered invalidation calls become a maintenance liability, hundreds of keys with no naming convention, invalidation logic reconstructible only by reading every onSuccess handler by hand. The fix is treating the data layer as designed architecture with four explicit decisions.

1. The queryOptions catalog. is a v5 helper bundling a key, fetch function, and defaults (staleTime, gcTime, retry, select) into one typed object passable to useQuery, useSuspenseQuery, prefetchQuery, ensureQueryData, getQueryData, and setQueryData alike, the return type of queryFn propagates through every call site automatically. Architecturally, collect these into one module per domain  rather than co locating with components; components and loaders import from the catalog and never write a raw key array. Inside each catalog file, a private key factory establishes the hierarchy (, ) and the public export exposes only typed bundles built from it.

2. Invalidation contracts. The naive after every mutation works but becomes untraceable at scale. Make it explicit: document, per mutation, exactly which key prefixes it invalidates and which it seeds, as a table (mutation becomes invalidates becomes seeds) living as a JSDoc comment next to the mutation or in an ADR. createTask might invalidate (all filter variants, via prefix match) and seed with setQueryData to avoid an immediate redundant GET after POST. Treat this table as a testable artifact, not documentation, an integration test asserting dataUpdatedAt advances after a mutation catches drift between the map and the actual implementation.

3. Data loading policy. Two extremes: fetch on render (components call useQuery directly, simple, but creates parent mounts then child fetches waterfalls) versus loader prefetch (the router loader fetches everything up front, no waterfall, but the loader must know every downstream query need). The practical middle path, render as you fetch, uses ensureQueryData in the loader for above the fold, critical data (respecting staleTime, cache first on back navigation) while deferring secondary panels (comments, activity feeds) to component level useQuery calls that don't block the route transition. Document this per route as a one line comment:

4. SSR and hydration, one cache, two runtimes. The server executes queries into a QueryClient, then serializes the cache to a plain JSON safe object; the client wraps its tree in, which merges the server filled state into the client's own QueryClient by update timestamp (fresher client data from a prior navigation always wins over a stale server snapshot). The server and client must call the identical factory with identical arguments, or the client computes a different key, finds nothing cached, and silently refetches, this is precisely why the catalog is a single source of truth. A hard rule: instantiate a new QueryClient per SSR request, never a shared singleton, reusing one across requests leaks one user's cached data into another's response. TanStack Start (RC as of April 2026, verify current stable status against the docs before committing) extends this pattern with server functions and isomorphic loaders running server side on first load, client side on subsequent navigation; returning an unawaited promise from a loader enables streaming, the initial HTML flushes immediately while lower priority data arrives later, with useSuspenseQuery showing its fallback until the streamed value lands. Use shouldDehydrateQuery on dehydrate to exclude sensitive per user data from being embedded in HTML served to a CDN.

The headless philosophy as system design. Every TanStack library ships a contract, not an implementation: give the cache a key and a function, it manages lifetime; give the router a path and a loader, it manages navigation; give the table data and row models, it manages sorting/filtering/pagination. At the architecture level this means: you own the shape of your data layer (the catalog), you own the invalidation rules (the contract table), you own the loading policy (loader vs. component vs. stream), and the library enforces the mechanics so you cannot accidentally forget to refetch or accidentally double fetch. An architecture built this way is auditable (read and to understand the whole data contract), testable (mock at the queryFn level so the same tests run regardless of UI framework), and safe to grow because the rules are written down rather than rediscovered per feature. Round out the system with a retry/offline policy (retry, retryDelay, for PWAs) and bundle budgets (code split route chunks via React.lazy/lazyRouteComponent; avoid barrel importing the whole queryOptions catalog into every route, which bloats every chunk with definitions the route never uses).

Prove it: Author an architecture decision record covering a query key factory + queryOptions module for one feature domain, an invalidation map per mutation, a documented loader vs useQuery policy, and a server rendering/hydration plan, then defend each tradeoff against the alternatives.

Glossary.

accessorFn, Column def option supplying to derive a cell's value, for transformed or nested data.
accessorKey, Column def option naming a direct property key to read a cell's value from flat data.
active query, A query with at least one mounted observer; eligible for background refetch on focus/reconnect/interval.
background refetch, A fetch running while stale (or fresh, if forced) cached data is already displayed; delivers stale while revalidate with no spinner.
built in row models, TanStack Table's pre packaged row transformation pipelines (getCoreRowModel, getSortedRowModel, etc.); you opt into only what you use.
cacheTime, Legacy v4 name for gcTime; removed in v5.
cancelQueries, QueryClient method that aborts in flight fetches matching a filter; used before optimistic writes to prevent overwrite races.
client state, UI state living entirely in the browser with no server source of truth (modals, form drafts, tabs).
code based routing, Defining the TanStack Router route tree explicitly in TypeScript (createRootRoute, createRoute, createRouter) rather than via files.
column def, The config object describing one table column: id/accessorKey/accessorFn plus header/cell/footer and feature flags.
column visibility, Runtime show/hide of table columns via toggleVisibility/columnVisibility state.
data transformations (select), Reshaping server data inside select rather than the component; the raw response stays cached, the transformed result is returned.
deferred hydration, Streaming slower data to the client after initial HTML flush via defer/Await.
dehydrate, Serializes a QueryClient's cache into a JSON safe object for SSR transport to the browser.
dependent query, A query with enabled derived from another query's result, so it only fires after a prerequisite resolves.
Devtools, Browser overlay panels  visualizing cache/route state live in development.
enabled, useQuery option that, when false, prevents the query from running.
ensureQueryData, QueryClient method returning cached data if fresh, else fetching and awaiting; used in loaders because (unlike prefetchQuery) it resolves to actual data.
error boundary, A component catching descendant render time errors; useSuspenseQuery throws to the nearest one.
error state, The state when queryFn throws/rejects; exposed as after configured retries are exhausted.
file based routing, Route tree generation from a directory convention via a Vite plugin, producing routeTree.gen.ts.
filter function, TanStack Table function deciding row match for a filter criterion (includesString, custom filterFns, etc.).
flexRender, Utility rendering a column def's header/cell/footer regardless of whether it's a string or component.
fresh, Cache state before staleTime elapses; served without triggering background refetch.
gcTime, How long an inactive query's data stays cached before garbage collection (default 5 min; renamed from cacheTime in v5).
getCoreRowModel / getFilteredRowModel / getGroupedRowModel / getNextPageParam / getPaginationRowModel / getPreviousPageParam / getSortedRowModel, The row model factories (Table) and infinite query cursor functions (Query) described in levels 6 and 9.
global filter, A single filter value applied across all table columns simultaneously.
headless, Architecture pattern: library ships logic/state/a11y, zero markup or styles; you own 100% of rendering.
HydrationBoundary, Component merging a dehydrate produced state into the client QueryClient, by update timestamp.
inactive query, A query with no mounted observers; stays cached until gcTime expires.
infinite query, See useInfiniteQuery.
invalidateQueries, Marks matching cached queries stale and refetches any with active observers; the default post mutation sync strategy.
keepPreviousData, v4 boolean option, replaced in v5 by (the exported helper function).
Link, Type safe TanStack Router anchor component; to/params/search are compile time checked against the route tree.
loader / loaderDeps, A route level async function running before render (loader), and the option declaring which search/path state should trigger its re run (loaderDeps).
manual pagination / sorting / filtering, Table modes where the server (not the table) performs the corresponding operation; the table just renders the given data.
mutation, A write operation managed by useMutation; no cache key, no automatic run, no automatic retry by default.
network mode, networkMode setting controlling offline behavior ( default, ).
nested layouts, Parent routes rendering for child routes to fill, enabling shared shells without remounting.
notifyOnChangeProps, useQuery option restricting which result properties trigger re render.
observer, Internal object connecting a useQuery call to its cache entry; multiple observers on one key share one fetch (deduplication).
onError / onMutate / onSettled / onSuccess, useMutation lifecycle callbacks; onMutate fires before the mutation function (optimistic write hook), onSettled always fires (invalidation hook), onSuccess/onError are outcome specific. (onSuccess/onError were removed from useQuery in v5; they remain on useMutation.)
optimistic update, Reflecting a mutation's expected result in the UI before server confirmation.
Outlet, Router component marking where a parent route renders its active child.
pageParam, The cursor/page value passed to queryFn in useInfiniteQuery; seeded by initialPageParam.
pending state, v5 term (replacing v4 loading) for "no cached data yet, no fetch completed."
placeholderData, Option supplying substitute display data during a fetch, without caching it; v5's mechanism for the keep previous page pattern.
prefetchQuery, Fetches and caches without creating an observer; returns, not data; ignores freshness unless you pass staleTime explicitly.
query / query cache / query key / query key factory, A fetch identified by a serializable array key (levels 1, 2); the in memory store of all entries; the array itself; the pattern of centralizing key construction in one module (level 10).
QueryClient / QueryClientProvider, The class owning the cache and its imperative methods; the context provider making one instance available to a subtree.
queryFn, The async function performing the actual fetch; must throw on failure; receives.
queryOptions, v5 helper bundling queryKey+queryFn+defaults into one reusable, typed object.
refetchInterval / refetchOnMount / refetchOnReconnect / refetchOnWindowFocus, The polling option and the three automatic background refetch triggers.
request deduplication, Multiple simultaneous observers on one key share a single in flight request.
retry, Automatic re attempt count for a failed queryFn (default 3 for queries, 0 for mutations).
rollback, Reverting an optimistic update in onError using the context snapshot from onMutate.
route tree / router context, The generated hierarchical route data structure; data (typically the QueryClient) passed into and available in loaders/components.
search params as state / validateSearch, Treating URL query params as typed, validated first class app state via a schema (commonly Zod).
select, useQuery option transforming cached data for a component while the raw response stays cached; participates in structural sharing.
server functions (TanStack Start), Functions decorated with createServerFn, executing server side but callable like normal client functions.
server state, Remote, asynchronous, shareable/staleable data, Query's core subject.
SSR streaming, Sending initial HTML immediately and pushing further chunks as Suspense boundaries resolve; paired with dehydrate/HydrationBoundary.
stale / stale while revalidate, Cache state after staleTime elapses; the pattern of serving stale data immediately while refetching in the background.
staleTime, How long fetched data is considered fresh (default ); Infinity disables automatic refetching.
structural sharing, Reusing unchanged object references between an old and new server response (or parsed search params) so Object.is re render checks only fire on real changes.
Suspense boundary, A wrapper catching thrown promises from descendants.
TanStack Form / Query / Router / Start / Table / Virtual, The family: headless forms; async server state caching (formerly React Query); type safe navigation; the full stack meta framework; headless data grids (formerly React Table); headless windowing (formerly React Virtual).
type safe params, Router's guarantee that params/search shapes are known to TypeScript at compile time from the route definition.
useInfiniteQuery / useMutation / usePrefetchQuery / useQuery / useReactTable / useRouterState / useSuspenseQuery / useVirtualizer / useWindowVirtualizer, The primary hooks covered across all ten levels; see their respective level sections for full anatomy.
validateSearch, Route option parsing/validating raw URL search params before exposing them anywhere downstream.
virtual item / virtualization, One visible range entry  from getVirtualItems; the technique of rendering only in viewport DOM nodes.
waterfall (request waterfall), Sequential, avoidable fetch dependency chains; the anti pattern that loaders and prefetching exist to eliminate.
zombie query, Informal term for an observer/closure outliving the data it subscribed to; mostly mitigated in v5 by structural sharing and the observer model, but still a risk in complex subscriptions.


Part 5. Why Tanstack And The Headless Mental Model.

Why TanStack Exists & the Headless Mental Model.
Borrow, don't own: server state is asynchronous, shared, and never truly yours, so it needs a cache, not a variable.

Tier: Beginner Lesson handle: Write a one page "when do I reach for which TanStack library" decision note, and refactor a single useEffect data fetch into a basic useQuery call that shows loading and error states.

Intuition.

Imagine you work at a library. A patron walks up and asks for a copy of War and Peace. You have two strategies:

Strategy A (useState + useEffect): Every time someone asks, you personally walk to the warehouse, retrieve a copy, carry it back, hand it over, then throw the copy in a bin when they leave. If two patrons ask at the same time, you make two trips. If a patron asks again five minutes later, you make a third trip. The book hasn't changed. You're just walking.

Strategy B (TanStack Query): You keep a lending desk with a short term shelf. First request, you walk to the warehouse, but you set the copy on the shelf with a timestamp. Second patron asks immediately, you hand them the shelf copy without walking. Third patron asks twenty minutes later, the shelf copy is probably still fine (you set a freshness window), so you hand it over and maybe send an intern to quietly check if a new edition arrived. The shelf clears itself after a configurable idle period.

That shelf is the query cache. The freshness window is staleTime. The idle clear timer is gcTime. The intern checking for new editions is a background refetch. TanStack Query is the lending desk that manages all of this for you.

The key insight is this: server data isn't your state. It's a snapshot of state that lives somewhere else. You're always borrowing it. If you treat a borrowed snapshot like your own local variable, putting it in useState, you immediately inherit five problems:
Staleness: the snapshot ages the instant it arrives.
Duplication: two components that need the same data each keep their own stale copy.
Loading choreography: you manually juggle isLoading, isError, data booleans.
Race conditions: a fast second request can resolve before a slow first one, overwriting fresh data with stale data.
Cache invalidation: when a mutation changes the server, you have to remember which useState variables to update everywhere.

React's built in state primitives (useState, useReducer, useContext) are excellent at client state, UI toggles, form drafts, theme preferences, things that live purely in the browser and are immediately correct the moment you set them. They are poor fits for server state, which is asynchronous by nature, shared across components, and always potentially out of date.

TanStack Query exists to fill that gap. It is a server state synchronization library that puts a typed, observable cache between your components and your data source.

What's Actually Happening.

The two state categories.

The distinction matters because the right tools for each are fundamentally different. A Redux store or a useState variable is authoritative, when you set it, it's correct. A cached server response is a hypothesis, when you set it, it was probably correct a few hundred milliseconds ago.

The QueryClient and the cache.

At the center of TanStack Query is a QueryClient. It holds an in memory store called the Query Cache, which is a map of query keys to query entries. Each entry records:
The last resolved data
The status (pending, success, error)
The fetch status (idle, fetching, paused)
Timestamps (when it was last fetched, when observers last looked at it)
Observer count (how many mounted useQuery calls are watching it)

When you call useQuery, you're not triggering a fetch, you're subscribing to a cache entry. If nobody has subscribed to that key before, the cache schedules the fetch. If someone has and data is present, the cache gives you the data immediately (even if it subsequently decides to refetch in the background). When the query resolves, every subscriber is notified at once. This is why ten components can all call and the network tab shows exactly one request.

The status state machine.

In v5 (the current major version as of this writing), useQuery returns a unified status machine with two orthogonal axes:
status, describes whether you have data yet
fetchStatus, describes whether a request is in flight

The convenience booleans (isPending, isSuccess, isError, isFetching) are derived from these. The important subtlety: a query can be in and at the same time, this is the background refetch state, where you have good enough data to show and are quietly checking for newer data. In the world, this state is extremely hard to represent cleanly.

The status axis only moves forward once data has ever arrived, a background refetch keeps you in success the whole time.

The headless architecture.

"Headless" is a design philosophy that separates logic from markup. TanStack libraries ship behavior, state management, sorting algorithms, routing trees, virtual scrolling math, without shipping a single. You own 100% of the HTML and CSS. The library owns 0%.

This is the opposite of a component library like Material UI or Chakra. Those ship pre rendered components that look and behave a certain way; you customize them within their allowed boundaries. A headless library gives you a bag of functions and reactive state; you decide what gets rendered.

Why this matters in practice:
You can drop TanStack Query into a project using any component library, design system, or CSS methodology without conflicts.
You can use TanStack Table inside a virtualized window, a CSS Grid, an HTML, or a custom canvas renderer, the row model logic is the same regardless.
You can adopt TanStack Router while keeping your existing UI components unchanged.

The framework agnostic core.

TanStack Query's core logic  is framework agnostic. The same cache, the same observer pattern, the same status machine runs in React, Vue, Solid, Svelte, Angular, and vanilla JavaScript. What changes is the adapter layer (, etc.) which wires the cache's reactive signals into each framework's reactivity system. This is why the mental model you build here transfers almost entirely when you work in a different framework.

The Workflow (copy this).

Step 1: Install.

Step 2: Wrap your app in a QueryClientProvider.

Create a QueryClient once and provide it to the component tree. This is the cache singleton for the whole application.

Create QueryClient outside the component. If you create it inside, every render produces a new cache, you lose all cached data on re render.

Step 3: Write a fetch function.

TanStack Query is fetch library agnostic. Write a plain async function that returns data or throws an error. That is the entire contract.

The function must throw on failure. If it swallows the error (returns null or undefined), the query will think it succeeded.

Step 4: Replace useEffect+useState with useQuery.

The "after" version is shorter, but the differences go deeper than line count:
Two UserProfile instances with the same userId share one network request and one cache entry.
If you navigate away and back, the cached data renders immediately while a background refetch validates it.
If the window loses and regains focus, the query automatically refetches.
If the network drops, the query retries with exponential backoff.
None of that behavior required you to write a single line beyond the 5 line useQuery call.

Step 5: Open the Devtools.

Click the TanStack Query logo that appears in the bottom corner of your page. You'll see every cache entry, its status, its data, its observer count, and its timestamps. This is your primary instrument. Get in the habit of checking it before you add any configuration options, most problems are visible here before you know to look for them.

Produce the Artifact.

Part 1: The decision note.

Write this as a comment at the top of a file called (or keep it in your notes). Fill in the blanks from memory first, then verify against this lesson.

Part 2: The refactored component.

Take this broken useEffect component and rewrite it using useQuery. The goal is to show isPending, isError, and data states correctly.

Starting point (broken, has a race condition and no cleanup):

Your target (fill this in):

Completed solution:

Once this works, open the Devtools and watch what happens when you:
Reload the page (the entry goes )
Switch to another tab and come back (the entry briefly goes back to fetching)
Click the "Refetch" button in Devtools manually

Pitfalls.
Creating QueryClient inside a component.

If you're in a framework with SSR (Next.js, TanStack Start), you need one client per request on the server. The pattern for that is covered in the SSR lesson, not here.
Swallowing errors in the query function.
Using string query keys and duplicating them.

Always use array keys. String keys are technically accepted in v5 but the community convention and documentation all use arrays. Arrays are mandatory once you add variables (like IDs), so build the habit now.
Putting server data back into useState.

If you need to transform or derive from query data, use select (covered in a later lesson) or a plain computed variable, not useState.
Forgetting the provider.

This is the most common first contact error. useQuery must be called inside a component tree that has as an ancestor. Check your tree, if you have a router, the provider usually needs to be above the router.
Confusing "no data" with "error".

When a query is in, data is undefined. When it is in, data is also undefined (or the last successful data, if placeholderData or keepPreviousData is configured). Always guard all three branches: isPending, isError, then render data. If you skip the isPending check, TypeScript will correctly warn you that data might be undefined.

Terms Used.

Server state, Data that lives on a remote server. Your app holds a snapshot that may be stale. Examples: a user record, a list of posts, an order history.

Client state, Data that lives entirely in the browser and is immediately authoritative. Examples: whether a modal is open, a form field's current value, the selected tab.

QueryClient, The singleton object that holds the Query Cache and exposes imperative methods for interacting with it (prefetchQuery, invalidateQueries, setQueryData, etc.).

Query Cache, The in memory map inside QueryClient that stores query entries keyed by query key.

Query key, An array that uniquely identifies a cache entry. and are two separate entries. Keys must be serializable.

Query function (queryFn), The async function that fetches data. It must return a promise that resolves with data or rejects (throws) on failure.

status, The primary state axis: (no data yet), (data present), (fetch failed).

fetchStatus, The secondary state axis: (request in flight), (offline/paused), (no request active).

isPending, Convenience boolean. True when, no data has ever resolved for this key.

isFetching, Convenience boolean. True when, a request is currently in flight, even if data already exists (background refetch).

Background refetch, A fetch that runs while data is already being shown. The UI stays responsive; data updates when the new response arrives.

Headless library, A library that ships logic and state management but no markup or styles. You write the HTML/CSS; the library owns the behavior.

Observer, The internal object useQuery creates to subscribe to a cache entry. When a component mounts with useQuery, it registers an observer. When it unmounts, the observer is removed. When observer count drops to zero, the gcTime countdown begins.

staleTime, How long (in milliseconds) data is considered fresh. During the fresh window, no background refetch is triggered. Default: (always stale).

gcTime, How long (in milliseconds) a cache entry is kept after its last observer unmounts. After this window, the entry is garbage collected. Default: 5 minutes. (Was called cacheTime in v4, the rename happened in v5.)

Devtools, a panel that shows the live state of every cache entry. Essential for understanding cache behavior.

Going Deeper.

You now understand why TanStack Query exists and can write a basic useQuery call. Three things to do before the next lesson:
Install the Devtools and watch a real useQuery cycle in your browser. Observe the status transitions. Notice what happens on window focus.
Find one useEffect data fetch in a project you work on and refactor it. Even a toy project works.
Read the v5 migration guide if you encounter any existing React Query v4 code, the key API change is that useQuery now takes a single options object (no overloads), and cacheTime was renamed to gcTime.

Bridge to L02: You can write a query, but right now your keys are simple strings like. In Lesson 2 you'll learn to address the cache deliberately, structured array keys that let you invalidate exactly the right entries, and the Devtools as your primary instrument for seeing what the cache is actually doing. The key design you choose in lesson 2 will ripple through everything you do in lessons 3, 10.


Part 6. First Queries The Cache And Query Keys.

First Queries: The Cache and Query Keys.
Your cache is a key value map: give it the right key and it gives you back the right data, status, freshness, and all.

Tier: Beginner Lesson handle: Stand up a QueryClient, build a list+detail screen where the detail query key includes the id, and use the Devtools to watch entries appear, become active, and go inactive.

Intuition.

Picture a busy reference library. The librarian (the QueryClient) manages a back room full of folders. Each folder has a label on its tab, that label is the query key. When you walk up and say "I need the folder for 'todos'", the librarian checks the back room first. If the folder is already there and the information inside is fresh enough, she hands it to you instantly. If the folder is missing, or the information is stale, she dispatches a runner (your queryFn) to go fetch it while you wait. The moment the runner returns, the librarian files the folder for next time and hands you a copy.

Now imagine a second desk across the room. Someone else is already reading the same folder. The librarian doesn't send a second runner, she knows the fetch is in flight and will serve both desks from the same result when it arrives. This is the fundamental behavior that makes TanStack Query worth adopting: the cache deduplates in flight requests and makes that data available to every component that shares the same key.

The query key is the folder tab label. Get it right and you can address any entry in the cache precisely. Get it wrong and you either miss cached data (causing unnecessary fetches) or hit the wrong cached data (serving stale results for a different item).

The status state machine is the label on the folder right now:
pending, the folder doesn't exist yet; a fetch is either in flight or hasn't been triggered
error, the runner came back empty handed
success, there's good data in the folder

That's the whole mental model. Everything else in this lesson is making it concrete.

What's Actually Happening.

The QueryClient and QueryClientProvider.

QueryClient is a class that owns the cache. You instantiate it once, typically at the module level in your entry file, and hand it to QueryClientProvider. Every component under that provider can reach the same client via the useQueryClient hook, or implicitly through useQuery.

Two details matter here:
Create the client outside the component. If you write inside App, a new cache is born on every render. The library warns about this, but the bug is subtle, everything appears to work until you notice that navigation blows away your cache.
ReactQueryDevtools lives inside QueryClientProvider. It subscribes to the same client, so it can show you every entry in real time. The prop keeps it collapsed by default; click the TanStack logo in the corner to open it.

The Cache as a Key becomes Entry Map.

Internally, the QueryClient holds a QueryCache. You can think of it as:

Each entry contains:
The last successful data
The status (, or )
The fetchStatus (, or ), a secondary dimension that tells you whether a network call is happening right now, independent of whether data exists
Timestamps for when data was last fetched and when it will become stale
A count of active observers (components currently subscribed to this key)

When a component mounts and calls useQuery, it registers an observer on the matching cache entry. When the component unmounts, that observer deregisters. An entry with zero observers is inactive, the Devtools will shade it differently. After a configurable idle period (gcTime, covered in L03) the entry is garbage collected from the cache entirely.

Array Query Keys.

Query keys must be arrays. The simplest is a one element array:

For a detail query that depends on an identifier, add the id as the next element:

For queries that depend on filters, sorting, or pagination, objects work well as trailing elements:

TanStack Query serializes keys with JSON.stringify before using them as map keys, with one important twist: object key order inside a query key doesn't matter. and resolve to the same cache entry. Order of array elements does matter though: and are different entries.

The hierarchy implied by nesting is important beyond cache addressing, it's what makes invalidation by prefix possible (covered in L04). Naming your keys gives you a clean namespace you can invalidate at any granularity.

useQuery Anatomy.

queryFn must return a Promise. TanStack Query doesn't care whether it's fetch, axios, GraphQL, or anything else, just a function that eventually resolves to data or rejects with an error.

The returned result object carries everything you need:

isPending vs isFetching: isPending means "I have no data yet." isFetching means "a fetch is happening right now." These can combine in interesting ways:
First load,
Background revalidation: (you have data),
Disabled query,

Use isPending for your skeleton/loading state. Use isFetching for subtle background indicators (a spinner in the corner, not a full page loader).

The Status State Machine in Code.

The correct guard pattern is to check isPending and isError first, then treat the data as defined:

This is a significant improvement over the classic useState juggling act:

Three separate booleans can get into impossible states ( and simultaneously). The status state machine makes impossible states unrepresentable.

The Workflow (copy this).
Install packages.
Create the QueryClient at module scope in your entry file (e.g. main.tsx). Never inside a component.
Wrap your app with and drop as the last child inside the provider.
Verify the Devtools appear. Run the app. You should see a small TanStack logo in the lower right corner. Click it. The panel opens but shows no entries, that's correct, nothing has fetched yet.
Write your first useQuery call in a component. Give it the simplest possible key. Give it a queryFn that hits a real or mock endpoint and returns a promise.
Mount the component and watch the Devtools. You'll see an entry named appear. It starts in the fetching state, then transitions to success. Click the entry to see the cached data.
Navigate away. The entry's observer count drops to zero. The Devtools shows it as inactive (grayed out). The data is still in the cache, it's just not being observed.
Navigate back. The observer count rises again. If staleTime has elapsed, you'll see a background refetch fire immediately on mount.
Add a detail query. In a detail component, call. Navigate to a few different detail pages and watch separate entries, etc. accumulate in the Devtools.
Confirm key isolation. Invalidate from the console. Watch in Devtools, all entries that start with become stale and refetch. This is a preview of L04's invalidation story.

Produce the Artifact.

Below is a complete mini app with a todo list and a detail view. Fill in the fetchTodos and fetchTodo functions with your own API or a mock like.

What to observe in Devtools as you use this app:
On load: appears, goes fetching becomes success
Click a todo: (or whichever id) appears alongside
Click a different todo: a second detail entry appears; the first stays cached
Click Back: the detail entry's observer count drops to 0 (inactive)
Click the same todo again: detail renders instantly from cache, no spinner
Refresh the page: the cache is gone (in memory only); both entries start fresh

Pitfalls.
Creating the QueryClient inside the component.

Why it hurts: Every render destroys the previous cache and creates a new one, so your data never survives a re render.
Putting dynamic values in the queryFn without putting them in the queryKey.

Why it hurts: If you navigate from todo number 1 to todo number 2, the cache thinks is still fresh, serves you todo number 1's data, and never fetches todo number 2.
Forgetting to throw on non 2xx responses.

Why it hurts: TanStack Query only enters error state when the queryFn throws or returns a rejected Promise. A non throwing fetch failure looks like a success with garbage data.
Using a flat string key instead of an array.

Why it hurts: In TanStack Query v5, queryKey must be an array. Strings were allowed in older versions but the type signature now enforces.
Reading data before checking isSuccess.
Placing ReactQueryDevtools outside QueryClientProvider.

Terms Used.

QueryClient
The central object that owns the cache. Instantiate once at module scope; provide it via QueryClientProvider.

QueryClientProvider
A React context provider that makes one QueryClient available to all descendant components.

queryKey
An array that uniquely addresses a cache entry. Must be serializable with JSON.stringify. Structured as, or.

queryFn
An async function (returns a Promise) that TanStack Query calls when data needs to be fetched. Must throw on failure.

QueryCache
The internal store managed by QueryClient. A map from serialized query key becomes query state + observer list.

Observer
An active subscription to a cache entry, created when a component calls useQuery. The observer count drives activity tracking and garbage collection timing.

status
The primary state machine field. Prefer the boolean shorthands isPending, isError, isSuccess in JSX guards.

isPending
true when the cache has no data for this key yet. This is the right flag to show a skeleton/loading state.

isFetching
true whenever a network call is currently in flight for this key, whether it's the first fetch or a background revalidation.

isError / isSuccess
Boolean shortcuts for and.

fetchStatus
A secondary axis alongside status. Tells you whether a network call is happening right now, independent of whether data exists.

inactive entry
A cache entry with zero observers (no component currently subscribed). It stays in the cache until gcTime expires, then is garbage collected.

ReactQueryDevtools
An optional devtools component  that shows every cache entry, its status, observer count, data, and timing in a floating panel.

Going Deeper.

You now know how to populate the cache and read its status. The next question is: how long should that data be trusted? Right now every cached entry goes stale immediately after the fetch completes (the default staleTime is 0), which means TanStack Query will trigger background refetches aggressively. L03, Freshness: staleTime vs gcTime and Refetch Triggers, gives you the two timers that control this: staleTime (how long data is trusted before a background refetch happens) and gcTime (how long an inactive entry survives before being evicted from the cache entirely). Understanding their relationship is what lets you tune TanStack Query from "refetches constantly" to "acts like a smart local cache."


Part 7. Freshness Staletime Vs Gctime And Refetching.

Freshness: staleTime vs gcTime and Refetch Triggers.
Two separate clocks, two separate jobs: staleTime controls how soon cached data is considered out of date; gcTime controls how long unused data is kept in memory at all.

Tier: Novice Lesson handle: Tune staleTime and gcTime on two queries to produce two deliberate behaviors, one that never refetches on focus and one that always does, and narrate why each refetch did or did not fire using the Devtools timeline.

Intuition.

Picture a newspaper left on your kitchen table.

The moment you finish reading it, it starts aging. After a day you consider it "stale", you wouldn't use it to check last night's sports scores without verifying first. But you don't throw it in the recycling immediately; it sits there for a few more days in case someone else wants a glance. Eventually, if nobody picks it up, it goes in the bin.

TanStack Query models data exactly this way:
staleTime is how long the newspaper is still considered "fresh enough." While it's fresh, nobody runs to the newsstand. The moment it goes stale, TanStack is willing to go get a newer copy, but only when an actual trigger occurs (a window focus, a component mount, a reconnect).
gcTime is how long the newspaper sits on the table after everyone has left the kitchen. Once a query has no active subscribers, the countdown begins. When it expires, the entry is evicted from the cache entirely.

These are two entirely independent timers. A query can be stale but still in the cache. A query can be fresh and still get garbage collected if the component unmounts before gcTime expires (though that's rare in practice). The clocks run on different axes.

The other crucial insight is stale while revalidate: when data is stale and a trigger fires, TanStack does not hide the old data while it fetches. It serves what it has instantly and fetches silently in the background. Your user sees something immediately; the UI updates when the fresher data arrives. This is the whole reason cached data feels snappy.

What's actually happening.

The fresh becomes stale transition.

Every query result carries a dataUpdatedAt timestamp. When a fetch completes, TanStack starts an internal staleTime timer for that query. During this window the query is in the fresh state. Fresh data will not trigger a background refetch on any automatic trigger. The moment staleTime elapses, the query transitions to stale.

Default: staleTime is milliseconds. This means data is considered stale the instant it arrives. That is intentional, the library's authors chose a safe default that favors correctness over performance. You opt into longer windows deliberately.

Refetch triggers, what actually causes a fetch.

Being stale is not the same as refetching. "Stale" only means "I am willing to refetch when a trigger fires." The triggers are:

Each of these options accepts true, false, or. The value bypasses the staleness check entirely, the refetch fires even if the data is still fresh.

So the mental model for any automatic trigger is:

The inactive becomes garbage collected transition.

When every component that subscribes to a query unmounts, the query becomes inactive. At that moment, the gcTime countdown begins. If no component re subscribes before the countdown expires, TanStack removes the query from the cache.

Default: gcTime is ( ms). This is long enough that navigating away and back on most apps will find the cache intact, but short enough that memory doesn't grow without bound. (Always confirm with the current docs as exact defaults can change across minor releases.)

The interaction between the two timers.

The timers do not interact at all. Here are the four states a cached entry can be in:

The key asymmetry: gcTime only runs while the query is inactive. The moment a component mounts and subscribes again, the GC countdown stops. If staleTime has elapsed in the meantime, a refetch fires immediately on mount.

staleTime governs the Fresh and Stale transition while a query is active; gcTime only counts down once it goes inactive.

placeholderData and the keepPreviousData pattern.

In TanStack Query v5, the old keepPreviousData option was removed and merged into placeholderData. The pattern is:

When page changes, the query key changes, which would normally cause a loading state. tells TanStack to continue serving the previous page's data (as placeholder) while the new page fetches. The isPlaceholderData flag is true while you're seeing placeholder content, use it to show a subtle loading indicator without blanking the entire UI.

Note the v4 becomes v5 rename: isPreviousData became isPlaceholderData.

fetchStatus, the second axis.

In v5, every query has two independent status dimensions:
status, describes the data
fetchStatus, describes the network activity

A query in and is doing a background revalidation, it has data to show but is silently refreshing. This is the stale while revalidate state made visible. The Devtools will display both, so you can always see what's actually happening.

The workflow (copy this).
Open your project from L02. You should have a working useQuery call and the Devtools visible.
Create two queries in the same component (or two sibling components):
queryA, something that changes rarely (e.g., a list of product categories, site configuration)
queryB, something that changes often (e.g., a notification count, a live price)
Set staleTime deliberately on each query:
Open the Devtools. Navigate to another browser tab and come back. Watch the Devtools timeline:
should show fetching immediately on focus.
should stay idle, no refetch because it is still fresh.
Wait for staleTime to expire on categoryQuery (or temporarily set it to ms for testing). Tab away and back. Now both should refetch.
Test gcTime by setting a short value on queryA:

Navigate to a route where categoryQuery has no subscribers. Watch the Devtools, after 10 seconds the entry disappears from the cache. Navigate back, you see a loading state because the cache is cold.
Set gcTime back to a reasonable value (minutes, not seconds) before committing.
Add to any paginated query you built and confirm that switching pages no longer shows a full loading state.

Produce the artifact.

Below is the two query component that demonstrates both timers deliberately. Fill in your own queryFn implementations.

What to watch in the Devtools.

After loading the page:
Tab to another window, then back. In the Devtools query list:
should briefly show the spinning fetch indicator.
should stay still (no spinner, no fetching status).
Look at dataUpdatedAt for both queries. It advances on notifications each focus; it stays fixed on categories until 10 minutes pass.
Unmount the component (navigate away) and watch disappear from the Devtools after 30 seconds as its gcTime expires. The default gcTime entry will linger for 5 minutes.

Pitfalls.

Pitfall 1: Thinking staleTime and gcTime are the same timer.

They are completely independent. Many developers read "the data stays cached for X" and accidentally conflate caching with freshness. The fix is to repeat the mantra: staleTime = refetch eagerness while in use; gcTime = memory retention after unused.

Pitfall 2: Assuming stale data means no data.

When a query is stale and a trigger fires, TanStack immediately returns the old data and starts a background fetch. The component re renders twice: once with the cached (stale) data and once when fresh data arrives. You almost never want to show a loading spinner during background revalidation, check to distinguish background from initial loads.

Pitfall 3: Setting everywhere.

Some developers discover that eliminates all background refetches and use it globally. This is only safe for truly immutable data (e.g., a list of countries). For anything that can change server side, Infinity means your UI will silently show stale data indefinitely. Use Infinity deliberately and sparingly.

Pitfall 4: Setting gcTime shorter than staleTime.

If, data can be evicted from the cache before it even has a chance to go stale. The query then treats every re subscribe as a cold start. This is almost never intentional. Keep gcTime comfortably longer than staleTime.

Pitfall 5: Forgetting that disables ALL focus refetches for that query.

Setting on a query means it will never automatically refetch when the user returns to the tab, regardless of staleness. This is the right choice for queries where the data simply cannot change outside your app (e.g., a user's own profile while editing it), but it's too heavy handed for shared server state.

Pitfall 6: Confusing keepPreviousData (v4) with placeholderData (v5).

If you're on v5 and you pass, it will be silently ignored (TypeScript will catch it if you're typed). The v5 pattern is:

The isPlaceholderData flag replaces isPreviousData. Check your project's TanStack Query version if behavior seems wrong.

Pitfall 7: Treating on refetch triggers as a performance win.

fetches even if data is fresh. This is rarely what you want, you spent time choosing a staleTime window precisely to prevent unnecessary fetches. overrides that window entirely. Use it only when you have an external reason to distrust the cache completely (e.g., a polling fallback when WebSocket updates are unreliable).

Terms used.

staleTime
The duration after a successful fetch during which the cached data is considered "fresh." While fresh, automatic refetch triggers (window focus, mount, reconnect) do nothing. Default: ms, data is stale the instant it arrives.

gcTime (formerly cacheTime in v4)
The duration an inactive (unsubscribed) query result stays in the cache before being garbage collected. Once a query has no active subscribers, this countdown begins. Default: minutes. Renamed from cacheTime in v5 to better reflect its purpose.

fresh
The state of a query result while staleTime has not yet elapsed. Fresh data will not trigger automatic background refetches.

stale
The state of a query result once staleTime has elapsed. Stale data will be refreshed in the background the next time a configured trigger fires. The old data is still served immediately.

inactive
A query with no active subscriber components. The gcTime countdown runs only while a query is inactive.

garbage collection (GC)
The eviction of an inactive query entry from the in memory cache once gcTime expires.

stale while revalidate
The pattern of immediately returning cached (possibly stale) data while simultaneously fetching a fresh copy in the background. The UI shows something right away and updates silently.

refetchOnWindowFocus
Query option (true false ). When true (default), refetches stale queries when the browser tab regains focus. refetches regardless of staleness.

refetchOnMount
Query option (true false ). When true (default), refetches stale queries when a subscribing component mounts.

refetchOnReconnect
Query option (true false ). When true (default), refetches stale queries when the browser reports a network reconnection.

fetchStatus
A secondary status field alongside status. Values. Lets you distinguish between a query that has data but is doing a background refresh  and one that has never loaded.

placeholderData
Query option that provides temporary data to display while the actual data loads. Pass the keepPreviousData helper function from TanStack Query to replicate the old v4 behavior.

isPlaceholderData
Boolean returned from useQuery in v5. true when the data currently displayed comes from placeholderData rather than a completed fetch. Replaced v4's isPreviousData.

isFetching
Boolean returned from useQuery. true whenever any fetch (including background revalidation) is in flight. Use to detect background refetches specifically.

Going deeper.

You now understand how TanStack decides when to refetch. The next question is: what do you do after the user writes data back to the server? Writing data introduces mutations, and mutations need to reconcile the cache with the new server state.

Next rung, L04: Mutations, Invalidation, and Targeted Cache Updates. You'll use useMutation to send changes to the server, invalidateQueries to mark related cache entries stale on success (triggering the refetch triggers you just learned), and setQueryData for surgical cache patches when you already know what the new state looks like. The key mental model you're building toward: mutations and cache updates are two separate concerns, and TanStack gives you control over each independently.

Further reading:
Important Defaults, TanStack Query v5
Window Focus Refetching
Caching Examples
Placeholder Query Data
Migrating to TanStack Query v5


Part 8. Mutations Invalidation And Cache Updates.

Mutations, Invalidation, and Targeted Cache Updates.
Two separate concerns: the server round trip and the cache reconciliation, master each independently.

Tier: Novice Lesson handle: Implement create/update/delete mutations that invalidate the right slice of the cache by partial key match, then convert one of them to a direct setQueryData patch and articulate the tradeoff.

Intuition.

Picture a whiteboard in the team kitchen. Every morning the office manager erases it and writes today's meeting schedule. During the day, anyone can walk up and read it. Now imagine you just booked a new meeting. You have two choices:
Erase the whole board and write "check the calendar app." The next person who walks by will go to the canonical source and see fresh data. Slightly slower for them, but guaranteed correct.
Walk up and personally add your meeting to the board in the right slot. Instant. But if your handwriting is wrong, or you put it in the wrong slot, the board lies until someone erases it.

That is the core tradeoff between invalidateQueries and setQueryData. Both are legitimate. Both are tools you reach for deliberately.

TanStack Query treats mutations and cache reconciliation as two completely separate concerns, and that separation is the lesson. useMutation handles the async server round trip, the POST, PUT, or DELETE that changes reality on the server. What happens to the local cache after that is a policy decision you own. TanStack gives you two weapons: blow away the relevant cache entries and let them refetch (invalidation), or write the server response directly into the cache (surgical patch).

The key insight is that these two weapons operate on keys, and your keys are hierarchical arrays you designed in L02. That design pays off here: as a partial prefix matches, and any other key that starts with todos. One invalidation call, every affected view refreshed.

What's actually happening.

The useMutation lifecycle.

useMutation is a hook that wraps a single async function, your mutation function, and tracks it through a state machine with four possible statuses: idle, pending, success, and error.

reset is the only way back to idle, a settled mutation otherwise stays in success or error until the component calls mutate again.

The hook returns.
fires the mutation function and is fire and forget from the call site. Errors are caught internally and surfaced via isError/error.
returns a promise so you can await it and handle the result inline. Uncaught rejections become unhandled promise rejections, so wrap it in.
variables, critically, is the input you passed to mutate. It is available in all lifecycle callbacks, even before the server responds. This is how optimistic updates (L05) know what was sent.

Lifecycle callbacks.

onSettled is your finally block. Use it when you want to invalidate regardless of success or failure, for example, to ensure the UI syncs even if the server returned a 422 that you handled.

You can also pass per call callbacks to mutate itself:

When you do this, both sets of callbacks fire: the ones on useMutation first, then the ones on mutate. This matters, do not invalidate in the useMutation level callback and also navigate away in the mutate level callback without understanding order.

Important: Per call callbacks attached to mutate (not mutateAsync) will not run if the component unmounts before the mutation settles. Put side effects that must survive unmount (like cache invalidation) on the useMutation level callbacks, not on the mutate call site callbacks.

invalidateQueries, the default sync strategy.

When you call, TanStack does two things atomically:
Marks every query whose key starts with as stale (regardless of their configured staleTime).
For every such query that currently has an active observer (i.e., a mounted component is subscribed to it), schedules an immediate background refetch.

Queries that are stale but have no active observers are not refetched, they sit stale in cache and will refetch the next time something subscribes to them. This is efficient: if the user has navigated away from the todos list, there is nothing to refetch yet.

How key matching works.

TanStack Query uses prefix matching by default. The filter matches any cached query whose key array starts with:

To match only the exact key, pass:

To use custom logic, pass a predicate function that receives a Query instance and returns boolean:

The predicate is the escape hatch. Use it when prefix matching and exact are both too blunt. Overusing predicates is a smell that your key structure may need rethinking.

Query filters more broadly.

invalidateQueries accepts a QueryFilter object, which can contain:
queryKey, key based prefix (or exact) matching
exact, boolean, defaults to false
type, or (default ), filters by observer presence
stale, true false, filters by staleness
predicate, custom function

These filters are also used by removeQueries, cancelQueries, refetchQueries, and resetQueries. Learn the filter shape once; it applies everywhere.

setQueryData, the surgical write.

writes directly into the cache without making a network request. It is synchronous, the component re renders immediately.

The updater can be either a value or a function:

The function form is safer because it handles the case where there is no existing cache entry: old is undefined in that case, and you can choose to bail out by returning undefined (which skips the write and does not create a cache entry).

setQueryData only targets exact keys, there is no prefix matching. If you need to update multiple cache entries, call it multiple times or use setQueriesData with a filter.

The read vs write distinction.

Queries (useQuery) are reads: they declare a dependency on a cache key and re render when that key's data changes. They never push data.

Mutations (useMutation) are writes: they change server state. They have no queryKey of their own, they are not in the cache. Their result can be injected into the cache via setQueryData, or the cache can be invalidated to go fetch the truth from the server.

This asymmetry is intentional. It means you can fire ten mutations in a row and then do one invalidation that resyncs everything. Or you can do surgical setQueryData updates for each mutation to keep the UI snappy. The choice is yours; TanStack imposes neither.

The workflow (copy this).

Follow this sequence every time you wire up a mutation:
Write the mutation function, a plain async function that calls your API and returns the server response. Keep it outside the component.
Decide the invalidation scope, look at your query key structure and identify the narrowest prefix that covers all affected views. If a create todo should refresh all todo lists (filtered or not), that prefix is. If it should only refresh one user's todos, it might be.
Wire useMutation with onSuccess, call queryClient.invalidateQueries in onSuccess (or onSettled if you want to sync even on failure).
Test the invalidation in Devtools, open the TanStack Query Devtools, fire the mutation, and watch which keys flip from "fresh" to "stale" and then refetch. Confirm it is exactly the set you intended, no more, no less.
Decide if invalidation is fast enough, if the round trip causes perceptible lag and the server response contains everything you need, convert to setQueryData. If the server only returns and not the full updated object, stick with invalidation.
If converting to setQueryData: use the function form, handle the undefined case, and make sure the data shape exactly matches what useQuery expects for that key. Add a comment explaining why you chose surgical write over invalidation.

Produce the artifact.

Below is a complete, runnable skeleton. Your job is to fill in the sections and then convert the updateTodo mutation from invalidation to a setQueryData patch.

What to observe in Devtools after each mutation fires:
After create: turns stale and then refetches. The new todo appears.
After update (surgical): updates instantly without a network request. The list keys go stale and refetch.
After delete: onSettled fires whether the delete succeeded or failed. The list refetches.

Pitfalls.
Invalidating too broadly.

Both of these blow away every cached query. Fine in a toy app; catastrophic in a real app with dozens of keys. Always pass a meaningful queryKey prefix.

Fix: Use your key factory. returns, which is already as broad as you ever need to go for todos.
Using exact: true when you meant prefix.

If the user still sees stale list data after a mutation, this is the first thing to check.

Fix: Remove to get prefix matching, or add the specific sub key you need.
Forgetting that setQueryData requires an exact key.

setQueryData is always exact. If you need to update multiple entries, call it once per key or use setQueriesData with a filter.

Fix: Be explicit about which keys you are patching. If you find yourself calling setQueryData in a loop over many keys, that is a signal that invalidation might be simpler and safer.
Mutating the old data object inside the updater.

TanStack Query detects changes by reference. Returning the same object reference means no re render.

Fix: Always return a new object:
Putting invalidation in the mutate call site callback instead of the useMutation callback.

If your form component unmounts on submit (e.g., a modal that closes on success), the per call onSuccess never fires and the cache is never invalidated.

Fix: Put cache side effects in the useMutation level onSuccess/onSettled:

Reserve per call callbacks for UI concerns: toasts, navigation, closing modals.
setQueryData with a shape mismatch.

If useQuery for key returns a Todo, and you setQueryData with a partial object or a differently shaped response, every consumer of that key will see broken data until the next refetch.

Fix: Type your key factories and mutation functions with the same Todo type. TypeScript will catch shape mismatches at compile time, let it.
Forgetting that invalidation is async.

invalidateQueries returns a promise. In most cases you do not need to await it, but if you want to guarantee a refetch has completed (not just been triggered) before running the next step, you must await:

Without await, the invalidation is scheduled but the refetch may not have completed yet.

Terms used.

useMutation, The TanStack Query hook for wrapping async write operations (POST/PUT/DELETE). Tracks a state machine (idle becomes pending becomes success/error) and exposes mutate, mutateAsync, and lifecycle callbacks., Triggers the mutation function fire and forget. Per call callbacks may not run if the component unmounts before the mutation settles., Triggers the mutation function and returns a promise. Wrap in to handle rejections.

variables, The input passed to mutate/mutateAsync. Available in all lifecycle callbacks even before the server responds., Fires when the mutation function resolves. data is the server response., Fires when the mutation function rejects., Fires after either success or failure. Analogous to finally., Marks matching cached queries as stale and triggers background refetches for any that have active observers.

QueryFilter, The options object accepted by invalidateQueries and related methods. Fields include queryKey, exact, type, stale, and predicate.

Prefix matching, The default behavior of key based query filters: matches any cached key whose array starts with., A QueryFilter option that restricts matching to queries whose key equals the filter key exactly, disabling prefix matching.

predicate, A QueryFilter option: a function that runs against every matching query for fine grained control., Writes directly into the cache for an exact key, synchronously, without a network request., Like setQueryData but accepts a QueryFilter to update multiple matching keys at once.

Read/write asymmetry, Queries declare a dependency on cache keys and read from them; mutations change server state and then reconcile the cache separately. TanStack keeps these two concerns decoupled by design.

Invalidation, The strategy of marking cache entries stale and letting TanStack refetch them from the server. Preferred for correctness when the server response does not contain all the data needed to patch the cache.

Surgical patch (setQueryData), The strategy of writing the server response directly into the cache. Preferred for perceived performance when the response contains exactly what the cache needs.

Going deeper.

Next rung, L05: Optimistic Updates and Rollback. Now that you know the two weapons (invalidation and setQueryData), L05 uses setQueryData before the server responds: you write the expected result into the cache in onMutate, save the old data as rollback context, and restore it in onError if the server disagrees. It builds directly on the surgical write pattern you practiced here, adding the timing dimension and the race condition that breaks naive optimistic code.

Also worth studying:
The Filters reference, the full QueryFilter and MutationFilter shape.
The Invalidations from Mutations guide, the canonical docs for the pattern this lesson teaches.
Query Invalidation guide, deeper coverage of prefix vs exact matching and predicate filters.
The QueryClient reference for setQueryData, setQueriesData, getQueryData, and getQueriesData, the full surgical write API surface.


Part 9. Optimistic Updates And Rollback.

L05, Optimistic Updates and Rollback.
The UI lies first, then tells the truth: make the interface reflect the desired outcome instantly, and guarantee it self corrects if the server disagrees.

Tier: Intermediate Lesson handle: Build an optimistic toggle two ways, once with the variables approach and once with onMutate/onError/onSettled cache snapshot and rollback, and force a server failure to prove the rollback restores correct state.

Intuition.

Imagine you're at a restaurant and you press the "like" button on a dish in the app. Two things could happen:

Pessimistic version: the button spins for 400 ms, the server confirms, then the heart fills in. Snappy device, slow network, sluggish experience.

Optimistic version: the heart fills in the instant your finger lifts. The network call happens invisibly. If the server rejects it (your session expired, the server blipped), the heart empties again, possibly with a small error toast, but 99% of the time the user never sees the correction.

That second path is optimistic updating: you assume the mutation will succeed, reflect the outcome immediately, and have a recovery plan ready if you're wrong.

The word "optimistic" is load bearing. You are not faking data permanently. You are making a bet on the most likely outcome and keeping your chips ready to pull back.

TanStack Query gives you two betting tables:
The variables table, you never touch the cache at all. You just read isPending and the variables that the mutation received, and render a temporary item from those. Zero rollback complexity, because nothing in the cache changed.
The cache table, you reach into the cache, modify it directly with setQueryData, and keep a snapshot of the old value so you can restore it in onError. Every component subscribed to that query key sees the optimistic result immediately, and every component gets corrected on failure.

Knowing which table to sit at is most of the skill.

What's actually happening.

The mutation lifecycle.

Every useMutation call runs its callbacks in a deterministic order:

The key insight: onMutate runs before the network call. That's your window to change the cache before the server has spoken. Whatever onMutate returns becomes the context argument received by onError and onSettled. This is the rollback contract: snapshot your data in onMutate, return it, receive it back in onError.

The onMutate becomes onError becomes onSettled sequence: optimistic write, rollback on failure, then a refetch that reconciles the cache with the server either way.

The in flight refetch race.

Here is the gotcha that breaks naïve optimistic code. Suppose you:
Set optimistic data in the cache.
A background refetch (triggered by window focus or ) completes while your mutation is still pending.
That refetch writes the old server data back over your optimistic update.
Your mutation eventually succeeds and the UI briefly shows the pre optimistic value.

The fix is cancelQueries. You call at the start of onMutate, which signals any in flight requests for that key to abort. TanStack Query uses AbortController under the hood; any fetch that honors the abort signal will stop. You must await it, if you don't, the cancel and the optimistic write race each other and you can still get overwritten.

Variables strategy: how it avoids the race.

The variables approach does not touch the cache, so there is no race to worry about. The mutation exposes directly on the mutation object. While isPending is true, you synthesize a fake list item from variables in your render function. When isPending goes false (success or error), that item disappears and the real cache data takes over. Rollback is automatic: when the mutation errors, isPending becomes false and the fake item vanishes.

The trade off: only the component that owns the useMutation call (or components that use useMutationState with a shared mutationKey) can see the optimistic item. The cache approach broadcasts to every subscriber automatically.

Cache strategy: the four step pattern.

Step 6 in onSettled (not onSuccess) is deliberate. If you invalidate only in onSuccess, a failed mutation leaves stale data in the cache after the rollback. onSettled always fires, so the invalidation always fires, even after a rollback, and the server state is the final authority.

The workflow (copy this).

Choosing your strategy.

Step by step for the variables approach.
Call useMutation with your mutationFn. Add.
Destructure from the mutation.
In your JSX, render the real list from the query, then conditionally render one extra item derived from variables when isPending is true.
Optionally render an error state (with retry button) when isError is true. Note: variables persists when there's an error, so you can reuse it in the retry button.
Done. No cache touching, no rollback code.

Step by step for the cache approach.
Get queryClient from useQueryClient at the top of your component.
Call useMutation with three lifecycle callbacks: onMutate, onError, onSettled.
In onMutate:

In onError:
In onSettled:
To test the rollback: make your mutationFn throw unconditionally and click the button. The UI should flicker to the optimistic state then immediately return to the original.

Produce the artifact.

Below are two complete, runnable implementations of an optimistic "liked" toggle on a post. The first uses variables. The second uses the cache approach with a forced failure to demonstrate rollback.

Setup (shared).

Implementation A, Variables approach.

What to observe: Click the button. The heart and count update instantly. Open the Network tab and throttle to Slow 3G. The button is disabled during the request (avoiding double submit), the display flips immediately, and when the request completes the cache is invalidated and the real server value loads. If you swap in toggleLikeAlwaysFails, the heart reverts automatically when isPending returns to false and isError becomes true.

Implementation B, Cache approach with forced failure.

What to observe:
Click the button. The heart and count change instantly, setQueryData in onMutate updates every subscriber to synchronously.
300 ms later the simulated failure fires.
onError calls setQueryData with the snapshot, restoring the original value. The heart reverts.
onSettled calls invalidateQueries, which triggers a real network fetch to confirm the server state.

Open the TanStack Query Devtools during this. You will see the cache value toggle between the optimistic and real values, it is the clearest way to understand what these three callbacks are doing to the store.

Cross component optimistic updates (variables approach extended).

When the variables approach needs to reach beyond one component, use useMutationState with a shared mutationKey:

Pitfalls.
Forgetting to await cancelQueries.

Without the await, an in flight refetch can complete after your setQueryData and overwrite your optimistic value. You get a flash of old data, which is exactly the race condition optimistic updates are supposed to eliminate.
Invalidating in onSuccess instead of onSettled.

If you only invalidate on success and the mutation fails, after the rollback your cache holds the pre optimistic snapshot, which is correct, but it was never freshly fetched from the server. The rollback data could be stale. onSettled guarantees a fresh fetch after every outcome.
Not returning the snapshot from onMutate.

This is the most common beginner mistake. The rollback will never execute, making your "optimistic" update permanent even on failure.
Optimistically updating the wrong key granularity.

If your app uses both (list) and (single item) query keys, a mutation that updates one item needs to update both. Updating only the list key leaves the detail view stale; updating only the item key leaves the list stale.
Confusing variables availability in the variables approach.

In the variables approach, variables is the argument you passed to. If you call mutate with no argument, variables is undefined. You must derive your optimistic display from the current query data plus the known intent of the mutation (e.g., "we know this is a toggle, so flip the current value"). If you need rich optimistic display from complex arguments, pass them explicitly.
Triggering multiple in flight mutations simultaneously.

The cache approach is not automatically safe when the user clicks a toggle button twice before the first request settles. The second onMutate will snapshot the already optimistic value (not the real server value), and if either mutation fails, the rollback restores an already mutated snapshot. Avoid this by disabling the trigger while isPending is true, or by maintaining a mutation queue.

Terms used.

Optimistic update, Writing the expected post mutation state to the UI before the server confirms, under the assumption that the mutation will succeed.

Rollback, Restoring the pre mutation state when the server returns a failure, so the UI reflects reality.

onMutate, A useMutation callback that fires synchronously before the mutationFn. Whatever it returns becomes the context argument in onError and onSettled.

cancelQueries, A queryClient method that aborts in flight network requests for a given query key, preventing a slow refetch from overwriting optimistic data.

getQueryData, Synchronously reads the current cached value for a query key without triggering a fetch.

setQueryData, Synchronously writes a value directly into the cache for a query key, immediately notifying all subscribers. This is what makes optimistic updates propagate instantly.

context, The third argument to onError and onSettled (and the fourth in onSuccess). It is exactly what onMutate returned. The conventional use is to carry the snapshot for rollback.

onSettled, A useMutation callback that fires after onError or onSuccess (whichever applied). The correct place to call invalidateQueries because it always runs regardless of mutation outcome.

variables, In the context of useMutation, the argument passed to. Exposed on the mutation object as mutation.variables; accessible while the mutation is pending or errored.

isPending, Boolean on the mutation object; true while mutationFn is in flight. The signal used in the variables approach to show/hide the synthetic optimistic UI item.

useMutationState, Hook that reads mutation state (including variables) from anywhere in the component tree, given a mutationKey. Allows the variables approach to reach beyond the component that owns the mutation.

Race condition (optimistic updates), The scenario where an in flight background refetch completes after you've written optimistic data, overwriting your optimistic state with stale server data. Solved by at the top of onMutate.

Going deeper.
Official docs: Optimistic Updates, TanStack Query React, the authoritative source for both patterns, including useMutationState examples.
Mutation callbacks in depth: Read the full useMutation reference to understand how onSuccess, onError, onSettled interact when you define them both on useMutation and on individual call sites, they stack and fire in order.
Devtools: Install and keep it open while practicing these patterns. Watching the cache value flip during the optimistic write and rollback is the fastest way to build an accurate mental model.

Bridge to L06: The next lesson covers pagination and infinite queries, two patterns that make the "keep previous data visible while new data loads" problem concrete. The option you'll meet there is a read only cousin of the optimistic write pattern: same idea of showing something instantly while you wait, different mechanism.


Part 10. Pagination Infinite Queries And Prefetching.

L06, Pagination, Infinite Queries, and Prefetching.
No more spinners on every page turn: keep previous results visible while the next set loads, append data forever with a single hook, and warm the cache before users even click.

Tier: Intermediate Lesson handle: Ship an infinite scroll feed with useInfiniteQuery plus an intersection observer trigger, and add hover prefetch on list rows so the detail view opens with data already cached.

Intuition.

Imagine a library with thousands of books. You never pull every book off the shelf at once, you pick up a shelf section at a time. When you finish one section you slide over to the next.

There are two distinct experiences in this metaphor, and TanStack Query handles both with separate tools:

Page by page navigation (a numbered paginator, "1 of 47") is like walking to aisle 12, grabbing the books there, finishing, then walking to aisle 13. Each aisle is a discrete, addressable unit. You rarely go backward, you always know which aisle you're in, and you don't need every prior aisle's contents in memory to read the current one.

Infinite scroll / "load more" (a feed, a social timeline, a search results stream) is like pulling a long scroll of parchment. You never put any of it back, you keep the beginning visible while the end keeps unreeling. All prior pages must remain in view simultaneously; you're accumulating, not replacing.

The third concept in this lesson, prefetching, applies to both patterns. It means warming the cache on intent, before the user's click lands. Think of a librarian who watches your eyes track toward aisle 13 and quietly starts wheeling the cart over before you even stand up. When you arrive, the books are already there.

These three ideas compose into a rule: never show a blank screen when you already know what the user will ask for next.

What's actually happening.

Paginated queries and placeholderData.

A paginated query is just a normal useQuery whose queryKey includes the current page number (or cursor). Switching pages changes the key, which normally causes the component to dip into pending state while the new page fetches, producing a flash of empty content or a spinner that replaces perfectly good data.

placeholderData prevents this. When you provide the function (or import keepPreviousData from and pass it directly), TanStack Query does the following when the key changes:
It begins the fetch for the new key.
While the fetch is in flight, it serves the previous key's cached data as if it were the current result, but marks.
The moment the new page arrives, it atomically swaps the data and sets.

The component stays in the entire time. There is no flash. The user sees the old page numbers in place while the new page loads invisibly behind the scenes.

Important v5 note: In TanStack Query v4 there was a dedicated option. That option was removed in v5. The replacement is (importing keepPreviousData from the package), or equivalently the inline function. The companion flag isPreviousData was similarly renamed to isPlaceholderData.

useInfiniteQuery, the accumulation machine.

useInfiniteQuery is purpose built for the "keep everything visible, append more" pattern. Instead of replacing the cached result on each fetch, it appends each new page to an internal array. The result shape is:

The hook manages three key concerns:

initialPageParam (required in v5): The value passed as pageParam to queryFn when fetching the very first page. Before v5, this was implicit (usually undefined). Now it must be explicit so TanStack knows exactly what to pass without guessing.: A function you write that looks at the most recent page's response and returns the cursor or page number for the next page. If there is no next page, return undefined or null. TanStack exposes the return value as hasNextPage (truthy/falsy) and as the pageParam passed to queryFn on the next fetch.

fetchNextPage: The imperative trigger that kicks off the next fetch. You call this when the user clicks "Load More" or when an intersection observer fires. While the fetch is in flight, isFetchingNextPage is true, use this to render a loading indicator at the bottom of the list, not a full screen spinner.

Because all pages accumulate in data.pages, you need to flatten them before rendering:

Prefetching, warming the cache on intent.

fires a fetch and writes the result into the cache exactly as if useQuery had done it. If the data is already fresh, it does nothing, it never double fetches. If data exists but is stale, it refetches silently.

When a component later mounts and calls useQuery with the same key, it finds data already in the cache and renders immediately, with no loading state at all.

usePrefetchQuery is the hook based variant: it accepts the same options and fires the prefetch during render, before a Suspense boundary. It returns nothing, it is a side effect hook only. Use it in a parent component to warm the cache for a child that will render after a Suspense fallback.

Hover prefetch is the practical pattern for list rows: attach an onMouseEnter handler to each row that calls queryClient.prefetchQuery for that row's detail query. By the time the user's click resolves, the detail data is already cached. The detail page opens with data present.

Viewport prefetch (next page prefetch): when the user scrolls near the bottom of an infinite list, you can fire queryClient.prefetchQuery for page N+1 even before fetchNextPage would normally trigger. The next page arrives in the cache before the intersection observer fires, so appending is instant.

The request waterfall problem.

Without prefetching, a typical list becomes detail flow has a waterfall:

The gap between "component mounts" and "data arrives" is the spinner the user sees. Hover prefetch collapses that gap: by the time the click event fires and React re renders, the data is already in cache. The waterfall becomes:

The workflow (copy this).

Part A, Paginated query with no layout flash.
Add a page state variable in the parent component.
Include the page in the query key. Changing page changes the key.
Pass placeholderData:
Disable the "next" button while placeholder data is showing to prevent double advancing:
Prefetch the next page on mount (optional but high value):

Part B, Infinite scroll feed.
Replace useQuery with useInfiniteQuery, providing initialPageParam and getNextPageParam:
Flatten the pages for rendering:
Wire an intersection observer to a sentinel element at the bottom of the list:
Render the sentinel and loading indicator after the list:

Part C, Hover prefetch on list rows.
Get the queryClient in the list component:
Define a prefetch handler per row:
Attach to onMouseEnter:
In the detail component, use a normal useQuery with the same key, it will find the cache warm and render immediately.

Produce the artifact.

Here is a complete, self contained infinite feed component with hover prefetch. Fill in your own fetchFeedPage and fetchPost functions.

And the companion detail page that benefits from the warm cache:

Paginated query variant (numbered pages).

Pitfalls.

Pitfall 1, Forgetting initialPageParam in v5.

Symptom: TypeScript error or runtime warning saying initialPageParam is required; first page fetches with undefined as pageParam.

Fix: Always provide initialPageParam explicitly. If your API is cursor based and uses null for "start from the beginning", write. If it's page number based, write.

Pitfall 2, Returning null instead of undefined from getNextPageParam.

Symptom: hasNextPage is always true even after the last page. The "Load More" button never disappears.

Fix: Return undefined (not null) when there are no more pages. TanStack Query uses to determine hasNextPage. Returning null counts as a defined page param value.

Pitfall 3, Rendering the list inside data.pages directly without flattening.

Symptom: You see an array of page shaped objects rendered, or you accidentally render only.

Fix: Always flatten before rendering. data.pages is an array of API responses, one per page fetched. You need all items across all pages:

Pitfall 4, staleTime mismatch between prefetch and consumer.

Symptom: You prefetch on hover, the user clicks, and the detail page still shows a spinner, because the data was immediately treated as stale and a background refetch was triggered. Worse, if there's no cached data at render time at all, the component enters pending state.

The deeper issue: If staleTime in the detail page's useQuery is 0 (the default) but the prefetch was fired more than 0 ms ago (even 50 ms ago from the hover), the cache entry is already stale when useQuery mounts. TanStack will serve the cached data (so no spinner) but immediately fire a background refetch. This is usually acceptable. The real problem is if you set a shorter staleTime in the prefetch call than in the consumer, always match or exceed the consumer's staleTime in the prefetch.

Pitfall 5, Not disabling the "Next" button while isPlaceholderData is true.

Symptom: The user clicks "Next" rapidly, the page counter races ahead, and multiple in flight requests pile up, the response that arrives last "wins" and shows the wrong page.

Fix: Disable the button whenever isPlaceholderData is true. The user can't advance to page 4 while page 3 is still loading.

Pitfall 6, Triggering fetchNextPage in the intersection observer without checking isFetchingNextPage.

Symptom: Rapid re fires of fetchNextPage while a request is already in flight, causing duplicate pages to appear or redundant network calls.

Fix: Always guard with both hasNextPage and:

Pitfall 7, Forgetting to include fetchNextPage in the useEffect dependency array.

Symptom: ESLint's exhaustive deps rule warns; or stale closure issues cause the observer to call an outdated version of fetchNextPage.

Fix: Include fetchNextPage in the dependency array. TanStack Query guarantees it has a stable reference, so adding it to the array costs nothing.

Pitfall 8, Prefetching in onMouseEnter without a stale check causes redundant requests.

Symptom: Every hover fires a network request, even for items the user just viewed.

Fix: prefetchQuery already checks freshness: if the data exists and is within staleTime, it does nothing. The stale check is built in, just make sure you pass a meaningful staleTime and not the default of 0.

Terms used.

useInfiniteQuery, TanStack Query hook for "append forever" data patterns. Accumulates pages in data.pages instead of replacing them. Requires initialPageParam and getNextPageParam in v5.

initialPageParam, The value passed as pageParam to queryFn for the very first fetch in an infinite query. Required and explicit in v5 (was implicit/defaulted in v4)., A function you provide that derives the next page's cursor or number from the most recent API response. Return undefined to signal "no more pages" and set hasNextPage to false.

fetchNextPage, The imperative method returned by useInfiniteQuery that triggers fetching the next page. Should only be called when hasNextPage is true and isFetchingNextPage is false.

isFetchingNextPage, A boolean indicating that fetchNextPage has been called and the fetch is in flight. Distinct from isFetching (which is true for any fetch, including the initial one).

hasNextPage, A boolean derived from whether getNextPageParam returned a defined value for the most recent page. true means there is more data to load.

data.pages, An array of API responses, one entry per page fetched so far. Must be flattened (via flatMap) before rendering individual items.

data.pageParams, An array of the cursor/page number values used to fetch each entry in data.pages. Useful for debugging; also passed to getPreviousPageParam for bidirectional infinite queries.

placeholderData, An option on useQuery (and useInfiniteQuery) that provides substitute data to display while a new fetch is in flight. When set to keepPreviousData (or ), it shows the previous key's cached result instead of going pending.

keepPreviousData, A helper function exported from v5. Pass it as to replicate v4's behavior. Equivalent to writing inline.

isPlaceholderData, A boolean flag (renamed from v4's isPreviousData) indicating that the currently returned data is placeholder (i.e., from a different query key), not the result of the current key's fetch. Use it to disable "advance" controls., An imperative cache warming call on the QueryClient. Fires a fetch and writes the result into the cache. If the cache already holds fresh data for the key, it's a no op.

usePrefetchQuery, A hook that fires prefetchQuery during render, before a Suspense boundary. Returns nothing; used purely for its side effect of warming the cache.

Intersection Observer, A native browser API (IntersectionObserver) that fires a callback when a target element enters or leaves the viewport. Used as the trigger for fetchNextPage in infinite scroll implementations.

Sentinel element, A zero height or invisible placed at the bottom of a scrollable list. The Intersection Observer watches this element to know when the user has scrolled to the end.

Request waterfall, A sequential dependency chain of network requests where each request cannot start until the previous one completes. Eliminated by prefetching on user intent, so the second request finishes before the first interaction completes.

Going deeper.

What to study next:
TanStack Query Devtools: Open the Devtools panel while running the infinite feed. You'll see one query key  whose data grows as pages accumulate, a vivid picture of how the accumulation model differs from paginated queries that write new keys.
Bidirectional infinite queries: useInfiniteQuery also accepts getPreviousPageParam and a fetchPreviousPage method, enabling chat history style UIs that load older messages by scrolling up.
usePrefetchQuery with Suspense: When combined with the Suspense mode hooks introduced in the next lesson, usePrefetchQuery lets you guarantee data is present before a Suspense boundary even mounts, eliminating the fallback flash entirely.
prefetchInfiniteQuery: The queryClient also exposes prefetchInfiniteQuery for warming the cache with the first page of an infinite query before the user navigates to a feed. Useful in router loaders.
Virtual lists: When grows to thousands of items, rendering them all into the DOM creates layout and paint bottlenecks. TanStack Virtual (a separate package in the TanStack family) virtualizes the rendered rows to a fixed window, keeping scroll performance smooth regardless of total item count. This is covered in depth in L09.

Bridge to L07: The next lesson introduces Suspense mode and TanStack Router's foundational concepts. You'll replace the imperative guards with declarative Suspense boundaries, and you'll see how the type safe route tree makes params like postId checkable at compile time, eliminating an entire class of runtime errors in the detail page you just built.


Part 11. Suspense And The Tanstack Router Foundation.

Suspense and the TanStack Router Foundation.
Declarative over imperative: when data is guaranteed present at the type level, your components stop managing loading state entirely.

Tier: Intermediate Lesson handle: Set up TanStack Router with file based routing and nested layouts, then render a route's data through useSuspenseQuery wrapped in Suspense and an error boundary, with a sibling usePrefetchQuery preventing a fetch waterfall.

Intuition.

Picture a restaurant with two very different ordering systems.

In the old system, you walk up to the counter and ask for a burger. The cashier hands you a pager and says "come back when it buzzes." While you wait, you have to manage the pager yourself, check if it's gone off, decide what to show your kids in the meantime, handle the awkward case where the kitchen closed before your order finished. That is useQuery with its triple state juggle.

In the new system, you sit down at a table. A host says "we'll seat you once your table is ready." When you actually sit down, your food is already there. You never saw the kitchen. You never held a pager. That is useSuspenseQuery inside a Suspense boundary.

The component is the host stand. While the data is in flight, React literally does not render your component, it renders the fallback prop instead. When the data resolves, React tries your component again, and this time useSuspenseQuery returns immediately because the promise is settled. TypeScript reflects this guarantee at the type level: data is typed as T, never. You do not need optional chaining, you do not need an early return, and you cannot accidentally render a half baked UI.

TanStack Router is the front of house system that brings your diners (users navigating URLs) to the right table (the right layout and component tree). Unlike React Router, it was designed from day one around TypeScript: your file names become your route types, and the router generates a routeTree.gen.ts file that makes a compile time checked operation. If the route does not exist or the param is missing, the build fails, not the browser.

Together, these two features let you write route components that read like synchronous code. No conditional rendering of spinners. No. Just props and JSX.

What's actually happening.

The Suspense protocol.

React's Suspense mechanism is built on a protocol: any library can signal "I'm not ready yet" by throwing a Promise. React catches it, mounts the nearest boundary's fallback, and subscribes to the promise. When the promise settles, React re renders that subtree from scratch.

useSuspenseQuery implements this protocol on top of TanStack Query's cache. On the first render:
The hook checks the cache for the query key.
If the cache entry is missing or stale (depending on staleTime), Query starts a fetch and throws a Promise tied to that fetch.
React catches the thrown Promise, shows the fallback.
When the fetch resolves, Query populates the cache and settles the promise.
React re renders the subtree. This time the cache hit is fresh, so useSuspenseQuery returns and does not throw.

Because the component only finishes mounting after data is present, TypeScript can narrow data to T with no union of undefined. This is the mechanical reason the type guarantee holds, the component literally cannot execute past the hook call when data is absent.

useSuspenseQuery throws a Promise on the first pass; React catches it at the boundary and retries the subtree once the fetch settles.

Error boundaries.

Errors follow the same throw and catch protocol. When a query's queryFn rejects, useSuspenseQuery throws the error instead of throwing a Promise. React catches it at the nearest and renders that boundary's fallback UI. This is why useSuspenseQuery has no enabled option: the contract is "either you have data, or you have an error, or you are loading, pick the boundary type that handles each."

A class based ErrorBoundary is the traditional approach (React does not ship a hook for this yet). Libraries like provide a clean functional wrapper. The error boundary should sit outside the Suspense boundary so it catches both thrown errors and any errors that escape after data loads.

usePrefetchQuery and the waterfall problem.

A fetch waterfall happens when component A must mount before it can trigger the fetch for component B, which must mount before it triggers the fetch for C, and so on. Suspense actually makes this worse without deliberate prefetching: because a suspended component does not mount at all, any child fetches it would have triggered are deferred until the parent resolves.

usePrefetchQuery is the escape hatch. It is called in a parent component (or sibling that renders first) before the boundary. It fires the fetch immediately, it does not suspend, does not return data, and does not affect the component's render. By the time React tries the suspended component and the useSuspenseQuery hook checks the cache, the data is already in flight (or already resolved). The waterfall is eliminated.

Note that usePrefetchQuery is a React Query v5 hook that calls queryClient.prefetchQuery under the hood. It respects staleTime, if the data is already fresh in the cache, it does nothing.

TanStack Router: the generated route tree.

TanStack Router's file based routing works like this:
You create route files under with a specific naming convention.
The Vite plugin watches those files during development (and during build).
It auto generates, which is a TypeScript file containing the full route tree as a typed data structure.
You import that generated tree, create a router instance from it, and pass it to.

The naming convention maps directly to URL segments:

The $ prefix marks a dynamic segment. The underscore prefix ( layout) creates a pathless layout route, it contributes a layout component to the render tree but does not appear in the URL.

createFileRoute and the type narrowing trick.

Each route file exports a Route constant:

The string literal is what gives the router its type information. When the Vite plugin generates routeTree.gen.ts, it assembles all of those type level strings into a union that powers the component's autocomplete and the hook's return type.

is how you read dynamic segments inside a file route component. It returns with no possibility of undefined or a wrong key name, the type is derived from the route path string you passed to createFileRoute.

Nested layouts and Outlet.

A layout route wraps child routes by rendering wherever it wants child content to appear:

Child routes nested under the layout file automatically render inside that. The root layout ( root.tsx) is the outermost shell, typically where you put nav, for the entire app, and any providers.

The workflow (copy this).
Install packages.
Wire the Vite plugin (vite.config.ts). The router plugin must come before the React plugin.
Create the root route. This is the outermost layout, add global nav, providers, and an.

Using createRootRouteWithContext lets you inject a QueryClient into every route's loader context, you'll use this in L08.
Create the index route.
Create a posts list route.
Create a post detail route.
Define query option factories. Centralizing these lets both routes and loaders share identical cache keys.
Bootstrap the router.
Run the dev server. The Vite plugin regenerates routeTree.gen.ts every time you add or rename a route file. You should not need to restart the server.
Verify in the browser. Navigate to. You should see the fallback for a fraction of a second (or not at all if the cache is already warm), then the list. Navigate to a detail page. Navigate back, the list should appear instantly because the cache is still fresh.

Produce the artifact.

Build a mini blog reader with this exact structure:

The deliverable passes these manual checks:
compiles. Changing postId to a key that does not exist on the params object causes a TypeScript error.
post.title in PostDetail compiles without. TypeScript does not see.
Navigating to (a 404 from the API) shows the error boundary fallback instead of a blank screen.
Opening React Query Devtools shows the and cache entries populating as you navigate.

Pitfalls.

Pitfall 1: Putting useSuspenseQuery outside a Suspense boundary.

Symptom: (React development warning), or the entire page goes blank.

Why: useSuspenseQuery throws a Promise. If no is above it in the tree, React has nowhere to catch the throw and the render crashes.

Fix: Always wrap the component that calls useSuspenseQuery with. A convenient rule: the component that calls the hook should not be the same component that owns the tag. Split them (as the examples above do with PostsPage / PostsList).

Pitfall 2: Missing ErrorBoundary, errors crash the whole app.

Symptom: A failed network request produces an unhandled error and a white screen.

Why: useSuspenseQuery throws errors, not just Promises. Without an, nothing catches the thrown error.

Fix: Wrap every in an that sits outside the Suspense tag. The package's is the simplest option.

Pitfall 3: Forgetting to declare the module for type safe Link.

Symptom: compiles fine, but so does, no error.

Why: Without the block in main.tsx, the router types are not globally registered and the Link component falls back to accepting any string.

Fix: Add the module declaration exactly as shown in step 8. It only needs to appear once in your app.

Pitfall 4: routeTree.gen.ts out of date.

Symptom: TypeScript errors about unknown route paths even though the file exists, or a newly created route file is not recognized.

Why: The Vite plugin regenerates the route tree on file saves during, but if you created the file before starting the dev server, or if the watcher missed a save, the tree may be stale.

Fix: Save any route file while the dev server is running, or run manually to force a regeneration.

Pitfall 5: usePrefetchQuery placed inside the Suspense boundary.

Symptom: The prefetch fires, but the waterfall still occurs, or the prefetch fires after the boundary has already suspended.

Why: If usePrefetchQuery is called inside a component that is already inside, it will not run until its parent's suspension resolves. The whole point is to fire it before React reaches the boundary.

Fix: Call usePrefetchQuery in the component that owns the tag, not inside it. In the example above, usePrefetchQuery is in PostsPage and useSuspenseQuery is in PostsList, PostsPage renders first, fires the fetch, and then renders.

Pitfall 6: Dynamic segment name mismatch.

Symptom: returns an object whose key does not match what you expected, or TypeScript complains about an unknown property.

Why: The param name comes from the file name. $postId.tsx produces. If you rename the file to $id.tsx, the key becomes id. Using the old name postId is a TypeScript error.

Fix: Keep your file names and your code in sync. Let TypeScript guide you, if errors, check the file name.

Pitfall 7: Nesting Suspense boundaries without intending to.

Symptom: The outer spinner never shows; only the inner spinner fires. Or you have more Suspense boundaries than you intended.

Why: React resolves Suspense at the nearest boundary. If you have inside a layout that already has, only the inner one catches the throw.

Fix: Audit your layout hierarchy. Generally, you want one coarse boundary per page (the page fallback) and optionally fine grained inner boundaries for independent panels. Do not place boundaries by accident.

Terms used.

useSuspenseQuery
A TanStack Query v5 hook that uses React's Suspense protocol. It throws a Promise while data is loading (causing React to render the Suspense fallback) and throws an error if the fetch fails (causing the nearest ErrorBoundary to render). When it returns, data is typed as T, never. Replaces the older useQuery + option, which is deprecated in v5.

usePrefetchQuery
A TanStack Query v5 hook that fires a query fetch immediately on render without suspending or returning data. Used in a parent component before a boundary to ensure the cache is warm (or the fetch is in flight) before the suspended component checks for it. Internally calls queryClient.prefetchQuery.

Suspense boundary
A element in the component tree. React renders the fallback while any descendant component is suspended (throwing a Promise), and resumes rendering the children once all promises settle.

Error boundary
A React component (typically class based, or a library wrapper like ) that catches thrown errors from its descendant tree and renders a fallback UI instead of crashing. Required alongside Suspense when using useSuspenseQuery.

File based routing
A routing convention where the folder/file structure under directly maps to URL segments. TanStack Router's Vite plugin reads these files and generates a typed route tree automatically.

routeTree.gen.ts
The auto generated TypeScript file that encodes your entire route structure as types. It is the source of truth for Link type checking and return types. You should not edit it manually, the Vite plugin owns it.

createFileRoute
A TanStack Router function called at the top of a route file. Its string argument (e.g., ) is the route path, and it returns a builder whose return value must be exported as Route. The string literal is what makes the type system aware of this route's params.

createRootRouteWithContext
A variant of createRootRoute that lets you inject a typed context object (e.g., ) into every loader and route in the tree. Prefer this over createRootRoute as soon as you need shared context.

A TanStack Router component that marks where child routes should render inside a layout route. Analogous to in React Router.

Dynamic segment
A URL segment prefixed with $ in a file name (e.g., $postId.tsx). TanStack Router maps this to a named parameter at runtime and types it via.

Pathless layout route
A route file prefixed with (e.g., layout.tsx) that contributes a layout component to its child routes without adding a segment to the URL. Useful for grouping routes that share a visual shell without changing the URL structure.

queryOptions
A TanStack Query v5 utility that bundles queryKey + queryFn + options into a single object you can share between useSuspenseQuery, usePrefetchQuery, queryClient.prefetchQuery, and router loaders. Using it prevents query key drift between callers.

Going deeper.

This lesson established two pillars: declarative data presence via useSuspenseQuery and compile time route safety via the generated route tree. The natural next step is to connect them more tightly.

Right now, data fetching begins when a component mounts. With TanStack Router's loader API, you can move the fetch trigger to navigation time, the router fires queryClient.ensureQueryData before the component even exists, so by the time the component mounts, the cache is already populated and useSuspenseQuery returns synchronously without ever suspending. This eliminates the spinner entirely on fast connections.

L08, Router Loaders and Search Params as Application State, covers exactly this pattern: how to wire a router loader to the Query cache so data loads in parallel with code splitting, and how to store filterable/sortable/pageable view state in URL search params instead of component state, making every view shareable and bookmarkable by default.


Part 12. Router Loaders And Search Params As State.

Router Loaders and Search Params as Application State.
The URL is your source of truth: wire the router's loader to the Query cache and let validated search params own every filter, sort, and page, making every view instantly shareable, bookmarkable, and SSR safe.

Tier: Advanced Lesson handle: Drive a table's filter + sort + page state entirely through validated search params, backed by a route loader that calls ensureQueryData so navigation is instant and no data is fetched twice.

Intuition.

Imagine two developers build the same product listing page. The first developer reaches for useState:

The second developer opens their browser and types a URL:

Both pages look identical on screen. But now a customer emails support: "I found a great deal but can't get back to it." The first developer's customer is out of luck, the URL never changed. The second developer's customer just pastes the link.

This is the core intuition behind treating search params as application state. The URL is a piece of shared, persistent, shareable memory that the browser manages for you. Every filter the user sets, every column they sort by, every page they navigate to, if it lives in the URL, a user can refresh without losing it, bookmark it, share it with a colleague, and have it work identically on their machine.

TanStack Router takes this further: it validates and types those search params so the rest of your code never has to defensively parse strings again. Your component calls and gets back a fully typed object, no parseInt, no, no undefined surprises.

The second half of this lesson is about what happens when a user navigates to that URL. Ideally, data starts loading the moment user intent is detected, a hover over a link, not a click. TanStack Router's loaders run at route match time, before the component even renders. When you wire a loader to TanStack Query via ensureQueryData, you get:
Data preloaded on hover/focus (intent based prefetching)
Instant navigation if the cache is warm (no spinner for data already fetched)
SSR safe hydration because the Query cache and the router's loader lifecycle align

Think of the loader as a concierge that runs ahead of you down a hotel corridor, unlocking the door before you arrive. If the door was already unlocked (cache hit), they do nothing and you walk straight in. If it wasn't (cache miss), they fetch the key and have it ready. You, the component, never wait at a locked door.

What's actually happening.

Loaders run at the router level, not the component level.

When a user navigates to, TanStack Router resolves the route tree, identifies every matching route, and runs their loader functions in parallel before committing to the render. This is fundamentally different from useEffect based fetching or even useSuspenseQuery called inside a component, because:
The loader fires as soon as the URL matches, no need to download and execute the component bundle first.
Multiple loaders for nested routes run in parallel by default, eliminating request waterfalls.
If you enable on the router, loaders fire on link hover/focus, so by the time the user clicks, the data is often already in the cache.

ensureQueryData is the bridge.

is the key API that fuses the router's loading lifecycle with TanStack Query's cache. Its behavior:
If fresh data for that query key is already in the cache becomes returns immediately with cached data, no network request.
If the cache is empty or stale becomes fetches, populates the cache, then returns.

This means the loader is idempotent with respect to the cache. You can call it on every navigation and it only does real work when it needs to. It is strictly superior to prefetchQuery when you need the loader to actually await the result (for SSR or for the router to know when data is ready).

The component then reads from the same cache:

Because the loader already ensured the data is there, useSuspenseQuery resolves synchronously (from the cache), no Suspense boundary is ever triggered on a warm cache.

ensureQueryData makes the loader idempotent with respect to the cache, a warm cache means the round trip to the server never happens.

validateSearch and the Zod adapter.

TanStack Router's route definition accepts a validateSearch option. When provided, the router parses the raw query string and runs it through your validator before making it available anywhere (loaders, components, links). Invalid or missing params are either rejected or coerced to defaults.

The recommended approach uses:

adapts this schema into the shape TanStack Router expects internally, and crucially it threads Zod's inferred input and output types into the route's type system. This means:
returns, no casting.
is type checked at compile time.
is type safe.

The fallback wrapper from is critical: if someone navigates to, instead of throwing a validation error, it replaces the bad value with the fallback  silently. This makes your app resilient to hand edited URLs, outdated bookmarks, and shared links from older app versions.

Structural sharing.

Every time the URL changes, the router re parses the search string. Without structural sharing, every parse produces a new object reference even if the values are identical, this would cause every component reading search params to re render on every navigation, even unrelated ones. TanStack Router applies structural sharing: if the parsed value is deeply equal to the previous value, the same object reference is returned. This means useSearch only triggers re renders when search params actually change in value, not just in reference.

The loader receives deps (the validated search params).

A loader can declare which parts of the route state it depends on via the loaderDeps option. These deps are passed into loader as a stable argument. This is what allows you to use search params inside a loader:

Without loaderDeps, the loader only re runs on path param changes. With loaderDeps, it re runs whenever the selected search params change, triggering a new ensureQueryData call (which only fetches if needed).

Type safe writes back to the URL.

Reading search params is only half the story. When the user changes a filter or clicks a pagination control, you write back to the URL. TanStack Router provides two ergonomic tools:

useNavigate for imperative writes:

for declarative writes:

Both accept a search update function that receives the current typed search state and returns the new one, you never manually construct the full query string.

The workflow (copy this).
Install the Zod adapter (if not already present):
Define a queryOptions factory for the data your route needs. Exporting it lets the route loader and the component share the exact same cache key:
Define your search schema with fallback defaults so bad/missing params never crash the app:
Wire validateSearch, loaderDeps, and loader in your route definition:
Set up createRootRouteWithContext to inject the queryClient into every loader (one time setup):
Read search params in the component with, then call useSuspenseQuery with the same options:
Write filter/sort/page changes back to the URL using useNavigate or:
Enable intent prefetching on the router (done in step 5 with ). Now hovering any fires the loader before the click.
Verify in TanStack Query Devtools: navigate between pages, you should see cache hits on the second visit to the same combination, with no network request fired.

Produce the artifact.

Below is the complete skeleton. Fill in fetchProducts, your column definitions, and any additional table state (column visibility, etc.) as needed.

Pitfalls.
Forgetting loaderDeps, loader never re runs on search param changes.

Symptom: Changing the filter or page in the URL does nothing; the loader only ran once on first visit.

Why: Without loaderDeps, TanStack Router treats the loader as depending only on path params. It won't re run just because search params changed.

Fix: Declare every search param that should trigger a loader re run inside loaderDeps:
Using prefetchQuery instead of ensureQueryData in the loader.

Symptom: On SSR, the component suspends even though the loader ran. Or the loader "completes" before data is actually available.

Why: prefetchQuery fires a fetch but does not return a promise that resolves to the data, it resolves to undefined. If you await it, you just waited for the dispatch of the fetch, not its completion. ensureQueryData returns a promise that resolves to the actual data.

Fix: Use ensureQueryData in loaders where you need the data to be guaranteed present before the route renders:
Mismatch between loader query key and component query key.

Symptom: The loader warms the cache but the component still shows a loading spinner (it fetches again).

Why: The queryOptions factory was called with different arguments in the loader vs. the component, producing different query keys.

Fix: Export a single productsQueryOptions factory and call it from both places with the same input. Because the loader receives deps (which come from loaderDeps, which come from validateSearch), and the component calls, they naturally receive the same typed object, as long as you use the same factory function.
Omitting fallback in the Zod schema.

Symptom: The app crashes (or redirects unexpectedly) when a user visits a URL with an unknown or missing search param value.

Why: Zod's only applies when a key is absent. If a key is present but invalid (e.g., ), throws a parse error, which TanStack Router surfaces as a navigation failure.

Fix: Wrap each field with from. This replaces both absent and invalid values with the fallback, making the schema resilient to bad inputs:
Resetting the page on every filter/sort change (or forgetting to).

Symptom A: User filters by "widget" on page 5 becomes they see page 5 of widget results, which is often empty.

Symptom B: User is on page 3, changes sort becomes they correctly land on page 1 but the URL briefly flashes the old page.

Fix: Any time a filter or sort changes, reset page to in the same navigation call:
Accessing context.queryClient but the router wasn't given context.

Symptom: (or context is undefined).

Why: The router's context option was not set when calling createRouter, or the root route doesn't use createRootRouteWithContext.

Fix: Ensure the chain is complete:
in the root route.
when creating the router.
Access via context.queryClient (not useQueryClient) inside loader functions, hooks are not available there.
Using defaultPreloadStaleTime without understanding its interaction with staleTime.

Symptom: Prefetching on hover always triggers a network request, defeating its purpose.

Why: defaultPreloadStaleTime on the router defaults to in some versions, meaning preloaded data is considered stale immediately. If set higher than the query's own staleTime, it can suppress refetches you actually want.

Fix: Set on the router and let each queryOptions factory declare its own staleTime. The router defers to the query's staleness judgment:

Terms used.

validateSearch
A route option that intercepts the raw URL search string and runs it through a validator before exposing it anywhere. Returns a typed, validated object. Invalid inputs can be rejected or coerced to defaults depending on your schema.

zodValidator
An adapter function from that wraps a Zod schema into the shape TanStack Router's validateSearch expects, threading Zod's input and output types into the route's type system.

A utility from that makes a schema resilient: if validation fails (the value is absent or invalid), it substitutes the given default instead of throwing. Combine with to handle both absent and invalid cases.

loaderDeps
A route option declaring which parts of the route's state (path params, search params, context) the loader depends on. The router re runs the loader when these deps change. The extracted deps are passed to loader as a stable deps argument.

loader
An async function attached to a route that runs before the route's component renders. Receives path params, search deps, and the router context. Used to ensure data is in the cache before render.

ensureQueryData
A QueryClient method that returns cached data if fresh, or fetches and caches it if not. Unlike prefetchQuery, it resolves to the actual data, making it suitable for awaiting in loaders.

createRootRouteWithContext
A factory that creates the root route with a typed context shape. Anything placed in the router's context option becomes available in every route's loader and beforeLoad function.

Structural sharing
The router's optimization that re uses previous object references for search params that haven't changed in value, preventing spurious re renders in components that read from useSearch.

Intent based prefetching
A router setting that fires route loaders when the user hovers or focuses a link, rather than waiting for a click. Combined with ensureQueryData, this means navigations are typically instant because the cache is warm by click time.

A hook generated from the route definition that returns the current route's validated, typed search params. Equivalent to but with zero boilerplate.

useNavigate
A hook for imperative navigation. The search option accepts either a new search object or an updater function, enabling surgical, type safe writes to individual search params without clobbering others.

Going deeper.

This lesson treated the route loader as a data priming tool and the URL as a state container. The next rung operates at the table layer: L09, TanStack Table: Headless Row Models and Virtualization shows you how to hand the validated search params you're now managing into TanStack Table's state and onStateChange props, choosing between client side row models (all data in memory, Table handles sorting/filtering) and server side row models (you own the fetch, Table owns the UI). Once you know how to compose a table feature by feature, sorting, filtering, pagination, selection, column sizing, and how to virtualize rows for datasets too large to render all at once, you'll have the full data table stack: typed URL state becomes loader becomes cache becomes table model becomes virtualized rows.

What to study next, Search Params guide: read the section on search middleware (retainSearchParams, stripSearchParams) for preserving global params across route changes., External Data Loading guide: covers SSR with dehydrate/hydrate for passing the warm Query cache from server to client., Data Loading guide: covers pendingComponent, errorComponent, and notFoundComponent for handling loader states declaratively.
TkDodo's blog post Context Inheritance in TanStack Router: explains how to compose and narrow context across nested routes.
source: minimal source worth reading to understand how fallback works under the hood.


Part 13. Tanstack Table Headless With Row Models And Virtualization.

TanStack Table: Headless Row Models and Virtualization.
Own the markup, lease the logic: compose a data grid feature by feature by opting into row models, then keep 50 000 rows smooth with TanStack Virtual.

Tier: Advanced Lesson handle: Build a data grid with sortable, filterable, paginated columns wired to URL state from rung 8, then switch it to manual server side mode and virtualize a 50k row variant with TanStack Virtual.

Intuition.

Picture the difference between buying a kitchen appliance and hiring a sous chef.

A kitchen appliance (a traditional table component like AG Grid Community or a simple ) ships with a fixed chassis. The knobs are where the manufacturer put them. You can change the colour of the knobs, maybe swap a blade, but the housing is not yours. When the appliance does not do quite what you need, you fight it.

TanStack Table is the sous chef. They handle the knife work, sorting, filtering, pagination, grouping, column pinning, row selection, but you decide what the kitchen looks like. You own every, every, every. The sous chef hands you a tray of prepared ingredients in exactly the right order; you plate them however you like.

The sous chef analogy extends further: you can tell them to ignore certain prep steps. "Don't pre sort the vegetables, the restaurant is supplying them pre sorted from the farm." That's the flags for server side mode. The table instance stops doing client side work for those features and instead calls your state handlers so you can fire a server request.

TanStack Virtual then layers on top as a separate sous chef for rendering. Its one job: when you have ten thousand rows on the tray, only bring the ones that fit on the counter (the viewport) into the kitchen at any moment.

What's actually happening.

The table instance.

useReactTable returns a table instance, a stable object that holds all derived state and all the row/column/header accessors you need to render. You configure it once with and then pull everything out of the instance to build your markup.

Nothing renders from this call. It returns data structures. Your JSX loops over, etc.

Column definitions.

Column definitions are plain objects (or the result of the columnHelper factory). The two accessor forms are, reads row.firstName from your data object., arbitrary derivation for nested or computed values.

Both accept header (string or render function) and cell (render function). You can also add enableSorting, enableColumnFilter, size, and more per column.

The row model pipeline.

Row models are opt in processing stages. You opt in by importing a factory and calling it inside useReactTable. The pipeline runs left to right:

Each stage produces a new array of rows. Calling returns the last stage that was registered. If you registered getPaginationRowModel, you get back only the rows for the current page, already filtered and sorted. If you only registered getCoreRowModel, you get back all rows, unprocessed.

This is why the import list in your table file is a direct map of which features you are paying for. No import, no work, no bundle cost.

Every stage is opt in; the pipeline always runs core becomes filter becomes sort becomes paginate in that order, skipping any stage you never registered.

Controlled state and onXxxChange.

TanStack Table follows the same controlled/uncontrolled pattern as React inputs. If you pass state.sorting, the table uses it. If you also pass onSortingChange, the table calls it when the user clicks a column header. You close the loop by wiring the handler to a useState (client side) or a URL search param setter (as you built in rung 8).

For URL state from rung 8, setSorting becomes a function that serializes the new state into a search param and calls navigate.

flags for server side mode.

When the server owns sorting/filtering/pagination, you pass:

With these flags set, the table skips running the corresponding row models on your client data. Instead, onSortingChange / onColumnFiltersChange / onPaginationChange fire as usual, but the expectation is that you use those new state values to re fetch from the server and pass the pre sorted, pre filtered results back as data. The table trusts that data is already correct and just renders it.

flexRender.

is a tiny utility that handles the two forms a header/cell definition can take: a plain string, or a React component/function. Without it you would need to branch yourself. With it, both work:

TanStack Virtual, useVirtualizer.

is a completely separate package from. It knows nothing about table concepts; it only knows about a scrollable container and a list of items with sizes.

Key derived values, the total pixel height of all items combined. Set this as the height of your inner container so the scrollbar is the right size., only the items currently visible (plus overscan). Each has index, start (px offset from top), and size.

For fixed height rows, estimateSize is all you need. For dynamic row heights, pass measureElement, the virtualizer calls it after mounting each item to measure the real DOM height and correct its layout.

The workflow (copy this).

Goal: a sortable, filterable, paginated employee table wired to URL search params, with a second mode that virtualizes 50 000 rows.

Step 1, Install.

Step 2, Column definitions.

Create columns.ts. Use for full type safety. Define accessorKey for flat fields, accessorFn for nested/computed ones. Add a cell renderer for any formatted column (currency, date, badge).

Step 3, Controlled state from URL (rung 8 integration).

Pull sorting, column filters, and pagination out of search params via your TanStack Router useSearch hook. Write setters that call. Pass these to onSortingChange / onColumnFiltersChange / onPaginationChange.

Step 4, Call useReactTable and build markup.

Register exactly the row models you need. Loop for, for. Use flexRender everywhere a column def can be either a string or a component.

Step 5, Pagination controls.

Expose.

Step 6, Flip to server side mode.

Add manualSorting, manualFiltering, and pageCount. In your TanStack Query useQuery, include sorting, columnFilters, and pagination from URL state in the query key. The URL change triggers a re fetch automatically.

Step 7, Virtualize.

Wrap the content. Give the scroll container a fixed height and. Inside, render one absolutely positioned container at getTotalSize height. Map over getVirtualItems, absolutely positioning each row at virtualRow.start.

Produce the artifact.

Below is a complete, working skeleton. Fill in the blanks marked.

columns.ts.

EmployeeTable.tsx, client side mode.

EmployeeTableServer.tsx, server side mode with URL state.

EmployeeTableVirtual.tsx, virtualized 50k row variant.

Pitfalls.
Forgetting to import a row model and wondering why sorting does nothing.

Mistake: You set onSortingChange and see sorting state update in React DevTools, but the rows never reorder.

Fix: Make sure is in your useReactTable config. The table only sorts if the row model is registered. Sorting state changing without the row model is silent, no error, no warning.
Using flags with client side row models.

Mistake: You pass but also include getSortedRowModel. The table skips its client sort, but the model is still imported. Confusing and wasteful.

Fix: When you go manual, remove the corresponding row model import. In server side mode you need only getCoreRowModel. The others add bundle weight and will never be called.
Forgetting pageCount in manual pagination mode.

Mistake: is set, but pageCount is omitted. returns and your pagination controls show "Page 1 of 1".

Fix: Always pass (the sentinel tells TanStack Table the count is unknown, which you should handle in your UI, e.g., hiding the "last page" control). Once the server responds with a real count, update it.
Virtualizer scroll container has no fixed height.

Mistake: You set the parentRef on a with no explicit height. The div expands to match its content, so it never actually scrolls, the whole page scrolls instead.

Fix: Always give the scroll container a fixed height (or a with ). is fine to start. The inner div at getTotalSize height creates the scroll range.
Mismatching estimateSize and actual CSS row height.

Mistake: You pass but your CSS gives rows, making actual rows 48px tall. Items pile up or leave gaps.

Fix: For fixed height rows, match estimateSize exactly to your rendered row height. For rows that genuinely vary, use measureElement so the virtualizer measures real DOM heights after mount and corrects its layout. Note that dynamic measurement has a brief layout flash on first render, it's a trade off against the complexity of knowing heights in advance.
Sorting a virtualized table resorts all 50k rows, then virtualizer re measures.

Mistake: After sorting, all 50k rows are in a new order, the virtualizer remounts visible items, and you see a flicker or stale positions.

Fix: This is expected and unavoidable for client side sort of large datasets. The solution is to switch to server side sort  for datasets that large, request pre sorted data from the server and only virtualize the result. Client side sort + virtualization is fine for datasets up to a few thousand rows; beyond that, server side mode is the right architecture.
Calling flexRender without getContext.

Mistake, you hand construct the context and miss fields.

Fix: Always use and. These return a typed, complete context object that includes table, column, row, cell, getValue, renderValue, and more. Constructing it manually means missing some and getting runtime errors when a cell renderer tries to access row.original.
Putting inside the virtual scroll container.

Mistake: The entire including headers is inside the scrollable, so headers scroll away when the user scrolls down.

Fix: Split the table into two: a static containing only above the scroll container, and a second (or equivalent structure) inside the scroll container for. You must manually match column widths, use / with table.setColumnSizing to keep them aligned. Alternatively, use CSS on if you can tolerate the stacking context constraints that brings.

Terms used.

table instance, the object returned by useReactTable. Holds all derived state and exposes methods for rendering headers, rows, and controls.

column definition (columnDef), a plain object that describes one column: how to read its value (accessorKey / accessorFn), how to render its header and cells, and which features are enabled.

accessorKey, a string that tells the column how to read values from each row object.

accessorFn, a function for derived or nested values that cannot be expressed as a simple key path.

createColumnHelper, a generic factory that lets TypeScript infer your row type for all columns in one call, eliminating repetitive type annotations.

row model, a processing stage that transforms the full array of rows. Each model (core, filtered, sorted, paginated) is opt in and runs in a fixed pipeline order.

getCoreRowModel, the mandatory base model; returns all rows in their original order with no processing.

getSortedRowModel, opt in model that sorts rows according to state.sorting.

getFilteredRowModel, opt in model that filters rows according to state.columnFilters.

getPaginationRowModel, opt in model that slices rows to the current page according to state.pagination.

flexRender, a utility that accepts either a string or a React component/function and renders it safely, used for column headers and cells.

SortingState. Each entry names a column and its direction.

ColumnFiltersState. Each entry names a column and its current filter value.

PaginationState.

flags, manualSorting, manualFiltering, manualPagination. When true, the table skips running the corresponding row model and trusts that the incoming data prop is already processed.

pageCount, required when. The total number of pages the server reports.

useVirtualizer, the core hook from. Accepts a count, a scroll element getter, and an estimateSize function. Returns a virtualizer object.

getTotalSize, virtualizer method that returns the total pixel height of all items. Used to size the inner scroll container so the scrollbar is accurate.

getVirtualItems, virtualizer method that returns only the items currently in (or near) the viewport. Each item has index, start (px from top), and size.

estimateSize, a function that returns the expected pixel height of each item. For fixed height rows, return a constant. For variable heights, this is an initial estimate; measureElement corrects it.

overscan, the number of extra items rendered above and below the visible area, acting as a buffer against fast scrolling.

measureElement, an optional virtualizer option that receives a DOM element and returns its measured height. Enables accurate layout for variable height rows.

Going deeper.

TanStack Table guides to read next: the official Grouping, Expanding, and Column Pinning guides, each adds one more opt in row model or column model and follows the same pattern you've now internalized.

TanStack Virtual examples to study: the dynamic example in the official docs demonstrates measureElement with a ref callback on each row. The example combines useInfiniteQuery with useVirtualizer, a natural synthesis of rungs 6, 8, and 9.

Bridge to rung 10: You now own three composable systems, Query, Router, and Table, each wired to the same URL state and the same cache. Rung 10 zooms out to ask: how do you architect these together as a coherent system? That means a single typed source of query definitions, explicit invalidation contracts, a deliberate loading strategy that spans router loaders and the Query cache, and a coherent SSR hydration story. The headless, composed stack is not a pile of hooks, it is a designed architecture, and rung 10 shows you how to see it as one.


Part 14. Architecting The Composed Tanstack App.

Architecting the Composed TanStack App.
The stack is an architecture: query key factories, invalidation contracts, deliberate data loading policies, and a coherent SSR story make the headless stack a system, not a pile of hooks.

Tier: Master Lesson handle: Author an architecture decision record for a real app, a query key factory + queryOptions module, an invalidation map per mutation, a router loader/Query data loading policy, and a server rendering/hydration plan, then defend each tradeoff.

Intuition.

Think of a large city's water system. Water enters at a treatment plant (the server), travels through a hierarchy of mains and branches to individual taps (components), and gets re routed any time a main breaks or a neighborhood expands. Nobody runs a new pipe every time they want a drink. The city has a plan: where water comes from, how it moves, when it gets refreshed, and what happens when a section goes offline.

Most applications start with kitchen sink data fetching: a useEffect here, a fetch there, a Context passed down three layers. The moment you reach for TanStack Query, Router, and Table simultaneously, you have enough power to replicate the city's water main chaos at a higher level of abstraction, hundreds of query keys with no naming convention, invalidation calls scattered across feature folders, loaders that re fetch what the cache already has, and a server rendering story assembled from blog posts read on different days.

The goal of this lesson is to give you the plan. Not a framework on top of a framework, but a set of deliberate, documented decisions that fit on a single page of an architecture decision record (ADR): how queries are named, how mutations tell the cache what changed, how the router and the cache divide the job of loading data, and how the server hands a pre filled cache to the client without waterfalls or double fetches.

By the end you will be able to draw those four decisions on a whiteboard and defend every tradeoff to a senior engineer who has never heard of TanStack.

What's actually happening.
The queryOptions catalog, one source of truth for the cache.

In TanStack Query v5, queryOptions is a helper that bundles queryKey, queryFn, and any default options (staleTime, gcTime, retry, select) into a single typed object:

That object can be passed directly to useQuery, useSuspenseQuery, queryClient.prefetchQuery, queryClient.ensureQueryData, queryClient.getQueryData, and queryClient.setQueryData. Because the type of the data is inferred from queryFn and propagated through every call site, you get end to end TypeScript inference with no manual generics.

The architectural move is to collect all of these definitions into a single module, a queryOptions catalog, rather than co locating them with components. When every feature imports from, the keys are never duplicated and the types never drift.

A catalog file for a tasks feature looks like this:

The private keys object establishes the hierarchy. The public taskQueries object exposes typed option bundles. Consumers never write a raw key string.
Invalidation contracts, explicit, not emergent.

When a mutation succeeds, something in the cache is stale. The naive approach is to invalidate everything. That works but it becomes a maintenance trap because no one knows which mutations cause which invalidations without reading each onSuccess handler.

The architectural move is to make invalidation explicit and co located with the mutation definition, forming a contract: "this mutation, when it succeeds, invalidates exactly these cache regions."

The key insight: prefix matching means invalidates every list variant (every filter combination) without touching the detail cache. Knowing that is not enough, you have to write it down as a comment or in a decision log so the next developer does not break it.

A concise invalidation map in your ADR documents this:

This table is the contract. It belongs in as a JSDoc comment or in your ADR, not reconstructed by reading code.
Data loading policy, the router and the cache have different jobs.

By lesson 8 you learned that router loaders and Query's useQuery both fetch data. The architectural question is: who fetches what, and when?

The two extremes:
Fetch on render: components call useQuery directly. Data is fetched only when the component mounts. Fast to write, but creates a waterfall: the parent renders, the child mounts, then the child fetches.
Loader prefetch: the router loader fetches everything a route needs before the component tree renders. No waterfall, but the loader must know about every query a subtree might need.

TanStack Router and Query together support a middle path called render as you fetch, enabled by ensureQueryData:

ensureQueryData checks the cache first. If the data is fresh, it returns immediately, no network call. If the data is missing or stale, it fetches and populates the cache before the component renders. This is the critical difference from prefetchQuery: ensureQueryData respects staleTime (returns cached data if it is still fresh) while prefetchQuery by default ignores stale data and always refetches. If you want to always force populate the cache in a loader regardless of freshness, pass or explicitly.

The loading policy ADR decision is:
For every navigable route, the loader ensures critical above the fold data via ensureQueryData. Components may call useQuery for subordinate data (pagination, secondary panels) that need not block the route transition.

This policy eliminates the waterfall for primary data while keeping component level fetching available for secondary data that would complicate the loader.
SSR and hydration, one cache, two runtimes.

In a server rendered application (Next.js App Router or TanStack Start), the server executes queries, fills a QueryClient, and serializes its state into HTML. The client deserializes that state and resumes from it without re fetching.

The mechanism is dehydrate (server) and HydrationBoundary (client):

Server (Next.js App Router pattern):

Client component:

HydrationBoundary merges the server filled cache into the client's QueryClient by update timestamp, if the client already has newer data (from a previous navigation), it wins.

TanStack Start pattern:

TanStack Start adds server functions and isomorphic loaders that run on the server for the initial page load and on the client for subsequent navigations. The recommended pattern there is to use the router's context to pass a shared QueryClient to every loader, call in loaders, and let the Start framework handle dehydration/hydration automatically via the integration with. Check the current TanStack Start docs for the exact routerWithQueryClient setup and any streaming specific flags, as this integration was still maturing as of mid 2026.

Streaming: If you return a promise from a loader without await ing it, TanStack Start will stream that data to the client after the initial HTML flush. This keeps time to first byte fast for above the fold content while lower priority data streams in. Queries participating in streaming via useSuspenseQuery will show their Suspense fallbacks until the streamed data arrives.
The headless philosophy as a system principle.

Every lesson in this series has used the word "headless" to mean "behavior without markup." At the architecture level, headless means something broader: TanStack ships contracts, not implementations. The cache contract says: give me a key and a function, and I will manage lifetime. The router contract says: give me a path and a loader, and I will manage navigation. The table contract says: give me data and row models, and I will manage sorting, filtering, pagination.

This is a system design principle, not a styling preference. It means:
You own the shape of your data layer (queryOptions catalog).
You own the invalidation rules (mutation files + ADR table).
You own the data loading policy (loader vs. component vs. stream).
TanStack enforces the mechanics so you cannot accidentally forget to refetch or double fetch.

The composed TanStack app is an architecture because every one of these choices is made once, documented, and enforced through code structure, not rediscovered per feature.

The workflow (copy this).

Use this sequence when bootstrapping a new app or auditing an existing one.

Step 1, Create the queryOptions catalog.
Make a first class module. One file per domain (tasks.ts, users.ts, projects.ts). Each file exports a object whose methods return bundles. Put the private key factory inside the same file; do not export the keys themselves.

Step 2, Write the invalidation map before writing mutations.
Before coding useCreateTask, write the table:

Then implement each mutation so its onSuccess matches the table. Review the table in code review as carefully as you review the mutation logic.

Step 3, Define the loading policy.
Decide per route: does this route's loader call ensureQueryData for critical data? Which queries are deferred to components? Write this in a comment at the top of each route file:

Step 4, Wire SSR/hydration once, reuse everywhere.
In Next.js: create a makeQueryClient utility that configures defaults. In each async Server Component, call prefetchQuery with the same options object your client component will use (because it comes from taskQueries, they are identical). Wrap with HydrationBoundary. In TanStack Start: set up routerWithQueryClient once in your router definition; loaders receive the client through context.

Step 5, Validate with the Devtools before shipping.
Open TanStack Query Devtools after a page load and check:
Are queries pre populated (no loading spinner on first render)?
Do mutations produce exactly the invalidations you documented?
Are there unexpected extra fetches (a sign of a key mismatch between server prefetch and client query)?

Step 6, Set bundle and performance budgets.
and are each in the tens of kilobytes gzipped (check current bundle sizes on Bundlephobia). Table adds separately. Code split route bundles so only the route's component and its queryOptions slice load on demand. Use React.lazy or the router's built in lazyRouteComponent to keep per route bundles small.

Produce the artifact.

Author an Architecture Decision Record for a task management application. Fill in every section.

tsx
const queryClient = new QueryClient
await queryClient.prefetchQuery(taskQueries.list( status: 'open' ))
return

tsx
// Same queryOptions key becomes no second fetch on mount
const data = useSuspenseQuery(taskQueries.list( status: 'open' ))

Pitfalls.

Pitfall 1, Per request QueryClient leaking between SSR requests.
If you create a single QueryClient singleton on the server and reuse it across requests, one user's data bleeds into another's response. Always instantiate a new QueryClient per request inside the Server Component or loader. Use a factory function like makeQueryClient that applies your global defaults.

Pitfall 2, Key mismatch between server prefetch and client query.
The server prefetches with key but the client component calls useQuery with key. The client finds nothing in the cache and fetches again. Fix: both sides must use the identical call from the catalog. The catalog is the single source of truth precisely to prevent this.

Pitfall 3, Using prefetchQuery in loaders when you want cache first behavior.
prefetchQuery refetches even if the cache is fresh. On back navigation, every route transition triggers a network call. Use ensureQueryData in loaders unless you explicitly need forced freshness (e.g., a dashboard route that must always show live data).

Pitfall 4, Broad invalidation causing UI flicker.
Invalidating (the root) on every mutation refetches detail views the user never changed. Use the narrowest key prefix that is correct. If you updated one task, invalidate, not the list, unless the list displays computed values that depend on that task.

Pitfall 5, Optimistic updates + invalidation race.
If you apply an optimistic update to the cache and then immediately invalidate on onSuccess, the refetch can overwrite the optimistic state before the server response arrives. Pattern: apply the optimistic value in onMutate, cancel in flight queries, roll back in onError, and in onSuccess let invalidateQueries trigger a background refetch that eventually overwrites the optimistic value with ground truth. (This was covered in depth in lesson 5.)

Pitfall 6, Forgetting shouldDehydrateQuery for private data.
dehydrate serializes the entire cache to HTML by default. If the cache contains a query with sensitive user data that should not be embedded in a page served to a CDN, pass shouldDehydrateQuery to filter it:

Pitfall 7, Letting invalidation contracts drift from the invalidation map.
A developer adds a bulkDeleteTasks mutation and forgets to update the ADR table. Six months later, a bug report: the list does not refresh after bulk delete. Fix: treat the invalidation map as a code artifact, not documentation. Add an integration test that calls bulkDeleteTasks, then asserts that the list query's dataUpdatedAt advanced (i.e., it was refetched).

Pitfall 8, Not code splitting the queryOptions catalog.
If you import the entire barrel from every route, every route bundle includes every query definition. Split the catalog by domain and import only what each route needs.

Terms used.

queryOptions catalog
A module (one file per domain) that exports typed bundles keyed by domain and operation. Acts as the single source of truth for cache keys, query functions, and query defaults.

query key factory
A private object inside each catalog file whose methods return const typed key arrays in a deliberate hierarchy. Keys are never written as raw strings outside this factory.

invalidation contract
An explicit, documented mapping from mutation to the set of cache regions it invalidates (and optionally seeds). Lives co located with mutation definitions, not scattered in components.

invalidation map
The tabular form of invalidation contracts: mutation name becomes keys invalidated becomes keys seeded. Suitable for inclusion in an ADR or as a JSDoc block.

ensureQueryData
A QueryClient method that returns cached data immediately if fresh (respects staleTime) or fetches and populates the cache if stale/absent. Preferred over prefetchQuery in loaders that should be cache first on back navigation.

prefetchQuery
A QueryClient method that fetches and populates the cache unconditionally (subject to staleTime at the call site if you pass it explicitly). Does not throw on error; swallows failures silently.

dehydrate
A function that serializes the current state of a QueryClient's cache into a plain object (the "dehydrated state") suitable for embedding in HTML or passing as JSON.

HydrationBoundary
A React component (renamed from Hydrate in v5) that accepts a dehydrated state and merges it into the QueryClient provided by the nearest QueryClientProvider. Merges by update timestamp, newer data wins.

per request QueryClient
A QueryClient instance created fresh for every SSR request, never shared across concurrent server requests. Required to prevent cache leakage between users.

render as you fetch
A data loading pattern in which data fetching is initiated before the component tree renders (in a loader or route transition) so that the component renders with data already in the cache. Eliminates the fetch on render waterfall.

streaming SSR
A server rendering technique that sends HTML to the client incrementally. In TanStack Start, returning an unawaited promise from a loader starts a query on the server and streams the result to the client, allowing above the fold content to arrive before lower priority data.

loading policy
A per route decision documenting which queries the loader ensures (blocking), which are deferred to components, and whether streaming is used. Written as a comment at the top of each route file.

ADR (Architecture Decision Record)
A short document capturing a significant architectural choice, its context, rationale, and consequences. Used here to make data layer decisions explicit and reviewable.

shouldDehydrateQuery
An option passed to dehydrate allowing you to filter which queries are serialized into the HTML. Used to exclude sensitive or user private data from server rendered output.

Going deeper.

What to study next:
TanStack Start server functions: read the official TanStack Start docs for the current API around createServerFn, isomorphic loaders, and the routerWithQueryClient integration, the exact wiring was still being finalized as of mid 2026 and the docs are the canonical source.
Testing the cache: use with a real QueryClient (not mocked) to assert cache state after mutations. The TanStack Query testing guide shows the wrapper pattern. Testing invalidation contracts this way catches drift between the ADR table and the implementation.
Error, retry, and offline strategy: QueryClient global defaults (retry, retryDelay, networkMode) set your application's resilience posture once. keeps queries in a paused state when offline rather than immediately failing, relevant for PWAs.
Bundle budgets: run or Vite's after each major feature. Each route's chunk should include only its own queryOptions slice; barrel imports from are the most common cause of chunk bloat.

Bridge to the complete picture:
You have now traveled the full arc of the TanStack stack, from "why does server state need its own library" in lesson 1 to "how do you make the whole system coherent" here. The headless philosophy means every piece, Query's cache, Router's URL, Table's row models, enforces its own contract and stays out of your way otherwise. An architecture built on that foundation is auditable, testable, and safe to grow, because the rules are written down and the tools enforce the mechanics. The only thing left is to build something real.


Part 15. Debug.

TanStack: Debugging at Staff Level.
A playbook for when a headless data fetching, routing, and table stack goes wrong, the failure taxonomy, the first fifteen minutes triage, and how to corner the classic nightmare bugs whose cause is never where the symptom appears.

The defining difficulty of debugging TanStack is that the bug and its symptom live in different layers, and the failing state is invisible. A user sees "stale data." The cause is a partial key mismatch three files away in a mutation callback. A user sees "the wrong rows." The cause is a search param that serialized as a string. The render is correct, the network is correct, and the app is still wrong, because the fault is in the cache's model of freshness or the URL's model of state, neither of which you can see without deliberately making them legible. This playbook is organized around that reality: diagnose the layer where the symptom is described before you chase the layer where you suspect the cause.

How this layer fails.

TanStack apps fail in a small number of characteristic shapes. Recognizing the shape is 80% of the diagnosis.
Query key instability. Two logically identical queries produce two different serialized keys, an object with a different property order, an undefined that's present in one key and absent in the other, a non primitive (a Date, a fresh array) rebuilt every render. Symptom: the cache "doesn't work", constant refetches, no cache hits, duplicate entries. This is the single most common TanStack bug.
Invalidation gaps and over invalidation. A mutation's invalidateQueries filter is too narrow and misses the entries that should refetch (stale data persists after a save), or too broad and nukes half the cache (refetch storms, jank). The partial key matching that makes invalidation powerful is exactly what makes it easy to get subtly wrong.
The optimistic update race. An optimistic setQueryData patch is applied, then a background refetch that was already in flight lands with the old server value and silently reverts the patch, because cancelQueries was never called. The UI flickers correct, then wrong. Intermittent by nature.
Fetch waterfalls. Requests that should run in parallel instead run in sequence, a component fetches, then a child fetches based on the parent's data, then a grandchild fetches. Or a loader and a component fetch the same data twice. Symptom: slow navigation that's fast on localhost and painful in production.
Loader vs component double fetch. A route loader calls ensureQueryData with one options object and the component calls useQuery with a slightly different key. They don't share a cache entry, so the data is fetched twice and the loader's whole point, instant, cached navigation, is defeated.
Search param corruption. validateSearch and the URL disagree, or a param survives a navigation it shouldn't have, or a filter serializes to the wrong type. The URL is the source of truth, so the whole downstream, loader, query, table, faithfully processes wrong input.
Table row model pipeline faults. Rows go missing or sort wrong because a stage is missing, or because manualSorting/manualFiltering is set (or not set) inconsistently with where the sorting actually happens, client side sorting silently applied on top of server sorted data, or server params never sent because the table thinks it's in client mode.
Re render storms. Unstable select functions, controlled table state updating on every keystroke, or query keys rebuilt inline cause components to re render far more than the data changes warrant. The data is right; the app is just slow.
Hydration mismatches. SSR dehydrate/HydrationBoundary state doesn't match what the client QueryClient produces on first render, causing a hydration warning and, sometimes, a flash of refetch that defeats the point of server rendering.

The triage sequence.

The first fifteen minutes decide whether you find the bug or thrash. The order below is deliberate, and the ordering principle is: verify the inputs before the machine, and verify the cheapest to check layer first.
Reproduce, then read the URL. In a TanStack app the URL is application state. Before anything else, confirm the exact URL and its search params in Router Devtools. A shocking fraction of "data is wrong" reports are "the URL is wrong, and the data is faithfully correct for that wrong URL." You check this first because it's the input to everything downstream and it takes ten seconds.
Open React Query Devtools and find the entry. Locate the cache entry behind the broken UI. Read three things in order: does the entry exist (or is there a near duplicate with a subtly different key, the key instability tell)? What is its status (stale but should be fresh points at a missed invalidation)? What is its observer count (zero means the component you're looking at isn't reading this entry at all)? These three reads eliminate whole failure classes in under a minute.
Check whether the symptom is data or render. If the cache entry holds the correct value but the screen shows the wrong thing, this is a render/subscription problem, not a data problem, go to the Profiler. If the entry holds the wrong value, stay in the cache layer. This fork is the most important branch in the whole sequence, because it decides which half of the toolset you use for the rest of the investigation.
Only now, look at the network. With a cache hypothesis formed, open the Network panel to confirm or kill it: did a request actually fire, in what order, and did the cache save the round trips you expected? You come here fourth, not first, because the network shows symptoms without causes, a request tells you that it fetched, never why.

Why this order. Each step is cheaper and more upstream than the last. The URL is the input; the cache is the machine; the render is the output; the network is the physical evidence. Debugging from output back toward input, starting at the network or the render, means repeatedly discovering that the thing you're staring at is correctly processing bad input from a layer you haven't looked at yet.

Localizing the fault.

The search space in a TanStack bug is "which layer, which key, which pipeline stage." Cut it in half with these bisections:
Bisect by layer: is the cache entry right? This is the master cut. Read the entry's value in Devtools. Correct value + wrong screen becomes the fault is downstream of the cache (render, subscription, selector). Wrong value becomes the fault is at or upstream of the cache (queryFn, key, invalidation, or the URL feeding it). One glance halves the problem.
Bisect the fetch chain: loader or component? For a double fetch or waterfall, the question is whether the redundant request comes from the route loader or the component. Temporarily disable the component's query and navigate: if the data still loads, the loader owns it and the component's query was the duplicate; if it goes missing, the component owns it. Now you know which side to align.
Bisect the row model pipeline. When a table shows wrong rows, walk the pipeline stages in the console: inspect the row model before sorting versus after. Rows already missing pre sort becomes a filter or data source bug. Rows present pre sort but wrong post sort becomes a sorting/pagination or manual mode bug. The pipeline's fixed order (core becomes filter becomes sort becomes paginate) gives you a natural sequence of checkpoints.
Bisect the key: freeze it and see. For suspected key instability, temporarily hard code the query key to a constant literal. If the cache suddenly starts hitting and the refetch storm stops, your dynamic key was unstable, now diff the constructed key against the literal to find the offending member.
Bisect time: does it happen on first load or only after an interaction? First load only points at SSR/hydration or loader wiring. Only after mutation points at invalidation or optimistic update logic. Only after navigation points at search params or loader caching. When it happens names the subsystem.

The hard bugs.

These are the ones that eat afternoons. Each has a characteristic tell and a way to corner it.
The optimistic update revert race. The nightmare: a toggle flips instantly, then flips back a second later, but only sometimes. What's happening is a background refetch that was already in flight when you applied your optimistic setQueryData, it lands with the pre mutation server value and overwrites your patch. It's intermittent because it depends on the refetch's timing relative to the mutation. Corner it: reproduce deterministically using the console probe, fire a refetch, then apply the optimistic patch a beat later, and watch the stale response win. The fix is the rung 5 discipline: cancelQueries in onMutate before snapshotting and patching, so no in flight refetch survives to clobber you. If you can't reproduce it, you haven't found it, this bug lies dormant until the network is slow enough.
Query key instability from a non serializable member. The nightmare: the cache appears totally broken, no hits, constant fetches, Devtools full of near duplicate entries. The cause is usually a key member that isn't a stable primitive: a, a filter object rebuilt inline every render, an array from that's referentially new each time. Corner it: put the two near duplicate entries side by side in Devtools and diff their serialized keys character by character. The difference is the unstable member. Then move it out of the render path, construct it once, or reduce it to a primitive the key can serialize stably.
The loader/component double fetch. The nightmare: navigation is slower than it should be, and the Network panel shows the same endpoint hit twice per page load. Loader and component each fetch because their keys differ by a hair. Corner it: this is why the query key factory + shared queryOptions object exists. Make the loader's ensureQueryData and the component's useQuery reference the identical options object. If they already claim to, log both keys and diff them, the mismatch is real even when the code looks symmetric.
The heisenbug that vanishes in the Profiler. The nightmare: a render or timing bug that disappears the moment you try to observe it, because the Profiler or a console.log changes timing enough to hide the race. Common with fast successive mutations or focus triggered refetches. Corner it: stop trying to catch it live. Reproduce it deterministically in the console by staging the exact sequence by hand (mutate, then force the competing refetch). A race you can trigger on demand is no longer a heisenbug.
The prod only waterfall. The nightmare: buttery smooth on localhost, a visible loading staircase in production. Localhost returns every request in single digit milliseconds, so sequential fetches look parallel. Corner it: throttle the Network panel to a slow profile and re run the navigation. The staircase shape appears immediately and names every request that should have been parallel or cached. Then hoist the sequential fetches into a loader (parallel) or prefetch on intent.
The hydration flash. The nightmare: server rendered content appears, then flickers as the client refetches data it was just handed. The dehydrated cache state and the client's first render query config don't line up, often a staleTime of making the hydrated data instantly stale and eligible for immediate refetch. Corner it: confirm the client QueryClient uses the same query options (including staleTime) as the server, so the hydrated entry is considered fresh on arrival and no refetch fires on mount.

False trails.

These symptoms reliably point people at the wrong cause. Knowing them saves you from confidently debugging the innocent layer.
"The data is stale, so the cache is broken." Almost never. Stale data after a save is an invalidation problem, the mutation's key filter didn't match the entry, not a cache integrity problem. The cache is working perfectly; it's holding old data because nothing told it to refetch. Chase the mutation callback, not the cache.
"It refetches constantly, so staleTime is misconfigured." Sometimes, but more often it's key instability, every render produces a new key, so from the cache's view it's a brand new query with no prior entry to be fresh. Check for duplicate entries in Devtools before you touch staleTime.
"The wrong data loaded, so the query is wrong." Check the URL first. In a URL as state app the query is often faithfully correct for a wrong search param. Debugging the query when the input is corrupt wastes the whole session.
"It's slow, so the network is slow." Usually it's re renders, not requests. A grid that janks on scroll or an input that lags on keystroke is a Profiler problem nine times out of ten. Rule out render storms before you blame the API.
"The table sort is broken." Check manualSorting first. If it's on, the table expects the server to sort and only renders what it's given, a "broken sort" is really "server sort params never sent." If it's off but you're in a server paginated grid, the table is client sorting only the current page, which looks broken across pages. The bug is usually the mode flag, not the sort logic.
"Prefetch isn't working, it still shows a loading state." Confirm the prefetch and the consuming query share an identical key. A prefetch under one key and a useQuery under a slightly different key populate different entries; the prefetch "worked" and simply warmed the wrong address.

When to stop debugging.

Staff level judgment is knowing when understanding the bug is no longer the priority, when the right move is to stabilize now and root cause later, with the evidence preserved.

Mitigate first when the blast radius is widening and you have a lever. If an optimistic update race or an invalidation gap is corrupting what users see, and the offending feature can be rolled back or the aggressive refetch/optimistic behavior disabled with a flag, do that before you finish the diagnosis. A reverting toggle or stale balance shown to real users is worse than the temporary loss of an optimization. The headless stack usually gives you a clean lever: disable the optimistic path and fall back to fetch on settle, raise a staleTime to stop a refetch storm, or revert the route/loader change that introduced the double fetch.

Roll back first when the fault arrived with a deploy. If the bug is new since the last release and you can't localize it in the triage window, roll back and root cause from the diff at leisure. A TanStack regression is frequently a one line key change or a flipped flag, trivial to find in a diff, maddening to find live under pressure.

Preserve evidence while you stabilize. The failing state here is invisible and often intermittent, so stabilizing can destroy your only reproduction. Before you flip the mitigating flag: capture the failing URL and its search params (the exact input), screenshot the Devtools entry showing the bad status/observer count/value, save a throttled Network trace of the waterfall or double fetch, and note the precise interaction sequence that triggered it. For a race, write down the timing you observed. Then mitigate. The goal is to leave production healthy while carrying enough forensic detail to reproduce the bug deterministically in a calm environment, because, as the hard bugs section keeps insisting, a race or heisenbug you can trigger on demand is already half solved, and a mitigation that erased your only trigger has cost you that.

The staff instinct: stabilize the user's experience on the clock, root cause the invisible state off the clock, and never let the pressure of a live incident push you into a "fix" you don't yet understand.

See also./tools.md, the instrument panel that makes this stack's invisible state legible./concepts.md, the full concepts ladder from first queries to composed architecture./optimistic ui and undo/ index.md, the optimistic update race and rollback patterns in depth./url as state/ index.md, URL as source of truth, the layer to check before you blame the query./tables and data grids/ index.md, headless grids, row model pipelines, and virtualization./web performance/ index.md, waterfalls, re render storms, and perceived latency debugging


Part 16. Tools.

TanStack: Tools.
The staff engineer's instrument panel for a headless data fetching, routing, and table stack, what each instrument answers, the one power move per tool, and the blind spot it will never show you.

The thing to internalize before any of this: in a TanStack app almost nothing you care about is visible in the DOM. The cache, its freshness clocks, the observer graph, the row model pipeline, the loader vs component fetch decision, all of it lives in memory inside a QueryClient or a Table instance. Your eyes lie to you here. A screen that looks perfect can be firing four redundant network requests and holding a cache entry that will silently revert in ninety seconds. So the tools that matter are the ones that make the invisible state legible. That is the whole job of this instrument panel.

The toolbox at a glance.

Core tools, deeply.

React Query Devtools, the cache X ray.

What it is. A panel  that lists every cache entry keyed by its serialized query key, showing each entry's status (fresh / stale / fetching / paused / inactive), its last updated timestamp, its observer count, and its current data. It is a live window into the key becomes entry map that the concepts ladder describes as "the cache as a key becomes entry map."

How a staff engineer actually uses it. The tutorial teaches you to open it and go "neat, my query is green." That is not the use. The staff move is to read it as a systems diagram. You watch the observer count, because that number is the real explanation for most freshness surprises: an entry with zero observers is inactive and will be garbage collected after gcTime; an entry with three observers is being read by three mounted components, and any invalidation will refetch it once and fan the result out to all three. When someone reports "it refetches constantly," you don't guess, you watch the entry flip to fetching and correlate it with window focus or a mount, exactly the triggers from the freshness rung. When someone reports "stale data after a save," you watch whether the mutation's invalidateQueries actually turned the right entries stale, or whether a partial key mismatch left them fresh and untouched.

One power move. Sort your mental model by keys that should be one entry but are two. Two entries that look identical but have subtly different keys, vs, are the single most common cause of "the cache isn't working." The Devtools list puts them side by side, and the moment you see two rows where you expected one, you've found a query key stability bug that no amount of staring at the network tab would reveal.

Its blind spot. It shows you cache state, not why a component read the cache the way it did. It cannot tell you that a component re rendered because a parent passed a new inline select function, or that your queryFn closed over a stale variable. It shows the entry is correct while the component still renders wrong. For that you cross over to the Profiler.

TanStack Router Devtools, the routing X ray.

What it is. A panel that shows the matched route tree for the current URL, which route segments are active, the resolved params and search params, and the status of route loaders. It makes the type safe route tree from routeTree.gen.ts observable at runtime.

How a staff engineer actually uses it. The URL is the source of truth for filter/sort/pagination state (the rung 8 principle), which means a routing bug and a data bug wear the same costume. Before touching Query, you confirm the inputs: did this URL match the route you think it did, and did validateSearch parse the search string into the shape the loader expects? A staff engineer opens the Router Devtools first on any "the table loaded the wrong data" report, because nine times out of ten the search params are subtly wrong, a filter serialized as a string where the schema wanted a number, or a stale param that survived a navigation, and the query faithfully fetched exactly what the (wrong) URL asked for.

One power move. Watch the loader status alongside the search params during a navigation. Because loaders call ensureQueryData, a correctly cached navigation should show the loader resolving instantly with no network request behind it. If you see the loader running long and a request firing, your loader and your component are not sharing the same queryOptions object, and you have the double fetch the ladder warns about, visible here in one glance instead of an afternoon.

Its blind spot. It tells you what matched and what the loader did, but not whether the loader and the component agree. It cannot see that the loader called while the component called useQuery with a hand built key that differs by one character. The two look independently fine; only the Network panel catches the redundant fetch that proves they disagree.

The browser Network panel, ground truth.

What it is. The one instrument that is not part of TanStack and does not trust TanStack's abstractions. It shows what physically left the machine.

How a staff engineer actually uses it. Every other tool shows you TanStack's model of the world. The Network panel shows you the world. Its highest value is confirming a negative: proving that a fetch did not happen because the cache served it. When you prefetch on hover and then navigate, the win is a missing request in the network log, the detail route opens instantly precisely because nothing was fetched. Staff engineers read the network waterfall shape for the pathology the ladder keeps naming: sequential requests that step down like a staircase are a fetch waterfall (component level fetching or a loader vs component chain); requests firing in parallel are loaders doing their job.

One power move. Throttle to a slow connection and watch the shape, not the numbers. Waterfalls that are invisible on localhost, where every request returns in 3ms, become obvious staircases at "Slow 3G." Perceived latency bugs and prefetch failures only reveal themselves under latency you deliberately inject.

Its blind spot. It sees HTTP, not cache logic. It cannot tell you why a request fired, whether it was a window focus refetch, a mount, an invalidation, or a manual refetch. It shows the symptom (a request) without the cause (the trigger). Pair it with Devtools to close that gap.

React DevTools Profiler, the re render X ray.

What it is. A recorder that captures which components rendered during an interaction, how long each took, and what caused the render.

How a staff engineer actually uses it. In a TanStack app, performance bugs are almost never "the network is slow", they're "the component re renders too much." Unstable query keys, inline select functions that produce a new reference every render, and controlled table state that updates on every keystroke all cause render storms. The Profiler names the culprit component and, crucially, the trigger. On a virtualized 50k row table, the Profiler is how you prove windowing is working: only the visible rows should appear in the render commit, and if you see off screen rows rendering, useVirtualizer isn't wired to the scroll container correctly.

One power move. Record a single keystroke in a filter input and count the commits. One keystroke should re render the input and, at most, the rows. If it re renders the entire route subtree, your controlled state lives too high or your table isn't memoizing, a fix worth more than any network optimization.

Its blind spot. It sees renders, not data correctness. A component can render with beautiful efficiency and display stale or wrong data. It answers "how much" and "what triggered," never "is this the right value", that's the cache's story, told by Devtools.

The queryClient and Table instance in the console, the imperative probe.

What it is. Both the QueryClient and any useReactTable instance are plain JavaScript objects. Exposed on window in development, they become an interactive REPL into your app's state.

How a staff engineer actually uses it. This is the reproduction lab. To test a suspected rollback race, you manually setQueryData an optimistic value, then fire the real refetch and watch which wins. To confirm a suspected invalidation gap, you call invalidateQueries with the exact filter your mutation uses and see whether the offending entry turns stale. On the Table side, you inspect versus to see the pipeline stage where rows go wrong, is the data missing before sorting (a filter bug) or after (a sort/pagination bug)?

One power move. Keep the queryClient reachable in dev and use it to stage a race by hand: cancel nothing, fire a background refetch, then apply an optimistic patch a beat later, and confirm the stale response clobbers your patch. Reproducing the race deterministically is 90% of fixing it, and the cancelQueries fix from the optimistic updates rung becomes obvious once you can trigger the failure on demand.

Its blind spot. It's a scalpel, not a monitor. It tells you nothing until you ask a precise question, which means it's useless until you already have a hypothesis. It rewards a formed theory and punishes fishing.

Choosing under pressure.

When the pager goes off, the wrong first tool costs you the whole triage window. Match the symptom to the instrument:
"The data is wrong / stale / not updating after a save." Open React Query Devtools first. Check the offending entry's status and observer count. Stale but should be fresh means an invalidation missed (partial key mismatch); fresh but showing old data means the component isn't observing the entry you think it is. Do not open the Network panel yet, you don't have a network question, you have a cache question.
"The wrong data loaded on this page / the filter shows the wrong rows." Open Router Devtools first. Read the search params. The URL is the input to everything downstream; if it's wrong, the cache faithfully served garbage and the cache is innocent. Confirm the inputs before you interrogate the machine that consumed them.
"It's slow / janky when I scroll or type." Open the Profiler first. This is a render problem until proven otherwise. Count commits per interaction. Only if renders are clean do you move to the Network panel to check for an actual slow request.
"It fetches too much / there's a waterfall." Open the Network panel first, throttled. The staircase shape names the disease. Then cross to Router Devtools to see whether a loader vs component disagreement is causing the double fetch.

The meta rule: reach for the tool that observes the layer where the symptom is described, not the layer where you suspect the cause lives. Confirm the symptom's own layer is telling the truth before you go spelunking. Half of all TanStack triages end at the first tool because the "cache bug" was a URL bug, or the "network bug" was a re render bug.

Setup that pays rent.

The incident is not the time to add instrumentation. Everything below is configured once, early, and quietly earns its keep every time something breaks.
Mount both Devtools in every non production build, unconditionally. React Query Devtools and Router Devtools should be present the day you install the libraries, not bolted on during an outage. They are tree shaken from production automatically. An app whose developers have never watched their own cache behave is an app full of latent freshness bugs nobody has noticed yet.
Expose the queryClient on window in development. One line at bootstrap turns every developer's console into the imperative probe described above. Without it, reproducing a race means editing code and redeploying; with it, you test a hypothesis in ten seconds.
Adopt a query key factory and a queryOptions catalog before you have twenty queries, not after. This is the rung 10 architecture move, but its debugging payoff is what makes it non negotiable: when every key is constructed by a named function and every loader and component reference the same queryOptions object, key drift double fetches become structurally impossible. You are removing an entire failure class from the board before it can occur. Hand built keys scattered across files are a debugging tax you pay forever.
Let TypeScript and routeTree.gen.ts be your first test. Keep route generation running in watch mode so every, useParams, and useSearch is type checked as you type. A whole category of routing bugs, wrong param name, malformed search shape, should never survive to runtime. The compiler is the cheapest instrument you own; wire it so it fails loudly and early.
Standardize a staleTime policy and write it down. The default staleTime of means every query is immediately stale and eligible to refetch on focus/mount, which is either exactly what you want or a storm of surprise requests, depending on the data. Deciding this per domain before launch, and documenting it, means "why is it refetching?" is answered by a policy doc instead of a live investigation.
Instrument the queryCache global callbacks for error visibility. The QueryClient accepts cache level error handling so a failed query or mutation surfaces somewhere central instead of dying silently in a component. Wire this to your logging before the first production incident, because a refetch that fails quietly on window focus is the classic bug that "only happens sometimes" and leaves no trace unless you captured it up front.

See also./concepts.md for the full ladder./debug.md for the staff level debugging playbook, and./dictionary.md for every term.


Part 17. Dictionary.

TanStack, Query, Router, Table & the Headless Stack: Dictionary.
Exhaustive, alphabetically sorted glossary of every term of art across the TanStack ecosystem. One bolded term per entry, 1, 3 sentences, with a brief example where it helps ground the concept. Verified against TanStack v5 (Query), v1 (Router), v8 (Table), v3 (Virtual), and TanStack Start as of mid 2026. Always cross check the official docs for exact option names, defaults, and breaking changes.

A.

accessorFn
A column definition option in TanStack Table that supplies a function to derive a cell's value from a row object. Use it when the display value requires transformation or when the key is not a simple string property. Example.

accessorKey
A column definition option in TanStack Table that names a direct key on the row data object to read the cell value from. It is the simpler alternative to accessorFn for flat data. Example: reads row.email.

active query
A query that currently has at least one mounted observer (i.e., a component using useQuery is rendered). Active queries are eligible for background refetches triggered by window focus, network reconnect, or interval.

B.

background refetch
A fetch that runs while the cache already holds (possibly stale) data. TanStack Query serves the cached value immediately to the UI, triggers the fetch in the background, and updates the UI when fresh data arrives, delivering the stale while revalidate pattern without a loading spinner.

built in row models
Pre packaged row transformation pipelines in TanStack Table (e.g., getCoreRowModel, getSortedRowModel, getFilteredRowModel, getPaginationRowModel, getGroupedRowModel, getExpandedRowModel). You compose only the models you need; unused models add zero overhead.

C.

cacheTime (legacy name, renamed gcTime in v5)
The v4 and earlier name for the option that controls how long an inactive query's data stays in memory before garbage collection. In TanStack Query v5 this was formally renamed to gcTime; the old name is no longer accepted. See gcTime.

cancelQueries
A QueryClient method, that calls on any in flight fetches matching the filter. Primarily used before an optimistic update so that a concurrent server response cannot overwrite your optimistic state.

client state
UI state that lives entirely in the browser and has no server side source of truth: form drafts, modal open/close flags, selected tabs, etc. TanStack Query deliberately does not manage client state; use React's useState/useReducer or a client state library (Zustand, Jotai, Redux) for this.

code based routing
The alternative to file based routing in TanStack Router: you define your route tree explicitly in TypeScript using createRootRoute, createRoute, and createRouter. Gives full programmatic control at the cost of more boilerplate.

column def (column definition)
The configuration object that describes a single column in TanStack Table. Contains at minimum an id (or accessorKey / accessorFn) plus optional header, cell, footer, enableSorting, enableFiltering, etc. Passed as an array to useReactTable.

column visibility
A TanStack Table feature allowing individual columns to be shown or hidden at runtime via and the columnVisibility state key. The table instance exposes getVisibleLeafColumns that respects this state.

D.

data transformations
The practice of reshaping server data inside select (a useQuery option) rather than in the component. Example. The transformed result is what the component receives, while the raw server response is what is cached and compared for structural sharing.

deferred hydration
A TanStack Start / TanStack Router pattern where slower data is streamed to the client after the initial HTML flush. Wrap deferred data in defer on the server; on the client, use Await (or React.use) inside a Suspense boundary to consume the promise as it resolves.

dehydrate
A TanStack Query function, that serializes the in memory query cache into a plain JSON safe object. Used on the server to capture prefetched data so it can be sent to the browser as part of the HTML payload or page props.

dependent query (serial query)
A useQuery call whose enabled option is set to a boolean derived from the result of another query, so it only fires after the first query succeeds. Example: ensures the user detail query waits for userId to be available.

Devtools
Optional browser overlay  that visualizes the query cache, query states, route tree, and matched params in real time during development. Import and mount conditionally; it tree shakes out of production builds automatically when you guard it with an env check.

E.

enabled
A useQuery option (boolean or function returning boolean) that, when false, prevents the query from running. The query remains in an idle / pending status rather than fetching. Use for dependent queries, feature flags, or opt in fetching.

ensureQueryData
A QueryClient method, that returns cached data immediately if it exists and is not stale, otherwise fetches and awaits fresh data. Unlike prefetchQuery, it returns a promise that resolves to the data, making it suitable for route loaders that must block navigation until data is ready.

error boundary
A React component class (or library wrapper) that catches render time errors thrown by its descendant tree and renders a fallback UI. TanStack Query's useSuspenseQuery throws errors to the nearest error boundary, giving you a single, declarative place to handle fetch failures.

error state
The state a query enters when its queryFn throws or rejects. The error is stored on query.state.error and exposed as to consumers. TanStack Query retries failed queries (default: 3 times with exponential back off) before settling into the error state.

F.

file based routing
A TanStack Router convention where each file under a designated routes directory (e.g., ) automatically becomes a route. The router CLI or Vite plugin scans the directory, generates a typed routeTree.gen.ts file, and wires everything together, similar to Next.js App Router or Remix, but framework agnostic and fully type safe.

filter function
In TanStack Table, a function that determines whether a row matches a filter criterion. Built ins include includesString, equalsString, inNumberRange, etc. You can supply custom filter functions via filterFns on the table options and reference them by name in a column def.

flexRender
A TanStack Table utility, that renders a column def's header, cell, or footer property regardless of whether it is a plain string, a React element, or a component function. Calling cell.column.columnDef.cell directly would not handle the component case; flexRender normalizes all three.

fresh
The state of cached query data that has not yet exceeded its staleTime. Fresh data is served directly from the cache without triggering a background refetch, even when a new subscriber mounts or the window regains focus.

G.

gcTime (garbage collection time)
A useQuery / global option (default: 5 minutes) specifying how long an inactive query's cached data is kept in memory after all observers unmount. Once the timer fires, the entry is removed from the cache entirely. Previously called cacheTime in v4. Best practice: keep gcTime = staleTime.

getCoreRowModel
The mandatory row model factory for TanStack Table. It processes the raw data array into the table's internal row structure. Every useReactTable call must include. All other row models (sorting, filtering, etc.) are layered on top of it.

getFilteredRowModel
A TanStack Table row model factory that applies column and global filter state to produce a filtered subset of rows. Add it to useReactTable and set state.columnFilters or state.globalFilter to activate filtering.

getGroupedRowModel
A TanStack Table row model factory that groups rows by the columns whose getGroupedRowModel grouping is enabled. Produces a nested row structure with aggregate cells.

getNextPageParam
A required useInfiniteQuery option, a function, that tells the hook how to derive the cursor or page number for the next fetch. Return undefined to signal that there are no more pages.

getPaginationRowModel
A TanStack Table row model factory that slices rows to a single page based on state.pagination (pageIndex and pageSize). Use this for client side pagination; for server side pagination, omit this model and handle page slicing on the server.

getPreviousPageParam
The mirror of getNextPageParam for bidirectional infinite lists. Returns the param needed to fetch the page before the first loaded page, enabling prepend style feeds.

getSortedRowModel
A TanStack Table row model factory that sorts rows based on state.sorting (an array of objects). Supports multi column sort automatically.

global filter
A TanStack Table feature that applies a single filter value across all columns simultaneously. Set via state.globalFilter and processed by getFilteredRowModel. Useful for search box style filtering.

H.

headless
An architectural pattern where a library provides all logic, state, and accessibility wiring but zero pre built markup or styles. TanStack Table, TanStack Virtual, and TanStack Router are all headless, you own 100% of the HTML and CSS, while the library manages the hard parts (sorting logic, virtualization math, type safe navigation).

HydrationBoundary
A TanStack Query component, that accepts a dehydrate produced object and injects the serialized queries into the client side QueryClient. Can be nested anywhere in the React tree; multiple boundaries are supported.

I.

inactive query
A query that has no mounted observers (all components that called useQuery for this key have unmounted). Inactive queries stay in the cache until their gcTime expires, then are garbage collected.

infinite query
See useInfiniteQuery.

invalidateQueries
A QueryClient method, that marks matching cached queries as stale and, if they have active observers, immediately triggers a background refetch. The most common post mutation side effect.

K.

keepPreviousData (deprecated in v5, replaced by )
In TanStack Query v4 a boolean option that preserved the last successful data while a new query key was loading (useful for paginated UIs). In v5 this was removed as a standalone option; instead pass the exported keepPreviousData function as the value of placeholderData.

L.

Link
A TanStack Router component, that renders a type safe anchor element. TypeScript will error if to, params, or search do not match a known route's shape, catching navigation bugs at compile time.

loader (route loader)
A function attached to a TanStack Router route via the loader property that runs before the route component renders. It receives route context, params, and search params, and can prefetch queries, fetch data directly, or redirect. Data returned by a loader is accessible via useLoaderData.

loaderDeps
A TanStack Router route option, that declares which search params (or other derived values) the loader depends on. When the returned object changes between navigations, the router re runs the loader even if the URL path is unchanged.

M.

manual pagination
A TanStack Table mode where your code supplies the already paginated rows (fetched from the server) and controls pageCount explicitly. Set and provide pageCount or rowCount to the table options; do not include getPaginationRowModel.

manual sorting
A TanStack Table mode  where sorting happens server side. The table tracks state.sorting and exposes it so you can pass it to your API call, but does not reorder rows itself.

mutation
A write operation (POST, PUT, PATCH, DELETE) managed by TanStack Query's useMutation. Mutations are fire and forget by default; unlike queries they do not run automatically on mount, have no cache key, and do not retry unless you configure them to.

N.

network mode
A TanStack Query setting (networkMode) controlling how queries and mutations behave when the browser is offline. Options: (default, pauses until online), (always fires regardless of connectivity), (fires immediately, useful for offline first apps or non browser environments).

nested layouts
A TanStack Router pattern where parent routes render an and child routes fill it. This enables shared headers, sidebars, or data providers scoped to a section of the app without remounting on route changes within that section.

notifyOnChangeProps
A useQuery option that restricts which properties of the query result trigger a re render. Example: means the component only re renders when data or error change, not when isFetching toggles. Useful for performance sensitive lists.

O.

observer
An internal TanStack Query object that connects a useQuery call to its underlying cache entry. Each component instance creates its own observer. Multiple observers for the same queryKey share one cache entry and one in flight fetch (request deduplication).

onError
A useMutation callback invoked when the mutation's mutationFn throws. Receives. In useQuery, onError was removed in v5, use the error return value or an onError on QueryCache/MutationCache for global handling.

onMutate
A useMutation callback that fires before the mutationFn executes. Used to perform optimistic updates: manually set query cache data to the expected result and return a rollback snapshot. Receives variables and returns a context object passed to onError / onSettled.

onSettled
A useMutation (or useMutationState) callback that fires after the mutation completes, regardless of success or failure. Receives. A reliable place to call invalidateQueries so cache is always refreshed.

onSuccess (deprecated pattern in v5)
Previously a useQuery / useMutation callback option. In v5, onSuccess was removed from useQuery; side effects should be handled in useEffect or in QueryCache/MutationCache global callbacks. It remains available on useMutation.

optimistic update
A UX pattern where the UI immediately reflects the expected result of a mutation before the server confirms it. Implemented by calling queryClient.setQueryData inside onMutate, then rolling back inside onError if the mutation fails.

Outlet
A TanStack Router component that marks where a parent route should render its active child route's component. Essential for nested layouts.

P.

pageParam
The value (cursor, page number, offset, etc.) passed to the queryFn of an useInfiniteQuery call to fetch a specific page. The initial value is set via initialPageParam; subsequent values come from getNextPageParam / getPreviousPageParam.

pending state
In TanStack Query v5 the term replacing the v4 loading status. A query is in the pending state when it has no cached data yet and no fetch has completed. The isPending flag is true during this period.

placeholderData
A useQuery option that supplies data to display while the real query is fetching, without that data being stored in the cache. Can be a static value or a function. The v5 replacement for keepPreviousData passes the exported helper.

prefetchQuery
A QueryClient method, that fetches and caches a query without creating an observer. Returns (not the data). Use it in route loaders or event handlers (e.g., on hover) to warm the cache so useQuery resolves instantly when the component mounts.

params (path params)
Dynamic segments of a URL path declared with a $ prefix in TanStack Router file/code based routes (e.g., $postId). TanStack Router infers their TypeScript type from the route definition; accessing params.postId in a loader or component is fully type safe.

Q.

query
In TanStack Query, any asynchronous data fetching operation identified by a queryKey and executed by a queryFn. Queries are declarative: you describe what data you need and the library manages caching, deduplication, background refreshes, and lifecycle.

query cache
The central in memory store inside a QueryClient that holds all cached query data, status, and metadata. Entries are keyed by serialized queryKey arrays. The cache is observable; QueryCache exposes a subscribe method for global event listening.

query filters
An object accepted by many QueryClient methods (invalidateQueries, refetchQueries, cancelQueries, removeQueries, resetQueries) to narrow which cache entries are targeted. Filter properties include queryKey (partial prefix match), type, stale, and predicate.

query key (queryKey)
A serializable array that uniquely identifies a cached query. Follows the same rules as React's useEffect dependency array: the library deep compares them. Convention is, e.g. The key drives cache lookups, invalidation, and subscriptions.

query key factory
A pattern (not a built in API) where you centralize all query key arrays for a feature in a single object to avoid magic strings and ensure consistency. Example:

queryClient (QueryClient)
The top level class in TanStack Query, that owns the query cache, default options, and all imperative methods (fetchQuery, prefetchQuery, setQueryData, invalidateQueries, etc.). One instance per application; share it via QueryClientProvider.

QueryClientProvider
A React context provider, that makes a QueryClient instance available to every useQuery / useMutation call in its subtree.

queryFn
The async function, that performs the actual data fetch. It must return a promise that resolves to the data or rejects with an error. The signal argument is an AbortSignal you should pass to fetch or Axios to support cancellation.

queryOptions
A helper function, that returns a strongly typed options object reusable across useQuery, useSuspenseQuery, prefetchQuery, ensureQueryData, and setQueryData. It is the recommended way to share query configuration without duplication.

R.

refetchInterval
A useQuery option (number in ms or function returning ms false) that makes TanStack Query poll the server at a fixed interval. The interval pauses when the tab is hidden (configurable via refetchIntervalInBackground).

refetchOnMount
A useQuery option controlling whether the query refetches when a component mounts. Options: true (always, if stale), false (never), (unconditionally). Defaults to true.

refetchOnReconnect
A useQuery option (default: true) that triggers a background refetch when the browser regains network connectivity, if the data is stale.

refetchOnWindowFocus
A useQuery option (default: true) that triggers a background refetch whenever the browser tab or window regains focus, if the data is stale. A common tuning point for apps where data does not change frequently.

request deduplication
TanStack Query's built in behavior of firing only one network request when multiple components simultaneously mount with the same queryKey. All observers share a single in flight promise and receive the result together.

retry
The number of times TanStack Query automatically re attempts a failed queryFn before marking the query as errored. Defaults to 3 for queries, 0 for mutations. Also accepts a function.

rollback
The act of reverting an optimistic update after a mutation error. In the onError callback of useMutation, use the context returned by onMutate to call and restore the previous cache state.

route tree
The hierarchical data structure TanStack Router builds (or generates from files) that describes every route, its parent, its loader, its component, and its type signatures. The router uses it to match URLs, collect inherited context, and power TypeScript inference across the entire navigation surface.

router context
Data passed to and available inside loaders and components via useRouterContext. A common pattern is to pass the QueryClient as router context so loaders can call queryClient.ensureQueryData without importing it directly.

S.

search params as state
TanStack Router's philosophy that URL search parameters  are first class application state, not raw strings. You declare their shape with validateSearch (often a Zod schema), get full TypeScript types on read, and navigate with instead of string manipulation.

select
A useQuery option, that transforms or subscribes to a subset of the cached data. The raw server response remains in the cache; only the transformed result is returned to the component. Also participates in structural sharing, so referential equality is maintained when the selected slice has not changed.

server functions (TanStack Start)
Exported async functions defined in TanStack Start route files and decorated with createServerFn. They execute on the server but are callable from the client like regular functions. The framework handles serialization, HTTP transport, and TypeScript types end to end.

server state
Data that lives on a server and is fetched asynchronously: REST responses, GraphQL results, database records, etc. It has unique challenges, it can go stale, multiple clients can modify it, and it must be synchronized. TanStack Query is purpose built for server state management.

SSR streaming
A rendering strategy where the server sends the initial HTML shell immediately and pushes additional HTML chunks to the browser as Suspense boundaries resolve. TanStack Start (via React's renderToReadableStream) and TanStack Query's dehydrate / HydrationBoundary work together to stream both markup and query data incrementally.

stale
The state of cached query data that has exceeded its staleTime. Stale data is still served immediately to subscribers but triggers a background refetch. The transition from fresh to stale does not remove data from the cache or cause a loading spinner.

staleTime
A useQuery / global option (default, immediately stale) specifying in milliseconds how long successfully fetched data is considered fresh. While fresh, TanStack Query will not refetch even when a new component mounts or the window refocuses. Setting this to Infinity effectively disables automatic background refetching.

stale while revalidate
The HTTP cache control concept that TanStack Query operationalizes: serve stale (cached) data immediately to the user while fetching fresh data in the background. The UX benefit is zero loading spinners on repeat visits; the trade off is temporarily displaying outdated data.

structural sharing
TanStack Query's optimization that deep compares the new server response with the previous cached value and reuses identical object references for unchanged subtrees. This means React's Object.is check on useQuery's data only triggers re renders for parts of the data that actually changed.

Suspense boundary
A React wrapper that shows a fallback UI while its children's promises (thrown by useSuspenseQuery or lazy imports) are pending. TanStack Query's Suspense aware hooks integrate cleanly with React's concurrent rendering model.

T.

TanStack Form
A headless form state management library (part of the TanStack family) not covered in depth here but worth noting: it handles field level validation, async validation, array fields, and nested objects with full TypeScript inference.

TanStack Query (formerly React Query)
An async state management library that handles fetching, caching, synchronizing, and updating server state. Framework adapters exist for React, Vue, Solid, Svelte, and Angular. The core is framework agnostic.

TanStack Router
A type safe, framework aware client side router for React (and Solid) that provides file based or code based routing, typed params and search params, route loaders, and first class integration with TanStack Query.

TanStack Start
A full stack React framework built on TanStack Router and Vinxi. Provides server functions, SSR, streaming, and API routes while staying headless on the UI layer. Roughly analogous to Next.js or Remix but tightly coupled to TanStack Router's type safe model.

TanStack Table (formerly React Table)
A headless table/datagrid library for React, Vue, Solid, Svelte, and Qwik. Manages sorting, filtering, pagination, grouping, column visibility, and row selection state; you provide the markup.

TanStack Virtual (formerly React Virtual)
A headless virtualization library that efficiently renders only the rows (or columns, or grid cells) currently visible in a scrollable container. Uses useVirtualizer / useWindowVirtualizer; you lay out the elements.

type safe params
TanStack Router's guarantee that route params and search objects are fully typed: TypeScript knows the exact shape of every parameter at compile time based on the route definition, making incorrect param names or missing required values a compile error.

U.

useInfiniteQuery
A TanStack Query hook for paginated or cursor based lists. Returns. Requires initialPageParam and getNextPageParam; optionally getPreviousPageParam for bidirectional lists.

useMutation
A TanStack Query hook for write operations. Returns. Accepts mutationFn, onMutate, onSuccess, onError, onSettled. Does not cache results by key.

usePrefetchQuery
A TanStack Query hook that fires a prefetch when a component renders, without suspending or returning data to the component itself. Designed to warm the cache for a sibling or child component that will call useQuery with the same key. Example: call it in a list item to prefetch the detail before the user navigates.

useQuery
The primary TanStack Query hook. Accepts and returns. Automatically fetches on mount, deduplicates concurrent calls, and re renders subscribers when cache state changes.

useReactTable
The TanStack Table hook, that wires column defs, data, row models, and state together, returning a table instance. The table object exposes getHeaderGroups, getRowModel, getState, and all other table APIs.

useRouterState
A TanStack Router hook that subscribes to the current router state. Use it to read the active route, pending navigations, or resolved loader data from anywhere in the tree.

useSuspenseQuery
A variant of useQuery that integrates with React Suspense. Instead of returning, it suspends the component (throws a promise) until data is ready, guaranteeing that data is always defined when the component renders. Errors propagate to the nearest error boundary.

useVirtualizer
The primary TanStack Virtual hook for container scoped virtualization. Accepts and returns a virtualizer instance with getVirtualItems and getTotalSize. You size a container div to getTotalSize and absolutely position only the items from getVirtualItems.

useWindowVirtualizer
A TanStack Virtual variant that uses the browser window as the scroll container rather than a specific DOM element. Useful for full page lists.

V.

validateSearch
A TanStack Router route option that parses and validates raw URL search params before they reach loaders or components. Accepts a function or a Zod schema (via zodSearchValidator). If validation fails, the router can redirect or throw. This is what makes search params fully typed, downstream code sees the validated, typed object rather than raw strings.

virtual item
One entry in the getVirtualItems array returned by a TanStack Virtual virtualizer. Contains, use start for the CSS and index to look up your data array.

virtualization
The technique of rendering only the DOM nodes currently visible in a scrollable viewport (plus a small overscan buffer), replacing off screen items with empty space. TanStack Virtual handles the math; you handle the markup. Essential for lists with thousands of rows.

W.

waterfall (request waterfall)
A performance anti pattern where data fetches happen sequentially because each fetch is triggered by the render of a component that waited for the previous fetch. TanStack Router's loaders and TanStack Query's prefetchQuery / usePrefetchQuery are the primary tools for parallelizing fetches and eliminating waterfalls.

Z.

zombie query
An informal term for a query observer that outlives the data it was subscribed to, e.g., a stale closure that still holds a reference to old query data. TanStack Query v5's structural sharing and observer model mitigates most zombie scenarios, but it is still a concern in complex subscription patterns.
