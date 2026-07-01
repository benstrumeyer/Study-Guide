# Performance Tuning at Scale: Partitioning, Query Store, and Methodology

> **Let the server tell you where it hurts**: Profile the workload first, find the single highest-leverage problem, apply one targeted fix, and prove the improvement with before/after metrics — not just on one query in isolation.

**Tier:** Expert  ·  **Lesson handle:** Profile a workload using wait stats and Query Store, identify the single highest-impact regression or hot query, apply one targeted fix (index, plan forcing, rewrite, or partitioning a hot table), and prove the improvement with before/after metrics on the real workload.

---

## Intuition

Imagine you are a doctor on call for a hospital. A patient arrives complaining that "something feels wrong." The bad doctor immediately orders surgery. The good doctor takes vitals first — blood pressure, temperature, heart rate — and those vitals point to a specific organ, which imaging then pinpoints to a specific lesion, which finally justifies a targeted intervention.

SQL Server performance tuning is exactly that process. The bad tuner opens the first slow query they find, adds an index, and calls it done. The good tuner asks the server three questions in sequence:

1. **What is the server spending most of its time waiting for?** (Wait statistics — the vitals.)
2. **Which queries are responsible for the most resource consumption?** (Query Store or DMVs — the imaging.)
3. **Among those queries, which one changed recently or is clearly wrong?** (Plan regression, missing index, cardinality error — the lesion.)

Only after that diagnostic sequence do you touch anything. Then you fix the single highest-leverage problem, re-measure the whole workload, and repeat. This is the methodology. Everything else in this lesson — Query Store, wait stats, partitioning, tempdb — is a tool inside that methodology.

The most common mistake experts make is skipping step 1 and 2. They go straight to "the query someone complained about," fix it, and miss the fact that a different query was consuming ten times more IO. The methodology is not bureaucracy; it is the only way to verify that your fix actually moved the needle on the workload, not just on a benchmark in isolation.

---

## What's actually happening

### Wait statistics: the server's own scoreboard

Every time a SQL Server thread cannot immediately get the resource it needs — a lock, a disk read, a memory grant, a CPU core — it records a **wait**. The engine accumulates these waits in `sys.dm_os_wait_stats`, a DMV that has been running since the last service restart (or since you last cleared it). Each row is one wait type, and it tells you the cumulative time threads spent waiting for that thing.

The top wait types map directly to bottlenecks:

| Wait type family | What it signals |
|---|---|
| `PAGEIOLATCH_SH / EX` | Threads waiting to read or write data pages from disk. IO-bound. |
| `SOS_SCHEDULER_YIELD` | Threads voluntarily yielding the CPU — often CPU-bound query work. |
| `CXPACKET / CXCONSUMER` | Parallelism waits. Not always bad; often a symptom of bad cardinality estimates. |
| `LCK_M_*` | Lock waits — blocking. (Covered deeply in L08.) |
| `RESOURCE_SEMAPHORE` | Queries waiting for a memory grant. Large sorts, hash joins. |
| `WRITELOG` | Log write flushes — IO on the transaction log. |
| `PAGELATCH_*` | In-memory page latches (not IO). Classic tempdb contention symptom. |
| `ASYNC_NETWORK_IO` | Client not consuming results fast enough. Often an application issue. |

The point is not to memorize every wait type. The point is to pull the top 10, map them to a resource category (CPU, IO, memory, locking, network), and that resource category tells you where to look next. You cannot tune IO problems by adding more CPU, and you cannot tune blocking problems by adding more RAM.

A useful trick: filter out wait types that are benign idle waits (`SLEEP_TASK`, `SQLTRACE_BUFFER_FLUSH`, `WAITFOR`, `BROKER_*`, `XE_*`, etc.) before drawing conclusions. SQL Server idles a lot, and those waits dominate the raw list.

### Query Store: the flight recorder

Query Store (introduced in SQL Server 2016) is a persistent, always-on performance history built into every user database you enable it on. It stores:

- Every distinct **query text** (hashed into a query ID)
- Every distinct **query plan** for that query (plan ID)
- Aggregated **runtime stats** per plan per time interval: CPU, duration, IO, memory, row count, execution count

This matters because before Query Store, you had to catch a bad plan in flight using `sys.dm_exec_query_stats` (which resets on cache eviction) or hope someone had a Profiler trace running. Now the history is always there.

The key workflows Query Store enables:

**Plan regression detection.** A query ran fine for months, then a statistics update caused the optimizer to pick a different plan, and now it is 20x slower. Query Store shows you both plans, their metrics, and the exact moment the switch happened. You can **force** the old plan with a single click or a T-SQL call, buying time to fix the root cause properly.

**Top resource consumers.** Sort all queries by total CPU or total IO over the last 24 hours. The top 5 queries by total CPU almost always represent the highest-leverage optimization targets — not the single slowest query, but the queries that burn the most total CPU across all their executions.

**Regressed queries.** A built-in view shows queries whose average performance has degraded compared to their own historical baseline. This catches regressions automatically without you having to know which queries to watch.

### DMVs for top resource consumers

When Query Store is not enabled (legacy system) or you want a raw live view, `sys.dm_exec_query_stats` joined to `sys.dm_exec_sql_text` and `sys.dm_exec_query_plan` gives you the current plan cache with cumulative resource usage:

```sql
SELECT TOP 20
    qs.total_worker_time / qs.execution_count        AS avg_cpu_us,
    qs.total_logical_reads / qs.execution_count      AS avg_logical_reads,
    qs.total_elapsed_time / qs.execution_count       AS avg_duration_us,
    qs.execution_count,
    qs.total_worker_time                             AS total_cpu_us,
    SUBSTRING(qt.text, (qs.statement_start_offset/2)+1,
        ((CASE qs.statement_end_offset
            WHEN -1 THEN DATALENGTH(qt.text)
            ELSE qs.statement_end_offset
          END - qs.statement_start_offset)/2)+1)     AS query_text,
    qp.query_plan
FROM sys.dm_exec_query_stats AS qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle)  AS qt
CROSS APPLY sys.dm_exec_query_plan(qs.plan_handle) AS qp
ORDER BY qs.total_worker_time DESC;
```

Sort by `total_worker_time` for CPU-bound systems, `total_logical_reads` for IO-bound. `execution_count` matters too — a query that runs a million times a day with average 10ms is often more important than a query that runs once and takes 5 seconds.

### Reading an execution plan for tuning signals

The execution plan (from L07) becomes your diagnostic tool here. When you have identified a hot query, open its actual plan and look for:

- **Estimate vs. actual row count skew** at any operator. A seek that expects 1 row but returns 100,000 is a statistics problem, which means the join strategy above it is also wrong.
- **Sorts and hash joins high in the tree** — both can spill to tempdb if the memory grant was based on a bad estimate.
- **Key lookups** — the query does a nonclustered index seek followed by a bookmark lookup to fetch missing columns. Often fixable by covering the index.
- **Parallelism (CXPACKET) on a fast query** — parallel overhead is sometimes worse than serial. `OPTION (MAXDOP 1)` or a better index that eliminates the big scan can help.
- **Implicit conversions** in the predicate — a `WHERE varchar_col = N'unicode_literal'` forces a scan because the types don't match and the index is effectively unusable.

### Index and statistics maintenance strategy

Statistics go stale. As rows are inserted, updated, and deleted, the histograms that the optimizer relies on for cardinality estimates drift from reality. SQL Server auto-updates statistics, but the default threshold (a percentage of rows changed) can lag significantly on large tables — a table with 100 million rows might not auto-update until 2 million rows have changed.

Index maintenance is separate from statistics maintenance:

- **Reorganize** (`ALTER INDEX ... REORGANIZE`): online, gentle, fixes fragmentation page by page. Good for moderate fragmentation.
- **Rebuild** (`ALTER INDEX ... REBUILD`): offline by default (online with Enterprise), faster on heavily fragmented indexes, and also updates statistics with a full scan as a side effect.
- **Statistics-only update** (`UPDATE STATISTICS ... WITH FULLSCAN`): updates the histogram without touching the index. Cheaper than a rebuild when fragmentation is not the issue.

The key insight: fragmentation is often overhyped as a performance problem. A fragmented index on a server with fast storage may not be measurably slow. Statistics staleness, on the other hand, directly causes bad query plans and is almost always worth addressing. Do not blindly rebuild every index on a schedule — profile IO fragmentation vs. statistics age before choosing.

### Partitioning: when it helps and when it is cargo cult

Table partitioning in SQL Server means splitting one logical table across multiple **filegroups** based on a column value range (usually a date). The mechanics:

1. **Partition function** — defines the boundaries. `CREATE PARTITION FUNCTION pf_OrderDate (date) AS RANGE RIGHT FOR VALUES ('2022-01-01', '2023-01-01', '2024-01-01')` creates four partitions: before 2022, 2022, 2023, 2024+.
2. **Partition scheme** — maps partitions to filegroups. `CREATE PARTITION SCHEME ps_OrderDate AS PARTITION pf_OrderDate ALL TO ([PRIMARY])` (or different filegroups for tiering).
3. **Table or index on the scheme** — `CREATE TABLE Orders (...) ON ps_OrderDate(OrderDate)`.

Once partitioned, the optimizer can use **partition elimination**: a query with `WHERE OrderDate >= '2024-01-01'` only touches the 2024+ partition. On a table with five years of data, that might mean touching 20% of the pages instead of 100%. This is real and can be significant.

**Partition switching** is the other major benefit. To archive last year's data, you:
1. Create an empty staging table with identical structure on the destination filegroup.
2. `ALTER TABLE Orders SWITCH PARTITION 1 TO Orders_Archive PARTITION 1` — this is a metadata-only operation, near-instant, zero data movement.

This is far faster than `DELETE FROM Orders WHERE year = 2022` and far less log-intensive.

**When partitioning does NOT help (cargo cult):**

- The table is small enough to fit in buffer pool. Partition elimination saves IO, but if the data is cached, there is no IO to save.
- Queries do not filter on the partition key. If your hot queries filter on `CustomerId` and you partitioned by `OrderDate`, every query still touches every partition.
- The partition key has low cardinality. Partitioning by `Status` with five values means five partitions of unequal size — not useful.
- You partitioned to "manage data" without a query-level problem to solve. Partitioning adds complexity (index alignment requirements, partition-aware maintenance, function/scheme management). If queries are already fast, you are paying the complexity tax for nothing.
- Non-aligned indexes. If the clustered index is on the partition scheme but a nonclustered index is not, certain operations (like partition switching) are blocked. All indexes must be aligned — on the same partition scheme — for switching to work.

The test: can you show that a specific query or maintenance operation is measurably faster on a partitioned design? If not, do not partition.

### tempdb contention

tempdb is a shared resource. Heavy workloads create contention on tempdb in two ways:

**Allocation page contention** (`PAGELATCH_EX` on pages 1, 2, 3): every object creation in tempdb (temp tables, table variables, worktables for sorts/hash joins) must update allocation bitmaps. Under high concurrency this serializes. The fix is multiple tempdb data files — SQL Server stripes allocations across them. A common guideline is one file per logical CPU core up to eight files, all the same size, on the same storage tier. SQL Server 2016+ does this better automatically with trace flag 1117/1118 behavior built-in, but the file count still matters.

**Version store growth** (`PAGEIOLATCH` on tempdb): snapshot isolation (from L08) stores row versions in tempdb. Long-running transactions bloat the version store. Monitor `sys.dm_db_session_space_usage` for version store size; identify long-running transactions with `sys.dm_tran_active_transactions`.

### Resource bottleneck triage summary

