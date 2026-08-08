Data Engineering Warehousing. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/high-level-lesson.md)
5. [Oltp Vs Olap](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/lessons/L01-oltp-vs-olap.md)
6. [Etl Vs Elt](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/lessons/L02-etl-vs-elt.md)
7. [Dimensional Modeling](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/lessons/L03-dimensional-modeling.md)
8. [Batch Ingestion](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/lessons/L04-batch-ingestion.md)
9. [Streaming Realtime](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/lessons/L05-streaming-realtime.md)
10. [Data Quality](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/lessons/L06-data-quality.md)
11. [Lineage Cataloging](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/lessons/L07-lineage-cataloging.md)
12. [Warehouses Query Engines](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/lessons/L08-warehouses-query-engines.md)
13. [Orchestration Dbt](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/lessons/L09-orchestration-dbt.md)
14. [Client Report](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/lessons/L10-client-report.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/data-engineering-warehousing/dictionary.md)


Part 1. Index.

Data Engineering & Warehousing, Moving and Shaping Data for Analytics.
Pipelines bring the data home; warehouses hold it in the right shape; the client report is the product, learn to build all three without letting the plumbing become the point.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: OLTP vs OLAP, Why Analytics Needs Its Own Home
L02: ETL vs ELT and the Modern Data Stack
L03: Dimensional Modeling, Facts, Dimensions, Star & Snowflake
L04: Building Batch Ingestion Pipelines
L05: Streaming & Real Time Pipelines (incl. Time Series Aggregation)
L06: Data Quality, Validation & Testing
L07: Data Lineage, Cataloging & Governance
L08: Warehouses & Query Engines, Columnar, BigQuery, Snowflake
L09: Orchestration, dbt Style Transforms & Idempotent Reprocessing
L10: Delivering the Client Report, Analytics as a Product

Related guides.
Data Modeling
PostgreSQL
Message Queues
Query Optimization


Part 2. Rubric.

Data Engineering & Warehousing, Self Assessment Rubric (1, 10).

Rate yourself by what you can ship and explain under real constraints, a deadline, a schema that was never designed for analytics, a client who needs a report on Tuesday. Don't score by whether you've heard the terms; score by whether you could design, build, debug, or explain the thing to a skeptical senior colleague who will ask follow up questions. The single most reliable tell of skill in this area is whether your instinct when something goes wrong is to look at the data, counts, nulls, duplicates, row level samples, before you look at the code. Everything above your highest true rung is your curriculum.


Part 3. Concepts.

Data Engineering & Warehousing, Concepts Ladder.

Data engineering is the work of making data reliable, shaped correctly, and available when someone needs to ask a question. At its core it is three problems stacked: get the data here (ingestion), get it into the right shape (transformation), and make sure it is trustworthy (quality and governance). Each layer depends on the ones below it: a beautifully modeled star schema built on top of unvalidated, undocumented ingestion is a house of cards. The ladder below climbs from the foundational separation of OLTP and OLAP concerns, through the mechanics of pipelines and dimensional modeling, up through quality, orchestration, and governance, to treating analytics as a first class product with users and SLAs. Read these in order. Each concept exists because the ones above it would collapse without it.

This guide pairs with Data Modeling (normalized design and schema evolution), PostgreSQL (the operational source system), Query Optimization (diagnosing warehouse query performance), and Message Queues (the backbone of streaming pipelines).

Rung 1, Beginner OLTP vs. OLAP.

Cluster: two different shape requirements for the same data

Every relational database serves one of two fundamentally different workloads. OLTP (Online Transaction Processing) databases are built for operations: thousands of concurrent writes, short transactions, normalized schemas, point lookups by primary key. OLAP (Online Analytical Processing) databases are built for analysis: full column scans across millions of rows, aggregations, joins across many tables, and complex filters. These two workloads have opposite physical requirements, OLTP needs row oriented storage so that a full row can be written or fetched in one I/O operation; OLAP needs columnar storage so that a SUM(revenue) query only reads the one column it touches, not every column of every row.

Running analytical queries on your production OLTP database is the foundational mistake. It creates resource contention (your reports slow down writes and vice versa), the schema is normalized in ways that require expensive joins for simple aggregations, and there is no place to put pre computed aggregates safely. The solution is a separate system, a warehouse, optimized for the analytical workload. This separation is the premise of everything else in this guide.

Handle: Sketch the OLTP schema for a survey platform (respondents, surveys, questions, answers, completions). Then sketch what an OLAP friendly representation of the same data would look like for the question "how many completions per survey, by country, by month?"

Rung 2, Beginner ETL vs. ELT and the Data Pipeline.

Cluster: where transformation happens, and why it matters

A data pipeline moves data from a source to a destination, and somewhere along the way it reshapes it. The traditional pattern was ETL: Extract from the source, Transform the data (clean it, reshape it, join it) on a dedicated ETL server, then Load the result into the warehouse. The modern pattern is ELT: Extract, Load the raw data directly into the warehouse, then Transform it using the warehouse's own compute. ELT won because cloud warehouses (BigQuery, Snowflake, Redshift) have effectively unlimited compute and SQL is a better transformation language than bespoke ETL code, and because keeping the raw data available means you can re derive any shape you need without re extracting.

A pipeline has at minimum an extraction step (pull from the source, a Postgres query, an API call, a file export), a load step (write to the warehouse, typically as a raw or staging table), and a transformation step (SQL models that derive the shape analysts need). The orchestrator schedules and sequences these steps, handles retries on failure, and surfaces failures visibly. Understanding this end to end flow, source becomes raw becomes staging becomes mart, is the skeleton every more advanced concept attaches to.

Handle: Write a pseudocode pipeline (or real Python) that extracts the last 24 hours of survey completions from Postgres, writes them as CSV to cloud storage, and loads them into a warehouse staging table. Describe how you'd handle a network failure mid extract.

Rung 3, Novice Dimensional Modeling.

Cluster: facts and dimensions as the analytics lingua franca

Dimensional modeling (introduced by Ralph Kimball) is the dominant paradigm for organizing warehouse data for analytics. The core idea: separate observations (facts) from context (dimensions). A fact table records something that happened, a survey completion, a panel response, a transaction, with a timestamp, foreign keys to all relevant dimensions, and numeric measures (count, revenue, score). A dimension table describes entities, a respondent has a country, age bucket, gender; a panel has a client, a vertical, a target quota. An analyst query joins fact to dimensions and aggregates: "sum of completions by country by month" is.

The canonical arrangement is the star schema: one large fact table in the center with foreign keys pointing outward to denormalized dimension tables. The snowflake schema normalizes dimensions further (country becomes region becomes market), which saves storage but adds joins. For most analytical workloads the star schema wins on query simplicity and performance. Dimensional modeling is the reason warehouse schemas look so different from OLTP schemas, the deliberate denormalization that a relational purist would reject is what makes analytical queries fast and intuitive.

Handle: Design a star schema for the question "which panel segments drive the highest completion rate across surveys, by quarter?" Name all fact and dimension tables and their key columns.

Rung 4, Novice Batch Ingestion Patterns.

Cluster: reliably moving data on a schedule

Batch ingestion is the workhorse of data engineering: at regular intervals (hourly, daily, weekly), extract a chunk of data from a source and load it into the warehouse. The craft is in the details: how do you extract only new or changed records without re scanning the entire source table every run (incremental extraction using a high watermark, the max updated at from the last successful run)? How do you handle a job that fails halfway through without either missing data or duplicating it (idempotency, the job, re run with the same parameters, produces the same result)? How do you backfill historical data when you add a new pipeline or fix a bug in an existing one (partition by date and replay)?

The patterns here are: full refresh (re extract everything, replace the table, simple but expensive at scale), incremental append (extract new rows only, append to the table, efficient but accumulates duplicates if the source updates records), and incremental upsert (extract new and changed rows, merge into the destination, most correct, requires a reliable updated at on the source). The right pattern depends on the source's change tracking capability and the acceptable latency.

Handle: Your source Postgres table has 50 million survey responses with an updated at column. Design an incremental ingestion job: watermark query, extraction query, deduplication strategy, and how you'd handle a backfill when the pipeline was broken for two weeks.

Rung 5, Intermediate Orchestration and dbt Style Transforms.

Cluster: turning a script into a managed, versioned, tested system

