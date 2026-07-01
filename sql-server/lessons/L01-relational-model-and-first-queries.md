# The Relational Model and Your First Queries

> **Describe the result, not the steps**: SQL is a declarative language — you say what you want, and the engine decides how to get it.

**Tier:** Beginner  ·  **Lesson handle:** Against a sample database (AdventureWorks or WideWorldImporters), write a single-table SELECT that filters, sorts, and projects specific columns, and explain out loud why WHERE runs before ORDER BY even though you wrote ORDER BY last.

---

## Intuition

Imagine a spreadsheet — but one that the computer can enforce rules on. Every sheet is a **table**. Every column has a fixed type: this column holds dates, that one holds whole numbers, that one holds text up to 200 characters. You cannot put a name in the price column without the database rejecting it. Every row is one fact about the world — one customer, one product, one order line.

Now imagine you want to find every product that costs more than fifty dollars, sorted by price descending. In a spreadsheet, you might scroll, click a filter, drag a sort handle. In SQL, you write one sentence:

```sql
SELECT Name, ListPrice
FROM   Production.Product
WHERE  ListPrice > 50
ORDER BY ListPrice DESC;
```

That is the entire idea. You *describe* the result set — which columns, from which table, under which conditions, in which order — and the database engine figures out the mechanics. You do not write a loop. You do not tell it to check row 1, then row 2, then row 3. You say: "give me this shape of data that satisfies this condition." The engine handles the rest.

This is the mental shift that unlocks SQL. The language is **declarative**: specification of the output, not a procedure. Beginners often struggle because they keep reaching for loops and if-statements. That reflex comes from procedural languages (Python, JavaScript, C#). SQL rewards letting go of it.

The second thing to internalize is that a **relational database** enforces structure and integrity that a spreadsheet does not. Columns have types. Primary keys prevent duplicate rows. Foreign keys link tables together correctly. NULL is a first-class concept representing "value unknown or not applicable" — and it behaves in ways that quietly surprise you if you have not been warned.

Hold those two ideas — declarative querying and structured integrity — and every concept in this guide will click into place.

---

## What's Actually Happening

### The relational model, briefly

The relational model was formalized by E.F. Codd in 1970. The core idea is that data is stored in **relations** — which in practice means tables. Each table has a fixed set of named, typed columns (the schema), and zero or more rows of data (the instances). The order of rows in a table is undefined: you get no guarantee that row 3 today is row 3 tomorrow unless you explicitly ask for an ORDER BY.

A **primary key** is one or more columns whose values uniquely identify every row in the table. `Production.Product` has a `ProductID` column; no two products share that number. A **foreign key** is one or more columns in one table that refer to the primary key of another table, enforcing referential integrity: you cannot create an order line for a product that does not exist.

**NULL** is not zero, not an empty string, not false. It means "unknown" or "not applicable." Three-valued logic flows from this: a comparison against NULL — `Price > 50` when Price is NULL — yields neither TRUE nor FALSE, but UNKNOWN. UNKNOWN rows are filtered out by WHERE. This will catch you out eventually; lesson 2 covers it in depth.

### The SQL Server product family

**SQL Server** is Microsoft's on-premises relational database engine. It ships in several editions (Express, Developer, Standard, Enterprise — verify current feature differences in Microsoft's official documentation). The same core engine is also available as:

- **Azure SQL Database** — a fully managed cloud service; single database or elastic pool
- **Azure SQL Managed Instance** — near-100% compatibility with on-premises SQL Server, managed by Azure
- **Azure SQL Edge** — optimized for IoT/edge scenarios

All of them speak **T-SQL** (Transact-SQL), which is Microsoft's dialect of the SQL standard. T-SQL extends standard SQL with procedural constructs (IF, WHILE, variables), error handling (TRY/CATCH), window functions, common table expressions, and much more. When you see differences between what a book says and what SQL Server does, the differences usually come from T-SQL extensions or SQL Server-specific syntax. When in doubt, check the official Microsoft documentation.

### Connecting to a server

Two free tools are the standard choices:

**SQL Server Management Studio (SSMS)** — the traditional Windows GUI. Rich tooling, Object Explorer, query editor, graphical execution plans. Heavyweight, Windows-only. The choice for DBA-heavy work.

