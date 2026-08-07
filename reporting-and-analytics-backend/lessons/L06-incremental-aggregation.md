# Incremental aggregation
> Refresh rollups by folding in only the rows that arrived since the last run, merging them idempotently — and know which measures tolerate that and which don't.

**Tier:** 6/10 - Incremental aggregation | **Lesson handle:** `incremental-aggregation`

## Intuition

Lesson 5 gave you rollup tables and materialized views: precompute the dashboard's answer so the read is cheap. But precomputed answers go stale the moment new orders land, and "just recompute the whole thing" is exactly the expensive scan you built the rollup to avoid — it just moves the cost from query-time to refresh-time, on a timer, forever.

Incremental aggregation is the fix: instead of recomputing `daily_revenue` for all of history every five minutes, you compute it for the rows that changed since the last refresh, and merge those results into what's already there. The full recompute becomes a rare fallback, not the steady-state operation.

This sounds like a small optimization. It's actually where rollups stop being a toy and start being infrastructure, because two hard problems show up the moment you go incremental:

1. **Not every aggregate can be merged.** `SUM` and `COUNT` combine cleanly across batches. `COUNT DISTINCT` and percentiles do not — merging two partial "distinct counts" without extra machinery gives you a wrong number, silently.
2. **Data doesn't arrive in order, and it doesn't arrive once.** A watermark tells you "I've processed everything up to here" — until a refund posts three days late, or someone corrects a $50,000 typo on last month's invoice, and "everything up to here" was wrong.

Get this lesson right and your rollups stay cheap *and* correct as they scale. Get it wrong and you get a dashboard that's fast, wrong, and — worse — wrong in a way nobody notices until finance asks why the numbers don't reconcile.

## What's actually happening

### The high-watermark refresh loop

A **watermark** is just a saved position: "the last row (or timestamp, or ID) I have already folded into the rollup." Each refresh cycle:

1. Read the current watermark (e.g., `last_processed_updated_at = 2026-07-14 09:00:00`).
2. Query the source for rows with `updated_at > watermark` (not `created_at` — you need rows that *changed*, including edits to old rows, which is the seed of the late-data problem below).
3. Aggregate that delta batch by the rollup's grain (day, customer, product — whatever the rollup key is).
4. **Merge** the delta into the existing rollup row for that key, rather than overwriting it.
5. Advance the watermark to the max timestamp seen in this batch.

Step 4 is where "merge" has to mean something specific: for an additive measure like revenue, merging a new day's partial sum into an existing rollup row is `rollup.total = rollup.total + delta.total`. That's an `UPDATE ... SET total = total + :delta` or, in a columnar/OLAP engine, a partition-level upsert. Either way, the operation must be **idempotent** — if the refresh job crashes after writing but before advancing the watermark, and it re-runs the same batch, the result must be identical to running it once. `total = total + delta` is *not* idempotent if you re-add the same delta twice. The idempotent version keys the merge by watermark position (or uses `MERGE`/`UPSERT` with a natural key and a "replace this partition's value" semantic, not "add to this partition's value") — more on the two strategies below.

### Two ways to make the merge idempotent

**Replace-partition (recompute the bucket, not the delta):** if your rollup grain is `(day, product)`, and the delta batch touches July 14th, don't add to July 14th's existing total — recompute July 14th's total *from all source rows for July 14th* and overwrite the rollup row. This is naturally idempotent (re-running gives the same answer) and handles late/corrected data for free, at the cost of touching more source rows than the strict delta (you rescan the whole bucket, not just the new rows).

