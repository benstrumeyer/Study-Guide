# Aggregation, Subqueries, and CTEs
> **From flat to composed**: summarize data with GROUP BY, decompose complex logic into named CTE steps, and traverse hierarchies with recursive CTEs.

**Tier:** Novice  ·  **Lesson handle:** Refactor a tangled nested-subquery query into a readable chain of CTEs, then add a recursive CTE that walks a parent/child hierarchy to a fixed depth.

---

## Intuition

Imagine you are an accountant handed a stack of ten thousand receipts. Your job is to answer: "Which departments spent the most last quarter, and which of those had any single purchase over $5,000?"

You would not read every receipt and mentally compute one giant answer in a single pass. You would work in stages: first sort the receipts by department, then total each pile, then flip through the department totals looking for the outliers. You might write intermediate numbers on a notepad so you can refer back to them without re-counting.

SQL aggregation and CTEs are exactly that workflow translated into query syntax. `GROUP BY` is the act of sorting receipts into department piles. Aggregate functions — `SUM`, `COUNT`, `AVG` — are the act of totaling each pile. CTEs (`WITH` clauses) are the notepad where you write intermediate results and give them a name so later steps can refer to them naturally.

Subqueries are a related but different idea. A subquery is a question nested inside another question — "give me every department whose total exceeds the company-wide average." The inner question (the company-wide average) must be answered before the outer question can be evaluated. Postgres evaluates them in the right order automatically, but you need to understand the dependency so you can write them without tangling yourself.

Recursive CTEs flip the mental model one more time. Instead of summarizing rows inward (many rows → one total), a recursive CTE expands outward: start from one row, use it to find more rows, use those to find more, and stop when nothing new appears. This is how you walk an org chart from the CEO to every direct and indirect report without knowing in advance how many levels deep the tree goes.

---

## What's Actually Happening

### GROUP BY and Aggregate Functions

When Postgres executes a `GROUP BY` query it performs the following logical steps (actual execution order may vary, but the logical contract is fixed):

1. **FROM / JOIN** — assemble the working row set.
2. **WHERE** — filter individual rows before grouping.
3. **GROUP BY** — partition the surviving rows into buckets, one bucket per unique combination of the grouping key(s).
4. **HAVING** — filter entire buckets (groups) based on aggregate results.
5. **SELECT** — compute the output columns, which may include aggregate expressions.
6. **ORDER BY / LIMIT** — sort and trim the final result.

The critical constraint: once `GROUP BY` collapses rows into buckets, you can only reference columns that are either (a) part of the `GROUP BY` key or (b) wrapped in an aggregate function. Anything else is ambiguous — the database cannot know which of the many rows in the bucket to pull the value from, so it refuses.

```sql
-- This is illegal: `name` is not in GROUP BY and not aggregated
SELECT department_id, name, COUNT(*)
FROM employees
GROUP BY department_id;

-- Legal: name is either in GROUP BY or removed
SELECT department_id, COUNT(*) AS headcount
FROM employees
GROUP BY department_id;
```

**Standard aggregates** you will use constantly:

| Function | What it returns |
|---|---|
| `COUNT(*)` | Number of rows in the group |
| `COUNT(col)` | Number of non-NULL values |
| `SUM(col)` | Arithmetic total |
| `AVG(col)` | Arithmetic mean (returns numeric, not int) |
| `MIN(col)` | Smallest value (works on dates, text, numbers) |
| `MAX(col)` | Largest value |
| `array_agg(col)` | PostgreSQL array of every value in the group |
| `string_agg(col, sep)` | Values joined into a string with separator |

**FILTER clauses** let you aggregate a subset of rows without a separate subquery:

```sql
SELECT
    department_id,
    COUNT(*)                                              AS total_employees,
    COUNT(*) FILTER (WHERE salary > 100000)              AS high_earners,
    AVG(salary)  FILTER (WHERE hire_date > '2020-01-01') AS avg_salary_new_hires
FROM employees
GROUP BY department_id;
```

Before `FILTER`, you would have needed a `CASE WHEN` inside the aggregate or a self-join. `FILTER` is cleaner and often faster.

**DISTINCT inside aggregates** removes duplicates before aggregating:

```sql
SELECT COUNT(DISTINCT department_id) FROM employees;
-- counts unique departments, not total rows
```

---

### Subqueries

A subquery is a full `SELECT` statement nested inside another SQL construct. Postgres supports four flavors:

**Scalar subquery** — returns exactly one row and one column. Used anywhere a single value is expected:

```sql
SELECT name, salary,
       salary - (SELECT AVG(salary) FROM employees) AS diff_from_avg
FROM employees;
```

If the inner `SELECT` returns more than one row, Postgres raises an error at runtime. If it returns zero rows, it returns `NULL`.

**Correlated subquery** — the inner query references a column from the outer query, so it is re-executed once per outer row. Slow for large datasets; often replaceable with a join or window function. Correct for logic that is genuinely per-row:

```sql
-- For each employee, find their department's average salary
SELECT name,
       (SELECT AVG(salary)
        FROM employees e2
        WHERE e2.department_id = e1.department_id) AS dept_avg
FROM employees e1;
```

**Derived table (inline view)** — a subquery in the `FROM` clause. It behaves like a temporary table. You must give it an alias:

```sql
SELECT dept_name, avg_salary
FROM (
    SELECT d.name AS dept_name, AVG(e.salary) AS avg_salary
    FROM employees e
    JOIN departments d ON d.id = e.department_id
    GROUP BY d.name
) AS dept_stats
WHERE avg_salary > 80000;
```

**EXISTS subquery** — tests whether a subquery returns any rows at all. Stops scanning the inner result as soon as one match is found. Usually the fastest choice when you only care about presence, not values:

```sql
-- Departments that have at least one employee earning over 150k
SELECT d.name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM employees e
    WHERE e.department_id = d.id
      AND e.salary > 150000
);
```

**EXISTS vs IN — the critical difference:**

`IN` materializes the full inner result set into memory, then tests each outer row against it. With a large inner result, this is slow and memory-hungry. `IN` also has a surprising NULL behavior: if the inner set contains even one NULL, no row in the outer query can ever satisfy `NOT IN`, because `value NOT IN (..., NULL, ...)` evaluates to `NULL` (unknown), not `FALSE`.

```sql
-- Dangerous with NULLs in the subquery result:
SELECT * FROM orders
WHERE customer_id NOT IN (SELECT id FROM blocked_customers);
-- If any blocked_customers.id is NULL, this returns zero rows.

-- Safe alternative:
SELECT * FROM orders o
WHERE NOT EXISTS (
    SELECT 1 FROM blocked_customers bc WHERE bc.id = o.customer_id
);
```

Rule of thumb: prefer `EXISTS` / `NOT EXISTS` over `IN` / `NOT IN` when the inner query touches a real table. Reserve `IN` for short, literal value lists.

---

### Common Table Expressions (CTEs)

A CTE is a named, temporary result set defined before the main query with `WITH`:

```sql
WITH cte_name AS (
    SELECT ...
)
SELECT ...
FROM cte_name;
```

Multiple CTEs chain together, each able to reference the ones defined before it:

```sql
WITH
  step_one AS (
      SELECT ...
  ),
  step_two AS (
      SELECT ... FROM step_one WHERE ...
  )
SELECT * FROM step_two;
```

**CTEs vs derived tables:** Functionally, a CTE and a derived table often produce identical query plans — the planner may inline a CTE just like a subquery. The real value of CTEs is readability and decomposition: you give the intermediate result a name, and the rest of the query reads as a pipeline of named steps rather than a wall of nested parentheses.

In older PostgreSQL versions, CTEs were always "optimization fences" — the planner materialized them and could not push predicates through them. This changed in PostgreSQL 12, which added the `MATERIALIZED` / `NOT MATERIALIZED` keywords. By default, the planner now decides. If you need predictable behavior (e.g., to prevent a CTE from being inlined), you can force it:

```sql
WITH expensive_step AS MATERIALIZED (
    SELECT ...   -- always computed once, result cached
)
SELECT * FROM expensive_step WHERE ...;
```

Most of the time you do not need to specify either keyword. The default behavior is sensible. But knowing the keyword exists lets you override it when you measure that the planner's choice is wrong.

---

### Recursive CTEs

A recursive CTE has two parts separated by `UNION ALL`:

```sql
WITH RECURSIVE cte_name AS (
    -- Anchor: the starting rows (non-recursive part)
    SELECT ...

    UNION ALL

    -- Recursive step: joins cte_name to itself to generate the next level
    SELECT ... FROM source_table JOIN cte_name ON ...
)
SELECT * FROM cte_name;
```

Postgres evaluates this iteratively:

1. Run the anchor query. Store results as the "working table."
2. Run the recursive part, joining the real table against the working table. This produces new rows.
3. Append those new rows to the accumulated result and replace the working table with them.
4. Repeat from step 2 until the recursive part returns zero rows.
5. Return the full accumulated result.

