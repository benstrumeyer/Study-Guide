# Denormalization for reads
> Pre-join your normalized tables into a wide table shaped like the report, so reading it is one scan instead of five joins.

**Tier:** 4/10 - Denormalization for reads | **Lesson handle:** `denormalization-for-reads`

## Intuition

Normalization is a promise you made to your OLTP schema: every fact lives in exactly one place, so when it changes you update one row and every reader sees the truth. That promise is why `orders`, `customers`, `products`, and `order_items` are separate tables instead of one giant sheet. It's the right promise for a system that's constantly writing.

But a report doesn't want the promise. A report wants the *answer* — "revenue by product category by day" — and normalization forces it to reassemble that answer from scratch every time, by joining four or five tables and re-deriving things it could have just been told. Every join is the database re-proving a fact it already proved for the last person who ran this report five minutes ago.

Denormalization for reads is the trade: you give up the single-source-of-truth guarantee for a *copy* of the data, and in exchange that copy is already shaped like the question people keep asking. You pay with storage (the same fact now lives in two places) and with write-time work (someone has to keep the copy in sync). You get back a read that's a single scan instead of a five-way join across normalized tables.

This is not the same move as [rollup tables](./L05-rollup-tables-materialized-views.md) (lesson 5), which you'll hit next. Denormalization flattens — it turns *related rows* into *one row per unit* without discarding grain or summing anything away. A rollup aggregates — it turns *many rows* into *fewer, coarser rows*. You can and usually do use both together, in that order.

## What's actually happening

Picture a normalized OLTP schema for an e-commerce app:

```
orders(id, customer_id, created_at, status)
order_items(id, order_id, product_id, quantity, unit_price)
products(id, name, category_id)
categories(id, name)
customers(id, name, region_id)
regions(id, name)
```

This is textbook third normal form. It's exactly what you want for OLTP: an order's total is derived from `order_items`, never duplicated, so if a unit price is wrong you fix it in one place. A customer's region is a foreign key, not a copied string, so renaming a region touches one row.

Now someone wants "revenue by category by region, last 30 days." To answer that from this schema you join `order_items` to `orders` to `products` to `categories` to `customers` to `regions`, filter, and group. Every one of those joins costs the query planner work: matching keys, probing indexes or hashing, materializing intermediate row sets. If `order_items` has tens of millions of rows, a full join fan-out across all these tables — even filtered to 30 days — can mean scanning and joining a lot of data, competing for the same buffer pool and I/O as your checkout writes (this is exactly the fight described in [lesson 1](./L01-reporting-load-problem.md)).

A denormalized read model collapses this ahead of time into one row per order-line, with every fact you'll ever filter or group by already sitting on that row:

```
order_line_facts(
  order_id, order_item_id, created_at,
  product_id, product_name, category_id, category_name,
  customer_id, customer_name, region_id, region_name,
  quantity, unit_price, line_total
)
```

Now the report is:

```sql
SELECT category_name, region_name, SUM(line_total)
FROM order_line_facts
WHERE created_at >= now() - interval '30 days'
GROUP BY category_name, region_name;
```

One table, no joins. `category_name` and `region_name` are sitting right there as plain columns instead of requiring a lookup through `categories` and `regions`. This is the entire trick: **do the join once, at write time, instead of every time at read time.**

Where does `order_line_facts` live? Three common shapes, roughly in order of how much they cost to keep fresh:

- **A denormalized table maintained by your application or an ETL job.** Every time an order or order item changes, a process writes (or upserts) the corresponding wide rows. Simple to reason about, but now your write path — or a job trailing it — owns keeping two representations in sync.
- **A materialized view with a denormalizing definition.** The database itself owns the join logic; you refresh it on a schedule or trigger. Covered more fully in lesson 5, but the *shape* of the view here is denormalizing (same grain, wide), not aggregating.
- **A change-data-capture (CDC) pipeline** that watches the OLTP tables' write-ahead log and streams changes into a separately-hosted wide table (often on a [replica](./L03-read-replicas-for-reporting.md) or a dedicated reporting store). This decouples the denormalization work from your primary's write path entirely — the tradeoff is now CDC lag instead of query-time join cost.

Whichever mechanism you pick, the row count doesn't change — denormalization is still one row per order line, same grain as `order_items`. What changed is that every column you'd have needed a join to fetch is now sitting on the row. You've traded storage (categories and regions are now copied onto millions of rows instead of referenced once each) and write-time upkeep (something has to notice `products.category_id` changed and propagate it) for a read that no longer has to ask five tables a question.

```mermaid
flowchart TD
    A[orders] --> J[Join at write time]
    B[order_items] --> J
    C[products] --> J
    D[categories] --> J
    E[customers] --> J
    F[regions] --> J
    J --> W[(order_line_facts<br/>wide, denormalized)]
    W --> Q[Report query: one scan, no joins]

    style W fill:#2d5,stroke:#333
```
**Takeaway: the join happens once when the wide row is built, not once per report query.**

