---
title: PostgreSQL — Advanced Relational Dictionary
tags: [postgresql, sql, database, reference, dictionary]
---

# PostgreSQL — Advanced Relational: Dictionary

Exhaustive, alphabetically sorted glossary of terms of art for advanced PostgreSQL and relational database work. Each entry is defined plainly; brief examples are included where they sharpen the meaning. Version-specific limits and defaults change across releases — always verify against the official PostgreSQL documentation for your version.

---

## A

**ACID** — The four properties that guarantee reliable transaction processing: Atomicity (all or nothing), Consistency (constraints are never violated), Isolation (concurrent transactions don't corrupt each other's view), and Durability (committed data survives crashes). PostgreSQL satisfies all four, with isolation strength configurable per transaction.

**Advisory lock** — An application-level cooperative lock that PostgreSQL tracks but does not enforce on any real object; your code decides what the lock "means." Acquired with `pg_advisory_lock(key)` and released explicitly or at session end. Useful for mutual exclusion between application workers without locking a table row.

**Aggregate function** — A function that reduces many rows to a single value: `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`, plus statistical and ordered-set variants. Aggregates are applied after `WHERE` filtering and before `HAVING` filtering. User-defined aggregates can be created with `CREATE AGGREGATE`.

**ANALYZE statistics** — The process (and the command `ANALYZE`) that scans a sample of each table and updates the catalog tables `pg_statistic` and `pg_class` with column-level statistics such as most-common values, histograms, and the row count estimate (`reltuples`). The query planner relies on these statistics to choose access paths; stale statistics lead to bad plans.

**Autovacuum** — A background daemon that automatically runs `VACUUM` and `ANALYZE` on tables that accumulate enough dead tuples or have stale statistics. Controlled by a family of `autovacuum_*` GUC parameters, both globally and per table via `ALTER TABLE ... SET (autovacuum_vacuum_scale_factor = ...)`. Disabling it is almost always a mistake.

---

## B

**B-tree index** — The default and most general PostgreSQL index type, organized as a balanced tree of pages. Supports equality (`=`) and range (`<`, `>`, `BETWEEN`) queries on sortable data types. The overwhelming majority of indexes are B-trees; prefer another type only when B-tree cannot support the operator class you need.

**Bitmap heap scan** — A two-phase access method where the planner first builds a bitmap of matching heap block addresses from one or more indexes, then fetches only those blocks. Avoids random I/O per row by batching heap accesses. The bitmap may be "lossy" (block-level) if it grows too large to hold exact row addresses in `work_mem`.

**Bitmap index scan** — The first phase of a bitmap heap scan: reads an index and produces a bitmap of heap block or row locations. Multiple bitmap index scans can be combined with `BitmapAnd` or `BitmapOr` nodes before the heap fetch.

---

## C

**Common table expression (CTE)** — A named, temporary result set defined with the `WITH` clause and referenced one or more times in the main query. In PostgreSQL, a non-recursive CTE is an optimization fence by default in versions before 12; from PostgreSQL 12 onward the planner can inline CTEs it judges beneficial, or you can force materialization with `MATERIALIZED`. CTEs improve readability for complex multi-step queries.

**Composite index** — An index built on two or more columns, e.g., `CREATE INDEX ON orders (customer_id, created_at)`. The leftmost-prefix rule determines which leading columns must appear in a query's `WHERE` clause for the index to be usable; a composite index on `(a, b, c)` can serve queries filtering on `a`, `a,b`, or `a,b,c` but not on `b` alone.

**Connection pooling** — The practice of maintaining a pool of already-established database connections that application processes share, rather than each application thread opening its own connection. PostgreSQL spawns a backend process per connection, making connection overhead non-trivial at scale; a pooler like PgBouncer sits in front and multiplexes many client connections over fewer server connections.

**Containment operator (@>)** — A JSONB (and array) operator that tests whether the left-hand value contains the right-hand value structurally. For JSONB, `'{"a":1,"b":2}'::jsonb @> '{"a":1}'::jsonb` returns true. GIN indexes on JSONB columns accelerate `@>` lookups significantly.

