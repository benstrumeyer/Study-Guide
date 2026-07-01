# Composite, Covering, and Partial Indexes

> **A composite index is a phone book sorted by last name, then first name — great for finding "Smith, J", but useless if all you know is that you want every John**: learn to shape indexes precisely to queries by ordering columns correctly, eliminating table fetches entirely with covering indexes, and indexing only the rows a query cares about with partial indexes.

**Tier:** Intermediate  ·  **Lesson handle:** A query with multiple predicates or an ORDER BY given a composite index with justified column order, then upgraded to a covering index that produces an index-only scan in the plan, plus two sentences on the write-side cost traded.

---

## Intuition

Picture a phone book from 1995. The whole thing is sorted by last name first, then first name within each last name. That ordering is extremely useful if you know both names — you flip to S, scan to Smith, then scan a short column of Smiths until you hit John. You've done two narrowing passes, and you land on the right entry fast.

Now suppose you only know the first name. You want every John in the book. The phone book is completely useless for this. You have to read every single page, because Johns are scattered everywhere — scattered between last names that start with A and last names that start with Z. The sort order only helps when you constrain from the left side of the sort key.

That is the entire intuition behind composite indexes. A composite index sorts rows by its first column, then by its second column within equal firsts, then by its third within equal first-and-seconds, and so on. The sort is nested. The leftmost-prefix rule falls directly out of this nesting: you can only skip pages in the index when you're constraining from the left end of the sort key. If your query skips the first column entirely, the index cannot help narrow the search — your "Johns without last names" problem.

A covering index extends this idea. Instead of finding the right entry in the index and then having to go look up the full record somewhere else, imagine the phone book also printed each person's address and phone number directly in the alphabetical listing. You never have to look anywhere else; the listing itself contains everything you need. That elimination of the second lookup — the trip to the actual table row — is what an index-only scan is. The index carries all the columns the query needs.

A partial index is a phone book that only printed residents who currently subscribe to phone service. People who unlisted themselves, people who moved away, people whose accounts are inactive — they simply don't appear. The book is thinner, cheaper to update, and faster to search, precisely because it only contains the rows that queries actually want. The precondition is that queries always want that subset; if a query needs to find inactive customers, this book cannot help.

All three of these — composite, covering, partial — are expressions of the same underlying principle: an index is a deliberate, maintained data structure built for specific read patterns, and every byte it grows wider or every extra row it covers is a cost paid on every write. The goal is to shape the index as precisely as possible to the queries that matter, and to do so consciously.

---

## What's actually happening

### How composite indexes are physically structured

When the database builds a composite index on `(col_a, col_b, col_c)`, it constructs a B-tree (or similar ordered structure) sorted by `col_a` as the primary sort key. Within any group of rows that share the same `col_a` value, those rows are then sorted by `col_b`. Within any group sharing the same `col_a` and `col_b`, rows are sorted by `col_c`.

This means the index pages look like this in practice: all `col_a = 'active'` entries are contiguous. Within that contiguous block, all `col_b = 'US'` entries are contiguous. The database can find "all rows where `col_a = 'active'` AND `col_b = 'US'` AND `col_c > '2024-01-01'`" by seeking once to the start of `col_a = 'active', col_b = 'US', col_c > '2024-01-01'` and scanning forward until `col_c` exceeds the range — one contiguous run of pages.

Now remove `col_a` from the query. The index cannot jump to a contiguous block of `col_b = 'US'` entries, because those entries are interleaved with every other value of `col_a`. The index structure has no shortcut to "all the US entries across every status." The planner will estimate that an index scan plus all the random page jumps is worse than just reading the table sequentially, and it will skip your index entirely.

### The leftmost-prefix rule in practice

The leftmost-prefix rule is not just "you must filter on the first column." It is more nuanced:

- **Equality on col_a only:** The index is useful. The planner seeks to the `col_a` value and scans that contiguous block.
- **Equality on col_a AND col_b:** Useful. The planner seeks even more precisely.
- **Equality on col_a, range on col_b:** Useful. After fixing `col_a`, the planner uses `col_b`'s range to find a start point and scans forward.
- **Equality on col_a, then col_c without constraining col_b:** Partially useful. The planner can use the index to find all matching `col_a` rows, but `col_c` values within each `col_a` block are not sorted because `col_b` is between them — so it cannot use `col_c` for range-narrowing. It may still use the index to handle `col_a`, then apply `col_c` as a filter over the fetched rows.
- **Only col_b or only col_c, no col_a:** Generally not useful for an index seek.

