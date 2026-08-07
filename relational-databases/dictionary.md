# Relational Databases — Dictionary

Plain-English definitions for every term a learner encounters across the ten lessons of this
ladder, from typed columns and joins through isolation, locking, replication, migrations, and
change data capture. Grouped alphabetically by heading; see [Concepts](./concepts.md) for how the
terms build on each other and [the lessons](./lessons/L01-query-sandbox.md) for them in context.

---

## A

**Aggregate function** — A function (`COUNT`, `SUM`, `AVG`, `MIN`, `MAX`) that collapses many rows
into one summary value per group. Used after `GROUP BY`; see also *window function* for the
version that keeps every row instead of collapsing them. ([L02](./lessons/L02-join-visualizer.md))

**`ANALYZE`** — The Postgres command that walks a table and refreshes the query planner's
row-count and value-distribution statistics. Run it after a bulk load or large backfill, or the
planner keeps costing queries against stale numbers. ([L05](./lessons/L05-index-types.md))

**Autovacuum** — The background process that runs `VACUUM` automatically in production, triggered
by how many rows in a table have changed since the last pass. It is the always-on version of the
manual `VACUUM ANALYZE` step; its aggressiveness is tuned with settings like
`autovacuum_vacuum_scale_factor`. ([L08](./lessons/L08-replication-lag-ryw.md))

## B

**Backfill** — The phase of an expand/contract migration where a background job copies data from
the old column into the new one in small batches, so every pre-existing row ends up with a valid
value before the old column is dropped. ([L09](./lessons/L09-expand-contract-migration.md))

**Bloat** — Disk space wasted by dead tuples that have accumulated faster than `VACUUM` has
reclaimed them. Bloat also degrades query plans, because a bloated table's live-row statistics can
drift stale between `ANALYZE` runs. ([L08](./lessons/L08-replication-lag-ryw.md))

**B-tree index** — The default Postgres index type: a balanced, sorted tree of the indexed
column's values. It handles equality, range comparisons (`>`, `<`, `BETWEEN`), and `ORDER BY` on
the indexed column, and covers the large majority of real-world indexing needs.
([L05](./lessons/L05-index-types.md))

**`BUFFERS`** — An option to `EXPLAIN ANALYZE` that reports how many 8&nbsp;kB heap pages a query
actually touched. An index-only scan that never reaches the heap shows zero buffers here — the
clearest evidence a covering index is working. ([L05](./lessons/L05-index-types.md))

## C

**Change data capture (CDC)** — Tapping a database's write-ahead log so a downstream system
(search index, cache, warehouse) can mirror every mutation in near real time, without the
application writing to that system directly. Built on logical replication.
([L10](./lessons/L10-cdc-wal-pipeline.md))

**`COALESCE`** — A function that returns its first non-`NULL` argument. Used after a `LEFT JOIN`
plus `GROUP BY` to turn a `NULL` aggregate — like `SUM` over a customer with no matching orders —
into a plain `0` so the summary row is meaningful. ([L02](./lessons/L02-join-visualizer.md))

**Composite index** — An index on more than one column, in a declared order — `(user_id,
created_at)`. Postgres can use it for a query filtering on the leading column alone or on both
columns together, but the column order must match how the query actually filters; the reverse
order does not help the same query. ([L05](./lessons/L05-index-types.md))

**Correlated subquery** — A subquery that references a column from the outer query, so it
re-executes once per outer row. Contrasted with a CTE, which computes its result once and is
reused — the correlated form pays the computation cost N times instead of one.
([L04](./lessons/L04-window-functions.md))

**Covering index** — An index built with `INCLUDE (col, …)` so extra columns ride along on the
index's leaf pages. If every column a query needs is present in the index, Postgres never has to
visit the underlying table at all. ([L05](./lessons/L05-index-types.md))