## The workflow (copy this)

1. **Pick the report's grain, not the report's aggregation.** Ask "what's the finest-grained fact this report (and its likely siblings) will ever need?" — usually one row per transactional event (order line, page view, support ticket). Denormalize to that grain; let rollups (lesson 5) handle the aggregation on top.
2. **List every column a report will filter, group, or sort by**, and trace each back to the table it actually lives in. These are your join targets. Anything the report only *displays* (never filters/groups/sorts on) is a weaker candidate — consider leaving lower-cardinality display-only lookups as a join if freshness matters more than read speed there.
3. **Decide the propagation mechanism** based on how fresh the wide table needs to be and how much you're willing to touch the OLTP write path: synchronous app-level write (freshest, most invasive), async job on a queue/trigger (slight lag, decoupled), CDC stream to a separate store (most decoupled, most lag, least invasive).
4. **Define the upsert key.** For a fact table denormalizing `order_items`, that's `order_item_id` — when a dimension (like `products.name`) changes, you don't reprocess every order line by hand; you write the propagation logic once, keyed on which fact rows reference the changed dimension row.
5. **Write the backfill.** A one-time job that builds the wide table from the current state of all source tables. This is also your recovery path if the incremental sync ever drifts.
6. **Write the incremental sync**, keyed off whatever change signal your source-of-truth exposes — an `updated_at` timestamp to poll, a trigger, an outbox row, or a CDC stream.
7. **Verify correctness before you trust it**: run the same report against the join and against the wide table over an identical time window and diff the results. Don't just eyeball row counts — reconcile actual aggregate values.
8. **Decide who owns staleness.** Write down, somewhere a future you will read, how far behind the wide table is allowed to drift from source before it's considered broken, and what alerts on it.

## Produce the artifact

Take one report your app (or a hypothetical one) actually needs, and produce:

1. **The normalized source schema** (3-5 tables) it currently — or would — join across.
2. **The wide/denormalized table definition** at the correct grain, listing every column and which source table/column it was pulled from.
3. **The propagation trigger table** — for each source table, what change (INSERT/UPDATE/DELETE) requires updating the wide table, and how the wide table finds the affected rows (by what key).

Example, using the schema above, for "revenue by category by region":

| Source table | Change that matters | How wide rows are found | Action |
|---|---|---|---|
| `order_items` | INSERT/UPDATE row | `order_item_id` (this row is the wide row) | Upsert one `order_line_facts` row |
| `orders` | UPDATE `status` | `order_id = order_line_facts.order_id` | Update `status`/`created_at` on all matching rows |
| `products` | UPDATE `name`/`category_id` | `product_id = order_line_facts.product_id` | Update `product_name`/`category_id`/`category_name` on all matching rows (can be many) |
| `categories` | UPDATE `name` | `category_id = order_line_facts.category_id` | Update `category_name` on all matching rows (can be *very* many) |
| `customers` | UPDATE `region_id` | `customer_id = order_line_facts.customer_id` | Update `region_id`/`region_name` on all matching rows |

Notice the pattern: propagating a change to a highly-referenced dimension (`categories`) is the expensive case — a category rename might touch millions of wide rows. This is the real cost of denormalization, and it's why step 8 above (own your staleness policy) matters: you may choose to let category-name changes propagate lazily overnight rather than synchronously, because category renames are rare and revenue-by-day is not usually audited to the minute.

## Pitfalls

> **Common misconception:** "Denormalization means duplicating data, so it's basically the same as caching."

It isn't. A cache is disposable — if it's wrong or missing, you recompute it from the source of truth and the world is fine. A denormalized read table is closer to a second copy of the truth that you've promised to keep in sync; if the sync breaks silently, the table doesn't error out, it just quietly lies, and every report built on it lies too. Caching is covered in lesson 7; treat this distinction as load-bearing — a stale cache is a performance problem, a stale denormalized table is a correctness problem.

- **Forgetting fan-out on dimension updates.** The most common bug: you build the sync path for "new order line arrives" and forget that "someone renamed a product category" also has to reach the wide table — and reach *every* row referencing that category, not just new ones. Test dimension updates, not just new-fact inserts.
- **Denormalizing before you know the report shape.** If you flatten speculatively — "let's just put everything on one row" — you end up rebuilding the wide table every time a new report needs one more column, and you've paid all the storage/upkeep cost without knowing it earns its keep. Denormalize a specific, known access pattern.
- **No backfill/reconciliation job.** Incremental sync logic will eventually drift — a deploy bug drops an update, a race condition loses a write. Without a periodic (or on-demand) full reconciliation against source, drift compounds silently for months.
- **Treating the wide table as writable.** It's a read model. If application code starts writing directly to `order_line_facts` instead of to `order_items`, you now have two sources of truth with no defined reconciliation direction. Keep writes one-way: normalized tables in, denormalized table out.
- **Ignoring delete propagation.** Teams reliably build INSERT and UPDATE propagation and forget DELETE. If an order item can be removed, the wide table needs to know how to remove (or tombstone) its row too.
- **Confusing this with a rollup.** If you find yourself putting `SUM(quantity)` into the wide table's grain-defining columns, you've quietly started building lesson 5's rollup, and you should ask whether you actually want two layers (denormalized fact table feeding a rollup) rather than one table doing both jobs badly.