For a hierarchy (org chart, category tree, file system), the anchor is usually the root node(s), and the recursive step says "find all children of the current set."

```sql
WITH RECURSIVE org_chart AS (
    -- Anchor: start from the CEO (no manager)
    SELECT id, name, manager_id, 1 AS depth
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive step: find direct reports of the current set
    SELECT e.id, e.name, e.manager_id, oc.depth + 1
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.id
)
SELECT depth, name
FROM org_chart
ORDER BY depth, name;
```

**Depth limiting** is important for two reasons. First, real hierarchies sometimes have cycles (an org chart should not, but a graph might). Second, even in a legitimate tree you may only want a fixed number of levels:

```sql
WITH RECURSIVE org_chart AS (
    SELECT id, name, manager_id, 1 AS depth
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    SELECT e.id, e.name, e.manager_id, oc.depth + 1
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.id
    WHERE oc.depth < 4          -- stop at 4 levels deep
)
SELECT * FROM org_chart ORDER BY depth, name;
```

For genuine graphs with potential cycles, track the path:

```sql
WITH RECURSIVE graph_walk AS (
    SELECT id, ARRAY[id] AS visited_path
    FROM nodes
    WHERE id = 1   -- start node

    UNION ALL

    SELECT e.target_id, gw.visited_path || e.target_id
    FROM edges e
    JOIN graph_walk gw ON e.source_id = gw.id
    WHERE NOT (e.target_id = ANY(gw.visited_path))  -- skip already-visited
)
SELECT * FROM graph_walk;
```

---

## The Workflow (Copy This)

Use this procedure whenever you face a complex query that involves multiple levels of aggregation or filtering, or a query that currently uses deep nesting:

**Step 1 — Identify the question layers.**
Write the question in plain English, then underline each sub-question. "Which departments spent the most last quarter, among those that had at least one purchase over $5,000?" has three sub-questions: (a) spending per department, (b) which departments had a large single purchase, (c) combine and rank.

**Step 2 — Sketch a pipeline.**
Name each sub-question as a CTE step. Do not write SQL yet. Just:
```
dept_spending    — aggregate purchases by department and quarter
big_purchase_depts — departments with any purchase > 5000
final             — join the two, filter, rank
```

**Step 3 — Write the anchor CTE first.**
The first CTE should be the one with no dependencies on the others. Write and run it alone to verify it returns sensible rows.

**Step 4 — Add one CTE at a time.**
After each addition, run the full `WITH ... SELECT` and inspect the intermediate result by temporarily changing the final `SELECT` to `SELECT * FROM that_cte`.

**Step 5 — Replace IN with EXISTS where appropriate.**
Scan your CTEs and subqueries. Any `NOT IN` on a table column should become `NOT EXISTS`. Any `IN (SELECT ...)` where the inner set can be large should become a join or `EXISTS`.

**Step 6 — Add the recursive CTE last (if needed).**
Recursive CTEs are their own unit of complexity. Write and test the anchor and recursive step separately before combining.

**Step 7 — Add depth limiting and cycle detection.**
If the data could have cycles, add the `visited_path` array trick. Even without cycles, add a `WHERE depth < N` guard during development to prevent runaway queries.

**Step 8 — Measure.**
Run `EXPLAIN ANALYZE` (covered in L05). Verify that any CTE you intended to materialize once is not being re-evaluated. Confirm your aggregates return the row counts you expect.

---

## Produce the Artifact

### Schema Setup

```sql
-- Departments
CREATE TABLE departments (
    id   SERIAL PRIMARY KEY,
    name TEXT NOT NULL
);

-- Employees with self-referential manager
CREATE TABLE employees (
    id            SERIAL PRIMARY KEY,
    name          TEXT NOT NULL,
    department_id INT  REFERENCES departments(id),
    manager_id    INT  REFERENCES employees(id),
    salary        NUMERIC(10,2),
    hire_date     DATE
);

-- Purchases
CREATE TABLE purchases (
    id            SERIAL PRIMARY KEY,
    department_id INT  REFERENCES departments(id),
    amount        NUMERIC(10,2),
    purchase_date DATE
);

-- Sample data
INSERT INTO departments VALUES (1,'Engineering'),(2,'Marketing'),(3,'Finance');

INSERT INTO employees (name, department_id, manager_id, salary, hire_date) VALUES
  ('Alice',   1, NULL,   200000, '2015-03-01'),  -- CEO
  ('Bob',     1, 1,      140000, '2017-06-01'),
  ('Carol',   2, 1,      130000, '2018-01-15'),
  ('Dave',    1, 2,       95000, '2020-07-01'),
  ('Eve',     2, 3,       88000, '2021-03-10'),
  ('Frank',   3, 3,       92000, '2019-11-01'),
  ('Grace',   3, 6,       75000, '2022-05-01'),
  ('Hank',    1, 2,       98000, '2021-09-15');

INSERT INTO purchases (department_id, amount, purchase_date) VALUES
  (1, 12000.00, '2024-01-10'),
  (1,  3400.00, '2024-02-14'),
  (2,  6700.00, '2024-01-22'),
  (2,   850.00, '2024-03-05'),
  (3,  4999.00, '2024-02-28'),
  (3,  5001.00, '2024-03-15'),
  (1,  2100.00, '2024-03-20');
```

