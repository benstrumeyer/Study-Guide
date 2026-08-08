# Polymorphism, Hierarchies, and Hard Relationships

> **When the relationship won't fit the mold**: some associations refuse to be a clean one-to-many — model them deliberately, pricing the integrity and traversal cost of every option before you commit.

**Tier:** Advanced  ·  **Lesson handle:** A polymorphic relationship modeled three ways (exclusive arc, per-type tables, generic type+id) with each one's integrity cost and enforceability, plus a hierarchy modeled with a chosen technique justified by the dominant traversal pattern.

---

## Intuition

Imagine you're building a commenting system. Users can leave comments on posts. Simple enough — `comment.post_id` references `posts.id`, done.

Then the product manager says: "Actually, users should also be able to comment on photos."

Fine. Two comment types. You add `comment.photo_id` alongside `comment.post_id` and make one nullable when the other is set.

Then: "And on other users' profiles."

Now you have three nullable columns and a rule that exactly one must be set. Your foreign keys are still real, referential integrity is still intact, but the table is getting uncomfortable.

Then: "And on products. And on events. And on groups."

You're standing in front of three doors, and none of them are clean.

**Door one:** keep adding nullable typed columns — you preserve database enforcement but the table grows sideways with every new commentable type, and you need a check constraint that scales with every new column.

**Door two:** create separate comment tables per type (`post_comments`, `photo_comments`, `user_comments`) — clean, fully enforced, but now you have six comment tables and a feature that queries "all comments by this user" needs a UNION across all of them.

**Door three:** store the target as a generic `(commentable_type, commentable_id)` pair — one table, infinitely extensible, but the database cannot enforce the foreign key because it doesn't know at schema time which table `commentable_id` should point to. Integrity moves entirely to your application code.

This is the polymorphic association problem, and it is one of the places where the relational model's strength — explicit, enforceable relationships — meets a genuine design tension. There is no option that gives you everything. Your job as the designer is to understand what each door costs and pick the one whose costs your system can afford.

---

## What's actually happening

### Polymorphic associations: the three shapes

#### Shape 1 — The exclusive arc

The exclusive arc technique keeps a separate, typed foreign key column for each possible target entity, with a constraint that enforces exactly one is populated.

```sql
ALTER TABLE comments ADD COLUMN post_id   BIGINT REFERENCES posts(id);
ALTER TABLE comments ADD COLUMN photo_id  BIGINT REFERENCES photos(id);
ALTER TABLE comments ADD COLUMN profile_id BIGINT REFERENCES profiles(id);

ALTER TABLE comments ADD CONSTRAINT comments_exactly_one_target CHECK (
  (post_id    IS NOT NULL)::INT +
  (photo_id   IS NOT NULL)::INT +
  (profile_id IS NOT NULL)::INT = 1
);
```

The database enforces referential integrity on all three foreign keys fully. If `post_id` is set, the database guarantees that post exists. The check constraint guarantees that exactly one of the three is set, so you cannot accidentally leave a comment pointing nowhere or pointing to two places at once.

The cost is column sprawl. Every new commentable type adds a column to what may already be a high-traffic table. The check constraint must be updated every time a new type is added — which means a schema migration in production. If you have five commentable types today and might have fifteen in a year, the exclusive arc becomes a maintenance burden.

The exclusive arc is the right choice when the set of target types is small, stable, and known at schema design time. If you can enumerate them on one hand and they won't change, the exclusive arc gives you the strongest database-level guarantees with no application-layer integrity work required.

#### Shape 2 — Per-type child tables

Instead of one `comments` table with nullable references, you create a separate table for each relationship.

