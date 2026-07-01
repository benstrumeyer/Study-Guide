---
title: SQL Server Dictionary — Microsoft RDBMS
tags: [sql-server, database, reference, dictionary]
---

# SQL Server Dictionary — Microsoft RDBMS

Exhaustive, alphabetically sorted glossary of SQL Server terms of art. Each entry is defined plainly in 1–3 sentences with a brief example where it aids understanding. Version-specific limits and pricing are described qualitatively; verify current figures in Microsoft documentation.

---

## A

**ACID**
The four properties that guarantee reliable transaction processing: Atomicity (all-or-nothing), Consistency (data remains valid), Isolation (concurrent transactions don't interfere), and Durability (committed changes survive failures). SQL Server enforces ACID through its lock manager, transaction log, and recovery subsystem.

**Actual Execution Plan**
An execution plan captured after a query runs, annotated with the real row counts, CPU time, and I/O that occurred at each operator. Compare to the *estimated plan* to spot cardinality estimation errors. Retrieve it by enabling "Include Actual Execution Plan" in SSMS or using `SET STATISTICS XML ON`.

**Aggregate Function**
A function that collapses multiple rows into a single scalar value: `SUM`, `COUNT`, `AVG`, `MIN`, `MAX`. Aggregates are typically used with `GROUP BY`; without it they collapse the entire result set. `COUNT(*)` counts rows; `COUNT(col)` skips NULLs.

**Always Encrypted**
A feature that encrypts sensitive column data on the client before it ever reaches SQL Server, so the server (and a compromised DBA) never sees plaintext. The encryption keys are held by the client application, not the database engine. Two modes exist: deterministic encryption (allows equality searches) and randomized (stronger, but no queries against the value).

**Always On Availability Group**
A high-availability and disaster-recovery solution that replicates one or more databases to one or more secondary replicas over log-stream transport. Provides automatic or manual failover, readable secondaries for offloading read workloads, and does not require shared storage (unlike a Failover Cluster Instance). Each database in the group is replicated as a unit.

**APPLY**
A T-SQL operator (`CROSS APPLY` / `OUTER APPLY`) that invokes a table-valued function or subquery once per row of the left-hand table, passing columns from that row as parameters. `CROSS APPLY` returns only rows where the right side produces results; `OUTER APPLY` returns all left rows (NULLs for unmatched right side). Useful for row-by-row TVF calls or top-N-per-group queries.

**Asynchronous Replica**
An Always On secondary that receives log records but does not wait for the primary to receive an acknowledgment before committing. Gives lower commit latency on the primary at the cost of potential data loss on failover (RPO > 0).

**AUTO_CLOSE**
A database option that closes and frees resources when the last user disconnects. Generally harmful for production workloads because reopening is expensive; keep it OFF in production.

**AUTO_CREATE_STATISTICS / AUTO_UPDATE_STATISTICS**
Database options controlling whether SQL Server automatically creates and refreshes single-column statistics. Leaving both ON (the default) is strongly recommended; the query optimizer depends on statistics to estimate row counts.

**Azure SQL**
Microsoft's family of cloud-hosted SQL Server services: Azure SQL Database (fully managed PaaS, single database or elastic pool), Azure SQL Managed Instance (near-full SQL Server compatibility in PaaS), and SQL Server on Azure VMs (IaaS). Each offers different trade-offs between compatibility, management overhead, and cost.

---

## B

**B-tree (Balanced Tree)**
The underlying data structure for SQL Server indexes. Leaf pages hold the actual data (clustered index) or key + row locator (nonclustered); interior pages hold separator keys pointing to child pages. The "balanced" property means all leaf pages are equidistant from the root, giving O(log n) seeks. See also: *clustered index*, *nonclustered index*.

**Backup — Differential**
A backup that records only data pages changed since the last *full backup*. Faster to take and smaller than a full backup; restoring requires the last full backup plus the differential. See also: *full backup*, *log backup*.

**Backup — Full**
A backup of the entire database, including enough of the transaction log to make the backup consistent. The baseline for any restore chain.

**Batch**
A set of T-SQL statements sent to SQL Server as a single unit, delimited by `GO` in SSMS (which is a client-side separator, not a T-SQL keyword). Compilation errors in a batch prevent the entire batch from executing, but runtime errors may allow earlier statements to succeed.

**Blocking**
The condition where one session holds a lock that another session needs, causing the second session to wait. Not an error by itself — blocking is normal lock behavior — but prolonged blocking indicates contention. Distinguish from *deadlock*, where two sessions block each other circularly.

**Bookmark Lookup**
See *key lookup*.

---

## C

**Cardinality Estimation**
The query optimizer's process of estimating the number of rows that will be produced by each operator in an execution plan. Accurate estimates lead to good plan choices; skewed data or stale *statistics* cause poor estimates and suboptimal plans. SQL Server has two cardinality estimator models (legacy CE 70 and newer CE 120+); the model is controlled at the database compatibility level.

**CHECK Constraint**
A constraint that enforces a logical condition on column values in a table. `ALTER TABLE Orders ADD CONSTRAINT chk_qty CHECK (Quantity > 0)` rejects any insert or update where Quantity is not positive. A CHECK constraint receives NULL input as "unknown" and does not reject it (three-valued logic).

**Clustered Index**
An index that physically orders the table's data pages by the index key. Because the leaf level of a clustered index *is* the table, there can be only one per table. Choosing a good clustered index key (narrow, unique, ever-increasing) has the largest single impact on table I/O. A table without a clustered index is called a *heap*.

**Collation**
A set of rules governing how character data is sorted and compared, including case sensitivity, accent sensitivity, and Unicode normalization. Collation can be set at the server, database, column, or expression level; mismatched collations in joins cause implicit conversion and can break index seeks.

**Common Table Expression (CTE)**
A named, temporary result set defined with `WITH cte_name AS (SELECT ...)` and referenced once in the immediately following query. CTEs improve readability and can replace repeated subexpressions, but SQL Server does not materialize them — the definition is inlined at each reference point. See also: *recursive CTE*.

**Computed Column**
A column whose value is derived from an expression over other columns in the same row. Can be persisted (stored on disk) or virtual (computed at query time). Persisted computed columns can be indexed if the expression is deterministic.

**Correlated Subquery**
A subquery that references a column from the outer query, causing it to be evaluated once per outer row. Example: `SELECT e.Name FROM Employees e WHERE e.Salary > (SELECT AVG(s.Salary) FROM Employees s WHERE s.DeptID = e.DeptID)`. Often rewritten as a join or window function for better performance.

**Covering Index**
A nonclustered index that satisfies a query entirely from the index without a key lookup back to the base table. Achieved either by including all needed columns in the index key or in the INCLUDE clause. A covering index for `SELECT Name, Email FROM Users WHERE LastName = 'Smith'` would index `LastName` and include `Name, Email`.

**Cursor**
A database object that allows row-by-row processing of a result set. Cursors are expensive compared to set-based operations because they generate per-row locks, context switches, and network round-trips. Use them only when set-based alternatives genuinely cannot express the logic.

---

## D

**Data Definition Language (DDL)**
T-SQL statements that create or modify database structure: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`. DDL changes are logged and transactional in SQL Server (unlike some other RDBMS systems where DDL causes an implicit commit).

**Data Manipulation Language (DML)**
T-SQL statements that read or modify data: `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`. DML operates within transactions and is subject to locking.

**Data Type**
The attribute defining what kind of value a column or variable holds and how it is stored. SQL Server types include exact numerics (`int`, `bigint`, `decimal`), approximate numerics (`float`, `real`), strings (`char`, `varchar`, `nchar`, `nvarchar`), date/time (`date`, `datetime2`, `datetimeoffset`), binary, and special types (`uniqueidentifier`, `xml`, `geography`). Choosing the narrowest correct type saves storage and speeds comparisons.

**Deadlock**
A cycle of two or more sessions where each holds a lock the other needs, with no session able to proceed. SQL Server's deadlock monitor detects cycles and kills one session (the "deadlock victim"), rolling back its transaction. Minimize deadlocks by accessing objects in a consistent order and keeping transactions short.

**Deadlock Graph**
An XML artifact captured in the System Health extended event session (or trace) that shows the sessions, resources, and lock types involved in a deadlock. Invaluable for diagnosing which queries are participating and what object ordering change would prevent recurrence.

**Denormalization**
The deliberate introduction of redundancy into a schema — adding derived columns, duplicate data, or pre-joined tables — to improve read performance at the cost of write complexity and storage. A reporting or analytics schema is often denormalized relative to the OLTP source.

**Differential Backup**
See *Backup — Differential*.

**Dirty Read**
Reading data that another transaction has modified but not yet committed. Possible only under `READ UNCOMMITTED` isolation. The data read may be rolled back, making the read "dirty" (based on phantom data).

**DMV (Dynamic Management View)**
System views and functions (prefixed `sys.dm_`) that expose internal state: lock waits, index usage, query stats, memory pressure. Key DMVs include `sys.dm_exec_requests`, `sys.dm_exec_query_stats`, `sys.dm_os_wait_stats`, and `sys.dm_db_index_usage_stats`. Querying DMVs requires VIEW SERVER STATE or VIEW DATABASE STATE permission.

**Dynamic SQL**
T-SQL constructed as a string at runtime and executed with `EXEC` or `sp_executesql`. Necessary for variable table/column names or runtime-assembled WHERE clauses. Always parameterize dynamic SQL via `sp_executesql` to prevent SQL injection and to promote plan reuse. See also: *parameter sniffing*.

---

## E

**Estimated Execution Plan**
An execution plan generated by the optimizer without running the query. Shows the optimizer's predicted operators, join types, and row estimates. Useful for diagnosing bad plans before incurring execution cost. See also: *actual execution plan*.

**Execution Plan**
A tree of physical operators describing how the query engine will retrieve data: which indexes to use, which join algorithm to apply, where to sort or spool. Plans are compiled once and cached; subsequent executions reuse the cached plan unless recompilation is triggered.

**EXISTS**
A predicate that returns TRUE if a subquery produces at least one row, FALSE otherwise. `EXISTS` short-circuits on the first matching row and does not return data, making it efficient for existence checks. Prefer `EXISTS` over `COUNT(*) > 0` for presence tests.

---

## F

**Failover**
The process of transferring the primary/active role from one node to another in an HA/DR configuration (Always On AG, FCI, log shipping). Can be automatic (triggered by health detection) or manual (administrator-initiated). Failover time varies by configuration and data volume.

**Failover Cluster Instance (FCI)**
A SQL Server instance installed across multiple Windows Server Failover Cluster nodes sharing a common storage resource (SAN or Storage Spaces Direct). Only one node owns the instance at a time; on failure the instance moves to another node. Protects against node failure but not storage failure, and all replicas must be in the same cluster.

**Fill Factor**
A setting (0–100) controlling the percentage of each index leaf page filled when the index is built or rebuilt. A fill factor of 80 leaves 20% free space, reducing page splits on insert-heavy workloads at the cost of more pages and larger I/O. The optimal value depends on the insert/update pattern; default (0 or 100) fills pages completely.

**Filtered Index**
A nonclustered index with a `WHERE` clause that indexes only a subset of rows. Example: `CREATE INDEX ix_active ON Users(Email) WHERE IsActive = 1`. Much smaller and faster than a full-table index for selective, frequently queried subsets.

**Foreign Key**
A constraint that enforces referential integrity by requiring that values in one table's column(s) match values in another table's primary or unique key. `ALTER TABLE Orders ADD CONSTRAINT fk_cust FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)`. SQL Server enforces FKs on INSERT/UPDATE/DELETE; cascading actions (`ON DELETE CASCADE`) can propagate changes automatically.

**Fragmentation**
Disorder in an index's physical layout, of two kinds: *logical fragmentation* (leaf pages out of order relative to key order, measured by `avg_fragmentation_in_percent` in `sys.dm_db_index_physical_stats`) and *page density* (pages that are less than fully used). Heavy fragmentation increases sequential scan I/O. Remedied by `ALTER INDEX ... REBUILD` (full rebuild, offline or online) or `ALTER INDEX ... REORGANIZE` (online, incremental defragmentation).

**Full Backup**
See *Backup — Full*.

**Full-Text Index**
A special index built by the Full-Text Search engine that tokenizes string columns into individual words (tokens) for linguistic searches using `CONTAINS` and `FREETEXT` predicates. Separate from regular B-tree indexes; requires a Full-Text Catalog.

---

## G

**GROUP BY**
A clause that partitions query results into groups sharing the same values for the specified columns, so that aggregate functions operate per group. `SELECT DeptID, COUNT(*) FROM Employees GROUP BY DeptID` returns one row per department. Columns in SELECT that are not aggregates must appear in GROUP BY (with some exceptions for functional dependencies).

---

## H

**HAVING**
A clause that filters groups *after* aggregation, analogous to WHERE for rows. `SELECT DeptID, COUNT(*) AS n FROM Employees GROUP BY DeptID HAVING COUNT(*) > 5` returns only departments with more than five employees. WHERE filters before grouping; HAVING filters after.

**Hash Join**
A join algorithm that builds a hash table from the smaller input (build side) then probes it with rows from the larger input (probe side). Efficient for large, unsorted inputs with no useful index; requires memory proportional to the build side. Spills to tempdb if memory is insufficient.

**Heap**
A table stored without a clustered index; rows have no logical order. Row locators are physical Row ID (RID = file:page:slot). Heaps can be faster for bulk insert workloads but suffer from forwarded records (update-caused row moves) and require RID lookups from nonclustered indexes. See also: *clustered index*.

---

## I

**Identity Column**
A column with the `IDENTITY(seed, increment)` property that SQL Server populates automatically with a sequentially generated integer. Commonly used as a surrogate primary key. `SELECT SCOPE_IDENTITY()` returns the last value inserted in the current scope; `IDENT_CURRENT('table')` returns the last value regardless of session.

**Implicit Conversion**
A data type coercion SQL Server performs automatically when comparing or joining columns of different types. When a column is implicitly converted (e.g., `VARCHAR` column compared to an `NVARCHAR` literal), SQL Server may be unable to use an index seek on that column, causing a scan. Always match data types to avoid silent performance regressions.

**INCLUDE Columns**
Non-key columns added to the leaf level of a nonclustered index via the `INCLUDE` clause. They satisfy covering requirements without widening the key (which affects all index levels). Example: `CREATE INDEX ix_name ON Users(LastName) INCLUDE (Email, Phone)`.

**Index Scan**
An operation that reads every page of an index (or the entire table for a heap scan). Appropriate when a large fraction of rows is needed; bad when only a few rows are needed (use a seek instead). Scans are not always wrong — full table scans are efficient for small tables or large result sets.

**Index Seek**
An operation that navigates the B-tree to find exactly the rows matching the predicate. Efficient for highly selective predicates. A seek requires a *SARGable* predicate that matches an index's leading key column(s).

**Inner Join**
See *JOIN — INNER*.

**Intent Lock**
A lock mode that a session places at a higher level (table or page) before acquiring a row-level lock, signaling its intent to lock at a finer granularity. Prevents other sessions from acquiring incompatible coarse-grained locks without checking every row. Types: Intent Shared (IS), Intent Exclusive (IX), Shared with Intent Exclusive (SIX).

**Isolation Level**
A setting controlling how much a transaction is shielded from concurrent changes. SQL Server supports: READ UNCOMMITTED, READ COMMITTED (default), REPEATABLE READ, SERIALIZABLE, SNAPSHOT, and READ COMMITTED SNAPSHOT (RCSI). Higher isolation prevents more anomalies but increases contention or versioning overhead.

---

## J

**JOIN — CROSS**
Returns the Cartesian product of two tables — every row from the left combined with every row from the right. Rarely used intentionally in OLTP; produces m × n rows.

**JOIN — FULL OUTER**
Returns all rows from both tables, matching where possible and padding with NULLs where no match exists. Useful for finding rows present in one table but not the other.

**JOIN — INNER**
The default join type: returns only rows that have a matching row in both tables based on the join predicate. Non-matching rows from either side are excluded.

**JOIN — LEFT OUTER (LEFT JOIN)**
Returns all rows from the left table, with matching rows from the right table. Where no match exists, right-side columns are NULL. The most common outer join type.

**JOIN — RIGHT OUTER (RIGHT JOIN)**
Returns all rows from the right table, with matching rows from the left table. Functionally equivalent to a LEFT JOIN with the table order swapped; prefer LEFT JOIN for readability.

---

## K

**Key Lookup**
An operation in which SQL Server navigates from a nonclustered index leaf entry to the clustered index (or heap RID) to fetch columns not present in the nonclustered index. Each key lookup is a separate B-tree traversal per row and can make a nonclustered index seek expensive on large result sets. Eliminate by adding INCLUDE columns or making the index covering.

---

## L

**LAG / LEAD**
Window functions that access a value from a preceding (`LAG`) or following (`LEAD`) row within a window partition without a self-join. `LAG(SaleAmount, 1, 0) OVER (PARTITION BY SalesRepID ORDER BY SaleDate)` returns the previous month's sale amount. The optional third argument is the default when no prior/next row exists.

**Lock**
A mechanism used by the transaction manager to serialize access to data, preventing conflicting concurrent modifications. SQL Server supports shared (S), exclusive (X), update (U), intent, schema, and bulk update lock modes at row, page, and table granularity.

**Lock Escalation**
SQL Server's automatic promotion of many fine-grained (row or page) locks to a single coarser-grained (table) lock to conserve memory. Escalation occurs when the number of locks in a transaction exceeds a threshold. Table locks acquired by escalation can cause blocking spikes; mitigate with partitioning or `ALTER TABLE ... SET (LOCK_ESCALATION = AUTO)`.

**Log Backup**
A backup of the active portion of the transaction log since the last log backup. Required under the FULL or BULK_LOGGED recovery model to truncate the log and enable point-in-time restore. Must be taken frequently enough to keep the log file from growing unbounded.

**Log Shipping**
A warm-standby DR solution that periodically copies transaction log backups from a primary server to one or more secondary servers and restores them. Simple and low-cost; recovery requires manual promotion of a secondary. RPO is determined by backup frequency; RTO is the time to restore the final log and bring the secondary online.

---

## M

**Managed Instance (Azure SQL Managed Instance)**
A cloud PaaS deployment of SQL Server in Azure that provides near-complete SQL Server engine compatibility (including SQL Agent, cross-database queries, CLR, linked servers) while offloading OS and hardware management to Microsoft. Sits between Azure SQL Database and SQL Server on Azure VMs in the compatibility spectrum.

**MERGE**
A single DML statement that performs INSERT, UPDATE, and DELETE against a target table based on matching rows from a source. `MERGE Target USING Source ON Target.ID = Source.ID WHEN MATCHED THEN UPDATE ... WHEN NOT MATCHED THEN INSERT ...`. Useful for upsert logic but has several documented edge cases; test carefully with concurrent workloads.

**Merge Join**
A join algorithm that requires both inputs to be sorted on the join key, then merges them in a single pass. Extremely efficient when inputs are already sorted (e.g., from an index scan on the key column). Adding a sort operator to enable a merge join is only beneficial when the sort cost is less than the hash or nested loops alternative.

---

## N

**Nested Loops Join**
A join algorithm that iterates over every row of the outer (driving) input and, for each, seeks into the inner input. Efficient when the outer input is small and the inner input has a useful index. Scales as O(m × log n); bad when both inputs are large.

**Normalization**
The process of organizing a relational schema to reduce redundancy and dependency anomalies, defined by a series of Normal Forms (1NF through 5NF, plus BCNF). In practice, 3NF or BCNF is the target for OLTP schemas. Normalization splits data across more tables, requiring joins to recombine it.

**NULL**
A special marker in SQL representing an unknown or missing value — not zero, not empty string, not FALSE. NULLs propagate through arithmetic and comparisons (any expression involving NULL yields NULL or UNKNOWN). See also: *three-valued logic*. Test for NULL with `IS NULL` / `IS NOT NULL`, never with `= NULL`.

**nvarchar**
A variable-length Unicode character string type, storing up to 4,000 characters per column (or MAX for up to ~2 GB). Each character requires 2 bytes (UTF-16 encoding), double the storage of `varchar`. Use `nvarchar` when data must support multiple languages or non-ASCII characters. Prefer sized `nvarchar(n)` over `nvarchar(MAX)` when the maximum length is known.

---

## O

**OVER Clause**
The clause that defines the window (partition, ordering, and frame) over which a window function operates. Required for all window functions. `SUM(Amount) OVER (PARTITION BY Region ORDER BY SaleDate ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)` computes a running total per region.

---

## P

**Page**
The fundamental unit of I/O in SQL Server, fixed at 8 KB. Data rows, index entries, LOB pointers, and internal bookkeeping structures are all stored in pages. Eight contiguous pages form an *extent*. Reading or writing always happens in page units, even for a single-row operation.

**Parameter Sniffing**
The optimizer's behavior of compiling a cached plan based on the parameter values supplied during the *first* execution, then reusing that plan for all subsequent calls regardless of different parameters. Beneficial when parameter distributions are uniform; harmful when a plan optimal for one parameter value is terrible for another. Workarounds include `OPTIMIZE FOR`, `OPTION (RECOMPILE)`, or plan guides.

**Partition Switching**
An operation that moves an entire partition of data between tables (or within a partitioned table) as a metadata-only operation — near-instantaneous regardless of data volume. Commonly used in sliding-window archival patterns: load data into a staging table, then switch it into the partitioned table in one atomic step.

**Partitioning (Table/Index Partitioning)**
A feature that horizontally divides a large table or index into smaller physical units (partitions) based on a partition function applied to a column (typically a date). Partitions reside in separate filegroups, enabling partition elimination (the optimizer skips irrelevant partitions) and partition switching for fast data loads and archival.

**Phantom Read**
A phenomenon where a transaction re-executes a query and sees new rows ("phantoms") inserted by another committed transaction. Prevented by SERIALIZABLE and SNAPSHOT isolation levels, but allowed under READ COMMITTED and REPEATABLE READ.

**PIVOT**
A T-SQL operator that rotates rows into columns — aggregating values across a specified set of column headers. Useful for cross-tabulation reporting. `UNPIVOT` performs the reverse. The column list must be known at query time; dynamic SQL is needed for runtime-determined pivot columns.

**Plan Cache**
The memory pool where SQL Server stores compiled execution plans for reuse. Plan reuse avoids recompilation cost but can serve stale plans (parameter sniffing issues). Plans are evicted under memory pressure. `sys.dm_exec_cached_plans` exposes cached plans; `DBCC FREEPROCCACHE` clears the cache (use with caution in production).

**Plan Forcing**
Directing SQL Server to use a specific execution plan for a query, bypassing optimizer decisions. Can be done via Query Store (`sp_query_store_force_plan`) or plan guides. Useful as a temporary fix for plan regression after a statistics update or version upgrade.

**Point-in-Time Restore**
Restoring a database to its state at an arbitrary moment in time by replaying transaction log backups up to a specific LSN (Log Sequence Number) or timestamp. Requires the FULL recovery model and an unbroken chain of log backups.

**Primary Key**
A constraint designating one or more columns as the unique, non-null identifier for each row. SQL Server enforces uniqueness and NOT NULL; by default it creates a clustered index on the PK columns (though this can be overridden). A table can have only one primary key.

---

## Q

**Query Optimizer**
The component of the SQL Server engine that translates a parsed query tree into an efficient execution plan. The optimizer uses cost-based search: it generates alternative plans, estimates their cost using statistics, and picks the cheapest. It is a "good enough" optimizer — it may not find the globally optimal plan for complex queries, especially under time budget constraints.

**Query Store**
A per-database feature that persists query plans and runtime statistics across server restarts. Enables plan comparison over time, detection of plan regressions, and plan forcing. Activated with `ALTER DATABASE ... SET QUERY_STORE = ON`. Essential for post-upgrade validation and performance troubleshooting.

---

## R

**READ COMMITTED SNAPSHOT (RCSI)**
A database-level option that changes the default READ COMMITTED isolation to use row versioning instead of shared locks. Readers never block writers; writers never block readers. Requires sufficient tempdb space for the version store. The recommended setting for most OLTP workloads — reduces blocking without changing application code.

**Readable Secondary**
An Always On secondary replica configured to accept read-only connections, offloading reporting or analytics queries from the primary. Data is slightly behind the primary (asynchronous lag); consistency is snapshot-level at the time the secondary applies the log record.

**Recovery Model**
A database property controlling how the transaction log is managed and what backup and restore options are available. Three models: SIMPLE (log is truncated automatically at each checkpoint; no log backups, no point-in-time restore), FULL (all transactions logged; log backups enable point-in-time restore), and BULK_LOGGED (minimally logs bulk operations for performance; some point-in-time granularity lost).

**Recursive CTE**
A CTE that references itself, enabling traversal of hierarchical or graph data. Consists of an anchor member (base case) and a recursive member joined with `UNION ALL`. SQL Server enforces a maximum recursion depth (default 100, configurable with `OPTION (MAXRECURSION n)`). Example use: traversing an org chart or bill of materials.

**Referential Integrity**
The guarantee that a foreign key column contains only values that exist in the referenced primary/unique key, or NULL. Enforced by foreign key constraints; can be temporarily disabled with `NOCHECK` for bulk loads (then re-enabled and validated).

**Row Versioning**
SQL Server's mechanism for supporting optimistic concurrency: when a row is modified under a versioning-enabled isolation level (SNAPSHOT or RCSI), the old version is written to tempdb's version store. Readers access the appropriate version without taking shared locks.

**ROW_NUMBER**
A window function that assigns a sequential integer to each row within a window partition, ordered by the ORDER BY clause. `ROW_NUMBER() OVER (PARTITION BY DeptID ORDER BY Salary DESC)` numbers employees within each department by descending salary. Ties get arbitrary but distinct numbers (unlike RANK or DENSE_RANK).

**RPO (Recovery Point Objective)**
The maximum acceptable data loss measured in time — how far back a restored database can be relative to the failure moment. Determined by backup frequency and replication lag. A synchronous Always On replica has RPO of ~0; log shipping to a remote site might have an RPO of 15–60 minutes.

**RTO (Recovery Time Objective)**
The maximum acceptable time to restore service after a failure. Automatic failover in an Always On AG can achieve RTOs of seconds to a few minutes; restoring from backup takes longer depending on database size and network speed.

---

## S

**SARGable (Search ARGument able)**
A predicate that SQL Server can use to seek an index directly, rather than scanning every row. A predicate is SARGable when the indexed column is isolated on one side of the comparison without a function wrapping it. `WHERE LastName = 'Smith'` is SARGable; `WHERE UPPER(LastName) = 'SMITH'` is not (use a computed column or collation instead).

**Scalar Function**
A user-defined function that returns a single value. Scalar UDFs are notoriously bad for performance when used in WHERE clauses or SELECT lists over large sets, because the optimizer often cannot inline them, causing per-row execution. SQL Server 2019+ can inline eligible scalar UDFs automatically (scalar UDF inlining).

**SELECT**
The foundational DML statement for querying data. Logical processing order: FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → TOP/OFFSET-FETCH. Writing SELECT in this mental model helps reason about when predicates, aliases, and aggregates are resolved.

**Selectivity**
The ratio of distinct values to total rows in an index column, expressed as a fraction (or its inverse, cardinality). High selectivity (many distinct values, ratio close to 1) makes an index useful for seeks; low selectivity (few distinct values, e.g., a boolean column) makes seeks inefficient because too many rows match.

**Set-Based Processing**
The SQL paradigm of expressing operations over entire sets of rows rather than row by row. Set-based queries are compiled into optimized execution plans by the query optimizer and are almost always faster than equivalent cursor-based loops. Think in terms of "what set of rows do I want?" rather than "how do I iterate to get them?"

**SNAPSHOT Isolation**
A transaction isolation level in which each transaction sees a consistent snapshot of the database as it existed at the start of the transaction. Readers never block writers; implemented via row versioning in tempdb. Unlike RCSI (which is statement-level), SNAPSHOT isolation provides transaction-level consistency.

**Sparse Column**
A column optimization for tables where the column is NULL for most rows. Sparse columns use no storage for NULL values, saving space when nullability is the norm. They cannot be used with certain data types and have restrictions on indexes.

**sp_executesql**
The preferred system stored procedure for executing dynamic SQL. Accepts the SQL string plus a parameter definition string and parameter values, enabling parameterized dynamic SQL that resists injection and promotes plan cache reuse. Always prefer it over plain `EXEC(@sql)`.

**Statistics**
Metadata objects containing histograms and density vectors describing the distribution of values in one or more columns. The query optimizer relies on statistics to estimate how many rows a predicate will return. Stale or missing statistics are a leading cause of poor query plans. Statistics are updated automatically (with AUTO_UPDATE_STATISTICS ON) or manually with `UPDATE STATISTICS`.

**Stored Procedure**
A named, precompiled collection of T-SQL statements stored in the database and executed by name. Stored procedures support parameters (input and output), encapsulate business logic server-side, can reduce network round-trips, and benefit from plan caching. They do not inherently prevent SQL injection — parameterize inputs rather than concatenating them.

**Subquery**
A query nested inside another query. Can appear in the SELECT list (scalar subquery), FROM clause (derived table), or WHERE/HAVING clause. A *non-correlated* subquery is independent of the outer query and evaluated once; a *correlated* subquery references the outer query and is evaluated per row.

**Surrogate Key**
An artificially generated, meaningless column used as a primary key, typically an identity integer or GUID. Preferred over natural keys for stability (the business attribute can change without cascading FK updates) and join performance (integer joins are cheaper than multi-column string joins). See also: *identity column*.

**Synchronous Replica**
An Always On secondary that must acknowledge receipt and hardening of every log record before the primary commits. Guarantees zero data loss (RPO = 0) on failover but adds latency proportional to round-trip time to the secondary.

---

## T

**Table Variable**
A variable of type TABLE declared with `DECLARE @t TABLE (...)`, scoped to the batch, stored procedure, or function. Unlike temp tables, table variables do not get DDL-level statistics (row count estimate is typically 1), do not participate in transactions (rollback does not undo table variable changes), and cannot be indexed beyond a primary key. Use for small, short-lived result sets.

**Table-Valued Function (TVF)**
A user-defined function that returns a table result set. Inline TVFs (single SELECT statement) are expanded into the calling query like a view and can be optimized freely. Multi-statement TVFs (MSTVF) are black boxes to the optimizer, always estimated at a fixed small row count, and can cause severe cardinality errors on large data.

**TDE (Transparent Data Encryption)**
Encryption of database data files and backups at rest, performed transparently by the SQL Server engine using a database encryption key protected by a certificate or asymmetric key stored in the master database (or Azure Key Vault). No application code changes required; protects against physical media theft. Does not protect data in memory or in transit.

**Temp Table**
A table created in tempdb with a `#` (local, visible to current session and its nested calls) or `##` (global, visible to all sessions) prefix. Temp tables support indexes, statistics, and full transactional semantics. Preferred over table variables for large intermediate result sets because the optimizer can generate accurate statistics-based plans.

