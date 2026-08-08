# Rung 2 — Reading EXPLAIN Without Fear

> **EXPLAIN is the X-ray**: stop poking the patient and start looking inside — the plan tells you exactly what the database decided to do, before you guess.

**Tier:** Beginner  ·  **Lesson handle:** An annotated plan for your baseline query — each node labeled in one plain-English phrase, the single most expensive operation circled, and a note on whether it is an unexpected full table scan.

---

## Intuition

Imagine you hand a recipe to a chef and ask "how long will this take?" The chef reads it and says: "First I'll dice the onions, then brown the meat, then simmer everything for forty minutes — call it an hour total." That estimate is fast and free. It is based on experience, not a clock.

Now imagine you actually cook the dish and time every step with a stopwatch. The dicing took four minutes, not the estimated two. The simmer ran forty-five, not forty. The total was closer to seventy minutes. The recipe did not change. The steps did not change. Only the numbers became real.

`EXPLAIN` is the chef's estimate: fast, free, and based on the planner's internal model of your data. `EXPLAIN ANALYZE` is the stopwatch: it actually cooks the dish, measures every step, and reports what really happened. Both are useful. They answer different questions.

One more layer of intuition before we dive into mechanics: a query plan is a recipe read from the bottom up. The first things to happen are at the leaves — the raw ingredients — and results flow upward through each step until a final result arrives at the top. When you read a plan, your eye wants to start at the top because that is how you read English. Resist that instinct. Find the deepest nodes first. That is where the work begins.

---

## What's actually happening

### The plan is a tree, not a list

When you submit a SQL query, the database does not execute the SQL text directly. It compiles the text into a **query plan**: a tree of discrete operations called **plan nodes**. Each node takes zero, one, or two inputs from its children, does something — scan a table, filter rows, sort, join — and produces a stream of rows for its parent to consume. The root node is whatever operation delivers the final result set to your application.

Think of the tree as an upside-down river system. Tributaries (leaf nodes) gather water from the source (disk pages). They flow into larger rivers (join nodes, aggregate nodes). Everything eventually pours into the sea (the result). Water flows upward in this diagram. Data follows the same path.

### Reading the tree: leaves first

When you run a plain `EXPLAIN` in PostgreSQL the output looks something like this:

```
Sort  (cost=2412.33..2437.33 rows=10000 width=64)
  ->  Hash Join  (cost=183.00..1637.00 rows=10000 width=64)
        Hash Cond: (orders.customer_id = customers.id)
        ->  Seq Scan on orders  (cost=0.00..1234.00 rows=60000 width=32)
        ->  Hash  (cost=108.00..108.00 rows=6000 width=32)
              ->  Seq Scan on customers  (cost=0.00..108.00 rows=6000 width=16)
```

The indentation tells you the tree. Each `->` marks a child node. The deepest indented lines — `Seq Scan on orders` and `Seq Scan on customers` — are the leaves. They run first. Their output flows up into `Hash`, then into `Hash Join`, then into `Sort`.

```mermaid
flowchart TD
    SeqOrders["Seq Scan on orders<br/>(rows=60000)"] --> HashJoin["Hash Join<br/>(orders.customer_id = customers.id)"]
    SeqCustomers["Seq Scan on customers<br/>(rows=6000)"] --> Hash["Hash"]
    Hash --> HashJoin
    HashJoin --> SortNode["Sort<br/>(rows=10000)"]
```
*Rows flow from the leaf scans upward through the join and into the sort — read the plan bottom-to-top, not top-to-bottom.*

When you see this output, your eye should start at the bottom and work upward.

### The common node types in plain English

You will encounter the same handful of node types again and again. Here they are in plain terms.

**Sequential scan** (also called a full table scan in some engines). The database reads every single page of the table from start to finish, inspecting each row to see if it matches the predicate. It is the equivalent of reading an entire phone book looking for every person named "Kim." It always works. It is rarely what you want on a large table when only a few rows match.

**Index scan**. The database consults the index — a sorted side-structure — to jump directly to the rows that match. Instead of reading the whole phone book, you flip to the K section and scan a small slice. For highly selective predicates (few matching rows), an index scan is dramatically cheaper than a sequential scan. The trade-off is that each matching entry in the index requires a separate fetch of the actual table row, which involves random I/O.

**Index-only scan**. Like an index scan, but the query only needs columns that are already stored in the index itself. The database never visits the table at all. This is the best-case scenario for read-heavy queries on large tables.

**Hash join**. The database picks the smaller of two inputs, builds an in-memory hash table keyed by the join column, then streams the larger input through and probes the hash table for matches. It handles large, unsorted inputs well. The build phase costs memory; the probe phase is fast.

