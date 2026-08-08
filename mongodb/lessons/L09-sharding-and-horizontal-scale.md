# Sharding and Horizontal Scale
> **The shard key is forever**: Distributing data across machines is easy to start and nearly impossible to undo — the shard key decision must be made with architect-level care.

**Tier:** Expert  ·  **Lesson handle:** For a high-write workload, evaluate two or three candidate shard keys against distribution and query-targeting, pick one with a written rationale, and explain how a bad monotonic shard key creates a hotspot.

---

## Intuition

Picture a single enormous filing cabinet that holds every customer order your company has ever processed. One clerk handles every request: inserts, reads, updates, deletes. The cabinet is 30 feet tall, the clerk can only move so fast, and at some point no amount of upgrading the clerk's speed — faster CPU, more RAM, bigger SSD — will keep up with the volume of incoming work. You have hit the vertical scaling wall.

Sharding is the decision to replace that one cabinet with a row of cabinets — say, ten of them — and give each one its own clerk. Now ten clerks work in parallel. If you add five more cabinets, you get five more clerks. Writes scale horizontally as long as you keep adding cabinets.

But here is the catch that makes sharding genuinely hard: **the rule you use to decide which cabinet a document goes in is the shard key**, and that rule determines everything. If your rule is "orders whose customer ID starts with A–C go in cabinet one, D–F in cabinet two …" then a sudden viral moment that sends a flood of orders from customers whose IDs all start with A will hammer cabinet one while cabinets two through ten sit idle. You have traded one overloaded clerk for one overloaded cabinet — a **hotspot** — and bought yourself nothing.

The mental model to carry through this lesson: **sharding is not a performance magic wand; it is a partitioning discipline**. The gains come only when work is spread evenly, and that requires choosing a shard key that reflects the access patterns of your specific workload.

---

## What's Actually Happening

### Sharded cluster anatomy

A production MongoDB sharded cluster has three distinct kinds of processes:

**Shards** — Each shard is itself a replica set (L07 taught you replica sets). A three-shard cluster actually contains three separate replica sets, each responsible for a slice of the data. If a primary in one shard fails, that shard's secondaries elect a new primary independently of the other shards.

**Config servers** — A small replica set (typically three nodes) that stores the cluster metadata: which chunks of data live on which shard, the current chunk boundaries, and the balancer state. Config servers do not hold application data. They are the cluster's nervous system — if they go down, the cluster cannot route new operations or move data, though existing operations on each shard can continue for a while.

**mongos routers** — Lightweight processes that your application connects to instead of connecting to shards directly. A mongos reads the routing table from the config servers, figures out which shard(s) own the data you asked for, and fans the query out appropriately. You can run many mongos processes in parallel behind a load balancer; they are stateless and cheap.

```
Application
    |
    v
[ mongos ]  [ mongos ]   ← stateless routers, as many as you need
    |
    v
[ Config Server Replica Set ]   ← metadata only
    |
    +-----------+-----------+
    v           v           v
[ Shard 1  ] [ Shard 2  ] [ Shard 3  ]
  (RS)          (RS)          (RS)
```

### The shard key

When you shard a collection you choose one or more fields to be the **shard key**. MongoDB hashes or ranges those fields to assign every document to a **chunk** — a contiguous range of shard key space. Each chunk lives on exactly one shard. The config servers track the mapping.

As data grows and chunks fill up, MongoDB's **balancer** process (which runs on the config server primary) detects imbalance and migrates chunks from busy shards to quieter ones. A chunk migration moves documents in the background, keeping the cluster live. However, migrations consume I/O and network bandwidth, so you want to choose a shard key that distributes writes evenly from the start and minimizes how hard the balancer has to work.

### Ranged vs. hashed sharding

**Ranged sharding** divides the shard key space into contiguous ranges. If your shard key is `created_at` and you have three shards, the ranges might look like:

```
Shard 1: created_at < 2023-01-01
Shard 2: 2023-01-01 <= created_at < 2024-01-01
Shard 3: created_at >= 2024-01-01
```

Range queries (`created_at` between two dates) are efficient: mongos knows exactly which shard(s) to contact. But if new documents are always arriving with the latest timestamp, every write lands on Shard 3 — the classic **monotonic key hotspot**.

**Hashed sharding** applies a hash function to the shard key value before assigning a chunk. Documents with adjacent shard key values are scattered across shards. New timestamps no longer all go to one shard. Range queries lose their efficiency because similar values are now spread everywhere — but write distribution is excellent.

