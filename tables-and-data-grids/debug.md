# Tables and Data Grids: Debugging at Staff Level

> How a data grid actually breaks in production — and the ordered moves a staff engineer makes to corner jank, stale data, phantom selections, and the accessibility tree that quietly lies.

A data grid is a composed system: rendering, async data flow, durable state, a selection model, inline editing, and an accessibility layer all stacked on top of each other, each depending on the ones below. That layering is exactly why grid bugs are hard — a symptom at the top (the wrong rows got deleted) can originate three layers down (the selection model, not the delete). Debugging a grid well means resisting the top-layer explanation and walking *down* the stack in a disciplined order. This playbook is that order, plus the specific traps this domain sets for people who guess.

---

## How this layer fails

The characteristic failure modes of a data grid are not generic frontend bugs; they're specific to the pressures of scale, asynchrony, and cross-page state. Learn the taxonomy so you can pattern-match a symptom to a rung.

- **Rendering-scale failures.** Jank, freezes, and memory bloat that appear only at high row counts. The root is almost always the DOM ceiling (rung 4): either virtualization was never added, or it's fake (rows hidden with CSS but still mounted, paying full layout cost), or it broke — overscan leaking nodes, rows mounting without unmounting, variable-height measurement thrashing.

- **Re-render storms.** Typing in a filter box feels like wading through mud even at a few thousand rows. The source is the memoized derived pipeline (rung 3) losing its memoization — a comparator or accessor producing fresh object identities every render, so the whole grid reconciles on every keystroke. This is script-bound, not layout-bound, and the two are constantly confused.

- **Async data races.** Stale rows under a fresh header. You sort or filter quickly, an earlier request returns *after* a later one, and the slow-earlier result overwrites the fast-later one (rung 5). Or debounce is missing and the server is being hammered, or the client shows data for one query while the request encoded another.

- **State-durability failures.** A shared or bookmarked view doesn't come back; reload lands somewhere else; the back button does nothing or spams history (rung 6). The root is conflating the three state layers — ephemeral UI state, URL state, and cached server state — or serializing the shareable slice incorrectly.

- **Phantom-selection and blast-radius failures.** "Select all" selects only the rows the user scrolled past; a bulk action reports success while silently skipping 100 rejected rows; a destructive action confirms against the on-screen count instead of the true count (rung 7). The root is modeling selection as a list of loaded IDs instead of as a query (filter + include/exclude).

- **Edit-reconciliation failures.** An inline edit appears to save, then reverts; dirty-state lingers after a successful save; two users' edits clobber each other (rung 8). The root is confusion about *where edited state lives* and how it reconciles with cached server rows and concurrent editors.

- **Accessibility-tree desync.** The grid works with a mouse and is unusable by keyboard or screen reader; the screen reader announces "row 30 of 30" when there are 100,000; sort direction isn't announced (rung 9). The root is that virtualization lies to the a11y tree exactly as it lies to the DOM, and nobody reconciled it.

---

## The triage sequence — the first fifteen minutes

Order matters because each step either localizes the fault or rules out a whole layer, cheapest-and-most-common first.

1. **Reproduce at real scale before anything else.** Load the seeded 100k-row dataset, not the demo's fifty. Half of all grid bugs simply do not exist below the DOM ceiling, and you will waste an hour "reproducing" on data that can't trigger the bug. If it only appears at scale, that itself is your first clue — the failure is scale-driven (rungs 4 or 5), not a logic bug you'd see at any size.

2. **Classify the symptom into one of the taxonomy buckets.** Is it *slow*, *wrong-data*, *lost-state*, *wrong-selection*, or *inaccessible*? This one decision routes you to a completely different instrument and a different rung. Staff engineers spend the first two minutes classifying precisely because the wrong classification sends you debugging the wrong layer.

3. **For "slow": split layout-bound from script-bound immediately.** Record a scroll in the Performance panel with CPU throttling on. Long frames dominated by **Layout/Recalculate Style** → virtualization problem; long frames dominated by **Scripting** → re-render problem. This single fork decides everything downstream, and it's a thirty-second measurement. Never guess it.

4. **For "wrong data": read the actual wire traffic.** Network panel. Look for the missing-debounce pile-up and the out-of-order response where an earlier request wins. Confirm the request encodes the sort/filter the UI *claims*. This catches the async race before you go spelunking in render logic.

5. **For "lost state": diff the URL against the screen.** Does the query string encode the on-screen view? Reload, fresh tab, back/forward. The mismatch tells you serialization vs hydration.