**Nested loop join**. For each row in the outer input, the database does a lookup into the inner input. When the outer input is small and the inner input has an index on the join column, this is very fast. When either condition fails — the outer is large, or the inner has no index — it degrades to quadratic cost.

**Sort**. The database orders rows by a column or set of columns. Sort nodes appear above joins when the join strategy requires sorted input, above aggregates, and when your query has `ORDER BY`. Sort is expensive on large inputs because it either uses memory or spills to disk.

**Aggregate**. Groups and computes summary values (`COUNT`, `SUM`, `AVG`). Often appears near the top of the tree. The cost is proportional to the number of rows coming in from below.

You do not need to memorize every node type in the engine's vocabulary. You need to recognize these six. Everything else will make sense by analogy once you can read a plan fluently.

### The cost number is relative, not a timestamp

Every node in the plan carries a cost estimate written as two numbers: `(cost=183.00..1637.00 rows=10000 width=64)`.

The first number is the startup cost: how much work before the node can produce its first row. The second is the total cost: how much work to produce all its rows. The `rows` field is the planner's guess at how many rows the node will emit. The `width` field is the estimated average byte size of each row.

The cost number is a dimensionless unit invented by the planner to compare plans internally. It is not milliseconds. It is not seconds. It is not bytes. It is a relative measure, calibrated so that reading one random disk page costs more than reading one sequential page, CPU processing costs something, and memory is cheap. The absolute number means nothing in isolation. A cost of 10,000 on one query is not comparable to a cost of 10,000 on a different query on a different machine with different data.

What you can use the cost number for: comparing two plan nodes within the same plan. A node with cost 100,000 is doing more work than a node with cost 1,000 in the same tree. That is where you should look first.

### Estimates vs actuals: what EXPLAIN ANALYZE adds

Plain `EXPLAIN` never touches the data. It asks the planner: "what would you do?" The planner uses table statistics — sampled metadata about how the data is distributed — to make its guesses. If the statistics are fresh and the data is well-behaved, the estimates are close. If the statistics are stale, or the data has unusual patterns, the estimates can be wildly wrong.

`EXPLAIN ANALYZE` runs the query for real, instruments every node, and reports what actually happened. The output adds two things next to each node's estimates: the actual time in milliseconds, and the actual row count.

A typical `EXPLAIN ANALYZE` node looks like this:

```
Seq Scan on orders  (cost=0.00..1234.00 rows=60000 width=32)
                    (actual time=0.042..48.300 rows=58921 loops=1)
```

The `actual time` is `first-row-time..total-time` in milliseconds. The `actual rows` is how many rows the node actually produced. The `loops` value tells you how many times the node ran — a nested loop join may run an inner node thousands of times.

The comparison you care about is `rows=60000` (estimate) versus `actual rows=58921` (real). Here they are close, which means the planner had a good model. When you see `rows=1` estimated but `actual rows=82000`, the planner was completely wrong. That mismatch is a diagnostic in itself — it usually means stale statistics or a data pattern the planner did not anticipate. Rung 7 is dedicated to diagnosing those gaps.

### Critical caution about EXPLAIN ANALYZE on write queries

`EXPLAIN ANALYZE` runs the query. On a `SELECT`, that is harmless. On an `INSERT`, `UPDATE`, or `DELETE`, it executes the modification. If you are on a production database and you run `EXPLAIN ANALYZE DELETE FROM orders WHERE ...`, the rows are gone. Protect yourself with a transaction wrapper: begin a transaction, run `EXPLAIN ANALYZE`, then roll back. This gives you the real plan and real numbers without committing the side effect. On read-only replicas, you can run `EXPLAIN ANALYZE` on any `SELECT` without worry.

### Finding the expensive node

Two heuristics work for beginners:

**Look for the node with the highest total cost.** In the plan tree, find the node where the right-hand cost number (total cost) is largest. That is the one the planner considers most expensive. Often it is near the root, because cost accumulates upward. But sometimes a deep leaf node has a startlingly high cost that propagates up — that is the one to investigate.

**Look for the node touching the most rows.** A sequential scan on a table with five million rows is doing enormous work even if the cost estimate seems moderate. The `rows` field in the node tells you the planner's estimate. After running `EXPLAIN ANALYZE`, the actual row count tells you what really happened.

### The beginner's key observation

The single most useful thing a beginner learns to notice: a sequential scan on a large table in a query that expects to return a small number of rows.

If your query says `WHERE user_id = 42`, you expect one user. If the plan shows a sequential scan on a table with three million rows, the database is reading all three million rows to find the one you wanted. That is almost always a sign that no index exists on `user_id`, or that the predicate is written in a way that prevents the index from being used. Fixing that — which is what Rung 3 is about — will often take a query from seconds to milliseconds.

