# Lesson 3 — Inside the B-Tree

> **The shallow index that never gets lost**: The B+tree is the read-optimized default index in almost every relational database — a sorted, balanced, wide structure that turns billions of rows into a handful of page reads.

**Tier:** Novice  ·  **Lesson handle:** A hand-drawn B+tree (3–4 leaves) with a simulated leaf-split insert and a range scan narrated across the linked leaf level, plus two sentences explaining why composite indexes obey the leftmost-prefix rule.

---

## Intuition

Picture a library catalog from the era before search engines. A long room of wooden drawers, each labeled with the first letter or two of a surname. But before you get to the drawers themselves, there is a row of tall guide cards standing above the drawers — wider cards with bold printed labels: A–F on one, G–M on the next, N–Z on the last. To find anything, you glance at the guide cards first. One points you to the right section of drawers. Inside that section, you open the correct drawer and rifle through sorted index cards until you land on the one you want.

That is the B+tree. The guide cards standing above are the **internal nodes** — they hold no data themselves, only routing information that narrows your search. The drawers are the **leaf nodes** — they hold the actual sorted entries (a key plus a pointer back to the row). And here is the detail that makes range scans free: the drawers are physically linked to each other in sorted order, like a chain. Once you find the drawer holding "Smith, A.", you do not need to go back to the guide cards to find "Smith, B." through "Smith, Z." — you just flip forward through the linked chain of drawers. That chain is the feature that makes a B+tree the default choice for relational databases.

Keep this picture in your head throughout the lesson. Every structural property we discuss maps directly back to it.

---

## What's actually happening

### B-tree versus B+tree — the distinction that matters

The term "B-tree" is used loosely in conversation and documentation to mean both the general family (balanced sorted trees where each node is a page) and a specific historic variant. The variant that virtually every relational database actually implements is the **B+tree**. The distinction is narrow but important:

In a pure B-tree, both internal nodes and leaf nodes can hold keys paired with their data pointers. In a B+tree, **all keys and data pointers live exclusively in the leaves**. Internal nodes hold only copies of keys as routing guides — they tell the search engine which branch to follow, but they never directly point at a row. Every leaf node is linked to its immediate successor in sorted key order, forming a doubly-linked list at the bottom level.

Why does this matter? Because it makes range scans dramatically cheaper. If data were scattered across both internal and leaf nodes, a range scan would have to visit internal nodes to collect the entries it finds along the way, and traversal would be complicated. With data exclusively at the leaves and leaves linked in order, a range scan is simply: navigate down to the start key (using internal nodes as a guide), then walk right through the leaf chain collecting entries until you pass the end key. No backtracking, no revisiting internal nodes. Just a sequential walk through linked pages — which, especially on spinning disks, is close to sequential I/O.

For the rest of this lesson, "B-tree" means the B+tree variant unless otherwise noted.

### The shape: shallow and wide

A crucial property of the B-tree falls out of its page-based design. Each node is exactly one page. On most systems a page is somewhere between four and sixteen kilobytes. A key in an index entry might be eight bytes for a bigint, plus eight bytes for the row pointer. That means a single leaf page holds hundreds to thousands of entries. An internal node holds slightly less because it also stores child pointers, but still hundreds.

The number of child pointers an internal node can hold is called its **fanout**. If a node has fanout 200, then a tree of height 2 (one root, one level of internal nodes, one level of leaves) can hold 200 × 200 × (entries per leaf) entries — potentially tens of millions of rows. A height of 3 or 4 can index billions. In practice, most production B-trees are only 3 or 4 levels tall regardless of table size.

This shallowness is the whole point. A **lookup** on any key requires traversing from the root to the leaf — one page read per level. If the tree is four levels tall, a lookup costs four page reads. That is true whether your table has ten thousand rows or ten billion. The tree grows wider (more pages per level) rather than taller. A doubling of row count might add a handful of new leaf pages but rarely adds a level.

You can often check this empirically. Many engines expose an internal view or administrative function that shows index height and page count. A healthy B-tree on a large table showing a height of three or four is not a sign that something is wrong — it is the structure working as designed.

### The balanced invariant

