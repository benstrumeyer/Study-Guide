# Data Modeling & Consistency — The Schema Is the Contract That Outlives Everything

Application code gets rewritten constantly. The data model is the layer everything else — every framework, every service, every team that comes after you — is forced to agree with. This is a ten-level guided ladder from drawing your first entity-relationship sketch to holding correctness together across a distributed system of services. By the end you will be able to: turn a plain-language domain into a clean schema; know exactly when to normalize and when to deliberately break normalization for performance; choose between relational and document storage on principle rather than familiarity; model data that remembers its own history; handle relationships that don't fit a textbook foreign key; reason precisely about what a database transaction actually guarantees under concurrency; change a live schema with zero downtime; and design multi-service consistency using sagas, outboxes, and idempotency. Each level assumes the vocabulary of the ones beneath it — this is a stack, not a menu.

**How to use this lesson.** Read it top to bottom once, the way you'd read a book, then use it as a reference you can quiz yourself against out loud. At the end of each level, try to explain the concepts back in your own words before moving on — that is the actual test of whether the level "took." The Glossary at the end is there so you never have to look outside this document for a term.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Turn a domain description into entities, attributes, relationships, keys, and enforced foreign keys |
| 2 | Beginner | Normalize a schema to 3NF and name the exact anomaly each step removes |
| 3 | Novice | Model for the access pattern — the workload — instead of the abstract domain |
| 4 | Novice | Denormalize on purpose, with a named sync owner and staleness window |
| 5 | Intermediate | Choose relational vs. document vs. hybrid from the aggregate boundary |
| 6 | Intermediate | Model change over time: soft deletes, audit logs, bitemporal data, event sourcing |
| 7 | Advanced | Model polymorphic associations, inheritance, and hierarchies/graphs |
| 8 | Advanced | Reason precisely about transactions, isolation levels, and the four concurrency anomalies |
| 9 | Expert | Execute a zero-downtime expand-contract migration on a live schema |
| 10 | Master | Hold consistency across services with sagas, the transactional outbox, idempotency, and schema versioning |

---

## Level 1 — Entities, Attributes, Relationships

**Capability:** produce a clean first-draft ER sketch a teammate can read and critique.

**Concepts in this level's cluster:** entity, attribute, relationship, cardinality (1:1, 1:N, M:N), join table, primary key, natural key vs. surrogate key, composite key, foreign key, referential integrity, `ON DELETE` policy (RESTRICT / CASCADE / SET NULL).

