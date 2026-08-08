# Advanced T-SQL: Window Functions, CTEs, and Set-Based Thinking
> **Think in sets, not loops**: Express complex analytics as a single declarative query instead of row-by-row iteration.

**Tier:** Intermediate  ·  **Lesson handle:** Replace a cursor or self-join hack with a single set-based query — compute a running total and a per-group rank in one pass — and articulate why the set-based version is both clearer and faster.

---

## Intuition

Imagine you work at a warehouse and your manager hands you a printout of every order from the last year — ten thousand rows, one per line. She asks: "For each salesperson, tell me their running total of revenue, their rank within their region, and how their current month compares to the prior month."

A procedural thinker grabs the printout, picks up a highlighter, and works through it row by row: highlight Alice's first order, write a subtotal in the margin, move to Alice's second order, add it to the subtotal, move to Alice's third... Ten thousand rows later they're done.

A set-based thinker hands the printout to five assistants simultaneously. Each assistant handles one region. Within each region, a second assistant sorts by date and computes the running totals in a single sweep. A third assistant stamps each row with a rank. All of this happens in parallel, in one coordinated pass.

SQL Server's window functions are that second approach made concrete. A window function looks across a defined neighborhood of rows — the "window" — without collapsing them into a single output row the way GROUP BY does. The rows stay intact; you just get a new column of computed values placed alongside them.

CTEs (Common Table Expressions) are the organizational structure that makes complex multi-step logic readable. Instead of nesting five subqueries inside each other like Russian dolls, you name each step, lay them out sequentially, and reference them by name. The query planner sees the same thing either way; you get to think clearly.

Together, these two tools — windowing and CTEs — are the dividing line between "knows SQL" and "thinks in SQL."

---

## What's Actually Happening

### Common Table Expressions

A CTE is a named subquery scoped to the statement it precedes. Syntactically it lives in a `WITH` block:

```sql
WITH RegionalSales AS (
    SELECT
        SalesPersonID,
        Region,
        OrderDate,
        Revenue
    FROM dbo.Orders
    WHERE OrderDate >= '2024-01-01'
)
SELECT
    SalesPersonID,
    SUM(Revenue) AS TotalRevenue
FROM RegionalSales
GROUP BY SalesPersonID;
```

`RegionalSales` does not exist as a table anywhere. SQL Server expands it inline — conceptually substituting the CTE body wherever it is referenced. You can chain multiple CTEs in a single `WITH` block by separating them with commas:

```sql
WITH
FilteredOrders AS (
    SELECT * FROM dbo.Orders WHERE OrderDate >= '2024-01-01'
),
SalesSummary AS (
    SELECT SalesPersonID, Region, SUM(Revenue) AS TotalRevenue
    FROM FilteredOrders
    GROUP BY SalesPersonID, Region
),
RegionTotals AS (
    SELECT Region, SUM(TotalRevenue) AS RegionRevenue
    FROM SalesSummary
    GROUP BY Region
)
SELECT
    s.SalesPersonID,
    s.Region,
    s.TotalRevenue,
    r.RegionRevenue,
    CAST(s.TotalRevenue * 100.0 / r.RegionRevenue AS DECIMAL(5,2)) AS PctOfRegion
FROM SalesSummary s
JOIN RegionTotals r ON s.Region = r.Region
ORDER BY s.Region, s.TotalRevenue DESC;
```

Each CTE can reference CTEs defined before it in the same `WITH` block. The final `SELECT` (or `INSERT`/`UPDATE`/`DELETE`) is the only statement that executes.

**Recursive CTEs** are the powerful special case. A recursive CTE references itself and is how you walk tree or graph structures (org charts, bill-of-materials, folder hierarchies) without application-level loops:

```sql
WITH OrgChart AS (
    -- Anchor: start at the CEO
    SELECT
        EmployeeID,
        ManagerID,
        Name,
        0 AS Level
    FROM dbo.Employees
    WHERE ManagerID IS NULL

    UNION ALL

    -- Recursive member: find each employee whose manager is already in the result
    SELECT
        e.EmployeeID,
        e.ManagerID,
        e.Name,
        oc.Level + 1
    FROM dbo.Employees e
    INNER JOIN OrgChart oc ON e.ManagerID = oc.EmployeeID
)
SELECT EmployeeID, Name, Level
FROM OrgChart
ORDER BY Level, Name;
```