The choice is not binary. Some teams use a **compound shard key** that combines a high-cardinality field (for distribution) with a query-selective field (for routing). For example: `{ tenant_id: 1, created_at: 1 }` — writes are distributed by tenant, and queries filtered by tenant are targeted to one shard.

### Targeted vs. scatter-gather queries

When mongos receives a query, it checks whether the query filter includes the shard key (or its prefix for compound keys):

- **Targeted query**: the filter includes enough shard key fields for mongos to identify exactly which shard(s) hold matching documents. The query goes to one or a small number of shards. Fast.
- **Scatter-gather query**: the filter does not include the shard key. mongos sends the query to every shard and merges the results. Expensive — and it scales with the number of shards, not the size of the result set.

This is why the shard key must be chosen based on your most frequent, most latency-sensitive queries. If your primary access pattern is "get all orders for a given `customer_id`" and you shard on something else, every such query becomes a scatter-gather.

```mermaid
flowchart TD
    Q["Query arrives at mongos"] --> C{"Filter includes<br/>the shard key?"}
    C -->|yes| T["Targeted query<br/>routed to one or few shards"]
    C -->|no| S["Scatter-gather query<br/>sent to every shard"]
```
*mongos decides routing purely from whether the filter names the shard key.*

### Why the shard key is nearly irreversible

Once a collection is sharded:

- You cannot change the shard key to a different field without dropping and resharding the collection (which requires re-ingesting all data).
- You cannot remove a field from a compound shard key.
- Shard key fields become **immutable** in documents — you cannot update a document's shard key value (except via specific workarounds that amount to a delete+insert).

MongoDB has added `reshardCollection` commands in more recent server versions to ease this somewhat, but resharding is still a heavy, time-consuming operation on large collections. Treat the shard key as a schema-level commitment on par with choosing your primary key.

### Chunks and the balancer in detail

A chunk is simply a range `[low, high)` of shard key values. A brand new sharded collection starts with a single chunk on one shard. As documents arrive, that chunk grows until it hits the configured maximum chunk size. At that point, MongoDB **splits** the chunk into two smaller chunks (this happens on the shard, no data moves). If the split leaves one shard holding many more chunks than another, the balancer **migrates** one or more chunks to a less-loaded shard.

You can pre-split chunks before ingesting a large dataset to avoid early imbalance. You can also manually move chunks with `moveChunk` for maintenance. Most of the time, though, the balancer handles this automatically — your job is to give it a shard key that allows even splitting.

**Zone sharding** (formerly called tag-aware sharding) lets you pin ranges of shard key values to specific shards. This is useful for geo-compliance (all EU customer data on EU shards), workload isolation, or gradual migrations. It is a power feature; do not reach for it on day one.

---

## The Workflow (copy this)

The following procedure walks you through evaluating shard key candidates for a high-write workload — an e-commerce order collection — and making a defensible choice.

**Prerequisites**: A running sharded cluster (MongoDB Atlas free tier or a locally spun-up cluster with `mongos`, config servers, and at least two shards). The `mongosh` shell.

---

### Step 1 — Profile your workload before touching the shard key

Write down answers to these questions. You cannot make a good shard key decision without them.

```
1. What is the primary write pattern?
   - e.g., "New orders arrive continuously from all customers, ~5,000/sec at peak"

2. What are the most frequent read queries (by volume)?
   - e.g., "Get all orders for a customer_id" (90% of reads)
   - e.g., "Get a single order by order_id" (8% of reads)
   - e.g., "Aggregate orders by status for ops dashboard" (2% of reads)

3. What is the cardinality of your candidate fields?
   - customer_id:  ~2,000,000 distinct values (high)
   - order_id:     UUID, essentially unlimited (very high)
   - status:       5 values (very low — never use this alone)
   - created_at:   monotonically increasing timestamp

4. What is the data size expectation?
   - e.g., "1 TB today, growing 50 GB/month"
```

---

### Step 2 — List candidate shard keys and score them

For each candidate, score four properties on a scale of Poor / Fair / Good:

| Property | Why it matters |
|---|---|
| **Cardinality** | Low cardinality puts an upper bound on the number of chunks. If you have 5 distinct statuses, you can never have more than 5 chunks — you can never have more than 5 shards doing useful work. |
| **Write distribution** | Are writes spread evenly across chunks, or do they pile onto one chunk (hotspot)? |
| **Query targeting** | Can your most frequent queries include this field and avoid scatter-gather? |
| **Monotonicity** | Does the value always increase (timestamp, auto-increment ID)? Monotonic keys mean all new writes go to the last chunk on one shard. |

