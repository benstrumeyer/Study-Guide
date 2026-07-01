# What an Index Actually Is

> **The sorted side copy**: an index is a separate, maintained data structure holding copies of some columns plus a pointer back — it buys read speed at the cost of write work on every change.

**Tier:** Beginner  ·  **Lesson handle:** For a sample table with two indexes, a written verdict for five queries on whether each can use an index (and which), justified from the sorted-copy-plus-pointer definition, flagging which writes pay the maintenance tax.

---

## Intuition

Open any thick textbook to its index — not the table of contents, but the back-of-book index where terms appear in alphabetical order next to page numbers. "Dijkstra, E.W. ... 417, 502." "Disk I/O ... 88–91, 204." That index has four properties worth noticing.

First, it is sorted. Every entry is in alphabetical order, so you can binary-search it in seconds. You don't read from "A" to "D" linearly; you open to the middle, decide you need to go left or right, and converge on your target in a handful of jumps.

Second, it is a copy. The index doesn't contain Dijkstra's full biography or the complete text about disk I/O. It holds just enough — the term and the page number — to direct you to the real content in the body of the book.

Third, it is separate. The index lives in its own section. The body of the book is untouched; the index is a parallel structure layered on top.

Fourth, and this is the part people forget: somebody had to build it, and somebody has to keep it current. The indexer read the whole book, decided which terms mattered, and wrote them down in sorted order. Every time a new edition comes out, the index must be rebuilt. If you insert a new chapter, every page number that follows shifts, and every index entry pointing past that chapter must be updated. The index is not free. It was cheap when you used it to find "Dijkstra," but someone paid for it in labor, and they pay again every time the book changes.

A database index is this same idea, materialized in storage. It is a sorted copy of one or more columns, each entry pointing back to the full row. When you query on an indexed column, the database jumps to the right entry in the index rather than reading every page in the table. That is the entire benefit. The cost is that every insert, update, or delete that touches those columns must also update the index. One write to the table becomes two or more writes when indexes are present.

Hold that mental picture — the back-of-book index, sorted, separate, pointing back, maintained at update-time — and every rule in this lesson will follow logically.

---

## What's Actually Happening

### The physical definition

A database index is a separate data structure stored alongside the table. At its core, it contains two things per entry:

1. A copy of the indexed column value (or values, for multi-column indexes).
2. A pointer — sometimes called a row id, a tuple id, or a primary key value — that identifies where the full row lives in the table.

The entries are sorted by the indexed column(s). That sorting is the entire source of the index's power. A sorted list of ten million values can be searched in roughly twenty-three comparisons (log₂ of ten million). A randomly ordered pile of ten million values requires, on average, five million comparisons.

When you run:

```sql
SELECT * FROM users WHERE email = 'alice@example.com';
```

Without an index on `email`, the database reads every page of the `users` table looking for rows where `email` matches. This is a full scan. If the table has ten million rows spread across a hundred thousand pages, the database does a hundred thousand page reads.

With an index on `email`, the database walks the sorted index structure, finds the entry for `'alice@example.com'`, reads the pointer, and fetches the one (or handful of) pages containing Alice's row. The rest of the table is never touched.

### Equality and range lookups: why sorted wins

For an equality predicate (`email = 'alice@example.com'`), a sorted structure lets you binary-search to the exact match.

For a range predicate (`created_at BETWEEN '2025-01-01' AND '2025-03-31'`), sorted order matters even more. All rows in that date range are physically adjacent in the index. The database finds the left boundary, then reads forward until it passes the right boundary. Without an index, it must check every single row because the dates could be scattered in any order throughout the table.

This is the core principle: **sorted order turns range queries from full scans into targeted reads**.

### The write cost: this is not optional

Here is the part that is easy to forget and expensive to ignore.

Every index you add to a table imposes maintenance work on every write:

- **INSERT**: the new row must be added to every index on the table. If you have five indexes, your one insert becomes six writes (one to the table, five to indexes).
- **UPDATE**: if the updated column is indexed, the old index entry must be removed and a new one inserted. A single row update touching two indexed columns becomes one table write plus two index deletions and two index insertions — five logical write operations.
- **DELETE**: the row must be removed from every index. Five indexes, five additional deletions.

