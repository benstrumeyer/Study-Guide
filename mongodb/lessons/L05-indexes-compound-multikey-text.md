# Indexes: Compound, Multikey, and Text
> **Speed is designed, not hoped for**: An index is a pre-sorted data structure that lets MongoDB jump straight to matching documents instead of reading every one in the collection.

**Tier:** Intermediate  ·  **Lesson handle:** Take a slow query, run `explain()`, build a compound index ordered by the ESR rule that turns a COLLSCAN into an IXSCAN (ideally a covered query), and show the before/after execution stats.

---

## Intuition

Picture a 10,000-page encyclopedia with no index. Every time you want to find "photosynthesis" you start at page one and read forward until you find it. That is what MongoDB does when you run a query and there is no index: it opens the first document in the collection, checks whether it matches, moves to the next, and keeps going until it has either found everything or run out of documents. MongoDB calls this a **collection scan** — abbreviated COLLSCAN in explain output — and for a collection with millions of documents it is catastrophically slow.

Now add the alphabetical index at the back of the encyclopedia. You look up "photosynthesis" in the index, find "page 4,217", flip directly there, and you are done. MongoDB's index works exactly the same way. It maintains a separate, compact B-tree structure that stores just the indexed field values in sorted order, each one pointing to the location of the full document on disk. A query that can use this structure performs an **index scan** (IXSCAN) — it touches only the relevant portion of the index, then fetches only the specific documents it needs.

The leap from COLLSCAN to IXSCAN is not a minor optimization. On a large collection a query that took five seconds wall-clock time can drop to a few milliseconds. That is the difference between an application that works and one that does not.

The interesting engineering challenge is that real queries are not simple. They filter on multiple fields, sort on a third, and project only certain fields. Getting all of that into a single index — in the right order — is the craft this lesson teaches.

---

## What's actually happening

### The B-tree under the hood

MongoDB indexes are implemented as B-trees (technically B+ trees). A B-tree is a self-balancing sorted tree where every leaf node stores an index entry: the indexed field value(s) paired with a reference to the document's location on disk. Because the tree is always sorted and balanced, MongoDB can binary-search it in `O(log n)` operations instead of the `O(n)` linear scan of a COLLSCAN.

When you insert a document, MongoDB updates every index on the collection to include the new document's values. That write overhead is the price you pay for read speed. Every index you add slows writes a little and consumes disk space. The engineering discipline is building indexes that earn their keep.

### Single-field indexes

The simplest index covers one field:

```js
db.orders.createIndex({ status: 1 })
```

The `1` means ascending order; `-1` means descending. For a single field the direction rarely matters because MongoDB can traverse the B-tree in either direction. Single-field indexes are the building block everything else composes from.

### Compound indexes and the ESR rule

A compound index covers multiple fields in a single index entry:

```js
db.orders.createIndex({ status: 1, createdAt: -1, customerId: 1 })
```

This index is stored as a single B-tree sorted first by `status`, then within each `status` value by `createdAt` descending, then within each `createdAt` by `customerId`. The order of keys in a compound index is critical and governs which queries it can satisfy.

The canonical guidance for ordering keys in a compound index is the **ESR rule**:

1. **Equality** fields first — fields where the query uses an exact match (`{ status: "shipped" }`)
2. **Sort** fields in the middle — fields named in `.sort()` in the same order and direction
3. **Range** fields last — fields where the query uses comparison operators (`$gt`, `$lt`, `$in`, etc.)

Why does this order matter? Consider what the B-tree looks like. Equality predicates pin you to a single branch of the tree; all matching documents live in one contiguous section. Sort fields within that section allow MongoDB to read results in sorted order without a separate in-memory sort pass. Range fields then trim the tail of what you read. If you put a range field before the sort field the tree cannot serve the sort from the index — it has to collect all range matches and then sort them in memory, which is far slower for large result sets.

ESR is a rule of thumb, not an absolute law. Some query shapes benefit from different orderings. Always verify with `explain()`.

### Multikey indexes

When you index a field whose value is an array, MongoDB automatically creates a **multikey index** — it creates one index entry per array element, not one entry per document. This means a document like:

```json
{ "_id": 1, "tags": ["mongodb", "database", "nosql"] }
```

