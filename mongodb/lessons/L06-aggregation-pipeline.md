# The Aggregation Pipeline
> **Server-side power**: MongoDB's aggregation pipeline reshapes, groups, and joins data without pulling a single byte into your application until you need it.

**Tier:** Intermediate  ·  **Lesson handle:** Build an aggregation pipeline that computes a real report (revenue grouped and ranked) using `$match`, `$group`, `$sort`, and a `$lookup` to enrich from another collection — and explain why `$match` comes first.

---

## Intuition

Picture a factory assembly line. Raw materials enter at one end. At each station, a worker does exactly one job — cuts, stamps, paints, inspects — and passes the result to the next station. Nothing moves backward. By the time the product reaches the end, it has been transformed, piece by piece, into something completely different from what entered.

MongoDB's aggregation pipeline works exactly like that. Documents enter the first stage. Each stage receives what the previous stage produced, does one focused operation, and emits a (possibly different) stream of documents to the next stage. At the end, you get your report, your grouped totals, your enriched result set — produced entirely on the server, with no round-trip to your application layer.

This is the contrast worth holding in your mind: with `find()`, you pull raw documents and shape them in application code. With aggregation, the shaping happens inside MongoDB, close to the data, where indexes can be consulted and where network transfer is minimized to only the final result. For analytical queries, aggregation is usually faster, leaner, and far more expressive.

The factory analogy also explains the one rule that matters most: **put your filters early**. If the first station on the line discards 90% of the raw material before it reaches the expensive machining station, the expensive machine only has 10% of the work to do. Put the filter late, and every station before it has been processing documents you were going to throw away anyway.

---

## What's actually happening

### The pipeline data structure

An aggregation pipeline is a JSON array of stage objects, each shaped like `{ $stageName: <config> }`. You pass this array to `db.collection.aggregate([...])`. MongoDB evaluates stages left to right, streaming document batches between them in memory (with automatic spill-to-disk for large intermediate sets, subject to configurable memory limits — check current docs for the precise threshold).

```
Input collection
    │
    ▼
┌─────────┐
│ $match  │  ← filter early; indexes apply here
└────┬────┘
     │ surviving docs
     ▼
┌─────────┐
│ $group  │  ← accumulate into groups
└────┬────┘
     │ one doc per group key
     ▼
┌─────────┐
│ $lookup │  ← join from another collection
└────┬────┘
     │ enriched docs
     ▼
┌─────────┐
│  $sort  │  ← order the result
└────┬────┘
     │
     ▼
┌─────────┐
│ $limit  │  ← take the top N
└────┬────┘
     │
     ▼
  Result cursor
```

### Core stages

**`$match`** — Filters the stream exactly like a `find()` query predicate. Critically, if it is the *first* stage, MongoDB can use a collection index to jump straight to matching documents rather than scanning. The moment you let any other stage run before `$match`, you forfeit that index access for the filter.

**`$project`** — Reshapes each document: include fields (`fieldName: 1`), exclude fields (`fieldName: 0`), compute new fields with expressions, rename fields. Think of it as the SELECT clause in SQL, though far more powerful.

**`$group`** — Collapses many documents into one document per unique group key. The `_id` field of each output document holds the group key expression; accumulator operators (`$sum`, `$avg`, `$min`, `$max`, `$push`, `$addToSet`, `$count`) compute derived fields from all documents that share that key.

**`$sort`** — Orders the stream by one or more fields. When placed immediately after a `$match` or `$group` whose key matches an index, MongoDB can sometimes satisfy the sort without an explicit sort pass (the "index sort" optimization). Placed late in the pipeline, it sorts already-reduced output cheaply.

**`$limit` / `$skip`** — `$limit` keeps only the first N documents; `$skip` discards the first N. Combining `$sort` + `$limit` is the standard "top-N" pattern, and MongoDB has a special optimization that pushes this pair together for efficiency.

