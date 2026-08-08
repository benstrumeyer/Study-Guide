# Rung 3 — Model for the Access Pattern, Not the Domain

> **A schema is not judged by how truthfully it describes the world — it is judged by how well it serves the queries that actually run against it.**

**Tier:** Novice  ·  **Lesson handle:** A workload map for one real feature: its top 5–8 queries with rough frequencies, each flagged as read- or write-dominant and as clean or contorted (excessive joins, N+1, counting large sets).

---

## Intuition

Imagine you are designing a kitchen. You could approach it one of two ways.

The first approach: you study every utensil ever invented. You catalog the mandoline, the spider skimmer, the Japanese omelette pan, the oyster knife, the cherry pitter. You allocate space for each in perfect taxonomic order. The kitchen looks complete. Every tool has a logical home. Someone walking through it on a tour would say, "Yes, this is a comprehensive kitchen."

Then you actually cook in it. You make the same five dishes ninety percent of the time: coffee, toast, scrambled eggs, pasta, and a weekend roast. The coffee maker is in the corner behind the mandoline. The pasta pot lives above the refrigerator. The skillet — the one you use every morning — requires three other pans to be moved before you can reach it. The cherry pitter is at eye level.

The kitchen is organized around the domain of cooking. It is not organized around how you cook.

The second approach: before designing anything, you spend a week watching how you actually move through the kitchen. You note that you reach for the coffee maker before you are fully awake. You note that the pasta pot is heavy and should be below the counter, not above it. You note that the skillet lives on the front burner most days. You design the layout around those observations, and you tuck the oyster knife in the back of a drawer because you use it twice a year.

This is what it means to model for the access pattern. A schema is the floor plan. The queries are the cook's movements. You are designing for the movements, not for the catalog.

The novice mistake is to design the schema as a faithful map of the domain — entities, attributes, relationships all laid out in their natural logical positions — and then, only afterward, to write the queries and discover that every important read requires four joins, two subqueries, and a full-table scan. The schema was "correct" in the sense that it represented the domain without contradiction, but it was hostile to the workload it had to serve.

The shift at rung three is this: before you draw a single table, you enumerate the queries. Not all of them — you do not know all of them. But the five or eight queries that will be called a hundred times more often than anything else. Those queries are the hot burners on the stove. Design around them first.

---

## What's Actually Happening

### Normalization optimizes for write correctness; the workload tells you how far to go

At rung two, you learned that normalization removes redundancy so that each fact lives in exactly one place. This is a write-side guarantee. When a fact lives in one place, updating it is atomic and consistent — you change one row and the entire database reflects the new truth immediately. You cannot have a customer whose name is "Alice" in one table and "Alicia" in another if you normalized correctly.

But reads pay for this. A normalized schema scatters related facts across multiple tables. To read the data a user actually needs — say, a product page showing the product name, its category name, the seller's display name, the current inventory count, and the average rating — you must join four or five tables. Every join is a logical operation the database must perform, and at scale it is also an I/O and CPU cost.

Denormalization tips the balance back toward reads by duplicating or precomputing data. If you store the seller's display name directly on the product row rather than requiring a join to the users table, reads get faster. The cost is that you now have two copies of the seller's name, and they can drift apart. When the seller changes their display name, you must update the product rows too. The schema has become harder to write to in exchange for being easier to read from.

The workload — the read/write ratio — is what tells you where on this spectrum to sit. A high-read, low-write feature (a public product page viewed ten thousand times per sale) tolerates more denormalization. A high-write, read-rarely feature (an event log ingested at thousands of rows per second that is queried quarterly for audits) should stay normalized or move to an append-only structure, because the write path must be fast and cheap.

The crucial point is that this ratio is not something you can guess from looking at the domain model. It comes from understanding the feature and its users.

### Enumerate access patterns before touching the schema

The word "access pattern" means the specific queries a feature actually issues: not the queries you imagine it might issue, not the full space of possible queries, but the ones that will actually run when real users use the feature.

For any meaningful feature, there are two or three dominant patterns — the ones that run on every page load or every API call — and a long tail of occasional patterns. The dominant patterns deserve attention; the occasional ones mostly take care of themselves.