**tempdb**
A system database shared by all sessions, recreated on every SQL Server restart. Stores temp tables, table variables, row version stores (for RCSI/SNAPSHOT), sort spills, hash join spills, and internal work tables. tempdb contention (allocation page latches) was a classic bottleneck; mitigated in modern SQL Server versions via multiple data files (one per logical CPU core, up to 8) and trace flag or configuration improvements.

**Three-Valued Logic**
SQL's logic system where any comparison involving NULL yields UNKNOWN (not TRUE or FALSE). A WHERE clause passes a row only when the predicate evaluates to TRUE — UNKNOWN causes the row to be filtered out. This means `NULL = NULL` is UNKNOWN, `NULL <> NULL` is UNKNOWN, and `NOT UNKNOWN` is UNKNOWN. Use `IS NULL` and `IS NOT NULL` to test for NULL explicitly.

**Transaction**
A unit of work that is atomic — either all statements in the transaction succeed and commit, or all are rolled back. Begun with `BEGIN TRANSACTION` (explicit) or automatically per statement (implicit autocommit). Transactions hold locks until COMMIT or ROLLBACK; keep them short to minimize blocking.

**Transaction Log**
A sequential record of every modification made to the database, used for ACID durability and recovery. SQL Server writes log records before applying data page changes (write-ahead logging). The log is also the transport medium for Always On replication and log shipping. Under the SIMPLE recovery model the log is truncated at each checkpoint; under FULL it is truncated only after a log backup.