**Azure Data Studio (ADS)** — a lighter cross-platform editor built on VS Code. Notebooks, extensions, cleaner UI. The choice if you work across platforms or prefer a modern editor experience.

Both connect via the same login dialog:
- **Server name** — the hostname or IP, sometimes with an instance name appended: `MYSERVER\SQLEXPRESS` or `localhost`
- **Authentication** — Windows Authentication (uses your OS login) or SQL Server Authentication (username + password)
- **Database** — you can connect to the server and then `USE <database>`, or specify it at connection time

### The sample databases

This lesson uses **AdventureWorks** — a fictional bicycle company database provided by Microsoft for learning purposes. You can also use **WideWorldImporters** (a newer sample with wider scenario coverage). Both are free downloads from Microsoft's GitHub. Installation is usually: download the `.bak` file, then restore it via SSMS or a T-SQL RESTORE command. Verify the current download location in the official documentation.

`AdventureWorks` is organized into schemas: `Production` (products, work orders), `Sales` (customers, orders), `Person` (contact info), `HumanResources` (employees), `Purchasing` (vendors). When you reference a table you typically write `Schema.TableName`, e.g. `Production.Product`.

### The SELECT statement and logical evaluation order

Here is the full shape of a single-table SELECT with all clauses you will use in this lesson:

```sql
SELECT  [DISTINCT] <column list | *>
FROM    <table>
WHERE   <filter condition>
ORDER BY <column> [ASC | DESC];
```

The critical insight is that **the order you write the clauses is not the order the engine evaluates them**. Logical evaluation order is:

1. **FROM** — identify the source table (or tables, for joins)
2. **WHERE** — filter rows that satisfy the condition
3. **SELECT** — project (choose) columns and compute expressions
4. **ORDER BY** — sort the surviving rows

This matters immediately when you try to alias a column in SELECT and then filter on that alias in WHERE:

```sql
-- This FAILS:
SELECT ListPrice * 0.9 AS DiscountedPrice
FROM   Production.Product
WHERE  DiscountedPrice < 100;   -- DiscountedPrice does not exist yet when WHERE runs

-- This WORKS:
SELECT ListPrice * 0.9 AS DiscountedPrice
FROM   Production.Product
WHERE  ListPrice * 0.9 < 100;
```

WHERE runs before SELECT evaluates the alias. You have to repeat the expression in WHERE, or wrap it in a subquery or CTE (covered in later lessons). Once you internalize the evaluation order, this behavior goes from confusing to obvious.

### Filtering with WHERE

The WHERE clause accepts a Boolean expression built from:

**Comparison operators:**
```sql
WHERE ListPrice > 50
WHERE ListPrice >= 50
WHERE ListPrice < 50
WHERE ListPrice <= 50
WHERE ListPrice = 50
WHERE ListPrice <> 50    -- not equal; != also works in T-SQL
```

**BETWEEN — inclusive range:**
```sql
WHERE ListPrice BETWEEN 50 AND 200
-- equivalent to: WHERE ListPrice >= 50 AND ListPrice <= 200
```

BETWEEN is always inclusive on both ends. Use it for ranges of numbers or dates when you want clean, readable SQL.

**IN — membership in a list:**
```sql
WHERE Color IN ('Red', 'Blue', 'Black')
-- equivalent to: WHERE Color = 'Red' OR Color = 'Blue' OR Color = 'Black'
```

IN is cleaner than chaining ORs. It also has a NOT IN variant — but be careful with NOT IN when NULLs are involved (lesson 2 covers the gotcha).

**LIKE — pattern matching on strings:**
```sql
WHERE Name LIKE 'Road%'        -- starts with "Road"
WHERE Name LIKE '%Bike%'       -- contains "Bike" anywhere
WHERE Name LIKE 'HL Road%'     -- starts with "HL Road"
WHERE Name LIKE '_oad%'        -- second through end starts with "oad"; _ matches one character
WHERE Name NOT LIKE '%Junior%' -- does not contain "Junior"
```

The two wildcard characters in LIKE:
- `%` — matches zero or more characters
- `_` — matches exactly one character

