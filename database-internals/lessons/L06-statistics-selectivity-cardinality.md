# Statistics, Selectivity, and Cardinality

> **The planner is only as good as its map**: row estimates come from periodically-gathered statistics — stale or correlation-blind statistics produce plans that are confidently, catastrophically wrong.

**Tier:** Intermediate  ·  **Lesson handle:** A query whose plan is driven by a bad cardinality estimate from correlated columns: the wrong estimate demonstrated, fixed via refreshed/extended statistics, and the plan change shown, with a note on the selectivity math that misled the planner.

---

## Intuition

Picture a GPS navigator routing you across a city. The navigator's maps were last updated several months ago. Since then, a major bridge has been closed, a new highway bypass has opened, and the entire downtown grid has been made one-way in a new direction. The navigator has no idea. It has perfect routing logic — it knows Dijkstra's algorithm cold — but every estimate it makes about travel time flows from the old map. So it confidently sends you down the closed bridge, ignores the fast bypass entirely, and routes you against traffic on the one-way streets.

The query planner is that navigator. The statistics gathered by the analyze step are the map. The planner's logic — how it computes join orders, how it chooses between an index scan and a full table scan, how it estimates memory for a hash join — is sound. But every number it produces flows from statistics that were collected at some point in the past, not by observing the query live. If the data has changed significantly, or if the statistics never captured a relationship between columns that exists in the data, the planner will route you straight into a disaster with complete confidence.

This lesson is about understanding where those statistics come from, what they actually contain, how the planner turns them into row count estimates, and — most importantly — the specific way they fail when columns are correlated. Once you understand the failure mode from its root cause, the fixes are obvious.

---

## What's actually happening

### Statistics are gathered periodically, not continuously

The database does not watch every INSERT, UPDATE, and DELETE and continuously update its model of the data. That would be prohibitively expensive. Instead, it runs an operation — typically called ANALYZE (PostgreSQL, most SQL-standard engines) or UPDATE STATISTICS (SQL Server) or ANALYZE TABLE (MySQL/InnoDB) — that samples the table and builds a statistical summary. In many engines this runs automatically in the background on a schedule or when enough rows have changed, but it is fundamentally a periodic batch operation. Between runs, the statistics are frozen.

This matters because the world moves on. A bulk load might double the size of a table overnight. A seasonal spike might shift the distribution of a column dramatically. A DELETE sweep might hollow out entire value ranges. None of that changes the statistics until the next analyze run.

### What the statistics actually contain

When an analyze completes on a table, it stores roughly four kinds of summary for each column:

**Row count.** The total number of rows in the table (or more precisely, a recent estimate of it). Every per-column selectivity estimate is multiplied against this to produce a cardinality.

**Histogram.** A bucketed summary of how values are distributed across the column's range. Imagine dividing the sorted list of values into equal-sized buckets and recording the boundaries. Given a predicate like `WHERE amount BETWEEN 100 AND 200`, the planner uses the histogram to estimate what fraction of values fall in that range. Histograms capture shape — whether the distribution is uniform, clustered, or long-tailed — but they do so approximately. Narrow buckets mean better precision; wider buckets (because the engine only stores a fixed number of histogram entries) mean cruder approximation.

**Most-common values (MCV).** For skewed columns, the histogram alone is not enough. If 60% of rows have `status = 'active'` and 2% have `status = 'cancelled'`, a histogram that doesn't notice the spike will estimate both badly. So the engine separately records a list of the most frequent values and their frequencies. When a predicate matches one of those values, the planner uses the MCV frequency directly instead of interpolating from the histogram. This gives much better estimates for the common, important cases.

**N-distinct.** The estimated number of distinct values in the column. This is used heavily in join cardinality estimation and GROUP BY estimation. If a column has 10 distinct values, joining on it is very different from joining on a column with 10 million distinct values. N-distinct can be positive (an exact count) or negative (a fraction of the total row count, meaning "this many distinct values per row" — a way of expressing that distinct count scales with table size).

These four summaries — row count, histogram, MCV list, n-distinct — are what the planner is actually working with when it produces every row estimate you see in an EXPLAIN output.

### Selectivity: the fraction a predicate keeps