**Trigger**
A special stored procedure that fires automatically in response to DML (`INSERT`, `UPDATE`, `DELETE`) or DDL events on a table or view. DML triggers access the `inserted` and `deleted` pseudo-tables containing the new and old row images. Triggers add hidden complexity and performance overhead; prefer constraints, computed columns, or application logic where possible.

**T-SQL (Transact-SQL)**
Microsoft and Sybase's proprietary extension of ANSI SQL, adding procedural constructs (variables, IF/ELSE, WHILE, TRY/CATCH), window functions, JSON/XML support, and SQL Server-specific features. T-SQL is the primary language for querying, defining, and managing SQL Server databases.

**TRY/CATCH**
T-SQL's structured error handling construct. Code in the TRY block is monitored; on a runtime error, execution jumps to the CATCH block. Within CATCH, `ERROR_NUMBER()`, `ERROR_MESSAGE()`, and related functions expose the error details. Does not catch severity-20+ (fatal) errors or compile-time errors. Pair with `XACT_STATE()` to detect whether the transaction is committable inside CATCH.

---

## U

**UNION / UNION ALL**
Set operators that combine the result sets of two queries with compatible column lists. `UNION` removes duplicate rows (requires an implicit DISTINCT, adds overhead); `UNION ALL` returns all rows including duplicates and is almost always faster. Columns in each SELECT must match in number and be implicitly convertible.

