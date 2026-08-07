---
title: "TanStack — Query, Router, Table & the Headless Stack: Tools"
tags: [tanstack, react, query, router, table, study-guide, tools]
---

# TanStack: Tools

> The staff engineer's instrument panel for a headless data-fetching, routing, and table stack — what each instrument answers, the one power move per tool, and the blind spot it will never show you.

The thing to internalize before any of this: in a TanStack app almost nothing you care about is visible in the DOM. The cache, its freshness clocks, the observer graph, the row-model pipeline, the loader-vs-component fetch decision — all of it lives in memory inside a `QueryClient` or a `Table` instance. Your eyes lie to you here. A screen that looks perfect can be firing four redundant network requests and holding a cache entry that will silently revert in ninety seconds. So the tools that matter are the ones that make the *invisible state* legible. That is the whole job of this instrument panel.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| React Query Devtools | "What is actually in the cache, what is its status, and how many observers hold it?" | Anytime data is stale, missing, duplicated, or refetching when you didn't expect it |
| TanStack Router Devtools | "What matched this URL, which loaders ran, and what are the current search params?" | Navigation bugs, wrong route matched, loader not firing, search-param drift |
| Browser Network panel | "Did a request actually leave the machine, in what order, and what came back?" | Waterfalls, double-fetches, confirming the cache saved you a round-trip |
| React DevTools Profiler | "Which component re-rendered, how often, and what triggered it?" | Table/list jank, over-rendering from unstable query keys or unmemoized selects |
| TanStack Table instance (in console) | "What does the row-model pipeline hold at each stage after sort/filter/paginate?" | Rows missing, wrong sort order, server-mode grid showing client-sorted data |
| The `queryClient` in the console | "Can I inspect or mutate cache state imperatively to test a hypothesis?" | Reproducing a rollback, forcing invalidation, snapshotting a suspected race |
| TypeScript / `routeTree.gen.ts` | "Is this link, param, or search shape even valid before I run anything?" | Every route and search-param change — the compiler is your first test |

---

## Core tools, deeply

### React Query Devtools — the cache X-ray

**What it is.** A panel (from `@tanstack/react-query-devtools`) that lists every cache entry keyed by its serialized query key, showing each entry's status (fresh / stale / fetching / paused / inactive), its last-updated timestamp, its observer count, and its current data. It is a live window into the key→entry map that the concepts ladder describes as "the cache as a key→entry map."

**How a staff engineer actually uses it.** The tutorial teaches you to open it and go "neat, my query is green." That is not the use. The staff move is to read it as a *systems diagram*. You watch the **observer count**, because that number is the real explanation for most freshness surprises: an entry with zero observers is inactive and will be garbage-collected after `gcTime`; an entry with three observers is being read by three mounted components, and any invalidation will refetch it once and fan the result out to all three. When someone reports "it refetches constantly," you don't guess — you watch the entry flip to `fetching` and correlate it with window focus or a mount, exactly the triggers from the freshness rung. When someone reports "stale data after a save," you watch whether the mutation's `invalidateQueries` actually turned the right entries stale, or whether a partial-key mismatch left them fresh and untouched.

**One power move.** Sort your mental model by *keys that should be one entry but are two*. Two entries that look identical but have subtly different keys — `['todos', { page: 1 }]` vs `['todos', { page: 1, filter: undefined }]` — are the single most common cause of "the cache isn't working." The Devtools list puts them side by side, and the moment you see two rows where you expected one, you've found a query-key stability bug that no amount of staring at the network tab would reveal.

**Its blind spot.** It shows you *cache state*, not *why a component read the cache the way it did*. It cannot tell you that a component re-rendered because a parent passed a new inline `select` function, or that your `queryFn` closed over a stale variable. It shows the entry is correct while the component still renders wrong. For that you cross over to the Profiler.

### TanStack Router Devtools — the routing X-ray

**What it is.** A panel that shows the matched route tree for the current URL, which route segments are active, the resolved params and search params, and the status of route loaders. It makes the type-safe route tree from `routeTree.gen.ts` observable at runtime.