"Balanced" has a precise meaning here: every leaf is at the same depth. The root is at depth zero, every leaf is at depth H (the tree height), and every path from root to leaf passes through exactly H internal nodes. No matter which key you look up, you always read exactly H+1 pages.

This invariant is not free — the tree actively maintains it through splits and occasional merges. But it means lookup cost is uniform and predictable. There is no worst-case key that requires traversing a lopsided branch. Every query pays the same page-read cost.

### Leaf-level range scans in detail

The linked leaf chain is what makes B-trees the default choice for relational workloads, which are full of range predicates (`WHERE created_at BETWEEN ... AND ...`, `WHERE last_name >= 'Smith'`, `ORDER BY id LIMIT 100 OFFSET 500`).

Here is the mechanics, step by step.

First, the engine traverses the tree from root to leaf to find the leaf containing the start key. This costs H page reads, the same as a point lookup.

Second, once on the correct leaf, the engine scans entries in sorted order within that page, collecting matching rows and fetching each full row from the table (unless the index covers all needed columns). When it reaches the end of the current leaf page, it follows the leaf's next-page pointer to the adjacent leaf and continues. This continues until the engine encounters a key past the range endpoint.

The key insight: the range scan portion — after the initial tree descent — is sequential. Adjacent leaf pages are linked and are usually (especially for a freshly built or recently vacuumed index) physically nearby on disk. Sequential reads are far cheaper than random reads, and the engine can issue read-ahead prefetches to overlap disk I/O with processing.

This is in sharp contrast to what you would pay for the same range query with no index: a **full scan** of every page in the table, reading rows that do not match and discarding them. For a wide range that returns a large fraction of rows, the full scan might actually win because of its raw sequential throughput. For a selective range, the B-tree wins decisively by jumping straight to the start and reading only the relevant stretch.

### Page splits — the cost on the write side

When you insert a new entry into the index, the engine finds the correct leaf page and inserts the key in sorted order. If that leaf has space, the operation is cheap. But if the leaf is full — which happens frequently in a busy table — the engine must **split** the leaf.

A page split works roughly like this: the full leaf is divided into two leaves, each receiving about half the entries. The middle key is promoted up to the parent internal node as a new routing key pointing to the new right-hand leaf. If the parent is also full, it too must be split, and the promotion cascades upward. In the extreme case, the root splits and a new root is created one level up, increasing tree height by one. This is the only way a B-tree grows taller.

Splits are the reason inserts into a B-tree index are more expensive than inserts into an unsorted heap. Every split involves writing at least two pages (the two new half-filled leaves) plus updating the parent, and possibly cascading upward. This write overhead grows with the number of indexes on a table — each index needs its own maintenance pass.

There is a pattern that causes especially severe split churn: **inserting keys in random order**. If your primary key is a random UUID, incoming inserts are scattered across the entire key space. Every insert is likely to land on a leaf that is near-full, triggering a split. The result is an index whose pages are perpetually half-full (a phenomenon sometimes called page fragmentation), wasting storage and causing more page reads per range scan because the data density per page is lower.

The opposite pattern — **monotonically increasing keys** — is much friendlier to B-trees. A bigint primary key generated by a sequence, or a timestamp, always inserts at the rightmost leaf. That leaf fills up and splits once before the next insert moves on to the new rightmost leaf. Pages are nearly full; fragmentation is minimal; splits happen once per page fill rather than on nearly every insert.

This difference is real and measurable. If your application can choose between a random UUID and a sequential identifier (or a time-ordered UUID variant), the B-tree behavior is a concrete reason to prefer the sequential one — at least for primary keys that double as the clustered index.

### Composite indexes from first principles

A composite (multi-column) index is just a B-tree whose key is a tuple of values. If you index `(last_name, first_name)`, the tree is sorted by `last_name` first, and within each `last_name` value it is sorted by `first_name`. The leaf entries look like `('Adams', 'Alice') → row_ptr`, `('Adams', 'Bob') → row_ptr`, `('Adams', 'Carol') → row_ptr`, ... `('Brown', 'Alice') → row_ptr`, and so on.

