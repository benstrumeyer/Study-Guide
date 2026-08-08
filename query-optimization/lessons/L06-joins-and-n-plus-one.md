# Joins and the N+1 Trap

> **Joins are where cost most often explodes**: learn to read which strategy the planner chose and why, then kill the application-side N+1 pattern by batching.

**Tier:** Intermediate  ·  **Lesson handle:** One join-heavy query's strategy diagnosed from its plan (why it fits or doesn't), and one N+1 pattern caught in query logs or ORM output rewritten as a single batched query, with round-trip count and latency measured before and after.

---

## Intuition

Picture a wedding with five hundred guests. The venue coordinator needs to match every guest to their assigned seat. She has two tools: a printed guest list in her hand, and a seating chart pinned to the wall.

**Strategy one.** She stands at the door as guests arrive. For each person, she walks down her list from the top — "Alice? No. Bob? No. Carol? Ah, yes, table seven." She does this for every single guest. If the list is short and she knows roughly where names fall, this is fine — she barely moves. But if she has five hundred guests and the list is not sorted, she will walk that list five hundred times. The five hundredth guest waits while she rescans everything she already scanned for the previous four hundred and ninety-nine.

**Strategy two.** Before the doors open, she takes twenty minutes and builds a lookup table — a hash of the guest list, keyed by name. Now every arrival is a single lookup: say the name, point to the table. It doesn't matter how many guests there are; each lookup costs the same flat amount. The upfront twenty minutes is the investment; every guest after that costs almost nothing.

**Strategy three.** The venue has two pre-sorted printed booklets — one alphabetical by guest name, one alphabetical by table assignment. She opens both to "A" and walks them in lockstep, matching each entry to its partner. No scanning backward, no hash table to build — she just marches through both lists together, comparing the heads as she goes. This is faster than anything, but only because both booklets were already sorted. If she had to sort them first, the advantage disappears.

These three strategies — walk and scan, build a hash and probe, march sorted lists in lockstep — are exactly how a relational database executes a join. The planner picks among them based on what it knows about the inputs: how many rows each side has, whether the join column is indexed, and whether the data arrives in sorted order. When the planner picks wrong, or when the application bypasses the planner entirely by issuing hundreds of tiny queries instead of one join, the result is a query that takes seconds instead of milliseconds. That is what this lesson teaches you to find and fix.

---

## What's actually happening

### The three join strategies

#### Nested loop join

The nested loop is the coordinator walking the list for every guest. For each row on the **outer** input, the database loops over the **inner** input looking for matching rows on the join column.

The cost formula is roughly: `outer_rows × inner_lookup_cost`. When the inner lookup is an index seek — a jump directly to the matching rows — the inner cost is nearly constant regardless of inner table size. A nested loop over ten thousand outer rows against an indexed inner table of a million rows can be blazing fast, because each of those ten thousand outer rows triggers a single index seek, not a full scan.

Flip that condition and the math becomes ugly. If the inner table has no index on the join column, the inner lookup degrades to a sequential scan. Every outer row forces a full pass over the entire inner table. Ten thousand outer rows times a full scan of a million inner rows is ten billion unit operations. The planner knows this and normally avoids it. When it does not avoid it — when it picks a nested loop over a large unindexed inner table — almost always the reason is that the planner badly underestimated the outer row count and thought the outer was tiny.

The nested loop has two genuine strengths. First, it starts returning the first row almost immediately; it does not need to materialize either input before beginning. Second, it can short-circuit: if the query has a `LIMIT`, the nested loop stops once enough rows are produced rather than joining everything. For small outer inputs with indexed inner tables, and especially for queries that only need a few rows, no strategy beats it.

#### Hash join

The hash join is the coordinator building a lookup table before the doors open. One input — typically the smaller one, called the **build side** — is read completely and loaded into an in-memory hash table keyed on the join column. Then the second input — the **probe side** — is scanned row by row; each row's join column is hashed and looked up in the table.

Hash joins are strong when neither input is sorted, when neither input has an index on the join column, and when both inputs are large enough that nested loop scanning would be catastrophic. The tradeoff is that the build phase must complete before any rows are returned, which means a hash join has higher startup latency. If the build side is too large to fit in the memory the planner has allocated for the join, the database spills it to disk in chunks — a condition often logged as a "hash batch" or "hash spill" — and performance degrades.

The key insight is that a hash join's per-row cost is roughly constant regardless of input size, because hashing is O(1). The bottleneck is memory and the upfront build cost, not row count per se. When you see a hash join in a plan, you are looking at the planner saying: "these inputs are large and unsorted; the flat per-row cost is worth the startup cost."

#### Merge join

