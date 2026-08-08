# L10 — Delivering the Client Report: Analytics as a Product

> **The pipeline exists to produce this**: the client report is the downstream artifact of every engineering decision in this guide — treat it as a product with users, SLAs, versioning, and a migration process.

**Tier:** Expert · **Lesson handle:** Design the delivery system for a weekly panel completion report: schema, SLA, version migration process, and the client communication for a breaking change.

---

## Intuition

Every decision in this guide — the OLTP/OLAP split, the ELT architecture, the star schema, the batch pipeline, the quality tests, the warehouse optimization — exists to serve one downstream artifact: the thing the client actually receives. At a research or panel company, that artifact is typically a report: a PDF, an Excel file, a CSV delivery, an API response, or a dashboard. This is the product.

A founding engineer who treats the client report as "just an export query" has built the wrong thing. The client has depended on the report every Monday morning for six months. They've built internal processes around it. When the column order changes, their downstream script breaks. When the metric definition changes without notice, their YoY comparison is wrong. When the delivery is two hours late, they're sending angry emails before the work day starts in New York.

This lesson is about closing the loop between data engineering and the client — treating the report as a product with users, SLAs, semantic contracts, and a release process.

---

## What's Actually Happening

### The report as a contract

A client report is a contract. The client has agreed (implicitly or explicitly) that:
- Specific metrics will be present and named consistently
- The methodology for computing those metrics is stable
- The report will be delivered by a specific time
- Breaking changes will be communicated in advance

When any of these commitments is violated — a column is renamed, a metric definition changes, a delivery is late, a quality error produces wrong numbers — the client's trust is damaged. Rebuilding trust after a data quality incident requires the same effort as rebuilding trust after a product outage.

The engineering implication: every mart model that feeds a client report must be treated with the same discipline as a public API. Backward compatibility matters. Changes require versioning and migration. Breaking changes require advance communication.

### The semantic layer: defining metrics once

The most common root cause of inconsistent reporting is that "revenue" means different things in different reports, different dashboards, and different conversations. The product manager's Looker dashboard uses one definition; the client report uses a slightly different one; the CEO's weekly summary uses a third. When the numbers differ, no one knows which is correct.

The semantic layer is the engineering solution: define each metric once, in code, and have all consumers derive it from the same definition.

**dbt Metrics** (or a semantic layer tool like Cube.js, Looker LookML, or AtScale) lets you define:
```yaml
# models/metrics.yml
metrics:
  - name: completion_rate
    label: Survey Completion Rate
    model: ref('fact_completions')
    description: >
      The percentage of started survey sessions that resulted in a completion.
      Numerator: rows in fact_completions (completed sessions).
      Denominator: rows in fact_survey_starts (started sessions).
      Excludes test respondents and sessions with quality flags.
    type: ratio
    numerator:
      name: completions
      expr: COUNT(*)
    denominator:
      name: starts
      expr: COUNT(*)
      model: ref('fact_survey_starts')
    dimensions:
      - panel_id
      - country
      - survey_date
```

Now every report, dashboard, and API response derives `completion_rate` from this definition. A change to the definition is made in one place, version-controlled, reviewed, and deployed — and all consumers see the updated number simultaneously.

### Report delivery patterns

**CSV/Excel delivery**: the simplest and most common pattern for research clients. A `dbt run` builds the mart; a Python script queries the mart, formats the output, and emails or SFTP-delivers the file. Clients can open it in Excel and run their own analysis.

```python
# report_delivery.py
def generate_client_report(panel_id: int, report_date: date, client_email: str):
    # Query the mart
    df = warehouse.query("""
        SELECT
            segment_code,
            country,
            DATE_TRUNC(completion_date, WEEK) AS week,
            SUM(completions) AS completions,
            SUM(quota_target) AS quota_target,
            ROUND(100.0 * SUM(completions) / SUM(quota_target), 1) AS pct_of_quota
        FROM marts.rpt_panel_delivery
        WHERE panel_id = %(panel_id)s
          AND completion_date BETWEEN %(start)s AND %(end)s
        GROUP BY 1, 2, 3
        ORDER BY 3, 1, 2
    """, {'panel_id': panel_id, 'start': report_date - timedelta(days=30), 'end': report_date})

    # Format
    excel_path = format_as_excel(df, template='panel_delivery_report_v2.xlsx')

    # Deliver
    send_email(
        to=client_email,
        subject=f'Panel {panel_id} Delivery Report — {report_date}',
        body=REPORT_EMAIL_TEMPLATE,
        attachment=excel_path
    )

    # Log delivery for audit
    log_delivery(panel_id=panel_id, report_date=report_date, delivered_at=datetime.utcnow())
```

