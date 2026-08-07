# The DOM Ceiling and Windowing
> The browser doesn't run out of data, it runs out of DOM — render only the rows the user can see, plus a small buffer, and swap them as the user scrolls.

**Tier:** 4/10 - The DOM Ceiling and Windowing | **Lesson handle:** `dom-ceiling-and-windowing`

## Intuition

Picture a security guard watching a hundred numbered doors through a peephole that only shows five doors at once. The guard doesn't need keys to all hundred doors simultaneously — just the five currently in the peephole, refreshed as they slide the peephole left or right. Windowing (also called virtualization) applies the same trick to a table: instead of building a DOM node for every row in a 100,000-row dataset, it builds DOM nodes only for the handful of rows visible in the scrollport, and recycles those same nodes as the user scrolls, swapping in new content and repositioning them.

The previous lesson in this ladder established the ceiling: somewhere in the low thousands of rows, the DOM stops being free. This lesson is about the mechanism that lets you blow past that ceiling — not by making the browser faster, but by making it do less work. You're not rendering 100,000 rows. You're rendering 30, over and over, very quickly, in a way that convincingly simulates rendering 100,000.

## What's actually happening

### Why the DOM has a ceiling at all

A `<table>` row isn't a single object — it's a subtree. A row with eight columns might be a `<tr>` containing eight `<td>` elements, each containing a text node or a small component (a formatted currency string, a status badge, a checkbox). Multiply by 100,000 rows and you have on the order of a million DOM nodes, each one a real object the browser must allocate, lay out, paint, and keep in memory.

The costs compound in layers:

- **Memory.** Every DOM node carries overhead — style resolution data, layout boxes, event listener records, the JS wrapper object your framework created to manage it. A million nodes is a real memory bill before you've displayed a single pixel of new information.
- **Layout (reflow).** The browser has to compute the position and size of every element relative to its neighbors. Table layout is particularly expensive because column widths can depend on the content of cells across many rows (this is why `table-layout: fixed` exists — it opts out of that cross-row dependency). Any change that invalidates layout — resizing a column, a row's content changing height — can force recalculation across the whole structure.
- **Paint and composite.** Even rows that are scrolled off-screen still exist in the render tree and can still be walked during paint or composite steps depending on what triggered the update.
- **Framework overhead.** React, Vue, and friends keep their own shadow representation of the DOM (a virtual DOM, a reactive dependency graph) so they can diff and patch efficiently. That bookkeeping also scales with node count — 100,000 rows means 100,000 sets of framework-side records, not just DOM nodes.
- **Event handling.** A single delegated click listener is cheap. But if each row wires up its own hover state, its own inline-edit focus handler, its own drag handle — that's 100,000 listeners the browser is tracking.

None of these costs is caused by the *data* being large. A 100,000-row array in memory is trivial — a few megabytes at most. The cost is caused by the *DOM representation* of that data being large. That distinction is the whole lesson: data size and DOM size are independent, and windowing is the technique that keeps them independent.

### The core idea: decouple scroll position from rendered content

A normal scrollable list works because the browser is scrolling *content that's actually there* — you built 100,000 rows, and the browser just moves the visible window over them via `overflow: auto`. Windowing fakes this. It builds a **tall, mostly-empty container** sized as if all the rows existed, but only populates the slice currently in view.

Concretely:

1. **Compute total content size.** If each row is a fixed height (say 40px) and there are 100,000 rows, the full scrollable content would be 4,000,000px tall. You don't render that — you set a spacer element (or the scroll container itself) to *report* that height, usually via a CSS property or a sizing div, so the browser's native scrollbar behaves as if the content is really there.
2. **Listen to scroll position.** On every scroll event (throttled to animation frames), read the current `scrollTop`.
3. **Map scroll position to a row range.** With fixed row height, this is arithmetic: `startIndex = Math.floor(scrollTop / rowHeight)`. With variable row heights it requires a maintained offset cache (more on this below).
4. **Render only that range, plus overscan.** Overscan is a small number of extra rows rendered just outside the visible viewport (above and below) so that fast scrolling or keyboard navigation doesn't show a blank flash before new rows paint in.
5. **Position the rendered rows absolutely.** Since you're only rendering rows 240-270 out of 100,000, you can't rely on normal document flow to place them at the right vertical offset — row 240 needs to visually sit where row 240 *would* sit if all 240 rows before it were rendered. So each rendered row gets an explicit `transform: translateY(...)` or `top` offset computed from its index and row height.
6. **Recycle, don't rebuild.** The efficient implementations don't create new DOM nodes for every scroll tick — they reuse a fixed pool of row elements (enough to cover the viewport plus overscan) and just update their content and position as different data indices scroll into range. This is why the pattern is sometimes called "windowing" (a fixed-size window slides over the data) as distinct from naive re-rendering.

