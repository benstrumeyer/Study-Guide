# L09 — Hunting Slow Queries in Production

> **The loudest complaint is not the biggest drain**: the slow report everyone screams about is rarely your costliest query — the silent, frequent query running ten thousand times an hour is the leak that sinks the ship.

**Tier:** Expert  ·  **Lesson handle:** A ranked list of the top queries by total time (normalized by shape) from your slow-query log or statement-statistics view, the highest-impact one's plan reproduced, and a triage note naming the candidate fix and its blast radius.

---

## Intuition

Picture a hospital emergency department. There is one patient who arrives unconscious — code red, everyone runs, it is dramatic. There are also two hundred patients with low-grade infections sitting in the waiting room, each taking a nurse's time for fifteen minutes. At the end of the shift, the code-red patient occupied the same physician for two hours. The waiting-room patients collectively occupied nurses for fifty hours. If you want to free up the most capacity in that hospital, you do not optimize the code-red workflow. You redesign the triage and treatment pathway for the patients nobody is panicking about.

Database query optimization has the exact same trap. Someone files a ticket: "The quarterly report takes forty seconds!" You drop everything, tune it to five seconds, and everyone applauds. But while you were doing that, the user-activity query your home page fires on every page load — a hundred milliseconds, four million times a day — was silently consuming vastly more of your database server's time. Nobody filed a ticket. Nobody noticed. The server was just a little slower, a little more loaded, headroom a little tighter.

The governing formula is dead simple: **total cost = how slow × how often**. A fifty-millisecond query running one million times accumulates fifty thousand seconds of database work per day. A five-second query running twice accumulates ten seconds. Tune by total cost, not by individual duration, and you will spend your time where it actually matters.

This is the expert shift in mindset. At rungs one through eight, you were given a specific query and told to make it faster. At rung nine, the question is different: out of the thousands of distinct query shapes your application sends to the database, *which ones do you work on first?* Getting that prioritization right is worth more than any individual optimization technique you have learned so far.

---

## What's Actually Happening

### The slow-query log: useful, but biased

Every major relational database has a slow-query log — a mechanism that writes a record to disk every time a statement takes longer than a configured threshold. Set the threshold to, say, two seconds, and every statement that breaches it gets logged with its duration, the text of the query, and usually some execution statistics.

The slow-query log is genuinely useful. It catches outliers. It captures the report that ran forty seconds and the migration that locked a table for three minutes. For the dramatic, individual incidents that do get someone's attention, the slow-query log is where you look first.

But it has a structural bias that makes it dangerous as a *prioritization tool*. It only sees statements that cross the threshold. A query running at ninety milliseconds — well under any reasonable threshold — never appears, no matter how many millions of times it runs. The log systematically underreports the queries that are frequent but individually modest. It overrepresents the queries that are rare but individually dramatic. If you tune by the slow-query log alone, you will tend to work on the wrong things.

Think of it as a fishing net with very wide mesh. Big fish get caught. Small fish swim through. The small fish are most of the biomass.

### The statement-statistics view: the real leaderboard

The better tool — and the one that unlocks expert-level prioritization — is the statement-statistics view. Every major engine maintains a table or view in memory that accumulates per-statement statistics across the life of the server (or since the last reset): how many times has each distinct query shape been executed, what is the total time consumed, the mean time, the minimum, the maximum, I/O counts, and more.

In PostgreSQL the canonical view is `pg_stat_statements`. In MySQL and MariaDB it is the Performance Schema's `events_statements_summary_by_digest` table. In SQL Server it is `sys.dm_exec_query_stats` combined with `sys.dm_exec_sql_text`. The details differ by engine, but the concept is identical: a running ledger, one row per query shape, telling you total time consumed.

This view does not care about thresholds. A query that runs in two milliseconds but fires ten million times will accumulate twenty thousand seconds of total time, and it will be near the top of the leaderboard when you sort by total time. The forty-second report that runs once a week accumulates forty seconds and sits near the bottom. The leaderboard is honest in a way the slow-query log never can be.

The fundamental query you run against this view is simple: sort by `total_time` descending (or the equivalent column name in your engine), and look at the top ten rows. Those are the queries your database has spent the most time on. Everything else is noise by comparison.

