# Data Engineering & Warehousing — Concepts Ladder

Data engineering is the work of making data reliable, shaped correctly, and available when someone needs to ask a question. At its core it is three problems stacked: get the data here (ingestion), get it into the right shape (transformation), and make sure it is trustworthy (quality and governance). Each layer depends on the ones below it: a beautifully modeled star schema built on top of unvalidated, undocumented ingestion is a house of cards. The ladder below climbs from the foundational separation of OLTP and OLAP concerns, through the mechanics of pipelines and dimensional modeling, up through quality, orchestration, and governance, to treating analytics as a first-class product with users and SLAs. Read these in order. Each concept exists because the ones above it would collapse without it.

This guide pairs with [Data Modeling](../data-modeling/_index.md) (normalized design and schema evolution), [PostgreSQL](../postgresql/_index.md) (the operational source system), [Query Optimization](../query-optimization/_index.md) (diagnosing warehouse query performance), and [Message Queues](../message-queues/_index.md) (the backbone of streaming pipelines).

---

## Rung 1 — [Beginner] OLTP vs. OLAP

**Cluster: two different shape requirements for the same data**

Every relational database serves one of two fundamentally different workloads. OLTP (Online Transaction Processing) databases are built for operations: thousands of concurrent writes, short transactions, normalized schemas, point lookups by primary key. OLAP (Online Analytical Processing) databases are built for analysis: full-column scans across millions of rows, aggregations, joins across many tables, and complex filters. These two workloads have opposite physical requirements — OLTP needs row-oriented storage so that a full row can be written or fetched in one I/O operation; OLAP needs columnar storage so that a SUM(revenue) query only reads the one column it touches, not every column of every row.

Running analytical queries on your production OLTP database is the foundational mistake. It creates resource contention (your reports slow down writes and vice versa), the schema is normalized in ways that require expensive joins for simple aggregations, and there is no place to put pre-computed aggregates safely. The solution is a separate system — a warehouse — optimized for the analytical workload. This separation is the premise of everything else in this guide.

**Handle:** Sketch the OLTP schema for a survey platform (respondents, surveys, questions, answers, completions). Then sketch what an OLAP-friendly representation of the same data would look like for the question "how many completions per survey, by country, by month?"

---

## Rung 2 — [Beginner] ETL vs. ELT and the Data Pipeline

**Cluster: where transformation happens, and why it matters**

A data pipeline moves data from a source to a destination, and somewhere along the way it reshapes it. The traditional pattern was ETL: Extract from the source, Transform the data (clean it, reshape it, join it) on a dedicated ETL server, then Load the result into the warehouse. The modern pattern is ELT: Extract, Load the raw data directly into the warehouse, then Transform it using the warehouse's own compute. ELT won because cloud warehouses (BigQuery, Snowflake, Redshift) have effectively unlimited compute and SQL is a better transformation language than bespoke ETL code — and because keeping the raw data available means you can re-derive any shape you need without re-extracting.

A pipeline has at minimum an extraction step (pull from the source — a Postgres query, an API call, a file export), a load step (write to the warehouse — typically as a raw or staging table), and a transformation step (SQL models that derive the shape analysts need). The orchestrator schedules and sequences these steps, handles retries on failure, and surfaces failures visibly. Understanding this end-to-end flow — source → raw → staging → mart — is the skeleton every more advanced concept attaches to.

**Handle:** Write a pseudocode pipeline (or real Python) that extracts the last 24 hours of survey completions from Postgres, writes them as CSV to cloud storage, and loads them into a warehouse staging table. Describe how you'd handle a network failure mid-extract.

---

## Rung 3 — [Novice] Dimensional Modeling

**Cluster: facts and dimensions as the analytics lingua franca**

Dimensional modeling (introduced by Ralph Kimball) is the dominant paradigm for organizing warehouse data for analytics. The core idea: separate observations (facts) from context (dimensions). A fact table records something that happened — a survey completion, a panel response, a transaction — with a timestamp, foreign keys to all relevant dimensions, and numeric measures (count, revenue, score). A dimension table describes entities — a respondent has a country, age bucket, gender; a panel has a client, a vertical, a target quota. An analyst query joins fact to dimensions and aggregates: "sum of completions by country by month" is `fact_completions JOIN dim_respondent JOIN dim_date GROUP BY country, month`.

The canonical arrangement is the star schema: one large fact table in the center with foreign keys pointing outward to denormalized dimension tables. The snowflake schema normalizes dimensions further (country → region → market), which saves storage but adds joins. For most analytical workloads the star schema wins on query simplicity and performance. Dimensional modeling is the reason warehouse schemas look so different from OLTP schemas — the deliberate denormalization that a relational purist would reject is what makes analytical queries fast and intuitive.