contributes three entries to the index on `tags`: one for `"mongodb"`, one for `"database"`, one for `"nosql"`. A query for `{ tags: "database" }` finds the entry for `"database"` in the index and retrieves this document.

The multikey flag is set automatically; you use the same `createIndex` syntax. The limitation: a compound index can have at most one multikey field, because MongoDB cannot enumerate the Cartesian product of two arrays efficiently.

### Text indexes

A **text index** tokenizes string fields into individual terms, stems them (removing common suffixes), and stores a posting list: for each term, which documents contain it and how often. This supports the `$text` operator and relevance-score sorting:

```js
db.articles.createIndex({ title: "text", body: "text" })

db.articles.find(
  { $text: { $search: "compound index performance" } },
  { score: { $meta: "textScore" } }
).sort({ score: { $meta: "textScore" } })
```

A collection can have at most one text index, but that index can cover multiple fields. Text indexes are large and slow to build; they are appropriate for user-facing search features, not for fine-grained programmatic filters (use a dedicated search engine like Atlas Search or Elasticsearch for serious full-text needs).

### Other specialized index types

- **Wildcard indexes** — index all fields or a subtree of fields, useful for workloads with highly variable document shapes.
- **2dsphere indexes** — index GeoJSON points and shapes for geospatial queries (`$near`, `$geoWithin`).
- **Hashed indexes** — hash the field value before indexing; useful only as a shard key component (more on sharding in L09).
- **TTL indexes** — a special single-field index on a date field that automatically deletes documents after a specified duration. Great for session stores, log retention, and cache expiry.
- **Partial indexes** — an index with a `partialFilterExpression` that only indexes documents matching a condition. Smaller, faster, and more targeted than a full index. For example, only index orders where `status: "active"` if 90% of your queries filter on active orders.
- **Sparse indexes** — similar to partial; only indexes documents that contain the indexed field. Deprecated in favor of partial indexes in most use cases, but still valid.

### Covered queries

A **covered query** is one where every field the query touches — filters, sort, projection — is present in the index. MongoDB never has to touch the actual documents at all; it reads everything it needs directly from the B-tree. This is the fastest possible query execution. You can tell a query is covered when `explain()` shows `IXSCAN` with no `FETCH` stage above it.

To achieve a covered query your projection must exclude `_id` (or the index must include `_id`) unless `_id` is in the index, because `_id` is always returned by default and it would require a document fetch.

### Reading explain() output

`explain()` is the single most important tool in index tuning. The two modes you will use most:

```js
// Execution stats (actually runs the query)
db.orders.find({ status: "shipped" }).explain("executionStats")

// Query planner only (does not run the query)
db.orders.find({ status: "shipped" }).explain("queryPlanner")
```

Key fields to read in `executionStats`:

| Field | What it tells you |
|---|---|
| `winningPlan.stage` | `COLLSCAN` = no index used; `IXSCAN` = index used; `FETCH` = fetched full documents after index scan; `SORT` = in-memory sort (expensive) |
| `executionStats.totalDocsExamined` | Documents read from disk. Should equal `nReturned` for a perfect index. |
| `executionStats.totalKeysExamined` | Index entries scanned. Should be close to `nReturned`. |
| `executionStats.nReturned` | Documents returned to the client. |
| `executionStats.executionTimeMillis` | Wall-clock time. |

A red flag: `totalDocsExamined` is 50,000 and `nReturned` is 12. MongoDB examined 50,000 documents to find 12. Build a better index.

A green flag: `totalDocsExamined` is 0 and `totalKeysExamined` equals `nReturned`. That is a covered query — no documents were loaded from disk at all.

---

## The workflow (copy this)

Work through this sequence every time you are optimizing a slow query.

**Step 1: Baseline — measure the pain.**

Pick a real query from your application. Run it with `explain("executionStats")` before touching any indexes.

```js
db.orders.find(
  { status: "shipped", createdAt: { $gte: ISODate("2024-01-01") } }
).sort({ customerId: 1 }).explain("executionStats")
```

Write down:
- `winningPlan.stage` (expect COLLSCAN)
- `totalDocsExamined`
- `executionTimeMillis`

**Step 2: Identify the query shape.**

Break the query into its ESR components:
- Equality filters: `status: "shipped"` → equality
- Sort fields: `.sort({ customerId: 1 })` → sort
- Range filters: `createdAt: { $gte: ... }` → range

