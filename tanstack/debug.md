---
title: "TanStack — Query, Router, Table & the Headless Stack: Debugging at Staff Level"
tags: [tanstack, react, query, router, table, study-guide, debugging]
---

# TanStack: Debugging at Staff Level

> A playbook for when a headless data-fetching, routing, and table stack goes wrong — the failure taxonomy, the first-fifteen-minutes triage, and how to corner the classic nightmare bugs whose cause is never where the symptom appears.

The defining difficulty of debugging TanStack is that the bug and its symptom live in different layers, and the failing state is invisible. A user sees "stale data." The cause is a partial-key mismatch three files away in a mutation callback. A user sees "the wrong rows." The cause is a search param that serialized as a string. The render is correct, the network is correct, and the app is still wrong — because the fault is in the *cache's model of freshness* or the *URL's model of state*, neither of which you can see without deliberately making them legible. This playbook is organized around that reality: diagnose the layer where the symptom is *described* before you chase the layer where you *suspect* the cause.

---

## How this layer fails

TanStack apps fail in a small number of characteristic shapes. Recognizing the shape is 80% of the diagnosis.

- **Query-key instability.** Two logically identical queries produce two different serialized keys — an object with a different property order, an `undefined` that's present in one key and absent in the other, a non-primitive (a `Date`, a fresh array) rebuilt every render. Symptom: the cache "doesn't work" — constant refetches, no cache hits, duplicate entries. This is the single most common TanStack bug.

- **Invalidation gaps and over-invalidation.** A mutation's `invalidateQueries` filter is too *narrow* and misses the entries that should refetch (stale data persists after a save), or too *broad* and nukes half the cache (refetch storms, jank). The partial-key matching that makes invalidation powerful is exactly what makes it easy to get subtly wrong.

- **The optimistic-update race.** An optimistic `setQueryData` patch is applied, then a background refetch that was already in flight lands with the *old* server value and silently reverts the patch — because `cancelQueries` was never called. The UI flickers correct, then wrong. Intermittent by nature.

- **Fetch waterfalls.** Requests that should run in parallel instead run in sequence — a component fetches, then a child fetches based on the parent's data, then a grandchild fetches. Or a loader and a component fetch the same data twice. Symptom: slow navigation that's fast on localhost and painful in production.

- **Loader-vs-component double-fetch.** A route loader calls `ensureQueryData` with one options object and the component calls `useQuery` with a slightly different key. They don't share a cache entry, so the data is fetched twice and the loader's whole point — instant, cached navigation — is defeated.

- **Search-param corruption.** `validateSearch` and the URL disagree, or a param survives a navigation it shouldn't have, or a filter serializes to the wrong type. The URL is the source of truth, so the whole downstream — loader, query, table — faithfully processes wrong input.

- **Table row-model pipeline faults.** Rows go missing or sort wrong because a `get*RowModel` stage is missing, or because `manualSorting`/`manualFiltering` is set (or not set) inconsistently with where the sorting actually happens — client-side sorting silently applied on top of server-sorted data, or server params never sent because the table thinks it's in client mode.

- **Re-render storms.** Unstable `select` functions, controlled table state updating on every keystroke, or query keys rebuilt inline cause components to re-render far more than the data changes warrant. The data is right; the app is just slow.

- **Hydration mismatches.** SSR `dehydrate`/`HydrationBoundary` state doesn't match what the client `QueryClient` produces on first render, causing a hydration warning and, sometimes, a flash of refetch that defeats the point of server-rendering.

---

## The triage sequence

The first fifteen minutes decide whether you find the bug or thrash. The order below is deliberate, and the ordering principle is: **verify the inputs before the machine, and verify the cheapest-to-check layer first.**

1. **Reproduce, then read the URL.** In a TanStack app the URL is application state. Before anything else, confirm the exact URL and its search params in **Router Devtools.** A shocking fraction of "data is wrong" reports are "the URL is wrong, and the data is faithfully correct for that wrong URL." You check this first because it's the input to everything downstream and it takes ten seconds.

2. **Open React Query Devtools and find the entry.** Locate the cache entry behind the broken UI. Read three things in order: does the entry *exist* (or is there a near-duplicate with a subtly different key — the key-instability tell)? What is its *status* (stale-but-should-be-fresh points at a missed invalidation)? What is its *observer count* (zero means the component you're looking at isn't reading this entry at all)? These three reads eliminate whole failure classes in under a minute.

3. **Check whether the symptom is data or render.** If the cache entry holds the *correct* value but the screen shows the wrong thing, this is a render/subscription problem, not a data problem — go to the Profiler. If the entry holds the *wrong* value, stay in the cache layer. This fork is the most important branch in the whole sequence, because it decides which half of the toolset you use for the rest of the investigation.