Selectivity is a number between 0 and 1. It is the fraction of rows a predicate is estimated to keep. A predicate with selectivity 0.01 is estimated to keep 1% of rows; one with selectivity 0.5 keeps half.

The planner computes selectivity from statistics. For an equality predicate on a column (`WHERE city = 'Toronto'`), it checks whether 'Toronto' appears in the MCV list. If so, it uses that recorded frequency directly. If not, it estimates based on the histogram and n-distinct: roughly 1 divided by the estimated number of distinct values, assuming uniform distribution among values not in the MCV list.

For range predicates, it uses the histogram to estimate what fraction of buckets fall inside the range, interpolating at the boundaries.

Selectivity is important because it drives two critical decisions:

1. **Index scan vs full scan.** If a predicate has very high selectivity — it keeps only 0.1% of rows — fetching those rows via an index is cheap. The planner jumps to the specific pages that matter. If selectivity is low — it keeps 60% of rows — a full sequential scan is almost always cheaper, because the random page fetches of an index scan on 60% of rows will be slower than just reading the table front to back. The crossover point is not fixed; it depends on table size, page layout, and hardware, but it is usually somewhere between 5% and 20% of rows.

2. **Join order and join strategy.** In a multi-table join, the planner estimates the number of rows that survive the WHERE clause on each table (the cardinality after filtering) and uses that to decide which table to probe first, which join algorithm to use, and how much memory to budget. If a filter on Table A is estimated to produce 100 rows, and Table B has 10 million rows, the planner will scan A first and probe B with those 100 rows. If the estimate for A is wrong by a factor of 1,000 and it actually produces 100,000 rows, the entire plan is built on a false premise.

### Cardinality: estimated rows out of a node

Cardinality is the estimated number of rows flowing out of a plan node. It is what you see in the "rows" column of EXPLAIN output next to each node. Every node in the plan tree has a cardinality estimate: the leaf scan nodes estimate rows based on table statistics and predicates; join nodes combine the cardinalities of their inputs with estimates about how many rows survive the join condition; aggregate and sort nodes pass cardinality through or reduce it.

The relationship is: `cardinality = total_rows × selectivity` for a simple single-predicate scan. For joins, the formula grows more complex, but selectivity is always the key ingredient.

### Why composite index column order connects to selectivity

Rung 3 established the leftmost-prefix rule: a composite index on `(a, b, c)` can serve a query filtering on `a`, or `a` and `b`, but not on `b` alone. The selectivity angle gives you the performance intuition for why you want the most selective column first in a composite index.

If you have a composite index on `(city, status)` and your query filters `WHERE city = 'Toronto' AND status = 'active'`, the planner will use `city` to narrow the index scan to a subtree of pages, then walk forward through those pages checking `status`. If `city` is highly selective (say, 0.002 — 0.2% of rows), the index scan lands on very few pages and the `status` check is nearly free. If you had reversed the index to `(status, city)` and `status` has low selectivity (0.6 — most rows are 'active'), the planner must scan 60% of the index to find rows with any given city, which may be slower than just scanning the table.

High-selectivity columns first in a composite index reduces the number of index pages scanned. This is a direct consequence of what selectivity means.

### The correlated-columns failure: the independence assumption

Here is where statistics fail in a specific, predictable, and extremely common way.

When a WHERE clause has multiple predicates, the planner needs to estimate the combined selectivity. For example:

```sql
WHERE city = 'Toronto' AND postal_code = 'M5V 2T6'
```

How does the planner combine the selectivity of `city = 'Toronto'` and `postal_code = 'M5V 2T6'`?

By default, it multiplies them. If `city = 'Toronto'` has selectivity 0.03 (3% of rows are in Toronto) and `postal_code = 'M5V 2T6'` has selectivity 0.0001 (one specific postal code in a large dataset), the combined estimate is:

```
0.03 × 0.0001 = 0.000003
```

Applied to a table of 10 million rows, this gives an estimated cardinality of 30 rows.

But this multiplication assumes the two predicates are statistically independent — that knowing a row is in Toronto tells you nothing about whether its postal code is M5V 2T6. This assumption is obviously, catastrophically false. Postal codes are nested inside cities. Every row with `postal_code = 'M5V 2T6'` is in Toronto by definition. The correct selectivity for the combined predicate is roughly just the selectivity of `postal_code = 'M5V 2T6'` alone, because the city predicate adds no additional filtering once you've filtered on the postal code.