```sql
CREATE TABLE post_comments (
  id         BIGSERIAL PRIMARY KEY,
  post_id    BIGINT NOT NULL REFERENCES posts(id),
  author_id  BIGINT NOT NULL REFERENCES users(id),
  body       TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE photo_comments (
  id         BIGSERIAL PRIMARY KEY,
  photo_id   BIGINT NOT NULL REFERENCES photos(id),
  author_id  BIGINT NOT NULL REFERENCES users(id),
  body       TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Each table is a clean, fully normalized first-class entity. Every foreign key is enforced. There are no nullable columns at all. The schema is entirely self-documenting — you can look at `photo_comments` and immediately understand what it is and what it connects.

The cost is fragmentation. Any query that needs to work across all comment types — "all comments by user 42", "most recent comments across the platform", "flag this comment for moderation" — must now UNION across every table. That UNION must be updated whenever a new commentable type is added. If your application frequently needs the cross-cutting view, you are now maintaining that view in application code (or as a materialized view) rather than getting it for free from a single table.

Per-type child tables are the right choice when operations on comments almost always happen within a single type context — you're loading the comments for one post, or the comments on one photo, and the cross-cutting view is rare or can be served by a periodic materialized view. Clean structure, zero integrity compromise, and the fragmentation cost is paid only when you actually need to cross the boundaries.

#### Shape 3 — Generic type+id

The generic approach stores a string type discriminator alongside a generic integer ID.

```sql
ALTER TABLE comments ADD COLUMN commentable_type VARCHAR(50) NOT NULL;
ALTER TABLE comments ADD COLUMN commentable_id   BIGINT NOT NULL;

CREATE INDEX ON comments(commentable_type, commentable_id);
```

Now a comment either has `commentable_type = 'post'` and `commentable_id = 42`, or `commentable_type = 'photo'` and `commentable_id = 99`. Any entity in the system can become commentable by adding records with the right type string — no schema migration required.

The critical thing to understand: **the database cannot enforce the foreign key here**. There is no constraint that says "when commentable_type is 'post', commentable_id must reference a row in posts." The database has no mechanism to implement a conditional foreign key across arbitrary tables. The referential integrity guarantee — the database's promise that the referenced row exists — is completely absent.

What this means in practice: when a post is deleted, nothing stops orphaned comments with `commentable_type = 'post'` and the old `commentable_id` from lingering in the table. Your application code must handle the cascade. Your delete logic must know to clean up comments. Your queries must handle the possibility of the referenced row being gone. You must implement the database's job in application code, and application code fails in ways schema constraints never do — a developer forgets a delete path, a background job crashes partway through, a direct database query skips the application layer entirely.

This shape is not wrong. Many successful systems use it. But you must be clear-eyed: you are choosing flexibility over integrity, and you are accepting the obligation to maintain that integrity yourself, everywhere, forever.

Generic type+id is appropriate when the set of commentable types is genuinely open-ended and grows frequently, when the application layer can be trusted to enforce cascades, and when the convenience of not migrating the schema for each new type outweighs the integrity risk. Some frameworks (Active Record's polymorphic associations, Hibernate's `@Any`) are built around this pattern. If you use it, add an application-layer constraint enforcement layer — a service that validates existence before writes and handles cascades on deletes — and document the obligation explicitly.

---

### Relational inheritance: modeling subtypes

Polymorphic associations connect an entity to different *targets*. Relational inheritance models an entity that *is itself* one of several subtypes. Think of a payment system: there are credit card payments, bank transfer payments, and crypto payments. They share common fields (amount, created_at, status) but have type-specific fields (card_last_four vs bank_routing_number vs wallet_address). How do you model this?

The relational model does not have native inheritance. You have three patterns, each a different trade.

```mermaid
classDiagram
    Payment <|-- CreditCardPayment
    Payment <|-- BankTransferPayment
    Payment <|-- CryptoPayment
    class Payment {
        amount
        status
        created_at
    }
    class CreditCardPayment {
        card_last_four
        card_network
    }
    class BankTransferPayment {
        routing_number
        account_suffix
    }
    class CryptoPayment {
        wallet_address
        network_name
    }
