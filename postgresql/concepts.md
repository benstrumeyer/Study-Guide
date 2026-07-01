# PostgreSQL — Advanced Relational: The Route Up

PostgreSQL rewards a deliberate climb. The rungs below are not arbitrary — each concept builds load-bearing vocabulary for the one above it. Work the handle at each rung before moving on: if you can produce the described output in a real psql session, you own the concept; if you cannot, you have found the exact gap worth filling. Specific version numbers, exact limit thresholds, and operator syntax can shift between releases — treat this guide as a map, not a spec, and verify current behaviour in the official PostgreSQL documentation.

---

## 1. [Beginner] Relational Foundations and the Query Mental Model

**Cluster:** Tables, rows, columns, primary/foreign keys, data types (text, numeric, timestamptz, boolean), NULL semantics and three-valued logic, the logical order of SQL clause evaluation (FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT), and how a single SELECT actually gets resolved.

**Handle:** Given a small multi-table schema, hand-trace a SELECT with WHERE, GROUP BY, HAVING, and ORDER BY by writing out which clause runs in what order and what NULL does at each step — then confirm against psql output.

Understanding the *logical* order of clause evaluation (distinct from the physical execution order the engine may choose) is the single most important mental model in SQL. NULL's three-valued logic — where `NULL = NULL` is not TRUE but UNKNOWN — is the source of more subtle bugs than any other feature; internalise it here so it does not ambush you inside window functions or outer joins later.

---

## 2. [Beginner] Joins and Set Operations

**Cluster:** INNER vs LEFT/RIGHT/FULL OUTER joins, CROSS joins, self-joins, join conditions vs WHERE filters (and how moving a predicate changes outer-join results), multi-table joins, and the set operators UNION/UNION ALL, INTERSECT, EXCEPT.

**Handle:** Write a report that combines four tables, deliberately uses a LEFT JOIN to preserve unmatched rows, and demonstrates the bug where putting a right-table filter in WHERE silently turns an outer join into an inner join — then fix it by moving the predicate into the ON clause.

The ON-vs-WHERE distinction for outer joins is one of the most common correctness bugs in production queries. Set operators require column-count and type compatibility and differ critically on duplicate handling (UNION vs UNION ALL) — understanding both positions you to recognise accidental data loss in reporting pipelines.

---

## 3. [Novice] Aggregation, Subqueries, and CTEs

**Cluster:** GROUP BY and aggregate functions (COUNT, SUM, AVG, MIN/MAX, array_agg, string_agg), FILTER clauses, scalar/correlated/derived subqueries, EXISTS vs IN, common table expressions (WITH), and recursive CTEs for hierarchies and graphs.

**Handle:** Refactor a tangled nested-subquery query into a readable chain of CTEs, then add a recursive CTE that walks a parent/child hierarchy (e.g., an org chart or category tree) to a fixed depth.

CTEs improve readability but are not always a performance win — the planner's CTE behaviour (inline vs materialisation fence) has changed across major releases, so verify EXPLAIN output after refactoring. Recursive CTEs unlock graph traversal inside SQL itself, which removes a whole class of application-side loop logic.

---

## 4. [Novice] Window Functions and Analytical SQL

**Cluster:** OVER(), PARTITION BY, ORDER BY within a window, ranking (ROW_NUMBER, RANK, DENSE_RANK), offset functions (LAG, LEAD), running aggregates, frame clauses (ROWS vs RANGE, UNBOUNDED PRECEDING), and how windows differ from GROUP BY by keeping every row.

**Handle:** Produce a query that computes per-customer running totals, a 7-row moving average, and a "rank within group" column in a single pass — then explain why GROUP BY could not produce the same row-preserving output.

Frame clauses (ROWS vs RANGE) control exactly which peer rows are included in each aggregate, and getting them wrong produces silently incorrect moving averages. Window functions are evaluated after WHERE and GROUP BY but before ORDER BY and LIMIT, so they cannot filter their own output — that requires a wrapping subquery or CTE.

---

## 5. [Intermediate] Reading EXPLAIN ANALYZE and the Planner

**Cluster:** EXPLAIN vs EXPLAIN ANALYZE (estimated vs actual), reading the plan tree bottom-up, scan nodes (Seq Scan, Index Scan, Index Only Scan, Bitmap Heap/Index Scan), join strategies (Nested Loop, Hash Join, Merge Join), estimated vs actual rows and what a bad estimate signals, cost units, and the role of ANALYZE/statistics.

**Handle:** Take a slow query, run EXPLAIN (ANALYZE, BUFFERS), identify the most expensive node and the row-estimate mismatch driving a bad plan, and write a one-paragraph diagnosis naming the node, the cause, and the fix you'd try.

Cost units are arbitrary and relative — what matters is proportion between nodes, not absolute numbers. A large gap between estimated and actual rows is the primary signal that table statistics are stale or that the planner lacks a multi-column statistic; both are fixable without touching the query. The BUFFERS option reveals whether your bottleneck is I/O or computation, which dictates whether indexing or query rewriting is the right lever.

---

## 6. [Intermediate] Indexing Strategy

**Cluster:** B-tree internals and when they apply, composite indexes and column ordering, the leftmost-prefix rule, covering indexes and INCLUDE columns for index-only scans, partial indexes, expression/functional indexes, GIN and GiST for full-text/array/JSONB/geometric data, and the write-amplification and maintenance cost of every index.

