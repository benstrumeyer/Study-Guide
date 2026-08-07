# L04: Persistence I — Relational Data, SQL, and Transactions

You can build handlers (L02) and shape them into a disciplined API contract (L03). But a contract that doesn't remember anything is a fancy calculator. Every `POST /orders` from L03 has to end up somewhere that still has the order tomorrow, that won't let two writers silently lose each other's work, and that won't let an order exist with no customer. That somewhere is almost always a relational database, and this level is about earning the right to say you can use one properly: designing a schema that makes bad states impossible, writing SQL that scales, and reasoning about correctness under concurrency instead of hoping.

This is where "I can build a CRUD app" becomes "I can be trusted with other people's data." It's also the level most self-taught engineers under-invest in, because SQL looks simple — four verbs and a WHERE clause — and the real difficulty (indexes, isolation levels, N+1s, migrations) only shows up under real traffic and concurrent writers. This ladder gives you working command of relational persistence; the dedicated relational-databases material in this workspace goes deeper into engine internals, but nothing here is skipped or hand-waved.

## The relational model: tables, rows, columns, keys

The relational model represents data as tables: each table is a collection of rows, each row a fixed set of typed columns. A `users` table has one row per user, with columns like `id`, `email`, `created_at`. Row position is meaningless — there is no "first" user, only rows you filter and sort on demand. This differs from how most programmers instinctively think about data (an object graph in memory), and the gap between "objects with references" and "tables with keys" is the beginning of most schema-design mistakes. An `Order` object in code might hold an array of `LineItem` objects directly; in the relational model, no row contains another row. Relationships are expressed through **keys**.

```mermaid
erDiagram
    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--|{ LINE_ITEMS : contains
    CUSTOMERS {
        int id PK
        string email UK
        timestamp created_at
    }
    ORDERS {
        int id PK
        int customer_id FK
        int total_cents
        string status
    }
    LINE_ITEMS {
        int id PK
        int order_id FK
        int quantity
        int unit_price_cents
    }
```

**Rows never contain other rows — every relationship is a foreign key pointing back at a primary key.**

A **primary key** uniquely identifies a row within its table — the value everything else points back to. Most schemas use a surrogate key: an auto-incrementing integer or a UUID with no business meaning. Resist making something "natural" like an email address or order number the primary key — those change, get corrected, or get reused in ways an identity column never should. Keep the primary key meaningless and stable; put meaningful, mutable data in ordinary columns.

A **foreign key** is a column whose value must match a primary key in another table. If `orders.customer_id` references `customers.id`, the database itself refuses to insert an order for a nonexistent customer, and by default refuses to delete a customer who still has orders (or, with `ON DELETE CASCADE`, deletes the orders too — a decision to make deliberately, not by accident). This is where the relational model earns its keep versus a document store: the relationship is enforced by the engine, not by application code that might forget to check.

Column **types** matter more than people credit. Use a real date/timestamp type for dates, not a string — sorting, range queries, and time-zone handling all break silently on string dates. Use a decimal/numeric type for money, never floating point, which cannot represent most base-10 fractions exactly — you will eventually lose or gain a cent in a report nobody can explain. Use an enum or check constraint for a small closed set of values (`status IN ('pending','paid','shipped')`) rather than free text, so a typo can't silently create an unhandled status. The database's type system is validation that runs whether or not your application remembers to check.

> **Common misconception:** "Rows come back in insertion order." Without an `ORDER BY`, the database promises *no* order at all — results that happen to look sorted today can reorder after a vacuum, an index change, or a plan change. If order matters, say so explicitly.

## Constraints: making illegal states unrepresentable

This is the single most underused idea at this level: **push your invariants into the schema**. Every rule you can state about your data — "an email must be unique," "a price cannot be negative," "an order must belong to a real customer" — can usually be expressed as a constraint, and every one you express that way is a rule no code path can ever violate, no matter what bug ships next month.

The four workhorse constraints:

- **NOT NULL** — the column must always have a value. Apply aggressively. A nullable column your business logic actually requires (e.g., `orders.customer_id`) is a landmine: some code path eventually forgets to set it, and you discover the orphaned order three months later when a report crashes.
- **UNIQUE** — no two rows share the same value in a column or set of columns. `users.email UNIQUE` is the classic; composite uniqueness matters too — `UNIQUE(tenant_id, slug)` says a slug is unique *within* a tenant, not globally, a very common requirement.
- **CHECK** — an arbitrary boolean expression every row must satisfy, e.g. `CHECK (price >= 0)` or `CHECK (start_date < end_date)`. The constraint people forget exists and then reinvent badly in application code, one missed code path from being violated.
- **FOREIGN KEY** — referential integrity enforced by the engine, as above.

The mental shift: instead of asking "how do I validate this in my API layer," ask "which of these are invariants of the data itself, and can the database enforce them permanently?" Application-layer validation (L03) is still necessary — nice error messages, no wasted round trip — but it is advisory. It can be skipped by a bug, a script, another service, an engineer working directly against the database in an incident. A constraint cannot be skipped. Both layers should exist; the constraint is the one that actually holds the line.

## Normalization and its deliberate reversal

**Normalization** structures tables so each fact is stored in exactly one place. The formal levels reduce to practical ideas: 1NF says each column holds a single atomic value (no comma-separated lists in one text field — that becomes its own table). 2NF and 3NF say every non-key column depends on the *whole* primary key and *nothing but* the key — you don't repeat a customer's shipping address on every order row; you store it once and reference it by foreign key.

Why it matters: if a fact lives in two places and only one gets updated, you have a contradiction with no way to know which value is true. Imagine `customer_email` duplicated onto every `orders` row, and the customer changes their email. Update every historical order row, and you've rewritten history (maybe wrongly — perhaps the order *should* show the email at time of purchase). Don't, and reports now show two different emails for the same customer depending on which table they read. Normalization forces that decision to happen on purpose instead of by accident.

**Denormalization** is the deliberate, eyes-open reversal — accepting some redundancy because a query path needs to be fast and a join is too expensive on every read. A cached `order_count` on `customers` so a dashboard doesn't `COUNT(*)` orders per page load is denormalization. The rule separating a professional choice from a beginner mistake: denormalize only when you've identified the specific slow read path *and* you have a deliberate plan for keeping the redundant copy consistent (a trigger, an application-level update in the same transaction, a scheduled recompute). Denormalizing because normalizing seemed inconvenient is how systems end up with silently contradictory data. L05 revisits this tension at larger scale, once caches and NoSQL stores are in the picture.

## SQL: the language, fluently

You need actual fluency, not recognition. The four data-manipulation verbs:

- `SELECT` reads rows. `SELECT id, email FROM users WHERE created_at > '2026-01-01' ORDER BY created_at DESC LIMIT 20;` — name only the columns you need (not `SELECT *`, which breaks silently when the schema changes and wastes bandwidth), filter with `WHERE`, and order and limit explicitly rather than assuming an order the database never promised.
- `INSERT` adds rows. `INSERT INTO orders (customer_id, total_cents) VALUES (42, 1999);` Most engines accept multiple rows per statement, far faster than looping one-row inserts from application code — this reappears below as a fix for N+1.
- `UPDATE` modifies rows — always with a `WHERE` unless you genuinely mean every row. The most common catastrophic SQL mistake in production is an `UPDATE` or `DELETE` with a missing or wrong `WHERE`, which is why experienced engineers reflexively run the equivalent `SELECT` first to see exactly which rows will be hit.
- `DELETE` removes rows, same caveat.

**Joins** recombine normalized data at read time. An **inner join** returns only rows with a match in both tables — `SELECT orders.*, customers.name FROM orders JOIN customers ON orders.customer_id = customers.id` gives orders with a real matching customer, silently dropping any orphaned rows. A **left join** keeps every row from the left table even without a match, filling the right side with nulls — essential for "all customers, plus their orders if any," including customers with zero orders. A **right join** is the mirror image and rarely used, since swapping table order rewrites it as a left join; most teams standardize on left joins for readability. The mental model worth internalizing: a join is not magic, it's "build a wider row by matching keys, then apply the rest of the query" — reasoning about joins as filters-plus-matches makes multi-table queries much easier to write correctly.

