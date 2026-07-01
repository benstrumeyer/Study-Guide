# Rung 4 — Indexing: Making the Hot Query Fast

> **The central trade**: an index buys read speed by spending write speed and storage — add only the indexes that earn their keep.

**Tier:** Novice  ·  **Lesson handle:** A before/after for the shortener's hot query: the slow full-scan version, the index that fixes it, a plain explanation of linear-to-logarithmic complexity, an honest statement of the index's write and storage cost, and one index you would decline to add and why.

---

## Intuition

Imagine a thick textbook — say, a 900-page guide to distributed systems. You want to find every page that discusses "consistent hashing." You have two options.

Option A: start at page 1 and read every single page until you reach page 900, flagging each occurrence as you go. That is a full table scan. It works. It is also exhausting, and its cost grows in direct proportion to the book's length. Double the book, double the work.

Option B: flip to the index at the back. You find "consistent hashing — pp. 312, 447, 601, 788." Four page numbers. You go straight to those pages. Done.

That back-of-book index is not magic. Someone had to build it — likely the publisher's production team, going through the entire manuscript and recording every meaningful term alongside its page numbers, then sorting those terms alphabetically so you can find "consistent" faster than if the entries were in random order. The index took real work to produce and it takes up real pages at the back. If a term appears on nearly every page (like "database") the index entry for it is barely helpful; you almost have to read the whole book anyway.

A database index is exactly this, maintained automatically. When you tell the database "I want an index on the `short_code` column of the `links` table," the engine builds a separate sorted structure — typically a B-tree — that maps short_code values to the physical location of their rows on disk. From that moment forward, every lookup by `short_code` jumps directly to the right location rather than scanning the entire table. And from that moment forward, every insert or update to the `links` table also has to update that sorted structure, because the index must stay accurate.

The lesson that follows is about developing the discipline to add exactly the right indexes — no more, no fewer — and to speak clearly about what each one costs.

---

## What's actually happening

### Full scan vs index lookup — O(n) to O(log n)

Suppose your URL shortener has grown to ten million rows in the `links` table. A redirect request arrives for the short code `x7q2r`. The query is:

```
SELECT long_url FROM links WHERE short_code = 'x7q2r';
```

Without an index, the database engine has no idea where `x7q2r` lives. It must start at the first row, check whether `short_code` equals `x7q2r`, move to the second row, check again, and so on. In the worst case — the row is near the end, or doesn't exist — it reads all ten million rows. This is O(n): the work scales linearly with the number of rows. At ten million rows you might measure this in hundreds of milliseconds, sometimes seconds, depending on disk speed and row size. At one hundred million rows it is roughly ten times worse.

With a B-tree index on `short_code`, the same query follows a tree path. A B-tree is a balanced sorted tree of fixed-size nodes. Each node holds a sorted list of key values and pointers — either to child nodes or, at the leaves, to the actual table rows. The tree stays balanced as rows are inserted, so its depth is always proportional to the logarithm (base ~100 for a wide B-tree node) of the row count. Ten million rows means a tree roughly four or five levels deep. The engine descends from root to the right leaf in four or five node reads, arrives at the matching leaf entry, and follows the pointer to the row. Four or five disk reads instead of ten million. This is O(log n): the work grows only as the logarithm of the data size, which means doubling the dataset adds roughly one more node read to the path.

The practical effect is dramatic. A query that costs hundreds of milliseconds without an index typically costs single-digit milliseconds with one, often sub-millisecond if the index fits in memory. That is why the query planner — the part of the database engine that decides how to execute each query — will choose an index scan over a full table scan whenever it estimates that the index is selective enough to be worth using.

### What an index actually is — a sorted side structure

A B-tree index is a physical object stored separately from the table itself. It occupies its own pages on disk. Each leaf node in the tree contains a batch of (key, row-pointer) pairs in sorted key order. Non-leaf nodes contain separator keys and pointers to child nodes. The whole structure stays balanced automatically as the engine inserts and deletes rows — this is the "B" in B-tree (balanced), not "binary."

A hash index is a different structure: a hash table mapping key → row-pointer. Lookups by exact equality are O(1) on average — even faster than B-tree for a point lookup. But hash indexes cannot support range queries (`WHERE created_at > '2024-01-01'`), prefix matches, or sorting, because hashing destroys the order of keys. B-trees handle all of those. Most general-purpose relational databases default to B-tree for this reason; hash indexes appear in certain specific engines or as an explicit option for narrow workloads.

Both structures share the same fundamental property: they are sorted (or hash-bucketed) side structures that point at rows in the main table. They are not copies of the rows themselves — they are a fast navigation layer on top of the rows.

