---
title: "NoSQL Stores — Dictionary"
tags: [nosql, dictionary, study-guide]
---

# NoSQL Stores — Dictionary

Every term this guide uses, defined plainly, grouped by the lesson that introduces it. See [concepts.md](./concepts.md) for how the terms connect, or [rubric.md](./rubric.md) to self-rate.

## Store Families & Access Patterns ([L01](./lessons/L01-store-picker.md))

- **access pattern** — the shape of a read or write your system actually performs (single key lookup, range scan, free-text search, aggregation). It's the one question that should drive store selection, rather than picking a store by reputation.
- **columnar / OLAP store** — a store family (ClickHouse, BigQuery, Redshift, DuckDB) that abandons fast single-row writes and point lookups in exchange for column-grouped, compressible storage that makes aggregation queries read a fraction of the data. See also [L06](./lessons/L06-columnar-olap.md).
- **document store** — a store family (MongoDB, Firestore, CouchDB) that abandons fixed schema and multi-table joins in exchange for storing each record as a self-contained JSON/BSON tree you can query within, not across.
- **key-value store** — a store family (Redis, Memcached, DynamoDB KV mode) that abandons query language, relationships, and schema in exchange for O(1) hash-map lookup, in-memory speed, and built-in expiry. Wins when you always know the exact key.
- **search engine index** — a store family (Elasticsearch, OpenSearch, Typesense, Meilisearch) that abandons fast single-row writes and guaranteed freshness in exchange for an inverted index with relevance scoring, fuzzy matching, and faceted filtering.
- **wide-column store** — a store family (Cassandra, ScyllaDB, HBase) that abandons flexible ad-hoc queries and joins in exchange for a partition key that routes data to a node and a clustering key that keeps it sorted for range scans — built for billion-row, append-only workloads.

## Caching ([L02](./lessons/L02-redis-ttl-cache.md))

- **cache eviction** — removing a key from the cache before its TTL would naturally expire it, done explicitly (e.g. `DEL`) when the underlying data changes and the cached copy is now known-stale.
- **cache hit** — a request where the key was already present in the cache, so the app returns the cached value immediately without ever touching the slow source.
- **cache miss** — a request where the key was absent from the cache, so the app falls through to the slow source, computes the result, and writes it back before returning.
- **hit rate** — the ratio of hits to total requests against a cache; a high hit rate means the cache is doing its job of keeping requests off the slow path.
- **TTL (time to live)** — the number of seconds a cache entry lives before the store deletes it automatically; it enforces a freshness contract where the worst-case staleness is exactly the TTL you set.

## Document Stores & Redis Structures ([L03](./lessons/L03-document-plus-redis.md))

- **embedding vs referencing** — the modelling choice between stapling related data directly onto a record (embedding — one read returns everything, but every copy must be updated on change) versus keeping it separate and linking to it (referencing — no duplication, but a second lookup is needed). Embedding fits data that's read together and doesn't change after the fact, like a placed order's line-items.
- **FIFO queue via list** — using a Redis list as a first-in-first-out queue by pushing new items onto one end (`LPUSH`) and popping from the other (`RPOP`), so the oldest pushed item is always the next one out.
- **sorted set (ZSET)** — a Redis data structure holding members with numeric scores that stays sorted at all times via a skip-list, giving O(log N) inserts and instant ranked range reads (e.g. a leaderboard updated atomically with `ZADD … INCR`).

## DynamoDB Single-Table Design ([L04](./lessons/L04-single-table-design.md))

- **begins_with prefix condition** — a sort-key operator in a DynamoDB query (`begins_with(SK, 'POST#')`) that turns a prefix into a range scan over the sorted B-tree within one partition, pulling back every item of a given type without a secondary index.
- **Global Secondary Index (GSI)** — an additional index DynamoDB maintains for an access pattern the base table's partition/sort key can't serve, used when you need to query across partitions in a way the single-table design didn't anticipate.
- **hierarchical sort key** — a sort key whose value encodes an entity type and identifier (`POST#p1`, `COMMENT#c1`) so that a prefix condition can retrieve exactly one entity type out of a partition that holds several.
- **key overloading** — reusing the same `PK`/`SK` attributes to hold different entity types (a user's profile and that user's posts share `PK = USER#<id>` but differ by `SK`), which is what makes single-table design work.
- **partition key (PK)** — the attribute that determines which physical node stores a DynamoDB item; every query scoped to one partition key runs against a single partition instead of scanning the whole table.
- **single-table design** — the DynamoDB practice of putting every entity type in one table and shaping the partition/sort keys around enumerated access patterns, so each read is a direct key lookup instead of a scan or join.
- **sort key (SK)** — the attribute that orders items within a DynamoDB partition, kept in a sorted B-tree so range and prefix queries within that partition are fast.

