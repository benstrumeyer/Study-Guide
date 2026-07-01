# Joins and Set Operations
> **Table glue**: combining rows from multiple sources is the single most common SQL skill — and the easiest to get subtly wrong.

**Tier:** Beginner  ·  **Lesson handle:** Write a report that combines four tables, deliberately uses a LEFT JOIN to preserve unmatched rows, and demonstrates the bug where putting a right-table filter in WHERE silently turns an outer join into an inner join — then fix it by moving the predicate into the ON clause.

---

## Intuition

Imagine a company with four filing cabinets:

- **customers** — every customer who has ever signed up
- **orders** — every order placed
- **order_items** — every line item inside each order
- **products** — the product catalog

You want a report: "For each customer, list all their orders and the products they bought — including customers who signed up but never placed an order."

To build that report manually, you would open the customers drawer, pull a customer card, then search the orders drawer for anything with that customer's ID, then for each order search the order_items drawer, then the products drawer. That physical process — matching records across drawers by a shared key — is exactly what a JOIN does.

The critical question is: **what do you do when there is no match?**

- If you only write down rows where every drawer had a hit, that is an **INNER JOIN**. Customers who never ordered disappear from the report.
- If you always write down the customer card and leave the order columns blank when there is no match, that is a **LEFT JOIN** (or LEFT OUTER JOIN). Every customer appears; the order columns are NULL for non-buyers.

That choice — whether to include or exclude non-matching rows — is the entire join decision. Everything else is syntax.

---

## What's actually happening

### The join as a filtered cartesian product

Conceptually, a join between two tables first computes their **cartesian product** (every row from the left paired with every row from the right), then discards pairs that do not satisfy the join condition. For an INNER JOIN:

```sql
SELECT *
FROM customers c
INNER JOIN orders o ON o.customer_id = c.id;
```

The planner does not literally generate billions of intermediate rows — it uses index lookups, hash joins, or merge joins to arrive at the same logical result efficiently. But the mental model of "pair everything, then filter" is correct and helps you reason about what rows survive.

### The join types

**INNER JOIN** — only rows that match on both sides survive. Non-matching rows are silently dropped.

**LEFT [OUTER] JOIN** — all rows from the left table survive. Where the right table has no match, its columns are filled with NULL. The word OUTER is optional and is usually omitted.

**RIGHT [OUTER] JOIN** — the mirror image of LEFT. All right-side rows survive; unmatched left columns become NULL. In practice, most people prefer LEFT JOIN and flip the table order, since reading left-to-right is more natural. You will rarely see RIGHT JOIN in real codebases.

**FULL [OUTER] JOIN** — rows from both sides survive even when there is no match. Non-matching left rows get NULLs for right columns; non-matching right rows get NULLs for left columns. Use this when you want to audit both sides for gaps.

**CROSS JOIN** — the raw cartesian product with no condition. Every left row paired with every right row. Rare but legitimate (e.g., generating test data combinations or a date-series calendar). On large tables this explodes combinatorially — do not use it by accident.

**Self-join** — joining a table to itself. The table appears twice with different aliases. Classic use case: finding all pairs of rows in the same table that share some property, or traversing a parent–child relationship within one table.

```sql
-- Find employees and their managers (both in the same employees table)
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id;
```

### The ON clause vs. the WHERE clause — the most important distinction in this lesson

Every WHERE clause predicate is evaluated **after** joins are computed. For an INNER JOIN this does not matter: whether you filter in ON or WHERE, non-matching rows are already gone. But for outer joins, it matters enormously.

Consider this query, intended to list all customers along with any orders placed in 2024:

```sql
-- WRONG — silently converts the LEFT JOIN into an INNER JOIN
SELECT c.name, o.id AS order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.created_at >= '2024-01-01';
```

Here is what actually happens:

1. The LEFT JOIN runs and produces all customers. Customers without orders get a NULL in every `o.*` column, including `o.created_at`.
2. The WHERE clause then filters on `o.created_at >= '2024-01-01'`. For customers with no orders, `o.created_at` is NULL. In SQL, `NULL >= '2024-01-01'` evaluates to NULL (not TRUE), so these rows are discarded.
3. Result: only customers who have at least one 2024 order appear. Customers with no orders vanish. The LEFT JOIN achieved nothing.