This is why virtualized lists always live inside a single scroll container that the library controls — the "spacer div is tall, real rows are absolutely positioned inside it" trick depends on the library owning that container's scroll events and sizing math.

### Fixed height vs variable height rows

Fixed-height windowing is the easy, cheap case: row index times row height gives you an O(1) formula for where any row sits. This is the version to reach for whenever your rows genuinely are uniform — most data-grid use cases are.

Variable-height windowing (rows that wrap text, expandable rows, rows with images) is materially harder, because you can't compute a row's offset without knowing the heights of every row before it. Libraries handle this by:

- Measuring rows as they're rendered and caching their real heights.
- Maintaining a running offset cache (often a sorted array or a specialized data structure) so that "what's the y-offset of row N" and "which row is at scrollTop Y" are both fast queries even as measurements arrive incrementally.
- Using an *estimated* height for rows that haven't been measured yet, and correcting the scrollbar/spacer size as real measurements come in — which can cause a visible jump or scroll-position drift on first render if the estimate is far off. This is a real, known rough edge, not a solved problem — tune your estimate to be close to the real average row height to minimize it.

### Windowing in two dimensions

Everything above describes vertical (row) windowing. Wide tables with many columns can apply the same idea horizontally — only rendering the columns currently in the horizontal scrollport, which matters for grids with dozens or hundreds of columns. The mechanics are the same (compute visible column range from `scrollLeft`, position cells with horizontal offsets), but it interacts with sticky/frozen columns in ways covered in a later lesson — for now, know that row windowing and column windowing are separable techniques you can apply independently.

### What virtualization breaks

This is the part that trips people up, because windowing isn't free — it's a trade of one problem (DOM size) for a set of new constraints that ripple through everything downstream in the table's feature set.

- **Browser find-in-page (Ctrl+F) stops working for off-screen rows.** The browser's native text search only sees DOM nodes that exist. A row that hasn't been scrolled into view yet has no text node for Ctrl+F to match, so users searching a virtualized table for a value on row 80,000 will get "not found" even though the data is there. Some teams work around this with a hidden search index or by disabling the expectation entirely; there's no free fix.
- **Anchor links / deep-linking to a specific row don't work without extra plumbing.** `#row-4821` means nothing if row 4821's DOM node doesn't exist yet. You need to intercept the navigation, compute the scroll offset for that row index, and imperatively scroll the container there before the anchor can "land."
- **Screen reader and keyboard navigation get harder.** Assistive tech that expects to walk a full DOM tree (or a full ARIA tree) to build its notion of "the table" only sees the windowed slice. Roving tabindex and ARIA live-region announcements need to be virtualization-aware — this is substantial enough to be its own topic later in this ladder, but the seed of the problem is planted here: windowing makes the DOM a lossy, moving-window view of the data, and every feature that assumed a complete, stable DOM has to be re-checked against that assumption.
- **`position: sticky` and native browser layout features can behave unexpectedly** inside a windowed container because the container's real scrollable content is a thin slice, not the full logical content — sticky headers usually need to be handled explicitly by the virtualization library rather than left to plain CSS.
- **CSS selectors like `:nth-child` lie.** If you're rendering rows 240–270 as DOM children 1–30, `tr:nth-child(5)` no longer means "the 5th row of data" — it means "the 5th currently-mounted row," which changes as you scroll. Any styling or logic keyed to DOM position instead of a stable `data-index` attribute will misbehave.
- **Row measurement and layout thrash if not handled carefully.** For variable-height windowing, measuring a row's real height requires letting it render, then reading its layout box — that read-after-write can force a synchronous layout recalculation if you're not batching it, which reintroduces some of the jank you were trying to eliminate.
- **Printing and "select all + copy" break.** Printing a page or Ctrl+A copying text only captures what's in the DOM at that moment — a virtualized table can't be printed or fully copy-pasted without a separate, non-virtualized export path (this connects directly to the "export" feature covered later in the ladder).

