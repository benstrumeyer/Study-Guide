# Rung 5 — Relational vs Document, and the Aggregate Boundary

> **The storage shape question is really "what changes together?"**: pick your storage engine from the unit of change, not from familiarity or hype, and name the specific cost you accept either way.

**Tier:** Intermediate  ·  **Lesson handle:** For a given domain: two identified aggregates plus one set of data that is explicitly *not* an aggregate, each with its consistency requirement and a relational/document/hybrid recommendation that names the cost accepted.

---

## Intuition

Picture a busy office with two different filing systems.

The first is a **manila folder**. When a contract comes in, the clerk drops everything about that contract into one folder — the cover sheet, the line items, the signature page, the addendum, the payment schedule. When you need the contract you grab the folder. You get everything at once. It travels together, it lives together, it gets filed together, and when you need to make a change you pull the whole thing out, amend it, and put it back. The folder is the unit of work.

The second is a **cross-indexed filing cabinet**. Every fact lives in a separate drawer. The customers are in drawer A, the products in drawer B, the orders in drawer C, the order-lines in drawer D. Nothing is duplicated. If you want to know everything about one customer's orders, you cross-reference: pull the customer card, find their order IDs, pull those order cards, find the product IDs, pull those product cards. It takes more trips. But you can also answer questions the manila-folder system cannot: "show me all customers who bought product X in the last month" means visiting one place — drawer C — with a filter, rather than cracking open every single folder in the cabinet.

These are not just metaphors. They are exactly the tradeoff between **document stores** and **relational stores**, and the decision of which to use for any given piece of your system comes down to one question: *what is the natural unit of change?*

If the data has a natural unit that is written together, read together, and needs to be consistent as one chunk, you have a **document-shaped** piece of data. If the data is a web of independently owned facts that many different questions cut across, you have a **relational-shaped** piece of data. Most real systems contain both — different features, different data shapes, different tradeoffs.

Your job at the intermediate level is to stop reaching for the storage engine you are most familiar with and start identifying the **aggregate boundary** first. The boundary tells you the shape. The shape tells you where each tool shines and where it charges you.

---

## What's actually happening

### The aggregate: the concept that settles the debate

An **aggregate** is a cluster of data that:

1. Changes together as a single unit
2. Has exactly one consistency requirement (one invariant it must satisfy)
3. Is owned by exactly one transaction at a time

The term comes from domain-driven design, but you do not need to have read a word of that literature to use the idea. Think of it purely mechanically: if you can draw a circle around a set of data and say "everything inside this circle must be consistent with itself, and nothing outside the circle has any right to assume consistency with the inside," you have found an aggregate.

The aggregate is the most important concept in this lesson because it answers both questions at once: *what is the transaction scope?* and *what is the storage shape?*

A **shopping cart** is a good aggregate. It has a customer, a set of line items, a total, and a status. When you add a line item, the total changes. When you remove a line item, the total changes again. The invariant might be "the total always equals the sum of all line-item prices." Every write to the cart needs to satisfy that invariant. Nobody outside the cart should be relying on its internal line items being in a specific state mid-flight. The cart is owned by one transaction per write. That is a well-bounded aggregate.

An **order history** is not a good aggregate. "All orders ever placed by customer 42" is a collection that spans dozens or hundreds of independent cart-to-order transitions. There is no single invariant that must hold across all of them simultaneously. They are not written together. They are not even particularly read together — you might paginate through them, filter by date, or pivot by product category. Forcing all of them into one document would be a category error.

### What a document store rewards

A document store keeps each aggregate as one document — typically a blob of JSON or a similar nested structure. When you read an order, you get the customer snapshot, the line items, the shipping address as it was at purchase time, the applied promotions, all in one round trip. There is no join. The database does not need to consult other documents. This is the document store's superpower: **join-free reads of an aggregate**.

At write time, the same logic applies in reverse. When the cart changes, you write the new version of the document. The database replaces or patches it. One network round trip, one write. If the document's internal consistency invariant is satisfied before you write, the database commits it as a whole. You get atomicity within the document for free.