The fix is to move the date filter into the ON clause:

```sql
-- CORRECT — date filter is part of the join condition, not the post-join filter
SELECT c.name, o.id AS order_id
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
  AND o.created_at >= '2024-01-01';
```

Now:

1. The LEFT JOIN includes only 2024 orders when looking for a match.
2. Customers with no 2024 orders still appear — they just have NULL in `o.id`.
3. Customers with no orders at all also appear with NULL.

**Rule of thumb:** A filter that references only the right-side table of a LEFT JOIN belongs in the ON clause, not the WHERE clause. A filter that references only the left-side table, or both sides, can safely go in WHERE.

### Multi-table joins

Joins chain left-to-right. Each JOIN appends a new table to the growing result set. The optimizer is free to reorder them internally, but you reason about them sequentially:

```sql
SELECT c.name, o.id, p.name AS product
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
LEFT JOIN order_items oi ON oi.order_id = o.id
LEFT JOIN products p ON p.id = oi.product_id;
```

Notice all three joins are LEFT: if any join in the chain were INNER, customers with no orders would already be filtered out before we ever get to order_items.

### Set operations: UNION, INTERSECT, EXCEPT

While joins combine tables **horizontally** (adding columns), set operations combine them **vertically** (stacking rows). The requirement: both SELECT statements must return the same number of columns with compatible types.

**UNION ALL** — stack all rows from both queries, keeping duplicates. The fastest operation; no deduplication work.

**UNION** — stack rows and remove duplicates. Internally this requires a sort or hash. Prefer UNION ALL unless you genuinely need deduplication.

**INTERSECT** — only rows that appear in both result sets. Useful for "find IDs that exist in table A and also in table B."

**EXCEPT** — rows from the first result set that do not appear in the second. Useful for "find IDs in A that are missing from B" — an alternative to a LEFT JOIN / IS NULL check.

```sql
-- Customers who placed an order in 2023
SELECT customer_id FROM orders WHERE created_at >= '2023-01-01' AND created_at < '2024-01-01'
INTERSECT
-- Customers who also placed an order in 2024
SELECT customer_id FROM orders WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01';
```

```sql
-- Customers who placed an order in 2023 but NOT in 2024
SELECT customer_id FROM orders WHERE created_at >= '2023-01-01' AND created_at < '2024-01-01'
EXCEPT
SELECT customer_id FROM orders WHERE created_at >= '2024-01-01' AND created_at < '2025-01-01';
```

### Column naming in set operations

The result set takes its column names from the **first** SELECT. The second SELECT's column names are ignored — only the types and count matter. This means you can alias in the first SELECT to control the output column names.

---

## The workflow (copy this)

Use this step-by-step process every time you write a multi-table query.

**1. Name the anchor table.**
Which table owns the primary entity you care about? Start FROM that table. If you need all rows from it regardless of matches, it is your left-side anchor for all subsequent LEFT JOINs.

**2. List all the tables you need and why.**
For each extra table, ask: "Do I need rows from my anchor even when this table has no match?" If yes — LEFT JOIN. If a match is required for the result to make sense — INNER JOIN.

**3. Write the joins in dependency order.**
You can only join on a column that already exists in the result set. Join `orders` before `order_items` because `order_items.order_id` references `orders.id`.

**4. Place every predicate in the right location.**
- Filter on the right-side table of a LEFT JOIN? — put it in the ON clause.
- Filter on the left-side (anchor) table? — WHERE clause is fine.
- Filter that involves both sides (e.g., `o.amount > c.credit_limit`)? — WHERE clause.

**5. Verify the row count makes sense.**
After writing the query, check:
- If you used LEFT JOIN and the anchor table has N rows, the result should have at least N rows (more if there are one-to-many relationships).
- If you used LEFT JOIN but the result has fewer rows than the anchor table, a WHERE clause is probably filtering out NULLs.

**6. Add set operations last.**
If you need to combine multiple result sets vertically, reach for UNION ALL by default. Add deduplication (UNION) only when you have confirmed duplicates are possible and undesirable.