**Candidate A — `created_at` (ranged)**

```
Cardinality:       Good (timestamps, many distinct values)
Write distribution: Poor — all new inserts land on the max chunk (monotonic)
Query targeting:   Fair — date-range queries are targeted; customer queries scatter
Monotonicity:      Bad — timestamps are the textbook monotonic hotspot
```

**Candidate B — `order_id` (UUID, hashed)**

```
Cardinality:       Excellent (UUID, unlimited)
Write distribution: Excellent — hash distributes writes uniformly
Query targeting:   Good for "get order by ID" (8% of reads)
                   Poor for "get orders by customer" (90% of reads) — scatter-gather
Monotonicity:      None (hash randomizes)
```

**Candidate C — `{ customer_id: 1, created_at: 1 }` compound (ranged)**

```
Cardinality:       Good (2M customers × many timestamps = huge key space)
Write distribution: Good — new orders spread across 2M customers, not piling up
Query targeting:   Excellent for "orders by customer" (90% of reads) — targeted
                   Fair for "single order by order_id" — scatter-gather (but it's only 8%)
Monotonicity:      Partially — within a single customer the sub-range grows monotonically,
                   but across the full key space new writes spread across all customers
```

---

### Step 3 — Enable sharding and shard the collection

```javascript
// Connect to mongos, not to a shard directly
// In mongosh:

// 1. Enable sharding on the database
sh.enableSharding("ecommerce")

// 2. Create the index that will back the shard key
//    (required before sharding — compound index, same key order)
db.orders.createIndex({ customer_id: 1, created_at: 1 })

// 3. Shard the collection
sh.shardCollection(
  "ecommerce.orders",
  { customer_id: 1, created_at: 1 }
)

// 4. Verify
sh.status()
// Look for the "ecommerce.orders" section — it shows chunk counts per shard
```

---

### Step 4 — Pre-split chunks before bulk ingestion (optional but recommended)

If you are about to load millions of documents, let the balancer catch up gradually rather than fighting it during the import:

```javascript
// Split at known customer_id milestones to create initial distribution
// (adjust boundaries to match your actual customer ID distribution)
sh.splitAt("ecommerce.orders", { customer_id: "C500000",  created_at: new Date(0) })
sh.splitAt("ecommerce.orders", { customer_id: "C1000000", created_at: new Date(0) })
sh.splitAt("ecommerce.orders", { customer_id: "C1500000", created_at: new Date(0) })

// Check distribution
sh.status()
```

---

### Step 5 — Run your most critical query and verify targeting

```javascript
// The 90%-of-reads query: all orders for a specific customer
db.orders.find(
  { customer_id: "C00042" }
).explain("executionStats")

// In the output, look for:
// "queryPlanner.winningPlan.stage": "SHARD_MERGE" or "SINGLE_SHARD"
// SINGLE_SHARD = targeted (good)
// SHARD_MERGE with all shards listed = scatter-gather (investigate why)

// Also check the "shards" field in the explain output — a targeted
// query will list only one shard, not all of them.
```

---

### Step 6 — Monitor chunk balance over time

```javascript
// Check the distribution of chunks per shard
sh.status()

// Look for the "chunks" count per shard in the collection section.
// A healthy cluster shows roughly equal chunks across shards.
// A heavily skewed count means the balancer is behind or the shard key
// is causing imbalance.

// Check balancer state
sh.getBalancerState()
sh.isBalancerRunning()

// If you see imbalance that is not resolving:
// 1. Check for a monotonic key pattern
// 2. Check for jumbo chunks (chunks that cannot be split because all
//    documents in them have the same shard key value)
```

---

## Produce the Artifact

Below is the **Shard Key Evaluation Template**. Fill this in for your workload before you ever run `sh.shardCollection`. Treat it as a decision document you would put in a pull request or an architecture review.

