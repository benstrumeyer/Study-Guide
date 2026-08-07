# Rung 4 — Indexing: Making the Hot Query Fast

> **The central trade**: an index buys read speed by spending write speed and storage — add only the indexes that earn their keep.

**Tier:** Novice  ·  **Lesson handle:** A before/after for the shortener's hot query: the slow full-scan version, the index that fixes it, a plain explanation of linear-to-logarithmic complexity, an honest statement of the index's write and storage cost, and one index you would decline to add and why.

---

## Intuition

Imagine a 900-page textbook. You want every page that discusses "consistent hashing." Option A: read every page from 1 to 900, flagging occurrences. That is a full table scan — it works, and its cost doubles when the book doubles. Option B: flip to the index at the back — "consistent hashing — pp. 312, 447, 601, 788" — and jump straight there.

That back-of-book index is not magic. Someone had to build it, sorting every meaningful term alphabetically, and it takes up real pages at the back. And if a term appears on nearly every page (like "database"), its index entry is barely helpful — you almost have to read the whole book anyway.

A database index is exactly this, maintained automatically. Declare an index on the `short_code` column of the `links` table and the engine builds a separate sorted structure — typically a B-tree — mapping short_code values to row locations on disk. From then on, every lookup by `short_code` jumps directly to the right place. And from then on, every insert or update to `links` must also update that structure, because the index must stay accurate.

This lesson is about adding exactly the right indexes — no more, no fewer — and speaking clearly about what each one costs.

---

## What's actually happening

### Full scan vs index lookup — O(n) to O(log n)

Your URL shortener has grown to ten million rows in `links`. A redirect request arrives for short code `x7q2r`:

```
SELECT long_url FROM links WHERE short_code = 'x7q2r';
```

Without an index, the engine has no idea where `x7q2r` lives. It checks row one, then row two, and so on. In the worst case — the row is near the end, or doesn't exist — it reads all ten million rows. This is O(n): work scales linearly with row count. At ten million rows that is typically hundreds of milliseconds to seconds, depending on disk speed and row size; at one hundred million rows, roughly ten times worse.

With a B-tree index on `short_code`, the same query follows a tree path. A B-tree is a balanced tree of wide, fixed-size nodes: each node holds a sorted list of keys and pointers — to child nodes, or at the leaves, to table rows. Because each node fans out to on the order of a hundred children or more, ten million rows means a tree only about four levels deep. The engine descends root-to-leaf in a handful of node reads and follows the pointer to the row. A few reads instead of ten million. This is O(log n): doubling the dataset adds roughly one comparison to the path.

```mermaid
graph TD
    Q["Query: WHERE short_code = 'x7q2r'"] --> R[Root node<br/>separator keys]
    R --> I[Internal node<br/>narrows the range]
    I --> L["Leaf node<br/>(x7q2r → row pointer)"]
    L --> ROW[Table row<br/>long_url]
    Q -. "without index" .-> S[Scan row 1, row 2, ...<br/>up to 10,000,000 rows]
    S -.-> ROW
```

**A B-tree descent reaches the row in ~4 node reads; a full scan may read all ten million rows to find the same one.**

The practical effect: a query costing hundreds of milliseconds without an index typically costs single-digit milliseconds with one — often sub-millisecond if the index is in memory. That is why the query planner — the part of the engine that decides how to execute each query — chooses an index scan over a full scan whenever it estimates the index is selective enough to be worth it.

### What an index actually is — a sorted side structure

A B-tree index is a physical object stored separately from the table, occupying its own pages on disk. Leaf nodes hold (key, row-pointer) pairs in sorted key order; internal nodes hold separator keys and child pointers. The structure rebalances itself automatically as rows are inserted and deleted. (The "B" does not stand for "binary" — B-tree nodes are wide, holding many keys each — and its inventors never officially said what it stands for; "balanced" is a common reading.)

A hash index is a different structure: a hash table mapping key → row-pointer. Exact-equality lookups are O(1) on average — faster than a B-tree for a point lookup. But hash indexes cannot support range queries (`WHERE created_at > '2024-01-01'`), prefix matches, or sorting, because hashing destroys key order. B-trees handle all of those, which is why general-purpose relational databases default to B-tree; hash indexes appear as an explicit option for narrow workloads.

> **Common misconception:** "Hash lookups are O(1), so a hash index is strictly better for my lookup query." O(1) equality is real, but the moment your access pattern grows a range filter, a prefix match, or an ORDER BY, the hash index is useless for it. B-tree is the default because access patterns evolve.

