# Joins, Aggregation, and Set Logic
> **From rows to answers**: Combine tables, summarize data, and handle the NULLs that quietly break your results.

**Tier:** Novice  ·  **Lesson handle:** Write a report query that joins three or more tables, groups and aggregates, filters groups with HAVING, and correctly handles rows that have no match — then prove with EXISTS vs IN why one returns different results when NULLs are present.

---

## Intuition

Imagine a library. There are three filing cabinets in the back room:

- **Customers** — one card per person who holds a library card.
- **Loans** — one card per book that was checked out, stamped with the customer ID.
- **Books** — one card per title in the collection, with genre and page count.

A librarian who wants to answer "how many books has each customer borrowed, by genre?" has to walk between all three cabinets, match cards by ID, stack them into piles by customer and genre, and count the stack. That is exactly what a JOIN + GROUP BY query does — the engine is the librarian, and the result set is the report on the desk at the end.

The hard part is not the mechanics. The hard part is asking the right question about the edges:

- What about the customer who has never borrowed anything? Should they appear in the report with a zero, or disappear entirely?
- What about a loan whose book record was deleted? Does that row vanish from history?
- What does it mean to count a column that is sometimes NULL?

Those edge cases are where most query bugs live, and this lesson is about seeing them clearly before they ambush you in production.

```mermaid
erDiagram
    CUSTOMERS ||--o{ LOANS : places
    BOOKS ||--o{ LOANS : "loaned as"
```

*Three filing cabinets and the loan records that connect them — the schema behind every query in this lesson.*

---

## What's Actually Happening

### Joins: The Nested-Loop Mental Model

The simplest way to understand a join is to picture the engine building a **Cartesian product** first — every row in table A paired with every row in table B — and then filtering down to pairs where the ON condition is true. In practice the optimizer never literally does this (it uses hash joins, merge joins, or nested-loop joins depending on what indexes exist), but the logical result is identical. Understanding the Cartesian-then-filter model lets you predict what every join type produces.

#### INNER JOIN

Only pairs where the ON condition is TRUE survive. Rows with no match on either side are discarded.

```sql
SELECT c.CustomerName, l.LoanDate, b.Title
FROM   Customers  AS c
JOIN   Loans      AS l ON l.CustomerID = c.CustomerID
JOIN   Books      AS b ON b.BookID     = l.BookID;
```

A customer with zero loans does not appear. A loan whose BookID does not exist in Books does not appear. Both sides must have a match.

#### LEFT OUTER JOIN

Every row on the **left** side is preserved, even if no match exists on the right. Where there is no match, every column from the right table is filled with NULL.

```sql
SELECT c.CustomerName,
       COUNT(l.LoanID) AS TotalLoans
FROM   Customers AS c
LEFT JOIN Loans  AS l ON l.CustomerID = c.CustomerID
GROUP BY c.CustomerName;
```

Customers with zero loans now appear with `TotalLoans = 0` — because `COUNT(l.LoanID)` counts non-NULL values, and when there is no matching loan, `l.LoanID` is NULL, which COUNT skips. More on this in the Pitfalls section.

#### RIGHT OUTER JOIN

Mirror image of LEFT. Every row on the right is preserved, NULLs fill the left. In practice, most people rewrite RIGHT JOINs as LEFT JOINs by flipping the table order — both are equivalent, and LEFT JOIN reads more naturally.

#### FULL OUTER JOIN

Both sides are preserved. Rows with no match on either side appear, with NULLs filling the columns from the table that had no match. Useful for reconciliation queries — "show me everything from both tables and flag the gaps."

```sql
SELECT COALESCE(c.CustomerID, l.CustomerID) AS ID,
       c.CustomerName,
       l.LoanDate
FROM   Customers AS c
FULL OUTER JOIN Loans AS l ON l.CustomerID = c.CustomerID;
```

#### CROSS JOIN

Explicit Cartesian product — every row paired with every row. Rarely what you want for data queries, but occasionally useful for generating test data or building a calendar grid.

---

### Three-Valued Logic: TRUE, FALSE, and UNKNOWN

