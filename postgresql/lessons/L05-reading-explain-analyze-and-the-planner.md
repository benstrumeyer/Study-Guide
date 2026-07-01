# Reading EXPLAIN ANALYZE and the Planner

> **Stop guessing, start measuring**: A plan tree tells you exactly what Postgres decided to do and why it was wrong — if you know how to read it.

**Tier:** Intermediate  ·  **Lesson handle:** Take a slow query, run `EXPLAIN (ANALYZE, BUFFERS)`, identify the most expensive node and the row-estimate mismatch driving a bad plan, and write a one-paragraph diagnosis naming the node, the cause, and the fix you'd try.

---

## Intuition

Imagine you ask a travel agent to plan the fastest route from New York to Los Angeles. Before you leave, they hand you a printed itinerary — that's `EXPLAIN`. The itinerary describes what they *planned*: drive to Newark, fly to Denver, rent a car. It lists estimated times for each leg.

Now you actually make the trip and log timestamps at every waypoint. When you compare the log against the itinerary, you discover the Denver layover that was estimated at 45 minutes actually took 4 hours because the gate agent didn't know the flight was overbooked. That comparison — plan vs. reality — is `EXPLAIN ANALYZE`.

The travel agent's itinerary is the **query plan**. Each leg of the trip is a **plan node**. The flight delay caused by bad information is a **row-count misestimate**, and it cascades: the rental car company (the next node in the chain) had already sent your car back to the lot because you didn't show up on time.

This is the central insight of this lesson: **the planner is only as good as its statistics**. When its row estimates are wrong, every downstream decision — which join algorithm to use, whether to build a hash table, whether to use an index — can be wrong too. Reading a plan is the skill of spotting where the plan and reality diverge and reasoning about why.

---

## What's Actually Happening

### The planner's job

When you submit a SQL query, Postgres does not execute it immediately. It first hands the query to the **planner** (also called the optimizer), which:

1. Parses the SQL into an abstract syntax tree.
2. Rewrites it (applying views, rules, etc.).
3. Generates candidate physical plans — orderings of scan and join operations.
4. Assigns a **cost** to each candidate using statistics stored in `pg_statistic`.
5. Picks the plan with the lowest estimated total cost.

The plan is a tree of **nodes**. Each node is an operation. The tree is executed bottom-up: leaf nodes produce rows, which flow upward to parent nodes, all the way to the root, which delivers the final result to the client.

### Cost units

Cost is not in seconds. It is an abstract unit that Postgres's cost model produces. The default baseline is: reading one 8 KB disk page sequentially costs `1.0` units. Random-access I/O costs more (default `4.0`), CPU work costs a tiny fraction of a unit per row processed. These values are tunable via GUCs like `seq_page_cost`, `random_page_cost`, and `cpu_tuple_cost`.

Every node in the plan shows two costs: `(startup cost..total cost)`.

- **Startup cost**: cost before the first row can be returned. A Hash Join has high startup cost because it must fully build the hash table first.
- **Total cost**: cost to produce all rows. A Seq Scan has near-zero startup cost but total cost proportional to table size.

The planner uses *total cost* to compare plans for most queries. For queries with `LIMIT`, it prefers low startup cost.

### EXPLAIN vs. EXPLAIN ANALYZE

`EXPLAIN` shows the planner's *estimated* plan. No data is touched. It is instant and safe on production.