6. **For "wrong selection": stop looking at the UI and reason about the model.** Is selection stored as loaded IDs or as a query? Almost every phantom-selection bug is answered by that one question, before any tool.

The through-line: **classify, then measure, then localize — never patch the top-layer symptom first.** The delete didn't delete wrong rows; the selection model handed it the wrong query.

---

## Localizing the fault — cutting the search space in half

A grid has enough moving parts that bisection beats staring. The domain-specific cuts:

- **Bisect by row count.** Binary-search the dataset size until the bug appears. Does it start at ~1k rows (re-render/memoization ceiling), or only near 100k (DOM/virtualization ceiling, or a payload/server-paging limit)? The threshold *is* the diagnosis — it names the rung.

- **Bisect the render pipeline by freezing inputs.** Suspect the memoized sort/filter chain? Hard-code the filter to a constant and see if the jank vanishes. If it does, the bug is in the derived pipeline recomputing; if it persists, it's downstream in rendering or virtualization. You've halved the stack in one edit.

- **Bisect client vs server for data bugs.** Take the exact serialized request from the Network panel and replay it directly against the endpoint (curl/Postman/an API client). Correct response from the server → the bug is in the client's request-building or response-reconciliation. Wrong response → it's server-side sort/filter/paging, and you've moved the whole investigation off the frontend.

- **Bisect virtualization by turning it off.** If a bug (a11y counts wrong, sticky header detaching, find-in-page failing, focus lost) might be a windowing side effect, disable virtualization and render everything (on a *small* dataset so the browser survives). If the bug disappears, virtualization is implicated — you're paying down exactly the breakages rung 4 warns windowing causes.

- **Bisect selection by page.** For a cross-page selection bug, test with select-all on a *single* loaded page (a concrete known list) versus select-all-matching-filter (a query the server resolves). If single-page works and match-filter doesn't, the bug is in the query model, not the selection UI.

- **Bisect state layers.** For a state bug, change one layer at a time: does an *ephemeral* change (open a menu) wrongly hit the URL? Does a URL change fail to invalidate the *cached* server rows? Isolating which of the three layers leaked pins the bug.

---

## The hard bugs

The nightmares of this domain — the ones that survive a casual look and burn a day.

- **The out-of-order response race (a heisenbug).** Fast typing in the filter, or rapid sort toggling, and occasionally the grid shows results for a query the user already moved past — because a slow earlier request landed after a fast later one. It's a heisenbug: it vanishes on a fast dev network and reappears in prod. **How you corner it:** stop trying to catch it live. Throttle the network to a slow profile in DevTools and preserve the log, then hammer the input — now the race is deterministic. The fix is request versioning or cancellation: tag each request, and when a response arrives, drop it unless it matches the latest issued request. Then lock it with an E2E test that artificially delays the first response.

- **Fake virtualization (the prod-only performance cliff).** The grid is smooth in every demo and unusable for the one customer with 80k rows. Someone "virtualized" by rendering all rows and hiding the off-screen ones with CSS, or the overscan grows unbounded, so layout cost still scales with the full dataset. **How you corner it:** watch the mounted `tr` count in Elements while scrolling a huge dataset. If it climbs past a bounded window, the virtualization is a lie. The Performance panel's Layout-dominated long frames corroborate it. The measurement is ten seconds; the trap is trusting the demo.

- **The stable-key selection/edit corruption.** Selection checkboxes attach to the wrong rows after a sort or filter; an inline edit lands on a different record than the one clicked; row animations glitch on reorder. The cause is using the array index as the row key (rung 2), so identity shifts the instant rows reorder. **How you corner it:** it reproduces reliably *only after* a sort/filter/reorder, never on first load — that timing is the fingerprint. Grep for index-as-key, replace with the real stable id, done. Cheap fix, but invisible until you know the fingerprint.

- **The phantom select-all blast radius.** User filters to 40,000 matches, clicks select-all, runs a destructive bulk action — and either only the ~50 loaded rows are affected (under-kill) or the confirmation said "50 rows" while the server acted on 40,000 (over-kill). **How you corner it:** the bug is in the model, not the click. Assert that selection is *filter + include/exclude sets*, that the count shown is the server-resolved true count, and that destructive confirms bind to that true count — never to `visibleRows.length`. Reproduce with an E2E test that selects-all-matching across unloaded pages and asserts the action's reported count equals the server truth. This is the bug most worth preventing, because it's the one that deletes real customer data.

