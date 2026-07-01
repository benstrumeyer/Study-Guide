# The Query Optimizer, Execution Plans, and Statistics
> **Open the black box**: learn how SQL Server decides how to run a query and how statistics drive those decisions — then read the plan, spot the lie, and fix the root cause.

**Tier:** Advanced  ·  **Lesson handle:** Capture the actual execution plan for a problem query, find the operator where estimated rows diverge sharply from actual rows, trace it back to stale or missing statistics (or a bad parameter-sniffed plan), and fix the root cause rather than the symptom.

---

## Intuition

Imagine you ask a friend: "What's the fastest way to get from downtown to the airport?" A good friend doesn't just hand you a map — they reason about it. They know which roads are congested at rush hour, they know roughly how many cars are on each route, and they pick a path based on that knowledge. If their knowledge is wrong — say, they think the highway is clear when there's actually construction — they'll pick a bad route even though their reasoning was sound.

SQL Server's query optimizer works exactly this way. You hand it a `SELECT` statement and it doesn't just execute it line by line. It translates your SQL into a logical description of what you want, then exhaustively (or near-exhaustively) considers many different physical ways to get that result — different join orders, different index choices, parallel vs serial execution — and picks the one it estimates will cost the least. That estimate depends almost entirely on **statistics**: compressed summaries of what data actually lives in your tables.

When the optimizer's statistics are accurate, it builds excellent plans. When they are stale, missing, or fundamentally misleading (as happens with skewed data or certain parameter values), it builds plans that are locally rational but globally disastrous. The execution plan is the optimizer's written reasoning. Learning to read it is learning to have the same conversation the optimizer had with itself — and to spot where it went wrong.

The defining skill of this lesson: you don't guess why a query is slow. You look at the plan, find the operator where estimated rows diverge from actual rows, and let that gap tell you what the real problem is.

---

## What's Actually Happening

### The optimizer's pipeline

When SQL Server receives a query, it passes through several stages before a single row is touched:

**1. Parsing** — The text is checked for syntax errors and converted into a parse tree. Nothing about data is known yet.

**2. Algebrization (binding)** — Object names are resolved to their catalog entries. Column types are verified. The result is a logical query tree: a description of operations (filter, join, aggregate) without any commitment to how they'll be executed physically.

**3. Optimization** — This is the expensive step. The optimizer takes the logical tree and explores the space of physical plans: which index to use for each table reference, what join algorithm to pick, whether to go parallel, whether to build a hash table or sort data first. It assigns a cost to each candidate plan using a cost model, and it needs **cardinality estimates** (row count predictions) to make those costs meaningful. It stops when it finds a plan whose cost is below a "good enough" threshold, or when it has exhausted the search budget. The plan it chooses is cached.

**4. Execution** — The cached plan is run against the storage engine. Operators pull rows from each other in a pipeline (the iterator model, sometimes called "Volcano model"). Each operator has a `GetNext()` method — the parent calls it, which calls its child's `GetNext()`, all the way down to the storage access operators at the leaves.

### The cost model and why it needs statistics

The optimizer assigns cost to each operator in CPU and I/O units. A seek into an index that returns 10 rows costs very little. A table scan over 50 million rows costs a lot. A hash join that spills to disk because the build side was underestimated costs enormously more than one that fits in memory.

The problem is that the optimizer doesn't know at compile time how many rows any given predicate will match. It has to **estimate**. It does this using statistics objects — each of which contains:

- A **histogram** of up to 200 steps describing the distribution of values in the leading column of an index or statistic
- A **density vector** describing the average fraction of rows that share a given combination of column values
- A row count and modification counter at the time the statistic was last updated

When you write `WHERE OrderDate > '2024-01-01'`, the optimizer looks at the histogram for `OrderDate`, finds the bucket that contains that value, and interpolates. When it sees `WHERE CustomerId = @id`, it uses the density vector (unless it can see the literal value and use the histogram directly).

### Cardinality estimation (CE) versions

SQL Server has two cardinality estimator versions in modern releases: the legacy CE (compatible with older database compatibility levels) and the newer CE introduced in SQL Server 2014. The newer CE uses different assumptions about data independence and join containment. Switching compatibility level can change plan choices dramatically. Verify which CE version your database uses — `SELECT compatibility_level FROM sys.databases WHERE name = DB_NAME()` — and understand that some "regressions" after upgrading are CE changes, not data changes.

