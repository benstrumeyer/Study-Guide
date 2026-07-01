# Operating at Scale and Knowing When MongoDB Is Wrong
> **The architect's full picture**: Tune MongoDB aggressively for the workloads it fits; reject it clearly for the ones it does not.

**Tier:** Master  ·  **Lesson handle:** Write a one-page architecture decision: profile and tune one realistic workload to a target, then take a second workload and argue — with specifics — that MongoDB is the wrong fit and name the database that is right.

---

## Intuition

Imagine you are a master chef who has spent years perfecting one cuisine. You know exactly which heat level to use for each dish, which ingredient combinations sing together, and — crucially — when a guest orders something your kitchen simply cannot do well. A master chef does not try to make sushi on a wood-fired pizza oven. They say, "the Japanese restaurant across the street is exactly right for you," and they say it with confidence because they know their own kitchen deeply.

MongoDB mastery works the same way. After nine rungs, you understand documents, indexes, aggregation, replication, transactions, and sharding. Now you earn the right to say two things with authority:

1. "This workload fits MongoDB, and here is how I will tune it."
2. "This workload does not fit MongoDB, and here is the tool that does."

Saying the second thing is not failure. It is the highest form of engineering judgment: choosing the right tool over defending the one you already know. The chef analogy holds in one more way — the ingredients interact. A wrong shard key (L9) cascades into an index design problem (L5) which cascades into a schema problem (L4). Operating at scale means seeing the whole kitchen at once.

---

## What's Actually Happening

### The performance diagnosis chain

When MongoDB is slow, the root cause almost always falls into one of four categories, and you investigate them in order:

**1. Working set does not fit in RAM.**
MongoDB's WiredTiger storage engine maintains a cache (the "WiredTiger cache") sized at roughly half of available RAM by default. When the "hot" portion of your data — the documents and index pages your queries touch most — fits inside that cache, reads are fast. When it does not fit, WiredTiger must perform I/O to fetch pages from disk, and latency spikes. The symptom is high `bytesRead` from disk in `db.serverStatus().wiredTiger.cache` even when query volume is steady. The fix is either to add RAM, to shrink your working set via a smaller index key (so more index fits in cache), or to archive cold documents elsewhere.

**2. A query is doing a collection scan.**
The slow query log and the database profiler both surface this. A `COLLSCAN` in an `explain()` output (from L5) means the query examines every document. The fix is an index, but the right index — compound key order matters (L5), and a text index is not a substitute for a proper range index on a date field.

**3. Write amplification is killing throughput.**
Every index on a collection adds work to every write. A collection with fifteen indexes might be perfectly fast to read, but each insert must update fifteen data structures. You measure this by watching `db.collection.stats().indexSizes` grow relative to `dataSize`, and by watching `opcounters` and `wiredTiger.concurrentTransactions` under load in `db.serverStatus()`. The fix is pruning unused indexes. You find candidates by running `db.collection.aggregate([{$indexStats:{}}])` and looking for indexes with a zero or near-zero `accesses.ops` count over a representative time window.

**4. Lock contention on a hot document.**
MongoDB guarantees document-level atomicity (L8). Two writers contending on the same document serialize. In a counter document that every request increments, this becomes a bottleneck. The fix is often a schema change: instead of one counter document, maintain an array of N "bucket" counter documents and randomly select one per write, then sum them on read. This is the "sharded counter" pattern.

### The profiler in practice

MongoDB has a built-in slow query log controlled per-database:

```javascript
// Level 0: off. Level 1: log slow ops only. Level 2: log everything.
db.setProfilingLevel(1, { slowms: 100 })

// Read captured profiles
db.system.profile.find().sort({ ts: -1 }).limit(20).pretty()
```

Each profile document shows the query shape, the execution plan chosen, `docsExamined`, `docsReturned`, `keysExamined`, `millis`, and the lock statistics. The ratio `docsExamined / docsReturned` is your efficiency signal. A ratio of 1 means the index is selective and nothing is wasted. A ratio of 10,000 means you scanned ten thousand documents to return one, which is a collection scan in disguise even if an index was technically used.

### Schema evolution without downtime

MongoDB's schemaless nature (L1) is a double-edged sword at scale. Adding a field is free — just start writing it. Removing a field requires a migration strategy because old documents still carry it. The standard approach is the "lazy migration" pattern:

