
# State That Survives
> Table state is one object with many writers — the URL, saved views, and the server cache all need to agree on what it means.

**Tier:** 6/10 - State That Survives | **Lesson handle:** `url-sync-and-saved-views`

## Intuition

By the time you've got server-driven sort, filter, and pagination working (Lesson 5), your table has a real problem hiding in plain sight: where does the *current view* actually live? Sort column in a `useState`. Filters in another `useState`. Page number in a third. Selected rows somewhere else. Each of those is fine in isolation, but the moment a user hits refresh, shares a link, or clicks "back," all of it evaporates. They filtered to "overdue invoices from Q3, sorted by amount," sent the link to a coworker, and the coworker landed on page 1 of everything.

The fix isn't "add more state." It's the opposite: collapse every one of those `useState` calls into **one object** that represents "what is this table currently showing." Once there's one canonical shape, you can do three things to it that were impossible before: serialize it into the URL so links are shareable, save named snapshots of it so users can jump back to "my view," and use it as the cache key for a request layer that knows when data is stale versus fresh. All three of those are projections of the same state object — not three separate features.

This lesson is about building that spine: one state shape, one place it's read from, and a small set of rules for who's allowed to write to it and when.

## What's actually happening

### The core move: single source of truth

Before this lesson, a table's state usually looks like scattered siblings:

```
const [sortBy, setSortBy] = useState('createdAt');
const [sortDir, setSortDir] = useState('desc');
const [filters, setFilters] = useState({});
const [page, setPage] = useState(1);
const [pageSize, setPageSize] = useState(25);
```

Each of these can drift independently, each needs its own effect to sync anywhere else, and none of them individually describes "the view." The fix is to merge them into one object:

```
const [tableState, setTableState] = useState({
  sort: { field: 'createdAt', dir: 'desc' },
  filters: {},
  page: 1,
  pageSize: 25,
});
```