If `postal_code = 'M5V 2T6'` matches 800 rows in a 10 million row table, the real answer is 800 rows. The planner estimated 30. It is off by more than an order of magnitude.

This is the independence assumption, and it is baked into the default statistics model. The planner has no idea that city and postal_code are correlated unless you explicitly tell it.

What does a factor-of-27 under-estimate do to the plan? The planner thinks it is dealing with a tiny result set. So it might:

- Choose a nested loop join over a hash join, expecting the outer side to produce only 30 rows. When it actually produces 800, the nested loop does 800 probes instead of 30, which can be substantially slower than the hash join the planner would have chosen at 800 rows.
- Allocate very little memory to the hash bucket, forcing a spill to disk.
- Choose a join order that puts a large table on the inner side of the nested loop because the outer side looks tiny.

All of this damage flows from a single wrong multiplied-selectivity estimate. And because the plan is compiled once (or cached), every execution using that plan pays the cost.

The key insight is that this failure is not random. It is systematic and predictable. Any pair of columns where one logically determines or constrains the other will trigger it: country and state/province; manufacturer and model; account type and account subtype; date and day-of-week; ZIP code and city; product category and subcategory. These are everywhere in real data, and the default statistics model has no way to know about them.

### Fixes from the cause

Since the problem is that the planner lacks knowledge of correlation, the fixes all boil down to giving it that knowledge.

**Refresh statistics.** Before assuming a correlation problem, verify the statistics are current. If a bulk load just added 5 million rows to a 1 million row table, the statistics still reflect the old table. The n-distinct estimates, histogram bucket boundaries, MCV lists, and row count are all off. Running ANALYZE on the table brings them up to date. In many engines, autovacuum/auto-analyze will do this eventually, but "eventually" is not immediate, and after a large bulk load it may need a manual kick.

**Create extended statistics (multi-column statistics).** PostgreSQL (and some other engines in varying forms) allows you to define statistics objects that capture the joint distribution of two or more columns. The syntax is roughly:

```sql
CREATE STATISTICS s_city_postal (dependencies) ON city, postal_code FROM addresses;
ANALYZE addresses;
```

Once this exists and has been analyzed, the planner can detect that `postal_code` functionally depends on `city` (or more precisely, that they are highly correlated) and stop multiplying their selectivities independently. Instead, it uses the joint statistics to produce a single, much more accurate combined estimate.

This is the most direct fix for the correlated-columns problem. It does not require changing the query or the schema — it just adds information the planner previously lacked.

**Rewrite the predicate.** Sometimes you can restructure the query to avoid presenting the correlated predicates as independent conditions. If you are filtering on `postal_code` and you know it implies the city, you might simply drop the `city` predicate from the WHERE clause (if the postal code filter is sufficient). This removes one predicate from the multiplication entirely. It is a workaround rather than a root-cause fix, but it is sometimes the fastest path.

**Hints (engine-specific).** Some engines allow query hints that force a join strategy or join order. This is a last resort — it overrides the planner's judgment permanently, meaning if the data distribution changes later, the hint becomes wrong in the new direction. Use hints only when extended statistics cannot be created and the cost is clear and measured.

### Stale statistics and plan flips

One of the most operationally disruptive manifestations of the statistics problem is the sudden plan flip: a query that has been fast for months suddenly slows down overnight, with no change to the query or schema.

What happened? The data distribution shifted enough that the planner's statistics now suggest a different plan is optimal. Maybe a bulk data migration changed the shape of a column's distribution. Maybe a long-running archival job deleted a large fraction of rows, making the table much smaller. Maybe a seasonal event made a previously rare value extremely common, pushing it out of the histogram's accurate range.

When the planner re-optimizes the query (or when a cached plan is invalidated), it picks a new plan based on the current (but possibly stale) statistics. If those statistics now suggest — wrongly — that a full scan is cheaper than an index scan, or that a nested loop is cheaper than a hash join, the query starts running slower. Crucially, the query itself is correct — it still returns the right answer. It is just slow.

The diagnostic signature is a large divergence between estimated rows and actual rows in EXPLAIN ANALYZE output. If a node estimates 50 rows and produces 50,000, the plan built around that node's estimate is almost certainly wrong.