SQL does not work in a world of true and false. It works in a world of **TRUE, FALSE, and UNKNOWN**. Any comparison involving NULL produces UNKNOWN, not FALSE.

```sql
SELECT 1 WHERE NULL = NULL;   -- returns no rows: UNKNOWN, not TRUE
SELECT 1 WHERE NULL IS NULL;  -- returns one row: IS NULL is the correct test
```

The WHERE clause only passes rows where the condition evaluates to TRUE. Rows where the condition is UNKNOWN are silently dropped. This is the source of a huge category of bugs:

```sql
-- Intending to find all loans that are NOT for book 42:
SELECT * FROM Loans WHERE BookID <> 42;
```

If any `BookID` is NULL, those rows are silently excluded because `NULL <> 42` is UNKNOWN, not TRUE. If you want those rows, you must write:

```sql
SELECT * FROM Loans WHERE BookID <> 42 OR BookID IS NULL;
```

This three-valued logic applies everywhere: WHERE, HAVING, JOIN ON conditions, CASE WHEN, CHECK constraints.

---

### GROUP BY and Aggregation

`GROUP BY` collapses all rows that share the same combination of grouping columns into a single output row. Aggregate functions then operate on each group independently.

```sql
SELECT   c.CustomerName,
         b.Genre,
         COUNT(l.LoanID)       AS LoanCount,
         MAX(l.LoanDate)       AS MostRecentLoan
FROM     Customers AS c
LEFT JOIN Loans    AS l ON l.CustomerID = c.CustomerID
LEFT JOIN Books    AS b ON b.BookID     = l.BookID
GROUP BY c.CustomerName, b.Genre;
```

Rules that trip people up:

1. Every column in the SELECT list must either be in the GROUP BY clause **or** wrapped in an aggregate function. SQL Server enforces this strictly.
2. `COUNT(*)` counts rows. `COUNT(column)` counts non-NULL values in that column. These give different answers when NULLs are present.
3. `AVG(column)` ignores NULLs in its calculation. The denominator is the count of non-NULL values, not the count of all rows.

The five standard aggregate functions:

| Function | What it does | NULL handling |
|----------|-------------|---------------|
| `COUNT(*)` | Counts rows | NULLs included (it counts the row, not a value) |
| `COUNT(col)` | Counts non-NULL values | NULLs skipped |
| `SUM(col)` | Adds values | NULLs skipped |
| `AVG(col)` | Arithmetic mean | NULLs skipped from numerator and denominator |
| `MIN(col)` | Smallest value | NULLs skipped |
| `MAX(col)` | Largest value | NULLs skipped |

#### HAVING vs WHERE

**WHERE** filters rows **before** grouping. **HAVING** filters groups **after** grouping.

```sql
SELECT   c.CustomerName,
         COUNT(l.LoanID) AS LoanCount
FROM     Customers AS c
LEFT JOIN Loans    AS l ON l.CustomerID = c.CustomerID
WHERE    c.MembershipStatus = 'Active'      -- applied before grouping
GROUP BY c.CustomerName
HAVING   COUNT(l.LoanID) >= 3;              -- applied after grouping
```

A common mistake is putting an aggregate condition in WHERE. SQL Server will reject it with an error like "An aggregate may not appear in the WHERE clause unless it is in a subquery contained in a HAVING clause."

HAVING can reference aggregate expressions directly. You do not need to alias them first (though you can restate the expression).

---

### DISTINCT

`DISTINCT` removes duplicate rows from the result set. It is evaluated after all columns are resolved.

```sql
SELECT DISTINCT Genre FROM Books;
```

`COUNT(DISTINCT column)` counts the number of unique non-NULL values — a very common pattern for "how many different X values are in this group?"

```sql
SELECT CustomerName, COUNT(DISTINCT b.Genre) AS GenreVariety
FROM   Customers AS c
JOIN   Loans  AS l ON l.CustomerID = c.CustomerID
JOIN   Books  AS b ON b.BookID     = l.BookID
GROUP BY c.CustomerName;
```