This is called **write amplification**. You asked for one write; the storage engine performed several. This is not a flaw — it is the deliberate tradeoff. You pre-pay in write cost so reads can be cheap later.

The implication is stark: **an index that is never consulted by any query is pure overhead**. It slows every insert, every update, every delete, consumes storage space, and returns nothing. Unused indexes are a common source of mysterious write slowdowns in production tables. Adding indexes indiscriminately is one of the most frequent beginner mistakes in database work.

### Clustered vs secondary indexes

Not all indexes are equal. There is a fundamental split worth understanding before you go further.

**The clustered (primary) index** is special. It doesn't just hold a copy of column values with pointers — it *is* the table. The rows themselves are stored in the leaf level of the clustered index, sorted by the primary key. There is exactly one clustered index per table (because the rows can only be physically sorted one way). When you look up a row by primary key, you find the full row data directly in the index leaves; there is no "follow the pointer to the table" step because the leaves are the table.

In most relational databases, the primary key is the clustered index unless you specify otherwise. When you define `id SERIAL PRIMARY KEY`, the rows are physically laid out on disk in `id` order, and the primary key index holds the actual row data at its leaves.

**A secondary index** is everything else. A secondary index on `email` holds a sorted copy of email values, and each entry contains a pointer back to the clustered index (usually the primary key value, or sometimes a physical row address depending on the engine). When the database follows a secondary index entry, it first jumps to the right place in the secondary index, then follows the pointer to the clustered index to fetch the full row. That second fetch is an additional read.

This two-step nature of secondary indexes has a consequence that becomes important when you're fetching many rows. For a single row, one extra page read is negligible. For ten thousand rows, following ten thousand separate pointers into the clustered index means up to ten thousand page reads — each potentially on a different page. At sufficient volume, the database may decide a full scan is actually cheaper than following that many pointers.

Visualizing it:

```
Secondary index (sorted by email)
  'alice@...'  ->  pk=1001
  'bob@...'    ->  pk=3847
  'carol@...'  ->  pk=205
  ...

Clustered index / table (sorted by pk)
  pk=205   -> { id:205, email:'carol@...', name:'Carol', ... }
  ...
  pk=1001  -> { id:1001, email:'alice@...', name:'Alice', ... }
  ...
  pk=3847  -> { id:3847, email:'bob@...', name:'Bob', ... }
```

Notice: in the clustered index, rows are in pk order. Alice's pk=1001, Bob's pk=3847, Carol's pk=205. They are not in email order. So after sorting by email in the secondary index, the pointer-follows scatter across many different pages of the clustered index.

### Why `LIKE 'foo%'` can use an index but `LIKE '%foo'` cannot

This is one of the most practical consequences of the "sorted structure" definition, and it surprises people the first time they encounter it.

Consider a `LIKE 'alice%'` predicate (find all values that start with "alice"). In a sorted list of email addresses, all entries starting with "alice" are adjacent. `'alice@example.com'`, `'alice@gmail.com'`, `'alice@work.org'` — in alphabetical order, they cluster together. The database can find the first entry starting with "alice" and read forward until it passes the "alice" prefix. This is exactly a range scan. The sorted order makes it cheap.

Now consider `LIKE '%alice'` (find all values that end with "alice"). In a sorted list, there is no useful structure for this predicate. `'carol.alice'` might be near the "c" section, `'james.alice'` near "j", `'mary.alice'` near "m". These entries are scattered randomly throughout the sorted order because the sorting was done on the beginning of the value, not the end. There is no starting point to jump to, no range to scan. The database must examine every entry.

A sorted structure can only accelerate a lookup when you constrain the leading part of what was sorted. If your predicate applies to the middle or end of the value, the sort order gives you nothing.

This principle extends to multi-column (composite) indexes, which will be covered in detail in rung 3. For now, know that a composite index on `(last_name, first_name)` can efficiently serve a query filtering on `last_name = 'Smith'` or on both `last_name = 'Smith' AND first_name = 'Alice'` — both use a prefix of the sort order. A query filtering only on `first_name = 'Alice'` cannot use that index efficiently, for the same reason `LIKE '%alice'` can't: it constrains something in the middle of the sorted order, not the leading edge.

### Covering indexes: when no pointer-follow is needed

There is an optimization worth previewing even at this early stage.

