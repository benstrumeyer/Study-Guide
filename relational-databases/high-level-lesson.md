# Relational Databases: A 10-Level Mini-Course

Relational databases store data as named, typed tables, and SQL is the declarative language for slicing, filtering, joining, and mutating them. This course takes you from "I can write a SELECT" to "I understand how Postgres actually works under the hood": query planning, indexing, transaction isolation, locking and MVCC, replication, safe schema evolution, and change data capture. By Level 10 you'll be able to reason about a production Postgres system the way an engineer who has debugged one in anger does — not just write queries, but predict how they'll perform, fail, and interact with concurrent traffic.

Each level builds on the last: types and filtering (L1) become joins across tables (L2), which expose why normalization matters and how naive ORM code destroys performance (L3). Then we add analytical power (window functions, CTEs, L4) and make it fast (indexing and query planning, L5). From there we go under the hood of concurrency: isolation levels and phantom reads (L6), deadlocks and MVCC (L7), replication lag and vacuum (L8). Finally we tackle two production-engineering skills: changing a live schema safely (L9) and streaming every mutation out of the database in real time (L10).

**How to use this lesson:** Read it top to bottom once for the throughline, then treat it as a reference — jump to any level when you want to go deep on that topic. Ask questions out loud as you go; each level is self-contained enough to discuss on its own, but later levels assume you've internalized the vocabulary from earlier ones (PK/FK from L2, MVCC from L6/L7, WAL from L8/L10).

## The 10-Level Map

| Level | Topic | Capability |
|---|---|---|
| 1 | SQL query sandbox | Read a schema, understand column types as contracts, write SELECT/WHERE/ORDER BY queries |
| 2 | Join visualizer | Understand PK/FK relationships and the row-survival difference between INNER and LEFT JOIN, plus GROUP BY aggregation |
| 3 | Normalization & N+1 | Recognize normal forms, spot the N+1 anti-pattern, fix it with a JOIN |
| 4 | Window functions, CTEs, leaderboard | Compute per-row rankings and running totals without collapsing rows; use CTEs (including recursive) to structure complex queries |
| 5 | Index types & query planning | Choose the right index type/shape and read EXPLAIN ANALYZE to verify it worked |
| 6 | Isolation levels & phantom reads | Understand transaction isolation levels and how MVCC snapshots prevent (or allow) anomalies |
| 7 | Deadlocks & lock-ordering | Diagnose a deadlock, understand Postgres's detection mechanism, and fix it with consistent lock ordering |
| 8 | Replication lag & read-your-writes | Understand streaming replication, the stale-read hazard it creates, and how to guarantee read-your-writes; understand vacuum/bloat |
| 9 | Expand/contract migration | Change a live schema without breaking any running version of the application |
| 10 | CDC pipeline from the WAL | Tap the write-ahead log to stream every mutation to downstream systems in real time |

---

## Level 1 — SQL Query Sandbox

**Capability:** Read a schema and understand column types as contracts; write SELECT/WHERE/ORDER BY queries confidently.

**Concepts in this level's cluster:** schema, column types (`numeric`, `timestamptz`, `uuid`), `SELECT`/`WHERE`/`ORDER BY`, declarative querying, `EXPLAIN`.

### Teaching

A relational database is a set of named, typed tables, and every query you write runs against a **schema** — the declaration of those tables and their column types. The types aren't decoration; they're a contract the engine enforces on your behalf, and getting them right at design time avoids entire categories of bugs later:

- **`numeric(10, 2)`** stores *exact* decimal values. This matters enormously for money: floating point (`float`/`real`) uses IEEE-754 binary representation, so `0.1 + 0.2` is not exactly `0.3`. Rounding error that's invisible in a demo becomes a real accounting discrepancy at scale. Rule of thumb: any monetary amount is `numeric`, never `float`.
- **`timestamptz`** ("timestamp with time zone") stores a UTC instant internally and converts to the session's timezone only for display. Plain `timestamp` (no timezone) drops the offset entirely — which causes silent corruption the moment your server's timezone changes or your users span regions, because two different clients could write the "same" wall-clock time meaning two different instants. Default to `timestamptz`.
- **`uuid`** is a 128-bit random identifier. It avoids the "sequential leak" problem of an auto-incrementing integer `serial` key (an attacker or competitor can infer your row count and creation order from consecutive IDs) and lets you generate valid primary keys in multiple places — different servers, offline clients — without any central coordination. That property matters a lot the moment you have more than one place minting new rows.

With types in place, the `SELECT` statement is the everyday workhorse, built from three clauses you'll use constantly:

- **`SELECT <columns>`** picks which columns come back (or `*` for all of them).
- **`WHERE <predicate>`** filters rows: the engine evaluates the predicate independently for every row and keeps only the ones where it's true. This works intuitively across types — string equality, numeric comparison (`amount > 100`), and even timestamp range comparisons (`placed_at >= '2024-04-01'`), because Postgres understands the semantics of each type it stores.
- **`ORDER BY <column> [DESC]`** sorts the result. This one has a subtlety worth internalizing early: *without* `ORDER BY`, the database makes zero guarantee about row order — even if a table "looks" stable in your testing, that's an accident of storage layout, not a guarantee, and it can change between runs or Postgres versions.

The declarative nature of SQL is the deeper idea here: you describe *what* rows you want (a WHERE predicate, a sort order), not *how* to retrieve them (which pages to scan, which index to use). That "how" is the job of Postgres's query planner — and the tool for looking under that hood is `EXPLAIN` (prefixing any SELECT with it, or `EXPLAIN ANALYZE` to actually execute the query and see real numbers). It shows you which indexes the planner chose and how its row-count estimates compared to what actually happened. This is the tool you reach for the instant a query is slower than you expect — a habit that pays off for the rest of this course, since planning and indexing come back hard in Level 5.

