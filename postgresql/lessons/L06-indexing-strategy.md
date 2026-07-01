# Indexing Strategy
> **Deliberate over instinctive**: match every index to a specific access pattern, then justify every index you chose not to add.

**Tier:** Intermediate  ·  **Lesson handle:** For a given read-heavy table and its top three queries, design the minimal set of indexes (choosing column order, a partial index, and one covering index), verify each turns a Seq Scan into the intended index scan via EXPLAIN, and justify why you did NOT add a fourth.

---

## Intuition

Imagine a 700-page reference book with no index. Every time you need to find "connection pooling" you read from page one. That is a sequential scan: thorough, exhaustive, and painfully slow at scale. Now imagine a back-of-book index that says "connection pooling: 312, 415–418." You jump straight there. That is what a database index does.

But here is the part the analogy usually skips: the index itself takes up pages. Every time someone adds a new paragraph to the book, the publisher has to go update the index entries — page numbers shift, new terms get added, old ones get renumbered. If you index every single word in the book, maintaining that index becomes more work than printing the book itself, and the index balloons to a size where finding your entry in the index takes almost as long as just reading the book.

This is the central tension of database indexing: **reads get faster; writes get slower and storage grows.** Every index you add is a standing promise to pay an ongoing write tax in exchange for a future read dividend. The art is knowing which promises are worth making.

Postgres gives you several kinds of indexes because different access patterns have different shapes:

- **B-tree**: the default. Sorted tree. Fast for equality (`=`), ranges (`<`, `>`, `BETWEEN`), and prefix matches (`LIKE 'foo%'`). Covers the vast majority of OLTP queries.
- **GIN** (Generalized Inverted Index): built for "needle in a haystack" — does this document contain this word? Does this array contain this element? Does this JSONB have this key? Stores a posting list per value.
- **GiST** (Generalized Search Tree): a framework for spatial, geometric, and fuzzy-match indexes. Used for PostGIS geometries, range overlap (`&&`), and full-text search when you need ranking.
- **BRIN** (Block Range Index): tiny index that records the min/max value in each physical block. Works only when data is naturally sorted by insertion order (e.g., an append-only event log). Dramatically small; dramatically limited.
- **Hash**: equality-only. The planner rarely prefers it over B-tree in practice; B-tree handles equality just fine and also handles ranges.

This lesson focuses on B-tree (the workhorse), composite indexes, partial indexes, covering indexes, and the GIN/GiST cases you will encounter regularly. Master these and you cover roughly 95% of real-world indexing decisions.

---

## What's actually happening

### B-tree internals

A B-tree index is a balanced tree where every leaf node stores index entries in sorted order. Each entry contains the indexed column value(s) and a pointer — called a TID (tuple identifier) — to the heap page and slot where the actual row lives.

When Postgres executes an index scan it does two things:

1. **Traverses the tree** to find the first matching leaf entry — O(log n).
2. **Follows the TID** to the heap to fetch the full row — this is the "heap fetch."

Step 2 is the hidden cost. If you read 10,000 rows via an index on a completely unsorted heap, those 10,000 TIDs point to 10,000 potentially different heap pages. In the worst case that is 10,000 random I/Os. That is why the planner sometimes *prefers a sequential scan* for high-selectivity queries — sequential I/O is faster than random I/O per byte read, and at some threshold the index overhead is not worth it.

The planner makes this call by estimating the fraction of rows the query returns (selectivity). A query returning 0.1% of rows? Index scan wins. A query returning 40% of rows? Sequential scan probably wins. The exact crossover depends on your hardware and table statistics — never assume, always measure with EXPLAIN ANALYZE.

### The leftmost-prefix rule

A composite index on `(a, b, c)` is physically sorted first by `a`, then by `b` within each `a` group, then by `c` within each `b` group. This means:

- A query filtering only on `a` can use the index. It finds the range of `a` values in the sorted tree.
- A query filtering on `a` and `b` can use the index. It finds the subrange.
- A query filtering on `a`, `b`, and `c` can use the index fully.
- A query filtering only on `b` **cannot** use the index efficiently. The `b` values are interleaved with different `a` groups; there is no contiguous range to scan.
- A query filtering only on `c` **cannot** use the index efficiently for the same reason.

This is the **leftmost-prefix rule**: a composite index supports any query that references a leading contiguous prefix of its columns. Column order is a design decision, not an afterthought.