4. **Only now, look at the network.** With a cache hypothesis formed, open the Network panel to confirm or kill it: did a request actually fire, in what order, and did the cache save the round-trips you expected? You come here fourth, not first, because the network shows symptoms without causes — a request tells you *that* it fetched, never *why*.

**Why this order.** Each step is cheaper and more upstream than the last. The URL is the input; the cache is the machine; the render is the output; the network is the physical evidence. Debugging from output back toward input — starting at the network or the render — means repeatedly discovering that the thing you're staring at is correctly processing bad input from a layer you haven't looked at yet.

---

## Localizing the fault

The search space in a TanStack bug is "which layer, which key, which pipeline stage." Cut it in half with these bisections:

- **Bisect by layer: is the cache entry right?** This is the master cut. Read the entry's value in Devtools. Correct value + wrong screen ⇒ the fault is *downstream* of the cache (render, subscription, selector). Wrong value ⇒ the fault is *at or upstream of* the cache (queryFn, key, invalidation, or the URL feeding it). One glance halves the problem.

- **Bisect the fetch chain: loader or component?** For a double-fetch or waterfall, the question is whether the redundant request comes from the route loader or the component. Temporarily disable the component's query and navigate: if the data still loads, the loader owns it and the component's query was the duplicate; if it goes missing, the component owns it. Now you know which side to align.

- **Bisect the row-model pipeline.** When a table shows wrong rows, walk the pipeline stages in the console: inspect the row model *before* sorting versus *after*. Rows already missing pre-sort ⇒ a filter or data-source bug. Rows present pre-sort but wrong post-sort ⇒ a sorting/pagination or manual-mode bug. The pipeline's fixed order (core → filter → sort → paginate) gives you a natural sequence of checkpoints.

- **Bisect the key: freeze it and see.** For suspected key instability, temporarily hard-code the query key to a constant literal. If the cache suddenly starts hitting and the refetch storm stops, your dynamic key was unstable — now diff the constructed key against the literal to find the offending member.

- **Bisect time: does it happen on first load or only after an interaction?** First-load-only points at SSR/hydration or loader wiring. Only-after-mutation points at invalidation or optimistic-update logic. Only-after-navigation points at search params or loader caching. *When* it happens names the subsystem.

---

## The hard bugs

These are the ones that eat afternoons. Each has a characteristic tell and a way to corner it.

- **The optimistic-update revert race.** The nightmare: a toggle flips instantly, then flips back a second later, but only sometimes. What's happening is a background refetch that was already in flight when you applied your optimistic `setQueryData` — it lands with the pre-mutation server value and overwrites your patch. It's intermittent because it depends on the refetch's timing relative to the mutation. **Corner it:** reproduce deterministically using the console probe — fire a refetch, then apply the optimistic patch a beat later, and watch the stale response win. The fix is the rung-5 discipline: `cancelQueries` in `onMutate` *before* snapshotting and patching, so no in-flight refetch survives to clobber you. If you can't reproduce it, you haven't found it — this bug lies dormant until the network is slow enough.

- **Query-key instability from a non-serializable member.** The nightmare: the cache appears totally broken — no hits, constant fetches, Devtools full of near-duplicate entries. The cause is usually a key member that isn't a stable primitive: a `new Date()`, a filter object rebuilt inline every render, an array from `.map()` that's referentially new each time. **Corner it:** put the two near-duplicate entries side by side in Devtools and diff their serialized keys character by character. The difference is the unstable member. Then move it out of the render path — construct it once, or reduce it to a primitive the key can serialize stably.

- **The loader/component double-fetch.** The nightmare: navigation is slower than it should be, and the Network panel shows the *same* endpoint hit twice per page load. Loader and component each fetch because their keys differ by a hair. **Corner it:** this is why the query-key factory + shared `queryOptions` object exists. Make the loader's `ensureQueryData` and the component's `useQuery` reference the *identical* options object. If they already claim to, log both keys and diff them — the mismatch is real even when the code looks symmetric.

- **The heisenbug that vanishes in the Profiler.** The nightmare: a render or timing bug that disappears the moment you try to observe it, because the Profiler or a `console.log` changes timing enough to hide the race. Common with fast-successive mutations or focus-triggered refetches. **Corner it:** stop trying to catch it live. Reproduce it deterministically in the console by staging the exact sequence by hand (mutate, then force the competing refetch). A race you can trigger on demand is no longer a heisenbug.

- **The prod-only waterfall.** The nightmare: buttery-smooth on localhost, a visible loading staircase in production. Localhost returns every request in single-digit milliseconds, so sequential fetches *look* parallel. **Corner it:** throttle the Network panel to a slow profile and re-run the navigation. The staircase shape appears immediately and names every request that should have been parallel or cached. Then hoist the sequential fetches into a loader (parallel) or prefetch on intent.

