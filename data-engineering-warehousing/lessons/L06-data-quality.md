# L06 — Data Quality, Validation & Testing

> **The pipeline is responsible for the data it produces**: quality failures that reach clients are engineering failures — build assertions, tests, and gates that catch them first.

**Tier:** Novice · **Lesson handle:** Write five data quality assertions for a completions mart and define a quality gate that blocks promotion to the analyst-facing layer when they fail.

---

## Intuition

A client emails on Thursday morning: "Your report shows 12,000 completions for panel X last month but our internal tracking says 9,800. Which number is right?" You don't know. You look in the warehouse and find 12,000. You look in the Postgres source and find 9,800. Somewhere between Postgres and the client's report, 2,200 rows appeared that shouldn't exist — maybe a deduplication bug, maybe a pipeline ran twice, maybe a test respondent who wasn't supposed to be included. The data was wrong for weeks and nobody noticed.

Data quality failures are invisible until they're visible to clients. The solution is to make the pipeline the first consumer of its own data: run assertions after every load, compare row counts to expectations, check for nulls in required columns, verify business logic constraints. When an assertion fails, the job fails loudly — not silently. The mart layer never receives corrupted data. Clients never see wrong numbers.

---

## What's Actually Happening

### The taxonomy of data quality tests

**Schema tests** ("is the structure correct?"):
- Column exists
- Column has expected data type
- Column is not null
- Column values are unique
- Column values are in an expected set (`device_type IN ('mobile', 'desktop', 'tablet')`)

dbt handles these natively:
```yaml
# models/marts/schema.yml
models:
  - name: fact_completions
    columns:
      - name: completion_id
        tests:
          - not_null
          - unique
      - name: device_type
        tests:
          - not_null
          - accepted_values:
              values: ['mobile', 'desktop', 'tablet', 'other']
      - name: respondent_id
        tests:
          - not_null
          - relationships:
              to: ref('dim_respondent')
              field: respondent_id
```

