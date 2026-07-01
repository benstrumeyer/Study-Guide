# L01 — OLTP vs. OLAP: Why Analytics Needs Its Own Home

> **The foundational split**: operational databases are built for transactions; analytical databases are built for questions — and trying to serve both workloads from one system breaks both.

**Tier:** Beginner · **Lesson handle:** Sketch an OLTP schema and a warehouse-friendly schema for the same survey-completion domain; explain why you can't run the analytical query directly on the transactional database.

---

## Intuition

Picture a panel company running a tracking study. The operational system records every survey completion in real time: a row is inserted when a respondent submits, updated when quality checks pass, and occasionally deleted when a duplicate is flagged. Meanwhile, the client is waiting for a weekly report: "how many completions per demographic segment, by survey wave, across the last 90 days?" The operations team tries to run the report directly on the production Postgres database. Postgres starts scanning tens of millions of rows. Completion inserts slow down. Response times climb. The quality-check updates start timing out. The client's report takes 40 minutes to generate and the survey platform is degraded the whole time.

This is not a query optimization problem. It is an architecture problem. The two workloads have fundamentally incompatible requirements, and no amount of indexing will reconcile them. The solution is to separate them into two systems, each built for its workload. That separation — transactional database for operations, warehouse for analytics — is the premise of this entire guide.

---

## What's Actually Happening

### The two workloads defined

**OLTP — Online Transaction Processing** is what your production database does all day:
- Thousands of concurrent short transactions (inserts, updates, deletes)
- Point lookups by primary key: `SELECT * FROM completions WHERE id = 42`
- High write throughput: hundreds of inserts per second during a survey wave
- Data consistency as the primary requirement — every transaction must succeed or fail atomically
- Small result sets: a single row, or a handful of rows, per query

**OLAP — Online Analytical Processing** is what your warehouse does:
- A small number of complex queries running concurrently (often fewer than 10)
- Full-column scans across millions or billions of rows: `SUM(completions) GROUP BY country, wave`
- Reads vastly outnumber writes; data is typically append-only or batch-updated
- Query latency matters, but not at the sub-millisecond level OLTP requires
- Large result aggregates: a query might read 50 million rows to produce a 200-row summary

The workloads are opposites along almost every dimension. Optimizing for one means making the other worse.

### Why storage layout is the root cause

The incompatibility runs deeper than "OLTP has a different schema." It is physical.

**Row-oriented storage** (Postgres, MySQL, SQL Server in default mode): each row is stored as a contiguous block on disk. When you read `SELECT * FROM completions WHERE id = 42`, the disk fetches the block containing row 42 and returns all its columns. Fast for point lookups. For an analytical query that needs only `country` and `completion_date` across 50 million rows, you still read every column of every row — that is enormous I/O for data you immediately discard.

**Columnar storage** (BigQuery, Snowflake, Redshift, ClickHouse): each column is stored as a contiguous block on disk, independently of other columns. When you run `SUM(revenue)`, the engine reads only the `revenue` column from disk — perhaps 5% of the total data. Columnar storage also enables very high compression (values in a column are often similar), further reducing I/O. Writes are slower and more complex (each insert must append to many column files), but analytical reads are vastly faster.

This is why you cannot solve the problem by just "adding indexes" to Postgres. An index helps you find specific rows. Analytics doesn't want specific rows — it wants summaries across entire columns. Columnar storage is purpose-built for that; row storage is not.

### The query shape problem

Beyond storage, OLTP schemas are normalized to minimize redundancy. The survey completion record links to respondent IDs, which link to demographic records, which link to geography records. This is correct for transactional integrity — a respondent's country is stored once and referenced everywhere. But an analytical query that needs `country` must traverse a chain of joins: `completions → respondents → demographics → geography`. On a billion rows, that join chain is expensive even in a columnar warehouse.