### Primary vs secondary indexes

Every table has a primary key, and the database automatically maintains an index on that primary key. In most relational engines, the primary key index is special: it is the clustered index, meaning the table rows are physically stored in primary key order. Looking up a row by its primary key is as fast as it gets — you navigate the tree and arrive directly at the row data.

A secondary index is any index you add beyond the primary key. Secondary indexes are non-clustered by default: the leaf nodes of the secondary index tree hold the key value plus the primary key value of the matching row. To get the full row, the engine does two lookups: first the secondary index to find the primary key, then the primary key index (or heap) to fetch the row data. This double lookup is called a key lookup or bookmark lookup, and it is part of the overhead you accept when using a secondary index.

The distinction matters practically: if your query only needs columns that are all present in the index itself — called a covering index — the engine never has to go back to the table rows at all. A covering index on `(short_code, long_url)` for the redirect query means the engine finds the leaf entry, reads `long_url` directly off the index leaf, and returns. Zero extra lookups. This is one of the most powerful tuning moves available, and it is worth knowing about even if you do not apply it in every situation.

### The cost — write amplification and storage overhead

No index is free. There are two costs that are always real and always present.

**Write amplification.** Every time a row is inserted, updated, or deleted, the engine must update every index that covers columns touched by that change. If you insert a new short link, the engine writes the row to the table and also writes a new entry into the `short_code` B-tree, maintaining its sorted order. If that insertion causes a node split (the node is full), a tree restructuring happens. The more indexes on a table, the more work every write does. A table with ten indexes pays ten times the write overhead of a table with one index. In a write-heavy workload, this overhead is not theoretical — it shows up as reduced write throughput and increased latency on inserts and updates.

**Storage overhead.** An index occupies disk space proportional to the number of rows and the size of the indexed key. A single B-tree index on a 64-bit integer key over ten million rows might occupy a few hundred megabytes. A compound index over a wide string column over a billion rows can occupy gigabytes. For a database already under storage pressure, this matters. For in-memory databases or databases with small working sets, storage overhead translates directly to RAM consumption, which affects how much of the index fits in the buffer pool and therefore how fast index lookups actually are.

An unused index is pure overhead: it costs write amplification and storage, and it returns nothing. This is surprisingly common in long-lived production systems where access patterns change over time but old indexes are never cleaned up. Auditing for unused indexes and removing them is a legitimate maintenance task that can meaningfully improve write performance.

### Choosing the one index that serves the dominant pattern

The URL shortener has one query that runs on every single redirect — vastly more often than any other query in the system:

```
SELECT long_url FROM links WHERE short_code = ?
```

This is the hot query. It runs millions of times per day. It needs to be fast. The column it filters on is `short_code`. The index to create is on `short_code`. Done. That is the index you add.

What about other queries? Maybe an admin dashboard shows the most recently created links:

```
SELECT * FROM links ORDER BY created_at DESC LIMIT 50;
```

This runs perhaps a few hundred times a day, only for admins. Does it need an index on `created_at`? Probably not. At ten million rows it might take a couple hundred milliseconds to scan and sort — uncomfortable for a human watching a dashboard, but not catastrophic, and it is running rarely. Adding an index there costs every insert a write to the `created_at` B-tree forever, for a query that runs seldom. The trade is unfavorable. You might add it later if the dashboard becomes a critical path; you decline it now.

This is the core discipline: **index the dominant access pattern; decline the rest until they become dominant.** The guide's spine, stated plainly: you are buying read speed by spending write speed and storage. Spend that budget where the reads are actually happening.

A secondary factor is cardinality — the number of distinct values a column holds. An index on a column with very few distinct values (a boolean `is_active`, a status enum with three values) is nearly useless for selective lookups: if half the rows are active, the database often decides a full scan is faster than following a million index pointers. High-cardinality columns — unique codes, UUIDs, timestamps — yield the most benefit from indexes. Low-cardinality columns rarely do.

The query planner makes this judgment automatically using statistics it maintains about column value distributions. But the planner can only choose from the indexes you have given it. And the planner cannot remove indexes you built on columns it never ends up using.

---

## The workflow (copy this)

Follow these six steps every time you are deciding whether to add, keep, or remove an index.

**Step 1: Identify the hot query.**
Ask: what is the query this system runs the most? In the URL shortener it is the redirect lookup. In a social feed it might be "fetch the 20 most recent posts for user X." In a ride-hailing system it might be "find all drivers within 5 km of this coordinate." Name it explicitly. Write it down. If you are uncertain, look at application metrics or slow-query logs. You want the query that runs most often or accounts for the most total query time.

