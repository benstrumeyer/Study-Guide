# Relational Foundations and the Query Mental Model
> **Bedrock before bricks**: Understand what a relational database actually is and how a single SELECT gets resolved — because every tuning decision, every join, every index choice you make on later rungs rests on this.

**Tier:** Beginner  ·  **Lesson handle:** Given a small multi-table schema, hand-trace a SELECT with WHERE, GROUP BY, HAVING, and ORDER BY by writing out which clause runs in what order and what NULL does at each step — then confirm against psql output.

---

## Intuition

Imagine a library. Not a web app, not a file system — a physical library with index cards.

Each **table** is a card catalog drawer. Every drawer has a fixed set of labeled slots on each card (columns), and every card in that drawer uses exactly those same slots. The cards are the **rows**. There is no natural order to the cards in the drawer — they were added over time and the drawer does not sort itself. If you want them in alphabetical order, you sort them yourself at retrieval time.

Now imagine you want to answer: "Which authors published more than two books after 2010, and what is their average page count?" You cannot answer that by staring at one card. You have to:

1. Pull the right drawer (FROM).
2. Discard cards that don't match your criteria (WHERE).
3. Group the remaining cards by author (GROUP BY).
4. Discard groups that are too small (HAVING).
5. For each surviving group, compute what you actually want to know (SELECT).
6. Arrange the answer cards in presentation order (ORDER BY).
7. Hand the top few to the reader (LIMIT).

That is the logical order of SQL evaluation, and it is not the order you type the clauses. You type SELECT first because English puts the answer before the method. The database evaluates FROM first because it needs data before it can do anything else.

This gap — **write order vs. evaluation order** — is the single most common source of beginner SQL confusion. Lock it in now and you will almost never write a broken query again.

---

## What's actually happening

### The relational model in one paragraph

Postgres stores data in **relations** (tables). A relation is a set of tuples (rows), each conforming to the same schema: an ordered list of (attribute name, data type) pairs (columns). "Set" is load-bearing: sets have no duplicates and no inherent order. In practice Postgres stores rows in heap files and they come back in whatever order the planner finds them, unless you ask for ORDER BY. Never assume order without it.

### Keys and integrity

A **primary key** (PK) is a column or combination of columns whose value uniquely identifies each row. Postgres enforces this with a unique index and a NOT NULL constraint. Every table should have one. Without it, you cannot reliably reference a specific row from another table.

A **foreign key** (FK) is a column in one table whose values must exist as primary key values in another table. This is **referential integrity**: Postgres refuses to insert a row that points at a parent row that does not exist, and (depending on your ON DELETE clause) it will cascade or block deletes of parent rows that are still referenced. FKs are the mechanism that makes "relational" meaningful — they are the explicit, enforced edges between tables.

```sql
CREATE TABLE authors (
    author_id   serial      PRIMARY KEY,
    name        text        NOT NULL,
    country     text
);

CREATE TABLE books (
    book_id     serial          PRIMARY KEY,
    author_id   integer         NOT NULL REFERENCES authors(author_id),
    title       text            NOT NULL,
    published   date            NOT NULL,
    pages       integer,
    in_print    boolean         NOT NULL DEFAULT true
);
```

`authors.author_id` is the PK of `authors`. `books.author_id` is a FK pointing at it. Postgres will not let you insert a book with an `author_id` that has no matching author.

### Data types: why they matter

Types are not cosmetic. They determine what operations are legal, how values compare, and how much storage each row requires.

| Type | What it stores | Common gotcha |
|---|---|---|
| `text` / `varchar(n)` | Arbitrary Unicode strings | `varchar(n)` truncates on insert if you are not careful |
| `integer` / `bigint` | Whole numbers, signed | `integer` overflows around ±2 billion; use `bigint` for IDs at scale |
| `numeric(p,s)` | Exact decimal, arbitrary precision | Slower than `float`; use for money and anything where rounding is unacceptable |
| `float` / `double precision` | IEEE 754 floating point | Inexact; `0.1 + 0.2 != 0.3` — do not store money here |
| `boolean` | `true` / `false` / `NULL` | Three-valued, not two-valued — see NULL section below |
| `date` | Calendar date, no time | Stored as days since epoch |
| `timestamptz` | Timestamp with time zone | Stored as UTC internally; displayed in session time zone. Prefer this over `timestamp` for almost everything |
| `jsonb` | Binary JSON | Covered in depth in rung 9 |