The enumeration exercise is simple but often skipped: before you write any CREATE TABLE statement, you write down the feature's screens or endpoints and ask what data each one needs. A product listing page needs a list of products with a thumbnail, name, price, and a badge if it is on sale. That is one access pattern. A product detail page needs all of that plus seller info, all images, variant options, and the recent review summaries. That is another, heavier access pattern. The checkout flow needs the cart's items, their current prices, and whether each is still in stock. That is a write-heavy pattern with tight consistency requirements. The seller's dashboard needs aggregate sales figures per day for the last thirty days. That is an aggregation-heavy read pattern that will be painful if the schema forces you to count individual order rows every time.

You write these down. You estimate their frequency — not with precision, just in orders of magnitude. The product listing page might be called a hundred times per checkout, and each checkout might be called ten times per order that is actually placed. So the listing page dominates by two orders of magnitude. Design its query to be fast and simple. Tolerate some complexity in the checkout path.

### The N+1 query problem explained concretely

The N+1 problem is one of the most common performance disasters in application code, and it is particularly dangerous because it is invisible when you are writing the code and only becomes visible when data is large enough to feel.

The name captures the shape exactly. You run one query to get a list of N rows. Then, for each of those rows, you run one more query to get related data. You have run N+1 queries when you could have run one or two.

Here is a concrete example. Suppose you are building a blog. You want to show a list of the twenty most recent posts, each with the author's name displayed next to it. A naive implementation does this:

1. Run one query: `SELECT id, title, author_id FROM posts ORDER BY created_at DESC LIMIT 20`. You get 20 rows.
2. For each row, run: `SELECT name FROM users WHERE id = ?`. Substituting the author_id from each post row.

You have run 21 queries. If the page is popular and requested a thousand times per minute, you are running 21,000 database round trips per minute for what could be done in one query with a join, or in two queries — one for the posts, one for the relevant users — that avoids the N+1 entirely.

This is N+1 in its simplest form. In real systems it compounds. You show 20 posts, each with the author's name, their avatar (another table), the tag count (another query), and the top comment (another query). Now each of your 20 rows spawns 3 or 4 additional queries. You have run 61 or 81 queries instead of 1.

```mermaid
sequenceDiagram
    participant App
    participant DB

    App->>DB: SELECT id, title, author_id FROM posts LIMIT 20
    DB-->>App: 20 post rows
    loop for each of the 20 posts
        App->>DB: SELECT name FROM users WHERE id = ?
        DB-->>App: 1 user row
    end
    Note over App,DB: 21 round trips total, one per row plus the original
```
*The N+1 shape: a fixed list query followed by one extra round trip per row, instead of a single join or a second bulk query.*

### How ORMs hide the N+1 problem

Object-relational mappers are tools that let you write database queries in the idioms of your programming language — navigating relationships as object properties rather than writing SQL joins. They are useful, but they make the N+1 problem invisible in a specific and consistent way.

When you write `post.author.name` in an ORM, you are navigating a relationship. If the author was not loaded when the post was loaded, the ORM issues a query at that moment to fetch it. This is called lazy loading: the related data is loaded lazily, only when accessed. In a loop over 20 posts, each access to `.author` triggers a query. The ORM executes 20 queries, and the code looks like a simple property access. There is nothing in the code that looks like a loop over queries. The N+1 is entirely hidden.

The fix is eager loading: you tell the ORM up front to load the authors together with the posts. In most ORMs this looks something like `Post.query().includes(:author)` or `Post.find(…).prefetch_related('author')`. The ORM then either joins the tables or issues two queries — one for posts, one for all needed authors — and assembles the objects in memory. The result is the same object graph from your code's perspective, but the number of queries is radically different.

The lesson: when you write a query that fetches a list of objects and then accesses related data on each object, always ask whether you are triggering lazy loads. The answer determines whether you have one query or N+1.

### Spectrum framing: most systems are a blend, decided per path