**Aggregation** and `GROUP BY` collapse many rows into one summary row per group: `SELECT customer_id, COUNT(*), SUM(total_cents) FROM orders GROUP BY customer_id;` — one row per customer with order count and total spend. The rule that trips people up: every column in the `SELECT` list must either appear in `GROUP BY` or be wrapped in an aggregate (`COUNT`, `SUM`, `AVG`, `MAX`, `MIN`) — once rows are collapsed, the database can't show an ungrouped column's individual value, because which matching row's value would it show? `HAVING` filters *after* aggregation (`HAVING COUNT(*) > 5`); `WHERE` filters *before* it — using `WHERE` where you meant `HAVING` yields a confusing error about aggregates not being allowed there.

**Subqueries** nest a query inside another — a scalar (`WHERE total_cents > (SELECT AVG(total_cents) FROM orders)`), a set for `IN`, or a derived table to join against. Beware the correlated subquery (one referencing the outer row): it runs once per outer row and can be a hidden performance trap equivalent to N+1 if the planner doesn't rewrite it into a join — which is exactly why the next section matters.

## Indexes and reading a query plan

Without an index, finding a row by a column's value means scanning every row — a **full table scan**. Fine on 200 rows, catastrophic on 200 million. An **index** is an auxiliary structure — almost always a **B-tree** — maintained alongside the table, storing values from one or more columns in sorted order with a pointer back to the row, turning a lookup into a fast tree traversal.

The tradeoff, stated precisely: an index speeds up reads that filter or sort on the indexed column(s), but costs storage and write speed, because every `INSERT`, `UPDATE`, or `DELETE` touching that column also updates the index. So you don't index everything — you index what you actually query by: foreign keys almost always (you join on them constantly), columns in frequent `WHERE` clauses, columns you sort by.

> **Common misconception:** "Indexes make the database faster." Indexes make *specific reads* faster and *every write to that column* slower. An index nothing queries is pure overhead.

A **composite index** covers multiple columns, e.g. `(tenant_id, created_at)`, and its power is order-dependent: it efficiently serves queries filtering on `tenant_id` alone, or `tenant_id` AND `created_at` together, but *not* `created_at` alone, because the index is sorted first by `tenant_id`. Getting column order right — most selective or most commonly filtered-alone column first, as a starting heuristic, refined by your actual query patterns — is a real design skill. A **covering index** goes further: it includes every column a query needs, so the database answers entirely from the index without touching the table row — a meaningful speedup on hot read paths.

None of this is guesswork, because the database shows you what it's doing: `EXPLAIN` (or `EXPLAIN ANALYZE` for real execution numbers, not just estimates) prints the **query plan** — the operations the engine will use. Learn to read its shape: "sequential scan"/"table scan" on a large table is a red flag; "index scan" or "index-only scan" using the index you expect is what you want. The working loop: write the query, `EXPLAIN` it before shipping if it touches a table with meaningful row counts, notice the sequential scan, add the index matching your `WHERE`/`JOIN`/`ORDER BY` columns, `EXPLAIN` again, confirm the plan changed and estimated cost dropped. That loop — suspect, measure, fix, remeasure — is the actual skill; memorizing index syntax without ever reading a plan is memorizing traffic laws without ever driving.

## The N+1 query problem

The single most common performance bug in backend code against a relational database, born directly of the object/table mismatch. You fetch a list of orders — one query. Then, for each order, you fetch its customer — one query per order. A page of 50 orders issues 51 queries where one or two would do, usually invisibly, buried in an ORM's lazy loading, where `order.customer.name` in a loop looks like harmless attribute access but fires a fresh round trip every time.

```mermaid
sequenceDiagram
    participant App
    participant DB
    Note over App,DB: N+1 (bad) — queries grow with result size
    App->>DB: SELECT * FROM orders LIMIT 50
    DB-->>App: 50 orders
    loop 50 times
        App->>DB: SELECT * FROM customers WHERE id = ?
        DB-->>App: 1 customer
    end
    Note over App,DB: Fixed — constant query count
    App->>DB: SELECT o.*, c.name FROM orders o JOIN customers c ON ... LIMIT 50
    DB-->>App: 50 joined rows
```

