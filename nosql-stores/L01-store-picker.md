# Pick the store

> NoSQL isn't one thing — it's five very different families, each built around a specific access pattern that relational databases handle poorly at scale.

## Intuition

Think of storage as tools in a kitchen. A chef's knife works for almost everything, but if you're slicing 10,000 carrots a day you buy a mandoline — not because the knife is wrong, but because the job is specific enough to deserve a specialised tool.

Relational databases are the chef's knife: capable, well-understood, and the right default. But at a certain scale or shape of data, one of five specialised families outperforms them so dramatically that the right choice stops being optional.

The problem is that "just use Postgres" and "just use MongoDB" are both popular knee-jerk answers. The correct answer is always: **what is your primary access pattern?**

## What's actually happening

Each NoSQL family abandons a relational guarantee in exchange for something specific:

**Key-Value (Redis, Memcached, DynamoDB KV mode)**
- Abandons: query language, relationships, schema.
- Gains: O(1) hash-map lookup, in-memory speed, built-in TTL/expiry.
- How it stores: a giant hash table — key → blob of bytes. That's it.
- When it wins: you always know the exact key (user ID, session token, cache key). Any join would be done in application code.

**Document (MongoDB, Firestore, CouchDB)**
- Abandons: fixed schema, multi-table joins.
- Gains: each record is a self-contained JSON tree; schema can differ between records; nested arrays/objects avoid join overhead.
- How it stores: BSON or JSON blobs indexed on `_id` plus optional secondary indexes.
- When it wins: your "row" is naturally a hierarchical object (a product with variant sub-arrays, a blog post with embedded comments). You query *within* a document, not across many.

**Wide-Column (Cassandra, ScyllaDB, HBase)**
- Abandons: flexible queries, joins, ad-hoc aggregates.
- Gains: a partition key routes data to the right node; a clustering key keeps data sorted for range scans. Designed for billion-row, append-only workloads.
- How it stores: sorted rows inside a partition. Think `(userId, timestamp) → sensor reading`.
- When it wins: IoT time-series, event logs, metrics — data that arrives in partition-sorted order and is read as a range.

**Search Engine (Elasticsearch, OpenSearch, Typesense, Meilisearch)**
- Abandons: fast single-row writes, guaranteed freshness.
- Gains: an inverted index maps every word to every document that contains it; relevance scoring, fuzzy matching, faceted filtering, highlighting — all first-class.
- How it stores: segments of an inverted index (term → doc list), eventually merged in the background.
- When it wins: users type words into a box. Relational `LIKE '%query%'` is a full table scan and has no relevance concept.

**Columnar / OLAP (ClickHouse, BigQuery, Redshift, DuckDB)**
- Abandons: fast single-row writes (column layout is append-only batches), low-latency point lookups.
- Gains: rows in the same column are stored together and compressed together. Summing ad spend across 50M rows reads only *one* column off disk, skipping 99% of the data.
- How it stores: column files on disk. Reading the `revenue` column for a billion events means reading one narrow file.
- When it wins: dashboards, aggregation reports, funnels — any query that scans many rows but touches few columns.

## Walkthrough

The PoC is a checklist-driven recommendation engine. On the left are eight access-pattern statements — check every one that describes your workload. On the right, all five store families re-rank in real time.

**Scoring rules:** each checked pattern gives +2 to every store that *favours* it and −3 to every store that is *hurt* by it. The penalty is heavier than the reward because a store that actively mismatches your workload is worse than a weaker-but-not-broken alternative.

**Verdict badges:**
- "great fit" (green) — score ≥ 2: this store was purpose-built for your patterns.
- "possible" (amber) — score ≥ 0: neutral; workable but not optimal.
- "poor fit" (red) — score < 0: at least one of your patterns conflicts with what this store does well.

**Matched pattern tags** appear on each card — green tags show which checked patterns the store handles well, red tags show where friction lies. This mirrors how a real architecture review works: you don't pick the store with the most green tags, you pick the one whose red tags are for patterns you don't actually have.

Try these scenarios to build intuition:
- Check only "single key lookup" + "TTL expiry" + "sub-ms latency" → Redis wins by a wide margin.
- Check only "free-text queries" → a search engine wins; every other store gets a poor rating.
- Check only "analytics" + "wide rows" → Columnar and Wide-Column lead; KV tanks.
- Check "relations" (complex many-to-many joins needed) → every NoSQL family takes a penalty, surfacing the point that if you need real ad-hoc joins, the relational model is still king.

## Tools

- **React `useState`** — drives the set of selected patterns; the entire ranking is derived from that one piece of state with no extra state needed, demonstrating how to keep derived data as computed values rather than synced state.
- **`framer-motion` (AnimatePresence + `layout`)** — animates the store cards as they re-order; the `layout` prop tells Framer to interpolate position changes automatically — use this any time you re-sort a list and want smooth visual feedback instead of a jump.
- **Redis CLI (`redis-cli`)** — the real key-value store; use `SET key value EX 60` to set with TTL, `TTL key` to check remaining time, `MONITOR` to watch live commands — reach for it when debugging cache hits/misses in production.
- **MongoDB Compass** — GUI for browsing document collections; use it to inspect schema drift (documents with different shapes) and to build/explain index plans.
- **`cassandra-stress` / `nodetool`** — Cassandra's built-in load tester and admin tool; use `nodetool tablestats` to see partition key distribution and catch hot partitions.
- **Kibana / OpenSearch Dashboards** — visualisation layer over Elasticsearch; use the Dev Tools console (`GET /index/_search`) to hand-craft queries and understand scoring before writing application code.
- **ClickHouse `EXPLAIN` + `clickhouse-benchmark`** — run `EXPLAIN pipeline` to see which columns a query reads; use the benchmark tool to verify that column pruning actually reduces scan time.
- **Chrome DevTools → Network panel** — when any of these stores is called from a frontend, the Network panel shows raw request/response time; use it to confirm a cache hit is actually faster than a DB call.
