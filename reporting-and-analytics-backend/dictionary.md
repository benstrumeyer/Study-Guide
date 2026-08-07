
# Reporting & Analytics Backend — Dictionary

**additive measure** — A number that can be correctly summed across any dimension (revenue, order count, units sold). Additive measures are safe to pre-aggregate and roll up, which is what makes rollup tables work at all.

**aggregation query** — A query that collapses many rows into fewer summary rows (SUM, COUNT, AVG, GROUP BY). These are the expensive end of the query spectrum because they typically scan large row ranges instead of hitting an index on a single key.

**append-only log** — A data structure (or storage pattern) where new records are only ever added, never updated or deleted in place. Event streams are usually built on an append-only log because it makes replay, auditing, and incremental processing straightforward.

**backfill** — Reprocessing historical data to populate or correct an aggregate, table, or pipeline stage after the fact — e.g., after fixing a bug in the aggregation logic or adding a new metric that needs history. Backfills are often the riskiest operation in a reporting system because they can be slow, resource-intensive, and easy to run twice by accident.

**blast radius** — How much of the system is affected if a given piece of work goes wrong or gets too expensive. A slow dashboard query run directly against the primary OLTP database has a large blast radius (it can degrade checkout); the same query against a read replica has a small one.

**build vs buy** — The decision of whether to build your own pipeline/warehouse/BI tooling or adopt an existing product (Snowflake, BigQuery, Looker, etc.). For reporting backends this is usually a question of scale and team size: hand-rolled rollup tables are fine early; past a certain volume or query complexity, buying a warehouse is cheaper than maintaining bespoke aggregation code.

**cache invalidation** — The act of marking a cached result as no longer valid, either explicitly (on write) or implicitly (via TTL expiry). Getting this wrong is one of the two canonically hard problems in computer science, and reporting systems usually sidestep it by favoring TTL-based staleness over exact invalidation.

**cache stampede (thundering herd)** — What happens when a popular cached report expires and many concurrent requests all miss the cache at once, each re-running the same expensive query simultaneously and overwhelming the backend. Solved with single-flight locking or serve-stale-while-revalidate.

**CQRS (Command Query Responsibility Segregation)** — An architectural pattern that splits the write path (commands, which mutate state) from the read path (queries, which only read) into separate models, sometimes separate stores entirely. Reporting systems are a natural application of CQRS: writes go to the normalized OLTP schema, reads come from a separately shaped, denormalized read model.

**columnar storage** — A storage layout that groups values by column rather than by row, so a query that touches 3 of 50 columns only reads those 3 columns' data. This makes large scans and aggregations fast, at the cost of slow single-row lookups and updates — the opposite tradeoff from row-oriented storage. Warehouses (Redshift, BigQuery, Snowflake) are columnar.

**connection pool exhaustion** — A failure mode where all available database connections are in use (often held by slow analytical queries) so new requests — including simple, fast transactional ones like "place order" — have nowhere to go and start timing out. This is the concrete mechanism by which a dashboard query can take down checkout.

**dashboard query** — A query issued on behalf of a reporting UI, typically an aggregation over a wide time range or many rows, run on-demand or on a refresh interval. The problem class this whole guide exists to solve: dashboard queries are shaped very differently from the point lookups an OLTP database is tuned for.

**data pipeline** — The sequence of steps that moves data from source systems (application databases, event streams) through transformation (aggregation, cleaning, joining) into a form ready for reporting. Can be as simple as a nightly cron job populating a summary table, or as complex as a multi-stage ETL/ELT system feeding a warehouse.

**data warehouse** — A database system built specifically for analytical workloads: columnar storage, MPP execution, and query optimizers tuned for large scans and joins rather than point lookups. The destination you graduate to when rollup tables and read replicas on your OLTP database stop being enough (see [data-engineering-warehousing dictionary](../data-engineering-warehousing/dictionary.md)).

**denormalization** — Deliberately duplicating or pre-combining data (rather than keeping it normalized into separate tables joined at query time) so reads don't need expensive joins. The core technique behind read models, rollup tables, and materialized views.

**eventual consistency** — A guarantee that replicas will converge to the same state given enough time with no new writes, but may disagree at any given instant. Read replicas used for reporting are eventually consistent with the primary — a report can lag reality by seconds or minutes.

**event stream** — A continuous, ordered sequence of discrete event records (e.g., "order placed," "user signed up") published as they happen, typically consumed by one or more downstream processors. The raw input to event-driven analytics and metrics pipelines.

**event-driven analytics** — An approach where analytics are derived by consuming a stream of events (rather than querying application tables directly), letting the reporting side stay decoupled from the OLTP schema and scale independently.

