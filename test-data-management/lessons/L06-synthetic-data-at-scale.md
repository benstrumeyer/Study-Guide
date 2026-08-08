# L06 — Synthetic Data at Scale

*Generating large, referentially-consistent, realistically-shaped datasets — beyond a single hand-crafted row — for load, performance, and data-quality testing.*

## Intuition

A fixture (L01) or a factory-built object (L02) is a tailor's sample garment: one row, hand-fitted, correct in every detail, built to prove a single behavior works. Synthetic data at scale is the factory line: thousands to millions of garments, and the thing you're testing isn't "does one garment fit" — it's "does the line jam, does the fabric run out, does the 10,000th garment come out subtly wrong because of how the machine drifts."

Those are different failure modes, and a single hand-crafted row structurally cannot find them. A pagination bug where page 2 silently drops a row only shows up with enough rows to paginate. A missing index only shows up when the query planner has enough rows to prefer a table scan over an index scan. A cache stampede only shows up when one key is hot enough to matter. An `N+1` query might return the "right" answer in a unit test with three rows and then fall over in production because a real customer has 40,000 orders — a shape no one thought to construct by hand.

The naive fix — "just insert the same row a thousand times" — doesn't work either, because it's the *shape* of production data that triggers these bugs, not the row count alone. Real-world data is almost never uniform: a small number of customers place most of the orders, a small number of products get most of the traffic, most rows are recent and a long tail is old. Data that's uniform where production is skewed will pass tests that skewed production data would fail. This lesson is about building a generator that produces volume *and* the right shape, without breaking foreign keys along the way.

## What's actually happening

Four ideas do all the work here.

**Synthetic data generator.** A generator is code, not data — a script (seeded, parameterized by scale `N`) that *produces* rows on demand, rather than a checked-in file of rows. This matters because volume changes: you'll want to run the same generator at N=1,000 for a fast local run and N=10,000,000 for a load test, and you want both runs to be the *same shape*, just different sizes. A generator is also how you keep the data reproducible — same seed, same output, every time (this is the same determinism principle as L05's seeding, applied to bulk data instead of a fixed baseline).

**Distribution/shape fidelity.** Every field in a real schema has a real-world distribution, and "shape fidelity" means your generator samples from something close to that distribution instead of `uniform(min, max)`. Order counts per customer typically follow something like a power law (Pareto/Zipf-shaped): a small fraction of customers generate a disproportionate fraction of orders. Prices tend to be log-normal: many cheap items, a long tail of expensive ones. Categorical fields (region, plan tier, status) have real proportions, not equal thirds. Getting this wrong doesn't make the data "less correct" for a schema-validity check — foreign keys still resolve, types still match — but it makes the data *useless* for the class of bug you built it to catch, because query planners, caches, and pagination logic all behave differently under skew than under uniformity.