```sql
SELECT query, calls, total_exec_time, mean_exec_time
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 15;
```
Sorting by total time, not mean time, is what surfaces the query actually draining the most database capacity.

### Normalizing parameterized queries: why it matters

There is a critical subtlety here. Your application does not send a handful of unique query texts to the database — it sends thousands of parameterized variants of the same handful of shapes. The user-lookup query is logically one shape: `SELECT ... FROM users WHERE id = ?`. But if your application constructs that query without parameterization, it sends a distinct string for every user ID: `WHERE id = 1`, `WHERE id = 2`, `WHERE id = 83921`, and so on. Without normalization, each of those is a separate row in the statistics view.

If the same logical query shape has scattered into a thousand rows, each one has a low call count. None of them appear alarming individually. The actual total — if you summed them all — might be the top entry on the leaderboard, but the scatter hides it completely. This is one of the most common reasons engineers look at the statistics view, see nothing alarming, and conclude "we don't have a problem," when in fact the problem is hiding in plain sight, fragmented across thousands of rows.

The solution is normalization: collapsing all variants of the same shape into a single row by replacing literal values with a placeholder. Most statement-statistics implementations do this for you automatically when your application uses parameterized queries or prepared statements. The engine sees `$1` or `?` and stores one entry per shape. If your application is concatenating literals into SQL strings, you lose this. The fragmentation is both a performance problem (plan cache misses, repeated parse overhead) and an observability problem (you cannot see the real total).

When you are auditing, if you see thousands of rows that look structurally identical but differ only in literal values, that is a signal that the application is not using parameterized queries. Fix that first — it is both a security issue (SQL injection risk) and an observability issue — then re-examine the statistics view once the shapes have consolidated.

### Tools that help: pgBadger, pt-query-digest, and friends

Reading the raw slow-query log is tedious. There are tools designed to parse and aggregate it for you. `pgBadger` (for PostgreSQL), `pt-query-digest` (for MySQL, part of Percona Toolkit), and similar tools will read a slow-query log file, normalize query shapes, sort by total time, and produce a report showing you the top offenders — exactly the ranking you want, but derived from the log rather than the live statistics view.

These tools are particularly useful when you want a historical view — what was slow over the past week — rather than the current accumulated state. They also work on log files you have archived, so you can analyze periods when a problem was happening even after the fact.

The live statistics view and the log-analysis tools are complementary. Use the live view for the always-on leaderboard; use log analysis for historical investigation or when the live view has been reset.

### Reproducing the plan safely

Once you have your top offender — the query shape that has consumed the most total time — your instinct may be to run EXPLAIN ANALYZE on it right now in production. Resist this instinct.

For most read queries, EXPLAIN ANALYZE is safe: it runs the query and measures it, but the results are discarded (for SELECTs). The concern is not correctness but *load*. If the query is already your most expensive, running it again under full production load to produce a plan adds more fuel to the fire you are trying to put out. On a large table with full table scans and no usable indexes, EXPLAIN ANALYZE can take minutes and consume substantial I/O.

The right approach is to reproduce on a representative dataset away from the production hot path. This might be a read replica, a staging environment that was recently refreshed from production data, or a clone of the production database. The dataset needs to be representative in size and distribution — a ten-row development database will not reveal the same plan as a hundred-million-row production table. This ties directly back to rung 7: parameter sensitivity means the plan you see with a typical parameter value may differ dramatically from the plan that is actually running on production. Use a realistic dataset and realistic parameter values.

If a replica or staging environment is truly not available and you must run on production, run EXPLAIN (without ANALYZE) first to see the estimated plan without executing the full query, then schedule the EXPLAIN ANALYZE for a low-traffic window.

When you run the plan, pay attention to which parameters you use. If the query is `WHERE status = ?` and in production it is almost always called with `status = 'active'` (ninety-five percent of rows), run it with that value. If it is also called with `status = 'archived'` (two percent of rows) and you have heard reports of slowness there, run it with that too. Parameter-sensitive plans mean one shape can behave very differently for different parameter values.

### The triage decision: mapping the problem to a rung

Once you have the plan in front of you, the question is: what category of problem is this? Every fix you know maps back to an earlier rung of this ladder.