---

## Produce the artifact

Below is the complete schema and report query. Read each section, understand it, then run it against a Postgres database.

### Schema setup

```sql
-- Run this once to create the four tables and seed data.

CREATE TABLE customers (
    id      SERIAL PRIMARY KEY,
    name    TEXT NOT NULL,
    email   TEXT NOT NULL,
    region  TEXT NOT NULL
);

CREATE TABLE orders (
    id          SERIAL PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customers(id),
    status      TEXT NOT NULL,  -- 'pending', 'shipped', 'cancelled'
    created_at  DATE NOT NULL
);

CREATE TABLE order_items (
    id         SERIAL PRIMARY KEY,
    order_id   INT NOT NULL REFERENCES orders(id),
    product_id INT NOT NULL,
    quantity   INT NOT NULL,
    unit_price NUMERIC(10,2) NOT NULL
);

CREATE TABLE products (
    id       SERIAL PRIMARY KEY,
    name     TEXT NOT NULL,
    category TEXT NOT NULL
);

-- Seed data
INSERT INTO customers VALUES
  (1, 'Alice Nguyen',  'alice@example.com',  'West'),
  (2, 'Bob Okafor',    'bob@example.com',    'East'),
  (3, 'Carol Lin',     'carol@example.com',  'West'),
  (4, 'David Reyes',   'david@example.com',  'East');  -- never ordered

INSERT INTO products VALUES
  (1, 'Wireless Mouse',    'Electronics'),
  (2, 'Standing Desk',     'Furniture'),
  (3, 'USB-C Hub',         'Electronics'),
  (4, 'Ergonomic Chair',   'Furniture');

INSERT INTO orders VALUES
  (1, 1, 'shipped',   '2024-03-10'),
  (2, 1, 'shipped',   '2024-07-22'),
  (3, 2, 'pending',   '2024-11-05'),
  (4, 3, 'cancelled', '2023-12-01');  -- Carol's only order was in 2023

INSERT INTO order_items VALUES
  (1, 1, 1, 2, 29.99),  -- Alice order 1: 2x Mouse
  (2, 1, 3, 1, 49.99),  -- Alice order 1: 1x USB-C Hub
  (3, 2, 2, 1, 699.00), -- Alice order 2: 1x Standing Desk
  (4, 3, 4, 2, 399.00); -- Bob   order 3: 2x Ergonomic Chair
```

### The buggy version (study this first)

```sql
-- BUGGY REPORT: intended to show all customers with their 2024 orders,
-- but the WHERE clause silently drops customers with no 2024 orders.

SELECT
    c.id            AS customer_id,
    c.name          AS customer_name,
    c.region,
    o.id            AS order_id,
    o.status,
    o.created_at,
    p.name          AS product_name,
    oi.quantity,
    oi.unit_price,
    (oi.quantity * oi.unit_price) AS line_total
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.id
LEFT JOIN order_items oi
    ON oi.order_id = o.id
LEFT JOIN products p
    ON p.id = oi.product_id
-- BUG: this filter references the right-side table of a LEFT JOIN.
-- Customers with no 2024 orders have o.created_at = NULL,
-- so NULL >= '2024-01-01' is NULL (not TRUE) → those rows are dropped.
WHERE o.created_at >= '2024-01-01';

-- Expected rows: Alice (multiple), Bob (one), Carol (zero orders → one NULL row), David (zero orders → one NULL row)
-- Actual rows:   Alice (multiple), Bob (one)
-- Carol and David are GONE — the LEFT JOIN was silently converted to an INNER JOIN.
```

Run this. Count the distinct `customer_id` values in the result. You will see only 2 (Alice and Bob), not 4. That is the bug.

### The fixed version (the real report)