A pipeline that runs as a cron job with no monitoring is a liability, when it fails silently, you find out from a client asking why the report is wrong. Orchestration (Airflow, Prefect, Dagster, or dbt Cloud) gives you: a DAG of steps with explicit dependencies (don't run the mart transform until the staging load finishes), retry logic on transient failures, alerting when something breaks, and a UI to see what ran and what didn't.

dbt (data build tool) is the de facto standard for the transformation layer: you write SQL SELECT statements (models), dbt generates the CREATE TABLE or INSERT logic, manages dependencies between models as a DAG, and runs tests (not null, unique, referential integrity, custom assertions) after every build. The key discipline is idempotency: every model, run twice with the same source data, produces the same result. Incremental models extend this with a watermark and a merge strategy. When dbt models are combined with git version control, you get a transformation layer that is reviewed, tested, versioned, and auditable, the same discipline as application code.

Handle: Convert a hand written SQL transformation script into a dbt model. Add three tests: unique primary key, not null on a critical column, and a custom test that asserts completion rates are between 0% and 100%.

Rung 6, Intermediate Streaming and Real Time Pipelines.

Cluster: continuous ingestion and windowed aggregation

Some questions can't wait for the nightly batch: is this survey respondent qualifying in real time? Is the dial curve for this panel filling correctly across the hour? Streaming pipelines process events as they arrive, maintaining running aggregates rather than computing them after the fact. The backbone is typically a message queue (Kafka, Kinesis, Pub/Sub) that decouples event producers from consumers, followed by a stream processor (Flink, Spark Streaming, Kafka Streams, Dataflow) that applies windowed aggregations.

The concepts that trip people up: event time (when the event actually happened) vs. processing time (when the system received it), these diverge when events arrive late; watermarks (a threshold that says "I've seen all events up to time T, it's safe to close the window for T"); windowed aggregation types (tumbling = fixed non overlapping windows, hopping = fixed windows with overlap, session = windows bounded by gaps in activity). Exactly once semantics, ensuring each event is counted exactly once even when producers retry or consumers restart, is the hardest guarantee to achieve and requires coordination between the queue, the processor, and the destination.

Handle: Design a streaming pipeline that computes "completions per panel per 5 minute window" with a 30 second watermark for late arrivals. What is the output schema? How do you handle an event that arrives 3 minutes late?

Rung 7, Advanced Data Quality, Validation & Testing.

Cluster: making the pipeline responsible for the data it produces

Data quality is the hardest unglamorous problem in data engineering. Pipelines fail in silent ways, a source API changes its schema, an upstream process starts producing nulls for a column, a deduplication bug doubles a segment's record count, and the failure propagates downstream into reports and decisions before anyone notices. The discipline is to make the pipeline itself the first consumer of its own data: run assertions after every load, fail loudly when they break, and track quality metrics over time.

The taxonomy: schema tests (column exists, correct type, non null, unique), distribution tests (count of rows in expected range, no column's null rate increased by more than X%), business logic tests (revenue never negative, completion rate 0 100%, foreign keys resolve), and freshness tests (the most recent record is less than N hours old). dbt's test framework handles the first two; custom macros or Python scripts handle the third and fourth. The goal is a quality gate, the pipeline cannot promote data to a downstream layer until tests pass, combined with a quality dashboard that shows trends.

Handle: A staging table for survey completions gains 40% more rows than yesterday's run. Write five assertions that would catch this before it reaches the analyst facing mart: which would fire, and which would need tuning to avoid false positives?

Rung 8, Advanced Data Lineage, Cataloging & Governance.

Cluster: knowing where every field came from and who can see it

A mature warehouse has hundreds of tables and tens of thousands of columns. When a metric changes unexpectedly, someone needs to answer "where does this number come from?", and the answer requires column level lineage: which upstream tables feed this column, through which transforms, built from which source fields. dbt's lineage graph covers the transformation layer; tools like OpenLineage, Marquez, or DataHub extend this upstream into ingestion and downstream into BI tools.

Cataloging is the human facing complement: a searchable index of datasets with descriptions, owners, update frequency, and quality scores, so an analyst can find "the canonical survey completion table" without asking in Slack. Governance is the policy layer: which data is PII and must be masked or deleted on request, which tables require access approval, which datasets have a retention policy. These are not nice to haves when a research company handles personal panel data, they are regulatory requirements. The engineering work is classifying columns at ingestion time, enforcing masking in the transformation layer, and making access controls auditable.

Handle: A client asks "why did the completion count for panel X drop by 12% last Tuesday?" Walk through how you'd use lineage to diagnose this, which system do you look at first, what do you check at each layer?

Rung 9, Expert Warehouse Architecture and Cost Engineering.

Cluster: making the warehouse fast and affordable at scale

Cloud warehouses (BigQuery, Snowflake, Redshift, Databricks SQL) charge by the byte scanned or the compute time consumed. An unoptimized warehouse is expensive and slow; an optimized one is fast and cheap. The levers: partitioning (split large tables by date or another high cardinality column so queries only scan the relevant partition, a query for last week's data scans 1/52nd of a yearly table), clustering/sort keys (physically co locate rows with similar values so range filters skip large blocks), materialized views and pre aggregated tables (pay the compute once, serve many queries), and incremental model strategies in dbt (only process new rows rather than rebuilding from scratch).

When a query is slow, you read the warehouse's query execution plan: which step consumed the most compute? Was it a full table scan that could be avoided with partitioning? Was it a shuffle heavy join that could be avoided with pre joined denormalization? The meta skill is knowing which optimization to reach for first, partition pruning eliminates the most bytes, covering the most common case; clustering is the next tool; materialization is the heaviest investment.

Handle: A BigQuery query scanning a 2TB completions table takes 45 seconds and costs $10 per run. It filters by survey date and aggregates by panel id. What two changes to the table definition would cut both cost and latency, and how would you validate the improvement?

Rung 10, Master Analytics as a Product.

Cluster: treating the warehouse and its outputs as something people depend on

At the top of the ladder, data engineering stops being a technical practice and becomes a product discipline. The warehouse has users, analysts, product managers, clients, who depend on specific tables and metrics being accurate, fresh, and consistently defined. "Revenue" must mean the same thing in every report, every dashboard, every API response. Changes to the underlying models must be communicated before they land, not after a client notices the number changed. SLAs must be defined ("the completions mart is updated by 6 AM UTC every day") and monitored (alert at 7 AM if it isn't).

The semantic layer is the engineering artifact that makes this possible: a single place where metrics are defined as business logic (dbt Metrics, Cube.js, LookML) so that every consumer derives "completion rate" the same way. The client report is the ultimate downstream artifact, the product the entire pipeline exists to produce. Designing it as a product means understanding who reads it, what questions it answers, what the SLA is, and what a "breaking change" looks like from the client's perspective. This rung is where data engineering skill becomes data platform leadership.

Handle: A client has been using a weekly "panel health report" for six months. You need to change the definition of "active respondent" in the underlying model. Design the migration: how do you version the change, communicate it, run old and new definitions in parallel, and cut over without surprising the client?


Part 4. High Level Lesson.

Data Engineering & Warehousing, A Standalone Mini Course.

Data engineering is the work of making data reliable, correctly shaped, and available when someone needs to ask a question. It breaks into three stacked problems: get the data here (ingestion), get it into the right shape (transformation), and make sure it's trustworthy (quality and governance). Each layer depends on the ones below it, a beautifully modeled star schema built on top of unvalidated, undocumented ingestion is a house of cards.

By the end of Level 10 you'll be able to: explain why operational and analytical databases must be separate systems; build ELT pipelines that reliably fill a warehouse; design dimensional (star) schemas that make analytical queries fast and intuitive; build idempotent batch and streaming ingestion; make pipelines responsible for their own data quality; trace any metric back to its source via lineage; tune warehouse cost and performance; and treat the whole thing, warehouse, pipeline, and client report, as a product with users, SLAs, and a release process.

How to use this lesson.

Read the levels in order, each concept exists because the ones above it would collapse without it. After each level, try to explain the "Prove it" exercise out loud before moving on; that's the real test of whether it stuck. Use the Glossary at the end as a quick lookup during our conversation.

The 10 Level Map.

Level 1, OLTP vs. OLAP: Why Analytics Needs Its Own Home.

Capability: You understand that operational and analytical databases serve fundamentally different workloads and must not be the same system. You can explain why a monthly report on production Postgres hurts production performance, and you know a warehouse is where analytics lives, even if you haven't built a pipeline yet.

Concepts in this level's cluster:

Every relational database serves one of two workloads. OLTP (Online Transaction Processing) is what your production database does: thousands of concurrent short transactions, point lookups by primary key, high write throughput, small result sets, and correctness as the primary requirement. OLAP (Online Analytical Processing) is what a warehouse does: a small number of complex queries, full column scans across millions or billions of rows, reads vastly outnumbering writes, and large aggregate result sets. These are opposites along nearly every dimension, optimizing for one makes the other worse.

The incompatibility is physical, not just schematic. Row oriented storage (Postgres, MySQL) stores each row as a contiguous block, so a point lookup fetches one block efficiently, but an aggregation that only needs two of fifty columns still reads every column of every row. Columnar storage (BigQuery, Snowflake, Redshift, ClickHouse) stores each column separately, so reads only the revenue column, often 5% of total data, and because values within a column are similar, compression is dramatic. Columnar layouts are also SIMD friendly: modern CPUs sum many values per cycle, parallelized across hundreds of cores. You cannot index your way out of this: an index accelerates point lookups, not full column scans.

On top of storage, OLTP schemas are normalized to minimize redundancy and preserve transactional integrity, a respondent's country is stored once and referenced through several tables. An analytical query needing that country traverses a join chain (completions becomes respondents becomes demographics becomes geography), which is expensive at scale. Warehouses solve this with deliberate denormalization: the country is duplicated directly onto the fact row or a wide dimension table, trading storage for query speed. Both schemas are "correct", for their respective workloads.

Beyond query shape, there's a contention problem: a long running analytical query on the production database competes for locks and I/O with the application's writes, an accidental can crash the database, and analytics query patterns drown out real operational alerts in monitoring. A read replica is a common half measure, it removes the contention problem but keeps the same row oriented, normalized schema, so the join chain and storage layout problems remain. It's a stopgap, not a warehouse substitute.

The fix is architectural separation: production Postgres for operations, a columnar warehouse for analytics, connected by a pipeline that runs on a schedule. Small companies often conflate the two because the pain arrives slowly, fine at 10K rows, painful at 10M, broken at 100M, so build the separation early, before every tool is wired to production.

Prove it: Sketch the OLTP schema for a survey platform (respondents, surveys, questions, answers, completions). Then sketch what an OLAP friendly representation of the same data would look like for "how many completions per survey, by country, by month?"

Level 2, ETL vs. ELT and the Data Pipeline.

Capability: You can build a simple batch pipeline that extracts from a source, reshapes it, and loads it into a warehouse or file. You know ETL vs. ELT and why modern cloud warehouses favor the latter, and you've used some scheduling mechanism to run it on a cadence. Your pipelines are still fragile, no retry logic, no validation, no idempotency thinking yet.

Concepts in this level's cluster:

A pipeline moves data from source to destination, reshaping it somewhere along the way. ETL (Extract, Transform, Load), the traditional pattern, extracts from the source, transforms on a dedicated server before the warehouse ever sees it, then loads the finished shape. This has real advantages (PII can be stripped before landing, smaller warehouse footprint) but real costs: if the transform logic is wrong, you must re extract from source (which may be slow, rate limited, or gone); the transform code is bespoke and hard to test/version compared to SQL; and it's brittle to source schema changes.

ELT (Extract, Load, Transform), the modern pattern, extracts raw data, loads it into the warehouse untouched, then transforms it there using the warehouse's own compute and SQL (usually via dbt). ELT won because cloud warehouses made compute cheap and elastic, dbt made SQL based transformation manageable at scale, and tools like Fivetran/Airbyte made extraction a commodity. Its big win: the raw layer is preserved, so a wrong transform is just re run, not re extracted; SQL is easier to read, test, and version than custom ETL code; and schema evolution is survivable (a new source column just becomes a new raw column). Its cost: PII lands in the warehouse raw (masking must happen inside, at the staging layer, not before), and storage of raw data has an ongoing cost.

Mature ELT architectures are layered: Raw/Bronze, exact copies of source data, no transformation, the safety net for re derivation, rarely queried directly. Staging/Silver, minimal, consistent cleaning: renamed columns, cast types, deduplication, parsed JSON, metadata columns like loaded at. One staging model per source table. Mart/Gold, business facing fact/dimension tables that analysts and BI tools actually query, built by joining and aggregating staging models. This raw becomes staging becomes mart layering (the "medallion architecture" is the common name for the convention) exists so that when something breaks, you know which layer owns the fix and can re run from there rather than debugging one monolithic script.

A pipeline, at minimum, has extract, load, and (usually) transform/validate/test steps. The orchestrator schedules and sequences these, retries on failure, and surfaces problems. The "modern data stack" is the industry shorthand for the tool categories that make ELT work at scale: extraction (Fivetran/Airbyte/custom scripts), orchestration (Airflow/Prefect/dbt Cloud), warehouse (BigQuery/Snowflake/Redshift), transformation (dbt), and BI/delivery (Looker/Metabase/custom reports). Idempotency and watermark based incremental extraction are introduced here conceptually, the pipeline should be safely re runnable, and it should track the high point of what it already pulled, but the deep mechanics belong to Level 4 (batch craft) and Level 5 (managed orchestration).

Prove it: Write a pseudocode (or real Python) pipeline that extracts the last 24 hours of survey completions from Postgres, writes them as CSV to cloud storage, and loads them into a warehouse staging table. Describe how you'd handle a network failure mid extract.

Level 3, Dimensional Modeling: Facts, Dimensions, Star & Snowflake.

Capability: You can design a fact and dimension schema, sketch a star schema for a real business question, and explain why it beats a normalized OLTP schema for analytics. You still mix slowly changing dimension handling in uniformly, struggle when a "dimension" is secretly a fact, and can't always tell when a snowflake schema is worth the extra joins.

Concepts in this level's cluster:

Dimensional modeling (Ralph Kimball, The Data Warehouse Toolkit) is the dominant paradigm for arranging warehouse data. The core move: separate what happened from what it was about.

A fact table records observations, one row per event at a defined grain. Grain is the single most important concept here: it's the precise statement of what one row means (e.g., "one completed survey response per respondent per survey"). State it explicitly before designing columns, mixing two grains in one table (say, starts and completions with an event type flag) forces every query to filter carefully or get silently wrong counts. Fact tables hold foreign keys to dimensions, degenerate dimensions (low cardinality context stored directly on the fact row, like device type), numeric measures (duration, revenue, count), and the grain's timestamp. They're tall (millions/billions of rows) and narrow (10 30 columns), typically append only.

A dimension table describes an entity that participated in the event, respondent, survey, date, panel, answering who/what/where/when/which. Dimensions are short relative to facts, wide (many descriptive columns), and denormalized: a respondent's country lives directly on dim respondent rather than through a separate geography table.

The star schema arranges one fact table with FKs pointing outward to denormalized dimensions, literally star shaped from above. A query like "completions by country by month" becomes two joins and a GROUP BY: fast, simple, no recursive CTEs. The snowflake schema normalizes dimensions further (country becomes region table becomes market table), saving storage and easing hierarchy updates at the cost of extra joins on every query that crosses the hierarchy. For most analytical workloads, star wins, snowflake earns its keep only for genuinely deep (4+ level), frequently updated hierarchies or where storage cost is meaningful.

Dimensions change over time, and how you handle it is the slowly changing dimension (SCD) decision. Type 1 (overwrite) replaces the old value, simple, but loses history, so a completion's fact row will forever show the respondent's current country even if it was different when the survey happened. Type 2 (add a new row with validity dates) expires the old row and inserts a new one with valid from/valid to; the fact table's FK effectively points to the version that was valid at event time (joined via a condition), preserving full history correctly. This requires a surrogate key, a system generated PK distinct from the natural/source key, because multiple versions of the same entity must coexist. Type 3 (previous value column) stores one level of history; rarely the right choice. For panel data: SCD Type 2 on demographic attributes that affect quota calculations, Type 1 on preference/contact fields meant to reflect current state.

Every warehouse should have one shared dim date table (generate a row per calendar day with year/quarter/month/week/weekday/holiday/fiscal period columns) so joins are on a fast integer date id rather than repeated timestamp truncation in every query. Dimensions and dates shared across multiple fact tables are called conformed dimensions, build one dim date and one dim respondent, not one per mart, or cross mart queries get ambiguous results.

Prove it: Design a star schema for "which panel segments drive the highest completion rate across surveys, by quarter?" Name all fact and dimension tables and their key columns.

Level 4, Data Quality, Validation & Testing.

Capability: You build pipelines that test the data they produce, row counts, null rates, referential integrity, distribution assertions, alerting or failing the job when they break. You know schema tests vs. data tests, and you've debugged at least one silent corruption bug. Novel failures still slip past your tests; you don't yet track quality trends over time.

Concepts in this level's cluster:

Data quality is the hardest unglamorous problem in data engineering because pipelines fail silently, a source API changes shape, a column starts producing nulls, a dedup bug doubles a segment's count, and the failure propagates into client reports before anyone notices. The fix: make the pipeline the first consumer of its own data. Run assertions after every load; fail loudly, not silently; track trends.

The taxonomy: schema tests ("is the structure right?"), column exists, correct type, not null, unique, in an accepted value set; dbt handles these natively via YAML config. Distribution tests ("does the data look right?"), row count within an expected range of yesterday's, a column's null rate hasn't jumped, no column suddenly went all NULL (often a sign the source renamed a field). Business logic tests ("does the data obey domain rules?"), completion rate between 0 100%, revenue never negative, quotas not wildly exceeded, these are the most valuable and the least likely to be written without deliberate effort, because they require domain knowledge. Freshness tests ("is it recent enough?"), the max updated at is less than N hours old; dbt has native source freshness config with warn after/error after thresholds. Referential integrity tests, every FK in a fact table resolves to a real dimension row; a broken FK silently turns a bucket into NULL.

The quality gate pattern blocks promotion to the next layer until tests pass, in dbt this is running after; in Airflow it's an explicit quality gate task between load and mart build steps, wired so the mart step never runs if the gate raises. Binary pass/fail tests miss gradual drift, though, a null rate creeping up 0.1%/week passes every daily test but adds up to a real problem over a month. The complement is a quality metrics table: log null rates, row counts, min/max/mean, FK resolution rate, and freshness lag per day, and build a simple trend dashboard on top.

The hardest failures are silent corruption, cases where the pipeline succeeds and tests pass but the data is still wrong: duplicate rows surviving a buggy dedup step; a source column rename that silently nulls a staging field your model still references by the old name; test/QA respondent records leaking into production data because a new exclusion flag wasn't mapped; or a source ORM migration landing hours after the app code, so your pipeline extracts a mixed old/new shape for a window.

Prove it: A staging table for survey completions gains 40% more rows than yesterday's run. Write five assertions that would catch this before it reaches the analyst facing mart, which would fire, and which would need tuning to avoid false positives?

Level 5, Orchestration and dbt Style Transforms.

Capability: You manage a DAG of dependent pipeline steps with an orchestrator; you write idempotent SQL models where re running produces the same result and backfilling with a date parameter is safe; you use dbt (or equivalent) for version controlled, tested transformation logic with explicit lineage. Incremental logic subtlety, late data, dedup across runs, watermark management, still trips you up, and monitoring isn't tight enough to catch silent lag.

Concepts in this level's cluster:

A pipeline running as an unmonitored cron job is a liability, it fails silently and you find out from an angry client. An orchestrator (Airflow, Prefect, Dagster, dbt Cloud) does four things: schedules runs on a cadence, sequences tasks by explicit dependency, retries transient failures automatically, and observes, providing a UI/log of what ran, what failed, and why. A DAG (Directed Acyclic Graph) is the dependency structure: task B waits for task A, no cycles. Airflow's execution model centers on the execution date, the logical date a run is for, not the wall clock date it actually executes, which is what makes backfill possible: with, Airflow automatically creates runs for every missed past date, and max active runs caps how many run in parallel so the source database isn't hammered.

dbt (data build tool) is the de facto standard for the T in ELT: you write models as SQL SELECTs, dbt infers the dependency DAG from ref calls, generates the CREATE TABLE/MERGE logic, and runs tests after every build. Materialization types: view (no storage, always current, good for staging), table (rebuilt completely each run, swapped in atomically so no partial results are ever queried), incremental (only new/changed rows processed each run via a block and a MERGE or partition replace strategy, the first run builds everything, later runs process just the window), and ephemeral (inlined as a CTE, never physically materialized).

Idempotency is the load bearing property: running a model or pipeline twice with the same inputs must produce the same output as running it once. Full refresh models get this for free (truncate + rebuild). Incremental models need a unique key and MERGE logic, or, for very large tables, an insert overwrite partitioned replace strategy that swaps a whole date partition atomically. Without idempotency, retries duplicate rows and backfills corrupt already correct data.

Late arriving data is the recurring wrinkle: an incremental model that only processes "today" misses events whose true (event) time was yesterday but that arrived late. The standard defensive pattern is a lookback window, reprocess the last 2 3 days on every run, relying on the MERGE key to make re processing safe rather than duplicative.

A concrete backfill after a 21 day bug: fix the bug, then trigger; each day's run re extracts (idempotent, dedup handles overlaps), re runs dbt (idempotent, MERGE or partition replace), and re runs tests, because every step is idempotent, re running previously correct days doesn't corrupt them.

Prove it: Convert a hand written SQL transformation script into a dbt model. Add three tests: unique primary key, not null on a critical column, and a custom test asserting completion rates are between 0% and 100%.

Level 6, Streaming and Real Time Pipelines.

Capability: You understand the architectural gap between batch and streaming and can implement or design the latter with Kafka + Flink/Spark Streaming (or a cloud equivalent). You know event time vs. processing time, watermarks, and windowed aggregation types, and you've handled late arriving/out of order data. Exactly once semantics still trips you up, you may over engineer real time for problems batch would solve, and end to end latency measurement isn't yet second nature.

Concepts in this level's cluster:

Some questions can't wait for the nightly batch, "is this respondent qualifying right now?", "is the dial curve for this launch filling on pace?" Streaming pipelines process events as they arrive, maintaining running aggregates rather than computing them after the fact, so a project manager can see a live dashboard and make a same hour decision (e.g., send a booster invite) that a 6 AM batch report could never support.

The architecture has four parts: producers (application services emitting events, ideally via an outbox pattern, writing to Postgres and publishing to the queue in the same transaction, so events aren't lost); a message queue (Kafka, Kinesis, Pub/Sub), a durable, ordered log that decouples producers from consumers, retaining events for 7 30 days so a slow consumer doesn't block the API; a stream processor (Flink, Spark Structured Streaming, Kafka Streams, Dataflow) that applies transformations and windowed aggregations, this is where most complexity lives; and a sink, BigQuery for near real time analytics, Redis for sub second dashboard reads, or another Kafka topic for downstream consumers.

The concept that trips everyone up: event time (when the thing actually happened) vs. processing time (when the system received/processed it). Batch always queries by event time after all of a period's events have arrived; streaming sees events in processing time order, which can diverge from event time order when events are late or out of order. Windowing by processing time bins events by when the processor happened to be running, if it restarts and catches up on a backlog, 2 PM events get binned into "the 4 PM window," which is wrong. Event time is almost always what you want.

A watermark is the processor's running estimate of "I've seen all events up to time T", when the watermark passes a window's end, that window closes and emits. Watermark lag (how far behind real time the watermark is allowed to sit) is the latency/completeness trade off: tighter lag means lower latency but more late events dropped or misbucketed; looser lag means the opposite. Tune lag to your actual delivery distribution (e.g., mobile clients that batch upload after reconnecting), not to a theoretical minimum.

Windowed aggregation types: tumbling windows are fixed and non overlapping (each event belongs to exactly one window, the standard for dashboards); hopping windows are fixed size but advance more often than their length, so events fall into multiple windows (used for rolling averages); session windows are opened by an event and closed after a gap of inactivity (used for user journey analysis).

Exactly once semantics, each event counted exactly once, never zero or multiple times, is the hardest guarantee, requiring coordination between queue, processor, and sink. The practical alternative for most teams: at least once delivery (retries mean possible duplicates) paired with an idempotent sink, UPSERT keyed by event ID, recomputing an absolute count from all events in the window rather than incrementing, achieves the same practical correctness without the exactly once infrastructure burden.

Streaming is genuinely harder than batch operationally (harder to debug, harder to backfill, harder to monitor). Before reaching for it, ask: is hourly batch actually too slow? Can micro batch (running the batch pipeline every 1 5 minutes) get you close enough? Does the business need justify the ongoing operational cost? The right sequencing is almost always: batch first, micro batch if needed, true streaming only when micro batch is genuinely insufficient.

Prove it: Design a streaming pipeline computing "completions per panel per 5 minute window" with a 30 second watermark for late arrivals. What is the output schema? How do you handle an event that arrives 3 minutes late?

Level 7, Data Lineage, Cataloging & Governance.

Capability: You know where every field in your warehouse came from, source system, pipeline version, transform step, last refresh, and can diagnose "why did this metric change?" by walking the lineage graph rather than guessing. You have a catalog non engineers can use, and you treat PII classification, retention, and access control as engineering concerns. Lineage breaks at system boundaries, the catalog drifts stale under pressure, and governance can feel like overhead.

Concepts in this level's cluster:

A mature warehouse has hundreds of tables and tens of thousands of columns; when a metric moves unexpectedly, someone must answer "where does this number come from?" Table level lineage, which tables feed which other tables, is what dbt's DAG gives you natively ( lists everything downstream of a model, enabling fast impact analysis before you change it). Column level lineage, which specific upstream columns produced a given downstream column, is more granular and requires tooling beyond basic dbt (dbt's own column level lineage in 1.6+, or dedicated tools like OpenLineage, DataHub, Marquez). Cross system lineage spans all the way from a BI dashboard field back through the warehouse to the original source system column, the gold standard, and it requires dedicated tooling because dbt's lineage stops at the transformation layer; the extraction step (a Fivetran connector, a custom Python script) is invisible to it unless you explicitly document it as a dbt source or emit OpenLineage events from the extractor.

The diagnostic payoff is a structured lineage walk: for "completions dropped 12% Tuesday," check the mart (confirm the drop), then staging (same date, if the drop's there too, look further upstream), then raw (if the drop first appears here, the extraction pipeline missed rows), then the source system directly (if rows exist in Postgres but not raw, the pipeline has a bug; if they don't exist in Postgres either, the problem is upstream of you). This walk turns a guessing exercise into a 10 minute diagnosis, but only if you actually know the lineage chain.

The data catalog is the human facing complement: a searchable index of tables/columns/models with descriptions, owner, update frequency, freshness SLA, column level descriptions, usage notes (e.g., "don't divide fact completions rows by fact survey starts rows directly, use the pre computed rate table"), sample queries, and known issues. dbt generates catalog docs from YAML config. Without a catalog, analysts ask in Slack instead of self serving.

Governance is the policy layer, and for a company handling personal panel data it's a regulatory requirement, not a nice to have. PII classification happens at the column level: direct identifiers (email, phone, name) should never reach the mart layer, mask or pseudonymize in staging; quasi identifiers (IP, device fingerprint, zip) get hashed or generalized (zip becomes state); sensitive attributes (age, gender, race, health) are accessible only to approved roles, with access logged; non PII (counts, durations, device type) is unrestricted. Pseudonymization, replacing a direct identifier with a (reversible or irreversible) hash, is the standard mechanism, applied in the staging layer as a structural control, not a policy promise ("we won't expose this to clients" is not a GDPR legal basis). Column masking lets a warehouse show different values to different roles from the same underlying column. Access architecture typically tightens as data flows down: raw layer restricted to service accounts and DBAs, staging to engineers/senior analysts, mart open to all analysts and BI tools, with masking on any still sensitive mart columns.

Retention policies and the right to erasure (GDPR) are the hardest operationally: you can't efficiently DELETE from columnar storage, so common approaches are pseudonymizing at staging (deletion means updating a separate lookup table, not the mart), maintaining a deletion request log that filters excluded IDs out of staging models, or accepting a periodic (e.g., quarterly) full table rewrite for true erasure.

Prove it: A client asks "why did the completion count for panel X drop by 12% last Tuesday?" Walk through how you'd use lineage to diagnose this, which system do you look at first, what do you check at each layer?

Level 8, Warehouse Architecture and Cost Engineering.

Capability: You make deliberate partitioning, clustering, and materialization choices and can justify them in terms of latency and cost. You know that a full scan query on a huge table is expensive by design and you architect to avoid it, and you can read an execution plan to diagnose a slow query. Cost attribution across teams is politically hard even when you can see the bill, and cross warehouse federation stays messy.

Concepts in this level's cluster:

Cloud warehouses charge by bytes scanned or compute time consumed, so an unoptimized warehouse is both slow and expensive, and a well designed one is both fast and cheap, the same levers produce both wins simultaneously. This level goes underneath the columnar storage intuition from Level 1 into concrete engineering levers.

Partitioning splits a large table into physically separate segments by a column's value, typically date, so a query filtering on the partition column skips every non matching partition entirely and never reads it. A query for one day out of a year long table reads roughly 1/365th of the data, regardless of how many other columns it touches. This is the single highest leverage cost/performance lever in a columnar warehouse, it pays for itself immediately on any regularly date filtered table over roughly 10GB. The trap: wrapping the partition column in a function  disables pruning entirely, because the warehouse must evaluate the function on every row before it can decide what to skip, always filter the raw partition column directly.

Clustering (Snowflake's cluster keys, Redshift's sort keys, BigQuery's ) is the second lever: it physically co locates rows with similar values of a column within each partition (it doesn't split into separate files the way partitioning does). A query filtering on both the partition column and a cluster column reads only the fraction of that partition holding the matching values. Clustering effectiveness degrades as new rows are appended out of sorted order; BigQuery auto reclusters in the background, Snowflake needs manual or paid automatic reclustering. Clustering is chosen after partitioning is exhausted as a lever, and (in Snowflake) is fixed at table creation, changing it later requires a full rewrite.

Materialized views and pre aggregated tables pay compute once and serve many queries from the stored result rather than recomputing every time; BigQuery automatically routes qualifying queries to a materialized view at no extra scan cost, and refreshes it as the base table changes. dbt's own config gives you the same idea for any model. The decision of whether to materialize is a frequency question: if the same aggregation runs dozens of times a day, materialize it.

Diagnosing a slow query means reading the execution plan: which stage consumed the most compute/slot time, was there a full table scan that partition pruning should have avoided, was there a heavy shuffle (data moved across machines for a join or aggregation, often from skew or an unbounded aggregation)? In BigQuery, "bytes processed" for a well pruned date filtered query on a date partitioned table should be roughly, if it's not, the WHERE clause isn't hitting the partition column correctly.

BigQuery vs. Snowflake architecture: BigQuery is serverless, you pay per byte scanned ( $5/TB) with no idle cost, storage and compute always separated, slot based compute you can reserve or use on demand; its weak spot is that on demand pricing punishes large unpartitioned exploratory scans. Snowflake uses virtual warehouses, compute clusters you explicitly start/suspend, billed per second running regardless of query volume, giving predictable cost for high concurrency workloads and multi cluster isolation, but an accidentally idle warehouse silently burns money, set auto suspend aggressively. For a smaller team with variable workloads, BigQuery's serverless model is the easier default; Snowflake wins for large teams with predictable, high concurrency, multi cloud needs.

The meta skill: know which optimization to reach for first. Partition pruning eliminates the most bytes and covers the most common case; clustering is the next lever; materialization is the heaviest investment, reserved for frequently repeated queries. Other common traps: on a fact table defeats columnar storage's entire advantage (add a style guide rule against it); joining to a large unpartitioned dimension table scans the whole dimension every time.

Prove it: A BigQuery query scanning a 2TB completions table takes 45 seconds and costs $10 per run, filtering by survey date and aggregating by panel id. What two changes to the table definition would cut both cost and latency, and how would you validate the improvement?

Level 9, Analytics as a Product.

Capability: You treat the warehouse and its outputs as a product with users, SLAs, semantic versioning, and a release process. Metrics are defined once in a semantic layer so "revenue" means the same thing everywhere. You define and monitor data SLAs and have a process for communicating breaking changes before they land, and you've designed a client facing reporting system where the data is the deliverable. Organizational alignment on shared definitions remains the hardest part.

Concepts in this level's cluster:

Every engineering decision earlier in this course, the OLTP/OLAP split, ELT, the star schema, batch and streaming ingestion, quality gates, warehouse tuning, exists to serve one downstream artifact: the thing the client actually receives, typically a report (PDF, CSV/Excel, API response, or dashboard). Treating that as "just an export query" is the mistake: a client who has depended on a Monday report for six months has built process around it, and a silent column rename, metric redefinition, or late delivery breaks their workflow and damages trust exactly like a product outage would.

The root cause of most inconsistent reporting is that "revenue" (or "active respondent," or "completion rate") means slightly different things in different dashboards and conversations, because each was computed by separate ad hoc SQL. The semantic layer (dbt Metrics, Cube.js, LookML, AtScale) is the engineering fix: define each metric once, numerator, denominator, exclusions, dimensions, as version controlled code, and have every dashboard, API, and report derive it from that single definition, so a change is made in one place and every consumer sees the update simultaneously.

Report delivery patterns: CSV/Excel delivery (query the mart, format, email/SFTP, the simplest and most common for research clients); API delivery (REST/GraphQL, appropriate for technical client teams, often backed by cached or pre materialized aggregations); dashboard delivery (a BI tool pointed at the mart, clients self serve while the data team owns mart and metric definitions).

Data SLAs commit to freshness ("delivered by Monday 8 AM ET", which back derives into "the pipeline must finish by 7 AM"), completeness ("covers Monday 00:00 through Sunday 23:59 UTC, handling late arrivals via a lookback window, verified by a row count check before send"), and accuracy ("counts within 0.5% of source ground truth, verified by reconciliation"). SLAs turn a pipeline from an internal convenience into a dependency other systems can plan around, and they require monitoring with alerts, not just definition (a report due at 8 AM that doesn't show up needs someone alerted at 8:30, not a client email at 10).

Treat the report schema as a public API and apply real versioning discipline. Non breaking changes (safe without notice): adding a column, adding a metric, fixing an undercount, adding rows for a new segment. Breaking changes (require advance notice and migration): removing/renaming a column, changing a metric's definition or the report's grain, changing the delivery schedule. The migration pattern: communicate 4 weeks ahead with the rationale and a sample old vs new comparison; run old and new versions in parallel for a validation window (client compares numbers); cut over once validated; keep the old version available for a few weeks post cutover in case issues surface late. In dbt this literally means maintaining rpt x v1.sql and rpt x v2.sql side by side during the parallel period.

A delivery audit log (who received what, when, which version, how many rows, success/failure) is the evidence trail for disputes and the basis for an internal SLA adherence dashboard. Reconciliation before delivery, comparing the warehouse's count for the report period against a direct source system count, and blocking delivery if the discrepancy exceeds a tolerance (e.g., 0.5%), is the last quality gate before the client sees anything; a report delivered an hour late beats a report delivered with wrong numbers.

Prove it: A client has used a weekly panel health report for six months. You need to change the definition of "active respondent" in the underlying model. Design the migration: version the change, communicate it, run old and new definitions in parallel, and cut over without surprising the client.

Level 10, Data Platform Engineering.

Capability: You design the whole platform, ingestion patterns, storage layers, transformation contracts, quality frameworks, lineage infrastructure, cost management, and the organizational model that keeps it working as team and data volume grow. You articulate when Lambda (batch + streaming) architecture is right versus Kappa (streaming only) versus simple batch first. You make build vs buy calls on tooling based on team size and query patterns, and you design for eventual handoff, documented, monitored, nothing that only you understand. What's left to trip you up is organizational, not technical: aligning incentives so data quality is owned by producers, not just consumers, and calibrating platform investment against the marginal value of the next report.

Concepts in this level's cluster:

This level is a synthesis rather than a new technique, it's the judgment layer that decides, for a given team size and data volume, which of the previous nine levels' tools are worth the operational cost right now.

Lambda architecture runs batch and streaming paths in parallel, batch for the complete, eventually consistent historical view; streaming for a fast, approximate real time view that gets reconciled or superseded once the batch layer catches up. It's the right call when you genuinely need both correctness at rest and low latency in the moment, and can afford maintaining two code paths that must agree.

Kappa architecture simplifies to streaming only: everything, including historical reprocessing, runs through the stream processing engine (reprocessing means replaying the log from an earlier offset). It's right when your team has real streaming maturity and doesn't want to maintain two parallel pipelines, but it demands that your stream processor and message queue retention can genuinely stand in for a batch system.

A simple batch first approach, no streaming, no Lambda/Kappa complexity, is correct far more often than infrastructure enthusiasm suggests: a five table Postgres source with 10,000 rows/day doesn't need a streaming pipeline, and a report delivered to one client doesn't need a formal migration process. The craft at this level is recognizing when volume, team size, and client dependency actually justify the next layer of machinery, and not before.

Build vs buy decisions on warehouse, orchestrator, catalog, and BI layer are made against team size, query patterns, and operational cost, not against what's fashionable, a two person data team benefits enormously from managed/serverless choices (BigQuery over self hosted, dbt Cloud over self hosted Airflow) that a twenty person platform team might outgrow.

Data mesh is the organizational counterpoint to a centralized data engineering team: ownership of data as a product is decentralized to domain teams, each responsible for its own pipelines and documented contracts, versus one team owning everything. This is a platform scale organizational decision, not a technology choice, and it only pays off once a single centralized team becomes the bottleneck.

At master level, the data team is treated as a platform team with internal customers, meaning the same discipline this course applied to the client report (Level 9) is applied internally too: documented contracts, monitored SLAs, and a design that survives a handoff to someone who wasn't in the room when it was built. The final, hardest problem is organizational: incentivizing data producers (the teams whose systems generate the source data) to own quality at the point of creation, rather than leaving consumers (analysts, the data team) to catch every problem downstream, and continuously judging how much platform investment the next report or the next order of magnitude of data volume actually justifies.

Prove it: For a system you know (or a hypothetical one at 50 tables, 10M rows/day, 6 clients on weekly reports, 2 analysts), decide: Lambda, Kappa, or batch first, and justify the call. Then make one build vs buy call (warehouse, orchestrator, or catalog) and justify it by team size and query pattern, not by what's popular.

Glossary.
Backfill: Re running a pipeline for a historical date range, either because it was broken or a bug was fixed. Requires the pipeline to be parameterized by date and idempotent.
Batch pipeline: Runs on a fixed schedule, processing data in chunks rather than continuously, the right default unless sub hour latency is a real business need.
BigQuery: Google's serverless columnar warehouse; charges by bytes scanned; partitioning/clustering are the main cost levers; no infrastructure to manage.
Cluster / clustering key: Physical co location of rows with similar values within a partition, to speed filters/joins that don't partition cleanly by date.
Columnar storage: Each column stored contiguously and independently on disk; analytical queries read only the columns they touch.
Conformed dimension: A dimension table (e.g., dim date) shared across multiple fact tables so cross fact joins stay unambiguous.
DAG (Directed Acyclic Graph): A set of tasks with explicit, cycle free dependencies; how orchestrators and dbt model execution order.
Data catalog: A searchable inventory of datasets with descriptions, owners, freshness, and quality info, the discovery layer for a warehouse.
Data lake: Cheap object storage (S3/GCS) holding raw/semi structured data before warehouse transformation; a "lakehouse" combines lake storage with warehouse grade query engines.
Data lineage: Tracing a field or metric back to its origin, source system, ingestion job, transform step, model version.
Data mart: A subject oriented, consumer facing subset of the warehouse.
Data mesh: Decentralized data ownership by domain teams, each producing data as a documented product, vs. one centralized team owning everything.
Data SLA: A commitment on freshness, completeness, and accuracy for a data asset.
dbt (data build tool): Framework for SQL based models with dependency management, tests, docs, and incremental loading; operates on the T in ELT.
Deduplication: Removing/collapsing duplicate records (retried inserts, CDC replays); via, ROW NUMBER windowing, or MERGE.
Dimension table: Descriptive attributes about entities (respondent, survey, date, panel); wide, relatively small, denormalized.
ELT: Extract, Load, Transform, raw data lands first, transformation happens inside the warehouse via SQL.
ETL: Extract, Transform, Load, transformation happens before the warehouse ever sees the data.
Event time: When an event actually occurred, as opposed to processing time.
Exactly once semantics: Guarantee that each streaming event is processed exactly once; requires coordination across queue, processor, and sink.
Fact table: Records observations at a defined grain, FKs to dimensions plus numeric measures; tall and narrow.
Freshness: How recent the most recent record is relative to now; often the first sign a pipeline broke.
Full refresh: Truncate and reload the entire destination table every run; simple, always correct, expensive at scale.
Grain: The precise definition of what one row in a fact table represents.
High watermark: A bookmark (usually max updated at) recording where the last successful extraction left off.
Idempotency: Running a pipeline multiple times with the same inputs produces the same result as running it once.
Incremental model: A dbt model that processes only new/changed rows each run via a watermark and merge/upsert logic.
Late arriving data: Records that arrive after their event time processing window has already closed.
Lookup table: A small reference table mapping codes to human readable values; often a dimension table.
Materialization: Computing a query and storing the result as a physical table rather than a view.
Medallion architecture: Bronze (raw) / Silver (staging) / Gold (mart) layering convention.
OLAP: Analytical workload, full column scans, aggregations, complex joins, few concurrent writers.
OLTP: Operational workload, many concurrent short transactions, point lookups, normalized schema.
Orchestrator: Schedules, sequences, retries, and monitors pipeline tasks per a DAG (Airflow, Prefect, Dagster, dbt Cloud).
Partition / partitioning: Splitting a table by a column's value (usually date) so matching filter queries skip non matching partitions entirely.
Pipeline: An automated sequence moving data from source to destination, optionally transforming it, at minimum extract + load.
Processing time: When a streaming system received/processed an event, as opposed to event time.
Raw layer / staging layer: Raw = exact source copy, no transformation. Staging = typed, cleaned, minimally reshaped, one model per source table.
Semantic layer: Defines business metrics once as code (dbt Metrics, Cube.js, LookML), served consistently to all consumers.
Slowly Changing Dimension (SCD): Type 1 overwrites (loses history); Type 2 adds a new row with validity dates (preserves history); Type 3 adds a "previous value" column (rarely right).
Snowflake (schema): Normalized dimension tables (adds joins, saves storage). Snowflake (product): a cloud warehouse with separated compute/storage via virtual warehouses.
Star schema: One fact table surrounded by denormalized dimension tables, the standard analytical layout.
Stream processing: Continuous computation over data as it arrives (Flink, Spark Structured Streaming, Kafka Streams, Dataflow).
Surrogate key: A system generated PK for a dimension, distinct from the natural/source key; required for SCD Type 2.
Transformation: Any operation changing shape, type, grain, or content of data; in ELT, SQL models running inside the warehouse.
Upsert / MERGE: Insert if the key doesn't exist, update if it does, the core operation for incremental models.
Watermark: A progressing threshold marking "all events up to time T have been seen"; used to safely close streaming windows or bound incremental extraction.
Window (streaming): Tumbling (fixed, non overlapping), hopping (fixed, overlapping via a shorter advance), or session (bounded by inactivity gaps).
Workflow / DAG run: One execution instance of a DAG, parameterized by execution date, producing a log of task outcomes.


Part 5. Oltp Vs Olap.

L01, OLTP vs. OLAP: Why Analytics Needs Its Own Home.
The foundational split: operational databases are built for transactions; analytical databases are built for questions, and trying to serve both workloads from one system breaks both.

Tier: Beginner Lesson handle: Sketch an OLTP schema and a warehouse friendly schema for the same survey completion domain; explain why you can't run the analytical query directly on the transactional database.

Intuition.

Picture a panel company running a tracking study. The operational system records every survey completion in real time: a row is inserted when a respondent submits, updated when quality checks pass, and occasionally deleted when a duplicate is flagged. Meanwhile, the client is waiting for a weekly report: "how many completions per demographic segment, by survey wave, across the last 90 days?" The operations team tries to run the report directly on the production Postgres database. Postgres starts scanning tens of millions of rows. Completion inserts slow down. Response times climb. The quality check updates start timing out. The client's report takes 40 minutes to generate and the survey platform is degraded the whole time.

This is not a query optimization problem. It is an architecture problem. The two workloads have fundamentally incompatible requirements, and no amount of indexing will reconcile them. The solution is to separate them into two systems, each built for its workload. That separation, transactional database for operations, warehouse for analytics, is the premise of this entire guide.

What's Actually Happening.

The two workloads defined.

OLTP, Online Transaction Processing is what your production database does all day:
Thousands of concurrent short transactions (inserts, updates, deletes)
Point lookups by primary key:
High write throughput: hundreds of inserts per second during a survey wave
Data consistency as the primary requirement, every transaction must succeed or fail atomically
Small result sets: a single row, or a handful of rows, per query

OLAP, Online Analytical Processing is what your warehouse does:
A small number of complex queries running concurrently (often fewer than 10)
Full column scans across millions or billions of rows:
Reads vastly outnumber writes; data is typically append only or batch updated
Query latency matters, but not at the sub millisecond level OLTP requires
Large result aggregates: a query might read 50 million rows to produce a 200 row summary

The workloads are opposites along almost every dimension. Optimizing for one means making the other worse.

Why storage layout is the root cause.

The incompatibility runs deeper than "OLTP has a different schema." It is physical.

Row oriented storage (Postgres, MySQL, SQL Server in default mode): each row is stored as a contiguous block on disk. When you read, the disk fetches the block containing row 42 and returns all its columns. Fast for point lookups. For an analytical query that needs only country and completion date across 50 million rows, you still read every column of every row, that is enormous I/O for data you immediately discard.

Columnar storage (BigQuery, Snowflake, Redshift, ClickHouse): each column is stored as a contiguous block on disk, independently of other columns. When you run, the engine reads only the revenue column from disk, perhaps 5% of the total data. Columnar storage also enables very high compression (values in a column are often similar), further reducing I/O. Writes are slower and more complex (each insert must append to many column files), but analytical reads are vastly faster.

This is why you cannot solve the problem by just "adding indexes" to Postgres. An index helps you find specific rows. Analytics doesn't want specific rows, it wants summaries across entire columns. Columnar storage is purpose built for that; row storage is not.

The query shape problem.

Beyond storage, OLTP schemas are normalized to minimize redundancy. The survey completion record links to respondent IDs, which link to demographic records, which link to geography records. This is correct for transactional integrity, a respondent's country is stored once and referenced everywhere. But an analytical query that needs country must traverse a chain of joins. On a billion rows, that join chain is expensive even in a columnar warehouse.

Warehouses solve this by denormalization: the respondent's country is stored directly on the completion fact row (or on a denormalized dimension table that's joined once). You trade storage (country is stored many times) for query speed (the join is eliminated or trivial). The normalized OLTP schema and the denormalized analytical schema are both correct, for their respective workloads.

The contention problem.

Even if Postgres were magically fast at analytical queries, running analytics on the production database creates operational risk:
A long running report query holds locks or consumes I/O bandwidth, interfering with survey completions being recorded
An analyst's accidental on a large table can saturate memory and crash the database
Analytical query patterns (full table scans, no useful index) show up as "slow queries" in the monitoring dashboard, drowning out real operational problems
Read replicas partially help but don't solve the schema mismatch or the lock contention during write heavy periods

The correct answer is a separate system. Analytics happens on the warehouse; operations happen on the transactional database. Data flows from OLTP to OLAP on a schedule (the pipeline), but the two systems don't share resources.

The typical architecture.

The pipeline runs every hour or nightly, pulling new completions from Postgres and loading them into the warehouse in an analytics friendly shape. The warehouse answers all analytical questions; the production database handles all operational requests.

The Workflow.

Step 1: Identify the analytical queries you need to support.

Before building anything, write out the five or ten business questions the warehouse must answer. Example:
"How many completions per panel, broken down by country and demographic quota bucket, for each survey wave?"
"What is the median response time and completion rate per survey per device type, over the last 12 months?"
"Which respondents are at risk of being over surveyed (completed more than 3 surveys in 30 days)?"

These questions define the analytical query patterns, which define the schema.

Step 2: Identify the OLTP source tables.

For each question, trace back to the tables in the operational database that hold the raw data. Note the join chains, the column types, the update patterns, and the volume (how many rows, how fast does the table grow).

Step 3: Design the warehouse schema.

For each analytical query, design a schema that answers it in one or two joins from a central fact table. Denormalize dimension data so queries don't traverse long join chains. (L03 covers this in depth.)

Step 4: Build the pipeline.

Extract from OLTP, transform into the warehouse schema, load into the warehouse. (L04 covers batch ingestion; L05 covers streaming.)

Step 5: Validate that analytics no longer touches the production database.

Every analytical query should hit the warehouse. Production database connections should come only from the operational application and from the pipeline's extraction step (which runs off peak and reads only new rows).

Produce the Artifact.

The handle for this lesson is a schema comparison document with two parts:

Part 1, OLTP schema sketch. Draw the normalized tables your survey platform would use operationally: respondents, panels, surveys, questions, answers, completions, quality flags. For each table, list 5, 10 key columns with types. Show the foreign key relationships.

Part 2, Analytical query test. Write this query on your OLTP schema:

Identify: how many joins? How many rows scanned? Which indexes would help and which wouldn't?

Part 3, Warehouse sketch. Describe the warehouse schema that would make this query a single join. What columns would you denormalize directly onto fact completions? What columns would live on dim respondent?

Pitfalls.

Pitfall 1: "We'll just use a read replica."

A read replica gives you a second copy of the same row oriented, normalized schema with the same query performance characteristics. It solves the contention problem (analytical queries no longer block writes) but not the schema problem (the query still crosses ten joins) or the storage layout problem (still row oriented). Read replicas are a stopgap, not a warehouse substitute.

Pitfall 2: "Our data is small enough that it doesn't matter."

Small companies are the ones most likely to conflate OLTP and OLAP because the pain arrives slowly. At 10,000 completions the report runs in 2 seconds on production. At 10 million it takes 3 minutes. At 100 million it times out. By the time the pain is severe, migration is expensive because every analyst tool is pointed at the production database. Build the separation early.

Pitfall 3: Adding OLAP indexes to an OLTP database.

Full table scan style analytical queries (aggregations across all rows) cannot be efficiently indexed in a row oriented system. You can add a partial index that covers a specific filter, but you cannot index your way to columnar scan performance on a row store. Indexes help point lookups; analytics is not a point lookup.

Pitfall 4: Using the warehouse for operational queries.

The reverse mistake: routing application queries ("is this respondent eligible for this survey right now?") through the warehouse. Warehouses have high per query latency (seconds, not milliseconds) and are designed for complex aggregations, not point lookups. Keep operational queries on the OLTP database.

Pitfall 5: Defining "OLAP" as a specific product.

OLAP is a workload pattern, not a vendor. BigQuery, Snowflake, Redshift, ClickHouse, and DuckDB are all columnar OLAP engines with different cost models and operational characteristics. The choice between them is a Rung 8 decision; at this rung, what matters is understanding why you need a separate system, not which one.

Terms Used.
OLTP: Workload of an operational database, high concurrency short transactions, row level point operations, normalized schema.
OLAP: Workload of an analytical database, complex aggregations across many rows, columnar storage, denormalized schema.
Columnar storage: Storing each column of a table separately on disk, enabling efficient scans of individual columns without reading the entire row.
Row oriented storage: Storing each row contiguously on disk, enabling efficient row fetches but expensive column scans.
Denormalization: Deliberately duplicating data from related tables into a single table to reduce join complexity at query time.
Read replica: A synchronized copy of a production database that handles read queries. Same schema and storage layout as primary; not a warehouse.
Star schema: The analytical schema pattern with a central fact table and surrounding dimension tables, covered fully in L03.

Going Deeper.

Read: Martin Kleppmann, Designing Data Intensive Applications, Chapter 3: "Storage and Retrieval", the best technical explanation of why columnar storage is faster for analytics.

Read: The Kimball Group's The Data Warehouse Toolkit, Chapter 1, the original articulation of the analytical vs. operational split, still the clearest.

Practice: Run on the analytical query in the artifact exercise against a Postgres table with at least 1 million rows. Look at "rows" (estimated vs. actual) and "Buffers: shared hit." This makes the scan cost visceral.

Bridge to L02, ETL vs. ELT and the Modern Data Stack:

You now understand why the warehouse exists: a separate columnar system that can serve analytical queries without disrupting operations. The next question is: how does data get from the OLTP database into the warehouse? That is the pipeline, and the first design decision in any pipeline is where transformation happens, before loading (ETL) or inside the warehouse after loading (ELT). The modern answer is almost always ELT, and L02 explains why and shows you the anatomy of the pipeline end to end.


Part 6. Etl Vs Elt.

L02, ETL vs. ELT and the Modern Data Stack.
Where the transformation lives changes everything: ETL transforms data before it lands; ELT lands the raw data first and transforms it inside the warehouse, and the modern stack has a strong preference for the latter.

Tier: Beginner Lesson handle: Build a pseudocode or real ELT pipeline for one source; describe the layers it passes through (raw becomes staging becomes mart) and why each exists.

Intuition.

Imagine you're moving apartments. One approach: pack every item into labeled, pre sorted boxes at the old place, then unpack each box directly into the right drawer at the new place. Another approach: throw everything into the moving truck now, and sort it out once you're at the new place with space to spread things out.

The first approach (ETL) is careful and produces a clean result, but it's slow and you can't start moving until everything is sorted. If you realize halfway through that you sorted it wrong, you have to undo it all. The second approach (ELT) gets the data to its destination fast, keeps the raw record of what you had, and lets you sort in a more comfortable environment with better tools. If you realize the sorting logic was wrong, you sort again, the raw stuff is still there.

Cloud data warehouses made ELT the dominant pattern because they provide the "comfortable environment", effectively infinite compute and SQL as a first class transformation language.

What's Actually Happening.

ETL: the traditional approach.

ETL stands for Extract, Transform, Load. The word order is the process order:
Extract: Pull data from the source system (Postgres, API, file).
Transform: On a dedicated ETL server or service, clean the data, rename columns, join tables, compute derived fields, filter bad rows, all before the data reaches the warehouse.
Load: Write the already transformed data into the warehouse in its final shape.

ETL was the standard approach from the 1990s through roughly 2015 because warehouse compute was expensive and storage was the bottleneck. You did not want to land raw, messy data in an expensive Oracle Exadata system and run transforms there; you cleaned it up first on cheaper hardware.

ETL has real advantages:
Privacy/compliance: you can strip PII before it ever lands in the warehouse
Source system protection: the warehouse never sees the raw shape of the operational database, which can be important for vendor contracts or security boundaries
Small warehouse footprint: only transformed data is stored

Its disadvantages are significant:
Raw data is lost: if your transformation logic is wrong, you have to re extract from the source (which may be expensive, or the source may not retain history)
ETL code is bespoke and hard to test: Java/Python transformation code outside the warehouse is harder to version, test, and run iteratively than SQL inside the warehouse
Brittle: a change in the source schema breaks the ETL job at the transformation step, often producing an opaque error

ELT: the modern approach.

ELT stands for Extract, Load, Transform. The process order:
Extract: Pull data from the source, ideally raw, exactly as it came, including columns you don't yet know you need.
Load: Write the raw data into a landing zone in the warehouse (typically a "raw" or "bronze" schema). No transformation yet.
Transform: Inside the warehouse, using SQL (via dbt or raw SQL scripts), derive the shapes analysts need.

ELT became dominant when three things converged: cloud warehouses (BigQuery, Snowflake, Redshift) made compute cheap and elastic; dbt made warehouse internal SQL transformation manageable at scale; and Fivetran/Airbyte/Stitch made extraction a commodity. The raw landing layer is now cheap to store (cloud object storage is near free) and the transformation layer is fast to run (warehouse compute is parallelized).

ELT advantages:
Raw data is preserved: if the transformation is wrong, re run the transformation job, the raw data is still there
SQL is the transformation language: easier to read, test, version control, and run iteratively than bespoke ETL code
Iterative development: analysts can prototype transforms directly against the raw layer without re extracting
Schema evolution is survivable: if the source adds a column, the raw table gains a new column and downstream models can be updated without re extracting

ELT disadvantages:
PII lands in the warehouse: if the source contains sensitive data, it enters the warehouse raw, requiring masking or access controls at the raw layer (not before)
Warehouse costs raw storage: raw tables are retained indefinitely, which has a cost
Transformation bugs produce stale marts: if a mart model is wrong, clients see bad data until the model is fixed and re run

The layered architecture: raw becomes staging becomes mart.

Most mature ELT architectures layer the warehouse into zones:

Raw layer: Exact copies of source tables as they arrived. No column renaming, no type casting, no filtering. Every column from the source is kept. This layer is append only or full refresh; it is the source of truth for re derivation. Raw tables are typically never directly queried by analysts.

Staging layer: Applies minimal, consistent cleaning: rename columns to warehouse conventions (snake case, consistent suffixes), cast types (string to DATE), deduplicate exact duplicates, parse JSON blobs, add metadata columns ( loaded at, source). One staging model per source table. Staging models are still fairly close to source shape, they haven't been joined or aggregated yet.

Mart layer: Business facing models. Dimensional models (fact + dimension tables), aggregates, report tables. This is what analysts and BI tools query. Mart models join across staging models, compute business logic (completion rate = completions / starts), and produce the shape clients expect. These models change when business requirements change; when they do, they're re derived from staging, which is derived from raw.

The modern data stack.

"Modern data stack" (MDS) is the industry term for the tool set that enables ELT at scale:
Extraction layer: Fivetran, Airbyte, or Singer connectors for commodity sources; custom Python for proprietary sources
Orchestration: dbt Cloud (if dbt first), Airflow, Prefect, or Dagster for more complex DAGs
Warehouse: BigQuery, Snowflake, or Redshift (all columnar, all cloud, all support ELT natively)
Transformation: dbt (the de facto standard, SQL models, tests, documentation, lineage)
BI / delivery: Looker, Metabase, Mode, or a custom client report (L10)

For a founding engineer context at a research company, the practical stack might be: Python extraction scripts + Airflow on a small instance, raw/staging/mart layers in BigQuery, dbt for transforms, and a custom client report generated from mart tables.

The Workflow.

Step 1: Inventory your sources.

For each source, note: connection method (Postgres, REST API, CSV), volume (rows/day), change pattern (append only, update in place, delete+reinsert), PII presence, and latency requirement (nightly is fine? Or do analysts need hourly?).

Step 2: Build the extraction job.

For a Postgres source, the extraction query is typically:

Step 3: Load to raw layer.

Write the extracted rows as is to the raw table. Use INSERT for append only sources, or MERGE/UPSERT for sources where records are updated.

Step 4: Build staging models in dbt.

Step 5: Build mart models.

Step 6: Schedule and monitor.

Orchestrate the extraction becomes load becomes dbt run sequence. Set alerts for failures. Track freshness of the mart layer.

Produce the Artifact.

Write an ELT pipeline design document covering:
Source inventory: list two sources (e.g., Postgres completions table and a REST API for panel metadata), their update patterns, volumes, and any PII columns.
Extraction design: for each source, the extraction query or API call, the watermark strategy, and the target raw table schema.
Staging model: write the dbt SQL for one staging model, showing type casts, column renames, and any deduplication.
Layer diagram: a simple ASCII or drawn diagram showing raw becomes staging becomes mart flow.
What happens on failure: if the extraction job fails halfway through, what state is the system in? What happens on the next run? Is any data lost or duplicated?

Pitfalls.

Pitfall 1: Skipping the raw layer and writing transformed data directly.

The raw layer is your safety net. If you transform before storing, a bug in your transformation logic means you must re extract from the source, which may be unavailable, expensive, or rate limited. The raw layer costs almost nothing in a cloud warehouse and saves enormous pain.

Pitfall 2: One monolithic pipeline script instead of layers.

A single Python script that extracts, transforms, and loads in one function is impossible to debug, impossible to rerun partially, and impossible to test. The layered architecture (raw, staging, mart) exists specifically so that when something breaks, you can identify which layer has the problem and re run from there.

Pitfall 3: Not handling schema evolution.

Sources change their schemas. A new column appears, a column is renamed, a type changes from integer to string. If your extraction job has a hardcoded column list, it breaks or silently misses the new column. Best practice: into the raw layer (or use a wide schema with JSON for unexpected columns), and let the staging model explicitly select and cast what it needs.

Pitfall 4: Treating dbt as optional "nice to have."

dbt is the version control, testing, documentation, and dependency management layer for your transformation code. Without it, transformation logic lives in ad hoc SQL scripts with no tests, no documentation, and no dependency tracking. A team of two can manage this for six months; after that, it becomes a maintenance liability.

Pitfall 5: PII in the raw layer with no access controls.

If you land raw Postgres data that includes email addresses, phone numbers, or other PII into the warehouse, the raw layer now contains PII. This is not automatically wrong (ELT requires it), but it requires that the raw layer is access controlled, only the pipeline service account and a DBA can read it, not every analyst. The staging model is where you apply masking or pseudonymization before data becomes broadly accessible.

Terms Used.
ETL: Extract, Transform, Load, traditional pattern where transformation happens before loading into the warehouse.
ELT: Extract, Load, Transform, modern pattern where raw data lands first, transformation happens inside the warehouse.
Raw layer: First landing zone in the warehouse; exact copy of source data, no transformation applied.
Staging layer: Cleaned and typed version of source data; one model per source table; minimal business logic.
Mart layer: Business facing tables shaped for analytical queries; fact and dimension tables; analyst facing.
dbt: Data build tool, manages SQL transformation models as a version controlled, tested DAG.
Watermark: A bookmark (typically the max updated at) that marks the point in the source data that was last extracted.
Idempotency: The pipeline can be re run with the same parameters and produce the same result without creating duplicates.

Going Deeper.

Read: The dbt documentation's "Best Practices" guide, especially the section on project structure (raw/staging/mart convention) and model materialization.

Explore: Airbyte's connector catalog, even if you don't use Airbyte, understanding what extraction connectors handle (schema detection, incremental sync, normalization) helps you build better custom extractors.

Practice: Set up a local dbt project with DuckDB (zero infrastructure, free) and model a small dataset through raw becomes staging becomes mart layers. Run and watch what breaks.

Bridge to L03, Dimensional Modeling:

You now know how data flows from source to warehouse (ELT) and how it's organized in layers (raw, staging, mart). The next question is: what shape should the mart layer actually be in? The mart is where analysts run queries, and the shape that makes analytical queries fast and intuitive is the dimensional model, facts and dimensions arranged in a star schema. L03 teaches you how to design that shape from a business question.


Part 7. Dimensional Modeling.

L03, Dimensional Modeling: Facts, Dimensions, Star & Snowflake.
The analytical schema idiom: separate what happened (facts) from what it was about (dimensions), then arrange them so any slice and dice query is a single join away.

Tier: Novice Lesson handle: Design a complete star schema for a survey panel delivery system, at least one fact table and four dimension tables, with explicit grain, foreign keys, and the analytical query it enables.

Intuition.

You have a million survey completion records. A client asks: "Give me completions by country, by age bracket, by survey wave, and by device type, for the last quarter." On the OLTP schema this requires five joins across six tables. On a well designed dimensional model it's one or two joins and a GROUP BY.

Dimensional modeling (introduced by Ralph Kimball in The Data Warehouse Toolkit) is the answer to the question "how do I arrange data so that any slice and dice analytical query is trivial to write and fast to run?" The insight is simple: analytical questions always have two parts, what happened (the measurement) and in what context (the dimensions). Separate those two parts into two kinds of tables, and you get a shape that serves virtually any analytical query efficiently.

What's Actually Happening.

Fact tables: things that happened.

A fact table records events or measurements. One row = one thing that happened at a specific grain.

Grain is the most important concept in dimensional modeling. It is the precise definition of what one row represents. The grain of fact completions might be: one completed survey response per respondent per survey, with one row per completion event. The grain must be stated explicitly before you start designing columns. If you mix two different grains in one table (e.g., completion events and start events), every query becomes ambiguous.

A fact table contains:
Foreign keys to dimension tables (all context lives in dimensions, not the fact table)
Degenerate dimensions: low cardinality context that doesn't need its own dimension table (e.g., device type VARCHAR, is mobile BOOLEAN)
Numeric measures: the things you aggregate (duration seconds, quota count, revenue cents)
The grain timestamp: when the event happened

Fact tables are typically:
Tall: millions or billions of rows
Narrow: 10, 30 columns, mostly keys and measures
Append only or insert heavy: events are recorded, not updated

Dimension tables: context for what happened.

A dimension table describes an entity that participated in or characterized an event. Dimension tables answer the "who, what, where, when, which" questions.

Examples for a survey platform:
dim respondent: respondent id, country, region, age bucket, gender, panel tenure days, language
dim survey: survey id, panel id, client id, wave number, survey length category, topic vertical
dim date: date id, date day, year, quarter, month, week of year, day of week, is weekend, is holiday
dim panel: panel id, client name, panel type, target n, launch date, methodology

Dimension tables are:
Short: hundreds to millions of rows (much fewer than fact tables)
Wide: many columns, all descriptive attributes
Denormalized: the respondent's country is stored directly on dim respondent, not in a separate geography table linked by FK (that's the snowflake schema; more on that below)
Updated in place or via SCD: when a respondent changes country, you update the row (SCD Type 1) or add a new row with validity dates (SCD Type 2)

The star schema.

Arrange one fact table with foreign keys pointing outward to denormalized dimension tables. From above, the structure looks like a star:

A query that answers "completions by country by month" is:

Two joins, one aggregation. No subqueries, no recursive joins, no complex CTEs. This is the payoff of dimensional modeling.

The snowflake schema: when to normalize dimensions.

A snowflake schema normalizes dimensions further. Instead of dim respondent storing country and region as strings, it stores a country id FK pointing to a dim country table, which stores a region id FK pointing to a dim region table.

Advantages of snowflake:
Less storage (country name stored once, not once per respondent)
Easier to update the country hierarchy without changing respondent records
Natural for dimensions that are genuinely hierarchical (geography, product category tree)

Disadvantages:
Every query across the hierarchy adds joins (country becomes region becomes market requires three joins on top of the fact join)
More complex to understand and maintain
Most columnar warehouses are fast enough that the star schema's storage overhead is not meaningful

When to use snowflake: when a dimension has a genuine, deep hierarchy (4+ levels) that is updated frequently (e.g., a product category tree), or when storage costs are meaningful and the dimension is very large. For most research/panel contexts, the star schema wins.

Slowly changing dimensions (SCDs).

Dimensions change over time. A respondent changes country. A panel changes client. A survey wave is extended. How you handle this determines whether historical analysis is correct.

SCD Type 1, Overwrite: Update the existing row. Simple. Loses history. The fact table row will forever reflect the current country, not the country at the time of the completion. Wrong for any historical analysis that cares about the attribute at the time of the event.

SCD Type 2, Add a new row with validity dates: When an attribute changes, expire the current row  and add a new row. The fact table's FK always points to a specific version of the dimension. Historical analysis is correct because the completion's FK points to the row that was valid at the time.

SCD Type 2 fact join:

SCD Type 3, Add a "previous value" column: Add previous country to the dimension. Stores one level of history. Works for specific "current vs. previous" comparisons but doesn't scale to arbitrary history. Rarely the right choice.

For most panel contexts: SCD Type 2 on demographic attributes that affect quota calculations; SCD Type 1 on contact/preference attributes that are always meant to reflect current state.

The date dimension: build it once, use it everywhere.

Every analytical warehouse should have a dim date table. Generate one row per calendar day, from the earliest possible event date to a few years in the future:

Joining on date id (an integer) is faster than truncating timestamps in the query. Computed attributes (is weekend, fiscal quarter) are stored in the table rather than computed in every query.

The Workflow.

Step 1: Start with the business question.

Before designing any tables, write down three analytical queries the business needs to answer. The grain of the fact table is defined by the most granular event those queries need.

Example questions:
"How many completions per panel per survey wave, broken down by country and age bracket?"
"What is the average completion rate (completions / starts) by device type by month?"
"Which respondents have completed fewer than 3 surveys in the last 90 days and are eligible for re contact?"

Step 2: Define the grain.

The grain of fact completions = "one completed survey session per respondent per survey." One row = one completion. This means:
A respondent who completes 3 surveys = 3 rows
A survey with 500 completions = 500 rows
Partial completions (started but not finished) = NOT in this table (they go in fact survey starts)

Step 3: Identify the dimensions.

For each business question, identify what context is needed. Each unique entity type becomes a dimension table:
Respondent (who completed)
Survey (which survey was completed)
Date (when)
Panel (which panel the survey belongs to)

Step 4: Design dimension tables.

For each dimension: write the natural key (source system ID), decide on surrogate key (use a surrogate key if you need SCD Type 2), list all descriptive attributes, decide SCD type for each attribute.

Step 5: Design the fact table.

FKs to all dimensions + numeric measures + grain timestamp. No descriptive text (that goes in dimensions). No computed ratios (completion rate = completions/starts; this requires two fact rows, not a ratio column).

Step 6: Validate against the business questions.

For each business question, write the SQL query against your schema. If it requires more than 3 joins, consider whether you're missing a dimension or need to denormalize further.

Produce the Artifact.

Design a complete star schema for a panel delivery system:

Required tables:
fact completions, grain: one completion per respondent per survey
fact survey starts, grain: one session start per respondent per survey (different grain from completions!)
dim respondent, with at least 8 columns; note which are SCD Type 1 vs. Type 2
dim survey, include wave number, panel FK, methodology type
dim panel, include client name, target N, panel type
dim date, at least 10 columns

For each table, write: the CREATE TABLE DDL (or a column list with types), the grain statement for fact tables, and the SCD type for each dimension attribute.

Then write this query against your schema:

If it needs more than 3 joins, revise your schema.

Pitfalls.

Pitfall 1: Mixing grains in one fact table.

Putting survey starts AND completions in the same fact table with an event type column. Every aggregation now requires a WHERE clause, analysts forget it, and counts are wrong. Keep grains separate. A completion rate query joins fact completions to fact survey starts on respondent + survey.

Pitfall 2: Putting measures in dimension tables.

Storing total completions to date on dim respondent. This is a measure that changes daily; it belongs in a fact aggregate or a daily snapshot fact table, not a dimension. Dimension attributes are descriptive and relatively static.

Pitfall 3: Skipping the surrogate key when you need SCD Type 2.

If you use the natural key (respondent id from the source system) as your dimension PK, you can only have one row per respondent. SCD Type 2 requires a surrogate key (a system generated integer) so that multiple versions of the same respondent can coexist with different valid dates.

Pitfall 4: Too much snowflaking.

Normalizing country out of dim respondent into dim country, then normalizing region out of dim country into dim region. Now every query that needs country AND region needs an extra two joins. In a columnar warehouse with pre computed statistics, this rarely pays off. Start with a star schema and snowflake only when you have a specific reason.

Pitfall 5: No conformed dimensions.

Building dim date separately for each mart (one for completions, one for panel ops, one for billing). Now a query that joins across marts gets ambiguous results because the date definitions diverge. One dim date, shared across all marts. Same for dim respondent if respondents appear in multiple fact tables.

Terms Used.
Fact table: Table recording events or measurements at a defined grain; contains FKs to dimensions and numeric measures.
Dimension table: Table describing entities (respondent, survey, date, panel) with descriptive attributes.
Grain: The precise definition of what one row in a fact table represents.
Star schema: One fact table surrounded by denormalized dimension tables.
Snowflake schema: Dimensions are normalized into sub dimensions, adding joins but reducing redundancy.
SCD Type 1: Overwrite dimension attributes on change. Loses history.
SCD Type 2: Add a new row on change with validity dates. Preserves full history.
Surrogate key: System generated PK for a dimension, distinct from the natural (source system) key. Required for SCD Type 2.
Conformed dimension: A dimension table shared across multiple fact tables, ensuring consistent definitions.
Degenerate dimension: A low cardinality attribute stored directly on the fact table (not in a separate dimension table).

Going Deeper.

Read: Ralph Kimball & Margy Ross, The Data Warehouse Toolkit (3rd ed.), Chapters 1 and 2 are the canonical source for everything in this lesson. Chapter 3 covers retail specific examples but the patterns transfer directly to research/panel contexts.

Practice: Take the OLTP schema from L01 and translate it into a full star schema in SQL DDL. Compare the analytical query from L01 on both schemas.

Bridge to L04, Building Batch Ingestion Pipelines:

You now know what shape the warehouse should be in. The next question is the operational one: how do you reliably fill it? The extraction and loading step, the batch ingestion pipeline, is where most production data engineering time is actually spent. L04 covers the mechanics of incremental extraction, idempotent loading, and handling the failure modes that make production pipelines hard.


Part 8. Batch Ingestion.

L04, Building Batch Ingestion Pipelines.
The workhorse of data engineering: batch pipelines move data from sources to warehouses on a schedule, the craft is making them reliable, idempotent, and recoverable when they break.

Tier: Novice Lesson handle: Build an incremental ingestion pipeline for a Postgres table with 50 million rows; handle a two week outage and backfill correctly.

Intuition.

A batch pipeline is simpler to explain than a streaming pipeline but harder to build correctly than it looks. The naive version is obvious: run a query on Postgres every night, dump the results to a CSV, load the CSV into the warehouse. This works for one week. Then:
The extraction query takes 3 hours and locks production tables
The network drops halfway through and you load half the file
The pipeline ran twice in one day due to a scheduler bug, doubling your row counts
You fixed a bug in the transformation logic and need to re derive the last 90 days of data
A source column changed type from INTEGER to BIGINT and the load step crashes

Each of these is a real production failure mode. The gap between "a script that runs nightly" and "a reliable batch pipeline" is exactly this list of edge cases. This lesson covers the patterns that handle all of them.

What's Actually Happening.

The three extraction strategies.

Full refresh: Extract the entire source table on every run. Replace the destination table completely.
Simplest logic, always correct
Catastrophic at scale: extracting 50 million rows every night from production Postgres takes hours, consumes enormous I/O bandwidth, and stresses the source database
Appropriate for: small lookup tables (under 100K rows), tables with no reliable change tracking, and any table where correctness is paramount and volume is manageable

Incremental append (high watermark): Extract only rows with. Append new rows to the destination.

Requirements: source must have a reliably updated updated at column (if rows are updated but updated at doesn't change, you miss the updates); the column must be indexed.

Problem: over time, duplicate rows accumulate in the destination if the same row is extracted in two different runs (this happens if the watermark overlaps). The staging model must deduplicate.

Incremental upsert (MERGE): Extract new and updated rows, merge them into the destination using the row's primary key.

The most correct strategy for sources where records are updated. Requires: a reliable unique key on the source, an indexed updated at for incremental extraction, and MERGE support in the destination warehouse.

Idempotency: the most important property.

An idempotent pipeline, run multiple times with the same parameters, produces the same result as running it once. This is the property that makes retries and backfills safe.

A full refresh pipeline is automatically idempotent: it truncates and re loads, so running it twice is the same as running it once.

An incremental append pipeline is NOT automatically idempotent: if it runs twice for the same date range, rows are doubled. You must add deduplication logic in the staging layer:

An incremental upsert pipeline is idempotent as long as the MERGE key is stable: running it twice merges the same rows twice, producing the same result.

Partitioned loading for large tables.

For very large tables, a single extraction query risks memory exhaustion, network timeouts, and excessive production load. Partition the extraction:

Partitioned loading aligns with partitioned warehouse tables: each partition is a small, self contained file. If one day's extraction fails, only that day needs to be re run. Backfilling is as simple as re running each day's job.

Backfill patterns.

A backfill re runs the pipeline for historical dates, either because the pipeline was broken, because you've added a new pipeline, or because you've fixed a bug. For backfills to work:
The pipeline must be parameterized by date: must be valid
The pipeline must be idempotent for that date: re running for 2024 01 15 must produce the same result as the first run
The orchestrator must support backfill runs: Airflow, Prefect, and dbt all support this

Backfill strategy for a two week outage:

Schema change handling.

Sources change schemas. Columns are added, renamed, or change type. Strategies:

SELECT into raw: The raw table always has all columns from the source. When a new column appears, it's automatically included. Downstream staging models must be updated to handle it, but the raw data is not lost. This is the most defensive approach.

Explicit column list with schema comparison: Before loading, compare the source schema to the destination schema. If they differ, alter the destination table (add columns) or alert and halt. More controlled but more complex.

Schemaless JSON backup: In addition to structured columns, store the entire row as a JSON blob in a raw json column. If a column is missed, you can always re derive it from the JSON.

Connection pool management and source protection.

Batch extraction jobs must not harm the production database:
Run off peak: schedule extraction at 2, 6 AM UTC when production traffic is lowest
Use a read replica for extraction: the replica can be hammered without affecting writes
Limit concurrency: don't run 20 parallel extraction queries on the source database simultaneously
Set statement timeouts: if the extraction query runs for more than 30 minutes, kill it and alert
Use LIMIT and batching: break large extractions into 100K row chunks rather than one giant query

The Workflow.

Step 1: Characterize the source.
Row count and growth rate (1M rows, +50K/day)
Change tracking: does the table have updated at? Is it reliable? Is it indexed?
Unique key: what identifies a unique row? (Natural key for MERGE operations)
PII: which columns contain personal data?
Source load impact: does reading this table hurt production?

Step 2: Choose an extraction strategy.

Step 3: Build the extraction script.

Python with psycopg2 or SQLAlchemy for Postgres. Key concerns:
Stream rows rather than loading all into memory: use server side cursors for large result sets
Write to the warehouse in batches (10K, 100K rows at a time)
Record the watermark only after a successful load

Step 4: Build the loading step.

Write to the raw table in the warehouse. For append: use INSERT or streaming insert. For upsert: use MERGE. Always record.

Step 5: Add retry logic and alerting.

The orchestrator (Airflow, Prefect) handles retries. Configure: max retries = 3, retry delay = 5 minutes, alert on failure after all retries are exhausted.

Step 6: Validate after load.

After each run, assert:
Row count in raw table ≥ expected minimum
Max updated at in raw table matches new watermark
No unexpected NULLs in key columns

Produce the Artifact.

You have a Postgres table:

Deliver:
Extraction script (pseudocode or Python): partitioned by day, incremental from watermark, streaming rows to avoid memory exhaustion
Load step: MERGE SQL (or equivalent) for the raw table in BigQuery/Snowflake
Deduplication model: SQL that keeps only the latest version of each id in staging
Backfill plan: the pipeline was down from 2024 01 01 to 2024 01 14. How do you re run those 14 days without corrupting existing data?
One validation assertion that runs after each load

Pitfalls.

Pitfall 1: Recording the watermark before the load succeeds.

If you save before writing to the warehouse, and the load then fails, the next run starts from the wrong watermark and skips all rows in between. Always record the watermark atomically with or after a successful load.

Pitfall 2: Off by one on watermark boundaries.

Using vs. If you use, you may miss rows whose updated at equals the watermark exactly. If you use, you re extract and re load the last few rows of the previous run. Use and deduplicate; that's safer than missing data.

Pitfall 3: Assuming updated at is reliable.

Some applications update rows without updating the updated at column (direct SQL patches, ORM bugs, bulk imports). If this happens, your incremental pipeline silently misses those rows. Periodically run a full refresh reconciliation (monthly) to catch drift.

Pitfall 4: Not batching large extractions.

A single that returns 5 million rows consumes gigabytes of application memory and holds a read lock or long transaction on Postgres. Use server side cursors (psycopg2's named cursor) and fetch 10K rows at a time.

Pitfall 5: Letting backfill run serially over a month of data.

If each daily extraction takes 5 minutes, backfilling 30 days takes 2.5 hours serially. Run backfill days in parallel (most orchestrators support this), but limit concurrency to avoid overwhelming the source database.

Terms Used.
Full refresh: Truncate and reload the entire destination table on every run.
Incremental append: Extract only new rows (by watermark), append to destination, deduplicate in staging.
Incremental upsert: Extract new and updated rows, merge into destination by primary key.
Watermark: The maximum updated at (or equivalent) from the last successful run; marks the starting point for the next extraction.
Idempotency: The property that running the pipeline twice with the same inputs produces the same output as running it once.
Backfill: Re running the pipeline for past date ranges, typically after an outage or a bug fix.
Server side cursor: A database cursor that streams rows from the server rather than loading them all into client memory at once.
MERGE / UPSERT: A SQL operation that inserts new rows and updates existing rows in a single statement, keyed by a unique identifier.

Going Deeper.

Read: Airbyte's documentation on "Incremental Sync", even if you don't use Airbyte, the documentation explains watermark patterns, cursor fields, and deduplication clearly.

Practice: Build a real incremental extractor for a Postgres table using psycopg2's server side cursor. Deliberately break the network halfway through and verify the retry recovers correctly with no duplicates.

Bridge to L05, Streaming & Real Time Pipelines:

Batch pipelines run on a schedule, nightly, hourly, so the warehouse is always slightly stale. For most analytical questions, that's fine. But some questions require freshness measured in seconds or minutes: is the current panel filling correctly? Is this respondent qualifying in real time? These require streaming pipelines. L05 covers how streaming architectures work, why they're harder than batch, and when they're actually worth the complexity.


Part 9. Streaming Realtime.

L05, Streaming & Real Time Pipelines (incl. Time Series Aggregation).
When batch latency is too slow: streaming processes events continuously, enabling sub minute aggregations, but it introduces complexity that batch sidesteps, so the first question is always "do you actually need this?"

Tier: Intermediate Lesson handle: Design a streaming pipeline that produces per panel completion counts in 5 minute windows; handle late arriving events and describe exactly once delivery.

Intuition.

Imagine you're running a panel study where 2,000 respondents are completing a 15 minute survey simultaneously during a 4 hour window. The client is watching a live dashboard. The project manager needs to know at 2:15 PM whether the completion rate for the 18, 34 age bracket is on track to hit quota by 4 PM, so they can decide whether to send a booster invite. The nightly batch pipeline delivers data by 6 AM the next morning. The hourly batch pipeline is an hour stale. Even a 5 minute batch is too slow for a real time launch decision.

This is the genuine use case for streaming. Not because streaming is architecturally superior, but because the business question requires sub minute freshness. The streaming pipeline processes each completion event the moment it is emitted, updates a running aggregate, and surfaces it to the dashboard in seconds.

What's Actually Happening.

The streaming architecture.

A streaming pipeline has four components:

Producers: Application services that emit events when something happens. The survey API emits a completion event JSON payload when a respondent submits.

Message queue (Kafka, Kinesis, Pub/Sub): A durable, ordered log of events. Producers write events to the queue; consumers read from it. The queue decouples producers from consumers, if the stream processor is slow, events wait in the queue rather than blocking the API. Events are typically retained for 7, 30 days.

Stream processor (Flink, Spark Structured Streaming, Kafka Streams, Dataflow): Reads events from the queue continuously, applies transformations and windowed aggregations, and writes results to a sink. This is where most of the complexity lives.

Sink: Where results are written. Options: a BigQuery table (for near real time analytics), a Redis cache (for sub second dashboard reads), a Postgres table (for operational queries), or another Kafka topic (for downstream consumers).

Event time vs. processing time.

This is the most important concept to get right in streaming:

Event time: when the event actually happened in the real world. A survey completion at 14:23:07 UTC has event time 14:23:07.

Processing time: when the system received and processed the event. If the survey API is slow, the event might not arrive at Kafka until 14:23:45. If a consumer was restarting, it might process the event at 14:25:00.

In batch processing, you always query by event time ("completions on 2024 01 15") and the batch job runs after all events for that day have arrived. In streaming, the processor sees events in processing time order, which may differ from event time order if events arrive out of order or late.

Why it matters: if you compute "completions in the 14:20, 14:25 window" using processing time, late arriving events that were emitted at 14:22 but arrived at 14:27 are placed in the wrong window. If you use event time, they belong in the right window, but you need a strategy for deciding when the window is "done enough" to emit results.

Watermarks.

A watermark is the stream processor's estimate of how far behind real time the event stream is. If the watermark is at 14:20:00, it means: "I have seen events up to 14:20:00 event time, and I believe any event with event time before 14:20:00 has already arrived (or is considered too late)." When the watermark advances past the end of a window, that window is closed and its result is emitted.

Watermark lag is the time between the current event time and the watermark. A lag of 30 seconds means: "I'll wait up to 30 seconds for late arrivals before closing a window." This is the latency vs. completeness trade off:
Smaller lag (e.g., 5s): lower latency, more late events missed
Larger lag (e.g., 5 min): higher latency, fewer late events missed

For a real time panel dashboard where survey completions happen through a web form, the event to Kafka lag is usually under 5 seconds. A watermark lag of 30, 60 seconds is usually sufficient.

Windowed aggregations.

Tumbling windows: Fixed size, non overlapping. "Completions per 5 minute window."
Window 0: 14:00, 14:05)
Window 1: 14:05, 14:10)
Window 2: 14:10, 14:15)

Each event belongs to exactly one window. Simple, easy to understand, used for dashboards and regular reporting.

Hopping windows: Fixed size with a shorter advance interval. "5 minute windows, advancing every 1 minute."
Window 0: 14:00, 14:05)
Window 1: 14:01, 14:06)
Window 2: 14:02, 14:07)