Recall that a secondary index entry contains (a) a copy of the indexed column(s) and (b) a pointer back to the full row. The pointer-follow step is only necessary if the query needs columns that aren't stored in the index. If the index contains every column the query needs, the database can answer the query entirely from the index and never touch the main table. This is called an **index-only scan** or **covering index** read.

Example: if you have an index on `(email, name)` and you run:

```sql
SELECT name FROM users WHERE email = 'alice@example.com';
```

The index holds both `email` (the search key) and `name` (the requested column). The full row in the clustered index is never needed. One index lookup, no table access.

Covering indexes are powerful for read-heavy workloads. But they come at extra write cost — those extra stored columns must be maintained on every write too.

### Selectivity: when an index might not be worth following

Here is a concept to file away for rungs 5 and 6, mentioned briefly so it doesn't surprise you.

**Selectivity** is the fraction of rows a predicate is estimated to keep. A highly selective predicate keeps very few rows (most are filtered out). A low-selectivity predicate keeps most rows.

An index on a column with very few distinct values — a boolean `is_active`, a status column with three possible values, or a `country` column in a single-country app — may not help much. If half the table has `is_active = TRUE`, following the index to retrieve half the table's rows means following pointers to roughly half the pages. At that point, the database might decide a full scan that reads the pages once in sequential order is cheaper than following that many scattered pointers.

The query planner makes this decision automatically. The point to absorb now: **more indexes is not always better reads**. Selectivity determines whether an index is actually useful for a given query.

---

## The Workflow (copy this)

When you want to determine whether a query can use an existing index, follow these five steps every time.

**Step 1: List the table's indexes.**  
Write down every index: what columns it covers, in what order, and whether it is the clustered (primary) index or a secondary index.

**Step 2: Identify the query's predicates.**  
What does the WHERE clause constrain? What columns are involved? Is it an equality predicate, a range predicate, or a pattern match?

**Step 3: Ask the sorted-prefix question.**  
For each index, ask: does the query's predicate constrain a leading prefix of this index's sort key? Equality on the first column counts. A range on the first column counts. Equality on the first column plus range on the second column counts. A predicate only on the second column of a two-column index does not count. A `LIKE '%suffix'` does not count. A `LIKE 'prefix%'` counts.

**Step 4: Check if the index covers the query.**  
If the index passes step 3, check whether every column the query returns or filters on is present in the index. If yes, the engine can do an index-only scan. If no, it must follow the pointer to the main row — which is still fine for small result sets, but adds a step.

**Step 5: Flag the write tax.**  
For every index on the table, mark it as paying the write maintenance cost on every insert, update, or delete that touches its columns. An index that never contributes to any query in steps 3-4 is pure overhead.

---

## Produce the Artifact

Use the following template. Fill it in for your sample table, then keep it as a reference card for the rung 2 handle.

```
TABLE: <table_name>
COLUMNS: <list all columns>

INDEXES:
  Index A: <type: clustered/secondary> on (<col1>, <col2>, ...)
  Index B: <type: clustered/secondary> on (<col1>, ...)

WRITE TAX MATRIX:
  Operation              | Index A  | Index B
  -----------------------+----------+---------
  INSERT                 | YES      | YES
  UPDATE <col1>          | YES      | (if col1 is in Index B)
  UPDATE <col2>          | (if ...)  | ...
  DELETE                 | YES      | YES

QUERY USABILITY TABLE:
  #  | Query (abbreviated)              | Uses Index A? | Uses Index B? | Why
  ---+----------------------------------+---------------+---------------+-----------------------------
  1  | WHERE col1 = 'x'                 |               |               |
  2  | WHERE col1 LIKE 'x%'             |               |               |
  3  | WHERE col1 LIKE '%x'             |               |               |
  4  | WHERE col2 = 'y'                 |               |               |
  5  | WHERE col1 = 'x' AND col2 = 'y'  |               |               |

VERDICT COLUMN FORMAT:
  YES (index-only)   — predicate matches leading prefix; all needed columns in index
  YES (with lookup)  — predicate matches leading prefix; needs pointer-follow for extra cols
  NO                 — predicate doesn't match leading prefix, or no useful index exists
```

### Worked example

Here is a fully filled-in example to calibrate against.