Practical implication: if your two most common queries filter on `(status)` and `(status, created_at)`, a single index on `(status, created_at)` serves both. An index on `(created_at, status)` serves neither well if the first query filters only on `status`.

### Covering indexes and index-only scans

A regular index scan fetches the index entry, then goes back to the heap to get the full row. An **index-only scan** never touches the heap at all — everything the query needs is already in the index.

This is possible when the index contains all columns the query SELECTs, filters on, or orders by. Postgres calls this a "covering index." You achieve it two ways:

1. **Include all needed columns in the key** — but this widens every index entry, increasing the tree's size and the cost of maintaining it.
2. **Use INCLUDE columns** — added in Postgres 11. Columns listed in `INCLUDE (...)` are stored only in the leaf nodes, not in the inner tree nodes used for navigation. They add no overhead to the tree structure but make the index "fat" at the leaves. This is the preferred approach when you want covering behavior without inflating the sort key.

```sql
-- Key columns are (user_id, status); INCLUDE makes created_at available
-- without affecting sort order.
CREATE INDEX idx_orders_user_status
ON orders (user_id, status)
INCLUDE (created_at, total_amount);
```

For this to produce an index-only scan, the heap pages must be visible — Postgres tracks this via the **visibility map**. Pages that autovacuum has marked all-visible can be read from the index alone. Pages with unvacuumed dead tuples still require a heap fetch to check visibility. This is why a heavily-written table may not benefit as much from index-only scans as a mostly-read table.

### Partial indexes

A partial index is built over a subset of rows, specified by a WHERE clause:

```sql
CREATE INDEX idx_orders_pending
ON orders (created_at)
WHERE status = 'pending';
```

This index is smaller (only pending rows are indexed), faster to maintain (fewer rows to update on inserts/deletes of non-pending rows), and often dramatically more selective than a full index on `status`. The planner can use it for any query whose WHERE clause is *at least as restrictive* as the index predicate.

Classic use cases:
- Soft-deleted rows: `WHERE deleted_at IS NULL` — the active minority.
- Queue tables: `WHERE processed = false` — shrinks as work is done.
- Error rows: `WHERE error_code IS NOT NULL` — sparse; a full index would be mostly wasted space.

### Expression/functional indexes

Postgres can index the result of an expression rather than a raw column value:

```sql
CREATE INDEX idx_users_email_lower
ON users (lower(email));
```

Now `WHERE lower(email) = 'foo@example.com'` can use this index. Without it, Postgres must evaluate `lower(email)` for every row during a sequential scan. The expression must be **immutable** — the same inputs must always produce the same output — because the index is pre-computed and never recalculated unless the row changes.

### GIN for containment and full-text search

GIN stores a posting list for each distinct element. For an array column `tags text[]`, a GIN index maps each tag value to the set of row TIDs that contain it. This makes `WHERE tags @> ARRAY['postgres','performance']` fast regardless of array length or table size.

GIN is the right choice for:
- `tsvector` columns used in full-text search (`@@` operator)
- Array containment (`@>`, `<@`, `&&`)
- JSONB key/value existence (`?`, `?|`, `?&`, `@>`)

GIN indexes are expensive to build and update. Each element in each array or document creates one or more entries. A document with 500 words creates 500 entries. GIN also supports a `fastupdate` mode that batches writes to a pending list and merges periodically — this amortizes update cost but can cause latency spikes at merge time. For write-heavy workloads, consider disabling `fastupdate` or sizing `gin_pending_list_limit` appropriately.

### GiST for ranges, geometry, and fuzzy matching

GiST is a framework — not a single algorithm. Extensions plug in their own key comparison logic. Common uses:

- **PostGIS**: spatial containment and overlap (`ST_Intersects`, `ST_Contains`)
- **Range types**: `daterange`, `tstzrange` overlap (`&&`)
- **pg_trgm**: trigram similarity for fuzzy `LIKE '%substring%'` and `%` operator matches

GiST trades some lookup precision (it can produce false positives that get re-checked) for flexibility. It is the right tool when B-tree cannot express the access pattern.

### Write amplification and maintenance cost

Every index is a separate data structure that must be updated on every `INSERT`, `UPDATE`, and `DELETE` touching indexed columns. An `UPDATE` that changes an indexed column is really a logical delete from the index plus an insert — two operations. A table with eight indexes pays eight index-update costs per write.

