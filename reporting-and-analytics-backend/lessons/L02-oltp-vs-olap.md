# OLTP vs OLAP
> Two workloads that want opposite physical layouts — which is why "just add a report" to your app database eventually stops working.

**Tier:** 2/10 - OLTP vs OLAP | **Lesson handle:** `oltp-vs-olap`

## Intuition

Think about two people trying to use the same filing cabinet.

Person A opens one drawer, pulls exactly one folder, updates one page, and puts it back. They do this hundreds of times a minute, all day. They never care about any folder but the one they need right now.

Person B doesn't want one folder. They want to pull every folder out of every drawer, lay them all on a table, and count how many pages mention "Q2" across the whole cabinet. They do this once, but it takes an hour and the cabinet is unusable while they're mid-count.

Person A is your checkout flow, your login, your "add item to cart." Person B is your CEO's dashboard, or the finance team's month-end report. You already know from the previous lesson that they fight over the same physical resources. This lesson is about *why* their needs are so different that no single filing-cabinet design serves both well — and why that's a design fact, not a tuning failure you can just index your way out of.

## What's actually happening

OLTP stands for **Online Transaction Processing**. OLAP stands for **Online Analytical Processing**. Both are decades-old terms from the database world, and both describe a *workload shape*, not a specific product. Your Postgres, MySQL, or SQL Server database running your application is doing OLTP work. A tool built for OLAP — a columnar warehouse, a BI engine, DuckDB, ClickHouse, Snowflake, BigQuery — is optimized for a completely different access pattern.

Here's the shape of each workload:

**OLTP** is many small, concurrent transactions. A user logs in (read one row by primary key). A user adds a product to their cart (insert one row). A user checks out (a short transaction touching a handful of rows across a few tables, wrapped in a commit that must be atomic and durable *right now*). Each individual operation touches a tiny slice of the data — a handful of rows — but there are thousands of these happening per second, from thousands of different users, often with writes.

**OLAP** is the opposite in nearly every dimension: few queries, but each one scans a huge slice of the data. "Total revenue by region, by month, for the last two years." "How many users completed the funnel step-by-step, broken down by acquisition channel." These queries typically read millions of rows, aggregate them down to a handful of numbers, and are read-only. Nobody is running an OLAP query 1,000 times a second — a handful of humans stare at a handful of dashboards.

That difference in workload shape drives a difference in the ideal physical layout of the data on disk — and the two ideal layouts point in opposite directions.

**Normalization vs. denormalization.** OLTP schemas are normalized: `users`, `orders`, `order_items`, `products` are separate tables linked by foreign keys, each row storing a fact exactly once. This is what makes a single-row write cheap and safe — when a user's email changes, you update one row in `users`, not thousands of denormalized copies scattered across the database. Normalization is optimized for the *integrity and cost of writes*.

OLAP wants the opposite. A report asking "revenue by product category by month" doesn't want to re-join `orders` to `order_items` to `products` to `categories` every time — that join, done over millions of rows, is exactly the expensive scan from Lesson 1. OLAP schemas favor **wide, denormalized, pre-joined** tables (you'll see this formalized as the star schema / fact-and-dimension pattern in the data-engineering-warehousing guide) because the cost that matters is *read* cost, and joins at read time are the enemy.

**Row-oriented vs. column-oriented storage.** This is the layout difference that matters most and is least intuitive if you haven't hit it before.

A traditional OLTP database stores data **row-oriented**: all the columns of one row are physically adjacent on disk. Fetch order #4471, and the engine reads one contiguous chunk containing `order_id, user_id, status, total, created_at, shipping_address...` — everything about that one order, together. This is exactly right for OLTP: "give me everything about this one order" is a single, cheap, localized disk read.

But now run an OLAP-shaped query: "sum the `total` column across 10 million orders." In a row-oriented layout, the engine still has to read every column of every row to get at the one column it wants — it can't skip `user_id`, `status`, `shipping_address` without reading past them, because they're interleaved with `total` on disk. You pay for all the columns you don't need.

A **column-oriented** (columnar) store flips this: all the values of one column are stored contiguously. All 10 million `total` values sit together on disk, physically separate from `status`, `shipping_address`, everything else. Now "sum the `total` column" reads *only* the `total` column — nothing else — and because those values are homogeneous (all numbers), they compress extremely well and the CPU can process them in tight, vectorized batches. This is why columnar engines are dramatically better at aggregation-shaped scans. The tradeoff: fetching "everything about order #4471" now means touching many separate column files and stitching a row back together — exactly the operation OLTP does constantly and OLAP almost never does.