This sorted-tuple structure directly explains the **leftmost-prefix rule**, which is sometimes taught as a memorized rule but falls out naturally once you understand the structure.

Consider the index `(last_name, first_name)` and three queries:

**Query A:** `WHERE last_name = 'Smith'`
The engine can navigate the tree using `last_name` alone as the key prefix, land on the first leaf entry for 'Smith', and scan forward collecting all 'Smith' entries. This is a range scan on the leading column. Fully index-usable.

**Query B:** `WHERE last_name = 'Smith' AND first_name = 'Alice'`
The engine navigates using the full composite key `('Smith', 'Alice')`, arrives at exactly one (or a handful of) entries. Fully index-usable; most selective possible use.

**Query C:** `WHERE first_name = 'Alice'`
The engine cannot use this index. Why? Because the leaf entries are sorted by `last_name` first. 'Alice' entries are scattered throughout the entire leaf chain — one in the Adams section, one in the Brown section, one in the Smith section, and so on. There is no contiguous range of the sorted key space that equals `first_name = 'Alice'`. The only way to find all 'Alice' rows would be to scan every leaf page, which is the same cost as a full scan on the index — and the table itself might be cheaper.

The rule follows: **a composite index can serve a query only if the query constrains a leading (leftmost) prefix of the index's key columns.** You can skip trailing columns (the index still helps for the prefix you do constrain), but you cannot skip a leading column and expect sorted-key navigation on a later one.

```mermaid
flowchart TD
    A["Composite index on (col1, col2, col3)<br/>Which columns does the query constrain?"] --> B{"Is col1 constrained<br/>by equality or range?"}
    B -- No --> Z["Cannot navigate the tree.<br/>Full index scan or full table scan."]
    B -- "Equality" --> C{"Is col2 constrained<br/>by equality or range?"}
    B -- "Range only" --> Y["col1 range narrows the leaf scan.<br/>col2/col3 become filters, not access predicates."]
    C -- No --> X["col1 alone is the access predicate.<br/>Scan the contiguous col1 range."]
    C -- "Equality" --> D{"Is col3 constrained?"}
    C -- "Range only" --> W["col1 + col2 range is the access predicate.<br/>col3 becomes a filter."]
    D -- No --> V["col1 + col2 is the access predicate.<br/>Narrowest scan without col3."]
    D -- "Equality or range" --> U["Full prefix used as access predicate.<br/>Narrowest possible scan."]
```

*The leftmost-prefix rule as a walk down the composite key: navigation stops the moment a column is unconstrained or only range-bounded.*

There is a subtler corollary: **a range predicate on an early column prevents later columns from serving as access predicates** (though they can still serve as filter predicates if the index covers them). If you have `(last_name, first_name)` and query `WHERE last_name > 'M' AND first_name = 'Alice'`, the engine can use `last_name > 'M'` to find the starting leaf and begin scanning. But once it is in that range, `first_name` values are not globally sorted — each `last_name` value has its `first_name` values sorted internally, but across different `last_name` values the `first_name` order restarts. The engine cannot jump to only `first_name = 'Alice'` entries; it must scan all entries where `last_name > 'M'` and filter on `first_name` as it goes. `first_name` acts as a filter (applied per page) rather than an access predicate (used to navigate the tree).

This is why the order of columns in a composite index definition matters enormously. A good rule of thumb: put equality-predicate columns first, then range-predicate columns, then any remaining columns you want the index to cover for filtering or covering purposes.

### Why the B-tree is read-optimized

Everything about the B-tree design prioritizes read performance:

- A small number of page reads (equal to tree height) finds any key.
- Sorted leaves make range scans sequential after the initial descent.
- The balanced invariant means lookup cost is uniform, never degrading with data distribution.
- Each page packs many entries, so the working set for common access patterns fits in memory.

The cost is on writes: every insert, update (which deletes the old key and inserts a new one), and delete must maintain the sorted order, the balance invariant, and the linked leaf chain. Splits cascade. Random-key inserts cause fragmentation.