---

### Subqueries: Scalar, IN, and EXISTS

A subquery is a SELECT nested inside another SQL statement. Three forms matter most at this tier.

#### Scalar Subquery

Returns exactly one row and one column. Can appear anywhere a single value is valid.

```sql
SELECT CustomerName,
       (SELECT COUNT(*) FROM Loans WHERE CustomerID = c.CustomerID) AS LoanCount
FROM   Customers AS c;
```

Useful for quick lookups but can be slow because the engine may re-execute the subquery for every row in the outer query. (Window functions and joins are usually better — see L04.)

#### IN Subquery

Tests whether a value appears in the result set of a subquery.

```sql
SELECT CustomerName
FROM   Customers
WHERE  CustomerID IN (SELECT CustomerID FROM Loans WHERE LoanDate >= '2024-01-01');
```

#### EXISTS Subquery (Correlated)

Tests whether a subquery returns at least one row. The inner query references a column from the outer query — this is what makes it "correlated."

```sql
SELECT CustomerName
FROM   Customers AS c
WHERE  EXISTS (
    SELECT 1
    FROM   Loans AS l
    WHERE  l.CustomerID = c.CustomerID
    AND    l.LoanDate >= '2024-01-01'
);
```

The `SELECT 1` inside EXISTS is conventional — EXISTS only cares whether any row is returned, not what is in the row.

#### The Critical Difference: IN vs EXISTS with NULLs

This is the most important gotcha in this lesson. **IN and EXISTS are not equivalent when the subquery can return NULLs.**

Consider a `BlockedCustomers` table that contains NULLs in the `CustomerID` column:

```sql
-- Suppose BlockedCustomers.CustomerID contains: 5, 10, NULL

SELECT CustomerName
FROM   Customers
WHERE  CustomerID NOT IN (SELECT CustomerID FROM BlockedCustomers);
```

This query returns **no rows at all** — even for customers whose ID is clearly not 5 or 10.

Why? NOT IN expands into a series of `<>` comparisons AND-ed together:

```
CustomerID <> 5 AND CustomerID <> 10 AND CustomerID <> NULL
```

The last comparison is UNKNOWN. UNKNOWN AND anything is not TRUE. So every row fails the WHERE clause.

The EXISTS version does not have this problem:

```sql
SELECT CustomerName
FROM   Customers AS c
WHERE  NOT EXISTS (
    SELECT 1
    FROM   BlockedCustomers AS b
    WHERE  b.CustomerID = c.CustomerID
);
```

This works correctly because the correlated subquery tests for a matching row, and the NULL in `BlockedCustomers.CustomerID` will not match any specific `c.CustomerID` (the comparison is UNKNOWN, so no match is found, so NOT EXISTS is TRUE for that customer).

**Rule of thumb:** When the subquery could ever contain NULLs, prefer EXISTS/NOT EXISTS over IN/NOT IN. If you are certain the subquery column is NOT NULL-constrained, IN is fine and often more readable.

---

### Set Operators: UNION, UNION ALL, INTERSECT, EXCEPT

Set operators combine the result sets of two SELECT statements. Both sides must have the same number of columns with compatible data types.

#### UNION

Returns all distinct rows from both result sets. Duplicates across the two sides are removed. Expensive because it requires a sort or hash to deduplicate.

```sql
SELECT CustomerName FROM ActiveCustomers
UNION
SELECT CustomerName FROM ArchivedCustomers;
```

#### UNION ALL

Returns all rows from both result sets, including duplicates. Much faster than UNION because no deduplication step is needed. Use UNION ALL by default and add DISTINCT later only if you need it.

#### INTERSECT

Returns only rows that appear in **both** result sets.

```sql
SELECT CustomerID FROM Loans
INTERSECT
SELECT CustomerID FROM Reservations;
-- Customers who have both an active loan and a reservation
```

#### EXCEPT

Returns rows from the first result set that do **not** appear in the second.

```sql
SELECT CustomerID FROM Customers
EXCEPT
SELECT CustomerID FROM Loans;
-- Customers who have never borrowed a book
```