Both structures share the same fundamental property: they are side structures that point at rows in the main table — a fast navigation layer, not a copy of the rows.

### Primary vs secondary indexes

Every table (in practice) has a primary key, and the database automatically maintains an index on it. In some major engines — MySQL's InnoDB, SQL Server by default — the primary key index is the clustered index: table rows are physically stored in primary key order, so a primary-key lookup lands directly on the row data. In others — PostgreSQL, Oracle by default — tables are heaps, and the primary key index is just an ordinary (if automatic) index pointing into the heap.

A secondary index is any index you add beyond the primary key. Its leaf entries hold the indexed key plus a pointer to the row — in clustered-table engines, the primary key value; in heap engines, a direct row location. When the pointer is a primary key, fetching the full row takes two lookups: the secondary index to find the primary key, then the primary key index to fetch the row. This double lookup is called a key lookup or bookmark lookup, and it is part of the overhead of a secondary index.

The distinction matters practically: if your query only needs columns that are all present in the index itself — a covering index — the engine never touches the table rows at all. A covering index on `(short_code, long_url)` lets the redirect query read `long_url` straight off the index leaf. Zero extra lookups. This is one of the most powerful tuning moves available.

> **Common misconception:** "The table has a primary key, so it's indexed — my query will be fast." The primary key index accelerates lookups *by the primary key column only*. `WHERE short_code = ?` gains nothing from an index on `id`. Every filtered column needs its own index to avoid a scan.

### The cost — write amplification and storage overhead

No index is free. Two costs are always real.

**Write amplification.** Every insert, update, or delete must also update every index covering the touched columns. Insert a new short link and the engine writes the row *and* a new entry into the `short_code` B-tree, maintaining sorted order — occasionally splitting a full node. Ten indexes on a table means up to ten times the write overhead of one. In a write-heavy workload this shows up directly as reduced write throughput and higher insert/update latency.

**Storage overhead.** An index occupies disk proportional to row count and key size. A single B-tree on an integer key over ten million rows can run to a couple hundred megabytes; a compound index over a wide string column at a billion rows runs to gigabytes. Where the working set must fit in memory, index storage translates to RAM pressure in the buffer pool — which itself affects how fast index lookups actually are.

An unused index is pure overhead: it costs write amplification and storage and returns nothing. This is common in long-lived systems where access patterns changed but old indexes were never removed. Auditing for unused indexes and dropping them is legitimate maintenance that can meaningfully improve write performance.

### Choosing the one index that serves the dominant pattern

The shortener has one query that runs on every redirect — vastly more often than anything else:

```
SELECT long_url FROM links WHERE short_code = ?
```

This is the hot query. It runs millions of times a day and filters on `short_code`. The index to create is on `short_code`. Done.

What about other queries? An admin dashboard shows the most recent links:

```
SELECT * FROM links ORDER BY created_at DESC LIMIT 50;
```

This runs perhaps a few hundred times a day, only for admins. At ten million rows it might take a couple hundred milliseconds to scan and sort — uncomfortable, not catastrophic, and rare. Indexing `created_at` would tax every insert forever to speed up a query that barely runs. The trade is unfavorable: decline it now, revisit if the dashboard becomes a hot path.

This is the core discipline: **index the dominant access pattern; decline the rest until they become dominant.** You are buying read speed by spending write speed and storage — spend that budget where the reads actually happen.

A secondary factor is cardinality — the number of distinct values in a column. An index on a low-cardinality column (a boolean `is_active`, a three-value status enum) is nearly useless for selective lookups: if half the rows match, the planner often correctly decides a full scan is cheaper than chasing a million index pointers. High-cardinality columns — unique codes, UUIDs, timestamps — benefit most.

The planner makes this judgment automatically from statistics about column distributions. But it can only choose among the indexes you gave it — and it will not remove the ones you built on columns it never uses.

---

## The workflow (copy this)

Follow these six steps whenever deciding whether to add, keep, or remove an index.

**Step 1: Identify the hot query.**
What query does this system run the most? Shortener: the redirect lookup. Social feed: "20 most recent posts for user X." Ride-hailing: "drivers within 5 km of this point." Name it and write it down. If uncertain, check application metrics or slow-query logs for the query with the highest frequency or total time.

**Step 2: Check whether it is scanning.**
Any filter on a non-indexed, non-primary-key column is a full scan. Confirm with the execution plan (`EXPLAIN ANALYZE` in PostgreSQL, `EXPLAIN` in MySQL, equivalents elsewhere): "Seq Scan" / "Full Table Scan" means unoptimized; "Index Scan" / "Index Seek" means the index is in play.