**CTE (Common Table Expression)** — A named, temporary result written with `WITH name AS (…)` at
the top of a query and referenced like a table in the rest of it. Makes complex queries readable
and lets an intermediate calculation be computed once and reused, and is also the only standard
way to express recursion (`WITH RECURSIVE`). ([L04](./lessons/L04-window-functions.md))

## D

**Dead tuple** — A row version that Postgres has marked obsolete — the old version after an
`UPDATE`, or a row's bytes after a `DELETE` — but has not yet reclaimed. MVCC never overwrites a
row in place, so every update or delete leaves one of these behind until `VACUUM` sweeps it up.
([L08](./lessons/L08-replication-lag-ryw.md))

**Deadlock** — The state where two transactions each hold a lock the other is waiting for, so
neither can proceed. Postgres detects the resulting wait-for cycle and forcibly aborts one side
(`ERROR 40P01`) to break it. ([L07](./lessons/L07-deadlock-mvcc.md))

**Deadlock detector** — The periodic Postgres process, triggered whenever a backend starts
waiting on a lock, that searches the wait-for graph for cycles using a depth-first search. When it
finds one it picks a victim transaction to abort — usually the cheapest one to retry — and grants
the lock to the survivor. ([L07](./lessons/L07-deadlock-mvcc.md))

**`deadlock_timeout`** — The Postgres setting (default 1 second) controlling how long a backend
waits on a lock before the deadlock detector checks for a cycle. Lowering it in development makes
deadlocks surface faster; setting it too low in production makes the detector run constantly.
([L07](./lessons/L07-deadlock-mvcc.md))

**Denormalization** — Deliberately duplicating a fact across rows or tables to speed up reads,
typically in analytical workloads where joins are expensive and the underlying data changes
rarely. The distinguishing feature from a normalization mistake is that it is a conscious choice,
not an accident. ([L03](./lessons/L03-normalization-n-plus-one.md))

**Dense rank** — See *`DENSE_RANK`*.

**`DENSE_RANK`** — A window ranking function where tied rows share the same rank and the next
distinct value continues with no gap in the numbering — scores `450, 450, 420` rank `1, 1, 2`.
Contrast with `RANK`, which leaves a gap after a tie. ([L04](./lessons/L04-window-functions.md))

**Dirty read** — Seeing another transaction's *uncommitted* data. Postgres never permits this at
any isolation level, even its loosest. ([L06](./lessons/L06-isolation-levels.md))

## E

**`ERROR 40P01`** — The Postgres error code raised when the deadlock detector aborts a
transaction to break a wait-for cycle. Seeing this in production logs means two code paths are
acquiring the same rows in opposite order. ([L07](./lessons/L07-deadlock-mvcc.md))

**Eventual consistency** — The guarantee that a read replica will *eventually* reflect a write
made on the primary, but not necessarily immediately. It is an acceptable default for most readers;
read-your-writes is the targeted exception carved out for the person who just wrote.
([L08](./lessons/L08-replication-lag-ryw.md))

**`EXPLAIN ANALYZE`** — Prefixing a query with `EXPLAIN` shows the planner's chosen access path
without running it; adding `ANALYZE` actually executes the query and reports real timings and row
counts alongside the estimates, making it the primary tool for diagnosing a slow query.
([L01](./lessons/L01-query-sandbox.md), [L05](./lessons/L05-index-types.md))

**Expand / contract** — A three-phase pattern for changing a live schema safely: add the new
column alongside the old one (expand), copy data across in batches (backfill), then enforce the
new column and drop the old one only once every app server has cut over (contract). Exists because
a single-statement rename breaks any application version still running against the old name.
([L09](./lessons/L09-expand-contract-migration.md))

## F

**First normal form (1NF)** — The baseline normalization rule: every column holds one atomic
value, with no comma-separated lists or repeating groups packed into a single cell.
([L03](./lessons/L03-normalization-n-plus-one.md))