LIKE is case-insensitive by default on most SQL Server collations. Performance note: a leading `%` (e.g. `LIKE '%Bike%'`) cannot use an index efficiently — it forces a full scan. Fine for learning, worth knowing for production.

**Combining conditions with AND, OR, NOT:**
```sql
WHERE Color = 'Red' AND ListPrice > 100
WHERE Color = 'Red' OR  Color = 'Blue'
WHERE NOT (Color = 'Red')
```

AND binds tighter than OR. Use parentheses to make intent explicit:

```sql
-- Ambiguous intent:
WHERE Color = 'Red' OR Color = 'Blue' AND ListPrice > 100

-- What SQL Server evaluates (AND first):
WHERE Color = 'Red' OR (Color = 'Blue' AND ListPrice > 100)

-- If you meant both colors with the price filter, write it explicitly:
WHERE (Color = 'Red' OR Color = 'Blue') AND ListPrice > 100
```

### Projecting columns with SELECT

`SELECT *` retrieves all columns. It is convenient for exploration and terrible for production code — the column list is implicit, fragile to schema changes, and often returns far more data than needed. Always name your columns explicitly once you know what you need:

```sql
SELECT ProductID, Name, Color, ListPrice, Size
FROM   Production.Product
WHERE  ListPrice > 100;
```

You can compute expressions in the SELECT list:

```sql
SELECT Name,
       ListPrice,
       ListPrice * 0.9          AS SalePrice,
       ListPrice - ListPrice * 0.9 AS Discount
FROM   Production.Product
WHERE  ListPrice > 100;
```

Column aliases (the AS keyword) rename the column in the result set. AS is optional — `ListPrice * 0.9 SalePrice` also works — but writing AS is clearer and should be your habit.

### Sorting with ORDER BY

ORDER BY is the only way to guarantee sort order in SQL. Without it, you have no promise about the order of rows returned. The engine may return them in whatever order is most convenient.

```sql
ORDER BY ListPrice DESC          -- most expensive first
ORDER BY ListPrice ASC           -- least expensive first (ASC is the default)
ORDER BY Name                    -- alphabetically ascending
ORDER BY Color, ListPrice DESC   -- sort by color first; within each color, most expensive first
```

ORDER BY can reference column names, column aliases, or column positions (e.g. `ORDER BY 3` for the third SELECT column). Use column names or aliases — positional references are brittle and hard to read.

NULL values sort before other values by default in SQL Server (they sort as "less than" everything). Be aware of this if sorting on nullable columns.

### DISTINCT

DISTINCT removes duplicate rows from the result set, evaluated after the SELECT projection:

```sql
SELECT DISTINCT Color
FROM   Production.Product;
```

This returns each color value exactly once. DISTINCT applies to the entire row as projected — if you SELECT two columns, a row is a duplicate only if both column values match.

---

## The Workflow (Copy This)

Follow this sequence every time you sit down to write a first query against an unfamiliar table.

**1. Connect and orient.**
Open SSMS or Azure Data Studio. Connect to your server. In the Object Explorer / connections panel, expand the AdventureWorks database. Expand Tables. You will see entries like `Production.Product`, `Sales.SalesOrderHeader`, etc.

**2. Read the table schema before writing anything.**
Right-click the table → "Design" (SSMS) or run:
```sql
USE AdventureWorks2019;   -- or whatever your database name is

SELECT COLUMN_NAME, DATA_TYPE, IS_NULLABLE, CHARACTER_MAXIMUM_LENGTH
FROM   INFORMATION_SCHEMA.COLUMNS
WHERE  TABLE_SCHEMA = 'Production'
  AND  TABLE_NAME   = 'Product'
ORDER BY ORDINAL_POSITION;
```
Know what columns exist and what types they have before you write a WHERE clause.

**3. Preview the data.**
```sql
SELECT TOP 10 *
FROM Production.Product;
```
TOP 10 limits the result to 10 rows. This is your sanity check: what does real data look like? Are there NULLs in Color? What do Size values look like?

**4. Write the WHERE clause first, test it.**
Start with filtering, before worrying about which columns you want:
```sql
SELECT *
FROM   Production.Product
WHERE  ListPrice > 100;
```
Check the row count. Does it match your expectation?