The merge join is the two sorted booklets in lockstep. Both inputs must arrive already sorted on the join column — or be sorted first as a step inside the plan. Given that precondition, the join itself is extremely fast: advance the lower pointer to catch up to the higher, emit matches when pointers align, advance both when they match.

The catch is the precondition. If both sides are already sorted because they come from an index scan on the join column, the merge join gets that sorted input for free and beats the hash join handily. If either side must be explicitly sorted first — you will see a Sort node in the plan sitting above one of the inputs — that sort costs O(n log n) and the benefit evaporates unless the sorted output is reused multiple times downstream.

Merge joins appear frequently in analytical queries where both sides are large, the join column is indexed on both sides, and the query asks for results in sorted order anyway — the sort the join would pay is the sort the ORDER BY requires, so the cost is shared.

### Reading the chosen strategy from the plan

In a query plan, each join node is labeled with its strategy. In PostgreSQL you will see `Nested Loop`, `Hash Join`, or `Merge Join`. In MySQL's EXPLAIN output you read strategy hints from the `type` column — `ALL` on the inner side with a nested loop is the danger signal. In SQL Server's graphical plan, each join operator is an icon with a tooltip naming the strategy.

```text
Nested Loop  (cost=0.43..1245.67 rows=12000 width=48)
             (actual time=0.052..38.211 rows=11840 loops=1)
  ->  Index Scan using idx_orders_customer_id on orders
        (cost=0.43..820.11 rows=12000 width=24)
  ->  Index Scan using customers_pkey on customers
        (cost=0.29..0.35 rows=1 width=24)
        Index Cond: (id = orders.customer_id)
```
Each outer row from `orders` triggers one indexed lookup into `customers` — cheap here because the inner side is a single-row index scan, not a scan of the whole table.

When you look at a join node, ask three questions:

1. **What are the estimated row counts on both inputs?** The planner's choice should make sense given those numbers. A nested loop with a large estimated outer and no inner index is a plan bug worth investigating. A hash join with two tiny inputs (a few hundred rows each) is the planner being slightly pessimistic but not catastrophically wrong.

2. **Is there an index on the join column of the inner table?** For a nested loop, this is non-negotiable. If the plan shows a nested loop and the inner input is a sequential scan, you have found the problem. Adding an index on the inner join column is the fix.

3. **Are the inputs sorted on the join column?** For a merge join, check whether the sorted order comes from an index (free) or from an explicit Sort node added to the plan (paid). If you see a Sort node feeding a Merge Join, check whether a hash join would have been cheaper overall.

A good rule of thumb: if the planner chose a strategy and the row estimates are close to the actual counts you see under EXPLAIN ANALYZE, trust the planner. The planner only makes consistently wrong choices when its row estimates are wrong. Wrong estimates are a statistics problem — the subject of Rung 7 — but you will recognize the symptom here: a nested loop on what turned out to be a massive outer input means the planner thought the outer was tiny.

### The missing join-column index

This is the single most common join performance problem. A query joins `orders` to `customers` on `orders.customer_id = customers.id`. The `customers.id` is the primary key and is indexed automatically. But `orders.customer_id` is the column used to look up into `customers` from the orders side — or more commonly, to look up into orders from the customers side. If `orders.customer_id` is not indexed, every join probing the orders side triggers a sequential scan of potentially millions of rows.

The fix is always the same: add an index on the join column of the table being probed. In practice, every foreign key column should be indexed unless you have measured that the join frequency is low and the write-load cost matters more. When in doubt, index the foreign key.

### The N+1 pattern

The N+1 pattern is not a database join strategy. It is what happens when the application decides to run joins itself, in a loop, across the network.

The scenario looks like this. You have a page that shows a list of blog posts. Each post should display its author's name.

```mermaid
sequenceDiagram
    participant App
    participant DB
    App->>DB: SELECT * FROM posts
    DB-->>App: 50 rows
    loop for each post
        App->>DB: SELECT * FROM users WHERE id = ?
        DB-->>App: 1 row
    end
```
*One list fetch becomes fifty-one round trips — each individually fast, ruinous in aggregate.*

The ORM code looks like:

```python
posts = Post.query.all()          # Query 1: SELECT * FROM posts
for post in posts:
    author = post.author           # Query N: SELECT * FROM users WHERE id = ?
    print(author.name)
```

If there are fifty posts, this code fires fifty-one queries: one to fetch the posts, and one per post to fetch the author. If there are five hundred posts, it fires five hundred and one queries. The individual queries are all fast — each one touches only a few rows. The problem is the count. Each query is a round trip: the application sends the SQL over a socket, the database parses and executes it, the result travels back over the socket. Each round trip has a minimum latency floor even if the query itself takes microseconds. Fifty round trips at two milliseconds each is one hundred milliseconds of irreducible overhead before any computation happens. Five hundred round trips is a full second, and you have not even processed the data yet.

