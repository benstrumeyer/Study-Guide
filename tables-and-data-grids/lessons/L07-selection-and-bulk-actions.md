# Selection and Bulk Actions Across Pages
> Selection is not a list of rows — it's a query, or select-all silently means "select the 50 I've loaded."

**Tier:** 7/10 - Selection and Bulk Actions Across Pages | **Lesson handle:** `selection-and-bulk-actions`

## Intuition

Picture an inbox with 40,000 rows behind a server-driven grid (rung 5 built the pipe; rung 6 made the state survive). The user filters to `status = spam`, sees 40,000 results, and clicks the header checkbox. A dialog offers "Select all 40,000 matching rows." They click it, then hit "Delete."

Now ask: what data structure just represented "all 40,000 rows"? The grid never loaded them — it loaded one page of 50. If selection is `Set<rowId>`, the client would have needed 40,000 IDs in memory before the user could even click delete, which means fetching all matching rows just to know their IDs. That defeats the entire point of server-driven data.

The fix is a mental model shift: selection is not a set of rows, it is a **query plus exceptions**. "All rows matching this filter, except the 3 I've since unchecked." That's the whole lesson. Everything else — the bulk action endpoint, the partial-failure UI, the confirmation copy — falls out of taking that model seriously.

## What's actually happening

### Why `Set<rowId>` breaks

A plain `Set<string>` of selected IDs works perfectly for client-side tables (rung 3) because every row is already in memory — you can enumerate them. Once the server owns the dataset (rung 5), the client only ever holds the current page. A `Set` can only contain IDs it has *seen*. Rows on unfetched pages literally cannot be added to it. So "select all" over a `Set` can only ever mean "select all rows I've scrolled past so far" — which is a bug wearing a feature's clothes. Users don't distinguish "select all 40,000" from "select all I can see"; they expect the button to mean what it says.

### The query-based model

Represent selection as:

```
selection = {
  mode: "include" | "exclude",
  filter: <the current query's filter/sort params, or a saved snapshot of them>,
  ids: Set<rowId>   // exceptions to the mode
}
```

Two modes cover every case:

- **`include` mode** (the default/normal case): `ids` is a small set of individually-checked rows. Selection = exactly those IDs. This is what you already had — a plain set, just labeled.
- **`exclude` mode**: entered when the user clicks "select all N matching rows." Selection = "every row matching `filter`, except the IDs in the exclude set." Unchecking a row while in this mode adds it to `ids`; re-checking it removes it.

This is the same trick as "select all emails in this label, except these 3 I unstarred." It lets the client represent an unbounded selection with a bounded, small data structure — you never need the full ID list on the client.

```mermaid
stateDiagram-v2
    [*] --> include: default
    include --> include: check/uncheck individual row
    include --> exclude: click "select all N matching filter"
    exclude --> exclude: uncheck a row (adds to exceptions)
    exclude --> include: click "clear selection"
    exclude --> include: filter changes (selection resets)
```

**Selection has exactly two shapes — a short include-list, or "everything minus a short exclude-list" — never a full enumeration.**

### What the server needs

The bulk-action request sends the *selection descriptor*, not a row list:

```
POST /widgets/bulk-delete
{
  "selection": {
    "mode": "exclude",
    "filter": { "status": "spam", "search": "" },
    "excludeIds": ["w_042", "w_119"]
  }
}
```