**Unique Constraint / Unique Index**
A constraint (or index) that prevents duplicate values in one or more columns. Unlike a primary key, a unique constraint allows a single NULL (or multiple NULLs on a filtered unique index). SQL Server implements unique constraints as unique indexes.

---

## V

**View**
A named stored SELECT query that presents as a virtual table. Views encapsulate complexity, enforce column-level security, and simplify client queries. They are not materialized (the definition is expanded at query time) unless created as an *indexed view*. Views cannot contain ORDER BY without TOP or OFFSET-FETCH.

---

## W

**Wait Statistics**
Metrics tracking how long sessions spend waiting for resources: locks (`LCK_M_*`), disk I/O (`PAGEIOLATCH_*`), network (`ASYNC_NETWORK_IO`), CPU scheduling (`SOS_SCHEDULER_YIELD`), memory (`RESOURCE_SEMAPHORE`), and more. `sys.dm_os_wait_stats` (cumulative since restart) and `sys.dm_exec_session_wait_stats` (per session) are the primary sources. Wait statistics are the starting point for SQL Server performance diagnosis.

**Window Function**
A function that computes a value for each row based on a set of rows related to that row (its "window"), without collapsing the result set like an aggregate. Defined with an OVER clause. Categories: ranking (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`), aggregate (`SUM`, `AVG`, `COUNT` with OVER), and analytic (`LAG`, `LEAD`, `FIRST_VALUE`, `LAST_VALUE`).

---

## X

**XML Data Type**
A native SQL Server data type for storing XML documents or fragments, with support for XML Schema Collection validation, XQuery/XPath querying via `.query()`, `.value()`, `.exist()`, and `.modify()` methods, and XML indexes to accelerate those operations.

---

## Z

**Zero-Row Optimization**
Colloquial term for the optimizer detecting that a predicate can never be satisfied (e.g., `WHERE 1 = 0` or a FK column referencing an empty table with certain settings) and short-circuiting the plan to return empty results without scanning. Not a named SQL Server feature but a visible optimizer behavior in execution plans.

---

*Last updated: 2026-06-13. Verify version-specific limits, pricing, and feature availability in the [Microsoft SQL Server documentation](https://learn.microsoft.com/en-us/sql/sql-server/).*