**Correlated subquery** — A subquery that references columns from the outer query, causing it to be re-evaluated for each row of the outer query. `SELECT * FROM orders o WHERE o.amount > (SELECT AVG(amount) FROM orders WHERE customer_id = o.customer_id)` is a classic example. Correlated subqueries can be slow; they are often replaceable with a join or window function.

**Covering index** — An index that contains every column a query needs, so the planner can return results from the index alone without touching the heap. Achieved in PostgreSQL via the `INCLUDE` clause: `CREATE INDEX ON orders (customer_id) INCLUDE (amount, status)`. Covered queries appear as index-only scans in `EXPLAIN`.

---

## D

**Dead tuple** — A row version that is no longer visible to any active transaction. Dead tuples accumulate in heap pages as rows are updated or deleted (because MVCC keeps old versions until they are no longer needed). `VACUUM` reclaims the space occupied by dead tuples and marks it reusable; without regular vacuuming, tables bloat.

**Deadlock** — A cycle of two or more transactions each waiting for a lock held by another in the cycle. PostgreSQL detects deadlocks automatically and resolves them by aborting one of the transactions with error `40P01`. Design applications to acquire locks in a consistent order to minimize deadlock frequency.

**Declarative partitioning** — PostgreSQL's built-in table partitioning syntax (introduced in version 10, significantly improved since) where you define a parent table with a `PARTITION BY` clause (`RANGE`, `LIST`, or `HASH`) and attach child partition tables. The planner can prune irrelevant partitions at plan time (partition pruning), and DML routes to the correct child automatically. Check current docs for attach/detach and default-partition behavior.

**Denormalization** — Intentionally violating normalization rules by storing redundant or pre-computed data to improve read performance. Common examples: storing a `total` column computed from line items, or duplicating a user's name into every order row. Denormalization trades write complexity and consistency risk for faster reads; use it deliberately, not as a default.

---

## E

**EXISTS** — A predicate that returns true if a subquery produces at least one row. `SELECT * FROM customers c WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id)`. The database stops evaluating the subquery as soon as one row is found, making `EXISTS` efficient for semi-join patterns, often equivalent to and sometimes faster than an `IN` subquery.

**EXCEPT** — A set operation that returns rows from the first query that do not appear in the second query (set difference). `EXCEPT` eliminates duplicates; `EXCEPT ALL` retains them proportionally. Requires both result sets to have the same number and compatible column types.

**EXPLAIN ANALYZE** — A command that executes the query and returns the query plan annotated with actual run-time statistics: actual rows, actual time per node, loop counts, and buffer usage. The planned estimates appear alongside actuals, making large discrepancies (bad row estimates) immediately visible. Always use `EXPLAIN (ANALYZE, BUFFERS)` for thorough diagnosis; note that `EXPLAIN ANALYZE` runs the query for real, so wrap data-modifying statements in a transaction you roll back.

**Expression index** — An index built on the result of an expression rather than a plain column, e.g., `CREATE INDEX ON users (lower(email))`. Queries that use the same expression in their `WHERE` clause can use the index. Useful for case-insensitive lookups or derived values without adding a generated column.

---

## F

**Failover** — The process of promoting a standby server to primary when the current primary becomes unavailable. In PostgreSQL setups this can be manual or automated via tools such as Patroni, repmgr, or cloud-managed offerings. After failover, the old primary must not be allowed to accept writes ("split-brain" prevention) before it can rejoin as a standby.

**Foreign key** — A column (or set of columns) in one table that references the primary key (or a unique key) of another table, enforcing referential integrity. Defined with `REFERENCES`: `order_id INT REFERENCES orders(id)`. PostgreSQL enforces the constraint on insert/update of the child table and on delete/update of the parent (with configurable `ON DELETE` / `ON UPDATE` actions: `CASCADE`, `SET NULL`, `RESTRICT`, `NO ACTION`).