It would be convenient if you could label a system as "normalize everything" or "denormalize everything." Real systems are neither. Each feature, sometimes each endpoint, sits at a different point on the spectrum.

A write-heavy event ingestion endpoint should be normalized or append-only — each write is cheap, you are not doing complex reads there, and you want to avoid contention. A heavily-read reporting dashboard that displays precomputed summaries may be almost entirely denormalized, with aggregates maintained by background jobs or triggers. A product listing page sits somewhere in the middle: mostly normalized but with a few fields duplicated for speed.

The skill is not picking one global strategy. It is reading each feature's access patterns and placing it consciously on the spectrum, then maintaining awareness of what the tradeoff costs you. Every denormalization creates a synchronization obligation — something that must keep the copies in sync. When you know this up front, you can name who owns that obligation. When you discover it after the fact, it surprises you at the worst moment.

---

## The Workflow (Copy This)

Use this workflow at the start of any non-trivial feature before touching the schema.

**Step 1: List the screens and endpoints the feature needs.**
Be concrete. Not "the product page" — "the public product listing page (unauthenticated), the product detail page (unauthenticated), the seller's product management page (authenticated), and the inventory update endpoint." Each distinct view or action is a candidate access pattern.

**Step 2: For each screen or endpoint, write out the data it needs in plain English.**
Do not write SQL yet. Write: "The public listing page needs a paginated list of products with id, name, thumbnail URL, price, sale price if discounted, and category name." Being this specific forces you to notice every relationship you will need to traverse.

**Step 3: Translate each into a rough SQL or pseudo-query.**
At this stage, a sketch is fine. You are not optimizing; you are discovering the shape of the query. `SELECT p.id, p.name, p.thumbnail_url, p.price, p.sale_price, c.name AS category_name FROM products p JOIN categories c ON p.category_id = c.id WHERE p.status = 'active' ORDER BY p.created_at DESC LIMIT 20` — that kind of sketch.

**Step 4: Estimate each query's frequency, even roughly.**
Use orders of magnitude. "This runs on every page load; we expect ~500 page views per minute at peak." vs. "This runs once when an admin exports a report; maybe once per week." You are looking for the ratio between the hottest query and the coldest.

**Step 5: Classify each query as read-dominant or write-dominant.**
A query that reads data without mutating anything is read-dominant. A query that inserts, updates, or deletes is write-dominant. Queries that do both (read-modify-write patterns) get their own note.

**Step 6: Flag each query as clean or contorted.**
A clean query is one that reads directly from the shape of the data — a few columns, maybe one join, a reasonable WHERE clause. A contorted query is one that requires many joins, or a subquery to count a large set, or a nested select, or that would trigger N+1 if naively implemented in application code. Flag the contorted ones. They are your design signals — they tell you the schema is not shaped for this workload.

**Step 7: Review the contorted queries and ask what schema change would uncomplicate them.**
Sometimes the answer is a denormalized column (store the category name on the product row to avoid the join). Sometimes it is a precomputed aggregate (maintain a `review_count` column rather than counting review rows on every read). Sometimes it is a better index rather than any structural change. Sometimes the query is legitimately complex and will stay that way — in which case you decide consciously rather than stumble into it.

**Step 8: Record the results as a workload map.**
The artifact at the bottom of this lesson shows the format.

---

## Produce the Artifact

The workload map is a table you produce before writing any schema. It captures every significant access pattern for the feature, its approximate frequency, its read/write classification, and whether the current (or proposed) schema serves it cleanly or forces a contorted query.

