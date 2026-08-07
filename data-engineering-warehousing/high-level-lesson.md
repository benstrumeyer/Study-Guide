# Data Engineering & Warehousing — A Standalone Mini-Course

Data engineering is the work of making data reliable, correctly shaped, and available when someone needs to ask a question. It breaks into three stacked problems: get the data here (ingestion), get it into the right shape (transformation), and make sure it's trustworthy (quality and governance). Each layer depends on the ones below it — a beautifully modeled star schema built on top of unvalidated, undocumented ingestion is a house of cards.

By the end of Level 10 you'll be able to: explain why operational and analytical databases must be separate systems; build ELT pipelines that reliably fill a warehouse; design dimensional (star) schemas that make analytical queries fast and intuitive; build idempotent batch and streaming ingestion; make pipelines responsible for their own data quality; trace any metric back to its source via lineage; tune warehouse cost and performance; and treat the whole thing — warehouse, pipeline, and client report — as a product with users, SLAs, and a release process.

## How to use this lesson

Read the levels in order — each concept exists because the ones above it would collapse without it. After each level, try to explain the "Prove it" exercise out loud before moving on; that's the real test of whether it stuck. Use the Glossary at the end as a quick lookup during our conversation.

## The 10-Level Map

| Level | Tier | Capability |
|-------|------|------------|
| 1 | Beginner | OLTP vs. OLAP — know why analytics needs its own home |
| 2 | Beginner | Pipelines & ELT basics — build a simple extract/load/transform flow |
| 3 | Novice | Dimensional modeling — design fact/dimension star schemas |
| 4 | Novice | Data quality & validation — pipelines that test their own output |
| 5 | Intermediate | Orchestration & dbt-style transforms — managed, versioned, tested pipelines |
| 6 | Intermediate | Streaming & real-time aggregation — event time, watermarks, windows |
| 7 | Advanced | Lineage, cataloging & governance — trace fields, classify PII |
| 8 | Advanced | Warehouse architecture & cost — partitioning, clustering, materialization |
| 9 | Expert | Analytics as a product — semantic layer, SLAs, client reports |
| 10 | Master | Data platform engineering — the whole system, Lambda/Kappa, build-vs-buy |

---

## Level 1 — OLTP vs. OLAP: Why Analytics Needs Its Own Home

**Capability:** You understand that operational and analytical databases serve fundamentally different workloads and must not be the same system. You can explain why a monthly report on production Postgres hurts production performance, and you know a warehouse is where analytics lives — even if you haven't built a pipeline yet.

**Concepts in this level's cluster:**

Every relational database serves one of two workloads. **OLTP (Online Transaction Processing)** is what your production database does: thousands of concurrent short transactions, point lookups by primary key, high write throughput, small result sets, and correctness as the primary requirement. **OLAP (Online Analytical Processing)** is what a warehouse does: a small number of complex queries, full-column scans across millions or billions of rows, reads vastly outnumbering writes, and large aggregate result sets. These are opposites along nearly every dimension — optimizing for one makes the other worse.

The incompatibility is physical, not just schematic. **Row-oriented storage** (Postgres, MySQL) stores each row as a contiguous block, so a point lookup fetches one block efficiently — but an aggregation that only needs two of fifty columns still reads every column of every row. **Columnar storage** (BigQuery, Snowflake, Redshift, ClickHouse) stores each column separately, so `SUM(revenue)` reads only the revenue column — often 5% of total data — and because values within a column are similar, compression is dramatic. Columnar layouts are also SIMD-friendly: modern CPUs sum many values per cycle, parallelized across hundreds of cores. You cannot index your way out of this: an index accelerates point lookups, not full-column scans.

On top of storage, OLTP schemas are **normalized** to minimize redundancy and preserve transactional integrity — a respondent's country is stored once and referenced through several tables. An analytical query needing that country traverses a join chain (completions → respondents → demographics → geography), which is expensive at scale. Warehouses solve this with deliberate **denormalization**: the country is duplicated directly onto the fact row or a wide dimension table, trading storage for query speed. Both schemas are "correct" — for their respective workloads.

Beyond query shape, there's a **contention problem**: a long-running analytical query on the production database competes for locks and I/O with the application's writes, an accidental `SELECT *` can crash the database, and analytics query patterns drown out real operational alerts in monitoring. A **read replica** is a common half-measure — it removes the contention problem but keeps the same row-oriented, normalized schema, so the join-chain and storage-layout problems remain. It's a stopgap, not a warehouse substitute.

The fix is architectural separation: production Postgres for operations, a columnar warehouse for analytics, connected by a pipeline that runs on a schedule. Small companies often conflate the two because the pain arrives slowly — fine at 10K rows, painful at 10M, broken at 100M — so build the separation early, before every tool is wired to production.

**Prove it:** Sketch the OLTP schema for a survey platform (respondents, surveys, questions, answers, completions). Then sketch what an OLAP-friendly representation of the same data would look like for "how many completions per survey, by country, by month?"

---

## Level 2 — ETL vs. ELT and the Data Pipeline

