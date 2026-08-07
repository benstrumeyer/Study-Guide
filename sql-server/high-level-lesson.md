# SQL Server — The Full Ladder, One Lesson

SQL Server is Microsoft's flagship relational database engine — on-premises and in the cloud (Azure SQL Database, Azure SQL Managed Instance) — queried with T-SQL, Microsoft's procedural dialect of SQL. This is a ten-level mini-course that takes you from your first `SELECT` to architecting high-availability systems that survive real failures. By the end you will be able to: model and query relational data correctly; design schemas the engine itself enforces; write set-based analytical T-SQL instead of loops; package logic safely into procedures; design indexes deliberately; read an execution plan and fix the real cause of a bad one; reason about concurrency and diagnose deadlocks; tune a live system using evidence instead of folklore; and design a backup/HA architecture that meets a stated recovery objective and prove it works.

Each level builds on the one before. Early levels (1–3) are about correctness: getting the right answer from the right shape of data. Middle levels (4–5) are about expressiveness and packaging: writing declarative, set-based logic and encapsulating it safely. Levels 6–7 open the engine's internals: how data is stored and how the optimizer decides what to do. Levels 8–9 are about multi-user reality: concurrency and performance at scale. Level 10 is architecture: surviving failure on purpose.

**How to use this lesson:** Read it top to bottom once for the shape of the whole arc, then treat each level as a reference to revisit. Ask questions aloud as you go — for any concept, you should be able to explain *why* it works the way it does, not just recite the syntax. Version-specific limits, pricing, and edition feature lists change frequently — treat any such specifics here as orientation, not gospel; verify against current Microsoft documentation before production decisions.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Understand tables, keys, and NULL; write single-table `SELECT` with filtering, sorting, projection |
| 2 | Novice | Join multiple tables, aggregate with `GROUP BY`/`HAVING`, use subqueries and set operators correctly around NULLs |
| 3 | Novice | Design normalized schemas with correct data types and constraints that enforce business rules |
| 4 | Intermediate | Write CTEs and window functions; think in sets instead of row-by-row cursors |
| 5 | Intermediate | Package logic into procedures/functions with transactions, error handling, and injection-safe parameterization |
| 6 | Advanced | Design clustered/nonclustered/covering indexes deliberately, understanding the read/write trade-off |
| 7 | Advanced | Read execution plans, understand statistics and cardinality estimation, diagnose parameter sniffing |
| 8 | Expert | Reason about ACID, isolation levels, locking, and resolve blocking/deadlocks |
| 9 | Expert | Tune a live system using wait stats and Query Store with a disciplined measure-fix-remeasure methodology |
| 10 | Master | Design backup/HA/DR architecture against an RPO/RTO budget and prove it with real drills |

---

## Level 1 — The Relational Model and Your First Queries

**Capability:** You understand what a relational database is, connect to a SQL Server instance, and write `SELECT` with `FROM`, `WHERE`, and `ORDER BY`, knowing that the database evaluates `WHERE` before `SELECT` even though you write `SELECT` first.

**Cluster:** relational model (tables, rows, columns, keys, NULL); SQL Server family vs T-SQL dialect; connecting via SSMS/Azure Data Studio; core SELECT shape; filtering with comparison, `BETWEEN`, `IN`, `LIKE`; logical evaluation order vs written order.

### Teaching

SQL is **declarative**: you describe the *result* you want, not the steps to get it. `SELECT Name, ListPrice FROM Production.Product WHERE ListPrice > 50 ORDER BY ListPrice DESC` says "give me this shape of data," and the engine — not you — figures out the mechanics. This is the single biggest mental shift for people coming from procedural languages: stop reaching for loops.

A **relational database** stores data in **tables** (relations): a fixed set of named, typed columns (the schema) and any number of rows. Row order is undefined unless you say `ORDER BY` — no guarantee that today's row 3 is tomorrow's row 3. A **primary key** is one or more columns that uniquely identify every row; a **foreign key** in one table refers to another table's primary key, enforcing that relationships stay valid. **NULL** means "unknown/not applicable" — never zero, never empty string, never false. This gives SQL **three-valued logic**: comparisons involving NULL evaluate to UNKNOWN, not TRUE or FALSE, and `WHERE` only keeps rows that are TRUE. `NULL = NULL` is UNKNOWN, so `WHERE Color = NULL` never matches — you must write `IS NULL` / `IS NOT NULL`.

**SQL Server** is Microsoft's engine, shipped on-prem and as Azure SQL Database, Azure SQL Managed Instance, and Azure SQL Edge. All speak **T-SQL** — Microsoft/Sybase's dialect adding procedural constructs (`IF`, `WHILE`, variables), `TRY/CATCH`, window functions, CTEs, and SQL Server-specific syntax like `TOP`, `IDENTITY`, `GETDATE()`. Code from generic SQL tutorials sometimes needs adjustment for T-SQL. Connect via **SSMS** (SQL Server Management Studio — the traditional, heavyweight, Windows-only GUI) or **Azure Data Studio** (a lighter, cross-platform, VS Code-based editor). Sample databases like **AdventureWorks** organize tables into schemas (`Production.Product`, `Sales.SalesOrderHeader`).

The full single-table shape is `SELECT [DISTINCT] columns FROM table WHERE condition ORDER BY column`. The critical trap: **written order ≠ logical evaluation order**. Logically SQL Server processes `FROM → WHERE → SELECT → ORDER BY`. This is why you cannot filter on a column alias in the same query's `WHERE`:

```sql
-- FAILS: alias doesn't exist yet when WHERE runs
SELECT ListPrice * 0.9 AS DiscountedPrice FROM Production.Product WHERE DiscountedPrice < 100;
-- WORKS: repeat the expression
SELECT ListPrice * 0.9 AS DiscountedPrice FROM Production.Product WHERE ListPrice * 0.9 < 100;
```

**Filtering** tools: comparison operators (`=`, `>`, `<>`); `BETWEEN` (always **inclusive** on both ends — `BETWEEN 100 AND 200` includes both); `IN` (cleaner than chained `OR`s, but `NOT IN` with a NULL in the list is a trap covered fully in Level 2); `LIKE` with `%` (zero or more chars) and `_` (exactly one char) — a **leading `%`** (`LIKE '%Bike%'`) forces a full scan because it can't use an index to seek. `AND` binds tighter than `OR`; always parenthesize when mixing them, or you'll silently get the wrong rows.

**Projection**: `SELECT *` is fine for exploration, bad for production — it's fragile to schema changes and over-fetches. Name columns explicitly. Column expressions can be aliased with `AS`. **`ORDER BY`** is the *only* guarantee of row order — it can reference names, aliases, or (less readably) positions; NULLs sort first by default. **`DISTINCT`** removes duplicate rows after projection — a row is a duplicate only if every selected column matches.

**Prove it:** Against AdventureWorks (or WideWorldImporters), write a single-table SELECT that filters, sorts, and projects specific columns — then explain out loud why `WHERE` runs before `ORDER BY` even though you wrote `ORDER BY` last.

---

## Level 2 — Joins, Aggregation, and Set Logic