```json
{
  "_id": "cart_9f2a1",
  "customer_id": 42,
  "status": "active",
  "line_items": [
    { "product_id": 4821, "name_snapshot": "Ridge 3", "unit_price_cents": 12900, "quantity": 1 },
    { "product_id": 5510, "name_snapshot": "Trail Socks", "unit_price_cents": 1400, "quantity": 2 }
  ],
  "total_cents": 15700
}
```
*One document, one read, one write — the cart and its line items travel together because they are the same aggregate.*

The costs are real and worth naming explicitly.

**Cross-document consistency is gone.** Document stores do not enforce foreign keys across documents. If a product's price changes in the products collection, none of the cart documents that already embed that price are automatically updated. You must handle that in application logic — or accept that embedded prices are intentional snapshots rather than live references. The moment you treat embedded data as a live reference rather than a snapshot, you have silently taken on a synchronization burden the database will never help you with.

**Cross-dimension queries are expensive.** Suppose you have an e-commerce system where orders are stored as documents. Each order document contains the customer's country at time of purchase. Now someone asks: "show me all orders that shipped to Germany." If Germany is embedded in every document rather than stored in a normalized customers table, you must scan every order document and extract the field. For a handful of orders this is fine. For tens of millions of orders, you are reading far more data than a relational index would require. Document stores can index individual fields within documents, but the query flexibility you get from an indexed relational table — arbitrary predicates, arbitrary joins, arbitrary aggregations — is structurally harder to achieve.

**Schema flexibility is a double-edged sword.** Documents have no enforced schema by default. This is helpful when the structure of your data genuinely varies between documents — a product catalog where a book has a page-count and a TV has a screen-resolution. But "schema-less" does not mean "schema-free." It means your schema lives in your application code instead of your database. If you forget to enforce it there, you get silent drift: some documents have a field called `shippingAddress`, some have `shipping_address`, some have neither. A relational schema would have caught that on insert. A document store will let it slide quietly until a query or a migration surfaces it.

### What a relational store rewards

A relational store keeps each fact in exactly one normalized place and connects facts with keys. When you want a compound view — an order with its line items, customer, and products — you join. This is the relational store's superpower: **ad-hoc integrity and cross-cutting queries**.

Referential integrity is enforced by the database. If you try to insert an order line that references a product that does not exist, the database refuses. If you try to delete a product that has live order lines, the database refuses (unless you configured cascade behavior). These are constraints the database enforces without any application code. They are cheap to declare and expensive to replicate elsewhere.

The costs, again, are real.

**Join cost.** Every compound read traverses multiple tables. For simple access patterns this is barely measurable — modern query planners are very good at choosing appropriate strategies, and indexed foreign keys make joins fast. But at very high read volume, or on very deep join chains, the cost becomes real. This is why Rung 4 discussed denormalization: you are paying the join cost on every read, and at some point it is cheaper to duplicate.

**Schema rigidity.** The relational schema is the contract. Adding a column is usually safe. Renaming a column, removing a column, or changing a column's type while the system is live is a serious migration exercise. Rung 9 covers this fully — zero-downtime migration with expand-contract. The point here is that the rigidity is not just a deployment annoyance; it is a signal that the relational model is forcing you to be explicit and deliberate about shape changes, which is exactly what you want for data with strong integrity requirements.

**The object-relational mismatch.** Your application typically works in objects or structs. A cart object might have a nested array of line-item objects. In a relational schema that is two tables and a join. Every read requires assembling rows back into objects, and every write requires disassembling objects into rows. Most ORM tools handle this mapping, but no mapping is free. When the mapping grows complex — polymorphic types, deeply nested structures, recursive hierarchies — the impedance mismatch becomes a real maintenance burden.

### The spectrum, not a binary