| Dominant wait | Likely cause | Where to look next |
|---|---|---|
| `PAGEIOLATCH_SH` | Missing index, table scan on large table | Execution plan, missing index DMVs |
| `SOS_SCHEDULER_YIELD` | CPU-intensive queries, bad estimates forcing large sorts | Top CPU queries in Query Store/DMVs |
| `RESOURCE_SEMAPHORE` | Memory grant contention, spills | Queries with large sorts/hash joins, bad estimates |
| `LCK_M_*` | Blocking | `sys.dm_exec_requests`, `sys.dm_os_waiting_tasks` |
| `PAGELATCH_EX` on tempdb | tempdb allocation contention | Tempdb file count |
| `CXPACKET` (high) | Parallelism overhead, usually a symptom | MAXDOP setting, underlying scan operators |
| `WRITELOG` | Log IO saturated | Log on dedicated fast storage, batch size |

---

## The workflow (copy this)

This is the repeatable tuning methodology. Follow it in order. Do not skip steps.

### Step 1 — Establish a baseline

Before touching anything, capture the current state:

```sql
-- Snapshot wait stats (run this, note the time, run it again after the window)
SELECT
    wait_type,
    waiting_tasks_count,
    wait_time_ms,
    signal_wait_time_ms,
    wait_time_ms - signal_wait_time_ms AS resource_wait_time_ms
FROM sys.dm_os_wait_stats
WHERE wait_type NOT IN (
    'SLEEP_TASK','SQLTRACE_BUFFER_FLUSH','WAITFOR',
    'BROKER_TO_FLUSH','BROKER_EVENTHANDLER','XE_DISPATCHER_WAIT',
    'FT_IFTS_SCHEDULER_IDLE_WAIT','CHECKPOINT_QUEUE',
    'DBMIRROR_EVENTS_QUEUE','SQLTRACE_INCREMENTAL_FLUSH_SLEEP',
    'REQUEST_FOR_DEADLOCK_SEARCH','LOGMGR_QUEUE','ONDEMAND_TASK_QUEUE',
    'SERVER_IDLE_CHECK','HADR_WORK_QUEUE','HADR_FILESTREAM_IOMGR_IOCOMPLETION'
)
ORDER BY wait_time_ms DESC;
```

Run it twice with a representative workload window in between (say, 15 minutes during peak load), subtract the first snapshot from the second to get the delta. The delta represents what the server was doing during your window.

Also capture:

```sql
-- Top 10 queries by total CPU from Query Store (last 24 hours)
SELECT TOP 10
    qsq.query_id,
    qsq.query_hash,
    SUM(qsrs.count_executions)                                AS total_executions,
    SUM(qsrs.avg_cpu_time * qsrs.count_executions) / 1000.0  AS total_cpu_ms,
    SUM(qsrs.avg_logical_io_reads * qsrs.count_executions)   AS total_logical_reads,
    MAX(qsqt.query_sql_text)                                  AS sample_text
FROM sys.query_store_query            AS qsq
JOIN sys.query_store_query_text       AS qsqt ON qsq.query_text_id = qsqt.query_text_id
JOIN sys.query_store_plan             AS qsp  ON qsq.query_id       = qsp.query_id
JOIN sys.query_store_runtime_stats    AS qsrs ON qsp.plan_id        = qsrs.plan_id
JOIN sys.query_store_runtime_stats_interval AS qsrsi
    ON qsrs.runtime_stats_interval_id = qsrsi.runtime_stats_interval_id
WHERE qsrsi.start_time >= DATEADD(HOUR, -24, GETUTCDATE())
GROUP BY qsq.query_id, qsq.query_hash
ORDER BY total_cpu_ms DESC;
```

Record these numbers. They are your before-state.

### Step 2 — Identify the highest-leverage problem

From the wait stat delta, map the top wait to a resource category. Then use Query Store or the DMV query above to find the top queries in that category.

