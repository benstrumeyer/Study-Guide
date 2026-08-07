# NoSQL Stores

## The ladder

1. [Pick the store](./lessons/L01-store-picker.md) — The five NoSQL families and the relational guarantee each abandons, ranked by primary access pattern with conflicts penalised harder than gaps.
2. [Redis as a Cache (GET/SET/TTL)](./lessons/L02-redis-ttl-cache.md) — An in-memory key/value store in front of a slow source: GET/SET EX/DEL/TTL, hit vs miss, TTL as a freshness contract, and graceful degradation when Redis is down.
3. [Document stores & Redis structures](./lessons/L03-document-plus-redis.md) — Embedding vs referencing in a document store, plus Redis sorted sets for always-ranked leaderboards and lists used as FIFO queues.
4. [Single-table design](./lessons/L04-single-table-design.md) — DynamoDB partition/sort keys, overloaded key attributes and prefix conditions so every enumerated access pattern becomes one query instead of a scan.
5. [OpenSearch typeahead](./lessons/L05-opensearch-typeahead.md) — Inverted index and analyzer pipeline, BM25 relevance with field boosting, filter vs scoring clauses, edge-ngram prefix subfields and zero-hit facet aggregations.
6. [Columnar / OLAP](./lessons/L06-columnar-olap.md) — Row vs columnar storage and the scan-cost gap, MergeTree sort order as a sparse index, LowCardinality encoding, and the same aggregation timed against both layouts.
7. [Per-store consistency models](./lessons/L07-eventual-consistency.md) — Eventual, strong/linearizable, session and causal consistency as four points on a spectrum, made tangible with two diverging replicas and read-repair.
8. [Outbox pattern & dual-write hazards](./lessons/L08-outbox-dual-write.md) — Why sequential writes to two stores diverge permanently, the outbox transaction plus relay worker that fixes it, and DynamoDB hot partitions solved by write-sharding.
9. [Store-per-bounded-context](./lessons/L09-store-per-context.md) — Routing each domain to the store matching its access pattern — Postgres for users, Redis for sessions, MongoDB for activities — with a routing table and independent graceful degradation.
10. [Unified read-model pipeline](./lessons/L10-unified-read-model.md) — Authoritative source plus a durable queue and a worker that joins and materializes one denormalized document into a search index, with an explicit lag contract and rebuild property.

## Reference

- [Rubric](./rubric.md) — rate yourself
- [Concepts](./concepts.md) — the route up
- [Dictionary](./dictionary.md) — every term