**`$unwind`** — Deconstructs an array field, emitting one output document per array element. If an order document has a `lineItems: [A, B, C]` array, `$unwind: "$lineItems"` produces three documents, one for each item. This lets you then `$group` by individual items. Be careful: documents with missing or empty arrays are dropped by default (use `preserveNullAndEmptyArrays: true` to keep them).

**`$lookup`** — The join stage. It reaches into a second collection and attaches matching documents as a new array field. The basic form is:

```javascript
{
  $lookup: {
    from: "products",          // the collection to join
    localField: "productId",   // field in the incoming document
    foreignField: "_id",       // field in the foreign collection
    as: "productDetails"       // name of the output array field
  }
}
```

`$lookup` supports correlated sub-pipelines (the `let` + `pipeline` form) for more complex join conditions, including multi-field matches or filtered joins. The joined result is always an array; use `$unwind` after `$lookup` if you expect exactly one match and want to flatten it.

**`$addFields`** — Adds or overwrites fields on each document without projecting away everything else. Useful for computing derived values mid-pipeline without rebuilding the entire shape.

**`$facet`** — Runs multiple sub-pipelines in parallel on the *same* input documents, returning all their results in a single response document. Classic use: simultaneous faceted search counts (by category, by price range, by rating) from one pass over the data.

**`$count`** — Emits a single document `{ <fieldName>: <total_document_count> }`. Equivalent to `$group` with `_id: null` and `$sum: 1`, but more readable.

**`$replaceRoot` / `$replaceWith`** — Promotes a nested sub-document to become the new top-level document. Often used after `$lookup` to flatten the joined shape.

### Accumulators in `$group`

| Accumulator | What it does |
|---|---|
| `$sum` | Totals a numeric field (or counts with `$sum: 1`) |
| `$avg` | Arithmetic mean |
| `$min` / `$max` | Minimum / maximum value |
| `$push` | Collects all values into an array (preserves duplicates) |
| `$addToSet` | Collects distinct values into an array |
| `$first` / `$last` | First / last value in group (order-dependent; pair with `$sort` first) |

### Why `$match` must come first — the index story

MongoDB's query planner inspects only the **first** stage of a pipeline when deciding whether to use an index. If stage one is `$match`, the planner can map the filter onto an available index and deliver a targeted subset of documents to stage two. If stage one is `$project` or `$addFields`, the planner must scan every document in the collection before the filter even runs.

This is not a minor optimization. On a ten-million-document collection, the difference between an indexed `$match` and a collection scan is often the difference between 2ms and 30 seconds.

The same logic applies to `$sort` placed immediately after `$match` with a matching compound index: the planner may be able to return documents in index order and skip the explicit sort pass entirely.

### `$lookup` costs

`$lookup` is powerful, but it executes a query against the foreign collection for *every* document that passes through the stage. If 10,000 documents reach `$lookup`, MongoDB runs 10,000 sub-queries against the `from` collection. With a proper index on the `foreignField`, each sub-query is fast; without one, each is a collection scan, and the cost multiplies catastrophically.

Rule: **always have an index on the `foreignField` before you `$lookup`**.

`$lookup` also does not cross shard boundaries efficiently in all configurations — on sharded clusters the `from` collection generally needs to be either unsharded or on the same shard. Verify current sharding + `$lookup` behavior in the official docs before designing around it in production.

---

## The workflow (copy this)

We will build a revenue report: total revenue per product category, ranked highest-to-lowest, with each category enriched by its display name from a `categories` collection. The `orders` collection has documents shaped like this:

```javascript
// orders
{
  _id: ObjectId("..."),
  customerId: ObjectId("..."),
  status: "completed",
  placedAt: ISODate("2024-03-15T10:22:00Z"),
  lineItems: [
    { categoryId: "electronics", sku: "TV-55", qty: 2, unitPrice: 499.99 },
    { categoryId: "cables",      sku: "HDMI-6", qty: 3, unitPrice: 12.99 }
  ]
}
```

The `categories` collection:

```javascript
// categories
{ _id: "electronics", displayName: "Electronics & Appliances", featured: true }
{ _id: "cables",      displayName: "Cables & Accessories",     featured: false }
```

**Step 1 — Set up indexes before you start.**

