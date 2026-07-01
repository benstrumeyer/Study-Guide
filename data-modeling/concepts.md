# Data Modeling & Consistency — The Schema Is the Contract That Outlives Everything

A guided ladder from first principles to architect-level synthesis. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle — a small deliverable that forces you to do the thinking, not just read about it. Work them in order; every rung assumes the vocabulary of the ones below it. The through-line: application code is rewritten constantly, but the data model is the layer everything else must agree with, so learning *where* to spend rigor — and where it is wasted — is the whole game.

---

## Rung 1 — [Beginner] Entities, Attributes, Relationships

**Cluster: turning a domain into a first-draft model**

Before any database exists, there is a story about the world: users place orders, orders contain line items, products have categories. Modeling is the act of turning that story into entities (the nouns), attributes (the facts about each noun), and relationships (how the nouns connect). The first real skill is reading cardinality correctly — is this one-to-one, one-to-many, or many-to-many — because many-to-many always hides a third entity, the join table, that the first-draft sentence didn't mention. The second skill is identity: every entity needs a primary key that is stable (never changes), unique (no two rows share it), and never reused, which is exactly why a natural value like an email address makes a treacherous key and a surrogate key (a generated id) is usually safer.

A foreign key is a promise written into the schema: this row over here points at a real row over there, and the database will refuse to let that promise break. Understanding that the database can *enforce* relationships — reject an order with no customer, refuse to delete a customer who still has orders — is the difference between a model that protects its own integrity and a pile of tables that merely hope the application behaves. At this rung you are not yet deciding when to bend these rules; you are learning to produce a clean, readable first draft that a teammate can critique.

**Handle:** Take a domain you know (a blog, a store, a library) and produce an entity-relationship sketch: every entity with its attributes, every relationship labeled with its cardinality, every primary key marked, and every foreign key drawn as an arrow. For each many-to-many, draw the join table explicitly. Note one place you chose a surrogate key over a natural one and say why.

---

## Rung 2 — [Beginner] Normalization and the Shape of Truth

**Cluster: making every fact live in exactly one place**