**Frame clause** — The part of a window function definition that specifies which rows relative to the current row form the "frame" over which the function computes. Written as `ROWS BETWEEN ...` or `RANGE BETWEEN ...` or `GROUPS BETWEEN ...` after `ORDER BY` in the `OVER (...)` clause. Example: `SUM(amount) OVER (PARTITION BY customer_id ORDER BY created_at ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)` computes a running total.

---

## G

**Generated column** — A table column whose value is always computed from other columns in the same row, defined with `GENERATED ALWAYS AS (expression) STORED`. The stored variant persists the computed value on disk and is indexed normally; PostgreSQL does not currently support virtual (non-stored) generated columns. Useful for exposing a cleaned or transformed view of a column without a separate application step.

**GIN index** — Generalized Inverted Index — an index structure designed for composite values where a single indexed item can match many keys, such as JSONB documents, full-text `tsvector`, or arrays. GIN stores a posting list per key, making containment and element-membership queries fast. GIN indexes are larger and slower to build than B-trees but excel at "does this document contain X?" queries.

**GiST index** — Generalized Search Tree — an extensible index framework that supports arbitrary search strategies through operator classes. Used for geometric types, full-text search with proximity ranking, range types, and network address types. GiST allows overlapping keys (unlike B-tree) and supports nearest-neighbor queries. Less compact than GIN for inverted-list patterns but more versatile for spatial and range queries.

**GROUP BY** — A clause that collapses rows with identical values in the specified columns into a single group, enabling aggregate functions to compute one result per group. `SELECT department, COUNT(*) FROM employees GROUP BY department` returns one row per department. Every column in `SELECT` must either appear in `GROUP BY` or be wrapped in an aggregate, unless it is functionally dependent on the grouped columns.

---

## H

**Hash join** — A join algorithm where the planner builds an in-memory hash table from the smaller ("inner") relation keyed on the join column, then probes it for each row from the larger ("outer") relation. Efficient for large equi-joins when enough `work_mem` is available. If the hash table spills to disk, performance degrades; increase `work_mem` or rethink the query.

**High availability (HA)** — A deployment architecture designed to minimize unplanned downtime, typically via a primary server with one or more standbys and an automated failover mechanism. HA in PostgreSQL is usually achieved with streaming replication plus an external orchestrator (Patroni, repmgr, cloud services). Verify RTO and RPO requirements against your chosen replication mode (synchronous vs. asynchronous).

**HOT update** — Heap Only Tuple update — an optimization where an updated row's new version is stored on the same heap page as the old version and chained directly from it, avoiding an index update entirely. HOT updates are possible only when the updated columns are not part of any index and the new tuple fits on the same page. They reduce write amplification and index bloat on frequently-updated tables.

---

## I

**INCLUDE column** — Columns added to a B-tree index via the `INCLUDE (col1, col2, ...)` clause that are stored in the index leaf pages but are not part of the key and are not used for ordering or pruning. They allow index-only scans to return those extra columns without a heap fetch. `CREATE INDEX ON orders (customer_id) INCLUDE (amount)` lets `SELECT amount FROM orders WHERE customer_id = 1` avoid touching the heap.

**Index-only scan** — An access path where all columns needed by the query are present in the index (as key or INCLUDE columns), so the planner never reads the heap. PostgreSQL still checks the visibility map to confirm row visibility; pages not yet in the visibility map require a heap access. Ideal for frequently-queried, rarely-updated narrow column sets.

**Index scan** — An access path where the planner uses an index to find matching row pointers, then fetches each row from the heap. Efficient when selectivity is high (few rows match) because random heap access per row is acceptable. For low-selectivity queries (many matching rows), a sequential scan is usually faster.

**Inner join** — A join that returns only rows where the join condition is satisfied in both tables. Rows in either table with no match in the other are excluded. The most common join type; `JOIN` without a qualifier is `INNER JOIN`.

---

## J

**JSONB** — A binary storage format for JSON data in PostgreSQL that parses and stores JSON in a decomposed, queryable form (unlike the `JSON` type which stores raw text). JSONB supports indexing via GIN, operators like `@>` (containment) and `->` (field access), and the `jsonb_path_query` / `jsonpath` language. Prefer `JSONB` over `JSON` unless you need to preserve key order or duplicate keys.