**Capability:** You can build a simple batch pipeline that extracts from a source, reshapes it, and loads it into a warehouse or file. You know ETL vs. ELT and why modern cloud warehouses favor the latter, and you've used some scheduling mechanism to run it on a cadence. Your pipelines are still fragile — no retry logic, no validation, no idempotency thinking yet.

**Concepts in this level's cluster:**

A pipeline moves data from source to destination, reshaping it somewhere along the way. **ETL (Extract, Transform, Load)** — the traditional pattern — extracts from the source, transforms on a dedicated server before the warehouse ever sees it, then loads the finished shape. This has real advantages (PII can be stripped before landing, smaller warehouse footprint) but real costs: if the transform logic is wrong, you must re-extract from source (which may be slow, rate-limited, or gone); the transform code is bespoke and hard to test/version compared to SQL; and it's brittle to source schema changes.

**ELT (Extract, Load, Transform)** — the modern pattern — extracts raw data, loads it into the warehouse untouched, then transforms it there using the warehouse's own compute and SQL (usually via dbt). ELT won because cloud warehouses made compute cheap and elastic, dbt made SQL-based transformation manageable at scale, and tools like Fivetran/Airbyte made extraction a commodity. Its big win: the **raw layer is preserved**, so a wrong transform is just re-run, not re-extracted; SQL is easier to read, test, and version than custom ETL code; and schema evolution is survivable (a new source column just becomes a new raw column). Its cost: PII lands in the warehouse raw (masking must happen inside, at the staging layer, not before), and storage of raw data has an ongoing cost.

Mature ELT architectures are **layered**: **Raw/Bronze** — exact copies of source data, no transformation, the safety net for re-derivation, rarely queried directly. **Staging/Silver** — minimal, consistent cleaning: renamed columns, cast types, deduplication, parsed JSON, metadata columns like `_loaded_at`. One staging model per source table. **Mart/Gold** — business-facing fact/dimension tables that analysts and BI tools actually query, built by joining and aggregating staging models. This raw→staging→mart layering (the "**medallion architecture**" is the common name for the convention) exists so that when something breaks, you know which layer owns the fix and can re-run from there rather than debugging one monolithic script.

A **pipeline**, at minimum, has extract, load, and (usually) transform/validate/test steps. The **orchestrator** schedules and sequences these, retries on failure, and surfaces problems. The "**modern data stack**" is the industry shorthand for the tool categories that make ELT work at scale: extraction (Fivetran/Airbyte/custom scripts), orchestration (Airflow/Prefect/dbt Cloud), warehouse (BigQuery/Snowflake/Redshift), transformation (dbt), and BI/delivery (Looker/Metabase/custom reports). **Idempotency** and **watermark**-based incremental extraction are introduced here conceptually — the pipeline should be safely re-runnable, and it should track the high point of what it already pulled — but the deep mechanics belong to Level 4 (batch craft) and Level 5 (managed orchestration).

**Prove it:** Write a pseudocode (or real Python) pipeline that extracts the last 24 hours of survey completions from Postgres, writes them as CSV to cloud storage, and loads them into a warehouse staging table. Describe how you'd handle a network failure mid-extract.

---

## Level 3 — Dimensional Modeling: Facts, Dimensions, Star & Snowflake

**Capability:** You can design a fact-and-dimension schema, sketch a star schema for a real business question, and explain why it beats a normalized OLTP schema for analytics. You still mix slowly-changing-dimension handling in uniformly, struggle when a "dimension" is secretly a fact, and can't always tell when a snowflake schema is worth the extra joins.

**Concepts in this level's cluster:**

Dimensional modeling (Ralph Kimball, *The Data Warehouse Toolkit*) is the dominant paradigm for arranging warehouse data. The core move: separate *what happened* from *what it was about*.

A **fact table** records observations — one row per event at a defined **grain**. Grain is the single most important concept here: it's the precise statement of what one row means (e.g., "one completed survey response per respondent per survey"). State it explicitly before designing columns — mixing two grains in one table (say, starts and completions with an `event_type` flag) forces every query to filter carefully or get silently wrong counts. Fact tables hold foreign keys to dimensions, **degenerate dimensions** (low-cardinality context stored directly on the fact row, like `device_type`), numeric measures (duration, revenue, count), and the grain's timestamp. They're tall (millions/billions of rows) and narrow (10-30 columns), typically append-only.

A **dimension table** describes an entity that participated in the event — respondent, survey, date, panel — answering who/what/where/when/which. Dimensions are short relative to facts, wide (many descriptive columns), and denormalized: a respondent's country lives directly on `dim_respondent` rather than through a separate geography table.

The **star schema** arranges one fact table with FKs pointing outward to denormalized dimensions — literally star-shaped from above. A query like "completions by country by month" becomes two joins and a GROUP BY: fast, simple, no recursive CTEs. The **snowflake schema** normalizes dimensions further (country → region table → market table), saving storage and easing hierarchy updates at the cost of extra joins on every query that crosses the hierarchy. For most analytical workloads, star wins — snowflake earns its keep only for genuinely deep (4+ level), frequently-updated hierarchies or where storage cost is meaningful.