**5. Narrow the column list.**
Replace `*` with only the columns you need:
```sql
SELECT ProductID, Name, Color, ListPrice, Size
FROM   Production.Product
WHERE  ListPrice > 100;
```

**6. Add ORDER BY.**
```sql
SELECT ProductID, Name, Color, ListPrice, Size
FROM   Production.Product
WHERE  ListPrice > 100
ORDER BY ListPrice DESC;
```

**7. Read the result out loud.**
Literally say: "I'm looking at products that cost more than a hundred dollars, ordered from most to least expensive. I can see ProductID, Name, Color, Price, and Size." If you cannot narrate the result, you do not fully understand what the query is doing.

**8. Save the query.**
In SSMS: File → Save. In ADS: Ctrl+S. Name it something meaningful. Build a folder of working queries; they become your reference library.

---

## Produce the Artifact

Write and run each of the following queries against AdventureWorks. For each one, after running it, answer the question in a comment above the query.

```sql
-- ============================================================
-- ARTIFACT: L01 — Single-table SELECT practice
-- Database: AdventureWorks2019 (or your version)
-- ============================================================

USE AdventureWorks2019;
GO

-- ------------------------------------------------------------
-- Query 1: Basic projection and filter
-- Question: How many products cost more than $500?
-- ------------------------------------------------------------
SELECT ProductID,
       Name,
       ListPrice
FROM   Production.Product
WHERE  ListPrice > 500
ORDER BY ListPrice DESC;


-- ------------------------------------------------------------
-- Query 2: BETWEEN for a price range
-- Question: How many products are priced between $100 and $300?
-- ------------------------------------------------------------
SELECT ProductID,
       Name,
       Color,
       ListPrice
FROM   Production.Product
WHERE  ListPrice BETWEEN 100 AND 300
ORDER BY Name;


-- ------------------------------------------------------------
-- Query 3: IN for category membership
-- Question: Which products come in Red, Blue, or Black?
-- ------------------------------------------------------------
SELECT ProductID,
       Name,
       Color,
       ListPrice
FROM   Production.Product
WHERE  Color IN ('Red', 'Blue', 'Black')
ORDER BY Color, Name;


-- ------------------------------------------------------------
-- Query 4: LIKE for name pattern
-- Question: Which products have "Road" anywhere in their name?
-- ------------------------------------------------------------
SELECT ProductID,
       Name,
       ListPrice
FROM   Production.Product
WHERE  Name LIKE '%Road%'
ORDER BY Name;


-- ------------------------------------------------------------
-- Query 5: Compound condition (AND + OR with parens)
-- Question: Red OR Blue products that cost more than $500?
-- ------------------------------------------------------------
SELECT ProductID,
       Name,
       Color,
       ListPrice
FROM   Production.Product
WHERE  (Color = 'Red' OR Color = 'Blue')
  AND  ListPrice > 500
ORDER BY ListPrice DESC;


-- ------------------------------------------------------------
-- Query 6: Computed column + alias
-- Question: What would a 10% discount look like on products over $1000?
-- ------------------------------------------------------------
SELECT ProductID,
       Name,
       ListPrice,
       ListPrice * 0.90          AS DiscountedPrice,
       ListPrice - ListPrice * 0.90 AS SavingsAmount
FROM   Production.Product
WHERE  ListPrice > 1000
ORDER BY ListPrice DESC;


-- ------------------------------------------------------------
-- Query 7: DISTINCT
-- Question: What are the distinct colors in the product catalog?
-- ------------------------------------------------------------
SELECT DISTINCT Color
FROM   Production.Product
ORDER BY Color;


-- ------------------------------------------------------------
-- Query 8: Evaluation-order test (make this fail, then fix it)
-- First, run the broken version to see the error:
-- ------------------------------------------------------------
/*
SELECT Name,
       ListPrice * 0.90 AS DiscountedPrice
FROM   Production.Product
WHERE  DiscountedPrice < 500;   -- intentionally broken: alias not visible in WHERE
*/

-- Now run the fixed version:
SELECT Name,
       ListPrice * 0.90 AS DiscountedPrice
FROM   Production.Product
WHERE  ListPrice * 0.90 < 500
ORDER BY DiscountedPrice DESC;
```

