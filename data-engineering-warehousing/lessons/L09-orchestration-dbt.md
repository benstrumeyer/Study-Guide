# L09 — Orchestration, dbt-Style Transforms & Idempotent Reprocessing

> **The operational backbone**: orchestration turns a collection of scripts into a managed, monitored, recoverable system — and idempotency is the property that makes reprocessing historical data safe.

**Tier:** Intermediate · **Lesson handle:** Convert a hand-written ETL script into a dbt model with tests; wire it into an Airflow DAG with retry logic; demonstrate that it can be backfilled for 30 days without duplicates.

---

## Intuition

You have five pipeline scripts: extract_completions.py, extract_respondents.py, build_staging.sql, build_mart.sql, and generate_client_report.py. They run as cron jobs. You come in Monday morning and find that Wednesday's mart was built before Wednesday's staging was finished, producing a mart with 40% fewer rows than it should have. Two scripts ran in parallel that shouldn't have. The cron jobs have no dependency management.

You also realize a bug in `build_staging.sql` was silently corrupting completion counts for the past three weeks. You fix the bug but now need to re-derive the last 21 days of staging and mart data. You re-run the scripts manually for each day. Halfway through, one run produces duplicates because the script wasn't designed to be re-run safely.

Orchestration solves the first problem. Idempotency solves the second. Both are necessary to run a production data pipeline.

---

## What's Actually Happening

### What an orchestrator does

An orchestrator (Airflow, Prefect, Dagster, dbt Cloud) does four things:

1. **Schedules**: runs your pipeline on a cadence (daily at 3 AM UTC)
2. **Sequences**: enforces dependency order (don't run mart until staging succeeds)
3. **Retries**: re-runs failed tasks automatically (up to N times, with configurable delay)
4. **Observes**: provides a UI and logs showing what ran, what failed, how long it took, and why it failed

Without an orchestrator, these four properties require ad-hoc solutions (sleep commands, `set -e` in bash scripts, custom retry loops) that fail in unexpected ways.

### Airflow DAG structure

Airflow is the most widely used orchestrator. A DAG (Directed Acyclic Graph) in Airflow defines:
- A set of tasks
- Dependencies between tasks
- A schedule
- Retry and timeout configuration

```python
# dags/completions_pipeline.py
from airflow import DAG
from airflow.operators.python import PythonOperator
from airflow.operators.bash import BashOperator
from datetime import datetime, timedelta

default_args = {
    'owner': 'data-team',
    'retries': 3,
    'retry_delay': timedelta(minutes=5),
    'email_on_failure': True,
    'email': ['data-alerts@yourcompany.com'],
}

with DAG(
    dag_id='completions_pipeline',
    default_args=default_args,
    schedule_interval='0 3 * * *',  # 3 AM UTC daily
    start_date=datetime(2024, 1, 1),
    catchup=True,  # backfill past runs
    max_active_runs=3,  # allow up to 3 parallel backfill runs
) as dag:

    extract_completions = PythonOperator(
        task_id='extract_completions',
        python_callable=extract_completions_fn,
        op_kwargs={'ds': '{{ ds }}'},  # Airflow passes execution date
    )

    extract_respondents = PythonOperator(
        task_id='extract_respondents',
        python_callable=extract_respondents_fn,
        op_kwargs={'ds': '{{ ds }}'},
    )

    run_dbt = BashOperator(
        task_id='run_dbt',
        bash_command='dbt run --vars "{execution_date: {{ ds }}}" --target prod',
    )

    run_dbt_tests = BashOperator(
        task_id='run_dbt_tests',
        bash_command='dbt test --target prod',
    )

    quality_gate = PythonOperator(
        task_id='quality_gate',
        python_callable=run_quality_assertions,
        op_kwargs={'ds': '{{ ds }}'},
    )

    [extract_completions, extract_respondents] >> run_dbt >> run_dbt_tests >> quality_gate
```

Key concepts:
- `{{ ds }}`: the execution date (the date the DAG is "logically" running for, not today's date). This is what enables backfill.
- `catchup=True`: when the DAG is activated for the first time or after a pause, Airflow creates runs for all past execution dates back to `start_date`. This is the backfill mechanism.
- `max_active_runs=3`: limits how many backfill runs execute in parallel, preventing source database overload.

### dbt model types and materialization strategies

dbt supports several materialization types:

**`view`**: The model is a SQL view in the warehouse. No data is stored; the query runs every time the view is queried. Good for staging models where freshness matters more than speed.

**`table`**: The model is a physical table, rebuilt completely on every `dbt run`. The table is replaced atomically: dbt builds into a staging table, then swaps it with the target. Queries against the model never see partial results.

**`incremental`**: The model is a physical table that is updated incrementally — only new or changed rows are processed on each run. The first run builds the full table; subsequent runs process only the incremental window.

```sql
-- models/marts/fact_completions.sql
{{ config(
    materialized='incremental',
    unique_key='completion_id',
    partition_by={
        'field': 'survey_date',
        'data_type': 'date'
    },
    cluster_by=['panel_id', 'country'],
    incremental_strategy='merge'
) }}

SELECT
    c.completion_id,
    c.survey_date,
    c.respondent_id,
    c.panel_id,
    r.country,
    r.age_bucket,
    c.duration_seconds
FROM {{ ref('stg_completions') }} c
JOIN {{ ref('dim_respondent') }} r ON c.respondent_id = r.respondent_id

{% if is_incremental() %}
  -- On incremental runs, only process yesterday's and today's data
  -- Include yesterday to catch late-arriving records
  WHERE c.survey_date >= CURRENT_DATE - 2
{% endif %}
```

On the first run (`dbt run --full-refresh`): processes all data, builds the full table.
On subsequent runs: the `{% if is_incremental() %}` block activates, limiting the query to recent rows. The `unique_key='completion_id'` tells dbt to MERGE (upsert) results — update existing rows and insert new ones.

**`ephemeral`**: The model is a CTE (Common Table Expression), inlined into any model that references it. No physical materialization. Good for reusable transformation logic that doesn't need to be queried directly.

```sql
-- models/staging/base_completions.sql
{{ config(materialized='ephemeral') }}

SELECT id AS completion_id, respondent_id, survey_id, completed_at
FROM {{ source('raw', 'completions') }}
WHERE completed_at IS NOT NULL
```
Any model that does `{{ ref('base_completions') }}` gets this query inlined as a CTE — `base_completions` itself is never created as a table or view.

### The idempotency requirement

**Idempotency**: running the pipeline (or any single step) twice with the same input parameters produces the same output as running it once.

Idempotency is the property that makes reprocessing safe. Without it:
- Retrying a failed step duplicates rows
- Backfilling a historical period corrupts existing correct data
- A bug fix requires manually cleaning up corrupted output before re-running

**Strategies for idempotency:**

*Full-refresh models*: automatically idempotent. The table is truncated and rebuilt; running twice is the same as running once.

*Incremental models with `unique_key`*: idempotent via MERGE. Running the same day's increment twice merges the same rows twice — result is unchanged.

*Partitioned replace*: for very large incremental models, replace the whole partition rather than merging row by row:
```sql
{{ config(
    materialized='incremental',
    partition_by={'field': 'survey_date', 'data_type': 'date'},
    incremental_strategy='insert_overwrite'  -- BigQuery: replaces the whole partition
) }}

SELECT ...
WHERE survey_date = '{{ var("execution_date") }}'
```
Running this for 2024-01-15 twice replaces the 2024-01-15 partition with the same data both times. Idempotent, fast, and simple — but requires that the partition be fully re-derived (no historical dependencies within the model).

### Backfilling 21 days after a bug fix

Scenario: a bug in `stg_completions` caused completion duration to be reported as 0 for 21 days. You've fixed the bug. You need to re-derive the last 21 days of staging and mart data.

In Airflow with a `catchup=True` DAG and idempotent models:

```bash
# Clear the last 21 days of DAG runs (marks them as "to be re-run")
airflow dags backfill \
  --start-date 2024-01-01 \
  --end-date 2024-01-21 \
  completions_pipeline
```

Airflow re-runs each day's DAG in order. Each run:
1. Extracts that day's completions from Postgres (idempotent: loads to raw; dedup removes any duplicates from the first run)
2. Runs `dbt run` for that day (idempotent: incremental model with MERGE or partition replace)
3. Runs tests (verifies the fix worked)

Because every step is idempotent, re-running for days that were previously run correctly does not corrupt them.

### Handling the late-data problem in incremental models

Incremental models that only process "today's" data miss records that arrive late. A completion that happened on January 14 but arrived in the pipeline on January 16 would be missed if the January 14 run has already completed.

Solution: extend the lookback window:
```sql
{% if is_incremental() %}
  -- Process the last 3 days, not just today
  -- This catches late arrivals at the cost of re-processing 3x the data
  WHERE survey_date >= CURRENT_DATE - 3
{% endif %}
```

This works because the model is idempotent: re-processing January 14 and 15 on January 16's run doesn't duplicate them (the MERGE key handles deduplication).

---

## The Workflow

**Step 1: Convert each script to a dbt model.**

For each SQL transformation script, create a dbt model. Choose the materialization:
- Small, volatile lookup tables: `view`
- Large, frequently queried mart tables: `table` (if full daily rebuild is fast) or `incremental` (if >30 minutes to rebuild)
- Reusable CTEs: `ephemeral`

**Step 2: Add tests to every model.**

Not_null on primary keys, unique on surrogate keys, relationships tests on all FKs. Add at least one business logic test per mart table.

**Step 3: Build the Airflow DAG.**

One task per extraction source, one task for `dbt run`, one for `dbt test`, one quality gate. Define explicit dependencies with `>>`. Set retry counts and email alerts.

**Step 4: Set `catchup=True` and parameterize by `ds`.**

Every task must use `{{ ds }}` (the logical execution date) rather than `CURRENT_DATE` wherever it matters. This is what enables backfill.

**Step 5: Verify idempotency.**

Manually trigger the DAG twice for the same date and confirm: row counts are identical, no duplicates, no errors.

**Step 6: Test the backfill.**

Pause the DAG, let it miss 3 days, resume it. Confirm that Airflow automatically runs the missing days and produces correct results.

---

## Produce the Artifact

1. **dbt model**: write the SQL for `fact_completions` as an incremental dbt model in BigQuery. Include: `config()` block with materialization, partition_by, cluster_by, and unique_key; the SELECT statement joining `stg_completions`, `dim_respondent`, and `dim_date`; the `{% if is_incremental() %}` block with a 3-day lookback window.

2. **Tests**: write the `schema.yml` file that defines at least 4 tests for `fact_completions` (not_null on 2 columns, unique on 1, relationships on 1).

3. **Airflow DAG**: write the DAG definition with at least 4 tasks in the correct dependency order. Include retry configuration and email alerting.

4. **Backfill plan**: the `stg_completions` model had a bug from 2024-01-01 to 2024-01-21 that set `duration_seconds` to 0. Describe the exact steps to backfill: which Airflow command to run, what happens at each layer (raw, staging, mart), and how you verify the fix is complete.

---

## Pitfalls

**Pitfall 1: Using `CURRENT_DATE` instead of `{{ ds }}` in extraction queries.**

If your extraction query says `WHERE updated_at > CURRENT_DATE - 1`, running it during a backfill for January 1 will extract yesterday's data (from the backfill run date), not January 1's data. Every date reference in a pipeline that supports backfill must use the execution date parameter.

---

**Pitfall 2: Incremental models with no lookback window.**

An incremental model that only processes `WHERE survey_date = '{{ ds }}'` will miss late-arriving records. A 3-day lookback (idempotent via MERGE) is the standard defensive pattern.

---

**Pitfall 3: `catchup=False` when you need backfill.**

Airflow DAGs with `catchup=False` skip past execution dates when the DAG is unpaused after a failure or code deployment. This silently skips pipeline runs for the missed period. Use `catchup=True` for all production pipelines and manage concurrency with `max_active_runs`.

---

**Pitfall 4: dbt incremental model not covered by tests.**

Full-refresh models are always correct because they rebuild from scratch. Incremental models can accumulate subtle bugs (duplicate keys, missed late data, stale partition data) that tests catch. Run `dbt test` after every incremental run, not just after full refreshes.

---

**Pitfall 5: No alert when the pipeline is consistently slow but not failing.**

A pipeline that takes 20 minutes to run is healthy. The same pipeline that takes 3 hours is a sign of a problem (growing table, query regression, resource contention) — but if it still succeeds, no failure alert fires. Add SLO monitoring: alert if the pipeline hasn't completed within 2x its historical average duration.

---

## Terms Used

- **Orchestrator**: A system that schedules, sequences, retries, and monitors pipeline tasks.
- **DAG**: Directed Acyclic Graph — the dependency structure of a pipeline's tasks.
- **Execution date** (`ds` in Airflow): The logical date a pipeline run is "for," which may be different from the date the run actually executes (during backfill).
- **Catchup**: Airflow's feature for automatically running DAGs for past execution dates when they were missed.
- **dbt `incremental` materialization**: A dbt model type that processes only new/changed rows on each run, using MERGE or partition replace to update the target table.
- **`is_incremental()`**: A dbt Jinja macro that returns `True` when the model is being run incrementally (not as a full refresh), enabling conditional WHERE clauses.
- **Full refresh** (dbt): Running `dbt run --full-refresh` forces all incremental models to rebuild completely, as if for the first time.
- **Lookback window**: An extended date range in an incremental model (e.g., last 3 days instead of today only) to catch late-arriving records while maintaining idempotency via MERGE.

---

## Going Deeper

**Read:** The dbt documentation on "Incremental Models" — especially the section on `incremental_strategy` options (merge, delete+insert, insert_overwrite) and how to choose between them.

**Read:** Airflow's "Concepts" documentation on DAGs, execution dates, and catchup — understanding the execution date model is essential for building backfill-capable pipelines.

**Practice:** Deploy a dbt project with one incremental model and one Airflow DAG. Pause the DAG for 3 days, then resume it and watch Airflow backfill. Verify no duplicates in the incremental model.

**Bridge to L10 — Delivering the Client Report:**

The pipeline is running, the warehouse is fresh, the tests are green. L10 closes the loop: the client report is the product the entire system exists to produce. Designing it as a product — with SLAs, semantic versioning, a migration process, and a delivery mechanism — is where data engineering skill meets product engineering discipline.