The server re-runs the filter query server-side (it already knows how — it's the same query the grid uses for pagination) and applies the action to every matching row minus the excluded IDs. This also fixes a subtler correctness problem: the set of rows matching a filter can change between when the user clicked "select all" and when the request lands (new rows arrive, others get filtered out by a background process). Re-deriving the row set from the filter at execution time means the action always operates on "what matches *right now*," which is the only sane definition of "all 40,000 rows" when the underlying data is live.

> **Common misconception:** "Select all" should mean "select the rows currently rendered." It doesn't — or shouldn't. If your UI presents a count ("40,000 results") and an "all" checkbox, users expect "all" to mean the count they were just shown, not the ~50 rows sitting in the DOM. If you only support page-level select-all, say so explicitly in the UI ("Select all 50 on this page") rather than implying a broader claim you can't back up.

### Bulk actions and honest partial failure

Once selection can span thousands of rows, the action itself can no longer be a single atomic client-side operation — you can't optimistically flip 40,000 rows in the UI and roll back all-or-nothing (rung 8's optimistic-save pattern doesn't scale to this). Real bulk operations against real systems partially fail: permission checks reject some rows, foreign-key constraints block others, a downstream service times out midway through.

Treat the bulk action as a job, not a synchronous call, once row counts get large enough that a request could run past a reasonable timeout:

```mermaid
sequenceDiagram
    participant U as User
    participant C as Client
    participant S as Server
    U->>C: Confirm "Delete 40,000 matching"
    C->>S: POST /bulk-delete {selection}
    S-->>C: 202 Accepted {jobId}
    C->>C: Show progress indicator
    loop poll or subscribe
        C->>S: GET /jobs/{jobId}
        S-->>C: {status: running, processed: 12000, failed: 3}
    end
    S-->>C: {status: done, succeeded: 39997, failed: 3, failures: [...]}
    C->>U: "39,997 deleted. 3 failed — view details"
```

**A bulk action reports a job that finishes with real succeeded/failed counts, not a boolean "it worked."**

Design the response contract around three honest states, not two:

| Outcome | What the UI must show | What it must NOT show |
|---|---|---|
| Full success | "40,000 rows deleted." | Silent success with no count |
| Full failure | "0 of 40,000 deleted. [reason if known]" | A generic "Something went wrong" with no row count |
| Partial failure | "39,997 deleted, 3 failed. [View the 3 / retry / export failures]" | Rounding up to "Done" and hiding the failures |

Partial failure is the case teams skip because it's annoying to design for, and it's the case that erodes trust fastest — a user who bulk-archives 500 tickets and is told "Done" when 4 silently didn't move will eventually find those 4 and stop trusting the bulk button entirely. At minimum, surface the failed count and give a path to see *which* rows failed and why (a downloadable list, or a follow-up filtered view like "show failed rows from job #123").

### Selection across state changes

Selection interacts with everything else the table already tracks (rung 6). A few rules keep it coherent:

- **Filter changes while something is selected** → in `exclude` mode this is ambiguous (does the exclude set apply to the new filter's row set?). The safe default is to clear selection on filter change and tell the user why ("Selection cleared — filter changed"). Don't silently carry a selection query into a filter it wasn't built for.
- **Sort changes** don't affect selection — selection is defined by filter, not order — so sort changes should leave selection intact.
- **Pagination** never affects selection in either mode; that's the entire point of the model.
- **Selection is not part of the shareable URL state** from rung 6. It's transient, per-session UI state, not a "view" someone else should land on.

## The workflow (copy this)

1. Model selection as `{ mode: 'include'|'exclude', filter, ids: Set<rowId> }`, not a bare `Set<rowId>`.
2. Row checkbox toggles: in `include` mode, add/remove from `ids`. In `exclude` mode, add/remove from `ids` (the exception set) — same code path, inverted meaning.
3. Header checkbox states: unchecked (nothing selected), checked (this page fully selected, but not necessarily "all"), indeterminate (some but not all of this page). After selecting all rows currently on-page, show a banner: *"All 50 on this page selected. Select all 40,000 matching rows?"* — a real link, not an assumption.
4. Clicking that link flips `mode` to `'exclude'`, snapshots the current `filter`, and clears `ids`.
5. Compute the displayed selection count from `filter` (server-reported total) and `ids.size`, adjusted by mode — never by enumerating rows client-side.
6. Bulk action button sends `{ mode, filter, ids }` to the server; never sends an ID list assembled from unloaded pages.
7. Server re-executes the filter query at action time, applies/excludes per `mode`/`ids`, and processes as a trackable job for anything beyond a small row count.
8. Client shows job progress, then a final summary with explicit succeeded/failed counts and a way to inspect failures.
9. Clear selection on: action completion, filter change, or explicit user action — never leave a stale selection silently pointing at rows that no longer match anything.

## Produce the artifact

Design the selection descriptor and the bulk-action contract for one grid you're building or have built. Write out:

1. The TypeScript (or equivalent) type for the selection state, matching the `mode`/`filter`/`ids` shape above.
2. The exact header-checkbox states and the copy for the "select all N matching" banner.
3. The bulk-action request/response shapes, including the job-status polling contract and the partial-failure payload shape (what does a single failure entry contain — row id, reason?).
4. One paragraph on what happens to selection when the filter changes mid-selection, stated as a rule, not left implicit.

This is a design artifact, not a full implementation — but it should be concrete enough that a teammate could implement the client and server sides from it without further questions.

## Pitfalls

- **Building `Set<rowId>` first and bolting "select all" on later.** The include/exclude duality is much harder to retrofit than to design in from the start — do it now even if you only ship `include` mode initially.
- **"Select all" silently capping at the loaded page.** If you can't support true cross-page selection yet, say "Select all 50 on this page" in the UI. Don't let a button imply a scope it doesn't deliver.
- **Sending a full ID array to the server for large selections.** If your "select all 40,000" implementation fetches all 40,000 IDs client-side just to POST them back, you've defeated server-driven pagination for the sake of a checkbox. Send the query, not the IDs.
- **Synchronous bulk endpoints that time out.** A bulk delete of 40,000 rows run as one blocking HTTP request will hit a gateway timeout on real infrastructure. Anything unbounded in row count needs a job/async pattern.
- **Reporting "Done" on partial failure.** Rounding 39,997/40,000 up to "Done" is a trust-destroying shortcut. Always report the real counts.
- **Re-executing destructive actions is not idempotent by default.** If a bulk job is retried (client reconnect, network blip), make sure re-running it against already-processed rows doesn't double-charge, double-send, or error the whole batch — design the server action to be safe to re-run on the same selection.
- **Forgetting selection needs a stale-filter guard.** If the filter changes after a selection was made in `exclude` mode, the old exclude set was computed against a different row universe. Clear it rather than silently reinterpreting it.
- **No path to inspect failures.** "3 failed" with no way to see which 3 or why forces the user to manually diff 40,000 rows. Always give a filtered view or export of just the failures.

## Terms used

- **Selection descriptor** — the data structure representing what's selected: mode, filter snapshot, and exception IDs, as opposed to an enumerated row list.
- **Include mode** — selection defined as an explicit small set of chosen row IDs.
- **Exclude mode** — selection defined as "everything matching a filter, except these IDs."
- **Bulk action** — an operation (delete, archive, tag, export) applied to every row in a selection, potentially spanning thousands of rows across unloaded pages.
- **Partial failure** — a bulk action outcome where some rows succeeded and some failed, requiring the UI to report both counts honestly rather than collapsing to a single success/fail boolean.
- **Idempotency** — a retried operation produces the same end state as running it once; needed so a resumed/retried bulk job doesn't double-apply.
- **Job/async pattern** — server accepts a long-running request immediately (e.g. `202 Accepted`) and returns a job ID the client polls or subscribes to for progress and final results.

## Going deeper

- Compare how large product inboxes phrase the "select all across pages" prompt (Gmail's "Select all conversations that match this search" is the canonical example) — the copy choice communicates scope honestly and is worth studying directly in a live product rather than from a description here.
- Look at how your job queue or background-worker system (if you already have one) reports partial completion — you may be able to reuse its progress/result contract instead of inventing a bespoke one for bulk table actions.
- If your bulk actions are destructive (delete, mass-reassign), research your system's undo/audit-log strategy before shipping cross-page select-all — the blast radius of a mis-scoped filter is much larger than a mis-scoped page.

## Check yourself

<details><summary>Answers</summary>

1. **Why can't `Set<rowId>` alone represent "select all 40,000 rows matching this filter" in a server-driven grid?**
   Because the client only has IDs for rows it has fetched (one page at a time); a `Set` can't contain IDs it has never seen, so it can only ever represent "everything loaded so far," not the full server-side result set.

2. **What are the two selection modes, and what does each one store?**
   `include` mode stores the small set of explicitly checked row IDs — selection equals that set. `exclude` mode stores a filter snapshot plus a small set of exception IDs — selection equals everything matching the filter, minus the exceptions.

3. **Why should the server re-run the filter query at the moment the bulk action executes, rather than trusting a row list gathered earlier?**
   Because the underlying data can change between selection and execution (rows added/removed/altered), and because sending 40,000 IDs from client to server defeats server-driven pagination. Re-deriving "what matches now" from the filter keeps the action correct and keeps the payload small.

4. **A bulk delete of 500 rows reports "Done." Three rows were actually left undeleted due to a permission check. What's wrong with that response, and what should it say instead?**
   Rounding partial failure up to full success hides real state from the user and erodes trust once they discover the leftover rows. It should report "497 deleted, 3 failed" with a way to inspect which 3 failed and why.

5. **The user has 40,000 rows selected in `exclude` mode. They change the filter. What should happen to the selection, and why?**
   Selection should clear (with a visible reason), because the exclude set was computed against the old filter's row universe — carrying it into a new filter silently reinterprets it against a set of rows it was never designed for.

</details>

## TL;DR

- Selection across a server-driven grid is a **query plus exceptions**, not a `Set<rowId>` — a plain set can only ever hold rows the client has already fetched.
- Two modes cover everything: **include** (a short explicit list) and **exclude** (a filter snapshot plus a short exception list) — never a full row-ID enumeration.
- "Select all N matching" must be an explicit user action distinct from "select this page," with UI copy that states the real scope.
- Send the **selection descriptor** (mode, filter, exception IDs) to the server; let the server re-run the filter and derive the actual row set at execution time.
- Large bulk actions are **jobs**, not synchronous calls — accept immediately, process async, report progress.
- Report **real succeeded/failed counts** on completion; never collapse partial failure into a blanket "Done."
- Give users a way to **inspect and act on failures** (view/export/retry), not just a failure count.
- Bulk server-side actions should be **idempotent** enough to survive a client retry without double-applying.
- Clear or explicitly re-scope selection on filter change; leave it untouched across sort and pagination changes.
- Selection is transient session state — it does not belong in the shareable URL state from the previous rung.