Pick **one** query (or one query pattern) to fix. It should be:
- In the top 5 by total resource consumption, AND
- Either clearly wrong (key lookup on a hot path, implicit conversion, bad estimate) OR recently regressed (Query Store regressed queries view)

Do not attempt to fix multiple queries in parallel. You will not be able to attribute the improvement.

### Step 3 — Diagnose the chosen query

```sql
-- Check for missing index suggestions related to your query
SELECT
    mid.statement,
    migs.avg_total_user_cost * migs.avg_user_impact * (migs.user_seeks + migs.user_scans) AS improvement_score,
    mid.equality_columns,
    mid.inequality_columns,
    mid.included_columns
FROM sys.dm_db_missing_index_details   AS mid
JOIN sys.dm_db_missing_index_groups    AS mig  ON mid.index_handle = mig.index_handle
JOIN sys.dm_db_missing_index_group_stats AS migs ON mig.index_group_handle = migs.group_handle
ORDER BY improvement_score DESC;
```

Get the actual execution plan for the query. Look for:
- Estimate vs. actual row skew > 10x anywhere
- Key lookups (fix: cover the index)
- Implicit conversions in predicates (fix: match types)
- Sort or hash join spills (fix: statistics update or query rewrite)
- Table scans on large tables when a seek is possible (fix: index or rewrite)

### Step 4 — Apply exactly one fix

Common fix types and when to use each:

**Add or extend an index** — when the plan shows a scan or key lookup that a covering index would eliminate. Create it on a nonproduction copy first, verify the plan changes, then deploy.

**Force a plan via Query Store** — when a regression caused a plan change and the old plan was clearly better. Use this as a temporary measure:

```sql
-- Force a specific plan
EXEC sys.sp_query_store_force_plan
    @query_id = 42,
    @plan_id  = 7;
```

Track the forced plan — it hides the root cause. Schedule time to fix the underlying statistics or query.

**Update statistics** — when estimates are badly wrong and the underlying data distribution has changed:

```sql
UPDATE STATISTICS dbo.Orders WITH FULLSCAN;
-- Or for a specific index:
UPDATE STATISTICS dbo.Orders IX_Orders_CustomerId WITH FULLSCAN;
```

**Rewrite the query** — when the query is logically wrong: a correlated subquery that runs once per row when a join would run once, a scalar UDF in a WHERE clause (which also runs once per row and is invisible in the plan), or a CURSOR where a set-based CTE would work.

**Partition a hot table** — only when partition elimination will provably help: the table is large, queries filter on the partition key, and IO is the measured bottleneck.

### Step 5 — Re-measure against the whole workload

Wait for the same peak window you measured in Step 1. Re-run your wait stats snapshot and your Query Store top-consumers query. Compare against the baseline.

Success criteria:
- The wait type you targeted has decreased as a fraction of total wait time
- The query you fixed has moved down the top-consumers list (or its average metrics improved)
- No other wait type or query has worsened significantly as a side effect

If the query improved but total wait time did not move, the query was not actually the bottleneck — you fixed the wrong thing. Return to Step 1 with fresh data.

### Step 6 — Document and repeat

Write down what you measured, what you changed, and what the before/after numbers were. This is not bureaucracy — it is the only way to build institutional knowledge about what the system actually responds to, versus what "should" work in theory.

Repeat from Step 1 with the next highest-leverage problem.

---

## Produce the artifact

Below is a tuning worksheet you fill in for each tuning cycle. The discipline of completing it forces you through the methodology.

