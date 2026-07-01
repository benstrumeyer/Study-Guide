# Window Functions and Analytical SQL

> **The row-preserving superpower**: Compute rankings, running totals, and peer comparisons without collapsing your result set.

**Tier:** Novice  ·  **Lesson handle:** Produce a query that computes per-customer running totals, a 7-row moving average, and a rank-within-group column in a single pass — then explain why GROUP BY could not produce the same row-preserving output.

---

## Intuition

Picture a spreadsheet with a column of daily sales figures. You want three new columns next to each row: the cumulative total so far, a 7-day rolling average, and a rank within the salesperson's own region. In a spreadsheet you'd write formulas that reference rows above and below — each cell can "see" its neighbors. GROUP BY in SQL is nothing like that. GROUP BY folds rows together into a single summary row per group. Once folded, the original rows are gone.

Window functions give SQL the same "spreadsheet formula" ability. Each row stays in the result, and each row gains access to a sliding, configurable window of peer rows. The function looks through that window, does its calculation, writes one value back into the current row, and moves on. The rows are never collapsed. The result set is the same shape as the input — just with extra computed columns hanging off the side.

The vivid analogy: imagine a film editor watching rushes. The editor never cuts the footage — every frame stays. But she can mark frame 47 with "this is the 3rd highest-energy shot in this scene" and "the average energy of the surrounding 7 frames is 6.2." Window functions are that editorial layer applied to your SQL rows.

This is why window functions are often called the dividing line between casual and serious SQL. Once you can write them fluently, an entire class of analytics problems — leaderboards, time-series trends, cohort comparisons, session stitching — goes from "write application code" to "write one query."

---

## What's Actually Happening

### The OVER() clause is what makes a function a window function

Any aggregate or ranking function followed by `OVER(...)` becomes a window function. The presence of `OVER` tells the executor: "do not collapse rows; instead, for each row, compute this function over the window I'm about to describe."

```sql
SUM(amount) OVER (...)
RANK()      OVER (...)
LAG(amount) OVER (...)
```

Without `OVER`, `SUM` is a plain aggregate that requires `GROUP BY` and collapses rows. With `OVER`, `SUM` becomes a window function that adds a column to every row.

### The window has three independently controllable parts

**PARTITION BY** — divides the rows into independent groups, called partitions. The window function restarts fresh at the boundary of each partition. Think of it like GROUP BY, except rows are not removed — the partition just scopes the calculation. If you omit PARTITION BY, the entire result set is one partition.

**ORDER BY** — within a partition, determines the order in which rows are visited. This is what gives "running" calculations their meaning. Without ORDER BY, most window functions have undefined (or degenerate) behavior — all rows in the window are peers with no notion of "before" or "after."

**Frame clause** — within the ordered partition, further narrows which rows the function sees. This is the subtlest and most powerful piece. The frame can be described in terms of ROWS (physical row positions) or RANGE (logical value ranges). If you omit the frame clause entirely, Postgres applies a default that depends on whether ORDER BY is present — and that default is almost never what you want for aggregates.

### The default frame clause trap

When you write `OVER (ORDER BY date)` without an explicit frame clause, Postgres silently applies:

```sql
RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
```

For most ORDER BY values this produces a running total — which is often what you want. But it has a subtle difference from:

```sql
ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
```

When multiple rows share the same `date` value, `RANGE` mode treats all of them as peers and includes all of them in the "current" frame end. This means ties get the same running total (the sum that includes all tied rows), which is often wrong for financial data. `ROWS` mode treats each physical row as distinct regardless of value, which is usually what you want.

This is the bug that kills otherwise-correct analytics. The numbers look plausible, the query runs, and it's wrong for dates with more than one order.

### The execution pipeline

After your query's WHERE, JOIN, and GROUP BY (if any) have run, the window functions are evaluated. They see the already-filtered, already-grouped intermediate result set. This is why you cannot filter on a window function result in a WHERE clause — the WHERE runs before window functions exist. You must wrap in a subquery or CTE to filter on window output.

### Ranking functions

These produce integer ranks and require ORDER BY inside OVER:

- `ROW_NUMBER()` — always unique, 1 through N, ties broken arbitrarily (but deterministically if ORDER BY is deterministic).
- `RANK()` — tied rows get the same rank, and the next rank skips (1, 2, 2, 4).
- `DENSE_RANK()` — tied rows get the same rank, no skipping (1, 2, 2, 3).
- `NTILE(n)` — divides the partition into n roughly equal buckets.
- `PERCENT_RANK()` / `CUME_DIST()` — fractional rank values for percentile calculations.

### Offset functions

These look at neighboring rows:

- `LAG(expr, n, default)` — the value of `expr` from n rows before the current row within the partition. If n rows back doesn't exist, returns `default`.
- `LEAD(expr, n, default)` — same, but n rows ahead.
- `FIRST_VALUE(expr)` / `LAST_VALUE(expr)` — first or last value of expr within the frame. Watch out: `LAST_VALUE` with the default frame only sees rows up to and including the current row, so it almost always needs an explicit `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` to be useful.
- `NTH_VALUE(expr, n)` — the nth value within the frame.

### Frame clause syntax in full

```sql
{ ROWS | RANGE | GROUPS }
BETWEEN
  { UNBOUNDED PRECEDING | n PRECEDING | CURRENT ROW | n FOLLOWING | UNBOUNDED FOLLOWING }
AND
  { UNBOUNDED PRECEDING | n PRECEDING | CURRENT ROW | n FOLLOWING | UNBOUNDED FOLLOWING }
```

The most common frames you'll actually use:

| Intent | Frame clause |
|---|---|
| Running total from beginning | `ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW` |
| 7-row moving average (current + 6 prior) | `ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` |
| Whole partition (e.g., for LAST_VALUE) | `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` |
| 3-row centered moving average | `ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING` |

GROUPS mode (added in PostgreSQL 11) counts peer groups rather than individual rows and is useful for irregular time-series data, but it's rarer — learn it after ROWS and RANGE are solid.

---

## The Workflow (copy this)

**Goal:** Build up a window function query step by step, verifying each layer before adding the next.

### Step 1: Get the base data right first

Write and run your plain SELECT with joins and filters before adding any window functions. Window functions are applied late; if your base data is wrong, your window calculations will be wrong in confusing ways.

```sql
-- Verify this looks right before proceeding
SELECT
    customer_id,
    order_date,
    amount
FROM orders
WHERE order_date >= '2024-01-01'
ORDER BY customer_id, order_date;
```

### Step 2: Add one window function and read the output

Start with something you can verify by eye — a running total for a single customer.

```sql
SELECT
    customer_id,
    order_date,
    amount,
    SUM(amount) OVER (
        PARTITION BY customer_id
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total
FROM orders
WHERE order_date >= '2024-01-01'
ORDER BY customer_id, order_date;
```

Pick one customer from the output and manually add up their amounts. Verify the running_total column matches at each row.

### Step 3: Add ranking

```sql
SELECT
    customer_id,
    order_date,
    amount,
    SUM(amount) OVER (
        PARTITION BY customer_id
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total,
    RANK() OVER (
        PARTITION BY customer_id
        ORDER BY amount DESC
    ) AS rank_within_customer
FROM orders
WHERE order_date >= '2024-01-01'
ORDER BY customer_id, order_date;
```

Note that ranking and running total use different ORDER BY values inside their respective OVER clauses. This is legal and common — each window is independent.

### Step 4: Add the moving average

```sql
SELECT
    customer_id,
    order_date,
    amount,
    SUM(amount) OVER (
        PARTITION BY customer_id
        ORDER BY order_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS running_total,
    RANK() OVER (
        PARTITION BY customer_id
        ORDER BY amount DESC
    ) AS rank_within_customer,
    AVG(amount) OVER (
        PARTITION BY customer_id
        ORDER BY order_date
        ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
    ) AS moving_avg_7
FROM orders
WHERE order_date >= '2024-01-01'
ORDER BY customer_id, order_date;
```

For the first 6 rows of each customer's partition, the window is smaller than 7 rows — Postgres silently uses whatever rows exist. Verify this behavior is what you want for your use case. If you want to suppress results where fewer than 7 rows are available, add a filter in a wrapping CTE.

### Step 5: Filter on window results using a CTE

If you need to filter (e.g., only rows where rank = 1):