Each event may belong to multiple windows. Used for rolling averages.

Session windows: Opened by an event, closed after a gap of inactivity. "Group survey interactions separated by less than 30 minutes into one session." Useful for user journey analysis.

For panel completion monitoring: tumbling 5 minute windows are the standard.

Exactly once semantics.

Streaming guarantees fall into three categories:

At most once: An event is processed 0 or 1 times. The processor never retries. An event may be lost if the processor crashes. Fastest, least correct.

At least once: An event is processed 1 or more times. Retries on failure. Events may be counted multiple times (duplicates). Common default.

Exactly once: An event is processed exactly once, even across processor restarts and failures. Requires coordination between the queue, processor, and sink. Most correct, most complex.

For panel completion counts, duplicates are harmful (the count is inflated). Achieving exactly once requires:
Idempotent sinks: the sink can receive the same event twice without double counting (e.g., UPSERT by event ID rather than INSERT)
Transactional commits: the processor commits its offset to the queue atomically with writing to the sink
Deduplication layer: if the sink doesn't support idempotent writes, add an explicit deduplication step (check the event ID before counting)

For a founding engineer context: at least once delivery + idempotent sink (UPSERT by completion id) achieves the same practical result as exactly once without the infrastructure complexity.

Time series aggregation for dial curve monitoring.