This isn't just tidiness. It matters because a *single* object can be serialized as a unit, diffed as a unit, and treated as a *cache key* as a unit. Five separate `useState` calls can't be turned into a URL query string or a request key without first being reassembled — and reassembly is exactly where bugs live (a `setPage` fires before a `setFilters` update lands, and you request page 3 of a filter set that's about to change).

The state shape should split into two conceptual buckets even though it's one object:

- **Shareable / URL-worthy**: sort, filters, page, pageSize, search query — anything that defines *what data is showing*. If two people load the same URL, they should see the same rows.
- **Ephemeral / local-only**: which row is mid-edit, whether a dropdown is open, hover state, scroll position. This never belongs in the URL.

A common mistake is putting everything in the URL (now your URL has a `hoveredRowId` param) or putting nothing in the URL (now nothing is shareable). The rule of thumb: if losing it on refresh would annoy the user, it's shareable. If losing it on refresh is *expected*, it's ephemeral.

### Syncing to the URL

Once you have one state object, syncing the shareable slice to the URL is a serialization problem, not a state-management problem. The state object becomes a URL search-params string and back:

```mermaid
flowchart TD
    A[User changes sort/filter/page] --> B[Update tableState]
    B --> C[Serialize shareable slice to URLSearchParams]
    C --> D[Replace URL, no new history entry]
    D --> E[Server request fires from tableState]
    F[User navigates via browser back/forward] --> G[Read URL on mount/popstate]
    G --> H[Parse into tableState]
    H --> E
```
**Takeaway: the URL and the state object are two encodings of the same thing — updates flow state-to-URL on user action, and URL-to-state on navigation.**

Two practical decisions fall out of this:

1. **`replaceState`, not `pushState`, for most updates.** If every keystroke in a filter box pushes a new history entry, "back" becomes useless — the user hits back 40 times to undo one search. Use `history.replaceState` (or your router's equivalent, e.g. Next.js `router.replace`) for routine updates like paging or adjusting a filter. Only push a real history entry for a meaningfully different navigation — e.g., landing on the table for the first time, or explicitly loading a saved view.

2. **Debounce the *state* update, not just the network request.** If you're debouncing an API call at 300ms (Lesson 5), sync the URL on the same cadence, not on every keystroke. Otherwise you get 40 `replaceState` calls for one word typed into a search box — technically harmless, but it churns the browser's URL bar and any code listening to `popstate`/location changes.

The serialization format matters less than being disciplined about it. A flat, human-readable query string (`?sort=amount:desc&status=overdue&page=3`) is easier to debug and share than a base64-encoded JSON blob, and it lets power users hand-edit URLs. Reserve JSON-in-a-param for state too complex to flatten (e.g., a compound filter tree) — and even then, keep it a fallback, not the default.

> **Common misconception:** "I'll just JSON.stringify the whole state object into one URL param." This works today and becomes unreadable tomorrow — nobody can eyeball `?q=%7B%22sort%22...` to guess what a link shows, and any manual link-crafting (support docs, bookmarklets) becomes impossible. Flatten what you can into named params; reach for a blob only for state that genuinely resists flattening.

### Reading the URL back in

The other direction — URL to state — has a timing trap. On first mount, you must read the URL *before* firing the initial data request, not after. If you initialize `tableState` with hardcoded defaults and then "correct" it from the URL in a `useEffect`, you'll fire one request with the wrong filters, then immediately fire a second request with the right ones. That's not just wasteful — if the first (wrong) response arrives after the second (correct) one, you're back to the stale-response race from Lesson 5.

The fix: derive the *initial* state directly from the URL synchronously, during first render — not in an effect that runs after mount. Only fall back to hardcoded defaults for parameters absent from the URL.

```
function getInitialTableState(searchParams, defaults) {
  return {
    sort: parseSortParam(searchParams.get('sort')) ?? defaults.sort,
    filters: parseFiltersParam(searchParams.get('filters')) ?? defaults.filters,
    page: Number(searchParams.get('page')) || defaults.page,
    pageSize: Number(searchParams.get('pageSize')) || defaults.pageSize,
  };
}
```

Browser back/forward is a second read path, distinct from mount. When the user navigates history, you get a `popstate` event (or your router's location-change callback) with a *new* URL but no new render triggered by your own `setTableState` call — you have to listen for it explicitly and re-derive state from the new URL, same parser as above. If you forget this, back/forward changes the address bar but the table just... doesn't update, which is a uniquely confusing bug to hand off to QA.

### Saved views: named snapshots of the same object

A saved view is nothing more than the shareable slice of `tableState`, given a name and persisted server-side (or locally) instead of just living in the URL. If you built the URL-sync layer correctly, "save current view" is almost embarrassingly simple:

```
function saveCurrentView(name, tableState) {
  return api.saveView({
    name,
    sort: tableState.sort,
    filters: tableState.filters,
    pageSize: tableState.pageSize,
    // page is deliberately excluded — see below
  });
}
```

Notice `page` is excluded. A saved view is a *definition* of a slice of data — "overdue invoices, sorted by amount" — not a frozen position within it. If you save page 4 and the underlying data changes such that there are only 2 pages next week, loading the view should land on page 1 of the current results, not a blank page 4. Page number is inherently transient; sort and filter criteria are durable. This is the kind of distinction that's obvious once stated and a recurring bug when skipped.

Loading a saved view is the mirror image of loading from a URL: take the persisted definition, merge it into `tableState`, reset `page` to 1, and — critically — push it into the URL too, so the loaded view is itself now shareable and refresh-safe. Saved views and URL state aren't two systems; a saved view is just a URL state that got a name and outlived the browser tab.

```mermaid
stateDiagram-v2
    [*] --> DefaultView: initial load, no URL params
    DefaultView --> URLView: params present in URL
    URLView --> SavedView: user loads a named view
    SavedView --> URLView: view merged into URL state
    URLView --> URLView: user edits sort/filter/page
    SavedView --> DefaultView: user clears / resets
```
**Takeaway: "saved view," "URL state," and "default view" are the same state shape at different lifecycle points, not different subsystems.**

### The cache layer: stale-while-revalidate

Once `tableState` is the single, well-defined key for "what should the server return," you can layer a cache on top of the request/response pattern from Lesson 5 without much extra machinery. The state object *is* the cache key (usually a stable serialization of it, like the URL query string itself).

Stale-while-revalidate (SWR) is the right default policy for a table like this: when `tableState` changes to something you've seen before (user paged back to page 1, or re-applied a filter combo from a minute ago), show the cached result **immediately** while firing a background request to refresh it. The user sees data instantly instead of a loading spinner, and gets corrected data a moment later if anything changed server-side.

```mermaid
sequenceDiagram
    participant U as User
    participant T as Table
    participant C as Cache (keyed by tableState)
    participant S as Server

    U->>T: Change filter to "overdue"
    T->>C: Look up cache["overdue,page1,sort:amount"]
    alt cache hit
        C-->>T: Return cached rows immediately
        T-->>U: Render cached rows (marked "refreshing")
        T->>S: Fire background request anyway
        S-->>T: Fresh response
        T->>C: Update cache entry
        T-->>U: Re-render if data changed
    else cache miss
        T->>S: Fetch (loading state shown)
        S-->>T: Response
        T->>C: Store in cache
        T-->>U: Render
    end
```
**Takeaway: SWR trades a small chance of showing a half-second-stale table for eliminating almost all loading spinners on navigation the user has already done once.**

A few rules make this safe rather than misleading:

- **Cap the cache.** Don't cache every `tableState` a user has ever visited for the session's lifetime — an LRU cache of a few dozen entries covers realistic back-and-forth navigation (paging, toggling a filter on and off) without becoming a memory leak.
- **Invalidate on writes.** If the user edits a row inline (Lesson 8) or a bulk action changes rows (Lesson 7), the cached entries for views that include those rows are now wrong. The simplest safe policy is blunt: invalidate the *entire* cache on any mutation. It costs one extra refetch; the alternative (fine-grained invalidation) is a correctness minefield not worth entering unless you've measured a real problem.
- **Show staleness, don't hide it.** If you're rendering cached data while revalidating, some visual signal (a subtle top-of-table progress bar, a dimmed opacity) tells the user "this might be a beat behind" rather than presenting stale data as equally authoritative as fresh data.
- **This is a nice-to-have layer, not a requirement.** A table with URL sync and saved views but no SWR cache is still a complete, correct feature. Don't build the cache before the two problems it solves (loading spinners on back-navigation, redundant refetches of unchanged filters) are actually annoying someone.

### Putting the three pieces together

The reason this is one lesson and not three is that they share a spine:

| Layer | What it does with `tableState` | Fails how, if skipped |
|---|---|---|
| URL sync | Serializes shareable slice to query params, deserializes on load/navigate | Links aren't shareable; refresh loses the view |
| Saved views | Persists a named, page-less snapshot of the shareable slice | Users re-build the same filter every session |
| SWR cache | Uses a stable serialization of state as a cache key | Every navigation shows a loading spinner, even for data already fetched |

All three read the same object. None of them owns it — `tableState` (plus its setter) is the one source of truth; the URL, saved-view storage, and cache are all downstream consumers/producers that stay in sync with it, never competing sources of truth themselves.

## The workflow (copy this)

1. **Consolidate state.** Audit every `useState`/`useReducer` driving the table and merge everything that defines "what's showing" into one object: `{ sort, filters, page, pageSize, search }`. Leave ephemeral UI state (open dropdowns, hovered row) separate.
2. **Write two pure functions**: `serialize(tableState) -> URLSearchParams` and `deserialize(URLSearchParams, defaults) -> tableState`. Keep them pure and testable — no React, no side effects.
3. **Derive initial state synchronously from the URL** at mount time (not in a `useEffect` that runs after first render), falling back to defaults for missing params.
4. **On every `tableState` change, call `serialize` and `history.replaceState`** (debounced to match your existing request debounce from Lesson 5). Reserve `pushState` for meaningfully distinct navigations.
5. **Listen for `popstate`** (or your router's location-change event) and re-derive `tableState` from the new URL on back/forward — this is a separate code path from step 3, not automatically covered by it.
6. **Build "save view"**: persist the shareable slice minus `page`, with a user-supplied name.
7. **Build "load view"**: merge the saved slice into `tableState`, reset `page` to 1, and push the result into the URL so it's shareable from that point on.
8. **(Optional) Add SWR caching** keyed by the serialized state string: check cache on state change, render cached data immediately if present, always fire a background fetch, update cache and re-render on response. Cap cache size and invalidate wholesale on any row mutation.
9. **Verify**: reload the page mid-filter (state should survive), share a URL with a teammate (should show the same rows), hit browser back after three filter changes (should step back correctly), save a view, change the filters, reload the view (should return to the saved slice, on page 1).

## Produce the artifact

Build (or extend an existing table from Lessons 4-5 with) a small table feature that demonstrates the full spine. Minimum artifact:

- A `tableState` object covering sort, one filter, page, and pageSize.
- `serialize`/`deserialize` functions with a couple of unit tests each (round-trip: `deserialize(serialize(x)) === x` for a few representative states, plus a test that missing/malformed URL params fall back to defaults instead of throwing).
- URL sync wired to `replaceState`, debounced, plus a `popstate` listener.
- A minimal "saved views" list (can be `localStorage`-backed for the exercise — no real backend needed) with save/load/delete.
- Manually verify the reload/share/back-forward/saved-view scenarios from step 9 above and note the results. SWR caching is a stretch goal, not required for the base artifact.

## Pitfalls

- **Putting ephemeral UI state in the URL.** A `?editingRow=42` or `?dropdownOpen=true` param means sharing a link puts the recipient into a half-open edit state that makes no sense on their screen. If it's not meaningful to someone loading the link fresh, it doesn't belong in the URL.
- **`pushState` on every keystroke.** Destroys the back button as a navigation tool; users hit back once expecting to undo their last action and instead undo nothing (or undo forty single-character edits).
- **Reading the URL only after mount, in an effect.** Causes a double-fetch (wrong defaults, then corrected), and under Lesson 5's stale-response race, the wrong request can occasionally win.
- **Forgetting the `popstate`/back-forward listener entirely.** URL sync that only goes state→URL looks complete until someone actually clicks the browser back button and the table doesn't move.
- **Saving `page` as part of a saved view.** Produces "view points at page 6 of 2" bugs the moment underlying data shrinks. Save the filter/sort definition; let page reset to 1 on load.
- **Serializing the entire state as opaque JSON in one param "to be safe."** Kills shareability-by-inspection and makes debugging support tickets ("the customer says their filtered view is broken") much harder than reading `?status=overdue&sort=amount:desc`.
- **Treating the SWR cache as a correctness layer instead of a UX layer.** If mutations don't reliably invalidate it, users see stale rows and lose trust in the table. When in doubt, invalidate the whole cache on any write — it's cheap insurance.
- **No cache size bound.** An SWR cache keyed by every distinct filter combination a user tries during a session, kept forever, is a slow memory leak in single-page apps that stay open all day.

## Terms used

- **Single source of truth** — one object that fully describes current table state; everything else (URL, cache keys, saved views) is derived from or written back to it, never an independent copy.
- **`replaceState` vs `pushState`** — browser History API methods; `replaceState` updates the current history entry in place (no new "back" stop), `pushState` creates a new one.
- **`popstate`** — the browser event fired when the user navigates via back/forward, letting code detect the URL changed outside of its own `pushState`/`replaceState` calls.
- **Saved view** — a named, persisted snapshot of the shareable portion of table state (sort, filters, page size — not page number).
- **Stale-while-revalidate (SWR)** — a caching pattern that serves a cached response immediately while fetching a fresh one in the background, then updates the UI if the fresh data differs.
- **Cache key** — the value used to look up a cached response; here, a stable serialization of `tableState` (often just the URL query string).
- **LRU cache** — "least recently used" — a bounded cache that evicts its oldest-unused entries once it hits a size limit, preventing unbounded growth.
- **Debounce** — delaying an action (a request, a URL update) until a burst of triggering events has paused, to avoid firing once per keystroke.

## Going deeper

- Read your router's documentation on shallow routing / `replaceState` equivalents (e.g., Next.js `router.replace` with `{ shallow: true }` in older versions, or the App Router's `useSearchParams`/`usePathname` pair) — the exact API for "update the URL without a full navigation" varies by framework and changes between versions, so verify against current docs rather than assuming.
- Look at how existing data-fetching libraries (React Query / TanStack Query, SWR the library) implement cache keys and stale-while-revalidate — reading their docs on `queryKey` design is a fast way to see the pattern applied at production scale before you hand-roll it.
- The URL-as-state-container pattern generalizes past tables: any UI with meaningfully shareable configuration (dashboards, search results, filters on a map) benefits from the same serialize/deserialize spine.

## Check yourself

<details>
<summary>Questions</summary>

1. Why should `page` be excluded from a saved view's persisted definition, but included in the URL?
2. What goes wrong if you read the URL into state inside a `useEffect` that runs after first render, instead of during initial state derivation?
3. Why use `replaceState` instead of `pushState` for most table state updates, and when is `pushState` actually the right call?
4. In a stale-while-revalidate cache, what's the difference between a cache miss and a cache hit in terms of what the user sees, and what happens in both cases regardless?
5. Give one concrete example of state that belongs in `tableState` and one that should stay a separate, ephemeral piece of local state.

</summary>
</details>

<details>
<summary>Answers</summary>

1. A saved view defines *what data to show* (filters, sort) — a durable definition. Page number is a transient position within results that changes size over time; persisting it risks landing on an empty or wrong page later. The URL, by contrast, reflects the user's *current* position right now, so including page there is correct and expected.
2. It causes the initial render to fire a request with default/wrong state, then a second corrected request once the effect runs — wasted work at best, and at worst a stale-response race where the first (wrong) response resolves after the second (correct) one and overwrites it.
3. `replaceState` avoids polluting browser history with one entry per keystroke/filter tweak, which would make the back button useless. `pushState` is right for a meaningfully distinct navigation event — e.g., the very first load of the table, or explicitly loading a different saved view — where a user might reasonably want "back" to return them there.
4. On a cache hit, the user sees cached data instantly with no loading state (possibly a subtle "refreshing" indicator); on a miss, they see a loading state until the first response arrives. In both cases, a background/foreground fetch to the server happens and the cache is updated with the latest response.
5. Belongs in `tableState`: the active sort column/direction, or an applied status filter. Stays ephemeral/local: which row's dropdown menu is currently open, or a cell's mid-edit text before it's committed.

</details>

## TL;DR

- Collapse sort/filter/page/pageSize into one `tableState` object — it's the single source of truth; URL, saved views, and cache are all downstream of it, never independent copies.
- Split state into shareable (belongs in the URL) versus ephemeral (stays local) — the test is "would losing this on refresh annoy the user?"
- Derive initial state synchronously from the URL at mount, not in a post-mount effect, to avoid a double-fetch and possible stale-response race.
- Use `replaceState` (debounced) for routine updates, `pushState` only for meaningfully distinct navigations, and always listen for `popstate` to handle back/forward.
- A saved view is the shareable slice of state, named and persisted, with `page` deliberately excluded and reset to 1 on load.
- Prefer flat, readable query params over opaque JSON blobs in the URL — shareability-by-inspection matters.
- Stale-while-revalidate caching, keyed by serialized `tableState`, kills loading spinners on repeat navigation — cap its size and invalidate wholesale on any row mutation.
- SWR caching is an optional UX layer on top of a correct URL-sync/saved-views spine, not a prerequisite for either.