## Terms used

- **Grain** — what one row of a table represents (e.g., "one order line," "one page view"). Denormalization must preserve the source grain; only aggregation changes it.
- **Wide table** — a table with many columns pulled from multiple source tables, one row per unit of the original grain.
- **Dimension** — descriptive, mostly-static data used to filter or group facts (category, region, customer). Borrowed loosely from warehouse modeling (see [data-engineering-warehousing](../../data-engineering-warehousing/_index.md)) without requiring a warehouse.
- **Fact** — a measurable event row (an order line, a click) that dimensions describe.
- **Propagation** — the mechanism that pushes a source-table change into the denormalized copy.
- **CDC (change data capture)** — reading a database's write-ahead log or equivalent to stream row changes elsewhere, without adding load to the primary's query path.
- **Fan-out** — one source-row change requiring updates to many denormalized rows (a category rename touching every order line in that category).
- **Read model** — a data shape maintained specifically to serve reads, distinct from the write-optimized (normalized) schema that owns correctness.

## Going deeper

- Search "CQRS (Command Query Responsibility Segregation)" — the broader architectural pattern of maintaining separate write and read models, of which this lesson's technique is one instance.
- Search "star schema fact and dimension tables" — the warehouse-modeling vocabulary (facts, dimensions, grain) this lesson borrows informally; useful once you outgrow a single wide table and reach for [a real warehouse](../../data-engineering-warehousing/_index.md) (lesson 9).
- Search "change data capture Debezium" (or your database's native CDC/logical replication feature) — the standard mechanism for propagating source changes without touching application write paths.
- Look up your database's own `UPSERT`/`MERGE`/`ON CONFLICT` syntax — the propagation logic in the workflow above is usually implemented as upserts keyed on the fact's natural key.

## Check yourself

<details><summary>Answers</summary>

1. **Denormalization preserves grain; a rollup changes it. Why does that distinction matter for how you'd debug each one going stale?**
   A denormalized table stale on a dimension column (e.g., wrong category name) is wrong on specific rows you can identify and re-derive from source with a targeted backfill. A stale rollup is wrong on an aggregate you can't un-sum without recomputing the whole bucket — you can't patch one row's contribution to a SUM without recomputing the SUM. Denormalization bugs are locally fixable; rollup bugs usually require a full re-aggregation of the affected bucket.

2. **Why is renaming a category more expensive to propagate than adding a new order?**
   A new order touches one new wide row (or a handful, for its line items). A category rename can be referenced by every order line ever sold in that category — potentially millions of wide rows needing an update, versus one insert.

3. **Why shouldn't application code write directly to a denormalized read table?**
   Because it breaks the one-way sync contract — if writes can land in either the normalized source or the denormalized copy, there's no defined way to reconcile a conflict, and the "read model" stops being disposable/rebuildable from source, which was the whole point of separating it from the source of truth.

4. **A report needs total revenue AND the individual line items behind it. Do you build one wide table or two?**
   Usually one denormalized fact table at the line-item grain (this lesson), with the aggregate view built as a rollup or materialized view (lesson 5) *on top of* that fact table — rather than baking the aggregation into the same table, which would lose the individual line items.

5. **What's the cheapest signal that your denormalized table's sync logic has a bug, before it shows up as a wrong number on a dashboard?**
   A scheduled reconciliation job that diffs the wide table's aggregate output against the same aggregate computed live via the normalized join, over a fixed recent window — a mismatch flags drift before a human notices the dashboard is wrong.

</details>

## TL;DR

- Normalization is a write-time promise (one source of truth); denormalization trades that promise for read speed by pre-joining data into a wide table shaped like the report.
- Denormalization preserves the source *grain* (one row per order line stays one row per order line) — it flattens, it doesn't aggregate. That's the difference from rollups (lesson 5).
- Mechanisms to keep the wide table in sync: app-level synchronous writes, async jobs, or CDC streaming off the source's change log — in increasing order of decoupling and lag.
- The real cost isn't storage, it's write-time propagation — especially fan-out, where one dimension change (a category rename) requires updating every fact row that references it.
- Never let application code write directly to the denormalized table — keep the sync strictly one-way from normalized source to wide read model.
- Always pair incremental sync with a backfill/reconciliation job; incremental sync logic drifts silently over time without one.
- Denormalize a known, specific access pattern — don't flatten speculatively before you know what a report needs.