**Sequential scan on a large table with a selective predicate.** The query has a WHERE clause that should eliminate most rows, but the plan is doing a full table scan. This is a missing index problem — rung 3 or rung 5 depending on whether a composite or covering index is needed.

**Predicate that wraps the column in a function.** The query is not sargable. The predicate is `WHERE LOWER(email) = ?` or `WHERE YEAR(created_at) = ?`. An index exists on the column but cannot be used. This is a sargability problem — rung 4.

**Large divergence between estimated and actual rows.** The plan looks reasonable on paper, but the node that feeds the join has estimated ten rows and is actually producing ten thousand. The downstream join strategy is wrong as a result. This is a statistics problem — stale statistics, correlated columns, or data skew — rung 7.

**N+1 pattern in the application.** The statistics view shows a very simple query — `SELECT * FROM orders WHERE id = ?` — with a call count in the millions. The query itself is fast, but the total time is enormous because the application is running it once per item in a list. This is the N+1 trap — rung 6.

**Slow pagination.** The query is `SELECT ... ORDER BY created_at LIMIT 20 OFFSET 500000`. The offset is enormous and the query scans and discards half a million rows. This is a pagination problem — rung 8.

**Already optimal.** The plan is reasonable, statistics are accurate, the query is sargable, there is no N+1, the shape is efficient. Sometimes the honest conclusion is that this query is as fast as its access pattern allows, and the real fix is upstream of the query: caching the result, precomputing it as a materialized view or rollup, or reconsidering whether this data needs to be queried on the hot path at all. This is the upstream fix — rung 10.

### Blast radius: the cost of the fix

Identifying the candidate fix is only half the triage. The other half is understanding what the fix will *break* or *cost*. This is the blast radius.

**Index additions** are the most common fix and have the most predictable blast radius: every write to the indexed table — every INSERT, UPDATE, or DELETE touching any indexed column — now has to update that index. On a write-heavy table, adding a wide covering index can meaningfully increase write latency and replication lag. Measure the write rate to that table before adding an index. An index that saves two hundred milliseconds per read on a table receiving ten thousand writes per second might hurt more than it helps if those writes are latency-sensitive.

**Query rewrites** have the smallest blast radius. You are changing one query shape. The risk is that you introduce a logic error or that the rewritten form has worse performance in edge cases. It does not affect any other query or any writes.

**Statistics refreshes** have a medium blast radius. Running ANALYZE updates the statistics for the table. This is generally safe, but it can cause the planner to choose a different plan for *other* queries against that table — sometimes a better plan, occasionally a worse one. In a system where you have been carefully tuned and you know which plans to expect, a statistics refresh can unexpectedly regress a query you were not touching. This is rare but not unheard of. On the other hand, stale statistics are usually actively harmful, and the cure is almost always worth the risk.

**Schema changes** (adding or removing columns, changing types, splitting tables) have the largest blast radius. They touch the application code, possibly ORMs, possibly replicas, possibly other services querying the table. Treat these with the same care as a production deployment.

The triage note you produce as the artifact for this lesson is not just "fix: add index." It is: "fix candidate: add index on `(user_id, created_at)` to support covering scan; blast radius: `orders` receives approximately X writes/second, index maintenance will add Y% write latency per write path — acceptable/investigate further."

---

## The Workflow (Copy This)

**Step 1: Query the statement-statistics view, sorted by total time descending.**

Filter to queries against your application's database. Exclude maintenance queries, replication queries, and any administrative statements that are not application traffic. Take the top fifteen to twenty rows. You are building the ranked list.

**Step 2: Check for normalization fragmentation.**

Scan the list for rows that look structurally identical but differ only in embedded literal values. If you see this, it means parameterized queries are not being used. Group them manually for now, and add "migrate to parameterized queries" to your backlog as a first-class task.

**Step 3: Compute or verify the total-time ranking.**

Your statistics view should already sort by total time. If it sorts by mean time, add a computed column: `total_calls * mean_time`. The ranking may surprise you. Write it down explicitly — you want a document you can share and revisit, not just a query result.

**Step 4: Pick the top offender.**

The query shape at the top of your total-time ranking is your target. Note: its call count, its mean time, its total accumulated time (or percentage of total database time if your view provides that), and the raw normalized query text.

**Step 5: Find realistic parameter values.**

