# PostgreSQL — Advanced Relational: The Complete Ten-Level Course

PostgreSQL is a relational database, but "relational database" undersells it: it is a query planner, a concurrency engine, a storage system, and a distributed-systems platform all wearing SQL as a costume. This course climbs ten deliberate rungs — from "what does a SELECT actually do" to "design a production data tier that survives failure at scale." Each level builds vocabulary the next level assumes you already have. By Level 10 you will be able to: trace exactly how any query is evaluated and why NULL bites beginners; combine and summarize data fluently with joins, aggregates, CTEs, and window functions; read an EXPLAIN ANALYZE plan and diagnose *why* it's slow rather than guessing; design indexes deliberately instead of superstitiously; explain what MVCC actually does to your rows and why vacuum is not optional; reason correctly about which concurrency anomalies your isolation level does and does not prevent; make a principled call on JSONB vs. normalized columns and ship a zero-downtime migration; and architect partitioning, replication, and connection pooling for a system that must stay up.

**How to use this lesson:** Read it top to bottom once for the map, then treat each level as a place to pause and talk through the concepts out loud — explain the mechanism back in your own words, ask "why" until it clicks, and only move on when you could reproduce the reasoning (not just the syntax) from memory. Specific version numbers and exact thresholds shift between Postgres releases; treat every concrete number here as illustrative and verify current behavior against the official docs before relying on it in production.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Trace a SELECT's logical evaluation order and reason correctly about NULL's three-valued logic |
| 2 | Beginner | Choose the right join type, avoid the ON-vs-WHERE outer-join bug, use set operators deliberately |
| 3 | Novice | Aggregate with GROUP BY/FILTER, choose subquery types correctly, refactor with CTEs, walk hierarchies recursively |
| 4 | Novice | Write window functions for running totals, rankings, and peer comparisons without collapsing rows |
| 5 | Intermediate | Read an EXPLAIN ANALYZE plan tree and diagnose a bad plan from a row-estimate mismatch |
| 6 | Intermediate | Design a minimal, deliberate index set — composite, partial, covering, GIN/GiST — and justify every index you didn't add |
| 7 | Advanced | Explain MVCC, dead tuples, autovacuum, bloat, HOT updates, and transaction ID wraparound |
| 8 | Advanced | Know exactly which anomalies each isolation level prevents, reproduce write skew, and write a serialization-failure retry loop |
| 9 | Expert | Design a hybrid JSONB/normalized schema, use key extensions, and ship a zero-downtime migration |
| 10 | Master | Architect partitioning, replication, and connection pooling for a production data tier, and defend the tradeoffs in writing |

---

## Level 1 — Relational Foundations and the Query Mental Model

**Capability:** Create a table with the right types, define PK/FK relationships, and predict exactly what any SELECT will return before running it — including what NULL does at every step.

**Cluster:** Tables, rows, columns, primary/foreign keys, data types (text, numeric, timestamptz, boolean), NULL semantics and three-valued logic, the logical order of SQL clause evaluation, and how a single SELECT actually gets resolved.

### Teaching

A **relation** (table) is formally a *set* of tuples (rows) sharing a schema — an ordered list of typed columns. "Set" is load-bearing: there's no inherent order to rows in a heap file. Whatever order they come back in without an ORDER BY is an accident of storage and planner choice, not a guarantee — a small unvacuumed table may look "in insertion order" today and stop looking that way the moment autovacuum runs or the table grows. Never rely on implicit order.

**Keys** are how "relational" becomes real. A **primary key** uniquely identifies each row — Postgres enforces this with a unique index plus NOT NULL. A **foreign key** is a column whose values must exist as PK values elsewhere; Postgres refuses inserts that violate this and, depending on your ON DELETE clause, cascades or blocks deletes of still-referenced parents. This is **referential integrity** — the explicit, enforced edges between tables that make joins (Level 2) meaningful rather than accidental.

**Types are not cosmetic.** `integer` overflows around ±2 billion — use `bigint` for IDs at scale. `numeric(p,s)` is exact and correct for money; `float`/`double precision` is IEEE 754 and inexact (`0.1 + 0.2 != 0.3`) — never store money in it. Prefer `timestamptz` over bare `timestamp` for almost everything: it stores UTC internally and converts on display based on session timezone, avoiding silent offset bugs when your app server or a querying developer sits in a different timezone.

**NULL is the single most misunderstood concept in SQL.** It means "unknown or inapplicable" — not zero, not empty string. This creates **three-valued logic**: any comparison involving NULL evaluates to UNKNOWN, not TRUE or FALSE. Critically, `NULL = NULL` is UNKNOWN, not TRUE — two unknowns aren't provably equal. A WHERE clause only lets TRUE rows through; UNKNOWN rows are silently dropped, exactly like FALSE rows, which is why `WHERE col = NULL` always returns zero rows (use `IS NULL`/`IS NOT NULL` instead). The same logic infects AND/OR: `TRUE AND UNKNOWN` is UNKNOWN, `FALSE OR UNKNOWN` is UNKNOWN. This means `WHERE NOT (condition)` does *not* catch rows where `condition` involved a NULL — `NOT UNKNOWN` is still UNKNOWN. In aggregates, NULL is silently skipped by default (`SUM`, `AVG`, `COUNT(col)`) — but `COUNT(*)` counts every row regardless. Confusing `COUNT(*)` with `COUNT(col)` is a constant, subtle bug.

