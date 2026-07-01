# Data Engineering & Warehousing — Dictionary

Every important term used across the ten lessons of this guide, defined in plain English and arranged roughly alphabetically.

---

- **Backfill**: Re-running a pipeline for a historical date range — either because the pipeline was broken and missed that period, or because a bug was fixed and the data needs to be corrected. A pipeline that supports backfill is parameterized by date and idempotent: running it for the same date twice produces the same result.

- **Batch pipeline**: A pipeline that runs on a fixed schedule (hourly, daily, nightly) and processes data in chunks rather than continuously. Batch pipelines are simpler to build and reason about than streaming pipelines; they are the right default unless the business actually needs sub-hour latency.

- **BigQuery**: Google's serverless, columnar cloud data warehouse. Charges by bytes scanned (not by rows or compute time directly). Partitioning and clustering are the primary cost-control mechanisms. No infrastructure to manage; compute scales automatically.

- **Cluster / Clustering key**: A physical organization hint in a columnar warehouse (Snowflake's CLUSTER BY, BigQuery's CLUSTER BY, Redshift's sort key) that co-locates rows with similar values on disk. Useful for columns frequently used in WHERE filters or JOIN conditions that don't partition cleanly by date.

- **Columnar storage**: A storage format in which each column of a table is stored as a contiguous block on disk, separately from other columns. Analytical queries that touch only a few columns out of many read far less data than row-oriented storage would require. Enables high compression (values in a column tend to be similar) and SIMD-friendly processing.

- **Conformed dimension**: A dimension table shared across multiple fact tables — e.g., a `dim_date` or `dim_respondent` used by both `fact_completions` and `fact_survey_starts`. Conformed dimensions make it possible to join across facts ("completions and starts in the same date range") without ambiguity.

- **DAG (Directed Acyclic Graph)**: A set of tasks with explicit dependencies represented as a graph with no cycles. In data engineering, a DAG defines the execution order of pipeline steps: task B runs after task A completes, task C runs after both A and B. Orchestrators like Airflow and dbt both model pipelines as DAGs.

- **Data catalog**: A searchable inventory of datasets — tables, views, models, external files — with descriptions, column definitions, owners, update frequency, quality scores, and sample data. The catalog is the discovery layer for a warehouse; without it, analysts ask in Slack.

- **Data lake**: A storage system (typically cloud object storage like S3 or GCS) that holds raw, unstructured, or semi-structured data at low cost before it is transformed into warehouse-ready shape. The modern pattern is a "lakehouse" that combines lake storage with warehouse-quality query engines (Databricks, BigQuery external tables, Iceberg on S3).

- **Data lineage**: The ability to trace a field or metric back to its origin — which source system, which ingestion job, which transformation step, which version of the model produced it. Column-level lineage is the gold standard; table-level lineage is the common starting point.

- **Data mart**: A subject-oriented subset of the warehouse, organized around a specific business domain or consumer (e.g., "the client delivery mart" vs. "the internal ops mart"). Marts are typically the analyst-facing layer; raw and staging tables are the pipeline-facing layer.

- **Data mesh**: An organizational architecture in which data ownership is decentralized to domain teams, each responsible for producing its own data as a product with documented contracts. In contrast to a centralized data engineering team that owns all pipelines, data mesh distributes both ownership and accountability.

- **Data SLA**: A service-level agreement for a data asset — committing to specific freshness ("updated by 6 AM UTC"), completeness ("no more than 0.1% null rate on key columns"), and accuracy ("deviation from manual spot-check within 0.5%"). SLAs are what turn a pipeline from an internal tool into a dependency other systems rely on.

- **dbt (data build tool)**: An open-source framework that lets analysts write SQL SELECT statements as models, manages dependencies between models as a DAG, runs tests, generates documentation, and handles incremental loading. dbt operates on the T in ELT — it transforms data that is already in the warehouse.

- **Deduplication**: The process of removing or collapsing duplicate records. In data engineering, duplicates arise from retried inserts, CDC (change data capture) log replays, or sources that emit the same event multiple times. Common strategies: SELECT DISTINCT, ROW_NUMBER() OVER (PARTITION BY id ORDER BY updated_at DESC), or MERGE/UPSERT with a unique key.

- **Dimension table**: A table in a dimensional model that contains descriptive attributes about entities — a respondent's country, age bucket, and gender; a panel's client and target quota; a date's week number, quarter, and fiscal year. Dimension tables are typically wide (many columns) and small relative to fact tables.

- **ELT (Extract, Load, Transform)**: The modern data pipeline pattern in which raw data is extracted from the source and loaded directly into the warehouse (or data lake), where transformation happens using the warehouse's own compute and SQL. Preferred over ETL in cloud warehouse contexts because raw data is preserved and transformation logic is version-controlled SQL.

- **ETL (Extract, Transform, Load)**: The traditional pipeline pattern in which data is extracted from a source, transformed on a dedicated ETL server or service before it reaches the warehouse, and then loaded in a processed form. Still appropriate when transformation must happen before data is stored (e.g., for compliance or latency reasons).

- **Event time**: The timestamp at which an event actually occurred in the real world — when a survey was completed, when a click happened. Distinct from processing time (when the system received and processed the event). The difference matters in streaming pipelines where events arrive late.

- **Exactly-once semantics**: The guarantee that each event in a streaming pipeline is processed exactly once — not zero times (at-most-once) and not more than once (at-least-once). Exactly-once requires coordination between the source, the processor, and the sink and is the hardest semantic guarantee to achieve.

- **Fact table**: A table in a dimensional model that records observations — things that happened — with a timestamp, foreign keys pointing to dimension tables, and numeric measures (count, revenue, duration, score). Fact tables are typically tall (many rows) and narrow (few columns, mostly keys and measures).

- **Freshness**: A data quality dimension measuring how recent the most recent record is relative to now. A freshness check asserts "the max(updated_at) in this table is less than 2 hours ago." Freshness failure is often the first sign that a pipeline is broken.

- **Full refresh**: A pipeline strategy that truncates the destination table and re-loads all data from the source on every run. Simple and always correct, but expensive at scale. Appropriate for small or slowly-changing datasets and for situations where incremental logic is too complex to maintain correctly.

- **Grain**: The level of detail a fact table represents — what one row means. The grain of `fact_completions` might be "one completed survey response per respondent per survey." Defining grain explicitly prevents mixing incompatible observations in the same fact table.

- **High-watermark**: A bookmark in an incremental pipeline that records the maximum value of a monotonically increasing column (typically `updated_at` or `id`) from the last successful run. On the next run, the pipeline extracts only rows with a value higher than the watermark. Simple and common; breaks if the source does not reliably update `updated_at` on changes.

- **Idempotency**: The property that running a pipeline or transformation multiple times with the same inputs produces the same result as running it once. Idempotent pipelines are safe to retry on failure and safe to re-run for backfill. Non-idempotent pipelines accumulate duplicates or errors on retry.

- **Incremental model**: A dbt (or equivalent) model that, on each run, processes only new or changed rows rather than rebuilding the entire table. Requires a watermark strategy and a merge/upsert logic. More complex than full-refresh models but necessary at scale.

- **Late-arriving data**: Events or records that arrive at the pipeline after the processing window for their event time has already closed. A survey completion with a timestamp from yesterday arriving in today's batch. Handling late arrivals requires either re-opening closed windows (complex) or accepting a configurable latency tolerance.

- **Lookup table**: A small reference table that maps codes or identifiers to human-readable values — country codes to country names, question IDs to question text. Often implemented as a dimension table in a star schema.

- **Materialization**: The act of computing a query or model and storing the result as a physical table rather than a view. Materialization pays compute once and amortizes it across many queries. Trade-off: the materialized result becomes stale as soon as the underlying data changes.

- **Medallion architecture**: A layered warehouse pattern (Bronze / Silver / Gold) that separates raw ingested data (Bronze), cleaned and validated data (Silver), and business-ready aggregated data (Gold). A common organizational convention rather than a technical requirement.

- **OLAP (Online Analytical Processing)**: Database workloads characterized by full-column scans, aggregations across millions of rows, complex multi-table joins, and few concurrent writers. Optimized by columnar storage, compression, and pre-computed aggregates. Contrast with OLTP.

- **OLTP (Online Transaction Processing)**: Database workloads characterized by many concurrent short transactions, point lookups and updates by primary key, and normalized schemas that minimize write amplification. Optimized by row-oriented storage, indexes, and lock-based concurrency. Contrast with OLAP.

- **Orchestrator**: A system that schedules, sequences, retries, and monitors pipeline tasks according to a DAG of dependencies. Examples: Apache Airflow, Prefect, Dagster, dbt Cloud, AWS Step Functions. The orchestrator is the operational backbone of a data platform.

- **Partition / Partitioning**: Dividing a large table into logical or physical segments based on the values of a column — typically a date column. Queries that filter on the partition column skip non-matching partitions entirely, dramatically reducing bytes scanned. Partitioning is the highest-leverage cost and performance optimization in columnar warehouses.

- **Pipeline**: An automated sequence of steps that moves data from a source to a destination, optionally transforming it along the way. At minimum: extract, load. Typically also: validate, transform, test.

- **Processing time**: The timestamp at which a streaming system received and processed an event, as opposed to the event time (when the event occurred). Processing time is always monotonically increasing; event time may arrive out of order.

- **Raw layer / Staging layer**: The first landing zone in the warehouse for ingested data. Raw (or Bronze) holds data exactly as it came from the source — no transformation, no filtering. Staging applies minimal cleaning (type casting, column renaming) before the data moves to mart models. Preserving the raw layer means you can always re-derive downstream transforms.

- **Semantic layer**: A business logic layer that defines metrics (revenue, completion rate, active respondent) once, as code, and serves them consistently to all downstream consumers — BI tools, APIs, reports. Examples: dbt Metrics, Cube.js, Looker LookML, AtScale.

- **Slowly Changing Dimension (SCD)**: A dimension that changes over time — a respondent changes country, a panel changes client. SCD Type 1 overwrites the old value (simple, loses history). SCD Type 2 adds a new row with validity dates (preserves full history, makes queries more complex). SCD Type 3 adds a "previous value" column (partial history, rarely right).

- **Snowflake (schema)**: A dimensional model variant in which dimension tables are normalized — country is a separate table referenced from the respondent dimension. More storage-efficient than a star schema, but adds joins. Also the name of a popular cloud data warehouse product.

- **Snowflake (warehouse product)**: A cloud data warehouse that separates compute from storage, allowing multiple compute "warehouses" (clusters) to query the same data simultaneously. Charges by compute-seconds consumed. Known for easy scaling and multi-cluster workload isolation.

- **Star schema**: The canonical dimensional model layout: one central fact table with foreign keys pointing outward to fully denormalized dimension tables. Simple to understand, fast to query (few joins), and the standard for most analytical marts.

- **Stream processing**: Continuous computation over data as it arrives, rather than accumulating it and processing it in batches. Enables sub-second to sub-minute latency for aggregations and alerts. Tools: Apache Flink, Spark Structured Streaming, Kafka Streams, Google Dataflow.

- **Surrogate key**: A system-generated, meaningless integer or UUID used as the primary key of a dimension table, separate from the natural key (the business identifier from the source system). Surrogate keys insulate the warehouse from source-system changes and are required for SCD Type 2.

- **Transformation**: Any operation that changes the shape, type, granularity, or content of data — casting strings to timestamps, joining respondent demographic data onto completions, aggregating row-level events into daily summaries. In ELT, transformations are SQL models running inside the warehouse.

- **Upsert / MERGE**: A write operation that inserts a row if no row with the same key exists, or updates the existing row if one does. The primary operation for incremental models that must handle both new and updated records. Implemented as SQL MERGE or INSERT ... ON CONFLICT in most warehouses.

- **Watermark**: In streaming pipelines, a progressing threshold that signals "I have seen all events with event time ≤ T." When the watermark advances past the end of a window, the system can safely close that window and emit its results. The watermark lag (how far behind real time the watermark is allowed to be) controls the trade-off between latency and completeness.

- **Window (streaming)**: A bounded time range over which a streaming aggregation is computed. Tumbling window: fixed, non-overlapping (0:00–0:05, 0:05–0:10). Hopping window: fixed size with a shorter advance interval (overlapping). Session window: opened by an event and closed after a gap of inactivity.

- **Workflow / DAG run**: A single execution instance of a DAG in an orchestrator. Each run is parameterized (typically by execution date) and produces a log of task successes, failures, and retries. DAG runs are the unit of observability and retry in a pipeline system.