```
Feature: [Feature Name]
Date: [Date]
Schema version: [e.g., "proposed v1" or "current production"]

| # | Query / Operation                          | Frequency      | R/W   | Clean / Contorted | Notes                                      |
|---|--------------------------------------------|----------------|-------|-------------------|--------------------------------------------|
| 1 | List active products (paginated, 20/page)  | ~500/min peak  | Read  | Clean             | Single join to categories; indexed         |
| 2 | Product detail page                        | ~200/min peak  | Read  | Contorted         | 4 joins: category, seller, images, variants|
| 3 | Search products by keyword + filters       | ~300/min peak  | Read  | Contorted         | Full-text + 2 range filters; no FTS index  |
| 4 | Add item to cart                           | ~50/min peak   | Write | Clean             | Single insert; idempotent on (user, product)|
| 5 | Checkout: validate stock + reserve items   | ~5/min peak    | R+W   | Contorted         | Row-level lock + aggregate count per item  |
| 6 | Seller updates product price               | ~10/min peak   | Write | Clean             | Single update, one row                     |
| 7 | Seller dashboard: sales by day (30d)       | ~2/min         | Read  | Contorted         | Aggregate over orders; no precomputed view |
| 8 | Admin export: all orders (CSV)             | ~1/week        | Read  | Contorted (ok)    | Large scan; cold path, acceptable cost     |

Read/write ratio: ~7:1 (reads dominate)

Hot path: queries 1, 2, 3 — all reads. Schema should be shaped to serve these cleanly.

Design flags:
- Q2: Consider denormalizing seller display name onto product row; saves join on every detail page load.
- Q3: Add full-text search index before shipping to production.
- Q5: Checkout lock pattern needs careful transaction design (see rung 8).
- Q7: Consider a precomputed daily_sales_summary table or materialized view; query is too heavy for live count at dashboard load.
- Q8: Acceptable as-is; cold path, batch export can afford a slow query.
```

This table becomes the evidence base for every schema decision you make for this feature. When a colleague asks why you denormalized the seller name onto the product row, you point to Q2 and the frequency column. When you are tempted to optimize Q8 first because it "looks slow," you point to the frequency column and note it runs once a week.

The workload map does not need to be exhaustive or precise. The value is in the discipline of writing it down before touching the schema, and in making the hot path visible.

---

## Pitfalls

**Pitfall 1: Designing the schema before knowing the queries.**
The tell: you draw an entity-relationship diagram first, normalize it carefully, and then ask "how will we query this?" The schema looks clean and logically correct. The first feature takes three joins and a subquery to render a basic list. Fix: flip the order. Write the five most important queries in plain English first. Let those queries shape the schema. The normalization principles from rung two still apply — but they constrain, they do not lead.

**Pitfall 2: Optimizing a cold path.**
The tell: you spend two hours optimizing a query that runs once per admin session, while the query that runs on every page load still takes 200ms. Cold paths feel urgent because slow queries are visible in logs, but frequency is what matters for actual user experience and database load. Fix: read the frequency column of your workload map before deciding what to optimize. If the cold path is acceptable in absolute terms even when slow, mark it "ok" and move on.

**Pitfall 3: Missing N+1 because the ORM masks it.**
The tell: your code reads naturally — `for post in posts: render(post.author.name)` — and passes code review because it looks clean. In production, you notice the database is receiving a number of queries proportional to the size of the list rather than constant. Fix: when you write any loop or list rendering that accesses related objects, explicitly check whether the ORM will lazy-load them. Turn on query logging in development and count the queries that run when you load the page. If the count grows with the data size, you have N+1.

**Pitfall 4: Assuming reads dominate without measuring.**
The tell: you denormalize several columns "because this is a read-heavy system," and later you discover the write path is slower than expected because every product update must now sync three denormalized copies. Fix: estimate the read/write ratio per feature before deciding how much to denormalize. Some features are write-heavy in ways that are not obvious — ingest pipelines, audit logs, activity feeds, any feature that fires on every user action. Denormalization on a write-heavy path is paying the wrong price. Measure (or estimate) before assuming.

**Pitfall 5: Counting huge sets in the hot path.**
The tell: your product listing page shows the number of reviews next to each product. The query does `SELECT COUNT(*) FROM reviews WHERE product_id = ?` for each product in the list. With fifty products on a page, that is fifty count queries. With a million reviews, each count is a table scan across a large index range. Fix: this is the precomputed aggregate pattern. Store a `review_count` integer column on the product row, maintained by a trigger or application-level update when reviews are added or removed. You trade a slightly more complex write path for a dramatically cheaper read path. The workload map reveals this trade is worth making the moment you see "count of reviews" appear in a hot read path.