- Version every document with a `schemaVersion` field.
- On read, if `schemaVersion` is old, migrate the document in memory, write it back with the new version, and return the migrated form.
- Run a background migration job that pages through old documents and updates them in batches with `bulkWrite`, using a `{ schemaVersion: { $lt: currentVersion } }` filter so it only touches stale documents.
- Never block application traffic on a migration sweep.

For index changes, MongoDB lets you build indexes in the background (or more precisely, in a "rolling" fashion across replica set members one node at a time) so the primary stays fully available. Always build large indexes this way in production. Verify with `db.currentOp()` that the index build is progressing and watch for the `"msg": "Index Build"` entries.

### Backup and restore fundamentals

At scale, three backup strategies exist, each with a different recovery time objective (RTO) and recovery point objective (RPO):

**Continuous oplog tailing.** The oplog (L7) is a capped collection that records every write as an idempotent operation. A backup system that streams the oplog gives you point-in-time recovery down to the second. This is what Atlas Continuous Cloud Backup does, and it is what you build manually with `mongodump --oplog` + `mongorestore --oplogReplay` on self-hosted deployments.

**Filesystem snapshots.** If your storage layer (EBS on AWS, LVM on bare metal) supports consistent snapshots while the database is running, a snapshot of the data directory is a valid backup. WiredTiger's checkpoint ensures the snapshot is internally consistent. Recovery is fast — restore the snapshot and replay any oplog since the snapshot time.

**`mongodump` / `mongorestore`.** A logical backup that works on any deployment. Slower for large datasets because it reads every document. Appropriate for smaller clusters or for exporting specific collections.

**Test your restores.** A backup you have never restored is not a backup. Run restore drills on a staging cluster on a schedule you actually keep.

### Monitoring signals that matter in production

You cannot tune what you do not measure. The canonical signals to watch, in order of importance:

| Signal | Where to find it | Danger sign |
|---|---|---|
| Replication lag | `rs.printSecondaryReplicationInfo()` | Lag growing over time |
| Cache pressure | `serverStatus().wiredTiger.cache` | Evictions exceed reads from cache |
| Index efficiency | `system.profile`, `explain()` | `docsExamined / docsReturned` >> 1 |
| Connection pool | `serverStatus().connections` | `current` near `available` |
| Disk I/O | OS metrics or Cloud Monitoring | Read IOPS spiking without write spike |
| Oplog window | `rs.printReplicationInfo()` | Window shorter than your backup cycle |

Most production teams wire these into Prometheus (via `mongodb_exporter`) or use the cloud provider's built-in dashboard. The oplog window deserves special attention: if your oplog cycles in two hours and your nightly backup takes three hours to transfer off-site, you have a gap where a restore might be impossible.

---

## The Workflow (copy this)

This is the procedure for making and defending a data architecture decision. It applies to both choosing MongoDB and rejecting it.

**Step 1: Write down the access patterns before touching any database.**

List every query and write the application will perform, annotated with:
- Frequency (per second, per minute)
- Latency requirement (p99 under X ms)
- Consistency requirement (can this read be stale? by how much?)
- Shape (filter + sort? aggregation? graph traversal? join?)

If you cannot answer these, the rest of the decision is guesswork.

**Step 2: Check the MongoDB fitness criteria.**

MongoDB is a strong fit when:
- Data is document-shaped: entities have a natural "owner" and most data travels with that owner.
- Access patterns are entity-centric: you read and write one entity at a time, possibly with embedded sub-entities.
- The schema evolves over time and different documents legitimately have different shapes.
- You need horizontal write scale (sharding) and your shard key distributes writes evenly (L9).
- You need geographic distribution or multi-region active-active reads.

MongoDB is a poor fit when:
- Queries span many entities with complex joins that cannot be pre-modeled as embeddings.
- ACID transactions are required across many documents that cannot be redesigned into single-document operations.
- The workload is pure analytics: scanning billions of rows with aggregations across arbitrary dimensions is what columnar engines do orders of magnitude faster.
- Data relationships are the primary query: "find all nodes within 3 hops of X" is a graph query; forcing it through `$lookup` and aggregation is fighting the tool.
- The schema is fully fixed and will never vary: relational databases enforce that constraint as a feature, not a bug.

**Step 3: Profile the target workload, not a synthetic one.**

Use `mongoreplay` or your application's actual query logs to replay realistic traffic against a staging cluster. Turn on the profiler at level 1 with a low `slowms` threshold and run for at least one full business cycle (a day, a week — whatever makes sense for your traffic pattern). Collect the top-20 slow queries by total time (not by single execution time, by cumulative time — a 10ms query that runs a million times costs more than a 500ms query that runs once).