**API delivery**: a REST or GraphQL endpoint that serves report data on demand. Appropriate when clients have technical teams who want to pull data programmatically. Cache expensive aggregations in Redis or pre-compute them as materialized mart tables.

**Dashboard delivery**: a BI tool (Looker, Metabase, Tableau) pointed at the mart. Clients self-serve. The data team owns the mart definitions and the BI tool's metric definitions; clients own their own reports within the tool.

### Data SLAs: freshness, completeness, accuracy

A data SLA is a commitment about the quality and timeliness of data that your clients and internal consumers can plan around.

**Freshness SLA**: "The weekly panel completion report will be delivered by Monday 8 AM ET." Engineering implication: the pipeline must complete by 7 AM ET to allow 1 hour for generation and delivery. The Airflow DAG must be scheduled for 3 AM ET and must complete within 4 hours.

**Completeness SLA**: "The report will include all completions from the previous Monday 00:00 UTC through Sunday 23:59 UTC. No completions will be missing unless a source system outage is declared." Engineering implication: the pipeline must handle late-arriving records from the source system (a 3-day lookback window in the incremental model) and the delivery script must verify row counts before sending.

**Accuracy SLA**: "Completion counts will be within 0.5% of the ground truth in the source system, as verified by a reconciliation query run before delivery." Engineering implication: add a reconciliation step that compares the warehouse count to the Postgres count for the report period, and fail delivery if the discrepancy exceeds 0.5%.

### Versioning and breaking changes

A client report schema is a public API. Apply the same versioning discipline:

**Non-breaking changes** (safe to deploy without notice):
- Adding a new column
- Adding a new metric
- Improving data quality (fixing an undercount)
- Adding new rows for a new segment

**Breaking changes** (require advance notice and migration):
- Removing a column
- Renaming a column
- Changing a metric definition that changes the values
- Changing the grain of the report (adding or removing a dimension)
- Changing the delivery schedule

**Migration pattern for a breaking change**:

1. **Communicate 4 weeks in advance**: email the client with the change, the rationale, the new schema, and a comparison of old vs. new values for a sample period.
2. **Run old and new in parallel**: for 2 weeks, deliver both the v1 and v2 report. The client can validate that the new numbers match their expectations.
3. **Cut over**: after validation, stop delivering v1 and switch to v2 only.
4. **Maintain v1 for 4 weeks post-cutover**: in case the client finds issues after the fact.

```mermaid
stateDiagram-v2
    [*] --> v1_only : current definition ships
    v1_only --> parallel_run : breaking change announced,<br/>4 weeks notice given
    parallel_run --> v2_only : client validates v2,<br/>cutover approved
    v2_only --> v1_retired : 4 weeks post-cutover
    v1_retired --> [*]
```
*The report version is in exactly one of these states at any time — the parallel run is the only state where two versions ship simultaneously.*

In dbt, this means maintaining two versions of the mart model during the parallel period:
```
models/marts/rpt_panel_delivery_v1.sql  -- the old definition
models/marts/rpt_panel_delivery_v2.sql  -- the new definition
```

Both are built, tested, and delivered. After cutover, `v1` is deprecated and eventually dropped.

### The delivery audit log

Every client report delivery should be logged:
```sql
CREATE TABLE operations.report_delivery_log (
    delivery_id       BIGSERIAL PRIMARY KEY,
    panel_id          BIGINT NOT NULL,
    report_type       VARCHAR(50) NOT NULL,
    report_version    VARCHAR(10) NOT NULL,  -- 'v2.1'
    report_period_start DATE NOT NULL,
    report_period_end   DATE NOT NULL,
    rows_delivered    INTEGER NOT NULL,
    delivery_method   VARCHAR(20) NOT NULL,  -- 'email', 'sftp', 'api'
    delivered_to      VARCHAR(255) NOT NULL,
    delivered_at      TIMESTAMP WITH TIME ZONE NOT NULL,
    status            VARCHAR(20) NOT NULL,  -- 'success', 'failed', 'skipped'
    error_message     TEXT
);
```