**Handle:** Design a star schema for the question "which panel segments drive the highest completion rate across surveys, by quarter?" Name all fact and dimension tables and their key columns.

---

## Rung 4 — [Novice] Batch Ingestion Patterns

**Cluster: reliably moving data on a schedule**

Batch ingestion is the workhorse of data engineering: at regular intervals (hourly, daily, weekly), extract a chunk of data from a source and load it into the warehouse. The craft is in the details: how do you extract only new or changed records without re-scanning the entire source table every run (incremental extraction using a high-watermark — the max `updated_at` from the last successful run)? How do you handle a job that fails halfway through without either missing data or duplicating it (idempotency — the job, re-run with the same parameters, produces the same result)? How do you backfill historical data when you add a new pipeline or fix a bug in an existing one (partition by date and replay)?

The patterns here are: full refresh (re-extract everything, replace the table — simple but expensive at scale), incremental append (extract new rows only, append to the table — efficient but accumulates duplicates if the source updates records), and incremental upsert (extract new and changed rows, merge into the destination — most correct, requires a reliable `updated_at` on the source). The right pattern depends on the source's change-tracking capability and the acceptable latency.

**Handle:** Your source Postgres table has 50 million survey responses with an `updated_at` column. Design an incremental ingestion job: watermark query, extraction query, deduplication strategy, and how you'd handle a backfill when the pipeline was broken for two weeks.

---

## Rung 5 — [Intermediate] Orchestration and dbt-Style Transforms

**Cluster: turning a script into a managed, versioned, tested system**

