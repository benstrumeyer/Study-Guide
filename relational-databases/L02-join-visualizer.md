# Join visualizer

> Primary keys identify rows, foreign keys link tables together, and joins let you query those links — understanding which rows survive each join type is the single most important SQL mechanic to internalize.

## Intuition

Think of two stacks of index cards: **customers** on the left, **orders** on the right. Every order card has a customer number pencilled in the corner.

- **INNER JOIN** — lay both stacks face-up and keep only the pairs that share the same number. Cards with no partner in the other stack get thrown away. Dave placed no orders, so his card hits the bin.
- **LEFT JOIN** — same matching, but *never* throw away a left-stack card. If Dave has no partner, you keep his card and write "n/a" across every right-stack field.
- **GROUP BY + aggregates** — once you have a joined result, fold it: one card per customer, with the count and total written in the margin. `COUNT` tallies; `SUM` adds up.

The FK column (`customer_id` on `demo_orders`) is the pencilled number — the rule that decides which cards pair.

## What's actually happening

**Primary key** (`id serial PRIMARY KEY`) — a column guaranteed unique in its table; Postgres auto-creates a B-tree index on it so lookups by PK are O(log n).

**Foreign key** (`customer_id integer REFERENCES demo_customers(id)`) — a constraint telling Postgres "this value must exist in the referenced column." It prevents orphaned orders (you can't reference customer id 99 if that customer doesn't exist) and documents the relationship in the schema itself.

**INNER JOIN** evaluates the `ON` predicate for every combination of left and right rows, keeps only those where the predicate is true. The result set contains only *matched* rows.

**LEFT JOIN** (aka `LEFT OUTER JOIN`) extends INNER JOIN: any left-table row that matched nothing still appears, with `NULL` in every right-table column. No left row is ever lost.

**GROUP BY** partitions the result into groups sharing the same value(s). Aggregate functions — `COUNT`, `SUM`, `AVG`, `MIN`, `MAX` — are applied *per group*, collapsing multiple rows into one summary row. If you `LEFT JOIN` before grouping, customers with no orders contribute a `NULL` order row; `COALESCE(SUM(amount), 0)` turns that `NULL` into `0` so the summary is meaningful.

## Walkthrough

**Schema** (`server.ts` `/seed`): `demo_customers` has `id` (PK) and `name`. `demo_orders` has `id` (PK), `customer_id` (FK → `demo_customers.id`), `product`, and `amount` (`numeric`, not `float` — exact decimal for money). Seed inserts Alice, Bob, Carol, Dave; Alice gets two orders, Bob and Carol one each, Dave none — this setup makes the join-type differences immediately visible.

**`GET /inner`** runs:
```sql
SELECT c.id, c.name, o.id, o.product, o.amount
FROM demo_customers c
INNER JOIN demo_orders o ON o.customer_id = c.id
ORDER BY c.id, o.id
```
Returns **4 rows** — Alice appears twice (two orders), Dave is absent. The colour coding in the UI makes it obvious which customer each row came from.

**`GET /left`** changes `INNER` to `LEFT JOIN` and returns **5 rows** — identical to INNER except Dave now appears with `NULL` in the order columns. This is the key difference: LEFT JOIN is "give me every customer, whether or not they've bought anything."

**`GET /agg`** wraps a LEFT JOIN in a `GROUP BY c.id, c.name` with `COUNT(o.id)` and `COALESCE(SUM(o.amount), 0)`. Using `COUNT(o.id)` (not `COUNT(*)`) is deliberate: when `o.id` is NULL (Dave's row), `COUNT` ignores it and returns `0`. `COUNT(*)` would count the NULL row and return `1` — a subtle but important distinction. Results are ordered by `total_spend DESC` so the biggest spenders appear first.

**Graceful degradation**: every route is wrapped in try/catch. If Postgres is unreachable (Docker not running), the server returns `503` with `error` and `hint` fields; the UI surfaces the hint in an amber banner rather than crashing.

**Row colouring in the UI**: each customer is assigned a colour (violet, sky, amber, rose). That colour follows each row through both the raw tables and the join results, so you can *see* Alice's two order rows come from the same source customer.

## Tools

- **PostgreSQL** — the engine enforcing PK uniqueness, FK referential integrity, and computing the joins. The constraint enforcement is real: try inserting an order with `customer_id=99` and Postgres rejects it.
- **`numeric` type** — use this (not `float` or `real`) for monetary amounts. `float` can't represent 0.1 exactly; `numeric` is exact decimal arithmetic.
- **`pg` (node-postgres)** — the Node driver. Uses a `Pool` here (shared connections across multiple requests) because these are simple reads with no isolation requirements — contrast with the L06 isolation demo which uses raw `Client` instances.
- **`psql`** — run `\d demo_customers` and `\d demo_orders` to inspect column types and FK constraints; run joins by hand to feel the row counts before the UI shows them.
- **`EXPLAIN`** — run `EXPLAIN SELECT … INNER JOIN …` to see whether Postgres uses a nested loop, hash join, or merge join. On four rows it's trivially a sequential scan, but on millions of rows the join strategy becomes critical.
- **DevTools Network panel** — watch the three separate `fetch` calls (seed, join type, agg) with their response payloads; useful for confirming the shapes your server returns.
- **`pg_dump`** — snapshot the demo schema and data (`pg_dump -t demo_customers -t demo_orders poc`) to share a reproducible state or diff schema changes.