**Step 2: Check whether it is scanning.**
Without any secondary index, any filter other than the primary key requires a full scan. If your hot query filters on a non-primary-key column and there is no index on that column, it is scanning. In a running system you can confirm this by examining the query's execution plan (EXPLAIN ANALYZE in PostgreSQL, EXPLAIN in MySQL, equivalent tooling elsewhere). You will see words like "Seq Scan" or "Full Table Scan" in an unoptimized query and "Index Scan" or "Index Seek" in an optimized one.

**Step 3: Pick the column(s) the lookup filters on.**
The index needs to cover the columns in the WHERE clause of the hot query. For `WHERE short_code = ?`, the answer is obviously `short_code`. For `WHERE user_id = ? ORDER BY created_at DESC`, consider a compound index on `(user_id, created_at)` — the engine can use it to find all rows for the user and retrieve them in time order without a separate sort step.

**Step 4: Add the matching index.**
Express this as a CREATE INDEX statement (the exact DDL syntax varies by database engine, but the concept is universal). For the shortener: an index on the `short_code` column of the `links` table. Name it clearly. In production systems, creating indexes on large tables has operational considerations (locking, concurrency); many engines support `CREATE INDEX CONCURRENTLY` or equivalent to avoid table locks.

**Step 5: Confirm the planner uses it.**
Run the query's execution plan after adding the index. Verify the plan now shows an index scan on the new index rather than a full table scan. If it does not — and this sometimes happens for low-cardinality columns or when the table is very small — investigate why. The planner may have a point. A very small table (a few hundred rows) is often faster to scan than to traverse an index, so the planner rightly ignores the index on small datasets.

**Step 6: State the write and storage cost, and audit unused indexes.**
Write down explicitly: "This index adds one additional write per insert/update to the `links` table, and costs approximately X MB of storage." If you are adding indexes to an existing system, pull up the database's index usage statistics and check whether any existing indexes have near-zero scans. Unused indexes are candidates for removal. Remove them cautiously — verify they are truly unused in all code paths, not just recent traffic — but do not leave them in place out of inertia.

---

## Produce the artifact

Below is the before/after artifact for the URL shortener's hot query. This is the concrete deliverable for this rung.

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
The tell: you have more indexes on a table than the application has distinct access patterns — sometimes more indexes than columns. Teams often add indexes reactively, one per slow-query alert, without ever removing old ones. The result is a table where every insert triggers half a dozen B-tree updates.
Fix: treat each index as a resource allocation. For every index, name the query it serves. If no query uses it, schedule it for removal. Audit index usage statistics in your database's system catalog at least once a quarter.

**Pitfall 2: Indexing a low-cardinality column**
The tell: you add an index on a column like `is_active` (boolean) or `status` (three values: 'active', 'paused', 'deleted'), the query planner ignores your index, and the query is still slow.
Fix: understand why. If half the rows match your WHERE condition, the planner correctly prefers a full scan — following a million index pointers to fetch half the table is slower than just reading the table sequentially. Low-cardinality columns rarely benefit from standalone indexes. If you need to filter by `status = 'active'` plus `user_id = ?`, a compound index on `(user_id, status)` or `(status, user_id)` may help, depending on the distribution.

**Pitfall 3: Forgetting that indexes slow writes**
The tell: a team adds indexes to fix read latency, then later notices that their batch import jobs or high-frequency write endpoints have become mysteriously slow. No one connects the dots.
Fix: whenever you add an index, explicitly ask "what is this table's write pattern?" For the URL shortener, writes are rare compared to reads — creating a short link happens once, redirecting happens millions of times. The write cost of the short_code index is trivially small relative to its benefit. On a table that ingests millions of events per second, the same index might be a serious problem. Know your read:write ratio before committing to an index.

**Pitfall 4: Assuming the primary key index covers secondary lookups**
The tell: a developer sees that the `links` table has a primary key on `id` and concludes "it's indexed, I'm fine," then writes a query filtering on `short_code` and wonders why it is slow.
Fix: the primary key index only accelerates lookups by the primary key column. Every other column you filter on needs its own secondary index. These are separate structures. The presence of a primary key index says nothing about the performance of `WHERE short_code = ?`.

**Pitfall 5: Never auditing for unused indexes**
The tell: a legacy table has twelve indexes accumulated over five years of feature development. Three of those features were removed. Their indexes remain, silently taxing every write.
Fix: most relational databases track index scan counts. Periodically query the system catalog for indexes with zero or near-zero scans over the past month. Flag them for review. Drop the ones that serve dead code paths. This is free write performance.