This matters in two ways:

1. **Throughput**: high-write tables with many indexes saturate I/O faster. Benchmark with realistic write loads, not just reads.
2. **Bloat**: just like the heap accumulates dead tuples (covered in L07), indexes accumulate dead index entries. `VACUUM` reclaims heap dead tuples but only marks index pages for reuse — it does not physically compact them. `REINDEX` or `REINDEX CONCURRENTLY` compacts an index without locking reads, but it is an expensive operation. Monitor index bloat with `pgstattuple` or the `pg_stat_user_indexes` view.

---

## The workflow (copy this)

Use this procedure every time you are designing or auditing indexes for a table.

**Step 1: Collect the top queries.**
Pull the actual workload — do not guess. Use `pg_stat_statements` (enable it if not already):

```sql
SELECT query,
       calls,
       mean_exec_time,
       total_exec_time,
       rows
FROM pg_stat_statements
WHERE query ILIKE '%your_table%'
ORDER BY total_exec_time DESC
LIMIT 20;
```

Focus on queries with high `total_exec_time`, not just high `mean_exec_time`. A fast query called a million times is a bigger problem than a slow query called twice.

**Step 2: Run EXPLAIN ANALYZE on each top query.**

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) <your query here>;
```

Look for:
- `Seq Scan` on large tables — suspect.
- High `Rows Removed by Filter` — the plan scanned many rows to find few.
- `Buffers: shared hit=X read=Y` — large `read` values mean disk I/O.
- Planner estimate vs. actual rows — large divergence means stale statistics (run `ANALYZE`).

**Step 3: Identify the access pattern for each query.**

For each query, ask:
- What columns are in the WHERE clause?
- Are they equality predicates (`=`) or range predicates (`<`, `>`, `BETWEEN`, `LIKE 'prefix%'`)?
- What does the query SELECT? Could a covering index eliminate heap fetches?
- Does the query filter on a condition that is true for only a small fraction of rows? (Candidate for a partial index.)
- Is the column a tsvector, array, or JSONB? (Candidate for GIN/GiST.)

**Step 4: Design the minimal index set.**

One index per distinct access pattern, no more. Rules of thumb:
- Put equality columns first in a composite index, range columns last.
- If two queries share a leading prefix, one index serves both.
- Use INCLUDE for columns needed in SELECT but not in WHERE/ORDER BY.
- Use a partial WHERE clause when the index predicate drastically cuts index size.
- Resist the urge to add an index for every column. Ask: "What is the write cost?"

**Step 5: Create indexes CONCURRENTLY in production.**

```sql
CREATE INDEX CONCURRENTLY idx_name ON table (col1, col2);
```

`CONCURRENTLY` takes longer and uses more work but does not hold a table lock that blocks writes. Never run a plain `CREATE INDEX` on a live production table without understanding the lock implications.

**Step 6: Verify with EXPLAIN ANALYZE.**

Re-run each query. Confirm:
- The new index appears in the plan (look for `Index Scan` or `Index Only Scan`).
- Actual rows match estimates (if not, run `ANALYZE table` and re-check).
- Execution time improved.

If the planner still chooses a sequential scan, it may be correct — the table is small, or selectivity is too low. You can force index use temporarily with `SET enable_seqscan = off` to inspect the index plan, but do not leave that setting changed in production.

**Step 7: Monitor over time.**

After a week of production traffic, check whether the indexes are being used:

```sql
SELECT schemaname,
       tablename,
       indexname,
       idx_scan,
       idx_tup_read,
       idx_tup_fetch
FROM pg_stat_user_indexes
WHERE tablename = 'your_table'
ORDER BY idx_scan ASC;
```

An index with near-zero `idx_scan` after a week of normal load is a candidate for removal. Dropping unused indexes recovers write throughput and storage. Drop with `DROP INDEX CONCURRENTLY` to avoid locking.

---

## Produce the artifact

Work through this scenario. The table is an e-commerce `orders` table:

```sql
CREATE TABLE orders (
    id            bigserial PRIMARY KEY,
    user_id       bigint        NOT NULL,
    status        text          NOT NULL,   -- 'pending','processing','shipped','cancelled'
    created_at    timestamptz   NOT NULL DEFAULT now(),
    updated_at    timestamptz   NOT NULL DEFAULT now(),
    total_amount  numeric(12,2) NOT NULL,
    tags          text[]        DEFAULT '{}',
    notes         tsvector      GENERATED ALWAYS AS (to_tsvector('english', coalesce(raw_notes,''))) STORED
);
```

Assume 50 million rows. Status distribution: 95% of rows are 'shipped' or 'cancelled'; 5% are 'pending' or 'processing'. The table receives about 2,000 writes per second.

**Top three queries:**

```sql
-- Q1: Dashboard — recent orders for a specific user, any status
SELECT id, status, created_at, total_amount
FROM orders
WHERE user_id = $1
ORDER BY created_at DESC
LIMIT 50;