```javascript
// Index that $match will use (status + date range)
db.orders.createIndex({ status: 1, placedAt: 1 })

// Index that $lookup will use on the foreign side
db.categories.createIndex({ _id: 1 })  // already exists as the PK; shown for clarity
```

**Step 2 — Filter early: only completed orders in your window.**

```javascript
db.orders.aggregate([
  {
    $match: {
      status: "completed",
      placedAt: {
        $gte: ISODate("2024-01-01T00:00:00Z"),
        $lt:  ISODate("2025-01-01T00:00:00Z")
      }
    }
  }
  // ... stages follow
])
```

Run the pipeline to just this stage first. Check the document count. Confirm the index is hit by running `db.orders.explain("executionStats").aggregate([...])` and verifying `IXSCAN` in the winning plan.

**Step 3 — Unwind line items so you can group by category.**

```javascript
  { $unwind: "$lineItems" }
```

Each order with two line items now becomes two documents, one per line item. The rest of the order fields are duplicated on each.

**Step 4 — Group by category, summing revenue.**

```javascript
  {
    $group: {
      _id: "$lineItems.categoryId",
      totalRevenue: {
        $sum: { $multiply: ["$lineItems.qty", "$lineItems.unitPrice"] }
      },
      orderCount: { $sum: 1 },
      unitsSold: { $sum: "$lineItems.qty" }
    }
  }
```

After this stage, you have one document per category, containing the aggregated numbers you need. The raw order documents are gone; only group summaries remain.

**Step 5 — Sort by revenue descending.**

```javascript
  { $sort: { totalRevenue: -1 } }
```

**Step 6 — Limit to the top 10 categories.**

```javascript
  { $limit: 10 }
```

Put `$limit` after `$sort`, not before. You want the *top* 10, which requires knowing the order first.

**Step 7 — Enrich with category display names via `$lookup`.**

```javascript
  {
    $lookup: {
      from: "categories",
      localField: "_id",
      foreignField: "_id",
      as: "categoryInfo"
    }
  }
```

`$lookup` runs only 10 sub-queries now (one per surviving document), not millions. This is the payoff of filtering and limiting before joining.

**Step 8 — Flatten the joined array and clean up the shape.**

```javascript
  { $unwind: "$categoryInfo" },
  {
    $project: {
      _id: 0,
      category:     "$categoryInfo.displayName",
      totalRevenue: { $round: ["$totalRevenue", 2] },
      orderCount:   1,
      unitsSold:    1
    }
  }
```

**Verify the final result** looks like:

```javascript
[
  { category: "Electronics & Appliances", totalRevenue: 284930.42, orderCount: 1820, unitsSold: 3041 },
  { category: "Cables & Accessories",     totalRevenue: 41200.17,  orderCount: 3110, unitsSold: 9887 },
  // ...
]
```

---

## Produce the artifact

Here is the full pipeline assembled, with all stages in order. Copy it, fill in your own collection name and date range, and run it.

```javascript
db.orders.aggregate([
  // Stage 1 — Filter first so the index applies
  {
    $match: {
      status: "completed",
      placedAt: {
        $gte: ISODate("2024-01-01T00:00:00Z"),
        $lt:  ISODate("2025-01-01T00:00:00Z")
      }
    }
  },

  // Stage 2 — Explode line items: one doc per line
  { $unwind: "$lineItems" },

  // Stage 3 — Group by category, compute revenue
  {
    $group: {
      _id: "$lineItems.categoryId",
      totalRevenue: {
        $sum: { $multiply: ["$lineItems.qty", "$lineItems.unitPrice"] }
      },
      orderCount: { $sum: 1 },
      unitsSold:  { $sum: "$lineItems.qty" }
    }
  },

  // Stage 4 — Rank highest revenue first
  { $sort: { totalRevenue: -1 } },

  // Stage 5 — Keep only top 10
  { $limit: 10 },

  // Stage 6 — Join category display names (only 10 sub-queries now)
  {
    $lookup: {
      from: "categories",
      localField: "_id",
      foreignField: "_id",
      as: "categoryInfo"
    }
  },

  // Stage 7 — Flatten the joined array
  { $unwind: { path: "$categoryInfo", preserveNullAndEmptyArrays: true } },

  // Stage 8 — Final shape: clean, rounded, presentation-ready
  {
    $project: {
      _id: 0,
      category:     { $ifNull: ["$categoryInfo.displayName", "$_id"] },
      totalRevenue: { $round: ["$totalRevenue", 2] },
      orderCount:   1,
      unitsSold:    1
    }
  }
])
```