### The plan cache and compiled plans

When the optimizer builds a plan, it stores it in the **plan cache** (also called the procedure cache) keyed by a hash of the query text (for ad-hoc queries) or the stored procedure / prepared statement handle. The next execution reuses the cached plan without re-optimizing. This is almost always good — optimization is expensive. But it creates the parameter sniffing problem.

### Parameter sniffing: the good and the bad

"Parameter sniffing" means the optimizer looks at the **actual parameter values** at compile time and uses the histogram to estimate rows for those specific values. This is the feature working as designed: the optimizer builds a plan tuned to real data.

The problem: the first execution's parameter values may be unrepresentative. A stored procedure first called with `@CustomerId = 7` (a VIP with 2 million orders) compiles a plan optimized for a large result set — probably a scan. Every subsequent call, even those with `@CustomerId = 99999` (a customer with 3 orders), reuses that scan plan, which is terrible for them.

The reverse is equally true: a plan compiled for a rare customer with 3 orders will use a seek with nested loops; when that plan is reused for the VIP with 2 million orders, nested loops will loop 2 million times.

Good sniffing: the first call is representative of the typical workload. Bad sniffing: the first call is an outlier.

### Join algorithms

The optimizer chooses from three physical join algorithms. Understanding them lets you interpret plans correctly:

**Nested Loops Join** — For each row in the outer (driving) input, probe the inner input once. Cost scales with `outer_rows × inner_rows_per_probe`. Ideal when the outer input is small and the inner has a supporting index. Terrible when either side is large.

**Merge Join** — Both inputs must be sorted on the join key. Walk them together like a zipper. One pass through each. Ideal for large sorted inputs (e.g., two clustered index scans on the join key). Requires a sort if inputs aren't pre-sorted, which can dominate cost.

**Hash Join** — Build a hash table from the smaller input, then probe it with the larger input. One pass through each. No sort requirement. Ideal for large unsorted inputs. Consumes memory for the build-side hash table — if memory is underestimated (because row counts were underestimated), the hash table **spills to tempdb**, which is catastrophically slow.

### Common operators you'll see in plans

| Operator | What it means |
|---|---|
| **Clustered Index Seek** | Navigated the B-tree to a specific range. Fast. |
| **Clustered Index Scan** | Read every page of the clustered index. Potentially expensive. |
| **Index Seek (nonclustered)** | Navigated a nonclustered B-tree. May include Key Lookup. |
| **Index Scan (nonclustered)** | Read all leaf pages of a nonclustered index. |
| **Key Lookup** | After a nonclustered seek, fetched remaining columns from the clustered index. Expensive at high volume. |
| **RID Lookup** | Same as Key Lookup but for heap tables (no clustered index). |
| **Nested Loops** | Driving loop join. Small outer preferred. |
| **Merge Join** | Sorted zipper join. |
| **Hash Match** | Hash join or hash aggregate. Watch for spill warnings. |
| **Sort** | Explicit sort. Blocks pipeline (must consume all input before emitting). |
| **Spool (Table/Index/Row Count)** | Materializes intermediate results. Sometimes used to avoid repeated computation. |
| **Parallelism (Gather Streams / Repartition Streams / Distribute Streams)** | Query went parallel. |
| **Compute Scalar** | Evaluates an expression. Can hide implicit conversions. |
| **Filter** | Row-by-row predicate applied after another operator couldn't filter earlier. |
| **Adaptive Join** | Runtime switch between nested loops and hash join based on actual row counts (SQL Server 2017+). |

### Warnings in the plan

SQL Server annotates operators with warnings when it detects problems:

- **Implicit conversion** — A predicate compares columns of mismatched types, forcing a cast on every row. This often disables index seeks.
- **Spill to TempDB** — A sort or hash join ran out of granted memory and wrote intermediate data to disk. Almost always caused by underestimated row counts.
- **Missing index suggestion** — The optimizer thinks an index would help. Treat as a hint, not a prescription — it doesn't consider existing index maintenance cost or other queries.
- **Residual predicate** — A predicate that could not be pushed into a seek and had to be applied row-by-row after the fact.
- **Statistics out of date** — Explicitly flagged in some plan XML when the optimizer detects very stale stats.

### Statistics internals: the histogram