**Pitfall 6: Expecting the index to help when the query planner cannot use it**
The tell: you create an index on `email`, but your query is `WHERE LOWER(email) = LOWER(?)`. The index sits unused. The query still scans.
Fix: a standard B-tree index on `email` stores values as-is. A predicate that wraps the column in a function (`LOWER()`, `YEAR()`, `CAST()`) cannot use that index because the stored key values do not match the transformed predicate. Solutions include a functional index on the expression itself (many engines support this) or normalizing the column at write time so queries can match the stored form directly. The lesson: indexes are matched to the exact expression in the WHERE clause, not to the column name in isolation.

---

## Terms used

- **Index** — a sorted side structure (separate from the table) that maps key values to row locations, allowing the database to jump directly to matching rows without scanning the entire table.

- **Full table scan** — the access method where the database engine reads every row in the table sequentially to find matches. Cost is O(n): proportional to the number of rows.

- **B-tree** — balanced tree data structure used by most relational database indexes. Leaf nodes store (key, row-pointer) pairs in sorted order; internal nodes store separator keys and child pointers. Depth is O(log n), making lookups O(log n). Supports equality, range, and prefix queries.

- **Hash index** — index structure based on a hash table. Lookup by exact equality is O(1) average case. Cannot support range queries or sorting because hashing destroys key order.

- **Logarithmic vs linear** — logarithmic (O(log n)) means work grows very slowly as data grows: doubling the dataset adds roughly one step. Linear (O(n)) means work grows in direct proportion to data size.

- **Primary key** — the column (or combination of columns) that uniquely identifies each row. Every table has one. The database automatically indexes it, and in most engines the table rows are physically stored in primary key order (clustered index).

- **Secondary index** — any index beyond the primary key, created explicitly to accelerate specific queries. Non-clustered by default: leaf nodes store the indexed key plus the primary key, requiring a second lookup to retrieve full row data.

- **Cardinality** — the number of distinct values in a column. High cardinality (unique codes, UUIDs) means an index is highly selective and very useful. Low cardinality (booleans, small enums) means many rows match any given value, reducing the index's selectivity.

- **Query planner** — the component of the database engine that decides how to execute a query: which indexes (if any) to use, in what order to join tables, whether to sort or hash. It uses statistics about table sizes and column distributions to estimate the cheapest plan.

- **Write amplification** — the multiplier on write cost introduced by maintaining indexes. Each index on a table means each write to that table also triggers an index update. N indexes = up to N times the write work per row change.

- **Storage overhead** — the disk space consumed by index structures. A B-tree index stores key values and pointers for every row, typically consuming meaningful additional storage proportional to the number of rows and the key size.

---

## Going deeper

**Read:**
- Look up B-tree internals: understand how nodes split on insert and merge on delete, and why the tree stays balanced. The Wikipedia article on B+ trees (the variant most databases actually use, where all data is in leaves) is accurate and readable.
- Read your database engine's documentation on index types and the `EXPLAIN` / `EXPLAIN ANALYZE` command. Learning to read an execution plan is one of the highest-leverage skills in applied system design. The plan tells you exactly what the query planner decided and why.
- For a deeper treatment of index internals — including covering indexes, partial indexes, and multi-column compound indexes — look into chapters on indexing in any of the major database internals books (there are several well-regarded ones covering PostgreSQL and MySQL internals).

**Practice:**
- Take the URL shortener from rung 3. Write the redirect query explicitly. Add the `short_code` index. Run EXPLAIN before and after. Confirm the access method changes from scan to index scan.
- Design the access patterns for a Twitter-like feed (user posts). The hot query is "fetch the 20 most recent posts by user X." What column(s) does the index go on? What is the write cost (users post frequently)? Is the trade favorable?
- Find a table in any project you work on. Pull up index usage statistics for the last 30 days. Identify any indexes with zero scans. Document what query you believe they were added for. Decide whether to keep or remove each one.

**Bridge to rung 5:**
You have now made the hot redirect query fast — instead of scanning ten million rows, it jumps to the right row in a handful of node reads. But the query still hits the database. At millions of redirects per day, even a fast indexed read is a database round-trip: network, buffer pool check, potentially disk I/O if the index page is cold. The next layer is to avoid the database entirely for the hottest reads by placing a cache in front of it. Rung 5 — Caching — picks up exactly here: you will place a cache, choose how it gets populated and invalidated, and confront the central cache tradeoff: the faster read you get by not hitting the database at all comes at the cost of staleness. How stale is acceptable? That is the question rung 5 answers.