It is important to resist the urge to turn this into a religion. "We are a relational shop" or "we use Mongo for everything" are organizational postures, not engineering decisions. The real discipline is making the choice per **aggregate**, per **feature**, based on what that specific data's workload looks like.

The most practical modern pattern is the **hybrid**: a relational database (PostgreSQL is the most common) used for entities that need referential integrity and cross-cutting query ability, with **JSON columns** used for the schema-loose or aggregate-shaped edges.

For example: a `products` table with a normalized `id`, `name`, `price`, `category_id` as relational columns, plus a `metadata` JSON column that holds the product's arbitrary attributes — a book's ISBN and page count, a TV's HDMI port count and resolution. The relational columns carry the invariants the system must enforce. The JSON column carries the flexible, query-rare attributes that would otherwise require a polymorphic schema (covered in Rung 7) or a separate document store entirely.

This hybrid approach is not a half-measure. It is the honest recognition that even within a single table, some data is aggregate-shaped and some is entity-shaped. Using the right tool at the column level, not just the database level, is mature engineering.

### Finding the aggregate boundary in practice

The mechanical test is:

1. **Who writes this data?** — If multiple independent processes or services write different parts of this cluster simultaneously without coordinating, the cluster is not one aggregate.
2. **What is the invariant?** — Name the consistency rule. "The total must equal the sum of the line items." "The scheduled hours must not exceed the employee's weekly cap." If there is no articulable invariant, there may be no true aggregate.
3. **What is the transaction scope?** — If satisfying the invariant requires one atomic transaction, everything inside that transaction is a candidate for the aggregate. If the invariant can be satisfied lazily, eventually, or service-by-service, the data spans aggregate boundaries.
4. **Does reading this data almost always mean reading all of it?** — If the answer is yes, the document model's join-free read is a real win. If the answer is "sometimes we read part of it, and cross-cutting queries are common," the relational model's flexibility is a real win.

A subtlety worth naming: the aggregate boundary is determined by your **consistency requirement**, not by your **read convenience**. It is tempting to embed everything you typically read together into one document. But if those things are written by different processes, or need to be consistent with things outside the document, that convenience creates a hidden synchronization problem. Convenience is a feature access patterns reward. The aggregate boundary is where consistency requirements draw the line.

---

## The workflow (copy this)

This is the six-step process for any domain where you need to decide between relational, document, or hybrid storage.

**Step 1: List the things in the domain.**
Write down every entity you are aware of — at a noun level, not a table level yet. For an e-commerce domain that might be: customer, address, cart, cart line item, product, product category, order, order line item, shipment, payment, promotion.

**Step 2: Identify which things change together.**
Go through each entity and ask: "when this changes, what else *must* change in the same transaction?" Draw lines. You are looking for clusters. A cart and its line items will cluster. A customer's profile information — email, name, preferences — might cluster separately. A product and its inventory count might not cluster at all (inventory is often owned by a separate service).

**Step 3: Articulate the invariant for each cluster.**
For each cluster, write one sentence: "This cluster must satisfy [X] at the end of every write." If you cannot write that sentence, either the cluster is not a true aggregate or the invariant is implicit and you need to surface it. Be honest. "This data should be generally consistent" is not an invariant. "The cart total must equal the sum of line-item prices" is.

**Step 4: Test whether the invariant is single-transaction.**
Ask: can you satisfy this invariant in a single database transaction? If yes, you have a well-bounded aggregate. If no — if satisfying the invariant requires coordinating writes across services, or if different parts of the cluster are written by independent processes — you have identified a likely aggregate boundary that was incorrectly drawn. Split the cluster.

**Step 5: Classify each aggregate or non-aggregate as relational, document, or hybrid.**
For each aggregate: is the primary access pattern read-the-whole-thing-at-once with few cross-cutting queries? Document model is a natural fit. Is the primary access pattern ad-hoc, cross-cutting, with strong referential integrity requirements? Relational is a natural fit. Does it have a relational core with some schema-loose attributes? JSON column hybrid.

