# Rung 3 — Your First Useful Index

> **An index is the book's index**: instead of reading every page to find a word, you jump straight to where it lives.

**Tier:** Novice  ·  **Lesson handle:** For the baseline query: one single-column index added and justified, the plan confirmed to use it, latency re-measured against the rung-1 baseline, and one sentence naming the write-side cost accepted.

---

## Intuition

Imagine you have a thick phone book — the old kind, printed, a thousand pages. Someone hands it to you and says "find the number for Martinez, Elena." If the book is sorted alphabetically by last name, you fan to the M section, skim down to Ma-, then Martinez, and you are done in ten seconds. If that same book is an unsorted pile of contact slips — every person added in the order they signed up — you have no choice but to flip through every single page, one by one, hoping you haven't missed her. That pile is a table with no index. The sorted phone book is a table with an index on `last_name`.

The database's version of "flip through every page" is called a sequential scan (or full table scan). It is not inherently a catastrophe on a small table — flipping through twenty pages is fine. But when your contacts table grows to five million rows spread across thousands of disk pages, the sequential scan reads all of them even if only three rows match. The indexed version jumps to a narrow slice and reads only those pages.

An index is not magic. It is a second sorted structure — a purpose-built side copy of one or more columns, each entry pointing back to the row in the real table. The database engine maintains it automatically, but maintaining it has a cost: every time a row is inserted, updated, or deleted, every relevant index must be updated too. That is the tax you pay at write time to get fast reads. Understanding that tax — not just that it exists, but roughly what it means for your workload — is what separates a developer who uses indexes thoughtfully from one who sprays them on every column and wonders why writes slowed down.

This lesson walks you through the first full cycle: look at a query, identify the right column to index, create it, confirm the plan actually uses it, and re-measure. Everything here is for a single-column index. Composite and covering indexes come in rung 5; for now, one column, one index, one well-understood tradeoff.

---

## What's Actually Happening

### An Index Is a Sorted Side Structure

Picture a B-tree, which is the default index type in every major relational engine. It is a balanced tree of sorted keys. Each leaf node holds a copy of the indexed column's value together with a row identifier — typically a physical location (page number + offset) or a primary key, depending on the engine. To find all rows where `status = 'active'`, the engine walks the tree from the root to the leaf level, lands on the first matching key, and then follows the leaves in order until the keys stop matching. For an equality predicate on a selective column, this might touch only a handful of pages no matter how large the table is. Compare that to the sequential scan, which touches every page.

```text
-- Conceptual leaf entries for an index on users(email), sorted left-to-right
("alice@example.com", rowid=482)
("bob@example.com",   rowid=17)
("carol@example.com", rowid=930)
```
Each entry pairs the indexed value with a pointer back to the row — the sort order is what makes a range walk possible.

For a range predicate — `created_at BETWEEN '2025-01-01' AND '2025-03-31'` — the tree walk finds the start of the range, and then the engine follows the leaf chain forward until it exits the range. Still fast, still bounded, still far fewer pages than a full scan.

For a sort — `ORDER BY last_name` — if an index on `last_name` already exists, the engine can read its leaves in order and skip the explicit sort step entirely. This is not free (it still reads the index), but it avoids a potentially expensive in-memory or on-disk sort of the entire result set.

### Where Searching Happens in a Query

There are three main clauses where the database needs to find rows fast:

**WHERE** is the filter. If you write `WHERE user_id = 42`, the engine needs to locate all rows where `user_id` equals 42. Without an index, it reads every row and checks. With an index on `user_id`, it jumps directly.

**JOIN ON** is matching. When you join `orders o ON o.customer_id = c.id`, the engine needs to find rows in `orders` that match each row in `customers`. An index on `orders.customer_id` lets it do that lookup efficiently instead of scanning `orders` for every customer row.

**ORDER BY** is sorting. If your query ends with `ORDER BY created_at DESC`, an index on `created_at` can serve the rows already in the right order, bypassing an explicit sort.

Indexing a column that appears in none of these clauses — say, a column you only SELECT but never filter, join, or sort by — helps nothing. It adds write overhead for zero read benefit.

### Selectivity: Pick the Column That Narrows the Most

Not all indexed columns are equal. Selectivity measures how many rows a predicate keeps. A predicate on `status` that matches "active" out of only two possible values ("active" / "inactive") keeps roughly half the table — that is low selectivity. A predicate on `email` that matches exactly one row out of a million has extremely high selectivity.

An index on a low-selectivity column is often useless. If the planner expects a predicate to return 48% of rows, scanning the whole table and ignoring the index is usually cheaper — the index would just add pointer-chasing overhead to reach almost every page anyway. An index on a high-selectivity column is often transformative, because the engine can skip to a tiny slice of the data.