The rule says: the index can serve range operations only on the rightmost constrained column in the prefix. All columns to the left of the range column must be equality-constrained. Once a range predicate appears, columns to the right of it cannot narrow the index scan — they become post-scan filters.

### Column order: equality before range

This consequence is critical enough to state as a rule: **equality-filtered columns go before range-filtered or ORDER BY columns in the composite index.** The reason is that equality constraints fully fix a dimension in the sort space, collapsing it to a single value; the remaining columns can then be used for further range seeks. A range constraint leaves a dimension open — you're scanning a span of pages — so any columns after it in the index cannot be used to narrow the scan further, because they're not sorted relative to each other across the full range.

**Example: good vs bad column order**

Suppose you have a query:

```sql
SELECT id, created_at, amount
FROM orders
WHERE status = 'pending'
  AND region = 'US'
  AND created_at > '2024-01-01'
ORDER BY created_at;
```

The predicates are: `status` equality, `region` equality, `created_at` range. The ORDER BY is also on `created_at`.

**Good index:** `(status, region, created_at)`

With this order, the planner can seek directly to the `status = 'pending', region = 'US'` block, then scan forward from `created_at > '2024-01-01'`. Because `created_at` is the rightmost column and is already sorted within the `status, region` prefix, the rows come out in order — no sort step needed.

**Bad index:** `(created_at, status, region)`

With this order, the planner cannot use `status` and `region` to narrow the initial seek, because `created_at` is a range. It must start at `created_at > '2024-01-01'` and scan forward, then filter each row for `status = 'pending'` and `region = 'US'` — touching far more index pages. It is functionally similar to scanning a broad time range and filtering in memory.

**Also bad:** `(status, created_at, region)`

With this order, `status` equality collapses the first dimension correctly. But `created_at` is a range, and `region` falls after it. The planner can use `status` and `created_at` together (good), but `region` cannot narrow the scan further — it becomes a post-scan filter.

The rule of thumb: sort your index column list by (equality columns in any order among themselves), then (the range or ORDER BY column).

### When the ORDER BY is the same column as the range predicate

When your range predicate and ORDER BY are on the same column — as in the example above — putting that column last in the index solves two problems simultaneously: it narrows the scan and eliminates a sort. This is one of the more satisfying optimizations to find, because the plan drop from "sort step on N rows" to "no sort step" can be dramatic on large result sets.

### Covering indexes: eliminating the table fetch