You do not need to fully understand why the planner chose a sequential scan yet. You just need to be able to see it, name it, and flag it as unexpected.

---

## The workflow (copy this)

Follow these steps every time you want to understand a slow query.

**Step 1 — Run plain EXPLAIN.**
Write your query, prepend `EXPLAIN`, and run it. Read the output bottom-up. Identify the leaf nodes (deepest indentation). Name each node in one plain-English phrase. Note what tables are being scanned and by what method: sequential scan or index scan.

**Step 2 — Run EXPLAIN ANALYZE (safely).**
If the query is a `SELECT`, run it directly. If it modifies data, wrap it: `BEGIN; EXPLAIN ANALYZE <your query>; ROLLBACK;`. Read the output. For each node, compare `rows=` (estimate) to `actual rows=` (real). Flag any node where these differ by more than a factor of five or ten.

**Step 3 — Annotate each node.**
In a scratch document, list each node from the plan and write one phrase next to it describing what it is doing. Example: "Seq Scan on orders — reading all 60,000 rows in the orders table." This forces you to engage with every step rather than glancing at the output.

**Step 4 — Circle the most expensive node.**
Find the node with the highest total cost (or highest actual time in EXPLAIN ANALYZE output). Write it down. This is your target for the next rung.

**Step 5 — Flag unexpected full table scans.**
Go through your annotated list. For each sequential scan, ask: did I expect this to be a lookup on a small number of rows? If yes, flag it. Write: "This is scanning the whole table — I expected a lookup by [column]."

**Step 6 — Save the annotated plan as your artifact.**
This is the handle for this rung. It is also your baseline — the before picture. Every optimization attempt should be compared against it.

---

## Produce the artifact

Copy this template into your scratch document and fill in each section for your baseline query.

```
QUERY BEING ANALYZED
---------------------
[Paste your query here]

EXPLAIN OUTPUT (plain, before running it)
------------------------------------------
[Paste raw EXPLAIN output here]

EXPLAIN ANALYZE OUTPUT (with actuals)
---------------------------------------
[Paste raw EXPLAIN ANALYZE output here]

ANNOTATED PLAN (bottom to top)
--------------------------------
Node 1 (deepest leaf):
  Type: [Seq Scan / Index Scan / Index-Only Scan / other]
  Table/Index: [name]
  Plain-English label: [what it is doing in one phrase]
  Estimated rows: [rows= from plan]
  Actual rows: [actual rows= from EXPLAIN ANALYZE]
  Estimate gap: [close / moderate gap / large gap — describe]

Node 2:
  Type: [...]
  Plain-English label: [...]
  Estimated rows: [...]
  Actual rows: [...]
  Estimate gap: [...]

[... one entry per node ...]

MOST EXPENSIVE NODE (circled)
-------------------------------
Node: [name and type]
Why: [highest total cost / highest actual time / most rows]

UNEXPECTED FULL TABLE SCANS
-----------------------------
[ ] None found — all sequential scans appear intentional or on small tables
[ ] YES — [node name] is a sequential scan on [table], which has [approx] rows.
    I expected a lookup by [column]. This is likely missing an index.

NOTES
------
[Anything surprising about the plan, estimate gaps, or join order]
```

The artifact does not need to be pretty. It needs to be honest. A plan you have actually read and annotated is worth infinitely more than one you skimmed and moved on from.

---

## Pitfalls

**Pitfall 1: Reading the plan top-down — "The upside-down tree trap."**
The tell: you describe the Sort or Aggregate at the top as "the expensive step" without having looked at what feeds it. The top node's cost includes everything below it. The actual bottleneck is almost always in the leaves.
Fix: force yourself to find the deepest indented lines first. Draw an arrow pointing upward in your notes to remind yourself which direction data flows.

**Pitfall 2: Treating the cost number as milliseconds — "The clock illusion."**
The tell: you see `cost=48000.00` and report that the query "takes 48,000 milliseconds." Your colleague points out the query returns in half a second.
Fix: write "cost units (not ms)" in your annotation every time you record a cost number. The only milliseconds in the output come from `EXPLAIN ANALYZE`'s `actual time=` field.

**Pitfall 3: Trusting estimates as truth — "The planner is always right."**
The tell: the plan shows `rows=5` so you assume only five rows are processed at that node. After all, the plan said so. You miss the actual source of slowness.
Fix: always run `EXPLAIN ANALYZE` before drawing conclusions. Estimates are the starting hypothesis; actuals are the evidence. A mismatch between them is data.