After running all eight queries, write a comment at the top of the file that answers: "Why does Query 8's broken version fail, even though DiscountedPrice appears in the SELECT list above the WHERE clause?"

The answer you should land on: **because WHERE is evaluated before SELECT in logical processing order, so the alias does not exist yet when the WHERE clause runs.**

---

## Pitfalls

### 1. SELECT * in production code

`SELECT *` returns every column, including ones added later. Your application breaks when a new column appears, or you return ten times the data you needed. Fix: always name your columns explicitly.

```sql
-- Fragile:
SELECT * FROM Production.Product;

-- Robust:
SELECT ProductID, Name, ListPrice FROM Production.Product;
```

### 2. Forgetting that ORDER BY is the only sort guarantee

Tables have no inherent order. If you read 1000 rows today without ORDER BY and they come back alphabetically, that is a coincidence based on how data happens to be laid out on disk or cached in memory. Tomorrow it could be different. Fix: whenever order matters, write ORDER BY.

### 3. NULL comparisons always return UNKNOWN

```sql
-- These do NOT return rows where Color is NULL:
WHERE Color = NULL
WHERE Color <> NULL

-- This is correct:
WHERE Color IS NULL
WHERE Color IS NOT NULL
```

The = operator cannot test for NULL. NULL compared to anything — including NULL — yields UNKNOWN. Fix: always use IS NULL / IS NOT NULL for null checks. (Lesson 2 covers NULL and three-valued logic in depth.)

### 4. BETWEEN is always inclusive

```sql
WHERE ListPrice BETWEEN 100 AND 200
-- includes 100 and 200 exactly
```

If you want exclusive bounds, use `> 100 AND < 200`. BETWEEN is a readability convenience, not a shortcut for exclusive ranges.

### 5. NOT IN with NULLs silently returns zero rows

```sql
-- If the sublist contains even one NULL, this returns nothing:
WHERE Color NOT IN ('Red', NULL)
```

This is a lesson-2 topic, but plant the flag now: NOT IN is dangerous when the list can contain NULLs. Fix: use NOT EXISTS or IS NOT NULL filters (explained in lesson 2).

### 6. LIKE with a leading wildcard forces a full scan

```sql
WHERE Name LIKE '%Road%'   -- must read every row to find "Road" anywhere
WHERE Name LIKE 'Road%'    -- can use an index to seek to rows starting with "Road"
```

For learning purposes this does not matter. At scale it matters a lot. Fix: when possible, move wildcards to the end. For full-text search requirements, SQL Server has a full-text indexing feature.

### 7. Ambiguous operator precedence with AND and OR

```sql
-- What you wrote:
WHERE Color = 'Red' OR Color = 'Blue' AND ListPrice > 500

-- What SQL Server evaluates (AND binds first):
WHERE Color = 'Red' OR (Color = 'Blue' AND ListPrice > 500)
```

This is a logic bug that returns too many rows (all red products regardless of price). Fix: use parentheses whenever you mix AND and OR. Never rely on operator precedence to communicate intent.

### 8. Assuming T-SQL is identical to standard SQL

T-SQL is Microsoft's dialect. `TOP`, `IDENTITY`, `GETDATE()`, `ISNULL()`, `PRINT`, `GO` — these are T-SQL-specific. Code written for SQL Server often needs adjustment to run on PostgreSQL, MySQL, or Oracle. Fix: when reading generic SQL tutorials, verify that specific functions and syntax work in T-SQL.

### 9. Not using the correct database context

Forgetting `USE AdventureWorks2019` and running queries against `master` or the wrong database is a classic beginner mistake. Fix: always include `USE <database>` at the top of your script, or verify the database selector in your tool's toolbar.

---

## Terms Used

**Relation / Table** — The core data structure in a relational database. A table has a fixed schema (named, typed columns) and zero or more rows.

**Row / Record / Tuple** — One instance of data in a table. Every row must satisfy all column constraints.

**Column / Attribute / Field** — A named, typed slot in a table's schema. All values in a column share the same data type.

**Primary key** — One or more columns whose values uniquely identify every row in a table. No two rows may share the same primary key value; primary key columns may not be NULL.