A common research company use case: monitoring a survey launch in real time as the dial curve fills. The dial curve shows completion count vs. time; the goal is to see whether the panel is completing at the expected rate.

Streaming pipeline output schema for this:

The dashboard query:

This produces a time series the dashboard can plot as a dial curve, updated every 5 minutes.

When NOT to use streaming.

Streaming is genuinely harder than batch. Before reaching for it:
Is hourly batch actually too slow? For most client reports, a 6 AM daily refresh is sufficient. For most operational dashboards, hourly is fine.
Can you fake it with micro batch? Run the batch pipeline every 5 minutes. Airflow supports this. Much simpler than a real streaming pipeline, and gets you to 5 minute latency.
Does the business need will sustain the operational burden? Streaming pipelines require more operational expertise, more monitoring, and more complex failure handling than batch pipelines.

The right answer is almost always: start with batch, go to micro batch if needed, go to true streaming only when micro batch is genuinely insufficient.

The Workflow.

Step 1: Define the event schema.

What does the completion event look like when it leaves the application?

Step 2: Publish to the message queue.

The API service publishes the event to a Kafka topic (survey.completions) immediately after writing to Postgres. This is an outbox pattern: write to Postgres + publish to Kafka in the same application transaction to avoid losing events.

Step 3: Define the streaming job.