```sql
-- FIXED REPORT: move the date filter into the ON clause so it is part
-- of the join condition, not the post-join filter.

SELECT
    c.id            AS customer_id,
    c.name          AS customer_name,
    c.region,
    o.id            AS order_id,
    o.status,
    o.created_at,
    p.name          AS product_name,
    oi.quantity,
    oi.unit_price,
    (oi.quantity * oi.unit_price) AS line_total
FROM customers c
LEFT JOIN orders o
    ON o.customer_id = c.id
    AND o.created_at >= '2024-01-01'   -- moved here: part of the join, not a post-filter
LEFT JOIN order_items oi
    ON oi.order_id = o.id
LEFT JOIN products p
    ON p.id = oi.product_id
ORDER BY c.id, o.id, oi.id;

-- Now: Carol appears with all NULLs in o.*, oi.*, p.* columns (her only order was 2023).
-- David appears with all NULLs (never ordered at all).
-- Alice and Bob appear with their 2024 order line items.
```

Run this. Count distinct `customer_id` values: you will see 4. Carol and David are back, with NULLs in every order/product column — correctly representing "no 2024 activity."

### Bonus: a set operation demonstrating EXCEPT

```sql
-- Customers who placed at least one order in 2023
-- but have placed NO orders in 2024 or later.
-- This is a "lapsed customer" report.

SELECT customer_id
FROM orders
WHERE created_at >= '2023-01-01' AND created_at < '2024-01-01'

EXCEPT

SELECT customer_id
FROM orders
WHERE created_at >= '2024-01-01';

-- Result should be customer 3 (Carol): she ordered in 2023, not in 2024.
-- Customer 4 (David) does not appear — he never ordered at all, so
-- he does not show up in the first SELECT either.
```

---

## Pitfalls

### Pitfall 1: WHERE filter on the right side of a LEFT JOIN

**Mistake:** Putting a filter on a right-side column in the WHERE clause when using LEFT JOIN.

```sql
-- Wrong
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
WHERE o.status = 'shipped';
```

**Why it bites you:** Customers with no orders have `o.status = NULL`. `NULL = 'shipped'` is NULL, not FALSE, so those rows are silently dropped. You get an INNER JOIN.

**Fix:** Move the filter to the ON clause.

```sql
-- Right
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id AND o.status = 'shipped'
```

Or, if you genuinely want to exclude non-matching rows, be explicit and use INNER JOIN instead of pretending you want LEFT.

---

### Pitfall 2: Fanout multiplication from one-to-many joins

**Mistake:** Joining a one-to-many relationship and then aggregating, forgetting that each left row now has multiple matching right rows.

```sql
-- How many orders does Alice have?
SELECT c.name, COUNT(*) AS order_count
FROM customers c
JOIN orders o ON o.customer_id = c.id
JOIN order_items oi ON oi.order_id = o.id  -- each order has multiple items
GROUP BY c.name;
```

This counts order_items, not orders. Alice has 3 order_items across 2 orders, so `COUNT(*)` returns 3, not 2.

**Fix:** Count the right thing. Use `COUNT(DISTINCT o.id)` to count distinct orders, or aggregate order_items separately before joining.

```sql
-- Count distinct orders, not items
SELECT c.name, COUNT(DISTINCT o.id) AS order_count
FROM customers c
LEFT JOIN orders o ON o.customer_id = c.id
GROUP BY c.name;
```

---

### Pitfall 3: Joining on the wrong columns (or missing the join condition entirely)

**Mistake:** Writing a JOIN without an ON clause (or with a condition that is always true) accidentally produces a cartesian product.

```sql
-- Accidental cartesian product — every customer paired with every order
SELECT * FROM customers, orders;        -- old implicit join syntax
SELECT * FROM customers CROSS JOIN orders;  -- explicit but usually wrong
```

**Fix:** Always write an explicit ON clause. If you intend a CROSS JOIN, name it explicitly so it is obvious.

---

### Pitfall 4: Confusing UNION and UNION ALL

**Mistake:** Using UNION where UNION ALL is sufficient, paying a deduplication cost needlessly. Or using UNION ALL where deduplication is needed, introducing duplicates silently.

**Fix:** Default to UNION ALL. Add UNION only when you have confirmed that duplicates exist and are wrong. UNION ALL is always faster and its semantics are explicit.

---

### Pitfall 5: Set operation column count or type mismatch

**Mistake:**

```sql
SELECT id, name, email FROM customers
UNION
SELECT id, name FROM products;  -- different column count → error
```