**Step 4: For each slow query, apply the diagnosis chain.**

For each query in your top-20:
1. Run `explain("executionStats")` on the exact query shape.
2. Check `COLLSCAN` vs `IXSCAN`. If `COLLSCAN`, add an index and re-explain.
3. Check `docsExamined / docsReturned`. If >> 1 with an `IXSCAN`, the index is not selective enough — consider a compound index (L5).
4. Check `totalKeysExamined`. If it is far larger than `docsExamined`, your index has low selectivity for the leading key.
5. Check `executionTimeMillis` before and after the index change. Verify the improvement is meaningful.

**Step 5: Check write amplification.**

Run `db.collection.aggregate([{ $indexStats: {} }])` and list every index with its `accesses.ops`. Drop indexes with zero operations over the measurement window. For each remaining index, confirm it directly accelerates a query in your top-20 access patterns. If it does not, mark it for removal after one more measurement cycle.

**Step 6: Verify the working set fits in RAM.**

```javascript
const stats = db.collection.stats({ indexDetails: true });
print("dataSize:", stats.dataSize / 1e9, "GB");
print("totalIndexSize:", stats.totalIndexSize / 1e9, "GB");
```

Add `totalIndexSize` to the sum of `dataSize` for all "hot" collections. This is your working set floor. If it exceeds your WiredTiger cache (roughly half of RAM), you will evict cache pages under load. Plan capacity accordingly or archive cold data.

**Step 7: Write the architecture decision.**

One page. Two sections:
- "This workload fits MongoDB. Here is why, and here is the tuning."
- OR "This workload does not fit MongoDB. Here is why, and here is what does."

Specifics required in either section. "It doesn't scale" is not a specific. "The workload requires joining twelve entity types in arbitrary combinations, which cannot be pre-modeled as embeddings and would require O(n) `$lookup` stages at query time, making p99 latency unpredictable" is a specific.

---

## Produce the Artifact

Below is the one-page architecture decision template. Fill in both sections from your own workloads or from the examples given after the template.

---

### Architecture Decision Record: Data Store Selection

**Date:** \_\_\_\_\_\_\_\_  
**Author:** \_\_\_\_\_\_\_\_  
**System:** \_\_\_\_\_\_\_\_

---

#### Workload A: [name the workload]

**Access patterns:**
- [List queries with frequency and latency requirement]

**Fitness assessment:**
- Data shape: [document-centric / relational / graph / columnar]
- Schema stability: [fixed / evolving / chaotic]
- Transaction scope: [single-document / multi-document / cross-collection]
- Scale vector: [read-heavy / write-heavy / both]

**Decision: MongoDB [IS / IS NOT] the right fit.**

**Justification (two to four sentences, specific):**
\_\_\_\_\_\_\_\_

**Tuning actions taken (if MongoDB fits):**
1. Index added: `db.collection.createIndex({ \_\_\_: 1, \_\_\_: -1 })`
2. Unused index dropped: `db.collection.dropIndex("\_\_\_")`
3. Working set size: \_\_\_ GB vs. cache size \_\_\_ GB — [fits / does not fit]
4. Slow query eliminated: query shape \_\_\_, before \_\_\_ ms, after \_\_\_ ms

---

#### Workload B: [name the workload]

**Access patterns:**
- [List queries with frequency and latency requirement]

**Fitness assessment:**
- [Same structure as above]

**Decision: MongoDB IS NOT the right fit.**

**Specific reasons:**
1. \_\_\_\_\_\_\_\_
2. \_\_\_\_\_\_\_\_

**Better alternative:** [name the database]  
**Why it fits:** [one paragraph]

---

### Worked Example: Two Real Workloads

#### Workload A — E-commerce product catalog and order history

An online retailer stores a catalog of products, each with its own attributes (a shirt has size and color; a laptop has RAM and CPU; a bicycle has frame size and gear count). Customers browse by category, filter by attribute, and view individual product pages. Each customer has an order history of up to several hundred orders, each with line items and shipping events.

**Access patterns:**
- Product search: filter by `{ category, attributes }`, sort by `{ price }`, paginate — thousands per second, p99 under 50ms
- Product detail: fetch one document by `_id` — high frequency, p99 under 10ms
- Order history: fetch all orders for a customer, sorted by date — moderate frequency, p99 under 100ms
- Admin: aggregate total sales by category per day — low frequency, latency tolerant