```
TABLE: orders
COLUMNS: id, customer_id, status, created_at, total_cents

INDEXES:
  Index A: CLUSTERED (primary) on (id)
  Index B: SECONDARY on (customer_id, created_at)

WRITE TAX MATRIX:
  Operation                    | Index A  | Index B
  -----------------------------+----------+---------
  INSERT                       | YES      | YES
  UPDATE id (rare/impossible)  | YES      | NO
  UPDATE customer_id           | NO       | YES
  UPDATE created_at            | NO       | YES
  UPDATE status                | NO       | NO
  UPDATE total_cents            | NO       | NO
  DELETE                       | YES      | YES

QUERY USABILITY TABLE:
  #  | Query (abbreviated)                              | Index A       | Index B           | Why
  ---+--------------------------------------------------+---------------+-------------------+---------------------------------------------
  1  | WHERE id = 1001                                  | YES (clustered)| NO               | id is the clustered key; direct row fetch.
     |                                                  |               |                   | Index B's leading col is customer_id, not id.
  ---+--------------------------------------------------+---------------+-------------------+---------------------------------------------
  2  | WHERE customer_id = 42                           | NO            | YES (with lookup) | customer_id is leading col of Index B;
     |                                                  |               |                   | sorts all rows for customer 42 together.
     |                                                  |               |                   | Needs pointer-follow for status, total_cents.
  ---+--------------------------------------------------+---------------+-------------------+---------------------------------------------
  3  | WHERE customer_id = 42                           | NO            | YES (with lookup) | Leading prefix (customer_id) used + range on
     |   AND created_at > '2025-01-01'                  |               |                   | second col. Both columns constrained in
     |                                                  |               |                   | prefix order — classic two-column range use.
  ---+--------------------------------------------------+---------------+-------------------+---------------------------------------------
  4  | WHERE created_at > '2025-01-01'                  | NO            | NO                | created_at is second col of Index B;
     |                                                  |               |                   | no constraint on leading col (customer_id).
     |                                                  |               |                   | Sort order gives nothing for this predicate.
  ---+--------------------------------------------------+---------------+-------------------+---------------------------------------------
  5  | WHERE status = 'pending'                         | NO            | NO                | status is in neither index. Full scan.

OBSERVATIONS:
  - Index B is maintained on every insert and delete, and on updates to customer_id or created_at.
  - Updates to status or total_cents pay NO index write tax (those columns aren't indexed).
  - Query 4 is a trap: people expect the created_at column to help because it's "in an index."
    It does not help here — it is the second column, and the leading column is unconstrained.
```

Produce this table for your own sample table before moving to rung 3.

---

## Pitfalls

**Pitfall 1: Indexing every column "just in case"**

The tell: a new table appears with eight columns and eight individual indexes, or a developer adds an index for every column mentioned in any WHERE clause across the application.

Fix: every index is a maintenance contract. Before adding one, name the specific query it serves, estimate how often that query runs, and estimate how write-heavy the table is. A table with a hundred writes per second and a rarely-run read query is often better without an index on that predicate. Add indexes for high-frequency, high-value reads. Prune indexes that serve no query.

**Pitfall 2: Assuming more indexes always means faster reads**

The tell: a developer reports "I added an index but the query is still slow," and on inspection the table has twelve indexes but the query doesn't match the leading prefix of any of them.

Fix: go back to the sorted-prefix question in the workflow. An index only helps when the query's predicate constrains the leading part of the sort key. Twelve irrelevant indexes help zero reads and slow every write.

**Pitfall 3: Forgetting that indexes slow writes**

The tell: write latency is high, inserts are slow, but the immediate reaction is to look at the write query itself. Nobody looks at the index list.

Fix: when investigating write performance, always check `SHOW INDEXES` (MySQL) or `\d tablename` (PostgreSQL) to see how many indexes exist. A write-heavy table with many indexes is often the source. Identify and drop indexes that serve no read workload.

**Pitfall 4: Leading wildcards in LIKE**

The tell: a query `WHERE description LIKE '%keyword%'` or `WHERE email LIKE '%@gmail.com'` is running slowly, and an index exists on the column, but it's not being used.

Fix: a leading wildcard (`%foo` or `%foo%`) means the sort order of the index is useless — matching entries could be anywhere. For substring or suffix search, a full-text index or a specialized structure is needed. For prefix search only, `LIKE 'prefix%'` (no leading wildcard) can use a standard index.