**Referential integrity at scale.** With a single fixture you write the parent, then the child, and eyeball that the FK matches. At 10 million rows you cannot eyeball it, so integrity has to be true *by construction*: generate parents first, keep their ID pools in memory, and only ever sample child foreign keys from an ID that has already been committed. Never generate a child's FK independently (e.g., `random.randint(1, 10_000_000)`) and hope a matching parent exists — at scale it usually won't, and you'll either violate a constraint or (worse, if constraints aren't enforced) silently produce orphan rows that corrupt whatever test runs on top of this data.

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    PRODUCTS ||--o{ ORDER_ITEMS : "appears in"
    ORDERS ||--o{ ORDER_ITEMS : contains
```
*The generation order for this lesson's artifact: customers and products first, then orders sampling committed customer IDs, then order_items sampling committed order and product IDs.*

**Data skew.** Skew is the technical name for "not uniform" — a small subset of keys/rows carrying a disproportionate share of volume or weight. It matters to testing because skew is precisely what breaks systems that were only ever tested against evenly-distributed data: a sharded system with one hot partition, a cache with one hot key evicting everything else, a query plan whose selectivity estimate assumes even value distribution and picks the wrong index, a "top 10 customers" report that's trivial at uniform data and expensive at real data. If your synthetic data has no skew, you have not tested the thing that breaks in production.

## The workflow

1. **Model the schema as a dependency graph.** List every table and its foreign keys, then topologically sort so parents are always generated before the children that reference them (`customers` → `orders` → `order_items`). If there's a cycle (self-referencing FKs, mutual references), you'll need a two-pass insert (insert nulls, then backfill) — call that out explicitly rather than special-casing it silently.

2. **Choose a distribution per field, not just a type.** For each column, decide: categorical with real-world weights (region, status, category), a skewed numeric distribution for anything volume-like (orders per customer, views per product — Pareto/lognormal), a symmetric distribution for anything that's genuinely just noisy (item count per order — Gaussian is fine), and a realistic date range (not "today" for every row — time-partitioned queries and retention logic need spread-out dates).

3. **Pick a scale target and derive dependent counts from the distribution, not from a flat multiplier.** Don't say "10 orders per customer, always" — derive skewed per-customer order counts from the weighted pool so the *aggregate* order count hits your target while individual customers vary realistically.

4. **Generate in topological order, sampling FKs from already-committed parent ID pools**, weighting the sample so a minority of parents receive a majority of child references (that's where the skew lives). This makes integrity structural, not something you check after the fact.

5. **Insert in bulk, not row by row.** One `INSERT` per row over a network round trip is the single most common reason people give up on synthetic data at scale ("it takes 40 minutes to generate 1M rows"). Use batched `executemany`, multi-row `INSERT ... VALUES (...), (...), ...`, or a bulk-load path (Postgres `COPY`, MySQL `LOAD DATA INFILE`) instead.

6. **Validate after generating — don't assume the generator is correct because it ran without error.** Check referential integrity (no orphans), constraint validity (positive quantities, non-null required fields), and shape (does the aggregate distribution actually look skewed the way you intended, or did a bug make it uniform?). Treat this validation script as a real test with a real pass/fail exit code, not a one-off notebook cell.

7. **Parameterize seed and scale, and keep both under version control.** The generator script itself is the artifact you own long-term (see L02's point about promoting shared infrastructure); the specific `N=5,000,000` run you did for last quarter's load test usually isn't worth keeping — regenerate it from the script and seed instead.

| Need | Reach for |
|---|---|
| One realistic row for a single test | Factory/builder (L02) |
| A small, known-good baseline that's identical every run | Deterministic seed script (L05) |
| 100K+ rows to find query-plan, index, pagination, or cache bugs | Synthetic generator at scale (this lesson) |
| Realistic shape without exposing real customer data | This generator + anonymization pass (L07) |

## Produce the artifact

Below is a self-contained generator (stdlib-only Python, `sqlite3` so it runs with no setup) for a small e-commerce schema — `customers`, `products`, `orders`, `order_items` — plus a validator that checks referential integrity and shape fidelity, not just row counts. Swap `sqlite3` for `psycopg2` + `COPY` in a real Postgres target; the generation logic doesn't change.

`synth_gen.py`:

```python
"""
synth_gen.py — synthetic data generator for the sales schema.
Usage: python synth_gen.py --customers 5000 --products 500 --orders 20000 --seed 42
"""
import argparse
import datetime
import random
import sqlite3

REGIONS = [("US", 0.55), ("EU", 0.25), ("APAC", 0.15), ("Other", 0.05)]
CATEGORIES = [("electronics", 0.30), ("home", 0.25), ("apparel", 0.20), ("books", 0.15), ("misc", 0.10)]
STATUSES = [("delivered", 0.70), ("shipped", 0.15), ("pending", 0.10), ("cancelled", 0.05)]

def weighted_choice(pairs, rng):
    r, cumulative = rng.random(), 0.0
    for value, weight in pairs:
        cumulative += weight
        if r <= cumulative:
            return value
    return pairs[-1][0]

def build_skew_weights(n, rng, alpha=1.5):
    """Pareto-derived weights: a small fraction of ids carry most of the mass.
    Lower alpha = more skew; alpha ~1.1-1.5 reads as 'realistic e-commerce'."""
    raw = [rng.paretovariate(alpha) for _ in range(n)]
    total = sum(raw)
    return [w / total for w in raw]

def weighted_sample(ids, weights, rng):
    r, cumulative = rng.random(), 0.0
    for i, w in zip(ids, weights):
        cumulative += w
        if r <= cumulative:
            return i
    return ids[-1]

def create_schema(conn):
    conn.executescript("""
    CREATE TABLE customers (
        customer_id INTEGER PRIMARY KEY, name TEXT NOT NULL,
        region TEXT NOT NULL, signup_date TEXT NOT NULL
    );
    CREATE TABLE products (
        product_id INTEGER PRIMARY KEY, name TEXT NOT NULL,
        category TEXT NOT NULL, price_cents INTEGER NOT NULL CHECK (price_cents > 0)
    );
    CREATE TABLE orders (
        order_id INTEGER PRIMARY KEY,
        customer_id INTEGER NOT NULL REFERENCES customers(customer_id),
        order_date TEXT NOT NULL, status TEXT NOT NULL
    );
    CREATE TABLE order_items (
        order_item_id INTEGER PRIMARY KEY,
        order_id INTEGER NOT NULL REFERENCES orders(order_id),
        product_id INTEGER NOT NULL REFERENCES products(product_id),
        quantity INTEGER NOT NULL CHECK (quantity > 0),
        unit_price_cents INTEGER NOT NULL CHECK (unit_price_cents > 0)
    );
    """)

def gen_customers(conn, n, rng, start_date, end_date):
    span = (end_date - start_date).days
    rows = [(cid, f"customer-{cid}", weighted_choice(REGIONS, rng),
              (start_date + datetime.timedelta(days=rng.randint(0, span))).isoformat())
             for cid in range(1, n + 1)]
    conn.executemany("INSERT INTO customers VALUES (?,?,?,?)", rows)
    return list(range(1, n + 1))

def gen_products(conn, n, rng):
    rows = []
    for pid in range(1, n + 1):
        price_cents = max(100, int(rng.lognormvariate(mu=3.2, sigma=0.9) * 100))
        rows.append((pid, f"product-{pid}", weighted_choice(CATEGORIES, rng), price_cents))
    conn.executemany("INSERT INTO products VALUES (?,?,?,?)", rows)
    return list(range(1, n + 1))

def gen_orders_and_items(conn, customer_ids, product_ids, n_orders, rng, start_date, end_date):
    # A minority of customers place most orders; a minority of products dominate
    # order_items. That's the shape production has — a uniform generator hides
    # the bugs skew causes (hot partitions, bad cardinality estimates, cache stampedes).
    customer_weights = build_skew_weights(len(customer_ids), rng, alpha=1.3)
    product_weights = build_skew_weights(len(product_ids), rng, alpha=1.1)
    span = (end_date - start_date).days

    order_rows, item_rows = [], []
    order_id = item_id = 1
    for _ in range(n_orders):
        cust = weighted_sample(customer_ids, customer_weights, rng)
        order_date = start_date + datetime.timedelta(days=rng.randint(0, span))
        order_rows.append((order_id, cust, order_date.isoformat(), weighted_choice(STATUSES, rng)))

        n_items = max(1, round(rng.gauss(mu=2.3, sigma=1.2)))
        for _ in range(n_items):
            prod = weighted_sample(product_ids, product_weights, rng)
            qty = max(1, round(rng.gauss(mu=1.5, sigma=0.8)))
            item_rows.append((item_id, order_id, prod, qty))
            item_id += 1
        order_id += 1

    conn.executemany("INSERT INTO orders VALUES (?,?,?,?)", order_rows)
    # Denormalize price at insert time — production order_items usually snapshot
    # price-at-purchase rather than joining live to products, and tests that assume
    # a live join will get the wrong answer against real schemas.
    price_by_product = dict(conn.execute("SELECT product_id, price_cents FROM products").fetchall())
    full_items = [(iid, oid, pid, qty, price_by_product[pid]) for iid, oid, pid, qty in item_rows]
    conn.executemany("INSERT INTO order_items VALUES (?,?,?,?,?)", full_items)

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--customers", type=int, default=5000)
    ap.add_argument("--products", type=int, default=500)
    ap.add_argument("--orders", type=int, default=20000)
    ap.add_argument("--seed", type=int, default=42)
    ap.add_argument("--db", default="synthetic_sales.db")
    args = ap.parse_args()

    rng = random.Random(args.seed)  # one seeded RNG threaded through every call -> reproducible
    start_date, end_date = datetime.date(2023, 1, 1), datetime.date(2026, 7, 1)

    conn = sqlite3.connect(args.db)
    create_schema(conn)
    customer_ids = gen_customers(conn, args.customers, rng, start_date, end_date)
    product_ids = gen_products(conn, args.products, rng)
    gen_orders_and_items(conn, customer_ids, product_ids, args.orders, rng, start_date, end_date)
    conn.commit()
    conn.close()
    print(f"wrote {args.customers} customers, {args.products} products, {args.orders} orders -> {args.db}")

if __name__ == "__main__":
    main()
```

`validate_synth.py`:

```python
"""
validate_synth.py — checks referential integrity, constraints, and shape fidelity.
Usage: python validate_synth.py --db synthetic_sales.db
"""
import argparse
import sqlite3
import sys

def check_referential_integrity(conn):
    problems = []
    orphan_orders = conn.execute("""
        SELECT COUNT(*) FROM orders o
        LEFT JOIN customers c ON o.customer_id = c.customer_id
        WHERE c.customer_id IS NULL
    """).fetchone()[0]
    if orphan_orders:
        problems.append(f"{orphan_orders} orders reference a missing customer")

    orphan_items = conn.execute("""
        SELECT COUNT(*) FROM order_items oi
        LEFT JOIN orders o ON oi.order_id = o.order_id
        LEFT JOIN products p ON oi.product_id = p.product_id
        WHERE o.order_id IS NULL OR p.product_id IS NULL
    """).fetchone()[0]
    if orphan_items:
        problems.append(f"{orphan_items} order_items reference a missing order or product")
    return problems

def check_distribution_shape(conn):
    problems = []
    rows = conn.execute(
        "SELECT customer_id, COUNT(*) AS n FROM orders GROUP BY customer_id ORDER BY n DESC"
    ).fetchall()
    total_orders = sum(n for _, n in rows)
    top_5pct = max(1, len(rows) // 20)
    top_share = sum(n for _, n in rows[:top_5pct]) / total_orders
    if top_share < 0.15:
        problems.append(
            f"top 5% of customers account for only {top_share:.1%} of orders "
            f"(expected >15% — distribution looks uniform, not power-law)"
        )

    item_counts = [n for _, n in conn.execute(
        "SELECT product_id, COUNT(*) FROM order_items GROUP BY product_id"
    ).fetchall()]
    if item_counts and (max(item_counts) - min(item_counts)) < 3:
        problems.append("product popularity is nearly uniform — no hot products, skew not reproduced")
    return problems

def check_constraints(conn):
    problems = []
    bad_qty = conn.execute("SELECT COUNT(*) FROM order_items WHERE quantity <= 0").fetchone()[0]
    if bad_qty:
        problems.append(f"{bad_qty} order_items with non-positive quantity")
    bad_price = conn.execute("SELECT COUNT(*) FROM products WHERE price_cents <= 0").fetchone()[0]
    if bad_price:
        problems.append(f"{bad_price} products with non-positive price")
    return problems

def main():
    ap = argparse.ArgumentParser()
    ap.add_argument("--db", default="synthetic_sales.db")
    args = ap.parse_args()
    conn = sqlite3.connect(args.db)

    problems = check_referential_integrity(conn) + check_distribution_shape(conn) + check_constraints(conn)
    if problems:
        print("FAILED validation:")
        for p in problems:
            print(f"  - {p}")
        sys.exit(1)
    print("OK: referential integrity, distribution shape, and constraints all check out")

if __name__ == "__main__":
    main()
```

Run it at three scales — `--customers 100 --products 20 --orders 400` locally, `--customers 50000 --products 2000 --orders 500000` in a perf environment — with the same `--seed`, and confirm the validator passes at every scale. That's the artifact: not a one-time data dump, but a reproducible, checked, scale-adjustable generator.

## Pitfalls

- **The uniform-distribution trap.** Every customer gets exactly the same number of orders, every product the same number of sales. The data is internally consistent and completely useless for finding hot-key, hot-partition, or bad-index-selectivity bugs, because production never looks like this.
- **The row-by-row death march.** Generating 1M rows with a Python loop issuing one `INSERT` per row over a live connection. It'll "work," and it'll take an hour. Batch it, or use a bulk-load path.
- **FK-integrity-as-afterthought.** Generating orders and order_items independently with random integer FKs and hoping they line up, or "fixing" orphans with a cleanup pass after the fact. At scale this either violates constraints outright or, if constraints aren't enforced, silently corrupts the dataset in a way your validator has to be smart enough to catch — build integrity in at generation time instead.
- **Unseeded generation.** A bug that only reproduces on one particular random draw is not a bug you can hand to a teammate. Always seed, always thread the same `Random` instance through every call — don't let library code fall back to a global unseeded RNG.
- **Ignoring real constraints.** CHECK constraints, enum-valued columns, string length limits, NOT NULL — a generator that doesn't respect the same constraints the real schema enforces will fail on insert (best case) or produce rows the application layer would never have allowed (worst case, and much harder to debug later).
- **Single-scale testing.** Validating only at N=1,000 misses bugs that appear only past a threshold — offset-pagination performance cliffs past a few hundred thousand rows, integer overflow on a sequence, a query plan flip once the planner's statistics say a table scan beats an index scan. Run the generator (and its validator) at more than one order of magnitude.
- **Clock-flat timestamps.** Every row dated "today" defeats any test of retention policies, time-partitioned tables, or "orders in the last 30 days" queries. Spread dates across a realistic range, and skew them toward "recent" the way real activity usually is.
- **Copy-pasting rows in a spreadsheet to "get to scale."** This is L02's factory pattern pushed past where it scales. Past a few hundred rows, hand-authored data is more expensive to maintain and less faithful to production shape than a generator — that's the signal to promote to this lesson's approach.
- **Regenerating with a new seed "because the old data looked weird."** If a specific seed reproduced a real bug, changing the seed to make the symptom go away is losing a repro case, not fixing anything — keep the seed, understand the shape, then decide if the generator or the code under test is wrong.

## Terms used

- **Synthetic data generator** — code that produces rows on demand, parameterized by scale and seed, rather than a static checked-in dataset.
- **Distribution/shape fidelity** — how closely a generated field's statistical distribution (categorical proportions, numeric spread) matches the real-world distribution it stands in for.
- **Referential integrity at scale** — guaranteeing every foreign key resolves to a real, already-generated parent row, by construction rather than by post-hoc cleanup.
- **Data skew** — a non-uniform distribution where a minority of keys/rows carry a majority of volume or weight (hot customers, hot products, hot partitions).
- **Power-law / Zipfian / Pareto distribution** — a distribution shape where a small fraction of items account for a large fraction of total mass; the standard model for "popularity."
- **Topological generation order** — generating parent tables before the child tables that reference them, derived from the FK dependency graph.
- **ID pool** — the set of already-committed primary keys for a table, kept in memory so child rows can sample valid foreign keys.
- **Batch insert / bulk load** — inserting many rows per round trip (`executemany`, multi-row `INSERT`, `COPY`) instead of one `INSERT` per row.
- **Cardinality** — the number of distinct values in a column; skewed cardinality (a few values, heavily repeated) changes how a query planner chooses indexes.
- **Hot key / hot partition** — a single key or shard that receives disproportionate traffic, the operational symptom of skew.

## Going deeper

- **Faker / Mimesis** generate plausible-looking individual field values (names, addresses, lorem text) but don't natively handle cross-row distribution shape or FK integrity — they're a good source of realistic strings to plug into the generator above, not a replacement for it.
- **SDV (Synthetic Data Vault)** and similar tools learn a statistical model from a real dataset and sample new rows from it — useful when "realistic shape" needs to be *derived* from production data rather than hand-specified, at the cost of needing access to (and being careful about) real data as a training input (segue directly into L07's anonymization/re-identification concerns).
- **TPC-H's `dbgen`** and `pgbench`'s built-in generators are the industry-standard reference for benchmark-scale relational data generation — worth reading if you want to see how a mature, decades-old tool handles the same dependency-order and skew problems at much larger scale.
- **Query planner behavior under skew** is a `database-internals` (../database-internals/_index.md) topic in its own right: `EXPLAIN` output on uniformly-distributed synthetic data can recommend a different plan than the same query against skewed production data, which is exactly why shape fidelity — not just row count — is the point of this lesson.
- **Where this runs**: full-scale generation is usually a staging/perf-environment job, not a per-PR CI step — see `testing-in-ci` (../testing-in-ci/_index.md) for tiering strategy and `environments` (../environments/_index.md) for how synthetic-at-scale fits alongside smaller CI fixtures and dev-scale seeds.
- **Document the distribution assumptions.** The `alpha` values and category weights above are guesses calibrated to "reads as realistic" — in a real system you'd derive them from actual production analytics and write down *why* (e.g., "top-5% customer share observed at 22% in Q2 dashboard") as a short ADR (`design-docs-adrs`, ../design-docs-adrs/_index.md) so the next person doesn't have to reverse-engineer your constants.
- Once this generator is useful to more than one team, the questions become who owns it, how it's kept in sync with schema migrations, and how it's exposed as self-service tooling — that's L10's territory, not this one.

**Next:** [L07 — PII-Safe Synthetic Data](./L07-pii-safe-synthetic-data.md) takes this same generator and asks what changes when the realistic shape has to come from real customer data without exposing it. **Related:** [L01](./L01-test-data-as-a-controlled-variable.md), [L02](./L02-factories-builders-shared-toolkit.md), [L05](./L05-seeding-known-good-baselines.md), [L09](./L09-test-data-across-environments.md), [L10](./L10-test-data-as-organizational-platform.md).