Use `timestamptz` (timestamp with time zone) by default for any timestamp column. It stores UTC, converts on display, and avoids the silent off-by-timezone bugs that haunt applications built on bare `timestamp`.

### NULL: the uninvited third value

NULL means "value unknown or inapplicable." It is not zero, not empty string, not false. It is the absence of a value.

This creates **three-valued logic** (3VL): an expression involving NULL is not TRUE or FALSE — it is UNKNOWN.

```
5 = 5        → TRUE
5 = 6        → FALSE
5 = NULL     → UNKNOWN
NULL = NULL  → UNKNOWN
```

That last one trips everyone up. NULL does not equal NULL. Two unknowns are still unknown, not equal. In a WHERE clause, only rows that evaluate to TRUE pass through. Rows that evaluate to UNKNOWN — including `column = NULL` — are silently filtered out.

```sql
-- This finds nothing, even for rows where pages IS NULL:
WHERE pages = NULL

-- This is correct:
WHERE pages IS NULL

-- And its negation:
WHERE pages IS NOT NULL
```

The same three-valued logic applies to `AND` and `OR`:

| A | B | A AND B | A OR B |
|---|---|---|---|
| TRUE | UNKNOWN | UNKNOWN | TRUE |
| FALSE | UNKNOWN | FALSE | UNKNOWN |
| UNKNOWN | UNKNOWN | UNKNOWN | UNKNOWN |

This matters the moment you write `WHERE NOT (condition)` and the condition involves a nullable column. `NOT UNKNOWN` is still UNKNOWN, not TRUE. Rows with NULL in the condition column will not appear in either side of a negation.

In aggregates, NULL is ignored by default: `SUM`, `COUNT(col)`, `AVG`, and friends skip NULL values. `COUNT(*)` counts rows regardless of NULLs; `COUNT(col)` counts only non-NULL values in that column — a difference that frequently surprises.

### The logical order of clause evaluation

This is the heart of the lesson. SQL is written in this order:

```sql
SELECT   ...
FROM     ...
WHERE    ...
GROUP BY ...
HAVING   ...
ORDER BY ...
LIMIT    ...
```

But the database evaluates it in this order:

```
1. FROM        — identify the source rows (and join tables together)
2. WHERE       — filter individual rows
3. GROUP BY    — collapse rows into groups
4. HAVING      — filter groups
5. SELECT      — compute output expressions per row or per group
6. ORDER BY    — sort the result set
7. LIMIT       — truncate to N rows
```

Each step receives the output of the previous step as its input. This is why:

- You cannot use a SELECT alias in a WHERE clause. WHERE runs before SELECT, so the alias does not exist yet.
- You can use a SELECT alias in ORDER BY. ORDER BY runs after SELECT.
- You cannot filter on an aggregate (`SUM`, `COUNT`) in a WHERE clause. Aggregates are computed in the SELECT step or implied by GROUP BY, both of which come after WHERE. Use HAVING for aggregate filters.
- A LIMIT without ORDER BY returns an arbitrary subset of rows — not the first N rows inserted, not any predictable N rows.

---

## The workflow (copy this)

Work through this procedure every time you write or debug a non-trivial SELECT. It takes thirty seconds and catches most mistakes before you run the query.

**Step 1 — Identify the tables (FROM)**
Write down every table your query touches. Note which columns are available from each.

**Step 2 — Trace the WHERE filter**
For each condition in your WHERE clause, ask: which rows survive? Watch for nullable columns — write out what happens when the column is NULL.

**Step 3 — Map GROUP BY to columns**
After WHERE, you have a filtered row set. GROUP BY collapses it into one row per unique combination of the grouped columns. Everything you SELECT must be either a grouped column or an aggregate expression. If you SELECT a non-grouped, non-aggregated column, Postgres will give you an error (unlike MySQL, which silently returns arbitrary values).

**Step 4 — Apply HAVING**
HAVING filters groups, not rows. Only groups satisfying the HAVING predicate survive to the SELECT step.