Step 4: Handle late arrivals.

With a 30 second watermark, events more than 30 seconds late after window close are dropped. For a 5 minute window, this means events emitted at 14:23:07 but not received until after 14:05:30 (the window closes, watermark advances) are counted in the wrong window or dropped. Accept this as the latency/completeness trade off, 30 second late arrival tolerance is fine for a launch dashboard.

A late event that arrived after its own window's watermark closed the window, the trade off streaming makes for low latency.

Step 5: Monitor the pipeline.

Key metrics to track:
Consumer lag: how far behind is the processor reading from Kafka?
Watermark lag: how far behind real time is the watermark?
Late event rate: what fraction of events are arriving after their window closes?
Output freshness: when was the most recent row written to the sink?

Produce the Artifact.

Design a streaming pipeline for panel completion monitoring:
Event schema: write the JSON schema for the completion event (at least 8 fields)
Kafka topic design: topic name, number of partitions (and why), key column (for ordered delivery within a panel)
Streaming job pseudocode: window type, window size, watermark lag, aggregation, sink
Output table DDL: the table the streaming job writes to, with PK and partitioning
Late arrival handling: an event with event time 14:23:00 arrives at processing time 14:28:45. The window 14:20, 14:25) has closed with watermark lag 30s. What happens to this event? Is this acceptable for the launch dashboard use case? Why or why not?
Micro batch alternative: how would you achieve 5 minute freshness using Airflow + a batch pipeline instead of a streaming pipeline? What are the trade offs?

Pitfalls.

Pitfall 1: Using processing time instead of event time for window boundaries.

This produces windows that depend on when the processor was running, not when events occurred. If the processor restarts and catches up on a backlog, it bins events from 2 PM into the "4 PM window" because that's when they were processed. Event time is almost always what you want.

Pitfall 2: Setting the watermark too tight.

A 0 second watermark means any event arriving even 1 second late is dropped. Mobile survey completions may be queued locally on the device and batch uploaded when connectivity is restored, sometimes minutes or hours late. Tune the watermark lag to your actual event delivery distribution, not to a theoretical minimum.

Pitfall 3: No idempotent sink.

At least once delivery means events are sometimes processed twice. If your sink does, a retry produces an incorrect count. Use UPSERT with a unique key (window start, panel id, segment code) and an absolute count recomputed from all events in the window, not an incremental one.

Pitfall 4: Building streaming before batch is stable.

Streaming pipelines are harder to debug, harder to backfill (if the processor crashed and missed 10 minutes of events, you need a separate backfill mechanism), and harder to monitor. If the batch pipeline isn't reliable yet, streaming will compound the problems. Batch first, then streaming.

Pitfall 5: Kafka partition count too low.

Kafka consumers parallelize by partition. If you have 1 partition and need 5 consumers for throughput, you're bottlenecked on the partition. Set partition count to the maximum number of parallel consumers you'll ever need (typically 12, 48 for an analytics stream). You can't reduce partitions without recreating the topic.

Terms Used.
Event time: When the event occurred in the real world, recorded in the event payload.
Processing time: When the streaming system received and processed the event.
Watermark: The processor's estimate of the minimum event time in future arrivals; used to decide when to close a window.
Tumbling window: Fixed size, non overlapping time window for aggregation.
Hopping window: Fixed size window with a shorter advance interval; events can belong to multiple windows.
Session window: Bounded by inactivity gaps rather than fixed time intervals.
At least once: Delivery guarantee that events are processed at least once; duplicates possible.
Exactly once: Delivery guarantee that each event is processed exactly once; requires coordination between queue, processor, and sink.
Consumer lag: How many messages the consumer is behind the latest message in the Kafka topic.
Micro batch: Running a batch pipeline on a very short interval (1, 10 minutes) to approximate streaming latency with batch simplicity.

Going Deeper.

Read: The Flink documentation section on "Event Time and Watermarks", the clearest explanation of event time vs. processing time with diagrams.

Read: Kafka's documentation on consumer groups and partition assignment, understanding this is required for diagnosing consumer lag.

Practice: Build a micro batch pipeline (Airflow DAG running every 5 minutes) that mimics streaming for panel completion counts. Compare the operational complexity to a real streaming pipeline.

Bridge to L06, Data Quality, Validation & Testing:

Both batch and streaming pipelines can fail silently. A streaming job that drops late events, a batch pipeline that has an off by one in its watermark, a schema change that causes NULLs to propagate silently, all of these corrupt your warehouse data without throwing an error. L06 covers how to make pipelines responsible for the quality of the data they produce: assertions, tests, and quality dashboards that catch problems before they reach clients.


Part 10. Data Quality.

L06, Data Quality, Validation & Testing.
The pipeline is responsible for the data it produces: quality failures that reach clients are engineering failures, build assertions, tests, and gates that catch them first.

Tier: Novice Lesson handle: Write five data quality assertions for a completions mart and define a quality gate that blocks promotion to the analyst facing layer when they fail.

Intuition.

A client emails on Thursday morning: "Your report shows 12,000 completions for panel X last month but our internal tracking says 9,800. Which number is right?" You don't know. You look in the warehouse and find 12,000. You look in the Postgres source and find 9,800. Somewhere between Postgres and the client's report, 2,200 rows appeared that shouldn't exist, maybe a deduplication bug, maybe a pipeline ran twice, maybe a test respondent who wasn't supposed to be included. The data was wrong for weeks and nobody noticed.

Data quality failures are invisible until they're visible to clients. The solution is to make the pipeline the first consumer of its own data: run assertions after every load, compare row counts to expectations, check for nulls in required columns, verify business logic constraints. When an assertion fails, the job fails loudly, not silently. The mart layer never receives corrupted data. Clients never see wrong numbers.

What's Actually Happening.

The taxonomy of data quality tests.

Schema tests ("is the structure correct?"):
Column exists
Column has expected data type
Column is not null
Column values are unique
Column values are in an expected set

dbt handles these natively:

Distribution tests ("does the data look right?"):
Row count is in expected range (between 80% and 120% of yesterday's count)
Column's null rate didn't increase by more than 5 percentage points
Numeric column's mean/median/max are in expected bounds
No column suddenly became all NULL (suggests a schema change in the source)

Business logic tests ("does the data obey domain constraints?"):
Completion rate (completions / starts) is between 0% and 100%
for every row (you can't finish before you start)
for all completions
All completions in fact completions have a corresponding start in fact survey starts
Revenue is never negative
Panel quotas are never exceeded by more than a configured tolerance

These are domain specific and must be written by someone who understands the business. They are the most valuable tests and the least likely to be written without deliberate effort.

Freshness tests ("is the data recent?"):
The max updated at in the source table is less than 24 hours old
The most recent row in the mart was loaded less than 2 hours ago
The staging table row count for today is non zero (the pipeline ran today)

dbt has native freshness checks for sources:

Referential integrity tests ("do all foreign keys resolve?"):
Every respondent id in fact completions exists in dim respondent
Every survey id exists in dim survey
Every date id exists in dim date

A broken FK means a completion record has no associated respondent context, GROUP BY country returns NULL for those rows. This is a pipeline join failure, and it should be caught before it reaches the mart.

The quality gate pattern.

A quality gate blocks data from being promoted to the next layer until tests pass. In dbt, this is built in: runs after, and if tests fail, the pipeline fails loudly.

For a more explicit gate:

If quality gate raises an exception, build mart never runs. The mart is stale but not corrupted. Analysts get a freshness error, not a wrong number.

Quality metrics over time: the quality dashboard.

Assertion failures are binary (pass/fail), but data quality is gradual. A table's null rate may creep up 0.1% per week, each day's test passes, but over a month the null rate has drifted 3%. You won't catch this with binary tests.

Track quality metrics over time:
Null rate per column, per day
Row count per day
Max/min/mean for numeric columns, per day
% of foreign keys that resolve, per day
Freshness lag (hours since last load), per day

Store these metrics in a data quality metrics table and build a dashboard. Anomalies that don't trigger binary test thresholds show up as trend lines that drift.

The silent corruption taxonomy.

The hardest quality failures to catch are ones where the pipeline succeeds and the tests pass but the data is still wrong:

Duplicate rows from retried loads: the extraction ran twice, both runs succeeded, tests check for uniqueness in staging (where dedup runs) but not in raw (where duplicates live). The staging dedup logic removes them, but if the dedup logic has a bug, they survive.

Schema change silently nullifying a column: the source changes a column name from ip country to country code. Your extraction does so the new column loads correctly, but your staging model references ip country, now NULL in staging because the column no longer exists in raw. The not null test catches this if ip country has a not null test; if it doesn't, the column silently becomes NULL for all new rows.

Test respondents included in production data: the source system includes test respondents (used by QA) whose responses shouldn't be in the analytical data. If the filter is applied in the staging model but the source system introduces a new test respondent field that isn't mapped, those rows flow through.

Late schema changes in the source: the source system's ORM model is updated but the database migration runs 2 hours later. During those 2 hours, your pipeline extracts data in the old schema shape. The raw table has a mix of old and new shapes, and downstream models may break or produce incorrect results.

The Workflow.

Step 1: Write schema tests for every table at the mart layer.

At minimum: not null on all key columns, unique on the primary key, accepted values on enum columns, relationships tests on all FKs.

Step 2: Write distribution tests for row counts.

After each pipeline run, assert that today's row count is within 20% of yesterday's. Adjust the tolerance based on the volatility of the source (a weekend/weekday pattern may produce 40% variance).

Step 3: Write at least three business logic tests per mart.

Read the business requirements for the mart. What constraints should always be true? Write a SQL test that returns rows when the constraint is violated (dbt convention: test fails if any rows are returned).

Step 4: Add freshness tests to all sources.

For each source table, configure the maximum acceptable lag. Alert (not fail) at 12 hours; fail at 24 hours.

Step 5: Wire tests into the pipeline DAG as a quality gate.

Ensure the mart build step depends on the quality gate step. The pipeline log should clearly show which test failed and on which table.

Step 6: Build a quality metrics table.

After each pipeline run, INSERT quality metrics (row counts, null rates, freshness lag) into a quality metrics table. Build a simple dashboard on top of it.

Produce the Artifact.

You've just loaded today's batch of survey completions into staging.stg completions. Before promoting to marts.fact completions, you run a quality gate.

Write five tests:
Uniqueness test: SQL that returns rows where completion id appears more than once
Freshness test: SQL that fails if no rows in staging have
Business logic test: SQL that returns rows where
Distribution test: SQL that fails if today's row count is more than 30% different from yesterday's
Referential integrity test: SQL that returns completion rows whose respondent id doesn't exist in dim respondent

For each test, describe: what failure looks like (the query returns rows), what the likely root cause is, and what action you'd take.

Pitfalls.

Pitfall 1: Writing tests after seeing a production failure.

Tests are most valuable before a failure, not after. Write tests for the constraints that should be true, based on domain knowledge, before you've ever seen them violated. If you write tests reactively ("I'll add a test for that once it breaks"), you're just adding detectors after the alarm has already been triggered.

Pitfall 2: False positive thresholds that are never tuned.

A row count test that fires if row count changes by more than 5% will fire every Monday morning (weekend respondent behavior differs from weekday), producing alert fatigue. Tune thresholds based on real variance. Better: use day of week comparison (compare today to the same day last week) rather than day over day.

Pitfall 3: Testing at the mart but not at staging.

If a null propagates from raw to staging to mart, a test at the mart layer catches it, but the damage is already three layers deep and harder to debug. Add not null tests at the staging layer too. The earlier you catch a quality failure in the pipeline, the easier it is to diagnose.

Pitfall 4: No alerting on test failures.

Tests that fail silently (the pipeline fails but no one is notified) are useless. Every test failure should produce a notification: Slack alert, PagerDuty trigger, email. The notification should include: which test failed, on which table, on which pipeline run, and a link to the test query so the on call engineer can immediately investigate.

Pitfall 5: "The tests always fail so we disabled them."

Tests that are tuned too tightly (false positives every run) get disabled. Once disabled, they never get re enabled. Flaky tests erode trust in the whole test suite. Tune tests to fail only when something is actually wrong; accept that some anomalies require human judgment and aren't testable with simple SQL assertions.

Terms Used.
Schema test: Asserts structural properties of a column (not null, unique, accepted values, relationship).
Distribution test: Asserts that data volume and value distributions are within expected bounds.
Business logic test: Asserts domain specific constraints that should always be true in the data.
Freshness test: Asserts that data was loaded recently enough to meet SLA requirements.
Quality gate: A pipeline step that runs tests and blocks downstream processing if tests fail.
dbt test: A SQL macro that returns rows when a constraint is violated; dbt marks the test as failed if any rows are returned.
Alert fatigue: The state in which so many alerts fire that on call engineers start ignoring them; usually caused by false positives.
Silent corruption: Data that is incorrect but passes all tests and produces no pipeline errors.

Going Deeper.

Read: dbt's "Testing" documentation, covers built in tests (not null, unique, accepted values, relationships), singular tests (custom SQL), and generic test macros.

Explore: Great Expectations (the Python library), a more comprehensive data quality framework that adds profiling (automatically suggesting tests based on the data's distribution) and a "data docs" UI.

Practice: Add five tests to an existing dbt project and run. Intentionally break one test by inserting a null into a staging table and watch the gate fail.

Bridge to L07, Data Lineage, Cataloging & Governance:

Tests tell you when something is wrong. Lineage tells you why, which upstream table, which pipeline step, which source system change caused the failure. L07 covers how to build and use column level lineage, how to make a data catalog that non engineers can use, and how to treat PII governance as an engineering concern rather than a compliance checkbox.


Part 11. Lineage Cataloging.

L07, Data Lineage, Cataloging & Governance.
Knowing where every field came from: lineage turns "the number is wrong" into "this specific upstream table changed on Tuesday", and the catalog makes the warehouse usable by non engineers.

Tier: Advanced Lesson handle: Walk a lineage graph from a broken metric back to its source; write a catalog entry for one mart table; and define a PII classification policy for a panel data warehouse.

Intuition.

The client report shows that the 18, 34 completion count for panel X dropped 12% last Tuesday. You open the warehouse. The fact completions table shows the drop. Where did it come from? You check the staging model, the drop is there too. You check the raw table, the rows are missing from the raw extract on Tuesday. You check the Postgres source, the rows are there. The extraction pipeline ran on Tuesday, but a bug in the watermark query skipped a 3 hour window in the afternoon.

You found the root cause in 10 minutes because you could trace the lineage. Without that trace, you'd be guessing. Lineage is the difference between a 10 minute diagnosis and a 3 hour archaeology expedition.

What's Actually Happening.

What lineage means.

Table level lineage: which tables were used to produce which other tables. dbt provides this out of the box, its DAG graph shows that fact completions depends on stg completions and dim respondent, which depend on raw.completions and raw.respondents. This is sufficient for most diagnoses.

Column level lineage: which specific columns from which upstream tables produced each column in a downstream table. More granular and more powerful: "where did the country column in fact completions come from?", it came from stg completions.country, which came from raw.completions.ip country, which came from postgres.completions.ip country.

Column level lineage requires tooling beyond basic dbt: tools like dbt's column level lineage (added in dbt 1.6+), OpenLineage, DataHub, or Marquez can parse SQL models and extract column level dependencies.

Cross system lineage: lineage that spans system boundaries, from the BI tool back through the warehouse back through the pipeline back to the source system. A full lineage graph lets you answer: "which Looker dashboard fields are downstream of this Postgres column?" This is the gold standard and requires dedicated tools.

The dbt lineage graph.

dbt generates a DAG of all your models automatically. Access it via, a local web UI showing the full graph
dbt Cloud's UI, the same graph, hosted

The lineage graph is queryable: "which models depend on stg completions?" returns all downstream models. This makes impact analysis fast: before you change a staging model, you can see everything that will be affected.

Using lineage for root cause diagnosis.

A structured lineage walk for "the completions count dropped by 12% on Tuesday":
Start at the metric: the client report's completion count is 12% lower for Tuesday.
Check the mart, confirms 12% drop. The problem is in or before the mart.
Go up one level: check stg completions for the same date. If the drop is here too, the staging model is not the cause; go upstream. If staging is correct and the mart is wrong, the mart model has a bug.
Check the raw layer: same query on raw.completions. If the drop is here, the extraction pipeline failed to capture those rows. If raw is correct and staging is wrong, the staging model has a bug.
Check the source: query Postgres directly for the same date. If the rows exist in Postgres and not in raw, the pipeline missed them. If the rows don't exist in Postgres either, the source system has the problem.

This structured walk, client report becomes mart becomes staging becomes raw becomes source, is only possible if you know the lineage. If your pipeline is a black box, step 3 through 5 require reading code, not running queries.

The lineage walk as a decision procedure, each layer either clears itself or hands the problem upstream.

The data catalog.

A data catalog is a searchable, human readable index of data assets, tables, columns, models, dashboards, with enough context for a non engineer to understand what they're looking at.

A good catalog entry for a table includes:
Table name and description: "Fact table of completed survey sessions. One row per completed survey per respondent. Excludes partial completions."
Owner: who is responsible for this table's accuracy
Update frequency: "Updated daily at 6 AM UTC via the completions pipeline"
Data freshness SLA: "Guaranteed fresh within 2 hours of scheduled update time"
Column descriptions: for every column, a plain English description of what it represents
Usage notes: "For completion rate, join to fact survey starts on. Do not divide fact completions rows by fact survey starts rows directly, see rpt completion rates for the pre computed version."
Sample queries: 2, 3 common queries to get started
Known issues: "Due to device type detection limitations, approximately 3% of mobile completions are classified as 'desktop'. See issue number 342."

dbt generates catalog documentation from YAML configs:

produces a full catalog site from these YAML files.

PII classification and governance.

A panel company handles personal data. Governance is not a nice to have; it is a regulatory requirement (GDPR, CCPA) and a client trust requirement.

PII classification at the column level:

Implement this in the transformation layer:

Access control architecture:
Raw layer: service accounts only (the pipeline service account and DBAs)
Staging layer: data engineers and senior analysts
Mart layer: all analysts and BI tools
PII columns even in mart: explicit row level security or column level masking (BigQuery and Snowflake both support column masking policies)

Retention policies: Raw layer data older than N months is deleted (or moved to cold storage). dbt models don't help here; this requires scheduled deletion jobs or table expiration policies. BigQuery has table level partition expiration; Snowflake has data retention policies.

Right to erasure (GDPR): When a respondent requests deletion, you must remove their data from the raw layer, the staging layer, and the mart layer. This is operationally complex in an append only warehouse, you can't DELETE from a columnar table efficiently. Common approaches:
Pseudonymize at staging so the mart never contains the original respondent ID; deletion means updating the pseudonymization lookup table
Store deletable records in a "deletion log" and filter them out in the staging model
Accept that full deletion from columnar storage requires a table rewrite (expensive; schedule quarterly)

The Workflow.

Step 1: Build the dbt lineage graph.

Run and open the DAG UI. Verify that every mart model has a complete lineage chain back to a source. If any model has a gap (depends on a raw table that's not documented as a source), document it.

Step 2: Write column descriptions for mart tables.

For every mart table, write a YAML description of each column. Prioritize columns that are: frequently used in queries, potentially ambiguous, or have known data quality caveats.

Step 3: Classify columns by PII sensitivity.

Audit every column in every table. Assign a sensitivity level (none, quasi identifier, sensitive, direct identifier). Document the classification in the catalog. Apply transformations in the staging layer for any column that should not reach the mart in its original form.

Step 4: Set up access controls.

Grant schema level permissions by role. In BigQuery: dataset level IAM. In Snowflake: role based access control (RBAC). In both: apply column masking policies for sensitive but needed columns (e.g., respondent age that analysts need to see bucketed but not raw).

Step 5: Define and document SLAs.

For each mart table, document: update schedule, freshness SLA (maximum acceptable lag), completeness SLA (minimum acceptable row count), and contact for issues.

Produce the Artifact.
Lineage walk: a client metric is wrong. Walk through the lineage diagram for fact completions, checking at each layer (mart, staging, raw, source) whether the problem is present. At which layer would each of these root causes first appear?
Extraction pipeline had a 3 hour gap in Tuesday's run
The staging deduplication logic has a bug that drops one respondent's data
The mart join to dim respondent silently drops rows for respondents not in the dimension (a LEFT JOIN vs. INNER JOIN bug)
Catalog entry: Write a complete dbt YAML catalog entry for fact completions, table description, owner, update schedule, freshness SLA, and at least 6 column descriptions including completion id, respondent id, duration seconds, and device type.
PII policy: list the columns in a hypothetical raw.respondents table and classify each as: not null PII, quasi identifier, sensitive, or non PII. Write the staging SELECT that appropriately handles each classification.

Pitfalls.

Pitfall 1: Lineage that stops at system boundaries.

dbt lineage covers the transformation layer. But what about the extraction step? If a Fivetran connector or a custom Python script loads data into the raw table, that step is invisible to dbt's lineage graph. Document it explicitly in the source YAML, or use an OpenLineage emitter in the extraction job so the lineage graph spans the full pipeline.

Pitfall 2: A catalog that drifts stale.

A catalog that was accurate 6 months ago and hasn't been updated since is worse than no catalog, it misleads analysts. Build catalog documentation into the code review process: when a dbt model changes, the YAML description must be updated as part of the PR.

Pitfall 3: PII reaching the mart because it's "just for internal use."

"We won't expose this to clients" is not a GDPR legal basis. PII in the mart layer creates risk regardless of who queries it. Apply pseudonymization in staging as a structural control, not a policy aspiration.

Pitfall 4: No owner assigned to data assets.

A table with no documented owner has no one who is responsible when it breaks. Every table in the catalog should have a named owner (a person or team) who is alerted when quality tests fail and who is responsible for the documentation staying accurate.

Terms Used.
Table level lineage: Which tables depend on which other tables in the pipeline DAG.
Column level lineage: Which specific columns in upstream tables produced each column in a downstream table.
Data catalog: A searchable index of data assets with descriptions, owners, and metadata for non engineer users.
PII (Personally Identifiable Information): Data that can identify an individual, either directly or in combination with other data.
Pseudonymization: Replacing a direct identifier with a reversible or irreversible hash, so the data can be used analytically but is not directly tied to the individual.
Right to erasure: The GDPR right for an individual to request that their personal data be deleted from all systems.
Column masking: A warehouse feature that shows different values to different users based on their role (e.g., analysts see while DBAs see the full phone number).

Going Deeper.

Read: DataHub's documentation on "Data Lineage", shows how cross system lineage (source becomes pipeline becomes warehouse becomes BI tool) can be assembled from OpenLineage events.

Read: GDPR Article 17 (right to erasure) and Article 25 (data protection by design), two minutes of reading that makes the engineering implications concrete.

Practice: Run on a project with at least 5 models and use the lineage graph to answer: "if I drop the stg respondents model, which downstream models break?"

Bridge to L08, Warehouses & Query Engines:

You now know how to fill the warehouse, test what's in it, and document where it came from. L08 goes inside the warehouse itself: why columnar storage makes analytical queries fast, how BigQuery and Snowflake differ in their architecture and cost model, and how to diagnose and fix a slow or expensive warehouse query.


Part 12. Warehouses Query Engines.

L08, Warehouses & Query Engines: Columnar, BigQuery, Snowflake.
Under the hood of the warehouse: columnar storage and massively parallel query engines are why analytics queries that would take hours on Postgres take seconds here, and understanding the model lets you optimize for both speed and cost.

Tier: Advanced Lesson handle: Given a slow, expensive BigQuery query on a 2TB table, apply partitioning and clustering to cut both cost and latency; explain the execution plan and where the bottleneck was.

Intuition.

You run on BigQuery. The table has 2 billion rows and 200GB of data. In Postgres, this would take 20 minutes and kill your CPU. In BigQuery, it takes 3 seconds and costs $1.00. A minute later, your colleague runs the same query without a WHERE clause and gets a $50 bill for the same job.

This gap, between the 3 second/$1 query and the 3 second/$50 query, is about partition pruning. Understanding why requires understanding how columnar warehouses physically store and scan data. That understanding also explains why dbt model design decisions (partitioning, clustering, materialization) matter so much to both cost and performance.

What's Actually Happening.

Columnar storage: the physical reality.

In a row oriented database (Postgres), each row is stored contiguously:

To compute, the engine must read every row, including completion id, respondent id, country, and every other column, even though only duration is needed. For a 200GB table with 50 columns, reading one column requires scanning 200GB.

In a columnar warehouse (BigQuery, Snowflake, Redshift), each column is stored separately:

To compute, the engine reads only the duration column, approximately 1/50th of the data. 200GB becomes 4GB. And because values in a column tend to be similar, columnar storage compresses dramatically: a column of country codes (200 distinct values across 2 billion rows) might compress 20:1.

Columnar storage is also SIMD friendly: modern CPUs can sum 8 integers simultaneously using vector instructions. The engine processes millions of values per second on a single core, and columnar warehouses parallelize this across hundreds of cores.

Partitioning: the biggest cost lever.

Partitioning divides a large table into logical segments based on a column value, and stores each segment separately. A survey date partitioned table physically stores each day's data in a separate file:

When a query filters on the partition column, the engine skips all non matching partitions, it doesn't read them at all. A query reads only 1/365th of a yearly table, regardless of how many columns the query accesses.

BigQuery DDL:

BigQuery pricing: $5 per TB scanned. A 2TB table with no partitioning costs $10 per full scan query. The same table partitioned by date, queried for one day out of 365, costs $0.027 per query. Partitioning pays for itself immediately on any table over 10GB that is regularly queried by date.

Clustering: the second cost lever.

Clustering (Snowflake calls them cluster keys; Redshift calls them sort keys) co locates rows with similar values of a column on disk. It doesn't split the table into separate files like partitioning, it sorts the data within each partition by the cluster column.

After clustering by panel id:
Rows with are stored contiguously within each partition
A query reads only the fraction of the day's partition that contains panel 12345's rows, not the entire partition

BigQuery uses a 4 column CLUSTER BY in order of priority:

Queries that filter on panel id benefit most; queries that filter on panel id AND country benefit even more; queries that filter only on device type benefit least.

Clustering effectiveness degrades as new rows are inserted (inserted rows go to the latest position, not their sorted position). BigQuery automatically re clusters tables in the background; Snowflake requires manual reclustering or Automatic Clustering (paid feature).

Materialized views and pre aggregation.

For queries that run frequently against large tables, materialize the result:

BigQuery automatically serves queries that can be answered by the materialized view from the view rather than the base table, at zero additional cost for the base table scan. The materialized view is refreshed automatically when the base table changes.

Alternatively, dbt's config materializes any model as a physical table:

BigQuery vs. Snowflake: the architecture difference.

BigQuery (Google):
Serverless: no compute to manage; you pay only for bytes scanned ($5/TB)
Storage and compute are always separate; data lives in Colossus (GFS), compute is Dremel
You pay for storage separately ( $0.02/GB/month for active storage)
No "idle" cost, if you don't run queries, you don't pay for compute
Slot based compute: you can reserve slots (units of compute) for predictable workloads, or use on demand (pay per query)
Weakness: on demand pricing punishes exploratory queries on large unpartitioned tables

Snowflake:
Virtual warehouses (compute clusters) are separate from storage; you start and stop them explicitly
Pay for compute by the second the warehouse is running, regardless of what queries are running
Storage is separate and billed at $23/TB/month
An idle warehouse that you forgot to suspend is expensive
Strength: predictable cost for high concurrency workloads; multiple warehouses can query the same data simultaneously
The CLUSTER BY key must be chosen at table creation; changing it requires a full table rewrite

For a founding engineer deciding between them: BigQuery is the better default for smaller teams and variable workloads (no infrastructure to manage, no idle cost, serverless scaling). Snowflake wins for large teams with predictable high concurrency needs and multi cloud requirements.

Reading the query execution plan.

Both BigQuery and Snowflake expose query execution plans. Learning to read them is how you diagnose slow queries.

BigQuery execution plan (in the Console Query Results Execution Graph):
Each stage shows: input rows, output rows, compute time, slot milliseconds consumed
Stages with high slot ms and high input rows are the bottleneck
A stage labeled "Full table scan" on a large table means no partition pruning happened, your WHERE clause didn't use the partition column
A stage with high "shuffle" cost means a join or aggregation required moving data across machines (common with skewed data or unbounded aggregations)

Diagnosis example:

Wrapping the partition column in a function  prevents partition pruning, BigQuery must scan the full table to evaluate the expression for every row. Always filter directly on the partition column.

The Workflow.

Step 1: Check the query's cost before running.

In BigQuery, the dry run API (or the "This query will process X GB" message in the console) tells you the cost before execution. If a query is going to cost $100, do not run it before optimizing it.

Step 2: Identify whether partition pruning is happening.

The "bytes processed" in the execution plan for a date filtered query on a date partitioned table should be approximately. If it's not, the WHERE clause isn't using the partition column correctly.

Step 3: Check clustering effectiveness.

If the query filters on the cluster columns after the partition filter, bytes processed should be smaller than the raw partition size. If bytes processed equals the partition size, either the cluster keys don't match the filter or the clustering has degraded and needs a refresh.

Step 4: Consider materialization.

If the same aggregation (completions by panel by day) is run dozens of times per day, materialize it. The materialized view is computed once; all subsequent queries are served from it.

Step 5: Review the dbt model design.

Partitioning and clustering are defined when the table is created. In dbt:

Produce the Artifact.

You have a BigQuery table fact completions with 2TB of data, partitioned by survey date, clustered by panel id.

A client facing report query takes 45 seconds and costs $10 per run. It runs 50 times per day. Monthly cost: $15,000.

The query:

Deliver:
Two bugs in this query that prevent partition pruning (hint: look at the WHERE clause and how it references the partition column)
Fixed query that uses partition pruning correctly
dbt model config that would define the table with correct partitioning and clustering
Materialization proposal: given 50 runs/day, would materializing the query result make sense? What would the materialized view definition look like, and what would the cost be?
Estimated cost after optimization: if the fixed query scans only 1 month out of 24 months of data, and clustering by panel id reduces bytes scanned by another 40%, what's the per query cost and the monthly cost?

Pitfalls.

Pitfall 1: Wrapping partition columns in functions., any function applied to the partition column disables partition pruning. The warehouse must evaluate the function on every row before it knows which partition to skip. Filter directly: or.

Pitfall 2: Joining to a large unpartitioned dimension table.

A join to dim respondent (50 million rows, not partitioned) scans the entire dimension on every query. For frequent queries, either partition the dimension (if it has a filterable date column) or accept the scan (dimensions are usually much smaller than fact tables).

Pitfall 3: SELECT on a wide table.

Columnar storage's efficiency advantage disappears if you. If an analyst runs, they read all 50 columns, not just the ones they need. In BigQuery, this scans the full partition. Add a style guide rule: no on fact tables in production queries.

Pitfall 4: Snowflake warehouse left running.

A Snowflake X Small warehouse costs $2.20/hour. Left running for a week with no queries, it costs $370. Set auto suspend to 5 minutes of inactivity. This is a surprisingly common cause of unexpectedly large cloud bills.

Terms Used.
Columnar storage: Storing each column separately on disk; enables efficient analytical reads.
Partition pruning: Skipping partitions that don't match a query's filter, reducing bytes scanned.
Clustering / sort key: Physical co location of rows with similar values, reducing scan size within a partition.
Materialized view: A pre computed query result stored as a physical table, automatically refreshed.
Slot: BigQuery's unit of compute; one slot = one vCPU. On demand queries are limited to 2,000 slots; reservations allow higher limits.
Virtual warehouse (Snowflake): A compute cluster that is started, suspended, and billed per second of runtime, separate from storage.
SIMD: Single Instruction Multiple Data, CPU instructions that process multiple values simultaneously; columnar storage enables SIMD accelerated aggregations.

Going Deeper.

Read: BigQuery's "Understanding Cost Optimization" documentation, covers partitioning, clustering, materialized views, and slot reservations with pricing examples.

Read: Snowflake's "Understanding Clustering Keys" documentation, explains when clustering helps, how to monitor clustering depth, and when to reclustering.

Practice: Create a BigQuery dataset, load 10 million rows, run a query with and without partitioning, and compare the bytes processed. The difference is immediately visceral.

Bridge to L09, Orchestration, dbt Style Transforms & Idempotent Reprocessing:

You now understand the physical layer (how the warehouse stores and queries data) and the schema layer (dimensional models and partition design). L09 connects the operations layer: how do you run all these pieces reliably, in the right order, every day? That's orchestration, and the specific question of how to re run historical periods without corrupting data is the idempotent reprocessing problem that separates production pipelines from fragile scripts.


Part 13. Orchestration Dbt.

L09, Orchestration, dbt Style Transforms & Idempotent Reprocessing.
The operational backbone: orchestration turns a collection of scripts into a managed, monitored, recoverable system, and idempotency is the property that makes reprocessing historical data safe.

Tier: Intermediate Lesson handle: Convert a hand written ETL script into a dbt model with tests; wire it into an Airflow DAG with retry logic; demonstrate that it can be backfilled for 30 days without duplicates.

Intuition.

You have five pipeline scripts: extract completions.py, extract respondents.py, build staging.sql, build mart.sql, and generate client report.py. They run as cron jobs. You come in Monday morning and find that Wednesday's mart was built before Wednesday's staging was finished, producing a mart with 40% fewer rows than it should have. Two scripts ran in parallel that shouldn't have. The cron jobs have no dependency management.

You also realize a bug in build staging.sql was silently corrupting completion counts for the past three weeks. You fix the bug but now need to re derive the last 21 days of staging and mart data. You re run the scripts manually for each day. Halfway through, one run produces duplicates because the script wasn't designed to be re run safely.

Orchestration solves the first problem. Idempotency solves the second. Both are necessary to run a production data pipeline.

What's Actually Happening.

What an orchestrator does.

An orchestrator (Airflow, Prefect, Dagster, dbt Cloud) does four things:
Schedules: runs your pipeline on a cadence (daily at 3 AM UTC)
Sequences: enforces dependency order (don't run mart until staging succeeds)
Retries: re runs failed tasks automatically (up to N times, with configurable delay)
Observes: provides a UI and logs showing what ran, what failed, how long it took, and why it failed

Without an orchestrator, these four properties require ad hoc solutions (sleep commands, in bash scripts, custom retry loops) that fail in unexpected ways.

Airflow DAG structure.

Airflow is the most widely used orchestrator. A DAG (Directed Acyclic Graph) in Airflow defines:
A set of tasks
Dependencies between tasks
A schedule
Retry and timeout configuration

Key concepts: the execution date (the date the DAG is "logically" running for, not today's date). This is what enables backfill.: when the DAG is activated for the first time or after a pause, Airflow creates runs for all past execution dates back to start date. This is the backfill mechanism.: limits how many backfill runs execute in parallel, preventing source database overload.

dbt model types and materialization strategies.

dbt supports several materialization types:

view: The model is a SQL view in the warehouse. No data is stored; the query runs every time the view is queried. Good for staging models where freshness matters more than speed.

table: The model is a physical table, rebuilt completely on every. The table is replaced atomically: dbt builds into a staging table, then swaps it with the target. Queries against the model never see partial results.

incremental: The model is a physical table that is updated incrementally, only new or changed rows are processed on each run. The first run builds the full table; subsequent runs process only the incremental window.

On the first run: processes all data, builds the full table.
On subsequent runs: the block activates, limiting the query to recent rows. The tells dbt to MERGE (upsert) results, update existing rows and insert new ones.

ephemeral: The model is a CTE (Common Table Expression), inlined into any model that references it. No physical materialization. Good for reusable transformation logic that doesn't need to be queried directly.

Any model that does gets this query inlined as a CTE, base completions itself is never created as a table or view.

The idempotency requirement.

Idempotency: running the pipeline (or any single step) twice with the same input parameters produces the same output as running it once.

Idempotency is the property that makes reprocessing safe. Without it:
Retrying a failed step duplicates rows
Backfilling a historical period corrupts existing correct data
A bug fix requires manually cleaning up corrupted output before re running

Strategies for idempotency:

Full refresh models: automatically idempotent. The table is truncated and rebuilt; running twice is the same as running once.

Incremental models with unique key: idempotent via MERGE. Running the same day's increment twice merges the same rows twice, result is unchanged.

Partitioned replace: for very large incremental models, replace the whole partition rather than merging row by row:

Running this for 2024 01 15 twice replaces the 2024 01 15 partition with the same data both times. Idempotent, fast, and simple, but requires that the partition be fully re derived (no historical dependencies within the model).

Backfilling 21 days after a bug fix.

Scenario: a bug in stg completions caused completion duration to be reported as 0 for 21 days. You've fixed the bug. You need to re derive the last 21 days of staging and mart data.

In Airflow with a DAG and idempotent models:

Airflow re runs each day's DAG in order. Each run:
Extracts that day's completions from Postgres (idempotent: loads to raw; dedup removes any duplicates from the first run)
Runs for that day (idempotent: incremental model with MERGE or partition replace)
Runs tests (verifies the fix worked)

Because every step is idempotent, re running for days that were previously run correctly does not corrupt them.

Handling the late data problem in incremental models.

Incremental models that only process "today's" data miss records that arrive late. A completion that happened on January 14 but arrived in the pipeline on January 16 would be missed if the January 14 run has already completed.

Solution: extend the lookback window:

This works because the model is idempotent: re processing January 14 and 15 on January 16's run doesn't duplicate them (the MERGE key handles deduplication).

The Workflow.

Step 1: Convert each script to a dbt model.

For each SQL transformation script, create a dbt model. Choose the materialization:
Small, volatile lookup tables: view
Large, frequently queried mart tables: table (if full daily rebuild is fast) or incremental (if 30 minutes to rebuild)
Reusable CTEs: ephemeral

Step 2: Add tests to every model.

Not null on primary keys, unique on surrogate keys, relationships tests on all FKs. Add at least one business logic test per mart table.

Step 3: Build the Airflow DAG.

One task per extraction source, one task for, one for, one quality gate. Define explicit dependencies with. Set retry counts and email alerts.

Step 4: Set and parameterize by ds.

Every task must use (the logical execution date) rather than CURRENT DATE wherever it matters. This is what enables backfill.

Step 5: Verify idempotency.

Manually trigger the DAG twice for the same date and confirm: row counts are identical, no duplicates, no errors.

Step 6: Test the backfill.

Pause the DAG, let it miss 3 days, resume it. Confirm that Airflow automatically runs the missing days and produces correct results.

Produce the Artifact.
dbt model: write the SQL for fact completions as an incremental dbt model in BigQuery. Include: config block with materialization, partition by, cluster by, and unique key; the SELECT statement joining stg completions, dim respondent, and dim date; the block with a 3 day lookback window.
Tests: write the schema.yml file that defines at least 4 tests for fact completions (not null on 2 columns, unique on 1, relationships on 1).
Airflow DAG: write the DAG definition with at least 4 tasks in the correct dependency order. Include retry configuration and email alerting.
Backfill plan: the stg completions model had a bug from 2024 01 01 to 2024 01 21 that set duration seconds to 0. Describe the exact steps to backfill: which Airflow command to run, what happens at each layer (raw, staging, mart), and how you verify the fix is complete.

Pitfalls.

Pitfall 1: Using CURRENT DATE instead of in extraction queries.

If your extraction query says, running it during a backfill for January 1 will extract yesterday's data (from the backfill run date), not January 1's data. Every date reference in a pipeline that supports backfill must use the execution date parameter.

Pitfall 2: Incremental models with no lookback window.

An incremental model that only processes will miss late arriving records. A 3 day lookback (idempotent via MERGE) is the standard defensive pattern.

Pitfall 3: when you need backfill.

Airflow DAGs with skip past execution dates when the DAG is unpaused after a failure or code deployment. This silently skips pipeline runs for the missed period. Use for all production pipelines and manage concurrency with max active runs.

Pitfall 4: dbt incremental model not covered by tests.

Full refresh models are always correct because they rebuild from scratch. Incremental models can accumulate subtle bugs (duplicate keys, missed late data, stale partition data) that tests catch. Run after every incremental run, not just after full refreshes.

Pitfall 5: No alert when the pipeline is consistently slow but not failing.

A pipeline that takes 20 minutes to run is healthy. The same pipeline that takes 3 hours is a sign of a problem (growing table, query regression, resource contention), but if it still succeeds, no failure alert fires. Add SLO monitoring: alert if the pipeline hasn't completed within 2x its historical average duration.

Terms Used.
Orchestrator: A system that schedules, sequences, retries, and monitors pipeline tasks.
DAG: Directed Acyclic Graph, the dependency structure of a pipeline's tasks.
Execution date (ds in Airflow): The logical date a pipeline run is "for," which may be different from the date the run actually executes (during backfill).
Catchup: Airflow's feature for automatically running DAGs for past execution dates when they were missed.
dbt incremental materialization: A dbt model type that processes only new/changed rows on each run, using MERGE or partition replace to update the target table.
is incremental: A dbt Jinja macro that returns True when the model is being run incrementally (not as a full refresh), enabling conditional WHERE clauses.
Full refresh (dbt): Running forces all incremental models to rebuild completely, as if for the first time.
Lookback window: An extended date range in an incremental model (e.g., last 3 days instead of today only) to catch late arriving records while maintaining idempotency via MERGE.

Going Deeper.

Read: The dbt documentation on "Incremental Models", especially the section on incremental strategy options (merge, delete+insert, insert overwrite) and how to choose between them.

Read: Airflow's "Concepts" documentation on DAGs, execution dates, and catchup, understanding the execution date model is essential for building backfill capable pipelines.

Practice: Deploy a dbt project with one incremental model and one Airflow DAG. Pause the DAG for 3 days, then resume it and watch Airflow backfill. Verify no duplicates in the incremental model.

Bridge to L10, Delivering the Client Report:

The pipeline is running, the warehouse is fresh, the tests are green. L10 closes the loop: the client report is the product the entire system exists to produce. Designing it as a product, with SLAs, semantic versioning, a migration process, and a delivery mechanism, is where data engineering skill meets product engineering discipline.


Part 14. Client Report.

L10, Delivering the Client Report: Analytics as a Product.
The pipeline exists to produce this: the client report is the downstream artifact of every engineering decision in this guide, treat it as a product with users, SLAs, versioning, and a migration process.

Tier: Expert Lesson handle: Design the delivery system for a weekly panel completion report: schema, SLA, version migration process, and the client communication for a breaking change.

Intuition.

Every decision in this guide, the OLTP/OLAP split, the ELT architecture, the star schema, the batch pipeline, the quality tests, the warehouse optimization, exists to serve one downstream artifact: the thing the client actually receives. At a research or panel company, that artifact is typically a report: a PDF, an Excel file, a CSV delivery, an API response, or a dashboard. This is the product.

A founding engineer who treats the client report as "just an export query" has built the wrong thing. The client has depended on the report every Monday morning for six months. They've built internal processes around it. When the column order changes, their downstream script breaks. When the metric definition changes without notice, their YoY comparison is wrong. When the delivery is two hours late, they're sending angry emails before the work day starts in New York.

This lesson is about closing the loop between data engineering and the client, treating the report as a product with users, SLAs, semantic contracts, and a release process.

What's Actually Happening.

The report as a contract.

A client report is a contract. The client has agreed (implicitly or explicitly) that:
Specific metrics will be present and named consistently
The methodology for computing those metrics is stable
The report will be delivered by a specific time
Breaking changes will be communicated in advance

When any of these commitments is violated, a column is renamed, a metric definition changes, a delivery is late, a quality error produces wrong numbers, the client's trust is damaged. Rebuilding trust after a data quality incident requires the same effort as rebuilding trust after a product outage.

The engineering implication: every mart model that feeds a client report must be treated with the same discipline as a public API. Backward compatibility matters. Changes require versioning and migration. Breaking changes require advance communication.

The semantic layer: defining metrics once.

The most common root cause of inconsistent reporting is that "revenue" means different things in different reports, different dashboards, and different conversations. The product manager's Looker dashboard uses one definition; the client report uses a slightly different one; the CEO's weekly summary uses a third. When the numbers differ, no one knows which is correct.

The semantic layer is the engineering solution: define each metric once, in code, and have all consumers derive it from the same definition.

dbt Metrics (or a semantic layer tool like Cube.js, Looker LookML, or AtScale) lets you define:

Now every report, dashboard, and API response derives completion rate from this definition. A change to the definition is made in one place, version controlled, reviewed, and deployed, and all consumers see the updated number simultaneously.

Report delivery patterns.

CSV/Excel delivery: the simplest and most common pattern for research clients. A builds the mart; a Python script queries the mart, formats the output, and emails or SFTP delivers the file. Clients can open it in Excel and run their own analysis.

API delivery: a REST or GraphQL endpoint that serves report data on demand. Appropriate when clients have technical teams who want to pull data programmatically. Cache expensive aggregations in Redis or pre compute them as materialized mart tables.

Dashboard delivery: a BI tool (Looker, Metabase, Tableau) pointed at the mart. Clients self serve. The data team owns the mart definitions and the BI tool's metric definitions; clients own their own reports within the tool.

Data SLAs: freshness, completeness, accuracy.

A data SLA is a commitment about the quality and timeliness of data that your clients and internal consumers can plan around.

Freshness SLA: "The weekly panel completion report will be delivered by Monday 8 AM ET." Engineering implication: the pipeline must complete by 7 AM ET to allow 1 hour for generation and delivery. The Airflow DAG must be scheduled for 3 AM ET and must complete within 4 hours.

Completeness SLA: "The report will include all completions from the previous Monday 00:00 UTC through Sunday 23:59 UTC. No completions will be missing unless a source system outage is declared." Engineering implication: the pipeline must handle late arriving records from the source system (a 3 day lookback window in the incremental model) and the delivery script must verify row counts before sending.

Accuracy SLA: "Completion counts will be within 0.5% of the ground truth in the source system, as verified by a reconciliation query run before delivery." Engineering implication: add a reconciliation step that compares the warehouse count to the Postgres count for the report period, and fail delivery if the discrepancy exceeds 0.5%.

Versioning and breaking changes.

A client report schema is a public API. Apply the same versioning discipline:

Non breaking changes (safe to deploy without notice):
Adding a new column
Adding a new metric
Improving data quality (fixing an undercount)
Adding new rows for a new segment

Breaking changes (require advance notice and migration):
Removing a column
Renaming a column
Changing a metric definition that changes the values
Changing the grain of the report (adding or removing a dimension)
Changing the delivery schedule

Migration pattern for a breaking change:
Communicate 4 weeks in advance: email the client with the change, the rationale, the new schema, and a comparison of old vs. new values for a sample period.
Run old and new in parallel: for 2 weeks, deliver both the v1 and v2 report. The client can validate that the new numbers match their expectations.
Cut over: after validation, stop delivering v1 and switch to v2 only.
Maintain v1 for 4 weeks post cutover: in case the client finds issues after the fact.

The report version is in exactly one of these states at any time, the parallel run is the only state where two versions ship simultaneously.

In dbt, this means maintaining two versions of the mart model during the parallel period:

Both are built, tested, and delivered. After cutover, v1 is deprecated and eventually dropped.

The delivery audit log.

Every client report delivery should be logged:

The audit log answers: "did the client receive the report?", "what version did they receive?", and "how many rows were delivered?" It is also the evidence trail for disputes ("you said the completions were 9,800 but we see 10,200 in our system", you can pull the exact rows that were delivered on that date).

Reconciliation before delivery.

Before delivering any client report, run a reconciliation check:

If reconciliation fails, the delivery is blocked and an alert fires. Better to deliver the report one hour late than to deliver wrong numbers.

The Workflow.

Step 1: Define the report schema as a contract.

Write a versioned schema document: every column, its type, its description, how it's computed, and a sample value. Version it (v2.1) and commit it to the repository alongside the dbt model that produces it.

Step 2: Build the semantic layer definitions.

For each metric in the report, define it in the semantic layer (dbt Metrics or equivalent). Ensure the report query derives all metrics from these definitions, not from ad hoc SQL.

Step 3: Add the reconciliation check.

Before the delivery step in the Airflow DAG, add a task that compares warehouse counts to source counts. Set a tolerance (0.5% for completions) and fail the DAG if exceeded.

Step 4: Wire into the delivery DAG.

Every step must succeed before the next step runs.

Step 5: Define and communicate SLAs.

Write a one paragraph SLA statement for each client report: delivery time, completeness window, accuracy tolerance, and what happens when an SLA is missed (notification process, maximum acceptable delay before manual intervention).

Step 6: Build a delivery dashboard.

A simple internal dashboard showing: which reports were delivered on time, which failed, which had reconciliation issues, and which clients haven't received a report in more than N days. This makes SLA adherence visible to the team.

Produce the Artifact.

Design the complete delivery system for a weekly panel completion report:
Report schema (v2.0): list every column in the output file, its type, a one line description, and how it's computed (e.g., ).
SLA document (one paragraph per dimension):
Freshness: when is the report delivered? What triggers it?
Completeness: what date range does it cover? How are late arriving completions handled?
Accuracy: what reconciliation tolerance? What happens if reconciliation fails?
Breaking change migration: the definition of "completion" is changing from "survey submitted" to "survey submitted AND passed quality checks." This will reduce completion counts by approximately 3, 8%.
Write the client communication email
Describe the parallel run period (how long, what do you compare?)
Write the dbt model change (one model for v1, one for v2)
Describe the cutover process
Delivery audit log: write the SQL to answer: "for panel 12345, how many reports were delivered in January 2024, how many were on time, and what was the average rows delivered count?"

Pitfalls.

Pitfall 1: Delivering without reconciliation.

A pipeline bug that produces 5% too many rows goes undetected until the client's analyst notices the number doesn't match their internal tracking. A reconciliation check before delivery catches this. The cost of blocking delivery (one late report) is far lower than the cost of delivering wrong data (client trust, investigation time, potential rebilling).

Pitfall 2: Changing a metric definition without notice.

Changing how "completion rate" is computed, even to fix an error, without notifying the client produces a discontinuity in their time series. They notice the number changed and assume the current value is wrong, not that the historical values were wrong. Communicate metric definition changes in advance, run old and new in parallel, and be explicit about which historical periods are affected.

Pitfall 3: No version number in the report file name.

panel 12345 report.xlsx delivered Monday, then overwritten with a new version on Wednesday. The client saved the Monday file; they don't know there's a Wednesday file. Always version the filename.

Pitfall 4: SLA with no alert on miss.

A report that was supposed to arrive at 8 AM didn't arrive. If no one is alerted, the data team doesn't know. The client emails at 10 AM. By noon, the client is angry and the team is still diagnosing. An SLA timer in the delivery DAG, alert at 8:30 AM if delivery hasn't been logged, catches this in time to manage client expectations proactively.

Pitfall 5: The report grows unboundedly in scope.

The first client report has 5 columns. Six months later, after 20 small requests, it has 40 columns, three different grain levels mixed in the same tab, and a comment section that's added manually. Reports that grow organically without a product review process become unmaintainable. Treat new columns as feature requests: evaluate the cost, version the schema, and sunset old columns actively.

Terms Used.
Semantic layer: A business logic layer that defines metrics once in code and serves them consistently to all downstream consumers.
Reconciliation: A pre delivery check that compares the warehouse count to the source count, blocking delivery if the discrepancy exceeds a defined tolerance.
Delivery SLA: A commitment about when, how completely, and how accurately the report will be delivered.
Breaking change: A change to the report schema or metric definitions that would cause a client's downstream processing to fail or produce different results.
Parallel run period: Running old and new report versions simultaneously during a migration, allowing the client to validate the new version before cutover.
Delivery audit log: A permanent record of every report delivery: who received what, when, in what version, with how many rows.
dbt Metrics: A semantic layer feature in dbt that lets you define business metrics (completion rate, revenue) once and query them consistently.
Version migration: A structured process for transitioning clients from one version of a report schema or metric definition to another, with advance notice and a parallel run period.

Going Deeper.

Read: dbt's "Semantic Layer" documentation (dbt Metrics, dbt 1.6+), the framework for defining business metrics as code.

Read: Netflix's "Data Mesh" blog posts and Airbnb's "Data Quality at Airbnb" post, two of the best treatments of analytics as a product at scale.

Practice: Instrument the delivery of any regular report you produce with a delivery audit log. Add a reconciliation check before the delivery. Run it for two weeks. Count how many times the reconciliation check would have caught a quality issue.

Closing: The Guide as a Whole.

These ten lessons form a complete path from the foundational architecture (OLTP vs. OLAP, L01) through the data stack mechanics (ELT, dimensional modeling, batch and streaming pipelines), up through operations (quality, lineage, orchestration), and out to the client facing product (the report).

The through line is reliability: the data engineering discipline exists to make analytical data trustworthy, fresh, and correctly shaped. Every pattern in this guide, idempotency, quality gates, lineage, partitioning, semantic layer, delivery SLAs, is a mechanism for making the data pipeline a system that other people can depend on.

At a founding engineer level, the skill is knowing when each pattern is necessary and when it's premature. A 5 table Postgres source with 10,000 rows per day doesn't need a streaming pipeline. A client report delivered to one client doesn't need a formal migration process. But a 50 table source with 10 million rows per day, six clients depending on weekly reports, and two analysts who need to trust the mart layer to build their own analysis, that needs most of what's in this guide.

Start with L01 and build the separation. Then add the pipeline (L02, L04). Then shape the data correctly (L03). Then make it trustworthy (L06, L07). Then make it operationally robust (L09). Then add streaming when you genuinely need sub hour freshness (L05). Warehouse optimization (L08) pays off when the data is large enough to make cost meaningful. And the client report (L10) is the north star that all of it should be aimed at from the beginning.


Part 15. Debug.

Data Engineering & Warehousing: Debugging at Staff Level.
The staff level playbook for a layer that fails in the dark, how pipelines break, the first fifteen minutes triage order and why that order, how to bisect a long source to report chain, the classic nightmare bugs, the false trails that waste hours, and when to stop root causing and stabilize instead.

Debugging data engineering is unlike debugging application code in one decisive way: there is usually no crash and no stack trace. The pipeline runs green, exits zero, and produces a number that is plausibly wrong. The failure is discovered downstream, a client sees a completion count drop 12%, an analyst notices revenue doesn't tie out, hours or days after the cause. Your whole craft is compensating for that latency: making failures loud, and when they aren't, cutting the long silent chain into halves until the break reveals itself. This playbook is how a staff engineer does that without flailing.

How this layer fails.

The characteristic failure modes of data pipelines are specific, and recognizing which family you're in is half the battle:
Silent staleness. The job didn't run, or ran on stale source data, and produced yesterday's numbers again. Everything is green. This is the single most common "data is wrong" incident and the easiest to rule out first.
Silent duplication. An incremental append re ingested rows the source updated, or a job ran twice, and a segment's counts are quietly doubled. Row counts go up, which most naive alarms don't watch for.
Silent dropping. A watermark advanced past rows that hadn't committed yet, an extraction paged wrong, or late streaming events fell past a closed window, and rows simply vanish. Counts go down with no error.
Schema drift at the source. An upstream API or Postgres table adds, renames, retypes, or nulls a column. Ingestion keeps working; the meaning of the data changes underneath you.
Semantic drift. No row is wrong, but the definition changed, "active respondent" now counts differently, cents became dollars, a timezone flipped. Every test passes; every downstream number shifts.
Late arriving and out of order data. Event time and processing time diverge; a fact arrives after its dimension, or after its aggregation window closed. Real time and batch numbers disagree.
Backfill and reprocessing corruption. A replay overlaps existing partitions, or an incremental model's merge key is wrong, and reprocessing double writes or leaves orphaned rows.
Cost/performance regression. Not a correctness bug at all, a query starts scanning a whole table because a partition was dropped or a filter stopped pruning. The number is right; the bill or the latency is not.

The trap is treating all of these as "the SQL is wrong." Most are not. They are ingestion, timing, or definition problems wearing a SQL costume.

The triage sequence, the first fifteen minutes.

Do these in this order, because each step rules out the largest remaining chunk of the pipeline before you spend effort on the next. The order is the whole point: debugging a data chain top down or symptom first is how you burn an hour querying data that was never at fault.
Did the job run, once, in order, on fresh input? Open the orchestrator run history, not a SQL editor. Confirm the run happened, succeeded, ran after its upstream dependencies finished, and consumed data that actually advanced since last time. This one check disposes of silent staleness and silent double runs, a huge fraction of all incidents, in under a minute. Why first: it is the cheapest check and eliminates the most common cause.
Is the raw/source data itself already wrong? Before you suspect any transform, reconcile the raw table against the source system for the affected window, row counts or a summed measure. If the warehouse and source already disagree at the raw layer, the bug is in ingestion and nothing in the transformation layer will explain it. Why second: transforms are downstream of raw; there's no point debugging a transform over corrupt input.
Which assertion did or should have fired? Look at the quality test results for the run. A failed test points you almost exactly at the break. Just as telling: a family of failures with no test firing tells you which class of bug you're in (it's a new failure mode you never asserted against) and where to add the missing guard. Why third: the tests are a pre built map of known failure boundaries.
Walk the column upstream with lineage. Only now, with run/ingestion/tests triaged, do you trace the specific wrong column from mart back through staging to raw, checking where the value stops being correct. Why last: it's the most labor intensive step, and the first three usually make it unnecessary or tightly scoped.

If you catch yourself opening a query editor and eyeballing the mart before step 1, stop. That is symptom chasing, and the symptom is the furthest point downstream from the cause.

Localizing the fault, bisection in a pipeline.

A pipeline is a linear chain, source becomes raw becomes staging becomes intermediate becomes mart becomes report, which makes it ideal for bisection. The discipline is to cut the chain in half rather than read it end to end.
Reconcile at the midpoint, not the ends. Pick a layer in the middle (usually staging) and check whether the data is correct there. If staging is already wrong, the bug is upstream of it (ingestion or early transforms) and you've eliminated the entire back half of the pipeline. If staging is right, the bug is downstream and you've eliminated the front half. One check, half the search space gone. Repeat on the half that's still suspect.
Bisect in time as readily as in space. "Was this ever right?" is as powerful as "where is it wrong?" Use the warehouse's point in time / time travel query to find the last run where the number was correct, then look at what changed between that run and the first bad one, a deploy, a source schema change, a backfill. Narrowing when it broke often names the cause faster than tracing where.
Bisect the population. When only some rows are wrong, find the discriminator: is it one panel, one country, one date partition, one source shard, records above a certain id? A wrong subset almost always maps to a specific upstream partition, a specific source system, or a specific code path (the incremental branch vs the full refresh branch). The shape of the wrongness names its origin.
Isolate a single model. In the transformation layer, build one suspect model plus only its upstream dependencies against current source, and read the compiled SQL, not the templated source. Jinja macros hide logic; the compiled query is what actually ran.

The hard bugs.

These are the nightmares, the ones that cost days. Each has a signature and a way a staff engineer corners it.

1. The double counting incremental append. An incremental job appends "new" rows, but the source updates existing records (a respondent revises an answer, an order changes status), so the updated row arrives again and is appended rather than merged. Counts creep upward; no error, no failed schema test. How you corner it: look for a measure that should be stable but is drifting up over time, then group by the merge key and look for duplicates. The fix is an upsert/merge keyed on the source primary key, not an append, and the deeper fix is a reconciliation test against the source count so it can never drift silently again.

2. The watermark that ate uncommitted rows. An incremental extract takes as its high watermark, but rows with an earlier updated at committed to the source after the extract ran (long transactions, clock skew between app servers). Next run starts above the watermark and those rows are skipped forever. This is a heisenbug: re running the job later doesn't reproduce it because by then everything is committed. How you corner it: it shows as a slow, permanent under count that only reconciliation catches, and only for records near run boundaries. The fix is a lookback window, re scan a safety margin below the watermark each run and rely on idempotent merge to absorb the overlap, never a bare on the max timestamp.

3. The late event and the closed window. In a streaming aggregate, an event arrives after the watermark declared its window complete, so it is dropped and the 5 minute count is quietly short. It is prod only (load and network jitter cause the lateness that never appears in test) and non deterministic. How you corner it: the tell is real time aggregates that consistently run slightly below the batch reconciliation of the same window. Check the late arrival/dropped event metric on the stream processor before touching the aggregation logic, the arithmetic is fine; the lateness allowance is too tight.

4. Silent schema drift at the source. An upstream team renames a column, changes a type, or starts emitting nulls, and your ingestion, often schema on read, keeps flowing while the field's meaning rots. Downstream numbers shift with no failure anywhere. How you corner it: the null rate or distribution test on the affected column is what catches it if you wrote one; without it, lineage walk to the raw layer and eyeball the source's recent values. The durable fix is a schema/distribution test at the ingestion boundary and, ideally, a data contract with the upstream owner.

5. The backfill that overlapped a partition. A replay to fix two weeks of missing data re runs date partitions that already had good data, and because the reprocessing wasn't idempotent it double writes, or it half writes and dies leaving a partition with old and new rows mixed. How you corner it: the damage is bounded to the backfilled date range, bisect the population by partition date and you'll see exactly the replayed window is wrong. The fix is partition atomic replacement (delete and replace or insert overwrite the whole partition), never a bare append into an existing partition, and this is why idempotency is a precondition for ever running a backfill.

False trails.

These symptoms reliably point people at the wrong cause. Recognizing them saves the most time:
A green DAG "proves" the data is fine. It proves the tasks executed. A transform can run flawlessly and produce garbage. All green means "no exceptions were thrown," never "the numbers are right."
All quality tests pass, so the data is trusted. Tests only catch failures you asserted against. A brand new failure mode, semantic drift, a unit change, a redefinition, passes every existing test cleanly. Green tests narrow the unknowns; they don't certify correctness.
The count changed, so the pipeline is broken. Real world data has legitimate variance, seasonality, a big client's survey launching, a holiday. Comparing to yesterday rather than the same weekday last week manufactures false alarms and, worse, trains people to mute the alert. Confirm the variance is anomalous against a seasonal baseline before you treat it as a bug.
The SQL must be wrong. The transform is the most visible code, so it draws the eye, but most "wrong number" incidents originate in ingestion (staleness, drops, dupes) or timing (late events), upstream of any SQL. Suspecting the transform first inverts the actual base rates.
The real time and batch numbers should match exactly. They won't, and shouldn't, in the recent window, event time vs processing time skew and in flight late events guarantee a gap that closes over time. A small, shrinking discrepancy near now is expected behavior, not a bug.
The slow/expensive query means the data grew. Often the data is the same size and a query stopped pruning, a partition column changed, a filter got templated wrong, a clustering key was dropped. Read bytes scanned before you blame volume.

When to stop debugging.

A staff engineer knows that root cause is a luxury when a client is currently looking at wrong numbers. The judgment call is mitigate first, root cause second, and doing it without destroying the evidence you'll need.

Stabilize before you diagnose when: a client facing report or dashboard is actively serving wrong data; a bad run is about to feed downstream consumers (the mart is about to be read by a scheduled BI refresh or an API); or a cost regression is burning money by the minute. In these cases the correct first move is to stop the bleeding, pause the pipeline so it stops promoting bad data, roll the affected table back to its last known good version via the warehouse's time travel/restore, or revert the offending deploy, and only then investigate.

How you preserve evidence while stabilizing:
Snapshot the bad state before you overwrite it. Copy the corrupted table (or note the exact time travel timestamp) before restoring, so you can still diagnose the failure after the client sees good numbers again. Restoring without snapshotting destroys the crime scene.
Freeze, don't delete. Pause the orchestrator rather than deleting jobs or data; capture the failing run's logs, the query history, and the input watermark. You want the exact inputs that produced the failure preserved.
Communicate the mitigation as a mitigation. Tell stakeholders the number is restored to last known good and the root cause is still open, never let a rollback masquerade as a fix, or the same bug ships again next run.

Keep root causing (don't just mitigate) when: the failure isn't client visible yet and you have runway; the bug is a class you haven't seen (mitigating without understanding means it recurs); or a rollback would itself lose data. The line is client impact and blast radius: when those are high, stabilize and preserve; when they're low, spend the time to actually understand it, because the durable fix is always a new assertion or contract that makes this failure impossible to ship silently again.

See also.
Tools, the instrument panel these debugging moves operate.
Concepts ladder, the ten rungs, from OLTP/OLAP to analytics as a product, whose failures this playbook covers.
Query Optimization, cornering the cost/performance regressions.
Message Queues, the streaming backbone behind late event and consumer lag bugs.
PostgreSQL, the operational source system where watermark and schema drift bugs originate.


Part 16. Tools.

Data Engineering & Warehousing: Tools.
The staff engineer's instrument panel, the handful of tools that answer "is the data here, is it the right shape, and can I trust it?", how you actually wield each one under fire, and what you must wire up before the pager goes off.

Data engineering fails in the dark. A pipeline is a long chain of moving parts, source becomes raw becomes staging becomes mart becomes report, and a break anywhere upstream shows up as a wrong number in a client's dashboard, hours or days later, with no stack trace. The tools below are how you turn that silence into signal. This is not a tutorial catalog; it is the instrument panel a staff engineer keeps their eyes on, and the specific way each dial gets read when something is wrong.

The toolbox at a glance.

Core tools, deeply.

The orchestrator (Airflow / Dagster / Prefect / dbt Cloud).

What it is. The scheduler and dependency graph that turns a pile of scripts into a managed system: a DAG of steps with explicit ordering (don't build the mart until staging loads), retry logic, alerting, and a run history UI. It is the single pane of glass for "what is the state of every pipeline right now."

How a staff engineer actually uses it. The tutorial teaches you to author DAGs. The staff move is to read run history as a diagnostic instrument. When a number is wrong, you do not open a SQL editor, you open the run history and ask three questions in order: Did the job run at all? Did it succeed or fail? Did it succeed but on the wrong input (ran before the upstream finished, or ran on stale source data)? Half of all "data is wrong" incidents are actually "the job silently didn't run" or "the job ran twice." The orchestrator answers that in ten seconds and saves you an hour of querying data that was never the problem.

One power move. Wire a data freshness check as an explicit sensor/gate at the top of the DAG, not a cron assumption baked into the schedule. Make the pipeline refuse to run, and page, when the source hasn't advanced, rather than cheerfully processing yesterday's data again and producing a plausible but stale mart. A pipeline that fails loudly on stale input is worth ten that succeed quietly on it.

Its blind spot. The orchestrator knows whether a task succeeded, that the SQL executed without error, that the process exited zero. It knows nothing about whether the data is correct. A transform that runs perfectly and produces garbage is a green checkmark here. For that you need the quality layer. Never mistake an all green DAG for trustworthy data.

dbt (the transformation layer).

What it is. The de facto standard for the T in ELT: you write SQL SELECT models, dbt manages them as a dependency DAG, generates the create/insert/merge logic, and runs tests after every build. It also emits a lineage graph and a docs site for free.

How a staff engineer actually uses it. Beyond, the leverage is in three habits. First, you lean on the lineage graph as your map of the transformation layer, before changing any model you check its downstream fan out, because a one line edit to a staging model can silently reshape twenty marts. Second, you treat failures as build failures, not warnings: the discipline is a quality gate where data cannot be promoted to the next layer until assertions pass. Third, you use incremental models with a watermark and a merge strategy to reprocess only new rows, but you keep the ability to do a full refresh, because incremental models accumulate silent drift when the merge key or late arriving updates are handled wrong.

One power move. When you suspect a specific model is the culprit, build and inspect it in isolation against the current source, dbt lets you select and run a single model plus its upstream dependencies rather than the whole DAG. You get the exact intermediate table the bug lives in, in seconds, without rebuilding the world. Pair this with reading the compiled SQL dbt generated (not your templated source), Jinja macros hide a surprising amount of logic, and the compiled query is what actually ran.

Its blind spot. dbt only sees from the raw/staging tables inward. It cannot tell you the source API changed its schema, that ingestion dropped half the rows, or that the load step double wrote. Every dbt test can pass while the raw data feeding it is already wrong. dbt guards the transformation layer; it is blind to ingestion.

The warehouse query engine and its plan/cost view (BigQuery, Snowflake, Redshift, Databricks SQL).

What it is. The columnar analytical engine where the data lives and the transforms run, plus the execution plan and bytes scanned/cost view it exposes for every query.

How a staff engineer actually uses it. For performance and cost work, you do not guess, you read the plan and the bytes scanned. The first thing you look for is a full table scan that partition pruning should have eliminated: if a query filtered on survey date but scanned the whole 2TB table, the table isn't partitioned on the column people actually filter by. The second thing is a shuffle heavy join that denormalization or a pre aggregated table would erase. You also use the engine's time travel / point in time query capability as a debugging tool, being able to query a table as of before the bad run is how you prove what changed, and often how you recover without a full restore.

One power move. Before "optimizing," run the query with a dry run / estimate so the engine tells you how many bytes it would scan without paying to run it. That number is your ground truth for whether partitioning worked: if the estimate drops from 2TB to 40GB after you partition, the pruning is real; if it doesn't move, the query isn't actually filtering on the partition column and you were about to optimize the wrong thing.

Its blind spot. The engine tells you what a query did, bytes, time, plan. It cannot tell you whether the answer is right, whether the table is fresh, or whether an upstream transform corrupted it. A fast, cheap query over wrong data is still wrong. Cost/performance tooling and correctness tooling are different instruments; don't read one for the other.

The data quality / assertion layer (dbt tests, Great Expectations, freshness checks).

What it is. The set of assertions the pipeline runs against its own output: schema tests (column exists, correct type, non null, unique), distribution tests (row count in expected range, null rate stable), business logic tests (completion rate 0, 100%, revenue never negative, foreign keys resolve), and freshness tests (newest record younger than N hours).

How a staff engineer actually uses it. The point is to make the pipeline the first consumer of its own data, so it catches the regression before a client does. The staff nuance is tuning: a naive "row count must equal yesterday's" fires constantly on legitimate variance and gets muted, and a muted alert is worse than no alert. So you write assertions with tolerance bands and, where the domain has seasonality, compare against the same weekday last week rather than yesterday. You treat every real quality incident as a prompt to add the assertion that would have caught it, the test suite is a scar tissue log of every way this pipeline has failed before.

One power move. Add a reconciliation assertion that the naive tests miss: compare the warehouse row count (or a summed measure) against the source system's own count for the same window. Schema and null tests all pass while a dedup bug quietly doubles a segment, only a source vs warehouse reconciliation catches "the data is internally consistent but no longer matches reality."

Its blind spot. Tests only catch the failures you thought to assert. A brand new failure mode, a column that starts meaning something different, a subtle unit change from cents to dollars, sails through a green test suite. The quality layer is necessary and never sufficient; it narrows the unknown unknowns, it doesn't eliminate them.

The catalog & lineage tool (dbt docs, DataHub, OpenLineage/Marquez).

What it is. The map from any column back to its sources, which upstream tables and transforms produced it, plus the human facing index of what each dataset means, who owns it, how fresh it is, and how good it is.

How a staff engineer actually uses it. Lineage is the tool you reach for the instant a stakeholder asks "why did this number change?" You walk the column upstream layer by layer, mart becomes staging becomes raw becomes source, bisecting the pipeline instead of reading it top to bottom. The catalog is how you avoid the Slack archaeology tax: instead of asking who owns the completions table, you look it up and go straight to the owner. Before any change to a widely used model, you read the downstream lineage to size the blast radius.

One power move. Use column level lineage (not just table level) to answer "what breaks if I change this field" precisely. Table level lineage says "forty things depend on this table"; column level says "only these three consumers touch the column you're editing," which turns a terrifying change into a scoped one.

Its blind spot. Lineage graphs are only as complete as the tooling that emits them. dbt's graph is exact for the transformation layer but goes dark at the boundaries, the ingestion step that loaded the raw table, and the BI tool that reads the mart, are often invisible unless you've instrumented them with OpenLineage or equivalent. The gaps in the lineage graph are exactly where the hardest bugs hide.

The message queue console & consumer lag (Kafka, Kinesis, Pub/Sub).

What it is. The buffer that decouples event producers from consumers in a streaming pipeline, and the lag metric that says how far behind real time your consumer is.

How a staff engineer actually uses it. For any streaming incident the first dial you read is consumer lag, and specifically whether it is growing. Flat but high lag is a capacity problem; growing lag is a stuck or crash looping consumer and a countdown to data loss when the retention window expires. You also use the queue to reason about event time vs processing time skew, the gap between when events happened and when they arrived, which is the root of most "the real time numbers don't match the batch numbers" complaints.

One power move. When a stream processor is producing wrong aggregates, check the watermark and late arrival handling before you touch the aggregation logic. Most "the 5 minute window is under counting" bugs are not arithmetic errors, they are events arriving after the watermark closed the window, being silently dropped. The fix is in the lateness allowance, not the sum.

Its blind spot. The queue tells you events are flowing and consumers are keeping up. It cannot tell you the events are correct, a producer emitting malformed or duplicate events shows perfectly healthy lag while poisoning every downstream aggregate. Healthy throughput is not healthy data.

Choosing under pressure.

Four situations cover most of what you'll face. In each, the discipline is to reach for the tool that rules out the largest chunk of the pipeline first, not the tool nearest the symptom.
"A client says the number is wrong." Orchestrator run history first, confirm the job ran, once, in order, on fresh input. Only if the run is clean do you move to lineage to walk the column upstream, then to the quality layer to see which assertion should have fired. Resist the urge to open a SQL editor and start querying the mart; you'll spend an hour on data that was never the problem.
"The report is slow / the warehouse bill spiked." Warehouse plan and bytes scanned view first. This is a cost/performance question, not a correctness one, go straight to the instrument that shows what the query touched. Look for the missing partition prune before anything else; it's the most common and highest leverage cause.
"The real time dashboard disagrees with the batch numbers." Queue console and consumer lag first, then watermark/late arrival handling. This is almost always event time vs processing time skew or dropped late events, not a bug in the aggregation SQL.
"A pipeline just started failing." Orchestrator error and logs first to see where in the DAG it broke, then jump to that layer's tool, dbt for a transform failure, source vs warehouse reconciliation for an ingestion failure. The orchestrator's job is to point you at the right layer so you don't debug all of them.

Setup that pays rent.

The staff move is that the incident is not the time to add logging. Every instrument above only helps if it was wired up before the failure. Configure these in calm times:
Freshness and volume checks on every source and every promotion boundary. A freshness test ("newest record younger than N hours") and a volume band test ("row count within X% of the same weekday last week") on each layer turns silent staleness and silent drops into loud pages. Without these, your first alert is a client email.
Assertions as a promotion gate, not a report. Wire quality tests so a failure blocks data from moving to the next layer and pages, rather than logging a warning nobody reads. A quality dashboard that shows trends is good; a gate that stops bad data is what actually protects the client report.
End to end lineage, including the boundaries. dbt gives you the middle for free; instrument the ingestion step and the BI layer (OpenLineage or equivalent) so lineage doesn't go dark exactly where the hard bugs live. Column level, not just table level.
A reconciliation job you can trust. A scheduled source vs warehouse count/checksum comparison for critical tables. When someone asks "did we lose data?", you want a standing answer, not a scramble to write the query mid incident.
Idempotency and a tested backfill path. Make every job re runnable with the same parameters to the same result, and rehearse the backfill (partition by date replay) before you need it. The two weeks broken pipeline recovery is not the moment to discover your backfill duplicates rows.
Ownership and SLA in the catalog. Every critical table carries an owner and a stated SLA ("completions mart updated by 6 AM UTC"). At 7 AM the alert has a name attached and a promise to measure against, instead of a "who owns this?" thread.

See also.
Debugging at Staff Level, the playbook for when these instruments show trouble.
Concepts ladder, the ten rungs these tools serve, OLTP/OLAP up to analytics as a product.
Query Optimization, deep dive on reading warehouse execution plans.
Message Queues, the streaming backbone behind consumer lag debugging.
Data Modeling, the schema design your marts are built on.


Part 17. Dictionary.

Data Engineering & Warehousing, Dictionary.

Every important term used across the ten lessons of this guide, defined in plain English and arranged roughly alphabetically.
Backfill: Re running a pipeline for a historical date range, either because the pipeline was broken and missed that period, or because a bug was fixed and the data needs to be corrected. A pipeline that supports backfill is parameterized by date and idempotent: running it for the same date twice produces the same result.
Batch pipeline: A pipeline that runs on a fixed schedule (hourly, daily, nightly) and processes data in chunks rather than continuously. Batch pipelines are simpler to build and reason about than streaming pipelines; they are the right default unless the business actually needs sub hour latency.
BigQuery: Google's serverless, columnar cloud data warehouse. Charges by bytes scanned (not by rows or compute time directly). Partitioning and clustering are the primary cost control mechanisms. No infrastructure to manage; compute scales automatically.
Cluster / Clustering key: A physical organization hint in a columnar warehouse (Snowflake's CLUSTER BY, BigQuery's CLUSTER BY, Redshift's sort key) that co locates rows with similar values on disk. Useful for columns frequently used in WHERE filters or JOIN conditions that don't partition cleanly by date.
Columnar storage: A storage format in which each column of a table is stored as a contiguous block on disk, separately from other columns. Analytical queries that touch only a few columns out of many read far less data than row oriented storage would require. Enables high compression (values in a column tend to be similar) and SIMD friendly processing.
Conformed dimension: A dimension table shared across multiple fact tables, e.g., a dim date or dim respondent used by both fact completions and fact survey starts. Conformed dimensions make it possible to join across facts ("completions and starts in the same date range") without ambiguity.
DAG (Directed Acyclic Graph): A set of tasks with explicit dependencies represented as a graph with no cycles. In data engineering, a DAG defines the execution order of pipeline steps: task B runs after task A completes, task C runs after both A and B. Orchestrators like Airflow and dbt both model pipelines as DAGs.
Data catalog: A searchable inventory of datasets, tables, views, models, external files, with descriptions, column definitions, owners, update frequency, quality scores, and sample data. The catalog is the discovery layer for a warehouse; without it, analysts ask in Slack.
Data lake: A storage system (typically cloud object storage like S3 or GCS) that holds raw, unstructured, or semi structured data at low cost before it is transformed into warehouse ready shape. The modern pattern is a "lakehouse" that combines lake storage with warehouse quality query engines (Databricks, BigQuery external tables, Iceberg on S3).
Data lineage: The ability to trace a field or metric back to its origin, which source system, which ingestion job, which transformation step, which version of the model produced it. Column level lineage is the gold standard; table level lineage is the common starting point.
Data mart: A subject oriented subset of the warehouse, organized around a specific business domain or consumer (e.g., "the client delivery mart" vs. "the internal ops mart"). Marts are typically the analyst facing layer; raw and staging tables are the pipeline facing layer.
Data mesh: An organizational architecture in which data ownership is decentralized to domain teams, each responsible for producing its own data as a product with documented contracts. In contrast to a centralized data engineering team that owns all pipelines, data mesh distributes both ownership and accountability.
Data SLA: A service level agreement for a data asset, committing to specific freshness ("updated by 6 AM UTC"), completeness ("no more than 0.1% null rate on key columns"), and accuracy ("deviation from manual spot check within 0.5%"). SLAs are what turn a pipeline from an internal tool into a dependency other systems rely on.
dbt (data build tool): An open source framework that lets analysts write SQL SELECT statements as models, manages dependencies between models as a DAG, runs tests, generates documentation, and handles incremental loading. dbt operates on the T in ELT, it transforms data that is already in the warehouse.
Deduplication: The process of removing or collapsing duplicate records. In data engineering, duplicates arise from retried inserts, CDC (change data capture) log replays, or sources that emit the same event multiple times. Common strategies: SELECT DISTINCT, ROW NUMBER OVER (PARTITION BY id ORDER BY updated at DESC), or MERGE/UPSERT with a unique key.
Dimension table: A table in a dimensional model that contains descriptive attributes about entities, a respondent's country, age bucket, and gender; a panel's client and target quota; a date's week number, quarter, and fiscal year. Dimension tables are typically wide (many columns) and small relative to fact tables.
ELT (Extract, Load, Transform): The modern data pipeline pattern in which raw data is extracted from the source and loaded directly into the warehouse (or data lake), where transformation happens using the warehouse's own compute and SQL. Preferred over ETL in cloud warehouse contexts because raw data is preserved and transformation logic is version controlled SQL.
ETL (Extract, Transform, Load): The traditional pipeline pattern in which data is extracted from a source, transformed on a dedicated ETL server or service before it reaches the warehouse, and then loaded in a processed form. Still appropriate when transformation must happen before data is stored (e.g., for compliance or latency reasons).
Event time: The timestamp at which an event actually occurred in the real world, when a survey was completed, when a click happened. Distinct from processing time (when the system received and processed the event). The difference matters in streaming pipelines where events arrive late.
Exactly once semantics: The guarantee that each event in a streaming pipeline is processed exactly once, not zero times (at most once) and not more than once (at least once). Exactly once requires coordination between the source, the processor, and the sink and is the hardest semantic guarantee to achieve.
Fact table: A table in a dimensional model that records observations, things that happened, with a timestamp, foreign keys pointing to dimension tables, and numeric measures (count, revenue, duration, score). Fact tables are typically tall (many rows) and narrow (few columns, mostly keys and measures).
Freshness: A data quality dimension measuring how recent the most recent record is relative to now. A freshness check asserts "the max(updated at) in this table is less than 2 hours ago." Freshness failure is often the first sign that a pipeline is broken.
Full refresh: A pipeline strategy that truncates the destination table and re loads all data from the source on every run. Simple and always correct, but expensive at scale. Appropriate for small or slowly changing datasets and for situations where incremental logic is too complex to maintain correctly.
Grain: The level of detail a fact table represents, what one row means. The grain of fact completions might be "one completed survey response per respondent per survey." Defining grain explicitly prevents mixing incompatible observations in the same fact table.
High watermark: A bookmark in an incremental pipeline that records the maximum value of a monotonically increasing column (typically updated at or id) from the last successful run. On the next run, the pipeline extracts only rows with a value higher than the watermark. Simple and common; breaks if the source does not reliably update updated at on changes.
Idempotency: The property that running a pipeline or transformation multiple times with the same inputs produces the same result as running it once. Idempotent pipelines are safe to retry on failure and safe to re run for backfill. Non idempotent pipelines accumulate duplicates or errors on retry.
Incremental model: A dbt (or equivalent) model that, on each run, processes only new or changed rows rather than rebuilding the entire table. Requires a watermark strategy and a merge/upsert logic. More complex than full refresh models but necessary at scale.
Late arriving data: Events or records that arrive at the pipeline after the processing window for their event time has already closed. A survey completion with a timestamp from yesterday arriving in today's batch. Handling late arrivals requires either re opening closed windows (complex) or accepting a configurable latency tolerance.
Lookup table: A small reference table that maps codes or identifiers to human readable values, country codes to country names, question IDs to question text. Often implemented as a dimension table in a star schema.
Materialization: The act of computing a query or model and storing the result as a physical table rather than a view. Materialization pays compute once and amortizes it across many queries. Trade off: the materialized result becomes stale as soon as the underlying data changes.
Medallion architecture: A layered warehouse pattern (Bronze / Silver / Gold) that separates raw ingested data (Bronze), cleaned and validated data (Silver), and business ready aggregated data (Gold). A common organizational convention rather than a technical requirement.
OLAP (Online Analytical Processing): Database workloads characterized by full column scans, aggregations across millions of rows, complex multi table joins, and few concurrent writers. Optimized by columnar storage, compression, and pre computed aggregates. Contrast with OLTP.
OLTP (Online Transaction Processing): Database workloads characterized by many concurrent short transactions, point lookups and updates by primary key, and normalized schemas that minimize write amplification. Optimized by row oriented storage, indexes, and lock based concurrency. Contrast with OLAP.
Orchestrator: A system that schedules, sequences, retries, and monitors pipeline tasks according to a DAG of dependencies. Examples: Apache Airflow, Prefect, Dagster, dbt Cloud, AWS Step Functions. The orchestrator is the operational backbone of a data platform.
Partition / Partitioning: Dividing a large table into logical or physical segments based on the values of a column, typically a date column. Queries that filter on the partition column skip non matching partitions entirely, dramatically reducing bytes scanned. Partitioning is the highest leverage cost and performance optimization in columnar warehouses.
Pipeline: An automated sequence of steps that moves data from a source to a destination, optionally transforming it along the way. At minimum: extract, load. Typically also: validate, transform, test.
Processing time: The timestamp at which a streaming system received and processed an event, as opposed to the event time (when the event occurred). Processing time is always monotonically increasing; event time may arrive out of order.
Raw layer / Staging layer: The first landing zone in the warehouse for ingested data. Raw (or Bronze) holds data exactly as it came from the source, no transformation, no filtering. Staging applies minimal cleaning (type casting, column renaming) before the data moves to mart models. Preserving the raw layer means you can always re derive downstream transforms.
Semantic layer: A business logic layer that defines metrics (revenue, completion rate, active respondent) once, as code, and serves them consistently to all downstream consumers, BI tools, APIs, reports. Examples: dbt Metrics, Cube.js, Looker LookML, AtScale.
Slowly Changing Dimension (SCD): A dimension that changes over time, a respondent changes country, a panel changes client. SCD Type 1 overwrites the old value (simple, loses history). SCD Type 2 adds a new row with validity dates (preserves full history, makes queries more complex). SCD Type 3 adds a "previous value" column (partial history, rarely right).
Snowflake (schema): A dimensional model variant in which dimension tables are normalized, country is a separate table referenced from the respondent dimension. More storage efficient than a star schema, but adds joins. Also the name of a popular cloud data warehouse product.
Snowflake (warehouse product): A cloud data warehouse that separates compute from storage, allowing multiple compute "warehouses" (clusters) to query the same data simultaneously. Charges by compute seconds consumed. Known for easy scaling and multi cluster workload isolation.
Star schema: The canonical dimensional model layout: one central fact table with foreign keys pointing outward to fully denormalized dimension tables. Simple to understand, fast to query (few joins), and the standard for most analytical marts.
Stream processing: Continuous computation over data as it arrives, rather than accumulating it and processing it in batches. Enables sub second to sub minute latency for aggregations and alerts. Tools: Apache Flink, Spark Structured Streaming, Kafka Streams, Google Dataflow.
Surrogate key: A system generated, meaningless integer or UUID used as the primary key of a dimension table, separate from the natural key (the business identifier from the source system). Surrogate keys insulate the warehouse from source system changes and are required for SCD Type 2.
Transformation: Any operation that changes the shape, type, granularity, or content of data, casting strings to timestamps, joining respondent demographic data onto completions, aggregating row level events into daily summaries. In ELT, transformations are SQL models running inside the warehouse.
Upsert / MERGE: A write operation that inserts a row if no row with the same key exists, or updates the existing row if one does. The primary operation for incremental models that must handle both new and updated records. Implemented as SQL MERGE or INSERT. ON CONFLICT in most warehouses.
Watermark: In streaming pipelines, a progressing threshold that signals "I have seen all events with event time ≤ T." When the watermark advances past the end of a window, the system can safely close that window and emit its results. The watermark lag (how far behind real time the watermark is allowed to be) controls the trade off between latency and completeness.
Window (streaming): A bounded time range over which a streaming aggregation is computed. Tumbling window: fixed, non overlapping (0:00, 0:05, 0:05, 0:10). Hopping window: fixed size with a shorter advance interval (overlapping). Session window: opened by an event and closed after a gap of inactivity.
Workflow / DAG run: A single execution instance of a DAG in an orchestrator. Each run is parameterized (typically by execution date) and produces a log of task successes, failures, and retries. DAG runs are the unit of observability and retry in a pipeline system.