The fix is almost always: run ANALYZE on the affected table, then re-examine the plan. If the plan improves, the problem was stale statistics. If the plan is still wrong after fresh statistics, the problem is structural — correlation, skew, or an inherent limitation in single-column statistics — and extended statistics or query restructuring is needed.

### Parameter-sensitive plans and data skew

One subtler variant of the statistics problem is parameter sensitivity. A parameterized query has a single compiled plan, but the parameter value varies across executions. If the column has a highly non-uniform distribution — most of the rows cluster around a few values, with a long tail of rare values — then a plan that is correct for a rare, highly selective value is wrong for a common, low-selectivity value, and vice versa.

Imagine a query `WHERE status = $1`. If `status = 'active'` matches 80% of rows and `status = 'cancelled'` matches 0.1% of rows, the optimal plan for 'cancelled' is an index scan (high selectivity) while the optimal plan for 'active' is a full scan (low selectivity). If the plan is compiled once with a generic estimate, it will be wrong for whichever end of the distribution is not well-represented by the generic estimate.

Different engines handle this differently. Some use generic plan estimates and accept the compromise. Some implement plan caching with re-optimization triggers. Some (at increased optimization cost) generate parameter-specific plans. The common thread is: data skew means no single plan is optimal for all parameter values, and statistics gathered on the overall distribution cannot capture this without additional machinery.

The qualitative lesson is: when you see a query that is fast for some parameter values and slow for others, suspect data skew combined with a plan cached or compiled for an unrepresentative estimate.

---

## The workflow (copy this)

Use this procedure whenever a query is slower than expected and you suspect the planner's estimate is the cause.

1. **Run EXPLAIN ANALYZE.** This executes the query and shows both estimated rows (what the planner predicted) and actual rows (what execution produced) for every plan node. Do not just use EXPLAIN — you need the actual counts.

2. **Read the plan from the leaves inward.** The leaf nodes are the table/index scans; rows flow upward through join and aggregate nodes. Find the first node where estimated rows diverges significantly from actual rows. A factor of 2–3x is normal noise; a factor of 10x or more is a clear signal.

3. **Check statistics freshness.** Look at the statistics for the table(s) involved. In PostgreSQL, `pg_stat_user_tables` shows the last time statistics were gathered and approximately how many rows have changed since. If the table has undergone large changes since the last analyze, run ANALYZE and re-examine the plan.

4. **Check for correlation.** If statistics are reasonably fresh but the estimate is still badly wrong, look at the predicates. Are any of them on columns that are logically related? Country and state? City and postal code? Product category and subcategory? If so, the independence assumption is the likely cause.

5. **Create extended statistics.** Define a statistics object covering the correlated columns, run ANALYZE, and re-examine the plan. The estimate should improve substantially for queries filtering on both columns.

6. **Verify the plan changed and the query is now fast.** EXPLAIN ANALYZE again. Confirm that the estimated rows are now close to actual rows for the previously-bad node, and that the overall plan changed appropriately (e.g., nested loop replaced by hash join, or join order changed). Measure wall-clock execution time to confirm improvement.

7. **Document what you found.** Note the table, the columns, the nature of the correlation, and the extended statistics created. This context is useful for the next engineer who sees a similar plan problem.

---

## Produce the artifact

The artifact is a demonstration of the correlated-columns mis-estimate and its fix. Use this template, filling in the specifics from your own table and data.

