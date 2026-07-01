# Database Query Optimization — Making Slow Queries Fast in Practice — Dictionary

Every term used across the ten lessons of this guide, defined in plain English and ordered roughly alphabetically.

---

- **Analyze step** — the operation that gathers or refreshes table statistics for the planner. In PostgreSQL this is `VACUUM ANALYZE` or just `ANALYZE`; MySQL calls it `ANALYZE TABLE`. Without periodic runs, the planner works from stale numbers.

- **Baseline** — a recorded measurement of a query's performance before any change is made, used as the reference point to judge whether an optimization actually helped. A baseline must capture the same workload and cache temperature each time it is taken.

- **Batching (IN list / join)** — the technique of combining many per-row lookups into a single query by using a join or an `IN(...)` list. Instead of firing one query per item, one round trip retrieves all the items at once.

- **Blast radius** — the scope of side effects a fix carries: adding an index slows all writes to that table, rewriting one query touches only that query, and changing statistics can shift the plans of unrelated queries. Estimating blast radius before deploying a change is a core discipline at the advanced and expert rungs.

- **Cached aggregate** — a stored aggregate value, such as a count or a sum, kept in a column or summary table so reads do not recompute it every time. The trade-off is that every write that changes the underlying data must also update the cached value.

- **Cardinality** — the estimated number of rows flowing out of a plan node. The planner uses cardinality estimates to choose join strategies and index use; when the estimate is badly wrong, the chosen plan is often wrong too.

- **Composite (multi-column) index** — an index sorted first by its leading column, then by the second column within ties, and so on. It can serve queries that constrain a leading prefix of those columns, but not queries that skip the first column entirely.

- **Correlated columns** — columns whose values are statistically dependent on one another, such as city and postal code. The planner assumes columns are independent by default; when they are correlated, combined selectivity estimates can be far too low.

- **Cost (planner cost)** — a dimensionless number the planner assigns to each candidate plan to compare alternatives. It is not milliseconds; it is a relative estimate based on I/O and CPU weights, and two plans are compared by their total cost, not wall time.

- **Covering index** — an index that includes every column a query reads — both the columns in WHERE/JOIN and those in SELECT — so the database can answer the query entirely from the index without touching the table at all.

- **Denormalization** — deliberately duplicating or precomputing data to make reads faster, accepting higher write-path cost and potential staleness. Common forms include storing a derived column, a cached aggregate, or a rollup table.

- **Distinct-value count (n-distinct)** — the estimated number of distinct values in a column, used in cardinality estimation. A column with very few distinct values has low selectivity; one with many has high selectivity.

- **Eager loading** — an ORM technique that loads related data up front in one or two queries — typically using a join or a second batched query — to avoid issuing one query per item later. It is the standard cure for the N+1 pattern.

- **Estimated rows vs actual rows** — the planner's predicted row count for a node versus the count the node actually produced at runtime. A large gap between these two numbers is the key diagnostic signal when a plan chooses the wrong strategy.

- **EXPLAIN** — a command that shows the query plan the database intends to use, annotated with the planner's pre-run estimates for cost and row count. It does not run the query, so it is safe to use on expensive statements.

- **EXPLAIN ANALYZE** — a command that actually executes the query and then reports the plan with real row counts, real timings, and any discrepancies with the planner's estimates. Because it runs the query, it should be used cautiously on writes or on production with large tables.

- **Expression (functional) index** — an index built on the result of a function or expression applied to a column, such as `LOWER(email)`. Useful when queries consistently filter on that transformation; without it, the function call on the column makes the predicate non-sargable.

- **Extended (multi-column) statistics** — statistics that record correlation between a pair or group of columns so the planner can estimate their combined selectivity instead of multiplying independent estimates. Created explicitly in PostgreSQL with `CREATE STATISTICS`.

- **Freshness cost** — the degree of staleness a precomputed structure accepts: a materialized view or rollup table is only as current as its last refresh, and that lag is the price paid for fast reads.