```sql
WITH ranked AS (
    SELECT
        customer_id,
        order_date,
        amount,
        RANK() OVER (
            PARTITION BY customer_id
            ORDER BY amount DESC
        ) AS rank_within_customer
    FROM orders
    WHERE order_date >= '2024-01-01'
)
SELECT *
FROM ranked
WHERE rank_within_customer = 1;
```

This is the canonical pattern for "top N per group" — one of the most common analytics queries.

### Step 6: Name repeated window specs with WINDOW

If the same window spec appears multiple times, define it once:

```sql
SELECT
    customer_id,
    order_date,
    amount,
    SUM(amount)  OVER w AS running_total,
    AVG(amount)  OVER w AS running_avg,
    COUNT(*)     OVER w AS running_count
FROM orders
WINDOW w AS (
    PARTITION BY customer_id
    ORDER BY order_date
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
)
ORDER BY customer_id, order_date;
```

The `WINDOW` clause is a named window definition. It removes duplication and makes it impossible to accidentally define two "identical" windows that differ in one subtle character.

---

## Produce the Artifact

Here is the full artifact: a single query that delivers per-customer running totals, a 7-row moving average, and a rank-within-customer column. Use this as your template and adapt column names to your schema.

```sql
-- Schema assumption:
--   orders(order_id, customer_id, order_date DATE, amount NUMERIC)

WITH base AS (
    -- Step 1: isolate the date range and columns you need
    SELECT
        customer_id,
        order_date,
        amount
    FROM orders
    WHERE order_date BETWEEN '2024-01-01' AND '2024-12-31'
),

windowed AS (
    SELECT
        customer_id,
        order_date,
        amount,

        -- Running total: every order this customer placed, cumulative
        SUM(amount) OVER (
            PARTITION BY customer_id
            ORDER BY order_date
            ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
        ) AS running_total,

        -- 7-row moving average: this order plus up to 6 prior orders
        -- for the same customer, ordered by date
        ROUND(
            AVG(amount) OVER (
                PARTITION BY customer_id
                ORDER BY order_date
                ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
            ),
            2
        ) AS moving_avg_7,

        -- Rank within customer: largest order = 1
        -- DENSE_RANK so tied amounts both get rank 1 (no gap)
        DENSE_RANK() OVER (
            PARTITION BY customer_id
            ORDER BY amount DESC
        ) AS rank_by_amount

    FROM base
)

SELECT
    customer_id,
    order_date,
    amount,
    running_total,
    moving_avg_7,
    rank_by_amount
FROM windowed
ORDER BY customer_id, order_date;
```

### Why GROUP BY cannot produce this output

To make the contrast concrete, consider what happens if you try to get running_total from GROUP BY:

```sql
-- This tells you total per customer — one row per customer
SELECT customer_id, SUM(amount) AS total
FROM orders
GROUP BY customer_id;
```

The individual orders are gone. You cannot have both "this order's date and amount" and "the cumulative total at this order" in the same row using GROUP BY, because GROUP BY eliminates the individual rows to produce the aggregate. You would need a self-join or a correlated subquery to reconstruct them — both of which are O(n²) and unreadable. Window functions do this in a single linear pass over the already-ordered partition.

The row-preservation property is the entire point. Every window function result still has one output row per input row. The aggregate is computed using neighboring rows as context, but those neighbors remain in the result set too.

---

## Pitfalls

### Pitfall 1: Forgetting ROWS and getting RANGE by default

**Symptom:** Running totals look wrong when multiple orders share the same date. Two orders on 2024-03-15 both show the same running_total — the combined sum of all three — rather than incrementing.