A statistic on column `C` stores a histogram with up to 200 steps. Each step records:
- `RANGE_HI_KEY` — the upper bound of this bucket
- `EQ_ROWS` — estimated rows equal to `RANGE_HI_KEY`
- `RANGE_ROWS` — estimated rows strictly between the previous `RANGE_HI_KEY` and this one
- `DISTINCT_RANGE_ROWS` — estimated distinct values in the range
- `AVG_RANGE_ROWS` — `RANGE_ROWS / DISTINCT_RANGE_ROWS`, used for interpolation

You can inspect any statistic directly:

```sql
DBCC SHOW_STATISTICS ('dbo.Orders', 'IX_Orders_OrderDate');
```

This shows the header (last updated timestamp, row count, modification counter), the density vector, and the histogram. The modification counter tells you how many rows have changed since the last update. SQL Server auto-updates statistics when this counter crosses a threshold (roughly 20% of table rows for smaller tables; a fixed threshold for very large tables — verify exact thresholds in current docs). On very large tables, that 20% threshold means millions of rows can change before stats are refreshed, leading to stale estimates.

### The plan cache in detail

You can query the plan cache directly:

```sql
SELECT
    qs.execution_count,
    qs.total_logical_reads / qs.execution_count AS avg_logical_reads,
    qs.total_elapsed_time / qs.execution_count AS avg_elapsed_us,
    SUBSTRING(st.text, (qs.statement_start_offset/2)+1,
        ((CASE qs.statement_end_offset
            WHEN -1 THEN DATALENGTH(st.text)
            ELSE qs.statement_end_offset
          END - qs.statement_start_offset)/2)+1) AS query_text,
    qp.query_plan
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) qp
ORDER BY qs.total_logical_reads DESC;
```

This is the starting point for finding expensive queries without a profiler.

---

## The Workflow (copy this)

This is the full diagnostic loop you run whenever a query is slow and you need to understand why.

**Step 1 — Capture the actual execution plan**

In SSMS: press `Ctrl+M` (Include Actual Execution Plan) then run the query. The plan tab appears after execution. In Azure Data Studio, use the toolbar button. For queries already running in production, capture the plan from the cache without re-running:

```sql
-- Find plan handle for a query containing a known string
SELECT TOP 5
    qs.plan_handle,
    qs.execution_count,
    qs.total_logical_reads,
    SUBSTRING(st.text, 1, 200) AS query_snippet
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) st
WHERE st.text LIKE '%OrderDate%'   -- substitute your known string
ORDER BY qs.total_logical_reads DESC;

-- Then retrieve the plan XML
SELECT query_plan
FROM sys.dm_exec_query_plan(0x060008003B1C2A0...)   -- paste plan_handle here
```

Save the XML as a `.sqlplan` file and open it in SSMS for the visual display.

**Step 2 — Find the most expensive operator**

In SSMS's graphical plan, operators are sized proportionally to their estimated cost. Click the largest node. The tooltip shows:
- Estimated Number of Rows
- Actual Number of Rows (actual plan only)
- Estimated Row Size
- Estimated I/O Cost / CPU Cost
- Number of Executions

Look for any operator where **Estimated Rows is far from Actual Rows**. A factor of 10x or more is a red flag. A factor of 1000x or more is a five-alarm fire.

**Step 3 — Identify the operator type and why the estimate is wrong**

Ask: what feeds this operator? Follow the arrows backward (data flows left-to-right in SSMS, so look right-to-left toward the leaves). Find the leaf operator (a seek or scan) whose row estimate diverged. That's where the cardinality error originated — everything downstream inherits the error.

Common root causes:
- **Stale statistics**: the histogram was built on old data
- **Missing statistics**: no statistic covers this column at all
- **Parameter sniffing mismatch**: the plan was compiled for a different parameter value
- **Skewed data + density-based estimate**: the column has heavy skew (a few values have most of the rows) but the optimizer is using average density instead of the histogram
- **Multi-column predicate independence assumption**: the optimizer treats `WHERE State = 'NY' AND City = 'Albany'` as independent, potentially over- or underestimating the combined selectivity
- **Implicit conversion**: a predicate like `WHERE CustomerCode = 12345` where `CustomerCode` is `VARCHAR` forces a cast, preventing histogram use

**Step 4 — Inspect the relevant statistics**