The audit log answers: "did the client receive the report?", "what version did they receive?", and "how many rows were delivered?" It is also the evidence trail for disputes ("you said the completions were 9,800 but we see 10,200 in our system" — you can pull the exact rows that were delivered on that date).

### Reconciliation before delivery

Before delivering any client report, run a reconciliation check:

```python
def pre_delivery_reconciliation(panel_id: int, report_period_start: date, report_period_end: date) -> None:
    # Count in the warehouse mart
    warehouse_count = warehouse.scalar("""
        SELECT COUNT(*)
        FROM marts.fact_completions
        WHERE panel_id = %(panel_id)s
          AND survey_date BETWEEN %(start)s AND %(end)s
    """, {'panel_id': panel_id, 'start': report_period_start, 'end': report_period_end})

    # Count in the source (Postgres)
    source_count = postgres.scalar("""
        SELECT COUNT(*)
        FROM completions c
        JOIN panel_assignments pa ON c.respondent_id = pa.respondent_id
        WHERE pa.panel_id = %(panel_id)s
          AND c.completed_at::date BETWEEN %(start)s AND %(end)s
          AND c.status = 'complete'
          AND NOT c.is_test_respondent
    """, {'panel_id': panel_id, 'start': report_period_start, 'end': report_period_end})

    discrepancy = abs(warehouse_count - source_count) / source_count
    if discrepancy > 0.005:  # more than 0.5% different
        raise ReportQualityException(
            f"Reconciliation failed: warehouse has {warehouse_count} completions, "
            f"source has {source_count} ({discrepancy:.1%} discrepancy). "
            f"Delivery blocked until reconciliation passes."
        )
```

If reconciliation fails, the delivery is blocked and an alert fires. Better to deliver the report one hour late than to deliver wrong numbers.

---

## The Workflow

**Step 1: Define the report schema as a contract.**

Write a versioned schema document: every column, its type, its description, how it's computed, and a sample value. Version it (v2.1) and commit it to the repository alongside the dbt model that produces it.

**Step 2: Build the semantic layer definitions.**

For each metric in the report, define it in the semantic layer (dbt Metrics or equivalent). Ensure the report query derives all metrics from these definitions, not from ad-hoc SQL.

**Step 3: Add the reconciliation check.**

Before the delivery step in the Airflow DAG, add a task that compares warehouse counts to source counts. Set a tolerance (0.5% for completions) and fail the DAG if exceeded.

**Step 4: Wire into the delivery DAG.**

```
dbt run → dbt test → quality_gate → reconciliation → generate_report → deliver → log_delivery
```

Every step must succeed before the next step runs.

**Step 5: Define and communicate SLAs.**

Write a one-paragraph SLA statement for each client report: delivery time, completeness window, accuracy tolerance, and what happens when an SLA is missed (notification process, maximum acceptable delay before manual intervention).

**Step 6: Build a delivery dashboard.**

A simple internal dashboard showing: which reports were delivered on time, which failed, which had reconciliation issues, and which clients haven't received a report in more than N days. This makes SLA adherence visible to the team.

---

## Produce the Artifact

Design the complete delivery system for a weekly panel completion report:

1. **Report schema** (v2.0): list every column in the output file, its type, a one-line description, and how it's computed (e.g., `pct_of_quota = completions / quota_target * 100, rounded to 1 decimal`).

2. **SLA document** (one paragraph per dimension):
   - Freshness: when is the report delivered? What triggers it?
   - Completeness: what date range does it cover? How are late-arriving completions handled?
   - Accuracy: what reconciliation tolerance? What happens if reconciliation fails?

3. **Breaking change migration**: the definition of "completion" is changing from "survey submitted" to "survey submitted AND passed quality checks." This will reduce completion counts by approximately 3–8%.
   - Write the client communication email
   - Describe the parallel-run period (how long, what do you compare?)
   - Write the dbt model change (one model for v1, one for v2)
   - Describe the cutover process

4. **Delivery audit log**: write the SQL to answer: "for panel 12345, how many reports were delivered in January 2024, how many were on time, and what was the average rows-delivered count?"

---

## Pitfalls

**Pitfall 1: Delivering without reconciliation.**

A pipeline bug that produces 5% too many rows goes undetected until the client's analyst notices the number doesn't match their internal tracking. A reconciliation check before delivery catches this. The cost of blocking delivery (one late report) is far lower than the cost of delivering wrong data (client trust, investigation time, potential rebilling).

