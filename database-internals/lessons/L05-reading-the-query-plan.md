# Lesson 5 — Reading the Query Plan

> **The plan is the answer**: before you touch the query, read what the database decided to do — it tells you more than the query itself.

**Tier:** Intermediate  ·  **Lesson handle:** For one slow query: its plan with actual row counts, the single most expensive node and largest estimate-vs-actual mismatch identified, and a one-paragraph diagnosis naming node, cause, and lever.

---

## Intuition

Picture a restaurant kitchen on a busy Saturday night. A ticket comes in: "pan-seared duck breast, cherry reduction, roasted fingerlings." The head chef doesn't mechanically execute the ticket top to bottom. She surveys what's already prepped, what burners are free, how big the order is, and then she drafts a recipe — a sequence of steps, assigned to stations, ordered so the duck finishes at the same moment as the sides. Another chef might read the same ticket and draft a different recipe. Both produce the same dish. One takes eight minutes; the other takes twenty-two.

The query planner is that head chef. The SQL you write is the ticket — a description of *what* you want, not *how* to get it. The planner turns that ticket into a concrete recipe: a plan tree of physical operations in a specific order, using specific strategies. It does this by enumerating candidate recipes, estimating the cost of each, and picking the cheapest.

EXPLAIN shows you the recipe the head chef chose.

When you read a query plan, you are not debugging SQL. You are auditing the kitchen's recipe to see whether the head chef made a good choice — and if not, whether her choice reflects a real constraint (the pantry is out of cream) or a bad estimate (she thought the party was eight people but it's actually eighty). Those two failure modes have completely different fixes.

The single most important habit this lesson builds: read the plan before you rewrite anything.

---

## What's actually happening

### The planner is a cost-based optimizer

The database engine separates two concerns. The *parser* turns your SQL text into a logical tree of relational operations — joins, filters, projections. The *planner* (also called the optimizer) takes that logical tree and searches the space of physically equivalent execution strategies to find the one with the lowest estimated cost.

"Physically equivalent" means: strategies that all produce the correct result, but differ in how they do it. For a two-table join, the planner might consider joining A to B with a hash join, or B to A with a nested loop, or either order with a merge join. For a filter, it might consider a sequential scan or an index scan. It assigns an estimated cost to each candidate and picks the winner.

The cost estimate is built from *statistics* — summaries that the engine maintains about each table: how many rows it has, how the values in each column are distributed, which values appear most often. These statistics are sampled periodically; they are not perfectly current. When the statistics are stale or misleading, the planner makes a poor estimate, and that poor estimate leads to a poor plan.

This is the central insight of rung 5: the planner is not wrong because it is dumb. It is wrong because it is working from incomplete information. Your job as the reader is to distinguish between "the plan is expensive because this operation is inherently expensive" and "the plan is expensive because the planner mis-estimated the inputs."

### Reading the tree leaves-inward

A plan is a tree of nodes. Each node is a physical operation: scan a table, sort rows, join two streams, compute an aggregate. The tree has a specific shape: leaf nodes at the bottom produce raw rows from storage. Each non-leaf node consumes the output of one or more child nodes, does something to those rows, and passes a transformed stream upward to its parent. The root node produces the final result set that gets sent to your client.

The critical habit is to read from the leaves upward, following the direction that rows actually flow during execution. If you read from the root downward you are reading the plan in the order the head chef delegated work to her stations, which is confusing. Reading upward, you see the data pipeline: where does data enter the system? What shape is it in? How many rows are there at each stage? What operations reshape it before the final output?

An EXPLAIN output typically indents child nodes below their parents. The most-indented lines are the leaves. Start there.

Here is what that indentation looks like in practice, from a `EXPLAIN (ANALYZE, BUFFERS)` on a two-table join:

```
Hash Join  (cost=1.09..847.32 rows=612 width=48) (actual time=0.18..9.41 rows=598 loops=1)
  Hash Cond: (orders.customer_id = customers.id)
  ->  Seq Scan on orders  (cost=0.00..820.00 rows=15000 width=24) (actual time=0.01..5.20 rows=15000 loops=1)
  ->  Hash  (cost=1.05..1.05 rows=4 width=32) (actual time=0.06..0.06 rows=4 loops=1)
        ->  Index Scan using customers_pkey on customers  (cost=0.00..1.05 rows=4 width=32) (actual time=0.02..0.04 rows=4 loops=1)
              Index Cond: (region = 'NW')
```