INTERSECT and EXCEPT treat NULLs as equal to each other for the purpose of deduplication — unlike the `=` operator which returns UNKNOWN for NULL comparisons. This is one of the rare places where SQL departs from three-valued logic.

---

## The Workflow (Copy This)

Use this procedure every time you need to write a multi-table report query.

**1. Identify the grain.**
What does one row in the result represent? One customer? One customer-genre combination? One loan? Write it down. Every design decision flows from this.

**2. List the tables you need and why.**
For each table: "I need this table because it holds [column X], which I need to [filter / group / display]." If you cannot answer that, the table might not belong in the query.

**3. Draw the join path.**
Sketch which table connects to which via which key. There should be a continuous path with no Cartesian products.

**4. Decide join type for each join.**
Ask: "What should happen when the left side has no match on the right?" If the left row should disappear: INNER. If it should survive with NULLs: LEFT OUTER.

**5. Write the FROM + JOIN skeleton first, without any aggregation.**
Run it and inspect the raw rows. Verify that the join logic produces the grain you expect. Spot unexpected duplicates or missing rows now, before aggregation hides them.

**6. Add WHERE to filter unwanted rows before grouping.**
Only include conditions on raw row properties here (not aggregates).

**7. Add GROUP BY.**
List every non-aggregate column from the SELECT.

**8. Add aggregate functions to the SELECT.**
Use `COUNT(column)` not `COUNT(*)` when NULLs on that column mean "no match" (e.g., a LEFT JOINed column).

**9. Add HAVING to filter groups.**
Only put aggregate conditions here.

**10. Add ORDER BY last.**
ORDER BY is evaluated after everything else.

**11. Check your NULLs.**
Go back through every LEFT JOIN. Ask: "What happens to this row when there is no match?" Confirm your aggregates and CASE expressions handle NULL the way you intend.

---

## Produce the Artifact

The following schema and query are the deliverable for this lesson. Work through it step by step using the workflow above.

### Schema Setup

```sql
-- Run this to create the sample database
CREATE TABLE Customers (
    CustomerID      INT         PRIMARY KEY,
    CustomerName    NVARCHAR(100) NOT NULL,
    MembershipStatus NVARCHAR(20) NOT NULL DEFAULT 'Active'
);

CREATE TABLE Books (
    BookID    INT           PRIMARY KEY,
    Title     NVARCHAR(200) NOT NULL,
    Genre     NVARCHAR(50)  NOT NULL,
    PageCount INT           NULL
);

CREATE TABLE Loans (
    LoanID     INT     PRIMARY KEY,
    CustomerID INT     NOT NULL REFERENCES Customers(CustomerID),
    BookID     INT     NOT NULL REFERENCES Books(BookID),
    LoanDate   DATE    NOT NULL,
    ReturnDate DATE    NULL      -- NULL means still on loan
);

-- Sample data
INSERT INTO Customers VALUES (1,'Alice','Active'),(2,'Bob','Active'),(3,'Carol','Inactive'),(4,'Dave','Active');
INSERT INTO Books VALUES (1,'Dune','Sci-Fi',412),(2,'Foundation','Sci-Fi',244),(3,'Shogun','Historical',1152),(4,'Neuromancer','Sci-Fi',271),(5,'Rebecca','Mystery',449);
INSERT INTO Loans VALUES
  (1,1,1,'2024-01-10','2024-01-24'),
  (2,1,2,'2024-02-01',NULL),
  (3,1,4,'2024-03-15',NULL),
  (4,2,3,'2024-01-20','2024-02-10'),
  (5,2,5,'2024-02-28',NULL),
  (6,3,1,'2023-12-01','2023-12-15');
-- Dave (CustomerID 4) has no loans
-- Carol (CustomerID 3) has one loan but is Inactive
```

### The Report Query

**Goal:** For each active customer, show the number of books borrowed per genre, the most recent loan date, and flag whether they currently have any unreturned loans. Include active customers with zero loans (showing zero counts). Exclude any genre group with fewer than 2 loans.