For workloads that are overwhelmingly read-heavy, or where writes arrive in monotonically increasing key order, the B-tree is nearly ideal. For workloads dominated by high-velocity writes scattered across the key space — a time-series ingest pipeline hitting dozens of tables simultaneously, for instance — the write amplification of B-tree maintenance becomes a real bottleneck. That is the exact problem that motivated an entirely different index family: the subject of Rung 4.

---

## The workflow (copy this)

Use this mental walkthrough whenever you are deciding whether an index will help a query.

**Step 1 — State the predicate clearly.**
Write out the exact WHERE clause and any ORDER BY or GROUP BY columns. Identify which columns are constrained with equality (`=`, `IN`) and which with ranges (`>`, `<`, `>=`, `<=`, `BETWEEN`, `LIKE 'prefix%'`).

**Step 2 — Draw or imagine the root-to-leaf path.**
Picture the tree. Ask: "Can I use this predicate to navigate from the root to a specific leaf, or to a contiguous range of leaves?" If yes, the index helps. If not (because the predicate targets a non-leading column), the index cannot be used as an access path.

**Step 3 — Check the leading prefix.**
For a composite index, list the columns in definition order. Walk left to right. Stop at the first column not constrained by an equality predicate. Columns up to that point can be used as access predicates. If a range predicate appears, columns to its right become filter-only.

**Step 4 — Estimate the leaf-level work.**
After the tree descent, how many leaf pages will the range scan touch? If the query returns a large fraction of the table, the full scan may be cheaper (less index overhead). If the query is highly selective — returning a small fraction of rows — the index pays off.

**Step 5 — Consider the write cost.**
For every index you add to a table, each INSERT, UPDATE, and DELETE must also maintain that index. A table with six indexes pays roughly six times the index-maintenance write cost of a table with one index. Index proliferation is a real performance hazard on write-heavy tables.

**Step 6 — Check key ordering.**
If you are designing a schema, ask whether the primary key (or any heavily inserted index) uses monotonically increasing values. If not, evaluate the split-churn trade-off.

---

## Produce the artifact

Draw or write out this B+tree by hand or in a text sketch. Then simulate the split and narrate the range scan as described. The narration should be in your own words, proving you can trace the mechanics rather than just recite them.

```
HAND-DRAWN B+TREE ARTIFACT

Tree: index on "employee_id" (integers 1–70, simplified)

Level 0 (Root / internal node):
  [ 20 | 40 ]
       |          |           |
      /          |            \
Level 1 (internal nodes):
  [10]         [30]         [55]
   /   \        /   \        /   \
  /     \      /     \      /     \
Level 2 (Leaf nodes, linked left-to-right):
[1–9] <-> [10–19] <-> [20–29] <-> [30–39] <-> [40–54] <-> [55–70]

Each leaf holds: key → row_ptr, sorted, plus a next-leaf pointer.

---

SIMULATED INSERT: insert key 25 into leaf [20–29] (assume it is now full)

Before split:
  Leaf [20–29]: [20, 21, 22, 23, 24, 25(new), 26, 27, 28, 29] — FULL

Split operation:
  Left leaf:  [20, 21, 22, 23, 24]
  Right leaf: [25, 26, 27, 28, 29]
  Middle key promoted to parent: 25

Parent internal node [30] must add the routing entry 25 → right leaf.
  If parent has room: [25 | 30]  (no cascade)
  If parent is also full: it splits too, promoting its middle key to root.

Chain updated:
  [1–9] <-> [10–19] <-> [20–24] <-> [25–29] <-> [30–39] <-> [40–54] <-> [55–70]

Page reads for this insert: 1 (find leaf) + 2 (write two new half-leaves)
  + 1 (update parent) = 4 writes minimum.

---

RANGE SCAN NARRATION: WHERE employee_id BETWEEN 22 AND 35

Step 1 — Descend to start key 22:
  Read root page: 22 < 40, go left branch.
  Read internal node [10]: 22 >= 20, go right child → leaf [20–24].
  Page reads so far: 2 (root + internal node).

Step 2 — Scan leaf [20–24]:
  Read leaf page [20–24]: collect keys 22, 23, 24. Key 24 < 35, not done.
  Fetch 3 row pointers into the table. Page reads: +1 leaf = 3 total.

Step 3 — Follow leaf pointer to [25–29]:
  Read leaf page [25–29]: collect 25, 26, 27, 28, 29. Key 29 < 35, not done.
  Page reads: +1 = 4 total.

Step 4 — Follow leaf pointer to [30–39]:
  Read leaf page [30–39]: collect 30, 31, 32, 33, 34, 35. Key 36 > 35, stop.
  Page reads: +1 = 5 total.

Total: 5 page reads to satisfy the range scan (2 descent + 3 leaf pages).
Without the index: would read every leaf page in the table.

---

LEFTMOST-PREFIX EXPLANATION (two sentences):

The composite index (department_id, hire_date) is sorted by department_id first,
so the engine can jump directly to a contiguous block of leaves for
"department_id = 5" and scan them in order — a precise, bounded range scan.
If a query omits department_id and filters only on hire_date, the matching rows
are scattered across every department's section of the leaf chain with no
contiguous range to navigate, so the index cannot serve as an access path.
```