**Prove it:** Build (or use) a sandbox with a seeded `orders` table and preset queries covering: no filter with descending sort, two equality conditions combined with AND, a single-customer filter with ascending sort, a numeric comparison (`> $100`), a `timestamptz` range filter, and a plain equality filter. For each, confirm the returned rows and column types (Postgres reports each column's underlying type OID) match what the WHERE/ORDER BY clauses predict.

---

## Level 2 — Join Visualizer

**Capability:** Understand PK/FK relationships and the row-survival difference between INNER and LEFT JOIN; use GROUP BY with aggregates correctly.

**Concepts in this level's cluster:** primary key, foreign key, INNER JOIN, LEFT JOIN (LEFT OUTER JOIN), GROUP BY, aggregate functions (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`), `COALESCE` for NULL handling.

### Teaching

A **primary key** (e.g., `id serial PRIMARY KEY`) is a column guaranteed unique within its table. Postgres auto-creates a B-tree index on it, so looking up a row by PK is O(log n) rather than a full scan. A **foreign key** (`customer_id integer REFERENCES customers(id)`) is a constraint that tells Postgres "this value must exist in the referenced column." This does two things at once: it prevents orphaned rows (you literally cannot insert an order for a nonexistent customer — Postgres rejects the insert), and it documents the relationship directly in the schema rather than in a comment or in application code.

Joins are how you traverse that FK relationship in a query, and the single most important thing to internalize is *which rows survive*:

- **INNER JOIN** evaluates the `ON` predicate for every combination of left-table and right-table rows and keeps only the ones where it's true. A customer with zero orders simply disappears from the result — there's no matching row to pair it with, so it's excluded entirely.
- **LEFT JOIN** (a.k.a. LEFT OUTER JOIN) does the same matching, but never drops a left-table row. If a customer has no matching order, that customer still appears once, with `NULL` in every column that came from the right table. Think of it as "give me everything on the left, decorated with a match from the right if one exists."

This distinction is the number one thing to get right when writing a join: ask yourself "do I want rows from the left table that have no match?" If yes, LEFT JOIN; if you only want matched pairs, INNER JOIN.

**GROUP BY** partitions a result set into groups sharing the same value(s) in specified columns, and aggregate functions (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) then compute one summary value per group, collapsing many rows into one. The place people get tripped up: if you LEFT JOIN before grouping, a customer with no orders contributes one row where every joined column is `NULL`. `SUM(amount)` over that group correctly returns `NULL` (not 0) because SQL aggregates ignore NULLs and "no rows summed" is different from "summed to zero" — so you wrap it in `COALESCE(SUM(amount), 0)` to turn that NULL into a meaningful zero for display.

A second, subtler gotcha: `COUNT(o.id)` versus `COUNT(*)` behave differently in a LEFT JOIN + GROUP BY. `COUNT(o.id)` counts non-NULL values of that specific column — so a customer whose only "row" is the LEFT JOIN's NULL-filled phantom row correctly counts as 0 orders. `COUNT(*)` counts *rows*, including that NULL-filled phantom row, and would incorrectly report 1. Whenever you're counting "how many child rows does this parent have" after a LEFT JOIN, count a column from the child table that can't be NULL for a real row (typically its PK), not `*`.

**Prove it:** Seed a customers/orders pair where one customer has zero orders. Confirm INNER JOIN excludes that customer entirely, LEFT JOIN includes them with NULL order fields, and a LEFT JOIN + GROUP BY with `COUNT(order.id)` and `COALESCE(SUM(order.amount), 0)` reports 0 orders / $0 spend for them rather than NULL or an inflated count.

---

## Level 3 — Normalization & the N+1 Problem

**Capability:** Recognize normal forms and apply them; recognize the N+1 query anti-pattern in ORM code and fix it with a JOIN.

**Concepts in this level's cluster:** 1NF, 2NF, 3NF, deliberate denormalization, B-tree indexes on foreign keys, the N+1 problem, query count as a performance metric.

### Teaching

**Normalization** organizes data so each fact lives in exactly one place. The canonical failure mode without it: a flat table where every row (say, a blog post) repeats the author's name, email, and bio. Change the author's bio and you must find and update every one of their post-rows — miss one and your data now lies about itself.

The normal forms formalize progressively stricter versions of "no redundant, unstable duplication":

- **1NF** — every column holds one atomic value; no comma-separated lists crammed into a single cell.
- **2NF** — no partial dependency: every non-key column depends on the *whole* primary key, not just part of it. This only bites when you have a composite (multi-column) key.
- **3NF** — no transitive dependency: non-key columns depend on the key, not on each other. In a flat `posts` table, `author_bio` depends on `author_email`, and `author_email` depends on the post's `id` only indirectly (through the author) — that chain (`id → author_email → author_bio`) is transitive, and it breaks 3NF.

The fix for the flat-table example: pull `author_name`, `author_email`, `author_bio` into their own `authors` table, keep only `author_id` as a foreign key on `posts`, and add a `UNIQUE` constraint on `authors.email` so the database itself enforces that no two rows describe the same person. Now `author_bio` is stored exactly once, and changing it is a single-row update.

It's worth naming the exception explicitly: **deliberate denormalization** is choosing to duplicate a fact anyway, usually in analytical/read-heavy workloads where joins are expensive relative to storage and the data rarely changes. The key word is *deliberate* — you do it as a conscious performance tradeoff with eyes open, not because you never normalized in the first place.

Indexes connect directly to this: without an index, `WHERE author_id = 42` forces Postgres to read every row in the table (a **sequential scan**). With a B-tree index on `author_id`, it navigates the index tree in O(log n) steps instead. Crucially, a foreign key constraint does *not* automatically create an index on the referencing column — you add that yourself. This matters a lot for what comes next, because the N+1 pattern pays that per-lookup cost over and over.

**The N+1 problem** is what happens when application code forgets that a relationship should be traversed with one query instead of many. The classic ORM shape:

```
const authors = await Author.findAll();       // 1 query
for (const a of authors) {
  const posts = await a.getPosts();            // 1 query per author!
}
```

With 3 authors that's 4 total queries (1 + N). ORMs generate this pattern silently, and it's invisible in development with a handful of rows — but the query count scales linearly with the number of parent rows, so in production with 50,000 authors it becomes 50,001 queries and the endpoint times out. This is a textbook case of something that looks fine in a demo and only surfaces under real load.

**The fix is a JOIN**:

```sql
SELECT a.id, a.name, p.id, p.title
FROM authors a
JOIN posts p ON p.author_id = a.id
ORDER BY a.id, p.id;
```

One round trip. Postgres fetches both tables and matches rows in a single execution; the application then does a trivial in-memory grouping pass on the flat result by `author_id`. The number of SQL round-trips is a first-class performance metric you should watch — `pg_stat_statements` (a Postgres extension that tracks execution counts per query shape) is the fastest way to catch N+1 in a running app: look for a query with a very high `calls` count and low `mean_exec_time` per call — that combination is the fingerprint of a loop firing the same query shape over and over. ORM query logging (Prisma's `log: ['query']`, Sequelize's `logging: console.log`, Drizzle's built-in logging) makes the pattern obvious the moment you read the log in development.

**Prove it:** Build the same logical result three ways — a flat denormalized table (queryCount 1, but redundant data), the N+1 pattern (queryCount = 1 + N), and a JOIN (queryCount always 1) — and confirm the query counts empirically, side by side.

---

## Level 4 — Window Functions, CTEs & Leaderboard

**Capability:** Compute per-row rankings, partitioned rankings, and running totals without collapsing the result set; use CTEs — including recursive ones — to structure complex queries.

**Concepts in this level's cluster:** window functions and the `OVER` clause, `ROW_NUMBER`/`RANK`/`DENSE_RANK`, `PARTITION BY`, running aggregates with frame clauses, CTEs (`WITH`), recursive CTEs (`WITH RECURSIVE`).

### Teaching

A regular `GROUP BY` collapses many rows into one summary row per group — the individual rows disappear. **Window functions** let you compute something that looks *across* other rows while keeping every original row intact: think of adding columns to the right of every row — this row's overall rank, its rank within its own group, its running cumulative total — without losing anyone from the output. The `OVER (...)` clause is what defines the "window": the set of rows the function is allowed to look at while computing the value for the current row. No `OVER` clause means a plain aggregate that collapses rows; adding `OVER` turns it into a window function that preserves them.

Three ranking functions look similar but handle ties completely differently — and getting this wrong is a very common bug:

| Function | Ties | Gap after tie |
|---|---|---|
| `ROW_NUMBER()` | assigns unique numbers arbitrarily | no gap |
| `RANK()` | ties share the same number | *skips* the next rank(s) |
| `DENSE_RANK()` | ties share the same number | no gap |

Concretely, scores `[450, 450, 420, 390, 390]` yield `ROW_NUMBER`: 1,2,3,4,5; `RANK`: 1,1,3,4,4; `DENSE_RANK`: 1,1,2,3,3. Use `RANK` when ties should leave a gap (classic sports ranking: two people tied for 1st means the next person is 3rd), `DENSE_RANK` when they shouldn't (a compact 1,1,2,3 sequence), and `ROW_NUMBER` whenever you just need a unique ordinal regardless of ties (e.g., for pagination).

**`PARTITION BY`** scopes the window to a subset of rows — it's the window-function equivalent of `GROUP BY`, but without collapsing rows. `RANK() OVER (PARTITION BY dept ORDER BY score DESC)` resets the ranking separately within each department, so someone can be #1 in their department without needing to beat the top scorer in a different department.

Running totals use a frame clause to make the accumulation explicit: `SUM(score) OVER (ORDER BY score DESC ROWS UNBOUNDED PRECEDING)` computes, for each row, the sum of every row from the first through the current one in the defined order — a running total, spelled out precisely by `ROWS UNBOUNDED PRECEDING`.

**CTEs** (`WITH name AS (…)`) let you name an intermediate result at the top of a query and reference it like a real table anywhere in the main query — a whiteboard for jotting down "compute this first, then use it." Compare a CTE to a correlated subquery like `(SELECT SUM(score) FROM scores WHERE dept = s.dept)` embedded directly in a SELECT list: that subquery re-executes once *per outer row*. A CTE computes its result once and the outer query reuses it — better for both readability and (usually) performance, though it's worth noting Postgres's planner may inline a simple CTE rather than materializing it; the readability win is the more reliable of the two benefits.

**Recursive CTEs** (`WITH RECURSIVE`) are the only standard SQL construct that can traverse a tree or graph of arbitrary, unknown-in-advance depth. The shape is always: an **anchor** query providing starting rows, then a **recursive step** that joins each new "current" row set back to itself to produce the next set, `UNION ALL`'d together. Postgres executes this as a loop: run the anchor, apply the recursive step to get new rows, repeat until the recursive step produces zero new rows, then union everything. A typical use is walking an org chart from the CEO down, accumulating a `depth` counter and a path string as it goes — something a plain SELECT literally cannot express, because plain SQL has no looping construct otherwise.

**Prove it:** Build a leaderboard with intentional ties and confirm `ROW_NUMBER`, `RANK`, and `DENSE_RANK` diverge exactly as the table above predicts. Add a `PARTITION BY dept` version and confirm rankings reset per department. Write a department-totals query using a CTE that pre-aggregates, then joins back for a per-row percentage share. Write a recursive CTE that walks an org tree from a single root row and accumulates a depth and path.

---

## Level 5 — Index Types & Query Planning

**Capability:** Choose the right index type and shape for a query pattern, and verify the choice with EXPLAIN ANALYZE.

**Concepts in this level's cluster:** sequential scan vs. index scan, B-tree index, hash index, GIN index, GiST index, composite index (column order), partial index, covering index / index-only scan, the query planner, `EXPLAIN ANALYZE` and how to read cost/actual-time/rows/buffers.

### Teaching

Postgres stores table rows in unordered **heap pages**. Every query either reads all of them (a **sequential scan**) or uses an index to jump straight to the relevant subset first. Think of a library: no catalog means walking every shelf (sequential scan); a catalog sorted by author lets you jump to the right drawer (an index).

**Index types**, each suited to a different access pattern:

- **B-tree** — the default, and the workhorse for roughly 95% of indexes. A balanced tree sorted by the indexed value; excellent for equality (`=`), range queries (`>`, `<`, `BETWEEN`), and for satisfying an `ORDER BY` on the indexed column directly from the index's sort order.
- **Hash** — a flat hash table giving O(1) equality lookups but nothing else — no range queries, no sorting support. Rarely needed in practice since B-tree already handles pure equality nearly as fast.
- **GIN** (Generalized Inverted Index) — an *inverted* index: for each element *inside* a value (an array item, a JSONB key, a full-text lexeme) it records which rows contain it. Essential for `ANY(array)` lookups, JSONB containment (`@>`), and full-text search — anything where you're searching for a piece of a composite value.
- **GiST** (Generalized Search Tree) — a framework for user-defined data types like geometry and ranges; powers PostGIS spatial queries and range-overlap (`&&`) operators.

**Composite indexes** span multiple columns, e.g. `(user_id, created_at)`. Column order is not cosmetic: Postgres can use this index for a query filtering only on `user_id` (a "leading prefix" match) or on both columns together, but `(created_at, user_id)` — the same columns, reversed order — does *not* efficiently serve `WHERE user_id = ? AND created_at > ?`. The rule: put the equality-filtered column(s) first, range/sort columns after.

**Partial indexes** (`WHERE predicate`) index only the rows matching a condition. If 95% of rows are one status but your hot query only ever filters for a rare status, a partial index scoped to that status is dramatically smaller, more likely to stay resident in cache, and cheaper to maintain on every write.

**Covering indexes** (`INCLUDE (col, …)`) add extra, non-key columns onto the index's leaf pages so Postgres can answer a query entirely from the index — never touching the heap at all. This is called an **index-only scan**, and it eliminates the single most expensive part of a normal index lookup (the follow-up trip to the heap page) when the table is large.

**Reading `EXPLAIN ANALYZE`** is the core diagnostic skill of this level. A plan line looks like:

```
Seq Scan on orders  (cost=0.00..2831.00 rows=100000 width=40)
                    (actual time=0.01..18.43 rows=100000 loops=1)
```

- **cost** — arbitrary planner units (roughly "estimated disk pages read"); first number is startup cost, second is total cost. This is the planner's *prediction*, made before running anything.
- **actual time** — milliseconds, from actually executing the query (only appears with `ANALYZE`). This is ground truth.
- **rows** — estimated vs. actual row counts. A large gap between them means the planner's statistics are stale — the fix is to run `ANALYZE <table>` to refresh them, since stale statistics can make the planner pick a genuinely bad plan.
- **Buffers** (with the `BUFFERS` option) — how many 8 kB heap pages were actually touched. A true index-only scan reads zero heap pages.

Putting it together on one query pattern (`WHERE user_id = ? AND created_at > ? ORDER BY created_at DESC LIMIT 20`): no index forces a sequential scan of the whole table; a B-tree on `user_id` alone gets you to the right user's rows via an index scan but still has to sift the date range and sort on the heap side; a composite `(user_id, created_at DESC)` resolves both the equality and the range from the index and the sort order already matches, so it stays an index scan but does far less work; a partial index scoped further by an additional predicate shrinks the index further; and a covering index with `INCLUDE` on the remaining selected columns turns the whole thing into an index-only scan with zero heap access.

Two supporting tools: `pg_stat_user_indexes` shows how many times each index has actually been scanned in production — the definitive way to find unused indexes that are pure write overhead with no read benefit. `ANALYZE <table>` (distinct from `EXPLAIN ANALYZE`) refreshes the planner's statistics and should be run after any bulk load.

**Prove it:** Take one fixed query against a large table and run it under five index configurations (none / B-tree on the equality column / composite / partial / covering), recording the plan node type, cost, actual time, and heap-block count for each, and confirm the ranking (seq scan worst, covering index-only scan best) matches the table above.

---

## Level 6 — Isolation Levels & Phantom Reads

**Capability:** Understand what a transaction isolation level actually controls, name the SQL-standard anomalies, and predict which anomalies each level allows.

**Concepts in this level's cluster:** transactions, isolation as the "I" in ACID, dirty read, non-repeatable read, phantom read, the four isolation levels (READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE), MVCC snapshots.

### Teaching

A transaction groups statements so they commit or roll back as a single unit. **Isolation** governs how much of the rest of the database — specifically, other transactions' concurrent, possibly-still-in-flight changes — is allowed to "leak in" while your transaction is running. The intuition: you're counting cars in a parking lot for a report. "Eyes-open counting" means a car drives in mid-count and your second tally disagrees with your first — your own report contradicts itself. "Photo-first counting" means you snap a photo and count from that frozen image — cars still come and go in reality, but both your counts agree, because you're not looking at reality, you're looking at a snapshot of it. Isolation level is simply *which of these two counting styles* your transaction uses.

The SQL standard names three anomalies, each one a specific way that "letting reality leak in" can bite you:

- **Dirty read** — seeing another transaction's data that hasn't even committed yet. (Worth noting: Postgres never allows this, at any isolation level — it's off the table entirely on this engine.)
- **Non-repeatable read** — you read the *same row* twice within one transaction and get two different values, because someone else committed an update to that row in between your two reads.
- **Phantom read** — you re-run the *same `WHERE` predicate* twice and get a different *set* of rows, because someone else committed an INSERT or DELETE matching that predicate in between.

The four levels, loosest to strictest, each forbid strictly more anomalies than the last: READ UNCOMMITTED → READ COMMITTED → REPEATABLE READ → SERIALIZABLE.

Postgres implements this with **MVCC** (multi-version concurrency control): every row version carries visibility metadata, so a reader can see a consistent snapshot of the database without ever blocking a concurrent writer, and vice versa. The mechanical difference between levels comes down to *when the snapshot is taken*: at READ COMMITTED, each individual statement within a transaction gets a fresh snapshot — so a later statement in the same transaction can see commits that happened after an earlier statement ran, which is exactly what produces phantoms. At REPEATABLE READ, the snapshot is fixed once, at the transaction's first read, and held for the whole transaction — which is why phantoms vanish at that level. It's worth flagging explicitly: Postgres's REPEATABLE READ already blocks phantom reads, which is actually stricter than the SQL standard strictly requires at that level — a Postgres-specific behavior worth knowing if you've read the standard's abstract description elsewhere and expect it to allow phantoms.

Concretely: three connections — A begins a transaction at some isolation level and counts rows matching a predicate (say, 3 matching rows) — this first read is also what fixes A's snapshot under REPEATABLE READ or SERIALIZABLE. Connection B, entirely separately, inserts one more matching row and commits. A then re-runs the identical count. At READ COMMITTED, A's second count sees 4 (the phantom appeared, because that statement took a fresh snapshot including B's commit). At REPEATABLE READ or SERIALIZABLE, A's second count still sees 3 (A is reading from its original frozen snapshot; B's row is simply invisible to it, even though it's fully committed).

Choosing a level in real systems is a genuine tradeoff, not a "just pick the strictest" decision: loosen it and you risk heisenbugs that only appear under concurrent load and are maddening to reproduce; tighten it and you pay in serialization failures (transactions that must be retried because the database detected they couldn't be safely interleaved) and lock contention.

**Prove it:** Run the exact three-connection choreography above (A reads, B inserts and commits, A re-reads, A commits) at both READ COMMITTED and REPEATABLE READ, and confirm the phantom appears at the former and not the latter.

---

## Level 7 — Deadlocks & Lock-Ordering Fix

**Capability:** Diagnose a deadlock, understand Postgres's detection and resolution mechanism, understand MVCC's role in reads-vs-writes, and fix recurring deadlocks with a lock-ordering convention.

**Concepts in this level's cluster:** row-level locks, wait-for cycles, the deadlock detector, `ERROR 40P01`, MVCC internals (`xmin`/`xmax`), lock ordering as the structural fix.

### Teaching

Postgres takes **row-level locks** for `SELECT … FOR UPDATE`, `UPDATE`, and `DELETE`, and holds each lock until its transaction commits or rolls back. A **deadlock** happens when two transactions each hold a lock the other one needs next, forming a **wait-for cycle**: transaction A holds a lock on row 1 and is waiting on row 2; transaction B holds a lock on row 2 and is waiting on row 1. Neither can ever proceed, because each is waiting on the other to release something it will never voluntarily release. The classic mental image: two people at a table, one grabs the salt then reaches for the pepper, the other grabs the pepper first then reaches for the salt — both are now stuck waiting on each other forever.

Postgres doesn't let this hang forever. It runs a **deadlock detector** periodically (triggered whenever a backend starts waiting on a lock), which searches for cycles in the wait-for graph using a depth-first search. When it finds one, it picks a victim — generally the transaction that's cheapest to retry — and raises `ERROR 40P01: deadlock detected`, rolling that transaction back entirely. The surviving transaction's pending lock request is then granted and it proceeds normally. This is a real error code you will see in production logs, not a theoretical construct.

**MVCC** is what's underneath all of this, and it's worth separating reads from writes here because they're treated completely differently. Every row version carries `xmin` (the transaction ID that created it) and `xmax` (the transaction ID that deleted or updated it, if any). A *reader* doesn't take any lock at all — it just filters which row versions it can see based on whether their `xmin` committed before its own snapshot and their `xmax` hasn't (yet) committed before that snapshot. This is why plain SELECTs never block on writers in Postgres. *Writers*, on the other hand, absolutely do need row-level locks, because two writers both trying to update the *same* row must be serialized — one has to go first, or you'd corrupt the update. A reader seeing a slightly stale version is fine and expected under MVCC; two writers stomping on each other's changes is not, and that's exactly the case row-level locking exists to prevent.

**The fix for recurring deadlocks is lock ordering** — a convention, not a Postgres feature. A wait-for cycle requires at least two parties holding complementary locks in opposite orders. If every caller in your codebase always acquires lock A before lock B (say, always locks the lower-numbered account row first, then the higher-numbered one, regardless of which account is the "source" or "destination" of a transfer), then the first transaction through gets A and the second transaction simply *waits* for A — it never gets to hold B while wanting A, so the cross-hold that creates a cycle can't form in the first place. This converts what would have been a deadlock into a brief, ordinary wait.

Concretely: in the deadlock scenario, A locks row 1 then tries to lock row 2 while B has already locked row 2 and tries to lock row 1 — a genuine cycle, one side gets aborted. In the fixed scenario, both A and B always acquire row 1 first, then row 2 — A finishes and releases both locks before B even gets row 1, so B simply waits briefly and then proceeds with no cycle possible.

Two system views round out this level operationally: `pg_locks` shows every lock currently held or being waited on (join it to `pg_class` for table names and `pg_stat_activity` for the actual SQL) — this is what you query when a query hangs and you suspect contention. `pg_stat_activity` shows all active backend connections and their state (`idle in transaction`, `active`, `idle`) plus their current or last query — the primary tool for finding a stuck or runaway transaction. The `deadlock_timeout` setting controls how long Postgres waits before it even checks for a cycle (default 1 second) — lowering it in development makes cycles surface faster for testing, but you don't want it too low in production, where the detector itself has a cost if it runs constantly.

**Prove it:** Reproduce the classic deadlock (A locks row 1 then wants row 2; B locks row 2 then wants row 1, concurrently) and confirm Postgres raises `40P01` and aborts exactly one side. Then rerun the same two transfers with both sides locking row 1 before row 2, and confirm both complete with no error and the final balances are correct.

---

## Level 8 — Replication Lag & Read-Your-Writes

**Capability:** Understand streaming replication and the stale-read hazard it creates; implement read-your-writes to guarantee a user sees their own recent write; understand MVCC bloat and vacuum.

**Concepts in this level's cluster:** WAL-based streaming replication, replication lag, LSN (log sequence number), the stale-read hazard, read-your-writes (RYW) technique, MVCC dead-tuple bloat, `VACUUM` / `VACUUM ANALYZE` / autovacuum.

### Teaching

Postgres writes every committed change to the **WAL** (write-ahead log) before acknowledging it as durable — that's the same WAL that underlies crash recovery. A **read replica** connects to the primary, streams WAL segments over the network, and **replays** them in order to reconstruct the same state a bit behind. Because replay takes real time, the replica's replay position (`pg_last_wal_replay_lsn()`) is always less-than-or-equal to the primary's current position (`pg_current_wal_lsn()`) — the gap between them is **replication lag**. Under light load it's typically well under 10ms; under heavy write pressure it can stretch to seconds.

The mental picture: the primary is a whiteboard in a meeting room; a read replica is a photographer snapping a photo every few seconds and projecting it in the hallway. Most hallway viewers are fine seeing a slightly-old photo — that's ordinary eventual consistency. But if *you're* the person who just wrote on the whiteboard and you immediately run to the hallway, you'll see the photo without your own change in it yet.

This produces the **stale-read hazard** in a very common architecture: write to the primary for durability, read from replicas to spread load. A user posts a comment, gets redirected to the comments page, that page reads from a replica — and their own comment is missing because the replica hasn't replayed it yet. They refresh a moment later and it appears. That "I see it, then I don't, then I do" experience is purely a replication-lag artifact, not a bug in the comment logic.

**Read-your-writes (RYW)** is the standard fix, and it only needs to solve this for the one person who just wrote — everyone else can stay eventually consistent, which is fine and much cheaper:

1. After a write, capture the primary's current WAL position via `pg_current_wal_lsn()`.
2. When that same user's next read is routed to a replica, check the replica's current replay position via `pg_last_wal_replay_lsn()`.
3. If the replica's LSN is ≥ the write's captured LSN, the replica has definitely replayed that write — it's safe to read from it.
4. If not, either poll briefly until it catches up, or fall back to reading straight from the primary for this one request.

This is a targeted, per-session guarantee, not a global consistency upgrade — and that's exactly why it's cheap: you're not slowing down every reader, only briefly gating the one reader who has a specific stake in seeing their own recent write.

The second half of this level is a related but distinct MVCC consequence: **dead tuple bloat**. Because MVCC never mutates a row in place, an `UPDATE` writes an entirely new row version and marks the old one dead rather than overwriting it; a `DELETE` similarly marks a row dead without physically removing its bytes. These dead tuples accumulate on disk and waste space — that's bloat. `pg_stat_user_tables` exposes `n_live_tup` and `n_dead_tup` per table so you can see this directly.

**`VACUUM`** walks a table, identifies dead tuples, and marks their space reusable by future inserts/updates (though notably it does *not* return that space to the operating system — `VACUUM FULL` does that, but it takes an exclusive lock on the table, which is a much bigger operational cost). `VACUUM ANALYZE` does both the cleanup and refreshes the planner's row-count statistics in the same pass, which matters because bloat and stale statistics tend to show up together and compound each other's symptoms. In production, **autovacuum** runs this automatically in the background; the settings you tune (like `autovacuum_vacuum_scale_factor`) control how aggressively it triggers relative to how many rows have changed.

**Prove it:** Write a row on the "primary," capture its LSN, then read from a simulated lagging replica both with and without the read-your-writes polling loop — confirm the naive read can miss the row (or return stale data) while the RYW-gated read always sees it, waiting only as long as actually necessary. Separately, insert then delete a large fraction of rows in a table, observe `n_dead_tup` climb via `pg_stat_user_tables`, run `VACUUM ANALYZE`, and confirm it drops back down.

---

## Level 9 — Online Schema Migration: Expand / Contract

**Capability:** Change a live table's schema (rename a column, change a type, add a required column) without any running version of the application ever breaking.

**Concepts in this level's cluster:** the rolling-deploy problem (multiple app versions hitting one schema simultaneously), the expand/contract pattern, metadata-only `ADD COLUMN`, batched backfill, `NOT VALID` + `VALIDATE CONSTRAINT`, safe column drop.

### Teaching

During any rolling deploy, old and new versions of your application are running against the *same* database schema at the same time — this is always true, not an edge case. A naive single-statement migration like `ALTER TABLE users RENAME COLUMN full_name TO display_name` breaks the old app version the instant it runs, because that old version is still sending queries that reference `full_name`, and that column no longer exists. The general principle: never let there be a moment where the schema disagrees with *any* version of the application that might still be running.

The mental image: replacing a load-bearing wall in a house while people still live in it. You don't demolish the old wall and then build the new one — you build the new wall beside the old one, transfer the load gradually, and only remove the old wall once nothing depends on it anymore. **Expand/contract** applies this to schema changes as three distinct, safely-deployable phases.

**Phase 1 — Expand.** Add the new column as nullable with no default: `ALTER TABLE users ADD COLUMN display_name text`. In Postgres 11+, this is purely a metadata-only operation — no table rewrite, no lock that blocks concurrent access, and it completes in microseconds regardless of table size (this specific behavior is a Postgres-version-dependent detail worth remembering; older Postgres, or MySQL before 8.0, rewrites the whole table for the same statement). After deploying the app version that writes both columns, both the old and new app versions keep working: the new version writes to both `full_name` and `display_name`; the old version only knows about `full_name` and is unaffected.

**Phase 2 — Backfill.** Rows that existed before the new app version deployed only have `full_name` populated. A background job copies `full_name → display_name` in small batches (on the order of 500–1,000 rows per update statement), each batch taking and releasing its row locks quickly rather than holding one giant lock for the whole table. This is the only phase that touches every row, and doing it in small chunks is precisely what keeps it from causing noticeable contention with live traffic. The batch loop typically targets `WHERE display_name IS NULL` and is done once that predicate returns nothing.

**Phase 3 — Contract.** Once the backfill is verified complete *and* every running app server has been upgraded to the version that reads `display_name`, you finish the migration: `ALTER COLUMN display_name SET NOT NULL`, then `DROP COLUMN full_name`. There's a refinement worth knowing for large tables: the `NOT NULL` validation itself can be split into two steps — add the constraint as `NOT VALID` first (Postgres accepts new rows under the constraint immediately but skips scanning existing rows, so it doesn't block on table size), then run `VALIDATE CONSTRAINT` separately, which scans the existing rows for compliance without taking a blocking lock the whole time. Once the column has no NULLs left (checked explicitly — you should safety-check for remaining NULLs before constraining, so you can't accidentally lock in a half-backfilled table), dropping the old column is itself a cheap metadata-only operation.

The pattern generalizes well beyond a simple rename: it's the same three-phase shape for changing a column's type, splitting one column into two, adding a new non-nullable column to an existing table, or changing a constraint — anywhere you need the schema to support two "shapes" simultaneously for a transition window.

**Prove it:** Starting from a table with one `full_name NOT NULL` column and existing rows, run all three phases against live "old" and "new" write paths: confirm the expand phase completes near-instantly and doesn't break inserts using only the old column name; run a batched backfill and confirm NULLs in the new column disappear row-by-row as each batch commits; confirm the contract phase refuses to proceed if any NULLs remain, and succeeds (dropping the old column, enforcing NOT NULL on the new one) once they don't.

---

## Level 10 — CDC Pipeline from the Postgres WAL

**Capability:** Tap Postgres's write-ahead log to stream every mutation to a downstream system (search index, cache, warehouse) in real time, with zero coupling to the application code that made the write.

**Concepts in this level's cluster:** the WAL as crash-safety mechanism, logical replication, publications, replication slots, decoder plugins (`test_decoding`, `pgoutput`), consuming/draining a slot, downstream sinks and upserts, production tooling (Debezium, `pg_recvlogical`).

### Teaching

The **WAL** exists in every Postgres installation for one core reason: crash safety. Before any change is applied to a heap page, Postgres first writes a record describing that change to the WAL; on restart after a crash, it replays the WAL to reconstruct any work that wasn't fully flushed to the data files yet. This log exists regardless of whether you ever configure CDC — CDC is simply a way of *reading* a log that's already there for another purpose.

**Change Data Capture (CDC)** taps that log so downstream systems can mirror every mutation in real time without the application ever having to explicitly notify them. The mental image: a restaurant kitchen with an order-ticket rail. The waiter puts the ticket on the rail first — the permanent record — and the cooks work from it; even if a dish gets dropped, the ticket is still there and the order can be replayed. The kitchen never shouts "a burger just sold!" directly to the cashier — a runner watches the rail and relays each completed ticket to whoever needs it (cashier, inventory, analytics). The WAL is the rail; your CDC consumer is the runner; the search index, cache, and data warehouse are the sinks. The kitchen (your application) never changes to make this work — the fan-out lives entirely in infrastructure.

**Logical replication** is the feature that exposes a decoded, table-level view of the WAL (as opposed to the raw physical byte-level log used for streaming replication of an entire cluster). Two objects opt you in:

- **Publication** (`CREATE PUBLICATION`) declares which tables (and optionally which columns) are exposed — a subscription list.
- **Replication slot** (`pg_create_logical_replication_slot`) is a durable cursor into the WAL that Postgres holds open on behalf of one named consumer. Critically, Postgres will *not* discard WAL segments until every slot covering them has confirmed it has read past them. This is what makes slots safe against a consumer going offline briefly — the WAL simply accumulates and waits rather than being deleted out from under the consumer. It's also the operational hazard to know about: an inactive slot that's *never* drained will cause WAL to accumulate indefinitely and can fill your disk — this is worth monitoring in production via the `pg_replication_slots` view.

A slot is created with a **decoder plugin** argument, and there are two you'll encounter:

- **`test_decoding`** emits human-readable text, e.g. `table public.products: INSERT: id[integer]:4 name[text]:'Gadget' price[numeric]:7.50` — great for learning and debugging because you can read it directly.
- **`pgoutput`** is the standard binary protocol used by both streaming replication and production CDC tooling like Debezium.

Both carry the same semantic content; `test_decoding` just trades efficiency for human readability.

**Consuming events** is a single SQL-level call: `pg_logical_slot_get_changes(slot_name, ...)` returns rows, each representing one WAL record (a BEGIN, a DML statement, a COMMIT). Calling this function *advances the slot's position*, so events aren't returned twice on the next call — it's a drain, not a peek (there's a separate peek function, `pg_logical_slot_peek_changes`, for inspecting pending events without consuming them). In production at higher throughput, this same fundamental mechanism is what `pg_recvlogical` (a CLI tool for a continuous live stream) or Debezium (a Kafka-based production CDC connector) build on top of — Debezium specifically wraps `pgoutput` and additionally handles slot management, a schema registry, and offset storage, so the manual slot-and-drain loop you'd write by hand is a minimal version of what it automates.

The **downstream sink** applies each event as an upsert (for INSERT/UPDATE) or a delete. If the sink is a search index, this keeps it exactly current with the source table; if the sink is another Postgres database, this is logical replication in its standard, complete form. The architectural property worth internalizing: the application writes to Postgres exactly once, using ordinary DML with zero CDC-specific code — the entire fan-out to as many sinks as you want lives outside the application, in infrastructure that watches the WAL.

One configuration prerequisite matters and is easy to miss: logical replication requires `wal_level = logical` set on the Postgres instance (one setting in `postgresql.conf` or the equivalent Docker/managed-service environment variable). Without it, slot creation will actually succeed, but no events are ever emitted — a confusing failure mode if you don't know to check this setting first.

**Prove it:** Create a publication and both a `pgoutput` and a `test_decoding` slot on a table. Apply an INSERT, an UPDATE, and a DELETE as ordinary DML with no special code path. Drain the text-decoding slot and confirm you get back one structured event per mutation, correctly typed as insert/update/delete, with the LSN advancing each time so repeated drains don't return the same event twice.

---

## Glossary

- **Schema** — the declared set of tables and their column types that a query runs against.
- **`numeric`** — exact decimal type; use for money to avoid floating-point rounding error.
- **`timestamptz`** — timestamp stored as a UTC instant, converted to session timezone for display; safer than timezone-less `timestamp`.
- **`uuid`** — 128-bit random identifier; avoids sequential-ID leakage and needs no central coordinator to generate.
- **Primary key (PK)** — column(s) guaranteed unique in a table, auto-indexed by Postgres.
- **Foreign key (FK)** — a constraint requiring a column's value to exist in a referenced table's column; prevents orphaned rows.
- **INNER JOIN** — keeps only rows with a match on both sides.
- **LEFT JOIN (LEFT OUTER JOIN)** — keeps every left-side row, filling unmatched right-side columns with NULL.
- **GROUP BY / aggregates** — partitions rows into groups and computes one summary value (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) per group.
- **1NF / 2NF / 3NF** — normal forms: atomic columns; no partial dependency on a composite key; no transitive dependency between non-key columns.
- **Denormalization** — deliberately duplicating data for read performance, chosen consciously.
- **N+1 problem** — one query to fetch parents, then one additional query per parent to fetch children; query count scales with row count. Fixed by a JOIN.
- **Window function** — computes a value across a set of related rows ("window," defined by `OVER`) without collapsing them, unlike GROUP BY.
- **`ROW_NUMBER` / `RANK` / `DENSE_RANK`** — three ways of numbering rows that differ in how they treat ties and whether ties leave a gap in the sequence.
- **`PARTITION BY`** — scopes a window function to reset per group, like GROUP BY but without collapsing rows.
- **CTE (`WITH`)** — a named, reusable intermediate result at the top of a query.
- **Recursive CTE (`WITH RECURSIVE`)** — anchor + recursive step, looped until no new rows appear; the only standard SQL way to traverse trees/graphs of arbitrary depth.
- **Sequential scan** — reading every row in a table because no usable index exists.
- **B-tree index** — the default, balanced-tree index; best for equality, range, and ordering.
- **GIN index** — inverted index for searching inside composite values (arrays, JSONB, full text).
- **GiST index** — extensible index framework for custom types like geometry and ranges.
- **Composite index** — a multi-column index where column order determines which query shapes it can serve.
- **Partial index** — an index limited to rows matching a predicate; smaller and cheaper when only a subset is ever queried.
- **Covering index / index-only scan** — an index with extra included columns letting a query be answered without touching the table heap at all.
- **`EXPLAIN` / `EXPLAIN ANALYZE`** — shows the query plan; ANALYZE actually executes and reports real timing/row counts/buffer usage alongside the planner's estimates.
- **Isolation level** — how much of other transactions' concurrent activity is visible to yours (READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ, SERIALIZABLE).
- **Dirty read / non-repeatable read / phantom read** — three specific anomalies from weak isolation; Postgres never permits dirty reads.
- **MVCC (multi-version concurrency control)** — Postgres's mechanism for giving each transaction a consistent snapshot without blocking concurrent writers; every row version tracks `xmin`/`xmax`.
- **Row-level lock** — taken by `SELECT … FOR UPDATE`, `UPDATE`, `DELETE`; held until commit/rollback.
- **Deadlock / wait-for cycle** — two transactions each waiting on a lock the other holds; Postgres detects the cycle and aborts one side (`ERROR 40P01`).
- **Lock ordering** — the structural fix to deadlocks: always acquire shared locks in the same order everywhere.
- **Replication lag** — the gap between a primary's committed WAL position and a replica's replayed position.
- **LSN (log sequence number)** — Postgres's monotonic pointer into the WAL, used to compare primary/replica progress.
- **Read-your-writes (RYW)** — guaranteeing the writing session sees its own write even when reading from a lagging replica, by comparing LSNs.
- **Bloat / dead tuples** — disk space occupied by old row versions left behind by MVCC's never-overwrite behavior.
- **VACUUM / VACUUM ANALYZE / autovacuum** — reclaims dead-tuple space and refreshes planner statistics; autovacuum runs this automatically in production.
- **Expand / contract** — the three-phase safe schema migration pattern: add new structure alongside old, backfill in batches, then remove the old structure once nothing depends on it.
- **WAL (write-ahead log)** — the durability log every Postgres write goes through first; the foundation for both crash recovery and CDC.
- **Logical replication / publication / replication slot** — the mechanism, subscription declaration, and durable consumer cursor that together expose table-level change events from the WAL.
- **CDC (Change Data Capture)** — streaming every database mutation to downstream systems in real time by tapping the WAL, decoupled from application code.