**fact table** — In a star schema, the central table holding one row per measured event (a sale, a page view, a signup) plus foreign keys to dimension tables and additive measures to aggregate. Fact tables are usually large, append-heavy, and the primary target of aggregation queries.

**freshness SLA** — An explicit commitment to how stale reporting data is allowed to be (e.g., "dashboards reflect data no more than 15 minutes old"). Making this explicit is what lets you choose cheaply between real-time queries, cached results, and scheduled batch refreshes instead of guessing.

**full table scan** — A query execution plan that reads every row in a table because no index narrows the search, or because the query genuinely needs to touch most rows (as aggregations often do). Fine on a warehouse or read replica sized for it; dangerous on a live OLTP primary.

**grain (granularity)** — The level of detail a single row in a fact or rollup table represents (e.g., "one row per order line item" vs. "one row per day per product"). Choosing the wrong grain for a rollup table is the most common reason it can't answer the questions dashboards actually ask.

**high-watermark** — The cursor value (usually a timestamp or an incrementing ID) marking how far an incremental aggregation job has already processed. Each run only processes rows past the high-watermark, then advances it — this is what makes incremental aggregation cheap instead of a full reprocess every time.

**HyperLogLog** — A probabilistic algorithm for estimating COUNT DISTINCT (e.g., unique visitors) using a small fixed amount of memory, trading a small, bounded error rate for the ability to compute and merge distinct counts across huge datasets cheaply — something exact COUNT DISTINCT can't do incrementally.

**idempotent merge** — Applying a batch of aggregated data to a summary table in a way that produces the same end result no matter how many times it's re-run (e.g., "upsert by date+dimension key" instead of "always insert"). Essential for safe backfills and retryable pipeline jobs.

**incremental aggregation** — Updating a rollup/summary table by processing only new or changed data since the last run (tracked via a high-watermark), rather than recomputing the whole aggregate from scratch. Makes scheduled refreshes fast enough to run frequently.

**ingestion** — The step of getting raw data (from application databases, event streams, or third-party sources) into a pipeline or warehouse in the first place, before any transformation or aggregation happens.

**late-arriving data** — Records that show up after the time window they logically belong to has already been aggregated (e.g., a mobile event queued offline and synced two days later). Left unhandled, it silently makes historical rollups permanently wrong; handling it requires restatement.

**load isolation** — Physically or logically separating workloads (e.g., transactional traffic vs. analytical queries) onto different resources — different databases, replicas, or connection pools — so that heavy load in one doesn't starve the other. The general strategy behind read replicas, rollup tables, and separate warehouses.

**materialized view** — A view whose result set is physically computed and stored (not recomputed on every read), then refreshed on some schedule or trigger. Gives view-like query convenience with rollup-table-like read performance, at the cost of staleness between refreshes.

**metrics table** — A denormalized table specifically shaped to hold computed metric values (often keyed by metric name, dimension, and time bucket) rather than raw business entities, making it cheap and uniform for dashboards to query regardless of how the underlying metric was computed.

**MPP (massively parallel processing)** — A database architecture that splits a query across many independent compute nodes working on their own slice of data in parallel, then combines results. What lets warehouses scan billions of rows in seconds; OLTP databases are typically single-node and don't do this.