```
=== TUNING CYCLE: [DATE] — [DESCRIPTION] ===

BASELINE WINDOW
  Start:  [datetime]
  End:    [datetime]
  Load:   [describe workload — peak, batch job X running, etc.]

TOP 3 WAIT TYPES (delta during window)
  1. [wait_type] — [wait_time_ms delta] ms — [resource category]
  2. [wait_type] — [wait_time_ms delta] ms — [resource category]
  3. [wait_type] — [wait_time_ms delta] ms — [resource category]

TOP RESOURCE-CONSUMING QUERY
  Query ID (QS):  [query_id]
  Text:           [first 200 chars]
  Total CPU (ms): [value]
  Executions:     [count]
  Avg logical IO: [value]

DIAGNOSIS
  Plan issue:     [key lookup / scan / estimate skew / implicit conversion / etc.]
  Root cause:     [missing index / stale stats / type mismatch / bad join / etc.]
  Evidence:       [screenshot of plan, row estimate vs actual, etc.]

FIX APPLIED
  Type:           [index / plan force / stats update / rewrite / partition]
  Change:         [exact DDL or T-SQL]
  Deployed at:    [datetime]

AFTER WINDOW
  Start:  [datetime]
  End:    [datetime]

TOP 3 WAIT TYPES (after)
  1. [wait_type] — [delta] ms
  2. [wait_type] — [delta] ms
  3. [wait_type] — [delta] ms

TARGET QUERY METRICS (after)
  Total CPU (ms): [value]
  Executions:     [count]
  Avg logical IO: [value]

OUTCOME
  Workload-level improvement: [yes/no/partial — describe]
  Next target:    [identify next cycle's candidate]
```

Walk through a concrete example to make this real:

**Scenario:** A 3 TB order-management database. Business complains that the dashboard is slow after the month-end data load.

**Step 1 — Wait stats:** Top wait is `PAGEIOLATCH_SH` at 72% of total wait time. IO-bound.

**Step 2 — Top queries:** Query Store shows `query_id = 117` consuming 41% of total IO over the last 4 hours. Its text is a dashboard summary: `SELECT CustomerId, SUM(OrderTotal) FROM Orders WHERE OrderDate >= @start GROUP BY CustomerId`.

**Step 3 — Diagnose:** Actual plan shows a 920M-row clustered index scan. The missing index DMV suggests `IX_Orders_OrderDate_INCL_CustomerId_OrderTotal`. Estimate vs actual matches well — this is not a statistics problem, it is a missing index problem.

**Step 4 — Fix:** Create the covering index in a low-traffic window:

```sql
CREATE NONCLUSTERED INDEX IX_Orders_OrderDate_INCL
ON dbo.Orders (OrderDate)
INCLUDE (CustomerId, OrderTotal)
WITH (ONLINE = ON, MAXDOP = 4);
```

**Step 5 — Re-measure:** `PAGEIOLATCH_SH` drops from 72% to 23% of wait time. Query 117 drops from 41% of total IO to 3%. Dashboard users report normal response times.

This is the methodology working. A single targeted fix with proof.

---

## Pitfalls

### Pitfall 1: Tuning the query that was complained about, not the one causing the most load

**The mistake:** Someone files a ticket: "My report is slow." You fix that report. You feel good. But `PAGEIOLATCH_SH` barely moved because a different query was doing 90% of the IO.

**The fix:** Always rank by total resource consumption across the workload first. The complained-about query might not even be in the top 10. Fix the top consumer, re-measure, then look at the ticket.

### Pitfall 2: Measuring a single query execution instead of the workload

**The mistake:** You add an index, run `SET STATISTICS IO ON`, and see logical reads drop from 500,000 to 200. You declare victory. But the query runs 100,000 times per day and the index write overhead slowed down inserts noticeably — net IO went up.

**The fix:** Your success metric must be the workload-level wait stats delta, not a single query execution. A fix that helps one query and hurts ten others is not a fix.

### Pitfall 3: Forcing a Query Store plan and forgetting about it

**The mistake:** You force the old plan, the regression stops, everyone is happy. Six months later, the forced plan is inappropriate because data distribution changed. Now it is causing regressions itself.

**The fix:** Maintain a list of all forced plans. Set a calendar reminder to revisit each one. After fixing the root cause (statistics, parameter sniffing, index change), unforce the plan and verify the optimizer now picks a good one naturally.

### Pitfall 4: Partitioning without query-level evidence