**Step 5 — Compute SELECT expressions**
Now compute your output: aliases, arithmetic, aggregate results, CASE expressions. Column aliases defined here are visible in ORDER BY but not anywhere earlier.

**Step 6 — Sort with ORDER BY**
Specify columns or expressions. Always provide ORDER BY when the calling code depends on row order.

**Step 7 — Apply LIMIT / OFFSET**
Truncate. Remember: without ORDER BY, LIMIT returns arbitrary rows.

**Step 8 — Run and compare**
Run in psql. Compare the output to your mental trace. Any surprise is a signal to re-examine your NULL handling or your understanding of which clause ran first.

---

## Produce the artifact

Use the schema below. Set it up in a local Postgres instance and hand-trace the query before running it. Write your trace as comments in the SQL file, then run it and confirm.

### Setup

```sql
-- Run once to create the sandbox
CREATE TABLE authors (
    author_id   serial      PRIMARY KEY,
    name        text        NOT NULL,
    country     text                    -- nullable on purpose
);

CREATE TABLE books (
    book_id     serial          PRIMARY KEY,
    author_id   integer         NOT NULL REFERENCES authors(author_id),
    title       text            NOT NULL,
    published   date            NOT NULL,
    pages       integer,                -- nullable on purpose
    in_print    boolean         NOT NULL DEFAULT true
);

-- Seed data
INSERT INTO authors (name, country) VALUES
    ('Ursula K. Le Guin',  'USA'),
    ('Stanislaw Lem',      'Poland'),
    ('N.K. Jemisin',       'USA'),
    ('Olga Tokarczuk',     NULL);       -- country unknown

INSERT INTO books (author_id, title, published, pages, in_print) VALUES
    (1, 'The Left Hand of Darkness',    '1969-03-01', 286,  true),
    (1, 'The Dispossessed',             '1974-05-01', 341,  true),
    (1, 'The Word for World is Forest', '1972-01-01', 189,  false),
    (2, 'Solaris',                      '1961-01-01', 227,  true),
    (2, 'His Master''s Voice',          '1968-01-01', 199,  true),
    (3, 'The Fifth Season',             '2015-08-04', 468,  true),
    (3, 'The Obelisk Gate',             '2016-08-16', 433,  true),
    (3, 'The Stone Sky',                '2017-08-15', 449,  true),
    (4, 'Flights',                      '2007-01-01', 400,  true),
    (4, 'The Books of Jacob',           '2014-01-01', NULL, true);  -- pages unknown
```

### The target query

```sql
SELECT
    a.name                          AS author,
    COUNT(b.book_id)                AS book_count,
    ROUND(AVG(b.pages), 0)         AS avg_pages
FROM authors AS a
JOIN books   AS b ON b.author_id = a.author_id
WHERE b.published >= '2000-01-01'
GROUP BY a.author_id, a.name
HAVING COUNT(b.book_id) >= 2
ORDER BY avg_pages DESC NULLS LAST;
```

### Your hand-trace (fill this in before running)

```
-- STEP 1: FROM + JOIN
-- Source tables: authors (a), books (b)
-- JOIN condition: b.author_id = a.author_id
-- Result: one row per (author, book) pair — how many rows total from the seed data?
-- Answer: 10 rows (every book matched to its author)

-- STEP 2: WHERE  b.published >= '2000-01-01'
-- Which books survive?
--   Le Guin:     1969, 1974, 1972 — ALL fail the filter. Zero Le Guin rows survive.
--   Lem:         1961, 1968      — ALL fail. Zero Lem rows survive.
--   Jemisin:     2015, 2016, 2017 — ALL pass. Three rows survive.
--   Tokarczuk:   2007, 2014      — BOTH pass. Two rows survive.
-- Surviving rows: 5

-- STEP 3: GROUP BY a.author_id, a.name
-- Groups:
--   Jemisin  (author_id=3): 3 rows
--   Tokarczuk (author_id=4): 2 rows

-- STEP 4: HAVING COUNT(b.book_id) >= 2
-- Jemisin:   COUNT = 3 → passes
-- Tokarczuk: COUNT = 2 → passes
-- Both groups survive.

-- STEP 5: SELECT — compute per group
-- Jemisin:   COUNT=3, AVG(pages) = (468+433+449)/3 = 450.0, ROUND = 450
-- Tokarczuk: COUNT=2, AVG(pages) = AVG(400, NULL)
--            NULL is IGNORED by AVG → AVG(400) = 400.0, ROUND = 400
--            (If both pages were NULL, AVG returns NULL)

-- STEP 6: ORDER BY avg_pages DESC NULLS LAST
-- 450 > 400, so Jemisin first, Tokarczuk second.
-- NULLS LAST means if avg_pages were NULL it would appear at the end.

-- EXPECTED OUTPUT:
-- author         | book_count | avg_pages
-- ---------------+------------+-----------
-- N.K. Jemisin   |          3 |       450
-- Olga Tokarczuk |          2 |       400
```