- **Hash join** — a join strategy that builds a hash table from one input (the build side) and then probes it with each row from the other input (the probe side). Well-suited to large, unsorted inputs where neither side fits into a nested loop efficiently.

- **Histogram** — a per-column statistic that describes how values are distributed across buckets. The planner uses it to estimate the selectivity of range predicates and inequalities.

- **Hypothesis (plan-grounded)** — a specific, testable explanation of why a query is slow, drawn from reading its plan and statistics, that predicts what a single change will fix. A hypothesis without a plan anchor is just a guess.

- **Implicit type mismatch** — a comparison between a column and a literal or parameter of a different data type, causing the database to implicitly cast one side. The cast typically wraps the column, making the predicate non-sargable.

- **Index** — a sorted side-structure holding a copy of one or more columns plus a pointer (row ID or primary key) back to the full row. The database uses it to locate matching rows without scanning every page of the table.

- **Index scan** — a plan operation that traverses an index to find matching entries and then fetches the corresponding rows from the table. Faster than a sequential scan when only a small fraction of rows match.

- **Index-only scan** — a plan operation that answers a query entirely from a covering index, never touching the table pages. It is the fastest read path because it minimizes I/O.

- **Join column** — the column or columns on which two relations are matched in a join. Whether the join column is indexed, and whether the statistics on it are accurate, heavily influences which join strategy the planner picks.

- **Keyset (seek) pagination** — a paging technique that records the sort-key value of the last row seen and seeks past it on the next page, using a `WHERE key > :last_seen` predicate. Unlike offset pagination, cost does not grow with page depth.

- **Latency** — how long a single query takes from the moment it is sent until the last result row arrives back at the caller. It is the primary per-query speed measurement and the number most users directly experience.

- **Leading wildcard** — a `LIKE` pattern that begins with `%`, such as `LIKE '%foo'`. An index cannot use it because the index is sorted left-to-right and there is no left anchor to seek to; it forces a sequential scan.

- **Leftmost-prefix rule** — a composite index can serve a query only when the query constrains a leading prefix of the index's columns. A query that skips the first column and only filters on the second column cannot use the index.

- **Materialized view** — a stored, refreshable snapshot of a query's result set that serves reads quickly. It must be refreshed — automatically or manually — to stay current, and the refresh cost is part of the design decision.

- **Merge join** — a join strategy that walks two already-sorted inputs in lockstep, advancing whichever side has the smaller current key. Ideal when both sides arrive sorted on the join column, because no hashing or random access is needed.

- **Most-common values** — a per-column statistic listing the values that appear most frequently and their frequencies. The planner uses it to estimate selectivity for equality predicates, which is especially important for skewed columns.

- **N+1 query** — an application-side anti-pattern that runs one query to fetch a list of N items and then one additional query for each item, producing N+1 round trips. Performance degrades linearly with list size.

- **Nested loop join** — a join strategy that, for each row in the outer input, looks up matching rows in the inner input. Efficient when the outer set is small and the inner side is indexed; costly when either is large or unindexed.

- **Non-sargable predicate** — a predicate that an index cannot serve as a range scan, typically because a function wraps the column, a type mismatch forces a cast, or a leading wildcard is used. Non-sargable predicates force the database to evaluate the expression for every row.

- **Offset pagination** — a paging pattern using `LIMIT n OFFSET m`, where the database must scan and discard all `m` rows before returning results. Cost grows linearly with the offset value, making deep pages slow.

- **Optimization loop** — the disciplined cycle of: record a baseline, form a plan-grounded hypothesis, make one change, re-measure, then keep or revert based on the data. Running the loop with exactly one change per iteration is what makes results interpretable.

- **Parameter-sensitive plan** — a cached execution plan that performs well for typical parameter values but poorly for atypical ones, because the plan was compiled against one value's statistics but later run against a value with very different selectivity.

- **Partial (filtered) index** — an index built only over the rows matching a `WHERE` condition, making it smaller, faster to scan, and cheaper to maintain than a full index on the same column. Effective when queries consistently target a known subset of rows.