**If an endpoint's query count grows with the size of the result set, it's an N+1 — fix it with a join or one batched IN query.**

The fix has two closely related shapes. **Eager loading via a join**: fetch orders and customers together in one query, letting the database do the matching it's good at. **Batching**: fetch the orders, collect the distinct `customer_id`s, issue a single `WHERE customer_id IN (...)` for all of them, and stitch results together in application code — useful when a join would produce an awkward shape (e.g., several different one-to-many associations for the same parent rows, where joining all at once multiplies row counts confusingly).

You *find* an N+1 rarely by reading code — you watch query logs or a profiler during a request and see the same query shape repeat with only the parameter changing, an unmistakable signature. You *prevent* it by treating "how many queries does this endpoint issue, and does that number grow with the result set?" as a question asked on every list endpoint, not an afterthought debugged in production. An endpoint whose query count scales with row count is a latent outage waiting for enough data.

## Transactions and ACID

A **transaction** groups database operations into one all-or-nothing unit. The classic example is a funds transfer: subtract 100 from account A, add 100 to account B. If the process crashes between the writes, you've destroyed money. Wrap both in a transaction (`BEGIN; UPDATE ...; UPDATE ...; COMMIT;`) and the database guarantees both writes take effect or neither does.

**ACID** names the four guarantees:

- **Atomicity** — all-or-nothing. No partial transaction is ever visible or persisted.
- **Consistency** — declared constraints (NOT NULL, UNIQUE, foreign keys, CHECK) hold before the transaction starts and after it commits. A violating transaction is rejected, not partially applied.
- **Isolation** — concurrent transactions don't see each other's uncommitted work, to a degree set by the isolation level (next section).
- **Durability** — once the database says committed, the data survives a crash, power loss, or restart.

The engineering skill isn't reciting four letters — it's drawing **transaction boundaries** correctly: exactly which operations must succeed or fail together. Too narrow, and a crash between two related writes leaves inconsistent data (the transfer without its wrapping transaction). Too wide — wrapping a slow external API call or a whole multi-step user workflow in one open transaction — and you hold locks and a pooled connection far longer than necessary, which leads directly into pool exhaustion below. The right boundary is exactly the set of writes that must be atomic, held open as briefly as possible, with anything slow (an email send, an external API call) done outside the transaction, often deferred to the background work you'll build in L07.

## Isolation levels and the anomalies they permit

Isolation is a dial, not a switch, because perfect isolation — every transaction behaving as if it ran alone — requires serializing concurrent work, killing throughput. SQL defines a spectrum of **isolation levels**, each permitting fewer **anomalies**:

| Level | Dirty read | Non-repeatable read | Phantom read | Notes |
|---|---|---|---|---|
| Read uncommitted | possible | possible | possible | Rarely used |
| Read committed | prevented | possible | possible | Default in PostgreSQL and Oracle |
| Repeatable read | prevented | prevented | possible | Rows you read stay stable; the *set* may not |
| Serializable | prevented | prevented | prevented | Equivalent to some serial order; may force retries |

- A **dirty read**: you read another transaction's uncommitted write, it rolls back, and you've acted on data that never existed.
- A **non-repeatable read**: you read the same row twice in one transaction and another transaction's commit in between changes the value.
- A **phantom read**: you run a range query twice and a newly committed row matching your criteria appears the second time — the rows you already read are stable, but the *set* isn't.

A related anomaly worth naming on its own, because it's the one you'll actually hit in ordinary CRUD work, is the **lost update**: two transactions both read a stock count of 10, each independently decrements to 9, and both write 9 — one decrement silently lost when the true answer is 8. This isn't fixed by picking a fancier isolation level alone; it's fixed by controlling *how* the write happens.

> **Common misconception:** "Wrapping my read-modify-write in a transaction prevents lost updates." At read-committed (the common default), two transactions can both read the old value and both commit their writes — the transaction gives you atomicity, not protection from interleaved readers. You need locking (next section) or an atomic in-place update (`SET stock = stock - 1`).