**Step 3: Pick the column(s) the lookup filters on.**
The index must cover the WHERE clause. For `WHERE short_code = ?`: `short_code`. For `WHERE user_id = ? ORDER BY created_at DESC`: consider a compound index on `(user_id, created_at)` — the engine finds the user's rows already in time order, skipping a separate sort.

**Step 4: Add the matching index.**
Express it as a CREATE INDEX statement (exact DDL varies by engine). Name it clearly. On large production tables, index creation has locking/concurrency considerations; many engines offer `CREATE INDEX CONCURRENTLY` or an equivalent to avoid blocking writes.

**Step 5: Confirm the planner uses it.**
Re-run the execution plan and verify it shows an index scan. If not — common for low-cardinality columns or tiny tables — investigate; the planner may have a point. A few-hundred-row table is often faster to scan than to traverse via index, so the planner rightly ignores the index there.

**Step 6: State the write and storage cost, and audit unused indexes.**
Write down explicitly: "This index adds one additional write per insert/update to `links` and costs approximately X MB." On an existing system, pull index usage statistics and flag indexes with near-zero scans for removal — verify they are truly unused across all code paths, not just recent traffic, but do not leave them in place out of inertia.

```mermaid
flowchart TD
    A[Candidate index] --> B{Does it serve the<br/>hot query's WHERE clause?}
    B -- no --> D[Decline — revisit if the<br/>query becomes dominant]
    B -- yes --> C{Is the column<br/>high-cardinality?}
    C -- no --> D
    C -- yes --> E{Write cost acceptable for<br/>this table's read:write ratio?}
    E -- no --> D
    E -- yes --> F[Add index → confirm via<br/>EXPLAIN → record its cost]
```

**An index must pass three gates — serves the hot query, selective enough to use, affordable on writes — or you decline it.**

---

## Produce the artifact

Below is the before/after artifact for the URL shortener's hot query — the concrete deliverable for this rung.

```
=== HOT QUERY ===
SELECT long_url FROM links WHERE short_code = 'x7q2r';

=== BEFORE INDEX (full scan) ===
Access method:  Full table scan
Complexity:     O(n) — every row is examined
At 10M rows:    ~10M row reads
At 100M rows:   ~100M row reads (10× worse)
Typical cost:   hundreds of milliseconds to seconds

=== INDEX ADDED ===
-- Create a secondary index on short_code
-- (DDL shape; exact syntax varies by engine)
CREATE INDEX idx_links_short_code ON links (short_code);

=== AFTER INDEX (index scan) ===
Access method:  B-tree index scan on idx_links_short_code
Complexity:     O(log n) — descend tree of depth ~4–5 nodes
At 10M rows:    ~4–5 node reads → pointer → row
At 100M rows:   ~5–6 node reads → pointer → row
Typical cost:   single-digit milliseconds, often sub-ms in memory

=== LINEAR TO LOGARITHMIC ===
Without index: work grows with the table.
  10M rows   → 10M comparisons
  100M rows  → 100M comparisons  (10× more work)
  1B rows    → 1B comparisons    (100× more work)

With B-tree index: work grows with the log of the table.
  10M rows   → ~23 node comparisons  (log base 2 of 10M ≈ 23)
  100M rows  → ~27 node comparisons  (log base 2 of 100M ≈ 27)
  1B rows    → ~30 node comparisons  (log base 2 of 1B ≈ 30)

A 100× increase in data adds ~7 extra comparisons. That is the
power of logarithmic growth.

=== WRITE AND STORAGE COST ===
Write cost:    Every INSERT or UPDATE to `links` must also update
               idx_links_short_code — one additional B-tree write
               per row change. On a write-heavy shortener, this is
               measurable. Acceptable here because reads vastly
               outnumber writes (see rung 2's read:write ratio).

Storage cost:  The index stores (short_code, row_pointer) per row.
               At 10M rows with a ~10-byte code + pointer, rough
               estimate ~200–400 MB. Acceptable at this scale.

=== INDEX DECLINED ===
Index on: created_at (for the admin "recent links" dashboard query)

Reason: This query runs a few hundred times per day, exclusively
for admins. It is not on the hot path. Adding this index costs a
write to a second B-tree on every insert — permanently, for all
10M+ rows that will ever exist — to speed up a query that runs
rarely and where moderate latency is acceptable. The cost-to-benefit
ratio is unfavorable. Revisit if the dashboard becomes a customer-
facing feature running at high QPS.
```

---

## Pitfalls

