# Window functions, CTEs & leaderboard

> SQL gives you two ways to *look sideways* at other rows without collapsing the result: **window functions** let each row peek at its neighbors; **CTEs** let you name a sub-result and reference it like a table.

## Intuition

### Window functions

Imagine a race result sheet. A regular `GROUP BY` hands you a summary slip per team — individual runners vanish. A window function is like adding columns *to the right of every runner's row*: their overall place, their place within their team, the running cumulative time so far — all without dropping anyone from the sheet.

The "window" is the set of rows the function looks at when computing each cell. You define it with `OVER (...)`.

### CTEs

A CTE (`WITH name AS (…)`) is a named temporary result you write at the top of a query. Think of it as a whiteboard: jot down an intermediate calculation, then reference it by name as many times as you need in the main query. It makes complex SQL readable — and it lets you express recursion, which plain `SELECT` cannot do at all.

## What's actually happening

### Window functions

```sql
RANK() OVER (ORDER BY score DESC)
```

The `OVER` clause defines the **window frame** — the rows visible to the function as it computes the value for *this* row. No `OVER` clause means a plain aggregate; `OVER` means a window function. The row itself is never removed from the output.

Three ranking functions over the same window, three different behaviors:

| Function | Ties | Gap after tie |
|---|---|---|
| `ROW_NUMBER()` | assigns unique numbers arbitrarily | no gap |
| `RANK()` | ties share the same number | *skips* the next rank(s) |
| `DENSE_RANK()` | ties share the same number | no gap |

So scores `[450, 450, 420, 390, 390]` yield:
- `ROW_NUMBER`: 1, 2, 3, 4, 5
- `RANK`:       1, 1, 3, 4, 4
- `DENSE_RANK`: 1, 1, 2, 3, 3

**`PARTITION BY`** scopes the window to a subset of rows. `RANK() OVER (PARTITION BY dept ORDER BY score DESC)` resets the ranking for each department — Grace is #1 in PM without beating Alice in Eng.

**`SUM(score) OVER (ORDER BY score DESC ROWS UNBOUNDED PRECEDING)`** is a *running total*: for each row, sum every row from the first through the current one. The `ROWS UNBOUNDED PRECEDING` frame clause makes this explicit.

### Regular CTEs

```sql
WITH dept_agg AS (
  SELECT dept, SUM(score) AS dept_total
  FROM wf_scores
  GROUP BY dept
)
SELECT s.player, d.dept_total, …
FROM wf_scores s
JOIN dept_agg d USING (dept)
```

`dept_agg` is computed once; the outer `JOIN` references it like a real table. Compare to a correlated subquery: `(SELECT SUM(score) FROM wf_scores WHERE dept = s.dept)` — that re-runs once per row in `wf_scores`. The CTE pays the aggregation cost once, then reuses it. (Postgres's planner may inline a simple CTE, but the intent and readability are the same.)

### Recursive CTEs

```sql
WITH RECURSIVE org_tree AS (
  -- anchor: starting rows
  SELECT id, name, parent_id, 0 AS depth, name AS path
  FROM wf_org WHERE parent_id IS NULL

  UNION ALL

  -- recursive step: join each child to the accumulated result
  SELECT c.id, c.name, c.parent_id, t.depth + 1, t.path || ' → ' || c.name
  FROM wf_org c
  JOIN org_tree t ON c.parent_id = t.id
)
SELECT * FROM org_tree;
```

Postgres executes this as a loop: start with the anchor rows, apply the recursive step to get new rows, repeat until no new rows are produced, then union everything together. It's the only standard SQL construct that can traverse a graph or tree of arbitrary depth.

## Walkthrough

The PoC has three tabs, each calling a different route on `server.ts`.

**Leaderboard tab (`GET /leaderboard`)** — seeds `wf_scores` (10 players, three departments, several intentional ties) on first hit. The query selects every player once and attaches five computed columns — `row_num`, `rank`, `dense_rank`, `running_total`, and `dept_rank` — all via window functions. The UI table highlights cells where `rank ≠ row_num` (gaps in red) and where `dense_rank ≠ rank` (no-gap in amber), making the difference tangible. The score bar and running total column show how `SUM OVER` accumulates.

**CTE dept totals tab (`GET /dept-totals`)** — the CTE `dept_agg` pre-aggregates per department, then the outer query joins and computes each player's percentage share. The UI renders a bar chart per department scaled to 100%: you can immediately see that Grace and Ivy tie at 450 but each represents a different share of PM's total than Alice's 420 represents of Eng's total.

**Recursive CTE tab (`GET /recursive`)** — seeds `wf_org` (a 9-node org tree) on first hit. The recursive CTE starts at the CEO (the only `parent_id IS NULL` row), then iteratively joins children, accumulating `depth` and a `path` string. The UI renders the tree indented by depth, and shows the raw `path` column at the bottom so you can see exactly what the recursive step built.

All three routes degrade gracefully if Postgres is unreachable: they catch the connection error, return `503` with `hint: 'run npm run up:sql first'`, and the UI surfaces the amber warning banner — the page never crashes.

## Tools

- **PostgreSQL** — the real engine; window functions and recursive CTEs are standard SQL but this PoC runs them against an actual Postgres instance so you can inspect real execution plans.
- **`pg` (node-postgres)** — thin driver using dedicated `Client` connections (not a pool), one per request, to keep connection state unambiguous.
- **`ROW_NUMBER / RANK / DENSE_RANK`** — the three ranking window functions; reach for `RANK` when ties should leave gaps (sports rankings), `DENSE_RANK` when they shouldn't, `ROW_NUMBER` when you need a unique ordinal regardless.
- **`SUM(…) OVER (ORDER BY … ROWS UNBOUNDED PRECEDING)`** — running aggregate; the `ROWS` frame clause makes the accumulation explicit and predictable.
- **`PARTITION BY`** — scopes a window function to a subset of rows, resetting the calculation per group; equivalent to `GROUP BY` within the window.
- **`WITH … AS (…)` (CTE)** — name an intermediate result for readability and reuse; use when the same sub-query appears more than once or when the query logic has a natural "first compute X, then use X" shape.
- **`WITH RECURSIVE`** — the only standard SQL way to traverse trees and graphs; the anchor provides starting rows and the recursive step joins back to the running result until no new rows emerge.
- **`EXPLAIN ANALYZE`** — run this on any of the three queries in psql to see the actual execution plan, real vs estimated row counts, and where time is spent. Essential for understanding whether Postgres inlined a CTE or materialized it.
- **`psql`** — run the window function and CTE queries directly to experiment with `PARTITION BY` variations or frame clauses without touching the app.
- **`pg_stat_statements`** — extension that tracks execution counts and total time per query shape; use in production to find which window-function queries are the expensive ones.
- **Docker (`npm run up:sql`)** — spins up the Postgres container the routes connect to; required before any route works (they 503 with a clear hint otherwise).