**Foreign key** — A column-level constraint declaring that a value must exist in a referenced
table's column — `customer_id REFERENCES customers(id)`. It prevents orphaned rows and documents
the relationship directly in the schema, but it does not automatically create an index on that
column. ([L02](./lessons/L02-join-visualizer.md), [L03](./lessons/L03-normalization-n-plus-one.md))

## G

**GIN index (Generalized Inverted Index)** — An index that stores, for each *element* inside a
value (an array item, a JSONB key, a full-text lexeme), which rows contain it. Used for `ANY()`
array lookups, JSONB containment (`@>`), and full-text search. ([L05](./lessons/L05-index-types.md))

**GiST index (Generalized Search Tree)** — A framework for indexing user-defined data types such
as geometry, ranges, and network addresses. Powers spatial queries and range-overlap operators
(`&&`). ([L05](./lessons/L05-index-types.md))

**`GROUP BY`** — Partitions a result set into groups that share the same value(s) in the given
column(s), so an aggregate function can be applied once per group instead of once overall.
Frequently paired with a `LEFT JOIN`, in which case `COALESCE` and the choice between `COUNT(*)`
and `COUNT(col)` both matter. ([L02](./lessons/L02-join-visualizer.md))

## H

**Hash index** — A flat hash table used purely for equality lookups; it offers no benefit for
range queries or sorting, and B-tree already handles equality efficiently, so hash indexes are
rarely the right choice. ([L05](./lessons/L05-index-types.md))

**Heap page** — The unordered on-disk storage unit where Postgres keeps table rows. A query either
reads all of a table's heap pages (a sequential scan) or uses an index to jump straight to the
pages it needs. ([L05](./lessons/L05-index-types.md))

## I

**`information_schema.columns`** — A standard SQL system view listing every column in every
table, including type and nullability. Useful mid-migration to confirm a schema change actually
took effect. ([L09](./lessons/L09-expand-contract-migration.md))

**`INNER JOIN`** — Evaluates the join's `ON` predicate for every combination of left and right
rows and keeps only the combinations where it is true. Rows with no match on either side are
dropped from the result entirely. ([L02](./lessons/L02-join-visualizer.md))

**Index-only scan** — A query plan node where Postgres answers a query entirely from an index's
leaf pages, without touching the underlying heap at all. Happens when a covering index includes
every column the query needs. ([L05](./lessons/L05-index-types.md))

**Isolation level** — The setting that controls how much of the rest of the database is allowed to
"leak in" while a transaction runs — how visible other transactions' concurrent commits are.
Postgres supports READ COMMITTED, REPEATABLE READ, and SERIALIZABLE (plus READ UNCOMMITTED, which
behaves like READ COMMITTED). ([L06](./lessons/L06-isolation-levels.md))

## L

**`LEFT JOIN`** — Extends `INNER JOIN` so that every row from the left table appears in the
result even if nothing on the right matches it; unmatched rows get `NULL` in every right-table
column. Also called `LEFT OUTER JOIN`. ([L02](./lessons/L02-join-visualizer.md))

**Lock ordering** — The convention that every part of an application acquires the same set of
locks in the same fixed order, regardless of which code path is doing the acquiring. It prevents
deadlocks by construction, because a wait-for cycle requires two transactions to hold locks in
opposite order relative to each other. ([L07](./lessons/L07-deadlock-mvcc.md))

**Logical replication** — A Postgres feature that decodes the WAL into a table-level stream of
row-level changes, opted into with a publication and consumed through a replication slot. The
foundation both streaming replication (in its `pgoutput` form) and CDC pipelines are built on.
([L10](./lessons/L10-cdc-wal-pipeline.md))

**LSN (Log Sequence Number)** — Postgres's monotonically increasing pointer into the WAL,
identifying an exact position in the log. Comparing a write's LSN to a replica's replayed LSN is
how read-your-writes decides whether the replica has caught up. ([L08](./lessons/L08-replication-lag-ryw.md))

## M

