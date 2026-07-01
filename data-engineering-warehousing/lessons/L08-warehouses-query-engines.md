# L08 — Warehouses & Query Engines: Columnar, BigQuery, Snowflake

> **Under the hood of the warehouse**: columnar storage and massively parallel query engines are why analytics queries that would take hours on Postgres take seconds here — and understanding the model lets you optimize for both speed and cost.

**Tier:** Advanced · **Lesson handle:** Given a slow, expensive BigQuery query on a 2TB table, apply partitioning and clustering to cut both cost and latency; explain the execution plan and where the bottleneck was.

---

## Intuition

You run `SELECT SUM(completions) FROM fact_completions WHERE survey_date = '2024-01-15'` on BigQuery. The table has 2 billion rows and 200GB of data. In Postgres, this would take 20 minutes and kill your CPU. In BigQuery, it takes 3 seconds and costs $1.00. A minute later, your colleague runs the same query without a `WHERE` clause and gets a $50 bill for the same job.

This gap — between the 3-second/$1 query and the 3-second/$50 query — is about partition pruning. Understanding why requires understanding how columnar warehouses physically store and scan data. That understanding also explains why dbt model design decisions (partitioning, clustering, materialization) matter so much to both cost and performance.

---

## What's Actually Happening

### Columnar storage: the physical reality

In a row-oriented database (Postgres), each row is stored contiguously:
```
Row 1: [completion_id=1, respondent_id=101, survey_date=2024-01-15, country='US', duration=847, ...]
Row 2: [completion_id=2, respondent_id=102, survey_date=2024-01-15, country='UK', duration=623, ...]
...
```
To compute `SUM(duration)`, the engine must read every row — including `completion_id`, `respondent_id`, `country`, and every other column — even though only `duration` is needed. For a 200GB table with 50 columns, reading one column requires scanning 200GB.

In a columnar warehouse (BigQuery, Snowflake, Redshift), each column is stored separately:
```
completion_id column:  [1, 2, 3, 4, ...]
survey_date column:    [2024-01-15, 2024-01-15, 2024-01-16, ...]
country column:        ['US', 'UK', 'US', ...]
duration column:       [847, 623, 912, ...]
```
To compute `SUM(duration)`, the engine reads only the `duration` column — approximately 1/50th of the data. 200GB becomes ~4GB. And because values in a column tend to be similar, columnar storage compresses dramatically: a column of country codes (200 distinct values across 2 billion rows) might compress 20:1.

Columnar storage is also SIMD-friendly: modern CPUs can sum 8 integers simultaneously using vector instructions. The engine processes millions of values per second on a single core, and columnar warehouses parallelize this across hundreds of cores.

### Partitioning: the biggest cost lever

**Partitioning** divides a large table into logical segments based on a column value, and stores each segment separately. A `survey_date`-partitioned table physically stores each day's data in a separate file:
```
fact_completions$20240115  (data for 2024-01-15)
fact_completions$20240116  (data for 2024-01-16)
...
fact_completions$20241231  (data for 2024-12-31)
```

When a query filters on the partition column, the engine skips all non-matching partitions — it doesn't read them at all. A query `WHERE survey_date = '2024-01-15'` reads only 1/365th of a yearly table, regardless of how many columns the query accesses.

BigQuery DDL:
```sql
CREATE TABLE `project.dataset.fact_completions`
(
    completion_id     INT64,
    survey_date       DATE,
    respondent_id     INT64,
    panel_id          INT64,
    country           STRING,
    duration_seconds  INT64
)
PARTITION BY survey_date
CLUSTER BY panel_id, country;
```

**BigQuery pricing**: $5 per TB scanned. A 2TB table with no partitioning costs $10 per full-scan query. The same table partitioned by date, queried for one day out of 365, costs $0.027 per query. Partitioning pays for itself immediately on any table over 10GB that is regularly queried by date.

### Clustering: the second cost lever

**Clustering** (Snowflake calls them cluster keys; Redshift calls them sort keys) co-locates rows with similar values of a column on disk. It doesn't split the table into separate files like partitioning — it sorts the data within each partition by the cluster column.

After clustering by `panel_id`:
- Rows with `panel_id = 12345` are stored contiguously within each partition
- A query `WHERE survey_date = '2024-01-15' AND panel_id = 12345` reads only the fraction of the day's partition that contains panel 12345's rows — not the entire partition

BigQuery uses a 4-column CLUSTER BY in order of priority:
```sql
CLUSTER BY panel_id, country, age_bucket, device_type
```

Queries that filter on `panel_id` benefit most; queries that filter on `panel_id` AND `country` benefit even more; queries that filter only on `device_type` benefit least.