Reading leaves inward: the `Index Scan` on `customers` runs first (estimated 4 rows, actual 4 — a good estimate), feeds the `Hash`, and the `Seq Scan` on `orders` (all 15,000 rows) streams past it to be probed. Estimated and actual rows are close at every node here, which is why this plan is not the one worth chasing — the diagnostic value shows up only when those two columns diverge.

### Scan nodes

A scan node is how rows first enter the plan. It reads from a table or an index. There are several variants, and understanding the difference matters for diagnosis.

**Sequential scan** reads every page of the table, left to right, returning rows that satisfy the filter predicate. It reads pages in storage order. For large tables with low-selectivity predicates (where most rows survive the filter, or where the filter doesn't exist), this is often the right choice — the I/O is sequential and cheap. The planner will prefer a sequential scan over an index scan when it estimates that a large fraction of the table needs to be read, because jumping around the heap via index pointers (random I/O) would cost more than just reading everything in order.

**Index scan** walks the index in sorted order and then fetches the matching rows from the heap (the main table storage). Each index entry requires one heap page fetch. Heap fetches are potentially random I/O — the matching rows may be scattered across the entire table. This is fast when the index is highly selective (the predicate keeps only a small fraction of rows), because you do a small number of random fetches. It becomes expensive when many rows match, because now you are paying random I/O for every single row.

**Index-only scan** is the premium case: the index contains every column the query needs. The engine never touches the heap at all. It reads the index, extracts the values, and is done. This is significantly cheaper than a regular index scan when the heap access would be the bottleneck. You produce a covering index specifically to enable this node.

**Bitmap variants** (present in PostgreSQL and some other engines, named differently elsewhere): a bitmap index scan first scans the index and builds a bitmap in memory marking which heap pages contain matching rows, then reads those heap pages in storage order. This is a middle ground — it gets the selectivity benefit of an index but converts the heap access from random to sequential by batching. For queries that match a moderate percentage of rows (too many for a pure index scan, too few for a pure sequential scan to be efficient), a bitmap scan often wins. You will see this as two nodes in the plan: a "Bitmap Index Scan" child feeding a "Bitmap Heap Scan" parent. Do not be alarmed — it is one logical operation split across two nodes.

### Join strategies

When the plan needs to combine two row streams, it chooses a join strategy. There are three.

**Nested loop join** takes an outer input and an inner input. For each row from the outer input, it scans the inner input looking for matching rows. The inner scan can be a full sequential scan of a small table, or — much better — an index lookup into the inner table. Nested loop is the right choice when the outer input is small (few rows to iterate), or when the inner table has an index on the join key (so each probe is cheap). If both inputs are large and unsorted, nested loop becomes catastrophic: you are doing one full inner scan per outer row.

**Hash join** builds a hash table from the smaller input (the "build side"), then streams the larger input (the "probe side") through it, probing the hash table for matches. The build phase requires memory — the hash table must fit in the engine's working-memory budget. If it doesn't fit, the engine spills to disk, which is expensive. Hash join is well suited for large unsorted inputs because it reduces the join to O(N+M) rather than O(N*M). You will often see this in analytical queries that join large tables.

**Merge join** takes two sorted inputs and merges them in a single linear pass, like the merge step in merge sort. It is extremely efficient — O(N+M) with no hash table overhead — but it requires both inputs to already be sorted on the join key. That sort either comes for free (from an index that delivers rows in sorted order, or from a prior Sort node in the plan) or it must be paid for with an explicit sort. When the planner sees two indexed columns being joined on their index key, a merge join can be very attractive. When neither input is sorted, the planner has to weigh the cost of two sorts plus the merge against the cost of a hash join.

The planner chooses among these based on estimated input sizes. A small nested loop input turns into a large one if the row estimate is wrong — and suddenly you have a nested loop iterating a million inner rows where the planner expected a hundred. This is one of the most common "the plan fell off a cliff" scenarios.

### Sorts, aggregations, and limits

These nodes sit above the scan and join nodes in the tree.

A **Sort node** sorts its input by one or more columns. It is expensive — O(N log N), requiring the entire input to be in memory (or spilled to disk if it exceeds the working-memory budget). You pay for a sort when ORDER BY or DISTINCT appears in the query, or when the planner decides a merge join is worth the cost of pre-sorting inputs.

An **Aggregate node** computes GROUP BY aggregations. It comes in two flavors in most engines: a sort-based aggregate (sort the input by the grouping key, then scan it once) and a hash aggregate (build a hash table keyed by the grouping columns). The hash aggregate is usually faster for moderately sized groups but requires memory.

A **Limit node** sits at the very top of the tree and stops pulling rows once it has enough. It interacts importantly with the operations below it: if the query has ORDER BY with LIMIT, the planner might push the limit requirement downward, allowing a sort to avoid materializing the entire input (a "top-N" sort). If the limit is small enough, it can also influence the planner to prefer a nested loop (which starts delivering rows immediately) over a hash join (which must build the hash table before it can emit any rows).

### Estimated vs actual rows: the single most valuable read

Every node in the plan carries two row counts: the number of rows the planner *estimated* it would produce, and the number of rows it *actually* produced when executed. (You get actual counts by running EXPLAIN with the execution option — called EXPLAIN ANALYZE in PostgreSQL and similar keywords in other engines. Running the plan-only version of EXPLAIN gives you estimates only.)

The ratio between estimated and actual rows is the most diagnostic number in the plan. A node that estimated 100 rows and produced 100,000 is not merely off — it means every node above it in the tree made decisions based on incorrect input sizes. A join strategy that was cheap for 100 rows may be catastrophically expensive for 100,000. An index scan that looked fast for 100 rows is now doing 100,000 random heap fetches.

The magnitude of the gap matters more than the absolute cost of the node. A node can show a high cost but have its estimates right — that is just an expensive operation, and the planner knew it was expensive. A node can show a moderate cost but have estimates off by three orders of magnitude — that is a ticking bomb, because a slightly different query or slightly different data will trigger a plan change that blows up.

When you see a large estimate-vs-actual gap, the cause is almost always one of three things: stale statistics (the table was recently loaded with very different data from what it had when statistics were last gathered), a predicate on a correlated column (rung 6 covers this in depth), or a parameter value that is unusual relative to the column distribution. The fix for stale statistics is to run the statistics-gathering operation. The others require the richer tools covered in the next rung.

### Cost numbers are relative, not absolute

The cost numbers the planner produces — shown as startup cost and total cost on each node — are not milliseconds. They are not seconds. They are not any unit of time. They are dimensionless relative cost units, calibrated to a baseline of "cost to read one sequential page." The numbers exist only to let the planner compare candidate plans against each other. Comparing them to wall clock time will mislead you every time.

What you can usefully read from cost numbers:

- The *total cost of the root node* tells you the planner's estimate of the total work for the query. If this is very large, the planner thinks the query is expensive.
- The *proportion of cost* at each node tells you where the work is concentrated. If one join node accounts for 80% of the root's cost, that join is the dominant operation.
- The *startup cost* versus *total cost* gap on a node tells you something about its latency profile. A hash join has high startup cost (must build the hash table) and then low incremental cost. A nested loop has low startup cost (starts emitting rows immediately) but potentially high total cost.

The key diagnostic move: find the node whose cost is the largest fraction of the root's total cost. That is the node worth examining. Optimizing a node that represents 2% of total cost is almost never worth your time.

### Why the planner correctly ignores an index

This is one of the most common sources of confusion. You added an index on a column. You run a query that filters on that column. The plan shows a sequential scan. You conclude the planner is broken.

The planner is usually correct.

When a predicate has low selectivity — it keeps a large fraction of the rows — reading every page of the table sequentially is cheaper than using the index. Here is why: an index scan fetches the matching rows by following pointers from the index into the heap. Each pointer may land on a different heap page. If you are matching 40% of a large table, you may need to visit nearly every heap page anyway, but in random order. A sequential scan reads every page once, in order, which is faster on spinning disk and friendlier to operating system read-ahead even on SSDs.

The planner's threshold for preferring an index over a sequential scan varies by engine and configuration, but the intuition is constant: as selectivity drops (more rows match), the index scan becomes less attractive relative to the sequential scan. The crossover point is where the cost of scattered heap fetches exceeds the cost of just reading everything linearly.

Small tables follow a related logic: if the entire table fits in a handful of pages, a sequential scan reads those few pages in one shot. Following an index to the same pages is slower because it adds index traversal overhead with no benefit.

When you see a sequential scan and wonder if an index would help, the correct question is not "does an index exist?" but "how many rows does this predicate keep, and is that small enough to make random fetches worthwhile?" The planner is answering exactly that question. If the plan shows a sequential scan and the estimate-vs-actual rows are close together, the planner knew what it was doing. If the estimate is wildly off, the planner might have made a wrong call — but fixing the statistics (not adding an index) is usually the first lever.

---

## The workflow (copy this)

This is a repeatable, six-step process. Apply it to every slow query before considering any code or schema change.

**Step 1: Capture the plan with actual row counts.**

Run the query with the appropriate EXPLAIN variant that executes the query and returns both estimated and actual counts. In PostgreSQL this is `EXPLAIN (ANALYZE, BUFFERS)`. In MySQL this is `EXPLAIN ANALYZE`. In SQL Server this is `SET STATISTICS IO ON` combined with the actual execution plan. Do not run plan-only EXPLAIN for diagnosis — you need the actual counts. Note: if the query is destructive (UPDATE, DELETE), wrap it in a transaction and roll it back after capturing the plan.

**Step 2: Find the leaves.**

Identify the most-indented nodes — those are the leaves. For each leaf, note: what table or index is being scanned? What scan type is it (sequential, index, index-only)? What is the estimated row count?

**Step 3: Trace rows upward to find the dominant node.**

Starting at the leaves, follow each stream upward. At each node, note the cost (as a fraction of root total cost) and the row count. Find the node with the highest proportional cost. That is your primary candidate for optimization.

**Step 4: Find the largest estimate-vs-actual gap.**

Scan every node for the ratio of estimated rows to actual rows. Flag any node where the ratio is more than an order of magnitude off (estimated 100, actual 10,000 or estimated 10,000, actual 50). Record the node type, the estimated count, and the actual count.

**Step 5: Identify the join strategy and ask if it fits the input.**

For each join node, check: what strategy did the planner use (nested loop, hash, merge)? Does that strategy make sense for the actual row counts you observed? If the planner chose nested loop but the outer input actually produces tens of thousands of rows, you have found a mismatch driven by a wrong estimate somewhere below.

**Step 6: Name the lever.**

Every diagnosis should name a specific node, a specific cause, and a specific lever. Causes in approximate order of frequency: stale statistics (fix: run ANALYZE or equivalent), missing index (fix: add a covering or selective index), wrong join strategy due to bad estimate (fix: statistics first, index second, query hints only as a last resort), sort or hash build spilling to disk (fix: increase working-memory budget for that session or query), table bloat (fix: VACUUM or equivalent).

---

## Produce the artifact

For one slow query, capture the following as a written paragraph. This is your lesson handle.

```
Query: [the SQL, or a description if it is long]

Dominant node: [node type, table/index name, proportional cost as fraction of total]
  Estimated rows: [N]
  Actual rows:    [M]
  Gap ratio:      [M/N or N/M]x

Worst estimate gap: [same node, or a different one if the gap is larger elsewhere]
  Estimated rows: [N]
  Actual rows:    [M]
  Gap ratio:      [x]x

Diagnosis:
The dominant work in this query is [node type] on [table/index]. The planner
estimated [N] rows at this node but execution produced [M], a [ratio]x mismatch.
This mismatch most likely reflects [stale statistics / correlated columns / skewed
distribution / other cause]. As a result, the planner chose [strategy] where [better
strategy] would have been cheaper given the actual input size. The first lever to
pull is [specific action: run ANALYZE, add index on X, increase work_mem, etc.],
which should [expected effect on the plan or cost].
```

Fill this in for your chosen query. If you cannot identify a dominant node (the plan is shallow and fast), write "query is not expensive — no diagnosis needed" and pick a different query.

---

## Pitfalls

**Pitfall 1: Reading cost as time.**
The tell: you look at a node's cost and say "that's 12,000 ms, that's the problem." Cost units have no time dimension. A root cost of 50,000 might complete in 200ms; a root cost of 800 might take 30 seconds if it triggers disk spill. Fix: focus on the proportion of cost between nodes, not the absolute number. Use wall-clock time from EXPLAIN ANALYZE's actual timing data, not the cost field.

**Pitfall 2: Assuming an unused index means the planner is wrong.**
The tell: you added an index, it doesn't appear in the plan, you conclude the planner is ignoring it. Fix: check the selectivity of the predicate. If the predicate keeps more than a small fraction of rows, a sequential scan is genuinely cheaper. Confirm by comparing estimated rows at the scan node to total table rows. If the planner's estimate is accurate and it still chose a sequential scan, trust it.

**Pitfall 3: Optimizing a cheap node.**
The tell: you spot a Sort node and immediately start looking for a way to eliminate it, without checking what fraction of the total cost it represents. Fix: always find the dominant node (highest proportional cost) before choosing where to focus. A sort that represents 1% of total cost is not the bottleneck. A hash join that represents 85% of cost probably is.

**Pitfall 4: Ignoring the estimate-vs-actual gap.**
The tell: you look at the plan, notice a join is slow, and immediately consider adding an index or rewriting the join. The estimates and actuals look different but you don't record them. Fix: always compute and record the ratio at every node before taking action. A bad estimate means the plan itself is wrong — and a different query rewrite or index will simply produce a different wrong plan. Fix the model first (statistics), then re-read the plan, then consider structural changes.

**Pitfall 5: Forgetting to capture actual rows.**
The tell: you run EXPLAIN without the execution option, get a plan, and diagnose from estimated rows alone. Fix: always run the executing variant of EXPLAIN (EXPLAIN ANALYZE, EXPLAIN ANALYZE BUFFERS, or your engine's equivalent) so you have actual row counts. Estimated-only plans tell you what the planner decided; they do not tell you whether the decision was based on good information. If running the query is too expensive (large production query), run it on a representative subset or in a transaction you will roll back.

**Pitfall 6: Micro-tuning before checking statistics.**
The tell: you immediately look for an index to add, or a query clause to restructure, without first verifying that the engine's statistics are current. Fix: before any structural intervention, verify when statistics were last gathered and how much the table has changed since. Running the statistics-refresh operation costs almost nothing on most engines and can transform a bad plan into a good one without touching the schema or query at all. Check statistics freshness first. Every time.

---

## Terms used

- **Query planner / optimizer** — the cost-based component that enumerates candidate plans, estimates their cost from statistics, and picks the cheapest to execute.
- **Cost-based optimization** — choosing a plan by estimated relative cost computed from statistics, not by executing alternatives or following syntactic rules.
- **Plan tree** — the tree of physical operators an EXPLAIN shows; read from the leaves inward with rows flowing upward toward the root.
- **Sequential scan** — a plan node that reads every page of a table in storage order, returning rows that pass the filter predicate.
- **Index scan** — a plan node that walks an index to find matching entries and then fetches each corresponding row from the heap via a pointer; each fetch may be a random I/O.
- **Index-only scan** — a plan node that reads all needed column values directly from an index without ever touching the heap; possible only when the index covers all referenced columns.
- **Nested loop join** — a join strategy that iterates the outer input and, for each row, probes the inner input (ideally via an index); cheap for small outer inputs or indexed inner inputs, expensive for large unsorted inputs.
- **Hash join** — a join strategy that builds a hash table from the smaller input and probes it with the larger input; efficient for large unsorted inputs but requires working memory for the hash table.
- **Merge join** — a join strategy that linearly merges two pre-sorted inputs; efficient when both sides are already sorted (by index or prior sort node), O(N+M) with no hash table overhead.
- **Estimated vs actual rows** — the planner's predicted row count at a node versus the count produced when the query actually ran; a large ratio signals the planner's statistical model is wrong at that point in the tree.
- **Cost units** — the planner's dimensionless, relative numbers assigned to each node; calibrated to sequential page reads, not milliseconds; meaningful only as proportions between nodes.
- **Statistics** — periodically sampled summaries of a table's data (row counts, value distributions, most-common values) that the planner uses to build cost estimates.
- **Selectivity** — the fraction of rows a predicate is estimated to keep; high selectivity (few rows survive) favors an index; low selectivity (many rows survive) favors a sequential scan.
- **Cardinality** — the estimated number of rows flowing out of a plan node; the value every node above it uses to plan its own strategy.
- **Covering index / index-only scan** — an index that contains every column a query touches, enabling an index-only scan that never fetches from the heap.

---

## Going deeper

**Read:** Run `EXPLAIN ANALYZE` (or your engine's equivalent) on the single slowest query in your current codebase or a personal project. Write the diagnosis paragraph from the artifact template above. Do it for a real query, not a toy example. The discipline of naming the node, the gap, and the lever — in plain English — is the skill being built.

**Practice:** Find a query that does a sequential scan on a large table. Check the predicate's selectivity by running a COUNT with and without the filter. If the filtered count is less than a few percent of the total count, consider whether an index would be appropriate. If the filtered count is more than 20-30%, the planner's sequential scan is almost certainly correct. Build the habit of checking before assuming.

**Bridge to Rung 6:** The estimate-vs-actual gap you identified leads directly to the next question: where do those estimates come from, and why are they wrong? Rung 6 covers the statistics machinery in detail — histograms, most-common values, the independence assumption, and correlated columns. After this lesson you can *find* the broken node; after rung 6 you will understand *why* the planner's number was wrong and what specific statistics tool fixes it.