**Teaching.** Before any database exists, there's a story about the world — users place orders, orders contain line items. Modeling turns that story into three things: **entities** (the nouns you'd give a row or document to — Users, Orders, Products), **attributes** (single facts about an entity — one column, one value; the moment you want to cram a list into one cell, like comma-separated tags, you've actually found a hidden entity, not an attribute), and **relationships** (the connections — "a user places orders").

The first real skill is reading **cardinality** correctly. One-to-one (rarer than it looks — often two entities that should just be merged, unless there's a real reason like different security scopes). One-to-many, the relational workhorse — a foreign key sits on the "many" side pointing at the "one" side. And many-to-many, where the crucial insight is that **a relational database cannot store an M:N relationship directly** — it must become a third real entity, a **join table**, holding one row per pair. That join table almost always carries its own attributes (an enrollment's grade, an order-line's quantity) — the domain sentence just didn't say them out loud. Whenever you spot M:N, ask "what do I need to know *about this connection*?" — that answers what belongs on the join table.

Every entity needs a **primary key**: stable (never changes), unique, never reused. This creates the natural-key-vs-surrogate-key decision. A **natural key** (an email, an SSN, an ISBN) is meaningful but risky — real-world values change, get reused, or have messy formatting history, and every foreign key pointing at that value inherits the fragility. A **surrogate key** (an auto-increment int or a UUID) is stable by design because it corresponds to nothing in the real world — opaque, but safely opaque. The mature move is often both: surrogate as PK, natural value as a separate unique constraint. **Composite keys** (two or more columns together, like `(student_id, course_id)` on a join table) are correct for join tables but complicate anything that has to reference the row.

A **foreign key** is an enforceable promise: this row points at a real row over there, and the database will refuse to let that promise break — that's **referential integrity**. When you declare an FK you're also declaring policy for what happens on delete: `RESTRICT` (refuse to delete the parent if children exist — you cannot delete a member who still has books checked out), `CASCADE` (auto-delete children — deleting a post deletes its comments), or `SET NULL` (child's FK becomes null — an article's author leaves, `author_id` goes null). Read every cascade rule aloud as a business sentence before you commit to it; if it sounds alarming, it is.

**The workflow:** list the nouns → attach facts to each → draw connections and label cardinality → surface every M:N as an explicit join table → assign primary keys (default surrogate) → draw foreign keys with their `ON DELETE` policy. The most expensive mistakes at this level: stuffing a list into one column (fix: extract an entity), using a mutable natural key as a PK (fix: add a surrogate, keep the natural value as a unique constraint), forgetting the join table on M:N, and leaving foreign keys undeclared and "handled in the application" — a bet against every future migration script and admin tool that will ever touch the data.

**Prove it:** sketch an ER diagram of a familiar domain (a blog, a store, a library) — every entity with attributes, every relationship labeled with cardinality, every PK marked, every FK drawn as an arrow with its `ON DELETE` policy, every M:N resolved into an explicit join table, and one surrogate-vs-natural-key choice justified in a sentence.

---

## Level 2 — Normalization and the Shape of Truth

**Capability:** normalize a schema to 3NF and name, in plain English, exactly which anomaly each step removes.

**Concepts in this level's cluster:** normalization, 1NF (repeating groups), 2NF (partial dependency), 3NF (transitive dependency), BCNF, update anomaly, insertion anomaly, deletion anomaly, functional dependency, candidate key.

**Teaching.** Normalization is the discipline of making every fact live in exactly one place, so it can never contradict itself — there's no second copy to disagree with the first. You climb three forms, and each one is really the cure for one specific, concrete redundancy bug.

**1NF** kills repeating groups: no comma-separated lists, no `course1_id, course2_id, course3_id` column blocks. Every column holds one atomic value, and a candidate key exists. Before 1NF you literally cannot represent a fourth enrollment without restructuring the table, and you can't query across enrollments without an `OR` chain.

**2NF** applies only when your key is composite, and it kills **partial dependencies** — non-key columns that depend on only *part* of the composite key. In an `(student_id, course_id)` enrollments table, `student_name` depends only on `student_id`, not the whole key — that's a partial dependency, and the fix is to split it into its own `students` table.

**3NF** kills **transitive dependencies** — a non-key column that's really determined by another non-key column, not by the primary key directly. If `courses.department` determines `dept_building`, then `dept_building` doesn't really depend on `course_id`, it depends on `department`; split it into its own `departments` table. **BCNF** tightens 3NF slightly (every determinant must be a superkey), closing a narrow loophole that only matters with overlapping candidate keys — rare enough in application schemas that 3NF-by-default is the practical target, with BCNF as a thing you know exists.

The forms are just names for cures — what you actually need to *feel* are the three anomalies. An **update anomaly** is the same fact stored in two rows, updated in one, now silently contradicting the other — the most insidious because it's silent; nobody knows the 48th sticky note never got updated. An **insertion anomaly** is being unable to record a real fact without inventing an unrelated one — you can't add a course to the catalog without fabricating a fake student enrollment, because the schema coupled two independent concerns into one row. A **deletion anomaly** is deleting what you mean to delete and silently losing something else — the last student drops CS101, and with that row goes the fact that Prof. Okafor teaches it, because "who enrolled" and "who teaches" were smashed into one row.

3NF is a **practical default, not a moral ceiling.** Higher forms (4NF, 5NF) exist but rarely help production application schemas — they fragment data for anomalies you'll never hit. And critically: sometimes you'll deliberately stop before 3NF, or deliberately denormalize a 3NF table, because the read workload demands it. That is not a mistake if it's a *named* tradeoff with a sync strategy — it's the subject of Level 4. The mistake is unintentional redundancy nobody acknowledged.

**Workflow:** name the candidate key first (2NF analysis is meaningless without one) → check for repeating groups (1NF) → check for partial dependencies against the whole key (2NF, only relevant if key is composite) → check for transitive dependencies between non-key columns (3NF) → re-run the three anomaly checks on the result. Common pitfalls: normalizing past any real anomaly just to satisfy a formal rule; confusing a *derived* value (like `total_price = quantity * unit_price`, safe to compute on read) with true redundancy; over-splitting into joins nobody actually queries; and treating 3NF as morally superior to a deliberate, documented denormalization.

**Prove it:** take a deliberately messy wide table and normalize it step by step to 3NF, writing one sentence per step naming the exact anomaly that step removes, ending with the final tables and their keys.

---

## Level 3 — Model for the Access Pattern, Not the Domain

**Capability:** stop asking "what is the true shape of this domain?" and start asking "what does this feature read and write, and how often?"

**Concepts in this level's cluster:** access pattern, workload, read/write ratio, N+1 query problem, eager loading, lazy loading, contorted query.

**Teaching.** A schema is judged by how well it serves the queries that actually run against it, not by how faithfully it mirrors the domain. Normalization (Level 2) is a **write-side guarantee** — one fact, one place, atomic updates. But reads pay for it: a normalized schema scatters facts across tables, so rendering a product page might mean joining products, categories, sellers, images, and reviews. Denormalization tips the balance toward reads by duplicating data, at the cost of having to keep copies in sync (the whole subject of Level 4).

The **workload** — the actual set of queries a feature issues, at roughly their real frequencies — is what tells you where to sit on that spectrum, and it is not something you can guess by staring at the ER diagram. The exercise: enumerate the feature's screens/endpoints, write in plain English what data each needs, sketch the rough query, estimate frequency in orders of magnitude, and classify each as read-dominant or write-dominant. The **read/write ratio** that falls out of this is the single biggest signal for how far to denormalize — a public product page hit ten thousand times per sale tolerates heavy denormalization; a write-heavy ingestion pipeline queried quarterly should stay normalized.

The concrete smell to build a nose for is the **N+1 query problem**: one query fetches a list of N rows, then one more query runs *per row* to fetch related data — 21 queries to render 20 blog posts with author names, instead of 1 or 2. This is especially dangerous because ORMs hide it. Writing `post.author.name` inside a loop looks like an innocent property access, but if the author wasn't already loaded, the ORM issues a query right there — this is **lazy loading**, and in a loop it's how N+1 sneaks past code review invisibly. The fix is **eager loading**: tell the ORM up front to fetch authors together with posts (one join, or two bulk queries), so the number of round trips doesn't scale with list size.

A **contorted query** — one needing many joins, a subquery counting a huge set, or one that would trigger N+1 naively — on a *hot* path is a design signal demanding action (a denormalized column, a precomputed aggregate, a better index), not a ticket to file for later. The same contorted query on a *cold* path (a weekly admin export) can be perfectly acceptable — frequency, not raw slowness, is what should drive your attention.

**Workflow:** list the feature's screens/endpoints → write plain-English data needs for each → sketch the rough query → estimate frequency by order of magnitude → classify read vs. write → flag clean vs. contorted → for contorted hot-path queries, ask what schema change (denormalized column, precomputed aggregate, index) would fix it → record it all as a workload map. Pitfalls: designing the schema before knowing the queries; optimizing a cold path because it "looks slow" while a fast, frequent hot path goes unexamined; missing N+1 because the ORM's clean-looking code hides it; assuming reads dominate without measuring (write-heavy paths — ingest, audit, activity feeds — are easy to misjudge); and counting huge sets in a hot path instead of maintaining a precomputed counter.

**Prove it:** for a real feature, write its top 5–8 queries with rough frequencies, mark each read- or write-dominant, and flag each as clean or contorted (excessive joins, N+1, large-set counting) — no schema changes yet, just the workload map.

---

## Level 4 — Denormalization as a Deliberate Trade

**Capability:** denormalize with intent and defend it — naming exactly who pays the ongoing cost.

**Concepts in this level's cluster:** the four denormalization techniques (duplicated column, precomputed aggregate, collapsed JSON child, materialized view), sync ownership (application code / trigger / scheduled job / materialized view refresh), derived value vs. source of truth, staleness window.

**Teaching.** Denormalization is a loan, not a gift: the read savings are collected immediately, but the interest — keeping copies in sync — is charged on every relevant write, forever. There are four concrete techniques. **Duplicated column**: copy a fact where it doesn't logically belong to skip a join (a customer's display name copied onto every order). **Precomputed aggregate**: store a running count/sum/average instead of recomputing it (`orders_count` on the customer row). **Collapsed JSON child**: serialize a one-to-many relationship into the parent row (a product's images as a JSON array) — cheap to read whole, expensive to partially update (read-modify-write the whole array, with a collision risk under concurrent writers). **Materialized view**: the database maintains a precomputed query result — but it is not free; it needs an explicit or scheduled refresh, that refresh can lock, and during the refresh window the view is stale or unavailable depending on the engine.

**The bill doesn't expire.** Adding a duplicated column isn't a one-time change — it's a permanent synchronization obligation on every write path that touches the source value, for the rest of the system's life, including write paths that don't exist yet. Who owns keeping the copy in sync is a real spectrum: **application code** (most common, most fragile — works only if every write path remembers, and it's the write path you forgot that bites you); a **database trigger** (impossible to forget since it fires on every qualifying write, but invisible to anyone reading the application code, and it still fires — and costs something — on bulk operations); a **scheduled job** (the most honestly asynchronous — you've explicitly chosen a staleness window, but the job can fail silently or queue behind other work); a **materialized view refresh** (the database owns the mechanics, but you still own specifying when it refreshes and what happens to reads during the refresh).

The single most important distinction to classify explicitly: is this copy a **derived value** — recomputable from source data at any time, so drift is merely a stale cache you can repair with a reconciliation query — or has it become a **source of truth** — the authoritative record of a point-in-time fact (like a billing address snapshotted onto an order at purchase time) that cannot later be reconstructed from the current source, where drift is silent corruption, not a cache miss. Get this classification wrong and either you panic over a harmless stale cache, or worse, you let someone "correct" a source-of-truth snapshot and destroy the audit trail it existed to preserve.

The read/write ratio from Level 3 is the economic engine here: if a value is read a thousand times per write, sync cost is spread thin and denormalization is clearly worth it; if it's written nearly as often as it's read, the math gets much less favorable and may not be worth the complexity at all.

**Workflow:** name the hot read path exactly → pick the technique with the smallest sync surface → enumerate *every* write path by searching the codebase, not by memory (include background jobs, migrations, admin tools, cascades) → assign a named owner per write path → state the staleness window honestly (zero if same-transaction, N minutes if scheduled) → classify the value as derived or source-of-truth → write the trade note *before* writing code → require the sync to be tested before merge. Pitfalls: denormalizing without a named owner ("we'll keep it in sync" — who's "we"?); duplicating a value that should have stayed derived and then having no reconciliation path when it drifts; missing a write path — the admin panel, the bulk import, the raw SQL migration — that never runs through the synced application code; treating a materialized view as magically free; letting a documented cache silently become the unacknowledged source of truth once the underlying rows get cleaned up; and syncing across two non-transactional statements so a crash between them leaves the copies mismatched.

**Prove it:** for one read-heavy path, write a trade note: the technique, the read cost it removes, every write path that must now sync the copy, who owns each sync, the staleness window, and whether the value is recomputable or has become a source of truth.

---

## Level 5 — Relational vs. Document, and the Aggregate Boundary

**Capability:** choose the storage shape from the unit of change, per feature — not from familiarity or hype, and name the specific cost accepted either way.

**Concepts in this level's cluster:** aggregate, aggregate boundary, invariant, document model, relational model, polyglot persistence, hybrid (relational core + JSON columns), object-relational mismatch.

**Teaching.** The relational-vs-document decision comes down to one question: what data is read and written together as a unit? That unit is the **aggregate**: a cluster of data that (1) changes together, (2) shares exactly one consistency requirement — its **invariant** — and (3) is owned by exactly one transaction at a time. A shopping cart is a textbook aggregate: its invariant ("total = sum of line items") must hold after every write, and every write to the cart happens in one transaction. "All orders ever placed by customer 42" is *not* an aggregate — there's no single invariant spanning all of them, they're written across dozens of independent transactions, and they're queried across many cross-cutting dimensions (by date, by product category).

A **document store** rewards aggregate-shaped data with **join-free reads** — fetch the whole cart, customer snapshot, line items, all in one round trip, with atomicity within the document for free. The costs are real and must be named: cross-document consistency is gone (the database will not stop a cart from embedding a product price that's since changed elsewhere — that reference is a snapshot now, not a live link, whether you meant it to be or not); cross-dimension queries get expensive (scanning millions of order documents to find "all orders shipped to Germany" instead of hitting an indexed column); and schema flexibility is double-edged — "schema-less" really means "your schema lives in application code," and if you don't enforce it there, you get silent field-naming drift across documents that no constraint ever catches.

A **relational store** rewards **ad-hoc integrity and cross-cutting queries** — the database enforces foreign keys itself, refusing an order-line that points at a nonexistent product, refusing to delete a product with live order-lines. The costs: join cost on every compound read (usually cheap with indexes, but real at scale — this is exactly why Level 4 exists); schema rigidity (adding a column is safe, but changing or removing one on a live table is a serious exercise — see Level 9); and the object-relational mismatch (assembling rows back into nested objects, and vice versa, is never entirely free, especially for deeply nested or polymorphic structures — see Level 7).

Resist making this a religion for the whole system. The mature default is the **hybrid**: a relational core (normalized columns, enforced FKs, strong invariants) plus JSON columns for the schema-loose, cross-cutting-rare edges — a `products` table with relational `id/name/price/category_id` and a `metadata` JSON column carrying a book's page count or a TV's HDMI-port count, attributes that would otherwise demand a polymorphic schema (Level 7) or a whole separate document store.

The mechanical test for the boundary: who writes this data (multiple independent writers without coordination means it's not one aggregate)? What's the invariant, stated as a real sentence, not "should be generally consistent"? Is the invariant satisfiable in a single transaction (if not, you've drawn the boundary wrong — split it)? Does reading this data almost always mean reading all of it (favors document) or is cross-cutting querying common (favors relational)? Note: the aggregate boundary is drawn by the *consistency requirement*, not by read convenience — embedding things because you usually read them together, when they're written by different processes, just hides a synchronization problem behind document-store convenience.

**Workflow:** list the domain's things → identify which change together in the same transaction → articulate one invariant sentence per cluster → test whether the invariant is satisfiable in a single transaction (if not, split the cluster) → classify each cluster as document/relational/hybrid based on primary access pattern and cross-cutting query frequency → name the specific cost accepted for every choice. Pitfalls: choosing by familiarity/hype instead of running the workflow; forcing cross-cutting analytics data into documents and then building a shadow reporting store to compensate; embedding an unbounded, ever-growing collection (a user's lifetime activity log) inside a document that then drags the whole history into memory on every read; assuming document atomicity crosses document boundaries (it usually doesn't — that's a saga, Level 10, or a relational transaction); ignoring lost FK enforcement without naming a compensation (soft-delete instead of hard-delete, snapshot instead of live reference); and over-embedding "for convenience" until a one-boolean check drags kilobytes of JSON.

**Prove it:** for a chosen domain, identify two aggregates and one explicitly-not-an-aggregate dataset; for each aggregate state its invariant and consistency requirement, recommend relational/document/hybrid, and name the specific cost accepted (lost FK enforcement, join cost, duplication, or schema rigidity).

---

## Level 6 — Modeling Change: Soft Deletes, Audit, and Time

**Capability:** design data that remembers, at the right level of rigor for what the entity actually needs.

**Concepts in this level's cluster:** hard delete vs. soft delete, tombstone, the soft-delete tax, audit log, append-only, valid-time, transaction-time, bitemporal, event sourcing.

**Teaching.** Most schemas store only the present — an `UPDATE` overwrites, a `DELETE` erases, and the past is gone unless you deliberately preserved it. This level teaches five increasing "stations" of history, and the discipline is picking the *lowest* one that actually satisfies the requirement.

**Hard delete** removes the row outright — clean, but no recovery, no history. **Soft delete** flags the row (`deleted_at` timestamp) instead of removing it, and this is the gateway lesson that recoverability is never free: it's the **soft-delete tax**. Every `SELECT` must remember `WHERE deleted_at IS NULL`, forever, per-developer, per-code-review — a silent bug waiting for the engineer who forgets it. Unique constraints break (a soft-deleted `user.email` still occupies the value, so re-registration fails — fixed with a **partial unique index** scoped to `WHERE deleted_at IS NULL`). Foreign keys pointing at soft-deleted rows become ambiguous in joins. Indexes bloat with tombstones. And every aggregate report (`COUNT`, `SUM`) must remember the filter or silently over-count.

**Append-only audit logging** is a different move entirely: keep a separate table that only ever gets new rows inserted, never updated or deleted — this immutability is what makes it tamper-evident. It typically stores entity_id, operation, changed_by, changed_at, and old/new JSONB snapshots, populated by a trigger (atomic with the mutation, but invisible in application code) or an application hook (visible but more easily forgotten, especially by raw SQL that bypasses the ORM). The database role the application uses should have *only* INSERT on this table — no UPDATE, no DELETE — or the whole point of immutability evaporates.

The conceptual trap that catches almost everyone the first time: there are two entirely separate meanings of "when." **Valid-time** is when a fact was true *in the real world* — a price effective March through June. **Transaction-time** is when the database *learned* the fact — recorded March 2nd, possibly backdated. A schema tracking only one axis cannot answer questions that need both — "what did our system believe on March 12, about the price that was in effect on December 15?" needs both a valid-time range and a transaction-time range simultaneously. A **bitemporal** model tracks both (`valid_from`/`valid_to`, `recorded_from`/`recorded_to`) and is the only structure that can answer that compound question. The cost is real: every query gains two range predicates, and every update becomes "close the current version, open a new one" atomically.

**Event sourcing** is the most ambitious form: the stream of state-changing events *is* the source of truth, and current state is derived by replaying or projecting that stream. You get a complete, immutable history by definition and can rebuild state at any point in time — at the cost of needing either expensive replay or a maintained (eventually-consistent) projection for "current state" queries, and an event schema that's brutally hard to correct once wrong, since events are supposed to be immutable facts.

The discipline across all five stations: ask honestly whether deletion needs to be recoverable (soft delete), whether changes need a trail for compliance/debugging (audit log), and whether *ordinary application code* — not just an auditor — needs "what was true as of date X" as a first-class query (temporal/bitemporal). If none of those come up, hard delete or a simple audit log is sufficient, and reaching for bitemporal or event sourcing "just in case" is expensive debt with no equity.

**Workflow:** ask "does deletion need to be recoverable?" and if yes, enumerate the tax immediately (every query needing the filter, every unique constraint needing a partial index, every FK relationship needing a join decision) → ask "do changes need an audit trail?" and if yes, design the append-only table with tight write privileges and a retention policy → ask "does the application itself need to query historical state?" and if yes, decide valid-time vs. bitemporal → pick the minimum level that satisfies the actual requirement and write the verdict down. Pitfalls: soft-deleting every table reflexively "just in case"; breaking unique constraints with tombstones and only noticing via support tickets; a "mutable" audit log with UPDATE/DELETE privileges that defeats its own purpose; conflating valid-time and transaction-time into one `updated_at` column and losing the ability to reconstruct what the system used to believe; adopting event sourcing where a simple latest-value table would do; and forgetting that soft-deleted rows leak into aggregate reports until a billing reconciliation catches the discrepancy.

**Prove it:** design three increasing levels of history for one entity — (1) a soft-delete scheme listing every place a query/constraint must account for the flag, (2) an append-only audit table capturing who/what/when, (3) a bitemporal version distinguishing valid-time from transaction-time with one example query only it can answer — ending with a one-sentence verdict on which level the entity actually needs.

---

## Level 7 — Polymorphism, Hierarchies, and Hard Relationships

**Capability:** model the relationships the textbook one-to-many doesn't cover, pricing the integrity and traversal cost of every real option.

**Concepts in this level's cluster:** polymorphic association (exclusive arc, per-type tables, generic type+id), relational inheritance (single-table, class-table, concrete-table), tree/graph storage (adjacency list, materialized path, nested set, closure table).

**Teaching.** Some relationships genuinely resist a clean foreign key. A comment that can attach to a post, a photo, or a profile is a **polymorphic association**, and there are exactly three ways to model it, each pricing integrity differently. The **exclusive arc** keeps a separate nullable typed FK per target type plus a check constraint enforcing exactly one is set — the database enforces every FK fully and the constraint prevents ambiguity, at the cost of column sprawl that grows (and requires a migration) with every new target type. **Per-type tables** (one `post_comments`, one `photo_comments`, etc.) keep every FK fully enforced with zero nullable columns and full self-documentation, at the cost that any cross-type query ("all comments by user 42") needs a UNION across every table, which must be updated whenever a type is added. **Generic type+id** stores a `commentable_type` string plus a generic `commentable_id` — infinitely extensible with zero schema migrations for new types, but **the database cannot enforce this as a foreign key at all** — there's no mechanism for a conditional FK across arbitrary tables, so all referential integrity (validating existence on write, cascading on delete, handling stale references on read) moves entirely into application code, which fails in ways schema constraints never do. Before reaching for any of these, ask whether you're actually missing an entity — sometimes "a Commentable" is a real abstraction that deserves to be modeled as a first-class entity with a standard FK.

**Relational inheritance** models an entity that *is* one of several subtypes (credit-card payment, bank-transfer payment, crypto payment sharing amount/status/created_at but differing in type-specific fields). **Single-table inheritance** puts every subtype in one wide table with a discriminator column and nullable subtype-specific columns — no joins, trivial ORM mapping, but the table fills with nulls whose meaning depends on the row's type, and per-subtype constraints are hard to express cleanly; right for shallow, narrow inheritance where cross-type queries dominate. **Class-table inheritance** keeps shared fields in a base table joined to per-subtype tables holding only that subtype's fields — clean, fully constrained, self-documenting, at the cost of a join whenever you need the full subtype view; right when subtypes have substantial unique fields and within-subtype reads dominate. **Concrete-table inheritance** gives each subtype its own fully independent table with no shared base — zero joins within a type, but shared columns (amount, status, created_at) are duplicated across every table, cross-type queries need a UNION, and a FK from elsewhere pointing at "any payment" can't be enforced (you're back in polymorphic-association territory); right when subtypes are truly independent entities that only coincidentally share a few fields.

**Trees and graphs** face the same shape of choice, priced against three operations: read a subtree, write/move a node, ask ancestry. **Adjacency list** (each node stores its parent's ID) is the simplest and most intuitive — trivial single-row inserts and moves, but subtree reads need a recursive CTE, which gets expensive on deep, hot trees. **Materialized path** (each node stores the full root-to-self path as a string) turns subtree reads into a fast prefix-index scan, but moving a node means bulk-updating every descendant's path string — a costly and crash-fragile write. **Nested set** (left/right bound integers per node) makes both subtree and ancestry reads pure, fast range queries with no recursion, but any insert or move requires renumbering large swaths of the table, which serializes badly under concurrent writes. **Closure table** (a separate table storing every ancestor-descendant pair, including self-pairs at depth zero) makes every query — subtree, ancestors, depth — a simple join with no recursion or string parsing, and moves become clean delete-and-reinsert operations, at the cost of extra storage and more complex inserts (one path row per ancestor). Choose by asking what dominates: subtree reads and ancestry both frequent favors closure table; frequent moves rules out nested set; deep trees on a hot read path make plain adjacency-list recursion a liability.

Across both polymorphism and hierarchies, the unifying discipline is the same: enumerate the real options, price what the database can enforce versus what the application must, price the traversal/write cost against your actual dominant operation, pick the option whose specific weaknesses your system can absorb, and write the resulting obligation down in the schema itself — an unwritten obligation is one the next engineer will not know to honor.

**Prove it:** model one genuinely polymorphic relationship all three ways (exclusive arc, per-type tables, generic type+id), stating each one's integrity cost and what the database can and cannot enforce; separately, pick a hierarchy in the same domain and choose adjacency list / materialized path / nested set / closure table, justified by the dominant traversal pattern.

---

## Level 8 — Transactions, Isolation, and the Anomalies

**Capability:** construct each concurrency anomaly as a concrete two-transaction interleaving, and choose an isolation level per operation on purpose.

**Concepts in this level's cluster:** ACID, isolation level (READ UNCOMMITTED / READ COMMITTED / REPEATABLE READ / SERIALIZABLE), dirty read, non-repeatable read, phantom read, write skew, MVCC, snapshot isolation, vacuum, explicit lock, uniqueness constraint as a sharper tool, optimistic concurrency.

**Teaching.** A transaction promises **ACID**: atomicity (all-or-nothing), consistency (constraints hold), isolation (concurrent transactions don't corrupt each other), durability (a commit survives a crash). Atomicity, consistency, and durability are essentially binary and not tunable. **Isolation is the one dial you actually turn**, and it's calibrated against four concrete anomalies you must be able to construct as a step-by-step two-transaction timeline, not just recite.

A **dirty read**: T1 updates a row but hasn't committed; T2 reads that uncommitted value; T1 then rolls back — T2 acted on data that officially never existed. Prevented starting at **READ COMMITTED**. A **non-repeatable read**: T2 reads a row, T1 commits an update to that same row, T2 re-reads it and gets a different value mid-transaction — its own calculation is now internally inconsistent. Prevented at **REPEATABLE READ**. A **phantom read**: T2 runs a `WHERE` query, T1 commits an insert or delete matching that predicate, T2 re-runs the same query and gets a different *set* of rows — the phantom is a row that appeared (or vanished) between two identical scans. In the SQL standard, only **SERIALIZABLE** prevents this (standard REPEATABLE READ does not). **Write skew** is the subtlest and the one most engineers have never named: two transactions each read the same shared state, each independently conclude their own write is safe, and their combined writes violate an invariant neither one violated alone — the canonical case being two doctors each seeing "2 on call, safe for me to clock out," both clocking out, leaving zero. Write skew is **not** prevented by REPEATABLE READ or even by snapshot isolation — it requires SERIALIZABLE or an explicit lock.

Real engines diverge from the textbook locking model. Most modern databases use **MVCC** (multi-version concurrency control): rather than blocking readers, the engine keeps multiple versions of each row, so readers see a consistent snapshot as of their transaction's start without ever blocking writers, and writers never block readers. This naturally implements **snapshot isolation** — each transaction sees the database as it was when the transaction began. Snapshot isolation prevents dirty reads, non-repeatable reads, *and* phantoms (nothing new enters your frozen snapshot) — but **it still permits write skew**, because it only detects conflicts on rows actually *written* by both sides, not on rows merely *read* by one and written by the other. This produces a real naming hazard: PostgreSQL's "REPEATABLE READ" is implemented as snapshot isolation, which is stronger than the SQL standard's REPEATABLE READ (no phantoms) but weaker than SERIALIZABLE (write skew still gets through) — the label does not tell you write skew is possible. PostgreSQL's actual SERIALIZABLE uses Serializable Snapshot Isolation (SSI), which detects the dangerous read-write dependency pattern optimistically and aborts one transaction rather than blocking — meaning any code running at SERIALIZABLE must have retry logic for serialization failures, non-negotiably. A side operational note: because MVCC keeps old row versions alive for any active snapshot, a long-running transaction — even a read-only one left open — holds back **vacuum** cleanup, causing table and index bloat.

Before reflexively raising the isolation level, reach for a sharper, cheaper tool. A **uniqueness constraint** enforces an invariant like "only one active subscription per user" at every isolation level, for every write path, forever — sharper than any transaction-level setting. An **explicit lock** (`SELECT FOR UPDATE`) serializes access to exactly the rows an invariant depends on, without paying the cost of SERIALIZABLE across the whole transaction. The hierarchy, sharpest to broadest: schema constraint → explicit row lock → SERIALIZABLE isolation (with retry logic) → re-architecting so a single serialized writer owns the invariant entirely.

**Workflow:** name the invariant the operation must protect, as a sentence → identify which reads feed the write decision → classify the threat (does another transaction changing a re-read row matter? does a range-based count/existence check matter? do two concurrent copies reading a shared invariant and writing different rows matter?) → choose the minimum-sufficient response (a constraint, an explicit lock, or an isolation level) → state the concurrency cost (contention, abort/retry rate) → write the reasoning down in the code. Pitfalls: assuming REPEATABLE READ (or snapshot isolation) stops write skew — it does not; defaulting every transaction to SERIALIZABLE and eating the throughput cost when READ COMMITTED would've been fine; using SERIALIZABLE where a plain UNIQUE constraint would do the job more cheaply and more permanently; forgetting retry logic on SERIALIZABLE code paths, so serialization failures surface as raw user-facing errors; holding a transaction open across a slow network call (a payment API, a third-party lookup), needlessly extending lock/snapshot duration; and assuming isolation-level names mean the same thing across engines — MySQL's REPEATABLE READ and PostgreSQL's REPEATABLE READ are implemented differently and diverge on what they actually prevent.

**Prove it:** write out, as two-transaction timelines, a dirty read, a non-repeatable read, a phantom read, and a write skew, each labeled with the lowest isolation level that prevents it; then take one real operation, choose its isolation level, and justify the concurrency-vs-correctness trade, noting whether a constraint or explicit lock would serve better.

---

## Level 9 — Zero-Downtime Migration of a Live Model

**Capability:** change a schema under live production traffic, with every step additive and reversible until the very last one.

**Concepts in this level's cluster:** expand-contract (parallel-change), dual-write, backfill, shadow read, feature-flagged cutover, contract, destructive lock, online DDL, runbook.

**Teaching.** Every model you ship will eventually be wrong, and the expensive version of "wrong" is a schema you must change while it's serving live traffic. The pattern that makes this safe — **expand-contract**, also called parallel-change — has one governing rule: every step is additive and independently reversible until the very last one. **Expand**: add the new shape (a column, a table, an index) without removing or renaming anything; existing rows and queries are entirely unaffected because they don't reference the new shape yet. If a NOT NULL is eventually required, add the column nullable now and add the constraint only after every row has a value. **Dual-write**: update the application so every write path updates both the old and new shapes — this must be *exhaustive*; a single missed write path (a background job, an admin tool, a raw-SQL migration script) is a silent gap that surfaces later as a mismatch. **Backfill**: populate historical rows that predate the dual-write deploy, in small throttled batches — never one giant UPDATE, which takes long-duration locks or floods replication; batch by primary-key range with a sleep between batches, monitoring replication lag as you go. **Shadow read**: read from the new shape in production on real traffic, compare silently against the authoritative old-shape result, log any mismatch, and ramp the sampled percentage up as the mismatch rate drops to and holds at zero — this is where you actually catch the backfill bug that missed a timezone conversion or the dual-write path that forgot a soft-deleted edge case. **Flagged cutover**: only now flip a feature flag making the new shape authoritative for reads — a runtime switch, not a deploy, so rollback is instant. **Contract**: only after the new shape has been authoritative long enough and you've confirmed via codebase search *and* query logs that nothing reads the old shape anymore, remove it — this is the one irreversible step, and the reason every prior step staye[truncated]

The reason old-path-stays-authoritative matters: the old path has months of production validation behind it; the new path has your unit tests and a backfill script. Making the new path authoritative too early means any latent bug becomes a customer-facing incident instead of a quiet log entry.

Underneath all of this sits engine-specific, version-specific knowledge you cannot skip: some DDL is a cheap metadata-only operation (adding a nullable column in modern Postgres), while other DDL takes a full table-rewriting **destructive lock** that freezes reads and writes for its duration (adding a NOT NULL column without a default on an older engine, or certain column-type changes). The discipline is to look up, before running any DDL on a live table, exactly what lock it takes on your specific engine version — and if it's destructive, either use an online/concurrent variant (`CREATE INDEX CONCURRENTLY`), use a shadow-table-copy tool (gh-ost, pt-online-schema-change) that swaps a rebuilt table in via rename, or schedule it for the lowest-traffic window.

The deliverable mindset throughout is a **runbook**: a written plan with the explicit rollback action beside *every* step, verified to actually be executable, so an on-call engineer at 3am is reading instructions and executing them rather than reasoning through semantics under pressure. A migration is a duration measured in deployments, not a moment — the system must be correct running old code, a mix of old and new, and pure new code, at every point along the way.

**Workflow:** name the change precisely in one sentence → search the codebase for every write path (scope of dual-write) → search for every read path (scope of cutover and shadow-read coverage) → draft all six steps with rollbacks → flag every DDL step's lock type and avoidance strategy → deploy Expand, verify, hold a traffic cycle → deploy Dual-write, verify both shapes populate, hold a cycle → run the throttled Backfill, monitoring replication lag → deploy Shadow read, ramp 1%→10%→50%→100% as mismatches resolve to zero → flip the cutover flag, watch error rate/latency for 15 minutes → hold the dual-write for a full traffic cycle as a free rollback window → deploy Contract only once codebase search and query logs both confirm the old shape is unreferenced. Pitfalls: a "fast flip" one-step rename with no parallel period at all; an unthrottled single-statement backfill that saturates replication and pages the whole on-call rotation; skipping shadow reads because "the test suite covers it" — staging data never fully represents production's edge cases; contracting before every reader (including that once-weekly billing reconciliation job) has actually migrated; running destructive DDL on a hot table at peak traffic; a runbook with no rollback column, turning "what do we do if step 4 fails?" into a live argument during an incident; and forgetting a write path entirely — discovered only weeks later when a stale-data report surfaces.

**Prove it:** write a full expand-contract migration runbook for a real schema change — every step in order with its explicit rollback action beside it, flagging any step that takes a destructive lock on your engine and how you avoid or sequence around it.

---

## Level 10 — Consistency Across Services, and the Schema as Lasting Contract

**Capability:** hold correctness together once the data no longer lives in one database that can wrap everything in a single ACID transaction.

**Concepts in this level's cluster:** saga, compensating action, pivot transaction, orchestration vs. choreography, dual-write problem, transactional outbox, at-least-once delivery, idempotency, dedup key, eventual consistency (as a UX contract), schema contract, backward compatibility, event versioning.

**Teaching.** A single ACID transaction cannot span services — no shared lock manager, no shared commit. Two-phase commit exists but is an availability liability at production scale (every participant must lock across a network hop; one slow node blocks everyone). The answer is not to resurrect distributed transactions — it's to accept there's no global atomicity and design explicitly for the failures that follow, using a **saga**: a sequence of local transactions, one per service, each paired with a **compensating action** — a new, forward-direction transaction that *semantically* undoes the prior step's business effect (a refund, not a rollback; the original transaction already committed and the past is immutable). Compensations must be designed alongside each step *before* the saga ships — a step with no writable compensation either needs redesigning or needs to be marked explicitly as a **pivot transaction**: an irrevocable step (an email sent, a trade submitted) after which the saga can only go forward, retrying until it succeeds. Sagas have no automatic rollback — only forward recovery (retry) or backward recovery (run compensations in reverse for steps that already succeeded).

You drive the saga one of two ways. **Orchestration**: a central coordinator explicitly calls each step and decides on compensations when one fails — business logic lives in one readable place, and a crash mid-saga leaves it durably "stuck" at a known step, resumable on recovery; this is the manageable failure mode. **Choreography**: each service reacts to events from the previous step with no central coordinator — loosely coupled and easy to extend by just adding a new subscriber, but nobody owns the full saga state, so a missed compensation event leaves silent, undetected inconsistency that can only be found by a reconciliation job; this is the harder-to-manage failure mode, and choreography systems often grow a "saga tracker" that is orchestration in disguise. Use choreography for simple linear flows with a team comfortable reading distributed logs; use orchestration for anything with conditionals, complex branching, or where step-by-step auditability matters.

Publishing an event as a follow-up statement after a database commit is the **dual-write problem**: the commit and the publish are not atomic, so a crash between them either loses the event entirely or announces a change that was never persisted — and at production scale, this eventually happens. The fix is the **transactional outbox**: write the domain change *and* an outgoing-event row in the *same local transaction*, so both commit or neither does. A separate relay process (polling, or a change-data-capture consumer on the replication log) reads unpublished outbox rows and publishes them, marking them sent — guaranteeing **at-least-once delivery**, which necessarily means duplicates are possible if the relay crashes after publishing but before marking sent.

At-least-once delivery means every consumer must be **idempotent** — processing the same event twice must produce the same net effect as processing it once. Some operations are naturally idempotent (setting a status to a fixed value, an upsert). Operations that aren't (inserting a new row, charging a card, sending an email) need an explicit **dedup key**: the consumer checks a `processed_events` table for the event's own id before acting, and if found, skips — the check-and-record must happen atomically in the *same local transaction* as the domain write, in the *same database*, or you've just recreated the dual-write problem one layer down.

**Eventual consistency** should never be presented as an apology — it's a contract, stated in concrete terms: what's immediately consistent (a user's own order history), what's eventually consistent (a product's displayed inventory count), the staleness window in real units ("up to 30 seconds"), the user-visible consequence during that window, and the recovery path when the window causes a conflict ("sold out" message with alternatives). Writing this contract is a forcing function — if you can't name the staleness window, you haven't measured it; if you can't name the recovery path, you haven't designed one.

The synthesis that gives this level its name: the schema and the events it emits are the most durable contract in the system, outliving the framework, the language, and the team that wrote them. The rules: **add fields, never repurpose their meaning** (a new `archived_at` column, not overloading `status` with a new value that changes what existing consumers' pattern-matching assumes); **deprecate before removing**, with a real migration window; **version events explicitly** (a `version` field in every payload, incrementing on any backward-incompatible change, with the relay publishing both versions during the transition and dropping the old one only once every known consumer has migrated); and **treat the schema like a public API** — the same rigor you'd apply to an external customer-facing API applies to a shape three of your own internal services silently depend on.

**Workflow:** map the operation into named local steps, one per service → write the compensation for every reversible step and mark pivot steps explicitly → choose orchestration or choreography and document the partial-failure states each leaves → design the outbox per publishing service (table shape, relay mechanism, dead-letter handling) → design idempotency per consuming service (dedup key, same-transaction atomicity, retention window) → write the eventual-consistency contract in plain English → write the versioning rule for the schema and its events → assemble all of this into one consistency dossier → walk every step asking "what if this fails permanently?" and "what if this succeeds but the message is delayed or duplicated?" Pitfalls: reaching for a distributed transaction (2PC) instead of accepting local-only atomicity and designing real compensations; a saga with a compensation that's really just "delete the row" and ignores downstream dependents, or with no compensation at all ("we'll figure it out if it happens"); dual-writing data and events without an outbox; a non-idempotent consumer under at-least-once delivery producing duplicate reservations on a broker retry; hiding eventual consistency from product and users until the first stale-data complaint gets treated as a bug instead of a known, designed tradeoff; repurposing an existing field's meaning instead of adding a new one; and shipping an unversioned event that a schema change silently breaks for every consumer still expecting the old shape.

**Prove it:** produce an end-to-end consistency dossier for a multi-service operation — the saga as ordered local transactions each paired with its compensation; an orchestration-vs-choreography choice with its partial-failure states; an outbox design showing the atomic local write; a consumer idempotency scheme naming the dedup key and where it lives; a plain-English eventual-consistency contract for product; and a versioning rule so a future team can evolve the schema and events without a rewrite.

---

## Glossary

- **ACID** — Atomicity, consistency, isolation, durability: the four guarantees a transactional database provides.
- **Access pattern** — The set of queries a feature actually issues against the schema, at roughly their real frequencies.
- **Adjacency list** — A tree encoding where each node stores its parent's ID; simple writes, recursive-query reads.
- **Aggregate** — A cluster of data that changes together, has one consistency requirement, and is owned by one transaction.
- **Aggregate boundary** — The line separating what belongs inside one aggregate from data better kept separate.
- **Append-only** — A modeling style where facts are only ever inserted, never updated or deleted; preserves an immutable history.
- **At-least-once delivery** — A messaging guarantee that an event will be delivered at least once, implying possible duplicates.
- **Attribute** — A single fact stored about an entity; maps to a column or field.
- **Audit log** — A record of who changed what and when; most useful append-only and immutable.
- **Backward compatibility** — Evolving a schema/event so existing consumers keep working unmodified, typically by adding fields rather than repurposing or removing them.
- **Backfill** — Populating a newly added column/table with data derived from existing rows, ideally in small throttled batches.
- **BCNF** — A stricter variant of 3NF requiring every determinant to be a candidate key.
- **Bitemporal** — Tracking both valid-time and transaction-time so you can ask what the system believed, as of a given date, about a fact true during a given period.
- **Candidate key** — Any minimal column set that uniquely identifies rows.
- **Cardinality** — How many of one entity relate to how many of another: 1:1, 1:N, or M:N.
- **Choreography** — Saga coordination where each service reacts to events with no central coordinator.
- **Class-table inheritance (CTI)** — A base table joined to per-subtype tables; clean constraints, join cost.
- **Closure table** — A table storing every ancestor-descendant pair in a tree; fast joins for subtree and ancestry queries.
- **Compensating action** — A new transaction that semantically undoes a prior saga step's business effect.
- **Composite key** — A primary key made of two or more columns together.
- **Concrete-table inheritance** — A fully independent table per subtype with no shared base table.
- **Consistency (ACID)** — A committed transaction leaves the database satisfying all defined constraints.
- **Contorted query** — A query needing excessive joins, large-set aggregation, or naive N+1; a design signal on a hot path.
- **Contract (migration)** — The final expand-contract step: removing the old shape once nothing reads or writes it.
- **Cutover** — The moment reads switch to the new shape in a migration, ideally behind a feature flag.
- **Dedup key** — A unique identifier a consumer records to detect and skip duplicate event deliveries.
- **Deletion anomaly** — Removing one fact silently destroys an unrelated fact sharing the same row.
- **Denormalization** — Deliberately duplicating or precomputing data for cheaper reads, at the cost of sync obligations.
- **Derived value** — A value computable from other stored data; drift is a stale cache, not corruption.
- **Destructive lock** — A DDL operation that blocks reads/writes for its duration.
- **Dirty read** — Reading another transaction's uncommitted data that may later roll back.
- **Document model** — Data stored as self-contained nested documents, optimized for join-free reads/writes of an aggregate.
- **Dual-write** — Writing the same change to two destinations; fragile without shared atomicity.
- **Dual-write problem** — Committing a database change but separately, non-atomically, publishing an event — the two can diverge.
- **Eager loading** — Fetching related data up front to avoid N+1.
- **Entity** — A distinguishable thing in the domain you store data about; becomes a table or document.
- **Eventual consistency** — Replicas/services converge to a consistent state after a bounded delay rather than instantly; should be stated as a concrete contract, not an apology.
- **Exclusive arc** — A polymorphic technique using multiple nullable typed FKs plus a constraint enforcing exactly one is set.
- **Expand-contract** — A safe migration pattern: add the new shape, run both in parallel, remove the old shape last. Also called parallel-change.
- **Explicit lock** — A deliberately acquired lock (e.g. `SELECT FOR UPDATE`) serializing access where isolation level alone is insufficient.
- **Feature flag** — A runtime switch toggling a code/data path without a deploy; gates migration cutovers.
- **First normal form (1NF)** — Each column holds one atomic value; no repeating groups.
- **Foreign key** — A column referencing another table's primary key; an enforceable promise the referenced row exists.
- **Functional dependency** — Knowing one column's value determines another's.
- **Hard delete** — Physically removing a row.
- **Idempotency** — Processing the same operation/event multiple times has the same effect as once.
- **Insertion anomaly** — Being unable to record one fact without inventing an unrelated one.
- **Invariant** — A consistency rule that must always hold for an aggregate.
- **Isolation level** — The setting controlling how much of concurrent transactions' in-progress state is visible to others.
- **Join table** — An intermediary table resolving an M:N relationship into two 1:N relationships.
- **Materialized path** — A tree encoding storing each node's full root-to-self path as a string; fast prefix reads, costly moves.
- **Materialized view** — A stored, precomputed query result the database or app refreshes on schedule or on write.
- **MVCC** — Multi-version concurrency control; keeps row versions so readers get a consistent snapshot without blocking writers.
- **N+1 query problem** — Fetching a list with one query, then one more query per row, instead of a small fixed number.
- **Natural key** — A primary key drawn from real-world data (email, SSN); risky because such values change or get reused.
- **Nested set** — A tree encoding using left/right bound integers per node; fast range-query reads, expensive renumbering writes.
- **Non-repeatable read** — Re-reading the same row mid-transaction and getting a different value.
- **Normalization** — Arranging data so each fact lives in exactly one place.
- **Optimistic concurrency** — Detecting write conflicts at commit time rather than locking up front.
- **Orchestration** — Saga coordination where a central coordinator drives each step.
- **Parallel-change** — Another name for expand-contract, emphasizing old/new shapes running simultaneously.
- **Partial dependency** — A non-key column depending on only part of a composite key.
- **Phantom read** — Re-running the same WHERE clause and getting a different row set due to a concurrent insert/delete.
- **Pivot (transaction)** — An irrevocable saga step after which the saga can only proceed forward.
- **Polymorphic association** — A relationship where a reference can point to rows in several different entity tables.
- **Precomputed aggregate** — A stored running total/count maintained to avoid recomputing it on read.
- **Primary key** — The attribute(s) uniquely identifying a row; must be stable, unique, never reused.
- **READ COMMITTED** — Prevents dirty reads; allows non-repeatable and (per standard) phantom reads.
- **READ UNCOMMITTED** — Allows dirty reads; rarely used intentionally.
- **Referential integrity** — The guarantee every foreign key points to a row that actually exists.
- **Relational model** — Data in normalized tables connected by keys; optimized for integrity and ad-hoc queries.
- **Relationship** — A connection between entities, characterized by cardinality.
- **REPEATABLE READ** — Forbids dirty and non-repeatable reads; phantom/write-skew behavior varies by engine.
- **Runbook** — A step-by-step operational plan with an explicit rollback action beside every step.
- **Saga** — A sequence of local transactions across services linked by compensating actions.
- **Schema contract** — The durable agreement a schema and its events represent to all consumers; outlives any individual code.
- **Second normal form (2NF)** — Eliminates partial dependencies on a composite key.
- **SERIALIZABLE** — The strictest isolation level; equivalent to some serial execution order; prevents all four anomalies.
- **Shadow read** — Reading from both old and new paths and comparing, without affecting the caller, to verify a migration before cutover.
- **Single-table inheritance (STI)** — All subtypes in one wide table with nullable subtype-specific columns.
- **Snapshot isolation** — An MVCC-based level giving each transaction a consistent start-of-transaction snapshot; prevents dirty/non-repeatable/phantom reads but not write skew.
- **Soft delete** — Flagging a row as deleted (`deleted_at`) rather than removing it; recoverable but taxes every query, constraint, and index touching the table.
- **Source of truth** — The authoritative copy of a fact; a duplicated value that becomes one means drift is silent corruption, not a stale cache.
- **Staleness window** — The period during which a denormalized copy or cache may lag its source.
- **Surrogate key** — A generated identifier (auto-increment, UUID) with no business meaning, used as a stable primary key.
- **Temporal data** — Data modeled with time as a first-class dimension so historical states can be queried directly.
- **Third normal form (3NF)** — Eliminates transitive dependencies between non-key columns.
- **Tombstone** — The marker left by a soft delete or a distributed-store deletion, preventing reappearance.
- **Transaction** — A group of operations that commit or roll back as one atomic unit.
- **Transaction-time** — When the database recorded that it knew a fact, distinct from when the fact was true in the world.
- **Transactional outbox** — Writing the domain change and an outgoing-event row in the same local transaction, with a relay publishing separately.
- **Update anomaly** — The same fact stored in multiple rows, updated in one but not the others, producing a contradiction.
- **Valid-time** — The period during which a fact was actually true in the real world.
- **Workload** — The full aggregate of a system's access patterns, including their relative frequencies and read/write ratio.
- **Write skew** — Two transactions each reading shared state, each writing safely in isolation, together violating an invariant neither saw alone. Prevented only by SERIALIZABLE or an explicit lock.
- **Zero-downtime migration** — A schema change executed without offline time or blocked traffic, typically via expand-contract.