-- Q2: Operations queue — pending/processing orders, oldest first
SELECT id, user_id, created_at, total_amount
FROM orders
WHERE status IN ('pending', 'processing')
ORDER BY created_at ASC
LIMIT 100;

-- Q3: Full-text search on notes
SELECT id, user_id, status, created_at
FROM orders
WHERE notes @@ plainto_tsquery('english', $1);
```

**Your task: design exactly three indexes, then justify refusing a fourth.**

Work through this yourself before reading the solution below.

---

### Solution walkthrough

**Index 1 — Q1: composite on (user_id, created_at) with INCLUDE**

Q1 filters on `user_id` (equality) then orders by `created_at` (range/sort). Equality first, then the sort column:

```sql
CREATE INDEX CONCURRENTLY idx_orders_user_created
ON orders (user_id, created_at DESC)
INCLUDE (status, total_amount);
```

Why `INCLUDE`? Q1 SELECTs `id, status, created_at, total_amount`. The primary key `id` is always included in B-tree indexes (as the deduplication key). `created_at` and `user_id` are already in the key. Adding `status` and `total_amount` to INCLUDE makes this a covering index — Q1 becomes an **Index Only Scan**, touching the heap only on pages not yet marked all-visible.

Why `DESC` on `created_at`? Q1 orders by `created_at DESC`. Matching the sort direction in the index eliminates a sort step.

Verify:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, status, created_at, total_amount
FROM orders
WHERE user_id = 42
ORDER BY created_at DESC
LIMIT 50;
```

Expected plan: `Index Only Scan using idx_orders_user_created on orders`

---

**Index 2 — Q2: partial index on (created_at) WHERE status IN ('pending','processing')**

Q2 only cares about the active minority — roughly 5% of 50 million rows = 2.5 million rows. A full index on `(status, created_at)` would index all 50 million rows. A partial index indexes only the 2.5 million active rows:

```sql
CREATE INDEX CONCURRENTLY idx_orders_active_queue
ON orders (created_at ASC)
WHERE status IN ('pending', 'processing');
```

This index is about 20x smaller than a full index would be. It is faster to maintain: inserts of 'shipped' orders don't touch it. Rows moving from 'pending' to 'shipped' delete one entry rather than updating a fat full-table index. The planner can use it for any query whose WHERE clause implies `status IN ('pending','processing')`.

Note: Postgres requires that the query's WHERE clause be *logically implied* by the index predicate. `WHERE status = 'pending'` satisfies the predicate; `WHERE status = 'pending' OR status = 'cancelled'` does not, because 'cancelled' rows are excluded from the index.

Verify:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, user_id, created_at, total_amount
FROM orders
WHERE status IN ('pending', 'processing')
ORDER BY created_at ASC
LIMIT 100;
```

Expected plan: `Index Scan using idx_orders_active_queue on orders`

---

**Index 3 — Q3: GIN on the tsvector column**

Q3 uses the `@@` full-text match operator. B-tree cannot represent this — it has no concept of document containment. GIN is the correct type:

```sql
CREATE INDEX CONCURRENTLY idx_orders_notes_fts
ON orders USING GIN (notes);
```

Because `notes` is a STORED generated column (pre-computed tsvector), the index is over the already-parsed lexemes. GIN builds a posting list for each lexeme; `@@` lookups are O(log n) over the lexeme list.

At 2,000 writes per second, GIN's `fastupdate` mode matters: it batches pending index updates in a separate pending list and merges them at checkpoint or when the list exceeds `gin_pending_list_limit`. This smooths write latency but means a query issued right after a write might search both the main tree and the pending list. For the search use case here, this tradeoff is acceptable.

Verify:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, user_id, status, created_at
FROM orders
WHERE notes @@ plainto_tsquery('english', 'urgent refund');
```