```
CORRELATED-COLUMNS CARDINALITY DEMO
=====================================

TABLE: <schema>.<table>
ROWS: ~<N> total

CORRELATED COLUMNS:
  col_a: <description>   (e.g., city VARCHAR)
  col_b: <description>   (e.g., postal_code VARCHAR)
  Nature of correlation: <describe it>   (e.g., postal codes are nested inside cities)

QUERY:
  SELECT <cols>
  FROM <table>
  WHERE col_a = '<val_a>'
    AND col_b = '<val_b>';

BEFORE (no extended statistics):
  EXPLAIN ANALYZE output — key node:
    Node type: <e.g., Seq Scan / Index Scan / Hash Join>
    Estimated rows: <X>
    Actual rows:    <Y>
    Divergence factor: ~<Y/X>x

  Selectivity math the planner used (independence assumption):
    sel(col_a = '<val_a>') ≈ <s1>
    sel(col_b = '<val_b>') ≈ <s2>
    Combined (assumed independent): <s1> × <s2> = <product>
    Estimated cardinality: <total_rows> × <product> = <wrong_estimate>
    Actual cardinality: <actual_rows>

  Consequence: planner chose <wrong strategy> because it expected <wrong_estimate> rows.

FIX:
  -- Step 1: create extended statistics
  CREATE STATISTICS s_<table>_cola_colb (dependencies)
    ON col_a, col_b
    FROM <schema>.<table>;

  -- Step 2: gather statistics
  ANALYZE <schema>.<table>;

AFTER (with extended statistics):
  EXPLAIN ANALYZE output — same node:
    Node type: <updated node type if changed>
    Estimated rows: <new_X>   (closer to actual)
    Actual rows:    <Y>       (same)
    Divergence factor: ~<new_X/Y>x   (much smaller)

  Plan change: <describe what changed — e.g., nested loop → hash join, join order flip>
  Execution time before: ~<T1> ms
  Execution time after:  ~<T2> ms

SELECTIVITY NOTE:
  The wrong estimate arose because the planner multiplied independent selectivities.
  The correct combined selectivity is not s1×s2 but closer to max(s1, s2) or the
  joint frequency of (col_a='<val_a>', col_b='<val_b>') directly.
  Extended statistics give the planner this joint frequency, breaking the independence
  assumption for this column pair.
```

---

## Pitfalls

**Pitfall 1: Never refreshing statistics after bulk loads.**
The tell: you run a large ETL job, inserting or updating millions of rows, and suddenly several queries that were fast are slow. EXPLAIN ANALYZE shows estimated rows dramatically lower than actual rows.
Fix: build `ANALYZE <table>` into your ETL pipeline as a final step, after the data load and before the job is declared complete. Do not rely on autovacuum/auto-analyze to catch up in time — after a large bulk operation, the statistics are stale immediately and queries run against the new data start suffering immediately.

**Pitfall 2: Assuming predicate independence across obviously correlated columns.**
The tell: two or more predicates in your WHERE clause are on columns where one logically constrains or determines the other (geographic hierarchy, category/subcategory, account type/subtype). The plan uses a nested loop or allocates very little memory to a hash join, and actual rows are far higher than estimated.
Fix: create extended statistics covering the correlated columns. One statistics object per correlated pair (or group) is usually enough. Re-analyze after creating the object.

**Pitfall 3: Trusting plan stability after a data-distribution shift.**
The tell: a query has been running fine for a long time and then suddenly slows down or flips to a wildly different plan, with no code change. Developers assume the database "broke" or blame an unrelated deployment.
Fix: run EXPLAIN ANALYZE and compare estimated vs actual rows before assuming the problem is in the application code. If the plan changed, the statistics changed — either they were refreshed and now suggest a different (but wrong) plan, or they are stale and reflect a now-inaccurate distribution. Analyze the table, compare plans, and measure.

**Pitfall 4: Over-indexing instead of fixing statistics.**
The tell: a developer notices a slow query, sees a scan node, and adds an index to avoid the scan. The query gets faster, but only for that one predicate combination. A few weeks later, another correlated-predicate query is slow, and another index is added. The table accumulates many indexes; write performance degrades; the root cause (missing extended statistics) is never addressed.
Fix: before adding an index, verify the plan is wrong because of a bad estimate, not because a useful index simply doesn't exist. If the estimate is wrong, fix the statistics first. You may find the existing indexes are already being ignored because of the bad cardinality estimate, and fixing the estimate makes the planner use them correctly.

**Pitfall 5: Ignoring data skew in parameterized queries.**
The tell: a query runs fast for most parameter values in testing but is slow in production for specific values. The difference is that production has a skewed distribution — some parameter values are extremely common — and the plan cached for one value is wrong for the others.
Fix: examine the distribution of the parameter column. If it is heavily skewed, consider whether the engine supports per-value plan specialization or whether you need to split the query into separate paths for the common and rare values. At minimum, document the skew so the next engineer knows to look there.