**The mistake:** Table X has 500 million rows. Someone says "we should partition it." You create a partition function, scheme, and rebuild the clustered index over a weekend. Queries do not measurably improve because they filter on `CustomerId`, not the partition key `OrderDate`.

**The fix:** Before partitioning, identify the specific queries that will benefit from partition elimination and verify they filter on the partition key. If they do not, partitioning that table is complexity with no payoff.

### Pitfall 5: Ignoring tempdb as a bottleneck source

**The mistake:** You see `PAGELATCH_EX` in the wait stats and focus on the tables in your user database. But the pages with contention are in tempdb (database_id = 2, file_id = 1, page_id = 1, 2, or 3 — the allocation pages).

**The fix:** Check `sys.dm_os_waiting_tasks` for the resource description — if it contains `2:1:1` or `2:1:2` or `2:1:3`, that is tempdb allocation contention. Add tempdb data files (and make them equal size). This is a separate problem from index or query optimization.

### Pitfall 6: Rebuilding all indexes on a schedule without measuring fragmentation impact

**The mistake:** Weekly job: `EXEC sp_MSforeachtable 'ALTER INDEX ALL ON ? REBUILD'`. This burns hours of IO every weekend, bloats the log, and disrupts overnight batch jobs — all to fix fragmentation that may not be causing any measurable query slowness.

**The fix:** Measure fragmentation first. `sys.dm_db_index_physical_stats` shows fragmentation per index. Only rebuild when fragmentation is high AND that index is on a hot query path AND the storage is genuinely slower with fragmentation (spinning disk, not NVMe). On modern fast storage, fragmentation matters much less than on spinning disk. Do not inherit maintenance scripts without understanding why they exist.

### Pitfall 7: Confusing CXPACKET waits with a parallelism problem

**The mistake:** You see `CXPACKET` at the top of the wait list. You set `MAXDOP = 1` globally and CXPACKET disappears. But query duration increases because those queries needed parallelism to complete in time.

**The fix:** `CXPACKET` is almost always a symptom, not the root cause. The cause is usually a large scan that parallelism is compensating for. Fix the scan (better index, better estimate), and CXPACKET will decrease naturally. If a specific query runs better serial, use `OPTION (MAXDOP 1)` on that query, not a global setting.

### Pitfall 8: Premature optimization of fast queries

**The mistake:** A query takes 80ms. You spend two hours rewriting it to take 40ms. It runs 10 times per day. You saved 400ms per day of total CPU.

**The fix:** Sort by total resource consumption. 80ms × 10 executions = 800ms of total daily CPU. A different query taking 5ms × 500,000 executions = 2,500,000ms. Fix the second one first. Time is finite; optimize the highest-leverage problems.

---

## Terms used

**Wait statistics** — Counters in `sys.dm_os_wait_stats` that record cumulative time threads spent waiting for resources. The primary signal for bottleneck identification.

**Wait type** — A named category of wait (e.g., `PAGEIOLATCH_SH`, `LCK_M_X`). Each maps to a resource category: IO, CPU, memory, locking, network.

**Query Store** — A per-database feature that persistently stores query text, execution plans, and runtime statistics over time. Enables plan regression detection and plan forcing.

**Plan regression** — A query that was using a good execution plan but switched to a worse one, typically after a statistics update or recompile. Query Store detects these automatically.

**Plan forcing** — Instructing SQL Server to always use a specific execution plan for a query, bypassing the optimizer's choice. Done via `sys.sp_query_store_force_plan`. A temporary measure.

**Partition function** — DDL object that defines how to map column values to partitions. Specifies boundaries and whether they are inclusive on the left or right (`RANGE LEFT` / `RANGE RIGHT`).

**Partition scheme** — DDL object that maps the partitions defined by a partition function to filegroups.

**Partition elimination** — The optimizer's ability to skip partitions whose range cannot contain rows matching the query predicate. The primary query-performance benefit of partitioning.