```markdown
## Shard Key Decision — [Collection Name]

### Workload profile
- Primary write pattern: _______________
- Write volume (current / projected): _______________
- Most frequent read query (describe + estimated % of total reads): _______________
- Second most frequent read query: _______________
- Data size today / growth rate: _______________

### Candidate evaluation

| Candidate key | Cardinality | Write distribution | Query targeting | Monotonic? | Notes |
|---|---|---|---|---|---|
| `{ field_A }` ranged | | | | | |
| `{ field_B }` hashed | | | | | |
| `{ field_A, field_C }` compound | | | | | |

### Decision

**Chosen shard key:** `{ ___, ___ }`

**Rationale (3–5 sentences):**
_Explain which access pattern drove the decision, what distribution
properties the key provides, and what tradeoff you are accepting
(e.g., scatter-gather for low-frequency queries is acceptable because ...)._

### Risks and mitigations
- Risk: _______________  Mitigation: _______________
- Risk: _______________  Mitigation: _______________

### Index created before sharding
```
db.[collection].createIndex({ ___, ___ })
```
```

---

## Pitfalls

### 1. The monotonic key hotspot

**Mistake:** Sharding on `created_at`, `_id` (the default ObjectId), or any auto-incrementing integer. All new writes go to the single chunk holding the current maximum value, on a single shard. Every other shard is idle for writes.

**Fix:** Use hashed sharding on the monotonic field (`sh.shardCollection("db.col", { _id: "hashed" })`) to scatter inserts, accepting that range queries on that field become scatter-gather. Or use a compound key where the first field is a non-monotonic high-cardinality field like `customer_id`, and `created_at` is the second field.

**Diagnostic:** Run `sh.status()` and look at the chunk counts. If one shard has many more chunks than the others and the others are nearly empty, you likely have a hotspot.

---

### 2. Low-cardinality shard keys

**Mistake:** Sharding on `status` (5 values), `country` (a few hundred), or `boolean` fields. You can never have more chunks than distinct shard key values. If you have 5 statuses, you will have at most 5 chunks, meaning at most 5 shards can do useful work — and in practice, popular statuses will dominate, so your effective parallelism is even lower.

**Fix:** Always check cardinality first. The shard key needs enough distinct values to create many chunks across your expected number of shards. If you need to filter on a low-cardinality field, add it as a secondary field in a compound shard key with a high-cardinality first field.

---

### 3. Scatter-gather for your most frequent query

**Mistake:** Choosing a shard key that optimizes write distribution but leaves your highest-volume read query unable to include the shard key in its filter. Every such read fans out to every shard, and your read latency grows with the number of shards instead of shrinking.

**Fix:** Your shard key must be chosen with the primary read pattern in mind, not just the write pattern. For most OLTP workloads, the field your application filters on most often should be the first (or only) field in your shard key.

---

### 4. Connecting to a shard directly instead of mongos

**Mistake:** Your application or shell connects to a shard's replica set connection string rather than to a mongos. Writes succeed but bypass the router — documents can land on the wrong shard. Queries work against only that shard's data.

**Fix:** Always connect to a `mongos` endpoint. In Atlas, this is the standard cluster connection string. In a self-managed cluster, it is the `mongos` host and port. Never expose shard replica set connection strings to application code.

---

### 5. Forgetting to create the shard key index first

**Mistake:** Calling `sh.shardCollection` on a collection that does not have an index on the shard key fields. MongoDB will refuse the operation.

**Fix:** Create the index — in the same key order as the shard key — before sharding. `db.orders.createIndex({ customer_id: 1, created_at: 1 })` before `sh.shardCollection("ecommerce.orders", { customer_id: 1, created_at: 1 })`.

---

### 6. Jumbo chunks

**Mistake:** A shard key with insufficient cardinality within a single key value range causes a chunk to grow beyond the max chunk size with no split point. These "jumbo" chunks are flagged in `sh.status()` and cannot be migrated by the balancer, causing permanent imbalance.

**Fix:** If you see jumbo chunks, it usually means all documents in that chunk share the same shard key value — a sign of low cardinality. The long-term fix is a better shard key. The short-term workaround is to use `refineCollectionShardKey` (available in later server versions) to append a higher-cardinality field to the key, or in extreme cases, to reshard.

---

### 7. Treating resharding as a safety net

**Mistake:** Choosing a shard key quickly with the assumption that "we can always reshard later." While `reshardCollection` exists in more recent MongoDB versions, it is a background operation that can take hours or days on large collections, consumes significant I/O, and requires careful planning. It is not a routine operation.

**Fix:** Invest the time in the Shard Key Evaluation Template before you shard. Get multiple engineers to review the decision. This is the one MongoDB schema choice that most resembles a database migration with no rollback.

---

## Terms Used

**Sharded cluster** — A MongoDB deployment composed of shards, config servers, and mongos routers, designed to distribute data and load horizontally across multiple machines.

