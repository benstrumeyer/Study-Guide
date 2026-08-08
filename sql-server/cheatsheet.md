# SQL Cheatsheet

## The one screen

```sql
-- logical execution order (NOT written order) — this explains most beginner confusion
-- FROM/JOIN -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT/OFFSET
-- WHERE runs before SELECT: column aliases from SELECT aren't visible in WHERE (Postgres allows in GROUP BY/ORDER BY)
-- HAVING filters groups (after aggregation); WHERE filters rows (before aggregation)

SELECT d.name, COUNT(*) AS n, AVG(e.salary) AS avg_sal
FROM employees e
JOIN departments d ON d.id = e.dept_id
WHERE e.hired_at >= '2024-01-01'
GROUP BY d.name
HAVING COUNT(*) > 5
ORDER BY avg_sal DESC
LIMIT 10;

-- joins
INNER JOIN   -- only matching rows both sides
LEFT JOIN    -- all left rows; unmatched right cols = NULL
-- THE TRAP: filtering a LEFT JOIN's right-side column in WHERE turns it back into an INNER JOIN
-- because WHERE runs after the join and NULL fails the predicate. Put the filter in the ON clause instead.
LEFT JOIN orders o ON o.user_id = u.id AND o.status = 'paid'   -- correct: keeps unmatched users
-- LEFT JOIN orders o ON o.user_id = u.id WHERE o.status = 'paid'  -- wrong: drops users with no paid order

-- window functions — aggregate/rank WITHOUT collapsing rows
ROW_NUMBER() OVER (PARTITION BY dept_id ORDER BY salary DESC)
RANK() OVER (...)         -- ties share rank, gaps after
DENSE_RANK() OVER (...)   -- ties share rank, no gaps
SUM(salary) OVER (PARTITION BY dept_id)                    -- running total per group
LAG(salary) OVER (ORDER BY hired_at)                       -- previous row's value

-- CTE + recursive CTE (org chart / graph traversal)
WITH RECURSIVE org AS (
  SELECT id, manager_id, 1 AS depth FROM employees WHERE manager_id IS NULL
  UNION ALL
  SELECT e.id, e.manager_id, o.depth + 1 FROM employees e JOIN org o ON e.manager_id = o.id
)
SELECT * FROM org;

-- upsert
-- Postgres:
INSERT INTO t (id, val) VALUES (1, 'a')
ON CONFLICT (id) DO UPDATE SET val = EXCLUDED.val;
-- T-SQL: MERGE t USING src ON t.id = src.id WHEN MATCHED THEN UPDATE ... WHEN NOT MATCHED THEN INSERT ...

-- NULL: three-valued logic. NULL = NULL is NULL (not true). Use IS NULL / IS NOT NULL.
-- NOT IN with a NULL in the list returns NO rows (silent trap) — prefer NOT EXISTS.
```

**Three answers that separate senior from junior:** the LEFT JOIN + WHERE trap — a filter on the right table's column in `WHERE` silently downgrades a LEFT JOIN to an INNER JOIN, and the fix is to move the condition into `ON`; sargability — `WHERE YEAR(created_at) = 2024` can't use an index on `created_at` because the column is wrapped in a function, `WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01'` can; and `NOT IN (SELECT ... )` silently returns zero rows the instant that subquery produces one NULL, so `NOT EXISTS` is the safe default.

---

*Full reference below.*

## Logical execution order

Written order and execution order differ — this is the source of most "why doesn't this work" confusion.

| Order | Clause | Notes |
|---|---|---|
| 1 | `FROM` / `JOIN` | build the working row set |
| 2 | `WHERE` | filter rows; no aggregates, no `SELECT` aliases yet |
| 3 | `GROUP BY` | collapse into groups |
| 4 | `HAVING` | filter groups; aggregates allowed |
| 5 | `SELECT` | compute output columns, aliases created here |
| 6 | `DISTINCT` | dedupe rows |
| 7 | `ORDER BY` | sort; aliases from `SELECT` are visible here |
| 8 | `LIMIT` / `OFFSET` (or T-SQL `TOP` / `OFFSET-FETCH`) | page the result |

## Joins

```sql
SELECT * FROM a INNER JOIN b ON a.id = b.a_id     -- matches only
SELECT * FROM a LEFT JOIN b ON a.id = b.a_id       -- all of a, NULLs where no match
SELECT * FROM a RIGHT JOIN b ON a.id = b.a_id      -- all of b
SELECT * FROM a FULL JOIN b ON a.id = b.a_id       -- all of both (Postgres/T-SQL; no FULL in MySQL)
SELECT * FROM a CROSS JOIN b                       -- cartesian product
SELECT * FROM a, b WHERE a.id = b.a_id             -- old-style implicit join — avoid
```