**Distribution tests** ("does the data look right?"):
- Row count is in expected range (between 80% and 120% of yesterday's count)
- Column's null rate didn't increase by more than 5 percentage points
- Numeric column's mean/median/max are in expected bounds
- No column suddenly became all-NULL (suggests a schema change in the source)

```sql
-- Custom dbt test: row count not more than 20% different from yesterday
SELECT
    COUNT(*) AS today_count,
    prev.yesterday_count,
    ABS(COUNT(*) - prev.yesterday_count) * 1.0 / prev.yesterday_count AS pct_change
FROM {{ ref('fact_completions') }}
CROSS JOIN (
    SELECT COUNT(*) AS yesterday_count
    FROM {{ ref('fact_completions') }}
    WHERE DATE(completed_at) = CURRENT_DATE - 1
) prev
WHERE DATE(completed_at) = CURRENT_DATE
HAVING pct_change > 0.20  -- fail if more than 20% change
```

**Business logic tests** ("does the data obey domain constraints?"):
- Completion rate (completions / starts) is between 0% and 100%
- `completed_at >= started_at` for every row (you can't finish before you start)
- `duration_seconds > 0` for all completions
- All completions in `fact_completions` have a corresponding start in `fact_survey_starts`
- Revenue is never negative
- Panel quotas are never exceeded by more than a configured tolerance

These are domain-specific and must be written by someone who understands the business. They are the most valuable tests and the least likely to be written without deliberate effort.

```sql
-- Custom dbt test: completed_at must be after started_at
SELECT completion_id
FROM {{ ref('fact_completions') }}
WHERE completed_at < started_at  -- any rows returned = test fails
```

**Freshness tests** ("is the data recent?"):
- The max `updated_at` in the source table is less than 24 hours old
- The most recent row in the mart was loaded less than 2 hours ago
- The staging table row count for today is non-zero (the pipeline ran today)

dbt has native freshness checks for sources:
```yaml
# models/staging/sources.yml
sources:
  - name: raw
    tables:
      - name: completions
        freshness:
          warn_after: {count: 12, period: hour}
          error_after: {count: 24, period: hour}
        loaded_at_field: _loaded_at
```

**Referential integrity tests** ("do all foreign keys resolve?"):
- Every `respondent_id` in `fact_completions` exists in `dim_respondent`
- Every `survey_id` exists in `dim_survey`
- Every `date_id` exists in `dim_date`

A broken FK means a completion record has no associated respondent context — GROUP BY country returns NULL for those rows. This is a pipeline join failure, and it should be caught before it reaches the mart.

### The quality gate pattern

A quality gate blocks data from being promoted to the next layer until tests pass. In dbt, this is built in: `dbt test` runs after `dbt run`, and if tests fail, the pipeline fails loudly.

For a more explicit gate:

```python
# In Airflow DAG
def quality_gate(**context):
    failures = run_quality_tests(table='fact_completions', date=context['ds'])
    if failures:
        alert_slack(f"Quality gate failed: {failures}")
        raise AirflowException(f"Quality tests failed: {failures}")

extract = PythonOperator(task_id='extract', ...)
load_staging = PythonOperator(task_id='load_staging', ...)
quality_gate = PythonOperator(task_id='quality_gate', python_callable=quality_gate)
build_mart = PythonOperator(task_id='build_mart', ...)

extract >> load_staging >> quality_gate >> build_mart
```

If `quality_gate` raises an exception, `build_mart` never runs. The mart is stale but not corrupted. Analysts get a freshness error, not a wrong number.

### Quality metrics over time: the quality dashboard

Assertion failures are binary (pass/fail), but data quality is gradual. A table's null rate may creep up 0.1% per week — each day's test passes, but over a month the null rate has drifted 3%. You won't catch this with binary tests.

Track quality metrics over time:
- Null rate per column, per day
- Row count per day
- Max/min/mean for numeric columns, per day
- % of foreign keys that resolve, per day
- Freshness lag (hours since last load), per day

Store these metrics in a `data_quality_metrics` table and build a dashboard. Anomalies that don't trigger binary test thresholds show up as trend lines that drift.

```sql
CREATE TABLE operations.data_quality_metrics (
    metric_date       DATE NOT NULL,
    table_name        VARCHAR(100) NOT NULL,
    column_name       VARCHAR(100),
    row_count         INTEGER,
    null_rate         NUMERIC(5,4),
    fk_resolve_rate   NUMERIC(5,4),
    freshness_hours   NUMERIC(6,2),
    PRIMARY KEY (metric_date, table_name, column_name)
);
```

### The silent corruption taxonomy

The hardest quality failures to catch are ones where the pipeline succeeds and the tests pass but the data is still wrong:

**Duplicate rows from retried loads**: the extraction ran twice, both runs succeeded, tests check for uniqueness in staging (where dedup runs) but not in raw (where duplicates live). The staging dedup logic removes them — but if the dedup logic has a bug, they survive.

**Schema change silently nullifying a column**: the source changes a column name from `ip_country` to `country_code`. Your extraction does `SELECT *` so the new column loads correctly, but your staging model references `ip_country` — now NULL in staging because the column no longer exists in raw. The not_null test catches this if `ip_country` has a not_null test; if it doesn't, the column silently becomes NULL for all new rows.

**Test respondents included in production data**: the source system includes test respondents (used by QA) whose responses shouldn't be in the analytical data. If the filter `WHERE is_test_respondent = FALSE` is applied in the staging model but the source system introduces a new test respondent field that isn't mapped, those rows flow through.

**Late schema changes in the source**: the source system's ORM model is updated but the database migration runs 2 hours later. During those 2 hours, your pipeline extracts data in the old schema shape. The raw table has a mix of old and new shapes, and downstream models may break or produce incorrect results.

---

## The Workflow

**Step 1: Write schema tests for every table at the mart layer.**

At minimum: not_null on all key columns, unique on the primary key, accepted_values on enum columns, relationships tests on all FKs.

**Step 2: Write distribution tests for row counts.**

After each pipeline run, assert that today's row count is within 20% of yesterday's. Adjust the tolerance based on the volatility of the source (a weekend/weekday pattern may produce 40% variance).

**Step 3: Write at least three business logic tests per mart.**

Read the business requirements for the mart. What constraints should always be true? Write a SQL test that returns rows when the constraint is violated (dbt convention: test fails if any rows are returned).

**Step 4: Add freshness tests to all sources.**

For each source table, configure the maximum acceptable lag. Alert (not fail) at 12 hours; fail at 24 hours.

**Step 5: Wire tests into the pipeline DAG as a quality gate.**

Ensure the mart build step depends on the quality gate step. The pipeline log should clearly show which test failed and on which table.

**Step 6: Build a quality metrics table.**

After each pipeline run, INSERT quality metrics (row counts, null rates, freshness lag) into a quality metrics table. Build a simple dashboard on top of it.

---

## Produce the Artifact

You've just loaded today's batch of survey completions into `staging.stg_completions`. Before promoting to `marts.fact_completions`, you run a quality gate.

Write five tests:
1. **Uniqueness test**: SQL that returns rows where `completion_id` appears more than once
2. **Freshness test**: SQL that fails if no rows in staging have `_loaded_at > CURRENT_DATE`
3. **Business logic test**: SQL that returns rows where `completed_at < started_at`
4. **Distribution test**: SQL that fails if today's row count is more than 30% different from yesterday's
5. **Referential integrity test**: SQL that returns completion rows whose `respondent_id` doesn't exist in `dim_respondent`

For each test, describe: what failure looks like (the query returns rows), what the likely root cause is, and what action you'd take.

---

## Pitfalls

**Pitfall 1: Writing tests after seeing a production failure.**

Tests are most valuable before a failure, not after. Write tests for the constraints that *should* be true, based on domain knowledge, before you've ever seen them violated. If you write tests reactively ("I'll add a test for that once it breaks"), you're just adding detectors after the alarm has already been triggered.

---

**Pitfall 2: False-positive thresholds that are never tuned.**

A row-count test that fires if row count changes by more than 5% will fire every Monday morning (weekend respondent behavior differs from weekday), producing alert fatigue. Tune thresholds based on real variance. Better: use day-of-week comparison (compare today to the same day last week) rather than day-over-day.

---

**Pitfall 3: Testing at the mart but not at staging.**

If a null propagates from raw to staging to mart, a test at the mart layer catches it — but the damage is already three layers deep and harder to debug. Add not_null tests at the staging layer too. The earlier you catch a quality failure in the pipeline, the easier it is to diagnose.

---

**Pitfall 4: No alerting on test failures.**

Tests that fail silently (the pipeline fails but no one is notified) are useless. Every test failure should produce a notification: Slack alert, PagerDuty trigger, email. The notification should include: which test failed, on which table, on which pipeline run, and a link to the test query so the on-call engineer can immediately investigate.

---

**Pitfall 5: "The tests always fail so we disabled them."**

Tests that are tuned too tightly (false positives every run) get disabled. Once disabled, they never get re-enabled. Flaky tests erode trust in the whole test suite. Tune tests to fail only when something is actually wrong; accept that some anomalies require human judgment and aren't testable with simple SQL assertions.

---

## Terms Used

- **Schema test**: Asserts structural properties of a column (not_null, unique, accepted_values, relationship).
- **Distribution test**: Asserts that data volume and value distributions are within expected bounds.
- **Business logic test**: Asserts domain-specific constraints that should always be true in the data.
- **Freshness test**: Asserts that data was loaded recently enough to meet SLA requirements.
- **Quality gate**: A pipeline step that runs tests and blocks downstream processing if tests fail.
- **dbt test**: A SQL macro that returns rows when a constraint is violated; dbt marks the test as failed if any rows are returned.
- **Alert fatigue**: The state in which so many alerts fire that on-call engineers start ignoring them; usually caused by false positives.
- **Silent corruption**: Data that is incorrect but passes all tests and produces no pipeline errors.

---

## Going Deeper

**Read:** dbt's "Testing" documentation — covers built-in tests (not_null, unique, accepted_values, relationships), singular tests (custom SQL), and generic test macros.

**Explore:** Great Expectations (the Python library) — a more comprehensive data quality framework that adds profiling (automatically suggesting tests based on the data's distribution) and a "data docs" UI.

**Practice:** Add five tests to an existing dbt project and run `dbt test`. Intentionally break one test by inserting a null into a staging table and watch the gate fail.

**Bridge to L07 — Data Lineage, Cataloging & Governance:**

Tests tell you when something is wrong. Lineage tells you *why* — which upstream table, which pipeline step, which source system change caused the failure. L07 covers how to build and use column-level lineage, how to make a data catalog that non-engineers can use, and how to treat PII governance as an engineering concern rather than a compliance checkbox.