**Pitfall 6: Assuming the planner samples the entire table.**
The tell: a developer believes the statistics must be perfect because "the database knows what's in the table." They do not realize that analyze uses sampling, not a full scan, and that the sample size is bounded by configuration.
Fix: understand that statistics are approximate by design. On very large tables, the default sample size may not be enough to accurately represent rare values or precise histogram bucket boundaries. Most engines allow increasing the statistics target for specific columns — particularly columns used in selective predicates — at the cost of slower analyze operations and larger statistics storage. For columns where the planner's estimates are consistently inaccurate on a well-maintained table, increasing the statistics target is the right lever.

---

## Terms used

- **Statistics** — periodically gathered summaries of a table's data (row counts, distributions) that the planner uses to estimate costs. Not measured live per query; snapshotted by an analyze operation.

- **Analyze (statistics gathering)** — the operation that samples a table and refreshes its statistics. May run automatically (autovacuum, auto-analyze) or manually. Must be run after large data changes for statistics to reflect the new state.

- **Histogram** — a per-column summary of value distribution used to estimate how many rows a predicate keeps. Stores bucket boundaries across the sorted value range; the planner interpolates within buckets to estimate range predicate selectivity.

- **Most-common values (MCV)** — a stored list of frequent column values and their frequencies. When a predicate matches one of these values, the planner uses its recorded frequency directly rather than estimating from the histogram, giving accurate results for skewed distributions.

- **N-distinct** — the estimated number of distinct values in a column. Used in join cardinality estimation and GROUP BY estimation. Can be expressed as an absolute count or as a fraction of total rows.

- **Selectivity** — the fraction of rows a predicate is estimated to keep. A value between 0 and 1. Low selectivity (close to 0) means few rows survive; high selectivity in the colloquial sense means the predicate is very specific. Low selectivity favors index scans; high (near 1) selectivity favors full scans. Note: the term is occasionally used with opposite polarity in casual speech — here, selectivity = fraction kept, so 0.001 is a highly selective predicate.

- **Cardinality** — the estimated number of rows flowing out of a plan node. Computed as total rows multiplied by the combined selectivity of all predicates applied at that node. Every downstream plan decision is built on cardinality estimates.

- **Independence assumption** — the planner's default assumption that multiple predicates on different columns are uncorrelated, allowing their selectivities to be multiplied together. This assumption is violated whenever one column logically constrains another.

- **Extended / multi-column statistics** — statistics that capture the joint distribution of two or more columns, allowing the planner to estimate combined predicate selectivity accurately for correlated columns. Defined explicitly; require a follow-up ANALYZE to populate.

- **Data skew** — uneven distribution of values in a column. A few values are very common, many values are rare. Skew means a single estimate or plan is wrong for some parameter values, even if it is correct on average.

---

## Going deeper

**Inspect your engine's stats for a mis-estimating query.**
Take any query where EXPLAIN ANALYZE shows a large divergence between estimated and actual rows. Look up how your engine exposes its per-column statistics (PostgreSQL: `pg_stats`; MySQL: `INFORMATION_SCHEMA.COLUMN_STATISTICS`; SQL Server: `sys.dm_db_stats_histogram`). For each predicate column, examine the histogram, the MCV list, and the n-distinct value. Try to reproduce the planner's selectivity calculation by hand: find where your predicate value falls in the histogram, or match it against the MCV list. Compare your result to the estimated rows. This exercise makes the statistics machinery concrete rather than abstract, and you will immediately see whether the estimate is reasonable given what the statistics contain.

**Practice the extended statistics fix.**
Find two logically correlated columns in a table you have access to (country+state, category+subcategory, zip+city, or any other hierarchical pair). Write a query filtering on both. Check the estimated rows against actual. Then create an extended statistics object, re-analyze, and re-check. Observe both the change in the estimated rows and whether the plan itself changes.

**Bridge to Rung 7: The Write-Ahead Log and Durability.**
This lesson has focused on how the planner reads and reasons about data. But before any data can be read, it has to be written — and written durably, so that a crash between the write and the disk flush does not lose it. Rung 7 goes inside the write path: how the write-ahead log turns random page writes into sequential log appends, what fsync actually does, and how the durability guarantee sits on a spectrum depending on how aggressively you flush. If you have wondered why database writes sometimes feel fast and sometimes feel slow depending on commit settings, or what actually happens to your data if the server crashes mid-transaction, Rung 7 is the answer.