The engine runs the anchor once, then repeatedly runs the recursive member against the previous iteration's output until no new rows are produced. A built-in cycle guard (`MAXRECURSION` option, default 100) prevents infinite loops — you can raise it explicitly for deep hierarchies or set it to 0 to remove the limit, but only do the latter when you have verified the data is acyclic.

```mermaid
flowchart TD
    A["Anchor member<br/>ManagerID IS NULL<br/>(Level 0)"] --> B["Recursive member joins<br/>Employees to OrgChart<br/>(Level 1)"]
    B --> C["Recursive member runs again<br/>against prior output<br/>(Level 2...)"]
    C --> D{"Any new rows<br/>produced?"}
    D -->|Yes| E["UNION ALL into result,<br/>repeat"]
    D -->|No| F["Stop — final result set"]
    E --> C
```

*How SQL Server actually iterates a recursive CTE: run the anchor once, then loop the recursive member until no new rows appear.*

### Window Functions and the OVER Clause

A window function is any function that operates across a set of rows related to the current row. The magic is in `OVER(...)`: it defines the window without collapsing rows.

```sql
SELECT
    SalesPersonID,
    Region,
    OrderDate,
    Revenue,
    SUM(Revenue) OVER (PARTITION BY SalesPersonID ORDER BY OrderDate
                       ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RunningTotal
FROM dbo.Orders;
```

`OVER` has three optional clauses:

- **PARTITION BY** — divides rows into independent groups (like GROUP BY but without collapsing). The function restarts for each partition.
- **ORDER BY** — defines the logical order within the partition. Required for ranking and offset functions; optional for pure aggregates.
- **frame specification** — defines which rows within the partition are included in the calculation relative to the current row.

If you omit `PARTITION BY`, the entire result set is one partition. If you omit the frame clause on an aggregate with `ORDER BY`, SQL Server defaults to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` — a detail with surprising consequences (see Pitfalls).

### Ranking Functions

These require `ORDER BY` in the `OVER` clause and produce integer ranks:

```sql
SELECT
    SalesPersonID,
    Region,
    Revenue,
    ROW_NUMBER() OVER (PARTITION BY Region ORDER BY Revenue DESC) AS RowNum,
    RANK()        OVER (PARTITION BY Region ORDER BY Revenue DESC) AS Rnk,
    DENSE_RANK()  OVER (PARTITION BY Region ORDER BY Revenue DESC) AS DenseRnk,
    NTILE(4)      OVER (PARTITION BY Region ORDER BY Revenue DESC) AS Quartile
