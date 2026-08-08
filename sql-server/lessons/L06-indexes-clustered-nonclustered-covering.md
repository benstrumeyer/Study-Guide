# Indexes: Clustered, Nonclustered, and Covering
> **Every index is a trade-off**: indexes make reads faster by making writes slower — design them deliberately, not reflexively.

**Tier:** Advanced  ·  **Lesson handle:** Take a slow query doing a clustered index scan with key lookups, design a covering nonclustered index that turns it into a single seek, and measure the before/after logical reads to prove the win — while explaining the write penalty you just accepted.

---

## Intuition

Imagine a library with 500,000 books shelved in no particular order — that is a heap. Finding any specific book means walking every aisle, every shelf, every spine. Now imagine the library reorganizes all the books onto shelves in alphabetical order by author's last name. That reorganization *is* the clustered index: the physical arrangement of the books *is* the index. There is only one physical arrangement, so there can be only one clustered index per table.

Now imagine the library also prints a card catalog — a separate, much thinner booklet where each card lists a subject keyword, the author's last name, and the shelf number. That card catalog is a nonclustered index: a separate structure that points back to the real shelves. You can have dozens of card catalogs organized by different criteria (subject, publication year, ISBN), but each one takes its own space and must be kept up-to-date whenever books are added or moved.

A covering index is a card catalog that includes enough information on each card that you never need to walk back to the shelves at all. If a patron only needs the author's name, the title, and the publication year, and your card catalog lists all three right on the card, the patron is done — no shelf trip required.

That shelf trip — walking from the card catalog back to the shelves to get data not on the card — is called a **key lookup** (or, for heaps, a **RID lookup**). Key lookups are expensive because they mean one random I/O per row found. A query that seeks to find 500 rows via a nonclustered index but then performs 500 individual lookups back to the clustered index can easily be slower than just scanning the whole table. Understanding when a lookup happens and how to eliminate it is the central skill of this lesson.

---

## What's Actually Happening

### Pages, Extents, and the B-Tree

SQL Server stores all data in **pages** — fixed-size blocks of storage (8 KB each). Pages are the smallest unit SQL Server reads from or writes to disk. Eight consecutive pages form an **extent** (64 KB). Whether you are reading a table or an index, you are always reading pages.

A B-tree (balanced tree) is the data structure underneath every index in SQL Server. It has three logical layers:

- **Root page** — a single page at the top. Contains pointers to intermediate pages.
- **Intermediate pages** — zero or more levels. Each page contains the minimum key value of each child page, plus a pointer to that child page.
- **Leaf pages** — the bottom level. This is where actual data lives.

The B-tree is *balanced* because every leaf is the same number of hops from the root. That means finding any single row always costs the same number of page reads regardless of the key value — typically two to four reads even in very large tables. That predictable, logarithmic depth is why B-trees are so useful.

### Heaps vs. Clustered Indexes

A **heap** is a table with no clustered index. Rows are stored in no particular order. SQL Server tracks which pages belong to the heap via an Internal Allocation Map (IAM). To find rows, SQL Server either scans every page or, if a nonclustered index exists, follows a Row ID (RID) — an 8-byte address encoding file number, page number, and slot — back to the heap page.

A **clustered index** reorganizes the table itself into a B-tree sorted by the clustered key. The leaf level of a clustered index *is* the table data — every column of every row lives in the leaf pages. There is no separate table storage. The clustered key is the sorting key for the entire table on disk, which is why:

- Range queries on the clustered key are very efficient (contiguous pages, sequential I/O).
- There can be only one clustered index per table.
- Key choice matters enormously (see Pitfalls).

### Nonclustered Indexes

A **nonclustered index** is a separate B-tree structure that contains only the columns you specify as key columns, plus — critically — a **row locator** at the leaf level. That row locator is:

- The clustered index key, if the table has a clustered index.
- The RID (row address), if the table is a heap.

When SQL Server follows a nonclustered index to find a row, it walks the nonclustered B-tree to the leaf, reads the row locator, then goes *back* to the clustered index B-tree (or heap) and walks that tree again to fetch the remaining columns. That second walk is the **key lookup** (or RID lookup). Each lookup is a separate, essentially random I/O.