Every non-covering index scan requires a second operation: after finding the matching row pointers in the index, the database must follow each pointer back to the actual table page (the heap, in most engines' terminology) to fetch the columns the query needs. This is called a "heap fetch" or "table lookup" or similar names depending on the engine. On a selective query against a large table, this is often fine — you're fetching a handful of rows, so the handful of random page reads is acceptable.

But when a query fetches more rows — say, hundreds or thousands — those table lookups become a steady stream of random I/O. Random I/O is expensive. Each lookup might be to a different table page, and none of those pages are likely cached. You end up with a large number of small, scattered reads.

A covering index solves this by adding all the columns the query reads into the index itself. The index entry now contains not just the sort key and the row pointer, but also every column in the SELECT list. The planner sees this and generates an index-only scan — it reads the index, finds the entry, and returns the data directly from the index entry without touching the table at all.

Most engines have a mechanism for adding extra columns to an index without making them part of the sort key — often called INCLUDE columns (as in `CREATE INDEX ... INCLUDE (col_d, col_e)`). This keeps the sort key clean (only the columns needed for ordering and seeking) while storing extra data in the leaf pages of the index.

The cost of a covering index is straightforward: the index is wider. Each leaf page holds fewer entries because each entry is larger. The index takes more disk space and more memory to cache. Every write that touches any of the included columns must update the index. On tables with very high write rates, this cost can outweigh the read benefit, and the covering index should be declined.

**How to confirm an index-only scan in the plan**

When you run EXPLAIN or EXPLAIN ANALYZE, look for a plan node labeled "Index Only Scan" (PostgreSQL), "Covering Index Scan" (some MySQL contexts), or the engine's equivalent. The critical marker is that there is no subsequent table-fetch step beneath it in the plan tree. If you see an index scan followed by a heap fetch or table access step, the index is not yet covering.

### Partial (filtered) indexes: indexing only the rows you care about

A partial index adds a WHERE clause to the index definition:

```sql
CREATE INDEX idx_orders_pending ON orders (created_at)
WHERE status = 'pending';
```

This index only contains rows where `status = 'pending'`. If 95% of your orders are in a terminal state (`completed`, `cancelled`, `refunded`) and only 5% are pending, this index is roughly 20 times smaller than a full index on `created_at`. It takes less space on disk, fits more easily in memory, and is cheaper to maintain on writes — writes to non-pending rows do not touch this index at all.

The catch is that the query must have a predicate that matches the index's WHERE clause, and the planner must be able to prove this. A query like:

```sql
SELECT * FROM orders WHERE status = 'pending' AND created_at > '2024-06-01';
```

...can use the partial index because the planner knows every row in the index satisfies `status = 'pending'`, so it does not need to re-check that predicate — it just uses `created_at` to find rows. A query that does not filter on `status = 'pending'`, or that uses a parameterized status value the planner cannot prove equals `'pending'` at planning time, cannot use this index.

Partial indexes are especially valuable for:
- **Active vs archived rows:** Queries that almost always want the active subset.
- **Null exclusion:** Queries that always filter out NULLs (`WHERE col IS NOT NULL`).
- **Rare high-value rows:** A "priority" flag that marks a small percentage of rows that need fast lookup.

The partial index is a bet: you are betting that the query pattern is stable, that queries will almost always want this specific subset, and that the overhead of maintaining a second index for the less-common case is worth the savings on the common case.

### The unifying frame: every index is a read-vs-write tradeoff

All three of these tools sit on the same spectrum. A single-column index trades some write overhead for faster reads on one predicate. A composite index trades more write overhead for faster reads on combinations of predicates and for potentially eliminating a sort. A covering index trades still more write overhead (and more space) for eliminating the table fetch entirely. A partial index takes a different axis — it trades applicability (it only works for one query shape) for being cheaper to maintain than a full index.

Every time you build one of these, you are making a bet: "this read pattern is common enough and important enough that it is worth paying this write cost permanently, for every write to this table, for as long as this index exists." If the query runs rarely or the table is hammered by writes, the bet is probably wrong.

The discipline here is to predict the plan change before you build the index, then confirm after. If EXPLAIN shows an index-only scan before you build the covering index, something is wrong with your reasoning — either the index does not exist yet (correct, you're predicting), or the plan is not using it (something is blocking it). Build it, run EXPLAIN again, and verify. If the plan does not change to an index-only scan, the index is not covering or the planner has a reason to avoid it.

### When not to build any of these

There are real situations where none of this is the right answer:

- **Write-heavy tables:** A table that receives tens of thousands of inserts per second feels every extra index. The write throughput cost of maintaining an additional composite or covering index can be severe enough to degrade the overall system even if individual reads improve.
- **Rarely-run queries:** A complex composite index maintained for a query that runs once a night during a low-traffic window is probably not worth it. A nightly job can often afford a slightly slower plan.
- **Very small tables:** If the table has a few thousand rows, a sequential scan is likely fast enough that the index provides no measurable benefit. The planner may skip your index anyway.
- **Queries with high selectivity mismatch:** If the composite index covers predicates, but the result set is still a large fraction of the table (say, 30%+ of rows), the planner may correctly prefer a sequential scan. Indexes are most valuable when they eliminate the vast majority of rows quickly.

---

## The workflow (copy this)

1. **Identify the filter shape of the query.** List every predicate in WHERE and JOIN ON clauses and every column in ORDER BY. Classify each as equality, range, or sort.

2. **Order the columns for the composite index.** Equality columns go first (in any order among themselves, though higher-selectivity columns tend to help more when there are many). The range or ORDER BY column goes last among the constrained columns.

3. **Draft the composite index and predict the plan.** Write `EXPLAIN` (not ANALYZE yet — you are predicting) and check whether the planner would use it. Sometimes running EXPLAIN on the query before the index exists shows you what the planner is currently doing; that is your baseline.

4. **Ask: does the query read columns not in the index?** List all columns in the SELECT list. If any are not in the composite key, consider adding them as INCLUDE columns (or equivalent). This is your covering index candidate.

5. **Ask: does the query always want a specific subset of rows?** If a predicate appears in every query against this table and filters to a small percentage of rows, a partial index may be more efficient than a full index. Consider the partial index before the full covering index if both seem applicable.

6. **Build the index.** On a production system, use a non-blocking index build method (engine-dependent). On a development database, create it directly.

7. **Run EXPLAIN ANALYZE on the actual query.** Look for the index scan node. Confirm it is an "index-only scan" (for covering) or an index scan with no subsequent table-fetch step (for composite without covering).

8. **Check estimated rows vs actual rows on the scan node.** If these diverge badly, your new index may not be the real problem — the planner's row estimate is off, and statistics may need refreshing (that is rung 7 territory). Note it and move on.

9. **Record the write-side cost accepted.** Write two sentences: what the index contains, and what it costs on every write to the table. This is your tradeoff documentation.

10. **Confirm the query meets its target latency.** Compare to the baseline from step 3. If it does, you are done. If not, consider whether the real bottleneck is elsewhere before adding more indexes.

---

## Produce the artifact

Use this template to document the index decision for any query. Fill it in before building the index, then confirm afterward.

```
## Index Decision: <short query description>

### Query shape
- Table: <table_name>
- Equality predicates: <col = val, col = val, ...>
- Range predicates: <col > val, col BETWEEN ...>
- ORDER BY: <col>
- SELECT list (columns read): <col_a, col_b, col_c, ...>

### Composite index design
- Proposed index: (<equality_col_1>, <equality_col_2>, ..., <range_or_sort_col>)
- Column order justification: <one sentence explaining why this order>

### Covering decision
- Columns missing from the index key: <col_x, col_y, ...>
- Add as INCLUDE? <yes/no and why>
- If yes: (<key_cols>) INCLUDE (<extra_cols>)

### Partial index decision
- Is there a stable subset predicate? <yes: status='active' / no>
- If yes, proposed partial index condition: WHERE <predicate>
- Estimated % of rows indexed: <~N%>

### Plan prediction
- Before index: <sequential scan / index scan on old index>
- After index: <index-only scan / index scan without heap fetch>

### Write-side cost accepted
<Two sentences: what write operations now touch this index, and how much additional work this adds per write.>

### Confirmation (fill in after building)
- Plan node after building: <paste the plan node>
- Index-only scan achieved? <yes/no>
- Observed latency change: <before ms → after ms>
```

---

## Pitfalls

**Pitfall 1: Range column before equality column**
The tell: your composite index on `(created_at, status, region)` shows up in the plan as an index scan, but the query is still scanning a large range and filtering in memory. The EXPLAIN node shows a wide estimated row count entering the scan and few rows exiting the filter step.
Fix: Reorder the index so all equality predicates come first: `(status, region, created_at)`. The range column must be last for the index to narrow to a contiguous block.

**Pitfall 2: Too many INCLUDE columns bloating the index**
The tell: the index is used, but write latency on the table has climbed noticeably. Running a size check on the index reveals it is nearly as large as the table itself. You added ten columns to INCLUDE to cover several different queries.
Fix: Build separate, narrower covering indexes for distinct query shapes rather than one fat index. Or accept a slightly wider index only for the highest-traffic query, and let lower-traffic queries do a table fetch.

**Pitfall 3: Building a composite index that a simpler index already covers**
The tell: you build `(user_id, status, created_at)` and later discover there is already an index on `(user_id)` plus a separate index on `(user_id, status)`. The new composite makes the old ones redundant, but the old ones are still maintained.
Fix: After building a composite that makes an older index redundant, drop the older one. Unused indexes are pure write-side cost with no read benefit.

**Pitfall 4: Partial index whose predicate does not match the query**
The tell: you create an index `WHERE status = 'pending'`, but queries pass status as a query parameter (`WHERE status = $1`). The planner cannot prove at planning time that `$1 = 'pending'`, so it declines to use the partial index. The plan shows a sequential scan or falls back to a different index.
Fix: Either use a literal value in the query (if the query always means exactly 'pending'), or accept that a partial index is not the right tool here and use a full index with good selectivity instead. Some engines can infer the parameter value if the query is run with the literal and a hint, but this is engine-specific behavior worth verifying.

**Pitfall 5: Covering index on a write-heavy table**
The tell: you add a covering index with several INCLUDE columns to speed up a reporting query. Read latency drops. But write throughput on the table drops by a noticeable percentage, and the issue shows up in your slow-query log as a cascade of slower INSERT and UPDATE statements.
Fix: Measure the write-side impact before committing. If the table receives significant write traffic, consider whether the reporting query can instead use a materialized view or a rollup table refreshed periodically, rather than a live covering index that every write must maintain.

**Pitfall 6: Assuming the plan will use the index without verifying**
The tell: you build what you believe is a well-designed composite index, announce it is done, and close the ticket. Later you discover the query is still slow, and running EXPLAIN shows the planner is doing a sequential scan. The index is unused.
Fix: Always run EXPLAIN ANALYZE on the exact query after building the index. The planner may have a reason to avoid it — stale statistics making the selectivity estimate wrong, a parameter binding preventing partial index use, a data type mismatch between the column and the literal, or the planner simply estimating that a seq scan is cheaper. Confirm the plan change; do not assume it.

---

## Terms used

- **Composite (multi-column) index** — An index sorted by its first column, then the second within equal firsts, and so on. Useful when queries constrain a prefix of its columns.

- **Leftmost-prefix rule** — A composite index can serve a query only when the query constrains a leading prefix of its columns; columns after the first unfiltered column cannot be used for range-narrowing.

- **Covering index** — An index that includes every column a query reads, enabling an index-only scan where the table is not accessed at all.

- **Index-only scan** — A plan operation that answers a query entirely from a covering index without fetching from the table; indicated by an "Index Only Scan" (or equivalent) node in the plan with no subsequent heap fetch.

- **Partial (filtered) index** — An index built over only the rows matching a condition (e.g., `WHERE status = 'active'`), keeping it smaller and cheaper to maintain than a full index.

- **Write-side cost (index maintenance)** — The work of updating every index on each insert, update, or delete touching its columns; every index added to a table increases this cost permanently.

- **Index scan** — A plan operation that uses an index to jump to matching rows instead of scanning the whole table; requires a subsequent table fetch unless the index is covering.

- **Sequential scan (full table scan)** — A plan operation that reads every page of a table; sometimes faster than an index scan when a large fraction of rows match or when the table is small.

- **Selectivity** — The fraction of rows a predicate keeps; high selectivity (few rows pass the filter) favors an index.

- **EXPLAIN** — A command that shows the query plan the database intends to use, with the planner's pre-run estimates.

- **EXPLAIN ANALYZE** — A command that runs the query and reports the actual plan with real row counts and timings; engine equivalents vary in exact syntax.

- **Estimated rows vs actual rows** — The planner's predicted row count for a plan node versus the count actually produced; a large gap signals a bad model and may cause a wrong plan choice.

- **Sargable** — Describes a predicate that can be turned into an index range scan; non-sargable predicates (functions wrapping the column, type mismatches, leading wildcards) prevent index use.

- **Baseline** — A recorded measurement of a query's performance before any change, used to judge whether an optimization actually helped.

- **Cardinality** — The estimated number of rows flowing out of a plan node; used by the planner to compare plan alternatives.

---

## Going deeper

**Read:**
- Review your engine's documentation on index types — most engines distinguish between the sort-key columns and any extra INCLUDE (or "covering") columns. Understanding which writes update which parts of the index structure informs the write-cost analysis.
- Look for documentation on partial/filtered index support in your specific engine. Not all engines support partial indexes, and the syntax for the WHERE clause may have restrictions (no subqueries, no volatile functions).

**Practice:**
- Take a query with three or more predicates in the WHERE clause and try at least two different column orderings. Run EXPLAIN ANALYZE on both. Observe how the estimated and actual row counts on the scan node change with column order. See if one ordering eliminates a sort step.
- Build a covering index for a query you have already optimized with a composite index. Run EXPLAIN ANALYZE and confirm the plan transitions from "Index Scan" (with a subsequent heap fetch) to "Index Only Scan." Document the index size before and after adding INCLUDE columns.
- Find a table with a high-cardinality status or state column where queries almost always filter on one value. Build a partial index for that value and confirm the plan uses it when the predicate is a literal, then test with a query parameter and observe whether the planner still picks it up.

**Bridge to rung 6 — Joins and the N+1 Trap:**
The indexes you build in this lesson do not just affect single-table lookups — they directly determine which join strategy the query planner can choose. A composite index on a join column enables a nested loop join to look up inner rows without scanning; a missing index on the join column forces the planner toward a hash or merge join instead, which may or may not be more efficient depending on data size. When you reach rung 6, you will see how the planner weighs nested loop versus hash versus merge, and you will recognize immediately that "does the inner table have an index on the join column?" is the first question to ask. Everything you have practiced here about predicting and confirming plan changes applies directly to join plan analysis.