### Confirm in psql

```
psql -d yourdb -f trace.sql
```

The output should exactly match your trace. If it does not, re-examine your NULL handling and your understanding of which step you got wrong.

### Variations to try

**Variation A — break the alias rule:**
```sql
-- Does this work? Why or why not?
SELECT COUNT(b.book_id) AS book_count
FROM books b
WHERE book_count > 2;  -- alias used in WHERE
```
It fails with `column "book_count" does not exist`. WHERE evaluates before SELECT. The alias does not exist yet.

**Variation B — filter on NULL country:**
```sql
SELECT name FROM authors WHERE country = NULL;
-- Returns zero rows. Why?
-- Because NULL = NULL is UNKNOWN, not TRUE.
-- Fix:
SELECT name FROM authors WHERE country IS NULL;
```

**Variation C — COUNT(*) vs COUNT(col):**
```sql
SELECT
    COUNT(*)        AS total_rows,
    COUNT(pages)    AS rows_with_pages
FROM books
WHERE author_id = 4;
-- total_rows = 2, rows_with_pages = 1
-- Because 'The Books of Jacob' has pages = NULL,
-- and COUNT(col) skips NULLs.
```

---

## Pitfalls

**Pitfall 1: Using a SELECT alias in WHERE or HAVING**

```sql
-- WRONG:
SELECT LENGTH(title) AS title_len FROM books WHERE title_len > 20;

-- RIGHT:
SELECT LENGTH(title) AS title_len FROM books WHERE LENGTH(title) > 20;
-- Or use a CTE (covered in rung 3) to give the alias a scope WHERE can see it.
```

The fix: repeat the expression, or wrap the query in a CTE or subquery so the alias is in the outer query's FROM scope.

**Pitfall 2: Filtering on aggregate in WHERE instead of HAVING**

```sql
-- WRONG:
SELECT author_id, COUNT(*) FROM books
WHERE COUNT(*) > 2          -- aggregate not allowed in WHERE
GROUP BY author_id;

-- RIGHT:
SELECT author_id, COUNT(*) FROM books
GROUP BY author_id
HAVING COUNT(*) > 2;
```

**Pitfall 3: Comparing to NULL with =**

```sql
-- WRONG — returns zero rows even when pages is NULL:
WHERE pages = NULL

-- RIGHT:
WHERE pages IS NULL
WHERE pages IS NOT NULL
```

**Pitfall 4: Assuming ORDER BY without LIMIT gives you anything**

In theory, rows from a heap scan have no guaranteed order. In practice, they often come back in insertion order on a small, unvacuumed table — which trains the wrong intuition. As soon as autovacuum runs, or the table grows, or the planner chooses an index scan, that "natural" order disappears. Always write ORDER BY when order matters.

**Pitfall 5: Selecting a non-grouped column**

```sql
-- WRONG in Postgres (error):
SELECT author_id, title, COUNT(*) FROM books GROUP BY author_id;
-- title is neither in GROUP BY nor an aggregate.
-- Postgres refuses. MySQL (with ONLY_FULL_GROUP_BY off) returns an arbitrary title.

-- RIGHT:
SELECT author_id, COUNT(*), MAX(title) FROM books GROUP BY author_id;
-- MAX(title) is an aggregate — lexicographically last title. Legal.
```

**Pitfall 6: Forgetting that AVG ignores NULL**