- **Plan node** — a single step in a query plan tree — a scan, join, sort, aggregate, or similar operation — that consumes rows from its child nodes and produces a row set for its parent.

- **Query normalization** — the process of stripping literal values from a query and replacing them with placeholders so that all queries of the same structural shape are grouped into one entry in statement-statistics views. This makes per-shape ranking meaningful.

- **Query plan** — the tree of operations the database engine will perform to execute a query, chosen by the planner from among candidate alternatives. The plan is read from the leaf nodes (scans) up to the root (final result).

- **Rollup (summary) table** — a precomputed aggregate table — for example, daily sales totals — maintained as data changes, either synchronously in the write path or asynchronously by a background job. Serves fast summary reads without touching base tables.

- **Round trip** — one complete request-and-response cycle between the application and the database server. Network latency multiplies with round-trip count, so reducing the number of round trips is often more impactful than tuning a single query.

- **Sargable** — describes a predicate that the database can convert into an efficient index range scan. The word derives from "Search ARGument ABLE." A sargable predicate keeps the indexed column bare on one side of the operator.

- **Selectivity** — the fraction of rows in a table that a predicate passes through. A highly selective predicate (keeps very few rows) makes an index scan attractive; a low-selectivity predicate (keeps most rows) often makes a sequential scan cheaper.

- **Sequential scan (full table scan)** — a plan operation that reads every page of a table from start to finish. Appropriate when a large fraction of rows is needed; costly when only a tiny fraction matches and an index is available.

- **Skew (data skew)** — a value distribution in which a small number of values appear far more often than others. Histograms may smooth over extreme skew, leading the planner to badly underestimate or overestimate row counts for those values.

- **Slow-query log** — an engine-level log of statements whose execution time exceeded a configured threshold. It is the primary raw material for identifying the queries most worth optimizing in a real production system.

- **Sort key (pagination)** — the stable, ideally unique column or combination of columns that keyset pagination orders by and seeks on. Choosing a non-unique sort key requires a tie-breaker column to guarantee stable page boundaries.

- **Stale statistics** — statistics that no longer accurately reflect the table's current data because a significant volume of rows was inserted, updated, or deleted since the last analyze run. Stale statistics produce wrong cardinality estimates and bad plans.

- **Statement-statistics view** — an engine-provided accumulator, such as PostgreSQL's `pg_stat_statements` or MySQL's `performance_schema.events_statements_summary_by_digest`, that aggregates per-query-shape totals of calls, total time, rows, and more. Used to rank queries by total cost consumed.

- **Statistics** — sampled metadata the database collects about a table's data distribution: row counts, distinct-value counts, most-common values, and histograms. The planner uses these to estimate the cost and cardinality of every plan node.

- **Throughput** — the number of queries a database system completes per unit of time. It is related to but distinct from latency: a system can have low per-query latency but also low throughput if concurrency bottlenecks limit parallelism, or vice versa.

- **Total time (calls × mean cost)** — the ranking metric that surfaces the queries consuming the most database resources: the number of times a query shape was called multiplied by its average execution time. A cheap query called millions of times can outrank a slow query called rarely.

- **Upstream fix** — a remedy that lives outside the query itself — a schema change, an access-pattern change, moving computation to a background job, or simply not querying on the hot path — applied when the query is already as optimized as its shape allows.

- **Warm cache vs cold cache** — whether the data pages a query needs are already loaded into the database's buffer pool (warm, fast, no disk I/O) or must be fetched from disk first (cold, slow). A single timing taken cold can be many times slower than steady-state performance, making cache temperature an essential variable when benchmarking.

- **Write-path cost** — the extra work added to every insert, update, or delete — or to a background maintenance job — required to keep a denormalized structure, materialized view, or rollup table current. Every read-speed gain from denormalization has a corresponding write-path cost.

- **Write-side cost (index maintenance)** — the work of updating every index that covers a column whenever a row touching that column is inserted, updated, or deleted. Each additional index on a table adds overhead to every write against that table.