```sql
-- See when stats were last updated and how stale they are
SELECT
    s.name AS stat_name,
    sp.last_updated,
    sp.rows,
    sp.rows_sampled,
    sp.modification_counter,
    sp.is_incremental
FROM sys.stats s
CROSS APPLY sys.dm_db_stats_properties(s.object_id, s.stats_id) sp
WHERE s.object_id = OBJECT_ID('dbo.Orders')
ORDER BY sp.modification_counter DESC;

-- Inspect the actual histogram
DBCC SHOW_STATISTICS ('dbo.Orders', 'IX_Orders_OrderDate') WITH HISTOGRAM;
```

Look at `modification_counter` — a high number relative to `rows` means the histogram is stale. Look at `rows_sampled` — if it's much lower than `rows`, the histogram was built on a sample and may not reflect skewed tails accurately.

**Step 5 — Check for parameter sniffing**

If the query is a stored procedure or uses `sp_executesql` with parameters, check whether the plan in cache was compiled for representative values:

```sql
-- See parameter values at compile time (from plan XML)
SELECT qp.query_plan
FROM sys.dm_exec_procedure_stats ps
CROSS APPLY sys.dm_exec_query_plan(ps.plan_handle) qp
WHERE ps.object_id = OBJECT_ID('dbo.usp_GetCustomerOrders');
```

Open the XML and search for `<ParameterList>` — it shows `ParameterCompiledValue` (what value was used to compile the plan) and `ParameterRuntimeValue` (what the current execution is passing). If these diverge significantly, you have a sniffing problem.

**Step 6 — Check for warnings**

In the graphical plan, operators with warnings show a yellow triangle. Hover to see the warning text. In the plan XML, search for `<Warnings>`. Look specifically for:
- `NoJoinPredicate` — a cross join you may not have intended
- `SpillOccurred` — memory spill
- `ColumnsWithNoStatistics` — missing statistics
- `PlanAffectingConvert` — implicit conversion blocking index use

**Step 7 — Fix the root cause**

| Root cause | Fix |
|---|---|
| Stale statistics | `UPDATE STATISTICS dbo.Orders WITH FULLSCAN;` — fullscan builds the most accurate histogram. For ongoing freshness, review your maintenance job frequency. |
| Missing statistics on a column | `CREATE STATISTICS stat_name ON dbo.Orders (ColumnName);` — or add the column to an index (which creates stats automatically). |
| Bad sniffed plan — transient | `EXEC sp_recompile 'dbo.usp_GetCustomerOrders';` — drops cached plan, forces recompile on next call. |
| Bad sniffed plan — structural | Redesign the proc: use `OPTIMIZE FOR UNKNOWN` hint to use average density instead of sniffed value, or split the proc into two separate procs for the two distinct data shapes. |
| Implicit conversion | Fix the schema or the query so types match exactly. Never cast the column side — always cast the parameter/literal side so the index remains seekable. |
| Hash join spill | The row count underestimate is the real bug — fix stats. As a short-term workaround, `OPTION (HASH JOIN, ROBUST PLAN)` asks for a more memory-conservative plan, but fixing stats is the right answer. |
| Skewed data, density estimate wrong | Create a filtered statistic on the common values: `CREATE STATISTICS stat_skew ON dbo.Orders (CustomerId) WHERE CustomerId IN (7, 42, 1001);` — or use a filtered index on that range. |

**Step 8 — Verify the fix**

Clear the plan cache for just this object (not the whole server):

```sql
-- Remove a single plan from cache by handle
DBCC FREEPROCCACHE (0x060008003B1C2A0...);   -- plan_handle from step 1

-- Or recompile a specific stored procedure
EXEC sp_recompile 'dbo.usp_GetCustomerOrders';
```

Run the query again with `Ctrl+M` and compare the new plan. Confirm estimated rows are closer to actual rows. Confirm the expensive operator has been replaced or is now sized correctly. Measure logical reads before and after — that's the ground truth for whether you actually helped.

---

## Produce the Artifact

Work through this exercise against a real table in your environment. Adapt table and column names as needed.

### Setup: create a scenario with a statistics problem