**How a staff engineer actually uses it.** The URL is the source of truth for filter/sort/pagination state (the rung-8 principle), which means a routing bug and a data bug wear the same costume. Before touching Query, you confirm the *inputs*: did this URL match the route you think it did, and did `validateSearch` parse the search string into the shape the loader expects? A staff engineer opens the Router Devtools first on any "the table loaded the wrong data" report, because nine times out of ten the search params are subtly wrong — a filter serialized as a string where the schema wanted a number, or a stale param that survived a navigation — and the query faithfully fetched exactly what the (wrong) URL asked for.

**One power move.** Watch the **loader status alongside the search params during a navigation**. Because loaders call `ensureQueryData`, a correctly-cached navigation should show the loader resolving instantly with *no* network request behind it. If you see the loader running long and a request firing, your loader and your component are not sharing the same `queryOptions` object, and you have the double-fetch the ladder warns about — visible here in one glance instead of an afternoon.

**Its blind spot.** It tells you what matched and what the loader did, but not whether the loader and the component agree. It cannot see that the loader called `ensureQueryData(todoKeys.list())` while the component called `useQuery` with a hand-built key that differs by one character. The two look independently fine; only the Network panel catches the redundant fetch that proves they disagree.

### The browser Network panel — ground truth

**What it is.** The one instrument that is *not* part of TanStack and does not trust TanStack's abstractions. It shows what physically left the machine.

**How a staff engineer actually uses it.** Every other tool shows you TanStack's *model* of the world. The Network panel shows you the world. Its highest value is confirming a negative: proving that a fetch **did not** happen because the cache served it. When you prefetch on hover and then navigate, the win is a *missing* request in the network log — the detail route opens instantly precisely because nothing was fetched. Staff engineers read the network waterfall shape for the pathology the ladder keeps naming: sequential requests that step down like a staircase are a fetch waterfall (component-level fetching or a loader-vs-component chain); requests firing in parallel are loaders doing their job.

**One power move.** Throttle to a slow connection and *watch the shape*, not the numbers. Waterfalls that are invisible on localhost — where every request returns in 3ms — become obvious staircases at "Slow 3G." Perceived-latency bugs and prefetch failures only reveal themselves under latency you deliberately inject.

**Its blind spot.** It sees HTTP, not cache logic. It cannot tell you *why* a request fired — whether it was a window-focus refetch, a mount, an invalidation, or a manual `refetch`. It shows the symptom (a request) without the cause (the trigger). Pair it with Devtools to close that gap.

### React DevTools Profiler — the re-render X-ray

**What it is.** A recorder that captures which components rendered during an interaction, how long each took, and what caused the render.

**How a staff engineer actually uses it.** In a TanStack app, performance bugs are almost never "the network is slow" — they're "the component re-renders too much." Unstable query keys, inline `select` functions that produce a new reference every render, and controlled table state that updates on every keystroke all cause render storms. The Profiler names the culprit component and, crucially, the trigger. On a virtualized 50k-row table, the Profiler is how you *prove* windowing is working: only the visible rows should appear in the render commit, and if you see off-screen rows rendering, `useVirtualizer` isn't wired to the scroll container correctly.

**One power move.** Record a single keystroke in a filter input and count the commits. One keystroke should re-render the input and, at most, the rows. If it re-renders the entire route subtree, your controlled state lives too high or your table isn't memoizing — a fix worth more than any network optimization.

**Its blind spot.** It sees renders, not data correctness. A component can render with beautiful efficiency and display stale or wrong data. It answers "how much" and "what triggered," never "is this the right value" — that's the cache's story, told by Devtools.

### The `queryClient` and Table instance in the console — the imperative probe

**What it is.** Both the `QueryClient` and any `useReactTable` instance are plain JavaScript objects. Exposed on `window` in development, they become an interactive REPL into your app's state.

**How a staff engineer actually uses it.** This is the reproduction lab. To test a suspected rollback race, you manually `setQueryData` an optimistic value, then fire the real refetch and watch which wins. To confirm a suspected invalidation gap, you call `invalidateQueries` with the exact filter your mutation uses and see whether the offending entry turns stale. On the Table side, you inspect `table.getRowModel().rows` versus `table.getPreSortedRowModel()` to see the pipeline stage where rows go wrong — is the data missing before sorting (a filter bug) or after (a sort/pagination bug)?