```mermaid
sequenceDiagram
    participant Q as Query
    participant NC as Nonclustered Index
    participant CL as Clustered Index

    Q->>NC: seek Status = 'Shipped'
    NC-->>Q: leaf row plus row locator
    Q->>CL: key lookup using row locator
    CL-->>Q: remaining columns
    Note over Q,CL: Repeats once per matching row
```

*Each key lookup is a second, separate trip back to the clustered index — one random I/O per row.*

### Key Columns vs. INCLUDE Columns

When you create a nonclustered index, you specify **key columns** (the `ON table(col1, col2, ...)` part) and optionally **INCLUDE columns** (the `INCLUDE (col3, col4)` part).

- **Key columns** appear in all levels of the B-tree. They determine sort order, support range predicates, and enable seeks.
- **INCLUDE columns** appear only at the leaf level. They add no sorting benefit and cannot be used in range seeks, but they are available once the leaf is reached — eliminating the need for a key lookup if those are the only missing columns.

This distinction matters because: (a) key columns are limited in total size, (b) key columns that you do not actually seek or sort on waste space in every B-tree level, not just the leaf.

**A covering index** is a nonclustered index whose leaf level contains all columns the query needs. When SQL Server finds the right leaf pages, it has everything — no key lookup. The query resolves entirely within the nonclustered index.

### Seek vs. Scan

- **Index seek**: SQL Server uses the B-tree to navigate directly to the specific page(s) containing the matching rows. It reads only pages that could possibly satisfy the predicate. For highly selective queries this is dramatically cheaper than a scan.
- **Index scan**: SQL Server reads every leaf page in the index from first to last. This is appropriate when a large percentage of rows match (low selectivity), when no useful index exists, or when the optimizer calculates that the per-row lookup cost of seeking exceeds the scan cost.
- **Clustered index scan**: A full scan of the clustered index — equivalent to reading the entire table.
- **Table scan**: The same thing on a heap.

The optimizer chooses between seek and scan based on **statistics** — histograms it maintains about the distribution of values in each column. We will examine statistics deeply in L07; for now, understand that the optimizer's choice is an estimate, and when its estimates are wrong, it picks the wrong strategy.

### Selectivity and SARGability

**Selectivity** describes how many rows a predicate eliminates. A highly selective predicate matches few rows (good for seeks); a low-selectivity predicate matches most rows (scan may win).

**SARGable** (Search ARGument able) means the predicate can be used to drive an index seek. A predicate is SARGable when the indexed column appears alone on one side of the comparison:

```sql
-- SARGable: can seek on LastName
WHERE LastName = 'Smith'
WHERE LastName LIKE 'Smi%'   -- leading literal: SARGable
WHERE OrderDate >= '2024-01-01'

-- NOT SARGable: column is inside a function, optimizer cannot seek
WHERE YEAR(OrderDate) = 2024
WHERE LEFT(LastName, 3) = 'Smi'
WHERE UPPER(Email) = 'USER@EXAMPLE.COM'
```

When you wrap a column in a function, SQL Server cannot use the index to find matching rows directly — it must evaluate the function for every row, which degenerates to a scan even if a perfect index exists.

The fix is to rewrite predicates so the column stands alone:

```sql
-- Instead of YEAR(OrderDate) = 2024:
WHERE OrderDate >= '2024-01-01' AND OrderDate < '2025-01-01'

-- Instead of UPPER(Email) = 'USER@EXAMPLE.COM':
-- Either store email in a consistent case, or use a case-insensitive collation
-- Or create a computed column + index on UPPER(Email)
```

### Composite Index Column Order

When you create an index on multiple columns — `CREATE INDEX ix ON Orders(CustomerId, OrderDate)` — column order is critical.

The index is sorted first by `CustomerId`, then by `OrderDate` within each `CustomerId` group. This means:

- A query filtering only on `CustomerId` can seek. The B-tree knows exactly where `CustomerId = 42` lives.
- A query filtering only on `OrderDate` cannot seek. `OrderDate` values are scattered across the entire index because they are only sorted *within* each `CustomerId` group.
- A query filtering on both can seek on `CustomerId` first, then range-scan on `OrderDate` within that group.

The rule: **equality predicates first, range predicates last**. Put the most-selective equality columns at the front to maximize how quickly the seek narrows the result set.

### Fill Factor and Fragmentation

When SQL Server builds an index, it packs leaf pages according to the **fill factor** — a percentage (0–100) of how full each page should be initially. A fill factor of 80 means each page is built 80% full, leaving 20% free for future inserts.

Why does this matter? If pages fill up completely and a new row needs to be inserted in a sorted position already occupied, SQL Server must perform a **page split** — it allocates a new page, moves roughly half the rows to the new page, and inserts the new row. Page splits are expensive, and they leave the pages physically out of order on disk, creating **fragmentation**.

- **Logical fragmentation**: Pages in the index are not in logical order (page 5 points to page 198 which points to page 12...). Sequential scans must do more random I/O.
- **Average page density**: Pages are mostly empty after many splits, wasting memory and I/O.

A lower fill factor reduces splits on a write-heavy index at the cost of more storage and larger initial scans. There is no universal right answer — observe your workload, then tune. Fragmentation is addressed by rebuilding (`ALTER INDEX ... REBUILD`) or reorganizing (`ALTER INDEX ... REORGANIZE`) indexes on a maintenance schedule.

### Filtered Indexes

A **filtered index** is a nonclustered index with a `WHERE` clause baked into its definition:

```sql
CREATE INDEX ix_Orders_Pending
ON Orders(CustomerId, OrderDate)
WHERE Status = 'Pending';
```

This index only contains rows where `Status = 'Pending'`. It is physically smaller, cheaper to maintain, and — when a query also filters on `Status = 'Pending'` — the optimizer can use it as a tightly covering structure. Filtered indexes are ideal for queries that consistently target a predictable subset of a large table (active records, unprocessed items, non-null values in a sparse column).

### The Write Cost of Every Index

Every index you create imposes a maintenance cost on every INSERT, UPDATE, and DELETE. When a row is inserted into a table, SQL Server must also insert a corresponding entry into every nonclustered index on that table. When a row is updated, every index whose key or included columns are affected must be updated. Deletes must remove entries from all indexes.

For a table with ten nonclustered indexes, inserting one row requires updating eleven B-trees (the clustered index plus ten nonclustered). That is not free. On write-heavy tables, an excess of indexes causes lock contention, increased log volume, and longer transaction times. The discipline is: create indexes for known query patterns you have measured, not speculatively. Every index you add is a bet that the read savings outweigh the write cost for your workload.

---

## The Workflow (Copy This)

This is the procedure to diagnose a slow query and design a covering index to fix it.

**Step 1: Capture baseline logical reads.**

Before touching anything, measure the current cost. Logical reads are the most stable, hardware-independent measure of query cost — each logical read is one 8 KB page read from the buffer pool (memory) or disk.

```sql
SET STATISTICS IO ON;
SET STATISTICS TIME ON;

-- Your query here
SELECT o.OrderId, o.OrderDate, o.TotalAmount, c.Email
FROM Orders o
JOIN Customers c ON o.CustomerId = c.CustomerId
WHERE o.Status = 'Shipped'
  AND o.OrderDate >= '2024-01-01';

SET STATISTICS IO OFF;
SET STATISTICS TIME OFF;
```

Read the output in the Messages tab. You will see lines like:

```
Table 'Orders'. Scan count 1, logical reads 14382, ...
Table 'Customers'. Scan count 1, logical reads 2, ...
```

Write these numbers down. This is your before.

**Step 2: Get the actual execution plan.**

Press Ctrl+M in SSMS (or click "Include Actual Execution Plan") before running the query. After execution, click the Execution Plan tab.