---

### Part A — Refactor a Nested Mess into a CTE Chain

**Before (hard to read):**

```sql
-- "Which departments had above-average total Q1 spending
--  AND had at least one purchase over 5000?"

SELECT d.name, totals.total_spent
FROM departments d
JOIN (
    SELECT department_id, SUM(amount) AS total_spent
    FROM purchases
    WHERE purchase_date BETWEEN '2024-01-01' AND '2024-03-31'
    GROUP BY department_id
) totals ON totals.department_id = d.id
WHERE totals.total_spent > (
    SELECT AVG(dept_total)
    FROM (
        SELECT SUM(amount) AS dept_total
        FROM purchases
        WHERE purchase_date BETWEEN '2024-01-01' AND '2024-03-31'
        GROUP BY department_id
    ) avg_input
)
AND d.id IN (
    SELECT department_id
    FROM purchases
    WHERE purchase_date BETWEEN '2024-01-01' AND '2024-03-31'
      AND amount > 5000
)
ORDER BY totals.total_spent DESC;
```

**After (CTE chain):**

```sql
WITH
  -- Step 1: Q1 purchases only
  q1_purchases AS (
      SELECT department_id, amount
      FROM purchases
      WHERE purchase_date BETWEEN '2024-01-01' AND '2024-03-31'
  ),

  -- Step 2: Total spending per department in Q1
  dept_totals AS (
      SELECT department_id, SUM(amount) AS total_spent
      FROM q1_purchases
      GROUP BY department_id
  ),

  -- Step 3: Company-wide average of those department totals
  company_avg AS (
      SELECT AVG(total_spent) AS avg_dept_spend
      FROM dept_totals
  ),

  -- Step 4: Departments with at least one large purchase
  big_purchase_depts AS (
      SELECT DISTINCT department_id
      FROM q1_purchases
      WHERE amount > 5000
  )

-- Final: departments above average AND with a big purchase
SELECT d.name, dt.total_spent
FROM dept_totals dt
JOIN departments d ON d.id = dt.department_id
JOIN company_avg  ON TRUE          -- single-row cross join
JOIN big_purchase_depts bpd ON bpd.department_id = dt.department_id
WHERE dt.total_spent > company_avg.avg_dept_spend
ORDER BY dt.total_spent DESC;
```

Notice: the date range `'2024-01-01'` to `'2024-03-31'` appears once (in `q1_purchases`) instead of three times. The logic reads top-to-bottom as a narrative. Each CTE can be verified independently by swapping the final `SELECT`.

---

### Part B — Aggregate with FILTER

```sql
-- Headcount, high-earners, and new-hire average salary per department
SELECT
    d.name                                                       AS department,
    COUNT(e.id)                                                  AS headcount,
    COUNT(e.id) FILTER (WHERE e.salary > 100000)                AS senior_count,
    ROUND(AVG(e.salary) FILTER (WHERE e.hire_date > '2020-01-01'), 2)
                                                                 AS avg_new_hire_salary,
    string_agg(e.name, ', ' ORDER BY e.name)                    AS employee_list
FROM departments d
LEFT JOIN employees e ON e.department_id = d.id
GROUP BY d.id, d.name
ORDER BY headcount DESC;
```

---

### Part C — Recursive CTE for the Org Chart