```sql
SELECT
    c.CustomerName,
    COALESCE(b.Genre, '(No Loans)')           AS Genre,
    COUNT(l.LoanID)                            AS LoanCount,
    MAX(l.LoanDate)                            AS MostRecentLoan,
    CASE
        WHEN EXISTS (
            SELECT 1
            FROM   Loans AS ol
            WHERE  ol.CustomerID = c.CustomerID
            AND    ol.ReturnDate IS NULL
        )
        THEN 'Yes' ELSE 'No'
    END                                        AS HasOpenLoan
FROM       Customers AS c
LEFT JOIN  Loans     AS l ON l.CustomerID = c.CustomerID
LEFT JOIN  Books     AS b ON b.BookID     = l.BookID
WHERE      c.MembershipStatus = 'Active'
GROUP BY   c.CustomerName, b.Genre, c.CustomerID
HAVING     COUNT(l.LoanID) >= 2
        OR COUNT(l.LoanID) = 0          -- keep customers with no loans
ORDER BY   c.CustomerName, LoanCount DESC;
```

**Step through it:**

- `WHERE c.MembershipStatus = 'Active'` — Carol is excluded before grouping.
- LEFT JOINs — Dave (no loans) survives with NULLs in `l.*` and `b.*`.
- `COUNT(l.LoanID)` — counts non-NULL LoanIDs. Dave's group gets 0.
- `COALESCE(b.Genre, '(No Loans)')` — Dave's NULL genre becomes readable.
- `HAVING COUNT(l.LoanID) >= 2 OR COUNT(l.LoanID) = 0` — keeps genres with 2+ loans and the zero-loan rows.
- Correlated EXISTS — checks the outer `Customers` row (via `c.CustomerID`) for open loans.

### Proving EXISTS vs IN with NULLs

Run these two queries against your sample data. Then add a row with a NULL CustomerID to Loans and run them again.

```sql
-- Simulate a loan with NULL CustomerID (bypassing the FK for demonstration)
-- In a real constrained table, insert into a temp table instead:
CREATE TABLE #LoansWithNull (LoanID INT, CustomerID INT, BookID INT, LoanDate DATE, ReturnDate DATE);
INSERT INTO #LoansWithNull SELECT * FROM Loans;
INSERT INTO #LoansWithNull VALUES (99, NULL, 1, '2024-01-01', NULL);

-- Query A: NOT IN
SELECT CustomerName
FROM   Customers
WHERE  CustomerID NOT IN (SELECT CustomerID FROM #LoansWithNull);
-- Returns: 0 rows (the NULL poisons the IN list)

-- Query B: NOT EXISTS
SELECT CustomerName
FROM   Customers AS c
WHERE  NOT EXISTS (
    SELECT 1 FROM #LoansWithNull AS l WHERE l.CustomerID = c.CustomerID
);
-- Returns: Dave (the only customer with no matching loan row)

DROP TABLE #LoansWithNull;
```

The difference is dramatic and the cause is pure three-valued logic. Study it until it is reflex.

### UNION / INTERSECT / EXCEPT Exercises

```sql
-- Who borrowed a Sci-Fi book OR a Mystery book? (UNION deduplicates)
SELECT c.CustomerName FROM Customers AS c JOIN Loans AS l ON l.CustomerID=c.CustomerID JOIN Books AS b ON b.BookID=l.BookID WHERE b.Genre='Sci-Fi'
UNION
SELECT c.CustomerName FROM Customers AS c JOIN Loans AS l ON l.CustomerID=c.CustomerID JOIN Books AS b ON b.BookID=l.BookID WHERE b.Genre='Mystery';

-- Who borrowed BOTH a Sci-Fi AND a Mystery book?
SELECT c.CustomerName FROM Customers AS c JOIN Loans AS l ON l.CustomerID=c.CustomerID JOIN Books AS b ON b.BookID=l.BookID WHERE b.Genre='Sci-Fi'
INTERSECT
SELECT c.CustomerName FROM Customers AS c JOIN Loans AS l ON l.CustomerID=c.CustomerID JOIN Books AS b ON b.BookID=l.BookID WHERE b.Genre='Mystery';

-- Who borrowed Sci-Fi but NOT Mystery?
SELECT c.CustomerName FROM Customers AS c JOIN Loans AS l ON l.CustomerID=c.CustomerID JOIN Books AS b ON b.BookID=l.BookID WHERE b.Genre='Sci-Fi'
EXCEPT
SELECT c.CustomerName FROM Customers AS c JOIN Loans AS l ON l.CustomerID=c.CustomerID JOIN Books AS b ON b.BookID=l.BookID WHERE b.Genre='Mystery';
```