**Handle:** For a given read-heavy table and its top three queries, design the minimal set of indexes (choosing column order, a partial index, and one covering index), verify each turns a Seq Scan into the intended index scan via EXPLAIN, and justify why you did NOT add a fourth.

The discipline here is restraint: every index slows writes and consumes storage, and an index that is never chosen by the planner is pure overhead. Composite index column order follows selectivity and query shape, not intuition — high-selectivity equality columns first, then range columns. INCLUDE columns allow index-only scans without inflating the key size, which is particularly valuable on wide tables.

---

## 7. [Advanced] MVCC, Vacuum, and Bloat

**Cluster:** Multi-Version Concurrency Control and row versions (tuples), xmin/xmax visibility, dead tuples produced by UPDATE/DELETE, autovacuum and what VACUUM vs VACUUM FULL do, table and index bloat, the visibility map's role in index-only scans, transaction ID wraparound and why it must be prevented, and HOT updates.

**Handle:** Reproduce table bloat by running a churn workload, observe dead tuples and bloat via pg_stat_user_tables and a bloat query, then show that autovacuum (or a manual VACUUM) reclaims visibility and restores index-only scans — and explain when VACUUM FULL is the wrong tool.

Transaction ID wraparound is an existential threat: Postgres will refuse new writes to prevent it, so autovacuum tuning is not optional on high-write databases. VACUUM FULL rewrites the table (takes an exclusive lock) and should almost never be used on a live production system — bloat is better managed by tuning autovacuum aggressiveness or using pg_repack. HOT (Heap Only Tuple) updates avoid index entry churn when non-indexed columns change, and understanding them explains why adding an index to every column is counterproductive.

---

## 8. [Advanced] Transactions, Isolation, and Concurrency Control

**Cluster:** ACID, the four SQL isolation levels and what Postgres actually implements (Read Committed default, Repeatable Read as snapshot isolation, Serializable via SSI), the anomalies each prevents (dirty/non-repeatable reads, phantoms, write skew), explicit locking (FOR UPDATE, FOR SHARE), lock contention and deadlocks, advisory locks, and serialization-failure retry patterns.

**Handle:** Construct two concurrent transactions that produce a write-skew anomaly under Repeatable Read, then show Serializable detects and aborts one with a serialization failure — and write the application-side retry loop that makes Serializable usable in production.

Postgres does not implement all four SQL isolation levels as described in the standard — Read Uncommitted behaves like Read Committed, and Serializable uses Serializable Snapshot Isolation (SSI) rather than traditional locking. Write skew (two transactions each read a set and update a disjoint part of it based on what they read) is the hardest anomaly to reason about and the one most often discovered only in production. Any code path that runs at Serializable must be prepared to catch and retry serialization failures transparently.

---

## 9. [Expert] JSONB, Extensions, and Schema Design That Scales

**Cluster:** JSONB vs JSON and operators/path queries (->, ->>, @>, jsonb_path_query), GIN indexing of JSONB, when to model with JSONB vs normalized columns, normalization and denormalization tradeoffs, constraints and generated columns for integrity, key extensions (pg_stat_statements, pg_trgm, postgis, uuid/crypto), and schema evolution / safe migrations under load.

**Handle:** Take a feature with semi-structured data and design a hybrid schema — normalized columns for the queried/constrained fields, a GIN-indexed JSONB column for the flexible rest — then write a zero-downtime migration that adds a NOT NULL column to a large table without a long table lock.

JSONB stores a binary-decomposed representation that supports fast key lookups and GIN containment queries; plain JSON is stored as text and re-parsed on every access — prefer JSONB for almost every use case. Zero-downtime migrations on large tables are non-trivial: adding a NOT NULL column with a default in older Postgres versions rewrites the entire table, while newer versions can defer the rewrite; always verify the behaviour of your specific version before applying to production. pg_stat_statements is one of the most operationally valuable extensions available — enable it early and query it regularly to find your actual slow statements.

---

## 10. [Master] Partitioning, Replication, Pooling, and Production Architecture

**Cluster:** Declarative partitioning (range/list/hash) and partition pruning, streaming (physical) replication and read replicas, synchronous vs asynchronous replication and replica lag, logical replication for selective/cross-version data movement, connection pooling (why Postgres connections are expensive, transaction vs session pooling with a pooler like PgBouncer), failover/high-availability concepts, and reasoning about consistency vs availability tradeoffs at scale.

**Handle:** Design the data tier for a high-write, high-read service: a partitioning scheme for a fast-growing time-series table, a primary plus read replicas with a stated tolerance for replica lag, and a connection-pooling layer — then write a one-page architecture note defending each choice and naming the failure mode each guards against (and pointing to current docs to verify version-specific limits).

Each Postgres connection spawns a backend process, making connection count a hard resource constraint at scale — connection pooling in transaction mode (where a server connection is held only during an active transaction) multiplies effective throughput but breaks session-level features like prepared statements and advisory locks, so the tradeoffs must be deliberate. Synchronous replication eliminates data loss on primary failure but adds latency to every write commit; asynchronous replication preserves write performance but accepts some lag. Logical replication enables selective table-level replication and cross-major-version migration, but it has its own set of limitations (no DDL replication, no large-object support in some configurations) that must be verified against current documentation before relying on it.