```sql
-- Walk the org chart from the top, capped at 5 levels
WITH RECURSIVE org_chart AS (
    -- Anchor: the root (no manager)
    SELECT
        id,
        name,
        manager_id,
        1                   AS depth,
        name::TEXT          AS path      -- track the breadcrumb
    FROM employees
    WHERE manager_id IS NULL

    UNION ALL

    -- Recursive step: one level of direct reports
    SELECT
        e.id,
        e.name,
        e.manager_id,
        oc.depth + 1,
        oc.path || ' > ' || e.name
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.id
    WHERE oc.depth < 5
)
SELECT
    depth,
    REPEAT('  ', depth - 1) || name   AS indented_name,
    path
FROM org_chart
ORDER BY path;
```

Expected output (with the sample data above):

```
depth | indented_name       | path
------+---------------------+------------------------------
    1 | Alice               | Alice
    2 |   Bob               | Alice > Bob
    2 |   Carol             | Alice > Carol
    3 |     Dave            | Alice > Bob > Dave
    3 |     Hank            | Alice > Bob > Hank
    3 |     Eve             | Alice > Carol > Eve
    3 |     Frank           | Alice > Carol > Frank
    4 |       Grace         | Alice > Carol > Frank > Grace
```

---

### Part D — EXISTS vs IN Comparison

```sql
-- Departments WITH a large purchase (using EXISTS — preferred)
SELECT d.name
FROM departments d
WHERE EXISTS (
    SELECT 1
    FROM purchases p
    WHERE p.department_id = d.id
      AND p.amount > 5000
);

-- Departments WITHOUT any large purchase (NOT EXISTS — safe with NULLs)
SELECT d.name
FROM departments d
WHERE NOT EXISTS (
    SELECT 1
    FROM purchases p
    WHERE p.department_id = d.id
      AND p.amount > 5000
);
```

---

## Pitfalls

### 1. Filtering after GROUP BY with WHERE instead of HAVING

```sql
-- WRONG: cannot reference aggregate in WHERE
SELECT department_id, COUNT(*) AS cnt
FROM employees
WHERE COUNT(*) > 2          -- error: aggregate not allowed in WHERE
GROUP BY department_id;

-- RIGHT: use HAVING for post-grouping filters
SELECT department_id, COUNT(*) AS cnt
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 2;
```

`WHERE` filters rows before grouping. `HAVING` filters groups after grouping. They are not interchangeable.

---

### 2. Counting NULLs accidentally

```sql
SELECT COUNT(manager_id) FROM employees;   -- 7: misses the NULL (Alice)
SELECT COUNT(*)          FROM employees;   -- 8: counts all rows including Alice
```

`COUNT(column)` counts non-NULL values. `COUNT(*)` counts rows. For a headcount, you almost always want `COUNT(*)`. For "how many employees have a manager," you want `COUNT(manager_id)`. Know which one you need.

---

### 3. NOT IN with a subquery that can return NULL

As described above — if any value in the `IN` list is NULL, `NOT IN` returns no rows because `x != NULL` is always `NULL` (unknown), never `TRUE`.

```sql
-- Broken if any blocked_customers.id is NULL:
SELECT * FROM orders
WHERE customer_id NOT IN (SELECT id FROM blocked_customers);

-- Fixed:
SELECT * FROM orders o
WHERE NOT EXISTS (
    SELECT 1 FROM blocked_customers bc WHERE bc.id = o.customer_id
);
```

---

### 4. Treating a CTE like it will always be evaluated once

Prior to PostgreSQL 12, CTEs were optimization fences — always materialized once. Now the planner may inline them. If you have a CTE with a side effect (e.g., a data-modifying CTE, see below) or you genuinely need it computed once for performance reasons, add `MATERIALIZED`:

```sql
WITH expensive AS MATERIALIZED (
    SELECT * FROM very_large_table WHERE complex_condition
)
SELECT * FROM expensive WHERE further_filter;
```

Without `MATERIALIZED`, the planner might "push" `further_filter` inside the CTE, which is usually good but occasionally surprising.

---

### 5. Forgetting UNION ALL in a recursive CTE (using UNION instead)

Recursive CTEs require `UNION ALL`. `UNION` would deduplicate after every iteration, which is expensive, changes semantics, and for graphs can prevent the cycle-detection trick from working correctly. Always use `UNION ALL` in the recursive part and handle deduplication explicitly if needed.

---

### 6. Infinite recursion

If a hierarchy has an unexpected cycle (a row that is its own ancestor), a recursive CTE without cycle detection will run until Postgres hits its internal iteration limit and returns an error. Always add either:
- A `WHERE depth < N` depth cap during development, or
- A `NOT (id = ANY(visited_path))` cycle guard for production.

---

### 7. SELECT * inside a CTE and column-name collisions