**Step 3: Apply the ESR rule to design the index.**

Put equality first, sort second, range last:

```js
// E: status
// S: customerId
// R: createdAt
db.orders.createIndex({ status: 1, customerId: 1, createdAt: -1 })
```

Note the direction on `createdAt`: use `-1` if the application typically wants the most recent orders first. Match the index direction to the query's sort direction to avoid a blocking SORT stage.

**Step 4: Re-run explain() with the new index.**

```js
db.orders.find(
  { status: "shipped", createdAt: { $gte: ISODate("2024-01-01") } }
).sort({ customerId: 1 }).explain("executionStats")
```

Confirm:
- `winningPlan.stage` is now IXSCAN (not COLLSCAN)
- `totalDocsExamined` is close to `nReturned`
- `executionTimeMillis` dropped significantly

**Step 5: Chase the covered query (optional but instructive).**

If your query projects only a subset of fields, add those fields to the index to eliminate the FETCH stage:

```js
// Query only projects status, customerId, createdAt, totalAmount
db.orders.createIndex({ status: 1, customerId: 1, createdAt: -1, totalAmount: 1 })
```

Re-run explain and look for `IXSCAN` with no `FETCH` stage above it, and `totalDocsExamined: 0`.

**Step 6: Check index usage in production.**

In a running system, use `$indexStats` to see which indexes are actually being hit:

```js
db.orders.aggregate([{ $indexStats: {} }])
```

An index with zero accesses that is not newly created is dead weight. Drop it.

**Step 7: Consider partial and TTL indexes for special cases.**

If a large fraction of your collection is logically inactive:

```js
// Only index active orders — much smaller, faster to maintain
db.orders.createIndex(
  { customerId: 1, createdAt: -1 },
  { partialFilterExpression: { status: { $in: ["pending", "shipped"] } } }
)
```

For time-expiring data:

```js
// Delete documents 30 days after their createdAt date
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 2592000 })
```

---

## Produce the artifact

Below is a complete before/after index lab. Paste this into `mongosh` against a local or Atlas instance and work through each section.