**Pitfall 1: Indexing everything**
The tell: more indexes on a table than the application has distinct access patterns — sometimes more indexes than columns. Teams add indexes reactively, one per slow-query alert, and never remove any; every insert ends up triggering half a dozen B-tree updates.
Fix: treat each index as a resource allocation. For every index, name the query it serves. If no query uses it, schedule it for removal. Audit index usage statistics at least once a quarter.

**Pitfall 2: Indexing a low-cardinality column**
The tell: you index `is_active` (boolean) or a three-value `status` column, the planner ignores it, and the query is still slow.
Fix: understand why. If half the rows match, the planner correctly prefers a full scan — chasing a million index pointers to fetch half the table is slower than reading it sequentially. If you need `status = 'active'` plus `user_id = ?`, a compound index on `(user_id, status)` or `(status, user_id)` may help, depending on the distribution.

**Pitfall 3: Forgetting that indexes slow writes**
The tell: a team adds indexes to fix read latency, then later notices batch imports or high-frequency write endpoints have become mysteriously slow. No one connects the dots.
Fix: whenever you add an index, ask "what is this table's write pattern?" For the shortener, writes are rare relative to reads, so the short_code index's write cost is trivially small. On a table ingesting millions of events per second, the same index might be a serious problem. Know your read:write ratio before committing.

**Pitfall 4: Assuming the primary key index covers secondary lookups**
The tell: a developer sees `links` has a primary key on `id`, concludes "it's indexed, I'm fine," then filters on `short_code` and wonders why it is slow.
Fix: the primary key index only accelerates lookups by the primary key column. Every other filtered column needs its own secondary index — a separate structure. A primary key index says nothing about `WHERE short_code = ?`.

**Pitfall 5: Never auditing for unused indexes**
The tell: a legacy table has twelve indexes from five years of feature work. Three of those features were removed; their indexes remain, silently taxing every write.
Fix: most relational databases track index scan counts. Periodically query the system catalog for indexes with zero or near-zero scans over the past month, review, and drop the ones serving dead code paths. This is free write performance.

**Pitfall 6: Expecting the index to help when the query planner cannot use it**
The tell: you index `email`, but your query is `WHERE LOWER(email) = LOWER(?)`. The index sits unused; the query still scans.
Fix: a standard B-tree on `email` stores values as-is; a predicate that wraps the column in a function (`LOWER()`, `YEAR()`, `CAST()`) cannot match the stored keys. Solutions: a functional index on the expression itself (many engines support this), or normalizing the column at write time so queries match the stored form. Indexes match the exact expression in the WHERE clause, not the column name in isolation.

---

## Terms used

- **Index** — a sorted side structure (separate from the table) that maps key values to row locations, allowing the database to jump directly to matching rows without scanning the entire table.

- **Full table scan** — the access method where the database engine reads every row in the table sequentially to find matches. Cost is O(n): proportional to the number of rows.

- **B-tree** — balanced tree data structure used by most relational database indexes. Leaf nodes store (key, row-pointer) pairs in sorted order; internal nodes store separator keys and child pointers. Depth is O(log n), making lookups O(log n). Supports equality, range, and prefix queries.

- **Hash index** — index structure based on a hash table. Lookup by exact equality is O(1) average case. Cannot support range queries or sorting because hashing destroys key order.

- **Logarithmic vs linear** — logarithmic (O(log n)) means work grows very slowly as data grows: doubling the dataset adds roughly one step. Linear (O(n)) means work grows in direct proportion to data size.

- **Primary key** — the column (or combination of columns) that uniquely identifies each row. The database automatically indexes it; in some engines (InnoDB, SQL Server) the table rows are physically stored in primary key order (clustered index), while heap-organized engines (PostgreSQL, Oracle by default) store rows unordered.

- **Secondary index** — any index beyond the primary key, created explicitly to accelerate specific queries. Its leaf entries point at rows indirectly (via primary key in clustered engines, via row location in heap engines), which can require a second lookup to retrieve full row data.

- **Cardinality** — the number of distinct values in a column. High cardinality (unique codes, UUIDs) means an index is highly selective and very useful. Low cardinality (booleans, small enums) means many rows match any given value, reducing the index's selectivity.

- **Query planner** — the component of the database engine that decides how to execute a query: which indexes (if any) to use, in what order to join tables, whether to sort or hash. It uses statistics about table sizes and column distributions to estimate the cheapest plan.

- **Write amplification** — the multiplier on write cost introduced by maintaining indexes. Each index on a table means each write to that table also triggers an index update. N indexes = up to N times the write work per row change.