`EXPLAIN ANALYZE` actually *executes* the query and overlays real measurements:
- **Actual rows** (vs. estimated rows)
- **Actual time** per node in milliseconds (startup..total)
- **Loops**: how many times a node was executed (important for inner sides of Nested Loops)

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) SELECT ...;
```

Adding `BUFFERS` shows cache hits and disk reads:
- `shared hit`: pages found in Postgres's shared buffer cache (fast).
- `shared read`: pages fetched from disk or OS page cache (slower).
- `shared written`: dirty pages written during the query (rare, indicates pressure).

The combination `(ANALYZE, BUFFERS)` is what you want for real diagnosis. Use `EXPLAIN` alone only when you want to avoid running a slow or mutating query.

### Reading the plan tree

Plans print indented. More indentation = lower in the tree = executes first. Always read from the innermost, most-indented node upward.

```
Hash Join  (cost=2500.00..8900.00 rows=50000 width=64)
           (actual time=45.2..312.8 rows=48973 loops=1)
  Hash Cond: (orders.user_id = users.id)
  Buffers: shared hit=1200 read=600
  ->  Seq Scan on orders  (cost=0.00..4200.00 rows=200000 width=32)
                          (actual time=0.1..88.4 rows=200000 loops=1)
  ->  Hash  (cost=1400.00..1400.00 rows=88000 width=32)
            (actual time=40.1..40.1 rows=88000 loops=1)
        ->  Seq Scan on users  (cost=0.00..1400.00 rows=88000 width=32)
                               (actual time=0.1..22.3 rows=88000 loops=1)
```

Reading this bottom-up:
1. Seq Scan on `users` → produces 88,000 rows.
2. Those rows flow into a `Hash` node, which builds a hash table.
3. Seq Scan on `orders` → produces 200,000 rows (the probe side).
4. Hash Join probes the hash table for each orders row, producing the join output.

### Scan node types

**Seq Scan**: reads every page of the table in order. Cost scales with table size. The right choice when a large fraction of rows will be returned. The wrong choice when you only need a handful of rows from a large table.

**Index Scan**: uses a B-tree (or other) index to find qualifying row pointers, then fetches the actual heap pages. Good for selective predicates (few rows). The random I/O of heap fetches makes it expensive at high selectivity.

**Index Only Scan**: like an Index Scan, but all needed columns are in the index itself — no heap fetch required. Requires the **visibility map** to be current (autovacuum must have run). Shows `Heap Fetches: N`; ideally N is near zero.

**Bitmap Index Scan + Bitmap Heap Scan**: a two-phase approach. The Bitmap Index Scan walks the index and builds a bitmap of which heap pages contain matching rows. The Bitmap Heap Scan then fetches those pages in physical order (reducing random I/O). Used when selectivity is moderate — too many rows for an Index Scan, too few to justify a full Seq Scan. Multiple Bitmap Index Scans can be combined with `BitmapAnd` / `BitmapOr` nodes.

### Join strategy nodes

**Nested Loop**: for each row from the outer (left) side, scan the inner (right) side. Total cost is proportional to `outer_rows × inner_cost`. Ideal when the outer side is tiny and the inner side has an index on the join key. Catastrophic when both sides are large.

**Hash Join**: build a hash table from the smaller relation (the "build" side), then scan the larger relation (the "probe" side) and look up each row in the hash table. Startup cost is high (must build the whole table), but throughput is good. Requires enough `work_mem` to hold the hash table; spills to disk if not.

**Merge Join**: sort both sides on the join key, then walk them in lockstep. Efficient when both sides are already sorted (e.g., from an index scan) — no sort cost is paid. Otherwise, sorting dominates. Good for large equi-joins when hash memory is limited.

### Statistics and the `pg_statistic` catalog

The planner estimates row counts from statistics collected by `ANALYZE`. These include:

- **`reltuples`** in `pg_class`: estimated total row count for the table.
- **Most-common values (MCVs)** per column: the planner knows if 40% of rows have `status = 'active'`.
- **Histogram buckets**: for range predicates outside the MCVs, the planner interpolates from a histogram.
- **Correlation**: how well the physical order of rows in the heap matches the logical order of a column. High correlation (near 1.0 or -1.0) means an index scan will be efficient because pages are read nearly sequentially.
- **`n_distinct`**: estimated number of distinct values. Used for GROUP BY and join cardinality estimates.

Statistics are refreshed by `ANALYZE` (run manually or via autovacuum). Stale statistics are a primary cause of bad plans.

The `statistics target` per column (default 100) controls how many MCVs and histogram buckets are stored. Raising it on skewed or high-cardinality columns improves estimates at the cost of slightly more planning time and catalog storage.

---

## The Workflow (Copy This)

Follow these steps every time you investigate a slow query.

**1. Reproduce the query in isolation.**

Run it on a non-production replica if possible, or during low traffic. Add a `LIMIT` to test syntax, but remove it before profiling — `LIMIT` changes the plan.

**2. Run `EXPLAIN (ANALYZE, BUFFERS)` and capture the full output.**

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT)
SELECT
    o.id,
    o.created_at,
    u.email,
    SUM(oi.unit_price * oi.quantity) AS total
FROM orders o
JOIN users u ON u.id = o.user_id
JOIN order_items oi ON oi.order_id = o.id
WHERE o.status = 'pending'
  AND o.created_at >= NOW() - INTERVAL '30 days'
GROUP BY o.id, o.created_at, u.email
ORDER BY o.created_at DESC;
```