If a column is partially NULL, `AVG(col)` averages only the non-NULL values. This is often what you want, but sometimes you want to treat NULL as zero. Be explicit:

```sql
AVG(COALESCE(pages, 0))   -- treat NULL as 0
AVG(pages)                 -- skip NULLs (default)
```

**Pitfall 7: Using `timestamp` instead of `timestamptz`**

`timestamp` stores wall-clock time with no time zone information. If your application server moves, or a developer in a different timezone queries the data, you get silent offset bugs. Use `timestamptz` — Postgres stores it as UTC and converts on display based on the session's `timezone` setting.

**Pitfall 8: `serial` vs `GENERATED ALWAYS AS IDENTITY`**

`serial` is a legacy shorthand that creates a sequence and sets a column default. `GENERATED ALWAYS AS IDENTITY` (SQL-standard, available in Postgres 10+) is more explicit and safer — it prevents accidental manual inserts that would desync the sequence. Both work; know which one your codebase uses and why.

---

## Terms used

**Relation** — The formal term for a table in the relational model. A relation is a set of tuples (rows) sharing the same schema.

**Tuple / Row** — One record in a table. A tuple has exactly one value (possibly NULL) for each attribute defined in the schema.

**Attribute / Column** — A named, typed slot in a relation's schema. Every row in the table has a value (or NULL) for every column.

**Primary key (PK)** — A column or set of columns that uniquely identifies each row. Postgres enforces NOT NULL and uniqueness.

**Foreign key (FK)** — A column (or set) whose values must exist as PK values in a referenced table. Enforces referential integrity.

**Referential integrity** — The guarantee that every FK value points to an existing PK. Postgres enforces this on insert and delete.

**NULL** — A marker meaning "value unknown or inapplicable." Not zero, not empty string. Participates in three-valued logic.

**Three-valued logic (3VL)** — A logic system with TRUE, FALSE, and UNKNOWN. Any comparison involving NULL yields UNKNOWN. Only TRUE passes a WHERE filter.

**UNKNOWN** — The third truth value in 3VL. A WHERE clause silently drops rows that evaluate to UNKNOWN.

**Logical evaluation order** — The order in which the database engine conceptually processes SQL clauses: FROM → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT. Distinct from the syntactic write order.

**Write order** — The order clauses appear in written SQL: SELECT → FROM → WHERE → GROUP BY → HAVING → ORDER BY → LIMIT.

**Aggregate function** — A function that operates on a group of rows and returns a single value. Examples: COUNT, SUM, AVG, MIN, MAX. NULLs are ignored by all standard aggregates except COUNT(*).

**HAVING** — A filter applied after GROUP BY, operating on group-level predicates (including aggregates). WHERE cannot filter on aggregates; HAVING can.

**`timestamptz`** — Postgres data type for a timestamp with time zone. Stored internally as UTC; displayed in the session's local time zone. Preferred over bare `timestamp` for nearly all use cases.

**`serial`** — A Postgres shorthand for a sequence-backed auto-incrementing integer column. Legacy; `GENERATED ALWAYS AS IDENTITY` is the SQL-standard alternative.

**Heap file** — The physical storage structure for a table's rows. Rows have no inherent order in a heap; ORDER BY is required to guarantee row order.

---

## Going deeper

You now have the mental model. Every query you write from here is an elaboration of this framework.

**Immediate practice:**
- Write five queries against the `books` / `authors` schema — at least one per clause. Try to break each pitfall on purpose, observe the error or unexpected output, then fix it.
- Run `\d books` and `\d authors` in psql to see how Postgres describes the schema, constraints, and sequences. Get comfortable reading that output.

**What to study next:**

The most obvious gap in the schema above is that the `authors` and `books` tables are separate. Every useful real-world answer requires combining them. That is **rung 2: Joins and Set Operations** — mastering the mechanics of INNER JOIN, LEFT JOIN, and the subtle difference between filtering in the ON clause versus the WHERE clause. You already know that WHERE runs after FROM; that knowledge is exactly what you need to understand why moving a predicate from WHERE to ON changes the result of an outer join.

> Rung 2 builds directly on what you learned here: once you internalize that FROM (including the join) is evaluated first and that WHERE filters the joined result, the behavior of outer joins becomes predictable rather than mysterious.