The staff-engineer skill is not memorizing the anomaly table — it's asking, for each read-then-write, "what could another concurrent transaction do between my read and my write that would make my write wrong?" and picking the specific defense, rather than cranking everything to serializable and eating the throughput cost everywhere.

## Optimistic vs. pessimistic locking

These are the two practical tools for the read-then-write problem, and they are opposite bets about how often conflicts actually happen.

**Pessimistic locking** bets conflicts are common: lock the row when you read it (`SELECT ... FOR UPDATE`), and any other transaction touching that row waits until you commit or roll back. Straightforward to reason about and safe under high contention, but it reduces concurrency (others queue behind the lock) and introduces **deadlock** risk — two transactions each holding a lock the other needs, which the database resolves by forcibly aborting one (your code must catch that and retry).

**Optimistic locking** bets conflicts are rare: lock nothing up front. Add a `version` column (or use `updated_at`), read it along with the data, and condition the write on it being unchanged: `UPDATE products SET stock = 9, version = 6 WHERE id = 42 AND version = 5`. If another transaction got there first, the version no longer matches, zero rows are affected, and your code detects that and retries the whole read-modify-write (or surfaces a conflict to the user). Nothing blocks anyone in the common case, at the cost of writing the retry logic yourself.

Choosing is a judgment call about the actual access pattern: a flash-sale inventory row hammered by thousands of concurrent buyers is high contention and probably wants pessimistic locking (or a redesigned data model that avoids the hot row entirely); a user editing their own profile is a textbook case for optimistic locking.

## Connection pooling and pool exhaustion

Opening a database connection is not free — TCP handshake, authentication, server-side setup — milliseconds you don't want to pay per request. So applications maintain a **connection pool**: a fixed number of already-open connections that requests borrow, use, and return.

The pool is finite by design, and that finiteness ties this level back to L02's concurrency model. If handlers hold connections longer than necessary — most commonly by keeping a transaction open across a slow, unrelated operation like an external API call — then under load every connection gets checked out and held, and the next request queues waiting for one until it times out. From outside, your *entire service* appears down, even though the CPU is idle and the database is healthy — the bottleneck is a pool of, say, 20 connections all parked waiting on something unrelated to the database. "Keep transactions short, and never hold one open across a network call" isn't a style preference; it's a direct defense against a specific, very common outage. Sizing the pool is a real decision too — too small and you queue under normal load; too large and you overwhelm the database server, which has its own connection limits and per-connection memory overhead — and it compounds across application instances, since each holds its own pool against the same database.

## Safe schema migrations

Your schema will change — new columns, renames, table splits — and doing that against a live production system without downtime requires a specific discipline: **expand/contract**. A rolling deploy means old and new application code run simultaneously for a while; a one-step schema change forces them to disagree about the schema during that window. So you split the change into stages that are each individually backward-compatible.

```mermaid
flowchart TD
    A[Expand: add total_cents alongside total] --> B[Backfill total_cents from existing data]
    B --> C[Deploy code that writes BOTH columns,<br/>reads total_cents]
    C --> D{All instances on new code?}
    D -->|yes| E[Stop writing old column]
    E --> F[Contract: drop total in a later,<br/>separate migration]
```

**Every step must be survivable by both old and new code running at the same instant — the danger is collapsing the change into one step.**

Concretely: to rename `orders.total` to `orders.total_cents` and change dollars to integer cents, you do not `ALTER TABLE ... RENAME COLUMN` and ship new code at the same moment — mid-deploy, old instances expect `total` in dollars while new ones expect `total_cents` in cents, and one version breaks. Instead: **expand** — add `total_cents` alongside the old column, backfill it, and deploy code that writes to *both* (so either version reading either column sees correct data). Once every instance runs the new code and reads only `total_cents`, stop writing `total`, and in a later, separate migration, **contract** — drop the unused column. The same pattern applies to changing nullability, splitting a table, or retargeting a foreign key: never ship a single migration that old and new code can't both survive simultaneously.

## Prove it