Look for:
- Any **Clustered Index Scan** operators — these read the whole table.
- Any **Key Lookup** operators — these are per-row round-trips back to the clustered index.
- Thick arrows (wide data flows) going into expensive operators.
- The **estimated number of rows** vs. **actual number of rows** on each operator (hover to see the tooltip).

A Key Lookup with a large Actual Rows count is your primary target.

**Step 3: Identify what the lookup needs.**

Click on the Key Lookup operator. In the Properties panel (F4), look at:
- **Output List**: columns the lookup is fetching.
- **Seek Predicates**: the key being used to look up.

These output columns are what you need to add to your index as INCLUDE columns.

**Step 4: Identify the seek columns.**

Click on the Nonclustered Index Seek operator feeding into the Key Lookup. In Properties, look at:
- **Seek Predicates**: which columns are being used to seek (these are your index key columns).
- **Predicate**: any residual predicates applied after the seek (sometimes a signal to add another key column).

**Step 5: Design the covering index.**

Combine your findings:
- Key columns: the columns in your WHERE clause equality predicates (most selective first), then range predicates.
- INCLUDE columns: everything else the query selects or filters on that is not already in the key.
- Consider a filter clause if the query always targets a specific subset.

```sql
-- Template
CREATE NONCLUSTERED INDEX ix_<Table>_<Purpose>
ON <Table> (<EqualityCol1>, <EqualityCol2>, <RangeCol>)
INCLUDE (<SelectCol1>, <SelectCol2>, <SelectCol3>)
[WHERE <FilterPredicate>];
```

**Step 6: Create the index and re-run.**

```sql
CREATE NONCLUSTERED INDEX ix_Orders_Status_Date_Covering
ON Orders (Status, OrderDate)
INCLUDE (CustomerId, TotalAmount);

-- Now re-run with STATISTICS IO ON
SET STATISTICS IO ON;
-- same query
SET STATISTICS IO OFF;
```

**Step 7: Compare before/after.**

Read the logical reads again. A well-designed covering index on a selective query typically drops logical reads by one to three orders of magnitude. Document the before/after numbers. This is your proof.

**Step 8: Acknowledge the write cost.**

Before shipping the index, ask:
- How many rows per second does this table receive in INSERTs/UPDATEs/DELETEs?
- Which columns in the key/INCLUDE list are frequently updated?
- Is there an existing index that could be extended rather than creating a new one?

If the query is critical and runs frequently, the write cost is usually justified. If the query runs once a week, reconsider.

---

## Produce the Artifact

Below is a complete worked example. Paste this into a development database, run through it step by step, and record your own actual logical reads at each stage.

### Setup

```sql
-- Create a moderately large Orders table (heap to start)
CREATE TABLE Customers (
    CustomerId   INT           NOT NULL PRIMARY KEY,
    Email        VARCHAR(200)  NOT NULL,
    Region       VARCHAR(50)   NOT NULL
);

CREATE TABLE Orders (
    OrderId      INT           NOT NULL,
    CustomerId   INT           NOT NULL,
    OrderDate    DATE          NOT NULL,
    Status       VARCHAR(20)   NOT NULL,   -- 'Pending','Shipped','Cancelled'
    TotalAmount  DECIMAL(12,2) NOT NULL
);

-- Populate with synthetic data (adjust row counts to your environment)
-- Insert ~100,000 customers
INSERT INTO Customers (CustomerId, Email, Region)
SELECT  n,
        'user' + CAST(n AS VARCHAR) + '@example.com',
        CASE n % 4 WHEN 0 THEN 'North' WHEN 1 THEN 'South'
                   WHEN 2 THEN 'East'  ELSE 'West' END
FROM    (SELECT TOP 100000 ROW_NUMBER() OVER (ORDER BY (SELECT NULL)) AS n
         FROM sys.all_columns a CROSS JOIN sys.all_columns b) x;

-- Insert ~1,000,000 orders
INSERT INTO Orders (OrderId, CustomerId, OrderDate, Status, TotalAmount)
SELECT  n,
        1 + ABS(CHECKSUM(NEWID())) % 100000,
        DATEADD(day, -(ABS(CHECKSUM(NEWID())) % 730), GETDATE()),
        CASE ABS(CHECKSUM(NEWID())) % 10
            WHEN 0 THEN 'Cancelled'
            WHEN 1 THEN 'Pending'
            ELSE 'Shipped'
        END,
        CAST(10 + (ABS(CHECKSUM(NEWID())) % 99000) / 100.0 AS DECIMAL(12,2))
FROM    (SELECT TOP 1000000 ROW_NUMBER() OVER (ORDER BY (SELECT NULL)) AS n
         FROM sys.all_columns a CROSS JOIN sys.all_columns b
         CROSS JOIN sys.all_columns c) x;
```