**MVCC (Multi-Version Concurrency Control)** — Postgres's mechanism for letting readers see a
consistent snapshot without blocking writers: every row version is tagged with visibility
information (`xmin`/`xmax`), so a reader filters versions by what had committed at the time its
snapshot was taken instead of taking a lock. Writers still take row-level locks, because two
writers touching the same row must serialize even though readers never need to.
([L06](./lessons/L06-isolation-levels.md), [L07](./lessons/L07-deadlock-mvcc.md))

## N

**N+1 problem** — The pattern where code runs one query to fetch a set of parent rows, then loops
over them firing one additional query per parent to fetch related rows — total queries scale with
the number of parents instead of staying constant. Invisible with a handful of test rows; causes
timeouts once the table is large. The fix is a single `JOIN`.
([L03](./lessons/L03-normalization-n-plus-one.md))

**Non-repeatable read** — Re-reading the exact same row twice within a transaction and getting a
different value, because another transaction committed an update to it in between. Prevented by
REPEATABLE READ and SERIALIZABLE. ([L06](./lessons/L06-isolation-levels.md))

**`NOT VALID`** — A qualifier on `ADD CONSTRAINT` that adds the constraint immediately without
scanning existing rows to check it, deferring that check to a later `VALIDATE CONSTRAINT`. Lets a
constraint be added on a large table without taking a long blocking scan up front.
([L09](./lessons/L09-expand-contract-migration.md))

**Numeric** — A Postgres type storing exact decimal values, as opposed to `float`, which is
binary floating point and cannot represent a value like `0.1` exactly. Always the right choice for
money and other values where rounding error is unacceptable. ([L01](./lessons/L01-query-sandbox.md))

## O

**`OVER` clause** — What turns an aggregate-style function into a window function: `RANK() OVER
(ORDER BY score DESC)`. Its presence means the function computes a value per row without
collapsing the result set; its absence means a plain aggregate that does collapse rows.
([L04](./lessons/L04-window-functions.md))

## P

**Partial index** — An index built with a `WHERE` clause, so only the rows matching that predicate
are indexed. Useful when queries consistently target a small, well-known slice of a table — the
resulting index is smaller, stays in cache, and is cheaper to update.
([L05](./lessons/L05-index-types.md))

**`PARTITION BY`** — Scopes a window function to a subset of rows sharing a value, resetting the
window's calculation for each partition — the window-function equivalent of `GROUP BY`.
([L04](./lessons/L04-window-functions.md))

**Phantom read** — Re-running the exact same `WHERE` predicate twice within a transaction and
getting a different *set* of rows, because another transaction committed an `INSERT` or `DELETE`
matching that predicate in between. Appears under READ COMMITTED; Postgres's REPEATABLE READ
already prevents it, which is stricter than the SQL standard strictly requires.
([L06](./lessons/L06-isolation-levels.md))

**`pg_current_wal_lsn()`** — Returns the primary's current WAL position. Captured immediately
after a write so it can later be compared against a replica's replay position.
([L08](./lessons/L08-replication-lag-ryw.md))

**`pg_last_wal_replay_lsn()`** — Returns how far a replica has replayed the WAL it has received.
Always less than or equal to the primary's current LSN; the gap between them is replication lag.
([L08](./lessons/L08-replication-lag-ryw.md))

**`pg_locks`** — A system view listing every lock currently held or being waited on. Joined with
`pg_class` for table names and `pg_stat_activity` for the query text, it is the tool for
inspecting live lock contention. ([L07](./lessons/L07-deadlock-mvcc.md))

**`pg_logical_slot_get_changes`** — The function that drains pending events from a logical
replication slot and advances the slot's confirmed position, so the same events are not returned
twice. In production this role is usually filled by `pg_recvlogical` or a streaming connector like
Debezium instead. ([L10](./lessons/L10-cdc-wal-pipeline.md))