Warehouses solve this by denormalization: the respondent's country is stored directly on the completion fact row (or on a denormalized dimension table that's joined once). You trade storage (country is stored many times) for query speed (the join is eliminated or trivial). The normalized OLTP schema and the denormalized analytical schema are both correct — for their respective workloads.

### The contention problem

Even if Postgres were magically fast at analytical queries, running analytics on the production database creates operational risk:

- A long-running report query holds locks or consumes I/O bandwidth, interfering with survey completions being recorded
- An analyst's accidental `SELECT *` on a large table can saturate memory and crash the database
- Analytical query patterns (full-table scans, no useful index) show up as "slow queries" in the monitoring dashboard, drowning out real operational problems
- Read replicas partially help but don't solve the schema mismatch or the lock contention during write-heavy periods

The correct answer is a separate system. Analytics happens on the warehouse; operations happen on the transactional database. Data flows from OLTP to OLAP on a schedule (the pipeline), but the two systems don't share resources.

### The typical architecture

```
Production (OLTP)          Pipeline              Warehouse (OLAP)
┌────────────────┐           ┌─────────┐          ┌────────────────┐
│ Postgres              │ ──extract→│ Airflow │──load→│ BigQuery /       │
│ - respondents         │           │ + dbt   │          │ Snowflake        │
│ - surveys             │           ┉─────────┘          │ - fact_completions│
│ - completions         │                                │ - dim_respondent │
│ - quality_flags       │                                │ - dim_date       │
└────────────────┘                                └────────────────┘
```

The pipeline runs every hour or nightly, pulling new completions from Postgres and loading them into the warehouse in an analytics-friendly shape. The warehouse answers all analytical questions; the production database handles all operational requests.

---

## The Workflow

**Step 1: Identify the analytical queries you need to support.**

Before building anything, write out the five or ten business questions the warehouse must answer. Example:
- "How many completions per panel, broken down by country and demographic quota bucket, for each survey wave?"
- "What is the median response time and completion rate per survey per device type, over the last 12 months?"
- "Which respondents are at risk of being over-surveyed (completed more than 3 surveys in 30 days)?"

These questions define the analytical query patterns, which define the schema.

**Step 2: Identify the OLTP source tables.**

For each question, trace back to the tables in the operational database that hold the raw data. Note the join chains, the column types, the update patterns, and the volume (how many rows, how fast does the table grow).

**Step 3: Design the warehouse schema.**

For each analytical query, design a schema that answers it in one or two joins from a central fact table. Denormalize dimension data so queries don't traverse long join chains. (L03 covers this in depth.)

**Step 4: Build the pipeline.**

Extract from OLTP, transform into the warehouse schema, load into the warehouse. (L04 covers batch ingestion; L05 covers streaming.)

**Step 5: Validate that analytics no longer touches the production database.**

Every analytical query should hit the warehouse. Production database connections should come only from the operational application and from the pipeline's extraction step (which runs off-peak and reads only new rows).

---

## Produce the Artifact

The handle for this lesson is a **schema comparison** document with two parts:

**Part 1 — OLTP schema sketch.** Draw the normalized tables your survey platform would use operationally: `respondents`, `panels`, `surveys`, `questions`, `answers`, `completions`, `quality_flags`. For each table, list 5–10 key columns with types. Show the foreign key relationships.

**Part 2 — Analytical query test.** Write this query on your OLTP schema:
```sql
SELECT
  p.name AS panel_name,
  r.country,
  DATE_TRUNC('month', c.completed_at) AS month,
  COUNT(*) AS completions,
  AVG(c.duration_seconds) AS avg_duration
FROM completions c
JOIN respondents r ON c.respondent_id = r.id
JOIN panel_members pm ON r.id = pm.respondent_id
JOIN panels p ON pm.panel_id = p.id
WHERE c.completed_at >= NOW() - INTERVAL '90 days'
GROUP BY p.name, r.country, month
ORDER BY month, panel_name, country;
```
Identify: how many joins? How many rows scanned? Which indexes would help and which wouldn't?

