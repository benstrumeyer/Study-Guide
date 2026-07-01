# Index types & query planning

> An index is a pre-sorted data structure that lets Postgres skip most of the table; the right index type and column order can drop a ten-second query to milliseconds — and the wrong one does nothing at all.

## Intuition

Think of a library. Without a catalog you'd walk every shelf to find a book — that's a **sequential scan**. A card catalog sorted by author is like a **B-tree index on author**: you jump straight to the right drawer. A card catalog that *also* lists the shelf location and the title on the same card means you never even have to walk to the shelf — that's a **covering index**. A catalog limited to just sci-fi books is a **partial index**: it's smaller and faster when you only ever want that section.

## What's actually happening

Postgres stores table rows in unordered **heap pages**. Every query either reads all those pages (sequential scan) or uses an index to find exactly which rows it needs first.

### Index types

- **B-tree** (the default). A balanced tree sorted by the indexed value. Excellent for equality (`=`) and range queries (`>`, `<`, `BETWEEN`), and for `ORDER BY` on the indexed column. The workhorse for 95% of indexes.
- **Hash**. A flat hash table — O(1) equality lookups, but useless for ranges or sorting. Rarely needed since B-tree handles equality just as fast in practice.
- **GIN** (Generalized Inverted Index). An inverted index: for each *element* inside a value (an array item, a JSONB key, a `tsvector` lexeme) it stores which rows contain it. Essential for `ANY(array)` lookups, JSONB containment (`@>`), and full-text search.
- **GiST** (Generalized Search Tree). A framework for user-defined datatypes — geometry, ranges, network addresses. Powers PostGIS spatial queries and `&&` range-overlap operators.

### Composite, partial, and covering

- **Composite index** `(col_a, col_b)` — columns listed in order. Postgres can use it for queries filtering on `col_a` alone (leading prefix), or on both. The *order* matters: `(user_id, created_at)` helps `WHERE user_id = ? AND created_at > ?` perfectly, but `(created_at, user_id)` does not.
- **Partial index** `WHERE predicate` — only rows matching the predicate are indexed. If 95% of orders are `delivered` but you always query `shipped`, an index scoped to `status = 'shipped'` is tiny, stays in cache, and updates cheaply.
- **Covering index** (`INCLUDE (col, …)`) — adds extra columns to the index leaf pages so Postgres can answer the query *from the index alone*, never touching the heap. This is called an **index-only scan**. It eliminates the most expensive part of an index lookup when the table is large.

### `EXPLAIN ANALYZE` and cost

When Postgres receives a query, the **query planner** estimates the cost of every possible access path and picks the cheapest. `EXPLAIN ANALYZE` runs the real plan and shows you both the *estimated* and *actual* costs:

```
Seq Scan on orders  (cost=0.00..2831.00 rows=100000 width=40)
                    (actual time=0.01..18.43 rows=100000 loops=1)
```

- **cost** — arbitrary units (roughly "disk pages read"). First number is startup cost; second is total.
- **actual time** — milliseconds. The ground truth.
- **rows** — estimated vs actual. A large gap means stale statistics; run `ANALYZE orders` to fix.
- **Buffers** (with `BUFFERS` option) — how many 8 kB heap pages were read. Covered queries read zero heap pages.

## Walkthrough

The PoC uses a single table `orders` with 100 000 rows (user_id, status, amount, created_at). Every run targets exactly the same query:

```sql
SELECT id, status, amount, created_at
FROM orders
WHERE user_id = 42
  AND created_at > now() - interval '1 year'
ORDER BY created_at DESC
LIMIT 20
```

**Step 1 — Seed.** `POST /setup` creates the table (idempotent), inserts 100k randomised rows once, and drops all non-PK indexes so every run starts from a clean state.

**Step 2 — Run an index type.** `POST /explain?index=<type>` drops any existing index, creates the requested one (or none), then runs `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` on the query. It returns both the raw plan text (for the full picture) and a numeric summary.

**What each index does to the plan:**

| Index | Plan node | Why |
|---|---|---|
| **none** | Seq Scan | No help; reads all 100k rows |
| **btree** (user_id only) | Index Scan | Jumps to user 42's rows but must scan the date range heap-side |
| **composite** (user_id, created_at DESC) | Index Scan | Equality + range resolved from index; sort already correct |
| **partial** (user_id, created_at WHERE status='shipped') | Index Scan | Same as composite but index is much smaller; irrelevant rows excluded |
| **covering** (user_id, created_at INCLUDE amount,status) | Index-Only Scan | Zero heap access — all columns in the index |

The UI shows the **node type** (the plan label), **total cost**, **actual time**, and **heap blocks read**, and computes the percentage improvement vs the no-index baseline. Run "No index" first to set the baseline, then step through the rest.

If Postgres isn't running the routes respond `503` with a hint to start the `sql` Docker profile — the demo never hard-crashes.

## Tools

- **PostgreSQL** — the real engine; all index behaviour here is live MVCC Postgres, not simulation.
- **`pg` (node-postgres)** — the Node driver; plain `Client` connections (not a pool) so each explain run owns its DDL lifecycle cleanly.
- **`EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)`** — your primary SQL debugging tool. `ANALYZE` executes the query and records actual times/rows; `BUFFERS` shows how many 8 kB pages were touched. Use this whenever a query is slower than expected.
- **`EXPLAIN (FORMAT TEXT)`** — the human-readable version of the same plan; easier to read in a terminal or for pasting into a bug report.
- **`pg_indexes` system view** — lists every index on every table; used here to confirm what's currently installed before each run.
- **`psql`** — run `\d orders` to inspect the schema and `\di orders*` to list indexes interactively; use `\timing on` for quick manual benchmarks.
- **`pg_stat_user_indexes`** — shows how many times each index has actually been scanned in production; the definitive way to find unused indexes that are wasting write overhead.
- **`ANALYZE <table>`** — updates the planner's row-count statistics; run it after bulk loads to stop the planner from making wildly wrong cost estimates.
- **Docker (`npm run up:sql`)** — brings up the Postgres instance the routes connect to; required before any route works.