**Pitfall 5: Expecting a secondary index to be cheap for large result sets**

The tell: a secondary index exists on a column, a query filtering on that column is "using" the index according to EXPLAIN, but it's still slow for queries returning thousands of rows.

Fix: for large result sets, following thousands of individual pointers from a secondary index into scattered pages of the clustered index can be more expensive than a single sequential full scan. The query planner usually detects this and switches to a scan, but occasionally it estimates wrong. Understand that secondary indexes are optimized for small result sets. For large result sets with selective filtering, a covering index (storing all needed columns) or restructuring the query may be needed. This is covered deeply in rungs 5 and 6.

**Pitfall 6: Indexing low-cardinality columns blindly**

The tell: an index exists on a boolean column (`is_deleted`, `is_active`) or a small-vocabulary status column (`status` with values 'pending', 'active', 'closed'). The developer added it assuming "faster lookups."

Fix: if half the rows in a ten-million-row table have `is_deleted = FALSE`, following an index to retrieve five million rows is not faster than a scan — it may be slower because of the pointer-follow scatter. Low-cardinality indexes are sometimes useful as part of a composite index (e.g., index on `(status, created_at)` where `status` is the leading filter and you almost always query a rare status value). On their own, they are often wasted. Check selectivity before indexing.

---

## Terms Used

- **Index** — a separate, sorted data structure holding copies of one or more column values plus a pointer back to the full row, enabling the engine to satisfy a query with targeted lookups rather than a full scan.

- **Clustered / primary index** — an index that physically orders the table's rows by its key. The table rows themselves live at the leaves of the index structure. There is exactly one per table.

- **Secondary index** — any index other than the clustered index. Holds sorted column values and pointers (usually the primary key) back to the full row in the clustered index. A table may have many.

- **Pointer / row id** — the reference stored in a secondary index entry that identifies where the full row lives. Depending on the engine, this is either a physical row address or the primary key value.

- **Write amplification** — the extra write work caused by index maintenance. One logical row write becomes multiple writes when indexes exist on the touched columns.

- **Covering index / index-only scan** — when an index contains every column a query needs (for both filtering and returning), the engine answers the query entirely from the index without following pointers to the table.

- **Selectivity** — the fraction of rows a predicate is estimated to retain. A highly selective predicate keeps few rows (a small fraction). Low selectivity means most rows pass the filter. High selectivity favors index use; low selectivity may favor a full scan.

- **Full scan (sequential scan)** — reading every page of a table to satisfy a query, without using an index. Unavoidable when no index matches the predicate.

- **Lookup** — using an index to jump directly to the pages holding the relevant rows, rather than scanning all pages.

---

## Going Deeper

**Read:**
- Revisit rung 1 if you aren't clear on what a "page" is physically — it's the unit the index and table both read and write, and it explains why pointer-follows are expensive (each one may need a different page).
- For a mental model of what the sorted structure in a real database index actually looks like — the tree shape, the splits, the depth — proceed to rung 3.

**Practice:**
- Open a database you have access to. List the indexes on your three most-written-to tables (in PostgreSQL: `\d tablename`; in MySQL: `SHOW INDEX FROM tablename`). For each index, name the specific query it serves. If you can't name one, the index is a candidate for removal.
- Find an index on a low-cardinality column (boolean or status field with few values). Estimate what fraction of rows each distinct value covers. If the largest value covers more than 20% of the table, question whether that standalone index is earning its maintenance cost.
- Take a query that uses `LIKE '%something'` (leading wildcard) and confirm via EXPLAIN that the index is not used. Then rewrite it to `LIKE 'something%'` (prefix only) and confirm the index is used. This makes the sorted-prefix rule visceral.

**Bridge to rung 3:**
Rung 2 established *what* an index is — sorted copy, pointer back, write tax, clustered vs secondary distinction, prefix rules. Rung 3 goes inside the structure and asks *how* the sorted order is actually maintained as data changes. The answer is the B-tree: a balanced, wide, shallow tree where inserts find the right leaf, and full leaves split into two. Understanding the B-tree explains the leftmost-prefix rule at a mechanical level, explains why indexes stay shallow even on billion-row tables, and explains what happens to write performance as the tree grows. If the sorted-copy definition felt abstract, the B-tree will make it concrete.