**The LEFT JOIN + WHERE trap:**

```sql
-- wrong: drops users with zero orders — WHERE runs after the join and NULL fails the predicate
SELECT u.*, o.total
FROM users u LEFT JOIN orders o ON o.user_id = u.id
WHERE o.status = 'paid';

-- right: move the condition into ON so unmatched users stay in the result
SELECT u.*, o.total
FROM users u LEFT JOIN orders o ON o.user_id = u.id AND o.status = 'paid';
```

## Aggregates

```sql
COUNT(*)  COUNT(col)  COUNT(DISTINCT col)   -- COUNT(col) skips NULLs
SUM  AVG  MIN  MAX
GROUP BY col1, col2                          -- every non-aggregated SELECT column must appear here
HAVING SUM(amount) > 100                     -- filters after aggregation
FILTER (WHERE cond)                          -- Postgres: conditional aggregate, e.g. COUNT(*) FILTER (WHERE x)
```

## Window functions

```sql
func(...) OVER (PARTITION BY col ORDER BY col2 [ROWS/RANGE frame])
```

| Function | Behavior |
|---|---|
| `ROW_NUMBER()` | unique sequential number, ties broken arbitrarily |
| `RANK()` | ties share rank, next rank skips (1,2,2,4) |
| `DENSE_RANK()` | ties share rank, no gap (1,2,2,3) |
| `NTILE(n)` | bucket rows into n groups |
| `LAG(col, n)` / `LEAD(col, n)` | value from a prior/following row |
| `FIRST_VALUE` / `LAST_VALUE` | first/last value in the window frame |
| `SUM/AVG/COUNT(...) OVER (...)` | aggregate without collapsing rows |

Unlike `GROUP BY`, window functions keep every input row — they annotate, not collapse.

```sql
SELECT name, dept_id, salary,
       RANK() OVER (PARTITION BY dept_id ORDER BY salary DESC) AS dept_rank
FROM employees;
```

## CTEs

```sql
WITH high_earners AS (
  SELECT * FROM employees WHERE salary > 100000
)
SELECT * FROM high_earners WHERE dept_id = 3;

-- recursive CTE: anchor member UNION ALL recursive member, joined back to itself
WITH RECURSIVE org AS (
  SELECT id, manager_id, 1 AS depth
  FROM employees WHERE manager_id IS NULL          -- anchor
  UNION ALL
  SELECT e.id, e.manager_id, o.depth + 1
  FROM employees e JOIN org o ON e.manager_id = o.id -- recursive step
)
SELECT * FROM org ORDER BY depth;
```

T-SQL: `WITH cte AS (...)` — no `RECURSIVE` keyword, recursion just works if the CTE references itself.

## Subqueries vs joins

```sql
-- scalar subquery
SELECT name, (SELECT MAX(salary) FROM employees e2 WHERE e2.dept_id = e.dept_id) AS max_sal
FROM employees e;

-- IN / EXISTS
SELECT * FROM employees WHERE dept_id IN (SELECT id FROM departments WHERE region = 'EU');
SELECT * FROM employees e WHERE EXISTS (SELECT 1 FROM departments d WHERE d.id = e.dept_id AND d.region = 'EU');
```

`EXISTS` stops at the first match and is NULL-safe; `IN` materializes the list and breaks with NULLs (see Gotchas). Prefer a `JOIN` when you need columns from both tables; prefer `EXISTS`/`IN` when you're only filtering by presence.

## INSERT / UPDATE / DELETE with joins

```sql
INSERT INTO archive (id, val) SELECT id, val FROM t WHERE created_at < '2020-01-01';

-- Postgres: UPDATE ... FROM
UPDATE employees e SET dept_name = d.name
FROM departments d WHERE d.id = e.dept_id;

-- T-SQL: UPDATE ... FROM with alias join
UPDATE e SET dept_name = d.name
FROM employees e JOIN departments d ON d.id = e.dept_id;

-- Postgres: DELETE ... USING
DELETE FROM orders o USING customers c WHERE c.id = o.customer_id AND c.banned;

-- T-SQL: DELETE ... FROM
DELETE o FROM orders o JOIN customers c ON c.id = o.customer_id WHERE c.banned = 1;
```

## Upsert