**Partition switching** — A near-instant metadata operation (`ALTER TABLE ... SWITCH PARTITION`) that moves a partition between tables without physically moving data. Used for fast archiving and bulk loading.

**Aligned index** — A nonclustered index that uses the same partition scheme as the table's clustered index. Required for partition switching to work.

**tempdb contention** — Serialization on tempdb allocation pages (`PAGELATCH_EX` on pages 1, 2, 3) under high concurrency. Fixed by adding equal-sized tempdb data files.

**Version store** — The area in tempdb where SQL Server stores before-images of rows for snapshot isolation. Can grow large under long-running transactions.

**Missing index DMV** — `sys.dm_db_missing_index_details` and related views. SQL Server records indexes that, if they existed, would have improved queries it executed. Useful signal but must be validated before blindly creating.

**Covering index** — An index that includes all columns a query needs (in the key or INCLUDE list), eliminating key lookups to the clustered index.

**Key lookup** — An execution plan operator that fetches additional columns from the clustered index after a nonclustered index seek. A sign the nonclustered index is not covering the query.

**Implicit conversion** — A type mismatch in a predicate (e.g., comparing `varchar` to `nvarchar`) that forces SQL Server to convert every row value, making the index unusable for a seek.

**MAXDOP** — Maximum Degree of Parallelism. Controls the maximum number of threads a single query can use. Can be set at server, database, or query level.

**`sp_WhoIsActive`** — A widely-used community stored procedure (Adam Machanic) that shows currently executing queries with wait types, locks, and plan handles. Not built-in — must be installed separately.

**`sys.dm_exec_query_stats`** — DMV that shows aggregated runtime statistics for cached query plans. Resets on cache eviction, unlike Query Store which persists to disk.

**Workload-level metric** — A measurement taken across the full mix of production queries (via wait stats or Query Store aggregates), as opposed to a single query execution measurement.

---

## Going deeper

**Index and statistics maintenance automation** — Ola Hallengren's `IndexOptimize` stored procedure (ola.hallengren.com) provides a mature, configurable maintenance solution that rebuilds or reorganizes based on actual fragmentation thresholds and optionally updates statistics. Study it as an example of production-grade maintenance logic before writing your own.

**Query Store configuration depth** — Learn the `MAX_STORAGE_SIZE_MB`, `QUERY_CAPTURE_MODE`, `STALE_QUERY_THRESHOLD_DAYS`, and `WAIT_STATS_CAPTURE_MODE` settings. Default configuration often captures too much or too little for a specific workload. Also explore `sys.query_store_wait_stats` (available in newer versions) which adds wait-level detail per plan.

**`sys.dm_os_ring_buffers` and Extended Events** — For events that happen too fast to catch with DMV polling (deadlocks, memory pressure notifications, scheduler anomalies), Extended Events sessions give you a persistent event stream. The system health session runs by default and captures deadlocks automatically.

**Resource Governor** — When you have mixed workloads (OLTP + reporting) sharing one instance, Resource Governor partitions CPU and memory grants between workload groups. A reporting query that would otherwise steal 80% of memory grants gets capped, protecting OLTP latency.

**`sp_WhoIsActive`** — Install and internalize this community tool. It gives you a live view of what the server is doing right now — waiting queries, their wait types, their plans — that is far more readable than raw DMV queries. Every production DBA uses it.

**Columnstore indexes** — For large analytical aggregations on historical data, columnstore indexes (both clustered and nonclustered) can reduce IO by an order of magnitude through column-level compression and batch-mode execution. They complement the row-store index knowledge from L06 and are the natural next topic for warehouse-style workloads.

**Bridge to L10:** You now know how to keep a running system fast. The final rung asks what happens when the system itself fails — not slow, but gone. High Availability and Disaster Recovery (Always On Availability Groups, backup/restore, RTO/RPO) is where the performance and reliability disciplines meet, because every HA decision (synchronous vs. asynchronous replication, readable secondaries, failover policy) has a performance implication you can now reason about.