---

**Pitfall 2: Changing a metric definition without notice.**

Changing how "completion rate" is computed — even to fix an error — without notifying the client produces a discontinuity in their time series. They notice the number changed and assume the current value is wrong, not that the historical values were wrong. Communicate metric definition changes in advance, run old and new in parallel, and be explicit about which historical periods are affected.

---

**Pitfall 3: No version number in the report file name.**

`panel_12345_report.xlsx` delivered Monday, then overwritten with a new version on Wednesday. The client saved the Monday file; they don't know there's a Wednesday file. Always version the filename: `panel_12345_report_v2_2024-01-22.xlsx`.

---

**Pitfall 4: SLA with no alert on miss.**

A report that was supposed to arrive at 8 AM didn't arrive. If no one is alerted, the data team doesn't know. The client emails at 10 AM. By noon, the client is angry and the team is still diagnosing. An SLA timer in the delivery DAG — alert at 8:30 AM if delivery hasn't been logged — catches this in time to manage client expectations proactively.

---

**Pitfall 5: The report grows unboundedly in scope.**

The first client report has 5 columns. Six months later, after 20 small requests, it has 40 columns, three different grain levels mixed in the same tab, and a comment section that's added manually. Reports that grow organically without a product review process become unmaintainable. Treat new columns as feature requests: evaluate the cost, version the schema, and sunset old columns actively.

---

## Terms Used

- **Semantic layer**: A business logic layer that defines metrics once in code and serves them consistently to all downstream consumers.
- **Reconciliation**: A pre-delivery check that compares the warehouse count to the source count, blocking delivery if the discrepancy exceeds a defined tolerance.
- **Delivery SLA**: A commitment about when, how completely, and how accurately the report will be delivered.
- **Breaking change**: A change to the report schema or metric definitions that would cause a client's downstream processing to fail or produce different results.
- **Parallel run period**: Running old and new report versions simultaneously during a migration, allowing the client to validate the new version before cutover.
- **Delivery audit log**: A permanent record of every report delivery: who received what, when, in what version, with how many rows.
- **dbt Metrics**: A semantic layer feature in dbt that lets you define business metrics (completion_rate, revenue) once and query them consistently.
- **Version migration**: A structured process for transitioning clients from one version of a report schema or metric definition to another, with advance notice and a parallel run period.

---

## Going Deeper

**Read:** dbt's "Semantic Layer" documentation (dbt Metrics, dbt 1.6+) — the framework for defining business metrics as code.

**Read:** Netflix's "Data Mesh" blog posts and Airbnb's "Data Quality at Airbnb" post — two of the best treatments of analytics-as-a-product at scale.

**Practice:** Instrument the delivery of any regular report you produce with a delivery audit log. Add a reconciliation check before the delivery. Run it for two weeks. Count how many times the reconciliation check would have caught a quality issue.

---

## Closing: The Guide as a Whole

These ten lessons form a complete path from the foundational architecture (OLTP vs. OLAP, L01) through the data stack mechanics (ELT, dimensional modeling, batch and streaming pipelines), up through operations (quality, lineage, orchestration), and out to the client-facing product (the report).

The through-line is reliability: the data engineering discipline exists to make analytical data trustworthy, fresh, and correctly shaped. Every pattern in this guide — idempotency, quality gates, lineage, partitioning, semantic layer, delivery SLAs — is a mechanism for making the data pipeline a system that other people can depend on.

At a founding-engineer level, the skill is knowing when each pattern is necessary and when it's premature. A 5-table Postgres source with 10,000 rows per day doesn't need a streaming pipeline. A client report delivered to one client doesn't need a formal migration process. But a 50-table source with 10 million rows per day, six clients depending on weekly reports, and two analysts who need to trust the mart layer to build their own analysis — that needs most of what's in this guide.

Start with [L01](./L01-oltp-vs-olap.md) and build the separation. Then add the pipeline (L02, L04). Then shape the data correctly (L03). Then make it trustworthy (L06, L07). Then make it operationally robust (L09). Then add streaming when you genuinely need sub-hour freshness (L05). Warehouse optimization (L08) pays off when the data is large enough to make cost meaningful. And the client report (L10) is the north star that all of it should be aimed at from the beginning.