**Fitness:** Document-centric. Products are exactly document-shaped because each product's attributes differ. Orders embed their line items naturally. Schema evolves as new product types are added. No joins required — orders reference customer by ID, but the order history query filters on `customerId` in the orders collection, no join needed.

**Decision: MongoDB IS the right fit.**

**Tuning actions:**

```javascript
// Compound index for catalog search — match stage hits category, then filters
// on attribute array, sort on price without an in-memory sort
db.products.createIndex({ category: 1, price: 1 });
db.products.createIndex({ category: 1, "attributes.name": 1, "attributes.value": 1 });

// Multikey index on attributes array (L5) for filter queries
// Covered by the compound above if key order is right

// Order history index
db.orders.createIndex({ customerId: 1, createdAt: -1 });

// Daily sales aggregation — this runs rarely, a covered index is overkill
// Leave as a collection scan or schedule it off-hours

// Drop any index not appearing in explain() output for top-20 queries
db.products.aggregate([{ $indexStats: {} }]).forEach(s => {
  if (s.accesses.ops === 0) print("Candidate for removal:", s.name);
});
```

Working set check: the products collection is 8 GB of data and 3 GB of indexes. The orders collection for active customers (last 90 days) is 12 GB of data and 4 GB of indexes. Total hot working set: ~27 GB. A server with 64 GB of RAM provides a WiredTiger cache of ~30 GB — it fits, but barely. Action: archive orders older than 90 days to a cold collection or object storage; this reduces the hot working set to ~15 GB and gives comfortable headroom.

---

#### Workload B — Financial ledger with double-entry bookkeeping

A fintech startup records every financial transaction as a pair of debit and credit entries across two accounts. The invariant is strict: a debit to account A and a credit to account B must either both succeed or both fail. Queries need the running balance of any account at any point in time (which requires summing all entries for that account in chronological order), and compliance requires ad-hoc queries across arbitrary combinations of account, amount range, date range, transaction type, and counterparty — often written by analysts who did not know the query shape in advance.

**Access patterns:**
- Ledger write: insert debit + credit atomically — hundreds per second, p99 under 20ms
- Balance query: `SUM(amount) WHERE accountId = X AND date <= Y` — tens per second, p99 under 50ms
- Compliance query: arbitrary filter on any combination of five to eight fields — infrequent, latency tolerant but correctness-critical
- Audit trail: retrieve all transactions for account X in a date range, in order

**Fitness assessment:**

This workload fails the MongoDB fitness check on multiple dimensions simultaneously.

First, **atomicity across two documents is required for every write.** MongoDB offers multi-document transactions (L8), but using transactions for every single write is a significant throughput cost and adds latency. More importantly, the debit-credit pair is a relational invariant — it is exactly what relational databases enforce as a foreign key constraint with a transaction. Expressing it in MongoDB requires defensive coding, manual rollback logic, and careful session management. A PostgreSQL transaction does this in two rows with a single `BEGIN / INSERT / INSERT / COMMIT` and the database enforces the constraint at the engine level.

Second, **balance queries are aggregate scans over a sorted column.** `SELECT SUM(amount) FROM entries WHERE account_id = X AND ts <= Y` is a query that a B-tree index on `(account_id, ts)` in PostgreSQL handles with an index scan and an incremental sum. MongoDB can do this with an aggregation pipeline, but a ledger that grows to billions of entries will perform better in a system built around row-level locking and MVCC for concurrent reads — PostgreSQL's strengths.

Third, **compliance queries are arbitrary and ad-hoc.** An analyst who writes `WHERE amount > 10000 AND type = 'wire' AND counterparty_country = 'DE' AND date BETWEEN ...` is writing a relational query. MongoDB can answer it with an index intersection or an aggregation, but the query optimizer in a mature relational database (PostgreSQL, CockroachDB) is designed for this exact workload. MongoDB's query planner is optimized for document access patterns, not arbitrary multi-column relational joins.

**Decision: MongoDB IS NOT the right fit.**

**Better alternative: PostgreSQL**

PostgreSQL fits this workload because:

- Double-entry writes are two rows in an `entries` table within a single ACID transaction. The database enforces the invariant. No application-level rollback logic required.
- Balance queries are `SELECT SUM(amount) FROM entries WHERE account_id = $1 AND ts <= $2`. A partial index on `(account_id, ts)` makes this fast. For very high read volume, a materialized view of running balances refreshed on write is a standard PostgreSQL pattern.
- Compliance queries hit a query planner built for exactly this shape. Analysts can write SQL; the planner will choose the best index combination it has. Adding a new filter does not require a new MongoDB index design session.
- PostgreSQL's `SERIALIZABLE` isolation level provides the strongest correctness guarantees in the industry for financial data, without the session-management overhead of MongoDB multi-document transactions.
- Schema is fixed and intentional for a ledger. The "flexible schema" benefit of MongoDB is a liability here — you do not want anyone accidentally inserting a ledger entry with a missing `amount` field. PostgreSQL enforces `NOT NULL` and `CHECK` constraints as a first-class feature.

One table sketch:

```sql
CREATE TABLE entries (
  id          BIGSERIAL PRIMARY KEY,
  account_id  UUID NOT NULL REFERENCES accounts(id),
  tx_id       UUID NOT NULL,          -- groups debit+credit pair
  amount      NUMERIC(19, 4) NOT NULL, -- positive for credit, negative for debit
  ts          TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  type        TEXT NOT NULL,
  counterparty_id UUID REFERENCES accounts(id),
  metadata    JSONB                   -- flexible fields live here, queried rarely
);

CREATE INDEX ON entries (account_id, ts);
CREATE INDEX ON entries (tx_id);       -- fetch both legs of a transaction
```

Note the `metadata JSONB` column: PostgreSQL supports document-style flexible data inside a relational schema. You get the best of both worlds — rigid correctness for the invariant fields, flexible storage for the fields that vary.

---

## Pitfalls

**Pitfall 1: Tuning indexes in development, not production.**

Development datasets are small and fit entirely in RAM. Every query is fast. Index efficiency problems only appear at scale. Always profile against a production-sized dataset — either production itself (with care) or a restored snapshot of production on a staging cluster. A rule of thumb: if your staging cluster's working set is not the same order of magnitude as production, your profiling results are fiction.

**Fix:** Use `mongodump` / `mongorestore` or a snapshot to give staging realistic data. Run the profiler there, not on a three-document test collection.

---

**Pitfall 2: Using transactions as the first solution instead of the last.**

When a workload seems to need multi-document transactions, the reflex is to reach for `session.startTransaction()`. The better reflex is to ask: "Can a schema redesign collapse this into a single document?" (L8). Single-document operations are always atomic in MongoDB without any transaction overhead. Transactions add latency, limit throughput, and introduce retry logic.

**Fix:** Model the data so that the "unit of work" the application cares about is one document. Use transactions only when a schema redesign is genuinely impossible.

---

**Pitfall 3: Treating the schemaless nature as permission to skip schema design.**

"We can always change it later" is the most expensive sentence in software. At scale, "change it later" means a lazy migration across hundreds of millions of documents, application code that handles N schema versions simultaneously, and indexes that span both old and new field names. MongoDB's schema flexibility is a tool for intentional schema evolution, not for avoiding the design conversation.

**Fix:** Use a schema validator (`db.createCollection` with `validator` and `validationAction: "warn"`) to surface violations early while still allowing evolution. Write explicit `schemaVersion` fields from day one.

---

**Pitfall 4: Dismissing the alternative database without knowing it.**

"We'll use MongoDB because that's what we know" is not an architecture decision. Neither is "PostgreSQL can't scale" (it can, with read replicas and partitioning). An architect who cannot name the specific reason their chosen tool fits this workload better than the alternatives is guessing, not deciding.

**Fix:** For every data store decision, write two sentences that describe what the alternative would do worse. If you cannot write those sentences, you do not understand your own choice well enough yet.

---

**Pitfall 5: Forgetting the oplog window when planning backups.**

The oplog is a capped collection. It has a fixed size (configurable, but finite). On a high-write workload, the oplog can cycle in hours. If your backup takes longer than the oplog window, you cannot replay the oplog to get point-in-time recovery — you can only restore to the last snapshot. Most teams discover this during an incident.

**Fix:** Check `rs.printReplicationInfo()` regularly. The output shows the oplog size and the current window ("log length start to end"). If your backup SLA requires point-in-time recovery to within one hour, your oplog window must be substantially larger than one hour. Increase the oplog size with `replSetResizeOplog` if needed (verify syntax in current docs).

---

**Pitfall 6: Choosing "MongoDB or PostgreSQL" as if those are the only two options.**