Normalization is a disciplined way of arranging data so that each fact is stored once and only once. The payoff is that a fact can never contradict itself, because there is no second copy to disagree with the first. You climb through the normal forms: first normal form removes repeating groups (no comma-separated list of phone numbers stuffed in one column); second normal form removes partial dependencies on a composite key; third normal form removes dependencies between non-key columns (a city's zip code does not belong in the orders table). Each step is really removing one species of redundancy.

The reason this matters is anomalies — the concrete bugs redundancy causes. An update anomaly is when the same fact lives in two rows and an update touches only one, so the data now lies. An insertion anomaly is when you cannot record a fact without inventing an unrelated one (you can't add a product because the schema demands an order). A deletion anomaly is when removing one fact silently destroys another (deleting the last order for a customer erases the customer's address, which lived only in that order row). Learning to see these three smells is how you feel, rather than memorize, why normalization exists. At this rung 3NF is your default destination — later rungs teach you when to leave it on purpose.

**Handle:** Take a deliberately messy flat table (one wide spreadsheet-style table with repeated and mixed data) and normalize it step by step to 3NF, writing one sentence at each step naming which anomaly that step removes. End with the final set of tables and their keys.

---

## Rung 3 — [Novice] Modeling for the Access Pattern

**Cluster: stop modeling the domain, start modeling the workload**

A model is not judged in the abstract; it is judged by how well it serves the queries that will actually run against it. The pivotal shift at this rung is to stop asking "what is the true shape of this domain?" and start asking "what does this feature read and write, and how often?" You enumerate the handful of queries a screen or endpoint needs, then check whether the schema answers them without contortions — without ten joins, without fetching a thousand rows to count them, without a query per item in a list. That last smell has a name, the N+1 query problem: one query to fetch the list, then one more query for each row, turning a single screen into hundreds of round trips.

This reframes normalization as a position on a spectrum rather than a law. A fully normalized model optimizes for write correctness: one fact, one place, no contradiction. A denormalized model optimizes for read speed: the data is pre-shaped so the query is cheap, at the cost of duplicating facts. Neither is "right" — the workload decides. A read-heavy dashboard that recomputes the same total a million times wants the total stored. A write-heavy ledger where every duplicate is a sync liability wants strict normalization. The skill is reading the workload's read/write ratio and its query shapes before touching the schema.

**Handle:** For a real feature, write down its top five to eight queries (read and write) with rough frequencies. For each, note whether the current or proposed schema serves it cleanly or forces a contortion (excessive joins, N+1, counting large sets). Mark which paths are read-dominant and which are write-dominant. No schema changes yet — just the workload map.

---

## Rung 4 — [Novice] Denormalization as a Deliberate Trade

**Cluster: duplicating data on purpose, and paying for it on purpose**

Once you can read a workload, you can denormalize with intent instead of by accident. The techniques are concrete: duplicate a column to skip a join (store the author's display name on the comment), precompute and store an aggregate (a running comment count, a cached order total), collapse a child collection into a JSON column when it is always read with its parent, or materialize a view that the engine refreshes for you. Each technique buys cheaper reads. Each sends the same bill: every duplicated fact is now a fact you must keep in sync on every relevant write, forever.

The discipline is naming, for each piece of duplication, exactly who owns the synchronization and what happens when it lags or fails. Application code can update both copies — but only if every write path remembers. A database trigger can do it transactionally but adds hidden behavior. A scheduled job can recompute aggregates but introduces a staleness window. A materialized view refresh has its own timing and locking cost. The sharpest distinction here is between a derived value that is always safe to recompute from its sources (so a drifted copy is merely a cache to rebuild) and a duplicated value that becomes a source of truth the instant you write it (so drift is silent corruption). Treat every denormalization as a loan and state its interest rate.

**Handle:** Take one read-heavy path from Rung 3 and propose a specific denormalization. Write a short trade note: the technique used, the read cost it removes, the exact write paths that must now keep the copy in sync, who owns that sync, the staleness window if any, and whether the duplicated value is recomputable or becomes a source of truth.

---

## Rung 5 — [Intermediate] Relational vs Document, and the Aggregate Boundary

**Cluster: choosing the storage shape from the unit of change**

The relational-versus-document choice is decided by one question: what data is read and written together as a unit? That unit is the aggregate — a cluster of data that changes together, shares a single consistency requirement, and is naturally owned by one transaction. An order with its line items, read and updated as one thing, is an aggregate; it maps beautifully to a single document. A catalog of products queried across a dozen independent dimensions (by price, by category, by supplier, by rating) is not an aggregate; forcing it into documents means duplicating and re-querying, and it is exactly what relational tables and ad-hoc joins were built for.

Document stores reward aggregate-shaped data with join-free single-read access, and punish you with duplication and the loss of cross-document foreign-key enforcement — the database will not stop a child document from pointing at a parent that no longer exists. Relational stores reward you with normalized integrity and flexible querying across any dimension, and charge you join cost and schema rigidity. The mature move is to find the aggregate boundary at the granularity of a feature and to recognize the common hybrid: a relational core for the entities that need integrity and cross-cutting queries, with JSON columns for the flexible, schema-loose edges (settings blobs, varied event payloads) that don't. This is a per-feature decision, not a religion you adopt for a whole system.

**Handle:** For a chosen domain, identify two aggregates and one set of data that is explicitly *not* an aggregate. For each aggregate, state the data that changes together and the single consistency requirement that defines its boundary. Recommend relational, document, or hybrid for each, and name the specific cost you are accepting (lost FK enforcement, join cost, duplication, or schema rigidity).

---

## Rung 6 — [Intermediate] Modeling Change: Soft Deletes, Audit, and Time

**Cluster: data that has history, not just a current state**

Most schemas store only the present: the current row, overwritten on every change, with the past discarded. This rung is about modeling data that remembers. The gateway technique is the soft delete — instead of removing a row you flag it (a `deleted_at` timestamp) — and the gateway lesson is that this innocent flag taxes the entire system: every query must now remember to exclude the dead, unique constraints no longer hold (you can't re-create a "deleted" username because the old row still occupies it), and indexes bloat with tombstones. Soft deletes are sometimes right, but they are never free.

From there you graduate to deliberate history. An audit log records who changed what and when, and the cleanest version is append-only: facts are inserted, never updated, so the record of the past is immutable and tamper-evident. Then comes genuinely temporal data, which separates two clocks: valid-time (when a fact was true in the real world — this price applied from March to June) and transaction-time (when the database learned it — we recorded that price on March 2nd). A system that must answer "what did we believe was true on this date?" needs both axes; this is bitemporal modeling, and event sourcing (storing the stream of changes as the source of truth and deriving current state from it) is its most ambitious form. The judgment is knowing when this history is a requirement worth its weight and when it is expensive overkill for data that only ever needs its latest value.

**Handle:** Pick one entity and design three increasing levels of history for it: (1) a soft-delete scheme, listing every place a query or constraint must now account for the flag; (2) an append-only audit table capturing who/what/when; (3) a bitemporal version distinguishing valid-time from transaction-time, with one example query that only the bitemporal version can answer. End with one sentence on which level this entity actually needs and why.

---

## Rung 7 — [Advanced] Polymorphism, Hierarchies, and Hard Relationships

**Cluster: the relationships the textbook one-to-many doesn't cover**

Real domains are full of relationships that resist the clean foreign key. A comment that can attach to a post, a photo, or a user is a polymorphic association, and there are three standard ways to model it, each with a different integrity cost: a set of nullable typed foreign keys with a check constraint enforcing exactly one is set (the exclusive arc — keeps FK enforcement, costs a column per type); a separate child table per parent type (clean but multiplies tables); or a generic `parent_type` plus `parent_id` pair (flexible, but the database cannot enforce it as a foreign key, so integrity moves into application code). Knowing which cost you can tolerate is the skill.

The same demand for judgment shows up in inheritance and in shape. Modeling a type hierarchy relationally offers single-table inheritance (one wide table with nullable columns, fast reads, weak constraints), class-table inheritance (a base table joined to per-subtype tables, clean but join-heavy), and concrete-table inheritance (a full table per concrete type, no joins but duplicated structure). Hierarchies and graphs have their own menu — adjacency list (simple, but recursive to traverse), materialized path (fast subtree reads, fragile on moves), nested set (fast reads, expensive writes), and closure table (flexible ancestor/descendant queries at the cost of a separate edge table). You choose by what the workload asks: read subtrees, write often, or query ancestry. And sometimes a relationship that won't fit is the model telling you the entities themselves are wrong and need splitting or merging.

**Handle:** Take a domain with a genuinely polymorphic relationship and model it all three ways (exclusive arc, per-type tables, generic type+id), writing the integrity cost of each and which the database can enforce. Separately, pick a hierarchy in the same domain and choose adjacency list, materialized path, nested set, or closure table, justifying the choice from the dominant traversal pattern.

---

## Rung 8 — [Advanced] Transactions, Isolation, and the Anomalies

**Cluster: what a transaction actually guarantees, concretely**

A transaction promises atomicity, consistency, isolation, and durability, but isolation is the one engineers misjudge most, because it is a dial, not a switch. The dial is calibrated against four anomalies, and you must be able to construct each as a concrete two-transaction interleaving rather than recite its name. A dirty read sees another transaction's uncommitted change that may roll back. A non-repeatable read re-reads the same row and gets a different value because someone committed an update in between. A phantom read re-runs the same `WHERE` and gets a different *set* of rows because someone committed an insert or delete matching the predicate. Write skew — beyond the SQL standard — is two transactions each reading a shared state, each deciding their write is safe, and the combination violating an invariant neither could see alone.

The four standard levels — READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE — are defined by which anomalies each forbids, but real engines diverge from the standard in ways you must know rather than assume. Many databases implement isolation with MVCC (multi-version concurrency control), giving each transaction a consistent snapshot so readers never block writers; snapshot isolation prevents some anomalies the standard would permit yet still allows write skew, which the label "repeatable read" might mislead you into thinking is impossible. MVCC also explains why a long-running transaction holds back the cleanup of old row versions. The mature skill is choosing a level per operation to trade concurrency against correctness — and knowing when an explicit lock or a plain uniqueness constraint is a sharper, cheaper tool than cranking the isolation level up.

**Handle:** Write out, as two-transaction timelines (step-by-step interleavings), a dirty read, a non-repeatable read, a phantom read, and a write skew. For each, name the lowest isolation level that prevents it. Then take one real operation from your domain, choose its isolation level, and justify the concurrency-versus-correctness trade — noting whether a constraint or explicit lock would serve better.

---

## Rung 9 — [Expert] Zero-Downtime Migration of a Live Model

**Cluster: changing the model under production traffic, reversibly**

Every model you ship will eventually be wrong, and the expensive version of "wrong" is a schema you must change while it is serving live traffic. The pattern that makes this safe is expand-contract, also called parallel-change, and its discipline is that every step is additive and independently reversible until the very end. You *expand* by adding the new shape alongside the old without removing anything. You *dual-write* so every change updates both old and new shapes, keeping them in lockstep. You *backfill* historical rows into the new shape in small, throttled batches that don't lock the table or saturate the database. You run *shadow reads* — read from the new path, compare against the old, and log mismatches — to prove the new shape is correct before anyone depends on it. Only then do you *cut over* reads behind a feature flag, and only once nothing reads the old shape do you *contract* it away.

The reason every step stays additive is that the old path remains alive and authoritative until the new one is proven, so you can abort at any stage with a flag flip rather than a panicked rollback. Underneath this sits hard, engine-specific knowledge: some schema changes are cheap and online while others take destructive locks that freeze the table, and you must know which is which on your engine and sequence around the dangerous ones (often by splitting one risky change into several safe ones). The deliverable mindset is a runbook — a step-by-step plan with the rollback action written next to each step — so a teammate can execute it at 3am without you. A migration is never a big-bang cutover; it is a sequence of small, observable, reversible moves.

**Handle:** Write a full expand-contract migration runbook for a real schema change (e.g., splitting a column, changing a key, extracting a table). List every step in order — expand, dual-write, backfill (with batching/throttling), shadow-read verification, flagged cutover, contract — and write the explicit rollback action beside each step. Flag any step that takes a destructive lock on your engine and how you avoid or sequence around it.

---

## Rung 10 — [Master] Consistency Across Services, and the Schema as Lasting Contract

**Cluster: holding correctness together when the data leaves one database**

The hardest rung is consistency once the data no longer lives in a single database that can wrap everything in one ACID transaction. When a business operation spans services — reserve inventory, charge payment, create shipment — no single transaction can cover them, so you orchestrate a saga: a sequence of local transactions, each with a compensating action that semantically undoes it (refund the charge, release the reservation) if a later step fails. You choose orchestration (a central coordinator drives the steps, easy to reason about, a single point to evolve) or choreography (each service reacts to events, loosely coupled but harder to trace) on the merits, and you name the partial-failure states each leaves behind, because a saga has no automatic rollback — only forward recovery and compensation.

The supporting machinery is precise. The transactional outbox writes the domain change and an "event to publish" row in the *same* local transaction, so you never face the dual-write problem of committing your data but failing to publish (or vice versa); a separate relay reads the outbox and publishes, guaranteeing at-least-once delivery — which means duplicates, which means every consumer must be idempotent (processing the same event twice has the same effect as once, usually via a dedup key). Eventual consistency stops being an apology and becomes a contract you explain in concrete UX terms: "the count updates within a few seconds," not "it's eventually consistent." And the synthesis above all of it: the schema and the events it emits are the most durable contract in the system. They outlive the framework, the language, the ORM, and the team. You design every model and every event so the engineers who come after you can evolve it — adding fields, never repurposing them; versioning events; keeping the contract backward-compatible — without the rewrite that a brittle model would force.

**Handle:** Produce an end-to-end consistency dossier for a multi-service operation of your choosing. It should contain: the saga as an ordered list of local transactions each paired with its compensating action; a choice of orchestration vs choreography with justification and the partial-failure states it leaves; an outbox design showing the atomic local write; an idempotency scheme for consumers (the dedup key and where it lives); a plain-English statement of the eventual-consistency contract you'd give to product; and a short note on how the schema and event shapes are versioned so a future team can evolve them without a rewrite.