Dimensions change over time, and how you handle it is the **slowly changing dimension (SCD)** decision. **Type 1 (overwrite)** replaces the old value — simple, but loses history, so a completion's fact row will forever show the respondent's *current* country even if it was different when the survey happened. **Type 2 (add a new row with validity dates)** expires the old row and inserts a new one with `valid_from`/`valid_to`; the fact table's FK effectively points to the version that was valid at event time (joined via a `BETWEEN valid_from AND valid_to` condition), preserving full history correctly. This requires a **surrogate key** — a system-generated PK distinct from the natural/source key — because multiple versions of the same entity must coexist. **Type 3 (previous-value column)** stores one level of history; rarely the right choice. For panel data: SCD Type 2 on demographic attributes that affect quota calculations, Type 1 on preference/contact fields meant to reflect current state.

Every warehouse should have one shared **`dim_date`** table (generate a row per calendar day with year/quarter/month/week/weekday/holiday/fiscal-period columns) so joins are on a fast integer `date_id` rather than repeated timestamp truncation in every query. Dimensions and dates shared across multiple fact tables are called **conformed dimensions** — build one `dim_date` and one `dim_respondent`, not one per mart, or cross-mart queries get ambiguous results.

**Prove it:** Design a star schema for "which panel segments drive the highest completion rate across surveys, by quarter?" Name all fact and dimension tables and their key columns.

---

## Level 4 — Data Quality, Validation & Testing

**Capability:** You build pipelines that test the data they produce — row counts, null rates, referential integrity, distribution assertions — alerting or failing the job when they break. You know schema tests vs. data tests, and you've debugged at least one silent-corruption bug. Novel failures still slip past your tests; you don't yet track quality trends over time.

**Concepts in this level's cluster:**

Data quality is the hardest unglamorous problem in data engineering because pipelines fail silently — a source API changes shape, a column starts producing nulls, a dedup bug doubles a segment's count — and the failure propagates into client reports before anyone notices. The fix: make the pipeline the first consumer of its own data. Run assertions after every load; fail loudly, not silently; track trends.

The taxonomy: **schema tests** ("is the structure right?") — column exists, correct type, not-null, unique, in an accepted value set; dbt handles these natively via YAML config. **Distribution tests** ("does the data look right?") — row count within an expected range of yesterday's, a column's null rate hasn't jumped, no column suddenly went all-NULL (often a sign the source renamed a field). **Business logic tests** ("does the data obey domain rules?") — completion rate between 0-100%, `completed_at >= started_at`, revenue never negative, quotas not wildly exceeded — these are the most valuable and the least likely to be written without deliberate effort, because they require domain knowledge. **Freshness tests** ("is it recent enough?") — the max `updated_at` is less than N hours old; dbt has native source-freshness config with `warn_after`/`error_after` thresholds. **Referential integrity tests** — every FK in a fact table resolves to a real dimension row; a broken FK silently turns a `GROUP BY country` bucket into NULL.

The **quality gate** pattern blocks promotion to the next layer until tests pass — in dbt this is `dbt test` running after `dbt run`; in Airflow it's an explicit `quality_gate` task between load and mart-build steps, wired so the mart step never runs if the gate raises. Binary pass/fail tests miss gradual drift, though — a null rate creeping up 0.1%/week passes every daily test but adds up to a real problem over a month. The complement is a **quality metrics table**: log null rates, row counts, min/max/mean, FK-resolution rate, and freshness lag per day, and build a simple trend dashboard on top.

The hardest failures are **silent corruption** — cases where the pipeline succeeds and tests pass but the data is still wrong: duplicate rows surviving a buggy dedup step; a source column rename that silently nulls a staging field your model still references by the old name; test/QA respondent records leaking into production data because a new exclusion flag wasn't mapped; or a source ORM migration landing hours after the app code, so your pipeline extracts a mixed old/new shape for a window.

**Prove it:** A staging table for survey completions gains 40% more rows than yesterday's run. Write five assertions that would catch this before it reaches the analyst-facing mart — which would fire, and which would need tuning to avoid false positives?

---

## Level 5 — Orchestration and dbt-Style Transforms

**Capability:** You manage a DAG of dependent pipeline steps with an orchestrator; you write idempotent SQL models where re-running produces the same result and backfilling with a date parameter is safe; you use dbt (or equivalent) for version-controlled, tested transformation logic with explicit lineage. Incremental logic subtlety — late data, dedup across runs, watermark management — still trips you up, and monitoring isn't tight enough to catch silent lag.

**Concepts in this level's cluster:**

A pipeline running as an unmonitored cron job is a liability — it fails silently and you find out from an angry client. An **orchestrator** (Airflow, Prefect, Dagster, dbt Cloud) does four things: **schedules** runs on a cadence, **sequences** tasks by explicit dependency (`extract >> transform >> test`), **retries** transient failures automatically, and **observes** — providing a UI/log of what ran, what failed, and why. A **DAG (Directed Acyclic Graph)** is the dependency structure: task B waits for task A, no cycles. Airflow's execution model centers on the **execution date** (`{{ ds }}`) — the logical date a run is *for*, not the wall-clock date it actually executes — which is what makes **backfill** possible: with `catchup=True`, Airflow automatically creates runs for every missed past date, and `max_active_runs` caps how many run in parallel so the source database isn't hammered.

