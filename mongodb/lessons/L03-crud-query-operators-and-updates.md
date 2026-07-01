# Query Operators and Updating Documents

> **The operator vocabulary**: Express any question and any surgical mutation without rewriting the whole document.

**Tier:** Novice  ·  **Lesson handle:** Write update statements that surgically modify nested fields and array elements with `$set`/`$push`/`$pull`, perform an upsert, and demonstrate the difference between replacing a document and updating individual fields.

---

## Intuition

Imagine you have a physical filing cabinet — thousands of folders, each holding a customer record. In L02 you learned to pull out folders by looking at the label. Now you need two new superpowers.

**Superpowers one: finding folders with precision.** You don't want "all customers named Alice." You want customers whose annual spend is *between* $1 000 and $5 000, who live in *either* New York *or* Chicago, and who have *at least one* item tagged "premium" in their orders array. You need a vocabulary of filter words — not just equality, but comparisons, logical combinations, and array-awareness.

**Superpowers two: editing a single line on a form without retyping the whole thing.** In a paper world you'd erase just the phone number and write the new one, not photocopy the entire folder and hand-write everything again. In MongoDB, an *update operator* is that eraser-and-pen: you say "on this document, change *only* the `phone` field." Without update operators you'd be forced to swap out the entire document — risky, verbose, and full of race conditions.

Both superpowers share the same grammar: a *filter* to select which documents to act on, followed by a *payload* that says what to do. Once that shape is in your fingers, every query and mutation in MongoDB becomes a variation on the same theme.

---

## What's Actually Happening

### The filter document is a query expression tree

Every filter you pass to `find`, `updateOne`, `deleteMany`, or any other collection method is a *query expression* — a BSON document that MongoDB's query planner walks as a tree. At the leaves are field conditions; at the branches are logical operators that combine them.

```
{
  $and: [
    { price: { $gt: 10 } },
    { $or: [ { category: "electronics" }, { category: "appliances" } ] }
  ]
}
```

MongoDB evaluates this tree against every document in scope (or every index entry, when an index is available — more on that in L05). A document passes the filter only if the entire tree evaluates to `true`.

**Implicit `$and`.** When you write multiple fields at the top level of a filter, MongoDB treats them as an implicit `$and`. The two expressions below are identical:

```js
// Explicit
{ $and: [{ status: "active" }, { age: { $gte: 18 } }] }

// Implicit (preferred — shorter and more readable)
{ status: "active", age: { $gte: 18 } }
```