The database landscape has matured. Graph workloads have dedicated tools (Neo4j, Amazon Neptune). Time-series workloads have dedicated tools (InfluxDB, TimescaleDB). Analytics workloads have columnar stores (ClickHouse, BigQuery, Redshift). A pure key-value cache belongs in Redis or DynamoDB, not MongoDB. Defaulting to MongoDB-or-Postgres ignores tools that are an order of magnitude faster for specific access patterns.

**Fix:** Before choosing a database, categorize the workload: document, relational, graph, time-series, key-value, or columnar. Then evaluate candidates within that category before crossing categories.

---

## Terms Used

**Working set** — The portion of data and indexes that are actively accessed by queries. When the working set fits in the WiredTiger cache (RAM), reads are fast. When it does not, I/O dominates.

**WiredTiger cache** — The in-memory page cache maintained by MongoDB's default storage engine. Sized at approximately half of available RAM by default. The primary tuning lever for read performance on RAM-constrained servers.

**Database profiler** — MongoDB's built-in slow query log, controlled per-database with `db.setProfilingLevel()`. Captures query shape, execution plan, `docsExamined`, and timing for queries exceeding the configured `slowms` threshold.

**`$indexStats`** — An aggregation stage that returns usage statistics for each index on a collection, including the number of operations that used the index since the last server restart. Used to identify unused indexes.

**Write amplification** — The overhead imposed by maintaining N indexes on a collection: every write to the collection requires N additional index-tree updates. High write amplification reduces write throughput.

**Sharded counter pattern** — A technique for avoiding hot-document lock contention on a frequently incremented counter. Maintain N counter "buckets" as separate documents; write to a randomly selected bucket; sum all buckets on read.

**Lazy migration** — A schema evolution strategy where documents are migrated to a new schema on first read, rather than all at once. Requires a `schemaVersion` field and migration logic in the application read path.

**Oplog window** — The time span covered by the current contents of the oplog (a capped collection). Determines how far back in time a point-in-time restore can reach. Shrinks as write rate increases relative to oplog size.

**Rolling index build** — Building an index on a replica set by taking each secondary offline one at a time, building the index on it, returning it to the set, then stepping down the primary and repeating. Keeps the primary available for reads and writes throughout. Verify current procedure in MongoDB docs before executing.

**Architecture Decision Record (ADR)** — A short, structured document that captures a significant architectural decision, its context, the options considered, and the justification for the choice made. A forcing function for explicit reasoning.

**Double-entry bookkeeping** — An accounting invariant requiring that every financial transaction produce a debit entry and a credit entry that balance to zero. Requires atomic multi-row writes, which is a natural fit for relational ACID databases.

**Columnar store** — A database that stores data column-by-column rather than row-by-row. Highly efficient for analytical queries that aggregate a small number of columns across billions of rows (e.g., ClickHouse, BigQuery). Poorly suited for transactional workloads that read or write whole rows.

**Materialized view** — A precomputed query result stored as a table and refreshed on a schedule or on data change. Used in relational databases to accelerate expensive aggregations (e.g., running account balances) without recomputing from scratch on every read.

---

## Going Deeper

**What to study next:**

- **PostgreSQL internals** — After mastering MongoDB's document model, studying PostgreSQL's MVCC, query planner, and partitioning gives you the relational counterweight that sharpens your MongoDB fitness judgments. The two systems illuminate each other.
- **ClickHouse or BigQuery** — If you encounter analytics workloads, spend a day running the same aggregation on MongoDB and on a columnar store. The performance difference on large scans is visceral and permanent.
- **The CAP Theorem and PACELC** — MongoDB's read/write concerns (L7) are one implementation of a deeper tradeoff space. PACELC extends CAP by adding latency to the model: during normal operation (no partition), you still trade latency for consistency. Every distributed database makes a PACELC choice.
- **Change Streams** — MongoDB's `watch()` API streams a real-time feed of all changes to a collection, database, or deployment. Built on the oplog. Enables event-driven architectures without polling.
- **MongoDB Atlas Search and Vector Search** — Atlas layers a Lucene-based full-text search engine and a vector similarity search engine on top of the document model. Knowing when to use Atlas Search vs. a dedicated Elasticsearch cluster is an extension of the "right tool" judgment practiced in this lesson.

**Bridge to the curriculum as a whole:**

You started at rung one by inserting a document and watching `_id` appear automatically. You end here by writing a defensible decision about when that document model is the right choice — and when it is not. The architect's job is not to love any one database. It is to match workloads to tools with enough specificity that the choice can be explained, measured, and revisited as the workload changes. Every rung in this guide gave you one more dimension of that judgment. Use them all.