**Cause:** `OVER (ORDER BY order_date)` with no frame clause defaults to `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. In RANGE mode, all rows with the same ORDER BY value are peers and are all included together.

**Fix:** Always write an explicit frame clause for aggregate window functions:

```sql
SUM(amount) OVER (
    PARTITION BY customer_id
    ORDER BY order_date
    ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW  -- explicit!
)
```

### Pitfall 2: Using LAST_VALUE with the default frame

**Symptom:** `LAST_VALUE(amount)` returns the current row's amount, not the last amount in the partition.

**Cause:** The default frame ends at CURRENT ROW. So LAST_VALUE sees only rows up to and including the current one — its "last" value is just the current row's value.

**Fix:**

```sql
LAST_VALUE(amount) OVER (
    PARTITION BY customer_id
    ORDER BY order_date
    ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
)
```

This expands the frame to the full partition, so LAST_VALUE correctly sees the final row.

### Pitfall 3: Trying to filter on a window function in WHERE

**Symptom:** `ERROR: window functions are not allowed in WHERE`

```sql
-- This fails
SELECT *, RANK() OVER (...) AS rnk
FROM orders
WHERE RANK() OVER (...) = 1;  -- error
```

**Cause:** WHERE is evaluated before window functions. The ranked column doesn't exist yet when WHERE runs.

**Fix:** Wrap in a CTE or subquery:

```sql
WITH r AS (
    SELECT *, RANK() OVER (PARTITION BY customer_id ORDER BY amount DESC) AS rnk
    FROM orders
)
SELECT * FROM r WHERE rnk = 1;
```

### Pitfall 4: Confusing RANK, DENSE_RANK, and ROW_NUMBER

**Symptom:** Leaderboard has gaps (1, 2, 2, 4) when you expected (1, 2, 2, 3), or has unexpected ties when you expected unique ranks.

**Cause:** Using the wrong ranking function for the requirement.

**Reference:**

| Function | Ties behavior | Next rank after tie |
|---|---|---|
| ROW_NUMBER() | No ties; arbitrary order within tied values | Always consecutive |
| RANK() | Tied rows share rank | Next rank skips (gap) |
| DENSE_RANK() | Tied rows share rank | Next rank is consecutive (no gap) |

For "top 1 per group" queries, ROW_NUMBER is usually safest — it guarantees exactly one row per partition regardless of ties. Use RANK or DENSE_RANK only when ties should genuinely share a position.

### Pitfall 5: Moving average window at partition edges

**Symptom:** Moving averages for the first few rows of a partition look unexpectedly small because they're computed over fewer than 7 rows.

**Cause:** When the frame extends before the first row of the partition (e.g., `6 PRECEDING` on row 2), Postgres silently clips the frame to available rows. Row 2 of a partition uses a 2-row window, not a 7-row window.

**Fix — Option A:** Accept partial windows (Postgres default). Fine for most analytics where early rows naturally have less history.

**Fix — Option B:** Suppress results with insufficient history:

```sql
WITH w AS (
    SELECT
        customer_id,
        order_date,
        amount,
        AVG(amount) OVER (
            PARTITION BY customer_id
            ORDER BY order_date
            ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
        ) AS moving_avg_7,
        COUNT(*) OVER (
            PARTITION BY customer_id
            ORDER BY order_date
            ROWS BETWEEN 6 PRECEDING AND CURRENT ROW
        ) AS rows_in_window
    FROM orders
)
SELECT
    customer_id,
    order_date,
    amount,
    CASE WHEN rows_in_window = 7 THEN moving_avg_7 END AS moving_avg_7
FROM w;
```

### Pitfall 6: ORDER BY inside OVER vs ORDER BY at query level

These two ORDER BY clauses are completely independent:

```sql
SELECT
    customer_id,
    amount,
    RANK() OVER (PARTITION BY customer_id ORDER BY amount DESC) AS rnk