Look at your application code or your APM tool (application performance monitoring) to understand what values this query is typically called with. For a user lookup, it is an active user ID. For a status filter, it is the most common status value. Atypical parameter values matter too — note those separately.

**Step 6: Reproduce the plan on a representative dataset.**

On a replica, staging, or development environment with production-scale data, run EXPLAIN ANALYZE with the representative parameter values. Read the plan from the leaves. Find the node where the most time is spent. Look at estimated rows versus actual rows — a large divergence signals a statistics problem. Look for sequential scans on large tables. Look for high loop counts in nested loops.

**Step 7: Categorize the problem.**

Which rung does this fit? Missing index (rung 3/5)? Non-sargable predicate (rung 4)? Bad statistics (rung 7)? N+1 (rung 6)? Offset pagination (rung 8)? Already optimal / needs an upstream fix (rung 10)?

**Step 8: Draft the triage note.**

Write: the fix candidate, the expected mechanism of improvement, and the blast radius. Include the write rate on the affected table if the fix involves an index. This is the document you bring to a code review or a team discussion before touching production.

**Step 9: Test the fix on the representative dataset.**

Apply the candidate fix in staging. Run EXPLAIN ANALYZE again. Confirm the plan changed in the direction you expected. Run the query repeatedly and measure actual duration — not just the plan, the real elapsed time. Compare to your baseline.

**Step 10: Apply to production in a low-traffic window, then re-measure.**

After the fix is live, let the statistics view accumulate for at least one full traffic cycle (a day, or a week for weekly-pattern workloads). Then pull the ranking again. Did the query drop in the rankings? Did total time fall? That is your evidence of success.

---

## Produce the Artifact

```
## Query Optimization Triage — [Date] — [Database/Schema]

### Statement-Statistics Ranking (top N by total time)

| Rank | Query shape (normalized)                          | Calls     | Mean (ms) | Total (s) | % of total |
|------|---------------------------------------------------|-----------|-----------|-----------|------------|
| 1    | SELECT ... FROM orders WHERE user_id = ? ORDER BY | 4,200,000 | 48        | 201,600   | 34%        |
| 2    | SELECT ... FROM sessions WHERE token = ?          | 9,800,000 | 12        | 117,600   | 20%        |
| 3    | SELECT ... FROM products JOIN categories ...      | 85,000    | 920       | 78,200    | 13%        |
| 4    | ...                                               |           |           |           |            |

Notes on normalization: [any fragmented shapes found and how they were grouped]

---

### Top Offender: Deep Dive

**Query shape (normalized):**
SELECT o.id, o.total, o.created_at
FROM orders o
WHERE o.user_id = ?
ORDER BY o.created_at DESC
LIMIT 20 OFFSET ?

**Call count:** 4,200,000 / day
**Mean duration:** ~48ms
**Total accumulated time:** ~201,600s / day

**Representative parameters used for plan reproduction:**
- user_id: [active user with ~200 orders — typical case]
- offset: 0 (most common), 1000 (representative deep page)

**Plan summary (from replica, EXPLAIN ANALYZE):**
- Node of most time: Sequential scan on orders (est. 12 rows, actual 8,400 rows)
- Root cause: Missing index on (user_id, created_at); predicate not served by existing index
- Secondary issue: Large OFFSET at page 50+ causes scan of thousands of discarded rows

**Problem category:** Missing composite/covering index (rung 5) + offset pagination (rung 8)

---

### Triage Note

**Fix candidate A:** Add index on orders(user_id, created_at DESC) — eliminates the sequential scan, converts ORDER BY to an index scan, removes the need to sort.

**Fix candidate B (follow-on):** Replace OFFSET pagination with keyset pagination on (user_id, created_at, id) — eliminates scan of discarded rows at depth.

**Blast radius (Fix A):**
- orders table receives approximately [X] writes/second (inserts + updates + deletes)
- Index maintenance adds one additional b-tree update per write to this table
- Write path impact: [assess against SLA — acceptable / investigate further]
- Other queries against orders: [list any that might be affected by statistics refresh]

**Blast radius (Fix B):**
- Application-side change to pagination cursor; no schema change beyond the index above
- Any client storing page numbers for bookmarks will need migration

**Recommended action:** Apply Fix A in [window]; measure total time after one traffic cycle; schedule Fix B for next sprint.

---

### Remaining top queries

[Brief notes on ranks 2–N: category, quick fix assessment, priority order]
```