For each non-aggregate (cross-cutting data, shared reference data, data that many things query in different ways): relational is almost always the right fit.

**Step 6: Name the cost accepted for each decision.**
This is the step most engineers skip. For every "we will use document model here" you must write: "We accept that cross-document FK enforcement is lost; we will enforce [X] in application code." For every "we will use relational here" you must write: "We accept join cost on reads; we will mitigate with [indexed FK / eager loading / denormalized column]." The discipline of naming the cost is what prevents the decision from being made by default.

---

## Produce the artifact

Below is the **Aggregate Boundary Worksheet**. Fill it out for every domain you model. This is the lesson handle.

```
AGGREGATE BOUNDARY WORKSHEET
Domain: ___________________________
Date: _____________________________
Author: ____________________________

=== AGGREGATE 1 ===
Name: ___________________________
Constituent data: ___________________________
  (list every entity/attribute that belongs inside the boundary)
Invariant (one sentence): ___________________________
Transaction scope: single write / single service / multi-service
  (circle one; if multi-service, redraw the boundary)
Primary access pattern: ___________________________
  (e.g., "read whole aggregate by ID; write whole aggregate on checkout")
Cross-cutting query frequency: rare / occasional / frequent
  (how often does something outside query this aggregate's internals?)
Storage recommendation: document / relational / hybrid
Cost accepted: ___________________________
  (what does this choice give up? be specific)

=== AGGREGATE 2 ===
Name: ___________________________
Constituent data: ___________________________
Invariant (one sentence): ___________________________
Transaction scope: single write / single service / multi-service
Primary access pattern: ___________________________
Cross-cutting query frequency: rare / occasional / frequent
Storage recommendation: document / relational / hybrid
Cost accepted: ___________________________

=== NOT AN AGGREGATE (shared/cross-cutting data) ===
Name: ___________________________
Why it is not an aggregate:
  (no single invariant / multiple independent writers / cross-cutting queries)
Consistency requirement: ___________________________
  (e.g., "referential integrity: every order must reference a valid product")
Storage recommendation: relational
Cost accepted: ___________________________
  (e.g., "join cost on reads; mitigated by indexed FK on product_id")
```

A filled-out example for a simple e-commerce domain:

```
AGGREGATE BOUNDARY WORKSHEET
Domain: E-Commerce Order Lifecycle
Date: 2026-06-15
Author: Team Backend

=== AGGREGATE 1 ===
Name: Cart
Constituent data: cart header (id, customer_id, status, created_at),
  cart_line_items (id, cart_id, product_id, product_name_snapshot,
  unit_price_snapshot, quantity, line_total)
Invariant: cart.total_cents = SUM(line_items.line_total) at all times
Transaction scope: single write
Primary access pattern: read whole cart by cart_id on every page load;
  write whole cart on add/remove/update item
Cross-cutting query frequency: rare (analytics query by date, not by cart)
Storage recommendation: document (or relational with cart + line_items
  tables if FK enforcement of product_id is valued)
Cost accepted: if document — we lose FK enforcement on product_id inside
  the document; product_name and unit_price are intentional snapshots,
  not live references; we verify product existence in app code before
  adding to cart.

=== AGGREGATE 2 ===
Name: Product Catalog Entry
Constituent data: product (id, sku, name, base_price_cents, category_id,
  active), product_attributes JSON column (flexible key/value attributes
  that vary by category)
Invariant: base_price_cents must be > 0 and sku must be unique across all
  active products
Transaction scope: single write (product team owns writes)
Primary access pattern: read by id or sku; search by category and attributes;
  update price or status independently
Cross-cutting query frequency: frequent (orders filter by product,
  analytics group by category)
Storage recommendation: hybrid — relational columns for id/sku/price/
  category_id (FK enforced), JSON column for attributes
Cost accepted: JSON column attributes are not FK-enforced and not indexed
  by default; attribute queries may require full-column scans unless
  specific JSON path indexes are added; schema drift in attributes
  is caught by app-layer validation only.

=== NOT AN AGGREGATE (shared/cross-cutting data) ===
Name: Customer Account
Why it is not an aggregate: customer data is written by the auth service,
  read by orders, carts, shipments, and analytics independently; no single
  invariant spans customer + order + shipment simultaneously; cross-cutting
  queries are the primary access pattern
Consistency requirement: referential integrity — every cart, order, and
  shipment must reference a valid, active customer_id
Storage recommendation: relational
Cost accepted: join cost when assembling order-with-customer views;
  mitigated by indexed FK on customer_id in orders and carts tables.
```

