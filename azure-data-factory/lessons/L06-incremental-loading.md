# Incremental Loading, Idempotency, and Backfills

> The whole game is: capture "current" once, at the top of the run, and never trust "now" again — everything else in this lesson is enforcing that one rule.

**Tier:** Intermediate
**Lesson handle:** You can draw the four-step watermark loop from memory, explain the exact ordering bug that silently drops rows, and state — without conflating them — the difference between a `ModifiedDate` column, SQL Change Tracking/CDC as a source-side mechanism, and ADF's top-level Change Data Capture factory resource.

The conceptual case for incremental-over-full loads (why you don't re-read the whole source table every night, cost and window-time tradeoffs, ETL vs ELT framing) lives in [../../data-engineering-warehousing/_index.md](../../data-engineering-warehousing/_index.md) and is not repeated here. This lesson is about how the watermark loop is actually *wired* in ADF — the specific activities, the specific ordering, and the specific way that ordering breaks.

## TL;DR

- Incremental loading in ADF is almost always a **watermark loop**: a control table holds "last value loaded," a Lookup reads it, a Copy pulls everything newer, a stored procedure MERGEs it in, and only *after* the MERGE succeeds does a second stored procedure advance the watermark.
- The single most important design decision: **capture the new watermark as the source's current max value at the START of the run** — not as `GETDATE()`/`utcnow()` at the end. Get this backwards and you permanently skip rows written mid-run.
- MERGE (upsert) on a business key is what makes the whole pipeline **idempotent** — you can rerun the same window twice and get the same result, which is what makes retries, reruns, and backfills safe operations instead of terrifying ones.
- A `ModifiedDate` watermark is blind to **deletes** and can be blind to hard-to-timestamp updates. Row-level visibility into inserts/updates/deletes comes from **SQL Change Tracking or SQL CDC on the source database** — a source-side mechanism, separate from anything ADF-branded.
- ADF also ships a top-level **Change Data Capture (CDC) factory resource** — a first-class object next to pipelines and datasets, configured with no pipeline authoring, and it is the *one* ADF construct that runs continuously instead of in discrete triggered batches. Don't conflate this with SQL CDC on the source, or with "CDC" used loosely to mean "any change-detection mechanism."
- **Backfill** is just a parameterized rerun of the same idempotent pipeline over an explicit date range — it's boring in a good pipeline and a nightmare in a pipeline that wasn't designed to be rerun.
- Late-arriving, out-of-order data is handled by deliberately **overlapping** the window you re-pull (a lookback), relying on MERGE's idempotency to make re-touching already-loaded rows harmless.

## Intuition

Think of the watermark loop like a bookmark in a very long book that someone else keeps writing new pages into while you're reading.

You don't mark your page as "wherever I am right now" the instant you finish a chapter — because while you were reading, the author may have inserted three new pages *behind* your bookmark that you hadn't gotten to yet. If you move your bookmark to "the last page in the book as of this second," you will never go back and read those three pages. They're gone from your process forever, even though they exist in the book.

Instead, the correct move is: before you start reading, note down "the book currently ends at page 412." Read until page 412. *Then* move your bookmark to 412 — not to "whatever page the book is on now," because more pages may have been added while you were reading chapters 380–412.

That's the entire lesson. Capture the boundary before you start moving, move up to that boundary, then advance the bookmark to that same boundary — never to "now."

## What's actually happening

### The four-step loop, in order

1. **Lookup: read the watermark.** A `Lookup` activity queries a small control table (commonly named something like `WatermarkTable` or `ControlTable`) for the last successfully loaded value for this source/table pair — typically a `MAX(ModifiedDate)` or a monotonically increasing key like an identity column or a `RowVersion`/`ROWVERSION` value that was captured last run.
2. **Lookup: capture the new watermark, right now, before touching the source rows.** A second `Lookup` (or the same one, restructured) queries the source for `SELECT MAX(ModifiedDate) FROM Source` **at this moment** — this is the new candidate watermark. It is captured as one of the very first things the pipeline does, before the Copy activity below runs.
3. **Copy: move the delta to staging.** A `Copy` activity selects rows where the watermark column is greater than step 1's value and less than or equal to step 2's captured value, landing them in a staging table (or staging blob, for a copy-to-staging pattern). Bounding the query with an upper limit — not just `> old watermark` — is what makes step 2's early capture actually matter; more on why below.
4. **Stored procedure: MERGE on business key.** A `Stored Procedure` activity runs a MERGE statement against the real target table, matching staging rows to target rows on the **business key** (not an ADF-generated surrogate, not the watermark column itself) — updating matches, inserting new rows.
5. **Stored procedure: advance the watermark — only after step 4 succeeds.** A second, separate `Stored Procedure` activity writes step 2's captured value into the control table as the new "last loaded" value, replacing what step 1 read.

Here's the loop as a picture:

```mermaid
sequenceDiagram
    participant CT as Control Table
    participant PL as Pipeline (ADF)
    participant SRC as Source Table
    participant STG as Staging Table
    participant TGT as Target Table

    PL->>CT: Lookup: last watermark (e.g. 2026-08-04 23:00)
    PL->>SRC: Lookup: MAX(ModifiedDate) right now (e.g. 2026-08-05 05:58)
    Note over PL: New watermark captured BEFORE copy runs
    PL->>SRC: Copy WHERE ModifiedDate > last AND <= new watermark
    SRC-->>STG: delta rows land in staging
    PL->>TGT: Stored Proc: MERGE staging INTO target ON business key
    Note over PL,TGT: Rows written to SRC during the copy are NOT in this batch
    PL->>CT: Stored Proc: advance watermark to captured value (only after MERGE succeeds)
    Note over CT: Rows written after the capture point will be picked up next run
```

*The watermark loop: capture-then-copy-then-merge-then-advance, in that exact order.*

### Why the ordering is the whole lesson

The bug that this lesson exists to prevent: a pipeline that captures the new watermark as `GETDATE()`/`utcnow()` taken **after** the Copy activity finishes (or worse, uses the trigger's scheduled time as the watermark). That looks harmless in testing because nothing is writing to the source concurrently. In production, at 2am, while your Copy activity is mid-flight pulling last night's trades, a late batch job or an upstream OLTP write lands three new rows in the source table with a `ModifiedDate` a few seconds *before* your Copy activity finishes. If your new watermark is "whatever time it is when the pipeline wraps up," those three rows now have a `ModifiedDate` earlier than your new watermark — but they were never included in the Copy's result set, because the Copy's query already ran. Next run, your `WHERE ModifiedDate > watermark` clause excludes them too, because the watermark you just wrote is now *later* than their timestamp. They are gone. Not delayed — permanently skipped, with no error, no failed activity, nothing in the monitoring pane to flag it. In a wealth management shop this is a position or a transaction that silently never reconciles, discovered (if you're lucky) by a human weeks later cross-checking a custodian statement.

Capturing the watermark candidate as `MAX(ModifiedDate)` read from the *source* at the *start* of the run closes this gap: anything written after that capture point, even mid-run, has a value greater than your new watermark and will simply be picked up cleanly on the *next* run. Nothing is lost — it's just one run later than you might have expected. That's the correct failure mode: a one-run delay, not a permanent gap.

### Idempotency comes from the MERGE, not from the Copy

The Copy activity by itself has no opinion about duplicates — if you ran the same Copy twice, you'd get the delta rows landed in staging twice (or, depending on sink settings, an insert failure on a second run). Idempotency — the property that rerunning the same logical operation twice produces the same end state as running it once — comes entirely from the stored procedure's MERGE matching on a **business key**: customer ID plus effective date, account plus transaction ID, whatever uniquely identifies a real-world fact. MERGE means "if a row with this business key already exists in the target, update it to match staging; if it doesn't, insert it." Run the same staging batch through that MERGE ten times and the target ends up identical to running it once.

This is precisely why rerun-from-failed-activity (covered properly in [./L09-monitoring-and-operations.md](./L09-monitoring-and-operations.md)) is only safe to click when the underlying load is built this way. If your "incremental load" instead did a blind `INSERT INTO target SELECT * FROM staging`, rerunning it after a partial failure duplicates every row that made it through the first time. The MERGE is the entire reason a 2am on-call rerun is a shrug instead of a data-integrity incident.

### File sources: last-modified filtering instead of a watermark column

For file-based sources (a blob container, an SFTP drop, an on-prem file share reached via the self-hosted IR), there's usually no `ModifiedDate` column to query — but the file system itself has a last-modified timestamp per file. ADF's file-based datasets support filtering by a modified-date range at the Copy activity level, so the same shape of loop applies: read the last-processed cutoff from the control table, capture "now" (or more precisely, the max last-modified timestamp actually observed among files at the start of the listing operation) as the new candidate, copy files whose last-modified falls in that window, and only advance the control-table cutoff after the downstream load succeeds. The ordering hazard is identical: a file that finishes uploading to the share mid-run, with a last-modified timestamp technically inside your window but discovered by the file listing after your candidate watermark was already fixed, needs to be safely deferred to next run rather than silently missed — which is exactly why the candidate is captured before the listing/copy step, not derived from it afterward.

### Why a ModifiedDate watermark cannot see deletes

A watermark column tells you about rows that were **inserted or updated** since last time. It says nothing about rows that were **deleted**. If a row existed with `ModifiedDate = X`, got deleted at `time Y > X`, your `WHERE ModifiedDate > last_watermark` query never sees it — it's just gone from the source, with no trace in the column you're filtering on. Your target table will happily keep serving a row that no longer exists upstream, forever, unless something else tells you it was deleted.

This is a real and common gap even in shops that think they've "solved" incremental loading — a `ModifiedDate`-based pipeline handles inserts and updates perfectly and quietly diverges from the source on deletes, sometimes for years, until a reconciliation report catches a row count mismatch.

The fix is to bring in a mechanism that captures **row-level change events**, including deletes, as an input:

- **SQL Change Tracking** — a lightweight, version-number-based feature on the source SQL Server/Azure SQL database that tracks *which rows changed* (insert/update/delete) since a given version, without storing full before/after values.
- **SQL CDC (Change Data Capture)** — a heavier feature on the source database that captures full before/after row images of changes into change tables, at the cost of more storage and overhead on the source.

Both of these are **source-database features**, configured on SQL Server or Azure SQL itself, that a Copy activity (or Data Flow) can then query as an input — ADF is consuming their output, not implementing them. This is the piece that most candidates get fuzzy on, so keep the sentence sharp: *SQL Change Tracking and SQL CDC are database-side mechanisms that make deletes and precise change history visible; a `ModifiedDate` column is an application-side convention that cannot.*

### The ADF-level Change Data Capture (CDC) factory resource — a distinct thing

Do not conflate the above with ADF's own **Change Data Capture resource**. This is a top-level object in the factory — sitting alongside Pipelines, Datasets, Data Flows, and Triggers in the ADF authoring tree, not a checkbox inside a Copy activity. It is configured as a guided experience: pick a source, optionally add a light transform, pick a destination, and that's it — **no pipeline authoring required**. You are not building a watermark loop by hand for this pattern; the CDC resource *is* the pattern, packaged.

The property that makes it genuinely different from everything else in ADF: it is **the one construct in the entire product that runs continuously**, rather than firing as a discrete, triggered batch run. Every pipeline in ADF — no matter how it's triggered (schedule, tumbling window, event) — executes as a run that starts, does its work, and ends. The CDC resource instead stays "on," polling for and forwarding changes at a **configurable latency** (how frequently it wakes up to check for new changes) — closer to a continuously-running micro-batch/streaming process than to a triggered pipeline run. Billing follows that shape too: while it's actively processing, only a small General Purpose data-flow compute footprint (on the order of a handful of vCores) is billed — qualitatively cheap relative to spinning up a full Mapping Data Flow cluster, but still a real, continuous cost line rather than a per-run charge, which is worth flagging to whoever owns the Azure bill.

So, three distinct things, one word "change," and this is the sentence that separates them cleanly for an interview:

> "`ModifiedDate` filtering is an application-level convention I write myself. SQL Change Tracking/CDC is a source-database feature that gives me row-level change visibility including deletes, which I feed into my own pipeline as an input. ADF's Change Data Capture resource is a completely separate, top-level factory object — a no-code, continuously-running source-to-destination artifact, not something I'd hand-build a watermark loop inside of."

### Backfill: the same idempotent pipeline, parameterized over a range

A backfill is not a special pipeline. It's the same idempotent, MERGE-based load, invoked with explicit start/end parameters instead of "read the watermark, copy to current max" — because you already know the exact range you need re-loaded (a source system was down for three days, a bug in a prior release corrupted two weeks of loads, a new table is coming online and needs twelve months of history). Concretely this usually means:

- Adding pipeline parameters like `@pipeline().parameters.windowStart` / `@pipeline().parameters.windowEnd`, defaulting to the watermark-loop behavior when not supplied, but overridable for a manual/backfill invocation.
- Driving the Copy activity's filter predicate off those parameters instead of the Lookup-derived watermark when they're present.
- Deliberately **not** touching the control table's stored watermark during a backfill run unless the backfill covers the most recent window — you don't want a historical backfill for January to accidentally rewind your "current" watermark backward.
- Running the backfill as one or several `Execute Pipeline` invocations from a small driver (or via the metadata-driven ForEach pattern from [./L04-control-flow-metadata-driven.md](./L04-control-flow-metadata-driven.md)) iterating day-by-day or week-by-week over the historical range, rather than one giant single-shot pull that risks timing out or overwhelming the source.

This is exactly why idempotency isn't a nice-to-have property — it's the thing that makes "just rerun January 3rd through January 17th" a five-minute operation instead of a multi-hour manual reconciliation exercise involving deleting rows by hand and hoping you got the boundaries right.

### Late-arriving and out-of-order data: overlap the window on purpose

Some sources genuinely deliver rows late relative to their own logical timestamp — a custodian file processed at 11pm might contain a correction to a trade that logically happened three days ago, stamped with an old business date but a recent `ModifiedDate`; or a distributed upstream system commits out of strict timestamp order under load. A watermark loop that trusts a hard boundary with zero slack will occasionally miss rows that land just past where the previous run's watermark was fixed, if the source's write-visibility isn't perfectly synchronized with its own timestamp column.

The standard mitigation is a deliberate **lookback overlap**: instead of querying strictly `> last_watermark`, subtract a small buffer — re-pull, say, the last hour or the last day in addition to the new delta — and let the MERGE's business-key matching harmlessly re-update rows that were already loaded correctly. The overlap costs a bit of redundant I/O; it buys protection against a class of silent-miss bugs that are otherwise very hard to detect, because nothing fails, nothing errors, a row is just quietly one run late or entirely absent. The size of the overlap is a judgment call informed by how badly out-of-order the specific source is known to be — a well-behaved Azure SQL OLTP source might need none; a batch file drop from an external custodian with its own timezone quirks might justify a 24-hour lookback.

## The workflow (copy this)

1. **Design the control table first**, before touching ADF. Minimum columns: `TableName` (or `SourceKey`), `LastWatermarkValue`, `LastRunId`, `LastUpdatedUtc`. One row per source table being incrementally loaded.
2. **Build the "get last watermark" Lookup activity** against the control table, filtered to the current table's row. Reference its output downstream as `@activity('LookupLastWatermark').output.firstRow.LastWatermarkValue`.
3. **Build the "get new watermark" Lookup activity** immediately after, querying `SELECT MAX(ModifiedDate) AS NewWatermark FROM <source>` (or the equivalent for a file source, a max last-modified query). This must run — and its query must execute — before the Copy activity below, not be derived from the Copy's own output afterward.
4. **Build the Copy activity**, source query parameterized with both watermark values, e.g. a query like `SELECT * FROM Source WHERE ModifiedDate > '@{activity('LookupLastWatermark').output.firstRow.LastWatermarkValue}' AND ModifiedDate <= '@{activity('LookupNewWatermark').output.firstRow.NewWatermark}'`, sinking to a staging table (or staging blob if you're bulk-loading per [./L03-copy-activity.md](./L03-copy-activity.md)).
5. **Build the MERGE stored procedure**, invoked via a Stored Procedure activity, matching staging to target on the business key, handling insert-or-update in one statement.
6. **Build the watermark-advance stored procedure**, invoked via a second Stored Procedure activity, writing the *captured* new-watermark value (not a fresh `GETDATE()`) into the control table — and wire it with a **Success** dependency condition off the MERGE step, so it only runs after the MERGE completes without error.
7. **Parameterize the whole pipeline** for table name / source query / target table so it slots into the metadata-driven ForEach pattern from [./L04-control-flow-metadata-driven.md](./L04-control-flow-metadata-driven.md) rather than being copy-pasted per table.
8. **Add backfill parameters** (`windowStart`, `windowEnd`) with sensible defaults so the exact same pipeline definition serves both the nightly incremental run and a manual historical backfill invocation.
9. **Decide, in writing, on lookback overlap** for this specific source based on how out-of-order its writes are known to be, and bake the overlap into the Copy activity's lower-bound expression.
10. **If the source needs delete-visibility**, evaluate turning on SQL Change Tracking or SQL CDC on the source database (a DBA conversation, not an ADF-only decision) and design a separate delete-reconciliation step (comparing target keys against the change-tracking output, or issuing deletes flagged by CDC) rather than assuming the MERGE alone handles it — MERGE without an explicit `WHEN NOT MATCHED BY SOURCE THEN DELETE` clause (used cautiously, and usually scoped tightly) will not remove rows on its own.

## Produce the artifact

Build (in a scratch SQL Server / Azure SQL database, or written out as SQL scripts if you don't have a sandbox) the three pieces of this loop end to end:

1. A `ControlTable` DDL script plus seed row.
2. A `MergeStagingIntoTarget` stored procedure that does a real MERGE on a business key you define (e.g., a fake `Trades` table keyed on `AccountId, TradeId`).
3. A written-out (not necessarily executed) ADF pipeline JSON skeleton — or a plain-English activity list if you don't have a live ADF factory to build in — showing the five activities in order with their dependency conditions: Lookup → Lookup → Copy → Stored Procedure (MERGE) → Stored Procedure (advance watermark), with the last step's dependency condition set to **Success** on the MERGE step.

Then write one paragraph, in your own words, answering: "If someone swapped step 2 to run *after* the Copy activity instead of before it, what specific rows get lost, and why would nothing in monitoring show it?" If you can answer that without looking back at this lesson, you own the rung.

## Pitfalls

- **Watermark captured after the Copy runs (or from the trigger's scheduled time).** The tell: data-quality audits occasionally find a row that exists in the source but never appears in the target, with no failed activity run anywhere in the pipeline's history — because nothing failed; the row was just excluded from every future query's `WHERE` clause. This is the ordering bug from "What's actually happening," and it's the most common real-world incremental-loading defect.
- **Advancing the watermark before confirming the MERGE succeeded.** The tell: a pipeline run partially fails (the MERGE stored procedure errors out on a deadlock or a data-type mismatch) but the control table still shows the run as complete, because the watermark-advance step wasn't gated on the MERGE's success. The next run's delta query now silently skips exactly the rows that failed to load.
- **Treating the business key as the watermark column, or vice versa.** The watermark column exists purely to bound *which rows to pull*; the business key exists purely to decide *insert vs. update* in the MERGE. Conflating them (e.g., MERGE-matching on `ModifiedDate`) produces duplicate rows the moment two records share a timestamp, or update-clobbering when a stale reload overwrites a business key with older data.
- **No lower bound on the delta query.** A Copy filter of `WHERE ModifiedDate > last_watermark` with no upper bound re-reads everything written since last run *up to whenever the query happens to execute* — which reintroduces the exact race condition the watermark loop exists to prevent, just moved one layer down.
- **Assuming `ModifiedDate` filtering handles deletes.** The tell: a reconciliation report shows the target has more rows than the source, growing slowly over time, with no obvious cause — rows deleted upstream just never get removed downstream because nothing in a pure watermark loop ever looks for them.
- **Backfill accidentally rewinds the "live" watermark.** Running a historical backfill through logic that unconditionally writes to the control table can reset "last loaded" back to an old date, causing the *next* scheduled incremental run to re-pull a huge unintended range. Backfill logic should update the control table only when it's explicitly extending the live watermark forward, not whenever it runs at all.
- **No lookback overlap on a source known to write out of order**, or a "safety" overlap so large it triples the daily delta volume for no measured reason (an unmonitored guess rather than a sized decision) — go back to the source system's actual observed lateness before choosing a window rather than picking a number that "feels safe."
- **ForEach fan-out over many tables running this loop in full parallel against one on-prem SQL Server through a single self-hosted IR** — covered in depth in [./L04-control-flow-metadata-driven.md](./L04-control-flow-metadata-driven.md), but worth flagging here too: an incremental loop's Lookup-then-Copy-then-Lookup-then-Copy pattern, multiplied by fifty tables running concurrently, is a source-capacity problem before it's an ADF problem.

## Common misconception

> "I have a `ModifiedDate` column and I filter on it — that's Change Data Capture."

No. A `ModifiedDate` filter is application-level convention with no visibility into deletes and no formal guarantee of completeness. SQL Change Tracking / SQL CDC are actual database features that track row-level changes including deletes. And ADF's Change Data Capture resource is a distinct, top-level, continuously-running factory object entirely separate from either. All three get called "CDC" casually in conversation; in an interview, keep them separated.

> "Advancing the watermark to `GETDATE()`/the pipeline's start time is basically the same as capturing the source's max value — it's close enough."

It is not close enough. `GETDATE()` is a clock reading with no relationship to what's actually in the source table; the source's `MAX(ModifiedDate)` is a fact about the data itself. The gap between the two is exactly the window in which a row can be written, missed by the Copy, and then permanently excluded because the watermark moved past it. This gap can be seconds most nights and catastrophic on the one night it matters.

> "Idempotency is an ADF feature I turn on."

Idempotency isn't a checkbox anywhere in ADF. It's a property of the MERGE logic you write, specifically that it matches on a real business key and treats every invocation as safe to repeat. ADF gives you the orchestration primitives (Copy, Stored Procedure, parameters) to build an idempotent loop; it doesn't provide idempotency for you.

## Check yourself

<details><summary>Why must the "new watermark" value be captured from the source at the start of the run, rather than computed as the current time when the pipeline finishes?</summary>

Because rows can be written to the source *during* the run — after the Copy activity's query has already executed. If the new watermark is set to "now" at the end of the run, those late-arriving rows get a `ModifiedDate` earlier than the new watermark but were never included in this run's Copy, and the next run's `WHERE ModifiedDate > watermark` filter will exclude them too — permanently skipping them with no error anywhere. Capturing the source's actual `MAX(ModifiedDate)` at the start, before the Copy runs, guarantees anything written after that point simply waits for the next run instead of disappearing.

</details>

<details><summary>What makes an incremental-load pipeline "idempotent," and which specific activity is responsible for that property?</summary>

Idempotency — safely rerunnable, same result no matter how many times it runs — comes from the MERGE (upsert) logic in the stored procedure that loads staging into the target, matching rows on a business key. Insert if the key doesn't exist, update if it does. The Copy activity and the watermark Lookups have no opinion about duplicates on their own; the MERGE step is what absorbs a rerun without creating duplicate or corrupted rows.

</details>

<details><summary>Why can't a `ModifiedDate`-based watermark ever detect a deleted row, and what two source-side mechanisms fill that gap?</summary>

A watermark filter only ever asks "what changed since X," where "changed" means a row with a `ModifiedDate` greater than X exists in the source right now. A deleted row has no `ModifiedDate` to compare — it's simply absent from the result set, indistinguishable from a row that was never touched. SQL Change Tracking (lightweight, version-based) and SQL CDC (heavier, captures before/after row images) are source-database features that explicitly log deletes as change events, giving a downstream pipeline something concrete to act on.

</details>

<details><summary>Name three distinct things that all get casually called "CDC" in ADF conversations, and the one-sentence difference between each.</summary>

(1) `ModifiedDate`/last-modified filtering — an application-level convention, no delete visibility, hand-built by you. (2) SQL Change Tracking / SQL CDC — a source-database feature giving row-level change visibility including deletes, consumed by ADF as an input. (3) ADF's top-level Change Data Capture factory resource — a no-code, guided source→destination artifact and the one ADF construct that runs continuously rather than in discrete triggered batch runs.

</details>

<details><summary>What is a backfill, mechanically, and why does an idempotent pipeline make backfills low-risk?</summary>

A backfill is the same watermark-loop pipeline invoked with explicit start/end date parameters instead of deriving its range from the control table — e.g., "reload January 3rd through January 17th" as pipeline parameters driving the Copy activity's filter. Because the MERGE step is idempotent, rerunning that range as many times as needed produces the same correct end state every time, so a backfill is just "run this pipeline again with different parameters" rather than a bespoke, risky, hand-checked operation.

</details>

<details><summary>What problem does a lookback overlap solve, and what property of the pipeline makes it safe to re-pull rows you've already loaded?</summary>

It solves late-arriving or out-of-order data — rows whose write-visibility on the source doesn't line up cleanly with the timestamp the watermark filter trusts, which can otherwise slip past a hard watermark boundary and get missed. Deliberately re-pulling a small overlapping window (e.g., the last hour or day, in addition to the new delta) catches those stragglers. It's safe specifically because the MERGE is idempotent on business key — re-touching an already-correctly-loaded row just updates it to the same values, at the cost of a bit of redundant I/O.

</details>

## Terms used

- Watermark — see [../dictionary.md](../dictionary.md)
- MERGE / upsert — see [../dictionary.md](../dictionary.md)
- Idempotency — see [../dictionary.md](../dictionary.md)
- Business key — see [../dictionary.md](../dictionary.md)
- Change Data Capture (CDC) — see [../dictionary.md](../dictionary.md)
- SQL Change Tracking — see [../dictionary.md](../dictionary.md)
- Control table — see [../dictionary.md](../dictionary.md)
- Backfill — see [../dictionary.md](../dictionary.md)
- Staging table — see [../dictionary.md](../dictionary.md)

## Going deeper

- [./L04-control-flow-metadata-driven.md](./L04-control-flow-metadata-driven.md) — the Lookup/ForEach/parameter machinery this lesson's pipeline is built from, and the ForEach parallelism trap that bites hardest on exactly this kind of per-table incremental loop.
- [./L05-transformation-options.md](./L05-transformation-options.md) — why the MERGE step is usually a Stored Procedure activity rather than a Mapping Data Flow, and when that choice flips.
- [./L07-triggers-and-scheduling.md](./L07-triggers-and-scheduling.md) — tumbling window triggers add their own per-window state and rerun semantics, which interacts with (and can substitute for parts of) the watermark loop's bookkeeping.
- [./L09-monitoring-and-operations.md](./L09-monitoring-and-operations.md) — rerun-from-failed-activity is only a safe button to press on top of the idempotency this lesson builds.
- [../../data-engineering-warehousing/_index.md](../../data-engineering-warehousing/_index.md) — the conceptual companion guide: ETL vs ELT, dimensional modeling, and why incremental loading matters in the first place, none of which is re-taught here.