---

## Pitfalls

**Pitfall 1: Assuming any composite-index column order works.**
A developer adds an index on `(country, city, postal_code)` and then writes a query filtering only on `postal_code`. The query plan shows a full scan — confusingly, the index exists but is not used. The tell: the query omits the leading columns. Because the leaf chain is sorted by `country` first, postal codes are scattered throughout — there is no contiguous range to navigate. Fix: redesign the index with the most-selective equality columns first, matching the actual query patterns. Alternatively, add a separate index on `postal_code` if that query is frequent.

**Pitfall 2: Expecting a leading-wildcard LIKE to use a B-tree.**
A query like `WHERE name LIKE '%son'` cannot use a B-tree index on `name`. The tell: the predicate does not constrain a prefix of the sorted key — "anything ending in 'son'" is distributed across the entire alphabet. The engine must scan every leaf. Fix: if suffix searches are needed frequently, consider a reverse-index technique (index the reversed string and query `LIKE 'nos%'`), a full-text index, or a dedicated text search extension. A prefix search like `LIKE 'John%'` does use a B-tree, because it constrains the sorted prefix.

**Pitfall 3: Random UUID primary keys causing split churn.**
A team uses `UUID()` as a primary key (clustered index). Insert throughput drops under load, and the index is measurably larger than expected for the row count. The tell: random UUIDs scatter inserts across the entire key space; nearly every insert hits a full page and triggers a split, leaving pages half-empty. Fix: switch to a time-ordered UUID variant (such as UUIDv7, which encodes a timestamp prefix), a bigint sequence, or any monotonically increasing key. The tradeoff is that a sequential key exposes insertion order, which may matter for some privacy requirements.

**Pitfall 4: Over-wide composite indexes inflating the tree.**
An index is defined on eight columns to serve a complex query. Index page count is unexpectedly high, and insert performance on the table has degraded noticeably. The tell: each entry in the leaf pages is large because it carries eight column values plus the row pointer. Fewer entries fit per page, reducing fanout at the leaf level and increasing tree height and page count. Fix: keep composite indexes to the minimum columns needed — leading equality columns, at most one trailing range column, and only additional trailing columns that enable an index-only scan. Audit regularly with the engine's index size statistics.

**Pitfall 5: Assuming index height grows linearly with row count.**
A developer worries that a billion-row table will have an unacceptably tall index and preemptively shards the data. The tell: an intuition that height ∝ rows, derived from thinking of the index as a list rather than a tree. Fix: remember that height grows logarithmically — specifically, as log base fanout of (row count). With fanout in the hundreds, going from a million to a billion rows might not add a single level. Check the actual index depth in your engine before making architectural decisions based on assumed height.

**Pitfall 6: Ignoring the write-maintenance cost of multiple indexes.**
A table accumulates indexes over time as developers add them to fix slow queries. Eventually, insert and update throughput degrades significantly. The tell: each new index adds a maintenance write path; a table with many indexes pays that cost on every DML statement. Fix: audit all indexes, identify which ones are actually used by live query plans (most engines expose index usage statistics), and drop unused or redundant ones. Treat index count as a resource, not a free good.