None of these are reasons to avoid windowing — at 100,000 rows you have no real alternative — but they are reasons to treat "we're virtualizing this table" as a decision with a checklist of downstream features to verify, not a drop-in performance toggle.

```mermaid
flowchart TD
    A["Row count for this table?"] --> B{"Roughly how many rows,\nrealistically, ever?"}
    B -->|"Low thousands or fewer"| C["Render all rows.\nNo windowing needed."]
    B -->|"Tens of thousands\nto millions"| D{"Are rows fixed height?"}
    D -->|"Yes, uniform height"| E["Fixed-height windowing.\nO(1) offset math, simplest to build/adopt."]
    D -->|"No, wraps/expands/images"| F["Variable-height windowing.\nMeasure + cache offsets, accept estimate drift."]
    E --> G["Check downstream breakage:\nfind-in-page, deep links, a11y,\nsticky headers, print/export, nth-child CSS"]
    F --> G
```
**Row count and row-height uniformity decide whether you need windowing at all, and which flavor — the downstream-breakage checklist applies regardless.**

> **Common misconception:** "Virtualization just means pagination but scrolly instead of clicking Next." No — pagination replaces the *entire dataset* fetched or held (see the next lesson on server-driven data); windowing replaces only the *DOM representation* of a dataset you may already hold fully in memory. You can virtualize a 5,000-row array that's entirely client-side with zero network involvement. The two techniques solve different bottlenecks (data transfer/memory vs. DOM node count) and are frequently combined but are not the same lever.

## The workflow (copy this)

1. **Confirm you actually need it.** Re-derive the ceiling from the previous lesson for your actual row shape (column count, cell complexity) rather than assuming a round number — a table of 3,000 rows with heavy per-cell components may need windowing sooner than a table of 8,000 rows with plain text cells.
2. **Establish row height.** Can rows be a fixed pixel height? Push hard for yes — fixed-height windowing is simpler, faster, and has none of the estimate-drift rough edges. If rows must vary (wrapped text, expandable detail), plan for a measurement-and-cache approach and set a realistic default estimate.
3. **Pick fixed-height or variable-height windowing** based on step 2, and reach for an established virtualization library rather than hand-rolling the offset math, recycling pool, and overscan tuning — this is a solved-but-fiddly problem (build-vs-adopt is its own lesson later in this ladder, but windowing is the canonical example of "don't build this yourself unless you have a very specific reason").
4. **Wire the scroll container correctly.** The library needs to own the scrollable element — verify there's exactly one scroll container, that its height is set (windowing needs a bounded viewport to compute what's "visible"), and that the tall spacer/total-size element is sized from your real row count and row height(s).
5. **Set overscan deliberately, not by default.** Too little overscan shows blank flashes during fast scroll or keyboard paging; too much re-introduces DOM bloat. Start small (a handful of rows) and increase only if you observe flashing during real scroll testing — don't guess a large number defensively.
6. **Key rendered rows by stable data identity, not by DOM position.** Use the row's real ID or stable index as the recycling key, never rely on `nth-child` or array position within the currently-mounted slice — this connects back to the "stable row keys" rule from Lesson 2, and windowing is exactly where violating it causes recycled rows to show stale or mismatched content.
7. **Walk the breakage checklist from "What's actually happening" above** against your actual feature set: does this table need Ctrl+F support, deep links to a row, print, full-table copy, screen reader row-by-row navigation? For each "yes," design the explicit workaround now rather than discovering the gap after ship.
8. **Verify with a scroll-jank check, not a glance.** Scroll fast, scroll with keyboard (Page Down / End), resize the window, and watch for blank flashes, layout shift, or scroll position jumping — these are the observable symptoms of overscan being too small or height estimates being wrong.