**non-additive measure** — A number that cannot be correctly summed across a dimension without recomputing from raw data — averages, ratios, and distinct counts are the classic examples (you can't sum two daily averages to get the weekly average). These break naive rollup strategies and need special handling (weighted averages, HyperLogLog, storing the underlying additive components instead).

**normalized schema** — A schema designed to minimize data duplication by splitting information into related tables joined at query time (standard OLTP design, e.g., 3rd normal form). Great for write consistency, expensive for read-heavy aggregation because every report needs multiple joins.

**OLAP (Online Analytical Processing)** — Workloads and systems optimized for complex read queries over large volumes of data — aggregations, trends, cross-cutting reports — usually tolerant of some staleness. What reporting and dashboards need.

**OLTP (Online Transactional Processing)** — Workloads and systems optimized for many small, fast, concurrent read/write transactions that must be immediately consistent — placing an order, updating a cart. What your application's primary database is built and tuned for; the thing you must not let reporting queries choke.

**point lookup** — A query that fetches one row (or a small, index-backed set of rows) by key — "get order #4521." Cheap, fast, and what OLTP databases are optimized for; the opposite of an aggregation query.

**pre-aggregation** — Computing summary values ahead of time (on a schedule or incrementally) rather than at query time, so a dashboard read is a cheap lookup against already-summed numbers instead of a live scan-and-sum. The umbrella strategy behind rollup tables, summary tables, and materialized views.

**pre-join** — Combining data from multiple normalized tables into a single denormalized table ahead of time, so reporting queries don't have to perform the join live. A specific denormalization technique that removes join cost from the read path.

**primary (leader)** — The single database instance that accepts writes in a replicated setup; replicas copy from it. All transactional writes go here — it's the resource you're protecting when you route reporting reads elsewhere.

**query contention** — Multiple queries competing for the same limited resources (CPU, I/O, locks, connections) such that they slow each other down. The root cause of "the dashboard query made checkout slow" — both were fighting over the same primary database.

**read model** — The denormalized, read-optimized representation of data that a reporting/query path reads from, as distinguished from the write model. Central to CQRS.

**read replica** — A copy of the primary database that receives a continuous stream of changes and serves read-only queries, isolating that read load from the primary. The first and cheapest tool for keeping dashboard queries from starving checkout — at the cost of replication lag.

**read-your-writes** — A consistency guarantee that a user who just wrote data will see that write reflected in their own subsequent reads. Easy to violate accidentally when reporting reads go to a lagging replica right after a write — the classic "I just placed the order, why doesn't the dashboard show it" bug.

**replication lag** — The delay between a write landing on the primary and that write becoming visible on a replica. Directly determines how stale a read-replica-backed report can be, and is the concrete cost of the eventual consistency tradeoff.

**restatement** — Recomputing and overwriting previously published aggregate values because the underlying data changed (late-arriving data, a bug fix, a returned order). Requires idempotent merge logic so restating doesn't double-count or corrupt the rollup.

**result cache** — Storing the output of an expensive query (not the underlying data) keyed by the query's parameters, so identical or near-identical requests can be served without recomputing. The cheapest lever for a dashboard that's hit repeatedly with the same filters.

**row-oriented storage** — A storage layout that keeps all columns of a single row physically together, optimized for fetching or writing whole records at once. What OLTP databases typically use — great for point lookups and transactional writes, poor for scanning one column across millions of rows.

**rollup table** — A table storing data pre-aggregated at a coarser grain than the source (e.g., daily-per-product totals instead of every order line). The concrete implementation of pre-aggregation; usually populated by scheduled refresh or incremental aggregation.

**scheduled refresh** — Running an aggregation or materialized view update on a fixed cadence (every 5 minutes, nightly) rather than on every write or every read. The simplest way to keep rollup tables current, trading immediacy for predictable, bounded load.

**semantic layer** — A layer that defines business metrics and dimensions once (e.g., "revenue," "active user") in a central, governed place, so every report and tool computes them the same way instead of every analyst writing slightly different SQL. Usually introduced once you've moved to a real warehouse and have more than one reporting consumer.

**serve-stale-while-revalidate** — A caching strategy where an expired cache entry is still served immediately while a background request refreshes it, so users never wait on the slow recompute. Avoids the latency spike a strict cache-miss would cause.

**single-flight** — A concurrency pattern where, if multiple requests ask for the same not-yet-cached result at the same time, only one actually executes the expensive work while the others wait for and share its result. The standard fix for cache stampede.

**staleness tolerance** — How out-of-date a piece of reporting data is allowed to be before it's a problem, as defined by the business need (a CEO dashboard might tolerate 15 minutes; a live inventory count might not). The input that determines which technique — read replica, cache TTL, scheduled refresh — is appropriate.

**star schema** — A warehouse modeling pattern with a central fact table connected to surrounding dimension tables (time, product, customer), named for the shape of the resulting entity diagram. The standard schema style once you've moved to a real warehouse.

**summary table** — A denormalized table holding pre-computed aggregate values for fast reporting reads; used largely interchangeably with rollup table, sometimes distinguished as broader/less rigidly time-bucketed.

**transactional workload** — See OLTP; a workload defined by many small reads/writes needing strict immediate consistency, as opposed to an analytical workload.

**analytical workload** — See OLAP; a workload defined by large, complex reads that tolerate staleness in exchange for scanning lots of data efficiently.

**TTL (time-to-live)** — The duration a cached value is considered valid before it must be refreshed or discarded. The primary lever for balancing dashboard freshness against load on the underlying data source.

**view** — A saved query that is re-executed against live data every time it's read — no data is stored. Contrast with materialized view, which stores the computed result. Views add no performance benefit on their own; they're a naming/reuse convenience.

**write model** — The normalized, transactionally-consistent representation of data that the application writes to, as distinguished from the read model. Central to CQRS.
