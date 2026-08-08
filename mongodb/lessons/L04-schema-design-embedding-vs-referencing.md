# Schema Design: Embedding vs Referencing
> **Design for access, not for purity**: MongoDB schema is shaped by how you read data, not by normalization rules.

**Tier:** Novice  ·  **Lesson handle:** Take a domain (a blog or order system), produce two schema designs — one embedded, one referenced — then justify which to use based on read/write patterns, cardinality, and document growth.

---

## Intuition

Imagine you're packing for a camping trip. You have two strategies.

**Strategy A — the day-pack:** You stuff everything you need for the day into one bag. Sunscreen, snacks, water, map. When you stop for lunch, everything you need is right there. One bag, one reach.

**Strategy B — the supply depot:** You keep sunscreen at the trailhead, snacks in a food locker, water at the river crossing, and the map in the ranger station. To have lunch you have to visit four locations.

MongoDB schema design is exactly this choice. **Embedding** is the day-pack: you put related data inside the same document so one read fetches everything. **Referencing** is the supply depot: you store related data in separate documents (often separate collections) and link them by `_id`, fetching them in separate operations.

Neither strategy is inherently better. The day-pack is terrible if your snacks weigh 50 kilograms — the bag gets too heavy to carry. The supply depot is terrible if you need sunscreen every two minutes. The right choice depends entirely on **what you actually do** with the data.

This is the conceptual reversal that trips up every developer coming from relational databases. In SQL, schema design starts with entities and normalization rules (1NF, 2NF, 3NF). You decompose until every fact lives in one place. Query patterns are an afterthought — that's what joins are for.

In MongoDB, you start with query patterns and work backwards to a schema. The question is never "where does this data *belong*?" — it's "how is this data *used*?"

---

## What's Actually Happening

### Documents are the unit of atomicity and retrieval

MongoDB guarantees atomic reads and writes at the document level — for free, with no extra configuration. When you read a document, you get the whole document in one network round-trip. When you write a document, the entire write is atomic.

This makes the document a powerful primitive. If all the data you need for a use case lives in one document, that use case is fast, consistent, and cheap. If the data is spread across multiple documents, you pay for each read separately, and you lose single-document atomicity across them.

### The 16 MB document size limit

MongoDB documents have a maximum size (check current docs for the precise figure, but it has historically been 16 MB). This is generous enough that you'll rarely hit it for normal business data, but it matters when you're deciding whether to embed an array that could grow indefinitely. An array with ten items? Fine. An array that accumulates one item per day, forever? That document will eventually breach the limit — or become so large that it degrades performance long before it hits the hard wall.

### Locality vs. flexibility

Embedding buys you **data locality**: all the bytes you need are in one place on disk and in memory. Referencing buys you **flexibility**: each entity can be updated, queried, or scaled independently. These two things are in tension, and the schema designer's job is to find the right point on that tradeoff curve for each relationship in the domain.

### The three relationship types

Every relationship in your domain falls into one of three categories:

- **One-to-one**: A user has one profile. One order has one shipping address.
- **One-to-many**: A blog post has many comments. An order has many line items.
- **Many-to-many**: A product belongs to many categories. A category contains many products.

The cardinality (how many is "many"?) and the growth trajectory (does it grow without bound?) are the two variables that most determine your embedding vs. referencing choice.

### Denormalization is a deliberate choice, not a mistake

In relational design, duplication is a smell. In MongoDB, duplication — storing the same fact in more than one document — is sometimes the right move. If you store a user's name inside every order they've placed, you avoid a round-trip to the users collection whenever you render an order. The cost is that if the user changes their name, you have to update it in every order. Whether that tradeoff is worth it depends on how often names change vs. how often orders are rendered.

Denormalization trades write complexity for read simplicity. It's a power tool: use it intentionally, with full awareness of the update burden you're accepting.

---

## The Workflow (copy this)

Use this procedure whenever you're designing a schema from scratch or reconsidering an existing one.

**1. Write down your top five access patterns.**