```sql
-- Postgres
INSERT INTO t (id, val) VALUES (1, 'a')
ON CONFLICT (id) DO UPDATE SET val = EXCLUDED.val;
INSERT INTO t (id, val) VALUES (1, 'a') ON CONFLICT (id) DO NOTHING;

-- T-SQL
MERGE INTO t AS target
USING (VALUES (1, 'a')) AS src (id, val) ON target.id = src.id
WHEN MATCHED THEN UPDATE SET val = src.val
WHEN NOT MATCHED THEN INSERT (id, val) VALUES (src.id, src.val);
```

## Indexes & sargability

A predicate is **sargable** ("Search ARGument Able") when the engine can use an index seek instead of scanning every row — the indexed column must appear bare, not wrapped in a function or on one side of an implicit cast.

```sql
-- not sargable: function on the column disables the index
WHERE YEAR(created_at) = 2024
WHERE UPPER(email) = 'A@B.COM'

-- sargable: rewrite as a range, index on created_at can be used
WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01'
-- for case-insensitive match, index the expression instead: CREATE INDEX ON t (LOWER(email))
```

```sql
CREATE INDEX idx_orders_user ON orders (user_id);
CREATE INDEX idx_orders_user_status ON orders (user_id, status);   -- composite: leftmost prefix matters
CREATE UNIQUE INDEX idx_users_email ON users (email);
```

Leading wildcard `LIKE '%term'` also can't use a standard b-tree index; a trailing wildcard `LIKE 'term%'` can.

## EXPLAIN

```sql
EXPLAIN SELECT ...                      -- Postgres/MySQL: shows the plan
EXPLAIN ANALYZE SELECT ...              -- Postgres: actually runs it, shows real timings/rows
SET SHOWPLAN_ALL ON;  -- T-SQL         -- or use "Include Actual Execution Plan" in SSMS
```

Look for: **Seq Scan / Table Scan** on a large table (missing or unusable index), estimated rows vs actual rows diverging a lot (stale stats), and nested loop joins over large row counts (usually wants a hash or merge join instead).

## Transactions & isolation levels

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;   -- or ROLLBACK
```

| Isolation level | Dirty read | Non-repeatable read | Phantom read |
|---|---|---|---|
| Read Uncommitted | possible | possible | possible |
| Read Committed (default: Postgres, SQL Server) | — | possible | possible |
| Repeatable Read (default: MySQL/InnoDB) | — | — | possible* |
| Serializable | — | — | — |

*InnoDB's Repeatable Read blocks most phantoms via gap locking, stricter than the SQL standard requires.

Higher isolation = fewer anomalies, more locking/blocking (or more retries via optimistic concurrency in MVCC engines like Postgres).

## NULL semantics

```sql
NULL = NULL        -- NULL, not TRUE
NULL <> NULL       -- NULL, not TRUE
1 = NULL           -- NULL
NULL AND FALSE     -- FALSE   (three-valued logic: shortcut still applies)
NULL OR TRUE       -- TRUE
WHERE col IS NULL          -- correct way to test
WHERE col IS NOT NULL
COALESCE(a, b, c)          -- first non-NULL
NULLIF(a, b)                -- NULL if a = b, else a
```

`WHERE`/`HAVING`/`JOIN ON` treat `NULL` as **not** satisfying the condition — a row with `NULL` in the predicate is excluded, it's not "false" and not "true," it's unknown.

## Gotchas

- **LEFT JOIN + WHERE trap:** filtering the right table in `WHERE` silently converts a LEFT JOIN into an INNER JOIN. Put the condition in `ON` if you want to keep unmatched left rows.
- **`NOT IN` with NULL:** `WHERE id NOT IN (SELECT ...)` returns **zero rows** the moment that subquery yields even one NULL, because `x <> NULL` is unknown, not true, for every row. Use `NOT EXISTS` instead.
- **Non-sargable predicates:** wrapping an indexed column in a function (`WHERE YEAR(col) = ...`, `WHERE col + 1 = ...`) forces a full scan even with an index present.
- **`COUNT(*)` vs `COUNT(col)`:** `COUNT(col)` skips NULLs, `COUNT(*)` counts rows regardless — easy to get an unexpectedly lower number.
- **`GROUP BY` requires every non-aggregated SELECT column** in standard SQL and Postgres; MySQL historically allowed omitting them (`ONLY_FULL_GROUP_BY` off) and picked an arbitrary row.
- **`ORDER BY` after `LIMIT`/`TOP` without a fully deterministic sort** (no tiebreaker column) can return different rows on repeat runs — always break ties on a unique column for pagination.
- **String comparison collation** can make `=` case-insensitive by default (SQL Server's common default collations) or case-sensitive (Postgres default) — don't assume.
- **Implicit type coercion** in a predicate (comparing a `varchar` column to a number) can silently disable an index the same way a function wrapper does.