```js
// === SETUP ===
// Drop and recreate a realistic orders collection
use indexlab

db.orders.drop()

// Insert 100,000 synthetic orders
const statuses = ["pending", "shipped", "delivered", "cancelled"]
const bulk = db.orders.initializeUnorderedBulkOp()

for (let i = 0; i < 100000; i++) {
  bulk.insert({
    customerId: Math.floor(Math.random() * 5000),
    status: statuses[Math.floor(Math.random() * 4)],
    totalAmount: parseFloat((Math.random() * 500 + 10).toFixed(2)),
    createdAt: new Date(
      Date.now() - Math.floor(Math.random() * 365 * 24 * 60 * 60 * 1000)
    ),
    items: Array.from({ length: Math.ceil(Math.random() * 5) }, (_, j) => ({
      sku: `SKU-${Math.floor(Math.random() * 1000)}`,
      qty: Math.ceil(Math.random() * 10),
      price: parseFloat((Math.random() * 100 + 1).toFixed(2))
    }))
  })
}

bulk.execute()
print("Inserted", db.orders.countDocuments(), "orders")


// === STEP 1: BASELINE — COLLSCAN ===
// Run explain BEFORE any custom index exists
// (only the default _id index is present)

const baselineExplain = db.orders.find(
  {
    status: "shipped",
    createdAt: { $gte: new Date(Date.now() - 90 * 24 * 60 * 60 * 1000) }
  }
).sort({ customerId: 1 }).explain("executionStats")

// Print the critical fields
printjson({
  stage: baselineExplain.executionStats.executionStages.stage,
  totalDocsExamined: baselineExplain.executionStats.totalDocsExamined,
  nReturned: baselineExplain.executionStats.nReturned,
  executionTimeMillis: baselineExplain.executionStats.executionTimeMillis
})
// Expected: stage=COLLSCAN, totalDocsExamined=~100000, slow


// === STEP 2: CREATE THE COMPOUND INDEX (ESR ORDER) ===
// E: status (equality)
// S: customerId (sort)
// R: createdAt (range)

db.orders.createIndex(
  { status: 1, customerId: 1, createdAt: -1 },
  { name: "orders_status_customer_created" }
)


// === STEP 3: RE-RUN EXPLAIN — EXPECT IXSCAN ===

const afterExplain = db.orders.find(
  {
    status: "shipped",
    createdAt: { $gte: new Date(Date.now() - 90 * 24 * 60 * 60 * 1000) }
  }
).sort({ customerId: 1 }).explain("executionStats")

printjson({
  stage: afterExplain.executionStats.executionStages.stage,
  totalDocsExamined: afterExplain.executionStats.totalDocsExamined,
  nReturned: afterExplain.executionStats.nReturned,
  executionTimeMillis: afterExplain.executionStats.executionTimeMillis,
  indexName: afterExplain.executionStats.executionStages.inputStage?.indexName
})
// Expected: stage contains IXSCAN, totalDocsExamined close to nReturned, much faster


// === STEP 4: COVERED QUERY ===
// Project only fields in the index — no FETCH stage needed

const coveredExplain = db.orders.find(
  {
    status: "shipped",
    createdAt: { $gte: new Date(Date.now() - 90 * 24 * 60 * 60 * 1000) }
  },
  { _id: 0, status: 1, customerId: 1, createdAt: 1 }  // all fields from the index, exclude _id
).sort({ customerId: 1 }).explain("executionStats")

printjson({
  stage: coveredExplain.executionStats.executionStages.stage,
  totalDocsExamined: coveredExplain.executionStats.totalDocsExamined,
  nReturned: coveredExplain.executionStats.nReturned
})
// Expected: totalDocsExamined=0, no FETCH stage (pure covered query)


// === STEP 5: MULTIKEY INDEX DEMO ===
// items.sku is an array field — MongoDB will auto-flag as multikey

db.orders.createIndex({ "items.sku": 1 })

// Find all orders containing a specific SKU
db.orders.find({ "items.sku": "SKU-42" }).explain("executionStats")
// Expected: IXSCAN, isMultiKey: true


// === STEP 6: TEXT INDEX DEMO ===
// (Optional — requires a collection with text fields)
db.articles.drop()
db.articles.insertMany([
  { title: "Getting Started with MongoDB Indexes", body: "Indexes make queries fast by avoiding collection scans." },
  { title: "Compound Index Design", body: "Use the ESR rule: equality, sort, then range fields." },
  { title: "Aggregation Pipeline Basics", body: "The aggregation pipeline reshapes documents server-side." }
])

db.articles.createIndex({ title: "text", body: "text" })

db.articles.find(
  { $text: { $search: "index compound ESR" } },
  { score: { $meta: "textScore" }, title: 1, _id: 0 }
).sort({ score: { $meta: "textScore" } })
// Returns articles ranked by relevance to the search terms


// === STEP 7: TTL INDEX DEMO ===
db.sessions.drop()
db.sessions.insertOne({
  userId: 1001,
  token: "abc123",
  createdAt: new Date()
})

// Expire sessions 1 hour after createdAt
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 3600 })
// MongoDB's background TTL monitor runs roughly every 60 seconds
// and will delete expired documents automatically


// === STEP 8: PARTIAL INDEX DEMO ===
// Only index orders that are still active — smaller, faster
db.orders.createIndex(
  { createdAt: -1, customerId: 1 },
  {
    partialFilterExpression: { status: { $in: ["pending", "shipped"] } },
    name: "orders_active_only"
  }
)

// This query WILL use the partial index (filter matches partialFilterExpression)
db.orders.find(
  { status: "shipped", createdAt: { $gte: new Date(Date.now() - 7 * 24 * 60 * 60 * 1000) } }
).explain("queryPlanner")

// This query WILL NOT use the partial index (status "delivered" not in filter)
db.orders.find(
  { status: "delivered", createdAt: { $gte: new Date(Date.now() - 7 * 24 * 60 * 60 * 1000) } }
).explain("queryPlanner")


// === STEP 9: CHECK INDEX STATS ===
db.orders.aggregate([{ $indexStats: {} }]).forEach(s =>
  print(s.name, "| accesses:", s.accesses.ops)
)
```

**What you should observe:**