---

## Pitfalls

### 1. Forgetting LEFT JOIN when you need zero-count rows

**Mistake:** Using INNER JOIN for a "count per customer" query, then wondering why customers with no activity are missing from the report.

**Fix:** Use LEFT JOIN from the "always show" side to the "might be missing" side. Use `COUNT(l.LoanID)` (not `COUNT(*)`) so rows with no match count as zero, not one.

---

### 2. COUNT(*) vs COUNT(column) after a LEFT JOIN

```sql
-- WRONG: counts the row even when there is no matching loan
COUNT(*) AS LoanCount  -- Dave gets 1, not 0

-- RIGHT: counts non-NULL values in the joined table's key
COUNT(l.LoanID) AS LoanCount  -- Dave gets 0
```

**Fix:** After a LEFT JOIN, always aggregate on a column from the right (joined) table, not `*`, when you want "zero if no match."

---

### 3. Putting an aggregate in WHERE instead of HAVING

```sql
-- ERROR: "An aggregate may not appear in the WHERE clause..."
WHERE COUNT(l.LoanID) >= 2
```

**Fix:** Move it to HAVING. WHERE filters rows; HAVING filters groups.

---

### 4. NOT IN returning no rows because of a NULL in the subquery

As demonstrated above: a single NULL in the NOT IN list silently empties your result set.

**Fix:** Use NOT EXISTS, or add `WHERE column IS NOT NULL` inside the subquery if you are certain the NULLs are irrelevant:

```sql
WHERE CustomerID NOT IN (SELECT CustomerID FROM BlockedCustomers WHERE CustomerID IS NOT NULL)
```

---

### 5. Accidental Cartesian product from a missing ON clause

```sql
-- This is a CROSS JOIN in disguise — 4 customers x 5 books = 20 rows
FROM Customers, Books
```

Or in modern syntax, accidentally omitting part of the ON condition so the join matches too broadly.

**Fix:** Always use explicit JOIN syntax with a complete ON condition. After writing the FROM + JOIN block, check the row count against what you expect before adding aggregation.

---

### 6. GROUP BY on too few columns

```sql
-- ERROR if CustomerID is not in GROUP BY
SELECT c.CustomerID, c.CustomerName, COUNT(l.LoanID)
FROM   Customers AS c
LEFT JOIN Loans  AS l ON l.CustomerID = c.CustomerID
GROUP BY c.CustomerName;  -- Missing c.CustomerID
```

SQL Server will reject this because `CustomerID` is neither in GROUP BY nor in an aggregate. Even when columns are functionally dependent (CustomerID determines CustomerName), SQL Server requires you to be explicit — unless you have a PRIMARY KEY in the GROUP BY, in which case some engines relax this, but it is safer to always list all non-aggregate columns.

**Fix:** Include every non-aggregate SELECT column in GROUP BY.

---

### 7. UNION when you meant UNION ALL (and vice versa)

UNION does a sort pass to remove duplicates. On large result sets this is expensive. If you know the two sides are disjoint (no shared rows), use UNION ALL.

Conversely, if you use UNION ALL expecting deduplication, you get duplicates — a silent correctness bug.

**Fix:** Default to UNION ALL for performance. Add deduplication explicitly (`SELECT DISTINCT` around the UNION ALL or use UNION) only when you actually need it.

---

### 8. Correlated subqueries in SELECT running once per row