**Shard** — A replica set that holds a subset of the total collection data. Each shard operates independently and handles reads and writes for the data it owns.

**Config server** — A replica set that stores the cluster metadata: which chunks live on which shard, chunk boundaries, and balancer state. Does not store application data.

**mongos** — A lightweight router process that your application connects to. It reads routing metadata from config servers and directs queries to the appropriate shard(s).

**Shard key** — The field or fields that MongoDB uses to partition collection data into chunks. Every document must contain the shard key. The shard key is chosen at collection-sharding time and is nearly impossible to change afterward.

**Chunk** — A contiguous range `[low, high)` of shard key space assigned to a single shard. Chunks split when they grow too large and migrate between shards when the cluster is imbalanced.

**Chunk split** — The process of dividing one chunk into two smaller chunks at a midpoint. Happens on the shard that owns the chunk; no data moves during a split.

**Chunk migration** — The process of moving a chunk (and its documents) from one shard to another. Performed by the balancer to equalize chunk distribution. Consumes network and I/O bandwidth.

**Balancer** — A background process (running on the config server primary) that monitors chunk distribution across shards and triggers migrations to equalize load.

**Ranged sharding** — A sharding strategy where chunks are assigned based on contiguous ranges of the shard key value. Efficient for range queries; susceptible to monotonic key hotspots.

**Hashed sharding** — A sharding strategy where MongoDB applies a hash function to the shard key value to assign chunks. Distributes inserts uniformly; range queries on the shard key become scatter-gather.

**Hotspot** — A condition where a disproportionate fraction of writes land on a single shard or chunk, negating the parallelism that sharding is meant to provide.

**Monotonic key** — A shard key field whose values always increase (e.g., timestamps, ObjectIds, auto-increment integers). In ranged sharding, monotonic keys cause all new inserts to target the same "maximum" chunk on one shard.

**Targeted query** — A query whose filter includes the shard key (or its prefix), allowing mongos to route it to one or a small number of specific shards. Efficient.

**Scatter-gather query** — A query whose filter does not include the shard key, forcing mongos to send it to every shard and merge the results. Cost grows with shard count.

**Cardinality** — The number of distinct values a shard key field can take. Low cardinality limits the maximum number of chunks and thus the maximum number of shards that can hold useful work.

**Jumbo chunk** — A chunk that has grown beyond the maximum chunk size but cannot be split because all documents in it share the same shard key value. Cannot be migrated by the balancer.

**Zone sharding** — A configuration that pins ranges of shard key values to specific shards. Used for geo-compliance, workload isolation, or controlled migrations.

**refineCollectionShardKey** — A MongoDB command that appends additional fields to an existing shard key, converting it to a compound key, without resharding the collection. Useful for addressing low-cardinality or jumbo chunk problems.

**reshardCollection** — A MongoDB command (available in more recent server versions) that changes the shard key of a collection by redistributing all documents according to a new key. A heavy, time-consuming operation.

---

## Going Deeper

You have now worked at the architect level: you understand how a sharded cluster routes data, you can evaluate shard key candidates with rigor, and you can articulate why the wrong choice — especially a monotonic key — creates a hotspot that negates horizontal scale.

**What to study next:**

- **`explain()` across a sharded cluster** — The explain output for a sharded query shows per-shard execution plans. Learn to read the `SHARD_MERGE` and `MONGOS` stages and spot when a query is unexpectedly scatter-gathering.
- **Zone sharding** — Pinning data ranges to specific shards for geo-compliance or tiered storage. Particularly relevant for multi-region deployments.
- **Change streams with sharded clusters** — Change streams (real-time tailing of the oplog) have sharding-specific behavior and require `$match` filters referencing the shard key for efficiency.
- **Atlas Global Clusters** — MongoDB Atlas's managed zone-sharding product, which maps geographic regions to shards automatically. A high-leverage way to experience zone sharding without manual configuration.
- **Aggregation pipeline across shards** — Revisit L06's aggregation pipeline in the context of sharding. `$match` stages that include the shard key are pushed to individual shards; `$group` and `$lookup` across shards may require the mongos to do a merge step, with different performance characteristics.

**Bridge to L10 (Operating at Scale and Knowing When MongoDB Is Wrong):** Sharding is the final scaling lever in the MongoDB toolkit. The last rung asks a harder question: after you have vertical scaling, replica sets, indexes, the aggregation pipeline, transactions, and sharding all available to you, when is the right answer still "do not use MongoDB at all"? Mastery is knowing the tool's edges as clearly as its strengths.