**Explain plan sanity check** — run this before trusting any pipeline in production:

```javascript
db.orders.explain("executionStats").aggregate([
  { $match: { status: "completed", placedAt: { $gte: ISODate("2024-01-01"), $lt: ISODate("2025-01-01") } } },
  { $unwind: "$lineItems" },
  { $group: { _id: "$lineItems.categoryId", totalRevenue: { $sum: { $multiply: ["$lineItems.qty", "$lineItems.unitPrice"] } } } },
  { $sort: { totalRevenue: -1 } },
  { $limit: 10 }
])
```

Look for:
- `"stage": "IXSCAN"` (not `COLLSCAN`) in the winning plan for the `$match` stage.
- `nReturned` much smaller than `totalDocsExamined` at the scan level — this confirms the filter is selective.
- No `SORT` stage for stages that could be index-sorted (when applicable).

---

## Pitfalls

### Putting `$match` anywhere but first

**Mistake:**
```javascript
db.orders.aggregate([
  { $unwind: "$lineItems" },
  { $match: { status: "completed" } }  // too late — full scan happened
])
```

**Fix:** Move `$match` to stage 1. If you need to filter on a field that only exists after an `$unwind` or `$addFields`, add a *second* `$match` for that filter late in the pipeline — but still keep any pre-existing filter conditions in a first-stage `$match` so indexes apply to them.

---

### Forgetting to index the `$lookup` foreign field

**Mistake:** Running `$lookup` against a collection with no index on `foreignField`. Each lookup sub-query becomes a collection scan.

**Fix:** Before deploying any pipeline with `$lookup`, run `db.foreignCollection.getIndexes()` and confirm an index covers `foreignField`. If not, add one:

```javascript
db.categories.createIndex({ _id: 1 })
```

---

### Running `$lookup` before `$limit`

**Mistake:**
```javascript
// Wrong: lookups 1M documents, then limits to 10
[
  { $match: { ... } },
  { $lookup: { from: "categories", ... } },   // 1,000,000 sub-queries
  { $sort: { totalRevenue: -1 } },
  { $limit: 10 }
]
```

**Fix:** Always `$group`, `$sort`, and `$limit` down to your final working set *before* `$lookup` so the join touches only what you actually need.

---

### `$unwind` silently dropping documents

**Mistake:** An order document with `lineItems: []` (empty array) is dropped entirely by `{ $unwind: "$lineItems" }`. You may never notice — your total counts just silently shrink.

**Fix:** When empty arrays should be preserved, use:

```javascript
{ $unwind: { path: "$lineItems", preserveNullAndEmptyArrays: true } }
```

---

### Using `$project` to exclude fields early when you still need them

**Mistake:** Adding an aggressive `$project: { sensitiveField: 0 }` as stage 2, then trying to filter on `sensitiveField` in a later `$match`.

**Fix:** Either move the `$match` before the `$project`, or keep the field available until you no longer need it. Remember that `$project` is permanent for that document's journey through the pipeline.

---

### Grouping on a floating-point accumulation and getting precision drift

**Mistake:** Summing prices stored as `float64` across millions of documents produces values like `284930.4200000003` due to floating-point arithmetic.

**Fix:** Store monetary values as integers (cents) rather than decimals, or use MongoDB's `Decimal128` type, then apply `$round` in the final `$project` for display.

---

### Assuming pipeline output fits in memory by default

For large intermediate sets, MongoDB spills to disk if memory limits are exceeded — but only if `allowDiskUse: true` is passed. Without it, the pipeline errors when it hits the in-memory limit. For analytical pipelines over large collections:

```javascript
db.orders.aggregate([...], { allowDiskUse: true })
```

Check current documentation for the exact memory threshold, as it has changed across versions.

---

### Expecting `$group` output order to be deterministic

**Mistake:** Relying on the order of documents out of `$group` without an explicit `$sort`.

**Fix:** Always follow `$group` with `$sort` when order matters. `$group` does not guarantee any particular output order.

---

## Terms used

**Pipeline** — An ordered array of stage objects passed to `aggregate()`. Documents flow through stages left to right, each stage transforming the stream produced by the previous one.

**Stage** — A single transformation step in an aggregation pipeline, expressed as `{ $stageName: <config> }`. Each stage receives a stream of documents and emits a stream.

**`$match`** — The filter stage. Accepts the same query syntax as `find()`. Placed first, it allows the planner to use collection indexes.

**`$project`** — The field-shaping stage. Includes, excludes, renames, or computes fields on each document passing through.

**`$group`** — The aggregation stage. Collapses the stream into one document per unique `_id` expression, computing accumulator fields from all grouped documents.

**`$unwind`** — Deconstructs an array field, emitting one output document per array element.

**`$lookup`** — The join stage. Reaches into a foreign collection and attaches matching documents as an array field on each passing document.

**`$sort`** — Orders the document stream by one or more fields.

**`$limit` / `$skip`** — Controls how many documents pass through. `$limit` keeps the first N; `$skip` discards the first N.

**`$addFields`** — Adds or overwrites fields without reshaping the rest of the document (a non-destructive alternative to `$project`).

**`$facet`** — Runs multiple sub-pipelines in parallel on the same input, returning all results in a single document. Used for multi-dimensional faceted analytics.

**Accumulator** — An operator used inside `$group` to compute an aggregated value from all documents sharing a group key. Examples: `$sum`, `$avg`, `$push`, `$addToSet`, `$min`, `$max`.

**`allowDiskUse`** — An option passed to `aggregate()` that permits intermediate pipeline results to spill to disk when they exceed in-memory limits.

**`explain("executionStats")`** — A method that wraps a query or pipeline and returns diagnostic information about how MongoDB executed it, including whether indexes were used and how many documents were scanned versus returned.

**IXSCAN** — Short for "index scan" — the label in an explain plan indicating MongoDB traversed an index rather than scanning every document (COLLSCAN).

---

## Going deeper

You have now built the mental model and the muscle memory for aggregation pipelines: stages flow left to right, `$match` goes first to engage indexes, `$lookup` belongs after you've reduced your working set, and `$group` collapses many documents into summary rows using accumulators.

**What to study next:**

- **Aggregation expressions** — Every field in `$project`, `$addFields`, and `$group` can contain a rich expression language (`$cond`, `$switch`, `$dateToString`, `$arrayElemAt`, `$filter`, string operators, etc.). The MongoDB aggregation expression reference is long; skim it once so you know what's available.

- **`$facet` for dashboards** — A single aggregation request can return category counts, price-range histograms, and a top-10 list simultaneously. This is the pattern behind faceted search UIs.

- **Atlas Search `$search` stage** — If you need full-text relevance ranking inside a pipeline, the `$search` stage (Atlas-only) slots in before `$match` and returns relevance-scored documents that subsequent stages can filter and group.

- **Change streams + aggregation** — You can attach a filter pipeline to a change stream so your listener only receives events that match specific aggregation criteria.

- **Performance tuning: `$merge` and `$out`** — For scheduled reports over large collections, `$out` and `$merge` write pipeline results into a separate collection, turning a slow analytical query into a fast read against a precomputed summary.

**Bridge to rung 7:** So far, every technique assumes a single MongoDB node. The next rung — Replica Sets, Read/Write Concerns, and Consistency — explains what happens when your database is actually three (or more) nodes and you have to decide how much consistency you're willing to trade for latency. The aggregation pipeline keeps working exactly as described, but where it runs and how durable its inputs are become questions you'll need to answer consciously.