When you have multiple candidates — the query filters on both `status` and `user_id`, for example — start with the most selective column. If rung 5 teaches you to combine them, this lesson is the prerequisite: understand why selectivity matters before combining columns.

### The Mechanics of an Index Scan vs a Sequential Scan

In a sequential scan, the engine reads pages of the table sequentially from start to finish. Sequential reads are disk-friendly — the storage can read ahead in large blocks — but on large tables the total volume of data read is enormous.

In an index scan, the engine reads a small portion of the index structure (root to leaf), then fetches each matching table row by following the row pointer. For very selective predicates this is much faster. For predicates that match many rows, it can be slower: each pointer follow is a random access to a different part of the table, and random reads are expensive. This is why "use an index" is not always the right answer.

In an index-only scan (covered in rung 5), the engine never even touches the table — all needed columns are in the index itself. For now, understand that index scans still touch the table for each matching row.

### Confirming the Plan Uses the Index

Creating an index does not guarantee the planner uses it. The planner makes a cost-based decision: it compares the estimated cost of a sequential scan against the estimated cost of an index scan and picks the cheaper one. If the table is small, or if the predicate is not selective, it may choose the sequential scan even with a valid index available.

This means you must check. Run EXPLAIN after creating the index and look for a node that names your index. If you still see a sequential scan, either the planner correctly decided it was cheaper, or something else is blocking the index — a function wrapped around the column, a type mismatch, or a predicate structure the index cannot serve (that is the topic of rung 4).

If the plan does not change after adding an index, the index is not helping. It is still paying the write-side cost. That is a net loss.

### The Write-Side Tax

Every time a row is inserted into a table, every index on that table must be updated to include the new entry. Every time a row is deleted, every index must remove it. Every time a row is updated and the updated column is indexed, the index removes the old entry and inserts the new one.

For a table with one index, this is modest overhead. For a table with eight indexes on frequently-updated columns, inserts and updates that would otherwise be fast are now doing eight times the write work. At scale, this compounds: write throughput drops, lock contention rises, and replication lag can grow if writes back up.

The practical rule is to add indexes that you know will be used — indexes you can trace to real, frequent queries — and to remove indexes that are not. An unused index is pure cost with no benefit. Auditing and dropping unused indexes is a legitimate optimization, not just tidying up.

### When the Planner Correctly Ignores Your Index

This catches many people off guard. You add an index, run EXPLAIN, and the planner still shows a sequential scan. You assume something is broken. Often nothing is broken.

The two most common correct ignores:

**Tiny table.** If the table has a few hundred rows, the cost of traversing the B-tree structure and then doing random page lookups is higher than simply reading the whole table in one sequential pass. The planner knows this and chooses accordingly. You have not wasted much by adding the index, but it is not helping either.

**Low-selectivity predicate.** If `WHERE status = 'active'` matches 700,000 of a million rows, the index would point to 70% of the table's pages. The engine would end up doing 700,000 random lookups instead of one forward sweep. The sequential scan wins. The planner's estimate of how many rows match is what drives this decision, which is why statistics need to be fresh (rung 7 goes deep here).

Neither of these situations is a bug. If you are hitting one of them, the fix is not to force the index — it is to accept that the query is already using the best available plan, or to restructure the query or data so the predicate becomes more selective.

---

## The Workflow (Copy This)

Follow this sequence every time you consider adding a single-column index.

**Step 1: Identify the slow query.**
Start from your rung-1 measurement — you have a query with a recorded baseline latency and enough frequency to matter. If you do not have a baseline, take one now: run the query several times on a representative dataset and record the median wall-clock time.

**Step 2: Read the query's WHERE, JOIN ON, and ORDER BY clauses.**
Write them out explicitly. These are the candidates.

```
-- Example query
SELECT id, name, email
FROM users
WHERE status = 'active'
  AND created_at > '2025-01-01'
ORDER BY created_at DESC;

-- Candidates:
--   WHERE: status, created_at
--   ORDER BY: created_at
--   JOIN ON: (none — single table)
```

**Step 3: Assess the selectivity of each candidate.**
Ask: roughly how many rows does this predicate keep? You do not need precision here — ballpark is enough. "status has two values, this predicate keeps ~50%" vs "created_at range keeps maybe 2% of the table, it's recent data." Pick the most selective column, especially if it is also the one driving the ORDER BY.

**Step 4: Run EXPLAIN before creating the index.**
Record the plan. Note whether it is a sequential scan. Note the planner's estimated row count.

