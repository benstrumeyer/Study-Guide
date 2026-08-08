# Rung 10 — A Repeatable Optimization Discipline

> **The scientific method beats folklore**: change one variable, measure before and after, then conclude — or you will never know what actually worked.

**Tier:** Master  ·  **Lesson handle:** A short written case study of one full optimization loop on a real query — baseline, hypothesis, single change, re-measure, keep-or-revert — including one query judged already optimal and the upstream fix recommended instead.

---

## Intuition

Picture a mechanic who has been handed a car that stumbles at highway speed. The fuel filter looks dirty, so they swap it. While the car is apart they also notice a cracked vacuum hose, so they replace that too. The spark plugs look old, so out they come. The timing belt is due anyway, so they change it. All four things happen on the same afternoon.

They start the car. It purrs. The customer drives away happy.

Three weeks later the car stumbles again. The mechanic has no idea where to start. Did the original problem come back, or was it always a different part? Which of the four changes actually fixed the stumble? Which ones were wasted time and money? The next failure is just as mysterious as the first because no controlled experiment was ever run. The mechanic learned nothing durable, just performed a ritual.

Database optimization done as a ritual looks the same. You add three indexes, rewrite two queries, bump a configuration setting, and the dashboard goes green. Six months later a new slow query arrives and you are back at zero — no mental model, no evidence about what the database actually responded to, no playbook for the next team member who inherits the codebase.

The alternative is not harder. It is more disciplined. You make one change, measure before and after, and keep or revert on evidence. Over time you accumulate a personal and institutional record of what the database responded to and why. The loop itself — baseline, hypothesis, one change, re-measure, keep or revert — is the skill. Everything in rungs one through nine was vocabulary for forming a good hypothesis. This rung is the grammar that makes the vocabulary useful.

---

## What's actually happening

### The loop in detail

Every optimization engagement, whether it takes ten minutes or three weeks, should travel the same five-station circuit.

```mermaid
stateDiagram-v2
    [*] --> Baseline
    Baseline --> Hypothesis: plan and stats read
    Hypothesis --> OneChange: single testable prediction
    OneChange --> Remeasure: same protocol as baseline
    Remeasure --> Decision
    Decision --> Baseline: revert, evidence was ambiguous
    Decision --> [*]: keep, improvement confirmed
```
*The loop only advances on evidence — a reverted change sends you back to the baseline, not forward.*

**Station 1: Measure the baseline.**
A baseline is a recorded, reproducible measurement of the query's current behavior before you touch anything. "Reproducible" is the operative word. A single cold-cache timing is nearly worthless because the first execution reads from disk while the second runs from the buffer pool — the numbers can differ by an order of magnitude on the same hardware. Run the query several times on a representative dataset, discard the obvious cold-cache outlier, and record a stable range. Note the median and the worst case. Write it down — not in your head, in a document or comment. The number you cannot recall a week later might as well not exist.