- **Storage overhead** — the disk space consumed by index structures. A B-tree index stores key values and pointers for every row, typically consuming meaningful additional storage proportional to the number of rows and the key size.

---

## Going deeper

**Read:**
- Look up B-tree internals: how nodes split on insert and merge on delete, and why the tree stays balanced. The Wikipedia article on B+ trees (the variant most databases actually use, where all data lives in the leaves) is accurate and readable.
- Read your database engine's documentation on index types and the `EXPLAIN` / `EXPLAIN ANALYZE` command. Learning to read an execution plan is one of the highest-leverage skills in applied system design — the plan tells you exactly what the planner decided and why.
- For deeper treatment of covering indexes, partial indexes, and multi-column compound indexes, look into the indexing chapters of any of the major database internals books covering PostgreSQL and MySQL.

**Practice:**
- Take the URL shortener from rung 3. Write the redirect query explicitly. Add the `short_code` index. Run EXPLAIN before and after. Confirm the access method changes from scan to index scan.
- Design the access patterns for a Twitter-like feed (user posts). The hot query is "fetch the 20 most recent posts by user X." What column(s) does the index go on? What is the write cost (users post frequently)? Is the trade favorable?
- Find a table in any project you work on. Pull up index usage statistics for the last 30 days. Identify any indexes with zero scans. Document what query you believe they were added for. Decide whether to keep or remove each one.

**Bridge to rung 5:**
The hot redirect query is now fast — a handful of node reads instead of a ten-million-row scan. But it still hits the database: network round-trip, buffer pool check, possibly disk I/O if the index page is cold. The next layer avoids the database entirely for the hottest reads by placing a cache in front of it. Rung 5 — Caching — picks up exactly here: you will place a cache, choose how it gets populated and invalidated, and confront the central cache tradeoff — the faster read you get by not hitting the database comes at the cost of staleness. How stale is acceptable? That is rung 5's question.

---

## Check yourself

1. Why is a full table scan O(n) and a B-tree lookup O(log n)? What happens to each when the table grows 100×?
2. Your shortener's `links` table has a primary key on `id`. Will `WHERE short_code = ?` use that index? Why or why not?
3. Name the two costs every index imposes, and explain why the `short_code` index is worth them while a `created_at` index (for a rare admin query) is not.
4. You created an index on `email`, but `WHERE LOWER(email) = LOWER(?)` still does a full scan. Why, and what are two fixes?
5. When would the query planner *correctly* ignore an index you created?

<details><summary>Answers</summary>

1. A scan examines every row, so work grows in proportion to row count: 100× data = 100× work. A B-tree descends a balanced tree whose depth grows with the logarithm of row count: 100× data adds only a handful of comparisons (e.g., ~23 → ~30 binary comparisons from 10M to 1B rows).
2. No. The primary key index only accelerates lookups by `id`. `short_code` needs its own secondary index; without one, the query scans.
3. Write amplification (every insert/update must also update each index) and storage overhead (the index stores a key + pointer per row). The `short_code` index serves a query running millions of times daily on a read-heavy table — the trade is strongly favorable. The `created_at` index would tax every insert forever to speed up a query that runs a few hundred times a day for admins.
4. The B-tree stores `email` values as-is; the predicate compares a *function* of the column, which cannot match the stored keys. Fixes: create a functional index on `LOWER(email)`, or normalize the value (e.g., lowercase it) at write time so the plain index matches.
5. When the index would not help: low-cardinality columns where a large fraction of rows match (sequential scan is cheaper than chasing pointers), or very small tables where scanning is faster than tree traversal.

</details>

---

## TL;DR

- An index is a sorted side structure (usually a B-tree) mapping key values to row locations — a back-of-book index the database maintains automatically.
- Without it, a filtered lookup is a full scan: O(n). With it: O(log n) — at 10M rows, ~4–5 node reads instead of 10M row reads; 100× more data adds only ~7 comparisons.
- Every index costs write amplification (each insert/update also updates each index) and storage (key + pointer per row). An unused index is pure overhead — audit and drop.
- The primary key index only helps primary-key lookups; every other filtered column needs its own secondary index.
- Hash indexes give O(1) equality but no ranges, prefixes, or sorting — that's why B-tree is the default.
- Low-cardinality columns (booleans, small enums) make poor indexes; the planner will rightly ignore them.
- Indexes must match the exact WHERE expression — `LOWER(email)` cannot use a plain index on `email`.
- Core discipline: **index the dominant access pattern; decline the rest until they become dominant.** For the shortener: index `short_code`, decline `created_at`.
- Always verify with EXPLAIN before and after, and state each index's write/storage cost out loud.