**Indexing philosophy.** OLTP leans on precise indexes (B-trees, mostly) tuned to make point lookups and small-range scans near-instant — "find the row where `id = 4471`." OLAP either uses much coarser structures (zone maps, min/max block statistics) or skips fine-grained indexing altogether, because the query isn't looking for *one* row, it's scanning *most* of them anyway, and a columnar layout with compression already does most of the work an index would do.

**Concurrency and locking model.** OLTP is built around many concurrent short transactions competing for locks on the same hot rows (two customers can't both buy the last unit of the same product without the database serializing something). OLAP queries are typically long-running, read-only scans that don't need row-level locking at all — the whole concurrency model can assume nobody is mutating the ten million rows mid-scan.

Put together, you get two engines that are each excellent at their job specifically *because* they made the opposite choice from the other at every physical layer: storage layout, schema shape, indexing, and concurrency. There is no setting that unlocks both — a row store forced into big aggregations pays for irrelevant columns and lock overhead it doesn't need; a column store forced into single-row point writes pays to touch and re-compress dozens of separate column files for one row. This is *the* structural reason report queries feel slow and heavy on your app database, no matter how well-tuned it is: you're running an OLAP-shaped query against an engine physically built for OLTP.

```mermaid
graph TD
    subgraph OLTP["OLTP — row store"]
        direction LR
        R1["id | user | total | status"] 
        R2["4471 | 88 | 40.00 | paid"]
        R3["4472 | 91 | 12.50 | paid"]
        R1 -.->|"one row read = one contiguous chunk"| R2
    end
    subgraph OLAP["OLAP — column store"]
        direction LR
        C1["id column: 4471, 4472, 4473..."]
        C2["total column: 40.00, 12.50, 9.99..."]
        C3["status column: paid, paid, refunded..."]
    end
    Q1["Point lookup: WHERE id = 4471"] --> OLTP
    Q2["Aggregation: SUM(total) across 10M rows"] --> OLAP
```
**Each engine's storage layout is shaped for one access pattern — and pays a real cost when forced into the other.**

> **Common misconception:** "OLAP" means "a data warehouse product" or "a big expensive system." It doesn't — OLAP describes a *workload shape* (few large scans/aggregations), and OLTP describes another (many small point transactions). You can run OLAP-shaped queries against a plain Postgres instance — they'll just be slow, because Postgres's row-oriented, lock-aware, index-for-points design is optimized against that access pattern. Later lessons in this guide (rollups, replicas, warehouses) are all different strategies for closing that gap without abandoning your OLTP database.

## The workflow (copy this)

This lesson is conceptual — there's no rollup or replica to build yet (that starts at Lesson 3). The actionable skill here is **diagnosing which workload a given query belongs to**, because that classification is the input to every later decision in this guide.

1. **Take the query and ask: how many rows does it touch, and how many does it return?**
   - Touches a handful, returns a handful → OLTP shape (point lookup, small range).
   - Touches thousands-to-millions, returns a handful (a sum, a count, a group-by with a dozen buckets) → OLAP shape (aggregation over a wide scan).

2. **Ask: is this a write?** Any insert/update/delete that must commit atomically and be immediately visible to the next read is inherently OLTP-shaped — there is no "OLAP write" in the relevant sense here (batch loads into a warehouse are a different, append-oriented pattern, covered in Lesson 8).

3. **Ask: does the answer need to be exactly current, or is "as of a few minutes/hours ago" fine?** OLTP reads generally need current data (you can't show a customer a stale cart). OLAP reads — dashboards, reports — usually tolerate staleness. This tolerance is exactly what later lessons (replicas, rollups, caching) exploit; it's *why* those strategies are allowed to exist.

4. **Classify the query, then route it.** If it's OLTP-shaped: leave it on the primary, on your normal indexed schema, no change needed. If it's OLAP-shaped: it does not belong running cold against your primary OLTP database at all — that's the setup for the checkout-killing dashboard query from Lesson 1. It's a candidate for the tools this guide builds up over the next several lessons (replica, rollup table, materialized view, cache, eventually a warehouse).

5. **Watch for the trap query: OLTP-shaped most of the time, OLAP-shaped occasionally.** "Show this user's order history" is OLTP-shaped for a normal customer (a dozen rows) and silently becomes an OLAP-shaped scan for your single biggest enterprise account with 400,000 historical orders. Classify by *worst-case shape*, not average case.

## Produce the artifact

Take three real queries from your own application — pull them from a slow-query log, an ORM's generated SQL, or just write down three you know exist — and classify them. This forces the abstract OLTP/OLAP distinction into contact with your actual schema, which is where it earns its keep.

For each query, fill in this table:

| Query (plain English) | Rows touched (roughly) | Rows returned | Is it a write? | Staleness OK? | Classification |
|---|---|---|---|---|---|
| e.g. "Get user's profile by id" | 1 | 1 | No | No | OLTP |
| e.g. "Total sales by day, last 90 days, for admin dashboard" | ~500K (all orders in range) | 90 | No | Yes (hourly is fine) | OLAP |
| e.g. "Insert new order on checkout" | ~5 (order + line items) | 0 | Yes | No | OLTP |

Then write one sentence per OLAP-classified query naming *where it currently runs* (almost certainly: directly against your primary OLTP database, unindexed for this access pattern) and *what that costs you* under load — this sentence is the seed of the problem the rest of this guide solves.

If you genuinely have zero OLAP-shaped queries anywhere in your app yet, that's a valid outcome — it means you don't need anything past this lesson yet, and you should stop reading this guide until reporting requirements actually show up. Don't build rollups and replicas for a report that doesn't exist.

## Pitfalls

- **Treating "add an index" as a universal fix.** Indexes help OLTP point lookups enormously and help OLAP range-scans somewhat, but they cannot turn a row store into a column store. A `SUM()` over 10 million rows still has to touch 10 million row-widths of data on a row-oriented engine no matter how well-indexed the `WHERE` clause is, because an index only helps you *find* rows faster — it doesn't change what you pay to *read* each one once found.
- **Assuming "columnar" is always better.** Columnar layout is worse, not better, for OLTP. If you tried to run your checkout flow — insert one order row, one row at a time, thousands of times a minute — on a purely columnar engine, every single-row write would mean touching and re-compressing fragments across many separate column files. Columnar wins for OLAP for the exact structural reason it loses for OLTP.
- **Conflating "OLAP" with "the warehouse we'll buy eventually."** You can and will use OLAP-style techniques (denormalization, precomputed rollups) inside your existing OLTP database long before you need a dedicated warehouse. This lesson is about the workload distinction; the buy/build-a-warehouse decision is Lesson 9, several rungs of maturity later.
- **Classifying by query frequency instead of query shape.** A query run once a day can still be OLTP-shaped (one admin looking up one user), and a query run constantly can still be OLAP-shaped (a live "total online now" counter recomputed every few seconds via a big scan). Shape — rows touched vs. rows returned, scan vs. point lookup — is what matters, not how often it fires.
- **Forgetting that the same table serves both workloads simultaneously.** The `orders` table isn't "an OLTP table" — it's a table that OLTP queries and OLAP queries both hit, which is precisely the resource contention problem from Lesson 1. Recognizing a query's workload shape is step one of deciding whether it's still safe to point that query at that same table at all.

## Terms used

- **OLTP (Online Transaction Processing):** workload shape characterized by many small, concurrent, often-writing transactions touching few rows each, typically requiring immediate consistency.
- **OLAP (Online Analytical Processing):** workload shape characterized by fewer, larger, mostly read-only queries that scan and aggregate many rows, typically tolerant of some staleness.
- **Row-oriented storage:** a physical layout where all columns of a single row are stored contiguously on disk — cheap to read/write one full row, expensive to scan one column across many rows.
- **Column-oriented (columnar) storage:** a physical layout where all values of a single column are stored contiguously — cheap to scan/aggregate one column across many rows, expensive to reconstruct one full row.
- **Normalization:** structuring a schema so each fact is stored exactly once, in its own table, linked by foreign keys — minimizes write-time duplication and update anomalies, at the cost of read-time joins.
- **Denormalization:** the opposite — duplicating or pre-joining data into wider tables to make reads cheaper at the cost of write-time upkeep and storage. (Full treatment in Lesson 4.)
- **Point lookup:** a query that fetches one row (or a very small, precisely bounded set) by an indexed key — the canonical OLTP read.
- **Aggregation / scan query:** a query that reads a large set of rows to compute a summary (sum, count, average, group-by) — the canonical OLAP read.
- **Zone map / block statistics:** a coarse index (e.g., min/max value per data block) used by columnar engines to skip whole blocks of irrelevant data during a scan, standing in for the fine-grained B-tree indexes OLTP engines rely on.

## Going deeper

- Look up how your specific OLTP database's storage engine lays out rows on disk (e.g., Postgres heap pages and TOAST, InnoDB's clustered index) to ground "row-oriented" in something concrete for your stack.
- Read about vectorized query execution — the technique columnar engines use to process a column's values in CPU-cache-friendly batches — to understand *why* columnar isn't just "smaller reads" but also faster processing per byte read.
- The data-engineering-warehousing guide's star-schema material is the natural next stop for how denormalized, OLAP-shaped schemas are formally organized once you're ready to build one on purpose rather than accidentally.
- Try running the same aggregation query (e.g., `SELECT category, SUM(total) FROM orders GROUP BY category`) against your normal Postgres/MySQL table and, if you have access to one, against a columnar engine like DuckDB loaded with the same data — feeling the difference firsthand does more than reading about it.

## Check yourself

1. A query fetches a single row by primary key. A second query sums a `total` column across every row in the same table. Why can adding an index to the table help the first query dramatically while barely helping the second?
2. Why does row-oriented storage make single-row writes cheap, and why does that same property make full-column aggregation expensive?
3. Someone says "we should just switch our production database to a columnar engine, it's better for reporting." What breaks if you did that for your checkout flow?
4. Is "OLAP" a specific product category, or a workload shape? What follows from getting that distinction right?
5. Your `orders` table gets an admin query that looks up one specific order by ID 99% of the time, but once a month runs a full table scan to generate a compliance report. Is this an OLTP table, an OLAP table, or something else — and what does that imply about how you should treat that once-a-month query?

<details><summary>Answers</summary>

1. An index helps the engine *locate* the specific row(s) it needs without scanning the whole table — huge win for a query that wants one row out of millions. The aggregation query already needs to touch nearly every row (it's summing all of them), so an index that helps you find rows faster doesn't reduce the fundamental cost of reading and processing that many rows' worth of data — that cost is dominated by storage layout (row vs. column), not lookup speed.
2. Row-oriented storage keeps all of one row's columns physically adjacent, so writing (or reading) one full row is a single localized operation — cheap. But that same adjacency means that to read just the `total` column across many rows, the engine has to read past all the other interleaved columns of every row it visits, paying for data it doesn't need — expensive for column-wide aggregation.
3. Every single-row insert/update in checkout (new order, updated inventory count, cart change) would become a write that has to touch and re-compress fragments spread across many separate per-column storage segments instead of one contiguous row-sized write. Columnar engines are typically optimized for large, append-oriented or batch writes, not high-frequency single-row OLTP-style writes — you'd likely see write latency and lock/throughput behavior get much worse for exactly the transactional workload checkout depends on.
4. It's a workload shape (many-small-transactions vs. few-large-scans), not a product category. Getting this right means you recognize you can have OLAP-*shaped* problems (slow dashboard queries) on an ordinary OLTP database long before you own any dedicated "OLAP product" — and that the fix starts with workload-aware techniques (Lessons 3+), not necessarily a product purchase.
5. It's fundamentally an OLTP table serving one OLAP-shaped query. The 99%-case point lookups are fine as-is. The monthly full scan is the one query that deserves special handling — routed to a replica, precomputed via a rollup, or otherwise isolated (tools from later lessons) — precisely because running it cold against the primary risks the same resource contention that threatens checkout, even though it's rare.

</details>

## TL;DR

- OLTP = many small, concurrent, often-writing transactions touching few rows each; needs current data. OLAP = few large, mostly read-only queries scanning/aggregating many rows; tolerates staleness.
- The two workloads want opposite physical layouts: OLTP wants normalized schemas, row-oriented storage, precise point-lookup indexes, and lock-aware concurrency. OLAP wants denormalized/pre-joined schemas, column-oriented storage, coarse block-skipping, and lock-free scanning.
- Row-oriented storage makes single-row reads/writes cheap and full-column scans expensive, because a row's columns sit together on disk. Column-oriented storage flips that trade exactly.
- Indexes speed up *finding* rows; they don't change the physical cost of *reading* the columns of however many rows the query needs — which is why indexing alone can't fix an OLAP-shaped query on an OLTP engine.
- "OLAP" is a workload shape, not a specific product — you can have OLAP-shaped pain on a plain OLTP database long before you own a warehouse.
- Classify queries by shape (rows touched vs. returned, write vs. read, staleness tolerance), not by frequency — a rare query can still be dangerously OLAP-shaped.
- Watch for queries that are OLTP-shaped on average but OLAP-shaped in the worst case (e.g., "one user's order history" for your biggest account).
- This classification is the load-bearing input for every later lesson in this guide — replicas, denormalization, rollups, caching, and eventually a warehouse are all different answers to "what do we do with the queries we just classified as OLAP-shaped."