**3. Find the most expensive node.**

Look at `actual time=X..Y` on each node. The node with the highest total actual time is where the real work is happening. Also look for high `shared read` counts — these indicate disk I/O you might be able to eliminate.

**4. Compare estimated rows vs. actual rows on every node.**

Look for large discrepancies. A factor of 10x or more is a red flag. A factor of 100x or more usually means the planner chose the wrong strategy entirely.

```
Seq Scan on orders  (cost=0.00..9800.00 rows=12 width=48)
                    (actual time=0.05..210.4 rows=47831 loops=1)
```

This is a serious misestimate: the planner expected 12 rows and got 47,831. Every node above this one made decisions based on 12 rows that were wildly wrong.

**5. Identify why the estimate is wrong.**

Common causes:
- Statistics are stale — run `ANALYZE orders;` and re-check.
- The predicate is correlated with another predicate (e.g., `status = 'pending' AND created_at > X` — the planner assumes column independence by default).
- The value is outside the histogram range (out-of-range values get a default low estimate).
- A function wraps the column, hiding it from statistics (`WHERE date_trunc('day', created_at) = '2026-06-01'` — use a range predicate instead).

**6. Check the join order and join strategy.**

If a Hash Join is building a hash table from a large relation when it should be the probe side, the planner had a bad estimate of one side's cardinality. If a Nested Loop appears with a large outer side and no index on the inner side, that's the bottleneck.

**7. Check `Heap Fetches` on Index Only Scans.**

A large number means the visibility map is stale. Running `VACUUM` on the table will fix it.

**8. Write your diagnosis.**

One paragraph: name the node, the misestimate, the likely cause, and what you'd try first (ANALYZE, extended statistics, index, query rewrite).

**9. Apply one change and re-measure.**

Change one thing at a time. Run `EXPLAIN (ANALYZE, BUFFERS)` again and compare. Do not stack changes — you won't know what helped.

---

## Produce the Artifact

Below is a realistic scenario. Work through it step by step using the workflow above, then write a one-paragraph diagnosis at the end.

### Schema

```sql
CREATE TABLE users (
    id         BIGSERIAL PRIMARY KEY,
    email      TEXT NOT NULL UNIQUE,
    plan       TEXT NOT NULL DEFAULT 'free',  -- 'free', 'pro', 'enterprise'
    country    TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE events (
    id         BIGSERIAL PRIMARY KEY,
    user_id    BIGINT NOT NULL REFERENCES users(id),
    event_type TEXT NOT NULL,
    occurred_at TIMESTAMPTZ NOT NULL,
    payload    JSONB
);

-- Simulated data distribution:
-- users: 500,000 rows. 80% plan='free', 18% plan='pro', 2% plan='enterprise'.
-- events: 20,000,000 rows. Most users have 10-50 events; 'enterprise' users
--         average 2,000 events each. occurred_at spans the last 3 years.

CREATE INDEX events_user_id_idx ON events (user_id);
CREATE INDEX events_occurred_at_idx ON events (occurred_at);
```