```sql
-- Create a table with skewed data
CREATE TABLE dbo.OrdersDemo (
    OrderId     INT IDENTITY PRIMARY KEY,
    CustomerId  INT NOT NULL,
    OrderDate   DATE NOT NULL,
    Status      VARCHAR(20) NOT NULL,
    TotalAmount DECIMAL(10,2) NOT NULL
);

-- Insert representative skewed data:
-- Most customers have a few orders; one VIP has many
INSERT INTO dbo.OrdersDemo (CustomerId, OrderDate, Status, TotalAmount)
SELECT
    CASE WHEN v.number % 1000 = 0 THEN 1   -- VIP customer: gets every 1000th row
         ELSE v.number % 5000 + 2           -- 5000 regular customers
    END,
    DATEADD(day, -(v.number % 730), GETDATE()),
    CASE WHEN v.number % 5 = 0 THEN 'Shipped' ELSE 'Completed' END,
    ROUND(RAND(CHECKSUM(NEWID())) * 500 + 10, 2)
FROM master..spt_values v
WHERE v.type = 'P' AND v.number BETWEEN 1 AND 2000;

-- Create a nonclustered index on CustomerId (this also creates statistics)
CREATE INDEX IX_OrdersDemo_CustomerId ON dbo.OrdersDemo (CustomerId);

-- Build initial statistics
UPDATE STATISTICS dbo.OrdersDemo WITH FULLSCAN;
```

### Step A — Capture baseline plan for a representative customer

```sql
-- Turn on actual plan capture
-- In SSMS: Ctrl+M

SELECT OrderId, OrderDate, Status, TotalAmount
FROM dbo.OrdersDemo
WHERE CustomerId = 1000;   -- a regular customer, ~0-1 orders
```

Note in the plan:
- Operator type (seek vs scan)
- Estimated rows vs actual rows
- Join algorithm if other tables were involved

### Step B — Simulate plan cache pollution via parameter sniffing

```sql
-- Create a stored procedure
CREATE OR ALTER PROCEDURE dbo.usp_GetCustomerOrders
    @CustomerId INT
AS
    SELECT OrderId, OrderDate, Status, TotalAmount
    FROM dbo.OrdersDemo
    WHERE CustomerId = @CustomerId;
GO

-- First call: use the VIP customer (many rows) — this compiles the plan
EXEC dbo.usp_GetCustomerOrders @CustomerId = 1;

-- Now call for a regular customer — reuses the VIP's plan
EXEC dbo.usp_GetCustomerOrders @CustomerId = 1000;
```

With `Ctrl+M` on both executions: notice the second call reuses the same plan — likely a scan — even though a seek would be far more efficient for a customer with one order.

### Step C — Inspect the cached plan and parameter values

```sql
SELECT
    ps.execution_count,
    ps.total_logical_reads,
    qp.query_plan
FROM sys.dm_exec_procedure_stats ps
CROSS APPLY sys.dm_exec_query_plan(ps.plan_handle) qp
WHERE ps.object_id = OBJECT_ID('dbo.usp_GetCustomerOrders');
```

Open the XML. Find `<ParameterList>`. Confirm `ParameterCompiledValue` is `1` (the VIP), not `1000`.

### Step D — Inspect statistics

```sql
DBCC SHOW_STATISTICS ('dbo.OrdersDemo', 'IX_OrdersDemo_CustomerId')
WITH HISTOGRAM;
```

Find the histogram step for `CustomerId = 1`. Note `EQ_ROWS`. Compare it to the actual row count for that customer (run a `COUNT(*) WHERE CustomerId = 1`). This confirms whether the histogram accurately reflects the skew.

### Step E — Apply the fix and verify

```sql
-- Option 1: OPTIMIZE FOR UNKNOWN — uses average density, not sniffed value
CREATE OR ALTER PROCEDURE dbo.usp_GetCustomerOrders
    @CustomerId INT
AS
    SELECT OrderId, OrderDate, Status, TotalAmount
    FROM dbo.OrdersDemo
    WHERE CustomerId = @CustomerId
    OPTION (OPTIMIZE FOR (@CustomerId UNKNOWN));
GO

-- Flush old plan and test again with actual plan capture on
EXEC sp_recompile 'dbo.usp_GetCustomerOrders';
EXEC dbo.usp_GetCustomerOrders @CustomerId = 1;
EXEC dbo.usp_GetCustomerOrders @CustomerId = 1000;
```

Compare estimated vs actual rows in both calls. With `UNKNOWN`, the optimizer uses average density, which may produce a less-optimized plan for either extreme but avoids the worst-case plan-reuse scenario.

### Your artifact checklist