**Foreign key** — One or more columns in one table that reference the primary key of another table, enforcing referential integrity.

**NULL** — A special marker meaning "value unknown" or "not applicable." NULL is not zero, not empty string, not false. Comparisons with NULL yield UNKNOWN, not TRUE or FALSE.

**Three-valued logic** — The logic system SQL uses: TRUE, FALSE, and UNKNOWN. A WHERE clause keeps only rows where the condition evaluates to TRUE; UNKNOWN rows are discarded.

**Declarative language** — A language where you specify what you want, not how to compute it. SQL is declarative; Python loops are procedural.

**T-SQL (Transact-SQL)** — Microsoft's dialect of SQL, used by SQL Server and Azure SQL. Adds procedural constructs, error handling, and many extensions on top of standard SQL.

**SQL Server** — Microsoft's relational database engine, available on-premises and in Azure (Azure SQL Database, Azure SQL Managed Instance).

**SSMS (SQL Server Management Studio)** — Microsoft's primary GUI tool for connecting to and managing SQL Server instances.

**Azure Data Studio (ADS)** — A cross-platform, VS Code-based editor for SQL Server and Azure SQL.

**Schema** — In SQL Server, a namespace that groups tables and other objects within a database. `Production.Product` means table `Product` in schema `Production`.

**SELECT** — The SQL statement for reading data. Specifies which columns to return (projection), which table to read from, which rows to keep (filtering), and how to order the result.

**Projection** — Choosing a subset of columns from a table. The SELECT list is the projection.

**Predicate / Filter condition** — A Boolean expression in a WHERE clause that determines which rows survive into the result set.

**Logical evaluation order** — The conceptual order in which SQL clauses are processed: FROM → WHERE → SELECT → ORDER BY. This differs from the written order.

**BETWEEN** — Inclusive range filter shorthand. `x BETWEEN a AND b` is equivalent to `x >= a AND x <= b`.

**IN** — Membership test. `x IN (a, b, c)` is equivalent to `x = a OR x = b OR x = c`.

**LIKE** — String pattern matching. `%` matches any sequence of characters; `_` matches exactly one character.

**ORDER BY** — The clause that sorts the result set. The only way to guarantee row order; without it, order is undefined.

**DISTINCT** — Eliminates duplicate rows from the result set, evaluated after projection.

**TOP** — T-SQL-specific clause that limits the number of rows returned. `SELECT TOP 10 *` returns at most 10 rows.

**Alias (AS)** — A temporary name given to a column expression or table in a query. `ListPrice * 0.9 AS SalePrice` gives the expression the name SalePrice in the result set.

**AdventureWorks** — A sample database provided by Microsoft representing a fictional bicycle company. Commonly used in SQL Server tutorials and documentation.

---

## Going Deeper

This lesson gave you the foundation: tables hold typed rows, SQL is declarative, and a single SELECT can filter, sort, and project against one table. The next natural questions are all about what happens when you need data from more than one table, or when you need to summarize many rows into one number.

**Practice before moving on:**
- Write at least five queries of your own against AdventureWorks — not variations of the examples above, but queries driven by questions you actually want to answer. ("How many products have no color listed?" "What is the most expensive product in each size?")
- For each query, speak the logical evaluation order out loud before you run it.
- Find one case where NULL behavior surprised you. Note it.

**What to study next:**

- **NULL and three-valued logic in detail** — understanding IS NULL, IS NOT NULL, and why NOT IN with NULLs is a trap.
- **Aggregate functions** — COUNT, SUM, AVG, MIN, MAX let you compute summaries over sets of rows. They require GROUP BY and introduce HAVING.
- **Joins** — INNER JOIN, LEFT JOIN, RIGHT JOIN, FULL OUTER JOIN combine rows from two or more tables on a matching condition. This is where the relational model's power becomes obvious.

**Bridge to Lesson 2:** Everything in this lesson worked with one table. The moment you need "all customers and their orders" or "all products with no sales," you need joins — and you will immediately hit the question of what happens to rows that have no match. That is exactly what Lesson 2 (Joins, Aggregation, and Set Logic) is about. The NULL behavior you learned here is the key to understanding why LEFT JOIN keeps unmatched rows with NULL in the joined columns — and why that matters.