### The slow query

This query finds the number of events per enterprise user in the last 7 days.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    u.id,
    u.email,
    COUNT(e.id) AS event_count
FROM users u
JOIN events e ON e.user_id = u.id
WHERE u.plan = 'enterprise'
  AND e.occurred_at >= NOW() - INTERVAL '7 days'
GROUP BY u.id, u.email
ORDER BY event_count DESC;
```

### Sample plan output

```
Sort  (cost=1850.32..1850.44 rows=48 width=24)
      (actual time=18423.5..18423.6 rows=10000 loops=1)
  Sort Key: (count(e.id)) DESC
  Sort Method: quicksort  Memory: 1012kB
  Buffers: shared hit=82340 read=41200
  ->  HashAggregate  (cost=1847.82..1848.30 rows=48 width=24)
                     (actual time=18390.2..18410.1 rows=10000 loops=1)
        Group Key: u.id, u.email
        Batches: 1  Memory Usage: 3081kB
        ->  Nested Loop  (cost=0.56..1846.62 rows=240 width=16)
                         (actual time=0.3..17820.4 rows=2000000 loops=1)
              ->  Seq Scan on users  (cost=0.00..12500.00 rows=24 width=16)
                                     (actual time=0.1..95.2 rows=10000 loops=1)
                    Filter: (plan = 'enterprise')
                    Rows Removed by Filter: 490000
              ->  Index Scan using events_user_id_idx on events
                                     (cost=0.56..76.84 rows=10 width=8)
                                     (actual time=0.2..1.6 rows=200 loops=10000)
                    Index Cond: (user_id = u.id)
                    Filter: (occurred_at >= (now() - '7 days'::interval))
                    Rows Removed by Filter: 1800