```sql
SELECT CustomerName,
       (SELECT COUNT(*) FROM Loans WHERE CustomerID = c.CustomerID) AS LoanCount
FROM   Customers AS c;
```

This logically executes the subquery once for every row in Customers. For small tables, it is fine. For large tables, it becomes a serious performance problem. The optimizer sometimes transforms it into a join, but not always.

**Fix:** Rewrite as a LEFT JOIN + GROUP BY, or at the next rung learn window functions (L04), which handle this class of problem elegantly.

---

## Terms Used

**Cartesian product** — The result of pairing every row in one table with every row in another, with no join condition. N rows × M rows = N×M output rows. The conceptual starting point for understanding joins.

**INNER JOIN** — A join that returns only rows where the ON condition is TRUE on both sides. Rows with no match are discarded.

**LEFT OUTER JOIN** — A join that preserves all rows from the left table; columns from the right table are NULL where no match exists.

**RIGHT OUTER JOIN** — Mirror of LEFT OUTER JOIN; all rows from the right table are preserved.

**FULL OUTER JOIN** — Both sides preserved; NULLs fill whichever side has no match.

**CROSS JOIN** — Explicit Cartesian product; every row paired with every row.

**Three-valued logic** — SQL's truth system of TRUE, FALSE, and UNKNOWN. Any comparison with NULL yields UNKNOWN. WHERE passes only TRUE rows.

**UNKNOWN** — The third truth value in SQL, produced by any comparison involving NULL. Neither TRUE nor FALSE.

**GROUP BY** — Clause that collapses rows sharing the same grouping-column values into one output row per group.

**Aggregate function** — A function that operates on a set of rows and returns a single value. Core examples: COUNT, SUM, AVG, MIN, MAX. All except COUNT(*) skip NULLs.

**HAVING** — Clause that filters groups after aggregation, analogous to WHERE for rows.

**DISTINCT** — Keyword that removes duplicate rows from a result set (or duplicate values within COUNT).

**Scalar subquery** — A subquery that returns exactly one row and one column; usable anywhere a single value is valid.

**Correlated subquery** — A subquery that references a column from the outer query, causing it to be re-evaluated for each outer row.

**IN** — Operator that tests whether a value appears in a list or subquery result. Subject to NULL-poisoning when used as NOT IN.

**EXISTS** — Operator that tests whether a subquery returns at least one row. Safer than IN when NULLs may be present.

**UNION** — Set operator that combines two result sets and removes duplicates.

**UNION ALL** — Set operator that combines two result sets including all duplicates; faster than UNION.

**INTERSECT** — Set operator that returns only rows present in both result sets.

**EXCEPT** — Set operator that returns rows from the first result set not present in the second.

**NULL poisoning** — The phenomenon where a NULL in a NOT IN list causes the entire condition to return UNKNOWN for every tested value, producing an empty result set.

**COALESCE** — Function that returns the first non-NULL argument from its list; used to substitute a default for NULL.

---

## Going Deeper

**Verify your join logic with row counts.** Before adding any aggregation, run `SELECT COUNT(*) FROM ... JOIN ...` and compare the result against your mental model. If you expected 100 rows and got 10,000, you have an accidental Cartesian product. If you expected 100 and got 80, you have an INNER JOIN eating rows that should appear.

**Practice the NULL proof.** Take any NOT IN query you write and ask: "Could this subquery ever return a NULL?" If yes, convert to NOT EXISTS. Build this as a habit now, before it costs you in production.

**Study COALESCE and ISNULL.** Both substitute defaults for NULLs, but they behave differently with data-type inference. COALESCE is ANSI standard; ISNULL is SQL Server-specific and slightly faster in some cases.

**Explore self-joins.** A table can join to itself (aliased as two different names) to express hierarchical or comparative relationships — e.g., "employees and their managers" from a single Employees table with a ManagerID column.

**Next rung — L03: Schema Design, Data Types, and Constraints.** Now that you can query across multiple tables, you are ready to design those tables: choosing the right data types, defining primary and foreign keys, and using constraints to let the database enforce the rules your join logic depends on.