```sql
EXPLAIN SELECT id, name, email
FROM users
WHERE status = 'active'
  AND created_at > '2025-01-01'
ORDER BY created_at DESC;
```

Confirm you see a sequential scan so that later you have something to compare against.

**Step 5: Create the index on the chosen column.**
Use a clear, readable name that identifies the table and column.

```sql
CREATE INDEX idx_users_created_at ON users (created_at);
```

**Step 6: Run EXPLAIN again and confirm the plan changed.**
You should see an index scan (or index-only scan) node referencing the new index. If you still see a sequential scan, pause before concluding something is wrong — check whether the table is small or whether the planner's row estimate suggests the predicate is not very selective for this dataset.

**Step 7: Re-measure latency.**
Run the query multiple times again and record the new median. Compare it against the baseline from step 1. If the improvement is negligible, re-examine your selectivity assessment and the plan.

**Step 8: Write one sentence naming the write-side cost you are accepting.**
This is the artifact requirement. Make it specific:

> "By adding idx_users_created_at, every insert and created_at-updating write to users will maintain an additional B-tree entry; given the insert rate on this table the overhead is acceptable because the query runs hundreds of times per minute."

**Step 9 (housekeeping): Check for existing indexes before adding a duplicate.**
Before creating the index, query your engine's catalog to confirm no equivalent index already exists on that column. Duplicate indexes pay double the write cost for identical read benefit.

```sql
-- PostgreSQL example
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'users';
```

---

## Produce the Artifact

For your baseline query, complete this template. This is the handle for rung 3.

```
## Index Decision Record — [table_name].[column_name]

### Query (simplified)
[Paste the SELECT here, trimmed to relevant clauses]

### Baseline latency
[Median time before the index, e.g.: 340 ms (10-run median, warm cache)]

### Candidate columns (from WHERE / JOIN ON / ORDER BY)
- [column_a]: [what it filters/sorts, rough selectivity estimate]
- [column_b]: [what it filters/sorts, rough selectivity estimate]

### Chosen column and justification
Column: [column_name]
Reason: [Most selective predicate / drives the ORDER BY / join probe side / etc.]

### Index created
CREATE INDEX [index_name] ON [table_name] ([column_name]);

### Plan confirmation
Before: [one-line description of old plan, e.g. "Seq Scan on users, est. 120,000 rows"]
After:  [one-line description of new plan, e.g. "Index Scan using idx_users_created_at"]

### Post-index latency
[Median time after the index, e.g.: 4 ms (10-run median, warm cache)]

### Write-side cost accepted
[One sentence: what writes will be slower, by how much approximately, and why that is acceptable]
```

Fill this in for every non-trivial index you add. Over time these records tell you why each index exists, which is invaluable when you later audit for unused or redundant indexes.

---

## Pitfalls

**Pitfall 1: Indexing a low-selectivity column and expecting a speedup.**
The tell: you add an index on a boolean or a small-enum column (status, is_deleted, type) and the plan still shows a sequential scan, or the improvement is negligible.
Fix: check how many distinct values the column has and how evenly they are distributed. If the predicate matches a large fraction of rows, the index will not help for that predicate alone. Consider combining it with a more selective column in a composite index (rung 5), or accept that this particular filter is not amenable to single-column indexing.

**Pitfall 2: Adding an index without confirming the plan uses it.**
The tell: latency does not improve. You run EXPLAIN after the fact and find the sequential scan is still there.
Fix: always run EXPLAIN immediately after creating the index, before declaring victory. If the plan did not change, the index is costing you writes for zero read benefit. Either the table is too small, the predicate is not selective enough, or the query has a shape that blocks the index (a function wrapping the column, a type mismatch — see rung 4). Investigate before moving on.

**Pitfall 3: Forgetting the write-side cost on a high-write table.**
The tell: read queries speed up, but insert/update throughput drops, write latency climbs, or replication lag grows on a write-heavy table.
Fix: before adding an index to a table with a high insert rate, assess the write frequency. An index that saves 200 ms on a query that runs once an hour is not worth it if it adds measurable overhead to inserts that run ten thousand times a minute. Measure write performance before and after on write-heavy tables.

**Pitfall 4: Indexing a tiny table.**
The tell: you add an index to a lookup or configuration table with a few hundred rows and nothing changes in the plan — or the plan uses it but latency is essentially the same.
Fix: for small tables, the sequential scan is genuinely cheaper. The whole table fits in one or two memory pages; the overhead of traversing a B-tree and chasing row pointers exceeds the cost of reading the full table. Do not index small tables unless they are expected to grow significantly.