The N+1 pattern is the **single most common ORM performance bug**. It is especially insidious because it is invisible in development. The developer tests with five posts and sees a sub-millisecond page load. The same code in production with five thousand posts loads in five seconds — and the slow queries in the log all look fast individually. You see a burst of identical query shapes with different parameter values, fired in rapid succession, and that burst is the tell.

### Spotting N+1 in logs

Open your slow query log or your ORM's query logger and look for these signals:

- **A burst of identical queries in rapid succession** — the same SELECT shape, different `WHERE id = ?` values, fired tens or hundreds of times in a short window.
- **Query count proportional to row count** — if doubling the number of items on a page doubles the number of database queries, you have N+1.
- **All individual queries are fast but total page time is slow** — this is the classic symptom. Each query might take one millisecond. A hundred of them in series takes a hundred milliseconds minimum, and that is before any application logic.

Many ORM frameworks have built-in query logging that counts and prints queries per request. Turning this on in a development environment and loading a list page is often enough to see the N+1 pattern immediately.

### Fixing N+1: three approaches

**Approach one: a single join.** Replace the loop entirely with one query that joins the tables and returns all the data at once.

```sql
SELECT posts.*, users.name AS author_name
FROM posts
JOIN users ON posts.author_id = users.id
```

One round trip. One result set. The application iterates the results without making any additional queries. This is the purest fix.

**Approach two: a batched IN list.** Fetch the posts, collect all distinct author IDs, issue one query with `IN(...)` to fetch all authors at once, and join them in application memory.

```python
posts = Post.query.all()
author_ids = {post.author_id for post in posts}
authors = {u.id: u for u in User.query.filter(User.id.in_(author_ids))}
for post in posts:
    print(authors[post.author_id].name)
```

Two round trips instead of N+1. This approach is useful when the single-join approach would pull in too many columns or when the application already has the posts in memory and adding a join would require restructuring the query significantly.

**Approach three: eager loading via the ORM.** Most ORMs have a mechanism to declare that related records should be loaded in the same operation as the parent query. In SQLAlchemy this is `joinedload` or `selectinload`. In ActiveRecord it is `includes`. In Hibernate it is `JOIN FETCH`. In Prisma it is `include`.

```python
posts = Post.query.options(joinedload(Post.author)).all()
```

The ORM translates this into either a JOIN or a second batched query, depending on the strategy, and populates the `post.author` attribute from the result without additional round trips. The developer interface stays the same; only the query count changes.

The key distinction between eager loading strategies is JOIN vs. second query. A `joinedload` issues one query with a JOIN, which can produce a Cartesian-product-like result set if the relationship is one-to-many (each post row is duplicated for each related object). A `selectinload` issues a second `SELECT ... WHERE id IN (...)` query, which avoids the duplication. For one-to-many relationships, `selectinload` usually produces cleaner results; for many-to-one (like posts to authors), `joinedload` is efficient.

### Measuring the fix

Before-and-after measurement is mandatory. Do not assume the fix worked. Measure:

- **Round-trip count**: log the number of queries fired for the same operation. N+1 → 2 (or 1) is the target.
- **Latency**: time the full operation end-to-end, not just the individual queries. The sum of many fast queries is what matters.
- **Throughput under load**: if the page is called frequently, the database CPU spent on N+1 overhead may be significant even if individual page loads feel fast.

A simple instrumentation approach: wrap the operation in query counting in your test suite, assert that it fires at most two queries (one for the list, one for the batch), and run the assertion as part of CI.

---

## The workflow (copy this)

**Step 1: Identify the slow join query.**
Find a query involving one or more JOINs that is slow. Pull its full EXPLAIN ANALYZE output.

**Step 2: Locate each join node in the plan.**
Read the plan tree from leaves to root. Find every node labeled Nested Loop, Hash Join, or Merge Join. Write down the strategy and the estimated vs. actual row counts on both inputs.

**Step 3: Judge the strategy fit.**
For each join node ask:
- Nested loop: is the outer input small (hundreds of rows)? Is the inner join column indexed? If the outer is large or the inner is unindexed, this is a mismatch.
- Hash join: are both inputs large? Is there a hash spill (batch count > 1)? If the inputs are small enough to nested-loop cheaply, the planner might have over-estimated.
- Merge join: is there an explicit Sort node feeding it? If yes, check whether that sort is avoidable via an index.