---

## Pitfalls

**Pitfall 1: Choosing by familiarity, not workload**

The tell: the team uses Postgres for everything because "we know Postgres" — including for configuration documents, feature flags, and user-generated free-form content that has no relational structure whatsoever. Alternatively: the team uses MongoDB for everything because "it's flexible" — including for financial transactions that require multi-entity referential integrity.

Fix: run the workflow. Write down the invariant and the access pattern before choosing. If you cannot articulate an invariant that benefits from relational enforcement, relational may be unnecessary overhead. If you cannot articulate a well-bounded aggregate that benefits from document reads, the document model will charge you on every cross-cutting query.

**Pitfall 2: Forcing cross-cutting query data into documents**

The tell: you store orders as documents, and six months later your analytics team is doing full-collection scans to answer "how many orders per country per month?" You find yourself adding redundant indexes on embedded fields and replicating data into a separate reporting store.

Fix: data that is frequently queried across many dimensions — time, category, region, user segment — belongs in a relational or columnar store where arbitrary predicates are cheap. The fact that the *write* path looks aggregate-shaped does not mean the *read* path is aggregate-shaped. Name both access patterns before deciding.

**Pitfall 3: Embedding an unbounded growing collection**

The tell: a user document contains an array of all their activity events. The document starts small. After a year of active use, that array has ten thousand entries and every read of the user document drags ten thousand events into memory whether you need them or not. Writes that append to the array get slower as the document grows.

Fix: any collection that grows without bound does not belong inside a document aggregate. Bound the embedded collection to what is genuinely part of the aggregate's invariant (the current cart line items — bounded by items actually in the cart right now), and move the unbounded history to its own collection or table where it can be paginated and indexed independently.

**Pitfall 4: Assuming documents give you transactions across documents**

The tell: you have a transfer operation that should debit one account document and credit another atomically. You write both separately and convince yourself it is "probably fine." One write succeeds, the other fails, and now money has disappeared.

Fix: most document stores offer atomicity *within* a single document, not across multiple documents. If your invariant spans two or more documents, you are either drawing the aggregate boundary wrong (they should be one document), you need a relational store with a real transaction, or you need a saga with compensating actions (Rung 10). Never assume cross-document atomicity without confirming your specific database's transaction guarantees.

**Pitfall 5: Ignoring lost FK enforcement**

The tell: your order documents embed product IDs, but there is no foreign-key constraint because the database is a document store. Over time, products get deleted from the products collection and orders silently point to ghost product IDs. Reads fail mysteriously. Analytics show product names as null.

Fix: when you choose document storage and lose FK enforcement, name that loss explicitly in your aggregate boundary worksheet and write down what compensates for it. Common compensations: soft-deleting products rather than hard-deleting (so the document reference is never broken), verifying existence in application code on write, or treating embedded product data as a snapshot (store name and price at time of order, so the document is self-contained and the reference to the current product catalog is advisory).

**Pitfall 6: Over-embedding until every read drags huge payloads**

The tell: you embedded everything for convenience — line items, shipping address, customer profile, product details, promotion codes, tax breakdowns — and now a simple "is this order shipped yet?" check loads eight kilobytes of JSON to inspect a single boolean field.

Fix: embed what is genuinely part of the aggregate's invariant. Store as a reference (an ID) what you need to look up occasionally but do not need for the invariant check. The test: if removing this data from the document would require a separate round trip to enforce the aggregate's invariant, it belongs inside. If you only occasionally need it, store the ID and join or fetch on demand.