**One power move.** Keep the `queryClient` reachable in dev and use it to *stage a race by hand*: cancel nothing, fire a background refetch, then apply an optimistic patch a beat later, and confirm the stale response clobbers your patch. Reproducing the race deterministically is 90% of fixing it — and the `cancelQueries` fix from the optimistic-updates rung becomes obvious once you can trigger the failure on demand.

**Its blind spot.** It's a scalpel, not a monitor. It tells you nothing until you ask a precise question, which means it's useless until you already have a hypothesis. It rewards a formed theory and punishes fishing.

---

## Choosing under pressure

When the pager goes off, the wrong first tool costs you the whole triage window. Match the symptom to the instrument:

- **"The data is wrong / stale / not updating after a save."** Open **React Query Devtools first.** Check the offending entry's status and observer count. Stale-but-should-be-fresh means an invalidation missed (partial-key mismatch); fresh-but-showing-old-data means the component isn't observing the entry you think it is. Do not open the Network panel yet — you don't have a network question, you have a cache question.

- **"The wrong data loaded on this page / the filter shows the wrong rows."** Open **Router Devtools first.** Read the search params. The URL is the input to everything downstream; if it's wrong, the cache faithfully served garbage and the cache is innocent. Confirm the inputs before you interrogate the machine that consumed them.

- **"It's slow / janky when I scroll or type."** Open the **Profiler first.** This is a render problem until proven otherwise. Count commits per interaction. Only if renders are clean do you move to the Network panel to check for an actual slow request.

- **"It fetches too much / there's a waterfall."** Open the **Network panel first,** throttled. The staircase shape names the disease. Then cross to Router Devtools to see whether a loader-vs-component disagreement is causing the double-fetch.

The meta-rule: **reach for the tool that observes the layer where the symptom is described, not the layer where you suspect the cause lives.** Confirm the symptom's own layer is telling the truth before you go spelunking. Half of all TanStack triages end at the first tool because the "cache bug" was a URL bug, or the "network bug" was a re-render bug.

---

## Setup that pays rent

The incident is not the time to add instrumentation. Everything below is configured once, early, and quietly earns its keep every time something breaks.

- **Mount both Devtools in every non-production build, unconditionally.** React Query Devtools and Router Devtools should be present the day you install the libraries, not bolted on during an outage. They are tree-shaken from production automatically. An app whose developers have never watched their own cache behave is an app full of latent freshness bugs nobody has noticed yet.

- **Expose the `queryClient` on `window` in development.** One line at bootstrap turns every developer's console into the imperative probe described above. Without it, reproducing a race means editing code and redeploying; with it, you test a hypothesis in ten seconds.

- **Adopt a query-key factory and a `queryOptions` catalog before you have twenty queries, not after.** This is the rung-10 architecture move, but its debugging payoff is what makes it non-negotiable: when every key is constructed by a named function and every loader and component reference the *same* `queryOptions` object, key-drift double-fetches become structurally impossible. You are removing an entire failure class from the board before it can occur. Hand-built keys scattered across files are a debugging tax you pay forever.

- **Let TypeScript and `routeTree.gen.ts` be your first test.** Keep route generation running in watch mode so every `<Link>`, `useParams`, and `useSearch` is type-checked as you type. A whole category of routing bugs — wrong param name, malformed search shape — should never survive to runtime. The compiler is the cheapest instrument you own; wire it so it fails loudly and early.

- **Standardize a `staleTime` policy and write it down.** The default `staleTime` of `0` means every query is immediately stale and eligible to refetch on focus/mount — which is either exactly what you want or a storm of surprise requests, depending on the data. Deciding this per-domain *before* launch, and documenting it, means "why is it refetching?" is answered by a policy doc instead of a live investigation.

- **Instrument the `queryCache` global callbacks for error visibility.** The `QueryClient` accepts cache-level error handling so a failed query or mutation surfaces somewhere central instead of dying silently in a component. Wire this to your logging before the first production incident, because a refetch that fails quietly on window-focus is the classic bug that "only happens sometimes" and leaves no trace unless you captured it up front.

---

See also: [./concepts.md](./concepts.md) for the full ladder, [./debug.md](./debug.md) for the staff-level debugging playbook, and [./dictionary.md](./dictionary.md) for every term.