## Search & Relevance ([L05](./lessons/L05-opensearch-typeahead.md))

- **analyzer pipeline** — the sequence of transformations (tokenize, lowercase, ASCII-fold, optionally stem) a search engine applies to text at index time and, identically, to the query at search time, so both sides land in the same normalized vocabulary.
- **BM25 relevance scoring** — the default probabilistic ranking function search engines use to score how well a document matches a query, combining term frequency saturation and field-length normalization.
- **edge-ngram** — an analyzer filter that generates every prefix of a token (`app`, `appl`, `appli`, …) at index time, so each keystroke of a typeahead search hits the inverted index directly instead of running a full-text wildcard scan.
- **faceted navigation** — search UI that shows counts per category value (e.g. "15 results in distributed systems") so users can filter by clicking; powered by a terms aggregation over an unanalyzed field.
- **field boosting** — deliberately weighting matches in one field higher than another (e.g. a title match scored 3–5× an author match) so domain knowledge about which field matters most shapes the ranking.
- **field-length normalization** — the BM25 principle that a term match in a short field (like a title) counts for more than the same match buried in a long field (like a body), because it's a larger fraction of that field's content.
- **filter clause vs query clause** — a filter is binary (match or not), runs on non-analyzed fields, is cached, and costs almost nothing; a query clause does the same matching but also computes a relevance score. Structured criteria belong in filters, free text in query clauses.
- **inverted index** — the core data structure of a search engine: for every token, a list of the documents that contain it, so "which documents contain this word" is a direct lookup instead of a table scan.
- **term frequency saturation** — the BM25 principle that repeated occurrences of a term help a document's score, but with diminishing returns — ten occurrences isn't ten times as relevant as one.
- **terms aggregation** — a query that counts documents grouped by a field's distinct values and returns zero documents (`size: 0`), reading the columnar doc-value structure rather than the inverted index — the mechanism behind facet counts.
- **tokenization** — splitting text into individual tokens (words) on whitespace and punctuation as the first step of the analyzer pipeline, e.g. "Data-Intensive" becomes `["data", "intensive"]`.

## Columnar / OLAP ([L06](./lessons/L06-columnar-olap.md))

- **columnar storage** — a storage layout (ClickHouse, DuckDB, Parquet/BigQuery) that packs all values of one column together on disk, so a query touching two of twenty columns reads only those two column files and the rest are never touched.
- **LowCardinality encoding** — a ClickHouse column type that dictionary-encodes a string column with few distinct values, cutting both I/O and storage size for fields like `product` or `region`.
- **MergeTree** — ClickHouse's canonical OLAP table engine: data is ingested in parts that background merges coalesce, with an `ORDER BY` primary key acting as a sparse index over those parts.
- **OLTP vs OLAP** — OLTP (row storage, e.g. Postgres) is shaped for fetching or updating one full record at a time; OLAP (columnar storage, e.g. ClickHouse) is shaped for aggregating millions of records across a few columns. The two layouts are optimal for opposite access patterns.
- **row storage** — a storage layout (PostgreSQL, MySQL, most OLTP databases) that packs one record's fields together on a disk page, so fetching or updating a whole row is cheap but an aggregation over one column still loads every other column along with it.
- **sparse index / granule skipping** — the mechanism by which a MergeTree's `ORDER BY` key lets a filtered query skip entire granules (8,192-row chunks by default) without reading them, because the sort order guarantees which chunks can't contain a match.
- **vectorised execution** — running an aggregation as SIMD operations over whole column arrays at once, instead of interpreting the query row-at-a-time — part of why columnar engines are fast on top of reading less data.

## Consistency Models ([L07](./lessons/L07-eventual-consistency.md))