Clustering effectiveness degrades as new rows are inserted (inserted rows go to the latest position, not their sorted position). BigQuery automatically re-clusters tables in the background; Snowflake requires manual reclustering or Automatic Clustering (paid feature).

### Materialized views and pre-aggregation

For queries that run frequently against large tables, materialize the result:
```sql
-- BigQuery materialized view
CREATE MATERIALIZED VIEW `project.dataset.mv_completions_daily`
AS
SELECT
    survey_date,
    panel_id,
    country,
    COUNT(*) AS completions,
    AVG(duration_seconds) AS avg_duration
FROM `project.dataset.fact_completions`
GROUP BY survey_date, panel_id, country;
```

BigQuery automatically serves queries that can be answered by the materialized view from the view rather than the base table, at zero additional cost for the base table scan. The materialized view is refreshed automatically when the base table changes.

Alternatively, dbt's `+materialized: table` config materializes any model as a physical table:
```yaml
# dbt_project.yml
models:
  your_project:
    marts:
      +materialized: table  # full table, rebuilt on each run
    staging:
      +materialized: view   # view, no storage, always current
```

### BigQuery vs. Snowflake: the architecture difference

**BigQuery** (Google):
- Serverless: no compute to manage; you pay only for bytes scanned ($5/TB)
- Storage and compute are always separate; data lives in Colossus (GFS), compute is Dremel
- You pay for storage separately (~$0.02/GB/month for active storage)
- No "idle" cost — if you don't run queries, you don't pay for compute
- Slot-based compute: you can reserve slots (units of compute) for predictable workloads, or use on-demand (pay-per-query)
- Weakness: on-demand pricing punishes exploratory queries on large unpartitioned tables

**Snowflake**:
- Virtual warehouses (compute clusters) are separate from storage; you start and stop them explicitly
- Pay for compute by the second the warehouse is running, regardless of what queries are running
- Storage is separate and billed at ~$23/TB/month
- An idle warehouse that you forgot to suspend is expensive
- Strength: predictable cost for high-concurrency workloads; multiple warehouses can query the same data simultaneously
- The CLUSTER BY key must be chosen at table creation; changing it requires a full table rewrite

**For a founding engineer deciding between them**: BigQuery is the better default for smaller teams and variable workloads (no infrastructure to manage, no idle cost, serverless scaling). Snowflake wins for large teams with predictable high-concurrency needs and multi-cloud requirements.

### Reading the query execution plan

Both BigQuery and Snowflake expose query execution plans. Learning to read them is how you diagnose slow queries.

**BigQuery execution plan** (in the Console > Query Results > Execution Graph):
- Each stage shows: input rows, output rows, compute time, slot-milliseconds consumed
- Stages with high slot-ms and high input rows are the bottleneck
- A stage labeled "Full table scan" on a large table means no partition pruning happened — your WHERE clause didn't use the partition column
- A stage with high "shuffle" cost means a join or aggregation required moving data across machines (common with skewed data or unbounded aggregations)

**Diagnosis example**:
```sql
-- This looks like it filters by date, but it doesn't use the partition column
SELECT COUNT(*)
FROM fact_completions
WHERE DATE(completed_at) = '2024-01-15';  -- WRONG: DATE() wraps the partition column

-- This uses partition pruning correctly
SELECT COUNT(*)
FROM fact_completions
WHERE survey_date = '2024-01-15';  -- RIGHT: filter directly on the partition column
```

Wrapping the partition column in a function (`DATE(completed_at)`) prevents partition pruning — BigQuery must scan the full table to evaluate the expression for every row. Always filter directly on the partition column.

---

## The Workflow

**Step 1: Check the query's cost before running.**

In BigQuery, the dry-run API (or the "This query will process X GB" message in the console) tells you the cost before execution. If a query is going to cost $100, do not run it before optimizing it.

**Step 2: Identify whether partition pruning is happening.**

The "bytes processed" in the execution plan for a date-filtered query on a date-partitioned table should be approximately `total_table_size / number_of_days`. If it's not, the WHERE clause isn't using the partition column correctly.

**Step 3: Check clustering effectiveness.**

If the query filters on the cluster columns after the partition filter, bytes processed should be smaller than the raw partition size. If bytes processed equals the partition size, either the cluster keys don't match the filter or the clustering has degraded and needs a refresh.

**Step 4: Consider materialization.**

If the same aggregation (completions by panel by day) is run dozens of times per day, materialize it. The materialized view is computed once; all subsequent queries are served from it.

**Step 5: Review the dbt model design.**

Partitioning and clustering are defined when the table is created. In dbt:
```sql
-- models/marts/fact_completions.sql
{{ config(
    materialized='table',
    partition_by={
        'field': 'survey_date',
        'data_type': 'date',
        'granularity': 'day'
    },
    cluster_by=['panel_id', 'country']
) }}

SELECT ...
```