**Pitfall 4: Running EXPLAIN ANALYZE on a destructive query in production without a transaction wrapper — "Goodbye, data."**
The tell: you want to understand a slow `DELETE`. You run `EXPLAIN ANALYZE DELETE FROM ...` directly. The rows are deleted. No rollback possible.
Fix: never run `EXPLAIN ANALYZE` on a mutating query without `BEGIN` before it and `ROLLBACK` after. Wrap it before you type it, not as an afterthought.

**Pitfall 5: Ignoring the actual row counts — "The estimate gap is just noise."**
The tell: you look at the plan type (Seq Scan, Hash Join) and ignore the numbers. You add an index. The query is still slow. You are confused.
Fix: the row counts are not decoration. A join that estimates one row but produces ten thousand is the most important number in the plan. It tells you the planner was operating on a completely wrong model. Without reading actuals, you cannot distinguish a slow query from a mismodeled query, and those require different fixes.

**Pitfall 6: Stopping at the first sequential scan — "There's only one problem."**
The tell: you see a Seq Scan, immediately jump to adding an index, rerun the plan, see it is now an Index Scan, and call the work done — without checking whether the new plan surface is the real bottleneck.
Fix: annotate the entire plan every time, not just until you find the first interesting node. After a change, compare the new annotated plan against the old one systematically. Sometimes fixing one scan reveals a worse bottleneck hiding behind it.

---

## Terms used

- **EXPLAIN** — a command that shows the query plan the database intends to use, with the planner's pre-run estimates for cost and row counts. It does not run the query.

- **EXPLAIN ANALYZE** — a command that runs the query and reports the actual plan with real row counts and real timings alongside the estimates. On write queries, the modification executes; use a transaction wrapper.

- **Query plan** — the tree of operations the database will perform to execute a query, read from the leaves outward. The planner builds this before any data is touched.

- **Plan node** — a single step in a query plan (a scan, join, sort, or aggregate) that consumes child rows and produces rows for its parent.

- **Sequential scan (full table scan)** — a plan operation that reads every page of a table. Always finds every matching row; usually expensive on large tables when few rows match.

- **Index scan** — a plan operation that uses an index to jump to matching rows instead of scanning the whole table. Efficient when few rows match; requires a round trip to the table for each matching index entry.

- **Index-only scan** — a scan that answers a query entirely from a covering index without fetching the table rows. Best-case scenario for read performance on indexed columns.

- **Cost (planner cost)** — a dimensionless relative number the planner assigns to compare plan alternatives internally. Not milliseconds, seconds, or any wall-clock unit.

- **Estimated rows vs actual rows** — the planner's predicted row count for a node versus the count actually produced when the query runs. A large gap signals that the planner's model is wrong.

- **Baseline** — a recorded measurement of a query's performance before any change, used to judge whether an optimization helped. The annotated plan is your baseline artifact for this rung.

- **Cardinality** — the estimated number of rows flowing out of a plan node. The planner uses this to choose join strategies and scan methods.

- **Statistics** — sampled metadata about a table's data (row count, value distribution) that the planner uses to estimate costs and row counts. Stale statistics lead to wrong estimates.

---

## Going deeper

**Read:** The documentation for `EXPLAIN` in your specific engine. PostgreSQL's docs on `EXPLAIN` are the most detailed and include a full breakdown of every field in the output. MySQL and MariaDB use a slightly different `EXPLAIN` format; their docs include an `EXPLAIN FORMAT=JSON` option that surfaces additional information. The concepts are the same across engines; the vocabulary differs slightly.

**Practice:** Take the baseline query you identified in Rung 1 — the one you measured latency and throughput for. Run plain `EXPLAIN` on it. Annotate it using the artifact template above. Then run `EXPLAIN ANALYZE`. Find the node where estimates and actuals diverge most. Ask yourself: is this a sequential scan on a table where I expected a lookup by a specific column?

**Practice:** Find three queries in your codebase or test environment — a simple single-table lookup, a two-table join, and a query with an `ORDER BY`. Run `EXPLAIN ANALYZE` on each. Annotate all three. Compare the cost scales. Notice which nodes appear in all three versus which are unique to the join or sort query.

**Bridge to Rung 3:** The most common result of reading a plan for the first time is finding an unexpected sequential scan on a column that appears in a `WHERE` clause. That scan almost always means there is no index on that column, or the query is written in a way that prevents an existing index from being used. Rung 3 teaches you to choose the right single-column index, add it, confirm the plan changes from a sequential scan to an index scan, and understand the write-side cost you are accepting in exchange. The annotated plan you just produced is the before picture. Rung 3 gives you the after.