**Part 3 — Warehouse sketch.** Describe the warehouse schema that would make this query a single join: `fact_completions JOIN dim_date`. What columns would you denormalize directly onto `fact_completions`? What columns would live on `dim_respondent`?

---

## Pitfalls

**Pitfall 1: "We'll just use a read replica."**

A read replica gives you a second copy of the same row-oriented, normalized schema with the same query performance characteristics. It solves the contention problem (analytical queries no longer block writes) but not the schema problem (the query still crosses ten joins) or the storage layout problem (still row-oriented). Read replicas are a stopgap, not a warehouse substitute.

---

**Pitfall 2: "Our data is small enough that it doesn't matter."**

Small companies are the ones most likely to conflate OLTP and OLAP because the pain arrives slowly. At 10,000 completions the report runs in 2 seconds on production. At 10 million it takes 3 minutes. At 100 million it times out. By the time the pain is severe, migration is expensive because every analyst tool is pointed at the production database. Build the separation early.

---

**Pitfall 3: Adding OLAP indexes to an OLTP database.**

Full-table-scan-style analytical queries (aggregations across all rows) cannot be efficiently indexed in a row-oriented system. You can add a partial index that covers a specific filter, but you cannot index your way to columnar scan performance on a row store. Indexes help point lookups; analytics is not a point lookup.

---

**Pitfall 4: Using the warehouse for operational queries.**

The reverse mistake: routing application queries ("is this respondent eligible for this survey right now?") through the warehouse. Warehouses have high per-query latency (seconds, not milliseconds) and are designed for complex aggregations, not point lookups. Keep operational queries on the OLTP database.

---

**Pitfall 5: Defining "OLAP" as a specific product.**

OLAP is a workload pattern, not a vendor. BigQuery, Snowflake, Redshift, ClickHouse, and DuckDB are all columnar OLAP engines with different cost models and operational characteristics. The choice between them is a Rung 8 decision; at this rung, what matters is understanding *why* you need a separate system, not which one.

---

## Terms Used

- **OLTP**: Workload of an operational database — high-concurrency short transactions, row-level point operations, normalized schema.
- **OLAP**: Workload of an analytical database — complex aggregations across many rows, columnar storage, denormalized schema.
- **Columnar storage**: Storing each column of a table separately on disk, enabling efficient scans of individual columns without reading the entire row.
- **Row-oriented storage**: Storing each row contiguously on disk, enabling efficient row fetches but expensive column scans.
- **Denormalization**: Deliberately duplicating data from related tables into a single table to reduce join complexity at query time.
- **Read replica**: A synchronized copy of a production database that handles read queries. Same schema and storage layout as primary; not a warehouse.
- **Star schema**: The analytical schema pattern with a central fact table and surrounding dimension tables — covered fully in L03.

---

## Going Deeper

**Read:** Martin Kleppmann, *Designing Data-Intensive Applications*, Chapter 3: "Storage and Retrieval" — the best technical explanation of why columnar storage is faster for analytics.

**Read:** The Kimball Group's *The Data Warehouse Toolkit*, Chapter 1 — the original articulation of the analytical vs. operational split, still the clearest.

**Practice:** Run `EXPLAIN (ANALYZE, BUFFERS)` on the analytical query in the artifact exercise against a Postgres table with at least 1 million rows. Look at "rows" (estimated vs. actual) and "Buffers: shared hit." This makes the scan cost visceral.

**Bridge to L02 — ETL vs. ELT and the Modern Data Stack:**

You now understand *why* the warehouse exists: a separate columnar system that can serve analytical queries without disrupting operations. The next question is: how does data get from the OLTP database into the warehouse? That is the pipeline, and the first design decision in any pipeline is *where transformation happens* — before loading (ETL) or inside the warehouse after loading (ELT). The modern answer is almost always ELT, and L02 explains why and shows you the anatomy of the pipeline end to end.