---

## Produce the Artifact

You have a BigQuery table `fact_completions` with 2TB of data, partitioned by `survey_date`, clustered by `panel_id`.

A client-facing report query takes 45 seconds and costs $10 per run. It runs 50 times per day. Monthly cost: $15,000.

The query:
```sql
SELECT
    r.country,
    DATE_TRUNC(DATE(f.completed_at), MONTH) AS month,
    p.client_name,
    COUNT(*) AS completions,
    AVG(f.duration_seconds) AS avg_duration
FROM fact_completions f
JOIN dim_respondent r ON f.respondent_id = r.respondent_id
JOIN dim_panel p ON f.panel_id = p.panel_id
WHERE EXTRACT(YEAR FROM f.completed_at) = 2024
GROUP BY r.country, month, p.client_name
ORDER BY month, r.country;
```

Deliver:
1. **Two bugs in this query** that prevent partition pruning (hint: look at the WHERE clause and how it references the partition column)
2. **Fixed query** that uses partition pruning correctly
3. **dbt model config** that would define the table with correct partitioning and clustering
4. **Materialization proposal**: given 50 runs/day, would materializing the query result make sense? What would the materialized view definition look like, and what would the cost be?
5. **Estimated cost after optimization**: if the fixed query scans only 1 month out of 24 months of data, and clustering by `panel_id` reduces bytes scanned by another 40%, what's the per-query cost and the monthly cost?

---

## Pitfalls

**Pitfall 1: Wrapping partition columns in functions.**

`WHERE DATE(completed_at) = '2024-01-15'`, `WHERE CAST(survey_date AS TIMESTAMP) > ...`, `WHERE YEAR(survey_date) = 2024` — any function applied to the partition column disables partition pruning. The warehouse must evaluate the function on every row before it knows which partition to skip. Filter directly: `WHERE survey_date = '2024-01-15'` or `WHERE survey_date BETWEEN '2024-01-01' AND '2024-01-31'`.

---

**Pitfall 2: Joining to a large unpartitioned dimension table.**

A join to `dim_respondent` (50 million rows, not partitioned) scans the entire dimension on every query. For frequent queries, either partition the dimension (if it has a filterable date column) or accept the scan (dimensions are usually much smaller than fact tables).

---

**Pitfall 3: SELECT * on a wide table.**

Columnar storage's efficiency advantage disappears if you `SELECT *`. If an analyst runs `SELECT * FROM fact_completions WHERE survey_date = '2024-01-15'`, they read all 50 columns, not just the ones they need. In BigQuery, this scans the full partition. Add a style guide rule: no `SELECT *` on fact tables in production queries.

---

**Pitfall 4: Snowflake warehouse left running.**

A Snowflake X-Small warehouse costs ~$2.20/hour. Left running for a week with no queries, it costs $370. Set auto-suspend to 5 minutes of inactivity. This is a surprisingly common cause of unexpectedly large cloud bills.

---

## Terms Used

- **Columnar storage**: Storing each column separately on disk; enables efficient analytical reads.
- **Partition pruning**: Skipping partitions that don't match a query's filter, reducing bytes scanned.
- **Clustering / sort key**: Physical co-location of rows with similar values, reducing scan size within a partition.
- **Materialized view**: A pre-computed query result stored as a physical table, automatically refreshed.
- **Slot**: BigQuery's unit of compute; one slot = one vCPU. On-demand queries are limited to 2,000 slots; reservations allow higher limits.
- **Virtual warehouse** (Snowflake): A compute cluster that is started, suspended, and billed per second of runtime, separate from storage.
- **SIMD**: Single Instruction Multiple Data — CPU instructions that process multiple values simultaneously; columnar storage enables SIMD-accelerated aggregations.

---

## Going Deeper

**Read:** BigQuery's "Understanding Cost Optimization" documentation — covers partitioning, clustering, materialized views, and slot reservations with pricing examples.

**Read:** Snowflake's "Understanding Clustering Keys" documentation — explains when clustering helps, how to monitor clustering depth, and when to reclustering.

**Practice:** Create a BigQuery dataset, load 10 million rows, run a query with and without partitioning, and compare the bytes processed. The difference is immediately visceral.

**Bridge to L09 — Orchestration, dbt-Style Transforms & Idempotent Reprocessing:**

You now understand the physical layer (how the warehouse stores and queries data) and the schema layer (dimensional models and partition design). L09 connects the operations layer: how do you run all these pieces reliably, in the right order, every day? That's orchestration — and the specific question of how to re-run historical periods without corrupting data is the idempotent reprocessing problem that separates production pipelines from fragile scripts.