**`pg_replication_slots`** — A system view listing every replication slot, whether it is active,
and how far behind it has fallen. Watched in production because an inactive slot that nobody
drains prevents Postgres from discarding old WAL, filling disk over time.
([L10](./lessons/L10-cdc-wal-pipeline.md))

**`pg_stat_activity`** — A system view showing every active backend connection, its state (idle,
active, idle in transaction), and the query it is running or last ran. The primary tool for
finding a stuck or long-running transaction. ([L07](./lessons/L07-deadlock-mvcc.md))

**`pg_stat_user_tables`** — A system view exposing live-row and dead-row counts (`n_live_tup`,
`n_dead_tup`) per table, along with when it was last vacuumed or analyzed. The way to spot bloat
without a third-party tool. ([L08](./lessons/L08-replication-lag-ryw.md))

**`pgoutput`** — The binary decoder plugin used by Postgres streaming replication and by most
production CDC tooling (including Debezium) to read logical replication output. Contrast with
`test_decoding`, which emits the same information as human-readable text.
([L10](./lessons/L10-cdc-wal-pipeline.md))

**Predicate** — The boolean condition in a `WHERE` clause, evaluated once per row; the database
keeps only the rows where it is true. ([L01](./lessons/L01-query-sandbox.md))

**Primary key** — A column (or columns) guaranteed unique within its table. Postgres automatically
builds a B-tree index on it, so lookups by primary key are logarithmic rather than a full scan.
([L02](./lessons/L02-join-visualizer.md))

**Publication** — A Postgres object created with `CREATE PUBLICATION` that declares which tables
(and optionally which columns) a logical replication consumer is allowed to see. Functions as a
subscription list for CDC and logical replication. ([L10](./lessons/L10-cdc-wal-pipeline.md))

## Q

**Query planner** — The Postgres component that, for a given query, estimates the cost of every
possible access path (sequential scan, each available index) and chooses the cheapest one. The
whole reason `EXPLAIN` and indexing matter: SQL is declarative, so the planner — not the
developer — decides how a query actually runs. ([L05](./lessons/L05-index-types.md))

## R

**`RANK`** — A window ranking function where tied rows share the same rank, but the next distinct
value *skips* ahead by the number of ties — scores `450, 450, 420` rank `1, 1, 3`. Contrast with
`DENSE_RANK`, which leaves no gap. ([L04](./lessons/L04-window-functions.md))

**`READ COMMITTED`** — The Postgres default isolation level. Each statement within a transaction
takes a fresh snapshot, so a later statement can see another transaction's commits that happened
after an earlier statement ran — which is exactly why phantom and non-repeatable reads appear at
this level. ([L06](./lessons/L06-isolation-levels.md))

**Read-your-writes (RYW)** — A consistency guarantee scoped to the person who just wrote: after a
write, capture the primary's LSN, and when that same user's next read lands on a replica, wait (or
fall back to the primary) until the replica's replayed LSN has caught up past that write.
([L08](./lessons/L08-replication-lag-ryw.md))

**`REPEATABLE READ`** — An isolation level where the transaction's snapshot is fixed at its first
read and held for the rest of the transaction, so a later statement sees exactly what the first
one saw. This is what prevents non-repeatable and phantom reads.
([L06](./lessons/L06-isolation-levels.md))

**Replication lag** — The gap between what the primary has committed and what a replica has
replayed, measured as the difference between `pg_current_wal_lsn()` and
`pg_last_wal_replay_lsn()`. Typically under 10 ms under light load, but can grow to seconds under
write pressure. ([L08](./lessons/L08-replication-lag-ryw.md))

**Replication slot** — A durable, named cursor into the WAL that a logical replication consumer
holds open. Postgres will not discard WAL segments a slot has not confirmed reading past, which is
what lets a consumer go offline briefly without losing events — and what makes an abandoned,
never-drained slot dangerous, since it keeps WAL from being discarded indefinitely.
([L10](./lessons/L10-cdc-wal-pipeline.md))