FROM orders
ORDER BY customer_id, order_date;  -- query-level ORDER BY
```

The `ORDER BY amount DESC` inside `OVER` controls what "first" means for the ranking calculation. The `ORDER BY customer_id, order_date` at the query level controls the display order of the result set. Mixing them up leads to correctly-ranked rows displayed in a confusing order, or display-ordered rows with incorrect window calculations.

### Pitfall 7: Expecting window functions to replace GROUP BY entirely

Window functions are not a drop-in replacement for GROUP BY. If you genuinely want one summary row per group (total revenue by region, count of users by plan tier), GROUP BY is still correct and more efficient. Window functions are for when you need both the individual row and the group context simultaneously. Don't window-ify everything.

---

## Terms Used

**Window function** — A function that computes a value for each row using a set of related rows (the window), without collapsing those rows into a summary. Defined by the presence of `OVER(...)`.

**OVER clause** — The syntax that converts an aggregate or ranking function into a window function. Contains the optional PARTITION BY, ORDER BY, and frame specification.

**PARTITION BY** — Divides rows into independent groups (partitions) for the window calculation. Analogous to GROUP BY but does not reduce row count.

**Window ORDER BY** — Defines the row ordering within a partition for purposes of the window calculation. Independent from the query-level ORDER BY.

**Frame clause** — Specifies the subset of the partition visible to the window function for the current row. Written as `{ROWS|RANGE|GROUPS} BETWEEN ... AND ...`.

**ROWS mode** — Frame boundary defined by physical row offsets. Each row is distinct regardless of value.

**RANGE mode** — Frame boundary defined by logical value distance from the current row's ORDER BY value. Rows with equal values are peers and included together.

**UNBOUNDED PRECEDING** — The start of the partition. Combined with CURRENT ROW gives a running total.

**ROW_NUMBER()** — Assigns a unique sequential integer to each row within a partition.

**RANK()** — Assigns the same integer to tied rows; the next rank after a tie skips.

**DENSE_RANK()** — Assigns the same integer to tied rows; no skipping after a tie.

**LAG(expr, n)** — Returns the value of expr from n rows earlier in the partition's order.

**LEAD(expr, n)** — Returns the value of expr from n rows later in the partition's order.

**FIRST_VALUE(expr)** / **LAST_VALUE(expr)** — The first or last value of expr within the current frame.

**Running total** — A cumulative sum where each row shows the sum of all preceding rows (including itself) up to that point.

**Moving average** — An average computed over a sliding window of n rows, used to smooth short-term fluctuations in time-series data.

**WINDOW clause** — A named window definition at the query level, referenced by multiple window functions to avoid repeating the OVER specification.

**Top-N-per-group** — The canonical pattern of using a ranking window function inside a CTE, then filtering on rank in the outer query.

---

## Going Deeper

### Connect the concepts you just learned

Now that you can write window functions, the next skill is understanding *why some of them are slow*. A window function with a very large partition and a complex frame clause touches a lot of data. The executor must sort the partition, then scan it once per window function. If you have three window functions with different ORDER BY values, that may mean three separate sorts.

This leads directly to the next lesson: **reading EXPLAIN ANALYZE output**. When your window query is unexpectedly slow, EXPLAIN ANALYZE will show you Sort nodes, their memory usage (or the dreaded spill to disk), and how many rows each node actually processed versus what the planner estimated. The skill of spotting a misestimate in the plan — "the planner thought 200 rows but saw 200,000" — is the gateway to every meaningful tuning decision.

### Supplementary exercises to cement this lesson

1. **LAG for day-over-day change:** Write a query over a `daily_sales(date, revenue)` table that adds a column showing the difference from the previous day's revenue. Use `LAG(revenue, 1, 0)` and subtract.

2. **First and last order per customer:** Using `FIRST_VALUE(order_date)` and `LAST_VALUE(order_date)` with the correct frame, retrieve each order alongside the customer's first and most recent order dates — without any join.

3. **Percentile buckets:** Use `NTILE(4)` to divide each customer's orders into quartiles by amount. Then aggregate in an outer query to find the average order value per quartile per customer.

4. **Session detection with LAG:** Given a `pageviews(user_id, viewed_at TIMESTAMP)` table, use `LAG(viewed_at)` to compute the gap between consecutive pageviews per user. A gap of more than 30 minutes starts a new session. Can you assign a session number? (Hint: this requires a cumulative SUM of a boolean cast to integer — a classic window function composition.)

5. **Rewrite vs. benchmark:** Take a self-join query that computes running totals (joining orders to orders on `o2.order_date <= o1.order_date`) and rewrite it using a window function. Use EXPLAIN ANALYZE to compare the plan costs.

### What to read next

- The official PostgreSQL documentation section on "Window Functions" covers every function signature and frame syntax option. It is dense but authoritative — read the examples section carefully.
- The PostgreSQL documentation on "General-Purpose Window Functions" and "Aggregate Functions Used as Window Functions" lists every function available in both categories.
- After this lesson, proceed to **L05: Reading EXPLAIN ANALYZE and the Planner**, where you will learn to look inside the execution of exactly the queries you just wrote and understand why they cost what they cost.

---

*L04 of 10 — PostgreSQL: Advanced Relational*
*Previous: L03 — Aggregation, Subqueries, and CTEs*
*Next: L05 — Reading EXPLAIN ANALYZE and the Planner*