Expected plan: `Bitmap Index Scan on idx_orders_notes_fts` feeding a `Bitmap Heap Scan`

---

**The refused fourth index — and why**

A natural candidate: index on `(status)` alone, to support queries that filter only on status.

Reasons to refuse:

1. **Q2 is already served** by the partial index `idx_orders_active_queue`. It is smaller and faster for the only status-filtered query in the workload.

2. **Low selectivity at scale**: 'shipped' alone accounts for perhaps 80% of rows. An index on `(status)` with 80% selectivity for the most common value provides almost no benefit for that value — the planner will choose a sequential scan anyway because 80% of 50 million rows is too many heap pages to fetch randomly.

3. **Write cost is non-trivial**: 2,000 writes per second, and status changes on nearly every order lifecycle update. Each status transition (`pending` → `processing` → `shipped`) would update this index. That is a continuous write tax paid for an index the planner rarely uses.

4. **It does not serve any of the top three queries** better than existing indexes do. The discipline is: if it is not solving a measured problem, it is creating an unmeasured cost.

Document this refusal in a comment alongside your migration:

```sql
-- NOT ADDING: CREATE INDEX ON orders (status)
-- Rationale: Q2 served by partial index (idx_orders_active_queue).
-- Full-table status index has low selectivity for 'shipped'/'cancelled'
-- (combined ~95% of rows). Write cost at 2k wps not justified.
-- Revisit if a new high-volume query emerges that filters status broadly.
```

---

## Pitfalls

**Pitfall 1: Column order from intuition, not access pattern.**
Putting the most "important" column first regardless of query shape. Fix: equality columns lead, range/sort columns follow. Check every query's WHERE and ORDER BY clauses before deciding order.

**Pitfall 2: Indexing every foreign key by default.**
A blanket rule of "always index foreign keys" is almost right but not quite. An FK column on a table that is only ever joined from the parent side (cascade deletes, for instance) benefits from an index; an FK column that is never filtered independently may not. Check whether the FK column appears in JOIN conditions or WHERE clauses of hot queries.

**Pitfall 3: Creating indexes without CONCURRENTLY on a live table.**
Plain `CREATE INDEX` takes an `ACCESS SHARE` lock... actually it takes `SHARE` lock, which blocks writes. On a busy table this can cause a lock pile-up visible to users within seconds. Always use `CREATE INDEX CONCURRENTLY` in production. Accept the longer build time.

**Pitfall 4: Forgetting to run ANALYZE after bulk loads.**
Postgres's planner uses statistics computed by `ANALYZE`. After a large `COPY` or bulk insert, the statistics are stale and the planner may misestimate row counts by orders of magnitude, choosing wrong plans even with correct indexes. Always run `ANALYZE table` after bulk data loads.

**Pitfall 5: Thinking an index that exists is always being used.**
The planner chooses the best plan per query. If it estimates that a sequential scan is cheaper (high selectivity, small table, or stale statistics), it ignores the index. Never assume. Verify with EXPLAIN ANALYZE. If a plan is wrong due to bad estimates, fix the statistics first; only then question the index design.

**Pitfall 6: Using LIKE '%substring%' and expecting a B-tree index to help.**
B-tree indexes support `LIKE 'prefix%'` (leading anchor) but not `LIKE '%substring%'` (no anchor). For substring search, use either `pg_trgm` with a GiST or GIN trigram index, or convert to full-text search. This is a common source of unexpected sequential scans.

**Pitfall 7: Partial index predicate not matching the query exactly.**
The planner will only use a partial index if the query's WHERE clause *implies* the index predicate. `WHERE status = 'pending'` does not imply `WHERE status IN ('pending','processing')` because the index excludes 'processing' rows — wait, actually it does include them. The reverse is the mistake: your query says `WHERE status = 'pending' OR status = 'shipped'`, but the index is `WHERE status = 'pending'`. The planner correctly refuses the index because 'shipped' rows are not covered. Always test the exact query form you will ship.

**Pitfall 8: Bloat ignorance.**
Indexes grow via dead entries just like the heap grows via dead tuples. An index that was 200 MB at creation may be 800 MB after months of heavy updates. `REINDEX CONCURRENTLY` compacts it. Monitor with `pgstattuple` or observe the ratio of index size to table size drifting upward. This connects directly to L07.