| Stage | COLLSCAN totalDocsExamined | IXSCAN totalDocsExamined | Covered totalDocsExamined |
|---|---|---|---|
| Stage name | COLLSCAN | IXSCAN | IXSCAN (no FETCH) |
| Docs examined | ~100,000 | ~nReturned | 0 |
| Time | Seconds | Milliseconds | Milliseconds (faster) |

Fill in your actual numbers. The ratio of `totalDocsExamined / nReturned` is your **selectivity ratio** — a perfect index has a ratio of 1.0 (or 0 for a covered query). Anything over 10x is worth investigating.

---

## Pitfalls

### Pitfall 1: Wrong ESR order — range before sort

**Mistake:**
```js
db.orders.createIndex({ status: 1, createdAt: -1, customerId: 1 })
// Range field (createdAt) before sort field (customerId)
```

**What happens:** MongoDB uses the index for the equality filter and the range filter, but it cannot use it for the sort. `explain()` shows an in-memory `SORT` stage, which has a default memory limit (check current docs for the exact figure). Large result sets spill to disk or abort.

**Fix:** Move the sort field before the range field: `{ status: 1, customerId: 1, createdAt: -1 }`.

---

### Pitfall 2: Index direction mismatch on compound sort

**Mistake:**
```js
// Index
db.orders.createIndex({ status: 1, customerId: 1 })

// Query sorts in the opposite direction on one field
db.orders.find({ status: "shipped" }).sort({ status: 1, customerId: -1 })
```

**What happens:** MongoDB cannot use the index to avoid a sort because the direction of `customerId` in the index (`1`) does not match the query (`-1`).

**Fix:** Either reverse both sort directions in the index — `{ status: -1, customerId: 1 }` is usable for `sort({ status: -1, customerId: 1 })` — or ensure the index direction matches the query direction. MongoDB can always reverse the traversal of an entire index (so `{a:1, b:1}` serves both `sort({a:1,b:1})` and `sort({a:-1,b:-1})`), but it cannot reverse individual fields in a compound sort.

---

### Pitfall 3: Compound index with two multikey fields

**Mistake:**
```js
// Document: { tags: ["mongodb", "database"], categories: ["tech", "cloud"] }
db.posts.createIndex({ tags: 1, categories: 1 })
```

**What happens:** MongoDB rejects this index creation. A compound index can only have one field whose value is an array (the multikey field). Indexing two array fields would require enumerating all combinations of their elements, which is exponential.

**Fix:** Index only one array field in the compound index, or use two separate single-field multikey indexes and let MongoDB's query optimizer decide which to use.

---

### Pitfall 4: Low-cardinality leading key

**Mistake:**
```js
// "isActive" is a boolean — only two possible values
db.users.createIndex({ isActive: 1, email: 1 })
```

**What happens:** If 80% of documents have `isActive: true`, the index branch for `true` is enormous. A query for `{ isActive: true, email: "..." }` still has to scan half the index. The leading key does almost no filtering work.

**Fix:** Put high-cardinality equality fields first. If `email` is unique, `{ email: 1, isActive: 1 }` is dramatically more selective. Alternatively, use a partial index: `{ email: 1 }, { partialFilterExpression: { isActive: true } }`.

---

### Pitfall 5: Over-indexing

**Mistake:** Creating an index for every query pattern, including rarely-run analytics queries and admin dashboards.

**What happens:** Every write (insert, update, delete) must update every index on the collection. Ten indexes means ten B-tree updates per write. For write-heavy collections this compounds into serious latency and lock contention.

**Fix:** Use `$indexStats` to audit access counts. Drop indexes that are not used or are used only by queries that can afford to be slower. For analytics that run infrequently, an occasional COLLSCAN on a read replica is preferable to constant write overhead on the primary.

---

### Pitfall 6: Querying with a leading wildcard on a text index

**Mistake:**
```js
// Hoping to find documents where title contains "index" anywhere
db.articles.find({ title: /index/ })
```

**What happens:** A regex query with a leading wildcard (`/index/` rather than `/^index/`) cannot use a standard index. It degrades to a COLLSCAN regardless of whether you have an index on `title`.

**Fix:** For full-text search, use a text index and the `$text` operator. For prefix matching specifically, an anchored regex (`/^index/`) can use a regular ascending index. For arbitrary substring matching in production, use Atlas Search or a similar full-text search layer.

---

### Pitfall 7: Not accounting for the hint() vs. query planner conflict