Don't model the data. Model the *queries*. Ask: What are the five most common things this system reads? What are the five most common things it writes? For each one, note:
- What fields are needed?
- How frequently does this happen (reads per second, writes per hour)?
- Does it need to be fast (user-facing) or can it be slow (background job)?

**2. Identify the relationships and their cardinality.**

For each pair of related entities, answer:
- One-to-one, one-to-few, one-to-many, or many-to-many?
- Does the "many" side grow without bound, or is it capped?
- Is the child data meaningful without its parent, or is it only queried in the context of the parent?

**3. Draft the embedded version.**

Put child data inside the parent document as nested objects or arrays. Ask: does this serve your access patterns? Does the document stay within a manageable size? Does the "many" side stay bounded?

**4. Draft the referenced version.**

Store parent and child in separate collections, linked by `_id`. Ask: how many round-trips does each access pattern require? Where do you need to handle consistency manually?

**5. Compare the two designs against each access pattern.**

For each access pattern, score each design on latency (how many reads?), write cost (how many documents touched per update?), and risk (document size growth, stale denormalized data).

**6. Pick the design that wins on the patterns that matter most.**

You'll often end up with a hybrid: some relationships embedded, others referenced. That's correct. Schema design is per-relationship, not per-collection.

---

## Produce the Artifact

We'll work through a **blog platform** domain. Entities: Authors, Posts, Comments, Tags.

### Step 1 — Write down the access patterns

| # | Pattern | Frequency | Latency requirement |
|---|---------|-----------|-------------------|
| AP-1 | Render a post page: post body + author name + all comments | Very high | Fast (user-facing) |
| AP-2 | List posts on homepage: title, author name, comment count, tags | Very high | Fast |
| AP-3 | Author profile page: author info + list of their posts | Medium | Fast |
| AP-4 | Add a comment to a post | Medium | Acceptable |
| AP-5 | Search posts by tag | Medium | Acceptable |
| AP-6 | Edit a post's body | Low | Acceptable |
| AP-7 | Change an author's display name | Very low | Slow is fine |

### Step 2 — Identify relationships

- **Author → Post**: one-to-many. An author writes many posts. Posts are meaningful independently (they get their own URL, own comment threads).
- **Post → Comment**: one-to-many. A post has many comments. Comments are only meaningful in the context of their post. Comments grow over time — a popular post could accumulate thousands.
- **Post → Tag**: many-to-many. A post has several tags; a tag applies to many posts.

---

### Design A — Fully Embedded

In this design, everything that "belongs to" a post lives inside the post document.

```js
// posts collection
{
  _id: ObjectId("post001"),
  title: "Getting Started with MongoDB",
  body: "MongoDB is a document database...",
  publishedAt: ISODate("2024-03-15"),
  tags: ["mongodb", "databases", "nosql"],

  author: {
    _id: ObjectId("user042"),
    name: "Ada Lovelace",
    avatarUrl: "https://cdn.example.com/ada.jpg"
  },

  comments: [
    {
      _id: ObjectId("cmt001"),
      authorName: "Charles Babbage",
      body: "Excellent post, Ada!",
      postedAt: ISODate("2024-03-15T14:22:00Z")
    },
    {
      _id: ObjectId("cmt002"),
      authorName: "Grace Hopper",
      body: "I'd add something about indexes.",
      postedAt: ISODate("2024-03-15T16:05:00Z")
    }
    // ... potentially thousands more
  ]
}
```

**How it performs against the access patterns:**