**The heart of the lesson: write order vs. logical evaluation order.** You write `SELECT ... FROM ... WHERE ... GROUP BY ... HAVING ... ORDER BY ... LIMIT`, but Postgres logically evaluates `FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT`. Each step consumes the previous step's output. This single fact explains almost every beginner SQL error:
- You can't use a SELECT alias in WHERE (WHERE runs before SELECT computes the alias) — but you *can* use it in ORDER BY (which runs after).
- You can't filter on an aggregate in WHERE (aggregates are resolved in/around SELECT and GROUP BY, both later than WHERE) — that's what HAVING is for.
- LIMIT without ORDER BY returns an arbitrary N rows, not "the first N."
- Every SELECTed column must be either a GROUP BY key or wrapped in an aggregate — Postgres refuses ambiguous selections (unlike MySQL's historically permissive default).

**Prove it:** Given a small multi-table schema, hand-trace a SELECT with WHERE, GROUP BY, HAVING, and ORDER BY — write out which clause runs in what order and what NULL does at each step — then confirm the trace against real psql output.

---

## Level 2 — Joins and Set Operations

**Capability:** Reliably choose between INNER/LEFT/RIGHT/FULL OUTER joins and predict the exact row count each produces; know why moving a filter into ON vs. WHERE changes outer-join results; use UNION/UNION ALL/INTERSECT/EXCEPT deliberately.

**Cluster:** INNER vs LEFT/RIGHT/FULL OUTER joins, CROSS joins, self-joins, join conditions vs WHERE filters, multi-table joins, and the set operators UNION/UNION ALL, INTERSECT, EXCEPT.

### Teaching

Conceptually, a join computes the **cartesian product** of two tables (every row paired with every row), then keeps only pairs satisfying the join condition. The planner never literally materializes this — it uses index lookups, hash joins, or merge joins — but the mental model ("pair everything, then filter") is exactly right for reasoning about which rows survive.

**INNER JOIN** keeps only matched pairs; unmatched rows on either side vanish. **LEFT [OUTER] JOIN** keeps every left-side row, filling unmatched right-side columns with NULL. **RIGHT JOIN** is the mirror (rare in practice — flip table order and use LEFT instead, it reads more naturally). **FULL OUTER JOIN** keeps unmatched rows from both sides. **CROSS JOIN** is the raw, unfiltered cartesian product — legitimate for generating combinations (a date-series calendar) but catastrophic if triggered by accident on large tables. A **self-join** joins a table to itself via two aliases — the standard way to compare rows within one table (e.g., employees to their own managers).

**The single most important idea in this level: ON is evaluated as part of the join; WHERE is evaluated after all joins complete.** For INNER JOIN this distinction is invisible — non-matches are already gone either way. For OUTER joins it is everything. Consider a LEFT JOIN from customers to orders, intending "all customers, with 2024 orders if any":

```sql
-- WRONG: silently converts the LEFT JOIN into an INNER JOIN
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.created_at >= '2024-01-01';
```

The LEFT JOIN runs first and produces every customer — non-buyers get NULL in every `o.*` column, including `o.created_at`. Then WHERE evaluates `NULL >= '2024-01-01'`, which is UNKNOWN, not TRUE — so those customers are dropped. The LEFT JOIN accomplished nothing; you got an INNER JOIN by accident. **The fix: move any predicate that references only the right-side table into the ON clause**, where it becomes part of the matching condition rather than a post-join filter:

```sql
LEFT JOIN orders o ON o.customer_id = c.id AND o.created_at >= '2024-01-01'
```

Now customers with no qualifying orders still appear, correctly, with NULLs. Rule of thumb: a filter on the right-side table of a LEFT JOIN belongs in ON; a filter on the left-side (anchor) table, or on both sides jointly, is fine in WHERE. This same reasoning explains **fanout**: joining a one-to-many relationship (orders → order_items) and then running `COUNT(*)` counts the many-side rows, not the one-side entities — use `COUNT(DISTINCT o.id)` to count distinct orders.

Multi-table joins chain left-to-right conceptually (the optimizer may reorder internally) — join tables in dependency order, and if any join in a LEFT JOIN chain is accidentally INNER, everything downstream loses its "preserve unmatched" property.

**Set operations combine rows vertically** (stacking), unlike joins (combining horizontally). Both sides need the same column count and compatible types; result column names come from the *first* SELECT only. **UNION ALL** stacks everything, duplicates included — it's the default choice, fast, no dedup cost. **UNION** deduplicates via sort/hash — reach for it only when duplicates are confirmed and undesirable. **INTERSECT** returns rows in both result sets; **EXCEPT** returns rows in the first but not the second (a clean alternative to a LEFT JOIN/IS NULL "what's missing" pattern). Watch for NULL-safe join conditions too: `NULL = NULL` is never TRUE in a join condition either — use `IS NOT DISTINCT FROM` if you actually need NULLs to match.

**Prove it:** Write a report combining four tables that deliberately uses a LEFT JOIN to preserve unmatched rows, demonstrate the bug where a right-table WHERE filter silently turns it into an INNER JOIN, then fix it by moving the predicate into ON.

---

## Level 3 — Aggregation, Subqueries, and CTEs

**Capability:** Write GROUP BY queries confidently with FILTER for subset aggregation; distinguish scalar/derived/correlated subqueries and choose EXISTS over IN when NULLs are possible; refactor nested logic into CTE chains; write recursive CTEs for hierarchies.

**Cluster:** GROUP BY and aggregate functions (COUNT, SUM, AVG, MIN/MAX, array_agg, string_agg), FILTER clauses, scalar/correlated/derived subqueries, EXISTS vs IN, common table expressions (WITH), and recursive CTEs for hierarchies and graphs.

### Teaching

**GROUP BY** partitions the WHERE-filtered row set into buckets, one per unique combination of grouping columns. Once collapsed, you may only SELECT grouping columns or aggregate expressions — anything else is ambiguous (which of the many rows in a bucket would supply that value?) and Postgres refuses it outright. Standard aggregates — `COUNT(*)` vs `COUNT(col)` (the latter skips NULLs), `SUM`, `AVG` (returns numeric, not integer — beware integer division when you write `SUM(x)/COUNT(*)` manually), `MIN`/`MAX`, plus Postgres extras `array_agg` and `string_agg` — cover most needs. The **FILTER clause** — `COUNT(*) FILTER (WHERE salary > 100000)` — computes a conditional aggregate in one pass, replacing what used to require a CASE expression or a self-join, and is often faster.

**Subqueries come in four flavors.** A **scalar subquery** returns exactly one row/column and can be used anywhere a single value fits — Postgres errors if it returns more than one row, returns NULL if it returns zero. A **correlated subquery** references a column from the outer query and re-executes per outer row — correct for genuinely per-row logic but often slow; frequently replaceable by a join or window function. A **derived table** is a subquery in FROM, aliased and treated like a temp table. An **EXISTS** subquery tests only for presence and short-circuits on the first match, making it the fastest option when you only care whether *any* row qualifies.

**EXISTS vs IN is the critical distinction to internalize.** `IN` materializes the full inner result set and tests membership — slow on large inner sets, and dangerous with NULLs: if the `IN` list contains even one NULL, `NOT IN` returns *zero rows*, because `value != NULL` is UNKNOWN, never TRUE, for every comparison. `NOT EXISTS` has no such trap. Rule of thumb: prefer `EXISTS`/`NOT EXISTS` when the inner query touches a real table; reserve `IN` for short literal lists.

**CTEs** (`WITH name AS (...)`) name an intermediate result so later steps read as a pipeline rather than nested parentheses. Multiple CTEs chain, each referencing prior ones. Functionally a CTE and a derived table often produce identical plans — CTEs are mainly a readability and decomposition tool, not automatically a performance boost. Historically (pre-Postgres 12) CTEs were always **optimization fences** — materialized, unable to have predicates pushed through them. From Postgres 12 on, the planner may inline a non-recursive CTE unless you force behavior explicitly with `MATERIALIZED`/`NOT MATERIALIZED`. Always verify actual EXPLAIN output after a refactor rather than assuming fence behavior either way.

**Recursive CTEs** (`WITH RECURSIVE`) have two parts joined by `UNION ALL`: an **anchor query** (the seed/starting rows) and a **recursive step** that joins the CTE to the source table to produce the next level. Postgres runs the anchor once, then repeatedly runs the recursive step against the accumulated "working table" until it produces zero new rows. This is exactly how you walk an org chart or category tree without knowing the depth in advance. Two safety patterns matter: a **depth guard** (`WHERE depth < N`) for development and fixed-depth requirements, and a **cycle-detection array** (tracking visited node IDs, e.g., `NOT (id = ANY(visited_path))`) for genuine graphs where a cycle would otherwise recurse forever. Always use `UNION ALL`, never `UNION`, in the recursive part — deduplicating every iteration is expensive and can break cycle detection.

**Prove it:** Refactor a tangled nested-subquery query into a readable CTE chain, then add a recursive CTE that walks a parent/child hierarchy (org chart or category tree) to a fixed depth.

---

## Level 4 — Window Functions and Analytical SQL

**Capability:** Apply OVER(), PARTITION BY, and ORDER BY inside a window to compute running totals, rankings, and peer-group aggregates without collapsing rows; specify frame clauses correctly; use LAG/LEAD for row-to-row comparisons.

**Cluster:** OVER(), PARTITION BY, ORDER BY within a window, ranking (ROW_NUMBER, RANK, DENSE_RANK), offset functions (LAG, LEAD), running aggregates, frame clauses (ROWS vs RANGE, UNBOUNDED PRECEDING), and how windows differ from GROUP BY by keeping every row.

### Teaching

**The presence of `OVER(...)` is what turns an ordinary aggregate/ranking function into a window function.** `SUM(amount)` without OVER requires GROUP BY and collapses rows into one per group. `SUM(amount) OVER (...)` computes the same kind of value but writes it back onto *every* row without removing any — the row-preservation property is the entire point. Where GROUP BY physically cannot give you both "this individual order's amount" and "the running total up to this order" in one row (you'd need a self-join or correlated subquery, both O(n²) and ugly), a window function does it in one linear pass.

The window has three independently controllable parts. **PARTITION BY** divides rows into independent groups the way GROUP BY does, except nothing is removed — the function just restarts fresh per partition. **ORDER BY** inside OVER defines "before/after" within a partition, giving running calculations meaning; it's completely independent of any query-level ORDER BY. The **frame clause** further narrows which rows within the ordered partition are visible to the function for the current row — and this is the subtlest, highest-stakes piece.

**The default-frame trap is the most common window-function bug.** `OVER (ORDER BY order_date)` with no explicit frame silently defaults to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. In RANGE mode, rows sharing the same ORDER BY value are treated as *peers* and all included together — so two orders on the same date both get the combined running total of all same-date rows, not an incrementing value. `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` treats each physical row distinctly regardless of tied values, which is almost always what you actually want for financial running totals. **Always write an explicit frame clause for aggregate window functions** — never rely on the default.

Common frames: running total from the start = `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`; a 7-row moving average = `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW`; the whole partition (needed for a correct `LAST_VALUE`) = `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING`. Note the `LAST_VALUE` gotcha specifically: with the default frame ending at CURRENT ROW, `LAST_VALUE` just returns the *current* row's value, not the partition's actual last value — you must widen the frame explicitly.

**Ranking functions** need ORDER BY inside OVER: `ROW_NUMBER()` is always unique 1..N with arbitrary tie-breaking; `RANK()` gives tied rows the same rank and then *skips* the next rank (1,2,2,4); `DENSE_RANK()` ties the same way but does *not* skip (1,2,2,3). For "exactly one row per group" (top-N-per-group), ROW_NUMBER is safest regardless of ties. **Offset functions** `LAG(expr, n, default)` / `LEAD(expr, n, default)` fetch a neighboring row's value without a self-join — the classic tool for day-over-day deltas and session-gap detection.

Window functions execute *after* WHERE, JOIN, and GROUP BY — which means **you cannot filter on a window function's result in WHERE** (it doesn't exist yet at that point); wrap the query in a CTE and filter the outer SELECT instead — this is the canonical "top N per group" pattern (`RANK() ... ` inside a CTE, `WHERE rank = 1` outside). If the same window spec repeats across multiple functions, name it once with a `WINDOW w AS (...)` clause to avoid subtle mismatches between "identical" window definitions.

Window functions are not a GROUP BY replacement — if you genuinely want one summary row per group, GROUP BY is still correct and cheaper. Use windows when you need the individual row *and* group context simultaneously.

**Prove it:** In one query, compute per-customer running totals, a 7-row moving average, and a rank-within-group column in a single pass — then explain in your own words why GROUP BY structurally cannot produce that same row-preserving output.

---

## Level 5 — Reading EXPLAIN ANALYZE and the Planner

**Capability:** Run EXPLAIN ANALYZE, read the plan tree bottom-up, recognize scan and join strategy nodes, and diagnose a bad plan by comparing estimated vs. actual row counts.

**Cluster:** EXPLAIN vs EXPLAIN ANALYZE (estimated vs actual), reading the plan tree bottom-up, scan nodes (Seq Scan, Index Scan, Index Only Scan, Bitmap Heap/Index Scan), join strategies (Nested Loop, Hash Join, Merge Join), estimated vs actual rows and what a bad estimate signals, cost units, and the role of ANALYZE/statistics.

### Teaching

Before executing, Postgres's **planner (optimizer)** parses the query, generates candidate physical plans (orderings of scans and joins), assigns each a **cost** using statistics from `pg_statistic`, and picks the cheapest. The plan is a tree of **nodes**, executed bottom-up: leaves produce rows that flow upward to the root, which returns the final result.

**Cost is not seconds** — it's an abstract unit where reading one sequential 8KB page costs a baseline `1.0` (configurable via `seq_page_cost`), random I/O costs more (default `4.0` via `random_page_cost`), and CPU work costs a small fraction per row. Every node shows `(startup cost..total cost)`: startup cost is what's paid before the *first* row emerges (high for Sort/Hash, which must fully process input first); total cost is what's paid to emit everything. The planner minimizes total cost normally, but prefers low startup cost when a query has LIMIT.

`EXPLAIN` alone shows only *estimates* — safe to run on production, instant, but tells you nothing about reality. `EXPLAIN (ANALYZE, BUFFERS)` actually **executes** the query and overlays real measurements: actual rows, actual time (`startup..total` in ms), `loops` (how many times a node ran — critical for the inner side of a Nested Loop), and buffer stats (`shared hit` = fast cache hit, `shared read` = slower disk/OS-cache fetch). Because it really runs the query, wrap data-modifying statements in a transaction you roll back before using ANALYZE on them.

**Read the plan bottom-up, from the most-indented node upward** — the root (top of printed output) is the *last* thing executed, so reading top-down and stopping at the first scary-looking node risks misdiagnosing a symptom as the cause.

**Scan nodes:** Seq Scan reads every page — correct and often fastest when a large fraction of rows will be returned; wrong when only a handful of rows are needed from a big table. Index Scan uses an index to find row pointers, then fetches heap pages — efficient at high selectivity (few matching rows), because a full sequential read amortizes I/O better once the returned fraction gets large. Index Only Scan is like Index Scan but needs no heap fetch at all, because every needed column lives in the index — this requires the **visibility map** to confirm the relevant pages are all-visible (maintained by VACUUM; see Level 7). Bitmap Heap/Index Scan is the two-phase middle ground for moderate selectivity: a Bitmap Index Scan builds an in-memory bitmap of matching heap-block addresses, then a Bitmap Heap Scan fetches those pages in physical order, trading exact per-row random I/O for batched I/O.

**Join strategies:** Nested Loop scans the inner relation once per outer row — great when the outer side is tiny and the inner side has a usable index, catastrophic (O(n×m)) when both sides are large without an index. Hash Join builds an in-memory hash table from the smaller ("build") side, then probes it with the larger ("probe") side — high startup cost, good throughput, degrades if the hash table spills to disk (raise `work_mem` or reconsider the query). Merge Join sorts both sides on the join key and walks them in lockstep — efficient for free when both sides are already sorted (e.g., via an index), otherwise the sort cost dominates.

**The single most valuable diagnostic skill: compare estimated rows vs. actual rows on every node.** A 10x mismatch is a flag; 100x+ usually means the planner chose an entirely wrong strategy, because every decision above that node — join algorithm, memory allocation, join order — was made based on the wrong number. Common causes of misestimates: stale statistics (fix: `ANALYZE table`); correlated predicates the planner assumes are independent (fix: `CREATE STATISTICS` for multi-column correlation); values outside the histogram range; or a function wrapping the column (`date_trunc('day', occurred_at) = X` hides `occurred_at` from statistics entirely — rewrite as an indexable range predicate instead). Statistics come from `ANALYZE`, which populates `pg_statistic`/`pg_stats` with most-common values, histograms, correlation, and `n_distinct`; the per-column **statistics target** (default 100) controls how many MCVs/buckets are stored — raise it for skewed, high-cardinality columns.

Also watch `loops`: a node showing `actual time=0.1..2.3 rows=5 loops=10000` looks trivial per-iteration but contributes `2.3ms × 10000 = 23,000ms` total — multiply before judging cost. And don't blindly add an index the moment you see a Seq Scan — a Seq Scan is *correct* when a query returns a large fraction of a table; check selectivity first.

**Prove it:** Take a slow query, run `EXPLAIN (ANALYZE, BUFFERS)`, identify the most expensive node and the row-estimate mismatch driving the bad plan, and write a one-paragraph diagnosis naming the node, the cause, and the fix you'd try first (ANALYZE, extended statistics, index, or rewrite).

---

## Level 6 — Indexing Strategy

**Capability:** For a table's top queries, design the minimal index set — right column order, one partial index, one covering index — verify each turns a Seq Scan into the intended access path, and justify refusing unnecessary indexes.

**Cluster:** B-tree internals and when they apply, composite indexes and column ordering, the leftmost-prefix rule, covering indexes and INCLUDE columns for index-only scans, partial indexes, expression/functional indexes, GIN and GiST for full-text/array/JSONB/geometric data, and the write-amplification and maintenance cost of every index.

### Teaching

Every index is a standing trade: reads get faster, writes get slower, storage grows. **The discipline of this level is restraint** — an index the planner never chooses is pure overhead, paid on every write forever.

**B-tree internals:** a balanced tree where every leaf entry holds the indexed value(s) plus a **TID** (tuple identifier) pointing to the heap. An index scan traverses the tree (O(log n)) then follows the TID to fetch the actual row — that heap fetch is the hidden cost, because scattered TIDs can mean scattered random I/O. This is exactly why the planner sometimes *prefers* a Seq Scan even when an index exists: at high selectivity (many matching rows), sequential I/O beats thousands of random heap fetches. Selectivity, not index existence, drives the decision — always verify with EXPLAIN, never assume.

**The leftmost-prefix rule** governs composite indexes. An index on `(a, b, c)` is physically sorted by `a`, then `b` within `a`, then `c` within `b`. Queries filtering on `a`, or `(a,b)`, or `(a,b,c)` can use it; queries filtering only on `b` or only on `c` cannot, because those values are interleaved across unrelated `a` groups with no contiguous range to scan. Column order is a design decision driven by actual query shape: **equality columns first, range/sort columns after**. If two queries share a leading prefix, one index serves both.

**Covering indexes and INCLUDE** turn a regular index scan into an index-only scan by making every column the query needs available directly from the index. You can widen the key itself, but that inflates the whole tree; the better tool (Postgres 11+) is `INCLUDE (col1, col2)` — columns stored only in leaf pages, invisible to the tree's navigation structure, adding no cost to internal-node traversal. Index-only scans still depend on the **visibility map**: pages not yet marked all-visible still require a heap fetch to double-check visibility, which is why a heavily-written table benefits less from this technique than a mostly-read one (bridge to Level 7).

**Partial indexes** cover only a WHERE-qualified subset of rows — smaller, cheaper to maintain, and often far more selective than indexing the whole column. Classic uses: `WHERE deleted_at IS NULL` (the active minority), `WHERE processed = false` (a shrinking queue), sparse error flags. The planner uses a partial index only when the query's WHERE clause *logically implies* the index's predicate — a query broader than the index predicate gets no benefit.

**Expression/functional indexes** — `CREATE INDEX ON users (lower(email))` — index the result of an expression rather than a raw column, letting `WHERE lower(email) = X` avoid computing `lower()` on every row during a scan. The expression must be immutable (same inputs, same output forever), since the index value is precomputed and only recalculated when the row itself changes.

**GIN** builds a posting list per distinct element — the right structure for "does this contain X" questions: JSONB key/containment (`@>`, `?`, `?|`, `?&`), array containment, `tsvector` full-text search. It's expensive to build and update — every element in every document generates entries — and `fastupdate` mode (batching writes to a pending list, merged periodically) trades smoother average latency for periodic merge spikes. **GiST** is a pluggable framework, not one algorithm — used for PostGIS geometry, range-type overlap, and pg_trgm fuzzy text matching; it trades some lookup precision (occasional false positives, rechecked) for flexibility B-tree simply cannot express. **BRIN** (mentioned briefly) is a tiny min/max-per-block index, useful only when data is naturally ordered by insertion (e.g., append-only timestamps) — dramatically small, dramatically limited.

**Write amplification** is the standing cost: every INSERT/UPDATE/DELETE touching an indexed column updates every affected index — an UPDATE to an indexed column is really a logical delete-plus-insert in that index. A table with eight indexes pays eight index-maintenance costs per write. And like heap bloat, indexes accumulate dead entries that VACUUM marks reusable but does not physically compact — `REINDEX CONCURRENTLY` is the fix for a bloated index, without blocking reads.

**The workflow that keeps you honest:** pull actual hot queries from `pg_stat_statements` (don't guess), run EXPLAIN ANALYZE on each, identify each query's real access pattern (equality vs. range predicates, what's SELECTed, whether a small subset dominates, whether the column is array/JSONB/tsvector), design the minimal index set, always create with `CREATE INDEX CONCURRENTLY` in production to avoid a write-blocking lock, verify with EXPLAIN again, and after a week of real traffic check `pg_stat_user_indexes` for near-zero-scan indexes worth dropping.

**Prove it:** For a read-heavy table and its top three queries, design the minimal index set (right column order, one partial index, one covering index), verify each turns a Seq Scan into the intended index scan via EXPLAIN, and write down why you refused a tempting fourth index.

---

## Level 7 — MVCC, Vacuum, and Bloat

**Capability:** Explain how Postgres implements MVCC, what xmin/xmax record, why autovacuum exists and what happens when it falls behind, and the difference between VACUUM and VACUUM FULL.

**Cluster:** Multi-Version Concurrency Control and row versions (tuples), xmin/xmax visibility, dead tuples produced by UPDATE/DELETE, autovacuum and what VACUUM vs VACUUM FULL do, table and index bloat, the visibility map's role in index-only scans, transaction ID wraparound and why it must be prevented, and HOT updates.

### Teaching

**MVCC (Multi-Version Concurrency Control)** is why readers never block writers and writers never block readers in Postgres. An UPDATE never overwrites in place — it writes a brand-new **tuple** (row version) and marks the old one expired. A DELETE marks the tuple expired but leaves its bytes in place. Every tuple carries two hidden fields: **xmin** (the transaction ID that inserted it — the tuple becomes visible once xmin commits) and **xmax** (the transaction ID that deleted/superseded it — zero means still live). Each running transaction sees a consistent snapshot as of when it started (or per-statement, depending on isolation level; see Level 8), computed purely from visibility rules over xmin/xmax — no row-level locking required for reads.

The consequence is unavoidable: old versions — **dead tuples** — pile up in heap pages, consuming space and slowing sequential scans and index lookups, until something reclaims them. That something is **VACUUM**. VACUUM scans the table, removes dead tuples no running transaction can still see, marks that space reusable via the **free space map**, and — critically — updates the **visibility map**, a compact per-page bitset recording whether every tuple on a page is visible to all transactions (all-visible bit) and whether all tuples are frozen (all-frozen bit). The visibility map is exactly what makes index-only scans possible (Level 6): a page flagged all-visible lets the executor skip the heap fetch entirely. After a wave of updates, pages lose their all-visible flag and the planner is forced back to heap fetches — bloat degrades performance by more than the extra bytes alone suggest.

**HOT (Heap-Only Tuple) updates** are an important optimization: if an UPDATE doesn't touch any indexed column and the new version fits on the same page as the old one, Postgres chains the new tuple directly from the old slot on the same page — no new index entry required at all. This is why adding an index to every column is counterproductive: it disables HOT for updates touching that column, increasing both write amplification and index bloat. A lower `fillfactor` (leaving room on each page) increases the HOT hit rate for frequently-updated tables.

**VACUUM vs VACUUM FULL is a locking distinction, not just a thoroughness one.** Standard VACUUM runs concurrently with reads and writes, reclaiming space *within* existing pages for reuse — but it does **not** return space to the OS; a 10GB table stays reporting 10GB even after a full vacuum. VACUUM FULL physically rewrites the entire table (and its indexes) into a compact new file and does return space to the OS — at the cost of an **exclusive lock held for the entire operation**, which on a large production table can mean minutes to hours of total unavailability. The practical rule: VACUUM FULL is almost never the right routine tool; reserve it for a table that has permanently shed a large fraction of its rows and needs the disk back immediately. For ongoing bloat, tune autovacuum aggressiveness; for online compaction without an exclusive lock, use `pg_repack`.

**Autovacuum** is the background daemon that triggers VACUUM/ANALYZE automatically once dead tuples cross roughly `autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor × reltuples` (defaults ~50 + 20% of row count) — meaning a million-row table can accumulate 200,000+ dead tuples before autovacuum acts, which is significant bloat on high-churn tables; large write-heavy tables usually need tighter per-table overrides (e.g., `autovacuum_vacuum_scale_factor = 0.01`). Never permanently disable autovacuum to "reduce overhead" — throttle it (`autovacuum_vacuum_cost_delay`/`_cost_limit`) instead; the overhead of a well-tuned autovacuum is far smaller than the overhead of a genuinely bloated table.

**Transaction ID wraparound is the existential threat that makes autovacuum non-optional.** XIDs are 32-bit and wrap around after roughly two billion transactions; if wraparound happened uncontrolled, old rows could appear to be "in the future" and become invisible — a correctness catastrophe. Postgres prevents this through **freezing**: during VACUUM, sufficiently old tuples get their xmin replaced with a special frozen XID considered older than everything, making them permanently visible and immune to wraparound. The health metric is `age(datfrozenxid)` per database (and `relfrozenxid` per table) — if the gap between current XID and the oldest unfrozen XID grows too large, Postgres enters increasingly aggressive forced-vacuum mode, and if it reaches the hard limit, **Postgres refuses all new writes** database-wide until resolved. This is not theoretical; it has taken down production systems. Common causes when wraparound age climbs unexpectedly: a forgotten long-running transaction holding back the freeze horizon (check `pg_stat_activity`), throttled autovacuum, or write volume autovacuum can't keep pace with.

**Prove it:** Reproduce table bloat with a churn workload, observe dead tuples and bloat via `pg_stat_user_tables` and a bloat query, then show autovacuum (or manual VACUUM) reclaims visibility and restores index-only scans — and explain concretely why VACUUM FULL would have been the wrong tool for that scenario.

---

## Level 8 — Transactions, Isolation, and Concurrency Control

**Capability:** Know exactly what Postgres implements behind each isolation-level name, name the anomaly each prevents, use explicit locking deliberately, and handle serialization failures with a retry loop rather than treating them as bugs.

**Cluster:** ACID, the four SQL isolation levels and what Postgres actually implements (Read Committed default, Repeatable Read as snapshot isolation, Serializable via SSI), the anomalies each prevents (dirty/non-repeatable reads, phantoms, write skew), explicit locking (FOR UPDATE, FOR SHARE), lock contention and deadlocks, advisory locks, and serialization-failure retry patterns.

### Teaching

**ACID** — Atomicity, Consistency, Isolation, Durability — is the contract every committed transaction satisfies. Isolation is where all the subtlety lives, because "behaves as if transactions ran one at a time" is expensive to enforce fully, and the SQL standard offers a menu of partial guarantees rather than one absolute one.

**The core mental model for this whole level: isolation levels are defined by which anomalies they rule out by construction, not by "how safe it sounds."** The anomalies, in increasing severity: **dirty read** (seeing another transaction's uncommitted data — impossible in Postgres at any level), **non-repeatable read** (re-reading a row within one transaction and seeing a different value because another transaction committed in between), **phantom read** (re-running a query and seeing new rows another transaction inserted and committed), and **write skew** — the hardest to reason about: two transactions each read an overlapping condition, each independently decide a write is safe based on that read, and the *combined* effect of both writes violates an invariant that *neither write violated alone*. The canonical example: two on-call doctors, a rule requiring at least one always on call, both simultaneously see "the other is covering" and both sign off — leaving zero doctors on call, with neither transaction individually at fault.

**What Postgres actually implements diverges from what the standard's names suggest.** Read Uncommitted is silently promoted to Read Committed — dirty reads never happen in Postgres regardless of what you ask for. **Read Committed** (the default) gives each *statement* a fresh snapshot — a second SELECT in the same transaction can see data committed after the first SELECT started, so non-repeatable reads are possible; fine for most single-statement OLTP work, dangerous for read-then-decide-then-write logic. **Repeatable Read** gives the whole *transaction* one snapshot taken at its first statement — via MVCC snapshot isolation, not locks — which prevents non-repeatable reads and phantoms as a side effect of the snapshot mechanism, but **does not prevent write skew**, because the transaction can base a decision on rows it never itself modifies, and those rows can change underneath it without triggering any conflict. This is the exact gap where the doctor scenario lives, and it's a real, recurring class of production bugs — banking balance checks, inventory reservations, quota enforcement are all vulnerable if built on Repeatable Read alone. **Serializable** uses **Serializable Snapshot Isolation (SSI)**, introduced in Postgres 9.1: it tracks read/write dependencies between concurrent transactions at runtime and, on detecting a dangerous dependency cycle that could only occur under non-serial execution, aborts one transaction with a **serialization failure** (SQLSTATE `40001`). This is dramatically cheaper than traditional predicate-locking serializability (which would block rather than detect-and-abort), and it is the only standard level that prevents write skew.

**Serialization failures are expected, correct, normal events — not bugs.** Postgres's own error hint says "the transaction might succeed if retried"; trust it. **Any application code running at Serializable must wrap its transactions in a retry loop** that catches `40001` (serialization failure) and `40P01` (deadlock) specifically, retries the *whole* transaction from scratch on a fresh connection (never partial retry), and does **not** retry business-logic errors. Equally important: only the database work belongs inside the retry boundary — non-transactional side effects (sending an email, charging a card) that ran during a failed attempt already happened and must not be repeated by retrying the whole request.

**Explicit locking is a different mechanism from isolation levels — locking blocks, isolation levels govern MVCC visibility.** `SELECT ... FOR UPDATE` acquires an exclusive row lock, forcing other `FOR UPDATE`/`FOR SHARE` attempts on those rows to block until commit/rollback — this can fix the same read-then-write race that Serializable fixes, without changing isolation level, by explicitly serializing the specific rows a decision depends on. `FOR SHARE` acquires a weaker lock multiple transactions can hold simultaneously. `NOWAIT` fails immediately instead of blocking; `SKIP LOCKED` skips already-locked rows — the standard pattern for a multi-worker job queue where workers should never contend on the same row. **Advisory locks** (`pg_advisory_lock`/`pg_advisory_xact_lock`) are application-defined locks on a chosen integer key, with no connection to any real row or table — useful for coordinating things like "only one worker runs the nightly batch," independent of any actual data.

**Deadlocks** occur when transactions hold locks in a circular waiting pattern; Postgres detects this automatically and aborts one participant (`40P01`), which the application should retry using the same mechanism as serialization failures. Deadlocks are not random bad luck — they arise from transactions acquiring locks in inconsistent order. The fix is structural: always acquire locks on multiple rows in the same canonical order (e.g., `ORDER BY id`) everywhere in the codebase, and a whole class of deadlocks becomes structurally impossible.

**Prove it:** Construct two concurrent transactions that produce write skew under Repeatable Read, then show Serializable detects and aborts one with a serialization failure — and write the application-side retry loop that makes Serializable safe to ship.

---

## Level 9 — JSONB, Extensions, and Schema Design That Scales

**Capability:** Use JSONB operators and GIN indexing fluently; make a principled call between JSONB and normalized columns; encode integrity with constraints and generated columns; ship a zero-downtime migration on a large live table.

**Cluster:** JSONB vs JSON and operators/path queries (->, ->>, @>, jsonb_path_query), GIN indexing of JSONB, when to model with JSONB vs normalized columns, normalization and denormalization tradeoffs, constraints and generated columns for integrity, key extensions (pg_stat_statements, pg_trgm, postgis, uuid/crypto), and schema evolution / safe migrations under load.

### Teaching

**JSON stores raw text, re-parsed on every access; JSONB decomposes into a binary form on write** — keys sorted, duplicates collapsed (last wins), whitespace stripped — so reads are fast and it supports GIN indexing and the full operator set. Writes are marginally slower due to decomposition. Prefer JSONB for nearly everything; JSON is only justified when you must round-trip exact original text byte-for-byte (audit logs, replaying upstream API payloads verbatim).

**The operator vocabulary is small but must be internalized exactly**, because only some operators are GIN-acceleratable. `->` navigates to a key/index returning JSONB; `->>` does the same returning TEXT; `#>`/`#>>` do the same for a multi-key path. **`@>` (containment)** — "does the left value structurally contain the right?" — is the workhorse operator and the one GIN accelerates directly. `?`/`?|`/`?&` test key existence (single, any-of, all-of) and are also GIN-acceleratable. The SQL/JSON path language (`jsonb_path_query`, `jsonb_path_exists`, and the `@?`/`@@` shorthand operators) adds filters, array subscripts, and recursive descent for sophisticated in-database document queries — also GIN-friendly for `@?`/`@@`. Critically, `->`/`->>` navigation is *not* a containment check and GIN cannot accelerate it — `WHERE attrs->>'color' = 'red'` forces a seq scan or needs a separate expression index; train yourself to reach for `@>` first for equality-style filters.

**GIN indexing of JSONB** decomposes each document into every key-value "entry" and builds an inverted index from entry to matching rows — so `attrs @> '{"color":"red"}'` becomes a direct lookup rather than a scan. For range queries on an extracted numeric field, GIN can't help; you need a separate B-tree **expression index** on that extraction, e.g., `((attrs->>'price')::numeric)`.

**The central judgment call of this level: JSONB vs. normalized columns.** Lean normalized when a field is filtered/sorted/aggregated on, must satisfy NOT NULL or a foreign key, or is present on every row — you get type coercion, constraint enforcement, and planner statistics (Postgres cannot build a histogram for a JSONB field the way it does for a typed column). Lean JSONB when the field's structure varies by row type, the set of fields grows with business logic rather than schema changes, or you're storing an upstream payload for later processing. The canonical mistake in the JSONB direction: pushing a field like `user_id` into `attrs` "because it's flexible" when it's actually a foreign key filtered in most queries — if a field appears in WHERE/ORDER BY or must be NOT NULL, it belongs in a column, full stop. The canonical mistake in the normalized direction: forty nullable columns to cover every possible attribute, most NULL on any given row, each requiring a migration for every new attribute type.

The **hybrid schema** — typed, constrained columns for the universal query-contract fields, one GIN-indexed JSONB column for the genuinely variable rest — is the expert pattern, and you don't have to give up all integrity on the JSONB side: **CHECK constraints** can validate extracted JSONB values (`CHECK ((attrs->>'price')::numeric > 0)`), and **generated columns** (`GENERATED ALWAYS AS (attrs->>'color') STORED`) extract a frequently-queried JSONB field into a real, independently-indexable, statistics-bearing column that Postgres keeps synchronized automatically on every write — the bridge between document flexibility and relational discipline.

**Normalization vs. denormalization** is a related tradeoff: normalization (storing a category name once, in a `categories` table) eliminates update anomalies but costs a join on every read; denormalization (copying that name into every row) trades write overhead and staleness risk for read speed. The expert default is: start normalized, measure, and denormalize surgically only where evidence — not speculation — demands it.

**Key extensions worth knowing by name:** `pg_stat_statements` (per-query-shape execution stats — calls, total/mean time, rows; the first tool for any slow-query investigation, requires `shared_preload_libraries`); `pg_trgm` (trigram similarity, enabling GIN/GiST-accelerated `LIKE '%substring%'`/`ILIKE`/fuzzy matching that plain B-tree cannot do); `PostGIS` (full geometry/geography types and spatial indexing — never hand-roll geometry math over two float columns); `pgcrypto`/`uuid-ossp` (`gen_random_uuid()` for globally-unique, non-sequential, non-guessable IDs). Extensions are not free — each adds upgrade surface, potential security patches, and cognitive load; install them because they solve a real, present problem.

**Zero-downtime migrations are where expert schema knowledge diverges sharply from intermediate knowledge.** Adding a NOT NULL column with a computed default to a large live table can (depending on version and default type) require rewriting every row under an `ACCESS EXCLUSIVE` lock that blocks all reads and writes — a self-inflicted outage. **The standard three-step playbook:** (1) add the column nullable with no default (a brief metadata-only lock in modern Postgres for constant defaults — verify your version); (2) backfill in small batches with a short `pg_sleep` between batches, never as one giant UPDATE (a single massive UPDATE holds row locks for its whole duration, blocks autovacuum, and can spike replication lag); (3) add the NOT NULL guarantee via `CHECK (col IS NOT NULL) NOT VALID` (records the constraint without scanning existing rows), then `VALIDATE CONSTRAINT` (scans rows but takes only a `SHARE UPDATE EXCLUSIVE` lock — non-blocking to reads/writes), then finally `ALTER COLUMN ... SET NOT NULL` (now catalog-only and instant, because Postgres can prove the invariant from the already-validated constraint). Skipping the VALIDATE step and going straight to SET NOT NULL forces a full-table scan under a blocking assumption you haven't actually proven — defeating the entire pattern. Always `ANALYZE` the table after a large backfill so the planner has fresh statistics on the new column.

**Prove it:** Take a feature with semi-structured data, design a hybrid schema (normalized columns for the queried/constrained fields, GIN-indexed JSONB for the flexible rest), then write a zero-downtime migration adding a NOT NULL column to a large table without a long table lock.

---

## Level 10 — Partitioning, Replication, Pooling, and Production Architecture

**Capability:** Design and operate declarative partitioned tables with pruning; configure and reason about streaming/logical replication and its consistency tradeoffs; explain why connections are expensive and configure transaction-mode pooling; reason about consistency vs. availability under failure.

**Cluster:** Declarative partitioning (range/list/hash) and partition pruning, streaming (physical) replication and read replicas, synchronous vs asynchronous replication and replica lag, logical replication for selective/cross-version data movement, connection pooling (why Postgres connections are expensive, transaction vs session pooling with a pooler like PgBouncer), failover/high-availability concepts, and reasoning about consistency vs availability tradeoffs at scale.

### Teaching

**Declarative partitioning** (stable since Postgres 10) defines a parent table as a logical container; you insert into the parent and Postgres routes each row to the correct child **partition** automatically. **Range partitioning** — the natural fit for time-series data — divides rows by contiguous ranges of a column, typically a timestamp: January's events live in one partition, February's in another. The payoff is **partition pruning**: a query with `WHERE occurred_at BETWEEN X AND Y` lets the planner read the partition boundaries and skip every partition that provably cannot match, touching only the relevant fraction of total data — automatic, not a hint you configure per query. **List partitioning** divides by exact membership in a value set (region codes, tenant IDs) — right for low-cardinality equality predicates. **Hash partitioning** distributes rows evenly by hash-modulo — good for spreading write load with no natural range, but it does not help range-based pruning, only equality lookups.

The most underappreciated operational win: **old partitions become cheap data-lifecycle handles.** Deleting two-year-old data from a giant unpartitioned table means a slow DELETE that rewrites hot pages and bloats the table. With partitioning, you `DROP TABLE events_y2023m01` — a metadata operation returning in milliseconds, freeing disk immediately, no bloat generated at all. **A hard constraint to internalize: Postgres has no global indexes** — every partition has its own local indexes, and any UNIQUE constraint on the parent must include the partition key, because uniqueness cannot be enforced across partitions. This shapes your ID strategy up front — a BIGSERIAL id is still globally unique by construction of the sequence even without a cross-partition unique index enforcing it.

**Streaming (physical) replication** ships raw WAL (write-ahead log) bytes continuously from a primary to one or more standbys, which apply them to maintain a byte-for-byte mirror — including every table, index, and catalog. A standby in **hot standby mode** serves read-only queries while continuously applying WAL, which is how **read replicas** offload reporting/analytics traffic from the primary. **Asynchronous replication** (the default) commits on the primary and returns success before any standby confirms receipt — high throughput, low latency, but a primary crash immediately after commit can lose data that never reached a standby. **Synchronous replication** makes the primary wait for at least one standby's WAL acknowledgment before confirming commit — zero data loss on failover to that standby, at the cost of added commit latency proportional to network round-trip; if the named synchronous standby disappears, the primary blocks commits entirely until reconfigured. **Replica lag** — the gap between a primary commit and its visibility on a standby — is the practical concern under async replication; it grows under write bursts, network saturation, or a standby query causing "query conflict" with WAL cleanup (`hot_standby_feedback` can suppress this at the cost of possibly delaying vacuum on the primary). Monitor via `pg_stat_replication` on the primary and `pg_last_xact_replay_timestamp()` on the standby, and alert against an explicitly stated lag tolerance.

**Logical replication** is fundamentally different: it decodes WAL into logical row-level change events (INSERT/UPDATE/DELETE) sent over a publication/subscription channel, rather than shipping raw bytes. This enables replicating specific tables only, replicating across different Postgres major versions (the mechanism behind zero-downtime major-version upgrades), and feeding external consumers (Kafka, analytics warehouses). Its limitations matter operationally: DDL is not replicated automatically, sequences are not replicated, and large-object support has gaps in some configurations — always verify current docs before depending on it.

**Connection pooling exists because every Postgres backend is a forked OS process** — real memory overhead, a file descriptor, participation in lock-management structures — and establishing one (TCP handshake, auth, SSL negotiation, fork) costs milliseconds that dominate the latency of a fast query if paid on every request. A pool inside your application process helps only within that process; at scale, `(instances) × (pool size per instance)` still overwhelms Postgres's `max_connections`. **The production answer is a server-side pooler like PgBouncer**, sitting between application and database, multiplexing many client connections onto a small pool of real Postgres backends. Its three modes matter enormously: **session pooling** assigns one backend per client session — barely better than nothing. **Statement pooling** assigns per-statement — too restrictive for most apps. **Transaction pooling** assigns a backend only for the duration of one transaction, then returns it to the pool instantly — this is the mode that lets 25 real backends serve a thousand client connections, but it breaks session-scoped features (advisory locks, `SET LOCAL`, prepared statements, LISTEN/NOTIFY, temporary tables) that assume the same backend persists across statements — auditing your app/ORM for these before switching to transaction mode is mandatory, not optional.

**Failover and high availability** require more than replication alone, which just gives you a manually-promotable warm standby. True HA needs failure detection, an automated promotion mechanism, traffic redirection, and — critically — a **split-brain** guard preventing both old and new primary from accepting writes simultaneously. Tools like **Patroni** use a distributed consensus store (etcd/Consul/ZooKeeper) to elect exactly one primary lease-holder at a time, which is the split-brain guard. You commit to explicit **RTO** (how long you're down during failover) and **RPO** (how much committed data you can afford to lose) — async replication gives fast RTO but RPO > 0; sync gives RPO = 0 at the cost of steady-state commit latency.

**The consistency-vs-availability spectrum** is the framing for every read-routing decision: strong consistency (always read the primary — no horizontal read scaling), read-your-writes consistency (route a session's reads to the primary right after it writes, then release to replicas), or eventual consistency (replicas may lag — fine for dashboards, dangerous for inventory counts that could oversell). **The deliverable that ties this whole level together is a written architecture note** — because a design nobody can defend on paper is a design nobody but you can operate, and the exercise of writing it down forces explicit tradeoffs: which failure mode each component guards against, which failure mode is knowingly accepted, and what the stated lag/RTO/RPO tolerances actually are.

**Prove it:** Design the data tier for a high-write, high-read service — a partitioning scheme for a fast-growing time-series table, a primary plus read replicas with a stated replica-lag tolerance, and a connection-pooling layer — then write a one-page architecture note defending each choice and naming the specific failure mode it guards against (verifying version-specific limits against current docs before committing to them).

---

## Glossary

**ACID** — Atomicity, Consistency, Isolation, Durability: the four guarantees a committed Postgres transaction satisfies.

**Advisory lock** — An application-level cooperative lock Postgres tracks but doesn't enforce on any real object; `pg_advisory_lock(key)`.

**Aggregate function** — A function reducing many rows to one value (COUNT, SUM, AVG, MAX, MIN); applied after WHERE, before HAVING.

**ANALYZE / statistics target** — The command (and autovacuum phase) that samples table data to update `pg_statistic`; statistics target controls how many MCVs/histogram buckets are kept per column.

**Anomaly** — A concurrency behavior that couldn't occur if transactions ran strictly one at a time (dirty read, non-repeatable read, phantom, write skew, lost update).

**Autovacuum** — Background daemon that runs VACUUM/ANALYZE automatically once dead-tuple thresholds are crossed.

**B-tree index** — Postgres's default, general-purpose balanced-tree index; supports equality and range queries.

**Bitmap heap/index scan** — Two-phase scan: build a bitmap of matching heap blocks from an index, then fetch those blocks in physical order.

**Cartesian product** — Every row of one table paired with every row of another, before any join condition filters it.

**Composite index / leftmost-prefix rule** — A multi-column index `(a,b,c)`; usable by queries filtering on a leading, contiguous prefix of its columns, not on trailing columns alone.

**Connection pooling / PgBouncer / transaction pooling** — Sharing a small set of real Postgres backends across many client connections; transaction-mode pooling assigns a backend only for one transaction's duration, maximizing multiplexing at the cost of session-scoped features.

**Correlated subquery** — A subquery referencing the outer query's columns, re-evaluated once per outer row.

**Covering index / INCLUDE columns** — An index containing every column a query needs, enabling an index-only scan; INCLUDE columns live in leaf pages only, not the navigation tree.

**CTE (Common Table Expression) / recursive CTE** — A named result set defined via WITH; a recursive CTE (WITH RECURSIVE) has an anchor and a recursive step joined by UNION ALL, iterated until no new rows appear.

**Dead tuple** — A row version no longer visible to any transaction; reclaimed by VACUUM.

**Declarative partitioning / partition pruning** — Postgres's native table-partitioning syntax; pruning is the planner's ability to skip partitions that provably cannot match a query's predicates.

**Denormalization** — Deliberately storing redundant/precomputed data to speed reads, at the cost of write complexity and staleness risk.

**EXISTS vs IN** — EXISTS tests only for presence and short-circuits; IN materializes the full inner set and is NULL-unsafe for NOT IN.

**EXPLAIN / EXPLAIN ANALYZE** — EXPLAIN shows the planner's estimated plan only; EXPLAIN ANALYZE actually executes the query and overlays real timing/row-count data.

**Fanout** — A join on a one-to-many relationship causing a left-side row to appear multiple times, inflating naive COUNT(*).

**Frame clause (ROWS vs RANGE)** — Within a window function's OVER clause, defines exactly which peer rows are included; ROWS treats each physical row distinctly, RANGE treats tied ORDER BY values as one peer group.

**GIN (Generalized Inverted Index)** — Index type storing a posting list per element; accelerates containment/existence queries on JSONB, arrays, and tsvector.

**GiST (Generalized Search Tree)** — Pluggable index framework for spatial, range, and fuzzy-match queries B-tree cannot express.

**HAVING** — Filters groups (post-GROUP BY), as opposed to WHERE which filters individual rows pre-grouping.

**HOT update (Heap-Only Tuple)** — An update avoiding a new index entry because it doesn't touch indexed columns and fits on the same heap page.

**Index-only scan** — A scan satisfied entirely from index data, skipping the heap, when the visibility map confirms the page is all-visible.

**Isolation levels (Read Committed / Repeatable Read / Serializable)** — Postgres's implemented levels; Read Committed snapshots per statement, Repeatable Read snapshots per transaction (prevents phantoms, not write skew), Serializable uses SSI to prevent all standard anomalies including write skew.

**JSONB** — Binary-decomposed JSON storage; GIN-indexable, fast to read; preferred over text-based JSON for nearly all use cases.

**Leftmost-prefix rule** — See composite index.

**Logical replication** — Row-level change-event replication (INSERT/UPDATE/DELETE) via publication/subscription, enabling selective and cross-version replication; no DDL/sequence replication.

**Merge join / Hash join / Nested loop** — The three join execution strategies: sorted lockstep walk, build-and-probe hash table, and per-outer-row inner scan, respectively.

**MVCC (Multi-Version Concurrency Control)** — Postgres's mechanism of keeping multiple row versions (tuples) so readers and writers never block each other.

**Partial index** — An index over a WHERE-qualified subset of rows; smaller, cheaper, usable only when the query's predicate implies the index's predicate.

**Replica lag / synchronous vs asynchronous replication** — The delay between a primary commit and its visibility on a standby; synchronous replication trades commit latency for zero data loss, asynchronous trades possible data loss for throughput.

**Row estimate / row-count misestimate** — The planner's predicted row count for a plan node; large divergence from actual rows is the primary signal of stale statistics or a modeling gap.

**Serialization failure** — SQLSTATE 40001, raised when SSI detects a dangerous dependency cycle; must be retried, never treated as fatal.

**Three-valued logic / NULL** — SQL's TRUE/FALSE/UNKNOWN logic arising from NULL; any comparison with NULL yields UNKNOWN, which WHERE treats like FALSE.

**Transaction ID wraparound / freezing** — The 32-bit XID counter's cyclic limit; prevented by VACUUM freezing old tuples' xmin to a special value immune to wraparound.

**VACUUM vs VACUUM FULL** — Standard VACUUM reclaims space for reuse without a blocking lock and without returning space to the OS; VACUUM FULL rewrites the table under an exclusive lock and does return space to the OS.

**Visibility map** — Per-table bitmap tracking which heap pages are all-visible (and all-frozen); enables index-only scans; maintained by VACUUM, cleared by DML.

**Window function / OVER / PARTITION BY** — A function computing a per-row value from a related set of rows without collapsing them; PARTITION BY scopes the calculation without removing rows, unlike GROUP BY.

**Write amplification** — The multiplication of physical writes (heap + every affected index + WAL) triggered by one logical write.

**Write skew** — Two transactions each read an overlapping condition, each independently decide a write is safe, and the combined writes violate an invariant neither write violated alone; prevented only by Serializable isolation or explicit locking.

**xmin / xmax** — Hidden tuple fields recording the inserting and deleting/superseding transaction IDs, respectively; the basis of all MVCC visibility logic.

**Zero-downtime migration** — The add-nullable / backfill-in-batches / NOT VALID-then-VALIDATE-then-SET-NOT-NULL pattern for evolving a large live table's schema without a long blocking lock.