**Additive delta (add only the new rows' contribution):** compute `SUM(revenue)` over just the new rows since the watermark, and add it to the existing rollup value. Cheaper per refresh (you scan only new rows), but only safe if you can guarantee each source row is counted exactly once across all time — which means you need exactly-once watermark advancement (transactionally tied to the merge write) or a dedup key.

Most production systems use replace-partition at a coarse grain (e.g., "always recompute today's bucket in full, but never touch yesterday's") — cheap because "today" is small, safe because a full bucket recompute can't double-count.

```mermaid
flowchart TD
    A["Read watermark: last processed position"] --> B["Query source: rows changed since watermark"]
    B --> C{"Any rows past watermark?"}
    C -->|No| Z["Nothing to do — exit"]
    C -->|Yes| D["Group delta rows by rollup grain"]
    D --> E{"Measure type?"}
    E -->|"Additive: SUM, COUNT"| F["Merge: add delta to existing rollup row"]
    E -->|"Non-additive: COUNT DISTINCT, percentile"| G["Recompute affected bucket from raw rows,\nor use a mergeable sketch (HLL, t-digest)"]
    F --> H["Write rollup row(s) idempotently\n(replace-partition or transactional upsert)"]
    G --> H
    H --> I["Advance watermark to max seen timestamp"]
```
**Additive measures merge cheaply; non-additive ones need either a full-bucket recompute or a sketch built for merging.**

### Additive vs. non-additive measures

This is the conceptual core of the lesson, so be precise about it.

**Additive (mergeable):** `SUM`, `COUNT`, `MIN`, `MAX`. If you split your data into two batches, aggregate each independently, then combine the two partial results with `+` (or `MIN`/`MAX` of the two), you get the exact same answer as aggregating everything at once. This is why daily rollups can be merged into weekly rollups which merge into monthly ones — additive measures are associative and commutative, so the merge order doesn't matter.

**Non-additive (not mergeable, naively):**
- **`COUNT DISTINCT`** — the number of unique customers who ordered today, plus the number of unique customers who ordered yesterday, is *not* the number of unique customers over the two days (someone probably ordered both days). You cannot merge two distinct-counts by adding them.
- **Percentiles / medians (`P50`, `P95`)** — the median of batch A and the median of batch B tell you nothing about the median of A∪B. You cannot average two percentiles and get the combined percentile.
- **Ratios and averages built from other rollups** — `AVG(order_value)` looks additive but isn't: you can't merge two averages by averaging them (a 5-order batch averaging $10 and a 500-order batch averaging $50 don't merge to $30). Store the numerator and denominator (`SUM(value)`, `COUNT(orders)`) separately and divide at query time — that's the standard fix, and it's why rollup tables usually store sums and counts, not pre-divided averages.

For genuinely non-additive measures like `COUNT DISTINCT` and percentiles, you have three real options, in order of how much machinery they cost:

1. **Recompute the whole non-additive aggregate from raw rows** at query time or on a scheduled full refresh — correct, but you've reintroduced the expensive scan for that one metric. Sometimes fine if it's a rarely-viewed metric.
2. **Recompute just the affected bucket** (replace-partition, described above) — correct and bounded in cost if the bucket is small (e.g., a single day), even though the underlying measure isn't additive, because you're not attempting to *merge* partial results — you're throwing them away and redoing the bucket.
3. **Use a mergeable approximate structure ("sketch")**: HyperLogLog (HLL) for approximate distinct counts, t-digest or similar for approximate percentiles. These data structures *are* designed to merge — you can combine an HLL sketch from Monday with one from Tuesday and get a good estimate of the two-day distinct count, with known, bounded error. This is the standard production answer for "unique visitors" and "P95 latency" dashboards at any real scale — trade exactness for mergeability.

> **Common misconception:** "I'll just store the daily distinct-count numbers and sum them for the weekly rollup." This silently overcounts every customer who ordered on more than one day that week. It compiles, it looks like every other rollup query, and it will produce a plausible-looking number that is simply wrong — which is worse than an obviously broken query, because nobody double-checks a number that looks right.

### Late data and restatement

A watermark assumes rows arrive roughly in order and, once a bucket is closed, it stays closed. Reality breaks both assumptions:

- **Late data**: an event or transaction with an old `event_time` shows up after you've already advanced the watermark past that time — a mobile client buffered an order offline and synced it two days later, or a payment processor sends a delayed webhook.
- **Restatement**: an already-aggregated row *changes* — a refund, a chargeback, a corrected invoice, a fixed data-entry error. The row isn't new; its value is different from when you last aggregated it.

Both defeat a pure "append only new rows since watermark" strategy, because the watermark's whole premise is that once you've moved past a point in time, you're done with it. Two structural fixes:

- **Watermark on `updated_at`, not `created_at`/`event_time`**, so edits to old rows re-enter the delta batch (this is why step 2 above said `updated_at`). A restated invoice gets a fresh `updated_at` and shows up in the next refresh even though its `event_time` is a month old.
- **A trailing reopen window**: even with `updated_at` watermarking, deliberately re-scan and replace-partition the last N days (not just "since watermark") on every refresh, accepting the extra cost for the safety margin. This is the practical answer to "what if a row changed but somehow didn't get an updated `updated_at`, or arrived through a path that doesn't touch that column" — a fixed lookback bounds the blast radius of anything you didn't anticipate.

Either way, restatement means the rollup must support **overwriting a bucket's value**, not just adding to it — which is exactly what replace-partition merges give you, and exactly what pure additive-delta merges don't. This is the real reason replace-partition dominates in practice: late data and restatement are the rule in any system with refunds, corrections, or offline clients, not the exception.

```mermaid
sequenceDiagram
    participant Src as Source table (OLTP)
    participant Job as Refresh job
    participant Roll as Rollup table

    Note over Job: watermark = 2026-07-13 23:59:59
    Job->>Src: SELECT * WHERE updated_at > watermark
    Src-->>Job: 40 new orders for July 14
    Job->>Roll: replace bucket (day=Jul 14) with recomputed SUM/COUNT
    Job->>Job: advance watermark to 2026-07-14 09:00:00

    Note over Src: Refund posted against a Jul 10 order (updated_at = now)
    Job->>Src: SELECT * WHERE updated_at > watermark
    Src-->>Job: 1 row: the Jul 10 order, refunded
    Job->>Roll: replace bucket (day=Jul 10) with recomputed SUM/COUNT
    Note over Roll: Jul 10 bucket revised downward even though its date is 4 days old
```
**Watermarking on `updated_at` (not the event's own date) is what lets a late refund correct an already-closed day's bucket.**

## The workflow (copy this)

1. **Pick the grain and the measures** for the rollup (you likely already did this in Lesson 5 — e.g., `(day, product_id) -> revenue_cents SUM, order_count COUNT`).
2. **Classify every measure as additive or not.** Sums and counts: additive, merge freely. Distinct counts, percentiles, averages: flag them — they need numerator/denominator storage, sketches, or bucket recompute.
3. **Choose the watermark column.** Use the source table's `updated_at` (or equivalent "last modified" column), not its creation/event timestamp, so edits re-surface.
4. **Choose merge strategy per bucket size.** For small, cheap-to-rescan buckets (today's data, a single customer-day), use replace-partition: recompute the bucket fully from source rows and overwrite. For large historical buckets that rarely change, use additive-delta merges with transactional watermark advancement, or don't touch them at all once closed.
5. **Add a trailing reopen window** (e.g., always fully re-refresh the last 3-7 days) as a safety net against updated_at gaps, clock skew, or late arrivals that slip through.
6. **Make the refresh idempotent.** Prefer `MERGE`/`UPSERT` keyed by the rollup grain over blind `UPDATE ... SET x = x + delta`; wrap "write rollup rows" + "advance watermark" in one transaction (or make watermark advancement derivable from the rollup data itself) so a crash mid-refresh can't double-apply or skip a batch.
7. **Schedule a periodic full-recompute** (nightly, weekly — whatever you can afford) as a reconciliation pass, independent of the incremental path, and alert if it disagrees with the incrementally-maintained value beyond a tolerance. This is your tripwire for every case you didn't think of.
8. **For non-additive metrics you can't afford to fully recompute**, introduce a mergeable sketch (HLL for distinct counts, t-digest/DDSketch for percentiles) and store the sketch itself as the rollup's "value" for that measure, materializing the estimate at query time.

## Produce the artifact

Design the incremental refresh for a `daily_product_sales` rollup with grain `(day, product_id)` and these measures: `revenue_cents` (SUM), `order_count` (COUNT), `distinct_customers` (COUNT DISTINCT). Write out, concretely:

- The watermark column and table you'd track it on (and whether it's a separate `refresh_state` table or a column on the rollup itself).
- The exact merge operation for `revenue_cents` and `order_count` (additive-delta vs. replace-partition — pick one and justify it against the late-data problem).
- What you'd do about `distinct_customers` — full bucket recompute, or an HLL sketch column — and why, given that "day" buckets are small but "month-to-date" rollups built on top of them are not.
- The trailing reopen window you'd use (how many days, and why that number).
- One sentence on how the nightly full-recompute reconciliation would be triggered and what it does on mismatch (log? alert? auto-correct?).

This is the artifact a teammate should be able to read and implement from — grain, watermark, merge rule per measure, late-data handling, reconciliation.

## Pitfalls

- **Summing pre-aggregated averages or distinct-counts across buckets.** Store `SUM` and `COUNT` separately and divide at query time; never merge an `AVG` or a `COUNT DISTINCT` by simple arithmetic across buckets.
- **Watermarking on `created_at` / event time instead of `updated_at`.** This silently drops every late correction and refund — the rollup looks fine and is quietly wrong.
- **Non-idempotent merges (`total = total + delta`) without transactional watermark advancement.** A retried or double-triggered refresh job double-counts. This is one of the most common real-world sources of "the dashboard total doesn't match finance's number."
- **No trailing reopen window and no periodic full-recompute.** Without either, there's no mechanism to catch late data that arrives through a path you didn't anticipate (a backfill job, a manual DB fix that skips application code and its `updated_at` trigger, a queue replay).
- **Treating every measure as if it were additive** because SUM and COUNT are the easy, common case — then bolting on `COUNT DISTINCT` or a percentile to the same rollup table with the same merge logic, producing a number that's wrong but looks exactly as trustworthy as the correct ones next to it.
- **Rescanning the entire table on every refresh "to be safe."** This defeats the entire point of going incremental and just relocates Lesson 1's contention problem to a shorter interval — you're now running the expensive scan every five minutes instead of on page load, which can be worse.
- **Forgetting that restatement can move a value in either direction.** A refund lowers revenue; a corrected under-billed invoice raises it. Don't build reconciliation logic that only handles downward corrections.

## Terms used

- **Watermark** — a saved position (usually a timestamp or monotonic ID) marking the last row already folded into a rollup; the next refresh processes only rows past it.
- **Idempotent** — running the same operation twice (e.g., retrying a failed refresh) produces the same result as running it once; essential for safe retries.
- **Additive measure** — an aggregate (SUM, COUNT, MIN, MAX) whose partial results from disjoint batches can be combined with simple arithmetic to get the same answer as aggregating all the data at once.
- **Non-additive measure** — an aggregate (COUNT DISTINCT, percentile, AVG) whose partial results cannot be combined by simple arithmetic without extra structure.
- **Replace-partition merge** — a refresh strategy that recomputes a bucket's value in full from source rows and overwrites the rollup row, rather than adding a delta to it; naturally idempotent and handles late/restated data.
- **Late data** — source rows whose event time is old but which arrive (or are inserted/synced) after the corresponding rollup bucket has already been refreshed.
- **Restatement** — a change to an already-aggregated row's value (refund, correction, chargeback) rather than a brand-new row.
- **Sketch (e.g., HyperLogLog, t-digest)** — a compact, mergeable approximate data structure that lets you combine partial results for a naturally non-additive measure (distinct counts, percentiles) at the cost of exactness.
- **Trailing reopen window** — deliberately re-processing the last N days of buckets on every refresh regardless of the watermark, as a safety margin against missed late data.

## Going deeper

- Look up how your specific warehouse/database expresses idempotent upserts: Postgres `INSERT ... ON CONFLICT DO UPDATE`, most warehouses' `MERGE INTO`, or an OLAP engine's partition-replace semantics — the SQL shape differs but the replace-partition concept is the same everywhere.
- HyperLogLog and t-digest are worth reading about specifically for *why* they're mergeable (their internal representation is designed so combining two sketches is itself a cheap, exact operation on the sketch, even though the estimate it represents is approximate) — that mergeability is the whole reason they exist for this use case rather than just being "an approximation algorithm."
- Stream-processing frameworks (the kind you'll meet properly in Lesson 8's event pipelines) formalize "watermark" as a first-class concept for handling out-of-order and late-arriving events — the same idea you're using here on a table, generalized to an unbounded stream.
- The tension between additive-delta merges (cheap, fragile under late data) and full replace-partition (safe, costlier per refresh) is a specific case of a general tradeoff in incremental computation between minimizing recomputation and guaranteeing correctness — worth noticing the pattern if you work with any kind of cache invalidation or derived-data system later.

## Check yourself

1. Why can't you compute a weekly `COUNT DISTINCT customers` rollup by summing the seven daily `COUNT DISTINCT customers` rollups?
2. A refresh job updates the rollup with `SET total = total + delta` and then crashes before recording the new watermark, so the same batch runs again on retry. What goes wrong, and what are two different ways to prevent it?
3. Why should a watermark be based on `updated_at` rather than `created_at` or the event's own timestamp?
4. Your rollup grain is `(day, product_id)`. A refund is issued today against an order from 12 days ago. Walk through what a replace-partition refresh does with that row, versus what a pure additive-delta refresh (with no reopen window) does.
5. What does storing `SUM(value)` and `COUNT(rows)` separately, instead of storing `AVG(value)` directly, buy you when merging rollups?

<details><summary>Answers</summary>

1. Distinct-count sets can overlap across days (the same customer ordering on multiple days within the week), so adding the daily counts double-counts anyone who appears in more than one day's set. Distinct counts aren't additive; you'd need the raw rows, a mergeable sketch (HLL), or a rollup built directly at the weekly grain.
2. The delta gets added twice, silently inflating the total by one batch's worth — a classic non-idempotent retry bug. Fixes: (a) make the merge a replace-partition recompute of the bucket instead of an additive `+=`, so re-running gives the same final value; or (b) wrap the rollup write and the watermark advancement in a single transaction (or derive the watermark from the rollup data itself) so a crash before commit means neither happened, and retry is safe.
3. `created_at`/event time is fixed at the moment the row was first created and never changes, so a later edit to that same row (a refund, a correction) won't have a timestamp past the watermark and will never be picked up by the "rows since watermark" query. `updated_at` changes whenever the row is modified, so edits to old rows re-enter the next refresh's delta batch.
4. Replace-partition: the refresh recomputes the entire `(12-days-ago, product_id)` bucket from source rows and overwrites it, so the refund is correctly reflected even though that bucket was "closed" long ago. Pure additive-delta with no reopen window: the refresh only looks at rows past the watermark within the *current* processing window and typically only touches recent buckets going forward — the 12-day-old bucket's value never gets revised, so the rollup stays wrong until some other mechanism (reopen window, full recompute) catches it.
5. It lets you merge rollups correctly across any grouping (day into week into month) by adding the sums and adding the counts independently, then dividing once at the end — versus averaging pre-computed averages, which gives a mathematically wrong answer whenever the batches being merged have different sizes.

</details>

## TL;DR

- Incremental aggregation refreshes a rollup by processing only rows past a saved **watermark**, not the whole table — that's what keeps refreshes cheap as data grows.
- **Additive measures** (SUM, COUNT, MIN, MAX) merge across batches with plain arithmetic. **Non-additive measures** (COUNT DISTINCT, percentiles, AVG) do not — merging them naively produces a wrong number that looks right.
- Fix non-additive measures by storing components separately (SUM + COUNT instead of AVG), recomputing the whole bucket instead of merging partial results, or using a mergeable sketch (HyperLogLog for distinct counts, t-digest for percentiles).
- Merges must be **idempotent**: a retried refresh should never double-count. Prefer replace-partition (recompute-and-overwrite a bucket) over blind additive `+=`, and tie watermark advancement to the same transaction as the write.
- Watermark on `updated_at`, not creation/event time, so edits to old rows (refunds, corrections) re-enter the refresh.
- **Late data and restatement** are the norm, not the exception, in any system with corrections or offline clients — handle them with a trailing reopen window (always re-refresh the last N days) plus a scheduled full recompute as a reconciliation backstop.
- The goal: a rollup that's cheap to refresh *and* stays correct as new rows, late rows, and corrected rows keep arriving.