**dbt (data build tool)** is the de facto standard for the T in ELT: you write models as SQL SELECTs, dbt infers the dependency DAG from `ref()` calls, generates the CREATE TABLE/MERGE logic, and runs tests after every build. Materialization types: **view** (no storage, always current, good for staging), **table** (rebuilt completely each run, swapped in atomically so no partial results are ever queried), **incremental** (only new/changed rows processed each run via a `{% if is_incremental() %}` block and a MERGE or partition-replace strategy — the first run builds everything, later runs process just the window), and **ephemeral** (inlined as a CTE, never physically materialized).

**Idempotency** is the load-bearing property: running a model or pipeline twice with the same inputs must produce the same output as running it once. Full-refresh models get this for free (truncate + rebuild). Incremental models need a `unique_key` and MERGE logic, or — for very large tables — an `insert_overwrite` **partitioned replace** strategy that swaps a whole date partition atomically. Without idempotency, retries duplicate rows and backfills corrupt already-correct data.

**Late-arriving data** is the recurring wrinkle: an incremental model that only processes "today" misses events whose true (event) time was yesterday but that arrived late. The standard defensive pattern is a **lookback window** — reprocess the last 2-3 days on every run, relying on the MERGE key to make re-processing safe rather than duplicative.

A concrete backfill after a 21-day bug: fix the bug, then trigger `airflow dags backfill --start-date ... --end-date ...`; each day's run re-extracts (idempotent, dedup handles overlaps), re-runs dbt (idempotent, MERGE or partition-replace), and re-runs tests — because every step is idempotent, re-running previously-correct days doesn't corrupt them.

**Prove it:** Convert a hand-written SQL transformation script into a dbt model. Add three tests: unique primary key, not-null on a critical column, and a custom test asserting completion rates are between 0% and 100%.

---

## Level 6 — Streaming and Real-Time Pipelines

**Capability:** You understand the architectural gap between batch and streaming and can implement or design the latter with Kafka + Flink/Spark Streaming (or a cloud equivalent). You know event time vs. processing time, watermarks, and windowed aggregation types, and you've handled late-arriving/out-of-order data. Exactly-once semantics still trips you up, you may over-engineer real-time for problems batch would solve, and end-to-end latency measurement isn't yet second nature.

**Concepts in this level's cluster:**

Some questions can't wait for the nightly batch — "is this respondent qualifying right now?", "is the dial-curve for this launch filling on pace?" Streaming pipelines process events as they arrive, maintaining running aggregates rather than computing them after the fact, so a project manager can see a live dashboard and make a same-hour decision (e.g., send a booster invite) that a 6 AM batch report could never support.

The architecture has four parts: **producers** (application services emitting events, ideally via an **outbox pattern** — writing to Postgres and publishing to the queue in the same transaction, so events aren't lost); a **message queue** (Kafka, Kinesis, Pub/Sub) — a durable, ordered log that decouples producers from consumers, retaining events for 7-30 days so a slow consumer doesn't block the API; a **stream processor** (Flink, Spark Structured Streaming, Kafka Streams, Dataflow) that applies transformations and windowed aggregations — this is where most complexity lives; and a **sink** — BigQuery for near-real-time analytics, Redis for sub-second dashboard reads, or another Kafka topic for downstream consumers.

The concept that trips everyone up: **event time** (when the thing actually happened) vs. **processing time** (when the system received/processed it). Batch always queries by event time after all of a period's events have arrived; streaming sees events in processing-time order, which can diverge from event-time order when events are late or out of order. Windowing by processing time bins events by when the *processor happened to be running* — if it restarts and catches up on a backlog, 2 PM events get binned into "the 4 PM window," which is wrong. Event time is almost always what you want.

A **watermark** is the processor's running estimate of "I've seen all events up to time T" — when the watermark passes a window's end, that window closes and emits. **Watermark lag** (how far behind real time the watermark is allowed to sit) is the latency/completeness trade-off: tighter lag means lower latency but more late events dropped or misbucketed; looser lag means the opposite. Tune lag to your actual delivery distribution (e.g., mobile clients that batch-upload after reconnecting), not to a theoretical minimum.

**Windowed aggregation types**: **tumbling** windows are fixed and non-overlapping (each event belongs to exactly one window — the standard for dashboards); **hopping** windows are fixed-size but advance more often than their length, so events fall into multiple windows (used for rolling averages); **session** windows are opened by an event and closed after a gap of inactivity (used for user-journey analysis).

**Exactly-once semantics** — each event counted exactly once, never zero or multiple times — is the hardest guarantee, requiring coordination between queue, processor, and sink. The practical alternative for most teams: **at-least-once delivery** (retries mean possible duplicates) paired with an **idempotent sink** — UPSERT keyed by event ID, recomputing an absolute count from all events in the window rather than incrementing — achieves the same practical correctness without the exactly-once infrastructure burden.

Streaming is genuinely harder than batch operationally (harder to debug, harder to backfill, harder to monitor). Before reaching for it, ask: is hourly batch actually too slow? Can **micro-batch** (running the batch pipeline every 1-5 minutes) get you close enough? Does the business need justify the ongoing operational cost? The right sequencing is almost always: batch first, micro-batch if needed, true streaming only when micro-batch is genuinely insufficient.

**Prove it:** Design a streaming pipeline computing "completions per panel per 5-minute window" with a 30-second watermark for late arrivals. What is the output schema? How do you handle an event that arrives 3 minutes late?

---

## Level 7 — Data Lineage, Cataloging & Governance

**Capability:** You know where every field in your warehouse came from — source system, pipeline version, transform step, last refresh — and can diagnose "why did this metric change?" by walking the lineage graph rather than guessing. You have a catalog non-engineers can use, and you treat PII classification, retention, and access control as engineering concerns. Lineage breaks at system boundaries, the catalog drifts stale under pressure, and governance can feel like overhead.

**Concepts in this level's cluster:**

A mature warehouse has hundreds of tables and tens of thousands of columns; when a metric moves unexpectedly, someone must answer "where does this number come from?" **Table-level lineage** — which tables feed which other tables — is what dbt's DAG gives you natively (`dbt ls --select model+` lists everything downstream of a model, enabling fast impact analysis before you change it). **Column-level lineage** — which specific upstream *columns* produced a given downstream column — is more granular and requires tooling beyond basic dbt (dbt's own column-level lineage in 1.6+, or dedicated tools like OpenLineage, DataHub, Marquez). **Cross-system lineage** spans all the way from a BI dashboard field back through the warehouse to the original source-system column — the gold standard, and it requires dedicated tooling because dbt's lineage stops at the transformation layer; the extraction step (a Fivetran connector, a custom Python script) is invisible to it unless you explicitly document it as a dbt source or emit OpenLineage events from the extractor.

