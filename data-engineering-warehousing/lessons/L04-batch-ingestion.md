# L04 — Building Batch Ingestion Pipelines

> **The workhorse of data engineering**: batch pipelines move data from sources to warehouses on a schedule — the craft is making them reliable, idempotent, and recoverable when they break.

**Tier:** Novice · **Lesson handle:** Build an incremental ingestion pipeline for a Postgres table with 50 million rows; handle a two-week outage and backfill correctly.

---

## Intuition

A batch pipeline is simpler to explain than a streaming pipeline but harder to build correctly than it looks. The naive version is obvious: run a query on Postgres every night, dump the results to a CSV, load the CSV into the warehouse. This works for one week. Then:

- The extraction query takes 3 hours and locks production tables
- The network drops halfway through and you load half the file
- The pipeline ran twice in one day due to a scheduler bug, doubling your row counts
- You fixed a bug in the transformation logic and need to re-derive the last 90 days of data
- A source column changed type from INTEGER to BIGINT and the load step crashes

Each of these is a real production failure mode. The gap between "a script that runs nightly" and "a reliable batch pipeline" is exactly this list of edge cases. This lesson covers the patterns that handle all of them.

---

## What's Actually Happening

### The three extraction strategies

**Full refresh**: Extract the entire source table on every run. Replace the destination table completely.

- Simplest logic, always correct
- Catastrophic at scale: extracting 50 million rows every night from production Postgres takes hours, consumes enormous I/O bandwidth, and stresses the source database
- Appropriate for: small lookup tables (under 100K rows), tables with no reliable change-tracking, and any table where correctness is paramount and volume is manageable

**Incremental append (high-watermark)**: Extract only rows with `updated_at > last_watermark`. Append new rows to the destination.

```python
# Pseudocode
watermark = load_watermark('completions')  # e.g., datetime(2024, 1, 15, 0, 0, 0)

rows = pg.execute("""
    SELECT *
    FROM completions
    WHERE updated_at > %(wm)s
    ORDER BY updated_at
    LIMIT 100000  -- batch size for memory control
""", {'wm': watermark})

load_to_warehouse(rows, table='raw.completions', mode='append')

new_watermark = max(row['updated_at'] for row in rows)
save_watermark('completions', new_watermark)
```