FROM dbo.Orders;
```

The differences matter:

| Function | Ties | Gap after tie | Contiguous? |
|---|---|---|---|
| `ROW_NUMBER` | Arbitrary tiebreak | N/A | Always |
| `RANK` | Same rank | Yes | No |
| `DENSE_RANK` | Same rank | No | Yes |
| `NTILE(n)` | Bucket assignment | N/A | Always |

`ROW_NUMBER` is most commonly used to deduplicate: assign `ROW_NUMBER() OVER (PARTITION BY key ORDER BY preferred_date DESC)` and filter to `rn = 1` to keep only the most recent row per key.

### Aggregate Windows

Every standard aggregate — `SUM`, `COUNT`, `AVG`, `MIN`, `MAX` — works as a window function when you add `OVER`:

```sql
SELECT
    SalesPersonID,
    OrderDate,
    Revenue,
    SUM(Revenue)   OVER (PARTITION BY SalesPersonID ORDER BY OrderDate
                         ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RunningTotal,
    AVG(Revenue)   OVER (PARTITION BY SalesPersonID
                         ORDER BY OrderDate
                         ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)         AS MovingAvg3,
    SUM(Revenue)   OVER (PARTITION BY SalesPersonID)                       AS PersonTotal,
    SUM(Revenue)   OVER ()                                                 AS GrandTotal
FROM dbo.Orders;
```

`PersonTotal` uses no `ORDER BY` and no frame — the window is the entire partition (all rows for that salesperson). `GrandTotal` uses no `PARTITION BY` — the window is the entire result set.

### Frame Specification: ROWS vs RANGE

The frame defines which rows relative to the current row participate in the calculation.

**ROWS** counts physical rows — strictly positional:
- `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` — from first row in partition to current row
- `ROWS BETWEEN 3 PRECEDING AND 1 FOLLOWING` — a 5-row sliding window
- `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` — entire partition (same as no frame + no ORDER BY)

**RANGE** is logical — it groups all rows that tie on the ORDER BY value together with the current row. `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` includes the current row AND all rows with the same ORDER BY value, which can silently include rows you didn't intend. For running totals, always prefer `ROWS` unless you specifically want tie-inclusive behavior.

Practically: use `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` for running totals. It is both more predictable and generally faster, because `ROWS` frame calculations can be computed with a single scan while some `RANGE` frames require additional sorts.

### Offset Functions: LAG and LEAD

These reach backward or forward within the partition to return a value from another row:

```sql
SELECT
    SalesPersonID,
    OrderDate,
    Revenue,
    LAG(Revenue,  1, 0) OVER (PARTITION BY SalesPersonID ORDER BY OrderDate) AS PrevRevenue,
    LEAD(Revenue, 1, 0) OVER (PARTITION BY SalesPersonID ORDER BY OrderDate) AS NextRevenue,
    Revenue - LAG(Revenue, 1, 0) OVER (PARTITION BY SalesPersonID ORDER BY OrderDate) AS MoMChange
FROM dbo.Orders;
```

Signature: `LAG(value_expression, offset, default)`. Offset defaults to 1; default (returned when no prior row exists) defaults to NULL. Always supply a default explicitly to avoid surprise NULLs at partition boundaries.

`FIRST_VALUE` and `LAST_VALUE` return the first or last value in the window frame. `LAST_VALUE` in particular requires a deliberate frame of `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` — the default frame stops at the current row, making `LAST_VALUE` return the current row's value, which is almost never what you want.

### APPLY: Cross Apply and Outer Apply

`APPLY` is an operator that lets a subquery or table-valued function in the `FROM` clause reference columns from the left-side table — something a regular `JOIN` cannot do. Think of it as "for each row on the left, run this expression."

```sql
-- For each customer, get their 3 most recent orders
SELECT
    c.CustomerID,
    c.CustomerName,
    o.OrderDate,
    o.Revenue
FROM dbo.Customers c
CROSS APPLY (
    SELECT TOP 3 OrderDate, Revenue
    FROM dbo.Orders
    WHERE CustomerID = c.CustomerID
    ORDER BY OrderDate DESC
) o;
```

`CROSS APPLY` behaves like `INNER JOIN` — customers with no matching orders are excluded. `OUTER APPLY` behaves like `LEFT JOIN` — customers with no orders appear with NULLs in the `o` columns.

APPLY is the right tool when:
- You need a parameterized `TOP N per group` query
- You call a table-valued function per row
- You need to unnest a delimited string or JSON array per row
- You want to apply a correlated calculation that's cleaner as a named subquery than an inline expression

### PIVOT and UNPIVOT

`PIVOT` rotates rows into columns. You declare which values become column headers, which aggregation to apply, and which column provides the values being rotated:

```sql
SELECT *
FROM (
    SELECT Region, Quarter, Revenue
    FROM dbo.SalesSummary
) AS src
PIVOT (
    SUM(Revenue)
    FOR Quarter IN ([Q1], [Q2], [Q3], [Q4])
) AS pvt;
```

The column list in `FOR ... IN (...)` must be a static, literal list. Dynamic pivot (where you don't know the column names ahead of time) requires building the column list in a string and executing with `sp_executesql` — a legitimate use of dynamic SQL, but add it only when the column set is genuinely runtime-determined.

`UNPIVOT` is the reverse: turns column headers back into rows. Both are syntactic sugar over equivalent `CASE`/`GROUP BY` or `UNION ALL` formulations; the optimizer rewrites them similarly.

### MERGE

`MERGE` performs insert, update, and delete in a single statement based on a join condition between a source and target:

```sql
MERGE dbo.Products AS target
USING dbo.ProductUpdates AS source
    ON target.ProductID = source.ProductID
WHEN MATCHED AND target.Price <> source.Price THEN
    UPDATE SET target.Price = source.Price, target.UpdatedAt = GETDATE()
WHEN NOT MATCHED BY TARGET THEN
    INSERT (ProductID, ProductName, Price)
    VALUES (source.ProductID, source.ProductName, source.Price)
WHEN NOT MATCHED BY SOURCE THEN
    DELETE;
```

MERGE looks elegant but carries serious caveats (see Pitfalls). Read those before reaching for it in production.

### Set-Based Thinking vs. Cursors

A cursor materializes a result set and processes one row at a time in a procedural loop:

```sql
-- Cursor approach: row-by-row running total (do not use)
DECLARE @RunningTotal DECIMAL(18,2) = 0;
DECLARE @Revenue DECIMAL(18,2);
DECLARE cur CURSOR FOR
    SELECT Revenue FROM dbo.Orders ORDER BY OrderDate;
OPEN cur;
FETCH NEXT FROM cur INTO @Revenue;
WHILE @@FETCH_STATUS = 0
BEGIN
    SET @RunningTotal = @RunningTotal + @Revenue;
    -- do something with @RunningTotal
    FETCH NEXT FROM cur INTO @Revenue;
END;
CLOSE cur;
DEALLOCATE cur;
```

The window function version is:

```sql
SELECT
    OrderDate,
    Revenue,
    SUM(Revenue) OVER (ORDER BY OrderDate ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS RunningTotal
FROM dbo.Orders;
```

Why is the set-based version better?

1. **The optimizer can parallelize set operations.** A cursor is inherently serial — each iteration depends on the prior one.
2. **Fewer round-trips between client and engine.** A cursor fetches rows one at a time or in small batches. A single query hands back a result set in one operation.
3. **No hidden state.** The cursor version stores intermediate state in a variable across iterations; a bug in state management silently corrupts results. The window function is a pure expression.
4. **Readability and maintainability.** The intent is expressed directly.

Cursors are not categorically wrong — there are legitimate uses (DDL operations that must run per-object, procedural tasks that cannot be expressed as a set operation). But every time you reach for a cursor, pause and ask: "Can I express this as a JOIN, a window function, or a set operation?" Nine times out of ten, the answer is yes.

---

## The Workflow (Copy This)

Use this checklist whenever you need to write a non-trivial analytical query.

**1. Identify the grain of the result.**
What is one row in the output? One order? One salesperson per month? One row per salesperson per region? Write it in plain language before touching the keyboard.

**2. Sketch the transformations needed.**
List each logical step: filter, join, aggregate, rank, compute running totals, compare to prior period. Each step is a candidate for a CTE.

**3. Write the CTEs from innermost to outermost.**
Start with the raw data CTE (filters, base joins). Add derived CTEs that build on it. Keep each CTE focused on one transformation. Name them for what they represent, not what they do (`SalesWithRank`, not `Step2`).

**4. Add window functions at the appropriate CTE level.**
Window functions operate on the rows visible to that CTE. If you need to filter on a window function's result (e.g., `WHERE rn = 1`), wrap it in an outer CTE or subquery — you cannot reference a window alias in the same `WHERE` clause where it is computed.

**5. Write the final SELECT.**
This should be simple: join the terminal CTEs, apply final column selection, add `ORDER BY`.

**6. Verify partition and frame choices.**
For every `OVER` clause: Does `PARTITION BY` correctly scope the window? Does `ORDER BY` define the right sequence? Is the frame explicit and intentional?

**7. Test against known values.**
Pick two or three rows whose correct values you can calculate by hand and confirm the query matches.

**8. Check the execution plan.**
Look for sort operators (window functions require sorted input; unexpected sorts signal a missing index on the partition/order columns). Look for spills to tempdb. This is the gateway to Lesson 6 (indexes) and Lesson 7 (execution plans).

---

## Produce the Artifact

Below is the target artifact for this lesson: a single query that computes, in one pass, a running revenue total per salesperson, a per-region rank, and a month-over-month revenue change. Study the structure, then reproduce it against your own data.

**Schema assumed:**
```sql
-- dbo.Orders
-- OrderID       INT
-- SalesPersonID INT
-- Region        VARCHAR(50)
-- OrderDate     DATE
-- Revenue       DECIMAL(18,2)
```

**The query:**

```sql
WITH
-- Step 1: Summarize to one row per salesperson per month
MonthlySales AS (
    SELECT
        SalesPersonID,
        Region,
        DATEFROMPARTS(YEAR(OrderDate), MONTH(OrderDate), 1) AS SalesMonth,
        SUM(Revenue) AS MonthlyRevenue
    FROM dbo.Orders
    GROUP BY
        SalesPersonID,
        Region,
        DATEFROMPARTS(YEAR(OrderDate), MONTH(OrderDate), 1)
),

-- Step 2: Add window computations
Windowed AS (
    SELECT
        SalesPersonID,
        Region,
        SalesMonth,
        MonthlyRevenue,

        -- Running total per salesperson, chronological
        SUM(MonthlyRevenue)
            OVER (
                PARTITION BY SalesPersonID
                ORDER BY SalesMonth
                ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
            ) AS RunningTotal,

        -- Rank within region by monthly revenue (best month = rank 1)
        RANK()
            OVER (
                PARTITION BY Region
                ORDER BY MonthlyRevenue DESC
            ) AS RegionRank,

        -- Month-over-month change per salesperson
        MonthlyRevenue
            - LAG(MonthlyRevenue, 1, 0)
              OVER (
                  PARTITION BY SalesPersonID
                  ORDER BY SalesMonth
              ) AS MoMChange

    FROM MonthlySales
)

-- Step 3: Final output — filter to top-ranked months per region if desired
SELECT
    SalesPersonID,
    Region,
    SalesMonth,
    MonthlyRevenue,
    RunningTotal,
    RegionRank,
    MoMChange,
    CASE
        WHEN MoMChange > 0 THEN 'Up'
        WHEN MoMChange < 0 THEN 'Down'
        ELSE 'Flat'
    END AS Trend
FROM Windowed
ORDER BY Region, SalesPersonID, SalesMonth;
```

**To fully exercise the lesson, also produce:**

1. A recursive CTE that walks a manager hierarchy three levels deep.
2. A `CROSS APPLY` query that returns the top 2 orders by revenue for each customer.
3. A deduplication query using `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)` inside a CTE, with a `DELETE` against the CTE to remove duplicates (yes, you can DML against a CTE that references a single base table).

```sql
-- Deduplication pattern
WITH Dupes AS (
    SELECT
        OrderID,
        ROW_NUMBER() OVER (
            PARTITION BY SalesPersonID, SalesMonth
            ORDER BY OrderID DESC   -- keep the highest OrderID as canonical
        ) AS rn
    FROM dbo.Orders
)
DELETE FROM Dupes WHERE rn > 1;
```

---

## Pitfalls

**1. Filtering on a window function result in the same WHERE clause.**

You cannot do this:
```sql
SELECT
    OrderID,
    ROW_NUMBER() OVER (PARTITION BY CustomerID ORDER BY OrderDate DESC) AS rn
FROM dbo.Orders
WHERE rn = 1;  -- ERROR: invalid column name 'rn'
```

Window functions are computed after `WHERE` and `FROM`, but before `SELECT` aliases are exposed. Wrap in a subquery or CTE and filter in the outer query.

```sql
WITH Ranked AS (
    SELECT OrderID, CustomerID, OrderDate,
           ROW_NUMBER() OVER (PARTITION BY CustomerID ORDER BY OrderDate DESC) AS rn
    FROM dbo.Orders
)
SELECT * FROM Ranked WHERE rn = 1;
```

**2. RANGE vs ROWS default surprise.**

When you write `SUM(Revenue) OVER (ORDER BY OrderDate)` without a frame clause, SQL Server defaults to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. If multiple rows share the same `OrderDate`, they are all treated as "current" and all included together — your "running total" will jump to the same value for all tied rows at once, then stay there. This is usually not what you want. Always write an explicit `ROWS` frame for running totals.

**3. LAST_VALUE returning the current row.**

The default frame ends at `CURRENT ROW`, so `LAST_VALUE(col) OVER (PARTITION BY x ORDER BY y)` returns the current row's value — not the last row in the partition. Fix:
```sql
LAST_VALUE(col) OVER (
    PARTITION BY x
    ORDER BY y
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
)
```

**4. MERGE race conditions.**

MERGE is not atomic against concurrent inserts. Two sessions can both evaluate `WHEN NOT MATCHED BY TARGET` simultaneously and both attempt an insert, causing a primary key violation. This is a well-documented bug/limitation. The fix is to use `WITH (HOLDLOCK)` on the target table hint, or restructure as separate `UPDATE`/`INSERT` statements inside an explicit transaction. Prefer the explicit pattern in high-concurrency systems. Also: never use MERGE when the source can produce duplicate rows matching the same target row — the behavior is undefined.

**5. Recursive CTE infinite loops.**

A recursive CTE that references bad data (cycles in an org chart, a row that is its own manager) will recurse until it hits `MAXRECURSION` and raise an error. Before running recursive queries on production data, either validate the data is acyclic or add a cycle-detection column:

```sql
WITH OrgChart AS (
    SELECT EmployeeID, ManagerID, Name, 0 AS Level,
           CAST(EmployeeID AS VARCHAR(MAX)) AS Path
    FROM dbo.Employees WHERE ManagerID IS NULL
    UNION ALL
    SELECT e.EmployeeID, e.ManagerID, e.Name, oc.Level + 1,
           oc.Path + ',' + CAST(e.EmployeeID AS VARCHAR(MAX))
    FROM dbo.Employees e
    JOIN OrgChart oc ON e.ManagerID = oc.EmployeeID
    WHERE oc.Path NOT LIKE '%,' + CAST(e.EmployeeID AS VARCHAR(MAX)) + ',%'
      AND oc.Level < 50  -- belt and suspenders
)
SELECT * FROM OrgChart;
```

**6. CTEs are not always materialized.**

A CTE is expanded inline by the optimizer. If you reference the same CTE twice in the outer query, the optimizer may execute it twice — once per reference. If the CTE is expensive, materialize it into a `#temp` table first and query that. This is a real performance pitfall on multi-reference CTEs with heavy underlying queries.

**7. Scalar function calls inside window OVER clauses.**

Calling a T-SQL scalar function (not a CLR function) inside an expression used in `OVER` can force serial execution. If you need a transformation, express it inline with `CASE`, `CONVERT`, or `DATEADD` rather than wrapping it in a user-defined function — especially inside a large window query. (Lesson 5 covers scalar function pitfalls in depth.)

**8. PIVOT with NULLs.**

If a combination of row/column has no source rows, `PIVOT` produces NULL, not zero. Wrap the entire PIVOT in `ISNULL(..., 0)` or `COALESCE` per column if you need zeroes for downstream arithmetic.

**9. APPLY mistaken for a join.**

`CROSS APPLY` eliminates left rows with no match exactly like `INNER JOIN`. If you expect all rows from the left side regardless, use `OUTER APPLY`. The mistake is writing `CROSS APPLY` and assuming it behaves like a `LEFT JOIN`.

**10. Cursor as first instinct.**

The reflex is: "I need to do something for each row, so I'll write a cursor." The correct reflex is: "I need to do something for each row — can I express the 'something' as a column in a set-based query?" Run the set-based version first. Use a cursor only after confirming the operation cannot be expressed as a set operation.

---

## Terms Used

**CTE (Common Table Expression)** — A named subquery defined in a `WITH` block, scoped to the immediately following statement. Improves readability by naming intermediate result sets.

**Recursive CTE** — A CTE that references itself. Contains an anchor member (base case) and a recursive member, joined by `UNION ALL`. Used to traverse hierarchies and graphs.

**MAXRECURSION** — A query hint that limits the number of recursive iterations a recursive CTE will execute. Default is 100; set to 0 for no limit.

**Window function** — A function that computes a value across a set of rows (the "window") related to the current row without collapsing rows into a single output, unlike `GROUP BY`.

**OVER clause** — The clause that defines a window: optional `PARTITION BY`, optional `ORDER BY`, optional frame specification.

**PARTITION BY** — Divides the result set into independent groups for window function computation. Analogous to GROUP BY but does not collapse rows.

**Frame specification** — The sub-clause of `OVER` that defines which rows relative to the current row are included in the computation. Uses `ROWS` (physical count) or `RANGE` (logical, tie-aware) keywords.

**ROWS frame** — A frame that counts physical rows: `ROWS BETWEEN n PRECEDING AND m FOLLOWING`.

**RANGE frame** — A frame that includes all rows that tie on the ORDER BY expression. Default when ORDER BY is present but no frame is specified.

**ROW_NUMBER()** — Assigns a unique sequential integer to each row within a partition, ordered by the specified column. No ties.

**RANK()** — Assigns a rank within a partition; ties receive the same rank and the next rank is skipped (gaps).

**DENSE_RANK()** — Like RANK but with no gaps after ties.

**NTILE(n)** — Divides partition rows into n roughly equal buckets and assigns each row a bucket number.

**LAG(expr, offset, default)** — Returns the value of `expr` from the row `offset` positions before the current row within the partition.

**LEAD(expr, offset, default)** — Returns the value of `expr` from the row `offset` positions after the current row within the partition.

**FIRST_VALUE / LAST_VALUE** — Return the first or last value in the window frame. LAST_VALUE requires an explicit full-partition frame to behave intuitively.

**APPLY** — A FROM-clause operator that evaluates a table expression once per row of the left-side table. CROSS APPLY excludes non-matching left rows; OUTER APPLY retains them with NULLs.

**CROSS APPLY** — APPLY variant that behaves like INNER JOIN: left rows with no match in the applied expression are excluded.

**OUTER APPLY** — APPLY variant that behaves like LEFT JOIN: left rows with no match produce NULLs in the right-side columns.

**PIVOT** — T-SQL operator that rotates distinct values from one column into multiple output columns, applying an aggregate to each.

**UNPIVOT** — T-SQL operator that rotates column headers back into rows.

**MERGE** — A single DML statement that conditionally inserts, updates, or deletes target rows based on a join with a source. Carries race-condition caveats in concurrent environments.

**Cursor** — A database object that allows row-by-row processing of a result set using a procedural loop. Generally a performance anti-pattern when a set-based query can substitute.

**Set-based thinking** — The practice of expressing data transformations as operations on entire sets of rows simultaneously, leaving the engine to determine the optimal execution strategy, rather than specifying row-by-row steps.

**Running total** — A cumulative sum computed over an ordered sequence of rows, classically implemented with `SUM(...) OVER (ORDER BY ... ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`.

**Moving average** — An average computed over a sliding window of N rows, implemented with `AVG(...) OVER (ORDER BY ... ROWS BETWEEN n PRECEDING AND CURRENT ROW)`.

---

## Going Deeper

**What to study next:**

- **Execution plan inspection for window queries.** Open an actual execution plan after running the artifact query. Find the `Segment`, `Sequence Project`, and `Window Spool` operators — these are how SQL Server physically implements window functions. Notice whether sorts are blocking (they are), and identify which indexes on partition/order columns would eliminate them. This is the direct on-ramp to Lesson 6 (indexes) and Lesson 7 (the optimizer).

- **STRING_AGG and JSON_QUERY as window-adjacent tools.** `STRING_AGG` (SQL Server 2017+) aggregates strings into a delimited list and supports `WITHIN GROUP (ORDER BY ...)`. It pairs naturally with CTEs for producing structured output without a cursor.

```sql
SELECT
    SalesPersonID,
    STRING_AGG(CAST(Revenue AS VARCHAR(20)), ', ')
        WITHIN GROUP (ORDER BY OrderDate) AS RevenueHistory
FROM dbo.Orders
GROUP BY SalesPersonID;
```

- **Dynamic PIVOT pattern.** Practice building the column list dynamically using `STRING_AGG` or `FOR XML PATH` over `INFORMATION_SCHEMA` or a distinct-values query, then executing with `sp_executesql`. This is a legitimate cursor-adjacent use case — just one cursor to build a string, not to process data rows.

- **Temporal tables.** SQL Server's system-versioned temporal tables maintain a history of row changes and support `AS OF` queries that let you see table state at a past point in time. They extend the "time-aware analytics" thread from LAG/LEAD into the schema layer.

- **Graph database extensions.** `NODE` and `EDGE` tables with `MATCH` syntax handle friend-of-friend and multi-hop graph queries more naturally than recursive CTEs when the graph is dense or deep. Worth knowing they exist before over-engineering a recursive CTE.

**Bridge to Lesson 5 (Stored Procedures, Functions, Triggers, and Error Handling):**
Now that you can express complex logic in a single declarative query, the next question is where that logic lives. Lesson 5 packages queries into reusable, transactional server-side objects — and teaches you the pitfalls (scalar functions that kill parallelism, triggers with hidden side-effects) that can quietly undo the performance you just earned.