**Pitfall 5: Leaving duplicate or redundant indexes in place.**
The tell: you find two indexes on the same column — perhaps one from an ORM's auto-migration and one you added manually — or an index on `(user_id)` and a composite index on `(user_id, created_at)` where the single-column one is now redundant for every query the composite serves.
Fix: audit the index list periodically. Each duplicate index on a column duplicates the write overhead without providing any additional read benefit. Drop the one the query planner uses less, after confirming with your engine's index usage statistics.

**Pitfall 6: Treating "planner ignored my index" as a bug to work around.**
The tell: you see a sequential scan in the plan and immediately try to force the index (via optimizer hints, `enable_seqscan = off` in PostgreSQL, or similar), assuming the planner is wrong.
Fix: the planner is usually right. Before forcing anything, understand why it chose the sequential scan — check selectivity and table size. If you force an index and it genuinely speeds things up, that often signals stale statistics rather than a broken planner: the planner's row estimates are wrong because stats have not been refreshed. Fix the root cause (rung 7) rather than overriding the planner's judgment.

---

## Terms Used

- **Baseline** — a recorded measurement of a query's performance before any change, used to judge whether an optimization helped.

- **Sequential scan (full table scan)** — a plan operation that reads every page of a table; the starting point before any index exists.

- **Index** — a sorted side-structure holding a copy of one or more columns plus a pointer back to the row, used to find rows without scanning every page.

- **Index scan** — a plan operation that uses an index to jump to matching rows instead of scanning the whole table.

- **B-tree** — the default balanced-tree index structure in most relational engines; supports equality and range lookups and returns values in sorted order.

- **Selectivity** — the fraction of rows a predicate keeps; high selectivity (few rows kept) makes an index valuable; low selectivity (most rows kept) makes it nearly useless.

- **Write-side cost (index maintenance)** — the work of updating every index on each insert, update, or delete touching its columns; the price paid at write time for faster reads.

- **EXPLAIN** — a command that shows the query plan the database intends to use, with the planner's pre-run estimates.

- **EXPLAIN ANALYZE** — a command that runs the query and reports the actual plan with real row counts and timings.

- **Query plan** — the tree of operations the database will perform to execute a query, read from the leaves outward.

- **Plan node** — a single step in a query plan (a scan, join, sort, or aggregate) that consumes child rows and produces rows.

- **Cost (planner cost)** — a relative number the planner assigns to a plan to compare alternatives; not a measurement in milliseconds.

- **Estimated rows vs actual rows** — the planner's predicted row count for a node versus the count actually produced; a large gap signals a wrong model.

- **Sargable** — describes a predicate that can be turned into an index range scan; a query shape the index can actually serve.

- **Non-sargable predicate** — a predicate the index cannot serve, typically because a function or arithmetic wraps the column, a type mismatch occurs, or a leading wildcard is used.

- **Latency** — how long a single query takes from start to finish; the primary per-query speed measurement.

---

## Going Deeper

**Read:**
- Rung 2 of this guide covers EXPLAIN output in detail — if the post-index plan still confuses you (what does "Bitmap Heap Scan" mean? why a "Index Scan Backward"?), revisit that lesson before moving on.
- Your engine's documentation on the default index type (typically B-tree) and the conditions under which it chooses a sequential scan over an index scan is worth reading once. Look for sections titled something like "planner cost constants" or "row estimation."

**Practice:**
- Take a real query from your own codebase — something with a WHERE clause filtering on a non-primary-key column. Record its baseline on a non-production copy of the data. Walk through the full workflow above: EXPLAIN before, create the index, EXPLAIN after, re-measure. Write the Index Decision Record.
- Then, deliberately add an index on a low-selectivity boolean column on the same table. Observe that the plan does not change. Drop it. Practice recognizing the difference between "index the planner ignores because the predicate is unselective" and "index the planner ignores because the query shape is wrong."

**Bridge to Rung 4:**
Rung 3 assumes the query is shaped so that an index on the right column can be used. But sometimes you do everything right — the column is selective, the plan still shows a sequential scan — and the culprit is not selectivity at all. It is how the predicate is written. Wrapping a column in a function (`WHERE LOWER(email) = 'alice@example.com'`), comparing columns of mismatched types, or using a leading wildcard (`WHERE name LIKE '%smith'`) all prevent the engine from using the index even when a perfect index exists on that column. These are called non-sargable predicates, and rewriting them into a form the index can serve is the entire subject of rung 4. If you have followed this lesson's workflow and still cannot get the planner to use a seemingly appropriate index, the answer is almost certainly there.