**Pitfall 9: Dropping indexes without checking write replicas.**
If you have streaming replicas, index creation (and dropping) replicates. An index that seems unused on the primary may be used by read-heavy queries on replicas. Check `pg_stat_user_indexes` on each replica before dropping.

**Pitfall 10: Covering index with too many INCLUDE columns.**
Adding twenty columns to INCLUDE because "it might help" makes every leaf page larger, inflates the index, and increases write cost. INCLUDE only what specific queries need. Do the heap fetch if only one occasional query needs those extra columns.

---

## Terms used

**B-tree**: A balanced tree data structure where all leaf nodes are at the same depth. Postgres's default index type. Supports equality, range, and sort operations.

**TID (Tuple Identifier)**: A physical pointer to a row in the heap, expressed as `(page_number, slot_number)`. Index entries point to the heap via TIDs.

**Heap**: The actual table storage — the pages where row data lives. Distinct from the index, which is a separate structure.

**Index scan**: An access method where Postgres traverses the index to find matching TIDs, then fetches the corresponding heap pages.

**Index-only scan**: An index scan where all required columns are available in the index, so heap pages are not fetched (except to verify visibility).

**Visibility map**: A per-table bitmap tracking which heap pages are known to contain only rows visible to all transactions. Used by index-only scans to skip heap fetches.

**Covering index**: An index that contains all columns a specific query needs — enabling an index-only scan for that query.

**INCLUDE columns**: Columns added to a B-tree index's leaf nodes only, not to the internal tree structure. They make the index covering for queries that need those columns without increasing the size of the navigation tree.

**Partial index**: An index built over a subset of table rows, defined by a WHERE clause predicate. Smaller and cheaper to maintain than a full-table index when the predicate is selective.

**Expression index / functional index**: An index built over the result of an expression (e.g., `lower(email)`) rather than a raw column value.

**Leftmost-prefix rule**: A composite index on `(a, b, c)` can be used by queries that filter on `a`, on `(a, b)`, or on `(a, b, c)`, but not efficiently on `b` or `c` alone.

**Composite index**: An index on two or more columns. Column order determines which query patterns it supports.

**GIN (Generalized Inverted Index)**: An index type that stores a posting list per element value. Efficient for containment queries on arrays, JSONB, and tsvector.

**GiST (Generalized Search Tree)**: A framework for pluggable index structures. Used for spatial, range, and fuzzy-match queries where B-tree cannot express the access pattern.

**BRIN (Block Range Index)**: A tiny index that stores min/max values per block range. Effective only for naturally ordered data (e.g., append-only timestamps).

**Selectivity**: The fraction of rows in a table that match a query predicate. High selectivity (few matching rows) makes index scans attractive; low selectivity (many matching rows) often makes sequential scans cheaper.

**Write amplification**: The additional I/O cost imposed on write operations by maintaining index structures. Tables with many indexes pay higher write amplification.

**fastupdate**: A GIN feature that batches index updates in a pending list and merges them asynchronously. Reduces per-write latency but can cause periodic merge spikes.

**pg_stat_statements**: A Postgres extension that tracks execution statistics per query. Essential for identifying the actual hot queries in a workload.

**pg_stat_user_indexes**: A system view showing per-index scan counts and row statistics. Use it to identify unused indexes.

**REINDEX CONCURRENTLY**: Rebuilds an index in place without holding a write-blocking lock. Use to compact bloated indexes in production.

**Bitmap Index Scan**: An access strategy where Postgres reads the index to build an in-memory bitmap of matching TIDs, then fetches heap pages in order. Used when multiple index conditions are combined or when selectivity is moderate.

---

## Going deeper

**Read next within Postgres:**
- `pg_stat_statements` setup and query normalization — understanding your actual workload is prerequisite to all indexing decisions.
- `pgstattuple` — measuring index bloat precisely before and after REINDEX.
- `pg_trgm` — adding GiST/GIN trigram indexes for substring search and fuzzy matching.
- Index skip scans (Postgres does not support them natively as of this writing; understand why and the workaround with `DISTINCT ON`).

**Bridge to L07 — MVCC, Vacuum, and Bloat:**
You now know that indexes accumulate dead entries and that index-only scans depend on the visibility map. L07 explains exactly how dead tuples are created by MVCC, how autovacuum reclaims them and updates the visibility map, and why ignoring bloat causes the index benefits you designed here to erode over time. Understanding MVCC is what makes "run VACUUM" go from cargo-cult maintenance to a principled intervention.