### Step A: Baseline on a Heap

```sql
SET STATISTICS IO ON;

SELECT o.OrderId, o.OrderDate, o.TotalAmount, c.Email
FROM   Orders o
JOIN   Customers c ON o.CustomerId = c.CustomerId
WHERE  o.Status = 'Shipped'
  AND  o.OrderDate >= '2024-06-01';

SET STATISTICS IO OFF;
```

Record logical reads. The table scan on Orders will be large — roughly proportional to total pages in the table.

### Step B: Add a Clustered Index on Orders

```sql
ALTER TABLE Orders ADD CONSTRAINT PK_Orders PRIMARY KEY CLUSTERED (OrderId);
```

Re-run the query. Observe: the plan now shows a Clustered Index Scan (still scanning all rows, just in OrderId order). Logical reads may change slightly but the fundamental problem — reading every row — remains.

### Step C: Add a Naive Nonclustered Index (Incomplete)

```sql
CREATE NONCLUSTERED INDEX ix_Orders_Status
ON Orders (Status);
```

Re-run the query. Check the plan. You may see:
- A Nonclustered Index Seek on `ix_Orders_Status` (finding 'Shipped' rows).
- Key Lookups back to the clustered index (to get `OrderDate`, `TotalAmount`, `CustomerId`).

Record logical reads. Often this is *worse* than the scan if the selectivity of Status alone is low (80% of rows are 'Shipped') — the optimizer may ignore this index and scan instead. This demonstrates that a partial index on a low-selectivity column helps very little.

### Step D: Design and Apply the Covering Index

```sql
DROP INDEX IF EXISTS ix_Orders_Status ON Orders;

CREATE NONCLUSTERED INDEX ix_Orders_Status_Date_Cover
ON Orders (Status, OrderDate)        -- equality col first, range col second
INCLUDE (CustomerId, TotalAmount);   -- everything else the query needs
```

Re-run the query with STATISTICS IO ON.

Expected result: logical reads on Orders drop dramatically. The plan should show:
- **Nonclustered Index Seek** on `ix_Orders_Status_Date_Cover` — no Key Lookup.
- The seek uses both `Status = 'Shipped'` and `OrderDate >= '2024-06-01'` as seek predicates.
- All output columns (`OrderId` — which is the clustered key, implicitly in every nonclustered leaf — plus `OrderDate`, `TotalAmount`, `CustomerId`) are available at the leaf. No round-trip.

### Step E: Verify SARGability

Try this variant to feel the difference:

```sql
-- Non-SARGable: wrapping OrderDate in a function
SELECT o.OrderId, o.OrderDate, o.TotalAmount, c.Email
FROM   Orders o
JOIN   Customers c ON o.CustomerId = c.CustomerId
WHERE  o.Status = 'Shipped'
  AND  YEAR(o.OrderDate) = 2024;
```

Check the plan. Despite the covering index existing, the optimizer cannot use a seek on `OrderDate` because `YEAR(OrderDate)` is not a direct column reference. You will see a scan or a partial seek followed by a residual predicate. Logical reads will be higher.

Fix it:

```sql
WHERE  o.Status = 'Shipped'
  AND  o.OrderDate >= '2024-01-01' AND o.OrderDate < '2025-01-01'
```

Re-run. The seek is restored.

### Step F: Document the Trade-Off

Write out, in plain sentences, the write cost you have just accepted:

> Every INSERT into Orders now maintains two B-trees: the clustered index on OrderId, and ix_Orders_Status_Date_Cover. Every UPDATE that changes Status, OrderDate, CustomerId, or TotalAmount must update ix_Orders_Status_Date_Cover's leaf entry for that row. For a system processing several thousand order inserts per hour, this overhead is small relative to the read gain on a frequently-run report. If this were a table receiving millions of inserts per minute, we would reconsider.

This written acknowledgment is the discipline. An index without a documented cost-benefit rationale is a ticking maintenance problem.

---

## Pitfalls

**Pitfall 1: Choosing a bad clustered index key.**

The clustered index key becomes the row locator stored in every nonclustered index. A wide key (e.g., a large `VARCHAR`) bloats every nonclustered index. A non-sequential key (e.g., `NEWID()` / random GUID) causes severe page splits on insert because new rows land randomly throughout the index rather than at the end. Prefer narrow, monotonically increasing keys (identity integers, sequences) for clustered indexes unless you have a strong reason otherwise. If you need GUIDs as business identifiers, use `NEWSEQUENTIALID()` or store the GUID as a nonclustered key while clustering on an integer surrogate.

**Pitfall 2: Too many indexes.**

Every index you add is another B-tree to maintain. Teams that index every column "just in case" end up with write throughput problems and larger backup sizes. Use the Missing Index DMV suggestions (`sys.dm_db_missing_index_details`) as *hints* for investigation, not as automatic creation scripts. The DMV knows nothing about write frequency or overlapping indexes.

**Pitfall 3: Duplicate and overlapping indexes.**

`ix_A` on `(CustomerId)` and `ix_B` on `(CustomerId, OrderDate)` mean every insert maintains two indexes where one would do. Query (a) can seek on `ix_B` to satisfy a filter on `CustomerId` alone (the optimizer will use the leading key column). Drop `ix_A`. Audit your indexes regularly with queries against `sys.indexes` and `sys.dm_db_index_usage_stats`.

**Pitfall 4: Key lookups you do not notice.**

A plan with 10 logical reads today may have 10,000 tomorrow if the data volume grows. Key lookups that seem cheap with small data become catastrophic at scale. Any Key Lookup in a plan for a frequently-run query deserves a covering index design review.

**Pitfall 5: Non-SARGable predicates killing seeks.**

The most common form: implicit type conversion. If `CustomerId` is `INT` in the table but your query passes a `VARCHAR` parameter, SQL Server may apply a CONVERT internally to every row, preventing a seek. Use correctly typed parameters and variables. Enable "SET STATISTICS IO ON" during development to catch scans that should be seeks.

**Pitfall 6: Over-indexing INCLUDEs.**

INCLUDE columns are not free — they bloat leaf pages, increasing both storage and the number of pages SQL Server must read during a scan of the index. Do not INCLUDE every column "just in case." Only include columns the specific, measured query actually needs.

**Pitfall 7: Ignoring fragmentation on write-heavy tables.**

A covering index on an insert-heavy table can fragment rapidly if the fill factor is too high. Monitor fragmentation via `sys.dm_db_index_physical_stats` and schedule rebuilds/reorganizes accordingly. High fragmentation turns sequential reads into random reads, gradually degrading the seek's advantage.

**Pitfall 8: Filtered indexes with mismatched query predicates.**

A filtered index on `WHERE Status = 'Pending'` will NOT be used by a query that says `WHERE Status = @status` with `@status = 'Pending'` at runtime — unless the optimizer can prove the parameter value matches at compile time (which requires `OPTION (RECOMPILE)` or literal values). Filtered indexes work best with literal predicates in the query, or when `OPTION (RECOMPILE)` is acceptable.

---

## Terms Used

**B-tree (balanced tree)**: The data structure underlying SQL Server indexes. All leaf pages are equidistant from the root, providing predictable logarithmic lookup time regardless of key value.

**Clustered index**: An index where the leaf level *is* the table data, physically sorted by the index key. One per table; key choice affects all other indexes.

**Clustered index scan**: Reading every leaf page of the clustered index — equivalent to a full table read.