After completing the exercise you should have:
- [ ] Estimated vs actual row count for the problematic operator (write the numbers down)
- [ ] The `ParameterCompiledValue` from the plan XML
- [ ] The `EQ_ROWS` value from the statistics histogram for the skewed value
- [ ] A before/after comparison of logical reads
- [ ] A written sentence explaining: "The plan was bad because ___, which caused ___, which I fixed by ___."

---

## Pitfalls

**Pitfall 1: Clearing the entire plan cache to "fix" a bad plan**

`DBCC FREEPROCCACHE` (with no arguments) evicts every cached plan on the server. Every query on the server then recompiles on its next execution — simultaneously. This can cause a CPU spike and a cascade of compilation waits that briefly makes the server look like it's dying. Instead, target the specific plan handle or use `sp_recompile` on a specific object.

**Pitfall 2: Trusting the missing-index hint uncritically**

The missing-index suggestion in the plan XML is generated per-query in isolation. It does not know about other indexes on the table, other queries that read from the table, or the write overhead of a new index. Following every missing-index hint produces index bloat and degrades write performance. Treat it as a signal that a lookup pattern is expensive, not as a prescription.

**Pitfall 3: Using query hints to paper over statistics problems**

Adding `OPTION (HASH JOIN)` or `OPTION (LOOP JOIN)` forces a specific join algorithm regardless of data. This can make one query faster while making another slower when conditions change. The right fix is almost always to make the optimizer's estimate accurate, not to override its decision. Reserve hints for narrow, verified, and monitored exceptions.

**Pitfall 4: Judging a plan by its visual size, not by actual cost**

A large number of operators doesn't mean the plan is bad. A single operator with a thick arrow and a 90% cost bar is more interesting than ten thin operators with 1% each. Use the actual-vs-estimated mismatch and logical reads as your primary signals — not how visually complex the plan looks.

**Pitfall 5: Running `UPDATE STATISTICS` with default sampling on a very large table**

The default sample rate SQL Server uses for auto-statistics updates can be low on large tables (a few percent). Running `UPDATE STATISTICS` without `WITH FULLSCAN` may not produce a significantly better histogram. For large tables with skewed distributions, always use `WITH FULLSCAN` — or at minimum `WITH SAMPLE 30 PERCENT`. This is slower but produces an accurate histogram. Schedule it during a maintenance window.

**Pitfall 6: Assuming re-running the query with `Ctrl+M` gives the actual plan**

If the query is a stored procedure that was already in cache, SSMS's "Include Actual Execution Plan" shows the plan that actually executed — but that may still be the stale cached plan. If you want to force a fresh compilation to verify your statistics fix, use `EXEC sp_recompile` or `DBCC FREEPROCCACHE` on the specific handle first, then run with actual plan capture.

**Pitfall 7: Confusing estimated cost percentage with real-world percentage**

The percentages shown on operators in the graphical plan are fractions of the optimizer's estimated cost model — not percentages of wall-clock time. A sort with "15% of query cost" might dominate actual runtime if it spills to disk. Always cross-reference with actual elapsed time, logical reads, and wait stats rather than trusting the cost percentages as ground truth.

**Pitfall 8: Fixing parameter sniffing with `WITH RECOMPILE` on the procedure**

`WITH RECOMPILE` on a stored procedure forces a fresh plan on every execution. This eliminates bad sniffing but also eliminates all the benefit of plan caching — optimization cost on every call. It's appropriate only for procedures with wildly variable data shapes called infrequently. For high-frequency procedures, `OPTIMIZE FOR UNKNOWN`, `OPTIMIZE FOR (@param = value)`, or splitting the procedure are better answers.

---

## Terms Used

**Cardinality estimation (CE)** — The process of predicting how many rows an operator will produce. The accuracy of CE determines whether the optimizer chooses good physical operators and algorithms.

**Cardinality estimator version** — SQL Server has an older and a newer CE implementation, selected by database compatibility level. Each version makes different assumptions about data correlation and join selectivity.

**Cost-based optimizer** — The component that evaluates alternative physical plans and picks the one with the lowest estimated cost, expressed in abstract CPU and I/O units.

**Density vector** — Part of a statistics object. Stores average selectivity (1 / distinct values) for columns and column prefixes. Used when the optimizer can't use the histogram directly (e.g., for unknown parameter values).

**Execution plan (estimated vs actual)** — An estimated plan is produced at compile time before execution; it shows what the optimizer planned. An actual plan is annotated after execution with real row counts and execution counts per operator.