The baseline should include the EXPLAIN ANALYZE output (or your engine's equivalent), not just the wall-clock time. You want the plan node that dominates cost and the estimated versus actual row counts at that node. If the estimates are badly wrong, the baseline is also a forecast of where the planner is going to mislead you.

**Station 2: Form a hypothesis from the plan and statistics.**
A hypothesis is a specific, falsifiable statement grounded in the plan or in statistics — not a hunch. "This query is slow because it is doing a sequential scan on the orders table while filtering on status='pending', and only a small fraction of rows have that status, so an index on status would drop the scan cost substantially" is a hypothesis. "It probably needs an index" is not.

Good hypotheses name the exact plan node causing the trouble, explain why that node is expensive (wrong strategy, wrong row estimate, missing index, bad join order), and predict what a single concrete change will do. If you cannot form a hypothesis, you are not done reading the plan. Go back to rung 2 and rung 7. The plan always tells you something; stale statistics sometimes lie to the plan, but that lie is itself a findable cause.

**Station 3: Make exactly one change.**
One change. Not two. Not a "small cleanup" alongside the main fix. The discipline here is absolute because the measurement at station 4 is only interpretable if the experimental variable is isolated. If you add a composite index and also rewrite the WHERE clause for sargability in the same step, you cannot know which change caused the improvement. You also cannot know whether the rewrite hurt anything. Changing one thing means the next measurement tells you something true.

What counts as one change? Adding a single index is one change. Rewriting one predicate for sargability is one change. Refreshing statistics is one change. Adding a materialized view is one change. Changing the pagination strategy from offset to keyset is one change. Restructuring a query to eliminate an N+1 is one change (though it touches the application layer — still one conceptual intervention).

**Station 4: Re-measure against the baseline.**
Run the same measurement protocol you used at station 1. Same query, same parameter values, same hardware (or as close as production-mirroring allows), same warm-up procedure, same number of repetitions, same recording of median and worst case. Compare the two distributions. Is the improvement large enough to be real, or is it within the noise of normal variance?

This last question deserves respect. If you recorded a baseline of "roughly 200 ms" and the post-change measurement is "roughly 180 ms," you have not confirmed a ten-percent improvement; you have confirmed that the numbers are close. A genuine improvement at the master level is something you can reproduce consistently across multiple runs and explain mechanically — the index reduced the scan rows from 2 million to 400, and the timing dropped from 210 ms median to 18 ms median. That is a result. Twenty milliseconds of shaved variance is noise.

**Station 5: Keep or revert on evidence.**
If the re-measurement shows a clear, reproducible improvement that justifies the write-side or maintenance cost of the change, keep it and write a brief record of what you did and why. If the re-measurement is ambiguous or shows no improvement, revert the change. Revert completely — do not leave an index in place "just in case." An unused index is not free; it adds write-path cost on every insert and update, occupies storage, and clutters the next person's understanding of the schema. Index sprawl is one of the slowest-building disasters in a production database.

The revert is not a failure. It is evidence. It tells you your hypothesis was wrong, which means your mental model was wrong, which means you need to re-examine the plan and statistics more carefully before forming the next hypothesis. The loop starts again at station 2.

### Why one change at a time matters so much at the team level

Solo engineering is one thing; team engineering is another. On a team, multiple people may be forming hypotheses about the same slow query simultaneously. "We added these four things last sprint and now it's fast" is not a defensible statement to a colleague who wants to understand the system or to an on-call engineer who needs to understand why removing an index broke something six months from now. The optimization loop produces a record that the team can read. That record has to have one change per measurement pair or it does not convey understanding.

There is also the blast-radius calculation. Every change you make to a production database has a blast radius — an index slows writes on every row affected by the indexed table, a rewrite changes behavior for every caller of that query shape, a stats refresh can shift the plans of other queries that touch the same table. You want to know exactly which change caused which downstream effect. One change at a time is the only way to know.

### Synthesizing the whole ladder

When you sit down with a slow query in hand and a mandate to fix it, the nine rungs below this one give you the diagnostic vocabulary. The discipline of the loop is the grammar. Here is how the vocabulary maps to the diagnostic tree:

- **Is the measurement itself trustworthy?** (Rung 1.) Cold cache, wrong environment, or wrong query shape can make a fast query look slow. Establish a stable baseline before drawing any conclusions.
- **Can you read the plan?** (Rung 2.) Find the dominant cost node. Distinguish estimated from actual rows. If actuals wildly exceed estimates, statistics are likely the culprit (Rung 7).
- **Is a useful index simply missing?** (Rung 3.) A sequential scan on a large table with a selective predicate is the most common and most obvious optimization opportunity. One single-column index is often the entire fix.
- **Are the predicates sargable?** (Rung 4.) Functions wrapped around columns, implicit type mismatches, and leading wildcards prevent index use silently. The plan reads as a sequential scan even though an index exists. Fix the predicate before adding more indexes.
- **Is a composite or covering index the right shape?** (Rung 5.) When a query filters on multiple columns or reads columns beyond the filter, a covering index eliminates the table fetch entirely. The leftmost-prefix rule determines whether your composite index will be used at all.
- **Is there an N+1 in the application layer?** (Rung 6.) The database may be executing each individual query perfectly; the problem is that the application is running thousands of them. No index fixes an N+1. The fix is batching or eager loading.
- **Are the plan estimates trustworthy?** (Rung 7.) Stale statistics, correlated columns, and severe data skew can all mislead the planner into choosing a wrong join strategy or scan type. The fix is an analyze, extended statistics, or a rewrite that forces the right plan shape.
- **Is the access pattern fundamentally expensive?** (Rung 8.) Deep offset pagination, repeated large aggregations, and wide fan-out reads have structural costs that no index can fully eliminate. The fix is keyset pagination, a materialized view, or a summary rollup — each with its own freshness cost that must be accepted deliberately.
- **Is this query even the right target?** (Rung 9.) A query you can see in the slow-query log might not be the one costing the most total time. Frequency times per-call cost is the ranking metric. Fix the highest-total-cost query, not the most dramatic single trace.

A master-level engineer runs through this tree as a mental checklist before forming a hypothesis. The first plausible-looking fix is not necessarily the right one. A covering index on a query whose real problem is an N+1 in the ORM will reduce latency by fifteen percent and leave the fundamental problem untouched.

### Always weigh the write path

Every index is a tax on writes. Every materialized view is a tax on writes (or a tax on freshness if you accept staleness). Every summary rollup is a tax on writes. A covering index that drops a reporting query from four seconds to forty milliseconds is unambiguously worth it on a table that receives ten inserts per minute. The same index on a table that receives fifty thousand inserts per second may cause more total harm than good, because the write throughput is the bottleneck and the reporting query runs once an hour.

Before you keep any index or denormalization, ask: what is the write rate on this table? How many indexes already exist on it? How much of the write path is already spent on index maintenance? The answer changes the cost-benefit calculation. This is not a reason to avoid indexes — it is a reason to weigh them carefully and revert the ones that do not pay for themselves.

### The ceiling: when the query is already optimal

Some queries are as fast as their shape allows. You have read the plan, the indexes are appropriate, the statistics are fresh, the predicates are sargable, the join strategy is correct, and the query still takes two seconds. This is where the discipline demands intellectual honesty.

The real fix is upstream. "Upstream" means outside the query. A few categories:

**Schema change.** The query is expensive because the data model forces a multi-table join that reconstitutes what is logically one thing. The fix is to model the data differently so the query becomes simple. Schema changes are expensive to make but sometimes the only real answer.

**Different access pattern.** The application is asking the database to do something that the relational model is not designed to do efficiently — for example, walking a graph of arbitrary depth or doing full-text search across millions of large documents. The fix might be a dedicated graph database or a search engine for that access pattern, not a better index.

**A cache in front of the database.** The query is already fast but it runs ten thousand times per second on the same handful of rows. The fix is to cache the result at the application layer and invalidate on write. Asking the database to execute the same query ten thousand times per second is wasting resources regardless of how fast each execution is.

**Not querying on the hot path.** The query is triggered by user interactions on the critical path of the application. Maybe it does not need to be. A background job can precompute the result and write it to a cheap lookup table. The user request then reads one row, not a complex join.

Recognizing the ceiling is a skill that takes time to develop. The tell is when you have applied every diagnosis from the ladder, the plan is as tight as it can be, and the time is still dominated by the irreducible work of reading and joining the data. At that point, saying "this query cannot be faster; we need to change the access pattern" is more useful than adding a sixth index.

### Leading a team effort

At the master level, optimization is usually not a solo activity. You are presenting findings to other engineers, justifying changes to stakeholders, and training less-experienced colleagues. The discipline of the loop makes you a credible authority because you have evidence, not opinion.

A few principles for team-level optimization work:

**Prioritize by total cost, not by drama.** The query that occasionally spikes to thirty seconds in a trace is memorable. The query that takes sixty milliseconds but runs two million times per day costs more total time. Work from the statement-statistics view and the slow-query log ranking (rung 9), not from whoever filed the loudest ticket.

**Defend each decision with before/after numbers.** "I believe this index will help" is not a sufficient argument for adding a permanent structural change to a production database. "The baseline on this query was 340 ms median; after adding this index it is 22 ms median, confirmed across ten runs; the write rate on this table is low enough that the maintenance cost is acceptable" is a sufficient argument.

**Avoid heroics.** The engineer who disappears over a weekend and returns with a rewritten ORM that "should be faster" has produced something unmeasurable and unmaintainable. Every optimization should be small enough to be reverted in five minutes, measured before and after, and explained to a colleague in three sentences.

**Confirm version-specific behavior.** Query planners evolve across engine versions. A plan shape that was correct for one version may produce different behavior after a major upgrade. An optimization that worked because of a specific planner quirk may stop working after the next upgrade. When you encounter a surprising plan or rely on a specific behavior, confirm it against your engine's current documentation rather than trusting memory or blog posts from earlier versions.

---

## The workflow (copy this)

Use this checklist for every optimization engagement. It takes under five minutes for simple cases and scales to multi-day investigations by repeating steps 2–5.

1. **Identify the target query.** Rank by total time (calls × mean cost) from your engine's statement-statistics view or slow-query log. Pick the highest-cost query you can actually change.

2. **Capture the baseline.** Run the query multiple times under representative conditions (warm cache after the first run). Record the plan with EXPLAIN ANALYZE (or your engine's equivalent), the median wall-clock time, and the worst-case time. Write these down in a document, ticket comment, or pull-request description.

3. **Read the plan.** Identify the dominant cost node. Check estimated versus actual row counts at that node. If estimates are badly wrong, add "stale stats / correlated columns / skew" to your list of candidate causes before anything else.

4. **Form one hypothesis.** State specifically: which node is the problem, why it is expensive, and what single change will test the hypothesis. If you cannot form a specific hypothesis, re-read the plan and consult rungs 2–9 of this guide.

5. **Make one change.** One. If you catch yourself making a "quick cleanup" at the same time, stop and defer it.

6. **Re-measure against the baseline.** Same protocol as step 2. Compare median and worst-case. Is the difference consistent across multiple runs? Can you explain it mechanically from the plan change?

7. **Keep or revert.** If the improvement is real and the write-side cost is acceptable, keep the change and record the result. If the improvement is absent or ambiguous, revert completely and return to step 3 with the new information.

8. **Check the blast radius.** After a successful change, verify that the write path on the affected table has not degraded and that other queries on the same table have not regressed. A brief re-run of the statement-statistics baseline for related queries is sufficient.

9. **Document the result.** One paragraph: what the baseline was, what hypothesis you formed, what change you made, what the post-change measurement showed, and what you kept or reverted. This is the case study artifact this rung asks you to produce.

---

## Produce the artifact

The case study is a short written record of one full optimization loop. It should fit in a single ticket comment, a pull-request description, or a section of a runbook. Use this template:

```
## Optimization case study — <query description or ticket ID>

### Baseline
- Query: <one-sentence description of what the query does>
- Plan dominant node: <node type, table, strategy>
- Estimated rows at dominant node: <number>
- Actual rows at dominant node: <number>
- Median execution time (warm): <X ms>
- Worst case (warm): <X ms>
- Recorded: <date, environment>

### Hypothesis
The query is slow because <specific node> is performing a <strategy> on <table>
while <explain why that is expensive>. A <specific change> should <predict outcome>
because <mechanical explanation>.

### Change made
<One sentence describing the single change: added index X on table Y columns (a, b);
or: rewrote predicate to sargable form; or: refreshed statistics; etc.>

### Re-measurement
- Median execution time (warm): <X ms>
- Worst case (warm): <X ms>
- Plan dominant node after change: <node type, strategy>
- Estimated rows: <number>  Actual rows: <number>

### Decision
KEPT / REVERTED

Rationale: <one or two sentences explaining the decision in terms of the numbers>.

### Write-path check
Write rate on affected table: <low / medium / high>
Existing index count on table before change: <N>
Observed write regression: <none / description>
Other query regressions: <none / description>

---

### Bonus entry: query judged already optimal

Query: <description>
Conclusion: The plan is as tight as it can be given the current schema and data volume.
Upstream fix recommended: <cache the result at the application layer / change the
access pattern to use X / precompute in a background job / schema change to Y> because
<one-sentence rationale>.
```

The "bonus entry" at the bottom is not optional for the rung-10 artifact. You must include at least one query you diagnosed and judged already optimal, and name the upstream fix you would recommend instead. This is the distinction between a practitioner who can make queries faster and a master who knows when the database is not the right place to fix the problem.

---

## Pitfalls

**Pitfall 1: Changing multiple things at once.**
The tell: you add an index, rewrite a predicate for sargability, and bump a planner configuration setting in the same session, then call it a win when the query speeds up.
Fix: The three-part rule — write down what you are about to change, stop if the list has more than one item, defer the others. If you are under time pressure and make multiple changes at once, note it explicitly in the case study as "uncontrolled experiment" and plan a follow-up pass to isolate each variable.

**Pitfall 2: Declaring victory on a warm-cache fluke.**
The tell: you run EXPLAIN ANALYZE once after making a change and the time is dramatically lower. You commit the index and move on.
Fix: Run the query multiple times after each measurement phase. Discard the first cold-cache run (or explicitly label it as a cold measurement). Record the median of at least three warm runs. If the numbers vary widely, your test environment is not stable enough to produce reliable results.

**Pitfall 3: Optimizing a query whose real fix is upstream.**
The tell: you spend two hours tuning a query that joins five tables and still cannot get it under a second, because the real problem is that the application is calling it a thousand times per minute on data that changes once per hour.
Fix: Before forming a hypothesis about the plan, ask "is this query being called from the right place in the right way?" If the answer is no — if a cache, a materialized view, a schema change, or a different access pattern would eliminate the query entirely — say so explicitly and escalate to the person who owns the access pattern. A fast version of the wrong query is still the wrong query.

**Pitfall 4: Ignoring the write cost of a read win.**
The tell: you add a covering index with four columns and the reporting dashboard speeds up dramatically, but a week later you notice that your batch import job has slowed by forty percent and the on-call team is getting write-latency alerts.
Fix: Before finalizing any index addition, look up the write rate on the affected table and count the existing indexes. Estimate whether the write-side cost is acceptable. For high-write tables, consider whether a partial index (covering only the hot subset of rows) achieves enough of the read improvement while limiting the write-path tax.

**Pitfall 5: Not reverting changes that did not help (index sprawl).**
The tell: over eighteen months of optimization work, the orders table accumulates eleven indexes, several of which were added during investigation passes and never removed. Write performance has quietly degraded. Nobody is quite sure which indexes are actually used.
Fix: The optimization loop explicitly requires a "keep or revert" decision. Revert means actually dropping the index (or removing the configuration change, or un-applying the schema change). An unused or marginally helpful index is not neutral; it is a liability. After any investigation period, audit the changes you made and remove anything that did not show a clear, reproducible improvement.

**Pitfall 6: Over-trusting a one-time measurement.**
The tell: you run a benchmark in a staging environment that has ten thousand rows, confirm the improvement, deploy to production where the table has fifty million rows, and discover the query is slower than before because the covering index you added is now wider than the table scan on a dataset this large.
Fix: Measure in an environment that matches production in data volume and cardinality, or explicitly qualify your conclusions as "tested on X rows; re-verify in production." Scale affects the optimizer's cost model in non-obvious ways. The confirmation measurement after deployment to production should be part of the workflow for any significant change.

---

## Terms used

- **Baseline** — a recorded measurement of a query's performance before any change, used as the reference point for judging whether an optimization helped.
- **Optimization loop** — the disciplined cycle of baseline, hypothesis, one change, re-measure, keep or revert; the core skill this rung teaches.
- **Hypothesis (plan-grounded)** — a specific, testable explanation of why a query is slow, drawn from its plan and statistics, that a single change will test.
- **EXPLAIN ANALYZE** — a command that runs the query and reports the actual plan with real row counts and timings; the primary tool for baseline capture and plan diagnosis.
- **Estimated rows vs actual rows** — the planner's predicted row count for a node versus the count actually produced; a large gap is the primary signal that statistics are misleading the planner.
- **Warm cache vs cold cache** — whether the pages a query needs are already in memory (warm, fast) or must be read from disk (cold, slow); the reason a single timing is unreliable.
- **Blast radius** — the scope of side effects a change has: an index slows all writes to a table, a rewrite touches one query, a stats change can shift other plans.
- **Write-side cost (index maintenance)** — the work of updating every index on each insert, update, or delete touching its columns; the tax that every index adds to the write path.
- **Sargable** — describes a predicate that can be turned into an index range scan; non-sargable predicates (functions wrapping the column, implicit type mismatches, leading wildcards) prevent index use even when an index exists.
- **Covering index** — an index that includes every column a query reads, enabling an index-only scan without fetching from the table.
- **Composite (multi-column) index** — an index sorted by its first column, then the second within equal firsts; subject to the leftmost-prefix rule.
- **Partial (filtered) index** — an index built over only the rows matching a condition, smaller and cheaper to maintain than a full-column index.
- **N+1 query** — an application pattern that runs one query to fetch a list and then one more query per item, multiplying round trips; no index fixes it.
- **Stale statistics** — statistics that no longer reflect the current data because it changed substantially since the last analyze; causes the planner to estimate row counts incorrectly.
- **Correlated columns** — columns whose values move together; the planner assuming independence underestimates their combined selectivity, producing wrong join or scan strategies.
- **Keyset (seek) pagination** — paging by remembering the last row's sort key and seeking past it, staying fast at any depth; the replacement for offset pagination at scale.
- **Materialized view** — a stored, refreshable result of a query that serves reads quickly but may be stale until refreshed; carries a freshness cost and write-path cost.
- **Denormalization** — deliberately duplicating or precomputing data to make reads faster, at a write-path and freshness cost.
- **Total time (calls × mean cost)** — the ranking metric that surfaces the costliest queries: frequency multiplied by per-call cost; the right basis for prioritization.
- **Statement-statistics view** — the engine's cumulative per-statement statistics, used to rank queries by total time consumed.
- **Upstream fix** — a remedy outside the query itself (schema change, access-pattern change, caching, or not querying on the hot path) when the query is already as fast as its shape allows.
- **Latency** — how long a single query takes from start to finish; the primary per-query speed measurement.
- **Throughput** — how many queries a system can complete per unit time; related to but distinct from latency.

---

## Going deeper

**Read:**
The nine rungs below this one are references, not a one-time read. Rungs 2 and 7 (plan reading and statistics) are the two you will return to most often, because every hypothesis starts from the plan and every wrong plan eventually traces to a statistics problem. Rung 9 (hunting slow queries in production) is the prerequisite workflow for finding the right target before running the optimization loop.

For the machinery beneath the plan — how a B-tree index is structured, how the buffer pool decides what to evict, how the write-ahead log makes index maintenance durable — a database internals resource (such as the book *Database Internals* by Alex Petrov, or your engine's official architecture documentation) will give you the mental model that makes every plan node intuitive rather than magical.

**Practice:**
Take any slow query you currently own in a real codebase — one you have already "fixed" by intuition — and run the optimization loop on it retroactively. Capture the current baseline, reconstruct the hypothesis you must have had (even implicitly), identify the change you made, and verify that the re-measurement confirms the improvement. Then ask: would you have found this faster by working through the diagnostic tree? What would you have done differently?

**Bridge (capstone synthesis):**
There is no rung 11. The optimization loop is the lifelong tool. Every new engine feature, every planner improvement, every schema pattern you encounter in the next decade will be processed through the same five stations: measure the baseline, form a grounded hypothesis, change one thing, re-measure, keep or revert. The vocabulary will expand. The grammar stays the same.

The master level is not a destination. It is the recognition that optimization is never done — it is a practice, and the practice is the loop.