**Clustered index seek**: Using the B-tree to navigate directly to specific pages within the clustered index.

**Covering index**: A nonclustered index whose leaf level contains all columns required by a query, eliminating the need for a key lookup.

**Extent**: Eight contiguous 8 KB pages (64 KB). The unit SQL Server uses for allocating storage.

**Fill factor**: The percentage of each index page filled during an index build or rebuild. Lower fill factor leaves room for inserts, reducing page splits at the cost of more initial storage.

**Filtered index**: A nonclustered index with a WHERE clause, indexing only a subset of table rows.

**Fragmentation**: Index pages out of logical order (logical fragmentation) or pages with low density after splits (page density fragmentation). Degrades sequential scan performance.

**Heap**: A table with no clustered index. Rows are stored in arbitrary order; located by Row ID (RID).

**INCLUDE columns**: Columns added only to the leaf level of a nonclustered index. They do not participate in sorting or seeking but are available at the leaf, enabling covering without widening the B-tree key.

**Index seek**: Navigating the B-tree to reach only the pages that satisfy a predicate. Efficient for high-selectivity predicates.

**Index scan**: Reading every leaf page of an index from first to last. Appropriate for low-selectivity queries or when no better index exists.

**Key lookup**: A per-row round-trip from a nonclustered index leaf back to the clustered index, to fetch columns not present in the nonclustered index. Expensive at scale.

**Key columns**: The columns specified in the ON clause of an index definition. Present at all B-tree levels; determine sort order and seek behavior.

**Logical reads**: The count of 8 KB pages read from the buffer pool (memory cache) or disk during a query. The primary, hardware-independent measure of query cost.

**Nonclustered index**: A separate B-tree structure containing chosen columns plus a row locator (clustered key or RID) pointing back to the table data. Multiple allowed per table.

**Page**: The fundamental 8 KB storage unit in SQL Server. All reads and writes are in whole pages.

**Page split**: The operation when a full index page must be divided to accommodate a new row insert. Causes fragmentation and is expensive under high write load.

**RID lookup**: Like a key lookup, but the row locator is a Row ID pointing into a heap rather than a clustered index key.

**SARGable**: Describes a WHERE predicate that can drive an index seek because the indexed column appears alone on one side of the comparison. Functions applied to columns make predicates non-SARGable.

**Selectivity**: The proportion of rows eliminated by a predicate. High selectivity (few rows match) favors index seeks; low selectivity (many rows match) may favor scans.

---

## Going Deeper

**Statistics**: Now that you understand that the optimizer *chooses* between seek and scan, the natural question is: how does it decide? The answer is statistics — histograms SQL Server maintains about value distributions. L07 opens the black box: you will learn to read an actual execution plan's estimate-vs-actual row counts, understand why stale or skewed statistics cause bad plan choices, and know how to update or trace statistics to fix them. The concepts from this lesson (seek vs. scan, covering indexes) become much more powerful once you can predict — and correct — the optimizer's cost estimates.

**Additional topics worth studying now:**

- **sys.dm_db_index_usage_stats**: Which indexes are being sought, scanned, or not used at all since the last server restart. The definitive tool for identifying dead indexes to drop.
- **sys.dm_db_missing_index_details / sys.dm_db_missing_index_groups**: The optimizer's breadcrumb trail of indexes it *wished* existed. Treat as leads, not prescriptions.
- **sys.dm_db_index_physical_stats**: Reports fragmentation levels for each index. Feed into your maintenance strategy.
- **Columnstore indexes**: A completely different storage model (column-oriented, compressed, batch execution) suited for large analytical aggregations. Not a B-tree at all — an important tool for analytics workloads that the B-tree index family cannot match.
- **Index compression** (row and page compression): Reduces storage and I/O at a CPU cost. Often a net win on I/O-bound systems with modern CPUs.
- **Online index operations** (`WITH (ONLINE = ON)`): Rebuild indexes without holding exclusive locks on the table. Critical for production systems that cannot tolerate downtime during maintenance windows — but check your edition, as this feature has edition restrictions.