- **The hydration flash.** The nightmare: server-rendered content appears, then flickers as the client refetches data it was just handed. The dehydrated cache state and the client's first-render query config don't line up — often a `staleTime` of `0` making the hydrated data instantly stale and eligible for immediate refetch. **Corner it:** confirm the client `QueryClient` uses the same query options (including `staleTime`) as the server, so the hydrated entry is considered fresh on arrival and no refetch fires on mount.

---

## False trails

These symptoms reliably point people at the wrong cause. Knowing them saves you from confidently debugging the innocent layer.

- **"The data is stale, so the cache is broken."** Almost never. Stale data after a save is an *invalidation* problem — the mutation's key filter didn't match the entry — not a cache-integrity problem. The cache is working perfectly; it's holding old data because nothing told it to refetch. Chase the mutation callback, not the cache.

- **"It refetches constantly, so `staleTime` is misconfigured."** Sometimes, but more often it's *key instability* — every render produces a new key, so from the cache's view it's a brand-new query with no prior entry to be fresh. Check for duplicate entries in Devtools before you touch `staleTime`.

- **"The wrong data loaded, so the query is wrong."** Check the URL first. In a URL-as-state app the query is often faithfully correct for a *wrong search param*. Debugging the query when the input is corrupt wastes the whole session.

- **"It's slow, so the network is slow."** Usually it's re-renders, not requests. A grid that janks on scroll or an input that lags on keystroke is a Profiler problem nine times out of ten. Rule out render storms before you blame the API.

- **"The table sort is broken."** Check `manualSorting` first. If it's on, the table expects the *server* to sort and only renders what it's given — a "broken sort" is really "server sort params never sent." If it's off but you're in a server-paginated grid, the table is client-sorting only the current page, which looks broken across pages. The bug is usually the mode flag, not the sort logic.

- **"Prefetch isn't working — it still shows a loading state."** Confirm the prefetch and the consuming query share an identical key. A prefetch under one key and a `useQuery` under a slightly different key populate different entries; the prefetch "worked" and simply warmed the wrong address.

---

## When to stop debugging

Staff-level judgment is knowing when *understanding* the bug is no longer the priority — when the right move is to stabilize now and root-cause later, with the evidence preserved.

**Mitigate first when the blast radius is widening and you have a lever.** If an optimistic-update race or an invalidation gap is corrupting what users see, and the offending feature can be rolled back or the aggressive refetch/optimistic behavior disabled with a flag, do that before you finish the diagnosis. A reverting toggle or stale balance shown to real users is worse than the temporary loss of an optimization. The headless stack usually gives you a clean lever: disable the optimistic path and fall back to fetch-on-settle, raise a `staleTime` to stop a refetch storm, or revert the route/loader change that introduced the double-fetch.

**Roll back first when the fault arrived with a deploy.** If the bug is new since the last release and you can't localize it in the triage window, roll back and root-cause from the diff at leisure. A TanStack regression is frequently a one-line key change or a flipped `manual*` flag — trivial to find in a diff, maddening to find live under pressure.

**Preserve evidence while you stabilize.** The failing state here is invisible and often intermittent, so stabilizing can destroy your only reproduction. Before you flip the mitigating flag: capture the failing URL and its search params (the exact input), screenshot the Devtools entry showing the bad status/observer-count/value, save a throttled Network trace of the waterfall or double-fetch, and note the precise interaction sequence that triggered it. For a race, write down the timing you observed. Then mitigate. The goal is to leave production healthy while carrying enough forensic detail to reproduce the bug deterministically in a calm environment — because, as the hard-bugs section keeps insisting, a race or heisenbug you can trigger on demand is already half-solved, and a mitigation that erased your only trigger has cost you that.

The staff instinct: **stabilize the user's experience on the clock, root-cause the invisible state off the clock, and never let the pressure of a live incident push you into a "fix" you don't yet understand.**

---

## See also

- [./tools.md](./tools.md) — the instrument panel that makes this stack's invisible state legible
- [./concepts.md](./concepts.md) — the full concepts ladder from first queries to composed architecture
- [../optimistic-ui-and-undo/_index.md](../optimistic-ui-and-undo/_index.md) — the optimistic-update race and rollback patterns in depth
- [../url-as-state/_index.md](../url-as-state/_index.md) — URL-as-source-of-truth, the layer to check before you blame the query
- [../tables-and-data-grids/_index.md](../tables-and-data-grids/_index.md) — headless grids, row-model pipelines, and virtualization
- [../web-performance/_index.md](../web-performance/_index.md) — waterfalls, re-render storms, and perceived-latency debugging