The diagnostic payoff is a **structured lineage walk**: for "completions dropped 12% Tuesday," check the mart (confirm the drop), then staging (same date — if the drop's there too, look further upstream), then raw (if the drop first appears here, the extraction pipeline missed rows), then the source system directly (if rows exist in Postgres but not raw, the pipeline has a bug; if they don't exist in Postgres either, the problem is upstream of you). This walk turns a guessing exercise into a 10-minute diagnosis — but only if you actually know the lineage chain.

The **data catalog** is the human-facing complement: a searchable index of tables/columns/models with descriptions, owner, update frequency, freshness SLA, column-level descriptions, usage notes (e.g., "don't divide fact_completions rows by fact_survey_starts rows directly — use the pre-computed rate table"), sample queries, and known issues. dbt generates catalog docs from YAML config (`dbt docs generate && dbt docs serve`). Without a catalog, analysts ask in Slack instead of self-serving.

**Governance** is the policy layer, and for a company handling personal panel data it's a regulatory requirement, not a nice-to-have. **PII classification** happens at the column level: **direct identifiers** (email, phone, name) should never reach the mart layer — mask or pseudonymize in staging; **quasi-identifiers** (IP, device fingerprint, zip) get hashed or generalized (zip → state); **sensitive attributes** (age, gender, race, health) are accessible only to approved roles, with access logged; **non-PII** (counts, durations, device type) is unrestricted. **Pseudonymization** — replacing a direct identifier with a (reversible or irreversible) hash — is the standard mechanism, applied in the staging layer as a structural control, not a policy promise ("we won't expose this to clients" is not a GDPR legal basis). **Column masking** lets a warehouse show different values to different roles from the same underlying column. Access architecture typically tightens as data flows down: raw layer restricted to service accounts and DBAs, staging to engineers/senior analysts, mart open to all analysts and BI tools, with masking on any still-sensitive mart columns.

**Retention policies** and the **right to erasure** (GDPR) are the hardest operationally: you can't efficiently `DELETE` from columnar storage, so common approaches are pseudonymizing at staging (deletion means updating a separate lookup table, not the mart), maintaining a deletion-request log that filters excluded IDs out of staging models, or accepting a periodic (e.g., quarterly) full table rewrite for true erasure.

**Prove it:** A client asks "why did the completion count for panel X drop by 12% last Tuesday?" Walk through how you'd use lineage to diagnose this — which system do you look at first, what do you check at each layer?

---

## Level 8 — Warehouse Architecture and Cost Engineering

**Capability:** You make deliberate partitioning, clustering, and materialization choices and can justify them in terms of latency and cost. You know that a full-scan query on a huge table is expensive by design and you architect to avoid it, and you can read an execution plan to diagnose a slow query. Cost attribution across teams is politically hard even when you can see the bill, and cross-warehouse federation stays messy.

**Concepts in this level's cluster:**

Cloud warehouses charge by bytes scanned or compute-time consumed, so an unoptimized warehouse is both slow and expensive, and a well-designed one is both fast and cheap — the same levers produce both wins simultaneously. This level goes underneath the columnar-storage intuition from Level 1 into concrete engineering levers.

**Partitioning** splits a large table into physically separate segments by a column's value — typically date — so a query filtering on the partition column skips every non-matching partition entirely and never reads it. A query for one day out of a year-long table reads roughly 1/365th of the data, regardless of how many other columns it touches. This is the single highest-leverage cost/performance lever in a columnar warehouse — it pays for itself immediately on any regularly date-filtered table over roughly 10GB. The trap: wrapping the partition column in a function (`WHERE DATE(completed_at) = ...`, `WHERE YEAR(survey_date) = ...`) disables pruning entirely, because the warehouse must evaluate the function on every row before it can decide what to skip — always filter the raw partition column directly.