The Handle for this level: design a normalized schema — at least three related tables with real primary keys, foreign keys, and constraints that make illegal states unrepresentable — for the domain you specified as a REST contract in L03, load it with sample data, and demonstrate four things. First, write one query that joins multiple tables and aggregates with `GROUP BY` — something a single flat table couldn't answer cleanly. Second, deliberately build an N+1 pattern (fetch a list, loop and fetch a related row per item), observe the query count, then fix it with a join or batched `IN` query and show the count collapse. Third, run `EXPLAIN` on a query against a meaningfully sized table, note the sequential scan, add the index matching your filter or join columns, run `EXPLAIN` again, and show the plan change to an index scan with lower estimated cost. Fourth, write one transaction that must be atomic — a transfer between two rows is canonical — and write up which isolation level you chose and which specific anomaly (dirty read, non-repeatable read, phantom, lost update) you're guarding against, in terms of what could go wrong at a lower level.

Completing this Handle demonstrates you can be trusted with the data layer of a real production service: schemas that refuse to hold garbage, the most common relational performance bug diagnosed and fixed from first principles, query plans read instead of indexes guessed at, and concurrent writes reasoned about with the vocabulary — isolation level, anomaly, lock strategy — that lets you defend a design decision in review instead of hand-waving "I added a transaction." That's the foundation L05 builds on, when you learn the relational store is not always the right tool — a choice you can only exercise responsibly once you deeply understand what you're moving away from.

## Check yourself

1. Why should a primary key be a meaningless surrogate rather than a natural value like an email address?
2. Your `(tenant_id, created_at)` composite index exists — which of these queries can use it efficiently: filter on `tenant_id`, filter on `created_at`, filter on both?
3. Two transactions both read stock = 10 and both write stock = 9. Name the anomaly and give two distinct fixes.
4. An endpoint returning 50 orders issues 51 queries. What is this called, how would you detect it in production, and what are the two fix shapes?
5. Why can't you rename a column and deploy the code that uses the new name in one step on a rolling deploy?

<details><summary>Answers</summary>

1. Natural values change, get corrected, or get reused; everything else in the schema points at the primary key, so it must stay meaningless and stable while the mutable business data lives in ordinary columns.
2. `tenant_id` alone: yes. Both together: yes. `created_at` alone: no — the index is sorted by `tenant_id` first, so there's no usable ordering on `created_at` by itself.
3. Lost update. Fixes: pessimistic locking (`SELECT ... FOR UPDATE`), optimistic locking (version column checked in the UPDATE's WHERE), or an atomic in-place update (`SET stock = stock - 1`). Any two count.
4. N+1. Detect via query logs or a profiler showing the same query shape repeating with only the parameter changing. Fixes: eager-load with a join, or batch with one `WHERE id IN (...)` query and stitch in application code.
5. A rolling deploy runs old and new code simultaneously; old instances still expect the old column while new expect the new one, so one version breaks mid-deploy. Use expand/contract: add the new column, backfill, dual-write, then drop the old column in a later migration.

</details>

## TL;DR

- Relationships are keys, not nesting: surrogate primary keys, foreign keys enforced by the engine, real column types (timestamps for dates, decimals for money).
- Push invariants into the schema with NOT NULL, UNIQUE, CHECK, and FOREIGN KEY — constraints can't be skipped by a buggy code path; app validation is advisory.
- Normalize so each fact lives in one place; denormalize only for a measured slow read path *with* a plan to keep the copy consistent.
- Joins are match-and-widen, not magic; every SELECT column is grouped or aggregated under GROUP BY; WHERE filters before aggregation, HAVING after.
- Indexes (B-trees) trade write speed and storage for fast reads; composite index order matters; verify with `EXPLAIN` — suspect, measure, fix, remeasure.
- N+1 = query count grows with result size; fix with a join or a batched `IN`; ask "how many queries?" on every list endpoint.
- Transactions give ACID; the skill is the boundary — exactly the writes that must be atomic, held briefly, never spanning a slow external call.
- Isolation is a dial (read committed is the common default); know dirty, non-repeatable, phantom reads — and the lost update, fixed by locking, not by level alone.
- Pessimistic locking (`FOR UPDATE`) for high contention; optimistic (version column + retry) for rare conflicts.
- Pools are finite: long transactions exhaust them and take the whole service down; migrate schemas with expand → backfill → dual-write → contract.