**Mistake:** Trusting that the query planner always picks the right index when multiple candidates exist.

**What happens:** The query planner runs candidate plans in parallel for a short trial period and picks the winner. For unusual data distributions or edge-case query shapes it occasionally picks a suboptimal index.

**Fix:** Use `explain("allPlansExecution")` to see what plans were evaluated. Use `hint({ indexName: 1 })` to force a specific index for benchmarking. Never ship `hint()` in application code without a comment explaining why — it becomes a maintenance trap when you later drop that index.

---

## Terms used

**B-tree** — The balanced tree data structure MongoDB uses internally for most index types. Provides `O(log n)` lookup, range scans, and sorted traversal.

**COLLSCAN** — Collection scan. MongoDB reads every document in the collection to satisfy a query. Appears in `explain()` output and indicates no suitable index was used.

**IXSCAN** — Index scan. MongoDB traverses the index B-tree to find matching entries, then optionally fetches the corresponding documents. Appears in `explain()` output.

**FETCH** — A stage in `explain()` that indicates MongoDB retrieved full documents from disk after using an index. Absent in a covered query.

**SORT** — An in-memory sort stage in `explain()`, meaning the index could not provide results in the required order. Can be expensive and has a memory limit; check current docs for the default.

**Compound index** — An index on multiple fields stored as a single B-tree. The key order controls which query shapes it can satisfy.

**ESR rule** — Equality, Sort, Range. The recommended ordering for keys in a compound index: equality filters first, sort fields second, range filters last.

**Multikey index** — An index on a field whose value is an array. MongoDB creates one index entry per array element. A compound index may have at most one multikey field.

**Text index** — A specialized index that tokenizes and stems string fields to support the `$text` operator and relevance ranking. A collection may have at most one text index.

**Covered query** — A query where every field referenced (filter, sort, projection) is present in the index. MongoDB satisfies it entirely from the index without touching documents. `totalDocsExamined` is 0 in `explain()`.

**Partial index** — An index with a `partialFilterExpression` that only indexes the subset of documents matching a condition. Smaller and cheaper to maintain than a full index.

**TTL index** — A single-field index on a date field with an `expireAfterSeconds` option. MongoDB automatically deletes documents after they expire. Used for session stores, logs, caches.

**Selectivity** — The fraction of documents in a collection that match a given query predicate. High selectivity (few documents match) means an index is very useful. Low selectivity (most documents match) means the index provides little benefit.

**Cardinality** — The number of distinct values a field can take. High-cardinality fields (like email or UUID) make better leading index keys than low-cardinality fields (like boolean flags or a field with three possible values).

**explain()** — A MongoDB cursor method that returns information about how the query planner intends to (or did) execute a query. Accepts `"queryPlanner"`, `"executionStats"`, or `"allPlansExecution"` verbosity levels.

**$indexStats** — An aggregation pipeline stage that returns per-index access statistics for the collection: how many times each index has been used since the server last restarted.

**Wildcard index** — An index that covers all fields (or a subtree of fields) in documents with variable schemas. Useful for workloads where the queried field names are not known in advance.

**Sparse index** — An index that only includes entries for documents containing the indexed field (skips documents where the field is absent). Largely superseded by partial indexes for most use cases.

---

## Going deeper

With indexes mastered you have learned the foundation of MongoDB read performance. The natural next level is doing work that no single document lookup can do: grouping, reshaping, joining across collections, and computing derived values — all server-side. That is the domain of the aggregation pipeline.

**Key concepts to study before L06:**
- `$match`, `$group`, `$project`, `$sort`, `$limit` — the five stages you will use in 90% of pipelines
- Why `$match` must come as early as possible in a pipeline (it is the stage that can use your indexes)
- `$lookup` for left-outer-join semantics between collections
- The `$$ROOT` accumulator and when to reshape documents with `$replaceWith`
- `$unwind` for flattening array fields before grouping on their contents

**Bridge to L06 — The Aggregation Pipeline:** An index gets you to the right documents fast. The aggregation pipeline then takes those documents and computes the answers your application actually needs — sums, counts, grouped reports, joined sub-documents. Because `$match` at the start of a pipeline leverages exactly the indexes you built in this lesson, the two skills are deeply intertwined: a pipeline without a matching index is a COLLSCAN at scale.
