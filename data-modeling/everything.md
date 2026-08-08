Data Modeling. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/high-level-lesson.md)
5. [Er Sketch](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/lessons/L01-er-sketch.md)
6. [Normal Forms](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/lessons/L02-normal-forms.md)
7. [Model For Access](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/lessons/L03-model-for-access.md)
8. [Denormalize On Purpose](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/lessons/L04-denormalize-on-purpose.md)
9. [Relational Vs Document](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/lessons/L05-relational-vs-document.md)
10. [History And Time](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/lessons/L06-history-and-time.md)
11. [Polymorphism And Trees](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/lessons/L07-polymorphism-and-trees.md)
12. [Isolation And Anomalies](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/lessons/L08-isolation-and-anomalies.md)
13. [Expand Contract Migration](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/lessons/L09-expand-contract-migration.md)
14. [Sagas Outbox Contract](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/lessons/L10-sagas-outbox-contract.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/data-modeling/dictionary.md)


Part 1. Index.

Data Modeling & Consistency, The Schema Is the Contract That Outlives Everything.
Code is rewritten constantly; the data model is the layer everything else must agree with, learn where rigor pays and where it is wasted.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: entities, attributes, relationships: your first honest model
L02: normalization and the shape of truth
L03: model for the access pattern, not the domain
L04: denormalization as a deliberate trade
L05: relational vs document, and finding the aggregate boundary
L06: modeling change: soft deletes, audit logs, and temporal data
L07: polymorphism, inheritance, and hierarchies
L08: transactions, isolation levels, and the anomalies
L09: zero downtime migration of a live model
L10: consistency across services, and the schema as lasting contract


Part 2. Rubric.

Data Modeling & Consistency, The Schema Is the Contract That Outlives Everything.

Self Assessment Rubric (1, 10).

Rate yourself by what you can do on demand, under pressure, with a real schema in front of you and traffic on the line, not by what you've read or could reconstruct with an afternoon of prep. The levels are capability anchors, not vocabulary checklists. The honest score is the useful one: inflating it just means you ship the wrong model and discover the cost two years later, when fixing it requires a migration nobody wants to run. Code is rewritten constantly; the data model is the layer everything else is forced to agree with, so this ladder is really about learning where rigor pays and where it is wasted.


Part 3. Concepts.

Data Modeling & Consistency, The Schema Is the Contract That Outlives Everything.

A guided ladder from first principles to architect level synthesis. Each rung names the concept cluster, orients you to the core ideas, and gives a concrete handle, a small deliverable that forces you to do the thinking, not just read about it. Work them in order; every rung assumes the vocabulary of the ones below it. The through line: application code is rewritten constantly, but the data model is the layer everything else must agree with, so learning where to spend rigor, and where it is wasted, is the whole game.

Rung 1, Beginner Entities, Attributes, Relationships.

Cluster: turning a domain into a first draft model

Before any database exists, there is a story about the world: users place orders, orders contain line items, products have categories. Modeling is the act of turning that story into entities (the nouns), attributes (the facts about each noun), and relationships (how the nouns connect). The first real skill is reading cardinality correctly, is this one to one, one to many, or many to many, because many to many always hides a third entity, the join table, that the first draft sentence didn't mention. The second skill is identity: every entity needs a primary key that is stable (never changes), unique (no two rows share it), and never reused, which is exactly why a natural value like an email address makes a treacherous key and a surrogate key (a generated id) is usually safer.

A foreign key is a promise written into the schema: this row over here points at a real row over there, and the database will refuse to let that promise break. Understanding that the database can enforce relationships, reject an order with no customer, refuse to delete a customer who still has orders, is the difference between a model that protects its own integrity and a pile of tables that merely hope the application behaves. At this rung you are not yet deciding when to bend these rules; you are learning to produce a clean, readable first draft that a teammate can critique.

Handle: Take a domain you know (a blog, a store, a library) and produce an entity relationship sketch: every entity with its attributes, every relationship labeled with its cardinality, every primary key marked, and every foreign key drawn as an arrow. For each many to many, draw the join table explicitly. Note one place you chose a surrogate key over a natural one and say why.

Rung 2, Beginner Normalization and the Shape of Truth.

Cluster: making every fact live in exactly one place