```
*The conceptual shape all three patterns below are trying to represent in tables — STI, CTI, and concrete-table inheritance each encode this same hierarchy differently.*

#### Single-table inheritance (STI)

All subtypes share one table with all columns. A `type` discriminator column says which subtype each row is.

```sql
CREATE TABLE payments (
  id              BIGSERIAL PRIMARY KEY,
  type            VARCHAR(30) NOT NULL,   -- 'credit_card', 'bank_transfer', 'crypto'
  amount          NUMERIC(12,2) NOT NULL,
  status          VARCHAR(20) NOT NULL,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  -- credit card specific
  card_last_four  CHAR(4),
  card_network    VARCHAR(20),
  -- bank transfer specific
  routing_number  VARCHAR(20),
  account_suffix  VARCHAR(10),
  -- crypto specific
  wallet_address  VARCHAR(100),
  network_name    VARCHAR(30)
);
```

The table is wide and full of nulls. For any given row, most of the type-specific columns are null. You cannot enforce NOT NULL on subtype columns at the database level because you can't say "this column must be non-null only when type = 'credit_card'" — at least, not cleanly, without a pile of check constraints.

The upside is speed and simplicity. One table means no joins. Queries that operate across all payment types — total revenue, all payments for a user, audit queries — hit a single table. ORM mapping is trivial. Adding a new subtype is just adding columns.

The downside is constraint weakness and cognitive sprawl. As subtypes multiply and each has its own fields, the table becomes a graveyard of nullable columns whose meaning depends on which type you're looking at. Engineers forget which columns belong to which type. The schema stops being self-documenting. Check constraints can enforce some rules, but they're hard to read and maintain.

STI is appropriate for shallow, narrow inheritance — two or three subtypes, few subtype-specific fields, rare additions of new subtypes. It's the right call when the cross-type query dominates and the subtype-specific fields are sparse.

#### Class-table inheritance (CTI)

A base table holds the shared fields. A per-subtype table holds only the subtype-specific fields, joined to the base via a shared primary key.

```sql
CREATE TABLE payments (
  id         BIGSERIAL PRIMARY KEY,
  type       VARCHAR(30) NOT NULL,
  amount     NUMERIC(12,2) NOT NULL,
  status     VARCHAR(20) NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE credit_card_payments (
  payment_id    BIGINT PRIMARY KEY REFERENCES payments(id),
  card_last_four CHAR(4) NOT NULL,
  card_network   VARCHAR(20) NOT NULL
);

CREATE TABLE bank_transfer_payments (
  payment_id     BIGINT PRIMARY KEY REFERENCES payments(id),
  routing_number VARCHAR(20) NOT NULL,
  account_suffix VARCHAR(10) NOT NULL
);
```

The structure is clean. `credit_card_payments` has no nulls — every column is present for a reason. The relationship between tables is explicit and enforced. Adding a new subtype means adding a new table, not adding columns to an existing one. The schema is self-documenting at the table level.

The cost is join overhead. Loading a specific payment requires joining `payments` to the subtype table. Loading all payments and needing to know their subtype-specific fields requires a LEFT JOIN to every subtype table, or a conditional join based on the `type` column. For read-heavy systems where you frequently load the full subtype-specific view of a payment, that join is constant overhead.

CTI is the right call when subtypes have substantial unique fields, when the constraint quality of the subtype-specific tables matters, and when reads within a single subtype dominate over cross-type reads.

#### Concrete-table inheritance

No base table. Each subtype has its own complete, fully independent table.

```sql
CREATE TABLE credit_card_payments (
  id             BIGSERIAL PRIMARY KEY,
  amount         NUMERIC(12,2) NOT NULL,
  status         VARCHAR(20) NOT NULL,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  card_last_four CHAR(4) NOT NULL,
  card_network   VARCHAR(20) NOT NULL
);

CREATE TABLE bank_transfer_payments (
  id             BIGSERIAL PRIMARY KEY,
  amount         NUMERIC(12,2) NOT NULL,
  status         VARCHAR(20) NOT NULL,
  created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  routing_number VARCHAR(20) NOT NULL,
  account_suffix VARCHAR(10) NOT NULL
);
```

No joins at all. Each table is clean and fully constrained. Reads within a subtype are as fast as they can possibly be.

The cost is duplicated structure and fragmented cross-type queries. The shared columns (amount, status, created_at) exist in every table. If you need to add an `idempotency_key` column to all payments, you're running the migration on every subtype table. A query for "all payments by user 42" is a UNION across every table. A foreign key from another table pointing to "any payment" cannot be enforced — you're back in polymorphic association territory.

Concrete-table inheritance is most appropriate when subtypes are truly independent entities that happen to share a few fields by coincidence, when within-type operations completely dominate, and when the cross-type view is rarely or never needed.

---

### Hierarchies and graphs: modeling trees

Trees are everywhere — categories, organizational charts, comment threads, file systems, geographic regions, bill-of-materials. Every tree in a relational database faces the same problem: a table is a flat set of rows, but a tree has depth. The question is how to encode that depth in a form the database can query efficiently.

There are four classical techniques, each trading differently against the dominant operations: read a subtree, write (insert/move) a node, and ask ancestry questions.

#### Adjacency list

The simplest encoding. Each node stores its parent's ID.

```sql
CREATE TABLE categories (
  id        BIGSERIAL PRIMARY KEY,
  parent_id BIGINT REFERENCES categories(id),
  name      VARCHAR(100) NOT NULL
);
-- Root nodes have parent_id = NULL
```

The structure is intuitive and closely mirrors how humans think about trees. Inserting a node is a single INSERT. Moving a node to a new parent is a single UPDATE. The schema is tiny and self-contained.

The traversal problem: reading a subtree requires a recursive query. SQL supports this with common table expressions (CTEs), but the recursion depth is limited by the database, and on very deep trees or hot read paths, recursive traversal can become expensive. Loading the full hierarchy for an e-commerce category tree with thousands of nodes means a recursive CTE that starts at the root and walks down level by level.

Adjacency list is the right starting point for trees that are shallow or infrequently traversed, or when write operations (inserts and moves) are frequent and reads are occasional. It is also the right encoding to start with when you're uncertain about the dominant access pattern — it's easy to understand and easy to migrate away from later.

#### Materialized path

Each node stores the full path from the root to itself as a string.

```sql
ALTER TABLE categories ADD COLUMN path TEXT NOT NULL;
-- path for root 'Electronics' might be '/1'
-- path for 'Laptops' under it: '/1/42'
-- path for 'Gaming Laptops' under that: '/1/42/99'

-- All nodes under 'Laptops':
SELECT * FROM categories WHERE path LIKE '/1/42/%';
```

Subtree reads become a simple prefix query — fast with the right index (a B-tree index supports prefix LIKE queries). Depth of any node is computable from the number of separators in the path. Finding all ancestors is a path parse.

The fragility is in moves. When you move a node, every descendant's path must be updated. Moving the "Laptops" category to a different parent doesn't just change one row — it changes every row in the subtree. On a large tree with a frequently-moved node, this is a costly write amplification. If a move operation crashes partway through, you can end up with a partially re-pathed tree in an inconsistent state. Path strings can also get long on deep trees and must be sized accordingly.

Materialized path is ideal for trees that are read far more often than written, where subtree queries are the dominant access pattern, and where moves are rare. Category trees in e-commerce catalogs are a classic fit — the structure changes infrequently, but the category page needs to show all descendants efficiently.

#### Nested set

Each node is assigned a left and right number such that a node's subtree is represented by all nodes whose left and right values fall within the node's own left and right bounds.

```sql
ALTER TABLE categories ADD COLUMN lft INT NOT NULL;
ALTER TABLE categories ADD COLUMN rgt INT NOT NULL;

-- All nodes under a given node (the subtree):
SELECT * FROM categories 
WHERE lft BETWEEN :node_lft AND :node_rgt;

-- All ancestors of a given node:
SELECT * FROM categories
WHERE lft < :node_lft AND rgt > :node_rgt;
```

Both subtree reads and ancestry queries are pure range queries — no recursion, no string matching, no extra tables. With an index on `(lft, rgt)` these are fast regardless of tree depth.

The cost is write complexity. When you insert a node or move one, you must renumber the left and right values for potentially large portions of the tree. Inserting a single node into the middle of a large tree requires updating every row to the right of the insertion point. This typically requires a table lock or a very careful gap-maintenance strategy, and concurrent writes to the tree become a bottleneck. On trees that change frequently, nested set becomes a write-performance nightmare.

Nested set is the right choice for read-heavy, write-rare trees where subtree and ancestry queries are performance-critical. It was more popular when databases lacked recursive CTE support; today, the trade is harder to justify unless your query patterns genuinely demand the fastest possible subtree reads.

#### Closure table

A separate table stores all ancestor-descendant pairs, including self-referential pairs (each node is its own ancestor at depth zero).

```sql
CREATE TABLE category_paths (
  ancestor_id   BIGINT NOT NULL REFERENCES categories(id),
  descendant_id BIGINT NOT NULL REFERENCES categories(id),
  depth         INT NOT NULL,
  PRIMARY KEY (ancestor_id, descendant_id)
);

-- All nodes under 'Laptops' (id=42):
SELECT c.* 
FROM categories c
JOIN category_paths cp ON cp.descendant_id = c.id
WHERE cp.ancestor_id = 42 AND cp.depth > 0;

-- All ancestors of node 99:
SELECT c.*
FROM categories c
JOIN category_paths cp ON cp.ancestor_id = c.id
WHERE cp.descendant_id = 99 AND cp.depth > 0;
```

Every query — subtree, ancestors, depth, path — is a simple join against the closure table. No recursion, no string parsing, no range arithmetic. Moves are handled by deleting the affected path rows and inserting the new ones — a set-based operation that is complex to implement correctly but does not touch the main `categories` table structure at all.

The cost is storage and insert complexity. Inserting a node requires computing its full ancestry and inserting one path row per ancestor. For a deep tree, a single insert creates many path rows. The closure table is larger than the tree table. The insert logic is more complex than the other techniques.

Closure table is the most flexible technique. It handles all access patterns reasonably well. It is the right choice when you need both efficient subtree reads and efficient ancestry queries, when the tree is written occasionally but read frequently, and when move operations need to be clean set-based updates rather than recursive renumbering.

---

### Choosing by workload

This is the only honest way to pick. Ask three questions:

**What is the dominant read pattern?** If you mostly read subtrees (give me all descendants of this node), materialized path and closure table are both strong. If you mostly ask ancestry questions (give me the full path to root for this node), closure table and materialized path both handle it. If both subtree and ancestry queries are common, closure table wins.

**How often do writes happen, and are moves common?** Adjacency list handles moves trivially — one UPDATE. Closure table handles them cleanly with a delete-and-reinsert. Materialized path handles moves with a bulk UPDATE of all descendants' path strings. Nested set handles moves with a global renumbering that is painful under concurrency. If moves are frequent, avoid nested set and weigh materialized path with caution.

**What depth are your trees?** Adjacency list with recursive CTE traversal becomes expensive on deep trees with frequent reads. If your tree is bounded to a known shallow depth (like a three-level category hierarchy), even the adjacency list may be fast enough with careful querying.

The same framework applies to the polymorphism choice: ask what your dominant access pattern is (within one type vs cross-type), how often new commentable types will be added, and how much you can trust your application layer to enforce integrity the database cannot.

---

## The workflow (copy this)

1. **Name the relationship honestly.** Write it in plain English: "A comment belongs to exactly one of: a post, a photo, or a profile." Or: "A category contains zero or more subcategories." If you cannot write it cleanly in one sentence, the entity model may be wrong — you may need to introduce a new entity.

2. **Check whether a new entity resolves it.** Before reaching for a polymorphic pattern, ask whether you're actually missing an entity. "A Commentable is anything that can receive comments" — can you model that as a first-class entity? Sometimes what looks like a polymorphic association is actually a missing abstraction. If you can give the shared concept a name and meaningful fields, model it as an entity with a standard foreign key.

3. **If it's genuinely polymorphic, enumerate the options.** For associations: exclusive arc, per-type tables, generic type+id. For inheritance: STI, CTI, concrete tables. Write them down. Don't just pick the first one that comes to mind.

4. **Price the integrity cost of each option.** For each option, answer: "What can the database enforce? What must the application enforce? What happens if the application enforcement fails?" This is not hypothetical — application enforcement will fail eventually. Price that failure honestly.

5. **Price the traversal cost of each option.** For hierarchies: which queries are on the hot path? How deep is the tree? How often does it change? Map each technique to the cost it imposes on your dominant operation.

6. **Pick the option whose costs you can afford.** Not the perfect option — there isn't one. The one whose specific weaknesses your system's access pattern, team discipline, and operational tooling can absorb.

7. **Document the choice and its obligations.** If you chose generic type+id, write in the schema comments what integrity the application layer is responsible for. If you chose materialized path, write where the re-path-on-move logic lives. The obligation that isn't written down will be forgotten by the next engineer.

8. **Verify with the artifact.** Produce the three-way polymorphism model and hierarchy model (see below). If you can't fill in the artifact cleanly, you haven't made a real decision yet.

---

## Produce the artifact

```
==========================================================================
POLYMORPHIC RELATIONSHIP ANALYSIS
==========================================================================

Relationship being modeled:
  A [comment] can belong to one of: [post | photo | profile]
  (write the natural-language sentence here)

----------------------------------------------------------------------
Option A: Exclusive Arc
----------------------------------------------------------------------
Schema sketch:
  comments.post_id    BIGINT REFERENCES posts(id)     -- nullable
  comments.photo_id   BIGINT REFERENCES photos(id)    -- nullable
  comments.profile_id BIGINT REFERENCES profiles(id)  -- nullable
  CHECK (exactly one of the above is non-null)

DB enforces:        YES — all three FKs are real; CHECK ensures exactly one
Application must:   Update CHECK constraint when new types are added
Integrity failure mode: Schema migration missed → no new type supported
Appropriate when:   Target types are small in number, stable, known at design time

----------------------------------------------------------------------
Option B: Per-Type Tables
----------------------------------------------------------------------
Schema sketch:
  post_comments   (post_id FK, author_id FK, body, ...)
  photo_comments  (photo_id FK, author_id FK, body, ...)
  profile_comments(profile_id FK, author_id FK, body, ...)

DB enforces:        YES — each table has its own fully enforced FK
Application must:   UNION across tables for cross-type queries
Integrity failure mode: New type added without routing "all comments" queries
Appropriate when:   Within-type operations dominate; cross-type is rare/offline

----------------------------------------------------------------------
Option C: Generic type+id
----------------------------------------------------------------------
Schema sketch:
  comments.commentable_type  VARCHAR(50) NOT NULL  -- 'post', 'photo', 'profile'
  comments.commentable_id    BIGINT NOT NULL
  INDEX (commentable_type, commentable_id)

DB enforces:        NO — no FK possible across arbitrary tables
Application must:   Validate existence on write; handle cascades on delete
Integrity failure mode: Orphaned comments after delete; stale references
Appropriate when:   Type set is open-ended and grows frequently; team discipline high

----------------------------------------------------------------------
CHOSEN OPTION: [A / B / C]
REASON: [dominant access pattern + integrity tolerance]
NEW-TYPE COST: [what must change when a new commentable type is added]
==========================================================================


==========================================================================
HIERARCHY / TREE ANALYSIS
==========================================================================

Hierarchy being modeled:
  [categories] where each node can have [zero or more] children
  Max expected depth: [N]
  Estimated size: [rows]

Dominant operations (rank 1=most frequent):
  [ ] Read full subtree (all descendants of a node)
  [ ] Read ancestors / path to root
  [ ] Insert new node
  [ ] Move node to new parent
  [ ] Query depth of a node

----------------------------------------------------------------------
Options considered:
----------------------------------------------------------------------
Adjacency list:
  Write cost: LOW (single INSERT / UPDATE)
  Subtree read: recursive CTE — acceptable at shallow depth
  Move cost: single UPDATE
  Choose when: writes frequent, depth shallow, traversal occasional

Materialized path:
  Write cost: MEDIUM (path string maintained on every change)
  Subtree read: fast prefix index scan
  Move cost: HIGH (bulk UPDATE of all descendant paths)
  Choose when: read subtrees dominate; moves are rare

Nested set:
  Write cost: HIGH (global renumber on insert or move)
  Subtree read: FAST (range query, no recursion)
  Move cost: VERY HIGH (table-wide renumber, lock-heavy)
  Choose when: read-only or read-heavily, moves nearly never happen

Closure table:
  Write cost: MEDIUM (insert one path row per ancestor)
  Subtree read: FAST (join, no recursion)
  Ancestry read: FAST (join, no recursion)
  Move cost: MEDIUM (delete old paths, insert new paths for subtree)
  Choose when: both subtree and ancestry queries are frequent

----------------------------------------------------------------------
CHOSEN TECHNIQUE: [adjacency list / materialized path / nested set / closure table]
REASON: [which operations dominate + depth/size considerations]
MOVE HANDLING: [describe where and how node moves are handled]
INTEGRITY NOTE: [any referential integrity considerations]
==========================================================================
```

---

## Pitfalls

**Pitfall 1: Generic type+id with no integrity guard**
The tell: the `commentable_type` / `commentable_id` columns exist, the index exists, but there is no application service that validates the referenced row exists before writing and no cascade logic that cleans up on delete. The first time an engineer deletes a post without knowing about comments, you have orphaned comment rows that silently return null data to the UI or blow up with null pointer errors in the application.
Fix: treat the generic type+id pattern as a contract, not just a convenience. Write a validation layer that runs on every comment insert. Write explicit cascade handlers for every commentable type — either a trigger, a service method that wraps deletes, or a background cleanup job that is tested on every new type addition. Document the obligation in the schema itself with a comment. If your team cannot maintain that discipline, use the exclusive arc instead.

**Pitfall 2: Single-table inheritance turning into a null swamp**
The tell: you started with three subtypes and eight nullable columns. Two years later there are eleven subtypes and forty nullable columns. Engineers debate what `metadata_json` means across different types. A new hire cannot read the table and understand what any row is. Constraint enforcement is a pile of barely-maintained check constraints.
Fix: when a STI table starts feeling like a catch-all, evaluate a migration to CTI. The base table keeps the shared columns; each subtype table holds only the columns that belong to it. The migration is non-trivial but the structural clarity is worth it. The time to do this is before the table reaches the point where no one understands it — use rung 6's temporal change thinking to plan the migration safely with expand-contract.

**Pitfall 3: Adjacency list with deep recursive reads on a hot path**
The tell: the tree is several hundred nodes deep, a hot API endpoint loads the full path to root for every item in a list, and the query plan shows a recursive CTE running on every request. Response times scale with tree depth.
Fix: either bound your tree depth by design (most domain trees are naturally shallow), add a closure table alongside the adjacency list for the specific ancestry query that is hot (a hybrid is valid — adjacency list for writes, closure table for reads), or pre-compute the path as a materialized path column that is updated on writes. The key is to recognize that recursive traversal on a hot read path is not free and to measure it before the tree grows large.

**Pitfall 4: Nested set under heavy writes**
The tell: an e-commerce catalog is modeled with nested set because the subtree reads seemed important. Products are added and removed constantly. Every insert requires an UPDATE on a potentially large slice of the table's lft/rgt values. Under concurrent writes, this serializes heavily. DBA escalations start arriving about table lock contention.
Fix: for trees with non-trivial write rates, nested set is almost always the wrong choice. Migrate to materialized path (if moves are rare) or closure table (if both reads and writes matter). The "fast subtree reads" benefit of nested set is real but only pays off when writes are genuinely rare — think taxonomy trees that are set up once and read millions of times, not catalog trees that change daily.

**Pitfall 5: Materialized path without re-path-on-move handling**
The tell: the application moves a category from one parent to another. The code updates the `parent_id` correctly but does not update the `path` column on the node or any of its descendants. The `parent_id` says the node is under "Electronics" but the `path` says it's still under "Clothing". Subtree queries using the path now return wrong results silently.
Fix: moves must be an atomic operation that updates both `parent_id` and every descendant's `path` in a single transaction. This is non-negotiable — partial path updates are silent corruptions. Encapsulate the move logic in a single service method or stored procedure that handles the re-path in one operation. Consider whether the complexity of maintaining this atomicity is worth the materialized path benefits versus the simpler write semantics of a closure table.

**Pitfall 6: Modeling a bad entity split as a hard relationship**
The tell: you have a `vehicles` table and an `electric_vehicles` table and the relationship between them is causing all the polymorphism pain you're now trying to solve. But the core issue is not the relationship — it's that "vehicle" and "electric vehicle" are not two distinct entities; they are the same entity with different attribute sets. The polymorphism pain is a symptom of a wrongly split entity.
Fix: before reaching for any of the polymorphic techniques, ask whether the polymorphism is real or artificial. Real polymorphism: a comment that targets different independent entity types with no shared identity. Artificial polymorphism: a product and a digital product that are really just one entity with optional fields. If the relationship is artificial, collapse the split and model it as relational inheritance instead of a polymorphic association. The choice of STI vs CTI vs concrete-table is then a style and performance decision rather than a structural one.

---

## Terms used

- **Polymorphic association** — a relationship where a row can reference one of several different entity types, rather than a single fixed target table.
- **Exclusive arc** — a polymorphic technique using multiple nullable typed foreign keys with a constraint enforcing that exactly one is set. Preserves database-level referential integrity at the cost of column sprawl.
- **Referential integrity** — the guarantee that every foreign key points to a row that actually exists; the database's promise that referenced data is real.
- **Foreign key** — a column that references a primary key in another table, enforcing that the referenced row exists.
- **Single-table inheritance (STI)** — storing all subtypes in one wide table with a type discriminator column; fast cross-type reads, weak per-subtype constraints, prone to null column sprawl.
- **Class-table inheritance (CTI)** — a base table joined to per-subtype tables via a shared primary key; clean structure and enforced subtype constraints, at the cost of joins for full subtype reads.
- **Concrete-table inheritance** — a fully independent table per concrete subtype with no shared base table; no joins within a type, but cross-type queries require UNIONs and shared structural columns are duplicated.
- **Adjacency list** — a tree encoded by having each node store its parent's ID; simple writes, but subtree reads require recursive traversal.
- **Materialized path** — a tree where each node stores the string path from root to itself; fast prefix-based subtree reads, but moves require bulk-updating all descendant paths.
- **Nested set** — a tree encoding where each node has left and right bound values that define its subtree membership; fast subtree and ancestry reads as range queries, but insert and move operations require renumbering large portions of the table.
- **Closure table** — a separate table storing all ancestor-descendant pairs; enables fast, join-based subtree and ancestry queries with clean set-based move operations, at the cost of extra storage and insert complexity.
- **Workload** — the aggregate of access patterns and their relative frequencies; the primary signal for choosing between data structure options.
- **Access pattern** — the specific query or mutation a feature issues against the schema; the unit of workload.
- **Entity** — a distinct thing in the domain that you store data about; becomes a table or document in the schema.
- **Relationship** — a modeled connection between entities, characterized by its cardinality and optionally enforced by a foreign key or check constraint.

---

## Going deeper

**Read:** The original description of the nested set model and the closure table pattern appear in Joe Celko's work on trees and hierarchies in SQL — the core ideas are qualitative and worth reading for the mental model even if the specific SQL has evolved. Martin Fowler's *Patterns of Enterprise Application Architecture* covers single-table, class-table, and concrete-table inheritance as named patterns (he calls them Table Per Hierarchy, Table Per Class, and Table Per Concrete Class).

**Practice:** Take a domain you know well that has a natural hierarchy — a file system, an org chart, a product category tree. Model it with all four techniques. Write the queries for the three dominant operations against each. Measure on real data if you can, or reason through the query plan for each. You will develop intuition for which technique's costs are real and which are theoretical on your actual data sizes.

**Practice:** Find an existing system that uses the generic type+id polymorphic pattern (Rails applications often do). Trace every place that must enforce integrity — the existence check on write, the cascade on delete, the handling of stale references in read paths. Map the obligations that the database doesn't enforce. This exercise builds respect for the maintenance cost of the approach.

**Bridge to Rung 8:** Everything in this lesson has assumed single-writer, single-system correctness — the database is one thing and you're asking it to enforce your model's rules. Rung 8 breaks that assumption. When you have concurrent writers, even a perfectly modeled schema can produce incorrect data if two transactions each read the same state and write based on what they saw. The polymorphic patterns here have a subtler concurrency problem: the generic type+id pattern loses not just referential integrity but also the database's ability to provide row-level locking against the referenced entity. Rung 8 will give you the vocabulary — dirty reads, non-repeatable reads, write skew, isolation levels — to reason about what happens when the single-writer assumption breaks, and how to choose the right isolation level for operations that touch the kinds of models you just learned to design.