```

### Your task

Read this plan. Fill in the blanks in this diagnosis template:

```
The most expensive node is [NODE NAME] at [actual time]. The planner estimated
[estimated rows] rows at the [PROBLEM NODE] but the query actually produced
[actual rows] rows. This misestimate occurred because [CAUSE]. As a result,
the planner chose [WRONG STRATEGY] instead of [BETTER STRATEGY]. The first
fix I would try is [ACTION] because [REASON].
```

### Reference diagnosis

Work through it yourself first, then compare:

> The most expensive node is the **Nested Loop** at actual time 17,820 ms. The planner estimated **24 rows** from the Seq Scan on `users` (the `plan = 'enterprise'` filter) but the query actually produced **10,000 rows** — a 400x underestimate. This misestimate occurred because `pg_statistic` has stale or insufficient statistics on the `plan` column: the planner did not know that 2% of 500,000 users equals 10,000 enterprise users, not 24. With only 24 expected outer rows, a Nested Loop looked cheap; with 10,000 actual outer rows, each triggering an Index Scan on `events`, the loop ran 10,000 times and read roughly 2,000,000 rows total. The first fix I would try is `ANALYZE users;` to refresh column statistics, followed by raising the statistics target on the `plan` column (`ALTER TABLE users ALTER COLUMN plan SET STATISTICS 500; ANALYZE users;`) to give the planner better MCV data for a low-cardinality skewed column. If the misestimate persists — because the planner still can't model the correlation between `plan` and row counts accurately — I would also evaluate a partial index on `events` for enterprise users or rewrite the join order with a CTE to force materialization.

---

## Pitfalls

### Pitfall 1: Trusting EXPLAIN without ANALYZE

`EXPLAIN` shows estimated costs. It tells you what the planner *planned*, not what actually happened. Two queries with identical `EXPLAIN` output can differ by 100x in actual runtime if one causes cache misses. Always use `EXPLAIN (ANALYZE, BUFFERS)` for diagnosis.

**Fix:** Reserve plain `EXPLAIN` only for queries you cannot afford to run (e.g., a DELETE on production with no replica).

---

### Pitfall 2: Reading the plan top-down

The root node of the plan (top of the output) is the *last* thing to execute. If you read top-down and stop at the first expensive-looking node, you may misdiagnose the cause. The expensive node is often a consequence of a misestimate several levels below.

**Fix:** Always read bottom-up. Find the most-indented nodes first, trace how their output feeds upward.

---

### Pitfall 3: Ignoring `loops`

A node that shows `actual time=0.1..2.3 rows=5 loops=10000` looks cheap in isolation. But its *total* contribution is `2.3 ms × 10,000 = 23,000 ms`. The planner's cost model accounts for loops; your eye might not.

**Fix:** Multiply `actual time` (total) by `loops` to get the true wall-clock contribution of a node. Some tools (like `pganalyze` or `explain.depesz.com`) do this automatically.

---

### Pitfall 4: Blaming the scan type

Seeing a Seq Scan and immediately adding an index is one of the most common mistakes. A Seq Scan is correct and optimal when the query returns a large fraction of the table. Adding an index on a low-selectivity predicate will be ignored by the planner (correctly) or, worse, used inefficiently.

**Fix:** Check selectivity first. What fraction of rows does this predicate match? If it is more than a few percent, a Seq Scan is likely appropriate. An index is most valuable for predicates that match less than ~5-10% of rows (the exact threshold depends on `random_page_cost` and caching).

---

### Pitfall 5: Forgetting to `ANALYZE` after bulk loads

After a large `INSERT`, `COPY`, or `UPDATE`, the statistics in `pg_statistic` may be stale until autovacuum runs. The planner will use old row counts and produce bad estimates immediately after the load.

**Fix:** Run `ANALYZE <table>;` explicitly after any significant data change. In migration scripts, always include `ANALYZE` on the affected tables.

---

### Pitfall 6: Benchmarking with a cold cache

The first run of a query after a server restart is not representative. Postgres's shared buffer cache is empty, so almost every page is a `shared read`. Subsequent runs will be much faster as pages are cached.

**Fix:** Run the query at least twice before treating results as meaningful. If you *want* to measure worst-case (cold-cache) performance, that's fine, but label it explicitly.

---

### Pitfall 7: Wrapping columns in functions

The predicate `WHERE date_trunc('day', occurred_at) = '2026-06-01'` hides `occurred_at` from the statistics system. The planner cannot use the histogram for `occurred_at` — it sees an opaque function call and uses a generic low selectivity estimate.

**Fix:** Rewrite as a range predicate: `WHERE occurred_at >= '2026-06-01' AND occurred_at < '2026-06-02'`. This is indexable and statistics-aware.

---

### Pitfall 8: Stopping after one fix

You run `ANALYZE`, the plan improves, and you close the ticket. But the root cause — a skewed column with a low statistics target, or a missing index — is still there waiting to bite you again after the next data shift.

**Fix:** After fixing the immediate plan, ask: "What will cause this to break again?" Then address the structural issue (statistics target, index, query rewrite).

---

## Terms Used

**Plan node**: A single operation in the query execution tree. Examples: Seq Scan, Index Scan, Hash Join, Sort, HashAggregate.

**Planner / optimizer**: The Postgres subsystem that generates candidate execution plans and selects the one with the lowest estimated cost.

**Startup cost**: The estimated cost before the first row of a node's output can be produced. High for nodes that must fully process their input before emitting anything (e.g., Sort, Hash).

**Total cost**: The estimated cost to produce all rows from a node.

**Actual time**: The real wall-clock time (in milliseconds) measured during `EXPLAIN ANALYZE` execution. Reported as `startup..total` per node.

**Loops**: The number of times a node was executed. For the inner side of a Nested Loop, this equals the number of outer rows.

**Seq Scan**: Full sequential scan of a table's heap pages. O(table size), low startup cost.

**Index Scan**: Uses an index to find row pointers, then fetches heap pages. Good for high-selectivity predicates.

**Index Only Scan**: Like an Index Scan, but all required columns are covered by the index. No heap fetch if the visibility map confirms row visibility.

**Bitmap Heap Scan / Bitmap Index Scan**: Two-phase scan that collects matching heap page locations into a bitmap (via Bitmap Index Scan), then fetches those pages in physical order (via Bitmap Heap Scan). Reduces random I/O at moderate selectivity.

**Nested Loop**: Join strategy that iterates over the outer relation and for each row probes the inner relation. Optimal when the outer is small and the inner has an index.

**Hash Join**: Join strategy that builds a hash table from the smaller (build) side and probes it with the larger (probe) side. Good for large unsorted equi-joins.

**Merge Join**: Join strategy that requires both sides sorted on the join key; walks them in lockstep. Efficient when sort is free (index) or when `work_mem` limits hash join.

**Row-count misestimate**: A large discrepancy between the planner's estimated rows and the actual rows produced by a node. The primary signal that statistics are stale or the query structure obscures column statistics.

**`pg_statistic`**: The system catalog where column statistics (MCVs, histograms, correlation, n_distinct) are stored after `ANALYZE` runs.

**Statistics target**: Per-column setting controlling how many MCV entries and histogram buckets are stored. Higher values improve estimates on skewed or high-cardinality columns.

**`shared hit`**: Pages found in Postgres's shared buffer cache (in-memory, fast).

**`shared read`**: Pages fetched from disk or the OS page cache (slower than shared hit).

**Visibility map**: A per-table bitmap that marks which pages have all their rows visible to all transactions. Required by Index Only Scan to skip heap fetches. Maintained by `VACUUM`.

**`ANALYZE`**: The SQL command (and the phase of autovacuum) that samples table data and updates `pg_statistic`. Must be run after significant data changes for the planner to have accurate estimates.

**Cost units**: Abstract units used by Postgres's cost model. Not seconds. Baseline: one sequential 8 KB page read = 1.0 cost unit. Configurable via GUCs.

**GUC (Grand Unified Configuration)**: Postgres's runtime configuration parameters, set in `postgresql.conf` or via `SET`. Relevant here: `seq_page_cost`, `random_page_cost`, `cpu_tuple_cost`, `work_mem`.

---

## Going Deeper

**Read next within this series:** L06 — Indexing Strategy. You now know how to spot a bad plan and trace it to a missing or misused index. The next rung teaches you how to choose the right index type for the access pattern, design composite and partial indexes deliberately, and resist the temptation to index everything.

**Deepen this rung:**

- `auto_explain`: A Postgres extension that logs slow query plans automatically. Configure `auto_explain.log_min_duration` to capture production plans without manual intervention.
- **Extended statistics**: `CREATE STATISTICS` lets you tell the planner about correlations between columns (`CREATE STATISTICS s ON col_a, col_b FROM table`). This fixes the independence assumption that causes multi-predicate misestimates.
- **`pg_stats` view**: A human-readable view of `pg_statistic`. Inspect `most_common_vals`, `most_common_freqs`, `histogram_bounds`, and `correlation` for any column to understand what the planner sees.
- **`explain.depesz.com` and `explain.dalibo.com`**: Paste your `EXPLAIN (ANALYZE, BUFFERS)` output into these web tools for color-coded, loop-adjusted visualization. Invaluable for large plans.
- **`pg_stat_user_tables`**: Check `last_autoanalyze` and `n_live_tup` vs. `n_dead_tup` to understand whether autovacuum is keeping up with your workload.
- **Geqo and join ordering**: For queries joining many tables (default threshold: 8), Postgres switches to a genetic algorithm for plan search rather than exhaustive enumeration. Understanding this explains why plan stability can degrade at high join counts.

**The bridge to L06:** Every misestimate you've learned to spot points toward an index — or the wrong index. The next lesson is about building exactly the right one.