---

## Pitfalls

**Pitfall 1: Chasing the slowest query instead of the costliest.**

The tell: you are sorting the statistics view by `mean_time` descending and working on whichever single query has the highest individual duration. You tune it from thirty seconds to three seconds and feel productive, but the total database time barely moves.

Fix: always sort by total time (`calls * mean_time`), not by mean alone. The most dramatic individual numbers are almost never the biggest drains. Build the habit of computing the ranking before touching anything.

**Pitfall 2: Not normalizing — the real hog hides in fragmentation.**

The tell: you look at the statistics view and see thousands of rows, none individually alarming, and conclude there is no major bottleneck. The application is not using parameterized queries, so every distinct literal value produced a separate row, and the true total is scattered invisibly across them.

Fix: look for structural patterns in the query texts. If you see hundreds of rows that differ only in a WHERE clause literal, group them manually for this analysis and add parameterization to the application backlog immediately. After parameterization is deployed, the statistics view will collapse them into one row, and the true total will become visible.

**Pitfall 3: Reproducing on a tiny dev dataset that hides the problem.**

The tell: you run EXPLAIN ANALYZE on your local development database with two hundred rows in the orders table and see an index scan — everything looks fine. You deploy without a fix. Production still grinds.

Fix: the plan the planner chooses depends heavily on table size and data distribution. With two hundred rows, a sequential scan and an index scan are nearly equivalent and the planner may pick either. With ten million rows, the difference is catastrophic. Always reproduce plans against a dataset that is at minimum the same order of magnitude as production. Read replicas exist partly for this purpose.

**Pitfall 4: Load-testing queries against production.**

The tell: to get a "realistic" measurement, you run your EXPLAIN ANALYZE (or a loop of the query) directly against the production primary server during business hours. Latency spikes. Users notice. Your manager pings you.

Fix: production primary is off-limits for exploratory query analysis. Use a replica for reads. Use a clone or staging environment refreshed from production for write-path analysis. If you must operate on production, use EXPLAIN (without ANALYZE) to see the plan without executing it, and schedule actual measurement for the lowest-traffic window.

**Pitfall 5: Adding a wide covering index whose write blast radius outweighs the read win.**

The tell: the query reads eight columns. You add a covering index on all eight columns so the query becomes an index-only scan. Read latency drops by eighty percent. Two weeks later you notice write throughput on that table has fallen and replication lag has grown, because the index is very wide and every insert or update must maintain it.

Fix: measure the write rate to the table before adding wide indexes. On read-heavy tables (many reads, few writes) a wide covering index is often a clear win. On write-heavy tables the calculus changes. Consider whether a narrower index — not covering, just selective — gives most of the read benefit at a fraction of the write cost. Profile the write path in staging before deploying.

**Pitfall 6: Ignoring the impact of a statistics refresh on other query plans.**

The tell: you run ANALYZE on the orders table to fix stale statistics for your top offender. The top offender improves. Forty-eight hours later, a support ticket arrives: the invoicing query (which you did not touch) started choosing a different plan and is now three times slower.

Fix: when you refresh statistics on a heavily-queried table, monitor the plans of other queries against that table for at least one traffic cycle afterward. Capture the before-state of your critical query plans with EXPLAIN before refreshing, so you have a baseline to compare against. If a regression appears, investigate whether extended statistics or a plan hint can stabilize the affected query. Statistics refreshes are almost always net positive, but they are not zero-blast-radius.

---

## Terms Used

- **Slow-query log** — a log of statements that exceed a configured duration threshold; captures individual outliers but is structurally biased toward rare, slow queries and cannot see frequent, modest ones.

- **Statement-statistics view** — the engine's cumulative per-statement statistics table (e.g., `pg_stat_statements` in PostgreSQL), which accumulates call counts and total time across all executions and is the primary tool for total-cost ranking.

- **Total time (calls × mean cost)** — the ranking metric that surfaces the costliest queries: the product of how many times a query shape has run and how long it took on average; the correct sort key for prioritization.

- **Query normalization** — the process of grouping parameterized queries of the same shape (identical structure, different literal values) into one entry for ranking; happens automatically when the application uses parameterized queries or prepared statements.