**Step 4: Check for a missing join-column index.**
For any nested loop over a large inner table, check `\d tablename` (PostgreSQL) or `SHOW INDEX FROM tablename` (MySQL) to confirm an index exists on the inner join column. If it does not, create one and re-run EXPLAIN ANALYZE to verify the plan changes.

**Step 5: Re-measure latency.**
Run the query three times after the index is in place (to warm the cache) and record the median latency. Compare to the baseline you recorded before the change.

**Step 6: Search for N+1 patterns.**
Enable query logging for a representative application operation (page load, API call). Count the number of queries fired and look for bursts of the same query shape with different parameters.

**Step 7: Rewrite the N+1 as a batch.**
Choose the appropriate fix: single join, IN-list batch, or ORM eager loading. Implement it and re-run the same operation with query logging on.

**Step 8: Measure round trips and latency before and after.**
Record (a) query count and (b) total operation time for both the N+1 version and the batched version. These two numbers are your artifact.

---

## Produce the artifact

Copy this template for each query you investigate in this lesson:

```
## Join Strategy Diagnosis

**Query:** <one-line description of what the query does>
**Table sizes (approx):** outer: ___ rows / inner: ___ rows

### Join node in plan
Strategy chosen: [ ] Nested Loop  [ ] Hash Join  [ ] Merge Join
Estimated rows on outer input: ___
Actual rows on outer input: ___
Estimated rows on inner input: ___
Actual rows on inner input: ___

### Index check
Join column on inner table: <column name>
Index present? [ ] Yes  [ ] No
If no: index to create: CREATE INDEX ON <table>(<column>);

### Fit assessment
Is the strategy appropriate for these inputs?
<2-3 sentences explaining why yes or why not>

### Change made (if any)
<describe the index added or plan hint applied>

### Before / After
Before:  ___ ms (median of 3 runs)
After:   ___ ms (median of 3 runs)

---

## N+1 Diagnosis

**Operation:** <page load / API endpoint / job name>
**ORM query that triggers it:** <the query shape repeated N times>

### Before
Total queries fired for one operation: ___
Total operation time: ___ ms

### Fix applied
[ ] Single join query
[ ] IN-list batch (2 queries)
[ ] ORM eager loading (specify directive: ___)

### After
Total queries fired for one operation: ___
Total operation time: ___ ms

### Rewritten query or ORM call
<paste the SQL or ORM code>
```

---

## Pitfalls

**Pitfall 1: Missing index on the join column** — *The tell:* the plan shows a Nested Loop with a sequential scan on the inner input, and EXPLAIN ANALYZE shows the inner scan taking most of the time even though the outer input is small. The join column may exist as a foreign key in the schema but foreign keys are not automatically indexed in most databases. *Fix:* add an index on the inner table's join column. Rerun EXPLAIN ANALYZE and confirm the plan switches to an index scan or index seek on the inner side.

**Pitfall 2: Nested loop over a huge inner table due to a bad estimate** — *The tell:* EXPLAIN ANALYZE shows a nested loop where the outer actual-rows is large (thousands or more) and the inner is a sequential scan. The planner's estimated outer-rows was tiny — perhaps single digits — which is why it thought nested loop was cheap. *Fix:* the immediate fix may be an index on the join column; the root cause is a bad estimate, which requires a statistics refresh (ANALYZE) or extended statistics if columns are correlated. This is the bridge to Rung 7.

**Pitfall 3: Assuming the ORM batches when it doesn't** — *The tell:* you added a relationship to your ORM model and assumed it would be loaded efficiently. It was not. You see the N+1 burst in logs. ORM frameworks do not automatically choose eager loading; the default in most frameworks is lazy loading, which fires a query the moment you access the attribute. *Fix:* explicitly opt into eager loading for every relationship you intend to traverse in a loop. Use `EXPLAIN` mode or query logging as part of code review for any code path that iterates a collection and touches related models.

**Pitfall 4: Fixing N+1 with caching instead of batching** — *The tell:* a developer adds a cache (Redis, Memcached, a local dict) around the per-row lookup so that repeated lookups for the same ID are served from memory. This masks the N+1 rather than fixing it. Round trips still happen for cache misses, the cache must be invalidated when data changes, and the application now has an additional operational dependency. *Fix:* batch the queries. Caching is a valid optimization layer, but it should sit above a correctly batched query, not below a loop.

**Pitfall 5: Over-eager loading and fetching far too much** — *The tell:* you applied eager loading to fix N+1, but now a query that used to return ten posts fetches ten posts, ten authors, ten author profiles, ten author subscriber counts, and ten author latest comments — many of which the page does not display. Total data transferred and deserialization time balloon. *Fix:* eager-load only the relationships you actually render. Add a SELECT clause limiting the columns fetched. Consider a projection query (return only the columns you need) rather than loading full ORM objects.