**Capability:** You join multiple tables correctly (knowing what NULLs on the unmatched side mean), aggregate with `GROUP BY`/`HAVING`, use subqueries safely around NULLs, and combine result sets with the set operators.

**Cluster:** INNER vs LEFT/RIGHT/FULL OUTER joins and unmatched-side NULLs; multi-table joins; `GROUP BY` with `COUNT`/`SUM`/`AVG`/`MIN`/`MAX`; `HAVING` vs `WHERE`; `DISTINCT`; subqueries (scalar, IN, EXISTS, correlated); `UNION`/`UNION ALL`/`INTERSECT`/`EXCEPT`; three-valued logic and NULL pitfalls.

### Teaching

Mentally, every join starts from a **Cartesian product** — every row of A paired with every row of B — filtered down to pairs where the `ON` condition is TRUE. The optimizer never literally does this (it picks hash/merge/nested-loop physically), but this mental model correctly predicts every join type's output.

**INNER JOIN** keeps only pairs where `ON` is TRUE on both sides — unmatched rows on either side vanish. **LEFT OUTER JOIN** preserves every row from the left table; unmatched right-side columns become NULL. This is what you reach for when "customers with zero orders should still appear." **RIGHT OUTER JOIN** is the mirror image — most people just flip the table order and use LEFT for readability. **FULL OUTER JOIN** preserves both sides, NULLs filling whichever side lacks a match — useful for reconciliation ("show me everything from both tables and flag the gaps"). **CROSS JOIN** is an explicit Cartesian product, rarely intentional in OLTP.

**Three-valued logic** governs everything here. `WHERE BookID <> 42` silently drops rows where `BookID` is NULL, because `NULL <> 42` is UNKNOWN, not TRUE — if you want those rows too you must add `OR BookID IS NULL`. This applies in `WHERE`, `HAVING`, `JOIN ON`, `CASE WHEN`, `CHECK` constraints — everywhere.