Normalization is a disciplined way of arranging data so that each fact is stored once and only once. The payoff is that a fact can never contradict itself, because there is no second copy to disagree with the first. You climb through the normal forms: first normal form removes repeating groups (no comma separated list of phone numbers stuffed in one column); second normal form removes partial dependencies on a composite key; third normal form removes dependencies between non key columns (a city's zip code does not belong in the orders table). Each step is really removing one species of redundancy.

The reason this matters is anomalies, the concrete bugs redundancy causes. An update anomaly is when the same fact lives in two rows and an update touches only one, so the data now lies. An insertion anomaly is when you cannot record a fact without inventing an unrelated one (you can't add a product because the schema demands an order). A deletion anomaly is when removing one fact silently destroys another (deleting the last order for a customer erases the customer's address, which lived only in that order row). Learning to see these three smells is how you feel, rather than memorize, why normalization exists. At this rung 3NF is your default destination, later rungs teach you when to leave it on purpose.

Handle: Take a deliberately messy flat table (one wide spreadsheet style table with repeated and mixed data) and normalize it step by step to 3NF, writing one sentence at each step naming which anomaly that step removes. End with the final set of tables and their keys.

Rung 3, Novice Modeling for the Access Pattern.

Cluster: stop modeling the domain, start modeling the workload

A model is not judged in the abstract; it is judged by how well it serves the queries that will actually run against it. The pivotal shift at this rung is to stop asking "what is the true shape of this domain?" and start asking "what does this feature read and write, and how often?" You enumerate the handful of queries a screen or endpoint needs, then check whether the schema answers them without contortions, without ten joins, without fetching a thousand rows to count them, without a query per item in a list. That last smell has a name, the N+1 query problem: one query to fetch the list, then one more query for each row, turning a single screen into hundreds of round trips.

This reframes normalization as a position on a spectrum rather than a law. A fully normalized model optimizes for write correctness: one fact, one place, no contradiction. A denormalized model optimizes for read speed: the data is pre shaped so the query is cheap, at the cost of duplicating facts. Neither is "right", the workload decides. A read heavy dashboard that recomputes the same total a million times wants the total stored. A write heavy ledger where every duplicate is a sync liability wants strict normalization. The skill is reading the workload's read/write ratio and its query shapes before touching the schema.

Handle: For a real feature, write down its top five to eight queries (read and write) with rough frequencies. For each, note whether the current or proposed schema serves it cleanly or forces a contortion (excessive joins, N+1, counting large sets). Mark which paths are read dominant and which are write dominant. No schema changes yet, just the workload map.

Rung 4, Novice Denormalization as a Deliberate Trade.

Cluster: duplicating data on purpose, and paying for it on purpose

Once you can read a workload, you can denormalize with intent instead of by accident. The techniques are concrete: duplicate a column to skip a join (store the author's display name on the comment), precompute and store an aggregate (a running comment count, a cached order total), collapse a child collection into a JSON column when it is always read with its parent, or materialize a view that the engine refreshes for you. Each technique buys cheaper reads. Each sends the same bill: every duplicated fact is now a fact you must keep in sync on every relevant write, forever.

The discipline is naming, for each piece of duplication, exactly who owns the synchronization and what happens when it lags or fails. Application code can update both copies, but only if every write path remembers. A database trigger can do it transactionally but adds hidden behavior. A scheduled job can recompute aggregates but introduces a staleness window. A materialized view refresh has its own timing and locking cost. The sharpest distinction here is between a derived value that is always safe to recompute from its sources (so a drifted copy is merely a cache to rebuild) and a duplicated value that becomes a source of truth the instant you write it (so drift is silent corruption). Treat every denormalization as a loan and state its interest rate.

Handle: Take one read heavy path from Rung 3 and propose a specific denormalization. Write a short trade note: the technique used, the read cost it removes, the exact write paths that must now keep the copy in sync, who owns that sync, the staleness window if any, and whether the duplicated value is recomputable or becomes a source of truth.

Rung 5, Intermediate Relational vs Document, and the Aggregate Boundary.

Cluster: choosing the storage shape from the unit of change

The relational versus document choice is decided by one question: what data is read and written together as a unit? That unit is the aggregate, a cluster of data that changes together, shares a single consistency requirement, and is naturally owned by one transaction. An order with its line items, read and updated as one thing, is an aggregate; it maps beautifully to a single document. A catalog of products queried across a dozen independent dimensions (by price, by category, by supplier, by rating) is not an aggregate; forcing it into documents means duplicating and re querying, and it is exactly what relational tables and ad hoc joins were built for.

Document stores reward aggregate shaped data with join free single read access, and punish you with duplication and the loss of cross document foreign key enforcement, the database will not stop a child document from pointing at a parent that no longer exists. Relational stores reward you with normalized integrity and flexible querying across any dimension, and charge you join cost and schema rigidity. The mature move is to find the aggregate boundary at the granularity of a feature and to recognize the common hybrid: a relational core for the entities that need integrity and cross cutting queries, with JSON columns for the flexible, schema loose edges (settings blobs, varied event payloads) that don't. This is a per feature decision, not a religion you adopt for a whole system.

Handle: For a chosen domain, identify two aggregates and one set of data that is explicitly not an aggregate. For each aggregate, state the data that changes together and the single consistency requirement that defines its boundary. Recommend relational, document, or hybrid for each, and name the specific cost you are accepting (lost FK enforcement, join cost, duplication, or schema rigidity).

Rung 6, Intermediate Modeling Change: Soft Deletes, Audit, and Time.

Cluster: data that has history, not just a current state

Most schemas store only the present: the current row, overwritten on every change, with the past discarded. This rung is about modeling data that remembers. The gateway technique is the soft delete, instead of removing a row you flag it (a deleted at timestamp), and the gateway lesson is that this innocent flag taxes the entire system: every query must now remember to exclude the dead, unique constraints no longer hold (you can't re create a "deleted" username because the old row still occupies it), and indexes bloat with tombstones. Soft deletes are sometimes right, but they are never free.

From there you graduate to deliberate history. An audit log records who changed what and when, and the cleanest version is append only: facts are inserted, never updated, so the record of the past is immutable and tamper evident. Then comes genuinely temporal data, which separates two clocks: valid time (when a fact was true in the real world, this price applied from March to June) and transaction time (when the database learned it, we recorded that price on March 2nd). A system that must answer "what did we believe was true on this date?" needs both axes; this is bitemporal modeling, and event sourcing (storing the stream of changes as the source of truth and deriving current state from it) is its most ambitious form. The judgment is knowing when this history is a requirement worth its weight and when it is expensive overkill for data that only ever needs its latest value.

Handle: Pick one entity and design three increasing levels of history for it: (1) a soft delete scheme, listing every place a query or constraint must now account for the flag; (2) an append only audit table capturing who/what/when; (3) a bitemporal version distinguishing valid time from transaction time, with one example query that only the bitemporal version can answer. End with one sentence on which level this entity actually needs and why.

Rung 7, Advanced Polymorphism, Hierarchies, and Hard Relationships.

Cluster: the relationships the textbook one to many doesn't cover

Real domains are full of relationships that resist the clean foreign key. A comment that can attach to a post, a photo, or a user is a polymorphic association, and there are three standard ways to model it, each with a different integrity cost: a set of nullable typed foreign keys with a check constraint enforcing exactly one is set (the exclusive arc, keeps FK enforcement, costs a column per type); a separate child table per parent type (clean but multiplies tables); or a generic parent type plus parent id pair (flexible, but the database cannot enforce it as a foreign key, so integrity moves into application code). Knowing which cost you can tolerate is the skill.

The same demand for judgment shows up in inheritance and in shape. Modeling a type hierarchy relationally offers single table inheritance (one wide table with nullable columns, fast reads, weak constraints), class table inheritance (a base table joined to per subtype tables, clean but join heavy), and concrete table inheritance (a full table per concrete type, no joins but duplicated structure). Hierarchies and graphs have their own menu, adjacency list (simple, but recursive to traverse), materialized path (fast subtree reads, fragile on moves), nested set (fast reads, expensive writes), and closure table (flexible ancestor/descendant queries at the cost of a separate edge table). You choose by what the workload asks: read subtrees, write often, or query ancestry. And sometimes a relationship that won't fit is the model telling you the entities themselves are wrong and need splitting or merging.

Handle: Take a domain with a genuinely polymorphic relationship and model it all three ways (exclusive arc, per type tables, generic type+id), writing the integrity cost of each and which the database can enforce. Separately, pick a hierarchy in the same domain and choose adjacency list, materialized path, nested set, or closure table, justifying the choice from the dominant traversal pattern.

Rung 8, Advanced Transactions, Isolation, and the Anomalies.

Cluster: what a transaction actually guarantees, concretely

A transaction promises atomicity, consistency, isolation, and durability, but isolation is the one engineers misjudge most, because it is a dial, not a switch. The dial is calibrated against four anomalies, and you must be able to construct each as a concrete two transaction interleaving rather than recite its name. A dirty read sees another transaction's uncommitted change that may roll back. A non repeatable read re reads the same row and gets a different value because someone committed an update in between. A phantom read re runs the same WHERE and gets a different set of rows because someone committed an insert or delete matching the predicate. Write skew, beyond the SQL standard, is two transactions each reading a shared state, each deciding their write is safe, and the combination violating an invariant neither could see alone.

The four standard levels, READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE, are defined by which anomalies each forbids, but real engines diverge from the standard in ways you must know rather than assume. Many databases implement isolation with MVCC (multi version concurrency control), giving each transaction a consistent snapshot so readers never block writers; snapshot isolation prevents some anomalies the standard would permit yet still allows write skew, which the label "repeatable read" might mislead you into thinking is impossible. MVCC also explains why a long running transaction holds back the cleanup of old row versions. The mature skill is choosing a level per operation to trade concurrency against correctness, and knowing when an explicit lock or a plain uniqueness constraint is a sharper, cheaper tool than cranking the isolation level up.

Handle: Write out, as two transaction timelines (step by step interleavings), a dirty read, a non repeatable read, a phantom read, and a write skew. For each, name the lowest isolation level that prevents it. Then take one real operation from your domain, choose its isolation level, and justify the concurrency versus correctness trade, noting whether a constraint or explicit lock would serve better.

Rung 9, Expert Zero Downtime Migration of a Live Model.

Cluster: changing the model under production traffic, reversibly

Every model you ship will eventually be wrong, and the expensive version of "wrong" is a schema you must change while it is serving live traffic. The pattern that makes this safe is expand contract, also called parallel change, and its discipline is that every step is additive and independently reversible until the very end. You expand by adding the new shape alongside the old without removing anything. You dual write so every change updates both old and new shapes, keeping them in lockstep. You backfill historical rows into the new shape in small, throttled batches that don't lock the table or saturate the database. You run shadow reads, read from the new path, compare against the old, and log mismatches, to prove the new shape is correct before anyone depends on it. Only then do you cut over reads behind a feature flag, and only once nothing reads the old shape do you contract it away.

The reason every step stays additive is that the old path remains alive and authoritative until the new one is proven, so you can abort at any stage with a flag flip rather than a panicked rollback. Underneath this sits hard, engine specific knowledge: some schema changes are cheap and online while others take destructive locks that freeze the table, and you must know which is which on your engine and sequence around the dangerous ones (often by splitting one risky change into several safe ones). The deliverable mindset is a runbook, a step by step plan with the rollback action written next to each step, so a teammate can execute it at 3am without you. A migration is never a big bang cutover; it is a sequence of small, observable, reversible moves.

Handle: Write a full expand contract migration runbook for a real schema change (e.g., splitting a column, changing a key, extracting a table). List every step in order, expand, dual write, backfill (with batching/throttling), shadow read verification, flagged cutover, contract, and write the explicit rollback action beside each step. Flag any step that takes a destructive lock on your engine and how you avoid or sequence around it.

Rung 10, Master Consistency Across Services, and the Schema as Lasting Contract.

Cluster: holding correctness together when the data leaves one database

The hardest rung is consistency once the data no longer lives in a single database that can wrap everything in one ACID transaction. When a business operation spans services, reserve inventory, charge payment, create shipment, no single transaction can cover them, so you orchestrate a saga: a sequence of local transactions, each with a compensating action that semantically undoes it (refund the charge, release the reservation) if a later step fails. You choose orchestration (a central coordinator drives the steps, easy to reason about, a single point to evolve) or choreography (each service reacts to events, loosely coupled but harder to trace) on the merits, and you name the partial failure states each leaves behind, because a saga has no automatic rollback, only forward recovery and compensation.

The supporting machinery is precise. The transactional outbox writes the domain change and an "event to publish" row in the same local transaction, so you never face the dual write problem of committing your data but failing to publish (or vice versa); a separate relay reads the outbox and publishes, guaranteeing at least once delivery, which means duplicates, which means every consumer must be idempotent (processing the same event twice has the same effect as once, usually via a dedup key). Eventual consistency stops being an apology and becomes a contract you explain in concrete UX terms: "the count updates within a few seconds," not "it's eventually consistent." And the synthesis above all of it: the schema and the events it emits are the most durable contract in the system. They outlive the framework, the language, the ORM, and the team. You design every model and every event so the engineers who come after you can evolve it, adding fields, never repurposing them; versioning events; keeping the contract backward compatible, without the rewrite that a brittle model would force.

Handle: Produce an end to end consistency dossier for a multi service operation of your choosing. It should contain: the saga as an ordered list of local transactions each paired with its compensating action; a choice of orchestration vs choreography with justification and the partial failure states it leaves; an outbox design showing the atomic local write; an idempotency scheme for consumers (the dedup key and where it lives); a plain English statement of the eventual consistency contract you'd give to product; and a short note on how the schema and event shapes are versioned so a future team can evolve them without a rewrite.


Part 4. High Level Lesson.

Data Modeling & Consistency, The Schema Is the Contract That Outlives Everything.

Application code gets rewritten constantly. The data model is the layer everything else, every framework, every service, every team that comes after you, is forced to agree with. This is a ten level guided ladder from drawing your first entity relationship sketch to holding correctness together across a distributed system of services. By the end you will be able to: turn a plain language domain into a clean schema; know exactly when to normalize and when to deliberately break normalization for performance; choose between relational and document storage on principle rather than familiarity; model data that remembers its own history; handle relationships that don't fit a textbook foreign key; reason precisely about what a database transaction actually guarantees under concurrency; change a live schema with zero downtime; and design multi service consistency using sagas, outboxes, and idempotency. Each level assumes the vocabulary of the ones beneath it, this is a stack, not a menu.

How to use this lesson. Read it top to bottom once, the way you'd read a book, then use it as a reference you can quiz yourself against out loud. At the end of each level, try to explain the concepts back in your own words before moving on, that is the actual test of whether the level "took." The Glossary at the end is there so you never have to look outside this document for a term.

The 10 Level Map.

Level 1, Entities, Attributes, Relationships.

Capability: produce a clean first draft ER sketch a teammate can read and critique.

Concepts in this level's cluster: entity, attribute, relationship, cardinality (1:1, 1:N, M:N), join table, primary key, natural key vs. surrogate key, composite key, foreign key, referential integrity, policy (RESTRICT / CASCADE / SET NULL).

Teaching. Before any database exists, there's a story about the world, users place orders, orders contain line items. Modeling turns that story into three things: entities (the nouns you'd give a row or document to, Users, Orders, Products), attributes (single facts about an entity, one column, one value; the moment you want to cram a list into one cell, like comma separated tags, you've actually found a hidden entity, not an attribute), and relationships (the connections, "a user places orders").

The first real skill is reading cardinality correctly. One to one (rarer than it looks, often two entities that should just be merged, unless there's a real reason like different security scopes). One to many, the relational workhorse, a foreign key sits on the "many" side pointing at the "one" side. And many to many, where the crucial insight is that a relational database cannot store an M:N relationship directly, it must become a third real entity, a join table, holding one row per pair. That join table almost always carries its own attributes (an enrollment's grade, an order line's quantity), the domain sentence just didn't say them out loud. Whenever you spot M:N, ask "what do I need to know about this connection?", that answers what belongs on the join table.

Every entity needs a primary key: stable (never changes), unique, never reused. This creates the natural key vs surrogate key decision. A natural key (an email, an SSN, an ISBN) is meaningful but risky, real world values change, get reused, or have messy formatting history, and every foreign key pointing at that value inherits the fragility. A surrogate key (an auto increment int or a UUID) is stable by design because it corresponds to nothing in the real world, opaque, but safely opaque. The mature move is often both: surrogate as PK, natural value as a separate unique constraint. Composite keys (two or more columns together, like on a join table) are correct for join tables but complicate anything that has to reference the row.

A foreign key is an enforceable promise: this row points at a real row over there, and the database will refuse to let that promise break, that's referential integrity. When you declare an FK you're also declaring policy for what happens on delete: RESTRICT (refuse to delete the parent if children exist, you cannot delete a member who still has books checked out), CASCADE (auto delete children, deleting a post deletes its comments), or (child's FK becomes null, an article's author leaves, author id goes null). Read every cascade rule aloud as a business sentence before you commit to it; if it sounds alarming, it is.

The workflow: list the nouns becomes attach facts to each becomes draw connections and label cardinality becomes surface every M:N as an explicit join table becomes assign primary keys (default surrogate) becomes draw foreign keys with their policy. The most expensive mistakes at this level: stuffing a list into one column (fix: extract an entity), using a mutable natural key as a PK (fix: add a surrogate, keep the natural value as a unique constraint), forgetting the join table on M:N, and leaving foreign keys undeclared and "handled in the application", a bet against every future migration script and admin tool that will ever touch the data.

Prove it: sketch an ER diagram of a familiar domain (a blog, a store, a library), every entity with attributes, every relationship labeled with cardinality, every PK marked, every FK drawn as an arrow with its policy, every M:N resolved into an explicit join table, and one surrogate vs natural key choice justified in a sentence.

Level 2, Normalization and the Shape of Truth.

Capability: normalize a schema to 3NF and name, in plain English, exactly which anomaly each step removes.

Concepts in this level's cluster: normalization, 1NF (repeating groups), 2NF (partial dependency), 3NF (transitive dependency), BCNF, update anomaly, insertion anomaly, deletion anomaly, functional dependency, candidate key.

Teaching. Normalization is the discipline of making every fact live in exactly one place, so it can never contradict itself, there's no second copy to disagree with the first. You climb three forms, and each one is really the cure for one specific, concrete redundancy bug.

1NF kills repeating groups: no comma separated lists, no column blocks. Every column holds one atomic value, and a candidate key exists. Before 1NF you literally cannot represent a fourth enrollment without restructuring the table, and you can't query across enrollments without an OR chain.

2NF applies only when your key is composite, and it kills partial dependencies, non key columns that depend on only part of the composite key. In an enrollments table, student name depends only on student id, not the whole key, that's a partial dependency, and the fix is to split it into its own students table.

3NF kills transitive dependencies, a non key column that's really determined by another non key column, not by the primary key directly. If courses.department determines dept building, then dept building doesn't really depend on course id, it depends on department; split it into its own departments table. BCNF tightens 3NF slightly (every determinant must be a superkey), closing a narrow loophole that only matters with overlapping candidate keys, rare enough in application schemas that 3NF by default is the practical target, with BCNF as a thing you know exists.

The forms are just names for cures, what you actually need to feel are the three anomalies. An update anomaly is the same fact stored in two rows, updated in one, now silently contradicting the other, the most insidious because it's silent; nobody knows the 48th sticky note never got updated. An insertion anomaly is being unable to record a real fact without inventing an unrelated one, you can't add a course to the catalog without fabricating a fake student enrollment, because the schema coupled two independent concerns into one row. A deletion anomaly is deleting what you mean to delete and silently losing something else, the last student drops CS101, and with that row goes the fact that Prof. Okafor teaches it, because "who enrolled" and "who teaches" were smashed into one row.

3NF is a practical default, not a moral ceiling. Higher forms (4NF, 5NF) exist but rarely help production application schemas, they fragment data for anomalies you'll never hit. And critically: sometimes you'll deliberately stop before 3NF, or deliberately denormalize a 3NF table, because the read workload demands it. That is not a mistake if it's a named tradeoff with a sync strategy, it's the subject of Level 4. The mistake is unintentional redundancy nobody acknowledged.

Workflow: name the candidate key first (2NF analysis is meaningless without one) becomes check for repeating groups (1NF) becomes check for partial dependencies against the whole key (2NF, only relevant if key is composite) becomes check for transitive dependencies between non key columns (3NF) becomes re run the three anomaly checks on the result. Common pitfalls: normalizing past any real anomaly just to satisfy a formal rule; confusing a derived value (like, safe to compute on read) with true redundancy; over splitting into joins nobody actually queries; and treating 3NF as morally superior to a deliberate, documented denormalization.

Prove it: take a deliberately messy wide table and normalize it step by step to 3NF, writing one sentence per step naming the exact anomaly that step removes, ending with the final tables and their keys.

Level 3, Model for the Access Pattern, Not the Domain.

Capability: stop asking "what is the true shape of this domain?" and start asking "what does this feature read and write, and how often?"

Concepts in this level's cluster: access pattern, workload, read/write ratio, N+1 query problem, eager loading, lazy loading, contorted query.

Teaching. A schema is judged by how well it serves the queries that actually run against it, not by how faithfully it mirrors the domain. Normalization (Level 2) is a write side guarantee, one fact, one place, atomic updates. But reads pay for it: a normalized schema scatters facts across tables, so rendering a product page might mean joining products, categories, sellers, images, and reviews. Denormalization tips the balance toward reads by duplicating data, at the cost of having to keep copies in sync (the whole subject of Level 4).

The workload, the actual set of queries a feature issues, at roughly their real frequencies, is what tells you where to sit on that spectrum, and it is not something you can guess by staring at the ER diagram. The exercise: enumerate the feature's screens/endpoints, write in plain English what data each needs, sketch the rough query, estimate frequency in orders of magnitude, and classify each as read dominant or write dominant. The read/write ratio that falls out of this is the single biggest signal for how far to denormalize, a public product page hit ten thousand times per sale tolerates heavy denormalization; a write heavy ingestion pipeline queried quarterly should stay normalized.

The concrete smell to build a nose for is the N+1 query problem: one query fetches a list of N rows, then one more query runs per row to fetch related data, 21 queries to render 20 blog posts with author names, instead of 1 or 2. This is especially dangerous because ORMs hide it. Writing post.author.name inside a loop looks like an innocent property access, but if the author wasn't already loaded, the ORM issues a query right there, this is lazy loading, and in a loop it's how N+1 sneaks past code review invisibly. The fix is eager loading: tell the ORM up front to fetch authors together with posts (one join, or two bulk queries), so the number of round trips doesn't scale with list size.

A contorted query, one needing many joins, a subquery counting a huge set, or one that would trigger N+1 naively, on a hot path is a design signal demanding action (a denormalized column, a precomputed aggregate, a better index), not a ticket to file for later. The same contorted query on a cold path (a weekly admin export) can be perfectly acceptable, frequency, not raw slowness, is what should drive your attention.

Workflow: list the feature's screens/endpoints becomes write plain English data needs for each becomes sketch the rough query becomes estimate frequency by order of magnitude becomes classify read vs. write becomes flag clean vs. contorted becomes for contorted hot path queries, ask what schema change (denormalized column, precomputed aggregate, index) would fix it becomes record it all as a workload map. Pitfalls: designing the schema before knowing the queries; optimizing a cold path because it "looks slow" while a fast, frequent hot path goes unexamined; missing N+1 because the ORM's clean looking code hides it; assuming reads dominate without measuring (write heavy paths, ingest, audit, activity feeds, are easy to misjudge); and counting huge sets in a hot path instead of maintaining a precomputed counter.

Prove it: for a real feature, write its top 5, 8 queries with rough frequencies, mark each read or write dominant, and flag each as clean or contorted (excessive joins, N+1, large set counting), no schema changes yet, just the workload map.

Level 4, Denormalization as a Deliberate Trade.

Capability: denormalize with intent and defend it, naming exactly who pays the ongoing cost.

Concepts in this level's cluster: the four denormalization techniques (duplicated column, precomputed aggregate, collapsed JSON child, materialized view), sync ownership (application code / trigger / scheduled job / materialized view refresh), derived value vs. source of truth, staleness window.

Teaching. Denormalization is a loan, not a gift: the read savings are collected immediately, but the interest, keeping copies in sync, is charged on every relevant write, forever. There are four concrete techniques. Duplicated column: copy a fact where it doesn't logically belong to skip a join (a customer's display name copied onto every order). Precomputed aggregate: store a running count/sum/average instead of recomputing it (orders count on the customer row). Collapsed JSON child: serialize a one to many relationship into the parent row (a product's images as a JSON array), cheap to read whole, expensive to partially update (read modify write the whole array, with a collision risk under concurrent writers). Materialized view: the database maintains a precomputed query result, but it is not free; it needs an explicit or scheduled refresh, that refresh can lock, and during the refresh window the view is stale or unavailable depending on the engine.

The bill doesn't expire. Adding a duplicated column isn't a one time change, it's a permanent synchronization obligation on every write path that touches the source value, for the rest of the system's life, including write paths that don't exist yet. Who owns keeping the copy in sync is a real spectrum: application code (most common, most fragile, works only if every write path remembers, and it's the write path you forgot that bites you); a database trigger (impossible to forget since it fires on every qualifying write, but invisible to anyone reading the application code, and it still fires, and costs something, on bulk operations); a scheduled job (the most honestly asynchronous, you've explicitly chosen a staleness window, but the job can fail silently or queue behind other work); a materialized view refresh (the database owns the mechanics, but you still own specifying when it refreshes and what happens to reads during the refresh).

The single most important distinction to classify explicitly: is this copy a derived value, recomputable from source data at any time, so drift is merely a stale cache you can repair with a reconciliation query, or has it become a source of truth, the authoritative record of a point in time fact (like a billing address snapshotted onto an order at purchase time) that cannot later be reconstructed from the current source, where drift is silent corruption, not a cache miss. Get this classification wrong and either you panic over a harmless stale cache, or worse, you let someone "correct" a source of truth snapshot and destroy the audit trail it existed to preserve.

The read/write ratio from Level 3 is the economic engine here: if a value is read a thousand times per write, sync cost is spread thin and denormalization is clearly worth it; if it's written nearly as often as it's read, the math gets much less favorable and may not be worth the complexity at all.

Workflow: name the hot read path exactly becomes pick the technique with the smallest sync surface becomes enumerate every write path by searching the codebase, not by memory (include background jobs, migrations, admin tools, cascades) becomes assign a named owner per write path becomes state the staleness window honestly (zero if same transaction, N minutes if scheduled) becomes classify the value as derived or source of truth becomes write the trade note before writing code becomes require the sync to be tested before merge. Pitfalls: denormalizing without a named owner ("we'll keep it in sync", who's "we"?); duplicating a value that should have stayed derived and then having no reconciliation path when it drifts; missing a write path, the admin panel, the bulk import, the raw SQL migration, that never runs through the synced application code; treating a materialized view as magically free; letting a documented cache silently become the unacknowledged source of truth once the underlying rows get cleaned up; and syncing across two non transactional statements so a crash between them leaves the copies mismatched.

Prove it: for one read heavy path, write a trade note: the technique, the read cost it removes, every write path that must now sync the copy, who owns each sync, the staleness window, and whether the value is recomputable or has become a source of truth.

Level 5, Relational vs. Document, and the Aggregate Boundary.

Capability: choose the storage shape from the unit of change, per feature, not from familiarity or hype, and name the specific cost accepted either way.

Concepts in this level's cluster: aggregate, aggregate boundary, invariant, document model, relational model, polyglot persistence, hybrid (relational core + JSON columns), object relational mismatch.

Teaching. The relational vs document decision comes down to one question: what data is read and written together as a unit? That unit is the aggregate: a cluster of data that (1) changes together, (2) shares exactly one consistency requirement, its invariant, and (3) is owned by exactly one transaction at a time. A shopping cart is a textbook aggregate: its invariant ("total = sum of line items") must hold after every write, and every write to the cart happens in one transaction. "All orders ever placed by customer 42" is not an aggregate, there's no single invariant spanning all of them, they're written across dozens of independent transactions, and they're queried across many cross cutting dimensions (by date, by product category).

A document store rewards aggregate shaped data with join free reads, fetch the whole cart, customer snapshot, line items, all in one round trip, with atomicity within the document for free. The costs are real and must be named: cross document consistency is gone (the database will not stop a cart from embedding a product price that's since changed elsewhere, that reference is a snapshot now, not a live link, whether you meant it to be or not); cross dimension queries get expensive (scanning millions of order documents to find "all orders shipped to Germany" instead of hitting an indexed column); and schema flexibility is double edged, "schema less" really means "your schema lives in application code," and if you don't enforce it there, you get silent field naming drift across documents that no constraint ever catches.

A relational store rewards ad hoc integrity and cross cutting queries, the database enforces foreign keys itself, refusing an order line that points at a nonexistent product, refusing to delete a product with live order lines. The costs: join cost on every compound read (usually cheap with indexes, but real at scale, this is exactly why Level 4 exists); schema rigidity (adding a column is safe, but changing or removing one on a live table is a serious exercise, see Level 9); and the object relational mismatch (assembling rows back into nested objects, and vice versa, is never entirely free, especially for deeply nested or polymorphic structures, see Level 7).

Resist making this a religion for the whole system. The mature default is the hybrid: a relational core (normalized columns, enforced FKs, strong invariants) plus JSON columns for the schema loose, cross cutting rare edges, a products table with relational and a metadata JSON column carrying a book's page count or a TV's HDMI port count, attributes that would otherwise demand a polymorphic schema (Level 7) or a whole separate document store.

The mechanical test for the boundary: who writes this data (multiple independent writers without coordination means it's not one aggregate)? What's the invariant, stated as a real sentence, not "should be generally consistent"? Is the invariant satisfiable in a single transaction (if not, you've drawn the boundary wrong, split it)? Does reading this data almost always mean reading all of it (favors document) or is cross cutting querying common (favors relational)? Note: the aggregate boundary is drawn by the consistency requirement, not by read convenience, embedding things because you usually read them together, when they're written by different processes, just hides a synchronization problem behind document store convenience.

Workflow: list the domain's things becomes identify which change together in the same transaction becomes articulate one invariant sentence per cluster becomes test whether the invariant is satisfiable in a single transaction (if not, split the cluster) becomes classify each cluster as document/relational/hybrid based on primary access pattern and cross cutting query frequency becomes name the specific cost accepted for every choice. Pitfalls: choosing by familiarity/hype instead of running the workflow; forcing cross cutting analytics data into documents and then building a shadow reporting store to compensate; embedding an unbounded, ever growing collection (a user's lifetime activity log) inside a document that then drags the whole history into memory on every read; assuming document atomicity crosses document boundaries (it usually doesn't, that's a saga, Level 10, or a relational transaction); ignoring lost FK enforcement without naming a compensation (soft delete instead of hard delete, snapshot instead of live reference); and over embedding "for convenience" until a one boolean check drags kilobytes of JSON.

Prove it: for a chosen domain, identify two aggregates and one explicitly not an aggregate dataset; for each aggregate state its invariant and consistency requirement, recommend relational/document/hybrid, and name the specific cost accepted (lost FK enforcement, join cost, duplication, or schema rigidity).

Level 6, Modeling Change: Soft Deletes, Audit, and Time.

Capability: design data that remembers, at the right level of rigor for what the entity actually needs.

Concepts in this level's cluster: hard delete vs. soft delete, tombstone, the soft delete tax, audit log, append only, valid time, transaction time, bitemporal, event sourcing.

Teaching. Most schemas store only the present, an UPDATE overwrites, a DELETE erases, and the past is gone unless you deliberately preserved it. This level teaches five increasing "stations" of history, and the discipline is picking the lowest one that actually satisfies the requirement.

Hard delete removes the row outright, clean, but no recovery, no history. Soft delete flags the row (deleted at timestamp) instead of removing it, and this is the gateway lesson that recoverability is never free: it's the soft delete tax. Every SELECT must remember, forever, per developer, per code review, a silent bug waiting for the engineer who forgets it. Unique constraints break (a soft deleted user.email still occupies the value, so re registration fails, fixed with a partial unique index scoped to ). Foreign keys pointing at soft deleted rows become ambiguous in joins. Indexes bloat with tombstones. And every aggregate report (COUNT, SUM) must remember the filter or silently over count.

Append only audit logging is a different move entirely: keep a separate table that only ever gets new rows inserted, never updated or deleted, this immutability is what makes it tamper evident. It typically stores entity id, operation, changed by, changed at, and old/new JSONB snapshots, populated by a trigger (atomic with the mutation, but invisible in application code) or an application hook (visible but more easily forgotten, especially by raw SQL that bypasses the ORM). The database role the application uses should have only INSERT on this table, no UPDATE, no DELETE, or the whole point of immutability evaporates.

The conceptual trap that catches almost everyone the first time: there are two entirely separate meanings of "when." Valid time is when a fact was true in the real world, a price effective March through June. Transaction time is when the database learned the fact, recorded March 2nd, possibly backdated. A schema tracking only one axis cannot answer questions that need both, "what did our system believe on March 12, about the price that was in effect on December 15?" needs both a valid time range and a transaction time range simultaneously. A bitemporal model tracks both (valid from/valid to, recorded from/recorded to) and is the only structure that can answer that compound question. The cost is real: every query gains two range predicates, and every update becomes "close the current version, open a new one" atomically.

Event sourcing is the most ambitious form: the stream of state changing events is the source of truth, and current state is derived by replaying or projecting that stream. You get a complete, immutable history by definition and can rebuild state at any point in time, at the cost of needing either expensive replay or a maintained (eventually consistent) projection for "current state" queries, and an event schema that's brutally hard to correct once wrong, since events are supposed to be immutable facts.

The discipline across all five stations: ask honestly whether deletion needs to be recoverable (soft delete), whether changes need a trail for compliance/debugging (audit log), and whether ordinary application code, not just an auditor, needs "what was true as of date X" as a first class query (temporal/bitemporal). If none of those come up, hard delete or a simple audit log is sufficient, and reaching for bitemporal or event sourcing "just in case" is expensive debt with no equity.

Workflow: ask "does deletion need to be recoverable?" and if yes, enumerate the tax immediately (every query needing the filter, every unique constraint needing a partial index, every FK relationship needing a join decision) becomes ask "do changes need an audit trail?" and if yes, design the append only table with tight write privileges and a retention policy becomes ask "does the application itself need to query historical state?" and if yes, decide valid time vs. bitemporal becomes pick the minimum level that satisfies the actual requirement and write the verdict down. Pitfalls: soft deleting every table reflexively "just in case"; breaking unique constraints with tombstones and only noticing via support tickets; a "mutable" audit log with UPDATE/DELETE privileges that defeats its own purpose; conflating valid time and transaction time into one updated at column and losing the ability to reconstruct what the system used to believe; adopting event sourcing where a simple latest value table would do; and forgetting that soft deleted rows leak into aggregate reports until a billing reconciliation catches the discrepancy.

Prove it: design three increasing levels of history for one entity, (1) a soft delete scheme listing every place a query/constraint must account for the flag, (2) an append only audit table capturing who/what/when, (3) a bitemporal version distinguishing valid time from transaction time with one example query only it can answer, ending with a one sentence verdict on which level the entity actually needs.

Level 7, Polymorphism, Hierarchies, and Hard Relationships.

Capability: model the relationships the textbook one to many doesn't cover, pricing the integrity and traversal cost of every real option.

Concepts in this level's cluster: polymorphic association (exclusive arc, per type tables, generic type+id), relational inheritance (single table, class table, concrete table), tree/graph storage (adjacency list, materialized path, nested set, closure table).

Teaching. Some relationships genuinely resist a clean foreign key. A comment that can attach to a post, a photo, or a profile is a polymorphic association, and there are exactly three ways to model it, each pricing integrity differently. The exclusive arc keeps a separate nullable typed FK per target type plus a check constraint enforcing exactly one is set, the database enforces every FK fully and the constraint prevents ambiguity, at the cost of column sprawl that grows (and requires a migration) with every new target type. Per type tables (one post comments, one photo comments, etc.) keep every FK fully enforced with zero nullable columns and full self documentation, at the cost that any cross type query ("all comments by user 42") needs a UNION across every table, which must be updated whenever a type is added. Generic type+id stores a commentable type string plus a generic commentable id, infinitely extensible with zero schema migrations for new types, but the database cannot enforce this as a foreign key at all, there's no mechanism for a conditional FK across arbitrary tables, so all referential integrity (validating existence on write, cascading on delete, handling stale references on read) moves entirely into application code, which fails in ways schema constraints never do. Before reaching for any of these, ask whether you're actually missing an entity, sometimes "a Commentable" is a real abstraction that deserves to be modeled as a first class entity with a standard FK.

Relational inheritance models an entity that is one of several subtypes (credit card payment, bank transfer payment, crypto payment sharing amount/status/created at but differing in type specific fields). Single table inheritance puts every subtype in one wide table with a discriminator column and nullable subtype specific columns, no joins, trivial ORM mapping, but the table fills with nulls whose meaning depends on the row's type, and per subtype constraints are hard to express cleanly; right for shallow, narrow inheritance where cross type queries dominate. Class table inheritance keeps shared fields in a base table joined to per subtype tables holding only that subtype's fields, clean, fully constrained, self documenting, at the cost of a join whenever you need the full subtype view; right when subtypes have substantial unique fields and within subtype reads dominate. Concrete table inheritance gives each subtype its own fully independent table with no shared base, zero joins within a type, but shared columns (amount, status, created at) are duplicated across every table, cross type queries need a UNION, and a FK from elsewhere pointing at "any payment" can't be enforced (you're back in polymorphic association territory); right when subtypes are truly independent entities that only coincidentally share a few fields.

Trees and graphs face the same shape of choice, priced against three operations: read a subtree, write/move a node, ask ancestry. Adjacency list (each node stores its parent's ID) is the simplest and most intuitive, trivial single row inserts and moves, but subtree reads need a recursive CTE, which gets expensive on deep, hot trees. Materialized path (each node stores the full root to self path as a string) turns subtree reads into a fast prefix index scan, but moving a node means bulk updating every descendant's path string, a costly and crash fragile write. Nested set (left/right bound integers per node) makes both subtree and ancestry reads pure, fast range queries with no recursion, but any insert or move requires renumbering large swaths of the table, which serializes badly under concurrent writes. Closure table (a separate table storing every ancestor descendant pair, including self pairs at depth zero) makes every query, subtree, ancestors, depth, a simple join with no recursion or string parsing, and moves become clean delete and reinsert operations, at the cost of extra storage and more complex inserts (one path row per ancestor). Choose by asking what dominates: subtree reads and ancestry both frequent favors closure table; frequent moves rules out nested set; deep trees on a hot read path make plain adjacency list recursion a liability.

Across both polymorphism and hierarchies, the unifying discipline is the same: enumerate the real options, price what the database can enforce versus what the application must, price the traversal/write cost against your actual dominant operation, pick the option whose specific weaknesses your system can absorb, and write the resulting obligation down in the schema itself, an unwritten obligation is one the next engineer will not know to honor.

Prove it: model one genuinely polymorphic relationship all three ways (exclusive arc, per type tables, generic type+id), stating each one's integrity cost and what the database can and cannot enforce; separately, pick a hierarchy in the same domain and choose adjacency list / materialized path / nested set / closure table, justified by the dominant traversal pattern.

Level 8, Transactions, Isolation, and the Anomalies.

Capability: construct each concurrency anomaly as a concrete two transaction interleaving, and choose an isolation level per operation on purpose.

Concepts in this level's cluster: ACID, isolation level (READ UNCOMMITTED / READ COMMITTED / REPEATABLE READ / SERIALIZABLE), dirty read, non repeatable read, phantom read, write skew, MVCC, snapshot isolation, vacuum, explicit lock, uniqueness constraint as a sharper tool, optimistic concurrency.

Teaching. A transaction promises ACID: atomicity (all or nothing), consistency (constraints hold), isolation (concurrent transactions don't corrupt each other), durability (a commit survives a crash). Atomicity, consistency, and durability are essentially binary and not tunable. Isolation is the one dial you actually turn, and it's calibrated against four concrete anomalies you must be able to construct as a step by step two transaction timeline, not just recite.

A dirty read: T1 updates a row but hasn't committed; T2 reads that uncommitted value; T1 then rolls back, T2 acted on data that officially never existed. Prevented starting at READ COMMITTED. A non repeatable read: T2 reads a row, T1 commits an update to that same row, T2 re reads it and gets a different value mid transaction, its own calculation is now internally inconsistent. Prevented at REPEATABLE READ. A phantom read: T2 runs a WHERE query, T1 commits an insert or delete matching that predicate, T2 re runs the same query and gets a different set of rows, the phantom is a row that appeared (or vanished) between two identical scans. In the SQL standard, only SERIALIZABLE prevents this (standard REPEATABLE READ does not). Write skew is the subtlest and the one most engineers have never named: two transactions each read the same shared state, each independently conclude their own write is safe, and their combined writes violate an invariant neither one violated alone, the canonical case being two doctors each seeing "2 on call, safe for me to clock out," both clocking out, leaving zero. Write skew is not prevented by REPEATABLE READ or even by snapshot isolation, it requires SERIALIZABLE or an explicit lock.

Real engines diverge from the textbook locking model. Most modern databases use MVCC (multi version concurrency control): rather than blocking readers, the engine keeps multiple versions of each row, so readers see a consistent snapshot as of their transaction's start without ever blocking writers, and writers never block readers. This naturally implements snapshot isolation, each transaction sees the database as it was when the transaction began. Snapshot isolation prevents dirty reads, non repeatable reads, and phantoms (nothing new enters your frozen snapshot), but it still permits write skew, because it only detects conflicts on rows actually written by both sides, not on rows merely read by one and written by the other. This produces a real naming hazard: PostgreSQL's "REPEATABLE READ" is implemented as snapshot isolation, which is stronger than the SQL standard's REPEATABLE READ (no phantoms) but weaker than SERIALIZABLE (write skew still gets through), the label does not tell you write skew is possible. PostgreSQL's actual SERIALIZABLE uses Serializable Snapshot Isolation (SSI), which detects the dangerous read write dependency pattern optimistically and aborts one transaction rather than blocking, meaning any code running at SERIALIZABLE must have retry logic for serialization failures, non negotiably. A side operational note: because MVCC keeps old row versions alive for any active snapshot, a long running transaction, even a read only one left open, holds back vacuum cleanup, causing table and index bloat.

Before reflexively raising the isolation level, reach for a sharper, cheaper tool. A uniqueness constraint enforces an invariant like "only one active subscription per user" at every isolation level, for every write path, forever, sharper than any transaction level setting. An explicit lock  serializes access to exactly the rows an invariant depends on, without paying the cost of SERIALIZABLE across the whole transaction. The hierarchy, sharpest to broadest: schema constraint becomes explicit row lock becomes SERIALIZABLE isolation (with retry logic) becomes re architecting so a single serialized writer owns the invariant entirely.

Workflow: name the invariant the operation must protect, as a sentence becomes identify which reads feed the write decision becomes classify the threat (does another transaction changing a re read row matter? does a range based count/existence check matter? do two concurrent copies reading a shared invariant and writing different rows matter?) becomes choose the minimum sufficient response (a constraint, an explicit lock, or an isolation level) becomes state the concurrency cost (contention, abort/retry rate) becomes write the reasoning down in the code. Pitfalls: assuming REPEATABLE READ (or snapshot isolation) stops write skew, it does not; defaulting every transaction to SERIALIZABLE and eating the throughput cost when READ COMMITTED would've been fine; using SERIALIZABLE where a plain UNIQUE constraint would do the job more cheaply and more permanently; forgetting retry logic on SERIALIZABLE code paths, so serialization failures surface as raw user facing errors; holding a transaction open across a slow network call (a payment API, a third party lookup), needlessly extending lock/snapshot duration; and assuming isolation level names mean the same thing across engines, MySQL's REPEATABLE READ and PostgreSQL's REPEATABLE READ are implemented differently and diverge on what they actually prevent.

Prove it: write out, as two transaction timelines, a dirty read, a non repeatable read, a phantom read, and a write skew, each labeled with the lowest isolation level that prevents it; then take one real operation, choose its isolation level, and justify the concurrency vs correctness trade, noting whether a constraint or explicit lock would serve better.

Level 9, Zero Downtime Migration of a Live Model.

Capability: change a schema under live production traffic, with every step additive and reversible until the very last one.

Concepts in this level's cluster: expand contract (parallel change), dual write, backfill, shadow read, feature flagged cutover, contract, destructive lock, online DDL, runbook.

Teaching. Every model you ship will eventually be wrong, and the expensive version of "wrong" is a schema you must change while it's serving live traffic. The pattern that makes this safe, expand contract, also called parallel change, has one governing rule: every step is additive and independently reversible until the very last one. Expand: add the new shape (a column, a table, an index) without removing or renaming anything; existing rows and queries are entirely unaffected because they don't reference the new shape yet. If a NOT NULL is eventually required, add the column nullable now and add the constraint only after every row has a value. Dual write: update the application so every write path updates both the old and new shapes, this must be exhaustive; a single missed write path (a background job, an admin tool, a raw SQL migration script) is a silent gap that surfaces later as a mismatch. Backfill: populate historical rows that predate the dual write deploy, in small throttled batches, never one giant UPDATE, which takes long duration locks or floods replication; batch by primary key range with a sleep between batches, monitoring replication lag as you go. Shadow read: read from the new shape in production on real traffic, compare silently against the authoritative old shape result, log any mismatch, and ramp the sampled percentage up as the mismatch rate drops to and holds at zero, this is where you actually catch the backfill bug that missed a timezone conversion or the dual write path that forgot a soft deleted edge case. Flagged cutover: only now flip a feature flag making the new shape authoritative for reads, a runtime switch, not a deploy, so rollback is instant. Contract: only after the new shape has been authoritative long enough and you've confirmed via codebase search and query logs that nothing reads the old shape anymore, remove it, this is the one irreversible step, and the reason every prior step staye truncated

The reason old path stays authoritative matters: the old path has months of production validation behind it; the new path has your unit tests and a backfill script. Making the new path authoritative too early means any latent bug becomes a customer facing incident instead of a quiet log entry.

Underneath all of this sits engine specific, version specific knowledge you cannot skip: some DDL is a cheap metadata only operation (adding a nullable column in modern Postgres), while other DDL takes a full table rewriting destructive lock that freezes reads and writes for its duration (adding a NOT NULL column without a default on an older engine, or certain column type changes). The discipline is to look up, before running any DDL on a live table, exactly what lock it takes on your specific engine version, and if it's destructive, either use an online/concurrent variant, use a shadow table copy tool (gh ost, pt online schema change) that swaps a rebuilt table in via rename, or schedule it for the lowest traffic window.

The deliverable mindset throughout is a runbook: a written plan with the explicit rollback action beside every step, verified to actually be executable, so an on call engineer at 3am is reading instructions and executing them rather than reasoning through semantics under pressure. A migration is a duration measured in deployments, not a moment, the system must be correct running old code, a mix of old and new, and pure new code, at every point along the way.

Workflow: name the change precisely in one sentence becomes search the codebase for every write path (scope of dual write) becomes search for every read path (scope of cutover and shadow read coverage) becomes draft all six steps with rollbacks becomes flag every DDL step's lock type and avoidance strategy becomes deploy Expand, verify, hold a traffic cycle becomes deploy Dual write, verify both shapes populate, hold a cycle becomes run the throttled Backfill, monitoring replication lag becomes deploy Shadow read, ramp 1% becomes 10% becomes 50% becomes 100% as mismatches resolve to zero becomes flip the cutover flag, watch error rate/latency for 15 minutes becomes hold the dual write for a full traffic cycle as a free rollback window becomes deploy Contract only once codebase search and query logs both confirm the old shape is unreferenced. Pitfalls: a "fast flip" one step rename with no parallel period at all; an unthrottled single statement backfill that saturates replication and pages the whole on call rotation; skipping shadow reads because "the test suite covers it", staging data never fully represents production's edge cases; contracting before every reader (including that once weekly billing reconciliation job) has actually migrated; running destructive DDL on a hot table at peak traffic; a runbook with no rollback column, turning "what do we do if step 4 fails?" into a live argument during an incident; and forgetting a write path entirely, discovered only weeks later when a stale data report surfaces.

Prove it: write a full expand contract migration runbook for a real schema change, every step in order with its explicit rollback action beside it, flagging any step that takes a destructive lock on your engine and how you avoid or sequence around it.

Level 10, Consistency Across Services, and the Schema as Lasting Contract.

Capability: hold correctness together once the data no longer lives in one database that can wrap everything in a single ACID transaction.

Concepts in this level's cluster: saga, compensating action, pivot transaction, orchestration vs. choreography, dual write problem, transactional outbox, at least once delivery, idempotency, dedup key, eventual consistency (as a UX contract), schema contract, backward compatibility, event versioning.

Teaching. A single ACID transaction cannot span services, no shared lock manager, no shared commit. Two phase commit exists but is an availability liability at production scale (every participant must lock across a network hop; one slow node blocks everyone). The answer is not to resurrect distributed transactions, it's to accept there's no global atomicity and design explicitly for the failures that follow, using a saga: a sequence of local transactions, one per service, each paired with a compensating action, a new, forward direction transaction that semantically undoes the prior step's business effect (a refund, not a rollback; the original transaction already committed and the past is immutable). Compensations must be designed alongside each step before the saga ships, a step with no writable compensation either needs redesigning or needs to be marked explicitly as a pivot transaction: an irrevocable step (an email sent, a trade submitted) after which the saga can only go forward, retrying until it succeeds. Sagas have no automatic rollback, only forward recovery (retry) or backward recovery (run compensations in reverse for steps that already succeeded).

You drive the saga one of two ways. Orchestration: a central coordinator explicitly calls each step and decides on compensations when one fails, business logic lives in one readable place, and a crash mid saga leaves it durably "stuck" at a known step, resumable on recovery; this is the manageable failure mode. Choreography: each service reacts to events from the previous step with no central coordinator, loosely coupled and easy to extend by just adding a new subscriber, but nobody owns the full saga state, so a missed compensation event leaves silent, undetected inconsistency that can only be found by a reconciliation job; this is the harder to manage failure mode, and choreography systems often grow a "saga tracker" that is orchestration in disguise. Use choreography for simple linear flows with a team comfortable reading distributed logs; use orchestration for anything with conditionals, complex branching, or where step by step auditability matters.

Publishing an event as a follow up statement after a database commit is the dual write problem: the commit and the publish are not atomic, so a crash between them either loses the event entirely or announces a change that was never persisted, and at production scale, this eventually happens. The fix is the transactional outbox: write the domain change and an outgoing event row in the same local transaction, so both commit or neither does. A separate relay process (polling, or a change data capture consumer on the replication log) reads unpublished outbox rows and publishes them, marking them sent, guaranteeing at least once delivery, which necessarily means duplicates are possible if the relay crashes after publishing but before marking sent.

At least once delivery means every consumer must be idempotent, processing the same event twice must produce the same net effect as processing it once. Some operations are naturally idempotent (setting a status to a fixed value, an upsert). Operations that aren't (inserting a new row, charging a card, sending an email) need an explicit dedup key: the consumer checks a processed events table for the event's own id before acting, and if found, skips, the check and record must happen atomically in the same local transaction as the domain write, in the same database, or you've just recreated the dual write problem one layer down.

Eventual consistency should never be presented as an apology, it's a contract, stated in concrete terms: what's immediately consistent (a user's own order history), what's eventually consistent (a product's displayed inventory count), the staleness window in real units ("up to 30 seconds"), the user visible consequence during that window, and the recovery path when the window causes a conflict ("sold out" message with alternatives). Writing this contract is a forcing function, if you can't name the staleness window, you haven't measured it; if you can't name the recovery path, you haven't designed one.

The synthesis that gives this level its name: the schema and the events it emits are the most durable contract in the system, outliving the framework, the language, and the team that wrote them. The rules: add fields, never repurpose their meaning (a new archived at column, not overloading status with a new value that changes what existing consumers' pattern matching assumes); deprecate before removing, with a real migration window; version events explicitly (a version field in every payload, incrementing on any backward incompatible change, with the relay publishing both versions during the transition and dropping the old one only once every known consumer has migrated); and treat the schema like a public API, the same rigor you'd apply to an external customer facing API applies to a shape three of your own internal services silently depend on.

Workflow: map the operation into named local steps, one per service becomes write the compensation for every reversible step and mark pivot steps explicitly becomes choose orchestration or choreography and document the partial failure states each leaves becomes design the outbox per publishing service (table shape, relay mechanism, dead letter handling) becomes design idempotency per consuming service (dedup key, same transaction atomicity, retention window) becomes write the eventual consistency contract in plain English becomes write the versioning rule for the schema and its events becomes assemble all of this into one consistency dossier becomes walk every step asking "what if this fails permanently?" and "what if this succeeds but the message is delayed or duplicated?" Pitfalls: reaching for a distributed transaction (2PC) instead of accepting local only atomicity and designing real compensations; a saga with a compensation that's really just "delete the row" and ignores downstream dependents, or with no compensation at all ("we'll figure it out if it happens"); dual writing data and events without an outbox; a non idempotent consumer under at least once delivery producing duplicate reservations on a broker retry; hiding eventual consistency from product and users until the first stale data complaint gets treated as a bug instead of a known, designed tradeoff; repurposing an existing field's meaning instead of adding a new one; and shipping an unversioned event that a schema change silently breaks for every consumer still expecting the old shape.

Prove it: produce an end to end consistency dossier for a multi service operation, the saga as ordered local transactions each paired with its compensation; an orchestration vs choreography choice with its partial failure states; an outbox design showing the atomic local write; a consumer idempotency scheme naming the dedup key and where it lives; a plain English eventual consistency contract for product; and a versioning rule so a future team can evolve the schema and events without a rewrite.

Glossary.
ACID, Atomicity, consistency, isolation, durability: the four guarantees a transactional database provides.
Access pattern, The set of queries a feature actually issues against the schema, at roughly their real frequencies.
Adjacency list, A tree encoding where each node stores its parent's ID; simple writes, recursive query reads.
Aggregate, A cluster of data that changes together, has one consistency requirement, and is owned by one transaction.
Aggregate boundary, The line separating what belongs inside one aggregate from data better kept separate.
Append only, A modeling style where facts are only ever inserted, never updated or deleted; preserves an immutable history.
At least once delivery, A messaging guarantee that an event will be delivered at least once, implying possible duplicates.
Attribute, A single fact stored about an entity; maps to a column or field.
Audit log, A record of who changed what and when; most useful append only and immutable.
Backward compatibility, Evolving a schema/event so existing consumers keep working unmodified, typically by adding fields rather than repurposing or removing them.
Backfill, Populating a newly added column/table with data derived from existing rows, ideally in small throttled batches.
BCNF, A stricter variant of 3NF requiring every determinant to be a candidate key.
Bitemporal, Tracking both valid time and transaction time so you can ask what the system believed, as of a given date, about a fact true during a given period.
Candidate key, Any minimal column set that uniquely identifies rows.
Cardinality, How many of one entity relate to how many of another: 1:1, 1:N, or M:N.
Choreography, Saga coordination where each service reacts to events with no central coordinator.
Class table inheritance (CTI), A base table joined to per subtype tables; clean constraints, join cost.
Closure table, A table storing every ancestor descendant pair in a tree; fast joins for subtree and ancestry queries.
Compensating action, A new transaction that semantically undoes a prior saga step's business effect.
Composite key, A primary key made of two or more columns together.
Concrete table inheritance, A fully independent table per subtype with no shared base table.
Consistency (ACID), A committed transaction leaves the database satisfying all defined constraints.
Contorted query, A query needing excessive joins, large set aggregation, or naive N+1; a design signal on a hot path.
Contract (migration), The final expand contract step: removing the old shape once nothing reads or writes it.
Cutover, The moment reads switch to the new shape in a migration, ideally behind a feature flag.
Dedup key, A unique identifier a consumer records to detect and skip duplicate event deliveries.
Deletion anomaly, Removing one fact silently destroys an unrelated fact sharing the same row.
Denormalization, Deliberately duplicating or precomputing data for cheaper reads, at the cost of sync obligations.
Derived value, A value computable from other stored data; drift is a stale cache, not corruption.
Destructive lock, A DDL operation that blocks reads/writes for its duration.
Dirty read, Reading another transaction's uncommitted data that may later roll back.
Document model, Data stored as self contained nested documents, optimized for join free reads/writes of an aggregate.
Dual write, Writing the same change to two destinations; fragile without shared atomicity.
Dual write problem, Committing a database change but separately, non atomically, publishing an event, the two can diverge.
Eager loading, Fetching related data up front to avoid N+1.
Entity, A distinguishable thing in the domain you store data about; becomes a table or document.
Eventual consistency, Replicas/services converge to a consistent state after a bounded delay rather than instantly; should be stated as a concrete contract, not an apology.
Exclusive arc, A polymorphic technique using multiple nullable typed FKs plus a constraint enforcing exactly one is set.
Expand contract, A safe migration pattern: add the new shape, run both in parallel, remove the old shape last. Also called parallel change.
Explicit lock, A deliberately acquired lock (e.g. ) serializing access where isolation level alone is insufficient.
Feature flag, A runtime switch toggling a code/data path without a deploy; gates migration cutovers.
First normal form (1NF), Each column holds one atomic value; no repeating groups.
Foreign key, A column referencing another table's primary key; an enforceable promise the referenced row exists.
Functional dependency, Knowing one column's value determines another's.
Hard delete, Physically removing a row.
Idempotency, Processing the same operation/event multiple times has the same effect as once.
Insertion anomaly, Being unable to record one fact without inventing an unrelated one.
Invariant, A consistency rule that must always hold for an aggregate.
Isolation level, The setting controlling how much of concurrent transactions' in progress state is visible to others.
Join table, An intermediary table resolving an M:N relationship into two 1:N relationships.
Materialized path, A tree encoding storing each node's full root to self path as a string; fast prefix reads, costly moves.
Materialized view, A stored, precomputed query result the database or app refreshes on schedule or on write.
MVCC, Multi version concurrency control; keeps row versions so readers get a consistent snapshot without blocking writers.
N+1 query problem, Fetching a list with one query, then one more query per row, instead of a small fixed number.
Natural key, A primary key drawn from real world data (email, SSN); risky because such values change or get reused.
Nested set, A tree encoding using left/right bound integers per node; fast range query reads, expensive renumbering writes.
Non repeatable read, Re reading the same row mid transaction and getting a different value.
Normalization, Arranging data so each fact lives in exactly one place.
Optimistic concurrency, Detecting write conflicts at commit time rather than locking up front.
Orchestration, Saga coordination where a central coordinator drives each step.
Parallel change, Another name for expand contract, emphasizing old/new shapes running simultaneously.
Partial dependency, A non key column depending on only part of a composite key.
Phantom read, Re running the same WHERE clause and getting a different row set due to a concurrent insert/delete.
Pivot (transaction), An irrevocable saga step after which the saga can only proceed forward.
Polymorphic association, A relationship where a reference can point to rows in several different entity tables.
Precomputed aggregate, A stored running total/count maintained to avoid recomputing it on read.
Primary key, The attribute(s) uniquely identifying a row; must be stable, unique, never reused.
READ COMMITTED, Prevents dirty reads; allows non repeatable and (per standard) phantom reads.
READ UNCOMMITTED, Allows dirty reads; rarely used intentionally.
Referential integrity, The guarantee every foreign key points to a row that actually exists.
Relational model, Data in normalized tables connected by keys; optimized for integrity and ad hoc queries.
Relationship, A connection between entities, characterized by cardinality.
REPEATABLE READ, Forbids dirty and non repeatable reads; phantom/write skew behavior varies by engine.
Runbook, A step by step operational plan with an explicit rollback action beside every step.
Saga, A sequence of local transactions across services linked by compensating actions.
Schema contract, The durable agreement a schema and its events represent to all consumers; outlives any individual code.
Second normal form (2NF), Eliminates partial dependencies on a composite key.
SERIALIZABLE, The strictest isolation level; equivalent to some serial execution order; prevents all four anomalies.
Shadow read, Reading from both old and new paths and comparing, without affecting the caller, to verify a migration before cutover.
Single table inheritance (STI), All subtypes in one wide table with nullable subtype specific columns.
Snapshot isolation, An MVCC based level giving each transaction a consistent start of transaction snapshot; prevents dirty/non repeatable/phantom reads but not write skew.
Soft delete, Flagging a row as deleted (deleted at) rather than removing it; recoverable but taxes every query, constraint, and index touching the table.
Source of truth, The authoritative copy of a fact; a duplicated value that becomes one means drift is silent corruption, not a stale cache.
Staleness window, The period during which a denormalized copy or cache may lag its source.
Surrogate key, A generated identifier (auto increment, UUID) with no business meaning, used as a stable primary key.
Temporal data, Data modeled with time as a first class dimension so historical states can be queried directly.
Third normal form (3NF), Eliminates transitive dependencies between non key columns.
Tombstone, The marker left by a soft delete or a distributed store deletion, preventing reappearance.
Transaction, A group of operations that commit or roll back as one atomic unit.
Transaction time, When the database recorded that it knew a fact, distinct from when the fact was true in the world.
Transactional outbox, Writing the domain change and an outgoing event row in the same local transaction, with a relay publishing separately.
Update anomaly, The same fact stored in multiple rows, updated in one but not the others, producing a contradiction.
Valid time, The period during which a fact was actually true in the real world.
Workload, The full aggregate of a system's access patterns, including their relative frequencies and read/write ratio.
Write skew, Two transactions each reading shared state, each writing safely in isolation, together violating an invariant neither saw alone. Prevented only by SERIALIZABLE or an explicit lock.
Zero downtime migration, A schema change executed without offline time or blocked traffic, typically via expand contract.


Part 5. Er Sketch.

Entities, Attributes, Relationships: Your First Honest Model.
The schema is the floor plan you draw before pouring concrete: get it wrong on paper and you spend the next two years jackhammering load bearing walls.

Tier: Beginner Lesson handle: An entity relationship sketch of a familiar domain, every entity with attributes, every relationship labeled by cardinality, primary keys marked, foreign keys drawn as arrows, join tables made explicit, and one surrogate vs natural key choice justified.

Intuition.

Imagine you are hired to redesign a small public library. On your first day you walk through the building and take notes. You notice things: shelves of books, a wall of membership cards, a stack of checkout slips, a room of staff desks. Then you notice facts about those things: each book has a title, an ISBN, a publication year. Each member has a name, an email, a join date. Each checkout slip records which book went home with which member, and when it is due back.

Finally you notice connections: a member can check out many books at once; a book can be checked out by many different members over its lifetime; a staff member manages exactly one branch, and a branch has exactly one manager.

That is the whole job. Things, facts about things, and connections between things. When you sit down to design a database schema, you are doing exactly this walk through, except instead of a physical building you are walking through a domain described in plain language, and instead of a notepad you are producing a drawing that a database engine can enforce.

The drawing is called an entity relationship sketch, and it is the first honest answer to the question "what is this system actually storing?" Before you write a single, before you pick a framework or a cloud provider, you need this drawing. It does not need to be beautiful. It needs to be honest.

The reason this matters so much, the reason the whole guide opens here, is that a schema is not like application code. You can refactor a function in an afternoon. You can rename a variable across ten files in minutes. But a schema that has been running in production for a year with a million rows in it is concrete that has already cured. Every mistake you baked in is now structural. So the discipline of drawing before building is not perfectionism; it is the minimum viable caution.

What's actually happening.

Entities are the nouns.

An entity is a distinguishable thing in your domain that you need to store data about. A good rule of thumb: if you would give it a row in a table, it is an entity. Users are entities. Orders are entities. Products are entities. Reviews are entities.

What is not an entity? A single fact, a number, a name, a timestamp, is an attribute, not an entity. The user's email address is not an entity; it is a fact stored about a user. The date an order was placed is not an entity; it is a fact stored about an order. The confusion between entities and attributes is one of the two most common beginner mistakes (the other is conflating a relationship with an entity, covered below in Pitfalls). When you are unsure, ask: "Would I ever need to query this thing independently, relate it to many different other things, or track facts about it separately?" If yes, it is an entity. If it is just a descriptor, it is an attribute.

Entities become tables in a relational model. Each row is one instance of that entity.

Attributes are the facts.

An attribute is a single fact stored about an entity. It maps to a column in a table (or a field in a document). The keyword is single: one column, one fact, one value per row.

This constraint, one value per cell, is actually the root of first normal form, which you will study deeply in rung 2. For now, just notice that the moment you find yourself wanting to store a list inside a single cell ("comma separated tags", "a JSON array of phone numbers", "a pipe delimited list of permissions"), you have spotted an entity masquerading as an attribute. Lists mean there is another entity hiding inside what you thought was a simple fact.

Attributes have types: a string, a number, a date, a boolean. Choosing the right type is part of modeling, a phone number stored as an integer loses leading zeros and cannot hold international formatting; an email stored without a case insensitive uniqueness constraint will give you duplicate users. These decisions feel small but they are structural.

Relationships are the connections.

A relationship is a connection between two (or occasionally more) entities. "A user places orders" is a relationship between the User entity and the Order entity. "A product belongs to a category" is a relationship between Product and Category.

Relationships have two important properties: a name and a cardinality. The name comes from reading the domain sentence naturally: "user places order", "product belongs to category", "student enrolls in course". The cardinality says how many of one side can relate to how many of the other.

Cardinality: the spectrum from one to many.

Cardinality is not a binary, it is a spectrum with three main shapes, and reading it wrong is the most expensive diagramming error you can make.

One to one (1:1). One instance of A relates to exactly one instance of B, and vice versa. A user profile and a user's private settings object. A country and its capital city (if you model them separately). One to one relationships are rarer than they look, and when you see them you should ask whether the two entities could just be merged. Sometimes there is a good reason to keep them separate, different access patterns, different security scopes, an optional extension that most rows don't have, but you should name the reason explicitly.

One to many (1:N). One instance of A relates to many instances of B, but each instance of B relates to exactly one A. This is the workhorse of relational modeling. A customer has many orders; each order belongs to exactly one customer. A blog post has many comments; each comment belongs to exactly one post. In a relational database this is implemented by putting a foreign key on the "many" side (the order, the comment) pointing back to the "one" side (the customer, the post).

Many to many (M:N). One instance of A can relate to many instances of B, and one instance of B can relate to many instances of A. A student enrolls in many courses; a course has many students enrolled. An article can have many tags; a tag can be on many articles. A product can appear in many orders; an order can contain many products.

Here is the most important thing to internalize about many to many: a relational database cannot store a many to many relationship directly between two tables. The relationship itself has to become a third thing, a join table, that holds one row per pair. That join table almost always has attributes of its own. For student course enrollment, the join table is enrollments, and it stores not just which student and which course but also the grade, the enrollment date, whether the student is auditing or for credit. The join table is not a technicality; it is a real entity in your domain. The sentence just didn't say it out loud.

Whenever you identify a many to many relationship, your next question must be: "What do I need to know about this connection?" The answer tells you what attributes live on the join table.

Identity: giving each entity a stable address.

Every entity needs a primary key, an attribute (or combination of attributes) that uniquely identifies each row. The primary key is the address of the row. Other tables will point to it. It must be stable (never changing after it is assigned), unique (no two rows share it), and never reused (if a row is deleted, its key is retired, not handed to a new row).

This leads to a practical choice you will make on every entity: natural key vs surrogate key.

A natural key is a key drawn from real world data. An email address could be a natural key for a user. An ISBN could be a natural key for a book. A social security number could be a natural key for a person. Natural keys are appealing because they are meaningful, you can read one and know what it refers to without joining to another table.

The problem is that real world data changes, gets duplicated, or violates uniqueness in ways that surprise you later. Emails change when people switch providers or get married. ISBNs have historical formatting inconsistencies. SSNs have reuse and fraud complications. A key that is correct today and wrong in two years is a structural defect, because every foreign key in your system that pointed to it must now be updated too.

A surrogate key is a generated identifier with no business meaning, an auto incrementing integer, a UUID, or some other generated value. It is stable by design: nothing in the real world can change it, because it corresponds to nothing in the real world. The tradeoff is that it is opaque, seeing or tells you nothing, but that opacity is the point. Surrogates are almost always the safer default.

Composite keys exist too: a primary key made of two or more columns together. The enrollment join table naturally uses as its composite key, because the same student should not appear twice in the same course. Composite keys are correct in these cases, but they make foreign keys more complex (everything that points to this row must carry all columns) and can become awkward when three or four columns are needed.

The choice is not always obvious and does not need to be absolutist. You can give a surrogate key as the primary key and put a unique constraint on the natural key as well, enforcing business uniqueness without depending on the natural key for references. This is frequently the best of both worlds.

Foreign keys: an enforceable promise.

A foreign key is a column in one table that holds the primary key of a row in another table. It is a promise: "this row refers to that row, and that row exists." The database can enforce this promise, it is called referential integrity, and you should let it.

When you declare a foreign key, you also declare what happens when the referenced row is deleted. This is not a detail; it is policy. The three main options:
(or ): refuse to delete the parent row if any child rows reference it. The library cannot delete a member who still has books checked out.: automatically delete all child rows when the parent is deleted. If a blog post is deleted, delete all its comments too.: set the foreign key column to NULL in the child rows when the parent is deleted. If a staff member leaves, their authored articles' author id becomes NULL (they become anonymous).

Choosing wrong here causes real harm. Cascade when you should restrict and you silently destroy data. Restrict when you should cascade and you leak orphaned rows. Set null when you should restrict and you break query invariants. The choice should be documented alongside the schema, not buried in migration files.

The workflow (copy this).

Follow these seven steps every time you model a new domain from a plain language description.

Step 1: List the nouns.
Read the domain description slowly. Underline every noun that seems like something the system needs to store independently. Write them down as entity candidates. Do not filter yet, just collect.

Step 2: Attach facts to each entity.
For each entity candidate, list what you need to know about it. These become attribute candidates. If an "attribute" is itself a thing with multiple facts about it, it is probably another entity. If an "attribute" is really a list, see step 5.

Step 3: Draw the connections.
Read the domain description again. Find every sentence that connects two nouns: "a user places an order", "a post has comments", "a student enrolls in a course". Draw a line between each pair of entities. Name the line from the domain sentence.

Step 4: Label the cardinality.
For each connection, read it in both directions and ask: can one A relate to many Bs? Can one B relate to many As? Assign 1:1, 1:N, or M:N. Write the labels on both ends of the line.

Step 5: Surface every M:N as a join table.
For each many to many, create a new entity (the join table). Name it from the relationship (enrollment, order line, article tag). Ask what attributes live on this join table, they are facts about the connection, not about either entity alone. Add them to the join table's attribute list.

Step 6: Assign primary keys.
For each entity, decide on a primary key. Default to a surrogate (auto increment or UUID) unless there is a clear, stable natural key with good uniqueness properties. For join tables, decide between a composite key of the two foreign keys or a separate surrogate; composite is usually fine and cleaner. Mark the primary key on your diagram (usually with PK).

Step 7: Draw the foreign keys as arrows.
For every 1:N relationship, add a foreign key column to the "many" side pointing at the "one" side's primary key. For every join table, add two foreign key columns pointing at the two parent entities. Draw these as arrows on your diagram. For each arrow, note the behavior alongside it.

After step 7, check: every relationship in the domain is represented. Every M:N is resolved to a join table. Every table has a primary key. Every FK has an policy. That is a complete first sketch.

Produce the artifact.

Use this template as your starting point. Fill in your domain's entities, attributes, and relationships. The format is plain text so you can do it in any editor; convert to a visual tool (dbdiagram.io, draw.io, or your database IDE's diagram view) once the thinking is done.

Worked mini example, a blogging platform:

The blogging schema above: post tags is the join table the many to many between Post and Tag actually requires.

Pitfalls.

Pitfall 1: Stuffing a list into a single column.
The tell: you have a column called tags, permissions, phone numbers, or categories that holds a comma separated string, a JSON array, or any multi value encoding.
Fix: extract the list into its own entity and resolve the relationship. If each item in the list is just a string with no attributes, a join table with a value column suffices. If items have multiple attributes, you have a full entity on your hands. This is almost always how it works out, what looks like a list at first reveals attributes when you ask "what do I need to know about each one?"

Pitfall 2: Using a mutable natural key as the primary key.
The tell: you chose email as the PK for users, or username, or slug, and now your foreign keys all carry that string rather than an integer or UUID.
Fix: add a surrogate key as the PK and put a unique constraint on the natural key. References in other tables point to the surrogate. The natural key can now be updated in one place without cascading changes through every FK in the system. The refactor is cheap now; it is expensive after millions of rows exist.

Pitfall 3: Forgetting the join table on a many to many.
The tell: you have students and courses and a column course ids on the student or student ids on the course (see Pitfall 1), or you try to put a FK directly on one side without realizing one student maps to many courses.
Fix: pause and ask "can one student be in multiple courses?" and "can one course have multiple students?" Both yes means M:N. Create the enrollments join table. Ask what you need to know about each enrollment. Write it down.

Pitfall 4: Modeling a relationship as an entity, or an entity as a relationship.
The tell: you have an entity called UserHasProduct with only two columns, user id and product id, and nothing else, and you are unsure why it exists. Or conversely, you have what should be a join table but you modeled it as a column on one of the parent entities.
Fix: the test is simple. Does this thing have facts of its own (beyond the two keys), or does it accumulate over time (many rows per pair)? If yes to either, it is a real entity (the join table variety). If it is truly just "user owns product" with a timestamp at most, the join table is correct, it is fine to have a join table with only FKs and a created at.

Pitfall 5: Leaving foreign keys unenforced.
The tell: you designed foreign keys in your diagram but did not actually declare them in the schema, relying on the application to maintain consistency. Six months later a bug in a migration script leaves orphaned rows. Queries silently produce wrong results.
Fix: declare every FK in the schema with the intended behavior. Let the database refuse bad inserts. "We'll handle it in the application" is a bet against every future developer, every batch job, every direct database admin operation that will ever touch the data.

Pitfall 6: Assigning without reading it aloud.
The tell: you added because it was the default or it seemed convenient. You did not ask "if I delete a user, do I want to automatically delete all their orders?"
Fix: read every cascade rule aloud as a business sentence. "Deleting a user deletes all their orders." "Deleting a post deletes all its comments." If the sentence sounds alarming, it is alarming. Use RESTRICT and handle the cleanup explicitly in the application or a controlled migration.

Terms used.
Entity, a thing in the domain you store data about (a user, an order); becomes a table.
Attribute, a single fact stored about an entity, mapped to a column or field.
Relationship, a connection between entities, characterized by its cardinality and often enforced by a foreign key.
Cardinality, how many of one entity relate to another: one to one, one to many, or many to many.
Join table, an intermediary table that resolves a many to many relationship into two one to many relationships.
Primary key, the attribute (or set) that uniquely identifies a row; must be stable, unique, and never reused.
Surrogate key, a generated identifier (like an auto increment id or UUID) used as the primary key instead of a natural value.
Natural key, a key drawn from real world data (like an email); risky because such values can change or be reused.
Foreign key, a column that references a primary key in another table; an enforceable promise that the referenced row exists.
Referential integrity, the guarantee that every foreign key points to a row that actually exists.
Normalization, arranging data so each fact lives in exactly one place, removing redundancy form by form. (Explored in depth starting at rung 2.)
First normal form (1NF), eliminates repeating groups; each column holds a single atomic value. (The immediate next stop after this lesson.)

Going deeper.

Read: The classic introduction to entity relationship modeling is Peter Chen's original 1976 paper "The Entity Relationship Model, Toward a Unified View of Data." It is short, readable, and shows you the formal notation that most modern diagramming tools inherit. You do not need it to proceed, but reading it once makes all the diagram conventions click into place.

Practice: Take any app you use daily, a to do list, a music streaming service, a ticket booking site, and write out its ER sketch from scratch before looking anything up. List the nouns you interact with as a user. Identify their attributes. Find every relationship and label the cardinality. Surface every join table. Then look up any public schema or data model for that app if one exists and compare. The gaps between your model and theirs are the lesson.

Bridge to rung 2, Normalization and the Shape of Truth:
Once you have a sketch, you will discover that some entities contain redundancy. A book's author name might appear in both the books table and an authors table. An order's shipping address might duplicate the customer's address. These redundancies are not accidents, they are what happens when you model quickly and honestly. Normalization is the discipline of finding and eliminating them systematically, one form at a time.

The way you will feel the problem before you understand the theory: try to update the author's name in your schema and realize you have to change it in three places, and there is nothing stopping you from changing it in two and missing the third. That inconsistency, one fact, multiple locations, getting out of sync, is called an update anomaly, and it is the engine that drives everything in rung 2.

Come to rung 2 with your ER sketch and at least one example of redundancy you can already see in it. The lesson will give it a name and a systematic cure.


Part 6. Normal Forms.

Normalization and the Shape of Truth.
One fact, one place: redundancy is not merely wasteful, it is a lie waiting to happen, because two copies of the same fact will eventually disagree.

Tier: Beginner Lesson handle: A messy wide table normalized step by step to 3NF, with one sentence per step naming the exact anomaly that step removes, ending in the final tables and their keys.

Intuition.

Imagine a small town before computers. Every time someone moves, the post office writes their new address on a sticky note. The pharmacy writes it on a different sticky note. The library has one, the school has one, the town tax office has one. When Maria Garcia moves from 14 Elm Street to 22 Oak Avenue, she has to find every single sticky note in every single drawer and update it by hand. She gets most of them. The pharmacy, being busy, gets the note three days late. The school never gets the memo. A week later, a package is delivered to 14 Elm Street. A prescription reminder goes to 22 Oak Avenue. A school report card goes to 14 Elm Street.

Maria's address is now simultaneously two different values in the same town's record system. Nobody knows which one is right. Nobody knows how many copies exist. Nobody can trust any of them.

This is exactly what an unnormalized database looks like. A single fact, Maria lives at 22 Oak Avenue, is scattered across dozens of rows, duplicated in dozens of columns, owned by nobody, trusted by nobody. The moment any one copy diverges from the others, you have not just a bug; you have a contradiction baked into your permanent record.

Normalization is the discipline of making the town agree: each fact lives in exactly one place, maintained by exactly one mechanism. When that fact changes, exactly one row changes. Every other place that needs it looks it up. The redundancy disappears. The contradictions become structurally impossible.

The three normal forms are not arbitrary academic rules. They are each the answer to a specific, painful class of problem you will encounter when building real software. You learn to recognize the problem first, and then the form names the cure.

What's actually happening.

The unnormalized starting point: repeating groups.

Consider a table a developer might naively build for a small online course platform. They want to track which courses each student is enrolled in and who teaches those courses:

This is a repeating group: the same logical structure (a course enrollment) appears multiple times as a horizontal block of columns. The maximum number of courses is baked into the schema itself. A student with four courses cannot be represented. A student with one course leaves six columns empty. You cannot query "all students in course CS101" without writing a mess of OR conditions checking each course slot.

This is the pre 1NF state. The fix is to ungroup: each enrollment gets its own row.

First Normal Form (1NF): one value per cell, no repeating groups.

The rule: Every column holds a single, atomic value. No column contains a list, a set, or a repeated group structure. There exists at least one candidate key that uniquely identifies each row.

After applying 1NF:

Now each row represents exactly one enrollment. The composite primary key is, together they uniquely identify a row.

What anomaly this removes: The repeating group anomaly. Before 1NF, you could not represent a fact (a fourth enrollment) at all without restructuring the table. You also could not query across all enrollments with a single predicate. 1NF gives you a uniform, queryable structure.

Notice, though, what is still wrong. student name and instructor name are repeated on every relevant row. If Alice Chen legally changes her name, you have to update multiple rows. If every student drops CS101 until the last one, and that last student drops it too, you lose the fact that Prof. Okafor teaches CS101, it evaporates with the last row. These are the 2NF and 3NF problems, respectively.

Second Normal Form (2NF): no partial dependencies.

The rule: The table is in 1NF, and every non key column depends on the whole primary key, not just part of it.

This only applies when you have a composite primary key. A table with a single column key is automatically in 2NF.

Our key is. Ask about each non key column:
student name, does it depend on both student id and course id? No. It depends only on student id. Alice Chen's name is Alice Chen regardless of which course row we're looking at. This is a partial dependency.
course name, does it depend on both? No. It depends only on course id. "Intro to CS" is "Intro to CS" regardless of which student row we're looking at. Another partial dependency.
instructor name, depends only on course id. Another partial dependency.

The fix is to decompose: split the partially dependent columns into their own tables, carrying only the key they actually depend on.

What anomaly this removes: The 2NF step removes partial dependency redundancy. Specifically:
Update anomaly: Before, changing Alice's name required updating every row where she appeared. Now it's one row in students.
Deletion anomaly: Before, if all students dropped CS101, the fact that Prof. Okafor teaches it would disappear. Now that fact lives in courses, independent of enrollment.
Insertion anomaly: Before, you could not add a new course to the catalog without inventing a fictitious student enrollment. Now you can insert a row in courses freely.

Third Normal Form (3NF): no transitive dependencies.

The rule: The table is in 2NF, and every non key column depends directly on the primary key, not on another non key column.

Our courses table is almost there, but look at it again. Suppose we add a department column and a department building column:

Now ask: does dept building depend on course id? Indirectly, yes, but really it depends on department. The building is a fact about the department, not about the course. The chain is. That middle arrow, from department to dept building, is the transitive dependency.

The tell: if you could determine dept building from a non key column (department) alone, without knowing the primary key (course id), then you have a transitive dependency.

The fix, again, is decomposition:

What anomaly this removes: The 3NF step removes transitive dependency redundancy. If CompSci moves to a new building, you change one row in departments. Before, you'd have to update every CS course row. If all CS courses were ever deleted, you'd also lose the fact that CompSci lives in Turing Hall. Now that fact is safe in its own table.

Boyce Codd Normal Form (BCNF): the stricter cousin.

BCNF tightens the 3NF rule slightly. In 3NF, there is a narrow exception: a transitive dependency through a non key column is tolerated if the right side is part of a candidate key. BCNF closes this loophole: every functional dependency must have a superkey on its left side, full stop.

In practice, the difference between 3NF and BCNF rarely matters for straightforward tables. It shows up in tables with multiple overlapping candidate keys, which is uncommon in everyday application schemas. For rung 2, the practical takeaway is: reach 3NF by default, be aware BCNF exists and is slightly stricter, and do not worry about the edge case until you are staring at it concretely.

The three anomalies as the why.

It is tempting to memorize the forms as rules and apply them mechanically. Resist this. The forms are just names we give to the solutions. What you actually want to internalize are the three failure modes, because you will feel them before you can name them.

Update anomaly. The same fact lives in multiple rows. You change one and miss another. Now your database contains a contradiction. This is the most common and the most insidious because it is often silent, nobody knows the data is wrong. In the sticky note analogy: you updated 47 of the 48 sticky notes. The 48th is still wrong. Nobody knows about the 48th.

Insertion anomaly. You want to record a real world fact, but you cannot insert it without also fabricating another, unrelated fact. In the pre 2NF enrollments table, you cannot add a new course to the catalog without simultaneously inventing a fake student enrollment. The schema has coupled two independent concerns, the existence of a course and the existence of an enrollment, into one row. You are forced to lie to tell the truth.

Deletion anomaly. You delete what you mean to delete, and something else disappears silently. The last student drops CS101. The enrollment row is gone. And with it, the fact that Prof. Okafor teaches CS101 is also gone, even though nobody intended to delete that. The schema mixed two independent facts, who enrolled, and who teaches, into a single row.

When you look at a table and feel vague discomfort, run the three anomaly checks. "What happens if I update this column on just one row?" "What do I have to invent to insert a row?" "What unrelated fact do I lose if I delete this row?" The answers will tell you where your dependencies are tangled.

Normalization is a spectrum, not a finish line.

3NF is the conventional stopping point for most application schemas. It eliminates the most painful class of redundancy without producing so many tables that every query becomes a seven way join. It is not a moral position. It is a practical default.

Higher normal forms exist (4NF, 5NF, domain key normal form) and address even more subtle dependency anomalies involving multi valued dependencies and join dependencies. These are rarely the right answer for production application schemas. They produce deeply fragmented data that is hard to query and hard to understand.

More importantly, you will sometimes deliberately stop before 3NF, or even deliberately denormalize a table that was once in 3NF, because the read workload demands it. A reporting table that is queried a million times a day and written once an hour might deliberately copy student name next to each enrollment row so reports can avoid a join. This is not a mistake. It is a deliberate tradeoff, taken with open eyes, with a named strategy for keeping the copies in sync. Rung 4 is entirely about how and when to make that trade. For now, understand that 3NF is the baseline you start from, not the ceiling you aspire to.

The workflow (copy this).

Follow this procedure every time you encounter a table that feels wrong, or every time you are designing a table from scratch with more than a few columns.
Write down the candidate key first. Before you can evaluate 2NF, you need to know what uniquely identifies a row. If you cannot name the key, stop here. A table without a clear key is not even in 1NF in spirit.
Check for repeating groups. Are there column groups like? Are there columns that contain comma separated lists? Are there JSON columns stuffing multiple instances of the same sub structure? If yes, ungroup: move the repeating structure to its own table with a foreign key back to the parent.
Check for partial dependencies (2NF). For every non key column, ask: does this column depend on the entire key, or only on part of it? List any partial dependencies you find. For each, split the dependent columns into a new table with the partial key as its primary key.
Check for transitive dependencies (3NF). For every non key column pair (A, B), ask: can I determine B from A alone, without knowing the primary key? If yes, that is a transitive dependency. Move B, and all columns that depend on A, into a new table keyed by A.
Re run the three anomaly checks on each resulting table. "What happens if I update one row here but not others?" "What do I have to invent to insert a row?" "What do I lose if I delete a row?" If the answers are clean, you are done. If not, repeat from step 2.
Name the keys explicitly. Every table that results from normalization should have a named primary key and named foreign keys. Write them down. This is part of the artifact.

Produce the artifact.

Work through this template with any wide, messy table you encounter. The artifact is the before table, the step ladder, and the after tables with their keys called out.

Worked example: a real normalization run.

Starting table, order items as a developer might naively build it:

Step 1, 1NF check. Each cell is atomic, and there are no column repetitions. We have a candidate key. No 1NF work needed.

Anomaly removed: none at this step (already atomic).

Step 2, 2NF check. Non key columns:
customer name, customer email, depend only on order id, not on product id. Partial dependency.
product name, product price, category, depend only on product id, not on order id. Partial dependency.
category manager email, depends only on product id (and transitively on category). Partial dependency.

Action: extract customers and products into their own tables.

Anomaly removed (update): changing a customer's email no longer requires touching every order row. Anomaly removed (insertion): a new product can be added to the catalog without inventing a fake order.

Step 3, 3NF check on products. Is there a transitive dependency? Yes: category manager email depends on category, not directly on product id. The chain is.

Action: extract categories.

Anomaly removed (update): changing the category manager requires updating one row in categories, not every product row. Anomaly removed (deletion): deleting a product category's last product no longer destroys the manager assignment.

Final tables and keys:
customers, PK: customer id
orders, PK: order id, FK:
products, PK: product id, FK:
categories, PK: category
order items, PK, FK, FK:

Pitfalls.

Pitfall 1: Normalizing past the point of usefulness with no workload reason

The tell: you can point to a formal rule being satisfied but cannot point to a concrete anomaly being prevented. You have split first name and last name into a name parts table. You have a boolean values table with two rows: true and false.

Fix: normalize to remove a real anomaly, not to satisfy a formal rule for its own sake. If no update, insertion, or deletion anomaly exists, the form is already sufficient. Do not split further.

Pitfall 2: Confusing derived columns with redundancy

The tell: you have a total price column in order items that is, and you are tempted to "normalize it out" because it can be computed. But you then realize every read has to compute it on the fly.

Fix: derived values are not the same as redundant facts. A derived column is redundant only if its staleness would be silent corruption, that is, if it could drift out of sync with no way to detect or repair it. A value that is always recomputed on read is not a source of truth problem; it is just a cache question. Decide whether to store or compute based on workload, not on normalization theory.

Pitfall 3: Forgetting that a real key is needed before 2NF even applies

The tell: you are trying to find partial dependencies on a composite key, but you never confirmed that the composite key actually uniquely identifies rows. You discover duplicates in production. Or you realize the key you chose is unstable (e.g., a natural key that gets reassigned).

Fix: before any normalization analysis, identify and enforce the candidate key. Add a surrogate key if no stable natural key exists. Without a reliable key, 2NF analysis is meaningless because you cannot reason about what is "dependent on the full key" if the key does not reliably identify rows.

Pitfall 4: Over splitting into joins nobody queries

The tell: a simple list users page now requires five joins. A developer asks why the address is in a separate postal addresses table and you cannot name the anomaly it was preventing. The joins are slower than the update anomaly was painful.

Fix: normalize to prevent real anomalies for your real update patterns. If an address is queried as part of the user on 100% of reads and updated independently less than once a year, embedding it may be right. Normalization is a tool for managing update semantics, not an obligation to split every conceivable entity.

Pitfall 5: Treating 3NF as morally superior to a deliberate denormalization

The tell: a senior engineer proposes duplicating customer name onto each order row for reporting performance, and you object on "normalization grounds" without calculating the actual anomaly cost. The table is written once and read a million times. The name changes at most once a year. The reporting team has been waiting five seconds per page load.

Fix: 3NF is a starting point, not an ending point. A deliberate denormalization that names its source of truth, defines its sync mechanism, and documents its staleness window is not a violation of anything. It is engineering. The problem is unintentional redundancy, copies that nobody acknowledged, copies without a sync strategy, copies waiting to contradict each other silently.

Pitfall 6: Applying 2NF analysis to a single column key and finding phantom problems

The tell: you have a table with a single column surrogate key (id), and you are hunting for partial dependencies. There are none, because partial dependencies only arise when the key is composite. You waste an hour looking for something that cannot exist.

Fix: if the primary key is a single column, the table is automatically in 2NF. Move directly to the 3NF check, hunt for transitive dependencies between non key columns.

Terms used.
Normalization, arranging data so each fact lives in exactly one place, removing redundancy form by form.
First normal form (1NF), eliminates repeating groups; each column holds a single atomic value, and a candidate key exists.
Second normal form (2NF), eliminates partial dependencies; every non key column depends on the whole composite key, not just part of it. Only relevant when the key is composite.
Third normal form (3NF), eliminates transitive dependencies; every non key column depends directly on the primary key, not on another non key column.
BCNF, Boyce Codd normal form, a stricter variant of 3NF: every functional dependency must have a superkey on the left side, closing a narrow loophole 3NF leaves open with overlapping candidate keys.
Update anomaly, when the same fact is stored in multiple places and a change to one copy is not propagated to the others, producing a contradiction.
Insertion anomaly, when a fact cannot be recorded without simultaneously fabricating an unrelated fact, because both are coupled in the same row.
Deletion anomaly, when deleting a row to remove one fact silently destroys an unrelated fact that happened to share the row.
Partial dependency, a relationship where a non key column depends on only part of a composite primary key, not the whole key.
Transitive dependency, a relationship where a non key column B is determined by another non key column A, rather than directly by the primary key.
Primary key, the attribute or set of attributes that uniquely identifies each row; must be stable, unique, and never reused.
Surrogate key, a generated identifier (like an auto increment id or UUID) used as the primary key instead of a natural value.
Natural key, a key drawn from real world data (like an email or a product SKU); risky because such values can change or be reused.
Foreign key, a column that references a primary key in another table; an enforceable promise that the referenced row exists.
Referential integrity, the guarantee that every foreign key points to a row that actually exists.
Candidate key, any minimal set of columns that uniquely identifies rows; a table may have several, one of which is chosen as the primary key.
Functional dependency, a relationship where knowing the value of one column (or set of columns) determines the value of another column.
Derived value, a value computable from other stored data; safe to recompute on demand, so drift is a staleness question, not a corruption question.
Source of truth, the authoritative copy of a fact; when a fact has one source of truth and all other representations are derived from it, drift is detectable. When there are two competing sources of truth, one of them is wrong.
Denormalization, deliberately duplicating or precomputing data to make reads cheaper, at the cost of keeping copies in sync. The subject of rung 4.
Access pattern, the set of queries (reads and writes) a feature actually issues against the schema; the primary signal for how far to normalize or denormalize.

Going deeper.

Read: If you want to see the original formulation, E.F. Codd's 1970 paper "A Relational Model of Data for Large Shared Data Banks" is the source. It is dense but short. The normalization forms appear in his 1971 and 1972 follow ups. You do not need to read them to use the forms, but reading them once demystifies the terminology.

Practice: Take any real table from a project you have worked on, an orders table, a users table, a products table. Run it through the three step ladder in the artifact template. Write out the anomaly that each step removes. If you cannot name a concrete anomaly, the step may not have been necessary. Do this with three different tables until the anomaly checks become automatic.

Practice: Find a schema with a composite key (a join table, an inventory table, an event attendance table). List every non key column and write down whether it depends on the full key or only part of it. If you find a partial dependency, decompose it and verify that the three anomaly checks pass on the resulting tables.

Bridge to rung 3: 3NF guarantees that your data is honest. It does not guarantee that your queries are fast. The next rung asks a completely different question: given the queries your feature actually runs, is this schema shaped the right way to serve them? A perfectly normalized schema can be a performance disaster for the wrong access pattern. Rung 3 introduces the idea of modeling for the query, reading a schema not just for integrity, but for what the database will have to do to answer the question you are asking.

The central skill of rung 3 is developing a nose for the N+1 query problem: fetching a list of entities, then issuing one query per entity to get a related fact. That smell does not appear in normalization theory at all. It appears the moment you start thinking about how the schema actually gets used. Get comfortable with the normalized foundation here, and rung 3 will make immediate sense.


Part 7. Model For Access.

Rung 3, Model for the Access Pattern, Not the Domain.
A schema is not judged by how truthfully it describes the world, it is judged by how well it serves the queries that actually run against it.

Tier: Novice Lesson handle: A workload map for one real feature: its top 5, 8 queries with rough frequencies, each flagged as read or write dominant and as clean or contorted (excessive joins, N+1, counting large sets).

Intuition.

Imagine you are designing a kitchen. You could approach it one of two ways.

The first approach: you study every utensil ever invented. You catalog the mandoline, the spider skimmer, the Japanese omelette pan, the oyster knife, the cherry pitter. You allocate space for each in perfect taxonomic order. The kitchen looks complete. Every tool has a logical home. Someone walking through it on a tour would say, "Yes, this is a comprehensive kitchen."

Then you actually cook in it. You make the same five dishes ninety percent of the time: coffee, toast, scrambled eggs, pasta, and a weekend roast. The coffee maker is in the corner behind the mandoline. The pasta pot lives above the refrigerator. The skillet, the one you use every morning, requires three other pans to be moved before you can reach it. The cherry pitter is at eye level.

The kitchen is organized around the domain of cooking. It is not organized around how you cook.

The second approach: before designing anything, you spend a week watching how you actually move through the kitchen. You note that you reach for the coffee maker before you are fully awake. You note that the pasta pot is heavy and should be below the counter, not above it. You note that the skillet lives on the front burner most days. You design the layout around those observations, and you tuck the oyster knife in the back of a drawer because you use it twice a year.

This is what it means to model for the access pattern. A schema is the floor plan. The queries are the cook's movements. You are designing for the movements, not for the catalog.

The novice mistake is to design the schema as a faithful map of the domain, entities, attributes, relationships all laid out in their natural logical positions, and then, only afterward, to write the queries and discover that every important read requires four joins, two subqueries, and a full table scan. The schema was "correct" in the sense that it represented the domain without contradiction, but it was hostile to the workload it had to serve.

The shift at rung three is this: before you draw a single table, you enumerate the queries. Not all of them, you do not know all of them. But the five or eight queries that will be called a hundred times more often than anything else. Those queries are the hot burners on the stove. Design around them first.

What's Actually Happening.

Normalization optimizes for write correctness; the workload tells you how far to go.

At rung two, you learned that normalization removes redundancy so that each fact lives in exactly one place. This is a write side guarantee. When a fact lives in one place, updating it is atomic and consistent, you change one row and the entire database reflects the new truth immediately. You cannot have a customer whose name is "Alice" in one table and "Alicia" in another if you normalized correctly.

But reads pay for this. A normalized schema scatters related facts across multiple tables. To read the data a user actually needs, say, a product page showing the product name, its category name, the seller's display name, the current inventory count, and the average rating, you must join four or five tables. Every join is a logical operation the database must perform, and at scale it is also an I/O and CPU cost.

Denormalization tips the balance back toward reads by duplicating or precomputing data. If you store the seller's display name directly on the product row rather than requiring a join to the users table, reads get faster. The cost is that you now have two copies of the seller's name, and they can drift apart. When the seller changes their display name, you must update the product rows too. The schema has become harder to write to in exchange for being easier to read from.

The workload, the read/write ratio, is what tells you where on this spectrum to sit. A high read, low write feature (a public product page viewed ten thousand times per sale) tolerates more denormalization. A high write, read rarely feature (an event log ingested at thousands of rows per second that is queried quarterly for audits) should stay normalized or move to an append only structure, because the write path must be fast and cheap.

The crucial point is that this ratio is not something you can guess from looking at the domain model. It comes from understanding the feature and its users.

Enumerate access patterns before touching the schema.

The word "access pattern" means the specific queries a feature actually issues: not the queries you imagine it might issue, not the full space of possible queries, but the ones that will actually run when real users use the feature.

For any meaningful feature, there are two or three dominant patterns, the ones that run on every page load or every API call, and a long tail of occasional patterns. The dominant patterns deserve attention; the occasional ones mostly take care of themselves.

The enumeration exercise is simple but often skipped: before you write any CREATE TABLE statement, you write down the feature's screens or endpoints and ask what data each one needs. A product listing page needs a list of products with a thumbnail, name, price, and a badge if it is on sale. That is one access pattern. A product detail page needs all of that plus seller info, all images, variant options, and the recent review summaries. That is another, heavier access pattern. The checkout flow needs the cart's items, their current prices, and whether each is still in stock. That is a write heavy pattern with tight consistency requirements. The seller's dashboard needs aggregate sales figures per day for the last thirty days. That is an aggregation heavy read pattern that will be painful if the schema forces you to count individual order rows every time.

You write these down. You estimate their frequency, not with precision, just in orders of magnitude. The product listing page might be called a hundred times per checkout, and each checkout might be called ten times per order that is actually placed. So the listing page dominates by two orders of magnitude. Design its query to be fast and simple. Tolerate some complexity in the checkout path.

The N+1 query problem explained concretely.

The N+1 problem is one of the most common performance disasters in application code, and it is particularly dangerous because it is invisible when you are writing the code and only becomes visible when data is large enough to feel.

The name captures the shape exactly. You run one query to get a list of N rows. Then, for each of those rows, you run one more query to get related data. You have run N+1 queries when you could have run one or two.

Here is a concrete example. Suppose you are building a blog. You want to show a list of the twenty most recent posts, each with the author's name displayed next to it. A naive implementation does this:
Run one query. You get 20 rows.
For each row, run. Substituting the author id from each post row.

You have run 21 queries. If the page is popular and requested a thousand times per minute, you are running 21,000 database round trips per minute for what could be done in one query with a join, or in two queries, one for the posts, one for the relevant users, that avoids the N+1 entirely.

This is N+1 in its simplest form. In real systems it compounds. You show 20 posts, each with the author's name, their avatar (another table), the tag count (another query), and the top comment (another query). Now each of your 20 rows spawns 3 or 4 additional queries. You have run 61 or 81 queries instead of 1.

The N+1 shape: a fixed list query followed by one extra round trip per row, instead of a single join or a second bulk query.

How ORMs hide the N+1 problem.

Object relational mappers are tools that let you write database queries in the idioms of your programming language, navigating relationships as object properties rather than writing SQL joins. They are useful, but they make the N+1 problem invisible in a specific and consistent way.

When you write post.author.name in an ORM, you are navigating a relationship. If the author was not loaded when the post was loaded, the ORM issues a query at that moment to fetch it. This is called lazy loading: the related data is loaded lazily, only when accessed. In a loop over 20 posts, each access to triggers a query. The ORM executes 20 queries, and the code looks like a simple property access. There is nothing in the code that looks like a loop over queries. The N+1 is entirely hidden.

The fix is eager loading: you tell the ORM up front to load the authors together with the posts. In most ORMs this looks something like or. The ORM then either joins the tables or issues two queries, one for posts, one for all needed authors, and assembles the objects in memory. The result is the same object graph from your code's perspective, but the number of queries is radically different.

The lesson: when you write a query that fetches a list of objects and then accesses related data on each object, always ask whether you are triggering lazy loads. The answer determines whether you have one query or N+1.

Spectrum framing: most systems are a blend, decided per path.

It would be convenient if you could label a system as "normalize everything" or "denormalize everything." Real systems are neither. Each feature, sometimes each endpoint, sits at a different point on the spectrum.

A write heavy event ingestion endpoint should be normalized or append only, each write is cheap, you are not doing complex reads there, and you want to avoid contention. A heavily read reporting dashboard that displays precomputed summaries may be almost entirely denormalized, with aggregates maintained by background jobs or triggers. A product listing page sits somewhere in the middle: mostly normalized but with a few fields duplicated for speed.

The skill is not picking one global strategy. It is reading each feature's access patterns and placing it consciously on the spectrum, then maintaining awareness of what the tradeoff costs you. Every denormalization creates a synchronization obligation, something that must keep the copies in sync. When you know this up front, you can name who owns that obligation. When you discover it after the fact, it surprises you at the worst moment.

The Workflow (Copy This).

Use this workflow at the start of any non trivial feature before touching the schema.

Step 1: List the screens and endpoints the feature needs.
Be concrete. Not "the product page", "the public product listing page (unauthenticated), the product detail page (unauthenticated), the seller's product management page (authenticated), and the inventory update endpoint." Each distinct view or action is a candidate access pattern.

Step 2: For each screen or endpoint, write out the data it needs in plain English.
Do not write SQL yet. Write: "The public listing page needs a paginated list of products with id, name, thumbnail URL, price, sale price if discounted, and category name." Being this specific forces you to notice every relationship you will need to traverse.

Step 3: Translate each into a rough SQL or pseudo query.
At this stage, a sketch is fine. You are not optimizing; you are discovering the shape of the query., that kind of sketch.

Step 4: Estimate each query's frequency, even roughly.
Use orders of magnitude. "This runs on every page load; we expect 500 page views per minute at peak." vs. "This runs once when an admin exports a report; maybe once per week." You are looking for the ratio between the hottest query and the coldest.

Step 5: Classify each query as read dominant or write dominant.
A query that reads data without mutating anything is read dominant. A query that inserts, updates, or deletes is write dominant. Queries that do both (read modify write patterns) get their own note.

Step 6: Flag each query as clean or contorted.
A clean query is one that reads directly from the shape of the data, a few columns, maybe one join, a reasonable WHERE clause. A contorted query is one that requires many joins, or a subquery to count a large set, or a nested select, or that would trigger N+1 if naively implemented in application code. Flag the contorted ones. They are your design signals, they tell you the schema is not shaped for this workload.

Step 7: Review the contorted queries and ask what schema change would uncomplicate them.
Sometimes the answer is a denormalized column (store the category name on the product row to avoid the join). Sometimes it is a precomputed aggregate (maintain a review count column rather than counting review rows on every read). Sometimes it is a better index rather than any structural change. Sometimes the query is legitimately complex and will stay that way, in which case you decide consciously rather than stumble into it.

Step 8: Record the results as a workload map.
The artifact at the bottom of this lesson shows the format.

Produce the Artifact.

The workload map is a table you produce before writing any schema. It captures every significant access pattern for the feature, its approximate frequency, its read/write classification, and whether the current (or proposed) schema serves it cleanly or forces a contorted query.

This table becomes the evidence base for every schema decision you make for this feature. When a colleague asks why you denormalized the seller name onto the product row, you point to Q2 and the frequency column. When you are tempted to optimize Q8 first because it "looks slow," you point to the frequency column and note it runs once a week.

The workload map does not need to be exhaustive or precise. The value is in the discipline of writing it down before touching the schema, and in making the hot path visible.

Pitfalls.

Pitfall 1: Designing the schema before knowing the queries.
The tell: you draw an entity relationship diagram first, normalize it carefully, and then ask "how will we query this?" The schema looks clean and logically correct. The first feature takes three joins and a subquery to render a basic list. Fix: flip the order. Write the five most important queries in plain English first. Let those queries shape the schema. The normalization principles from rung two still apply, but they constrain, they do not lead.

Pitfall 2: Optimizing a cold path.
The tell: you spend two hours optimizing a query that runs once per admin session, while the query that runs on every page load still takes 200ms. Cold paths feel urgent because slow queries are visible in logs, but frequency is what matters for actual user experience and database load. Fix: read the frequency column of your workload map before deciding what to optimize. If the cold path is acceptable in absolute terms even when slow, mark it "ok" and move on.

Pitfall 3: Missing N+1 because the ORM masks it.
The tell: your code reads naturally, and passes code review because it looks clean. In production, you notice the database is receiving a number of queries proportional to the size of the list rather than constant. Fix: when you write any loop or list rendering that accesses related objects, explicitly check whether the ORM will lazy load them. Turn on query logging in development and count the queries that run when you load the page. If the count grows with the data size, you have N+1.

Pitfall 4: Assuming reads dominate without measuring.
The tell: you denormalize several columns "because this is a read heavy system," and later you discover the write path is slower than expected because every product update must now sync three denormalized copies. Fix: estimate the read/write ratio per feature before deciding how much to denormalize. Some features are write heavy in ways that are not obvious, ingest pipelines, audit logs, activity feeds, any feature that fires on every user action. Denormalization on a write heavy path is paying the wrong price. Measure (or estimate) before assuming.

Pitfall 5: Counting huge sets in the hot path.
The tell: your product listing page shows the number of reviews next to each product. The query does for each product in the list. With fifty products on a page, that is fifty count queries. With a million reviews, each count is a table scan across a large index range. Fix: this is the precomputed aggregate pattern. Store a review count integer column on the product row, maintained by a trigger or application level update when reviews are added or removed. You trade a slightly more complex write path for a dramatically cheaper read path. The workload map reveals this trade is worth making the moment you see "count of reviews" appear in a hot read path.

Pitfall 6: Contorted queries as a forcing function you ignore.
The tell: you flag a query as "contorted" in your workload map and then file it as technical debt to address later. The schema ships. The query runs in production. Six months later, the table has grown and the contortion is costing real latency, but now the schema is load bearing and changing it is expensive. Fix: when a contorted query appears on a hot path, treat it as a design constraint, not a to do. Resolve it before shipping, either by changing the schema, adding an index, adding a precomputed column, or accepting the query and writing down why the cost is acceptable at expected scale.

Terms Used.
Access pattern, the set of queries (reads and writes) a feature actually issues against the schema. Not all possible queries, the ones that actually run in production.
Workload, the aggregate of access patterns and their frequencies, including the read/write ratio. The workload is what the schema must serve.
Read/write ratio, how often data is read versus written across a feature's access patterns. The primary signal for how far to denormalize: high read workloads tolerate more redundancy; high write workloads pay more to maintain it.
N+1 query problem, fetching a list with one query, then issuing one additional query per row in that list, producing a number of database round trips proportional to the list size rather than constant. Catastrophic at scale.
Eager loading, fetching related data up front, in the same query or in a second bulk query, so that accessing related objects in a loop does not trigger additional queries. The correct response to N+1.
Lazy loading, deferring a related data fetch until the moment the related data is accessed. Convenient for development, dangerous in loops. The mechanism by which ORMs produce N+1 silently.
Normalization, arranging data so each fact lives in exactly one place, eliminating redundancy. Optimizes write correctness at the cost of requiring joins for reads.
Denormalization, deliberately duplicating or precomputing data to make reads cheaper, at the cost of needing to keep copies in sync when data changes.
Precomputed aggregate, a stored running total or count maintained incrementally (by trigger, by application logic, or by a background job) to avoid recomputing it from scratch on every read.
Derived value, a value computable from other stored data. Safe to precompute as a cache; but if it drifts from source, it is a stale cache, not a corruption.
Source of truth, the authoritative copy of a fact. A denormalized system has multiple copies; the source of truth is the one that wins in a conflict. Failing to name the source of truth is how denormalization causes silent corruption.
Staleness window, the period during which a denormalized copy or precomputed aggregate may lag behind the source of truth. Acceptable if the feature can tolerate it; dangerous if not.
Contorted query, a query that requires the schema to work hard to serve it: many joins, large subqueries, large set aggregations, or a structure that naively produces N+1. Contorted hot path queries are design signals, not just performance problems.

Going Deeper.

Read:
The concept of "query driven design" appears prominently in literature on columnar databases and document stores, because those systems make the access pattern tradeoff explicit at the storage level. Reading any introductory material on Cassandra's data modeling will sharpen your intuition for why access patterns precede schema design, Cassandra requires it by construction, which makes the principle impossible to ignore.
Martin Fowler's patterns catalog, particularly the entries on Query Object and Repository, describes how application layer patterns structure access patterns. Seeing the pattern named at the architecture level helps you see it at the schema level too.

Practice:
Pick any feature you have recently shipped or are currently building. Write its workload map using the template in this lesson. Count the queries a list view triggers in development by enabling query logging, then load the page and count. If the count is proportional to the number of rows displayed, you have found an N+1. Fix it with eager loading and count again.
Write the workload map before writing any schema for the next feature you start. After the feature ships, compare what actually ran in production against what you predicted. Notice where your estimates were wrong.

Bridge to Rung 4, Denormalization as a Deliberate Trade:
The workload map at rung three tells you where the schema is misshapen for the workload. Rung four teaches you how to act on that signal. Denormalization is not a patch applied lazily, it is a contract you sign: you agree to duplicate a fact, you name the source of truth, you name the mechanism that keeps the copies in sync, and you state the cost if that mechanism fails. Rung four will walk you through that contract explicitly, including how to price the synchronization obligation and how to decide when the cost is worth paying. The workload map you produce here is the input to that decision.


Part 8. Denormalize On Purpose.

Rung 4, Denormalization as a Deliberate Trade.
Denormalization is a loan, not a gift: every duplicate you create is a debt that charges interest on every write, forever.

Tier: Novice Lesson handle: A trade note for one denormalization: the technique, the read cost removed, every write path that must now sync the copy, the sync owner, the staleness window, and whether the value is recomputable or becomes a source of truth.

Intuition.

Imagine your household runs on a shared grocery budget. Every week, receipts pile up, groceries, household supplies, the occasional takeout. When someone asks "how much have we spent this month?" the honest answer requires adding up every receipt in the stack. This is what a fully normalized database does: to answer "how many orders has this customer placed?", it counts the orders rows. The answer is always exactly right, because you're reading from a single source of truth.

Now imagine you stick a running total on the fridge. A sticky note that reads "Month total: $312." When someone asks how much you've spent, you glance at the fridge, one second, no receipt rummaging. Fast. Convenient.

But here is where the analogy earns its keep: what happens when someone buys milk and doesn't update the sticky note? The total drifts. It still looks authoritative, it's right there on the fridge, written in pen, but it's wrong. The danger isn't that you have a sticky note. The danger is that nobody agreed who is responsible for updating it, or what you do if two people come home from separate grocery runs at the same time.

This is denormalization in a single picture. You are choosing to keep a redundant copy of a fact, a running total, a flattened name, a precomputed count, so that reads are cheap. The cost is not paid at read time. It is paid at write time, silently, every time the underlying fact changes. If your sync process is incomplete, the copy is wrong. If nobody owns the sync, it drifts. If it drifts long enough, people start trusting the copy over the source, and you've accidentally created a second source of truth that contradicts the first.

The entire skill of denormalization is not in knowing the techniques. It's in naming the interest rate before you borrow.

What's actually happening.

The four denormalization techniques.

There is a small, concrete set of things you can actually do when you decide to denormalize. Naming them precisely matters because each one has a different sync shape.

Duplicated column. You copy a column from one table into another table where it doesn't logically belong, so you can read it without a join. The classic example is storing customer name and customer email directly on the orders table, even though the canonical home for those values is the customers table. The benefit is immediate: a query that lists recent orders no longer needs a join to customers to display the customer's name. The cost is that any code path that updates a customer's name must also update every order that carries a copy of that name, or the order history will show a name that no longer matches the customer record.

Precomputed aggregate. You store the result of an aggregation, a count, a sum, an average, so that reads don't have to re derive it from the underlying rows. An orders count column on the customers table is the canonical example. Instead of, a reader can fetch the count from the customers row directly. The cost is that every and every must atomically update the corresponding customer's counter, or the count will be wrong.

Collapsed JSON child. You take a one to many relationship and serialize the "many" side into a JSON or array column on the parent row. A product with multiple images might store those images as a JSON array inside the product row rather than in a separate product images table. The benefit is that reading a product and all its images requires fetching one row instead of a join. The cost is that partial updates to the child set (adding one image, removing one image) require reading the entire array, modifying it, and writing it back, and any concurrent writer doing the same thing will collide unless you handle it carefully.

A product images table collapsed into the parent row: one read fetches the product and every image together.

Materialized view. You ask the database to maintain a query result as a physical table that can be indexed. The database itself is now responsible for keeping the view populated. The benefit is the view is always queryable like a regular table, potentially with its own indexes. The cost is not zero: most engines require an explicit refresh step (either triggered or scheduled), the refresh can take a lock on the view, and during the refresh window the view is either stale or unavailable depending on the engine. A materialized view is not a magic free read, it is a scheduled sync job that lives inside the database.

The bill: every duplicate is a fact to sync forever.

This is the most important thing to understand about denormalization: the bill doesn't expire. When you add a duplicated column, you are not making a one time change. You are permanently adding a synchronization obligation to every write path that touches the source value, today, and in every feature you build for the rest of the system's life.

This makes denormalization a scope expanding decision. When you write the feature that adds it, it feels small. Six months later, a new engineer adds a bulk customer rename tool. They write to the customers table, of course they do, and forget the orders copies entirely. Nobody told them. The copies drift. The system behaves correctly in every isolated test and breaks subtly in production.

The antidote is to make the obligation explicit at decision time, not discovery time. The trade note artifact (see below) is exactly this: a record written at the moment of the decision, stating every write path and who owns each one.

The sync ownership spectrum.

Who keeps the copies in sync? There is a spectrum of answers, each with a different risk profile.

Application code. The most common choice and the most fragile. Your application logic is responsible for updating the copy whenever the source changes. This works as long as every write path, every endpoint, every background job, every script, every migration, remembers to do it. The risk is the write path you forgot. Application code is the most visible ownership model (it shows up in code review) but the easiest to miss in a system that grows over time.

Database trigger. A trigger fires inside the database transaction that modifies the source, updating the copy in the same atomic operation. The appeal is that it is impossible to forget: any write to the source table automatically propagates. The problem is that the sync logic is now invisible to the application. Developers reading the application code see a write to one table and do not see the side effect. This makes debugging surprising, and it makes migrating away from the trigger later much harder than you'd expect. Triggers are not free: they fire on every qualifying write, including bulk operations, and they hold the transaction open while they execute.

Scheduled job. A background process periodically re derives the copy from the source and writes it. This is the most explicit ownership model and the most obviously asynchronous: you have chosen a staleness window. A job that runs every five minutes means your copies are up to five minutes stale. The trade is clear and honest. The risk is that the job fails silently, or that the staleness window is longer than you thought (the job queues up behind other work), or that the job's reconciliation logic has bugs the tests don't cover.

Materialized view refresh. The database maintains the copy, but you must tell it when to refresh (or configure auto refresh if your engine supports it). The staleness window is the time since the last refresh. The refresh itself can involve table level locks or temporary unavailability of the view. This is still a sync mechanism with a cost; it is just one where the database owns the implementation.

The key distinction: recomputable vs source of truth.

Here is a distinction that determines whether a denormalization mistake is annoying or catastrophic.

A derived value is one that can be recomputed from other stored data. An order count is derived: if the copy drifts, you can always run to get the right number. Drift is a staleness problem, a performance regression and a display bug, but not a data loss. You can repair it by running a reconciliation job.

A source of truth value is one where the duplicated copy is the authoritative record. Suppose you denormalize a customer's billing address onto their orders at the time of purchase, intentionally, so you preserve the address that was current at the time the order was placed. That copy is not a cache. It is the record. If someone writes code that "corrects" those copies to match the current customer address, they have destroyed the audit history. The copy became the source of truth the moment it was written, and treating it as a cache is corruption.

The distinction is conceptual, but it has mechanical consequences. For derived values: if the sync fails, run the reconciliation job, issue an alert, maybe show a stale indicator. For source of truth values: if the sync produces wrong data, there may be no recovery. The original value may no longer exist.

When you fill out a trade note, you must classify the value explicitly. Do not leave this implicit.

Read/write ratio as the signal.

The underlying economics of denormalization come from the read/write ratio of your access pattern. If a value is read a thousand times for every one time it changes, the cost of syncing on write is spread across a thousand reads. The per read savings are large; the per write overhead is paid rarely. This is where denormalization is a good trade.

If a value changes nearly as often as it is read, or more often, the sync overhead on writes accumulates quickly, and the read benefit is modest. Denormalization looks less attractive. In the extreme case, you can end up doing more total work than the join would have cost.

The read/write ratio is not a number you should invent. It is a number you should measure, or at minimum estimate from the domain: "a product's image list is set once at creation and read on every product page load" is a strong argument for collapsing it. "A user's follower count changes many times per day and is displayed once per page load" is a weaker argument, you might still denormalize it, but the math deserves scrutiny.

The workflow (copy this).

This is the process to follow whenever someone proposes a denormalization, or whenever you find yourself about to add a redundant column or precomputed field.

Step 1: Name the hot read path.
Write down the exact query (or query shape) that is slow or expensive. Be specific: what tables does it touch, what joins does it perform, how frequently does it run? If you cannot name the query, you do not yet have a reason to denormalize.

Step 2: Choose the technique.
From the four options, duplicated column, precomputed aggregate, collapsed JSON child, materialized view, pick the one that addresses the hot read path with the smallest sync surface. Simpler sync is worth more than marginal read performance.

Step 3: Enumerate every write path.
Go through the codebase and list every place that writes to the source value. Do not rely on memory. Use search. "Every place that inserts, updates, or deletes an order row." Include background jobs, migration scripts, admin tooling, bulk import utilities, cascade effects from related deletes. The list is almost always longer than you expect.

Step 4: Assign an owner for each write path.
For each write path, decide: application code, trigger, scheduled job, or materialized view refresh? Write it down. If "application code," name the service or module responsible. Vague ownership ("the backend") is not ownership.

Step 5: State the staleness window.
What is the maximum time between the source changing and the copy reflecting that change? For application code executed in the same transaction: zero (or as close as your transaction guarantees allow). For a scheduled job running every five minutes: up to five minutes. Be honest. "Eventually" is not a staleness window.

Step 6: Classify the value.
Is this a derived value (recomputable from the source at any time) or does the copy become a source of truth (the value at this point in time, which cannot later be reconstructed from the current source)? Write the classification explicitly.

Step 7: Write the trade note.
Produce the artifact (see below) before writing the code. The trade note is the decision record. If you skip the note, you skip the discipline.

Step 8: Add the sync to the definition of done.
Before the pull request merges, every write path identified in step 3 must have the sync implemented and tested. A test that writes to the source and then reads the copy is not optional.

Produce the artifact.

The trade note is a short structured record, written in the PR description or in a decisions log alongside the code. It does not need to be long. It needs to be complete.

Fill in every field. If you cannot fill in the write paths table completely, the denormalization is not ready to implement.

Pitfalls.

Pitfall 1: Denormalizing without naming the sync owner.
The tell: the trade note (or the mental equivalent) says "we'll keep this in sync" without specifying who "we" is or how. The column gets added, reads get faster, and six months later a batch job writes to the source table, the copy doesn't update, and the mismatch is discovered in a customer complaint.
Fix: The trade note requires a named owner for every write path before the code ships. "Application code" is acceptable; "someone" is not.

Pitfall 2: Duplicating a value that should stay derived.
The tell: you add a total order value column to the customers table, and then a new engineer writes a pricing correction script that updates order line items without touching the customer total. The copy drifts, but because it was never classified as derived, nobody knows to run reconciliation.
Fix: Classify the value in the trade note at decision time. If it's derived, document the reconciliation query that repairs drift. If it's a source of truth, never treat it as recomputable.

Pitfall 3: Forgetting a write path so copies drift.
The tell: the sync works perfectly through the main application flow and breaks only through a rarely used admin panel, a bulk import utility, or a direct SQL migration. These paths don't hit the application level sync code.
Fix: Enumerate write paths by searching the codebase, not by memory. Include scripts, jobs, and any path that writes SQL directly. Add an integration test that exercises the forgot able path and asserts the copy is updated.

Pitfall 4: Treating a materialized view as free.
The tell: "We'll just use a materialized view, the database handles it." Yes, the database handles the data storage. It does not handle the refresh frequency, the lock behavior during refresh, the monitoring of refresh failures, or the staleness window that refresh lag creates. Materialized view refreshes can be expensive and can contend with live traffic.
Fix: Treat a materialized view like a scheduled job that happens to live inside the database. Specify when it refreshes, measure how long the refresh takes, monitor for failures, and understand whether reads during refresh return the old snapshot or block.

Pitfall 5: Letting a cache silently become the source of truth.
The tell: the precomputed aggregate column was originally understood to be a cache. Over time, nobody remembers this. New features read from the copy without fallback. The underlying rows that would allow recomputation are cleaned up in a retention job. Now the copy is the only source, but it still has the bug that caused stale values, and there is no way to recompute the correct answer.
Fix: When you classify a value as derived, enforce it architecturally. Keep the source rows (or at minimum the reconciliation query) alive as long as the copy exists. Document the derivation formula in the trade note so any future engineer can run it.

Pitfall 6: Syncing in application code without transactional atomicity.
The tell: the application writes the source table, commits, and then updates the copy in a second statement. If the process crashes between the two operations, the source is updated but the copy is not. This window is usually small, but it exists, and it's real.
Fix: Either put both writes inside the same database transaction (so both commit or both roll back together), or use a scheduled job that reconciles periodically so the window is bounded and self healing. Understand which you have chosen and state it in the staleness window field of the trade note.

Terms used.
Denormalization, deliberately duplicating or precomputing data to make reads cheaper, at the cost of keeping copies in sync.
Access pattern, the set of queries (reads and writes) a feature actually issues against the schema.
Read/write ratio, how often data is read versus written; the main signal for how far to denormalize.
Precomputed aggregate, a stored running total or count maintained to avoid recomputing it on every read.
Materialized view, a stored, query derived table the database refreshes, trading freshness and refresh cost for fast reads.
Derived value, a value computable from other stored data; safe to recompute, so drift is merely a stale cache.
Source of truth, the authoritative copy of a fact; a duplicated value that becomes one means drift is silent corruption.
Staleness window, the period during which a denormalized copy or cache may lag behind its source.
Workload, the aggregate of access patterns and their frequencies, including the read/write ratio.
Normalization, arranging data so each fact lives in exactly one place, removing redundancy form by form.
Update anomaly, when the same fact stored in multiple places is changed in one and not the others, causing contradiction. This is exactly the failure mode of a mis synced denormalization.
Aggregate, a cluster of data that changes together, shares one consistency requirement, and is owned by one transaction. Introduced here as the concept bridged to in rung 5.
Aggregate boundary, the line separating what belongs inside one aggregate from data better kept separate. The shape of your denormalization often follows aggregate boundaries, or violates them.

Going deeper.

Read:
Rung 3 (the lesson you just completed) covered the N+1 problem and the motivation for denormalization: access patterns that join too much or aggregate too often. If you haven't read it, the motivation section here will feel abstract.

For the mechanics of precomputed aggregates and the transactional discipline required to keep them consistent, any serious treatment of database internals will cover counter tables and the races they create. The key insight to look for: two concurrent inserts both incrementing the same counter without locking will produce a count that is less than reality.

Practice:
Take an existing schema you own, a personal project, a work service, a toy schema. Identify one read that either (a) joins three or more tables or (b) aggregates over a large set. Write a trade note for the denormalization that would eliminate that cost. Fill in every field, including the write paths table. Do not implement anything yet. Just write the note. See whether you can complete the write paths table from memory, and then go search the codebase to find out what you missed.

Bridge to Rung 5, Relational vs Document, and the Aggregate Boundary:
Rung 5 introduces the concept of the aggregate: a cluster of data that lives and changes together. The aggregate boundary turns out to be the most principled guide to denormalization. When you collapse a JSON child into its parent row, you are making a claim: "these things change together as a unit." If that claim is true, the collapsed form is coherent and sync is cheap, the aggregate is written atomically. If that claim is false, if the children change independently, frequently, and concurrently, the collapse creates the exact write contention and sync problems this lesson described.

In rung 5 you will learn to choose between a relational schema and a document schema by asking: what is my unit of change? The answer to that question is also the best answer to "which denormalizations are safe?" Everything this lesson called "sync obligation" becomes easier when you model around aggregates rather than across them.


Part 9. Relational Vs Document.

Rung 5, Relational vs Document, and the Aggregate Boundary.
The storage shape question is really "what changes together?": pick your storage engine from the unit of change, not from familiarity or hype, and name the specific cost you accept either way.

Tier: Intermediate Lesson handle: For a given domain: two identified aggregates plus one set of data that is explicitly not an aggregate, each with its consistency requirement and a relational/document/hybrid recommendation that names the cost accepted.

Intuition.

Picture a busy office with two different filing systems.

The first is a manila folder. When a contract comes in, the clerk drops everything about that contract into one folder, the cover sheet, the line items, the signature page, the addendum, the payment schedule. When you need the contract you grab the folder. You get everything at once. It travels together, it lives together, it gets filed together, and when you need to make a change you pull the whole thing out, amend it, and put it back. The folder is the unit of work.

The second is a cross indexed filing cabinet. Every fact lives in a separate drawer. The customers are in drawer A, the products in drawer B, the orders in drawer C, the order lines in drawer D. Nothing is duplicated. If you want to know everything about one customer's orders, you cross reference: pull the customer card, find their order IDs, pull those order cards, find the product IDs, pull those product cards. It takes more trips. But you can also answer questions the manila folder system cannot: "show me all customers who bought product X in the last month" means visiting one place, drawer C, with a filter, rather than cracking open every single folder in the cabinet.

These are not just metaphors. They are exactly the tradeoff between document stores and relational stores, and the decision of which to use for any given piece of your system comes down to one question: what is the natural unit of change?

If the data has a natural unit that is written together, read together, and needs to be consistent as one chunk, you have a document shaped piece of data. If the data is a web of independently owned facts that many different questions cut across, you have a relational shaped piece of data. Most real systems contain both, different features, different data shapes, different tradeoffs.

Your job at the intermediate level is to stop reaching for the storage engine you are most familiar with and start identifying the aggregate boundary first. The boundary tells you the shape. The shape tells you where each tool shines and where it charges you.

What's actually happening.

The aggregate: the concept that settles the debate.

An aggregate is a cluster of data that:
Changes together as a single unit
Has exactly one consistency requirement (one invariant it must satisfy)
Is owned by exactly one transaction at a time

The term comes from domain driven design, but you do not need to have read a word of that literature to use the idea. Think of it purely mechanically: if you can draw a circle around a set of data and say "everything inside this circle must be consistent with itself, and nothing outside the circle has any right to assume consistency with the inside," you have found an aggregate.

The aggregate is the most important concept in this lesson because it answers both questions at once: what is the transaction scope? and what is the storage shape?

A shopping cart is a good aggregate. It has a customer, a set of line items, a total, and a status. When you add a line item, the total changes. When you remove a line item, the total changes again. The invariant might be "the total always equals the sum of all line item prices." Every write to the cart needs to satisfy that invariant. Nobody outside the cart should be relying on its internal line items being in a specific state mid flight. The cart is owned by one transaction per write. That is a well bounded aggregate.

An order history is not a good aggregate. "All orders ever placed by customer 42" is a collection that spans dozens or hundreds of independent cart to order transitions. There is no single invariant that must hold across all of them simultaneously. They are not written together. They are not even particularly read together, you might paginate through them, filter by date, or pivot by product category. Forcing all of them into one document would be a category error.

What a document store rewards.

A document store keeps each aggregate as one document, typically a blob of JSON or a similar nested structure. When you read an order, you get the customer snapshot, the line items, the shipping address as it was at purchase time, the applied promotions, all in one round trip. There is no join. The database does not need to consult other documents. This is the document store's superpower: join free reads of an aggregate.

At write time, the same logic applies in reverse. When the cart changes, you write the new version of the document. The database replaces or patches it. One network round trip, one write. If the document's internal consistency invariant is satisfied before you write, the database commits it as a whole. You get atomicity within the document for free.

One document, one read, one write, the cart and its line items travel together because they are the same aggregate.

The costs are real and worth naming explicitly.

Cross document consistency is gone. Document stores do not enforce foreign keys across documents. If a product's price changes in the products collection, none of the cart documents that already embed that price are automatically updated. You must handle that in application logic, or accept that embedded prices are intentional snapshots rather than live references. The moment you treat embedded data as a live reference rather than a snapshot, you have silently taken on a synchronization burden the database will never help you with.

Cross dimension queries are expensive. Suppose you have an e commerce system where orders are stored as documents. Each order document contains the customer's country at time of purchase. Now someone asks: "show me all orders that shipped to Germany." If Germany is embedded in every document rather than stored in a normalized customers table, you must scan every order document and extract the field. For a handful of orders this is fine. For tens of millions of orders, you are reading far more data than a relational index would require. Document stores can index individual fields within documents, but the query flexibility you get from an indexed relational table, arbitrary predicates, arbitrary joins, arbitrary aggregations, is structurally harder to achieve.

Schema flexibility is a double edged sword. Documents have no enforced schema by default. This is helpful when the structure of your data genuinely varies between documents, a product catalog where a book has a page count and a TV has a screen resolution. But "schema less" does not mean "schema free." It means your schema lives in your application code instead of your database. If you forget to enforce it there, you get silent drift: some documents have a field called shippingAddress, some have shipping address, some have neither. A relational schema would have caught that on insert. A document store will let it slide quietly until a query or a migration surfaces it.

What a relational store rewards.

A relational store keeps each fact in exactly one normalized place and connects facts with keys. When you want a compound view, an order with its line items, customer, and products, you join. This is the relational store's superpower: ad hoc integrity and cross cutting queries.

Referential integrity is enforced by the database. If you try to insert an order line that references a product that does not exist, the database refuses. If you try to delete a product that has live order lines, the database refuses (unless you configured cascade behavior). These are constraints the database enforces without any application code. They are cheap to declare and expensive to replicate elsewhere.

The costs, again, are real.

Join cost. Every compound read traverses multiple tables. For simple access patterns this is barely measurable, modern query planners are very good at choosing appropriate strategies, and indexed foreign keys make joins fast. But at very high read volume, or on very deep join chains, the cost becomes real. This is why Rung 4 discussed denormalization: you are paying the join cost on every read, and at some point it is cheaper to duplicate.

Schema rigidity. The relational schema is the contract. Adding a column is usually safe. Renaming a column, removing a column, or changing a column's type while the system is live is a serious migration exercise. Rung 9 covers this fully, zero downtime migration with expand contract. The point here is that the rigidity is not just a deployment annoyance; it is a signal that the relational model is forcing you to be explicit and deliberate about shape changes, which is exactly what you want for data with strong integrity requirements.

The object relational mismatch. Your application typically works in objects or structs. A cart object might have a nested array of line item objects. In a relational schema that is two tables and a join. Every read requires assembling rows back into objects, and every write requires disassembling objects into rows. Most ORM tools handle this mapping, but no mapping is free. When the mapping grows complex, polymorphic types, deeply nested structures, recursive hierarchies, the impedance mismatch becomes a real maintenance burden.

The spectrum, not a binary.

It is important to resist the urge to turn this into a religion. "We are a relational shop" or "we use Mongo for everything" are organizational postures, not engineering decisions. The real discipline is making the choice per aggregate, per feature, based on what that specific data's workload looks like.

The most practical modern pattern is the hybrid: a relational database (PostgreSQL is the most common) used for entities that need referential integrity and cross cutting query ability, with JSON columns used for the schema loose or aggregate shaped edges.

For example: a products table with a normalized id, name, price, category id as relational columns, plus a metadata JSON column that holds the product's arbitrary attributes, a book's ISBN and page count, a TV's HDMI port count and resolution. The relational columns carry the invariants the system must enforce. The JSON column carries the flexible, query rare attributes that would otherwise require a polymorphic schema (covered in Rung 7) or a separate document store entirely.

This hybrid approach is not a half measure. It is the honest recognition that even within a single table, some data is aggregate shaped and some is entity shaped. Using the right tool at the column level, not just the database level, is mature engineering.

Finding the aggregate boundary in practice.

The mechanical test is:
Who writes this data?, If multiple independent processes or services write different parts of this cluster simultaneously without coordinating, the cluster is not one aggregate.
What is the invariant?, Name the consistency rule. "The total must equal the sum of the line items." "The scheduled hours must not exceed the employee's weekly cap." If there is no articulable invariant, there may be no true aggregate.
What is the transaction scope?, If satisfying the invariant requires one atomic transaction, everything inside that transaction is a candidate for the aggregate. If the invariant can be satisfied lazily, eventually, or service by service, the data spans aggregate boundaries.
Does reading this data almost always mean reading all of it?, If the answer is yes, the document model's join free read is a real win. If the answer is "sometimes we read part of it, and cross cutting queries are common," the relational model's flexibility is a real win.

A subtlety worth naming: the aggregate boundary is determined by your consistency requirement, not by your read convenience. It is tempting to embed everything you typically read together into one document. But if those things are written by different processes, or need to be consistent with things outside the document, that convenience creates a hidden synchronization problem. Convenience is a feature access patterns reward. The aggregate boundary is where consistency requirements draw the line.

The workflow (copy this).

This is the six step process for any domain where you need to decide between relational, document, or hybrid storage.

Step 1: List the things in the domain.
Write down every entity you are aware of, at a noun level, not a table level yet. For an e commerce domain that might be: customer, address, cart, cart line item, product, product category, order, order line item, shipment, payment, promotion.

Step 2: Identify which things change together.
Go through each entity and ask: "when this changes, what else must change in the same transaction?" Draw lines. You are looking for clusters. A cart and its line items will cluster. A customer's profile information, email, name, preferences, might cluster separately. A product and its inventory count might not cluster at all (inventory is often owned by a separate service).

Step 3: Articulate the invariant for each cluster.
For each cluster, write one sentence: "This cluster must satisfy X at the end of every write." If you cannot write that sentence, either the cluster is not a true aggregate or the invariant is implicit and you need to surface it. Be honest. "This data should be generally consistent" is not an invariant. "The cart total must equal the sum of line item prices" is.

Step 4: Test whether the invariant is single transaction.
Ask: can you satisfy this invariant in a single database transaction? If yes, you have a well bounded aggregate. If no, if satisfying the invariant requires coordinating writes across services, or if different parts of the cluster are written by independent processes, you have identified a likely aggregate boundary that was incorrectly drawn. Split the cluster.

Step 5: Classify each aggregate or non aggregate as relational, document, or hybrid.
For each aggregate: is the primary access pattern read the whole thing at once with few cross cutting queries? Document model is a natural fit. Is the primary access pattern ad hoc, cross cutting, with strong referential integrity requirements? Relational is a natural fit. Does it have a relational core with some schema loose attributes? JSON column hybrid.

For each non aggregate (cross cutting data, shared reference data, data that many things query in different ways): relational is almost always the right fit.

Step 6: Name the cost accepted for each decision.
This is the step most engineers skip. For every "we will use document model here" you must write: "We accept that cross document FK enforcement is lost; we will enforce X in application code." For every "we will use relational here" you must write: "We accept join cost on reads; we will mitigate with indexed FK / eager loading / denormalized column." The discipline of naming the cost is what prevents the decision from being made by default.

Produce the artifact.

Below is the Aggregate Boundary Worksheet. Fill it out for every domain you model. This is the lesson handle.

A filled out example for a simple e commerce domain:

Pitfalls.

Pitfall 1: Choosing by familiarity, not workload

The tell: the team uses Postgres for everything because "we know Postgres", including for configuration documents, feature flags, and user generated free form content that has no relational structure whatsoever. Alternatively: the team uses MongoDB for everything because "it's flexible", including for financial transactions that require multi entity referential integrity.

Fix: run the workflow. Write down the invariant and the access pattern before choosing. If you cannot articulate an invariant that benefits from relational enforcement, relational may be unnecessary overhead. If you cannot articulate a well bounded aggregate that benefits from document reads, the document model will charge you on every cross cutting query.

Pitfall 2: Forcing cross cutting query data into documents

The tell: you store orders as documents, and six months later your analytics team is doing full collection scans to answer "how many orders per country per month?" You find yourself adding redundant indexes on embedded fields and replicating data into a separate reporting store.

Fix: data that is frequently queried across many dimensions, time, category, region, user segment, belongs in a relational or columnar store where arbitrary predicates are cheap. The fact that the write path looks aggregate shaped does not mean the read path is aggregate shaped. Name both access patterns before deciding.

Pitfall 3: Embedding an unbounded growing collection

The tell: a user document contains an array of all their activity events. The document starts small. After a year of active use, that array has ten thousand entries and every read of the user document drags ten thousand events into memory whether you need them or not. Writes that append to the array get slower as the document grows.

Fix: any collection that grows without bound does not belong inside a document aggregate. Bound the embedded collection to what is genuinely part of the aggregate's invariant (the current cart line items, bounded by items actually in the cart right now), and move the unbounded history to its own collection or table where it can be paginated and indexed independently.

Pitfall 4: Assuming documents give you transactions across documents

The tell: you have a transfer operation that should debit one account document and credit another atomically. You write both separately and convince yourself it is "probably fine." One write succeeds, the other fails, and now money has disappeared.

Fix: most document stores offer atomicity within a single document, not across multiple documents. If your invariant spans two or more documents, you are either drawing the aggregate boundary wrong (they should be one document), you need a relational store with a real transaction, or you need a saga with compensating actions (Rung 10). Never assume cross document atomicity without confirming your specific database's transaction guarantees.

Pitfall 5: Ignoring lost FK enforcement

The tell: your order documents embed product IDs, but there is no foreign key constraint because the database is a document store. Over time, products get deleted from the products collection and orders silently point to ghost product IDs. Reads fail mysteriously. Analytics show product names as null.

Fix: when you choose document storage and lose FK enforcement, name that loss explicitly in your aggregate boundary worksheet and write down what compensates for it. Common compensations: soft deleting products rather than hard deleting (so the document reference is never broken), verifying existence in application code on write, or treating embedded product data as a snapshot (store name and price at time of order, so the document is self contained and the reference to the current product catalog is advisory).

Pitfall 6: Over embedding until every read drags huge payloads

The tell: you embedded everything for convenience, line items, shipping address, customer profile, product details, promotion codes, tax breakdowns, and now a simple "is this order shipped yet?" check loads eight kilobytes of JSON to inspect a single boolean field.

Fix: embed what is genuinely part of the aggregate's invariant. Store as a reference (an ID) what you need to look up occasionally but do not need for the invariant check. The test: if removing this data from the document would require a separate round trip to enforce the aggregate's invariant, it belongs inside. If you only occasionally need it, store the ID and join or fetch on demand.

Terms used.
Aggregate, a cluster of data that changes together, shares one consistency requirement, and is owned by one transaction. The fundamental unit for making storage shape decisions.
Aggregate boundary, the line separating what belongs inside one aggregate from data better kept separate. Drawn by identifying the invariant and the transaction scope.
Document model, data stored as self contained documents (typically nested JSON), optimized for reading and writing an aggregate as one unit without joins.
Relational model, data stored in normalized tables connected by keys, optimized for integrity enforcement and ad hoc cross cutting queries.
Polyglot persistence, using different storage technologies for different parts of a system, each chosen for that part's specific workload and consistency needs.
Foreign key, a column that references a primary key in another table; an enforceable promise that the referenced row exists. Document stores do not enforce these across documents.
Referential integrity, the guarantee that every foreign key points to a row that actually exists. Lost when embedding references in a document store.
Denormalization, deliberately duplicating or precomputing data to make reads cheaper, at the cost of keeping copies in sync. Embedding a product name snapshot in an order document is a form of denormalization.
Access pattern, the set of queries (reads and writes) a feature actually issues against the schema. The primary signal for choosing document vs relational.
Workload, the aggregate of access patterns and their frequencies, including the read/write ratio. Cross cutting query frequency is the key dimension here.
Join, the relational operation that combines rows from multiple tables based on a shared key. The relational model's mechanism for compound reads; absent in pure document stores.
Source of truth, the authoritative copy of a fact. When a product name is embedded in an order document, the question "is this a source of truth or a snapshot?" determines whether drift is a bug or by design.
Invariant, a consistency rule that must always hold for an aggregate. Articulating the invariant is how you confirm the aggregate boundary is correct.
Transaction, a group of operations that commit or roll back as a unit. The aggregate boundary should match the transaction scope.
N+1 query problem, fetching a list with one query, then issuing one additional query per row, producing many round trips. One failure mode that the document model solves by embedding, and that the relational model solves with eager loading or joins.
Eager loading, fetching related data up front in fewer queries to avoid N+1. The relational counterpart to document embedding for read performance.
Schema contract, the durable agreement the schema and its events represent. Applies to both relational schemas (columns, types, constraints) and document schemas (field names, nesting structure enforced in application code).

Going deeper.

Read:
Martin Fowler's writing on aggregates and domain driven design is useful context, though not required, the mechanical tests in this lesson are sufficient for applying the concept.
The documentation for your specific database on JSON/JSONB column support, available indexing strategies for nested fields, and transaction guarantees across documents. These details vary significantly and matter for the hybrid strategy.

Practice:
Take any domain you have modeled recently, your own codebase or a toy system, and fill out the aggregate boundary worksheet from scratch. Do not look at the existing schema first. Compare your worksheet to what was actually built and identify which decisions were made by default vs. by deliberate analysis.
Find one place in a system you know where a document or JSON blob has grown beyond its original aggregate boundary. Name the specific cost that has accumulated and write down what a cleaner boundary would look like.

Bridge to Rung 6, Modeling Change:
Rung 5 asks "what changes together at a point in time?" Rung 6 asks the harder question: "what happens when we need to remember that it changed, and what it looked like before?" The same aggregate reasoning applies, but now the unit of change is an event, not just a state snapshot. When you modeled your cart aggregate, you drew a boundary around the current state of the cart. Rung 6 will ask you to model the history of that state: soft deletes that flag rather than remove, append only audit tables that record every transition, and bitemporal models that let you answer "what did we believe the order status was, as of last Tuesday?" The aggregate boundary does not disappear in Rung 6, it gains a time dimension.


Part 10. History And Time.

Lesson 6, Modeling Change: Soft Deletes, Audit Logs, and Temporal Data.
Most schemas store only the present: this lesson teaches your schema to remember the past, and shows you the cost of doing it wrong.

Tier: Intermediate Lesson handle: Three levels of history for one entity: a soft delete scheme annotated with every query and constraint it taxes, an append only audit table recording who changed what and when, and a bitemporal version table with one real query only it can answer, ending with a written verdict on which level the entity actually needs.

Intuition.

Picture a paper ledger at an old fashioned accounting firm. Every transaction is written in ink. When the firm discovers a mistake, say, a payment was recorded to the wrong client, they do not erase the entry. Erasure would be fraud. Instead they draw a thin line through the wrong entry and write the correction on the next line, signed and dated. The ledger thickens over the years. Every crossed out line is still fully legible. An auditor arriving ten years later can reconstruct exactly what the firm believed at any moment.

Now picture what happens when you hand that ledger to a new intern and tell them to "just delete the mistake and retype it." The correction takes five seconds. The audit trail evaporates. The auditor arrives and sees only the current, clean state, with no evidence that anything was ever wrong.

A database row is exactly that ledger entry. When you issue a DELETE statement, you are erasing in pencil, the ink is gone. When you issue UPDATE, you erase and rewrite, and the old value is gone forever unless you actively preserved it. The default relational model stores only the most recent version of the world. It is a whiteboard, not a ledger.

This lesson is about building ledgers. A soft delete is the mildest form: you cross the name out in pen rather than erasing it, but it is still on the page, and from that point on everyone reading the ledger must remember it is crossed out, every query, every unique constraint, every report. An append only audit log is more disciplined: you write each change as a new line and never touch the old ones. A bitemporal model is the full ledger: you record not just what happened but when the world made it true, and separately when your database found out, because those two moments are often not the same.

Learning when to reach for each level, and when to refuse all three and just hard delete, is the skill this lesson builds.

What's actually happening.

Hard delete vs soft delete: the baseline choice.

A hard delete removes the row. The disk space is eventually reclaimed. Foreign keys pointing at it become violations if the constraint is enforced, or silent dangling references if it is not. The row is gone for all practical purposes.

A soft delete leaves the row and sets a marker, typically a nullable deleted at timestamp. The row continues to occupy space in the table, in its indexes, and in the query planner's mental model. The application now treats any row with a non null deleted at as though it does not exist.

The appeal is obvious: you can undelete. The cost is less obvious until you have paid it several times.

The soft delete tax accrues everywhere the table is touched.

Every SELECT that should see only live data must add. This is not a one time cost, it is a per query, per developer, per code review tax that compounds indefinitely. When a new engineer joins and writes a query without the filter, they get results that include deleted rows, and the bug may be silent for weeks. ORMs can configure a global scope to add the filter automatically, but global scopes have their own failure mode: they sometimes run where you do not want them (e.g., the admin screen that is supposed to show deleted rows).

Unique constraints break. Suppose users.email has a unique constraint. A user registers, gets soft deleted, then tries to re register with the same email. The constraint fires because the deleted row still holds the value. You can work around this by encoding the deleted state into the unique constraint (some databases let you create a partial unique index on ), but now the schema has special case logic baked in, and you have to remember to do this for every unique column on every soft deleted table.

Index and tombstone bloat. Every soft deleted row still lives in every index on the table. If your table has millions of deletions accumulating over years, the indexes grow without bound. Queries scanning the index must touch deleted rows and filter them out. In a high deletion workload this can make index scans dramatically slower than they would be on a hard delete table of equivalent active row count.

Foreign keys pointing at deleted rows become ambiguous. If orders has a foreign key to users, and a user is soft deleted, the orders still point to a user that the application considers nonexistent. Joins that were clean become subtly wrong, you JOIN to users, apply the filter, and the order silently loses its user. Or you do not apply the filter and the deleted user appears in aggregate reports.

Reports double count or leak. Any report that uses, or similar aggregates must account for deleted rows. A deleted order should not count toward revenue. A deleted user should not inflate monthly active user numbers. Every reporting query becomes a soft delete aware query.

None of these is fatal. They are a tax. The question is whether the benefit, recoverability, is worth the perpetual interest payment. For some entities it clearly is: if recovering a deleted user requires no more than clearing a flag, and accidental deletions happen regularly, the tax is worth paying. For others, ephemeral events, log entries, rows that are never truly "deleted" by users but are cleaned up by automated processes, the tax is pure waste.

A soft deleted row is not gone, just relocated to a state every query must know to exclude.

Append only audit: facts inserted, never updated.

The audit log takes a different approach. Rather than flagging the live row, you keep a separate table that accumulates one row per change. The live table remains clean and efficient. The history table grows monotonically.

The shape of an audit table is typically:

The critical discipline is append only: no row in the audit table is ever updated or deleted. This is what makes it tamper evident. If an actor tries to cover their tracks by modifying the audit log, either they cannot (because the application does not expose an update path and the database role has no UPDATE privilege on the audit table) or the modification itself leaves evidence, a gap in the sequence, or a changed row in a row versioned system.

The audit log answers questions like: "Who changed this order's status to 'refunded' and when?" or "What was the shipping address on this order before it was updated?" These are compliance and debugging questions, not application runtime questions. The application reads from the live table; the audit table is consulted by support staff, security reviews, and incident investigations.

Triggers or application level hooks can populate the audit table. Triggers run in the same transaction as the mutation, so the audit entry is atomic with the change. Application level hooks are more portable but easier to forget, a raw SQL update that bypasses the ORM will not call an application hook.

One important design decision: do you store the full old and new row snapshots, or only the changed fields? Full snapshots are simpler to query ("what did this row look like at time T?") but grow large for wide tables. Storing only deltas is more compact but requires replaying changes forward from the initial insert to reconstruct a snapshot at a given point. Both are valid; for most audit use cases, full snapshots in a compressed JSONB column are the pragmatic choice.

Valid time and transaction time: the two dimensions of when.

Once you decide to model history seriously, you encounter a conceptual trap that catches most engineers the first time: there are two completely separate meanings of "when" for any stored fact.

Valid time (sometimes called application time) is the time during which a fact was true in the real world, independent of when the database knew about it. A contract is valid from January 1 to December 31. A price is in effect from Monday through Friday. An employee holds a title starting on their promotion date. These ranges are about the world, not about the database.

Transaction time (sometimes called system time) is the time at which the database recorded that it knew a fact. If your company learns on March 15 that an employee was promoted on February 1 (backdated), the transaction time is March 15 and the valid time start is February 1. These are different.

A schema that only records valid time can answer "what was the price on July 4?" but cannot answer "what did our system show as the price on July 4 if you had queried it at the time, before the retroactive correction on July 10?" A schema that only records transaction time (essentially, a raw audit log ordered by insert time) can answer the second question but not the first.

A bitemporal model records both. Each row carries four time boundaries: valid from, valid to, recorded from, recorded to. This lets you ask questions that no single time model can answer: "What did our database believe, as of our March audit, about the contract terms that were in effect last November?" That question has a valid time component ("in effect last November") and a transaction time component ("as of our March audit"). Only bitemporal storage can answer it correctly.

The cost is real. Every query gains two range predicates. Inserts and updates become more complex, an update to a bitemporal row must close the current version's valid to and open a new row, atomically. Reporting over bitemporal data requires careful range overlap logic. Developers who have not worked with bitemporal schemas before find the mental model disorienting at first.

Some relational databases have added native support for temporal tables, handling the version splitting mechanics automatically. This reduces the implementation burden but the conceptual complexity remains, you still need to understand both time axes to write correct queries.

Event sourcing: the ambitious form.

Event sourcing treats the stream of state changing events as the canonical source of truth, deriving current state by replaying those events. Instead of a users table with a current email column, you have a user events table with rows like. The current email is whatever the most recent UserEmailChanged event says.

This gives you a complete, ordered history of every state change by definition, the history is not an add on, it is the primary model. You can replay the event stream to reconstruct the state at any point in time. You can project the stream into multiple read models optimized for different access patterns. You get bitemporal like capabilities without a separate bitemporal layer.

The cost is equally substantial. Queries for current state require either replaying events (expensive) or maintaining a projection that is updated as events arrive (introduces eventual consistency between the event log and the projection). The event schema becomes a contract that is very hard to change, events are immutable facts, so if you modeled them incorrectly, correction is painful. The operational and conceptual overhead is significant. Event sourcing is the right answer for domains where the history of change is the primary product, financial transaction ledgers, supply chain tracking, compliance critical workflows, and overkill for domains where you only occasionally need to know what happened.

The spectrum: cost vs need.

It helps to think of history as a spectrum with five stations.

Station 0: Hard delete. No history. Clean, efficient. Use when the data truly has no meaning once removed, session tokens, transient caches, rows that represent in progress computations that are superseded rather than corrected.

Station 1: Soft delete. Recovery possible, no history of changes. Use when accidental deletion is a real operational risk and the tombstone tax is acceptable given the table's size and query patterns.

Station 2: Append only audit. Full change history, who changed what and when. Use when regulatory, compliance, or debugging needs require an audit trail, but time travel queries ("what did the row look like at T?") are rare enough to handle by replaying the audit log manually.

Station 3: Valid time temporal. Time windowed facts stored as ranges. Use when the domain has inherently time bounded data, prices, contracts, employment periods, where querying "as of date X" is a routine application feature.

Station 4: Bitemporal. Both valid time and transaction time. Use when you need to distinguish between when a fact was true in the world and when your system learned it, typically in financial, regulatory, or audit intensive domains.

Station 5: Event sourcing. History is the model; state is a projection. Use when the change stream itself is the primary business artifact and operational complexity is acceptable.

The mistake most teams make is defaulting to station 1 (soft delete everything) without ever asking whether they need stations 2 through 5, or whether station 0 would serve them perfectly well.

The workflow (copy this).

Follow these four decisions in order for any entity you are modeling.

Step 1: Does deletion need to be recoverable?

Ask the product team: if a record is deleted, will they ever need to undelete it through the application, or see it in an admin screen? If yes, soft delete is warranted. If no, if deletion is truly "this data is no longer needed and will not be missed", hard delete is cleaner.

If you answer yes, immediately enumerate the soft delete tax for this specific table:
Which queries touch this table? List them. Each one needs a filter.
Are there unique constraints on this table? List them. Each one needs a partial index scoped to non deleted rows, or an alternative encoding.
Are there foreign keys pointing at this table from other tables? List them. Joins in those tables now need to decide whether to include or exclude deleted rows.
How large will this table grow with accumulated tombstones? Is that acceptable?

Write this list down. It is not hypothetical debt, it is immediate.

Step 2: Do changes need an audit trail?

Ask the product team and any compliance stakeholders: do we need to know who changed this record, what it looked like before, and when? This includes not just regulatory compliance but debugging ("how did this order end up in this state?") and customer support ("the user says they did not change their plan, can we verify?").

If yes, design the audit table:
What fields do you store? At minimum: entity id, operation, changed by, changed at, old snapshot (as JSONB), new snapshot (as JSONB).
How is the audit table populated? Trigger (atomic, transparent) or application hook (flexible, leakable)?
Who has write access to the audit table? Ideally only the trigger or the specific application role that performs mutations, with no update or delete privilege.
How long is audit data retained? Audit tables grow without bound unless there is a retention policy. State this in the design.

Step 3: Do you need to query historical state as a first class feature?

Ask: will the application (not just an admin or auditor, but ordinary application code) ever need to ask "what was the state of this record on date X?" If yes, you need valid time temporal modeling.

Ask further: will you ever need to distinguish between "what was true in the world on date X" versus "what did our system believe was true on date X, as of some later audit date?" If yes, you need bitemporal.

If neither of these questions comes up in normal use, the audit log (step 2) is sufficient for the rare historical investigation, an analyst can replay the log.

Step 4: Pick the minimum level and commit.

Do not reach for a higher station than you need. A bitemporal table maintained by a team that has never built one before will be full of bugs, and its complexity will outlast the engineers who designed it. Soft deleting a table that does not need recovery is free debt with no equity. The right level is the lowest one that satisfies the actual requirements.

Write the verdict explicitly in a design note that lives with the schema migration: "This table uses soft deletes because product requires undelete in the admin panel. It does not use an audit log because there are no compliance requirements for this entity. The deleted at filter must be applied in all N queries listed below."

Produce the artifact.

The deliverable for this lesson is a three level history design for one entity of your choosing. Fill in every section.

Pitfalls.

Pitfall 1: Soft deleting everything reflexively.
The tell: every table in the schema has a deleted at column, regardless of whether anything about the entity needs recovery or history.
Fix: Before adding deleted at, answer one question: "When this record is deleted, will the application ever need to surface it again?" If the answer is "probably not, but just in case," the answer is no. Reserve soft deletes for entities where recovery is an explicit, named requirement.

Pitfall 2: Breaking unique constraints with tombstones.
The tell: a user is soft deleted, tries to re register with the same email, and gets a unique constraint violation. Support tickets arrive. Engineers add a workaround that appends to the email on delete.
Fix: When you add a soft delete to a table with unique constraints, immediately audit every such constraint and replace each with a partial unique index that excludes deleted rows (e.g., ). Do this as part of the same migration, not later.

Pitfall 3: A mutable audit log that defeats the purpose.
The tell: the audit table has UPDATE and DELETE privileges granted to the application role. When an engineer wants to "clean up" audit rows older than 90 days, they run a DELETE. When a customer disputes a charge, someone edits the audit row to reflect a more favorable sequence.
Fix: The database role that the application uses should have only INSERT on audit tables, no UPDATE, no DELETE. Retention cleanup should run under a separate, restricted role that is only used for scheduled maintenance, with the schedule and policy written in the schema migration comment. Immutability is the entire point of the audit log; a log anyone can edit is just another mutable table.

Pitfall 4: Conflating valid time and transaction time.
The tell: a backdated correction is made, a contract start date is moved from the 5th to the 1st retroactively, and the system now shows the record as having always started on the 1st, with no trace that it was previously recorded as the 5th. An audit shows the record was corrected, but there is no way to reconstruct what the system reported before the correction.
Fix: Before modeling time, explicitly answer: "Do we ever need to distinguish between when this fact was true in the world and when we learned it?" If yes, the model needs both time axes. Do not collapse them into a single updated at column and call it done.

Pitfall 5: Adopting event sourcing where latest value would do.
The tell: the team is excited about event sourcing. Three months in, every query for "the current user" requires finding the most recent event per user id, and the event table has no good index for it. Projections are perpetually stale. Onboarding new engineers takes weeks.
Fix: Event sourcing is appropriate when the change stream itself is the primary business artifact, when business rules operate on the sequence of changes, not just the current state. If the only reason for event sourcing is "we might want history someday," a bitemporal table or an audit log costs far less operationally and cognitively.

Pitfall 6: Forgetting that deleted rows leak into aggregate reports.
The tell: monthly revenue is slightly higher than it should be because deleted orders are included in the query that was written before soft deletes were added. The discrepancy is small enough to go unnoticed for two reporting periods.
Fix: When you introduce soft deletes to a table, enumerate every aggregate query that uses it, not just the row level lookups, but the COUNT, SUM, AVG, queries in reports, dashboards, and billing reconciliations. Each one needs the filter. Add it now, not when a discrepancy surfaces in a board presentation.

Terms used.
Hard delete, physically removing a row from the table; the row is gone and its space is eventually reclaimed.
Soft delete, flagging a row as deleted (typically via a deleted at timestamp) rather than removing it, leaving the row in place and taxing every query, constraint, and index that touches the table.
Tombstone, the marker left by a soft delete; the row that remains after logical deletion, occupying index space and requiring filters.
Audit log, a record of who changed what and when; most effective when append only and immutable, with no update or delete privilege granted to the application role.
Append only, a modeling discipline where facts are only ever inserted, never updated or deleted, preserving an immutable history of all past states.
Temporal data, data modeled with time as a first class dimension so historical states can be queried directly, rather than reconstructed from a log.
Valid time, the time during which a fact was true in the real world, independent of when the database recorded it.
Transaction time, the time at which the database recorded that it knew a fact; distinct from valid time when backdated corrections occur.
Bitemporal, a modeling approach that records both valid time and transaction time, enabling queries of the form "what did our system believe, as of date X, about the state of the world at time Y?"
Event sourcing, storing the ordered stream of state changing events as the canonical source of truth, deriving current state by replaying or projecting the stream.
Partial unique index, a unique index that applies only to rows satisfying a predicate (e.g., ), enabling unique constraints that exclude soft deleted rows.
Aggregate, a cluster of data that changes together, owned by one transaction; relevant here because the aggregate boundary determines what goes into the same version record vs. separate audit entries.

Going deeper.

Read:
The SQL:2011 standard introduced native temporal table support; look at how your specific database engine implements and if it does, the syntax varies significantly, but understanding the native mechanism helps you avoid reinventing it poorly by hand.
Richard Snodgrass's work on bitemporal databases is the academic foundation; his writing is dense, but the core insight about the two time axes is worth absorbing before designing a bitemporal table of any consequence.
The Martin Fowler pattern catalog entry on "Temporal Patterns" covers valid time modeling in an application context without requiring a bitemporal system; useful for domain modeling when full bitemporality is overkill.

Practice:
Take one table from a project you know well and write the three level artifact from the lesson. Go through the soft delete tax checklist honestly, count the actual queries that would need filters. The number is usually higher than your first guess.
Take the audit table design and actually build it: create the table, write a trigger that fires on INSERT, UPDATE, and DELETE, and then make several changes through your application. Query the audit table. Verify the old data and new data columns are accurate. Notice what the trigger does and does not capture (hint: raw SQL bypassing the ORM will still fire the trigger; in application logic that calls the trigger via the ORM will too).
Design a bitemporal prices table for a simple e commerce scenario: a price is set to a value effective on a future date, then a correction is made before that date arrives. Write the query that answers "what was our system showing as the price on December 15, if you had queried it on December 12?" Verify the query produces a different answer than "what was the price that was in effect on December 15?"

Bridge to Rung 7, Polymorphism, Hierarchies, and Hard Relationships:
You have now modeled entities that change over time. Rung 7 confronts a different structural challenge: entities that do not fit cleanly into a single type. An audit log entry might need to reference a user, or an API key, or a service account, all "things that can take an action", without a clean common foreign key. A content hierarchy might be a category that contains categories, categories that contain products, and products that contain variants, all with different attributes. These are the relationships the textbook one to many ignores: polymorphic associations, self referential trees, and multi level hierarchies. The design decisions at rung 7 carry the same cost vs integrity tradeoff you saw here: the cleanest SQL structure is not always the fastest, and the most flexible structure is usually the weakest on constraints. Rung 7 forces you to price each option.


Part 11. Polymorphism And Trees.

Polymorphism, Hierarchies, and Hard Relationships.
When the relationship won't fit the mold: some associations refuse to be a clean one to many, model them deliberately, pricing the integrity and traversal cost of every option before you commit.

Tier: Advanced Lesson handle: A polymorphic relationship modeled three ways (exclusive arc, per type tables, generic type+id) with each one's integrity cost and enforceability, plus a hierarchy modeled with a chosen technique justified by the dominant traversal pattern.

Intuition.

Imagine you're building a commenting system. Users can leave comments on posts. Simple enough, comment.post id references posts.id, done.

Then the product manager says: "Actually, users should also be able to comment on photos."

Fine. Two comment types. You add comment.photo id alongside comment.post id and make one nullable when the other is set.

Then: "And on other users' profiles."

Now you have three nullable columns and a rule that exactly one must be set. Your foreign keys are still real, referential integrity is still intact, but the table is getting uncomfortable.

Then: "And on products. And on events. And on groups."

You're standing in front of three doors, and none of them are clean.

Door one: keep adding nullable typed columns, you preserve database enforcement but the table grows sideways with every new commentable type, and you need a check constraint that scales with every new column.

Door two: create separate comment tables per type (post comments, photo comments, user comments), clean, fully enforced, but now you have six comment tables and a feature that queries "all comments by this user" needs a UNION across all of them.

Door three: store the target as a generic pair, one table, infinitely extensible, but the database cannot enforce the foreign key because it doesn't know at schema time which table commentable id should point to. Integrity moves entirely to your application code.

This is the polymorphic association problem, and it is one of the places where the relational model's strength, explicit, enforceable relationships, meets a genuine design tension. There is no option that gives you everything. Your job as the designer is to understand what each door costs and pick the one whose costs your system can afford.

What's actually happening.

Polymorphic associations: the three shapes.

Shape 1, The exclusive arc.

The exclusive arc technique keeps a separate, typed foreign key column for each possible target entity, with a constraint that enforces exactly one is populated.

The database enforces referential integrity on all three foreign keys fully. If post id is set, the database guarantees that post exists. The check constraint guarantees that exactly one of the three is set, so you cannot accidentally leave a comment pointing nowhere or pointing to two places at once.

The cost is column sprawl. Every new commentable type adds a column to what may already be a high traffic table. The check constraint must be updated every time a new type is added, which means a schema migration in production. If you have five commentable types today and might have fifteen in a year, the exclusive arc becomes a maintenance burden.

The exclusive arc is the right choice when the set of target types is small, stable, and known at schema design time. If you can enumerate them on one hand and they won't change, the exclusive arc gives you the strongest database level guarantees with no application layer integrity work required.

Shape 2, Per type child tables.

Instead of one comments table with nullable references, you create a separate table for each relationship.

Each table is a clean, fully normalized first class entity. Every foreign key is enforced. There are no nullable columns at all. The schema is entirely self documenting, you can look at photo comments and immediately understand what it is and what it connects.

The cost is fragmentation. Any query that needs to work across all comment types, "all comments by user 42", "most recent comments across the platform", "flag this comment for moderation", must now UNION across every table. That UNION must be updated whenever a new commentable type is added. If your application frequently needs the cross cutting view, you are now maintaining that view in application code (or as a materialized view) rather than getting it for free from a single table.

Per type child tables are the right choice when operations on comments almost always happen within a single type context, you're loading the comments for one post, or the comments on one photo, and the cross cutting view is rare or can be served by a periodic materialized view. Clean structure, zero integrity compromise, and the fragmentation cost is paid only when you actually need to cross the boundaries.

Shape 3, Generic type+id.

The generic approach stores a string type discriminator alongside a generic integer ID.

Now a comment either has and, or and. Any entity in the system can become commentable by adding records with the right type string, no schema migration required.

The critical thing to understand: the database cannot enforce the foreign key here. There is no constraint that says "when commentable type is 'post', commentable id must reference a row in posts." The database has no mechanism to implement a conditional foreign key across arbitrary tables. The referential integrity guarantee, the database's promise that the referenced row exists, is completely absent.

What this means in practice: when a post is deleted, nothing stops orphaned comments with and the old commentable id from lingering in the table. Your application code must handle the cascade. Your delete logic must know to clean up comments. Your queries must handle the possibility of the referenced row being gone. You must implement the database's job in application code, and application code fails in ways schema constraints never do, a developer forgets a delete path, a background job crashes partway through, a direct database query skips the application layer entirely.

This shape is not wrong. Many successful systems use it. But you must be clear eyed: you are choosing flexibility over integrity, and you are accepting the obligation to maintain that integrity yourself, everywhere, forever.

Generic type+id is appropriate when the set of commentable types is genuinely open ended and grows frequently, when the application layer can be trusted to enforce cascades, and when the convenience of not migrating the schema for each new type outweighs the integrity risk. Some frameworks (Active Record's polymorphic associations, Hibernate's ) are built around this pattern. If you use it, add an application layer constraint enforcement layer, a service that validates existence before writes and handles cascades on deletes, and document the obligation explicitly.

Relational inheritance: modeling subtypes.

Polymorphic associations connect an entity to different targets. Relational inheritance models an entity that is itself one of several subtypes. Think of a payment system: there are credit card payments, bank transfer payments, and crypto payments. They share common fields (amount, created at, status) but have type specific fields (card last four vs bank routing number vs wallet address). How do you model this?

The relational model does not have native inheritance. You have three patterns, each a different trade.

The conceptual shape all three patterns below are trying to represent in tables, STI, CTI, and concrete table inheritance each encode this same hierarchy differently.

Single table inheritance (STI).

All subtypes share one table with all columns. A type discriminator column says which subtype each row is.

The table is wide and full of nulls. For any given row, most of the type specific columns are null. You cannot enforce NOT NULL on subtype columns at the database level because you can't say "this column must be non null only when type = 'credit card'", at least, not cleanly, without a pile of check constraints.

The upside is speed and simplicity. One table means no joins. Queries that operate across all payment types, total revenue, all payments for a user, audit queries, hit a single table. ORM mapping is trivial. Adding a new subtype is just adding columns.

The downside is constraint weakness and cognitive sprawl. As subtypes multiply and each has its own fields, the table becomes a graveyard of nullable columns whose meaning depends on which type you're looking at. Engineers forget which columns belong to which type. The schema stops being self documenting. Check constraints can enforce some rules, but they're hard to read and maintain.

STI is appropriate for shallow, narrow inheritance, two or three subtypes, few subtype specific fields, rare additions of new subtypes. It's the right call when the cross type query dominates and the subtype specific fields are sparse.

Class table inheritance (CTI).

A base table holds the shared fields. A per subtype table holds only the subtype specific fields, joined to the base via a shared primary key.

The structure is clean. credit card payments has no nulls, every column is present for a reason. The relationship between tables is explicit and enforced. Adding a new subtype means adding a new table, not adding columns to an existing one. The schema is self documenting at the table level.

The cost is join overhead. Loading a specific payment requires joining payments to the subtype table. Loading all payments and needing to know their subtype specific fields requires a LEFT JOIN to every subtype table, or a conditional join based on the type column. For read heavy systems where you frequently load the full subtype specific view of a payment, that join is constant overhead.

CTI is the right call when subtypes have substantial unique fields, when the constraint quality of the subtype specific tables matters, and when reads within a single subtype dominate over cross type reads.

Concrete table inheritance.

No base table. Each subtype has its own complete, fully independent table.

No joins at all. Each table is clean and fully constrained. Reads within a subtype are as fast as they can possibly be.

The cost is duplicated structure and fragmented cross type queries. The shared columns (amount, status, created at) exist in every table. If you need to add an idempotency key column to all payments, you're running the migration on every subtype table. A query for "all payments by user 42" is a UNION across every table. A foreign key from another table pointing to "any payment" cannot be enforced, you're back in polymorphic association territory.

Concrete table inheritance is most appropriate when subtypes are truly independent entities that happen to share a few fields by coincidence, when within type operations completely dominate, and when the cross type view is rarely or never needed.

Hierarchies and graphs: modeling trees.

Trees are everywhere, categories, organizational charts, comment threads, file systems, geographic regions, bill of materials. Every tree in a relational database faces the same problem: a table is a flat set of rows, but a tree has depth. The question is how to encode that depth in a form the database can query efficiently.

There are four classical techniques, each trading differently against the dominant operations: read a subtree, write (insert/move) a node, and ask ancestry questions.

Adjacency list.

The simplest encoding. Each node stores its parent's ID.

The structure is intuitive and closely mirrors how humans think about trees. Inserting a node is a single INSERT. Moving a node to a new parent is a single UPDATE. The schema is tiny and self contained.

The traversal problem: reading a subtree requires a recursive query. SQL supports this with common table expressions (CTEs), but the recursion depth is limited by the database, and on very deep trees or hot read paths, recursive traversal can become expensive. Loading the full hierarchy for an e commerce category tree with thousands of nodes means a recursive CTE that starts at the root and walks down level by level.

Adjacency list is the right starting point for trees that are shallow or infrequently traversed, or when write operations (inserts and moves) are frequent and reads are occasional. It is also the right encoding to start with when you're uncertain about the dominant access pattern, it's easy to understand and easy to migrate away from later.

Materialized path.

Each node stores the full path from the root to itself as a string.

Subtree reads become a simple prefix query, fast with the right index (a B tree index supports prefix LIKE queries). Depth of any node is computable from the number of separators in the path. Finding all ancestors is a path parse.

The fragility is in moves. When you move a node, every descendant's path must be updated. Moving the "Laptops" category to a different parent doesn't just change one row, it changes every row in the subtree. On a large tree with a frequently moved node, this is a costly write amplification. If a move operation crashes partway through, you can end up with a partially re pathed tree in an inconsistent state. Path strings can also get long on deep trees and must be sized accordingly.

Materialized path is ideal for trees that are read far more often than written, where subtree queries are the dominant access pattern, and where moves are rare. Category trees in e commerce catalogs are a classic fit, the structure changes infrequently, but the category page needs to show all descendants efficiently.

Nested set.

Each node is assigned a left and right number such that a node's subtree is represented by all nodes whose left and right values fall within the node's own left and right bounds.

Both subtree reads and ancestry queries are pure range queries, no recursion, no string matching, no extra tables. With an index on these are fast regardless of tree depth.

The cost is write complexity. When you insert a node or move one, you must renumber the left and right values for potentially large portions of the tree. Inserting a single node into the middle of a large tree requires updating every row to the right of the insertion point. This typically requires a table lock or a very careful gap maintenance strategy, and concurrent writes to the tree become a bottleneck. On trees that change frequently, nested set becomes a write performance nightmare.

Nested set is the right choice for read heavy, write rare trees where subtree and ancestry queries are performance critical. It was more popular when databases lacked recursive CTE support; today, the trade is harder to justify unless your query patterns genuinely demand the fastest possible subtree reads.

Closure table.

A separate table stores all ancestor descendant pairs, including self referential pairs (each node is its own ancestor at depth zero).

Every query, subtree, ancestors, depth, path, is a simple join against the closure table. No recursion, no string parsing, no range arithmetic. Moves are handled by deleting the affected path rows and inserting the new ones, a set based operation that is complex to implement correctly but does not touch the main categories table structure at all.

The cost is storage and insert complexity. Inserting a node requires computing its full ancestry and inserting one path row per ancestor. For a deep tree, a single insert creates many path rows. The closure table is larger than the tree table. The insert logic is more complex than the other techniques.

Closure table is the most flexible technique. It handles all access patterns reasonably well. It is the right choice when you need both efficient subtree reads and efficient ancestry queries, when the tree is written occasionally but read frequently, and when move operations need to be clean set based updates rather than recursive renumbering.

Choosing by workload.

This is the only honest way to pick. Ask three questions:

What is the dominant read pattern? If you mostly read subtrees (give me all descendants of this node), materialized path and closure table are both strong. If you mostly ask ancestry questions (give me the full path to root for this node), closure table and materialized path both handle it. If both subtree and ancestry queries are common, closure table wins.

How often do writes happen, and are moves common? Adjacency list handles moves trivially, one UPDATE. Closure table handles them cleanly with a delete and reinsert. Materialized path handles moves with a bulk UPDATE of all descendants' path strings. Nested set handles moves with a global renumbering that is painful under concurrency. If moves are frequent, avoid nested set and weigh materialized path with caution.

What depth are your trees? Adjacency list with recursive CTE traversal becomes expensive on deep trees with frequent reads. If your tree is bounded to a known shallow depth (like a three level category hierarchy), even the adjacency list may be fast enough with careful querying.

The same framework applies to the polymorphism choice: ask what your dominant access pattern is (within one type vs cross type), how often new commentable types will be added, and how much you can trust your application layer to enforce integrity the database cannot.

The workflow (copy this).
Name the relationship honestly. Write it in plain English: "A comment belongs to exactly one of: a post, a photo, or a profile." Or: "A category contains zero or more subcategories." If you cannot write it cleanly in one sentence, the entity model may be wrong, you may need to introduce a new entity.
Check whether a new entity resolves it. Before reaching for a polymorphic pattern, ask whether you're actually missing an entity. "A Commentable is anything that can receive comments", can you model that as a first class entity? Sometimes what looks like a polymorphic association is actually a missing abstraction. If you can give the shared concept a name and meaningful fields, model it as an entity with a standard foreign key.
If it's genuinely polymorphic, enumerate the options. For associations: exclusive arc, per type tables, generic type+id. For inheritance: STI, CTI, concrete tables. Write them down. Don't just pick the first one that comes to mind.
Price the integrity cost of each option. For each option, answer: "What can the database enforce? What must the application enforce? What happens if the application enforcement fails?" This is not hypothetical, application enforcement will fail eventually. Price that failure honestly.
Price the traversal cost of each option. For hierarchies: which queries are on the hot path? How deep is the tree? How often does it change? Map each technique to the cost it imposes on your dominant operation.
Pick the option whose costs you can afford. Not the perfect option, there isn't one. The one whose specific weaknesses your system's access pattern, team discipline, and operational tooling can absorb.
Document the choice and its obligations. If you chose generic type+id, write in the schema comments what integrity the application layer is responsible for. If you chose materialized path, write where the re path on move logic lives. The obligation that isn't written down will be forgotten by the next engineer.
Verify with the artifact. Produce the three way polymorphism model and hierarchy model (see below). If you can't fill in the artifact cleanly, you haven't made a real decision yet.

Produce the artifact.

Pitfalls.

Pitfall 1: Generic type+id with no integrity guard
The tell: the commentable type / commentable id columns exist, the index exists, but there is no application service that validates the referenced row exists before writing and no cascade logic that cleans up on delete. The first time an engineer deletes a post without knowing about comments, you have orphaned comment rows that silently return null data to the UI or blow up with null pointer errors in the application.
Fix: treat the generic type+id pattern as a contract, not just a convenience. Write a validation layer that runs on every comment insert. Write explicit cascade handlers for every commentable type, either a trigger, a service method that wraps deletes, or a background cleanup job that is tested on every new type addition. Document the obligation in the schema itself with a comment. If your team cannot maintain that discipline, use the exclusive arc instead.

Pitfall 2: Single table inheritance turning into a null swamp
The tell: you started with three subtypes and eight nullable columns. Two years later there are eleven subtypes and forty nullable columns. Engineers debate what metadata json means across different types. A new hire cannot read the table and understand what any row is. Constraint enforcement is a pile of barely maintained check constraints.
Fix: when a STI table starts feeling like a catch all, evaluate a migration to CTI. The base table keeps the shared columns; each subtype table holds only the columns that belong to it. The migration is non trivial but the structural clarity is worth it. The time to do this is before the table reaches the point where no one understands it, use rung 6's temporal change thinking to plan the migration safely with expand contract.

Pitfall 3: Adjacency list with deep recursive reads on a hot path
The tell: the tree is several hundred nodes deep, a hot API endpoint loads the full path to root for every item in a list, and the query plan shows a recursive CTE running on every request. Response times scale with tree depth.
Fix: either bound your tree depth by design (most domain trees are naturally shallow), add a closure table alongside the adjacency list for the specific ancestry query that is hot (a hybrid is valid, adjacency list for writes, closure table for reads), or pre compute the path as a materialized path column that is updated on writes. The key is to recognize that recursive traversal on a hot read path is not free and to measure it before the tree grows large.

Pitfall 4: Nested set under heavy writes
The tell: an e commerce catalog is modeled with nested set because the subtree reads seemed important. Products are added and removed constantly. Every insert requires an UPDATE on a potentially large slice of the table's lft/rgt values. Under concurrent writes, this serializes heavily. DBA escalations start arriving about table lock contention.
Fix: for trees with non trivial write rates, nested set is almost always the wrong choice. Migrate to materialized path (if moves are rare) or closure table (if both reads and writes matter). The "fast subtree reads" benefit of nested set is real but only pays off when writes are genuinely rare, think taxonomy trees that are set up once and read millions of times, not catalog trees that change daily.

Pitfall 5: Materialized path without re path on move handling
The tell: the application moves a category from one parent to another. The code updates the parent id correctly but does not update the path column on the node or any of its descendants. The parent id says the node is under "Electronics" but the path says it's still under "Clothing". Subtree queries using the path now return wrong results silently.
Fix: moves must be an atomic operation that updates both parent id and every descendant's path in a single transaction. This is non negotiable, partial path updates are silent corruptions. Encapsulate the move logic in a single service method or stored procedure that handles the re path in one operation. Consider whether the complexity of maintaining this atomicity is worth the materialized path benefits versus the simpler write semantics of a closure table.

Pitfall 6: Modeling a bad entity split as a hard relationship
The tell: you have a vehicles table and an electric vehicles table and the relationship between them is causing all the polymorphism pain you're now trying to solve. But the core issue is not the relationship, it's that "vehicle" and "electric vehicle" are not two distinct entities; they are the same entity with different attribute sets. The polymorphism pain is a symptom of a wrongly split entity.
Fix: before reaching for any of the polymorphic techniques, ask whether the polymorphism is real or artificial. Real polymorphism: a comment that targets different independent entity types with no shared identity. Artificial polymorphism: a product and a digital product that are really just one entity with optional fields. If the relationship is artificial, collapse the split and model it as relational inheritance instead of a polymorphic association. The choice of STI vs CTI vs concrete table is then a style and performance decision rather than a structural one.

Terms used.
Polymorphic association, a relationship where a row can reference one of several different entity types, rather than a single fixed target table.
Exclusive arc, a polymorphic technique using multiple nullable typed foreign keys with a constraint enforcing that exactly one is set. Preserves database level referential integrity at the cost of column sprawl.
Referential integrity, the guarantee that every foreign key points to a row that actually exists; the database's promise that referenced data is real.
Foreign key, a column that references a primary key in another table, enforcing that the referenced row exists.
Single table inheritance (STI), storing all subtypes in one wide table with a type discriminator column; fast cross type reads, weak per subtype constraints, prone to null column sprawl.
Class table inheritance (CTI), a base table joined to per subtype tables via a shared primary key; clean structure and enforced subtype constraints, at the cost of joins for full subtype reads.
Concrete table inheritance, a fully independent table per concrete subtype with no shared base table; no joins within a type, but cross type queries require UNIONs and shared structural columns are duplicated.
Adjacency list, a tree encoded by having each node store its parent's ID; simple writes, but subtree reads require recursive traversal.
Materialized path, a tree where each node stores the string path from root to itself; fast prefix based subtree reads, but moves require bulk updating all descendant paths.
Nested set, a tree encoding where each node has left and right bound values that define its subtree membership; fast subtree and ancestry reads as range queries, but insert and move operations require renumbering large portions of the table.
Closure table, a separate table storing all ancestor descendant pairs; enables fast, join based subtree and ancestry queries with clean set based move operations, at the cost of extra storage and insert complexity.
Workload, the aggregate of access patterns and their relative frequencies; the primary signal for choosing between data structure options.
Access pattern, the specific query or mutation a feature issues against the schema; the unit of workload.
Entity, a distinct thing in the domain that you store data about; becomes a table or document in the schema.
Relationship, a modeled connection between entities, characterized by its cardinality and optionally enforced by a foreign key or check constraint.

Going deeper.

Read: The original description of the nested set model and the closure table pattern appear in Joe Celko's work on trees and hierarchies in SQL, the core ideas are qualitative and worth reading for the mental model even if the specific SQL has evolved. Martin Fowler's Patterns of Enterprise Application Architecture covers single table, class table, and concrete table inheritance as named patterns (he calls them Table Per Hierarchy, Table Per Class, and Table Per Concrete Class).

Practice: Take a domain you know well that has a natural hierarchy, a file system, an org chart, a product category tree. Model it with all four techniques. Write the queries for the three dominant operations against each. Measure on real data if you can, or reason through the query plan for each. You will develop intuition for which technique's costs are real and which are theoretical on your actual data sizes.

Practice: Find an existing system that uses the generic type+id polymorphic pattern (Rails applications often do). Trace every place that must enforce integrity, the existence check on write, the cascade on delete, the handling of stale references in read paths. Map the obligations that the database doesn't enforce. This exercise builds respect for the maintenance cost of the approach.

Bridge to Rung 8: Everything in this lesson has assumed single writer, single system correctness, the database is one thing and you're asking it to enforce your model's rules. Rung 8 breaks that assumption. When you have concurrent writers, even a perfectly modeled schema can produce incorrect data if two transactions each read the same state and write based on what they saw. The polymorphic patterns here have a subtler concurrency problem: the generic type+id pattern loses not just referential integrity but also the database's ability to provide row level locking against the referenced entity. Rung 8 will give you the vocabulary, dirty reads, non repeatable reads, write skew, isolation levels, to reason about what happens when the single writer assumption breaks, and how to choose the right isolation level for operations that touch the kinds of models you just learned to design.


Part 12. Isolation And Anomalies.

L08, Transactions, Isolation Levels, and the Anomalies.
Isolation is a dial, not a switch: most engineers set it once at the ORM default and never look at it again, then spend days debugging data corruption that no test ever caught.

Tier: Advanced Lesson handle: Four two transaction timelines (dirty read, non repeatable read, phantom read, write skew) each annotated with the lowest isolation level that prevents it, plus one real operation with a chosen isolation level and a justified concurrency vs correctness trade.

Intuition.

Imagine you manage a parking garage. You need to count how many spaces are occupied.

One way: walk through the garage with your eyes open. Cars are moving the whole time you count. A car you saw in space 14 might have pulled out before you reach the exit. A car you haven't counted yet might park in space 7 while you're in the back row. By the time you announce "42 cars," the actual number has changed twice. You didn't lie, you just counted a moving target.

Another way: take a photograph of the garage first, then count from the photo. Cars still move during your count, but you're working from a frozen image. Your number is consistent with a single moment in time, even if that moment is already a few seconds in the past. The photograph is your snapshot.

A third way: lock the garage entrance and exit before you start counting. No cars move at all until you're done. Your count is perfectly accurate. Your customers are furious.

Those three approaches map exactly to the three broad strategies a database uses for isolation:
Eyes open counting is read committed, you see only committed data, but it can change between your reads.
Photograph counting is snapshot isolation, every read in your transaction sees the state of the database as it was when your transaction started.
Locking the garage is serializable, transactions appear to run one at a time, at the cost of blocking.

The level you pick is not a global truth about how careful you are. It is a per operation trade between how much concurrency you want to permit and which anomalies you're willing to risk. The garage owner counting revenue at end of day can afford to lock for two minutes. The dashboard widget updating every five seconds cannot.

This lesson constructs every major anomaly as a concrete two transaction interleaving, not just a name to memorize, but a sequence of events you can watch happen. Then it maps each to the minimum level that stops it, explains how real engines (which use MVCC rather than the textbook locking model) diverge from the standard, and gives you a workflow for choosing a level deliberately rather than by default.

What's actually happening.

ACID and the letter everyone forgets.

Transactions give you ACID: Atomicity (all steps commit or all roll back), Consistency (the schema's rules hold before and after), Isolation (concurrent transactions don't corrupt each other), Durability (committed data survives a crash).

Atomicity and durability are binary, a transaction either commits completely or it doesn't; the WAL either flushes to disk or the engine refuses to say it's durable. Engineers trust these without much thought.

Consistency, in the ACID sense, means the database level constraints hold. The engine enforces that. Also not a tunable.

Isolation is the one you dial. Full isolation, serializable, means concurrent transactions produce results identical to some sequential ordering of the same transactions. Every weaker level is a deliberate relaxation of that guarantee, trading correctness headroom for throughput. The SQL standard defines four named levels; real engines implement those names with MVCC in ways that give you more than the standard promises and, in one critical case, less.

The four anomalies as concrete interleavings.

Think of a timeline as two columns, T1 on the left and T2 on the right, with time flowing downward. Each row is one statement from one transaction. This notation makes the anomaly visible as a pattern of interleaving.

Anomaly 1: Dirty Read.

T1 modifies a row but has not committed. T2 reads that row and sees T1's uncommitted value. T1 then rolls back.

T2 read data that never officially existed. If T2 sent an email saying "your balance is $0," that email is wrong and can't be unsent.

Minimum level that prevents it: READ COMMITTED. At this level the database only returns rows from committed versions. T2 can't see T1's write until T1 commits.

Anomaly 2: Non Repeatable Read.

T2 reads a row. T1 updates and commits that row. T2 reads the same row again and gets a different value.

T2 is in the middle of a business calculation. It used 100 for the first part and 120 for the second part. The two halves of its calculation are based on inconsistent snapshots of the same row.

Minimum level that prevents it: REPEATABLE READ. At this level T2's re read of row 42 returns the same value it saw the first time, even though T1 has since committed a change.

Anomaly 3: Phantom Read.

T2 runs a query with a WHERE clause and gets a result set. T1 inserts (or deletes) a row that satisfies that clause and commits. T2 runs the same WHERE clause again and gets a different set of rows.

The "phantom" is a row that didn't exist in the first scan and appeared in the second. T2 might be enforcing a business rule like "no customer may have more than five pending orders." If it checked the count, found three, decided insertion was safe, and then a phantom appeared, its check was against stale data.

Minimum level that prevents it: SERIALIZABLE (in the standard definition). REPEATABLE READ in the SQL standard prevents row level re reads from changing but does not prevent phantoms, because phantoms are about the WHERE range set, not individual row versions.

Anomaly 4: Write Skew.

This is the hardest one, and the one most engineers have never named. Two transactions each read shared state, each observe that some invariant holds, each make a write that is locally safe, and together they violate the invariant.

The canonical example: a hospital requires that at least one doctor be on call at any moment. T1 and T2 are two doctors clocking out.

Neither transaction did anything wrong in isolation. Both read a valid count. Both wrote to a different row than the other. Neither transaction conflicted with the other's write. And yet together they broke the rule.

Write skew: each transaction's write is safe by itself, the violation only exists in the combination.

Write skew is not prevented by REPEATABLE READ, not even by snapshot isolation. It requires SERIALIZABLE (which detects the anti dependency between the two transactions' reads and writes) or an explicit locking strategy such as or.

Minimum level that prevents it: SERIALIZABLE (or an explicit lock on the rows read, more on that shortly).

The four standard levels, summarized.

READ UNCOMMITTED exists as a named level mostly for completeness. Practically no production code uses it intentionally. It is the garage with the door propped open, useful only if you need the absolute cheapest possible read and don't care if the number is fabricated.

READ COMMITTED is the default in PostgreSQL, Oracle, and SQL Server. Most applications tolerate non repeatable reads and phantoms because most transactions are short and single statement. For a single SELECT or a simple INSERT, there is no second read for a non repeatable read to affect.

REPEATABLE READ is the default in MySQL/InnoDB (which implements it via MVCC). As you will see in a moment, MySQL's implementation goes further than the standard requires, also preventing phantoms in many cases. But write skew remains possible.

SERIALIZABLE is the strictest level and the one that matches the mathematical ideal of sequential execution. It is not free, engines must detect or prevent conflicting access patterns, which produces either more locking or more aborted transactions that must be retried.

Real engines diverge from the standard: MVCC and snapshot isolation.

The SQL standard was written with pessimistic locking in mind. Acquire a shared lock for reads, an exclusive lock for writes; hold them appropriately. This model is clean for reasoning but creates reader writer contention: a transaction reading rows blocks any transaction trying to write them, and vice versa.

Modern engines, PostgreSQL, MySQL/InnoDB, Oracle, SQL Server in snapshot mode, use multi version concurrency control (MVCC). Instead of blocking readers, the engine keeps multiple versions of each row. When a writer updates row 42, it does not overwrite the old version; it writes a new version and marks when it became current. Readers look up the version current as of their snapshot timestamp and see that version, regardless of what writers are doing right now.

This gives the crucial property: readers never block writers, and writers never block readers. Contention happens only when two writers try to change the same row.

MVCC naturally implements something stronger than READ COMMITTED: each statement sees the state as of when that statement started (statement level snapshot) or as of when the transaction started (transaction level snapshot). The transaction level snapshot is snapshot isolation.

Snapshot isolation prevents dirty reads (you can't see uncommitted versions), non repeatable reads (your snapshot doesn't change mid transaction), and phantoms (the set of rows matching your WHERE clause doesn't change, because no new committed rows enter your snapshot). By the letter of the SQL standard, snapshot isolation behaves like SERIALIZABLE for those three anomalies.

But snapshot isolation still permits write skew. Both doctors' transactions see the same initial snapshot. Both reads are consistent. The writes go to different rows, so there is no direct write write conflict the engine can detect. The anomaly slips through because snapshot isolation only checks: "did we write to the same row?" It does not check: "did we read data that another transaction changed?"

This produces a naming hazard. PostgreSQL's REPEATABLE READ level is implemented as snapshot isolation. It is stronger than the standard's REPEATABLE READ (which permits phantoms) but weaker than SERIALIZABLE (which prevents write skew). The name "repeatable read" does not tell you whether write skew is possible, you have to know whether your engine uses locking or MVCC to implement that level.

Serializable Snapshot Isolation (SSI), which PostgreSQL has used for its SERIALIZABLE level since version 9.1, addresses this by tracking read write dependencies between concurrent transactions. When it detects a dangerous anti dependency cycle, the pattern that produces write skew, it aborts one transaction with a serialization failure. This means SERIALIZABLE under SSI is not implemented by blocking: it is implemented by optimistic detection and abort. The cost is not lock contention; it is retry logic when aborts happen.

Long transactions and vacuum. Because MVCC keeps old row versions around for any active snapshot, a long running transaction holds back the cleanup of old versions. In PostgreSQL, the vacuum process cannot reclaim row versions older than the oldest active transaction's snapshot. A transaction that sits open for hours while the system is under write load can cause table bloat and index bloat, eventually degrading read performance across the whole table. This is a real operational hazard independent of isolation correctness: even a read only transaction, if left open, will hold back vacuum.

When a constraint or lock beats raising the level.

A common reflex when you discover a write skew: raise the level to SERIALIZABLE. This works, but it is a blunt instrument. Serializable protection applies to the entire transaction, increasing the chance of abort and retry for every operation in that transaction, not just the one that needed protection.

Two sharper tools:

Explicit locks. If you know your invariant depends on reading a specific set of rows before writing, lock those rows at read time with (exclusive lock) or (shared lock). T1's would block T2's read of the same rows, serializing the two doctors' reads and preventing the skew. The lock is acquired exactly where you need it, not globally.

Uniqueness constraints. Many write skew patterns reduce to a race for a unique slot. If the invariant is "only one user may hold the 'admin' role at a time," a uniqueness constraint on (role='admin', active=true) is sharper than serializable isolation. The constraint is enforced by the engine at every write, in every transaction, at every isolation level, without needing to think about what level is active. Constraints are permanently enforced. Isolation is per transaction.

The hierarchy of tools, from sharpest to broadest:
A schema constraint (unique, check, foreign key), enforced everywhere, at any level.
An explicit lock  on the specific rows the invariant depends on.
SERIALIZABLE isolation for the transaction, catches any anti dependency pattern but requires retry logic.
Re architecting so the invariant is checked and enforced by a single serialized writer (a queue, a serialized application lock), removes the concurrency problem rather than managing it.

Choose the sharpest tool that fits the invariant.

The workflow (copy this).

Use this sequence every time you assign an isolation level to an operation.

Step 1: Name the invariant.
What business rule must hold after this transaction commits? Write it as a sentence: "No customer may have more than one active subscription." "The sum of account balances must not go negative." "At least one administrator must remain active." If you cannot state the invariant, you cannot reason about isolation.

Step 2: Identify the reads that protect the invariant.
Which SELECTs does this transaction issue that feed into the decision to write? These reads are the ones an anomaly can corrupt.

Step 3: Classify the threat.
If the transaction reads a value and another transaction could change that value mid flight, you're exposed to a non repeatable read.
If the transaction uses a WHERE range count or existence check and another transaction could insert or delete rows in that range, you're exposed to a phantom.
If two concurrent copies of this transaction each read a shared count and each write to different rows, you're exposed to write skew.
If none of the above, READ COMMITTED is probably fine.

Step 4: Choose the minimum sufficient response.
Non repeatable read on a fixed row: REPEATABLE READ, or explicit re check after any update.
Phantom into a WHERE range: SERIALIZABLE, or restructure the invariant as a unique constraint.
Write skew on a shared invariant: SERIALIZABLE, or on the rows the invariant depends on.
Dirty read: READ COMMITTED (or check whether you can restructure to avoid the read of uncommitted data entirely).

Step 5: State the contention cost.
How many concurrent transactions run this path? Under SERIALIZABLE or with row locks, what is the expected serialization failure rate or lock wait time? Is the invariant worth that cost, or can a constraint or architectural change absorb the problem more cheaply?

Step 6: Write it down.
Comment the transaction in code: what invariant it protects, what anomaly you identified, what level you chose, and why. Future readers should not have to reconstruct this.

Produce the artifact.

Part 1: The four annotated timelines.

Use this template for each anomaly. Fill in the blank cells for your own domain; the ones below are generic examples you can copy directly.

Part 2: One operation decision.

Use this block for a real operation in your system. Fill each field.

Example filled in:

Pitfalls.

Pitfall 1: Assuming REPEATABLE READ stops write skew.
The tell: Two concurrent transactions each pass a "safe to proceed" check and together violate a shared invariant, even though both were run at REPEATABLE READ or snapshot isolation. You discover it in production because tests run transactions sequentially.
Fix: Recognize that write skew involves two transactions reading a shared invariant and writing to different rows. REPEATABLE READ (and snapshot isolation) do not detect this pattern. Use SERIALIZABLE or on the rows whose aggregate state defines the invariant.

Pitfall 2: Defaulting every transaction to SERIALIZABLE and eating contention.
The tell: Database CPU is reasonable but throughput tanks under concurrent load, or you see a steady trickle of serialization failure errors that nobody is handling.
Fix: Audit each transaction against the workflow above. Most read heavy or single statement operations need only READ COMMITTED. Reserve SERIALIZABLE for operations that genuinely have write skew risk. Also ensure that every code path that runs under SERIALIZABLE has retry logic for serialization failures, if it doesn't, those errors surface as user visible 500s.

Pitfall 3: Using a higher isolation level where a uniqueness constraint would do.
The tell: A SERIALIZABLE transaction is protecting a "no duplicate email" or "only one active subscription" rule that could be expressed as a UNIQUE constraint on the table.
Fix: Add the constraint. The database enforces it at every isolation level, at every entry point, forever. The constraint is cheaper, simpler, and more robust than relying on the transaction code to check for duplicates before inserting.

Pitfall 4: Ignoring serialization failure retries.
The tell: You run at SERIALIZABLE (especially with SSI), your code does not catch the serialization failure error code, and the failure surfaces as a generic application error. Or worse, the failure is silently ignored and the transaction's intended effect is simply lost.
Fix: Serializable under SSI is optimistic, it commits quickly but may abort at commit time. Any code path that uses SERIALIZABLE must wrap the transaction in a retry loop: catch the serialization failure error, back off briefly, and re run the entire transaction. This is not optional.

Pitfall 5: Holding a transaction open across a network call.
The tell: A transaction begins, fetches some data, makes an HTTP request to a third party service (payment processor, geolocation API, inventory service), and only commits after the response returns. Round trip latency is hundreds of milliseconds; the transaction holds row level locks or a snapshot the whole time.
Fix: Do the network call outside the transaction. Fetch the data, close the transaction, make the network call, then open a new transaction to write the result. If the network call fails, you haven't held locks. If you need the data to be consistent with the write, re read it inside the write transaction with a quick check.

Pitfall 6: Assuming all engines mean the same thing by a level name.
The tell: Code migrates from MySQL to PostgreSQL (or vice versa) and anomalies appear that the old engine didn't show, or anomalies disappear that the old engine did show. Both engines nominally ran at REPEATABLE READ.
Fix: MySQL's REPEATABLE READ uses MVCC and also prevents many phantoms due to gap locking in InnoDB, beyond the SQL standard's definition. PostgreSQL's REPEATABLE READ is snapshot isolation, which prevents phantoms as a side effect but does not prevent write skew. Oracle's SERIALIZABLE is snapshot isolation and does not prevent all write skew patterns. When changing engines, re audit critical transactions against that engine's documented semantics, not the SQL standard's definition of the level name.

Terms used.
Transaction, a group of operations that commit or roll back as a unit, providing ACID guarantees.
ACID, atomicity, consistency, isolation, durability; the guarantees a transactional database provides.
Isolation level, the setting controlling how much concurrent transactions' changes are visible mid flight.
Dirty read, reading another transaction's uncommitted data that may later roll back.
Non repeatable read, re reading the same row and getting a different value because another transaction committed an update between reads.
Phantom read, re running the same WHERE clause and getting a different set of rows because a concurrent transaction committed an insert or delete that matches the clause.
Write skew, two transactions each reading shared state and writing safely in isolation, but together violating a shared invariant.
READ UNCOMMITTED, the loosest isolation level, permitting dirty reads.
READ COMMITTED, forbids dirty reads but allows non repeatable and phantom reads.
REPEATABLE READ, forbids non repeatable reads; behavior on phantoms and write skew varies by engine.
SERIALIZABLE, the strictest level, behaving as if transactions ran one at a time; prevents all four anomalies.
MVCC, multi version concurrency control; keeps row versions so readers see a consistent snapshot without blocking writers.
Snapshot isolation, an MVCC based level giving each transaction a consistent snapshot at transaction start; prevents dirty reads, non repeatable reads, and phantoms, but not write skew.
Vacuum, the cleanup of obsolete row versions; held back by long running transactions, causing table bloat.
Explicit lock, a deliberately acquired lock on rows or tables  to serialize access where isolation level alone is insufficient.
Uniqueness constraint, a schema rule preventing duplicate values; often a sharper tool than raising the isolation level.
Optimistic concurrency, detecting conflicting writes at commit time rather than locking up front; SSI is an example at the isolation level.

Going deeper.

Read:
The PostgreSQL documentation chapter on transaction isolation is unusually precise about what each level actually prevents and how SSI works. Read it even if you don't use PostgreSQL, it distinguishes the SQL standard definition from the MVCC implementation clearly.
"A Critique of ANSI SQL Isolation Levels" (Berenson et al., 1995), the paper that named snapshot isolation and write skew and showed the SQL standard's definitions were incomplete. It is dense but rewards close reading of the anomaly definitions.
Peter Bailis's work on "Highly Available Transactions" explains which anomalies are avoidable without coordination across replicas and which are not, which is the bridge to distributed consistency.

Practice:
Take a feature you own that writes to two or more tables in one transaction. Work through the artifact template: name the invariant, find the anomaly threat, choose the level. If the level is already set by your ORM, verify it is deliberate.
Deliberately construct each of the four anomalies in a local database session by opening two psql connections and interleaving statements by hand. Seeing the dirty read appear on screen makes it concrete in a way that no diagram can.
Find one place in your codebase where a SELECT inside a transaction feeds a business decision and no explicit lock or constraint protects the invariant. Classify the threat and propose the fix.

Bridge to Rung 9: You now understand correctness within a single transaction on a single database. Rung 9 takes this schema into production and asks: how do you change it while the system is live? Expand contract migration, the pattern of adding new columns before removing old ones, running both shapes in parallel, and cutting over behind a feature flag, is the live migration analog of choosing the right isolation level: the goal is to maintain invariants across time rather than across concurrent transactions. The habits you built here, naming what must stay consistent, choosing the minimum disruption that preserves it, carry directly into migration design.


Part 13. Expand Contract Migration.

L09, Zero Downtime Migration of a Live Model.
A migration is not a cutover, it's a sequence of small reversible moves you could run at 3am without waking anyone up.

Tier: Expert Lesson handle: A full expand contract runbook for a real schema change, every step in order (expand, dual write, batched backfill, shadow read verification, flagged cutover, contract) with the explicit rollback written beside each step, and any destructive lock DDL called out with the avoidance strategy.

Intuition.

Picture a bridge over a river that carries ten thousand cars a day. You need to replace the deck, the concrete is cracking, the geometry is wrong, the lanes are too narrow. You cannot close the bridge. Traffic never stops.

The naive plan is to jackhammer the deck at midnight, pour new concrete, and open it again at 6 AM. Everyone has seen how that ends: the pour takes longer than expected, the cure takes longer still, one lane never reopens, and the morning commute becomes a monument to optimism.

The engineering answer is entirely different. You build the new deck beside the old one, cantilevered out from the same piers. You open the new lanes to a trickle of traffic first, monitoring, comparing, catching cracks. Only once the new deck has proven itself under real load do you reroute all traffic onto it. The old deck, now carrying nothing, gets demolished at your leisure. At no point is the river uncrossable. At no point is the city held hostage to a single pour.

Expand contract migration is that engineering answer, applied to a live database. The old schema is the crumbling deck. The new schema is the one you are building beside it. The traffic is your production writes. You never block them, never reroute them all at once, and you demolish the old shape only after the new shape has been carrying every car without complaint.

What makes this feel hard is that it forces you to think about time differently. A migration is not a moment, it is a duration, measured in deployments and monitored in dashboards. Every step must be designed to be in production simultaneously with the previous step. The system must be correct with the old code, with a mix of old and new code, and with only new code. That constraint is the lens through which every design decision in this lesson flows.

What's actually happening.

The expand contract pattern in one sentence.

Expand contract (also called parallel change) means: first add the new shape to the schema without removing anything, then run both shapes in parallel long enough to prove the new one, then remove the old shape. The old path stays authoritative until the new path is verified. Abort at any point before the final contract step and you are back to baseline with no data loss.

Why "additive until the last step" is the entire game.

Every database migration that has ever eaten a production system violated one rule: it was destructive before it was proven. A column rename that drops the old column. An index creation that takes a table lock. A NOT NULL constraint added to a column that application code has not yet learned to populate. Each of these is a one way door opened before anyone checked what was on the other side.

Expand contract closes every door from the inside. Expanding the schema, adding a column, adding a table, adding an index, is almost always online and safe. The new column is NULL or defaulted, so existing rows are unaffected and existing queries that do not name it are unaffected. Existing write paths ignore it. The new shape exists and is harmless until you tell the application to use it. Contraction, dropping the old column, is the only destructive step, and it happens last, after you have proven beyond doubt that nothing reads or writes the old shape.

The six moves.

Move 1: Expand. Add the new shape. This means adding a new column, a new table, or a new index, whatever the migration requires. You do not rename anything. You do not remove anything. You do not add constraints that would reject currently valid data (a NOT NULL without a default is a trap here, because existing rows have NULL and any deploy that touches those rows will fail the constraint). If a NOT NULL is eventually required, add the column as nullable now, backfill it, then add the constraint only after every row has a value.

Rollback for Expand: drop what you added. Because nothing reads or writes the new shape yet, this has zero application impact.

Move 2: Dual write. Update the application to write to both the old shape and the new shape on every write path. The old shape remains authoritative, reads still come from it. The new shape is being populated going forward. This deploy is the first one where the new column or table starts receiving data. The dual write must be exhaustive: every code path that mutates the entity must write both. A single missed path is a silent gap in the new shape that will cause a mismatch in the shadow read step.

Rollback for Dual write: deploy the prior version of the application, which writes only to the old shape. The new shape may have stale or partial data, but nothing reads from it yet, so nothing breaks.

Move 3: Backfill. The dual write covers all writes from this point forward. But every row written before the dual write deploy is missing from the new shape. The backfill populates those rows. The backfill must run in small, throttled batches, never a single UPDATE across the whole table. A full table UPDATE takes a long running exclusive lock or at minimum floods the WAL and saturates replication. Batching by primary key range (or by a cursor), with a sleep between batches, keeps lock duration minimal and gives the database headroom to serve production queries between iterations. Target batch sizes that complete in well under a second. Monitor replication lag and CPU during the backfill; if either spikes, widen the sleep interval.

Rollback for Backfill: stop the backfill job. The new shape has partial data, but the old shape remains authoritative and nothing reads from the new shape yet.

Move 4: Shadow read. Now that every row exists in both shapes (old rows from the backfill, new rows from dual write), you read from the new shape and compare the result to the authoritative result from the old shape. Shadow reads run in production on real traffic, but they run silently, the old path's result is what the caller receives. The new path's result is compared and any mismatch is logged. Shadow reads answer the question: is the new shape semantically equivalent to the old shape under real production load? This is where you catch the backfill bug that missed a timezone conversion, the dual write path that forgot to handle a soft deleted record, or the calculation that rounds differently in the new column type.

Shadow reads should run as a configurable percentage of traffic. Start at 1% and ramp to 100% as mismatch rate drops to zero and holds there for a meaningful window.

Rollback for Shadow read: remove or disable the shadow read code path. Nothing has changed for callers.

Move 5: Flagged cutover. Once the mismatch rate has been zero for long enough that you trust the new shape, you flip a feature flag to make the new shape authoritative, reads now come from it. This is a runtime switch, not a deploy. If anything goes wrong, a latency spike, a logic error that shadow reads missed, a monitoring alert, the rollback is flipping the flag back. No deploy, no migration, no data loss. The old shape is still being written to by the dual write and still contains correct data.

Rollback for Flagged cutover: flip the flag back. Reads return to the old shape instantly.

Move 6: Contract. Once the new shape has been authoritative for long enough, a full traffic cycle, a week of peak load, whatever your risk tolerance requires, you remove the old shape. This means stopping the dual write to the old column or table, then dropping the old column or table. Dropping a column is typically fast but does produce a schema change. Dropping an index is usually online. Dropping a table is fast. All of this happens after you have confirmed, by searching the codebase, by examining query logs, by checking that no application code references the old column name, that nothing reads or writes the old shape.

Rollback for Contract: there is none, or rather the rollback becomes a new expand step. This is why contraction should never be rushed.

Every arrow forward is additive; every step through Flagged cutover has a cheap way back to baseline, only Contract does not.

Why the old path stays authoritative until the new path is proven.

The asymmetry is intentional. The old path has weeks or months of production validation behind it. The new path has your unit tests and your backfill script. The moment you make the new path authoritative, any latent bug becomes a production incident. Keeping the old path authoritative until shadow reads pass means a bug in the new path costs you a log entry, not a customer facing error.

Engine specific lock behavior.

This is where many teams underestimate the work. Not all DDL is created equal. Adding a nullable column in PostgreSQL 11 and later is a metadata only operation, it does not rewrite the table and does not take a long duration lock. Adding a NOT NULL column without a default still rewrites the table in older versions. Creating an index with CONCURRENTLY avoids a full table lock but takes longer and requires a transaction free environment for the final phase. In MySQL, an ALTER TABLE that changes a column type may be an in place online operation or may copy the entire table depending on the engine version and the specific change, the documentation is the only reliable source for a given version.

The critical discipline is: before running any DDL on a table with production traffic, look up explicitly whether that operation takes a destructive lock in your specific engine version. If it does, you have options. You can create a shadow table with the new shape, copy data in batches, swap with a rename, and drop the old, a technique popularized by tools like gh ost and pt online schema change. You can split the change into sub changes that are each individually safe. You can schedule the risky DDL during the lowest traffic window of the week while keeping the application able to serve requests if the operation takes longer than expected.

The rule is: never run DDL that takes a destructive lock during peak traffic, and never run it at all without knowing in advance exactly what lock it takes and for how long.

The runbook mindset.

A runbook is not documentation you write after a migration succeeds. It is the plan you write before you start, and its most important column is the one labeled "rollback." For every step in the migration sequence, you write the rollback action beside it, you verify that the rollback action is actually executable, and you estimate how long it would take. If a step has no fast rollback, you do not take that step until you are certain.

The runbook is also the artifact that makes 3 AM safe. The on call engineer executing step 4 of 6 at 3 AM should not be reasoning about semantics. They should be reading instructions and executing them. Every ambiguity in the runbook is a decision being deferred to the worst possible moment.

The workflow (copy this).
Name the change precisely. Write one sentence: what column, table, or constraint is changing, and what it is changing to. "Rename users.phone (varchar) to users.phone e164 (varchar) with values normalized to E.164 format."
Identify every write path. Search the codebase for every location that writes to the affected entity. List them. This list is the scope of your dual write work.
Identify every read path. Search for every location that reads the affected column or table. This list is the scope of your cutover work and your shadow read coverage.
Draft the six steps with rollbacks. Fill in the runbook template (see artifact below) for your specific change.
Flag every step that involves DDL. For each DDL operation, look up whether it takes a destructive lock in your engine version. Mark it. Write the avoidance strategy (CONCURRENTLY, shadow table copy, schedule for low traffic, etc.).
Deploy Expand. Run the DDL. Verify the new column or table exists. Verify no application errors. Keep for at least one full traffic cycle before proceeding.
Deploy Dual write. Ship the application change. Verify writes appear in both shapes in production. Spot check a sample of new rows. Keep for at least one full traffic cycle.
Run Backfill. Execute the batched backfill job. Monitor replication lag and database CPU throughout. Verify completion: row count in new shape should match expected count.
Deploy Shadow read. Enable shadow reads at 1%. Watch the mismatch log. Ramp to 10%, 50%, 100% as mismatches resolve. When mismatch rate holds at zero across a full traffic cycle, proceed.
Flip the cutover flag. Watch error rates, latency, and any business logic monitors for five to fifteen minutes. If anything unusual appears, flip the flag back immediately.
Hold and observe. Keep the dual write and the old shape intact for a full traffic cycle (minimum one week recommended for any high traffic table). This is your free rollback window.
Deploy Contract. Remove the dual write. Deploy. Confirm no references to the old shape in query logs. Run the DDL to drop the old column or table.

Produce the artifact.

Pitfalls.

Pitfall 1: Big bang cutover with no parallel path, "The Fast Flip."
The tell: the migration plan has exactly one step, labeled "rename the column in a transaction." The old shape disappears the instant the new shape appears. Any bug in the new shape, any application server still running the old code, any job that ran during the deploy window, all of them encounter a schema that no longer matches their expectations. The incident begins immediately and the rollback requires another risky DDL operation under pressure.
Fix: expand first, always. The new shape must exist and be populated before the old shape is touched. There is no scenario where skipping the parallel period is worth it on a high traffic table.

Pitfall 2: Unthrottled backfill, "The Well Poisoner."
The tell: the backfill is a single UPDATE statement run directly from a migration script. It completes in eight minutes, during which replication lag climbs to ninety seconds, query latency doubles, and the on call pager fires for three unrelated looking alerts. The backfill "worked" but it saturated the write path for the duration.
Fix: batch by primary key range with an explicit sleep between batches. Monitor replication lag in real time. Have a kill switch (a flag or a process you can SIGTERM) that stops the job immediately if metrics worsen. Size batches so each one completes in well under a second.

Pitfall 3: Skipping shadow reads, "Trusting the Test Suite."
The tell: the dual write and backfill completed cleanly in staging. The shadow read step is skipped because "the unit tests cover this." Cutover flips, and within minutes errors surface for a class of rows that the staging data never included, a legacy format, a NULL in an unexpected position, a timezone edge case that only exists in old production records.
Fix: shadow reads exist precisely because staging never fully represents production data. Run them. Even a 1% sample across a full traffic cycle covers millions of rows. Mismatch rate dropping to zero and holding is the only signal that the new path is semantically equivalent under real conditions.

Pitfall 4: Contracting before all readers are migrated, "The Early Demolition."
The tell: the new shape has been authoritative for three days, the team is eager to clean up, and the old column is dropped. A background job that runs weekly, a billing reconciliation, a data export, was not in the read path inventory. It runs the next morning and throws column not found errors on a table it has accessed for two years.
Fix: the read path inventory must be exhaustive. Beyond the codebase search, watch query logs for the old column name for a full representative cycle, which means at least a week for anything that might run weekly. Only after zero hits in query logs across that window is it safe to contract.

Pitfall 5: Destructive DDL on a hot table at peak, "The Lock That Ate Production."
The tell: it is Tuesday at 2 PM. Someone runs ALTER TABLE orders ADD COLUMN legacy flag boolean NOT NULL DEFAULT false. On this engine version, this operation rewrites the table. The table has forty million rows. The rewrite takes eleven minutes. Every query that touches the orders table queues behind the lock. The queue depth grows faster than it drains. The site times out.
Fix: before any DDL on a large table, look up exactly what lock it takes and whether an online/concurrent variant exists for your engine and version. If it takes a table rewrite, schedule it at the lowest traffic window of the week. If even that is unacceptable, use a shadow table copy tool that performs the migration as a series of batched inserts with no long duration lock.

Pitfall 6: No rollback step in the runbook, "The One Way Door."
The tell: the runbook lists six steps. None of them has a rollback action. The runbook is really just a to do list. When something goes wrong in step four, the team spends twenty minutes arguing about what can be safely undone and in what order, while production traffic takes the hit.
Fix: rollback is not optional documentation. Write it before you start. Verify it is actually executable. The question "what do I do if this step fails?" must have a crisp, tested answer. If a step has no fast rollback, that is a design flaw in the migration plan, not a documentation gap.

Pitfall 7: Forgetting a write path, "The Invisible Updater."
The tell: the dual write covers the main API. Shadow reads look perfect at 100%. Cutover completes without incident. Two weeks later, a data quality report shows a class of rows where the new column is stale. Investigation reveals a background worker, a webhook processor, a third party sync job, an admin script, that writes directly to the table and was not in the original write path inventory.
Fix: the write path inventory requires active discovery, not just a code search. Check: API handlers, background jobs, migration scripts, admin tools, ETL pipelines, database triggers (which may write to related tables), and any external systems with direct database access. Run the dual write in shadow mode first (log what would be written to the new shape) and compare to the actual write volume on the old shape. A discrepancy in write counts reveals missed paths before cutover.

Terms used.
Zero downtime migration, changing a live schema without taking the system offline, by sequencing additive changes so the old and new shapes coexist at every intermediate step.
Expand contract, a migration pattern that adds the new shape first (expand), runs both shapes in parallel, then removes the old shape last (contract); also called parallel change. The old shape is never removed before the new shape is proven.
Parallel change, another name for the expand contract pattern, emphasizing that old and new paths run simultaneously for a period.
Dual write, writing to both the old shape and the new shape on every write path during a migration, so both remain current from the moment of dual write deploy forward. Every write path must be covered; a missed path creates a silent gap.
Backfill, populating the new shape with rows that existed before the dual write deploy. Must run in small, throttled batches to avoid saturating the database or holding long duration locks.
Shadow read, reading from the new path in production and comparing the result to the authoritative result from the old path, logging mismatches without affecting the caller. The primary verification mechanism before cutover.
Cutover, the moment the new shape becomes authoritative for reads, controlled by a feature flag. The flag makes cutover instant and rollback instant.
Feature flag, a runtime switch that controls whether the new or old path is authoritative, enabling cutover without a deploy and rollback without a migration.
Contract, the final step of expand contract: removing the old shape from the schema after all readers and writers have been migrated and the new shape has been authoritative long enough to be trusted.
Destructive lock, a schema change lock that blocks reads or writes on a table for the duration of the DDL operation. Must be identified before running on a live table and avoided or sequenced around.
Runbook, a step by step operational plan with the rollback action written beside each step, designed to be executed under pressure without requiring real time reasoning.
Additive change, a schema change that adds to the schema without removing or modifying existing structures; the only kind safe to run before the new shape is proven.
Replication lag, the delay between a write on the primary and its appearance on replicas; an unthrottled backfill can drive this high, making replicas stale and triggering alerts.
Online DDL, a DDL operation that avoids long duration exclusive locks by performing the table change incrementally while allowing concurrent reads and writes (e.g., CREATE INDEX CONCURRENTLY in PostgreSQL).
Table rewrite, a DDL operation that creates a new copy of the table with the desired schema and swaps it in; takes a long duration lock and is proportional to table size.

Going deeper.

Read:
The PostgreSQL documentation section on ALTER TABLE, specifically which operations are online versus table rewriting in your current major version. The behavior changed materially across major releases and the documentation is the only reliable source.
The documentation for gh ost (GitHub's online schema change tool for MySQL) explains the shadow table copy technique in production grade detail, even if you are not using MySQL, the pattern applies broadly.
"Evolutionary Database Design" by Martin Fowler and Pramod Sadalage is the original articulation of the parallel change pattern and remains the clearest account of why database migrations must be treated as a collaboration between schema and application code.

Practice:
Take any previous schema change you have run and reconstruct it as an expand contract runbook. For each step, write the rollback. Note which steps had no fast rollback, those are the places a real incident would have been painful.
Implement a shadow read framework in a test application: read from both paths, compare, and log mismatches. Run it against seeded data with a deliberate semantic difference (a rounding error, a missing case) and verify the mismatch log catches it.
Deliberately run an unthrottled UPDATE on a large test table and observe replication lag. Then run the same update in 500 row batches with a sleep and compare the lag profile. This makes the abstract concrete.

Bridge to Rung 10:
Everything in this lesson assumed the schema lives in a single database and the migration is a single service concern. Rung 10 removes that assumption. When the schema contract spans services, when Service A publishes events that Service B consumes, and both have their own data stores, the coordination problem becomes harder in every dimension. The expand contract principle still applies, but now the "dual write" period is measured in how long it takes every downstream consumer to migrate, and the "contract" step cannot happen until you know every consumer has caught up. Sagas, the transactional outbox, and event versioning are the tools that make cross service schema evolution safe. The runbook mindset, every step reversible, every step additive, carries forward unchanged.


Part 14. Sagas Outbox Contract.

Rung 10, Consistency Across Services, and the Schema as Lasting Contract.
The schema and its events are the most durable contract in the system: they outlive the framework, the language, the team, and the original authors' intentions, so write them like the law, not like a draft.

Tier: Master Lesson handle: An end to end consistency dossier for a multi service operation, the saga as ordered local transactions each with a compensation, an orchestration vs choreography choice with its partial failure states, an outbox design, a consumer idempotency scheme, a plain English eventual consistency contract, and a versioning rule for the schema and events.

Intuition.

Imagine a relay race at the Olympics. Four runners. One baton. The race rules say the baton must travel the whole distance, but here is the twist: there is no single runner who carries it end to end. Each runner owns exactly one leg of the track. When they finish their leg, they hand off. If they drop the baton, the relay is disqualified, but there is no magic button that rewinds the race to its starting state. The runners who already finished their legs do not un run them. What the team does instead is practice a recovery: they know exactly what each runner was supposed to accomplish, and they know the reverse action, stop, re group, hand back, for each leg in case the next leg cannot begin.

A multi service operation is this relay race. Each service is one runner. Each local database transaction is one leg. The "baton" is the business intent, "charge the customer, reserve the inventory, dispatch the shipment." No single ACID transaction spans all three legs, because the three databases are in three different services, possibly on three different continents. If the shipment dispatch fails after the charge has already committed and the inventory has already been reserved, the race is not automatically replayed from the start. You must run the compensating legs in reverse: un reserve the inventory, then refund the charge.

The second half of the analogy covers events. When runner two finishes her leg, she does not simply shout across the stadium to runner three, hoping he hears her. She physically hands the baton. In software, that physical handoff is the transactional outbox: the act of finishing the leg and signaling the next one is a single atomic move, so the baton cannot be lost between fingers.

And the relay rules themselves, the distances, the exchange zones, the baton spec, those are the schema and event contracts. The rules were written long before this year's team was assembled, and they will govern teams long after the current runners retire. You do not redefine "exchange zone" in the middle of a race because your current runner finds it inconvenient. You version the rules, you announce the change in advance, and you ensure the old format baton still fits the hand of any runner who hasn't yet upgraded.

What's Actually Happening.

One ACID transaction cannot span service boundaries.

The bedrock of correctness in a single service system is the database transaction. You gather your writes, issue a COMMIT, and the database guarantees atomicity (all or nothing), consistency (constraints hold), isolation (concurrent transactions don't corrupt each other), and durability (a committed write survives crashes). These guarantees hold because a single database owns all the data and controls the lock manager.

The moment you split data across services, Order Service owns orders, Inventory Service owns inventory, Payment Service owns accounts, no single database owns all three tables. A distributed protocol called two phase commit (2PC) can attempt to coordinate a global commit, but it requires all participants to lock their resources across a network round trip, meaning a single slow or unavailable participant blocks the entire transaction. In practice, at the scale and availability requirements of most production systems, 2PC is a liability, not a solution. It is the architectural equivalent of requiring all four relay runners to be touching the baton simultaneously before any of them can move.

The answer is not to resurrect distributed transactions. The answer is to accept that you cannot have global atomicity and design explicitly for the failures that follow.

The saga: a chain of local transactions with compensating actions.

A saga is a sequence of local transactions, each owned by one service, that together accomplish a business operation. If step N succeeds and step N+1 fails, the saga does not roll back automatically. Instead, it executes compensating actions for each step that already succeeded, in reverse order, to semantically undo their effects.

The word "semantically" is load bearing. A compensation is not a database rollback, the original transaction already committed. A compensation is a new transaction that business undoes the prior one. Refunding a payment is not the same as rolling back the payment row; it is a new refund row inserted with a negative amount. Un reserving inventory is not deleting the reservation record; it might be inserting a reservation cancelled record and incrementing the available count column. The past is immutable; compensations write new present tense facts that undo the business effect.

This means two things follow directly:

Compensations must be designed, not discovered. Every saga step must be written with its compensation alongside it, before the saga ships. A step with no compensation is a step the system cannot safely reverse. If you cannot write the compensation, you need to redesign the step so that reversal is possible, or accept that the step is a point of no return and model it explicitly as such (more on this below).

Sagas have no automatic rollback; they have forward recovery and compensation. When step 3 of a 5 step saga fails, the saga engine does not "magically try again from the beginning." It either retries step 3 until it succeeds (forward recovery, appropriate when the failure is transient), or it executes compensations for steps 2, 1 in that order (backward recovery, appropriate when the failure is permanent). Your design must decide, per step, which strategy applies.

Irrevocable steps and the "pivot".

Some saga steps cannot be compensated once committed. Sending an email is the canonical example: you cannot un send it. Submitting a trade to an exchange is another. Triggering a physical warehouse action may be another. These are called pivot transactions, steps after which the saga can only go forward.

A well designed saga explicitly marks its pivot. Steps before the pivot are reversible; steps after it must succeed or be retried indefinitely. Identifying the pivot forces an important conversation: "what happens if we can never succeed at this step?" That question usually reveals an out of band recovery path that a human must execute, and it is better to design that path deliberately than to discover it at 2am during an incident.

Orchestration vs choreography: two styles, two failure modes.

Given that a saga is a chain of steps with compensations, you have to decide how the chain is driven. There are two fundamental styles.

Orchestration uses a central coordinator, an orchestrator service or a workflow engine, that knows the entire saga sequence. The orchestrator calls service A, waits for success, calls service B, waits for success, and so on. If service B fails, the orchestrator is the entity that decides to call compensations for A. The state of the saga lives in the orchestrator's persistence layer.

The strengths of orchestration: the business logic of the saga is in one place, making it easy to read, test, and evolve. When something goes wrong, there is one place to look. The orchestrator's state machine is a living diagram of what the system is trying to do.

The partial failure states orchestration leaves are predictable: the orchestrator is running steps 1 through N. If the orchestrator process crashes between step 3 and step 4, the saga is "stuck in step 3" and must be resumed. Because the orchestrator owns the state, a crash or network partition between the orchestrator and a service is a recoverable condition, replay from the last known state. The visible failure mode is: the saga hangs until the orchestrator recovers, at which point it resumes. This is manageable.

Choreography has no central coordinator. Instead, each service listens for events and reacts. Service A finishes its step and publishes an event. Service B subscribes to that event and does its step, then publishes its own event. Service C subscribes to B's event, and so on. If service B's step fails, service B publishes a failure event, and service A listens for failure events to execute its compensation.

The strengths of choreography: services are loosely coupled, A doesn't know B exists, it only knows the event schema. Adding a new service to the flow may require no change to existing services, only a new subscriber. In simple flows, choreography is elegant.

The partial failure states choreography leaves are more insidious. Because no one owns the full saga state, determining "where is the saga right now?" requires reconstructing it from events distributed across multiple logs. If service B's compensation event is never received by service A (because A was down), A never executes its compensation, and the system is left in a partially inconsistent state with no automatic detection. The visible failure mode is silent inconsistency that must be found by a reconciliation job. This is harder to manage. Choreography systems frequently need a "saga tracker" added later, at which point they are converging toward orchestration.

There is no universally correct choice. A useful heuristic: use choreography for simple, linear, event driven flows where the operational team is comfortable reading distributed event logs. Use orchestration for complex business processes, anything with conditionals or loops, anything where auditability and step by step visibility matter, and any time the team is smaller than the flow is complex.

Orchestration keeps saga state in one place: when the shipment step fails, the orchestrator knows exactly which prior steps to compensate and in what order.

The dual write problem.

You've designed your saga. Now you need to actually publish events. The naive implementation is:

This is called a dual write, and it is broken by design. The database commit and the event publish are two separate operations with no shared atomicity. What can go wrong:
The database commit succeeds, the process crashes before eventBus.publish. The event is never published. Downstream services never learn the order was reserved. The saga stalls silently.
The database commit succeeds, the publish call fails because the message broker is temporarily unavailable. Same result.
Theoretically, the publish could succeed but the commit could fail, the event announces a change that was never persisted.

At sufficient scale and over enough time, all of these happen. Relying on them not happening is not a design; it is a prayer.

The transactional outbox.

The fix is the transactional outbox pattern. Instead of publishing directly to the event bus, you write an outbox row, a record of the intended event, in the same local transaction as the domain change. The outbox table lives in the same database as the domain table, so the two writes share one local ACID transaction: either both commit or neither does.

A relay process, a dedicated thread, a polling job, or a change data capture (CDC) consumer watching the database's replication log, reads unpublished rows from the outbox table and publishes them to the event bus. Once published, the relay marks the row as sent (or deletes it). If the relay crashes after publishing but before marking, it will publish the event again on recovery. This is fine, because the downstream consumers are idempotent (see below). The relay guarantees at least once delivery, which is sufficient when consumers are idempotent.

The outbox table is simple: an id, the event type, the event payload (serialized), a created at timestamp, and a published at that is null until the relay processes it. The relay queries for rows where, publishes each one, and updates published at. In production you also want a retry count and a last error column for observability.

The design point to internalize: the outbox turns a two system problem (database + event bus) into a one system write followed by an eventually consistent relay. The invariant "the event will be published if the domain change commits" becomes provable from first principles rather than a hope.

At least once delivery and idempotency.

The outbox relay delivers events at least once. Message brokers, similarly, provide at least once (not exactly once) delivery in most configurations. This means consumers must be prepared to receive the same event more than once without processing it twice.

An idempotent consumer processes the same message multiple times with the same net effect as processing it once. There are two main techniques:

Natural idempotency: some operations are naturally idempotent. Setting a status column to a specific value is idempotent, doing it twice is fine. Inserting a row if it doesn't already exist (upsert) is idempotent. When you can design the operation itself to be idempotent, prefer this.

Dedup key: for operations that are not naturally idempotent, inserting a new row, sending an email, charging a card, you need an explicit dedup mechanism. Every event carries a unique identifier (the event's own id). The consumer, before processing, checks a processed events table for a row with that event id. If found, it skips processing and returns success. If not found, it processes and inserts the row atomically (again, in the same local transaction, using an outbox for any outgoing events the consumer generates). The processed events table is the dedup key's home.

The dedup key must be stored in the same database as the domain change it guards, so that checking and recording are atomic with the domain write. Storing it in a separate cache (Redis, memcached) introduces the same dual write problem you were trying to avoid.

A common question: how long do you keep the processed events rows? Long enough to cover the delivery window of your message broker plus a safety margin. For most systems, 30 days is sufficient. After that, the event cannot be re delivered by any broker you'd rely on. Purge older rows in a regular cleanup job.

Eventual consistency as a UX contract.

Eventual consistency is often presented as an apology: "sorry, the data might be stale." This is the wrong frame. Eventual consistency is a promise, not an excuse, a promise that the system will converge, stated with specifics about the timeline and the user visible effects.

A well written eventual consistency contract for a feature sounds like this: "When a user places an order, the order confirmation is immediately visible on their order history page. The inventory count on the product detail page may take up to 30 seconds to reflect the updated quantity. During that window, another user may see a quantity that is one higher than the true available quantity; if they attempt to purchase the last item and the reservation fails at checkout, they will be shown a 'sold out' message and offered alternatives."

Notice what this contract does:
It names what is immediately consistent (the user's own order history) and what is eventually consistent (the product inventory count).
It quantifies the staleness window (30 seconds).
It names the user visible consequence of the stale window (another user may see a higher count).
It names the recovery path (sold out message with alternatives).

This is not an apology. This is a product decision, written down. The product manager can look at this and decide whether the tradeoff is acceptable. The support team knows what to say when a customer calls about the sold out message. The SRE team knows what alert threshold to set (if the inventory sync takes more than 60 seconds, page someone).

Writing this contract is a forcing function. If you cannot state the staleness window, you have not measured it. If you cannot name the recovery path, you have not designed one. The act of writing the contract reveals the gaps.

The schema and events as a lasting contract.

All of the above, sagas, outboxes, idempotency, consistency contracts, operates on a substrate: the shape of the data and events that cross service boundaries. This shape is the most durable artifact in the system.

Think about the lifecycle of a production system. The framework changes (Rails to Go, Django to FastAPI, or whatever comes next). The language sometimes changes. The team certainly changes, in a five year old system, the original authors may be gone entirely. The deployment infrastructure changes (bare metal to VMs to containers to serverless). Through all of this, the database schema and the event shapes are the things that accumulate the longest history, that the most services depend on, and that are the hardest to change without coordination.

This is why the schema is a contract, not an implementation detail.

A contract has rules. For schemas and events:

Add fields; never repurpose them. If a status field currently means "one of: pending, approved, rejected" and you want it to also carry "archived," adding "archived" as a new valid value is additive. Changing "approved" to mean "approved or auto approved" is repurposing, every existing consumer who reads "approved" now has a subtly different meaning, and none of them were notified. Repurposing is the silent breaking change.

Deprecate before removing. Mark a field as deprecated in your documentation or schema metadata. Give consuming teams a migration window, typically one full release cycle. Only remove after all known consumers have migrated.

Version events explicitly. Every event type should carry a version indicator. The minimum viable form is a version field in the payload. When the shape changes in a backward incompatible way, increment the version. Consumers that understand version 1 ignore version 2 events until they upgrade their handler. Your relay can publish both version 1 and version 2 events during a transition window, then drop version 1 when all consumers confirm they've migrated.

Backward compatibility is the default. A new field with a default value is backward compatible: old consumers ignore it. Renaming a field is not backward compatible: old consumers lose it. Removing a required field is not backward compatible. Changing the type of a field is almost never backward compatible. If you hold yourself to "every change must be backward compatible until a versioned breaking change is declared and coordinated," you will avoid the majority of cross service breakages.

Treat the schema as a public API. Internal services that share a schema are implicitly consumers of that schema's public API. The strictness you'd apply to a REST API used by external customers, semantic versioning, deprecation notices, migration guides, applies equally to the event schema used by your own services.

The mindset shift is this: you are not writing a data layout for your current application. You are writing a language that the next team will read, extend, and depend on, possibly years from now, possibly in a programming language that doesn't exist yet. Write it clearly, version it carefully, and document it like it is the most important thing you will leave behind, because it is.

The Workflow (Copy This).

Follow these nine steps whenever you are designing a multi service operation that requires consistency:

Step 1: Map the operation into local steps.
Write out every service involved and exactly what local database transaction each one performs. Be specific: "Payment Service inserts a payment attempt row and charges the card API" is a step. "Handle payment" is not. Name the service, the write, and the external side effect (if any).

Step 2: Write the compensation for every reversible step.
For each step from Step 1, write its compensation: the new transaction that semantically undoes it if a later step fails. Steps that are irrevocable (email sent, physical action taken) are pivot steps, mark them clearly. Steps after the pivot can only go forward; design the retry strategy for them.

Step 3: Choose orchestration or choreography.
Decide based on: flow complexity (conditionals, loops favor orchestration), team size and operational capability (smaller teams favor the single place visibility of orchestration), and coupling tolerance (choreography is more loosely coupled but harder to trace). Document the partial failure states of your chosen style and how they will be detected and recovered.

Step 4: Design the outbox.
For every service that publishes events as part of the saga, design its outbox table: id, event type, payload, created at, published at, retry count, last error. Specify the relay mechanism (polling interval, or CDC). Specify how delivery failures are handled (retry with backoff, dead letter after N failures).

Step 5: Design idempotency for every consumer.
For every service that consumes saga events, decide: is the operation naturally idempotent? If not, design the dedup table and specify where it lives (same database as the domain write). Specify the dedup key (typically the event id). Specify the retention window for processed event records.

Step 6: Write the eventual consistency contract.
In plain English, state: what is immediately consistent, what is eventually consistent, the staleness window, the user visible consequence during the window, and the recovery path when the window yields a conflict. This goes into the feature's documentation and into the product spec.

Step 7: Write the versioning rule for your schema and events.
State explicitly: how fields are added (additive only, with a default), how fields are deprecated (marked deprecated, migration window, then removed), how breaking changes are handled (new event version, parallel publishing during migration), and the minimum backward compatibility window.

Step 8: Build the consistency dossier.
Assemble Steps 1 7 into a single document (see the artifact template below). This document is the deliverable. It lives alongside the code, in version control, and is updated whenever the saga changes.

Step 9: Walk the failure modes.
For each step in the saga, ask: "what happens if this step fails permanently?" and "what happens if this step succeeds but the message carrying that fact is delayed or duplicated?" Trace both paths and verify that your compensations, outbox, and idempotency design handle them. If you find a gap, return to Step 2 or Step 5.

Produce the Artifact.

The consistency dossier for a multi service operation. Copy this template and fill it in for your operation.

json

"version": 1,
"eventId": "uuid",
"orderId": "uuid",
"amountCents": "integer",
"currency": "string (ISO 4217)",
"chargedAt": "ISO 8601 timestamp"

Pitfalls.

Pitfall 1: Assuming a distributed transaction will save you.
The tell: the design document says "we'll use a two phase commit across the Payment and Inventory databases to ensure atomicity."
Fix: reject this at design review. 2PC at service granularity is a systemic availability hazard and locks you into tight coupling. Model the operation as a saga with compensations, accept local only atomicity, and design the compensations explicitly. The discomfort of designing compensations is the work 2PC was hiding from you.

Pitfall 2: Sagas with missing or non semantic compensations.
The tell: the saga's step 2 compensation is "delete the reservation row." But the reservation row has downstream foreign key dependencies, and deleting it leaves them dangling. Or the compensation simply doesn't exist ("we'll figure it out if it happens").
Fix: every saga step must have its compensation written and tested before the saga ships, as a first class unit alongside the step itself. Compensations are not rollbacks; they are new forward direction transactions that business undo the prior step. Test compensation paths in integration tests, not just happy paths.

Pitfall 3: Dual writing data and events without an outbox.
The tell: the code commits a domain change to the database and then calls on the next line, outside any transaction.
Fix: introduce an outbox table in the same database as the domain change. Write the event row in the same transaction as the domain change. Let a relay process handle the actual publish. Accept at least once delivery as the design constraint, and design consumers accordingly.

Pitfall 4: Non idempotent consumers under at least once delivery.
The tell: the consumer that handles payment.charged inserts a new reservation row every time it sees the event, with no check for whether it already processed this event. In production, a broker retry causes a duplicate reservation.
Fix: for every consumer of every event, either verify that the operation is naturally idempotent, or implement a dedup table keyed on the event id, checked and written atomically in the same local transaction as the domain write.

Pitfall 5: Hiding eventual consistency from product and users.
The tell: the API returns HTTP 200 immediately after the order is placed, the frontend shows "inventory updated," and the product manager didn't know that "updated" means "will update within 30 seconds." The first time inventory shows stale data to a user, it is treated as a bug rather than a known tradeoff.
Fix: write the eventual consistency contract (Step 6 of the workflow) as part of the feature design, before the feature ships. Share it with product, support, and design. Model the UX around the staleness window, show "updating." states, design recovery flows, rather than pretending the data is synchronous.

Pitfall 6: Repurposing an existing field's meaning.
The tell: orders.status used to mean "pending / confirmed / cancelled." A new requirement needs "archived." Instead of adding a new archived at timestamp column, the team repurposes. Every existing consumer that pattern matches on status must be updated, but not all of them are known, and some are in services maintained by other teams.
Fix: add fields; never repurpose them. Introducing a new value to an enum is a semantic change; it changes the meaning of status for all consumers who read it. Add instead. Existing consumers are unaffected. The new meaning lives in a new, clearly named column.

Pitfall 7: Unversioned events.
The tell: the order.placed event has been in production for two years. The team needs to add a discountCode field and change amountCents from an integer to an object with. They change the schema in place, deploy, and the Notification Service, which still expects amountCents to be an integer, begins throwing type errors and drops every event.
Fix: version events. The current event schema is version 1. The new schema is version 2. The relay publishes both during a transition window. Each consumer declares which version it handles. When all consumers have migrated to version 2, version 1 is deprecated and eventually retired. No consumer is broken without warning or migration time.

Terms Used.
Saga, a sequence of local transactions across services, linked by compensating actions, that together accomplish a business operation without requiring a distributed transaction.
Compensating action, an operation that semantically undoes a prior saga step when a later step fails. Not a database rollback; a new forward direction transaction.
Orchestration, a saga coordination style where a central coordinator drives each step explicitly, making the full saga sequence visible in one place.
Choreography, a saga coordination style where each service reacts to events emitted by the prior step, with no central coordinator.
Dual write problem, the failure mode of committing a database change but failing to publish its event (or vice versa), because the two writes are not atomic.
Transactional outbox, a pattern where the domain change and the outgoing event row are written in the same local database transaction, and a relay process publishes the event separately, guaranteeing at least once delivery.
At least once delivery, a messaging guarantee that an event will be delivered at least once, implying possible duplicates that consumers must handle.
Idempotency, the property that processing the same operation or event multiple times produces the same net effect as processing it once.
Dedup key, a unique identifier (typically the event id) that a consumer records in a processed events table to detect and skip duplicate deliveries.
Eventual consistency, a consistency model where replicas or services converge to a consistent state after a bounded delay rather than instantaneously.
Schema contract, the durable agreement represented by the schema and its events, which outlives the code that produces or consumes them and must be evolved with backward compatibility.
Backward compatibility, evolving a schema or event such that existing consumers continue to work correctly without modification, achieved by adding rather than repurposing fields.
Event versioning, assigning explicit version identifiers to event shapes so that producers and consumers can evolve independently through breaking changes.
ACID, atomicity, consistency, isolation, durability; the guarantees a local database transaction provides.
Aggregate, a cluster of data that changes together, shares one consistency requirement, and is owned by one local transaction.
Aggregate boundary, the line separating what belongs inside one aggregate from what belongs in a separate aggregate (and therefore a separate service or transaction).

Going Deeper.

Read:
The original paper describing the saga pattern (Hector Garcia Molina and Kenneth Salem, 1987, "Sagas"), not for the formalism, but for the clarity with which it frames long running transactions and compensation.
Pat Helland's "Life beyond Distributed Transactions: an Apostate's Opinion", a durable argument for why embracing the limits of distributed atomicity leads to better designs.
The microservices patterns catalog (Chris Richardson's work) covers orchestration sagas, choreography sagas, and the transactional outbox in concrete implementation detail.

Practice:
Take a single multi step operation in a system you own or know well, checkout, user registration, a subscription workflow, and write its full consistency dossier using the template above. Do not skip the compensation column. If you find a step with no writable compensation, that discovery is more valuable than the entire rest of the exercise.
Deliberately break a consumer's idempotency in a test environment and replay a message ten times. Count the duplicate effects. Then add a dedup table and replay again. Observe the difference not as an abstraction but as a measurable outcome.
Write an outbox table and a polling relay from scratch, even if your production system uses a library. Understanding the relay loop, query unpublished rows, publish, mark sent, handle publish failure, removes the mystery from the pattern and makes you a sharper evaluator of the libraries that implement it.

Bridge to the capstone synthesis:
Rung 10 is the capstone of the ladder because it is where every prior rung converges. The entity relationship modeling of Rung 1 defines what data the outbox carries. The normalization principles of Rung 2 tell you why the outbox table's design is simple, one event, one row, one fact. The access pattern thinking of Rung 3 explains why the relay queries rather than scanning the full table. The denormalization reasoning of Rung 4 is present in every event payload, a snapshot of data that would otherwise require joining across service boundaries. The aggregate boundary discipline of Rung 5 tells you where one saga step ends and the next begins. The temporal modeling of Rung 6 is exactly what the outbox's created at and published at columns represent. The transaction and isolation understanding of Rung 8 is what lets you reason about why the dedup table write must be in the same transaction as the domain write. The expand contract migration discipline of Rung 9 is exactly what backward compatible event versioning looks like in practice.

A master data modeler does not apply these principles in sequence. They see a new multi service operation and all of the above arrives simultaneously: the aggregate boundaries, the saga shape, the outbox, the idempotency design, the consistency contract, and the versioning rule. The schema that results is not clever. It is clear. It is the kind of schema that the next team, the ones who will inherit this system when you are gone, will be able to read, understand, and extend without a rewrite.

That is what it means for the schema to be the contract that outlives everything.


Part 15. Debug.

Data Modeling & Consistency: Debugging at Staff Level.
Data model bugs rarely announce themselves as crashes, they show up as data that quietly disagrees with itself, days after the write that caused it. This is how you find the write, not just the wrong row.

Most debugging you were trained on has a stack trace pointing at the guilty line. Data model debugging almost never does. The corruption you're staring at was committed by a write path that finished successfully, returned 200, and moved on, the damage only became visible when some later read joined two facts that should have agreed and found they didn't. The bug is separated from its symptom by time, by process, and often by which of several write paths forgot the rule. Staff level debugging in this domain is the discipline of reasoning backward from a bad state to the write and the model gap that allowed it, and knowing when the honest move is to stop root causing and stabilize the data instead.

How this layer fails.

The characteristic failure modes here are specific, and naming them is half the battle:
Silent drift between duplicated facts. A denormalized copy (Rung 4), a cached count, a duplicated display name, a stored total, falls out of sync with its source because one write path updated the source and forgot the copy. Nothing errors. The two values simply disagree, and every read after that serves a number that's quietly wrong.
Orphans and dangling references. A child row points at a parent that no longer exists, or a parent type/parent id polymorphic pair (Rung 7) references a row the database was never allowed to enforce. This is the signature failure of missing foreign keys, the integrity that was supposed to live in the schema was left to application code that didn't hold.
Constraint violations that surface at write time. A UNIQUE or CHECK or foreign key violation that blows up an insert, usually not because the new write is wrong, but because the model is wrong: the uniqueness assumption never held, or a soft deleted row (Rung 6) still occupies the value someone is trying to reuse.
Concurrency anomalies corrupting invariants. Two transactions each read a shared state, each decide their write is safe, and the combination violates an invariant neither could see, write skew (Rung 8) and its cousins. The result is a state that no single code path could ever produce on its own, which is exactly why it's so baffling to read.
Migration induced corruption. A backfill (Rung 9) that raced against live writes and lost, a dual write window where old and new shapes diverged, a type change that silently truncated. The bad rows all share a timestamp: the migration window.
Aggregate boundary violations across services. A saga (Rung 10) left a partial failure state, payment charged, shipment never created, because a compensating action didn't run or a consumer wasn't idempotent and double processed. The data is internally consistent in each service and globally wrong.
Temporal and soft delete leakage. A query forgot to exclude soft deleted rows, so dead data resurfaces; or a "current value" query against a temporal model (Rung 6) picked the wrong version because it didn't pin the time axis correctly.

The through line: almost none of these throw at the moment of the bug. They throw, if ever, at the moment of the read, which is why the timestamp on the exception is a liar.

The triage sequence, the first fifteen minutes.

Do these in order, and the order is not arbitrary:
Characterize the bad data before touching code. Pull the actual wrong rows. Is it one row or a class of rows? Is it drift (two values disagree), an orphan (a reference to nothing), a duplicate (a uniqueness assumption broke), or an impossible state (a combination no single path produces)? The shape of the corruption points directly at the failure mode above, you're pattern matching a symptom to a taxonomy, and it takes two minutes.
Establish the blast radius and the time window. Query for every row exhibiting the corruption and read their timestamps. A tight cluster in one window screams migration or deploy; a steady trickle screams a write path that's always been broken; a burst under load screams concurrency. This single query reframes the entire investigation, so do it second, before you've formed a theory the data would have contradicted.
Ask what the schema was supposed to prevent. Read the constraints on the affected table (via the tools in tools.md). If the invariant that broke should have been a foreign key or a CHECK and isn't, you've likely found the root cause already: the integrity was delegated to app code that failed. If the constraint does exist, the bug predates it or came in through a path that bypassed it (a migration, a manual fix).
Only now enumerate the write paths. Having narrowed by shape and time, list every code path that writes the affected fact, application services, the migration scripts, admin tools, triggers, the manual UPDATE someone ran. The corruption entered through one of them, and steps 1 3 have usually already told you which category. Reading all the write code first, before narrowing, is the beginner move that burns an afternoon.

The logic of the order: shape tells you what kind of bug, time tells you when it entered, the schema tells you whether it was preventable, and only with those three constraints is the code search small enough to be worth doing.

Localizing the fault, cutting the search space in half.
Bisect by time. The blast radius query gives you a corruption timestamp distribution. Line it up against the deploy log and the migration history. If every bad row postdates a specific deploy or migration, you've halved the problem to "what changed then." This is the single highest value cut in data model debugging, because so many of these bugs are change induced.
Bisect by write path. When the corruption spans time (an always broken path), isolate which writer. Add a distinguishing marker to each path's writes (or read one already present, a source, an updated by, a request id) and see which writer's rows carry the corruption. If only rows touched by the batch job are wrong, you've eliminated every interactive path in one query.
Bisect source of truth versus derived. For a drift bug, recompute the derived value from its sources and compare. If the recomputed value is correct, the source is fine and only the copy drifted, a sync bug, and now you only inspect the sync path. If the recomputed value is also wrong, the corruption is upstream in the source itself, and the copy is an innocent mirror. This one comparison cleaves the entire denormalization apart.
Bisect by reproducing the interleaving. For a suspected concurrency bug, stop reading code and open two sessions (see tools.md). If you can construct the anomaly by hand, you've localized it to a specific read then write race and can name the exact isolation gap. If you cannot reproduce it no matter how you interleave, it probably isn't a race, redirect to a write path or migration instead of chasing a phantom.
Bisect the query, not the data. Sometimes the data is fine and the read is wrong, a forgotten soft delete filter, a join that fans out and double counts, a temporal query pinned to the wrong axis. Before you accept "the data is corrupt," run the read's underlying query by hand against a row you know is correct and confirm it returns what you expect. Half of "corruption" reports are honest data read through a lying query.

The hard bugs.

The phantom drift (source of truth confusion). A denormalized count is wrong, so you "fix" it by overwriting it with a recomputed value, and it drifts again next week. The trap: you treated a duplicated source of truth as if it were a recomputable cache. If the copy became authoritative the instant it was written (Rung 4's sharpest distinction), some writes went only to the copy and were never in the source, so recomputing from the source destroys real data. A staff engineer corners this by first proving, with a reconciliation query, whether the source can fully reconstruct the copy. If it can't, the copy is a source of truth and the real fix is finding the writes that bypass the source, not a nightly recompute that quietly deletes them.

The write skew corruption. Two rows that should satisfy a joint invariant (last doctor on call can't both go off shift; account balance can't go negative across two concurrent withdrawals) end up violating it, in a combination no single request could create. It's rare, load dependent, and vanishes when you add logging (a classic heisenbug, the logging serializes the timing that caused it). Corner it by reproducing the interleaving in two sessions at the suspected isolation level, then proving a fix: raise isolation to serializable for that operation, or, usually cheaper and sharper, express the invariant as a constraint or an explicit lock so the database enforces what the isolation level won't.

The migration backfill race. A backfill copied old rows into a new shape, but live writes were landing during the backfill, and rows written in that window either got the old value copied over their new one or were skipped entirely. The corrupted rows cluster precisely in the migration window and only touch rows that were also being written by users at the time, which is why low traffic testing never caught it. A staff engineer corners this by never trusting a backfill that ran concurrently with writes without a shadow read verification pass (Rung 9): re read new against old, log mismatches, and reconcile the window explicitly rather than assuming the backfill was clean.

The resurrected soft deleted row. A user "deleted" something, then tries to recreate it, and either the insert fails on a uniqueness constraint the dead row still occupies, or the old row silently reappears because a query forgot its deleted at filter (Rung 6). It's maddening because it only reproduces for users who deleted then recreated, a narrow path QA rarely walks. Corner it by auditing every unique constraint and every read against the soft delete flag: the bug is always either a uniqueness assumption that ignores tombstones or a query that forgot the dead exist. Both are findable by grepping the reads, not by staring at the data.

The lost saga compensation. A multi service operation left money charged and no order created, because a downstream step failed and its compensating action either never fired or fired but wasn't idempotent and double refunded (Rung 10). It's a nightmare because the evidence is scattered across services, each of which looks internally consistent. Corner it by reconstructing the saga timeline from each service's events or outbox, find the step that failed, then determine whether its compensation ran and whether at least once delivery caused a duplicate. The fix is almost always a missing idempotency key on a consumer, or a compensation that was never written for a failure mode nobody enumerated.

False trails.
The exception timestamp. The error surfaced at read time; the corruption was committed hours or days earlier by a write that succeeded. Anchoring the investigation to when the exception fired sends you reading the wrong deploy. Trust the corruption's timestamp distribution, not the exception's.
"The database is corrupt." Engines don't lose committed rows or violate constraints they're enforcing. When data looks impossible, the near certain cause is a missing constraint, a bypassed write path, or a reading query that's wrong, not storage corruption. Reaching for fsck level suspicion wastes hours; the model let the bad data in, the disk didn't.
Blaming the isolation level for a bug that's just a missing constraint. Not every "two things happened at once" bug is write skew. Often the real problem is that there was never a uniqueness or check constraint, and any concurrency, or even no concurrency, would have produced it. Try to reproduce single threaded first; if it reproduces without concurrency, isolation is a false trail.
The slow query that's actually the victim. A query shows up slow and gets blamed, but it's slow because it's blocked behind a long transaction holding a lock (Rung 8's MVCC bloat, or a stuck migration). Optimizing that query does nothing; the culprit is the transaction in front of it. Check the lock view before you rewrite the SQL.
The "obviously wrong" value that's a correct temporal read. A price or status looks wrong, but the model is bitemporal (Rung 6) and the value is correct as of the time axis the query pinned. Before declaring corruption, confirm which time the read is asking about; the data may be faithfully answering a different question than you assumed.
The duplicate that's really at least once delivery working as designed. A consumer processed an event twice and you hunt for a bug in the producer, but at least once delivery guarantees duplicates (Rung 10). The producer is fine; the missing thing is idempotency on the consumer. Chasing the "double publish" is chasing a feature.

When to stop debugging.

There is a moment, and staff engineers recognize it faster than most, where continuing to root cause is the wrong call because the data is actively getting worse while you investigate. Ongoing corruption compounds: every minute a broken write path runs, the set of bad rows you'll eventually have to repair grows, and some of it may become unrecoverable. When the bleeding is active, you stop root causing and stabilize.

Stabilize first is the right call when: the corruption is still spreading with each new write; the blast radius is customer facing (wrong balances, wrong access, charged but not delivered); or the bad data risks becoming unrecoverable if it propagates further into downstream copies or events. In those cases you mitigate before you understand: disable the suspect write path or feature flag, pause the offending job or migration, or, if a recent deploy or migration lines up with the corruption window, roll it back. Stopping the writes freezes the blast radius so the repair is bounded.

But the staff move is stabilizing without destroying the evidence you'll need to root cause afterward:
Snapshot before you repair. Before running any corrective UPDATE, copy the affected rows, with their current wrong values and every timestamp and marker, into a side table or export. Once you overwrite the bad data, the only record of how it was wrong is gone, and with it your ability to prove the root cause and confirm the fix.
Prefer additive containment over destructive correction. Quarantining bad rows (flag them, exclude them from reads) preserves them for analysis; a bulk UPDATE that "fixes" them erases the crime scene. Reach for the reversible mitigation first.
Freeze the window, then investigate at leisure. Once writes are stopped and rows are snapshotted, the corruption is no longer a live incident, it's a bounded dataset you can reason about calmly. That is the entire point of mitigating first: it converts a spreading emergency into a static puzzle, and static puzzles get solved correctly.
Repair from the source of truth, verified. When you do correct the data, do it the way Rung 9 taught you to migrate: recompute from an authoritative source, shadow compare against the corrupt values, and reconcile mismatches deliberately, never a blind mass overwrite that might destroy the writes that only ever landed in the "wrong" copy.

The judgment that separates staff from senior here is emotional as much as technical: the urge to understand why before you touch anything is a good instinct on a static bug and a dangerous one on a spreading one. Learn to feel the difference between "this is a bounded, finished corruption I can study" and "this is bleeding right now," and let that, not your curiosity, decide whether you investigate or stabilize first.

See also.
tools.md, the instruments that make every move above executable
concepts.md, the ten rung ladder these failures map back to./query optimization/ index.md, for the plan reading and slow query side of "the model isn't serving its queries"./database migrations schema evolution/ index.md, deeper on the migration window bugs and expand contract safety./distributed systems/ index.md, for the saga, idempotency, and cross service consistency failures of Rung 10


Part 16. Tools.

Data Modeling & Consistency: Tools.
The instruments that let you see a model's true shape, the constraints it actually enforces, the queries it actually serves, and the guarantees it actually holds under concurrency, instead of trusting the diagram in your head.

Modeling has a peculiar trap: the schema looks finished the moment the tables exist, so people stop looking. But a data model is only as good as what it enforces at 3am under load, and none of that is visible in a diagram. The tools below are how a staff engineer replaces belief with evidence, how you find out whether a foreign key is really there, whether that "cheap" migration takes a table freezing lock, and whether the aggregate boundary you drew survives concurrent writes. None of this is exotic. It is the standard instrumentation of any relational engine, used with intent.

The toolbox at a glance.

Core tools, deeply.

The system catalog and information schema.

What it is. Every relational engine keeps a machine readable description of itself, the tables, columns, types, defaults, keys, indexes, and constraints that truly exist, queryable through the standard information schema views and the engine's own system catalogs. It is the schema's ground truth, not the diagram, not the ORM class, not the migration file someone forgot to run.

How a staff engineer actually uses it. The tutorial use is "look up a column type." The staff use is reconciliation: you never trust three sources that claim to describe the same schema (the ERD, the ORM models, the running database) until you've made the database itself the tiebreaker. When someone says "we have a unique constraint on email," you don't nod, you query the catalog and read the constraint out of the engine's mouth. Inherited a system with no documentation? The catalog is the documentation; you reconstruct the real model from it, including the constraints that no diagram ever captured. This is how you catch the migration that was written, reviewed, merged, and never actually applied to production.

One power move. Diff the catalog across environments programmatically. Pull the full constraint and index inventory from staging and from production and compare them line by line; the drift you find, an index that exists in staging but not prod, a that was quietly dropped, is exactly the drift that produces "works on staging, dies in prod."

Blind spot. The catalog tells you what is declared, not what is true of the data. It will happily report a column as nullable while every row happens to be populated, or show a foreign key that was added and never validated, so old rows may violate it. Declaration and data can disagree; the catalog only sees one side.

Constraints as the model's real spine.

What it is. Foreign keys, UNIQUE, CHECK, and exclusion constraints are the invariants the database enforces on your behalf, the promises from Rung 1 that the engine will physically refuse to break. Reading them is how you learn what the model actually guarantees.

How a staff engineer actually uses it. You treat "where does this invariant live?" as the central question of any integrity review. For every rule the business cares about, an order must have a customer, a username must be unique, a status must be one of a fixed set, you locate exactly one of two homes: a constraint in the database, or a check in application code. Constraints hold under every write path, including the migration script, the admin console, and the one off UPDATE someone runs by hand at 2am; application checks hold only on the paths that remember to run them. When you find an invariant that lives only in app code, you've found the future bad data incident. The polymorphic association work at Rung 7 is entirely a conversation about this: the exclusive arc keeps the FK; the generic parent type/parent id pair surrenders it to app code, and you must know you made that trade.

One power move. When you must add a constraint to a large live table, add it in the "not yet validated" mode your engine supports so new writes are checked immediately without a long blocking scan, then validate the existing rows as a separate, low lock step, and use that validation pass as a free audit that surfaces every pre existing violation instead of hiding it.

Blind spot. A constraint tells you the rule is enforced going forward; it cannot tell you the data was clean before the constraint existed, nor can it express multi row or cross table invariants (like "the sum of these line items equals the order total") without triggers or careful transaction design. Some truths are simply outside what a declarative constraint can say.

EXPLAIN and query plans.

What it is. The planner's explanation of how it will (or did) execute a query against your current schema and statistics: which indexes it uses, which tables it scans fully, how it joins, sorts, and estimates row counts. EXPLAIN shows the plan; the analyze variant runs the query and shows real timing and actual row counts beside the estimates.

How a staff engineer actually uses it. This is the instrument that connects Rung 3 to reality. A model doesn't "serve an access pattern" as an opinion, it does or doesn't, and the plan shows you which. You read plans to validate that the query you designed the schema for actually uses the index you built, and to catch the moment a "small" query silently became a full scan because a predicate wasn't sargable or statistics went stale. Crucially, you read the gap between estimated and actual rows: when the planner thinks it'll touch 10 rows and touches 10 million, its whole plan is built on a lie, and no amount of query rewriting fixes a bad estimate, you fix the statistics or the model. After a denormalization (Rung 4), the plan is your proof the read got cheaper, and it's how you show the reviewer the join you removed is really gone.

One power move. Capture the plan of your key queries before a model change and diff it against the plan after. A migration that "shouldn't affect performance" that flips a nested loop over index into a hash join over scan is caught here, in review, instead of in an incident.

Blind spot. A plan describes one query in isolation, on the data distribution present when you ran it. It cannot tell you the plan will hold at 100x the data, under a different parameter value that hits a skewed key, or under concurrency where lock waits dominate the timing the analyze run never saw. It is a snapshot, and snapshots lie about the future.

Slow query logs and statement statistics.

What it is. The engine's record of which statements ran, how often, and how expensively, either as a log of statements over a threshold or as aggregated per statement counters. It is the workload, measured, rather than the workload you imagine.

How a staff engineer actually uses it. Rung 3 says model for the access pattern; this is where you learn the access pattern instead of guessing it. Before proposing a schema change you rank statements by total cost (frequency times per call cost, not per call cost alone, the cheap query run a million times outweighs the expensive one run twice), because that ranking tells you where redesign pays and where it's wasted rigor. This is also the surest N+1 detector in existence: the signature of N+1 is one identical parameterized query executed thousands of times per screen render, and it leaps out of the aggregated stats in a way no code read reliably does.

One power move. Sort by total time consumed and look only at the top handful; in almost every system a tiny number of statement shapes dominate the entire database load, and fixing the model around those two or three is worth more than any general "normalize everything" or "denormalize everything" instinct.

Blind spot. These stats show what is queried, not what should be. A missing feature, a query the app avoids because it's too slow to attempt, a report someone runs by hand in a spreadsheet because the schema can't answer it, none of that appears. The log is silent about the queries your model made too painful to write.

Live activity and lock views.

What it is. The engine's view of currently executing sessions, their state, how long they've run, and, critically, which sessions are waiting on locks held by which other sessions. This is your window into the dynamic behavior a static schema hides.

How a staff engineer actually uses it. During any migration (Rung 9) this view is open on a second screen, because the difference between a safe online change and a table freezing one is visible here as a queue of sessions blocked behind your DDL. You watch for the specific danger of a schema change waiting on a brief lock that itself gets stuck behind a long running transaction, silently blocking every query that arrives after it, a self inflicted outage that the lock view predicts seconds before it happens. Outside migrations, this is where you catch the long open transaction that (per Rung 8's MVCC discussion) is holding back cleanup of old row versions and bloating the table.

One power move. Before running risky DDL, check for the oldest running transaction first; if something has been open for minutes, your "instant" ALTER will queue behind it and then block the world. Kill or wait out the old transaction before you start, not after you've already jammed the queue.

Blind spot. It is a live, flickering view, by the time you read a row it may be gone. It shows contention happening now; it cannot show you the nightly job that causes it at 2am, or reconstruct the lock storm that already resolved. For that you need to have been logging (see Setup, below).

Isolation levels and two session testing.

What it is. The transaction isolation setting is the dial from Rung 8 that decides which concurrency anomalies are possible for a given operation. Two database sessions run side by side are the microscope that lets you see those anomalies as concrete, reproducible timelines.

How a staff engineer actually uses it. You do not argue about isolation from memory; you open two sessions and construct the anomaly. Begin a transaction in each, interleave the reads and writes step by step, and watch whether session B sees session A's uncommitted change (dirty read), a value that shifted under it (non repeatable read), a new row matching its predicate (phantom), or the write skew case where each transaction's decision is individually safe and jointly wrong. Doing this once, by hand, converts isolation from a table of level names you half remember into behavior you've watched happen. When a production data corruption bug smells like a race, this is how you reproduce it deterministically instead of chasing a heisenbug.

One power move. Reproduce your specific suspected anomaly in two sessions first, then raise the isolation level (or add the constraint, or take the explicit lock) and re run the exact same interleaving to prove the fix actually closes it. A fix you can't demonstrate closing the timeline is a guess.

Blind spot. Two hand run sessions prove an anomaly is possible; they say nothing about how likely it is at production concurrency, or whether your fix's added contention will itself become the bottleneck. And the engine's real behavior may differ from the standard's label, snapshot isolation branded "repeatable read" still permits write skew, so you must test the engine you actually run, not the spec.

Migration tooling and schema diff.

What it is. A migration framework applies ordered, versioned DDL changes and records which have run in a history table; a schema diff tool compares two schemas (code vs database, or environment vs environment) and reports the delta. Together they are how a model's evolution stays legible and reversible.

How a staff engineer actually uses it. Every schema change is a reviewable, ordered, reversible artifact, never a hand typed ALTER in a production console that no history remembers. The Rung 9 expand contract discipline lives inside this tool: each additive step is its own migration, each with the rollback written beside it, so a teammate can execute the runbook at 3am. Schema diff is your drift alarm: you run it before a release to confirm the schema you're deploying against is the schema you tested against, and when prod misbehaves unlike staging, the diff is the first thing you read because environment drift is the likeliest culprit.

One power move. Treat "can this migration be rolled back cleanly?" as a review gate. For every change, write and test the down path on a copy before shipping the up path; the migrations that have no safe rollback (a dropped column, a destructive type change) are exactly the ones you split into additive steps so you never need the rollback you can't perform.

Blind spot. Migration history tells you what DDL the framework ran; it cannot see changes made outside it, the manual index someone added by hand, the constraint dropped in a hotfix. The framework believes its own history; only a schema diff against the live catalog reveals the reality it can't account for.

Choosing under pressure.
"Is this model even serving its queries, or is it fighting them?" Start with the slow query stats to find the statements that dominate, then the top few. Stats tell you where the pain is; the plan tells you why. Only then look at the schema. Reaching for the diagram first is how you optimize the query nobody runs.
"Bad data got in, how?" Start with the constraints, not the app code. Read what the database actually enforces on that table; the invariant that was violated almost always turns out to have lived only in application code, or in a constraint added and never validated. The catalog answers "was this even possible to prevent?" before you spend an hour reading services.
"The migration is about to run on the live table." Open the live activity and lock views first, and check the oldest running transaction. The question is not "is my DDL fast?" but "will it block, and is anything already in front of it?" You want the lock view predicting the outcome, not narrating the outage.
"Concurrent writes are corrupting state and I can't see how." Reproduce it in two sessions before touching anything. Construct the interleaving by hand until the corruption appears deterministically; a race you can reproduce is a race you can fix and prove fixed. A race you're theorizing about is a race you'll ship twice.

Setup that pays rent.

The incident is not the time to add logging. The staff move is to instrument the model's behavior before you need to read it.
Turn on statement statistics and a slow query threshold on day one. The workload map that Rung 3 asks for is only trustworthy when it's measured over real traffic, and you cannot measure history you didn't record. Aggregated per statement stats are the single highest leverage thing to have running before you ever need them.
Log lock waits and long transactions automatically. Configure the engine to log when a session waits on a lock beyond a short threshold, and to flag transactions open longer than they should be. Lock storms and version bloat from a forgotten open transaction are invisible after they resolve; you want them written down when they happen, not reconstructed from user complaints.
Put schema diff in the deploy pipeline, not in your head. An automated check that the schema in code matches each environment turns "works on staging, dies in prod" from a recurring mystery into a build failure. Drift caught by a machine before release is free; drift caught by a customer is an incident.
Make migrations the only way the schema changes, and enforce it. Revoke the ability to run ad hoc DDL in production consoles so every change flows through versioned, reviewed, reversible migrations. This is what keeps the migration history honest enough to trust when you're reconstructing how the current shape came to be.
Capture baseline query plans for your critical paths. Store the EXPLAIN output for your handful of load bearing queries alongside the code. When a model change quietly regresses a plan, a diff against the baseline catches it in review, the cheapest place a regression can possibly be caught.
Wire constraint violations and failed migrations into your alerting. A foreign key violation or a CHECK failure in production is not just an error to swallow, it's the model telling you an assumption broke. Route those signals somewhere a human sees them, because they're the earliest warning that reality has diverged from the contract.

See also: the concepts ladder for the reasoning these tools serve, and the debugging playbook for using them under fire.


Part 17. Dictionary.

Data Modeling & Consistency, The Schema Is the Contract That Outlives Everything, Dictionary.

Every term used across the ten lessons of this guide, defined in plain English and arranged roughly alphabetically.
ACID: Atomicity, consistency, isolation, durability, the four guarantees a transactional database provides. Atomicity means a transaction commits fully or not at all; consistency means only valid data is written; isolation means concurrent transactions do not see each other's in progress changes (to a degree controlled by the isolation level); durability means a committed write survives crashes.
Adjacency list: A way to store a tree by giving each node a reference to its parent row. The structure is simple to write and understand but requires recursive queries (or recursive CTEs) to traverse more than one level at a time.
Aggregate: A cluster of related data that changes together, shares a single consistency requirement, and is owned by exactly one transaction or write unit. The canonical example in domain driven design is an Order together with its OrderLines, they must stay consistent as a group, not independently.
Aggregate boundary: The explicit line separating what belongs inside one aggregate from data that is better kept in a separate aggregate. Crossing this boundary means choosing between a distributed transaction (expensive) or eventual consistency (complex); keeping writes inside one aggregate keeps them simple and cheap.
Append only: A modeling style in which facts are only ever inserted, never updated in place. The past remains immutable and fully auditable; current state is derived from the full history.
At least once delivery: A messaging guarantee that a relay or broker will deliver an event at least once, which means duplicates are possible. Consumers must be idempotent to handle them safely.
Attribute: A single fact stored about an entity, mapped to a column in a relational table or a field in a document. "Order total" is an attribute of an Order entity.
Audit log: A record of who changed what data and when. The cleanest audit logs are append only and immutable, they gain new rows but existing rows are never updated or deleted.
Backward compatibility: Evolving a schema or event shape so that existing consumers continue to work without modification. The typical rule is to add optional fields rather than removing or repurposing existing ones.
Backfill: Populating the new column or table introduced during an expand contract migration with data from existing historical rows. Backfills are ideally run in small, throttled batches to avoid locking or overwhelming the database.
BCNF (Boyce Codd Normal Form): A stricter variant of third normal form that addresses certain key anomalies 3NF does not catch. Every determinant in the table must be a candidate key; if any non key column determines part of a key, BCNF is violated.
Bitemporal: A modeling approach that tracks both valid time (when a fact was true in the real world) and transaction time (when the database recorded knowing the fact). A bitemporal model can answer "what did the system believe on date X about a fact that was true during period Y?"
Cardinality: How many of one entity relate to how many of another, one to one, one to many, or many to many. Getting cardinality right is the first step in choosing the correct table structure for a relationship.
Choreography: A saga coordination style where each service simply reacts to events published by the previous step, with no central coordinator orchestrating the sequence. Choreography is loosely coupled but harder to trace and debug than orchestration.
Class table inheritance: A polymorphic storage strategy that keeps a base table for shared columns and adds a separate table per subtype for subtype specific columns. Structure is clean and constraints are strong, but reads that need all columns require a join.
Closure table: A polymorphic tree storage strategy using a separate table that records every ancestor descendant pair in the tree, not just parent child pairs. Ancestry queries are fast and flexible at the cost of additional storage and more complex writes.
Compensating action: An operation that semantically undoes a previously committed saga step when a later step fails. Because the original step already committed, the compensation must be a new write (a credit, a cancellation) rather than a rollback.
Concrete table inheritance: A polymorphic storage strategy that creates a completely separate table for each concrete subtype, duplicating any shared columns. Reads require no joins, but schema changes to shared structure must be applied to every table.
Consistency (ACID): The guarantee that a committed transaction leaves the database in a state that satisfies all defined constraints, triggers, and rules, not an arbitrary or partially applied state.
Cutover: The moment in an expand contract migration when reads (and official authority) are switched from the old shape to the new. A well executed cutover is typically gated behind a feature flag so it can be instantly reversed.
Dedup key: A unique identifier, usually an event ID or idempotency token, that a consumer records in its own store after processing an event, allowing it to detect and safely discard duplicate deliveries.
Deletion anomaly: A data integrity problem in an under normalized schema where removing one fact silently destroys another unrelated fact that happened to share the same row.
Denormalization: Deliberately duplicating or precomputing data to make reads faster, at the explicit cost of having to keep copies in sync. Denormalization is a loan: the interest rate is the operational burden of maintaining consistency between copies.
Derived value: A value that can be computed from other stored data, for example, a subtotal derived from quantity times unit price. A derived value that drifts is merely a stale cache; a source of truth value that drifts is silent corruption.
Destructive lock: A schema change operation (such as adding a NOT NULL column without a default on a large table) that acquires a lock blocking all reads or writes until the operation completes. Zero downtime migrations are designed to sequence around destructive locks.
Dirty read: Reading another transaction's uncommitted data. If that transaction later rolls back, the reader acted on data that never officially existed, a violation only possible at READ UNCOMMITTED.
Document model: A storage model in which data is kept as self contained, nested documents (JSON, BSON, etc.) optimized for reading and writing a whole aggregate in a single operation. Relationships between aggregates require application level joins.
Dual write: Writing the same change to two destinations, for example, the old and new columns during a migration. Dual write is fragile: a crash between the two writes leaves them inconsistent.
Dual write problem: The failure mode that arises when a service writes to a database and then separately publishes an event, and a crash between the two leaves them out of sync. The transactional outbox pattern is the standard fix.
Eager loading: Fetching related data up front in one query (or a small fixed number of queries) so the application does not need to issue a query per row when it accesses that data later. The antidote to the N+1 problem.
Entity: A thing in the domain that you need to store data about, a User, an Order, a Product. In a relational model an entity becomes a table; in a document model it becomes a document or a collection.
Event sourcing: Storing the sequence of state changing events as the primary source of truth, and deriving current state by replaying those events. The history is immutable and fully auditable; rebuilding state from scratch is always possible.
Event versioning: Assigning explicit version identifiers to event schemas so that consumers can detect which shape they are receiving and evolve independently when the shape changes.
Eventual consistency: A model in which replicas, caches, or services are not required to be consistent at the instant of a write but are guaranteed to converge to a consistent state after some finite delay. Tolerating that delay is the price of high availability without distributed transactions.
Exclusive arc: A polymorphic technique that places multiple nullable typed foreign keys on a row (one per possible target type) and enforces with a check constraint that exactly one is non null. It avoids a polymorphic column but widens the table for each new type added.
Expand contract: A safe migration pattern that first adds the new shape alongside the old (expand), runs both shapes in parallel while backfilling and verifying, and finally removes the old shape (contract). Every step is reversible; also called parallel change.
Explicit lock: A deliberately acquired database lock on specific rows or tables, such as SELECT FOR UPDATE, used to serialize access in cases where the isolation level's implicit protection is insufficient.
Feature flag: A runtime configuration switch that toggles a code path or data path on or off without a deployment. In migrations, feature flags gate the cutover so it can be reversed instantly if anything goes wrong.
First normal form (1NF): The baseline normalization rule: each column holds a single atomic value, and there are no repeating groups or multi valued attributes. A table with a comma separated tags column violates 1NF.
Foreign key: A column (or set of columns) in one table that references the primary key of another table. A foreign key is an enforceable promise: the database can reject writes that would leave the reference pointing at a non existent row.
Hard delete: Physically removing a row from the table, reclaiming storage and keeping queries simple. Contrast with soft delete, which merely marks the row.
Idempotency: The property that applying the same operation or delivering the same event more than once produces the same final state as applying it once. Systems built for at least once delivery must be idempotent.
Insertion anomaly: A data integrity problem in an under normalized schema where you cannot record one fact without also inventing an unrelated fact to fill required columns in the same row.
Isolation level: The database setting that controls how much of one concurrent transaction's in progress state is visible to another. Higher levels prevent more anomalies but reduce concurrency; lower levels are faster but expose more inconsistency.
Join table: An intermediary table (sometimes called a bridge or association table) that resolves a many to many relationship into two one to many relationships. A join table typically holds the primary keys of both sides and may carry additional attributes of the relationship itself.
Lazy loading: Deferring the fetch of related data until the moment it is accessed in application code. Convenient to write but dangerous at scale because each access in a loop triggers a new database round trip, causing N+1.
Materialized path: A tree storage strategy where each node stores the full path from the root to itself as a delimited string. Subtree reads are fast (a LIKE prefix query), but moving a node requires updating the stored path for the entire subtree.
Materialized view: A stored, precomputed query result that the database (or an application process) refreshes on a schedule or on write. Reads are fast; the cost is refresh overhead and a configurable staleness window.
MVCC (Multi Version Concurrency Control): An implementation technique in which the database keeps multiple versions of a row so that readers can see a consistent historical snapshot without blocking concurrent writers. Most modern relational databases use MVCC under the hood.
Natural key: A primary key drawn from real world domain data, such as an email address or a government ID. Natural keys carry meaningful information but are risky because real world values can change, be reused, or contain privacy sensitive data.
Nested set: A tree storage strategy that encodes subtree membership by assigning left and right bound integers to each node such that all descendants of a node fall within its bounds. Subtree reads are very fast; inserts and moves require renumbering and are expensive.
Non repeatable read: An anomaly where a transaction reads the same row twice and gets different values because another concurrent transaction committed an update between the two reads.
Normalization: The process of organizing data so that each fact lives in exactly one place, eliminating redundancy form by form. The goal is to ensure that a single update to a fact only needs to touch one row in one table.
N+1 query problem: The performance anti pattern where fetching a list of N rows is followed by one additional query per row to load a related entity, producing N+1 round trips instead of a small fixed number.
Optimistic concurrency: A strategy for preventing conflicting concurrent writes by detecting the conflict at commit time, typically by checking a version column or a hash, rather than acquiring a lock at read time. Works well when conflicts are rare.
Orchestration: A saga coordination style where a central coordinator (an orchestrator service or process) explicitly directs each participant to execute its local step and handles failures by issuing compensating actions. Easier to trace than choreography; introduces a coordinator as a dependency.
Parallel change: Another name for the expand contract migration pattern, emphasizing that the old and new shapes run simultaneously for a period before the old one is retired.
Phantom read: An anomaly where a transaction re executes the same WHERE clause and gets a different set of rows because another concurrent transaction committed an insert or delete that fell inside the clause.
Polyglot persistence: The architectural approach of using different storage technologies, relational, document, key value, graph, time series, for different parts of a system, matching each technology to the access patterns it handles best.
Polymorphic association: A relationship where a single foreign key like reference can point to rows in any of several different entity tables, determined at runtime by a type discriminator column. Flexible but not enforceable with a standard foreign key constraint.
Precomputed aggregate: A stored running total, count, or summary value maintained in the database alongside the raw data to avoid recomputing the aggregate on every read. A precomputed aggregate is a denormalization that trades write overhead for fast read performance.
Primary key: The attribute or minimal set of attributes that uniquely identifies a row in a table. A primary key must be unique, stable (not expected to change), and never reused after a row is deleted.
READ COMMITTED: An isolation level that prevents dirty reads but still allows non repeatable reads and (depending on the engine) phantom reads. It is the default isolation level in many production databases.
READ UNCOMMITTED: The loosest isolation level, which allows transactions to read uncommitted data from concurrent transactions. Rarely used outside of specific diagnostic scenarios because dirty reads can produce nonsensical results.
Read your writes: A consistency guarantee that a client always sees its own most recent writes, regardless of which replica serves the read. Without this guarantee, a client can write data and then read from a replica that has not yet received the write.
Read/write ratio: The proportion of read operations to write operations in a workload. A heavily read skewed ratio is the main signal that selective denormalization or caching is worth the consistency overhead.
Referential integrity: The guarantee, enforced by the database, that every foreign key value points to a row that actually exists in the referenced table. Without it, dangling references accumulate silently.
Relational model: A data model in which facts are stored in normalized tables connected by keys and foreign keys. The relational model is optimized for data integrity, ad hoc querying, and preventing redundancy.
Relationship: A connection between two (or more) entities, characterized by its cardinality and optionality, and typically enforced in a relational schema via a foreign key or a join table.
REPEATABLE READ: An isolation level that forbids dirty reads and non repeatable reads. Behavior on phantom reads varies by database engine; some prevent phantoms at this level using range locks or MVCC, others do not.
Runbook: A written, step by step operational plan for executing a migration or other risky change. A good runbook states the expected outcome of each step, a way to verify it succeeded, and the rollback action to take if it did not.
Saga: A pattern for maintaining correctness across multiple services by breaking a logical transaction into a sequence of local transactions, each publishing an event or message, with compensating actions defined for each step to handle failures downstream.
Schema contract: The durable agreement that a schema and its published events represent to all consuming services and clients. The schema outlives any individual piece of code; breaking it silently causes failures in consumers that were never redeployed.
Second normal form (2NF): A normalization step that eliminates partial dependencies, cases where a non key column depends on only part of a composite primary key. A table with a single column primary key automatically satisfies 2NF.
SERIALIZABLE: The strictest isolation level, which guarantees that the result of concurrent transactions is equivalent to running them in some serial order. Prevents all standard anomalies including write skew, at the cost of reduced concurrency.
Shadow read: A migration verification technique where the application reads from both the old and new data paths and compares results, surfacing any discrepancies before the cutover is made official.
Single table inheritance: A polymorphic storage strategy that places all subtypes in one wide table with nullable columns for subtype specific attributes. Reads require no joins, but the table fills with nulls and constraints cannot be applied per subtype.
Snapshot isolation: An MVCC based isolation level that gives each transaction a consistent snapshot of the data as it existed at the transaction's start time. Prevents dirty, non repeatable, and phantom reads but is susceptible to write skew.
Soft delete: Marking a row as logically deleted, typically by setting a deleted at timestamp, rather than physically removing it. Soft deletes preserve history but impose a performance and correctness cost: every query and unique constraint must account for the deleted flag.
Source of truth: The authoritative, canonical copy of a fact. When a value is duplicated across two places, only one is the source of truth; the other is a derivative that must be kept in sync. If they diverge and neither is designated authoritative, the discrepancy is silent corruption.
Staleness window: The period of time during which a denormalized copy, materialized view, or cache may lag behind the source of truth. The acceptable staleness window is a product decision, not a technical one.
Strong consistency: A model in which every read reflects the most recent committed write, with no lag. Strong consistency is simpler to reason about but typically requires coordination overhead that limits throughput or availability.
Surrogate key: A generated identifier, an auto increment integer or a UUID, used as the primary key instead of any natural value from the domain. Surrogate keys are stable and never carry meaning, which makes them safe from the risks natural keys face.
Temporal data: Data modeled with time as a first class dimension so that historical states can be queried, not just the current state. Temporal modeling distinguishes at minimum between when something was true in the real world and when the system recorded knowing it.
Third normal form (3NF): A normalization step that eliminates transitive dependencies, cases where a non key column determines another non key column. After 3NF, every non key column depends directly and only on the primary key.
Tombstone: A marker left in a store to represent a logically deleted record. In soft delete schemas, the tombstone is a deleted at value; in distributed key value and log structured stores, a tombstone is an explicit deletion record that prevents a deleted key from reappearing during compaction or replication.
Transaction: A group of database operations that commit or roll back as a single atomic unit. Transactions provide the ACID guarantees and are the fundamental building block for maintaining correctness in a relational system.
Transaction time: The time at which the database recorded that it knew a particular fact, distinct from when the fact was actually true in the real world. Tracking transaction time allows a system to reconstruct what its database contained at any past moment.
Transactional outbox: A pattern that solves the dual write problem by writing both the domain change and an outgoing event row in the same local transaction, then using a separate relay process to publish the event. The relay reads the outbox table and forwards rows to the message broker, guaranteeing that a committed change always eventually produces its event.
Unique constraint: A schema level rule that prevents two rows from having the same value for a column or combination of columns. A unique constraint is often a more precise and cheaper tool for preventing a specific conflict than raising the transaction isolation level.
Update anomaly: A data integrity problem in an under normalized schema where the same fact is stored in multiple rows, and changing it in one row without changing the others leaves the database in a contradictory state.
Vacuum: The process by which a database (most notably PostgreSQL) cleans up obsolete row versions created by MVCC. Long running transactions hold back the vacuum horizon, causing table bloat as dead versions accumulate.
Valid time: The period during which a fact was actually true in the real world, independent of when the database recorded it. A salary increase effective January 1 has a valid time start of January 1 even if the record was entered on December 15.
Workload: The full aggregate of access patterns a system executes against the schema, including their relative frequencies and the overall read/write ratio. Understanding the workload is the prerequisite for any denormalization or index decision.
Write skew: A concurrency anomaly where two transactions each read a shared set of rows, each concludes it is safe to write, and their combined writes violate an invariant that neither write violated individually. Write skew is prevented by SERIALIZABLE isolation or by using explicit locks.
Zero downtime migration: A schema change executed without taking the system offline or blocking traffic, typically by following the expand contract pattern, adding the new shape first, backfilling, verifying, then removing the old shape only after traffic has fully moved.