Requirements: source must have a reliably updated `updated_at` column (if rows are updated but `updated_at` doesn't change, you miss the updates); the column must be indexed. 

Problem: over time, duplicate rows accumulate in the destination if the same row is extracted in two different runs (this happens if the watermark overlaps). The staging model must deduplicate.

**Incremental upsert (MERGE)**: Extract new and updated rows, merge them into the destination using the row's primary key.

```sql
-- In the warehouse (BigQuery example)
MERGE INTO raw.completions AS target
USING staging.completions_extracted AS source
ON target.id = source.id
WHEN MATCHED THEN
    UPDATE SET
        status = source.status,
        updated_at = source.updated_at,
        _loaded_at = CURRENT_TIMESTAMP()
WHEN NOT MATCHED THEN
    INSERT (id, respondent_id, survey_id, completed_at, status, updated_at, _loaded_at)
    VALUES (source.id, source.respondent_id, source.survey_id, source.completed_at,
            source.status, source.updated_at, CURRENT_TIMESTAMP());
```

The most correct strategy for sources where records are updated. Requires: a reliable unique key on the source, an indexed `updated_at` for incremental extraction, and MERGE support in the destination warehouse.

### Idempotency: the most important property

An idempotent pipeline, run multiple times with the same parameters, produces the same result as running it once. This is the property that makes retries and backfills safe.

A full-refresh pipeline is automatically idempotent: it truncates and re-loads, so running it twice is the same as running it once.

An incremental append pipeline is NOT automatically idempotent: if it runs twice for the same date range, rows are doubled. You must add deduplication logic in the staging layer:

```sql
-- Deduplication in staging: keep only the latest version of each row
SELECT *
FROM (
    SELECT
        *,
        ROW_NUMBER() OVER (
            PARTITION BY id
            ORDER BY updated_at DESC, _loaded_at DESC
        ) AS rn
    FROM raw.completions
)
WHERE rn = 1
```

An incremental upsert pipeline is idempotent as long as the MERGE key is stable: running it twice merges the same rows twice, producing the same result.

### Partitioned loading for large tables

For very large tables, a single extraction query risks memory exhaustion, network timeouts, and excessive production load. Partition the extraction:

```python
def extract_day(date: date) -> list[dict]:
    """Extract all completions for a single calendar day."""
    return pg.execute("""
        SELECT *
        FROM completions
        WHERE DATE(completed_at) = %(date)s
    """, {'date': date})

# Run one extraction per day, in parallel or serially
for day in date_range(start, end):
    rows = extract_day(day)
    load_partition(rows, partition=day)
```

Partitioned loading aligns with partitioned warehouse tables: each partition is a small, self-contained file. If one day's extraction fails, only that day needs to be re-run. Backfilling is as simple as re-running each day's job.

### Backfill patterns

A backfill re-runs the pipeline for historical dates — either because the pipeline was broken, because you've added a new pipeline, or because you've fixed a bug. For backfills to work:

1. **The pipeline must be parameterized by date**: `run_pipeline(date='2024-01-15')` must be valid
2. **The pipeline must be idempotent for that date**: re-running for 2024-01-15 must produce the same result as the first run
3. **The orchestrator must support backfill runs**: Airflow, Prefect, and dbt all support this

Backfill strategy for a two-week outage:
```
1. Identify the last successful run: watermark = 2024-01-01 00:00:00
2. Fix the pipeline bug
3. Trigger backfill runs: 2024-01-01 through 2024-01-15 (14 runs)
4. Each run is idempotent: extracting 2024-01-01's data and loading it produces the same result whether run today or two weeks ago
5. After all backfill runs complete, verify: row counts in the warehouse should match row counts in Postgres for each day
```

### Schema change handling

Sources change schemas. Columns are added, renamed, or change type. Strategies:

**SELECT * into raw**: The raw table always has all columns from the source. When a new column appears, it's automatically included. Downstream staging models must be updated to handle it, but the raw data is not lost. This is the most defensive approach.

**Explicit column list with schema comparison**: Before loading, compare the source schema to the destination schema. If they differ, alter the destination table (add columns) or alert and halt. More controlled but more complex.

**Schemaless JSON backup**: In addition to structured columns, store the entire row as a JSON blob in a `_raw_json` column. If a column is missed, you can always re-derive it from the JSON.

```json
{
  "id": 42019,
  "respondent_id": 98765,
  "survey_id": 4321,
  "status": "complete",
  "updated_at": "2024-01-15T09:12:03Z",
  "_raw_json": {
    "id": 42019,
    "respondent_id": 98765,
    "survey_id": 4321,
    "status": "complete",
    "new_source_column": "value the staging model doesn't know about yet",
    "updated_at": "2024-01-15T09:12:03Z"
  }
}
```

### Connection pool management and source protection

Batch extraction jobs must not harm the production database:

- **Run off-peak**: schedule extraction at 2–6 AM UTC when production traffic is lowest
- **Use a read replica** for extraction: the replica can be hammered without affecting writes
- **Limit concurrency**: don't run 20 parallel extraction queries on the source database simultaneously
- **Set statement timeouts**: if the extraction query runs for more than 30 minutes, kill it and alert
- **Use `LIMIT` and batching**: break large extractions into 100K-row chunks rather than one giant query

---

## The Workflow

**Step 1: Characterize the source.**

- Row count and growth rate (1M rows, +50K/day)
- Change tracking: does the table have `updated_at`? Is it reliable? Is it indexed?
- Unique key: what identifies a unique row? (Natural key for MERGE operations)
- PII: which columns contain personal data?
- Source load impact: does reading this table hurt production?

**Step 2: Choose an extraction strategy.**

| Volume | Has `updated_at`? | Records updated? | Strategy |
|--------|-------------------|------------------|---------|
| Small (<1M) | Any | Any | Full refresh |
| Medium (1M–50M) | Yes, indexed | No | Incremental append + dedup |
| Medium (1M–50M) | Yes, indexed | Yes | Incremental upsert |
| Large (50M+) | Yes, indexed | No | Partitioned incremental append |
| Large (50M+) | Yes, indexed | Yes | Partitioned incremental upsert |
| Any | No | Any | Full refresh or CDC |

**Step 3: Build the extraction script.**

Python with psycopg2 or SQLAlchemy for Postgres. Key concerns:
- Stream rows rather than loading all into memory: use server-side cursors for large result sets
- Write to the warehouse in batches (10K–100K rows at a time)
- Record the watermark only after a successful load

**Step 4: Build the loading step.**

Write to the raw table in the warehouse. For append: use INSERT or streaming insert. For upsert: use MERGE. Always record `_loaded_at = CURRENT_TIMESTAMP()`.

**Step 5: Add retry logic and alerting.**

The orchestrator (Airflow, Prefect) handles retries. Configure: max retries = 3, retry delay = 5 minutes, alert on failure after all retries are exhausted.

**Step 6: Validate after load.**

After each run, assert:
- Row count in raw table ≥ expected minimum
- Max `updated_at` in raw table matches new watermark
- No unexpected NULLs in key columns

---

## Produce the Artifact

You have a Postgres table:
```sql
CREATE TABLE completions (
    id              BIGSERIAL PRIMARY KEY,
    respondent_id   BIGINT NOT NULL,
    survey_id       BIGINT NOT NULL,
    started_at      TIMESTAMP WITH TIME ZONE NOT NULL,
    completed_at    TIMESTAMP WITH TIME ZONE,
    duration_seconds INTEGER,
    device_type     VARCHAR(20),
    ip_country      VARCHAR(2),
    status          VARCHAR(20) NOT NULL DEFAULT 'complete',
    updated_at      TIMESTAMP WITH TIME ZONE NOT NULL DEFAULT NOW()
);
-- 50 million rows, +100K/day, status is updated after quality checks pass
```

Deliver:
1. **Extraction script** (pseudocode or Python): partitioned by day, incremental from watermark, streaming rows to avoid memory exhaustion
2. **Load step**: MERGE SQL (or equivalent) for the raw table in BigQuery/Snowflake
3. **Deduplication model**: SQL that keeps only the latest version of each `id` in staging
4. **Backfill plan**: the pipeline was down from 2024-01-01 to 2024-01-14. How do you re-run those 14 days without corrupting existing data?
5. **One validation assertion** that runs after each load

---

## Pitfalls

**Pitfall 1: Recording the watermark before the load succeeds.**

If you save `new_watermark = max(updated_at)` before writing to the warehouse, and the load then fails, the next run starts from the wrong watermark and skips all rows in between. Always record the watermark atomically with or after a successful load.

---

**Pitfall 2: Off-by-one on watermark boundaries.**

Using `WHERE updated_at > %(wm)s` vs. `WHERE updated_at >= %(wm)s`. If you use `>`, you may miss rows whose `updated_at` equals the watermark exactly. If you use `>=`, you re-extract and re-load the last few rows of the previous run. Use `>=` and deduplicate; that's safer than missing data.

---

**Pitfall 3: Assuming `updated_at` is reliable.**

Some applications update rows without updating the `updated_at` column (direct SQL patches, ORM bugs, bulk imports). If this happens, your incremental pipeline silently misses those rows. Periodically run a full-refresh reconciliation (monthly) to catch drift.

---

**Pitfall 4: Not batching large extractions.**

A single `SELECT *` that returns 5 million rows consumes gigabytes of application memory and holds a read lock or long transaction on Postgres. Use server-side cursors (psycopg2's `named_cursor`) and fetch 10K rows at a time.

---

**Pitfall 5: Letting backfill run serially over a month of data.**

If each daily extraction takes 5 minutes, backfilling 30 days takes 2.5 hours serially. Run backfill days in parallel (most orchestrators support this) — but limit concurrency to avoid overwhelming the source database.

---

## Terms Used

- **Full refresh**: Truncate and reload the entire destination table on every run.
- **Incremental append**: Extract only new rows (by watermark), append to destination, deduplicate in staging.
- **Incremental upsert**: Extract new and updated rows, merge into destination by primary key.
- **Watermark**: The maximum `updated_at` (or equivalent) from the last successful run; marks the starting point for the next extraction.
- **Idempotency**: The property that running the pipeline twice with the same inputs produces the same output as running it once.
- **Backfill**: Re-running the pipeline for past date ranges, typically after an outage or a bug fix.
- **Server-side cursor**: A database cursor that streams rows from the server rather than loading them all into client memory at once.
- **MERGE / UPSERT**: A SQL operation that inserts new rows and updates existing rows in a single statement, keyed by a unique identifier.

---

## Going Deeper

**Read:** Airbyte's documentation on "Incremental Sync" — even if you don't use Airbyte, the documentation explains watermark patterns, cursor fields, and deduplication clearly.

**Practice:** Build a real incremental extractor for a Postgres table using psycopg2's server-side cursor. Deliberately break the network halfway through and verify the retry recovers correctly with no duplicates.

**Bridge to L05 — Streaming & Real-Time Pipelines:**

Batch pipelines run on a schedule — nightly, hourly — so the warehouse is always slightly stale. For most analytical questions, that's fine. But some questions require freshness measured in seconds or minutes: is the current panel filling correctly? Is this respondent qualifying in real time? These require streaming pipelines. L05 covers how streaming architectures work, why they're harder than batch, and when they're actually worth the complexity.