**`GROUP BY`** collapses rows sharing grouping-column values into one row per group; every SELECT column must be either grouped or aggregated — SQL Server enforces this strictly. `COUNT(*)` counts rows (NULLs included, because it's counting the row, not a value); `COUNT(column)` counts non-NULL values; `SUM`/`AVG`/`MIN`/`MAX` all skip NULLs, and critically **`AVG`'s denominator is the count of non-NULL values**, not all rows. **`HAVING` filters groups after aggregation; `WHERE` filters rows before.** Putting an aggregate condition in `WHERE` is a hard SQL Server error. After a `LEFT JOIN`, always aggregate `COUNT(joined_table.key)` rather than `COUNT(*)` if you want "zero" for unmatched rows — `COUNT(*)` counts the (NULL-padded) row itself as 1.

**Subqueries**: a **scalar subquery** returns one row/one column and can be used anywhere a value is valid, but may re-execute per outer row — expensive at scale (window functions, Level 4, are usually the better answer). An **IN subquery** tests list membership. An **EXISTS subquery** is **correlated** (references the outer query) and tests only for the presence of any row — it short-circuits and is generally the safer choice.

**The most important gotcha in this lesson:** `IN`/`EXISTS` are *not* equivalent when NULLs are possible in the subquery. `NOT IN (SELECT ... )` expands to a chain of `<>` ANDed together; if that subquery ever returns a NULL, one leg becomes UNKNOWN, `UNKNOWN AND anything` is not TRUE, and **the entire query returns zero rows** — for every candidate value, not just the NULL one. This is called **NULL poisoning**. `NOT EXISTS` doesn't have this problem, because a NULL in the subquery simply never matches any specific outer value, so it doesn't sabotage the whole predicate. **Rule of thumb: whenever the subquery's column could contain NULL, use `EXISTS`/`NOT EXISTS`, not `IN`/`NOT IN`.**

**Set operators** combine two SELECTs of matching shape. `UNION` deduplicates (costs a sort/hash — expensive); `UNION ALL` keeps everything and is almost always faster — default to `UNION ALL` unless you specifically need dedup. `INTERSECT` returns rows in both sides; `EXCEPT` returns rows in the first but not the second. Notably, `INTERSECT`/`EXCEPT` treat NULLs as equal to each other for dedup purposes — one of the rare places SQL breaks from strict three-valued logic.

**Prove it:** Write a report query joining three-plus tables, grouping/aggregating, filtering groups with `HAVING`, correctly handling unmatched rows — then demonstrate with `EXISTS` vs `IN` why one returns different results when NULLs are present.

---

## Level 3 — Schema Design, Data Types, and Constraints

**Capability:** You design tables with DDL, choose data types deliberately, and enforce every business rule with the right constraint — not application code.

**Cluster:** DDL (`CREATE`/`ALTER`/`DROP`); data type choice (integer families, decimal vs float, varchar vs nvarchar, date/time types); primary keys, foreign keys, UNIQUE, CHECK, DEFAULT, NOT NULL; IDENTITY and sequences; normalization (1NF–3NF) and deliberate denormalization; surrogate vs natural keys; INSERT/UPDATE/DELETE.

### Teaching

**DDL** (`CREATE`/`ALTER`/`DROP TABLE`) is the language of structure, distinct from **DML** (`SELECT`/`INSERT`/`UPDATE`/`DELETE`), which works with rows. DDL auto-commits in SQL Server — no implicit transaction wraps it. The core insight of this level: **the database engine is the only code path that sees every write, without exception.** Application-only validation gets bypassed by batch imports, second applications, or a 2 a.m. manual fix. Constraints are enforcement that cannot be bypassed.

**Data types** matter beyond storage — they define what's *legal*. Integer families: `TINYINT`(0–255)/`SMALLINT`/`INT`(default choice)/`BIGINT`(counts above ~2 billion). `DECIMAL(p,s)` is exact — use it for money and anything where rounding error is unacceptable; `FLOAT`/`REAL` are IEEE 754 approximations (`0.1 + 0.2 ≠ 0.3`) — never use for currency. `VARCHAR(n)` stores non-Unicode bytes; `NVARCHAR(n)` stores Unicode via UTF-16 at roughly double the storage — use `NVARCHAR` whenever multiple languages or uncontrolled external input are possible. `VARCHAR(MAX)`/`NVARCHAR(MAX)` (~2GB) should be reserved for genuine document text — they can't be indexed directly. Date/time: prefer `DATETIME2(n)` over the legacy `DATETIME` (wider range, higher precision, smaller at low precision); use `DATE` when there's truly no time component; use `DATETIMEOFFSET` when you must record time zone. Never store dates as `VARCHAR` — you lose sort order and date arithmetic and admit invalid strings. `BIT` is SQL Server's boolean-equivalent (0/1/NULL), packed 8-to-a-byte — prefer it over `CHAR(1)` 'Y'/'N' flags.

**Primary keys** uniquely identify rows; SQL Server auto-creates a unique index and rejects duplicate/NULL key inserts. **Surrogate keys** (meaningless generated integers/GUIDs) are generally preferred as the physical PK/FK columns over **natural keys** (real-world unique data like email) because they're stable, compact, and cheap to join — enforce the natural key's uniqueness separately with a `UNIQUE` constraint. **IDENTITY(seed, increment)** auto-generates sequential integers; retrieve the value with `SCOPE_IDENTITY()` (not `@@IDENTITY`, which can return a value from a trigger-fired insert on a different table, not necessarily what you just inserted). Deleted IDENTITY values are never reused — this is correct, not a bug: stale references elsewhere shouldn't silently point to a new row. **SEQUENCE** is a standalone, more flexible number generator decoupled from any one table.

**Foreign keys** enforce referential integrity: reject a child insert whose FK value doesn't exist in the parent, and reject a parent delete that would orphan children (unless cascades are configured). `ON DELETE CASCADE`/`SET NULL` can ripple silently through many rows — use with care. **UNIQUE** constraints prevent duplicates but (by SQL Server convention) allow multiple NULLs, since NULL means unknown and two unknowns aren't considered equal. **CHECK** constraints encode business rules directly (`CHECK (Quantity > 0)`) and run on every insert/update; crucially, if the expression evaluates to NULL (an operand is NULL) the row is **accepted** — the "NULL loophole" — and CHECK constraints cannot call non-deterministic functions like `GETDATE()`. **DEFAULT** constraints supply a value when an INSERT omits a column, making schema evolution painless (add a `NOT NULL` column with a `DEFAULT` to an existing table without rewriting every insert).

**Normalization** organizes a schema so each fact lives exactly once. **1NF**: atomic column values, no repeating groups (no comma-lists, no `Phone1/Phone2/Phone3`), every row uniquely identifiable. **2NF** (only relevant with composite keys): every non-key column depends on the *whole* key, not part of it. **3NF**: every non-key column depends *directly* on the key, not transitively through another non-key column (an `Orders` table storing `CustomerCity` — which depends on `CustomerID`, not `OrderID` — violates 3NF; move it to `Customers`). **Deliberate denormalization** is a legitimate trade-off, not a mistake, when done for read performance (pre-joined reporting tables), historical accuracy (storing `UnitPrice` at time of purchase even as the current price changes), or simplified application logic — document it explicitly when you do it.

**Prove it:** Design and create a 3–5 table normalized schema from a real spec, enforce every business rule with the right constraint, and write a CHECK and a foreign key that reject bad data on insert.

---

## Level 4 — Advanced T-SQL: Window Functions, CTEs, and Set-Based Thinking

**Capability:** You express complex analytics — running totals, per-group ranks, hierarchical traversal — as single declarative queries instead of row-by-row loops, and you can articulate why the set-based version wins on both clarity and speed.

**Cluster:** CTEs and recursive CTEs; window functions with `OVER(PARTITION BY / ORDER BY)`; ranking functions (`ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`); aggregate/offset windows (running totals, `LAG`/`LEAD`); framing (`ROWS` vs `RANGE`); `APPLY` (CROSS/OUTER); `PIVOT`/`UNPIVOT`; `MERGE` and its caveats; set-based vs cursor thinking.

### Teaching

A **CTE** (Common Table Expression) is a named subquery scoped to the statement immediately following its `WITH` block. SQL Server does **not** materialize it — it's inlined at each reference point, which matters: if you reference the same expensive CTE twice, it may execute twice. Multiple CTEs chain with commas, each able to reference earlier ones — this replaces nested "Russian doll" subqueries with a readable, named sequence of steps.

**Recursive CTEs** reference themselves to walk hierarchies (org charts, bill-of-materials) with an anchor member (base case) and a recursive member joined by `UNION ALL`, iterating until no new rows appear. `MAXRECURSION` (default 100) guards against infinite loops on cyclic data — validate acyclicity or add explicit cycle-detection (a `Path` column checked with `NOT LIKE`) before raising or removing the limit.

**Window functions** compute a value per row across a related "window" *without collapsing rows*, unlike `GROUP BY`. The `OVER(...)` clause has three optional parts: `PARTITION BY` (independent groups, restarting the function per group — like GROUP BY but non-collapsing), `ORDER BY` (logical sequence within the partition — required for ranking/offset functions), and a **frame specification** (which rows relative to current participate). Omit `PARTITION BY` and the whole result set is one partition; omit the frame with an `ORDER BY` present and SQL Server defaults to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` — a default with a real trap (below).

**Ranking functions** all require `ORDER BY` in `OVER`: `ROW_NUMBER` assigns unique sequential integers (arbitrary tiebreak, no gaps) — the classic dedup tool (`ROW_NUMBER() OVER (PARTITION BY key ORDER BY preferred_date DESC)`, filter to `rn = 1`). `RANK` gives ties the same rank *with* a gap afterward; `DENSE_RANK` gives ties the same rank with *no* gap; `NTILE(n)` buckets rows into n roughly equal groups.

**Aggregate windows**: any of `SUM`/`COUNT`/`AVG`/`MIN`/`MAX` becomes a window function by adding `OVER`. `SUM(x) OVER (PARTITION BY p)` (no `ORDER BY`, no frame) sums the whole partition per row; `SUM(x) OVER ()` sums the whole result set. **Frame** matters enormously: `ROWS` counts physical rows positionally (`ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` for a running total); `RANGE` is logical — it groups all rows *tied* on the ORDER BY value with the current row. This means an unqualified `SUM(x) OVER (ORDER BY date)` running total will jump to the same value for every row sharing a date, because RANGE's default frame lumps ties together. **Always write an explicit `ROWS` frame for running totals.** `LAG`/`LEAD(expr, offset, default)` reach backward/forward within the partition — always supply the default explicitly to avoid surprise NULLs at partition edges. `LAST_VALUE`'s default frame stops at the current row (so it just returns the current row!) — you must explicitly frame `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` to get the true last value.

**`APPLY`** (`CROSS APPLY`/`OUTER APPLY`) lets a subquery in `FROM` reference columns from the left table — something a regular `JOIN` cannot do. `CROSS APPLY` behaves like `INNER JOIN` (excludes left rows with no match); `OUTER APPLY` behaves like `LEFT JOIN` (keeps them, NULL-padded). Classic use: a parameterized "top N per group" (`CROSS APPLY (SELECT TOP 3 ... WHERE CustomerID = c.CustomerID)`).

**`PIVOT`** rotates row values into columns with an aggregate (`FOR Quarter IN ([Q1],[Q2],[Q3],[Q4])`) — the column list must be a static literal list; runtime-determined columns need dynamic SQL. `UNPIVOT` reverses this. **`MERGE`** performs INSERT/UPDATE/DELETE against a target in one statement based on a source join — elegant-looking but carries a documented race condition under concurrent inserts (two sessions can both evaluate `WHEN NOT MATCHED` and both insert, causing a PK violation); prefer explicit `UPDATE`/`INSERT` in a transaction for high-concurrency systems, and never use `MERGE` when the source could produce duplicate matches to the same target row.

**Set-based thinking vs cursors**: a cursor processes rows one at a time in a procedural loop, holding state in variables across iterations. The window-function equivalent computes the same result in one declarative expression. Set-based wins because: the optimizer can parallelize it; it's a single round-trip instead of many; there's no hidden mutable state to get wrong; and it directly expresses intent. Cursors aren't *categorically* wrong (some DDL-per-object tasks genuinely need them), but the reflex should always be "can this be a join, a window function, or a set operation?" — nine times out of ten, yes.

**Prove it:** Replace a cursor or self-join hack with a single set-based query that computes a running total and a per-group rank in one pass, and explain why it's both clearer and faster.

---

## Level 5 — Programmability: Stored Procedures, Functions, Triggers, and Error Handling

**Capability:** You package multi-statement units of work into transactional, parameterized, plan-cached server objects that either fully succeed or leave the database exactly as found.

**Cluster:** stored procedures (parameters, output params, return codes); scalar vs table-valued functions and their performance traps; views and indexed views; triggers (AFTER vs INSTEAD OF); variables, control flow, temp tables vs table variables; `TRY/CATCH` and `THROW`; transactions inside procs; parameter sniffing (introductory); `SET NOCOUNT`; injection-safe parameterization.

### Teaching

A **stored procedure** is compiled once (parse → algebrize/bind → optimize → compile) and cached under a key derived from its object ID — every subsequent call, regardless of parameter values, reuses that plan unless something invalidates it. This is why procs are more **plan-cache-friendly** than concatenated ad-hoc SQL strings: `WHERE CustomerID = 1` and `WHERE CustomerID = 2` as raw strings are *different cache entries*; a parameterized proc call is always the same cache key.

**Parameter sniffing** is the mechanism (and, sometimes, the problem) where the plan cached on first execution is optimized for *that call's* parameter values. If the first caller is an outlier (a whale customer, an unusually wide date range), everyone else inherits a plan tuned for the wrong shape of data. Introduced here; Level 7 teaches full diagnosis from execution plans, and fixes include `OPTION (RECOMPILE)`, `OPTIMIZE FOR`, or splitting the proc.

**Scalar functions** return one value; historically SQL Server executed them once per row in a correlated loop, a black box the optimizer couldn't parallelize or inline (SQL Server 2019+ introduced eligibility-gated **scalar UDF inlining**, but non-eligible functions still serialize). An **inline table-valued function (iTVF)** — a single `SELECT` — is inlined like a view, fully optimizable, and is the preferred pattern for reusable query logic. A **multi-statement TVF (mTVF)** populates a declared table over several statements; the optimizer can't see inside and assumes a small fixed row count — a plan disaster waiting to happen on large results. Avoid mTVFs on hot paths.

**Triggers**: an **AFTER trigger** fires after the DML statement and constraint checks complete, within the same still-open transaction — if it raises or rolls back, the whole triggering statement rolls back too. An **INSTEAD OF trigger** fires *in place of* the DML — this is how a non-updatable view becomes writable, by routing the INSERT/UPDATE/DELETE to base tables. Critically, **triggers fire once per statement, not once per row** — `inserted`/`deleted` are full tables that may hold thousands of rows; a trigger written with `SELECT TOP 1 FROM inserted` silently corrupts data on multi-row DML.

**`TRY/CATCH`**: severity-11+ errors jump control to `CATCH`; severity 20+ severs the connection and can't be caught. Inside `CATCH`, `XACT_STATE()` tells you what's safe: **1** = open and committable, **-1** = open but doomed (you *must* roll back — attempting commit errors), **0** = no transaction. The standard pattern always checks this before deciding: `IF XACT_STATE() <> 0 ROLLBACK TRANSACTION`. `THROW` (2012+) re-raises the original error with its metadata intact and is preferred over the older, more flexible-but-lossier `RAISERROR`.

**Temp tables (`#t`)** vs **table variables (`@t`)**: temp tables get real statistics the optimizer can use for row-count estimates and are rolled back with an enclosing transaction; table variables get no useful statistics (assumed ~1 row), are not rolled back on `ROLLBACK` (a subtlety that can be a feature or a silent bug), and are scoped tighter. Use temp tables for anything with meaningful row counts; table variables only for small, short-lived sets.

**`SET NOCOUNT ON`** suppresses the "N rows affected" messages SQL Server sends after every DML statement — necessary for ORMs/older drivers that misread multi-message streams, and reduces network chatter. It does *not* affect `@@ROWCOUNT`. **Injection safety**: never concatenate user input into an executed string. A parameterized procedure is immune because parameter values are bound as typed data, never interpreted as SQL syntax. When dynamic SQL is genuinely required (runtime table/column names), use `sp_executesql` with a typed parameter list — not `EXEC(@string)` — which also keeps the plan cache reusable; wrap runtime object names in `QUOTENAME()` and validate them against the system catalog for defense in depth.

**Prove it:** Write a stored procedure performing a multi-statement unit of work inside a transaction with `TRY/CATCH` and a clean rollback path, and demonstrate why a parameterized proc is both safer and more plan-cache-friendly than concatenated dynamic SQL.

---

## Level 6 — Indexes: Clustered, Nonclustered, and Covering

**Capability:** You take a query doing a scan with lookups, design a covering nonclustered index that turns it into a single seek, measure the before/after logical reads, and can articulate the write penalty you just accepted.

**Cluster:** physical storage (pages/extents, heaps vs clustered index); the B-tree; clustered index = table order; nonclustered indexes, key columns vs INCLUDE (covering); seek vs scan vs lookup; selectivity and SARGability; composite index column order; fill factor and fragmentation; filtered indexes; write/storage cost of every index.

### Teaching

SQL Server stores everything in fixed **8 KB pages**; eight contiguous pages form a 64 KB **extent**. Every index is a **B-tree**: a root page, zero-or-more intermediate levels, and leaf pages where data lives. It's *balanced* — every leaf is equidistant from the root — giving predictable, logarithmic (typically 2–4 page reads) lookup cost regardless of table size.

A **heap** is a table with no clustered index — rows in arbitrary physical order, located via an 8-byte Row ID (RID). A **clustered index** physically reorders the table into a B-tree sorted by its key — the leaf level *is* the table. There's only one per table (one physical arrangement possible), and range queries on that key are efficient because matching rows sit on contiguous pages. **Clustered key choice matters enormously**: it's carried as the row locator inside *every* nonclustered index, so a wide key bloats all of them, and a non-sequential key (random GUID) causes constant page splits because inserts land randomly throughout the tree rather than at the end. Prefer narrow, monotonically increasing keys (identity integers) unless you have a strong reason otherwise.

A **nonclustered index** is a separate B-tree containing chosen key columns plus a row locator (the clustered key, or a RID if the table is a heap). Finding a row via a nonclustered index and then needing more columns means walking *back* to the clustered index — a **key lookup** (or **RID lookup** on a heap) — a separate, essentially random I/O per row. A query seeking 500 rows via a nonclustered index but then performing 500 key lookups can be slower than just scanning the table.

**Key columns** (in the `ON` clause) appear at every B-tree level and determine sort order and seek eligibility; **INCLUDE columns** appear only at the leaf, adding no sort benefit but making data available once the leaf is reached — this is exactly what a **covering index** is: a nonclustered index whose leaf contains everything the query needs, eliminating the key lookup entirely.

**Seek vs scan**: a seek navigates the B-tree directly to matching pages — cheap for selective predicates. A scan reads every leaf page — appropriate when a large fraction of rows match, when no useful index exists, or when the optimizer's cost model says lookup overhead would exceed scan cost. **Selectivity** is how many rows a predicate eliminates; high selectivity favors seeks. **SARGability** ("Search ARGument-able") means the indexed column sits alone on one side of a comparison — `WHERE LastName = 'Smith'` is SARGable; `WHERE YEAR(OrderDate) = 2024` is **not**, because wrapping a column in a function forces per-row evaluation and kills the seek even with a perfect index present. Fix by rewriting: `WHERE OrderDate >= '2024-01-01' AND OrderDate < '2025-01-01'`.

**Composite index column order** is critical: an index on `(CustomerId, OrderDate)` sorts first by CustomerId, then by OrderDate *within* each CustomerId — a query filtering only OrderDate can't seek, because OrderDate values scatter across the whole index. Rule: **equality predicates first, range predicates last**, most-selective equality columns leading.

**Fill factor** (0–100) controls how full leaf pages are built initially — leaving headroom reduces expensive **page splits** on insert-heavy workloads at the cost of more storage and larger scans; there's no universal right answer, only observed workload. **Fragmentation** (logical: pages out of order; density: pages mostly empty after splits) degrades sequential I/O and is addressed with `ALTER INDEX ... REBUILD`/`REORGANIZE`. A **filtered index** carries a `WHERE` clause baked into its definition, indexing only a subset — smaller, cheaper, ideal for predictable subsets like "active" or "pending" rows, though it only helps queries whose predicate the optimizer can prove matches at compile time.

**The write cost**: every nonclustered index is another B-tree that every INSERT/UPDATE/DELETE must also maintain. Ten indexes means eleven B-trees updated per insert. Create indexes for measured query patterns, not speculatively — every index is a bet that read savings outweigh write cost for *your* workload.

**Prove it:** Take a slow query doing a clustered index scan with key lookups, design a covering nonclustered index that turns it into a single seek, and measure the before/after logical reads — while explaining the write penalty you just accepted.

---

## Level 7 — The Query Optimizer, Execution Plans, and Statistics

**Capability:** You capture an actual execution plan, find the operator where estimated rows diverge sharply from actual rows, trace it to stale/missing statistics or a bad sniffed plan, and fix the root cause.

**Cluster:** cost-based optimizer (logical → physical plan); estimated vs actual plans; common operators (seeks, scans, nested loops/merge/hash joins, sorts, spools, parallelism); statistics and cardinality estimation; plan cache and reuse; parameter sniffing revisited; reading warnings critically.

### Teaching

The optimizer's pipeline: **parse** (syntax → parse tree) → **algebrize/bind** (resolve names, produce a logical tree of operations with no physical commitment) → **optimize** (the expensive step — explore alternative physical plans, cost each using statistics-derived **cardinality estimates**, stop at "good enough" or search-budget exhaustion) → **execute** (the iterator/"Volcano" model — each operator's `GetNext()` pulls from its children). The chosen plan is cached.