When CTEs join tables that share column names (like `id`), a bare `SELECT *` inside a CTE imports all of them. When the outer query references the CTE, name collisions produce confusing results or errors. Be explicit:

```sql
-- Bad: both tables have 'id', outer query gets both columns named 'id'
WITH joined AS (
    SELECT * FROM employees e JOIN departments d ON d.id = e.department_id
)
SELECT id FROM joined;    -- which id? Ambiguous or wrong.

-- Good: name the columns explicitly
WITH joined AS (
    SELECT e.id AS employee_id, d.id AS dept_id, e.name, d.name AS dept_name
    FROM employees e JOIN departments d ON d.id = e.department_id
)
SELECT employee_id, dept_name FROM joined;
```

---

### 8. Misreading AVG return type

`AVG` over an integer column returns `numeric`, not integer. Division of integers in Postgres is integer division. Both bite you in different ways:

```sql
SELECT AVG(salary) FROM employees;       -- returns numeric; fine
SELECT SUM(salary) / COUNT(*) FROM employees;  -- integer division if salary is int!
-- Use: SUM(salary)::numeric / COUNT(*)
```

---

## Terms Used

**Aggregate function** — A function that combines many rows into a single value: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`, `array_agg`, `string_agg`.

**GROUP BY** — Partitions the rows of the working set into buckets, one per unique combination of the specified columns. All subsequent SELECT expressions must be either grouping keys or aggregates.

**HAVING** — A filter applied after grouping, analogous to WHERE for individual rows. Can reference aggregate expressions.

**FILTER clause** — An optional `FILTER (WHERE condition)` suffix on an aggregate function that restricts which rows contribute to that aggregate.

**Scalar subquery** — A subquery that returns exactly one row and one column; used wherever a single value is expected.

**Correlated subquery** — A subquery that references a column from the outer query, causing it to re-execute once per outer row.

**Derived table** — A subquery in the FROM clause, given an alias and treated as a temporary table by the planner.

**EXISTS** — A predicate that returns TRUE if its subquery returns at least one row, FALSE otherwise. Short-circuits on the first match.

**IN** — Tests whether a value appears in a list or subquery result. Materializes the full inner result. Dangerous with NULLs in NOT IN.

**CTE (Common Table Expression)** — A named, temporary result set defined with the WITH keyword before the main query. Multiple CTEs can chain together.

**MATERIALIZED / NOT MATERIALIZED** — Optional hints on a CTE that force or prevent the planner from computing and caching the CTE result once, rather than inlining it.

**Recursive CTE** — A CTE that references itself, using UNION ALL to separate the anchor (starting rows) from the recursive step (next-level rows). Evaluated iteratively until no new rows are produced.

**Anchor query** — The non-recursive part of a recursive CTE; defines the seed rows.

**Recursive step** — The part of a recursive CTE that joins the CTE to itself to produce the next level of rows.

**Depth** — A counter column added to a recursive CTE to track how many levels from the anchor a given row sits. Used for limiting and display.

**Cycle detection** — A technique that tracks the path of visited node IDs (usually as an array) in a recursive CTE to prevent infinite loops in graph data.

**Optimization fence** — A property (formerly default for CTEs) that prevents the planner from pushing predicates into or pulling them out of a query unit. PostgreSQL 12+ made CTEs non-fencing by default.

---

## Going Deeper

Now that you can compose multi-step queries with CTEs and summarize data with aggregates, the natural next tool is **window functions** — aggregates that do not collapse rows. Where `GROUP BY COUNT(*)` gives you one row per group with the count, `COUNT(*) OVER (PARTITION BY department_id)` gives you the count on every row while keeping all rows intact. This is the foundation of running totals, rankings, and row-to-row comparisons that would otherwise require self-joins.

Window functions are the subject of **L04 — Window Functions and Analytical SQL**, where you will also master the frame clause (`ROWS BETWEEN ... AND ...`), which controls exactly which rows around the current row contribute to the window computation. Getting the frame clause right is the difference between a correct running total and one that silently accumulates duplicates.

**Further reading:**
- PostgreSQL documentation: "Aggregate Functions" and "WITH Queries (Common Table Expressions)" — the official reference for all aggregate function signatures and recursive CTE semantics.
- Study the `GROUPING SETS`, `CUBE`, and `ROLLUP` extensions to GROUP BY if you produce reports that need subtotals and grand totals in a single query.
- Practice the CTE-refactor workflow on any query in your codebase that has more than two levels of nested subqueries. The mechanical translation (name each subquery, promote it to a CTE) is rarely wrong and always improves readability.