**Pitfall 6: Hash spill to disk on a large hash join** — *The tell:* the plan shows a hash join and EXPLAIN ANALYZE reports multiple hash batches (anything greater than one batch means a disk spill occurred). Query time is much longer than expected for the input sizes. *Fix:* the most common cause is that the build side is larger than the planner estimated. Refreshing statistics so the planner can correctly size the hash join's memory allocation is the first step. If the join is genuinely huge, consider whether a merge join over indexed inputs would perform better, or whether the query can be restructured to reduce the size of the build side.

---

## Terms used

- **Nested loop join** — a join that, for each outer row, looks up matches in the inner input; fast when the outer is small and the inner is indexed, catastrophic when the inner is large and unindexed.
- **Hash join** — a join that builds a hash table from one input (the build side) and probes it with the other (the probe side); strong for large unsorted inputs; requires memory and has startup cost.
- **Merge join** — a join that walks two already-sorted inputs in lockstep; ideal when both sides are sorted (often via index scans); fast but only as free as the sort that precedes it.
- **Join column** — the column(s) on which two inputs are matched; indexing it strongly affects the chosen join strategy.
- **N+1 query** — an application pattern that runs one query to fetch a list and then one more query per item, multiplying round trips.
- **Round trip** — one request/response cycle between the application and the database; reducing round trips is the core N+1 fix.
- **Eager loading** — an ORM technique that loads related data up front in one or two queries to avoid the N+1 pattern.
- **Batching (IN list / join)** — combining many per-row lookups into a single query using a join or an `IN(...)` list.
- **Cardinality** — the estimated number of rows flowing out of a plan node; the planner uses cardinality to choose between join strategies.
- **Estimated rows vs actual rows** — the planner's predicted row count for a node versus the count actually produced; a large gap on a join node's input is the root cause of a bad strategy choice.
- **Sequential scan (full table scan)** — a plan operation that reads every page of a table; when this appears as the inner side of a nested loop, performance is usually catastrophic.
- **Index scan** — a plan operation that uses an index to jump to matching rows; the expected form of the inner input in an efficient nested loop.
- **Query plan** — the tree of operations the database will perform to execute a query, read from the leaves outward.
- **EXPLAIN ANALYZE** — a command that runs the query and reports the actual plan with real row counts and timings; the primary diagnostic tool for join strategy evaluation.
- **Write-side cost (index maintenance)** — the work of updating every index on each insert, update, or delete; the cost you accept when adding a join-column index.
- **Statistics** — sampled metadata about a table's data (row count, value distribution) that the planner uses to estimate cardinality and choose strategies.
- **Stale statistics** — statistics that no longer reflect the current data; a frequent cause of bad cardinality estimates and therefore bad join strategy choices.

---

## Going deeper

**Read:**
- Your database's documentation on join strategies and planner cost parameters. PostgreSQL's documentation has a detailed section on "Planner Method Configuration" that explains the knobs used to enable or disable each strategy — read it once so you know it exists, even if you never touch those knobs in production.
- Your ORM's documentation on eager loading. The chapter on N+1 prevention is usually named "Avoiding N+1 Queries," "Eager Loading Associations," or "Query Optimization." Read it in full, not just the examples.

**Practice:**
- Take a real application endpoint that renders a list page. Turn on query logging. Count the queries fired. If you see N+1, fix it with eager loading, measure the round-trip count before and after, and commit the query-count assertion as a test.
- Find a query in your codebase that joins two tables. Pull its EXPLAIN ANALYZE. Write down the strategy, the estimated vs. actual row counts on both inputs, and whether you consider the strategy a fit. If the inner join column is unindexed, add the index, re-run, and record the before/after timing.

**Bridge to Rung 7 — Statistics, Estimates, and Why the Plan Is Wrong.**
You may have noticed a thread running through this lesson: the planner picked a bad strategy because it had a bad row estimate. A nested loop over a large outer input happens because the planner thought the outer was small. A hash spill happens because the planner thought the build side was small. In both cases, the query plan is wrong not because the strategies are wrong in principle, but because the planner is working from incorrect information about the data.

Rung 7 goes directly into that root cause. You will learn to find the node in a plan where estimated and actual rows diverge most sharply, identify whether the cause is stale statistics, correlated columns, or data skew, and apply the right remedy — whether that is ANALYZE, extended statistics, or a different approach. Every poorly-chosen join strategy you diagnose in this lesson is a row-estimate problem waiting to be fully explained in the next one.
