# Reporting & Analytics Backend

> Serving analytics without killing OLTP.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [Why reports threaten your app](./lessons/L01-reporting-load-problem.md) | A reporting query (big aggregating scan) and a transactional query (point lookup, short write) fight over the same CPU, I/O, locks, and connection pool — which is how the CEO dashboard takes down checkout. |
| 2 | [OLTP vs OLAP](./lessons/L02-oltp-vs-olap.md) | OLTP (many small writes, normalized, row-oriented) and OLAP (few huge scans, aggregations, columnar) want opposite physical layouts, so no single engine is great at both. |
| 3 | [Read replicas for reporting](./lessons/L03-read-replicas-for-reporting.md) | Point reporting reads at a live replica so heavy scans run off the primary; you buy load isolation at the cost of replication lag, but the query itself stays as slow. |
| 4 | [Denormalization for reads](./lessons/L04-denormalization-for-reads.md) | Pre-join and flatten normalized tables into a wide read-optimized read model so a report becomes one cheap scan, trading storage and write-time upkeep for read speed. |
| 5 | [Rollup tables and materialized views](./lessons/L05-rollup-tables-materialized-views.md) | Precompute the dashboard's answer into a small summary table or materialized view at the right grain, so the dashboard reads a precomputed result instead of re-scanning millions of rows. |
| 6 | [Incremental aggregation](./lessons/L06-incremental-aggregation.md) | Refresh rollups by folding in only rows past a high-watermark and merging them idempotently, knowing which measures are additive (SUM/COUNT) versus not (COUNT DISTINCT, percentiles) and handling late data and restatement. |
| 7 | [Caching report results](./lessons/L07-caching-report-results.md) | Cache the assembled report keyed by params and time bucket so it's computed once for many viewers, using TTLs and stampede protection, and distinguishing lazy expiring caches from eager maintained rollups. |
| 8 | [Event and metrics pipelines](./lessons/L08-event-metrics-pipelines.md) | Emit events/metrics as things happen into an append-only stream and roll them up, decoupling analytics from the OLTP schema and capturing clicks and funnel steps the transactional tables never stored — a pre-warehouse pipeline. |
| 9 | [When to adopt a warehouse](./lessons/L09-when-to-move-to-a-warehouse.md) | Recognize the signals that the homegrown replica-rollup-cache stack has run out of road — clashing rollups, ad-hoc questions, cross-source joins, volume — and graduate the pipeline to a real columnar/MPP warehouse without reaching for one too early. |
| 10 | [The analytics backend as a system](./lessons/L10-analytics-backend-as-a-system.md) | Hold the whole toolkit as one model, choosing each layer by freshness, cost, query-flexibility, and load-isolation demands, and run analytics as a product with SLAs — so a report and a transaction never share fate. |