**Hash join** — A join algorithm that builds a hash table from the smaller input and probes it with the larger. Does not require sorted inputs. Spills to tempdb if the build side exceeds granted memory.

**Histogram** — The primary data structure in a statistics object. Up to 200 steps, each describing the row count distribution for a range of values in the leading statistics column.

**Iterator model (Volcano model)** — The execution model where each operator exposes a `GetNext()` interface, allowing the query to execute in a pipeline where rows flow one (or one batch) at a time.

**Key Lookup** — An operation that, after a nonclustered index seek, fetches columns not in the index from the clustered index (or heap). Expensive at high volume; the fix is usually a covering index.

**Merge join** — A join algorithm that walks two pre-sorted inputs simultaneously. Requires sort order on the join key. Efficient for large sorted inputs; requires an explicit Sort operator if inputs aren't already ordered.

**Nested loops join** — A join algorithm that iterates the outer input and, for each row, seeks into the inner input. Ideal when the outer is small and the inner has a supporting index.

**OPTIMIZE FOR UNKNOWN** — A query hint that instructs the optimizer to use average density (not the sniffed parameter value) when estimating cardinality for parameters.

**Parameter sniffing** — The behavior where the optimizer uses the actual parameter values at first compilation to estimate cardinality and build a plan. A feature when the sniffed values are representative; a problem when they are outliers.

**Plan cache** — A memory region where compiled query plans are stored and reused. Keyed by query hash for ad-hoc queries, or by procedure/plan handle for compiled objects.

**Residual predicate** — A filter predicate that cannot be pushed into an index seek and must be evaluated row-by-row after the storage access. Visible in plan tooltips as a predicate separate from the seek predicate.

**Spill to TempDB** — When a sort or hash join exhausts its granted memory allocation and writes intermediate data to tempdb. Almost always caused by underestimated row counts leading to an insufficient memory grant.

**sp_recompile** — System procedure that marks an object (stored procedure, table, view) so that the next execution rebuilds the plan rather than reusing the cached one.

**Statistics object** — A database object that stores a histogram and density vector describing the distribution of values in one or more columns. Created automatically for indexes and on demand for individual columns.

**UPDATE STATISTICS** — T-SQL command to rebuild a statistics object. `WITH FULLSCAN` reads every row; `WITH SAMPLE n PERCENT` reads a fraction. More accurate histograms lead to better optimizer decisions.

**Wait stats** — Per-session and aggregate counters tracking what SQL Server threads are waiting for. Useful for identifying whether a slow query is CPU-bound, I/O-bound, or waiting on locks. Complementary to plan analysis.

---

## Going Deeper

The logical next step from reading individual plans is understanding **how the optimizer behaves under multi-user load** — which is where transactions, isolation levels, and locking enter the picture. A query with a perfect plan can still be slow if it's waiting on a lock held by another session; and a deadlock is just two queries with individually sensible plans that happen to want each other's resources.

Before that, reinforce this lesson by exploring:

- **`sys.dm_exec_query_stats`** and **`sys.dm_exec_procedure_stats`** — these DMVs let you rank all queries on the server by total I/O, CPU, or elapsed time, which is how you find the next query to investigate without waiting for a complaint.
- **Query Store** (introduced in SQL Server 2016) — a persistent, in-database store of query plans and runtime metrics. It lets you see plan regressions over time and force a specific plan without changing application code. This is covered in depth in L09.
- **Adaptive Query Processing / Intelligent Query Processing** — SQL Server 2017 and later add adaptive joins (which can switch between nested loops and hash join at runtime based on actual rows), batch mode on rowstore, and memory grant feedback (which adjusts memory grants based on actual spill behavior across executions). These features reduce but do not eliminate the need to understand and diagnose plan problems manually.
- **Filtered statistics** — `CREATE STATISTICS` with a `WHERE` clause. Useful when a column has heavy skew and the average density badly misrepresents specific value ranges.
- **Trace Flag 4137 and related** — trace flags that alter CE behavior for specific patterns. Use sparingly and only after understanding what they change; verify current documentation before applying in production.

**Bridge to L08** — Once your queries have optimal plans, the next failure mode is contention: two sessions with correct plans fighting over the same data. L08 covers transactions, isolation levels, locking, blocking, and deadlocks — the multi-user correctness layer that sits above everything you've learned about single-query optimization.