**Clustering** (Snowflake's cluster keys, Redshift's sort keys, BigQuery's `CLUSTER BY`) is the second lever: it physically co-locates rows with similar values of a column *within* each partition (it doesn't split into separate files the way partitioning does). A query filtering on both the partition column and a cluster column reads only the fraction of that partition holding the matching values. Clustering effectiveness degrades as new rows are appended out of sorted order; BigQuery auto-reclusters in the background, Snowflake needs manual or paid automatic reclustering. Clustering is chosen after partitioning is exhausted as a lever, and (in Snowflake) is fixed at table creation — changing it later requires a full rewrite.

**Materialized views** and pre-aggregated tables pay compute once and serve many queries from the stored result rather than recomputing every time; BigQuery automatically routes qualifying queries to a materialized view at no extra scan cost, and refreshes it as the base table changes. dbt's own `materialized: table` config gives you the same idea for any model. The decision of whether to materialize is a frequency question: if the same aggregation runs dozens of times a day, materialize it.

Diagnosing a slow query means reading the **execution plan**: which stage consumed the most compute/slot-time, was there a full table scan that partition pruning should have avoided, was there a heavy **shuffle** (data moved across machines for a join or aggregation, often from skew or an unbounded aggregation)? In BigQuery, "bytes processed" for a well-pruned date-filtered query on a date-partitioned table should be roughly `total_size / number_of_days` — if it's not, the WHERE clause isn't hitting the partition column correctly.

**BigQuery vs. Snowflake architecture**: BigQuery is serverless — you pay per byte scanned (~$5/TB) with no idle cost, storage and compute always separated, slot-based compute you can reserve or use on-demand; its weak spot is that on-demand pricing punishes large unpartitioned exploratory scans. Snowflake uses **virtual warehouses** — compute clusters you explicitly start/suspend, billed per second running regardless of query volume, giving predictable cost for high-concurrency workloads and multi-cluster isolation, but an accidentally-idle warehouse silently burns money — set auto-suspend aggressively. For a smaller team with variable workloads, BigQuery's serverless model is the easier default; Snowflake wins for large teams with predictable, high-concurrency, multi-cloud needs.

The meta-skill: know which optimization to reach for first. Partition pruning eliminates the most bytes and covers the most common case; clustering is the next lever; materialization is the heaviest investment, reserved for frequently-repeated queries. Other common traps: `SELECT *` on a fact table defeats columnar storage's entire advantage (add a style-guide rule against it); joining to a large *unpartitioned* dimension table scans the whole dimension every time.

**Prove it:** A BigQuery query scanning a 2TB completions table takes 45 seconds and costs $10 per run, filtering by `survey_date` and aggregating by `panel_id`. What two changes to the table definition would cut both cost and latency, and how would you validate the improvement?

---

## Level 9 — Analytics as a Product

**Capability:** You treat the warehouse and its outputs as a product with users, SLAs, semantic versioning, and a release process. Metrics are defined once in a semantic layer so "revenue" means the same thing everywhere. You define and monitor data SLAs and have a process for communicating breaking changes before they land, and you've designed a client-facing reporting system where the data *is* the deliverable. Organizational alignment on shared definitions remains the hardest part.

**Concepts in this level's cluster:**

Every engineering decision earlier in this course — the OLTP/OLAP split, ELT, the star schema, batch and streaming ingestion, quality gates, warehouse tuning — exists to serve one downstream artifact: the thing the client actually receives, typically a report (PDF, CSV/Excel, API response, or dashboard). Treating that as "just an export query" is the mistake: a client who has depended on a Monday report for six months has built process around it, and a silent column rename, metric redefinition, or late delivery breaks their workflow and damages trust exactly like a product outage would.

The root cause of most inconsistent reporting is that "revenue" (or "active respondent," or "completion rate") means slightly different things in different dashboards and conversations, because each was computed by separate ad-hoc SQL. The **semantic layer** (dbt Metrics, Cube.js, LookML, AtScale) is the engineering fix: define each metric once — numerator, denominator, exclusions, dimensions — as version-controlled code, and have every dashboard, API, and report derive it from that single definition, so a change is made in one place and every consumer sees the update simultaneously.

**Report delivery patterns**: CSV/Excel delivery (query the mart, format, email/SFTP — the simplest and most common for research clients); API delivery (REST/GraphQL, appropriate for technical client teams, often backed by cached or pre-materialized aggregations); dashboard delivery (a BI tool pointed at the mart, clients self-serve while the data team owns mart and metric definitions).