**Fix:** Both sides must have the same number of columns with compatible types. Add a placeholder if needed:

```sql
SELECT id, name, email FROM customers
UNION
SELECT id, name, NULL FROM products;
```

---

### Pitfall 6: Self-join without aliases

**Mistake:** Referencing a table twice without aliases, causing an ambiguous column error.

```sql
-- Error: column "id" is ambiguous
SELECT * FROM employees JOIN employees ON employees.manager_id = employees.id;
```

**Fix:** Always alias both sides of a self-join.

```sql
SELECT e.name, m.name AS manager
FROM employees e
LEFT JOIN employees m ON m.id = e.manager_id;
```

---

### Pitfall 7: NULL equality in join conditions

**Mistake:** Joining on a nullable column expecting `NULL = NULL` to match.

```sql
-- This will NOT match rows where both sides have NULL manager_id
FROM a JOIN b ON a.manager_id = b.manager_id;
```

In SQL, `NULL = NULL` is NULL (unknown), not TRUE. Rows where both sides are NULL will not match.

**Fix:** If you need NULL to match NULL (rare, but sometimes wanted in set comparisons), use `IS NOT DISTINCT FROM`:

```sql
FROM a JOIN b ON a.manager_id IS NOT DISTINCT FROM b.manager_id;
```

---

## Terms used

**INNER JOIN** — A join that returns only rows where a match exists on both sides. Non-matching rows are dropped from the result.

**LEFT [OUTER] JOIN** — A join that returns all rows from the left table. Where the right table has no matching row, its columns are NULL in the result.

**RIGHT [OUTER] JOIN** — Mirror of LEFT JOIN. All right-side rows survive; unmatched left columns become NULL.

**FULL [OUTER] JOIN** — Returns all rows from both sides. Non-matching rows on either side produce NULLs for the other side's columns.

**CROSS JOIN** — The cartesian product of two tables: every left row paired with every right row. No join condition.

**Self-join** — A table joined to itself using two different aliases, used to compare or relate rows within the same table.

**ON clause** — The condition that determines which rows match in a join. Evaluated as part of the join, before WHERE is applied. Critical for controlling outer-join behavior.

**WHERE clause** — A filter applied after all joins are computed. Filtering on a right-side column in WHERE collapses a LEFT JOIN into an effective INNER JOIN.

**Cartesian product** — The set of all possible row pairings between two tables, before any join condition is applied. N rows × M rows = N×M pairs.

**Fanout** — When a join on a one-to-many relationship causes a left-side row to appear multiple times in the result, once per matching right-side row.

**UNION ALL** — A set operation that stacks all rows from two queries vertically, keeping duplicates.

**UNION** — Like UNION ALL but removes duplicate rows. Slower due to deduplication.

**INTERSECT** — Returns only rows that appear in both result sets.

**EXCEPT** — Returns rows from the first result set that do not appear in the second.

**IS NOT DISTINCT FROM** — A NULL-safe equality operator: treats NULL as equal to NULL, unlike `=`.

---

## Going deeper

You now have the join toolkit: you can combine any number of tables, control whether unmatched rows survive, and stack result sets with set operators. The central skill from this lesson — knowing exactly where to place a predicate relative to a JOIN — applies to every query you will ever write.

The natural next step is **aggregation**. You have learned how to get all the rows; now you need to summarize them. Aggregation (GROUP BY, HAVING), subqueries (including correlated ones), and CTEs (including recursive ones) are how you turn a flat joined result into the grouped, filtered summaries that real reports demand. That is exactly what Rung 3 covers: once you can join, you learn to collapse and compose.

Before moving on, make sure you can do these from memory without looking at notes:

1. Write a four-table LEFT JOIN chain, placing a right-side filter correctly in the ON clause.
2. Explain in one sentence why moving a right-side predicate from ON to WHERE breaks an outer join.
3. Write an EXCEPT query that finds IDs in one table missing from another.
4. Identify the fanout bug when you join a one-to-many relationship and count rows.

If any of those still feel shaky, re-run the artifact queries, alter the seed data, and observe how the results change. The best way to internalize join semantics is to break them deliberately and watch what happens.