**Rolling deploy** — A deployment where old and new versions of an application are running
simultaneously against the same database while traffic shifts over. The reason a schema migration
cannot be a single statement: both versions must be able to work against the schema at once.
([L09](./lessons/L09-expand-contract-migration.md))

**`ROW_NUMBER`** — A window ranking function that assigns a unique, arbitrary ordinal to every row
with no regard for ties — scores `450, 450, 420` number `1, 2, 3`.
([L04](./lessons/L04-window-functions.md))

**Row-level lock** — A lock Postgres takes on an individual row, held from the moment it is
acquired (via `SELECT … FOR UPDATE`, `UPDATE`, or `DELETE`) until the transaction commits or rolls
back. Two transactions locking the same rows in opposite order is what creates a deadlock.
([L07](./lessons/L07-deadlock-mvcc.md))

**Running total** — A cumulative sum computed per row with a window function, most commonly `SUM(
…) OVER (ORDER BY … ROWS UNBOUNDED PRECEDING)`, which for each row sums every row from the first
through the current one. ([L04](./lessons/L04-window-functions.md))

## S

**Schema** — The declaration of a database's tables and their column types, which every query runs
against. Type choices made in the schema (`numeric` vs `float`, `timestamptz` vs `timestamp`) are
the earliest design decisions and among the most expensive to undo later.
([L01](./lessons/L01-query-sandbox.md))

**Second normal form (2NF)** — A normalization rule, relevant only when the primary key is
composite, requiring that every non-key column depend on the *whole* key rather than only part of
it — no partial dependency. ([L03](./lessons/L03-normalization-n-plus-one.md))

**`SELECT FOR UPDATE`** — Explicitly takes a row-level write lock immediately, without needing to
actually update the row yet. Blocks if another transaction already holds a lock on that row.
([L07](./lessons/L07-deadlock-mvcc.md))

**Sequential scan** — A query plan node that reads every row in a table's heap pages in order,
because no index is available (or usable) for the query. The behavior an index exists to avoid.
([L05](./lessons/L05-index-types.md))

**`SERIALIZABLE`** — The strictest standard isolation level, forbidding every anomaly a lower
level would allow, at the cost of more serialization failures and lock contention under
concurrent load. ([L06](./lessons/L06-isolation-levels.md))

**Sink** — The downstream system a CDC pipeline feeds — a search index, cache, or data warehouse —
that applies incoming change events as upserts and deletes to stay in sync with the source table.
([L10](./lessons/L10-cdc-wal-pipeline.md))

**Snapshot** — The consistent, point-in-time view of the database that MVCC gives a reading
transaction, letting it see committed data as of a fixed moment without blocking concurrent
writers. Whether a fresh snapshot is taken per statement or held for the whole transaction is what
distinguishes READ COMMITTED from REPEATABLE READ. ([L06](./lessons/L06-isolation-levels.md))

**Stale read** — Reading a replica and getting an older view of the data than the primary
currently holds, because replication lag hasn't caught up yet — the everyday symptom of
replication lag, most jarring when it's your own just-written data that's missing.
([L08](./lessons/L08-replication-lag-ryw.md))

**Streaming replication** — The mechanism by which a replica connects to a primary, receives WAL
segments over a continuous connection, and replays them in order to stay in sync. The source of
the gap measured as replication lag. ([L08](./lessons/L08-replication-lag-ryw.md))

## T

**`test_decoding`** — A built-in Postgres logical decoding plugin that emits change events as
human-readable text lines, useful for learning and debugging. Contrast with `pgoutput`, the binary
protocol used in production. ([L10](./lessons/L10-cdc-wal-pipeline.md))

**Third normal form (3NF)** — A normalization rule requiring that non-key columns depend on the
primary key and not on each other — no transitive dependency. Violated when, for example, a
flattened table stores an author's bio keyed off their email rather than off the row's own primary
key. ([L03](./lessons/L03-normalization-n-plus-one.md))