The cost model needs **statistics**: each statistics object holds a **histogram** (up to 200 steps describing value distribution for a leading column) and a **density vector** (average selectivity for column combinations, used when the optimizer can't see a literal value). `WHERE OrderDate > 'X'` consults the histogram; `WHERE CustomerId = @id` typically consults the density vector. Two **cardinality estimator (CE) versions** exist (legacy vs 2014+), selected by database compatibility level — some post-upgrade "regressions" are CE model changes, not data changes.

**Parameter sniffing** (revisited): the optimizer compiles using the *actual* parameter values at first execution — good when representative, catastrophic when the first call is an outlier (a plan built for 2 million rows reused for 3, or vice versa).

**Join algorithms**: **Nested Loops** — for each outer row, probe the inner once; cost scales `outer_rows × inner_probe_cost`; great when outer is small and inner has a supporting index, terrible when both sides are large. **Merge Join** — both inputs must be sorted on the join key, then zipped in one pass; excellent for large pre-sorted inputs, but an added Sort operator can dominate cost if inputs aren't already ordered. **Hash Join** — builds a hash table from the smaller input, probes with the larger; no sort needed, but an underestimated build side **spills to tempdb**, which is catastrophically slow.

Key operators to recognize: Clustered/Nonclustered Index Seek (fast, targeted) vs Scan (reads everything); **Key/RID Lookup** (expensive per-row round-trip); **Sort** (blocks the pipeline — must consume all input first); **Hash Match** (watch for spill warnings); **Compute Scalar** (can hide implicit conversions); **Adaptive Join** (2017+, runtime switch between nested loops and hash based on actual rows). Plan **warnings** to hunt for: implicit conversion (mismatched types force a cast, often killing a seek), spill to tempdb, missing-index suggestions (treat as leads, never prescriptions — they ignore write cost and other queries), residual predicates (couldn't be pushed into the seek, applied row-by-row after).

**The diagnostic workflow**: capture the actual plan (`Ctrl+M` in SSMS, or pull cached plans via `sys.dm_exec_query_stats` + `sys.dm_exec_query_plan`) → find the operator with the largest **estimated-vs-actual row divergence** (10x is a flag, 1000x is a fire) → trace backward (right-to-left in SSMS) to the leaf operator where the error originated, since everything downstream inherits it → inspect statistics directly with `DBCC SHOW_STATISTICS ... WITH HISTOGRAM`, checking `modification_counter` (staleness) and `rows_sampled` vs `rows` (sampling adequacy) → if it's a proc, check `<ParameterList>` in the plan XML for `ParameterCompiledValue` vs `ParameterRuntimeValue` divergence (sniffing) → fix the *root cause*: `UPDATE STATISTICS ... WITH FULLSCAN` for staleness, `CREATE STATISTICS` for a missing column stat, `sp_recompile` for a transient bad sniffed plan, `OPTIMIZE FOR UNKNOWN`/proc splitting for a structural sniffing problem, matching types (never casting the indexed column side) for implicit conversion, filtered statistics for skewed data the density estimate misrepresents.

**Prove it:** Capture the actual execution plan for a problem query, find the operator where estimated rows diverge sharply from actual, trace it to stale/missing statistics or a bad sniffed plan, and fix the root cause rather than the symptom.

---

## Level 8 — Transactions, Isolation Levels, Locking, and Concurrency

**Capability:** You reproduce a blocking chain and a deadlock, read a deadlock graph to identify the victim and resource cycle, and resolve it by access ordering, indexing, or moving to an optimistic isolation level — justifying the tempdb cost.

**Cluster:** ACID and transaction scope; the four concurrency phenomena; the six isolation levels (pessimistic READ UNCOMMITTED–SERIALIZABLE, optimistic RCSI/SNAPSHOT); locking granularity and modes; blocking vs deadlocks; lock escalation; long-running transaction cost; choosing an isolation level.

### Teaching

Every statement runs inside a transaction whether you ask or not: **autocommit** (default — each statement its own transaction), **explicit** (`BEGIN TRAN`...`COMMIT`/`ROLLBACK`, holding locks the whole time), **implicit** (rarely used, easy source of accidental long-open transactions). **ACID**: Atomicity (all-or-nothing), Consistency (constraints/triggers/FKs always fire together), Isolation (concurrent transactions see each other only as much as the level permits), Durability (write-ahead logging ensures commits survive crashes).

**Four concurrency phenomena**, each prevented by a different isolation strength: **dirty read** (reading another transaction's uncommitted write — possible only at READ UNCOMMITTED); **non-repeatable read** (re-reading a row within one transaction and getting a different value because another transaction committed a change between reads); **phantom read** (a range query re-run within one transaction returns new rows another transaction inserted); **lost update** (two transactions read-modify-write the same value; the second write silently clobbers the first).

**The six levels**: READ UNCOMMITTED takes no shared locks (all four phenomena possible — `NOLOCK`'s underlying level); READ COMMITTED (the **default**) takes-and-immediately-releases shared locks (blocks dirty reads, allows the rest); REPEATABLE READ holds shared locks until transaction end (blocks non-repeatable reads too, phantoms still possible); SERIALIZABLE uses **key-range locks** covering existing rows *and the gaps between them*, blocking all four phenomena at maximal blocking cost; **RCSI** (READ COMMITTED SNAPSHOT — a *database-level* setting) replaces read locking with row-versioning from tempdb — readers never block writers, writers never block readers, but non-repeatable reads/phantoms remain possible (statement-level consistency); **SNAPSHOT** (a *per-session* level) gives each transaction a consistent point-in-time view from `BEGIN TRAN`, blocking phantoms and non-repeatable reads too, but conflicting writes are detected at commit time (error 3960, must retry).

**Locking mechanics**: **Shared (S)** locks for reads (multiple sessions can co-hold); **Update (U)** — an intermediate mode preventing the classic S-to-X escalation deadlock; **Exclusive (X)** for writes, incompatible with everything, held to transaction end; **Intent locks (IS/IU/IX)** placed on parent objects (table/page) signaling intent to lock finer-grained below, letting other sessions detect conflicts without inspecting every row. Locking defaults to row-level granularity. **Lock escalation** promotes many fine-grained locks to one table-level lock past a threshold (~5,000) to save memory — killing concurrency for everyone else against that table; mitigate by batching large operations into smaller chunks with brief pauses.

**Blocking** is normal — B waits for a lock A holds, and resolves when A commits/rolls back. It becomes a problem when chains form or waits are excessive; always diagnose starting from the **head of the chain** (walk `blocking_session_id` up to 0), not the waiting session. **Deadlock** is blocking with a *cycle* — A holds R1 wants R2, B holds R2 wants R1, neither can proceed. SQL Server's deadlock monitor detects the cycle (seconds), picks the cheapest-to-rollback session as **victim** (tunable with `DEADLOCK_PRIORITY`), kills it with error 1205, lets the survivor continue. The **deadlock graph** (captured automatically in the `system_health` extended event session, XML, viewable as a diagram in SSMS) shows process nodes, resource nodes, hold/wait arrows, and marks the victim — always diagnose from this evidence, never speculation.

The **tempdb version store** backs both optimistic levels: modifying a row writes the old version to tempdb, live rows carry a pointer back. Consequences: tempdb I/O rises with update rate and open-snapshot duration; every row grows 14 bytes for the version pointer once either level is enabled; a rogue long-running snapshot transaction can balloon the version store because its old versions can't be cleaned up until it closes.

**Resolution playbook**: (1) **consistent access order** — always touch resources in the same order across all callers, so the cycle can't form; (2) **index the predicate** — scans lock far more rows than seeks, so a covering index reduces contention; (3) **enable RCSI** for OLTP workloads to eliminate most reader-writer conflicts (`ALTER DATABASE ... SET READ_COMMITTED_SNAPSHOT ON`); (4) **move long reads to SNAPSHOT isolation** so a ten-minute report doesn't block writers for its duration.

**Prove it:** Reproduce a blocking chain and a deadlock with two sessions, capture the deadlock graph to identify the victim and resource cycle, resolve it via access order/indexing/optimistic isolation, and justify the tempdb cost.

---

## Level 9 — Performance Tuning at Scale: Partitioning, Query Store, and Methodology

**Capability:** You profile a workload using wait stats and Query Store, identify the single highest-impact problem, apply one targeted fix, and prove the improvement with before/after metrics on the real workload.

**Cluster:** disciplined tuning methodology (measure → find bottleneck → fix biggest one → re-measure); wait statistics; Query Store for tracking regressions and forcing plans; DMVs for top resource-consuming queries; index/statistics maintenance strategy; partitioning (function/scheme, switching, alignment) and its limits; tempdb contention; resource bottleneck triage; avoiding cargo-cult optimization.

### Teaching

**The methodology, non-negotiable**: (1) what is the server waiting on — wait stats, the vitals; (2) which queries are responsible for the most resource consumption — Query Store/DMVs, the imaging; (3) which one changed recently or is clearly wrong — the lesion. Only then touch anything, fix the *single* highest-leverage problem, and re-measure the whole workload — never just the one query in isolation. Skipping straight to "the query someone complained about" is the single most common tuning mistake; that query is often not even in the top 10 by actual load.

**Wait statistics** (`sys.dm_os_wait_stats`) accumulate every time a thread can't immediately get a resource. Map top wait types to resource categories: `PAGEIOLATCH_*` → IO-bound (disk reads/writes); `SOS_SCHEDULER_YIELD` → CPU-bound; `LCK_M_*` → blocking (Level 8); `RESOURCE_SEMAPHORE` → memory grant contention (large sorts/hash joins); `PAGELATCH_*` on tempdb pages → tempdb allocation contention; `WRITELOG` → transaction log IO saturated; `CXPACKET` → parallelism overhead, usually a *symptom* of a large scan compensated by parallelism, not a root cause itself. Filter out benign idle waits (`SLEEP_TASK`, etc.) before drawing conclusions — SQL Server idles a lot.

**Query Store** (2016+) is a per-database, always-on flight recorder: every distinct query text, every distinct plan for it, and aggregated runtime stats per plan per interval. It enables **plan regression detection** (a stat update or recompile made the plan worse — Query Store shows exactly when and lets you **force** the prior plan as a temporary bridge while you fix root cause) and **top resource consumer** ranking (sort by total CPU/IO across all executions — this, not the single slowest execution, is what actually matters). Without Query Store, `sys.dm_exec_query_stats` joined to `sys.dm_exec_sql_text`/`sys.dm_exec_query_plan` gives the live plan-cache view, but it resets on cache eviction.

**Index and statistics maintenance are separate concerns.** Statistics staleness (auto-update thresholds can lag badly on huge tables — a 100M-row table might not auto-refresh until 2M rows changed) directly causes bad plans and is almost always worth fixing. Fragmentation is often overhyped — on fast modern storage it may not be measurably slow at all. Profile both before blindly scheduling `ALTER INDEX ALL ... REBUILD` on everything every weekend; that burns IO, bloats the log, and disrupts batch windows for a problem that may not exist.

**Partitioning** splits a table across filegroups by a range function on a column (usually date): a **partition function** defines boundaries, a **partition scheme** maps partitions to filegroups, the table/index is created `ON` the scheme. The real payoffs are **partition elimination** (queries filtering on the partition key skip irrelevant partitions entirely) and **partition switching** (`ALTER TABLE ... SWITCH PARTITION` — a metadata-only, near-instant archive/load operation, vastly cheaper than a row-by-row `DELETE`). **It is cargo cult** when: the table fits in buffer pool anyway (no IO to save); queries don't filter on the partition key (they still touch every partition); the key has low cardinality; you partitioned to "manage data" with no measured query problem; or indexes aren't **aligned** to the same scheme (blocking switching). Test: can you show a *specific* query or maintenance operation gets measurably faster? If not, don't.

**tempdb contention** shows up two ways: **allocation page contention** (`PAGELATCH_EX` on tempdb pages 1/2/3 — every temp object creation updates allocation bitmaps, serializing under concurrency; fix with multiple equal-sized tempdb data files, roughly one per logical core up to eight) and **version store growth** (snapshot isolation's tempdb footprint ballooning under long-running transactions — Level 8's cost made concrete).

**The workflow**: baseline wait stats over a representative window (delta, filtered) plus top-consumer queries → pick **one** target in the top 5 by total consumption that's either clearly wrong or has regressed → diagnose its plan for estimate/actual skew, key lookups, implicit conversions, spills → apply exactly one fix (index / plan force / stats update / rewrite / partition) → re-measure the *whole workload's* wait-stat delta and the target query's metrics → if the query improved but total wait time didn't move, you fixed the wrong thing — return to step 1 → document and repeat.

**Prove it:** Profile a workload using wait stats and Query Store, identify the single highest-impact regression or hot query, apply one targeted fix, and prove the improvement with before/after metrics on the real workload — not just on one query in isolation.

---

## Level 10 — High Availability, Disaster Recovery, and Platform Architecture

**Capability:** You design for a stated RPO/RTO budget — recovery model, backup schedule, Always On topology — and *prove* it works with an actual point-in-time restore and a failover drill.

**Cluster:** recovery models (simple/full/bulk-logged) and the transaction log; backup types (full/differential/log) and restore sequences; RPO/RTO as design drivers; point-in-time restore and log chains; Always On Availability Groups (sync/async replicas, readable secondaries, auto/manual failover) vs FCI and log shipping; security/encryption overview (TDE, Always Encrypted); platform/edition trade-offs; capacity planning.

### Teaching

Everything here rests on the **transaction log**: every modification is written to the log *before* the data file (write-ahead logging), sequential and durable. A full backup plus an unbroken chain of log backups can reconstruct the database to any point within that chain. **Three questions precede every design decision**: how much data loss is acceptable (**RPO**)? how long can the system be down (**RTO**)? what failure modes must be survived (crash, data-center loss, accidental delete, ransomware)?

**Recovery models** decide what the log does at checkpoint. **Simple**: log truncates automatically — no log backups possible, no point-in-time restore, best-case recovery is the last full/differential; fine for dev or truly disposable data. **Full**: log is retained until a log backup runs — enables point-in-time restore to any moment in the chain; the production standard, but the log grows unboundedly if you forget to schedule backups. **Bulk-Logged**: bulk operations are minimally logged (extent allocation only) to cut log growth during large loads, at the cost of losing point-in-time granularity *during* that window — typically toggled on for an ETL window and back to Full afterward, never left on permanently without understanding the hole it creates.

**Backup types compose into a restore sequence**: **Full** — a self-contained snapshot, restorable alone; **Differential** — all pages changed since the *most recent full* (not the last differential — each successive diff grows and supersedes prior diffs); **Log** — records since the previous log backup, forming a strict chain where a missing link caps recovery at the gap. Restore sequence: full `WITH NORECOVERY` → most recent differential `WITH NORECOVERY` → log backups in order `WITH NORECOVERY` → final log `WITH RECOVERY` (or `WITH STOPAT = timestamp`) — `WITH RECOVERY` is a one-way door. **LSNs** (Log Sequence Numbers) let SQL Server verify chain continuity during restore; the chain breaks on a missing/corrupt log backup, a switch to Simple, or a restore already finalized `WITH RECOVERY`.

**Always On Availability Groups (AG)** replicate a set of databases as a unit from a **primary** (all writes, and reads by default) to one or more **secondaries**, which apply a streamed log record feed. **Synchronous commit**: the primary doesn't acknowledge a commit until the secondary hardens it — zero data loss (RPO≈0) but adds full round-trip-plus-disk-write latency; only viable for co-located or very-low-latency replicas. **Asynchronous commit**: primary acknowledges immediately, secondary catches up as it can — zero latency impact but real replication lag, meaning committed transactions can be lost on failover; the right choice for geographically distant DR replicas, never for zero-loss HA. **Automatic failover** requires a synchronous secondary plus WSFC quorum and needs no human; **manual failover** is used for planned maintenance or when deliberately accepting an async replica's potential data loss. **Readable secondaries** offload reporting reads (always slightly behind, even synchronously, due to apply lag); the **AG Listener** is the virtual name/IP applications connect to so failover is transparent — connecting directly to a server name instead defeats this. Compare: **FCI** shares storage across cluster nodes (protects against node failure, not storage failure — often combined *with* AG); **log shipping** is the older, simpler, always-manual predecessor with at-least-one-interval lag and no true readable secondaries.

**Security overview**: **TDE** encrypts data/log/backup files at rest transparently to applications (no query changes) but does nothing against a user with SELECT rights — and losing the certificate that protects the encryption key makes backups unrestorable on another server, so back it up separately and securely. **Always Encrypted** flips the model: encryption/decryption happen client-side, the server never sees plaintext (protects even against a compromised DBA), at the cost of requiring schema/query changes and losing general server-side filtering/sorting on encrypted columns (deterministic mode allows equality only; randomized allows nothing). Force encrypted connections in transit as a baseline, separate from at-rest concerns.

**Platform trade-offs**: on-premises gives full control (and full operational burden — you patch everything, size everything, replace failed hardware); **Azure SQL Database** is fully managed PaaS with built-in HA but a reduced feature/T-SQL surface (limited SQL Agent, no cross-database queries); **Azure SQL Managed Instance** sits between the two — near-full on-prem compatibility (SQL Agent, cross-database queries, linked servers) while Microsoft still manages patching and HA — the natural lift-and-shift target. Edition trade-offs (Express/Standard/Enterprise) gate AG replica counts, readable secondaries, partitioning, and resource ceilings — verify current feature parity before committing to a design. **Capacity planning** sizes compute (peak concurrent load, buffer-pool fit, NUMA awareness), storage (separate volumes for data/log/tempdb/backups — logs are sequential writes, data is random reads, and they benefit from different I/O characteristics), and network (measure actual round-trip latency before committing any replica to synchronous mode).

**Prove it:** Given a business RPO/RTO target, design and document a backup-and-HA strategy — recovery model, backup schedule, Always On topology — then *actually perform* a point-in-time restore to a chosen timestamp and a failover drill to prove the design meets the stated recovery objectives. An architecture never deliberately tested is an architecture you don't actually trust.

---

## Glossary

**ACID** — Atomicity, Consistency, Isolation, Durability: the four transaction guarantees.

**Aggregate function** — Collapses multiple rows to one scalar value (`SUM`, `COUNT`, `AVG`, `MIN`, `MAX`); all but `COUNT(*)` skip NULLs.

**Always Encrypted** — Client-side encryption; SQL Server (and a compromised DBA) never sees plaintext.

**Always On Availability Group (AG)** — Replicates databases as a unit to secondary replicas via log-stream transport; automatic or manual failover.

**APPLY (CROSS/OUTER)** — Invokes a table expression once per row of the left table, passing that row's columns in; CROSS excludes non-matches, OUTER keeps them with NULLs.

**Asynchronous replica** — AG secondary that doesn't wait for acknowledgment before the primary commits; lower latency, possible data loss on failover.

**B-tree** — The balanced-tree structure behind every index; equidistant leaves give predictable O(log n) lookups.

**Blocking** — One session waiting for a lock another session holds; normal, becomes a problem when excessive or chained.

**Cardinality estimation** — The optimizer's process of predicting row counts per operator, driving plan choice.

**Cartesian product** — Every row of A paired with every row of B; the conceptual starting point for understanding joins.

**CHECK constraint** — A boolean expression a row must satisfy (or be NULL for) to be accepted.

**Clustered index** — Physically orders table data by its key; the leaf level *is* the table; one per table.

**Correlated subquery** — References a column from the outer query, evaluated per outer row.

**Covering index** — A nonclustered index whose leaf level satisfies a query entirely, avoiding a key lookup.

**CTE (Common Table Expression)** — A named, inline-expanded subquery scoped to the following statement.

**Deadlock** — A cycle of sessions each holding a lock the next needs; SQL Server kills one (the victim) to break it.

**Deadlock graph** — XML/visual record of a deadlock's sessions, resources, and lock modes.

**DDL / DML** — Data Definition Language (`CREATE`/`ALTER`/`DROP`) vs Data Manipulation Language (`SELECT`/`INSERT`/`UPDATE`/`DELETE`).

**DECIMAL(p,s)** — Exact-precision numeric type; use for money.

**Denormalization** — Deliberate redundancy traded for read performance or historical accuracy.

**EXISTS** — Tests whether a subquery returns any row; NULL-safe unlike `IN`.

**Fill factor** — Percentage a page is filled on index build, trading initial space for fewer future page splits.

**Filtered index** — A nonclustered index scoped by a `WHERE` clause to a subset of rows.

**Foreign key** — Enforces that a column's values match a parent table's key (or are NULL).

**Fragmentation** — Index pages out of logical order or under-dense after splits; degrades sequential I/O.

**GROUP BY / HAVING** — `GROUP BY` collapses rows into groups for aggregation; `HAVING` filters groups after aggregation (vs `WHERE`, which filters rows before).

**Heap** — A table with no clustered index; rows in arbitrary order, located by RID.

**IDENTITY** — Auto-incrementing column property; retrieve with `SCOPE_IDENTITY()`.

**Index seek / scan** — Seek navigates the B-tree to specific rows (cheap, selective); scan reads every leaf page (appropriate for low selectivity).

**Isolation level** — Setting controlling which concurrency phenomena a transaction may experience: READ UNCOMMITTED, READ COMMITTED (default), REPEATABLE READ, SERIALIZABLE, RCSI, SNAPSHOT.

**Key lookup / RID lookup** — Per-row round-trip from a nonclustered index leaf back to the clustered index (or heap) for missing columns.

**LAG / LEAD** — Window functions returning a value from a preceding/following row within a partition.

**Lock escalation** — Promoting many fine-grained locks to one table lock past a threshold, saving memory at the cost of concurrency.

**Log chain** — The unbroken sequence of log backups enabling point-in-time restore.

**MERGE** — Single-statement conditional insert/update/delete; carries documented race conditions under concurrency.

**Normalization (1NF–3NF)** — Organizing a schema so each fact lives in exactly one place.

**NULL / three-valued logic** — NULL means unknown; comparisons with NULL yield UNKNOWN, not TRUE/FALSE; `WHERE` keeps only TRUE rows.

**NULL poisoning** — A NULL in a `NOT IN` subquery silently empties the entire result set.

**Parameter sniffing** — The optimizer compiling a plan based on the first call's parameter values, then reusing it regardless of subsequent values.

**Partition elimination / switching** — The optimizer skipping irrelevant partitions; a metadata-only operation that moves a whole partition between tables instantly.

**Plan cache** — In-memory store of compiled plans, keyed by query hash or object ID; enables reuse but underlies parameter sniffing.

**Primary key** — Uniquely and non-null identifies every row; auto-creates a unique index.

**Query Store** — Persistent per-database store of query plans and runtime stats; enables regression detection and plan forcing.

**Recovery model** — Simple (no log backups/PITR), Full (enables PITR), Bulk-Logged (minimal logging for bulk ops, situational).

**RPO / RTO** — Recovery Point Objective (max acceptable data loss) / Recovery Time Objective (max acceptable downtime).

**SARGable** — A predicate usable to drive an index seek; functions wrapping the column break this.

**Scalar function / Inline TVF / Multi-statement TVF** — Single-value UDF (historically per-row, sometimes inlined 2019+) / single-SELECT table UDF (fully optimizable) / multi-statement table UDF (black box to the optimizer, avoid on hot paths).

**SELECT logical order** — `FROM → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY`; differs from written order.

**Set-based processing** — Expressing operations over whole sets rather than row-by-row; almost always faster than a cursor.

**SNAPSHOT / RCSI** — Optimistic, row-versioning isolation levels backed by tempdb, avoiding read locks; SNAPSHOT is per-session/transaction-consistent, RCSI is database-level/statement-consistent.

**Statistics / Histogram** — Metadata the optimizer uses to estimate row counts; stale or missing statistics are a leading cause of bad plans.

**Stored procedure** — Named, precompiled, plan-cached T-SQL batch; parameterize to stay injection-safe and cache-friendly.

**Surrogate key / Natural key** — A meaningless generated identifier (preferred as physical PK/FK) vs a real-world unique attribute (enforce separately with UNIQUE).

**TDE (Transparent Data Encryption)** — Encrypts data/log/backup files at rest, transparent to applications; does not protect against authorized query access.

**tempdb / version store** — Shared system database; hosts temp tables, sort/hash spills, and the row-version store for RCSI/SNAPSHOT.

**Transaction log** — Sequential, write-ahead record of every modification; the raw material of all recovery and replication.

**TRY/CATCH / XACT_STATE()** — Structured error handling; `XACT_STATE()` (1 committable, -1 doomed, 0 none) must be checked before deciding whether to roll back inside CATCH.

**UNION / UNION ALL / INTERSECT / EXCEPT** — Combine two result sets: deduplicated / all rows / rows in both / rows in first not second.

**Wait statistics** — Cumulative counters of what threads are waiting for; the starting point for performance diagnosis.

**Window function / OVER clause** — Computes a value per row across a related set of rows without collapsing them; defined by `PARTITION BY`/`ORDER BY`/frame.

*Accuracy note (carried from the source guide): specific version numbers, edition feature lists, and pricing change frequently. Treat any such details here as orientation only and verify against current Microsoft documentation before making production decisions.*