**Data SLAs** commit to freshness ("delivered by Monday 8 AM ET" — which back-derives into "the pipeline must finish by 7 AM"), completeness ("covers Monday 00:00 through Sunday 23:59 UTC, handling late arrivals via a lookback window, verified by a row-count check before send"), and accuracy ("counts within 0.5% of source ground truth, verified by reconciliation"). SLAs turn a pipeline from an internal convenience into a dependency other systems can plan around — and they require monitoring with alerts, not just definition (a report due at 8 AM that doesn't show up needs someone alerted at 8:30, not a client email at 10).

Treat the report schema as a public API and apply real **versioning discipline**. Non-breaking changes (safe without notice): adding a column, adding a metric, fixing an undercount, adding rows for a new segment. Breaking changes (require advance notice and migration): removing/renaming a column, changing a metric's definition or the report's grain, changing the delivery schedule. The **migration pattern**: communicate ~4 weeks ahead with the rationale and a sample old-vs-new comparison; run old and new versions **in parallel** for a validation window (client compares numbers); **cut over** once validated; keep the old version available for a few weeks post-cutover in case issues surface late. In dbt this literally means maintaining `rpt_x_v1.sql` and `rpt_x_v2.sql` side by side during the parallel period.

A **delivery audit log** (who received what, when, which version, how many rows, success/failure) is the evidence trail for disputes and the basis for an internal SLA-adherence dashboard. **Reconciliation before delivery** — comparing the warehouse's count for the report period against a direct source-system count, and blocking delivery if the discrepancy exceeds a tolerance (e.g., 0.5%) — is the last quality gate before the client sees anything; a report delivered an hour late beats a report delivered with wrong numbers.

**Prove it:** A client has used a weekly panel health report for six months. You need to change the definition of "active respondent" in the underlying model. Design the migration: version the change, communicate it, run old and new definitions in parallel, and cut over without surprising the client.

---

## Level 10 — Data Platform Engineering

**Capability:** You design the whole platform — ingestion patterns, storage layers, transformation contracts, quality frameworks, lineage infrastructure, cost management, and the organizational model that keeps it working as team and data volume grow. You articulate when Lambda (batch + streaming) architecture is right versus Kappa (streaming-only) versus simple batch-first. You make build-vs-buy calls on tooling based on team size and query patterns, and you design for eventual handoff — documented, monitored, nothing that only you understand. What's left to trip you up is organizational, not technical: aligning incentives so data quality is owned by producers, not just consumers, and calibrating platform investment against the marginal value of the next report.

**Concepts in this level's cluster:**

This level is a synthesis rather than a new technique — it's the judgment layer that decides, for a given team size and data volume, which of the previous nine levels' tools are worth the operational cost right now.

**Lambda architecture** runs batch and streaming paths in parallel — batch for the complete, eventually-consistent historical view; streaming for a fast, approximate real-time view that gets reconciled or superseded once the batch layer catches up. It's the right call when you genuinely need both correctness-at-rest and low-latency-in-the-moment, and can afford maintaining two code paths that must agree.

**Kappa architecture** simplifies to streaming-only: everything, including historical reprocessing, runs through the stream-processing engine (reprocessing means replaying the log from an earlier offset). It's right when your team has real streaming maturity and doesn't want to maintain two parallel pipelines, but it demands that your stream processor and message queue retention can genuinely stand in for a batch system.

A **simple batch-first** approach — no streaming, no Lambda/Kappa complexity — is correct far more often than infrastructure enthusiasm suggests: a five-table Postgres source with 10,000 rows/day doesn't need a streaming pipeline, and a report delivered to one client doesn't need a formal migration process. The craft at this level is recognizing when volume, team size, and client dependency actually justify the next layer of machinery — and not before.

**Build-vs-buy** decisions on warehouse, orchestrator, catalog, and BI layer are made against team size, query patterns, and operational cost, not against what's fashionable — a two-person data team benefits enormously from managed/serverless choices (BigQuery over self-hosted, dbt Cloud over self-hosted Airflow) that a twenty-person platform team might outgrow.

**Data mesh** is the organizational counterpoint to a centralized data engineering team: ownership of data-as-a-product is decentralized to domain teams, each responsible for its own pipelines and documented contracts, versus one team owning everything. This is a platform-scale organizational decision, not a technology choice, and it only pays off once a single centralized team becomes the bottleneck.

At master level, the data team is treated as a **platform team with internal customers** — meaning the same discipline this course applied to the client report (Level 9) is applied internally too: documented contracts, monitored SLAs, and a design that survives a handoff to someone who wasn't in the room when it was built. The final, hardest problem is organizational: incentivizing data producers (the teams whose systems generate the source data) to own quality at the point of creation, rather than leaving consumers (analysts, the data team) to catch every problem downstream — and continuously judging how much platform investment the next report or the next order-of-magnitude of data volume actually justifies.

**Prove it:** For a system you know (or a hypothetical one at 50 tables, 10M rows/day, 6 clients on weekly reports, 2 analysts), decide: Lambda, Kappa, or batch-first — and justify the call. Then make one build-vs-buy call (warehouse, orchestrator, or catalog) and justify it by team size and query pattern, not by what's popular.

---

## Glossary

- **Backfill**: Re-running a pipeline for a historical date range, either because it was broken or a bug was fixed. Requires the pipeline to be parameterized by date and idempotent.
- **Batch pipeline**: Runs on a fixed schedule, processing data in chunks rather than continuously — the right default unless sub-hour latency is a real business need.
- **BigQuery**: Google's serverless columnar warehouse; charges by bytes scanned; partitioning/clustering are the main cost levers; no infrastructure to manage.
- **Cluster / clustering key**: Physical co-location of rows with similar values within a partition, to speed filters/joins that don't partition cleanly by date.
- **Columnar storage**: Each column stored contiguously and independently on disk; analytical queries read only the columns they touch.
- **Conformed dimension**: A dimension table (e.g., `dim_date`) shared across multiple fact tables so cross-fact joins stay unambiguous.
- **DAG (Directed Acyclic Graph)**: A set of tasks with explicit, cycle-free dependencies; how orchestrators and dbt model execution order.
- **Data catalog**: A searchable inventory of datasets with descriptions, owners, freshness, and quality info — the discovery layer for a warehouse.
- **Data lake**: Cheap object storage (S3/GCS) holding raw/semi-structured data before warehouse transformation; a "lakehouse" combines lake storage with warehouse-grade query engines.
- **Data lineage**: Tracing a field or metric back to its origin — source system, ingestion job, transform step, model version.
- **Data mart**: A subject-oriented, consumer-facing subset of the warehouse.
- **Data mesh**: Decentralized data ownership by domain teams, each producing data as a documented product, vs. one centralized team owning everything.
- **Data SLA**: A commitment on freshness, completeness, and accuracy for a data asset.
- **dbt (data build tool)**: Framework for SQL-based models with dependency management, tests, docs, and incremental loading; operates on the T in ELT.
- **Deduplication**: Removing/collapsing duplicate records (retried inserts, CDC replays); via `SELECT DISTINCT`, `ROW_NUMBER()` windowing, or MERGE.
- **Dimension table**: Descriptive attributes about entities (respondent, survey, date, panel); wide, relatively small, denormalized.
- **ELT**: Extract, Load, Transform — raw data lands first, transformation happens inside the warehouse via SQL.
- **ETL**: Extract, Transform, Load — transformation happens before the warehouse ever sees the data.
- **Event time**: When an event actually occurred, as opposed to processing time.
- **Exactly-once semantics**: Guarantee that each streaming event is processed exactly once; requires coordination across queue, processor, and sink.
- **Fact table**: Records observations at a defined grain — FKs to dimensions plus numeric measures; tall and narrow.
- **Freshness**: How recent the most recent record is relative to now; often the first sign a pipeline broke.
- **Full refresh**: Truncate and reload the entire destination table every run; simple, always correct, expensive at scale.
- **Grain**: The precise definition of what one row in a fact table represents.
- **High-watermark**: A bookmark (usually max `updated_at`) recording where the last successful extraction left off.
- **Idempotency**: Running a pipeline multiple times with the same inputs produces the same result as running it once.
- **Incremental model**: A dbt model that processes only new/changed rows each run via a watermark and merge/upsert logic.
- **Late-arriving data**: Records that arrive after their event-time processing window has already closed.
- **Lookup table**: A small reference table mapping codes to human-readable values; often a dimension table.
- **Materialization**: Computing a query and storing the result as a physical table rather than a view.
- **Medallion architecture**: Bronze (raw) / Silver (staging) / Gold (mart) layering convention.
- **OLAP**: Analytical workload — full-column scans, aggregations, complex joins, few concurrent writers.
- **OLTP**: Operational workload — many concurrent short transactions, point lookups, normalized schema.
- **Orchestrator**: Schedules, sequences, retries, and monitors pipeline tasks per a DAG (Airflow, Prefect, Dagster, dbt Cloud).
- **Partition / partitioning**: Splitting a table by a column's value (usually date) so matching-filter queries skip non-matching partitions entirely.
- **Pipeline**: An automated sequence moving data from source to destination, optionally transforming it — at minimum extract + load.
- **Processing time**: When a streaming system received/processed an event, as opposed to event time.
- **Raw layer / staging layer**: Raw = exact source copy, no transformation. Staging = typed, cleaned, minimally reshaped, one model per source table.
- **Semantic layer**: Defines business metrics once as code (dbt Metrics, Cube.js, LookML), served consistently to all consumers.
- **Slowly Changing Dimension (SCD)**: Type 1 overwrites (loses history); Type 2 adds a new row with validity dates (preserves history); Type 3 adds a "previous value" column (rarely right).
- **Snowflake (schema)**: Normalized dimension tables (adds joins, saves storage). **Snowflake (product)**: a cloud warehouse with separated compute/storage via virtual warehouses.
- **Star schema**: One fact table surrounded by denormalized dimension tables — the standard analytical layout.
- **Stream processing**: Continuous computation over data as it arrives (Flink, Spark Structured Streaming, Kafka Streams, Dataflow).
- **Surrogate key**: A system-generated PK for a dimension, distinct from the natural/source key; required for SCD Type 2.
- **Transformation**: Any operation changing shape, type, grain, or content of data; in ELT, SQL models running inside the warehouse.
- **Upsert / MERGE**: Insert if the key doesn't exist, update if it does — the core operation for incremental models.
- **Watermark**: A progressing threshold marking "all events up to time T have been seen"; used to safely close streaming windows or bound incremental extraction.
- **Window (streaming)**: Tumbling (fixed, non-overlapping), hopping (fixed, overlapping via a shorter advance), or session (bounded by inactivity gaps).
- **Workflow / DAG run**: One execution instance of a DAG, parameterized by execution date, producing a log of task outcomes.