Use explicit `$and` only when you need two conditions on the *same field* — for example a range check: `{ $and: [{ score: { $gt: 0 } }, { score: { $lt: 100 } }] }`. (A single field can only appear once as a top-level key, so the implicit shorthand won't work there.)

### Comparison operators

| Operator | Meaning |
|----------|---------|
| `$eq` | equal (rarely written explicitly — bare value implies `$eq`) |
| `$ne` | not equal |
| `$gt` | greater than |
| `$gte` | greater than or equal |
| `$lt` | less than |
| `$lte` | less than or equal |
| `$in` | value is in an array of candidates |
| `$nin` | value is *not* in an array of candidates |

`$in` against an *array field* behaves naturally: if the document's field is an array, MongoDB checks whether *any element* of that array matches any value in the `$in` list.

### Logical operators

| Operator | Shape |
|----------|-------|
| `$and` | `{ $and: [ <expr>, <expr>, ... ] }` |
| `$or` | `{ $or: [ <expr>, <expr>, ... ] }` |
| `$not` | `{ field: { $not: { <operator-expr> } } }` — negates a single field condition |
| `$nor` | `{ $nor: [ <expr>, <expr>, ... ] }` — true when *none* match |

`$not` wraps an operator expression on a single field, not a full query document. To negate multiple conditions use `$nor` or De Morgan's laws with `$and`/`$or`.

### Element operators

| Operator | Purpose |
|----------|---------|
| `$exists` | match documents where the field exists (or does not exist) |
| `$type` | match documents where the field is of a specific BSON type |

These are crucial in a schema-less world. Because MongoDB enforces no schema, one document might have a `discount` field and another might not. `$exists: false` finds the ones that are missing it.

```js
// Documents missing the discount field entirely
{ discount: { $exists: false } }

// Documents where quantity is stored as a string (a data quality problem)
{ quantity: { $type: "string" } }
```

### Array operators

`$elemMatch` and `$all` solve different array problems.

**`$all`** — the document's array must contain *all* of the listed values (in any order):

```js
// Products tagged with both "organic" and "gluten-free"
{ tags: { $all: ["organic", "gluten-free"] } }
```

**`$elemMatch`** — at least one element of the array must satisfy *all* of the sub-conditions *simultaneously*. This matters when array elements are subdocuments:

```js
// An order that contains at least one line item with qty > 5 AND price < 20
{
  lineItems: {
    $elemMatch: { qty: { $gt: 5 }, price: { $lt: 20 } }
  }
}
```

Without `$elemMatch`, writing `{ "lineItems.qty": { $gt: 5 }, "lineItems.price": { $lt: 20 } }` would match a document where *one* element has `qty > 5` and a *different* element has `price < 20` — probably not what you want.

### The update document is an operator bag

When you call `updateOne` or `updateMany` the second argument is **not** the replacement document — it is a bag of *update operators* each describing a targeted mutation. MongoDB applies those operators atomically to the stored document server-side; only the affected fields change.

```js
db.products.updateOne(
  { _id: productId },            // filter
  {
    $set:   { price: 29.99 },    // change price
    $inc:   { stock: -1 },       // decrement stock
    $push:  { tags: "sale" }     // append to array
  }
)
```

All three operators run in a single round-trip and a single atomic write.

### Key update operators

| Operator | Effect |
|----------|--------|
| `$set` | Set a field to a value (creates the field if it doesn't exist) |
| `$unset` | Remove a field from the document |
| `$inc` | Increment (or decrement) a numeric field by the given amount |
| `$mul` | Multiply a numeric field |
| `$rename` | Rename a field |
| `$push` | Append a value to an array |
| `$pop` | Remove the first (`-1`) or last (`1`) element of an array |
| `$pull` | Remove all elements from an array that match a condition |
| `$addToSet` | Append a value only if it does not already exist in the array |
| `$currentDate` | Set a field to the current date |

### replaceOne vs updateOne

`replaceOne` takes a *full replacement document* as its second argument — no update operators. MongoDB discards the entire existing document (except `_id`) and stores the new one. Use it when the shape of a document is being fundamentally restructured. Use `updateOne` (with operators) for any surgical mutation — it is safer and clearer.

```js
// replaceOne — the old document is gone, replaced wholesale
db.users.replaceOne(
  { _id: userId },
  { name: "Alice", email: "alice@example.com", createdAt: new Date() }
)

// updateOne — only email changes; everything else is untouched
db.users.updateOne(
  { _id: userId },
  { $set: { email: "alice@example.com" } }
)
```

If you accidentally pass a replacement document to `updateOne` without any `$` operators, MongoDB will throw an error (starting with version 4.2 in shell mode) or may silently replace the document in older drivers — always use operators.

### Upserts

An *upsert* is an `updateOne` or `updateMany` with `{ upsert: true }`. If the filter matches at least one document, the update runs normally. If the filter matches *nothing*, MongoDB creates a new document from the filter fields plus the update payload.

```js
db.pageViews.updateOne(
  { page: "/home" },
  { $inc: { views: 1 } },
  { upsert: true }
)
```

The first time this runs there is no `/home` document — MongoDB inserts `{ page: "/home", views: 1 }`. Every subsequent call increments `views`. This is a clean way to implement counters without a prior existence check.

### findAndModify / findOneAndUpdate

`findOneAndUpdate` (the modern shell alias for the older `findAndModify` command) atomically finds a document, applies an update, and returns *either the original or the updated document* in a single round-trip. This is essential when you need the document's value before or after the change without a race condition.

```js
const result = db.counters.findOneAndUpdate(
  { _id: "orderSeq" },
  { $inc: { seq: 1 } },
  { returnDocument: "after" }   // "before" returns pre-update document
)
// result.seq is the new sequence number, guaranteed unique
```

### Deleting documents

`deleteOne` removes the first matching document; `deleteMany` removes all matching documents. Both accept the same filter syntax as `find`.

```js
// Remove a single expired session
db.sessions.deleteOne({ token: expiredToken })

// Remove all sessions older than 30 days
db.sessions.deleteMany({ createdAt: { $lt: thirtyDaysAgo } })
```

There is no undo — deletions are permanent unless you have backups or oplog-based restore (see L07). Delete with a filter you have tested with `find` first.

---

## The Workflow (Copy This)

Work through this in order against the `store` database. If you don't have sample data, the "Produce the Artifact" section below has an insert block to run first.

### Step 0 — Insert seed data

```js
use store

db.products.insertMany([
  {
    name: "Trail Boot",
    category: "footwear",
    price: 149.99,
    stock: 42,
    tags: ["outdoor", "waterproof"],
    ratings: [
      { user: "u1", score: 4, verified: true },
      { user: "u2", score: 5, verified: true }
    ],
    specs: { weight_kg: 0.9, color: "brown" }
  },
  {
    name: "Camp Stove",
    category: "cooking",
    price: 89.50,
    stock: 15,
    tags: ["outdoor", "lightweight"],
    ratings: [
      { user: "u3", score: 3, verified: false },
      { user: "u4", score: 4, verified: true }
    ],
    specs: { weight_kg: 0.4, fuel: "propane" }
  },
  {
    name: "Insulated Mug",
    category: "cooking",
    price: 24.00,
    stock: 120,
    tags: ["kitchen", "eco-friendly"],
    ratings: [
      { user: "u5", score: 5, verified: true }
    ],
    specs: { capacity_ml: 500, color: "green" }
  },
  {
    name: "Trekking Poles",
    category: "footwear",
    price: 59.99,
    stock: 0,
    tags: ["outdoor", "aluminum"],
    ratings: [],
    specs: { weight_kg: 0.5, adjustable: true }
  }
])
```

### Step 1 — Practice comparison operators

```js
// Products priced between $50 and $100 (inclusive)
db.products.find({ price: { $gte: 50, $lte: 100 } })

// Products that are NOT in the "cooking" category
db.products.find({ category: { $ne: "cooking" } })

// Products whose category is footwear OR that are priced under $30
db.products.find({
  $or: [
    { category: "footwear" },
    { price: { $lt: 30 } }
  ]
})

// Products with price in a specific set
db.products.find({ price: { $in: [24.00, 59.99] } })
```

Look at the returned documents. Verify the results by hand — does every returned document satisfy the condition?

### Step 2 — Element and array operators

```js
// Products that have a "fuel" field in their specs subdocument
db.products.find({ "specs.fuel": { $exists: true } })

// Products tagged with both "outdoor" and "lightweight"
db.products.find({ tags: { $all: ["outdoor", "lightweight"] } })

// Products with at least one verified rating of 4 or higher
// (both conditions must be true on the SAME rating subdocument)
db.products.find({
  ratings: { $elemMatch: { score: { $gte: 4 }, verified: true } }
})
```

Now try breaking the last query: replace `$elemMatch` with two separate dot-notation conditions and insert a document where different elements satisfy each condition separately. Observe the false positive.

### Step 3 — Surgical field updates with $set and $unset

```js
// Raise the price of Trail Boot to 159.99 and update a nested field
db.products.updateOne(
  { name: "Trail Boot" },
  {
    $set: {
      price: 159.99,
      "specs.color": "black",      // dot notation reaches nested field
      updatedAt: new Date()
    }
  }
)

// Confirm the change
db.products.findOne({ name: "Trail Boot" }, { price: 1, specs: 1, updatedAt: 1 })

// Remove the "fuel" field from Camp Stove's specs
db.products.updateOne(
  { name: "Camp Stove" },
  { $unset: { "specs.fuel": "" } }   // the value doesn't matter, "" is conventional
)
```

### Step 4 — Numeric mutations with $inc

```js
// Simulate a purchase: decrement stock by 3
db.products.updateOne(
  { name: "Insulated Mug" },
  { $inc: { stock: -3 } }
)

// Confirm stock went from 120 to 117
db.products.findOne({ name: "Insulated Mug" }, { stock: 1 })
```

### Step 5 — Array mutations with $push, $pull, $addToSet

```js
// Add a new tag to Trail Boot
db.products.updateOne(
  { name: "Trail Boot" },
  { $push: { tags: "sale" } }
)

// Add a new rating subdocument
db.products.updateOne(
  { name: "Trail Boot" },
  {
    $push: {
      ratings: { user: "u6", score: 5, verified: true }
    }
  }
)

// Remove "waterproof" from Trail Boot's tags
db.products.updateOne(
  { name: "Trail Boot" },
  { $pull: { tags: "waterproof" } }
)

// $pull can use a condition too: remove all unverified ratings
db.products.updateOne(
  { name: "Camp Stove" },
  { $pull: { ratings: { verified: false } } }
)

// $addToSet: add "eco-friendly" only if not already present
db.products.updateOne(
  { name: "Trail Boot" },
  { $addToSet: { tags: "eco-friendly" } }
)
// Run it again — tags length stays the same
db.products.updateOne(
  { name: "Trail Boot" },
  { $addToSet: { tags: "eco-friendly" } }
)
```

After each mutation run a `findOne` to verify the array changed as expected.

### Step 6 — Upsert

```js
// Update the view count for "/products/trail-boot"; create if missing
db.pageViews.updateOne(
  { slug: "trail-boot" },
  {
    $inc: { views: 1 },
    $setOnInsert: { firstSeen: new Date() }  // only written on insert, not on update
  },
  { upsert: true }
)

// Run it twice more, then inspect
db.pageViews.findOne({ slug: "trail-boot" })
// Expected: views = 3, firstSeen set only once
```

`$setOnInsert` is a handy companion to upsert — it writes fields only when the upsert creates a new document, not when it updates an existing one.

### Step 7 — replaceOne vs updateOne comparison

```js
// Save the original Trekking Poles document
const original = db.products.findOne({ name: "Trekking Poles" })

// replaceOne: the document is fully replaced (only _id survives)
db.products.replaceOne(
  { name: "Trekking Poles" },
  { name: "Trekking Poles Pro", price: 79.99, stock: 10 }
)

// Inspect — notice: tags, ratings, specs, category are all GONE
db.products.findOne({ name: "Trekking Poles Pro" })

// Contrast: restore with updateOne to add back individual fields
db.products.updateOne(
  { name: "Trekking Poles Pro" },
  {
    $set: {
      category:  original.category,
      tags:      original.tags,
      ratings:   original.ratings,
      specs:     original.specs
    }
  }
)
```

The experiment makes the risk of `replaceOne` visceral: any field not in the replacement payload is silently deleted.

### Step 8 — deleteOne and deleteMany

```js
// Delete a specific product
db.products.deleteOne({ name: "Insulated Mug" })

// Delete all out-of-stock products
db.products.deleteMany({ stock: { $lte: 0 } })

// Verify
db.products.countDocuments()
```

**Before running `deleteMany` in production, always run the equivalent `find` first** to confirm the filter selects exactly what you intend.

### Step 9 — findOneAndUpdate for atomic read-modify

```js
// Atomically grab the next order sequence number
db.counters.insertOne({ _id: "orderSeq", seq: 1000 })

const counter = db.counters.findOneAndUpdate(
  { _id: "orderSeq" },
  { $inc: { seq: 1 } },
  { returnDocument: "after" }
)

print("Next order ID:", counter.seq)  // 1001
```

Run this in two parallel shell sessions simultaneously. Each call will return a different, non-overlapping value — that is the atomicity guarantee.

---

## Produce the Artifact

Here is the skeleton to fill in. Replace every `/* TODO */` with a real operator expression, run it, and verify the result matches the comment.

```js
// ── ARTIFACT: crud-operators-practice.js ──────────────────────────────────────
use store

// 1. QUERY: Find all products with price > 100 that have the tag "outdoor"
db.products.find(/* TODO */)
// Expected: Trail Boot (and any others you seeded)

// 2. QUERY: Find products where specs has a "color" field AND color is not "brown"
db.products.find(/* TODO */)

// 3. QUERY: Find products with at least one rating where score == 5 AND verified == true,
//           using $elemMatch
db.products.find(/* TODO */)

// 4. UPDATE: For the "Camp Stove", use a single updateOne to:
//   a. Set price to 94.99
//   b. Increment stock by 5
//   c. Add tag "camping" (only if not already present)
//   d. Set updatedAt to the current date
db.products.updateOne(
  { name: "Camp Stove" },
  /* TODO */
)

// 5. UPDATE: Remove all ratings with score < 4 from ALL products (updateMany)
db.products.updateMany(
  {},
  /* TODO */
)

// 6. UPSERT: The user "u99" has viewed "/gear/mug". Increment their view count.
//            On first insert, also record firstSeen. Use upsert.
db.userViews.updateOne(
  /* TODO filter */,
  /* TODO update */,
  { upsert: true }
)

// 7. REPLACE vs UPDATE demonstration:
//   a. replaceOne "Insulated Mug" with { name: "Insulated Mug v2", price: 27.00 }
//   b. Show that category, tags, specs, ratings are now missing
//   c. Use updateOne $set to restore them from a saved copy
/* TODO */

// 8. DELETE: Remove all products from category "cooking" where stock is 0
db.products.deleteMany(/* TODO */)

// 9. findOneAndUpdate: Atomically decrement Trail Boot's stock by 1 and
//    return the POST-update document.
const updated = db.products.findOneAndUpdate(
  /* TODO filter */,
  /* TODO update */,
  /* TODO options */
)
print("Remaining stock:", updated.stock)
```

Work through each TODO without looking back at the workflow. When you get stuck, reread the relevant section — don't just copy. The goal is operator fluency, not copying.

---

## Pitfalls

### 1. Forgetting `$` operators in updateOne — the silent replace

**Symptom:** You call `updateOne` and the document is suddenly missing most of its fields.

**Cause:** You passed a plain document as the second argument instead of an operator document:

```js
// WRONG — this is a replacement, not an update
db.products.updateOne(
  { name: "Trail Boot" },
  { price: 199.99 }          // no $ operator
)
```

Modern MongoDB drivers and shells will reject this or warn, but older versions silently replace the document. Always prefix mutations with `$set`, `$inc`, or another operator.

**Fix:** Add `$set`:

```js
db.products.updateOne(
  { name: "Trail Boot" },
  { $set: { price: 199.99 } }
)
```

---

### 2. Multi-key array conditions without $elemMatch

**Symptom:** Your query returns documents you didn't expect.

**Cause:** Two conditions on the same array field without `$elemMatch` are satisfied by *different* elements:

```js
// Matches a doc where one rating has score >= 5 AND a DIFFERENT rating has verified: false
db.products.find({
  "ratings.score": { $gte: 5 },
  "ratings.verified": false
})
```

**Fix:** Use `$elemMatch` whenever both conditions must be true of the *same* element:

```js
db.products.find({
  ratings: { $elemMatch: { score: { $gte: 5 }, verified: false } }
})
```

---

### 3. $pull removes too much (or too little) because the condition is off

**Symptom:** `$pull` removes nothing, or removes documents you didn't intend.

**Cause:** The condition passed to `$pull` is a full query expression for each *element*. It's easy to mix up the target:

```js
// WRONG: tries to match elements equal to the object { verified: false }
db.products.updateOne(
  { name: "Camp Stove" },
  { $pull: { ratings: { $elemMatch: { verified: false } } } }  // $elemMatch inside $pull is wrong
)

// CORRECT: the condition is the element match directly
db.products.updateOne(
  { name: "Camp Stove" },
  { $pull: { ratings: { verified: false } } }
)
```

**Fix:** The value of `$pull` is a condition applied to each *element* directly. Don't nest `$elemMatch` inside it.

---

### 4. Upsert creates a duplicate instead of updating

**Symptom:** After several upserts you have multiple documents with the same logical key.

**Cause:** The filter field has different types or casing across calls (`"slug"` vs `"Slug"`, or `42` vs `"42"`). MongoDB doesn't find the existing document, so it inserts a new one each time.

**Fix:** Ensure the filter field is consistently typed and cased. Add a unique index on the filter field so MongoDB enforces uniqueness at the storage layer:

```js
db.pageViews.createIndex({ slug: 1 }, { unique: true })
```

The upsert will then throw on a duplicate instead of silently inserting.

---

### 5. deleteMany with an empty filter deletes the entire collection

```js
// This deletes EVERYTHING
db.products.deleteMany({})
```

**Fix:** Always verify your filter with a `countDocuments` or `find` before running `deleteMany`. If you genuinely want to empty a collection, `drop()` is faster and clearer in intent.

---

### 6. replaceOne wipes fields you forgot to include

**Symptom:** The document is missing fields after a `replaceOne`.

**Cause:** Any field not in the replacement document is deleted.

**Fix:** Use `updateOne` with `$set` for field-level changes. Reserve `replaceOne` for cases where you have the full, current document in memory and want to rewrite it entirely — even then, pull the current document first to avoid stale data.

---

### 7. $set on a deeply nested path creates intermediate objects if they don't exist

`$set: { "address.city": "Denver" }` will create the `address` subdocument if it doesn't exist, and set `city` inside it. This is usually what you want — but if `address` exists as a different type (e.g. a string), the update will fail. Query for the document structure before setting deeply nested paths in heterogeneous data.

---

## Terms Used

**Query expression** — A BSON document passed as a filter that MongoDB evaluates against each document (or index entry) to decide whether it matches.

**Implicit `$and`** — When multiple fields appear at the top level of a filter, MongoDB treats them as a conjunction without you needing to write `$and` explicitly.

**`$in` / `$nin`** — Comparison operators that test whether a field value is (or is not) a member of a given array of candidates.

**`$exists`** — An element operator that matches documents where a field is present (`true`) or absent (`false`).

**`$type`** — An element operator that matches documents where a field holds a specific BSON type (string, number, array, etc.).

**`$elemMatch`** — An array operator that requires all sub-conditions to be satisfied by the *same* array element; prevents false positives from cross-element matching.

**`$all`** — An array operator that requires the document's array to contain every value in the given list.

**Update operator** — A `$`-prefixed keyword in the update document that describes a targeted mutation (`$set`, `$inc`, `$push`, etc.).

**`$set`** — Sets one or more fields to new values; creates fields that don't exist.

**`$unset`** — Removes a field from a document entirely.

**`$inc`** — Increments (or decrements) a numeric field by a given amount atomically.

**`$push`** — Appends a value (or subdocument) to an array field.

**`$pull`** — Removes all elements from an array that match a given condition.

**`$addToSet`** — Appends a value to an array only if it is not already present, keeping the array behave like a set.

**`$setOnInsert`** — Sets fields only when an upsert creates a *new* document; does nothing on an update of an existing document.

**Upsert** — An `updateOne`/`updateMany` with `{ upsert: true }`: updates if a match is found, inserts if no match is found.

**`replaceOne`** — Replaces the entire stored document (except `_id`) with a new document; all fields not in the replacement are deleted.

**`findOneAndUpdate`** — Atomically finds a document, applies an update, and returns either the pre-update or post-update document in a single operation.

**`$currentDate`** — Sets a field to the current server date or timestamp.

---

## Going Deeper

You now have a complete CRUD vocabulary: you can express any read with filters and operators, and you can mutate any field or array element surgically. The natural next question is *design*: given what you now know about how queries are written, how should you structure the documents in the first place?

**Study next:** L04 — *Schema Design: Embedding vs Referencing.* The operators you just learned make certain query patterns cheap and others expensive. L04 shows you how to design your documents around those access patterns — embedding related data when you query it together, and referencing when cardinality or update independence demands it. The operator vocabulary from this lesson is the lens through which schema trade-offs become concrete: "if I embed this, one `$elemMatch` query fetches everything; if I reference it, I need two round-trips." That connection is the conceptual heart of MongoDB.