---

## Terms used

- **Aggregate** — a cluster of data that changes together, shares one consistency requirement, and is owned by one transaction. The fundamental unit for making storage shape decisions.

- **Aggregate boundary** — the line separating what belongs inside one aggregate from data better kept separate. Drawn by identifying the invariant and the transaction scope.

- **Document model** — data stored as self-contained documents (typically nested JSON), optimized for reading and writing an aggregate as one unit without joins.

- **Relational model** — data stored in normalized tables connected by keys, optimized for integrity enforcement and ad-hoc cross-cutting queries.

- **Polyglot persistence** — using different storage technologies for different parts of a system, each chosen for that part's specific workload and consistency needs.

- **Foreign key** — a column that references a primary key in another table; an enforceable promise that the referenced row exists. Document stores do not enforce these across documents.

- **Referential integrity** — the guarantee that every foreign key points to a row that actually exists. Lost when embedding references in a document store.

- **Denormalization** — deliberately duplicating or precomputing data to make reads cheaper, at the cost of keeping copies in sync. Embedding a product name snapshot in an order document is a form of denormalization.

- **Access pattern** — the set of queries (reads and writes) a feature actually issues against the schema. The primary signal for choosing document vs relational.

- **Workload** — the aggregate of access patterns and their frequencies, including the read/write ratio. Cross-cutting query frequency is the key dimension here.

- **Join** — the relational operation that combines rows from multiple tables based on a shared key. The relational model's mechanism for compound reads; absent in pure document stores.

- **Source of truth** — the authoritative copy of a fact. When a product name is embedded in an order document, the question "is this a source of truth or a snapshot?" determines whether drift is a bug or by design.

- **Invariant** — a consistency rule that must always hold for an aggregate. Articulating the invariant is how you confirm the aggregate boundary is correct.

- **Transaction** — a group of operations that commit or roll back as a unit. The aggregate boundary should match the transaction scope.

- **N+1 query problem** — fetching a list with one query, then issuing one additional query per row, producing many round trips. One failure mode that the document model solves by embedding, and that the relational model solves with eager loading or joins.

- **Eager loading** — fetching related data up front in fewer queries to avoid N+1. The relational counterpart to document embedding for read performance.

- **Schema contract** — the durable agreement the schema and its events represent. Applies to both relational schemas (columns, types, constraints) and document schemas (field names, nesting structure enforced in application code).

---

## Going deeper

**Read:**
- Martin Fowler's writing on aggregates and domain-driven design is useful context, though not required — the mechanical tests in this lesson are sufficient for applying the concept.
- The documentation for your specific database on JSON/JSONB column support, available indexing strategies for nested fields, and transaction guarantees across documents. These details vary significantly and matter for the hybrid strategy.

**Practice:**
- Take any domain you have modeled recently — your own codebase or a toy system — and fill out the aggregate boundary worksheet from scratch. Do not look at the existing schema first. Compare your worksheet to what was actually built and identify which decisions were made by default vs. by deliberate analysis.
- Find one place in a system you know where a document or JSON blob has grown beyond its original aggregate boundary. Name the specific cost that has accumulated and write down what a cleaner boundary would look like.

**Bridge to Rung 6 — Modeling Change:**
Rung 5 asks "what changes together at a point in time?" Rung 6 asks the harder question: "what happens when we need to remember *that it changed*, and *what it looked like before*?" The same aggregate reasoning applies — but now the unit of change is an event, not just a state snapshot. When you modeled your cart aggregate, you drew a boundary around the *current state* of the cart. Rung 6 will ask you to model the *history* of that state: soft deletes that flag rather than remove, append-only audit tables that record every transition, and bitemporal models that let you answer "what did we believe the order status was, as of last Tuesday?" The aggregate boundary does not disappear in Rung 6 — it gains a time dimension.