**Pitfall 6: Contorted queries as a forcing function you ignore.**
The tell: you flag a query as "contorted" in your workload map and then file it as technical debt to address later. The schema ships. The query runs in production. Six months later, the table has grown and the contortion is costing real latency, but now the schema is load-bearing and changing it is expensive. Fix: when a contorted query appears on a hot path, treat it as a design constraint, not a to-do. Resolve it before shipping — either by changing the schema, adding an index, adding a precomputed column, or accepting the query and writing down why the cost is acceptable at expected scale.

---

## Terms Used

- **Access pattern** — the set of queries (reads and writes) a feature actually issues against the schema. Not all possible queries — the ones that actually run in production.

- **Workload** — the aggregate of access patterns and their frequencies, including the read/write ratio. The workload is what the schema must serve.

- **Read/write ratio** — how often data is read versus written across a feature's access patterns. The primary signal for how far to denormalize: high-read workloads tolerate more redundancy; high-write workloads pay more to maintain it.

- **N+1 query problem** — fetching a list with one query, then issuing one additional query per row in that list, producing a number of database round trips proportional to the list size rather than constant. Catastrophic at scale.

- **Eager loading** — fetching related data up front, in the same query or in a second bulk query, so that accessing related objects in a loop does not trigger additional queries. The correct response to N+1.

- **Lazy loading** — deferring a related-data fetch until the moment the related data is accessed. Convenient for development, dangerous in loops. The mechanism by which ORMs produce N+1 silently.

- **Normalization** — arranging data so each fact lives in exactly one place, eliminating redundancy. Optimizes write correctness at the cost of requiring joins for reads.

- **Denormalization** — deliberately duplicating or precomputing data to make reads cheaper, at the cost of needing to keep copies in sync when data changes.

- **Precomputed aggregate** — a stored running total or count maintained incrementally (by trigger, by application logic, or by a background job) to avoid recomputing it from scratch on every read.

- **Derived value** — a value computable from other stored data. Safe to precompute as a cache; but if it drifts from source, it is a stale cache, not a corruption.

- **Source of truth** — the authoritative copy of a fact. A denormalized system has multiple copies; the source of truth is the one that wins in a conflict. Failing to name the source of truth is how denormalization causes silent corruption.

- **Staleness window** — the period during which a denormalized copy or precomputed aggregate may lag behind the source of truth. Acceptable if the feature can tolerate it; dangerous if not.

- **Contorted query** — a query that requires the schema to work hard to serve it: many joins, large subqueries, large-set aggregations, or a structure that naively produces N+1. Contorted hot-path queries are design signals, not just performance problems.

---

## Going Deeper

**Read:**
- The concept of "query-driven design" appears prominently in literature on columnar databases and document stores, because those systems make the access-pattern tradeoff explicit at the storage level. Reading any introductory material on Cassandra's data modeling will sharpen your intuition for why access patterns precede schema design — Cassandra requires it by construction, which makes the principle impossible to ignore.
- Martin Fowler's patterns catalog, particularly the entries on Query Object and Repository, describes how application-layer patterns structure access patterns. Seeing the pattern named at the architecture level helps you see it at the schema level too.

**Practice:**
- Pick any feature you have recently shipped or are currently building. Write its workload map using the template in this lesson. Count the queries a list view triggers in development by enabling query logging, then load the page and count. If the count is proportional to the number of rows displayed, you have found an N+1. Fix it with eager loading and count again.
- Write the workload map before writing any schema for the next feature you start. After the feature ships, compare what actually ran in production against what you predicted. Notice where your estimates were wrong.

**Bridge to Rung 4 — Denormalization as a Deliberate Trade:**
The workload map at rung three tells you where the schema is misshapen for the workload. Rung four teaches you how to act on that signal. Denormalization is not a patch applied lazily — it is a contract you sign: you agree to duplicate a fact, you name the source of truth, you name the mechanism that keeps the copies in sync, and you state the cost if that mechanism fails. Rung four will walk you through that contract explicitly, including how to price the synchronization obligation and how to decide when the cost is worth paying. The workload map you produce here is the input to that decision.