- **Blast radius** — the scope of side effects a fix carries: an index slows all writes to a table, a rewrite touches one query, a statistics change can shift other plans, a schema change may affect multiple services.

- **Baseline** — a recorded measurement of a query's performance before any change, used to judge whether an optimization helped; without a baseline, you cannot know if your fix made a difference.

- **Parameter-sensitive plan** — a cached plan that is good for typical parameter values but wrong for an atypical one; relevant when reproducing a plan, because different parameter values may produce entirely different plans.

- **EXPLAIN** — the command that shows the query plan the database intends to use, with the planner's pre-run estimates; safe to run on production because it does not execute the query.

- **EXPLAIN ANALYZE** — the command that actually runs the query and reports the real plan with measured row counts and timings; informative but adds load, so run on a replica or staging environment when possible.

- **Estimated rows vs actual rows** — the planner's predicted row count for a plan node versus the count actually produced; a large divergence signals a broken statistical model, pointing to stale statistics, correlated columns, or skew (rung 7).

- **Stale statistics** — statistics that no longer reflect the current data because the data changed substantially since the last analyze; a frequent cause of bad plan estimates and the wrong join strategy.

- **N+1 query** — an application pattern that runs one query to fetch a list and then one more query per item; identified in the statistics view by a very high call count on a simple lookup query (rung 6).

- **Sargable** — describes a predicate that can be served by an index range scan; a non-sargable predicate (function-wrapped column, type mismatch, leading wildcard) defeats an index even if one exists (rung 4).

- **Covering index** — an index that includes every column a query reads, enabling an index-only scan; powerful for read performance but increases write-side maintenance cost (rung 5).

- **Write-side cost (index maintenance)** — the work of updating every index on each insert, update, or delete touching its columns; the primary blast radius of adding an index.

- **Offset pagination** — paging with LIMIT and OFFSET, which scans and discards all skipped rows and degrades as the offset grows; the signal is a high-offset query appearing in the statistics view (rung 8).

- **Keyset (seek) pagination** — paging by remembering the last row's sort key and seeking past it, staying fast at any depth; the correct replacement for offset pagination on deep lists (rung 8).

- **Upstream fix** — a remedy outside the query itself — caching, precomputing, or removing the query from the hot path entirely — for when the query is already as fast as its shape allows (rung 10).

- **Optimization loop** — the disciplined cycle of baseline, hypothesis, one change, re-measure, keep or revert; the subject of rung 10.

---

## Going Deeper

**Read:**

- The documentation for your engine's statement-statistics facility in depth: understand every column your statistics view provides, especially I/O counters (shared blocks hit vs shared blocks read), which tell you how often the query is hitting the buffer pool versus going to disk. A query with a low mean time but a very high blocks-read count is a candidate for cache pressure investigation.

- The documentation for your log-analysis tool of choice. If you are on PostgreSQL, read about `pg_stat_statements` reset behavior — the view accumulates until manually reset or the server restarts, so the "total time" column reflects all history since the last reset. Understand when your team resets it (ideally: after each major optimization campaign, to start a clean baseline).

**Practice:**

- Pull the statement-statistics view from a real application you have access to and produce the ranked artifact. If you have never done this, the first time is always illuminating — there is almost always a surprise in the top five.

- For each of the top five queries, categorize the problem (rung 3/4/5/6/7/8/upstream) without running the plan — just from the query text and call count. Then run the plan and see if your categorization was right. This builds intuition for recognizing problem patterns from query shape alone.

- Deliberately fragment a statistics view in a test environment by running the same query with concatenated literals instead of parameters. Watch how the ranking obscures the true total. Then switch to parameterized queries and watch the rows collapse into one. See it once and you will never forget what fragmentation looks like.

**Bridge to rung 10:**

You now know how to find the right queries and triage their problems. What you do not yet have is a *system* for doing this reliably, repeatably, and without regressing. Rung 10 is about turning what you have done in this lesson into a discipline: baselining before you touch anything, forming a plan-grounded hypothesis, making exactly one change at a time, measuring the result against the baseline, and keeping or reverting based on evidence rather than intuition. The hunt you conducted in this lesson is a single iteration of that loop. Rung 10 teaches you how to run the loop indefinitely, as a team, without drift.