- **AP-1 (render post page):** One document read. Post body, embedded author name, all comments — done. Excellent.
- **AP-2 (homepage list):** One query with a projection to pull title, `author.name`, `tags`, and `comments` length. Fast, though sending large comment arrays just to count them is wasteful (you'd store a `commentCount` field separately and keep it up to date, or use a projection that doesn't fetch comment bodies).
- **AP-3 (author's posts):** Query `{ "author._id": ObjectId("user042") }`. Works fine.
- **AP-4 (add comment):** `$push` onto the `comments` array. One atomic write. Clean.
- **AP-5 (search by tag):** `{ tags: "mongodb" }` — MongoDB can multikey-index an array of strings. Works well.
- **AP-6 (edit post body):** `$set` on one document. Fine.
- **AP-7 (change author name):** You must update `author.name` in *every post* that author wrote. If Ada has 500 posts, that's 500 document updates. Painful, but name changes are rare — acceptable tradeoff.

**The fatal flaw:** The `comments` array is **unbounded**. A post that goes viral accumulates comments indefinitely. Eventually the document swells: it takes longer to load, consumes more memory, and eventually approaches the size limit. This is the **unbounded-array antipattern**, and it kills the fully embedded design for comments on any post that could become popular.

---

### Design B — Fully Referenced

In this design, every entity lives in its own collection, linked by `_id`.

```js
// authors collection
{
  _id: ObjectId("user042"),
  name: "Ada Lovelace",
  bio: "Pioneer of computing.",
  avatarUrl: "https://cdn.example.com/ada.jpg",
  joinedAt: ISODate("2023-01-10")
}

// posts collection
{
  _id: ObjectId("post001"),
  title: "Getting Started with MongoDB",
  body: "MongoDB is a document database...",
  publishedAt: ISODate("2024-03-15"),
  authorId: ObjectId("user042"),        // reference
  tagIds: [ObjectId("tag01"), ObjectId("tag02"), ObjectId("tag03")]  // references
}

// comments collection
{
  _id: ObjectId("cmt001"),
  postId: ObjectId("post001"),          // reference back to post
  authorName: "Charles Babbage",        // semi-denormalized: no authors collection for commenters
  body: "Excellent post, Ada!",
  postedAt: ISODate("2024-03-15T14:22:00Z")
}

// tags collection
{
  _id: ObjectId("tag01"),
  slug: "mongodb",
  displayName: "MongoDB"
}
```

**How it performs against the access patterns:**

- **AP-1 (render post page):** Read the post → then read the author by `authorId` → then query comments by `postId`. Three round-trips minimum. In a web server, these can be parallelized, but it's still three network calls vs. one.
- **AP-2 (homepage list):** Read posts (with projection) → then read authors for each post → then count comments per post. Multiple queries. Manageable but verbose.
- **AP-3 (author's posts):** Query `{ authorId: ObjectId("user042") }`. Simple.
- **AP-4 (add comment):** Insert one document into the comments collection. Clean and cheap.
- **AP-5 (search by tag):** Requires looking up the tag by slug, getting its `_id`, then querying posts by `tagIds`. Two round-trips.
- **AP-6 (edit post body):** One document update.
- **AP-7 (change author name):** Update one document in the authors collection. Perfect — the source of truth lives in one place.

**The flaw here:** AP-1 is your most frequent, most latency-sensitive operation. You've made it expensive. Every post page render touches three collections. At scale, that's three network round-trips and three index lookups that could be one.

---

### Design C — The Pragmatic Hybrid (the right answer)

Neither extreme is optimal. The pragmatic design embeds what is bounded and co-accessed, and references what is large, independent, or shared.

```js
// authors collection — standalone, source of truth
{
  _id: ObjectId("user042"),
  name: "Ada Lovelace",
  bio: "Pioneer of computing.",
  avatarUrl: "https://cdn.example.com/ada.jpg",
  joinedAt: ISODate("2023-01-10")
}

// posts collection — embeds a snapshot of author info; references tags
{
  _id: ObjectId("post001"),
  title: "Getting Started with MongoDB",
  body: "MongoDB is a document database...",
  publishedAt: ISODate("2024-03-15"),
  tags: ["mongodb", "databases", "nosql"],  // embed tag slugs directly (strings, not ObjectIds)
  commentCount: 2,                           // maintained counter — avoid counting large arrays

  // Denormalized author snapshot — fast reads, accept stale-name risk
  author: {
    _id: ObjectId("user042"),
    name: "Ada Lovelace",
    avatarUrl: "https://cdn.example.com/ada.jpg"
  }
}

// comments collection — separate, unbounded growth handled cleanly
{
  _id: ObjectId("cmt001"),
  postId: ObjectId("post001"),
  authorName: "Charles Babbage",
  body: "Excellent post, Ada!",
  postedAt: ISODate("2024-03-15T14:22:00Z")
}
```

**Why each decision was made:**

| Relationship | Choice | Reasoning |
|---|---|---|
| Post → Author info | **Embedded snapshot** | AP-1 and AP-2 need author name on every render. Name rarely changes. Embed to avoid round-trip. Accept rare update burden. |
| Author → Posts | **Referenced** (via `author._id` in post) | Posts are independent entities with their own lifecycle. Author profile (AP-3) queries by `author._id`. |
| Post → Comments | **Referenced** (comments collection, keyed by `postId`) | Comments are unbounded. Referencing keeps post documents lean. Comments are paginated, not always loaded. |
| Post → Tags | **Embedded strings** | Tags are used for display and filtering. A post has 2–10 tags max — bounded, small. Embedding avoids a join. For complex tag metadata (counts, descriptions) you'd also maintain a tags collection. |

```mermaid
erDiagram
    AUTHOR ||--o{ POST : writes
    POST ||--o{ COMMENT : has
    AUTHOR {
      ObjectId _id
      string name
      string bio
    }
    POST {
      ObjectId _id
      string title
      object author_snapshot
      array tags
      int commentCount
    }
    COMMENT {
      ObjectId _id
      ObjectId postId
      string authorName
      string body
    }
```
*The hybrid design: Author and Comment stay referenced collections; author info and tags are embedded snapshots inside Post.*

**AP-1 now:** Read one post document — get body, embedded author name, tags, comment count. If comments are needed, one additional query on the comments collection with `{ postId }`. Two reads in the common case vs. three in Design B, and the post document stays lean unlike Design A.

**AP-7 now:** To rename Ada across the platform, update the authors collection (one write, always correct), then run a background job to update the embedded `author.name` in posts. You accept a brief window of stale data. For a display name this is almost always acceptable.

---

## Pitfalls

### 1. Embedding unbounded arrays

**Mistake:** Storing all comments, all log entries, all events inside a single parent document because it feels "co-located."

**Why it hurts:** Documents balloon in size. Reading the parent document becomes slow even when you don't need the array. Eventually you hit the document size limit.

**Fix:** Any array that can grow without a clear upper bound belongs in its own collection, referenced by a parent `_id`. Ask yourself: "If this system runs for five years, what's the maximum number of elements in this array?" If you can't give a confident small number, extract it.

---

### 2. Normalizing everything (the relational reflex)

**Mistake:** Coming from SQL and reflexively splitting every entity into its own collection, avoiding all duplication.

**Why it hurts:** Your most common reads require multiple round-trips. The application code becomes a manual join engine. Latency climbs.

**Fix:** Embrace embedding for data that is (a) always read together, (b) bounded in size, and (c) not meaningful in isolation. The "no duplication" rule is a SQL rule, not a MongoDB rule.

---

### 3. Designing schema before knowing access patterns

**Mistake:** Drawing an ER diagram and translating it directly to collections, then figuring out queries later.

**Why it hurts:** You end up with a schema optimized for storage purity rather than retrieval speed. Refactoring schema in production is expensive and risky.

**Fix:** Write down your access patterns first. Literally make a table: operation, frequency, latency requirement. Then design the schema to serve those patterns. Schema is a caching decision in disguise.

---

### 4. Forgetting the update burden of denormalization

**Mistake:** Embedding a snapshot of data (like author name) and then forgetting that it can go stale.

**Why it hurts:** Users see inconsistent data. Author "Ada L." changes her name to "Ada Lovelace" and old posts still show "Ada L."

**Fix:** When you denormalize, document it explicitly. Decide: is stale data acceptable (display name on old posts)? If yes, accept it and write a background reconciliation job. If no, don't denormalize — pay the round-trip cost instead.

---

### 5. Using references when you should embed (one-to-one)

**Mistake:** Storing a user's address in a separate `addresses` collection when every user has exactly one address and it's always fetched with the user.

**Why it hurts:** Unnecessary round-trip. Added complexity for zero benefit.

**Fix:** One-to-one relationships where the child is always read with the parent, and has no independent lifecycle, should almost always be embedded. There's no reason to split them.

---

### 6. Ignoring cardinality on the "many" side

**Mistake:** Treating "one-to-many" as a single category and making the same embedding decision for a post with 5 tags as for a post with 50,000 comments.

**Why it hurts:** The design that works for one-to-few fails catastrophically for one-to-millions.

**Fix:** Distinguish:
- **One-to-few** (a post's tags, a user's phone numbers): safe to embed.
- **One-to-many** (a post's comments, an order's events): extract to a separate collection.
- **One-to-squillions** (a server's log lines, sensor readings): definitely separate collection, possibly with bucketing patterns (multiple log lines per document, grouped by time window).

---

### 7. Conflating "embed" with "no index needed"

**Mistake:** Embedding sub-documents and assuming you can't or don't need to index fields inside them.

**Why it hurts:** Queries on embedded fields do a collection scan. `{ "author.name": "Ada Lovelace" }` with no index scans every document.

**Fix:** You can and should index embedded fields and array elements. MongoDB supports compound indexes on dot-notation paths and multikey indexes on arrays. Embedding is a schema decision; indexing is a query performance decision. They're independent.

---

## Terms Used

**Embedding** — Storing related data as nested sub-documents or arrays inside a parent document, so a single read retrieves all the data.

**Referencing** — Storing related data in a separate document (often a separate collection), linking them via a shared `_id` field, and fetching them with separate read operations.

**Cardinality** — The numerical relationship between two entity types: one-to-one, one-to-many, many-to-many. The size of the "many" side (few vs. unbounded) is critical to embedding decisions.

**Unbounded array** — An array field that can grow indefinitely over time. Embedding an unbounded array is an antipattern because it causes document bloat and eventual size-limit violations.

**Denormalization** — Deliberately storing the same fact in more than one document to improve read performance, at the cost of additional write complexity to keep copies in sync.

**Data locality** — The property of storing all data needed for a given access pattern in one place (one document), enabling retrieval in a single read operation.

**Access pattern** — A specific, concrete way the application reads or writes data: "fetch post with author and comments," "list posts by tag," etc. The primary input to schema design in MongoDB.

**Document snapshot** — A copy of selected fields from one document, embedded inside another, to avoid a round-trip. Deliberately stale-tolerant.

**One-to-few / one-to-many / one-to-squillions** — A refinement of cardinality vocabulary used in MongoDB schema design to distinguish how aggressively to embed vs. reference based on the realistic upper bound of the "many" side.

**Multikey index** — A MongoDB index on an array field, where MongoDB creates one index entry per element in the array, enabling efficient queries like `{ tags: "mongodb" }`.

**Write concern** — (Preview for L07) How MongoDB confirms a write was durable. Mentioned here because denormalization creates multi-document updates where each write carries its own durability guarantee.

---

## Going Deeper

This lesson gave you the mental model and the decision framework. The next two rungs apply it operationally:

**L05 — Indexes: Compound, Multikey, and Text** is the natural next step. Your schema design determines *what* you store together; indexes determine *how fast you can find it*. The hybrid schema in this lesson has implicit index requirements: `{ "author._id": 1 }` on posts for AP-3, `{ postId: 1 }` on comments for AP-1, `{ tags: 1 }` for AP-5. L05 teaches you to read `explain()` output and design compound indexes with the correct key order — which means the query patterns you just wrote down here become the inputs to the index design exercise there.

**L06 — The Aggregation Pipeline** becomes relevant as soon as you reference. Every referenced relationship that needs to be "joined" at query time is a `$lookup` stage in an aggregation pipeline. The access patterns you identified in this lesson that required multiple round-trips can often be collapsed into a single server-side aggregation — but only if you understand why match-before-lookup matters for performance.

One final principle to carry forward: **schema is not fixed at deploy time**. MongoDB's flexible schema means you can add fields, reshape sub-documents, and migrate data incrementally without downtime. The right schema today may not be the right schema in a year when your traffic patterns change. Revisit your access patterns whenever the system's read/write ratio or hot paths shift significantly — the schema should follow.