A pipeline that runs as a cron job with no monitoring is a liability — when it fails silently, you find out from a client asking why the report is wrong. Orchestration (Airflow, Prefect, Dagster, or dbt Cloud) gives you: a DAG of steps with explicit dependencies (don't run the mart transform until the staging load finishes), retry logic on transient failures, alerting when something breaks, and a UI to see what ran and what didn't.

dbt (data build tool) is the de facto standard for the transformation layer: you write SQL SELECT statements (models), dbt generates the CREATE TABLE or INSERT logic, manages dependencies between models as a DAG, and runs tests (not-null, unique, referential integrity, custom assertions) after every build. The key discipline is idempotency: every model, run twice with the same source data, produces the same result. Incremental models extend this with a watermark and a merge strategy. When dbt models are combined with git version control, you get a transformation layer that is reviewed, tested, versioned, and auditable — the same discipline as application code.

**Handle:** Convert a hand-written SQL transformation script into a dbt model. Add three tests: unique primary key, not-null on a critical column, and a custom test that asserts completion rates are between 0% and 100%.

---

## Rung 6 — [Intermediate] Streaming and Real-Time Pipelines

**Cluster: continuous ingestion and windowed aggregation**

Some questions can't wait for the nightly batch: is this survey respondent qualifying in real time? Is the dial-curve for this panel filling correctly across the hour? Streaming pipelines process events as they arrive, maintaining running aggregates rather than computing them after the fact. The backbone is typically a message queue (Kafka, Kinesis, Pub/Sub) that decouples event producers from consumers, followed by a stream processor (Flink, Spark Streaming, Kafka Streams, Dataflow) that applies windowed aggregations.

The concepts that trip people up: event time (when the event actually happened) vs. processing time (when the system received it) — these diverge when events arrive late; watermarks (a threshold that says "I've seen all events up to time T, it's safe to close the window for T"); windowed aggregation types (tumbling = fixed non-overlapping windows, hopping = fixed windows with overlap, session = windows bounded by gaps in activity). Exactly-once semantics — ensuring each event is counted exactly once even when producers retry or consumers restart — is the hardest guarantee to achieve and requires coordination between the queue, the processor, and the destination.

**Handle:** Design a streaming pipeline that computes "completions per panel per 5-minute window" with a 30-second watermark for late arrivals. What is the output schema? How do you handle an event that arrives 3 minutes late?

---

## Rung 7 — [Advanced] Data Quality, Validation & Testing

**Cluster: making the pipeline responsible for the data it produces**

Data quality is the hardest unglamorous problem in data engineering. Pipelines fail in silent ways — a source API changes its schema, an upstream process starts producing nulls for a column, a deduplication bug doubles a segment's record count — and the failure propagates downstream into reports and decisions before anyone notices. The discipline is to make the pipeline itself the first consumer of its own data: run assertions after every load, fail loudly when they break, and track quality metrics over time.

The taxonomy: schema tests (column exists, correct type, non-null, unique), distribution tests (count of rows in expected range, no column's null rate increased by more than X%), business logic tests (revenue never negative, completion rate 0-100%, foreign keys resolve), and freshness tests (the most recent record is less than N hours old). dbt's test framework handles the first two; custom macros or Python scripts handle the third and fourth. The goal is a quality gate — the pipeline cannot promote data to a downstream layer until tests pass — combined with a quality dashboard that shows trends.

**Handle:** A staging table for survey completions gains 40% more rows than yesterday's run. Write five assertions that would catch this before it reaches the analyst-facing mart: which would fire, and which would need tuning to avoid false positives?

---

## Rung 8 — [Advanced] Data Lineage, Cataloging & Governance

**Cluster: knowing where every field came from and who can see it**

A mature warehouse has hundreds of tables and tens of thousands of columns. When a metric changes unexpectedly, someone needs to answer "where does this number come from?" — and the answer requires column-level lineage: which upstream tables feed this column, through which transforms, built from which source fields. dbt's lineage graph covers the transformation layer; tools like OpenLineage, Marquez, or DataHub extend this upstream into ingestion and downstream into BI tools.

Cataloging is the human-facing complement: a searchable index of datasets with descriptions, owners, update frequency, and quality scores — so an analyst can find "the canonical survey completion table" without asking in Slack. Governance is the policy layer: which data is PII and must be masked or deleted on request, which tables require access approval, which datasets have a retention policy. These are not nice-to-haves when a research company handles personal panel data — they are regulatory requirements. The engineering work is classifying columns at ingestion time, enforcing masking in the transformation layer, and making access controls auditable.

**Handle:** A client asks "why did the completion count for panel X drop by 12% last Tuesday?" Walk through how you'd use lineage to diagnose this — which system do you look at first, what do you check at each layer?

---

## Rung 9 — [Expert] Warehouse Architecture and Cost Engineering

**Cluster: making the warehouse fast and affordable at scale**

Cloud warehouses (BigQuery, Snowflake, Redshift, Databricks SQL) charge by the byte scanned or the compute time consumed. An unoptimized warehouse is expensive and slow; an optimized one is fast and cheap. The levers: partitioning (split large tables by date or another high-cardinality column so queries only scan the relevant partition — a query for last week's data scans 1/52nd of a yearly table), clustering/sort keys (physically co-locate rows with similar values so range filters skip large blocks), materialized views and pre-aggregated tables (pay the compute once, serve many queries), and incremental model strategies in dbt (only process new rows rather than rebuilding from scratch).

When a query is slow, you read the warehouse's query execution plan: which step consumed the most compute? Was it a full table scan that could be avoided with partitioning? Was it a shuffle-heavy join that could be avoided with pre-joined denormalization? The meta-skill is knowing which optimization to reach for first — partition pruning eliminates the most bytes, covering the most common case; clustering is the next tool; materialization is the heaviest investment.

**Handle:** A BigQuery query scanning a 2TB completions table takes 45 seconds and costs $10 per run. It filters by `survey_date` and aggregates by `panel_id`. What two changes to the table definition would cut both cost and latency, and how would you validate the improvement?

---

## Rung 10 — [Master] Analytics as a Product

**Cluster: treating the warehouse and its outputs as something people depend on**

At the top of the ladder, data engineering stops being a technical practice and becomes a product discipline. The warehouse has users — analysts, product managers, clients — who depend on specific tables and metrics being accurate, fresh, and consistently defined. "Revenue" must mean the same thing in every report, every dashboard, every API response. Changes to the underlying models must be communicated before they land, not after a client notices the number changed. SLAs must be defined ("the completions mart is updated by 6 AM UTC every day") and monitored (alert at 7 AM if it isn't).

The semantic layer is the engineering artifact that makes this possible: a single place where metrics are defined as business logic (dbt Metrics, Cube.js, LookML) so that every consumer derives "completion rate" the same way. The client report is the ultimate downstream artifact — the product the entire pipeline exists to produce. Designing it as a product means understanding who reads it, what questions it answers, what the SLA is, and what a "breaking change" looks like from the client's perspective. This rung is where data engineering skill becomes data platform leadership.

**Handle:** A client has been using a weekly "panel health report" for six months. You need to change the definition of "active respondent" in the underlying model. Design the migration: how do you version the change, communicate it, run old and new definitions in parallel, and cut over without surprising the client?