- **causal consistency** — a consistency model where if one write was issued after the client observed another, every reader is guaranteed to see them in that same order — a middle ground stronger than session consistency but weaker than strong consistency.
- **eventual consistency** — a consistency model where a write is acknowledged as soon as the primary records it, and replicas catch up asynchronously; a read from a lagging replica can return stale data, and the store doesn't hide that gap.
- **quorum** — the minimum number of replicas that must confirm a write (or agree on a read) before the operation completes; strong/linearizable consistency requires quorum on both writes and reads, at the cost of waiting for the slowest member.
- **read-repair** — a convergence mechanism where, during a read, if a coordinator finds replicas disagreeing it picks the newest value and writes it back to the stale replicas right there in the read path — no background job required.
- **replica lag** — how far behind a secondary replica is from the primary at a given moment; it's the concrete, measurable form that "eventually consistent" takes.
- **session consistency** — a consistency model where a client always reads its own writes (via a session token or pinned replica), even though other sessions reading the same data may still see a stale value.
- **strong / linearizable consistency** — a consistency model where a write is only acknowledged after a quorum of replicas confirms it and reads also go through quorum, guaranteeing every read reflects the latest completed write globally — at the cost of waiting for that quorum on every operation.

## Outbox & Dual-Write ([L08](./lessons/L08-outbox-dual-write.md))

- **dual-write problem** — the hazard of writing to two independent stores sequentially in one request: if the process dies between the two writes, the first store is updated and the second isn't, with no compensating transaction to undo it.
- **hot partition** — a partition that receives disproportionate write traffic because every item shares the same partition key, so it hits that partition's throughput ceiling regardless of how much capacity the table has overall.
- **idempotent write** — a write that produces the same result no matter how many times it's applied (like `PutItem` on the same item), which is what makes it safe for a relay worker to retry after a crash without risking duplicates.
- **outbox pattern** — writing a business record and an "intent to replicate" event row in the same atomic transaction against one store, so a separate relay can later deliver the event to a second store without ever risking a dual-write gap.
- **relay worker** — the separate process that reads un-relayed rows from an outbox table, writes each to the downstream store, and marks it relayed; if it crashes mid-flight it simply re-reads and retries the unmarked rows.
- **scatter-gather read** — a read that must query multiple shards (or partitions) and merge the results, the cost paid in exchange for write-sharding spreading writes across more capacity.
- **write-sharding** — appending a shard suffix (e.g. a modulo of a counter) to a partition key so writes spread across multiple physical partitions instead of piling onto one hot partition.

## Store-per-Context & Read Models ([L09](./lessons/L09-store-per-context.md), [L10](./lessons/L10-unified-read-model.md))

- **bounded context** — a subsystem with its own model and its own language (a Domain-Driven Design term); in this guide, the unit at which a data store is chosen, so each domain owns the store that fits its own access pattern rather than sharing one store for everything.
- **denormalization** — deliberately duplicating or pre-joining data so a read doesn't have to compute a join at query time; it's what a read model trades write-time efficiency for.
- **graceful degradation** — a store's failure being reported as a clear, survivable condition (e.g. a 503 with a hint) rather than crashing the whole system, required whenever multiple stores are wired together and can fail independently.
- **materialized view** — a stored, precomputed query result; contrasted here with the bus-plus-worker read-model pipeline, which updates incrementally and in near-real-time instead of doing a full refresh on demand.
- **message bus / job queue** — the durable, persistent queue (e.g. Redis-backed BullMQ) that decouples a write from its downstream materialization: the write path enqueues a lightweight job and returns immediately, without waiting for the projection to update.
- **polyglot persistence** — running more than one kind of data store in the same system, each chosen for the domain it serves, rather than forcing every entity into one store.
- **read model / projection** — a separate, denormalized copy of data shaped for one specific query, kept in the store with the right features for that query (e.g. a search index), while the source store stays authoritative.
- **routing table** — the explicit mapping (with rationale) of which entity goes to which store, exposed as policy that lives next to the code rather than in a wiki that can drift out of sync.
- **system of record** — the store that holds the authoritative version of a fact and enforces its integrity (constraints, transactions); every other copy — a cache, a projection, an index — is derived from it and can be rebuilt from it if lost.