- **Inline edit that reverts (the reconciliation ghost).** An edit saves, the cell shows the new value, then a background refetch or a stale-while-revalidate cache repaint silently reverts it to the old server value. **How you corner it:** the tell is that the revert is *delayed* — it follows a refetch, not the save. The bug is that edited state and cached server state are two sources of truth that never reconciled; the optimistic edit isn't merged into (or invalidated against) the cache, so the next cache paint wins. Trace where the edited value lives versus where the displayed value is read from — the fix is making the save reconcile the cache, not just the cell.

---

## False trails

Symptoms in this domain that reliably send people at the wrong cause:

- **"Scrolling is janky, so the rows are too heavy."** People start optimizing cell renderers when the Performance panel shows the cost is **Layout** from un-virtualized nodes, not scripting in the cells. Measure the fork (layout vs script) before touching cell code — the heavy-cell theory is usually wrong.

- **"Data is stale, so the cache is broken."** The instinct is to blame stale-while-revalidate. Far more often it's the out-of-order response race (a slow earlier request overwrote a later one) — a data-flow bug, not a cache bug. Check the Network panel's response ordering before you touch cache invalidation.

- **"Select-all is wrong, so the checkbox logic is buggy."** People debug the selection UI when the fault is the *model*: selection stored as loaded IDs can never represent "all 40k matching." The checkboxes are fine; the abstraction is wrong.

- **"The screen reader count is wrong, so the ARIA attributes are missing."** They add more ARIA when the real issue is that virtualization only mounted 30 rows and the a11y tree faithfully reports what's mounted. The attributes may be present and correct — the counts need to be sourced from the *total*, not the DOM. It's a virtualization-desync bug wearing an accessibility costume.

- **"It's slow, so we need a faster grid library."** The expensive false trail. Swapping libraries is proposed before anyone has profiled; the actual cause is a missing memo or fake virtualization that the new library will reproduce. Diagnose before you re-platform.

- **"It only breaks in prod, so it's an environment/infra problem."** Prod-only grid bugs are usually *scale* and *latency* differences (real data volume, real network), not infra. Reproduce with a seeded large dataset and a throttled network locally before you go blaming the environment.

---

## When to stop debugging

A staff engineer knows that root-causing and stabilizing are different jobs, and that during an active incident the second comes first.

**Mitigate-first triggers.** If the bug is *destroying or corrupting data* — a bulk action hitting the wrong rows, edits clobbering each other, a delete with the wrong blast radius — stop root-causing and cut off the harm now: disable the bulk action, feature-flag off inline editing, or roll back the release. A data-corruption bug that stays live while you investigate compounds every minute. Likewise, if a performance regression is making the grid unusable for a segment of customers, roll back to the last good build first and diagnose from the safety of a working prod.

**Rollback vs forward-fix.** Roll back when the bug arrived with a recent deploy and the previous version was healthy — reverting is faster and safer than a hot forward-fix you haven't had time to reason through. Forward-fix only when rollback would lose something essential (a migration, other shipped work) and the fix is small and well-understood. When in doubt at scale, roll back; the grid being correct-but-behind beats fast-but-wrong.

**Preserve evidence while you stabilize.** The discipline that separates staff-level incident response: before you roll back or flip the flag, capture what you'll need to root-cause afterward, because rolling back destroys the reproduction. Save the Performance recording and the Network HAR from the broken state. Screenshot the wrong selected-count and the confirmation dialog. Copy the exact URL (its serialized state *is* the reproduction) and the logged server request/selection query the bad action ran against. Note the row count and dataset that triggered it. Then mitigate. You want to walk into the post-incident investigation holding the crime scene, not a memory of it — which is exactly why you logged the request contract and serialized state to the URL *before* the incident.

**Then, and only then, root-cause.** With prod stable and evidence in hand, reproduce against the seeded large dataset, walk the triage sequence, and fix the layer — not the symptom. Close the loop with a regression test (usually E2E, at real scale) so the same nightmare can't return unseen.

---

## See also

- [Tools](./tools.md) — the instrument panel this playbook drives.
- [Concepts ladder](./concepts.md) — the ten rungs whose failure modes appear here.
- Sibling guides: [Web Performance](../web-performance/_index.md) · [URL as State](../url-as-state/_index.md) · [Optimistic UI and Undo](../optimistic-ui-and-undo/_index.md) · [Accessibility](../accessibility/_index.md)