---

## Terms used

- **B-tree** — A balanced, sorted tree index structure with routing internal nodes and key-holding leaves. In common use the term covers the whole family; "B-tree" in most database documentation actually means the B+tree variant.

- **B+tree** — The specific B-tree variant where all keys and row pointers live exclusively in the leaves, and leaf pages are linked in sorted order to enable efficient range scans. The standard implementation in relational databases.

- **Internal node** — A page within the B-tree that holds only routing keys and child pointers. It directs a search to the correct branch but does not itself hold data pointers.

- **Leaf node** — A page at the bottom level of the B-tree that holds the actual sorted index entries (key + row pointer). All leaves are at the same depth and are linked in sorted key order.

- **Page split** — The operation triggered when an insert cannot fit in a full leaf page. The leaf is divided into two roughly equal halves, and the middle key is promoted to the parent internal node. Splits may cascade upward if parents are also full.

- **Balanced tree** — A tree in which every leaf is at the same depth, guaranteeing that every lookup costs the same number of page reads regardless of which key is sought.

- **Fanout** — The number of child pointers a single internal node holds. High fanout means each level of the tree covers many more children than a binary tree, keeping the tree shallow even for very large datasets.

- **Leftmost-prefix rule** — A composite index can serve a query only if the query constrains a leading (leftmost) prefix of the index's column list. Columns after the first unconstrained column cannot be used as access predicates.

- **Composite index** — An index defined on multiple columns. The B-tree sorts entries by the first column, then by the second column within equal first-column values, and so on. Column order in the definition determines which query shapes can use the index.

- **Range scan** — A query operation that uses an index to find a contiguous slice of the sorted key space — a starting point followed by a sequential walk through linked leaf pages until the range endpoint is passed.

- **Lookup** — Using the index tree to navigate from root to a specific leaf to fetch the row(s) matching a precise key value, costing one page read per tree level.

- **Index** — A separate, sorted data structure holding copied column values plus a pointer back to the full row, enabling lookups and range scans without reading every page of the table.

- **Full scan (sequential scan)** — Reading every page of a table (or every leaf of an index) to find matching rows; appropriate when a large fraction of rows match or when no suitable index exists.

- **Write amplification** — The extra write work imposed on every insert, update, and delete because each index on the table must also be updated to maintain its sorted order and balance invariant.

- **Sequential vs random I/O** — Reading physically adjacent pages (sequential, cheap, amenable to prefetch) versus reading scattered pages in unpredictable order (random, expensive). The linked leaf chain of a B+tree converts range scans from random to sequential I/O after the initial descent.

- **Covering index / index-only scan** — When an index contains all columns a query needs, the engine can answer from the index alone without following row pointers back to the table, saving additional page reads.

---

## Going deeper

**Read:**
Most relational engines expose internal index metadata. In PostgreSQL, the `pg_stat_user_indexes` view shows index scans, rows read, and rows fetched; `pgstattuple` (an extension) reports page-level fill factor and bloat. In MySQL/InnoDB, `SHOW INDEX FROM table_name` reports index cardinality. Look up the equivalent for your engine and inspect a production index you rely on. Note the number of levels, the page count, and whether the fill factor suggests fragmentation from random-key inserts.

**Practice:**
Take a table you own and sketch its most-used index as a tree on paper. For three real queries against that table, walk each query's predicate through the tree: does it navigate to a contiguous leaf range? Which columns are access predicates and which are filters? Would reordering the composite index columns help any of them?

**Bridge to Rung 4:**
The B-tree's fundamental bargain is: excellent read performance and range-scan capability in exchange for write overhead (splits, sorted maintenance, fragmentation on random keys). If you are designing a system where writes dominate — a metrics pipeline ingesting millions of events per second, a log-structured storage engine, a wide-column store — that bargain becomes untenable. Rung 4 introduces the **LSM-tree**, which flips the tradeoff entirely: it absorbs writes at memory speed by abandoning in-place sorted maintenance, at the cost of more complex reads and a background compaction process. Understanding why the B-tree's write path is expensive is the exact prerequisite for understanding why LSM was invented.