**`timestamptz`** — Postgres's "timestamp with time zone" type: internally it stores a UTC instant
and converts to the session's timezone on display. Plain `timestamp` drops the offset entirely,
which silently corrupts data when a server or a user changes timezone.
([L01](./lessons/L01-query-sandbox.md))

**Transaction** — A group of statements that commit or roll back together as a single unit. The
isolation level governs how much of the rest of the database's concurrent activity is allowed to
be visible to a transaction while it is in flight. ([L06](./lessons/L06-isolation-levels.md))

**Transitive dependency** — A non-key column that depends on another non-key column rather than
directly on the primary key — the specific flaw third normal form eliminates.
([L03](./lessons/L03-normalization-n-plus-one.md))

## U

**Upsert** — An operation that inserts a row if it does not yet exist and updates it if it does.
The standard way a CDC sink applies incoming change events, since it does not need to know in
advance whether a given row already exists downstream. ([L10](./lessons/L10-cdc-wal-pipeline.md))

**`uuid`** — A 128-bit random identifier type, used as an alternative to a sequential integer
primary key. It avoids leaking a record count to the outside world and lets rows be created in
multiple places without central coordination. ([L01](./lessons/L01-query-sandbox.md))

## V

**`VACUUM ANALYZE`** — Reclaims the space occupied by dead tuples and, in the same pass, refreshes
the planner statistics that `ANALYZE` alone would update. Does not return space to the operating
system — only `VACUUM FULL` does that, at the cost of an exclusive lock. In production this role
is normally filled automatically by autovacuum. ([L08](./lessons/L08-replication-lag-ryw.md))

**`VALIDATE CONSTRAINT`** — The follow-up step to adding a constraint as `NOT VALID`: it scans the
table to confirm every existing row satisfies the constraint, without blocking concurrent writes
the way an upfront validating scan would. ([L09](./lessons/L09-expand-contract-migration.md))

## W

**WAL (Write-Ahead Log)** — The log Postgres writes every committed change to before it lands on a
heap page, guaranteeing crash safety by letting the log be replayed on restart. It exists on every
Postgres installation regardless of replication, and is what both streaming replication and
logical replication / CDC are built on top of. ([L08](./lessons/L08-replication-lag-ryw.md),
[L10](./lessons/L10-cdc-wal-pipeline.md))

**Wait-for graph** — The graph of which transactions are waiting on locks held by which other
transactions. A deadlock is a cycle in this graph; the deadlock detector's job is to find one.
([L07](./lessons/L07-deadlock-mvcc.md))

**Window function** — A function that computes a value per row by looking at a defined set of
other rows (its "window," set by `OVER (…)`) without collapsing the result set the way a
`GROUP BY` aggregate does. `ROW_NUMBER`, `RANK`, `DENSE_RANK`, and running-total `SUM(…) OVER (…)`
are all window functions. ([L04](./lessons/L04-window-functions.md))

**`WITH RECURSIVE`** — The recursive form of a CTE: an anchor query provides starting rows, then a
recursive step repeatedly joins back to the accumulated result until no new rows appear, and
everything is unioned together. The only standard SQL construct that can traverse a tree or graph
of arbitrary depth. ([L04](./lessons/L04-window-functions.md))

## X

**`xmax`** — The per-row-version field recording which transaction deleted or updated a row (thus
ending that version's visibility). Paired with `xmin` to let MVCC determine, without any lock,
whether a given row version is visible to a particular reader's snapshot.
([L07](./lessons/L07-deadlock-mvcc.md))

**`xmin`** — The per-row-version field recording which transaction created that row version. A
reader filters row versions by whether their `xmin` committed before its own snapshot was taken,
which is how MVCC gives readers a consistent view without ever taking a lock.
([L07](./lessons/L07-deadlock-mvcc.md))
</content>