---

## L

**LAG** — A window function that returns the value of a column from a previous row within the partition, without a self-join. `LAG(amount, 1) OVER (PARTITION BY customer_id ORDER BY created_at)` returns the amount of the previous order for the same customer. The offset and default value are optional parameters. Its counterpart is `LEAD`, which looks forward.

**Leftmost-prefix rule** — The rule governing composite index usability: a query can use a composite index `(a, b, c)` only if its filter includes the leftmost key column(s) in order. A filter on `(a)` or `(a, b)` can use the index; a filter on `(b)` or `(c)` alone cannot (without a skip-scan, which PostgreSQL's B-tree planner does not yet perform natively). Design composite indexes with the most-selective, most-commonly-filtered columns first.

**Leftover tuple** — See **dead tuple**.

**Logical replication** — A replication mode that streams individual row changes (INSERT, UPDATE, DELETE) based on their logical content rather than binary WAL blocks. Allows replicating specific tables, replicating between different PostgreSQL major versions, and consuming changes in external systems via the logical decoding API. Requires `wal_level = logical` and uses publication/subscription objects.

---

## M

**MVCC (Multi-Version Concurrency Control)** — PostgreSQL's concurrency mechanism that keeps multiple versions of each row so readers never block writers and writers never block readers. Each transaction sees a consistent snapshot of the database as of its start (or statement start, depending on isolation level). Old row versions become dead tuples after no active transaction can see them, and are later reclaimed by `VACUUM`.

---

## N

**Nested loop join** — A join algorithm where for each row in the outer relation the planner scans the inner relation (often via an index) to find matches. Best for small outer sets or when an efficient index exists on the inner table's join column. Degrades to O(n×m) when no index is available on the inner side; the hash join or merge join is usually preferable for large unsorted sets.

**Normalization** — The process of structuring a relational schema to reduce redundancy and dependency, typically by decomposing tables according to normal forms (1NF through BCNF and beyond). The goal is that each fact is stored in exactly one place, minimizing update anomalies. Higher normal forms trade write simplicity for more joins on reads.

**NULL** — A marker indicating an absent or unknown value; it is not zero, not an empty string, and not false. Any arithmetic or comparison involving NULL produces NULL. To test for NULL use `IS NULL` or `IS NOT NULL`, never `= NULL`. NULL's presence means SQL uses three-valued logic.

---

## O

**Outer join** — A join that retains rows from one or both tables even when the join condition is not satisfied, filling unmatched columns with NULL. `LEFT JOIN` keeps all rows from the left table; `RIGHT JOIN` keeps all rows from the right; `FULL OUTER JOIN` keeps all rows from both. Useful when you need all parent rows regardless of whether child rows exist.

---

## P

**Partial index** — An index built over a subset of rows, defined with a `WHERE` clause: `CREATE INDEX ON orders (customer_id) WHERE status = 'pending'`. The index is smaller and faster to maintain than a full index, and queries that match the index predicate can use it. Ideal when a small, high-interest subset of rows drives most queries (e.g., unprocessed queue items).

**PARTITION BY** — Used in two contexts: (1) in window functions, it divides the result set into groups over which the window function operates independently, analogous to `GROUP BY` but without collapsing rows; (2) in `CREATE TABLE ... PARTITION BY`, it defines the partitioning strategy for declarative table partitioning.

**Partition pruning** — The planner's ability to eliminate child partitions from the query plan when the partition key constraint makes them provably unreachable. For example, a `WHERE created_at BETWEEN '2024-01-01' AND '2024-03-31'` on a range-partitioned table causes the planner to skip all other monthly partitions. Pruning can happen at plan time (static) or at execution time (dynamic) for parameterized queries.

**PgBouncer** — A lightweight, widely-used connection pooler for PostgreSQL. It sits between application servers and the database, multiplexing many client connections over fewer server-side connections. Supports three pooling modes — session, transaction, and statement — each with different compatibility trade-offs. Reduces the cost of connection churn in high-concurrency applications.

**pg_stat_statements** — A PostgreSQL extension that tracks execution statistics (calls, total time, mean time, rows, I/O) for every distinct query text seen by the server. Essential for identifying slow or frequently-called queries in production. Enabled by adding it to `shared_preload_libraries` and calling `CREATE EXTENSION pg_stat_statements`.

**pg_trgm** — A PostgreSQL extension that provides trigram-based text similarity and searching. Enables GIN or GiST indexes to accelerate `LIKE '%substring%'` and `ILIKE` queries, as well as fuzzy text matching with the `%` similarity operator. Invaluable for user-facing search features where prefix-based B-tree indexes are insufficient.

**Phantom read** — An anomaly where a transaction re-executes a query and sees new rows ("phantoms") inserted by another committed transaction that were not visible in the earlier execution. In PostgreSQL, `REPEATABLE READ` (snapshot isolation) prevents phantom reads; `READ COMMITTED` does not. This differs from a non-repeatable read, which is about changed values in existing rows.

**Primary key** — A column or set of columns that uniquely identifies each row in a table and is never NULL. PostgreSQL enforces the primary key with a unique B-tree index and a NOT NULL constraint. A table can have at most one primary key. It is the canonical target for foreign key references.

---

## Q

**Query planner** — The component of PostgreSQL that takes a parsed, analyzed query and selects the most cost-efficient execution plan. It evaluates alternative join orders, access paths, and join algorithms using a cost model calibrated by statistics from `ANALYZE`. The planner's estimates and decisions are visible via `EXPLAIN`.

---

## R

**Read Committed** — PostgreSQL's default transaction isolation level. Each statement within a transaction sees a fresh snapshot of committed data as of the moment the statement begins. A second statement in the same transaction may see rows committed after the first statement started, so non-repeatable reads are possible. Suitable for most OLTP workloads that do not require intra-transaction consistency.

**Read replica** — A standby server that applies WAL from the primary and serves read-only queries, offloading reporting and analytics traffic. Read replicas are eventually consistent: they lag behind the primary by some amount (replica lag) and may not reflect the very latest writes.

**Replica lag** — The delay between a write being committed on the primary and it becoming visible on a standby. Measured in bytes of unapplied WAL or in time. High lag can cause stale reads on replicas and, in synchronous replication, can throttle primary write throughput. Monitored via `pg_stat_replication` on the primary.

**Repeatable Read** — An isolation level in PostgreSQL that gives each transaction a consistent snapshot taken at the start of the transaction's first data-modifying statement (not per statement as in Read Committed). Prevents non-repeatable reads and phantom reads. Implemented via MVCC snapshot isolation, not shared locks.

**Recursive CTE** — A `WITH RECURSIVE` query that references itself to process hierarchical or graph-structured data. Composed of a non-recursive seed term and a recursive term joined by `UNION ALL` (or `UNION`). PostgreSQL evaluates the recursive term repeatedly until it produces no new rows, then returns the union of all iterations. Classic use case: traversing a tree of employees and managers.

**ROW_NUMBER** — A window function that assigns a unique sequential integer to each row within its partition, ordered by the `ORDER BY` clause in `OVER(...)`. Unlike `RANK` or `DENSE_RANK`, ties receive distinct numbers (arbitrarily ordered among ties). Frequently used to select the "top N per group" or deduplicate rows.

**Row estimate** — The planner's prediction of how many rows a given plan node will return, derived from column statistics collected by `ANALYZE`. Accurate estimates lead to good plan choices; stale or misleading statistics (skewed distributions, correlated columns) cause bad estimates that result in slow plans. Large discrepancies between estimated and actual rows in `EXPLAIN ANALYZE` output are the first sign of a statistics problem.

---

## S

**SELECT FOR UPDATE** — A locking clause that acquires exclusive row-level locks on the selected rows, blocking other transactions from locking or updating them until the current transaction commits or rolls back. Used to implement optimistic-to-pessimistic lock escalation or to prevent lost updates in read-modify-write cycles. `FOR SHARE` acquires a weaker shared lock; `SKIP LOCKED` skips already-locked rows (useful for queue patterns).

**Self-join** — A join of a table to itself, using two aliases to distinguish the two instances. Used to compare rows within the same table, e.g., finding employees who share a manager: `SELECT a.name, b.name FROM employees a JOIN employees b ON a.manager_id = b.id`.

**Serializable (SSI)** — PostgreSQL's strongest isolation level, implemented via Serializable Snapshot Isolation. Guarantees that the outcome of concurrent transactions is equivalent to some serial (one-at-a-time) execution order. Detects dangerous anti-dependency cycles at runtime and aborts one transaction with a serialization failure (`40001`). Prevents all anomalies including write skew, at the cost of some abort overhead.

**Serialization failure** — An error (`SQLSTATE 40001`) raised when a transaction running at `SERIALIZABLE` isolation is aborted because its execution would have produced a result inconsistent with any serial schedule. Applications must detect this error and retry the transaction from the beginning; it cannot be handled by retrying only part of the transaction.

**Sequential scan** — An access path where the planner reads every page of the table from start to finish. Efficient for large fractions of a table (high-selectivity queries where many rows match) or when no suitable index exists. The planner prefers a sequential scan over an index scan when it estimates that fetching scattered heap pages individually would cost more.

**Snapshot isolation** — The concurrency model underlying `REPEATABLE READ` and `SERIALIZABLE` in PostgreSQL, where each transaction operates on an immutable snapshot of the database taken at a specific point in time. Writers create new row versions rather than modifying existing ones in place; readers see the snapshot-consistent view without acquiring shared locks. Snapshot isolation prevents dirty reads, non-repeatable reads, and phantom reads, but not write skew (at `REPEATABLE READ`; SSI prevents write skew too).

**Streaming replication** — PostgreSQL's primary high-availability replication mechanism, where WAL records are streamed continuously from the primary to one or more standby servers. Standbys apply the WAL and stay current, ready to be promoted. Can be synchronous (primary waits for standby acknowledgment before confirming commit) or asynchronous (primary commits immediately). Configured via `primary_conninfo` on the standby and `synchronous_standby_names` on the primary.

**Synchronous replication** — A streaming replication mode where the primary waits for at least one (or more, configurable) standby to acknowledge receiving and flushing WAL before reporting the transaction as committed. Guarantees zero data loss on failover to the acknowledged standby. Increases commit latency proportional to network round-trip time to the standby; plan accordingly for geographically distributed replicas.

---

## T

**Table bloat** — Wasted space in a heap or index caused by an accumulation of dead tuples and alignment padding that `VACUUM` has reclaimed logically (marked as reusable) but the operating system has not received back. Bloat increases sequential scan times and wastes disk I/O. `VACUUM FULL` or `pg_repack` (an extension) can physically compact the table, but `VACUUM FULL` requires an exclusive lock.

**Three-valued logic** — SQL's logical system with three truth values — TRUE, FALSE, and UNKNOWN — arising from the presence of NULL. A comparison involving NULL evaluates to UNKNOWN, which is treated as FALSE in `WHERE` clauses and `CHECK` constraints. This means `NULL = NULL` is UNKNOWN, not TRUE; use `IS NOT DISTINCT FROM` for NULL-safe equality.

**timestamptz** — `TIMESTAMP WITH TIME ZONE` — a PostgreSQL data type that stores a UTC instant (internally always UTC) and displays it converted to the session's `TimeZone` setting. Unlike `timestamp` (without time zone), `timestamptz` is unambiguous across time zones and handles daylight saving transitions correctly. Prefer `timestamptz` over `timestamp` for any value that represents a moment in real time.

**Transaction ID wraparound** — A failure mode where PostgreSQL's 32-bit transaction ID counter wraps around to zero after approximately two billion transactions, potentially making old rows appear to be in the future and invisible. PostgreSQL prevents this via aggressive autovacuuming of tables approaching the wraparound threshold, which freezes old tuple XIDs. Monitor `age(datfrozenxid)` per database; ignore wraparound warnings at your peril.

**Transaction pooling** — A PgBouncer pooling mode where a server connection is held only for the duration of a single transaction (not an entire client session). Achieves much higher client-to-server connection multiplexing ratios than session pooling, but is incompatible with session-level features such as advisory locks, `SET LOCAL`, and prepared statements without specific configuration. The most common pooling mode for high-concurrency web applications.

**Tuple** — PostgreSQL's internal term for a row or row version. Each physical row on disk is a tuple; MVCC can create multiple tuples (versions) for a single logical row. A tuple has system columns including `xmin` (the transaction that created it), `xmax` (the transaction that deleted or updated it), and `ctid` (its physical location).

---

## U

**UNION ALL** — A set operation that concatenates the result sets of two queries without removing duplicates. Faster than `UNION` (which deduplicates) because it skips the sort or hash step. Use `UNION ALL` when duplicates are acceptable or impossible; use `UNION` only when deduplication is semantically necessary.

---

## V

**VACUUM** — A maintenance command that marks dead tuples as free space for reuse, updates the visibility map, and advances the freeze horizon to prevent transaction ID wraparound. `VACUUM` (standard) runs concurrently with other operations without an exclusive lock. `VACUUM FULL` rewrites the table into a compact form and returns space to the OS, but requires an exclusive lock. Autovacuum runs `VACUUM` automatically; `VACUUM FULL` is typically a manual, scheduled maintenance operation.

**VACUUM FULL** — A variant of `VACUUM` that physically rewrites the entire table (and its indexes) into a new, compacted file and returns freed space to the operating system. Requires an exclusive lock on the table for the full duration, causing downtime. Use `pg_repack` for an online alternative that avoids the exclusive lock for most of the operation.

**Visibility map** — A per-table bitmap (one bit per heap page, or two bits in recent versions) that PostgreSQL maintains to track whether all tuples on a page are visible to all current and future transactions (the "all-visible" flag) and whether all tuples are also frozen (the "all-frozen" flag). Index-only scans use the visibility map to skip heap fetches for all-visible pages. `VACUUM` sets these flags; DML clears them.

---

## W

**Window function** — A function that computes a value for each row based on a related set of rows ("the window") defined by an `OVER (...)` clause, without collapsing rows like an aggregate does. Examples: `ROW_NUMBER()`, `RANK()`, `LAG()`, `SUM() OVER (...)`. The window is partitioned by `PARTITION BY` and ordered by `ORDER BY`; an optional frame clause further limits the window.

**Write amplification** — The phenomenon where a single logical write triggers multiple physical writes. In PostgreSQL, updating a row writes a new tuple to the heap, updates every index that includes the changed column(s), and writes WAL records for all of the above. HOT updates, covering indexes, and partial indexes reduce write amplification. It is also a concern in SSDs where internal write amplification degrades endurance.

**Write skew** — A concurrency anomaly where two transactions each read an overlapping set of rows, make decisions based on that read, and then each write to a non-overlapping subset — such that the combined result violates a constraint that neither transaction individually violated. Classic example: two on-call doctors both see "at least one doctor on call" and both go off call concurrently. Prevented only by `SERIALIZABLE` isolation (SSI) or explicit locking.

---

## X

**xmin** — A system column on every PostgreSQL tuple recording the transaction ID (`xid`) of the transaction that inserted (created) that tuple. The visibility rules use `xmin` to determine whether a tuple is visible to a given snapshot: if the `xmin` transaction has committed and its ID falls within the snapshot's visible range, the tuple is visible. See also: MVCC, tuple, dead tuple.

---

## Z

**Zero-downtime migration** — A schema or data migration strategy designed to run without taking the application offline or causing query errors during the migration window. Common techniques include: adding nullable columns before backfilling data, using `NOT VALID` constraint + separate `VALIDATE CONSTRAINT`, building indexes `CONCURRENTLY`, and deploying application code in backward-compatible phases. PostgreSQL's `CREATE INDEX CONCURRENTLY` and `ADD COLUMN ... DEFAULT` (which since version 11 avoids a full table rewrite for non-volatile defaults) are key tools.

---

*Verify all version-specific behavior, defaults, and limits against the official [PostgreSQL documentation](https://www.postgresql.org/docs/) for your installed version.*