## Produce the artifact

Take the column-defined grid component from Lesson 2 (or a similar array-plus-columns setup) and add windowing to it using a real virtualization library appropriate to your stack (for example, a "virtual" or "virtualized list" package in the React ecosystem, or the equivalent for your framework — check current docs for the exact API rather than relying on memory, since these libraries' APIs evolve).

Build it against a generated dataset of at least 50,000 rows, fixed row height, and verify three things explicitly:

- Open DevTools' node count / memory panel and confirm the number of `<tr>` (or row-equivalent) elements in the DOM stays roughly constant (a small multiple of your overscan setting) regardless of total row count — it should look the same whether the dataset is 50,000 rows or 500,000.
- Scroll to the bottom via keyboard (End key) and confirm the correct *last* row's data renders — this exercises your offset math at the boundary, a common off-by-one source.
- Try Ctrl+F for a value you know exists only in a row far outside the current scroll position, and confirm your assumption about it failing — then write one sentence in a comment or README noting the find-in-page limitation and what (if anything) you're doing about it. Making this limitation explicit, on purpose, is the actual artifact here — not just the working scroll.

## Pitfalls

- **Rendering the "full" dataset into a windowed container and expecting the library to hide the extra nodes for you.** Windowing libraries render *only the slice you tell them to* — if you still map over all 100,000 items and pass them all as children, you've built all 100,000 DOM nodes and merely scrolled them inside a fancy container. The library has to be driving which items get rendered.
- **Forgetting the spacer/total-size element**, which leads to a scrollbar that's the wrong size (often way too short) because the browser thinks the scrollable content is only as tall as the currently-rendered rows.
- **Non-fixed heights fed into a fixed-height virtualizer.** If row content can wrap (long text, no `overflow: hidden`/truncation) but you've configured fixed-height windowing, rows will visually overlap or clip, because the library is placing them at fixed offsets that assume uniform height.
- **Overscan set to zero "for performance."** This looks fine in a slow manual test and then flashes blank white rows the instant a real user scrolls with a mouse wheel or flicks a trackpad — overscan exists specifically to cover the gap between "scroll event fires" and "new rows finish rendering."
- **Keying recycled rows by array/render position instead of data identity**, causing a classic symptom: scroll down, scroll back up, and a row briefly shows the wrong data before the recycle logic catches up, or (worse) an input inside an editable cell retains focus/value across what should be two different rows.
- **Measuring variable row heights inside the render pass in a way that forces layout thrash** — read the measured height *after* the browser has painted (e.g., via a resize observer or a post-render effect), not synchronously mid-render, or you'll force the exact reflow cascade windowing was supposed to prevent.
- **Assuming windowing alone fixes performance for a table that's also slow because of unrelated causes** — expensive per-cell computation, unmemoized formatting functions re-running every render, or a slow comparator — windowing reduces DOM *count*, it does nothing for the *cost per rendered row*. If your 30 visible rows are each doing expensive work, windowing won't save you; that's a Lesson 2/3 problem (memoized derived state, pure formatting) resurfacing.
- **Testing only with mouse-wheel scrolling.** Keyboard navigation (Page Down, End, Home, arrow keys inside an ARIA grid) can jump the scroll position by large amounts instantly, which is a much harder overscan/render-timing case than a smooth wheel scroll — test it explicitly.

## Terms used

- **Windowing / virtualization** — rendering only the DOM nodes for currently-visible (plus overscanned) rows, out of a much larger logical dataset, and recycling those nodes as the user scrolls. The two terms are used interchangeably in this space.
- **Overscan** — extra rows rendered just outside the visible viewport, as a buffer against blank flashes during fast scrolling.
- **Recycling (row pooling)** — reusing a fixed, small set of DOM row elements across many data indices, rather than creating and destroying DOM nodes on every scroll event.
- **Spacer element** — the element (or scroll-container sizing) that reports the *total* logical height of all rows, so the native scrollbar behaves correctly even though only a slice of rows actually exists in the DOM.
- **Fixed-height vs. variable-height windowing** — whether every row is a known, constant pixel height (cheap O(1) offset math) or rows vary (requires measurement and an offset cache, with estimate-drift as a known rough edge).
- **Reflow / layout thrash** — the browser recalculating element positions and sizes; "thrash" specifically refers to alternating reads and writes of layout-dependent properties in a way that forces repeated, avoidable recalculation.
- **Roving tabindex** — a keyboard-navigation pattern (covered fully in a later lesson) that becomes materially harder to implement correctly once the DOM only contains a windowed slice of rows.

## Going deeper

- Read the documentation for whichever virtualization library your stack's ecosystem favors, specifically the sections on variable-size items and overscan tuning — the exact API names and defaults change across versions, so check current docs rather than relying on memory (this is a good candidate for a Context7-style docs lookup at implementation time).
- Look at how your chosen library implements *horizontal* virtualization for wide tables, since it's a natural next step once vertical windowing is solid and becomes directly relevant once you get to sticky/frozen columns later in this ladder.
- Investigate whether your browser's built-in `content-visibility: auto` CSS property is relevant to your case — it's a different, coarser-grained tool (skips rendering work for off-screen content the browser itself decides is out of view) rather than a replacement for application-driven windowing, but it's worth understanding the boundary between the two.

## Check yourself

<details>
<summary>Answers</summary>

1. **Why does a 100,000-row table jank even though the underlying data array is only a few megabytes?** Because the cost isn't in holding the data — it's in the DOM representation of that data: layout, paint, memory, and framework bookkeeping all scale with the number of *rendered nodes*, not the size of the array in memory.

2. **What's the difference between windowing and pagination?** Pagination changes how much *data* is fetched or held at once (a server- or state-level concern). Windowing changes how much of an already-held dataset gets turned into *DOM nodes* at once. You can windowing a fully client-side, fully-loaded dataset with no pagination involved at all.

3. **Why is fixed-height windowing so much simpler than variable-height windowing?** With fixed height, any row's vertical offset is a direct multiplication (index times height) — an O(1) formula. With variable height, you can't know a row's offset without knowing the real heights of every row before it, which requires measuring rows as they render and maintaining a cache, plus tolerating estimate drift for unmeasured rows.

4. **Name two browser or user-facing features that windowing breaks, and why.** Any two of: Ctrl+F find-in-page (only matches DOM text that currently exists, so off-screen rows are invisible to it); deep-linking/anchors to a specific row (the target row's DOM node doesn't exist until you scroll to it); print/full-table copy (only captures what's currently in the DOM); screen-reader/keyboard full-table navigation (assistive tech sees only the windowed slice, not the logical whole).

5. **Why does keying recycled rows by data identity (not DOM/array position) matter?** Because the library reuses a small, fixed pool of DOM row elements across many data indices as the user scrolls. If a row's identity is tied to its position in the currently-mounted slice rather than to a stable data ID, recycling can show stale content briefly, or let interactive state (like focus in an editable cell) leak across what should be two unrelated rows.

</details>

## TL;DR

- The DOM ceiling is a cost of *rendered nodes*, not a cost of *data size* — a large in-memory array is cheap; a large DOM tree built from it is not.
- Windowing renders only the visible rows plus a small overscan buffer, recycling a fixed pool of DOM nodes as the user scrolls, and uses a spacer element to keep the scrollbar honest about total content size.
- Fixed-height rows give O(1) offset math and should be your default; variable-height rows require measuring and caching offsets, with real estimate-drift tradeoffs.
- Windowing and pagination are different levers — one shrinks the DOM, the other shrinks what's fetched/held — and they're often combined but solve different bottlenecks.
- Virtualization breaks browser find-in-page, anchor deep-links, print/full-copy, and naive screen-reader/keyboard navigation — treat these as a checklist to verify, not an accident to discover later.
- Overscan should be set from observed scroll-jank testing (mouse and keyboard), not guessed defensively small or large.
- Key recycled rows by stable data identity, never by DOM/array position, to avoid stale-content flashes and state leakage across rows.
- Windowing reduces node *count*; it does nothing for the cost of expensive work done *per rendered row* — that's a separate problem from earlier in this ladder.
- Reach for an established virtualization library rather than hand-rolling offset math and recycling — this is a solved-but-fiddly problem.
