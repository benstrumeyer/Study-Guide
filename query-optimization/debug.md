# Query Optimization: Debugging at Staff Level

> How query performance actually fails, the ordered moves for the first fifteen minutes, and when a staff engineer stops root-causing and stabilizes instead — with the plan as the source of truth throughout.

Debugging a slow query is not "add an index and see." It is diagnosis: reading the [plan](./concepts.md) and the statistics to find *why* the engine is doing too much work, then applying the fix that matches the cause rather than the fix that's nearest to hand. This playbook is the discipline for doing that under pressure — including the harder judgment of when to stop diagnosing and just make the pain stop. It stays engine-agnostic; verify any specific syntax or threshold in your engine's current docs before betting on it.

## How this layer fails

Query performance fails in a small number of characteristic shapes. Learn to recognize them by silhouette and half your diagnosis is done before you read a single plan node.

- **The unexpected full scan.** The engine reads every page of a big table where you expected a targeted lookup. Cause is usually a missing index, a *non-sargable* predicate that hides the column from an existing index, or a planner that judged the scan genuinely cheaper because the predicate matches most rows. The most common single failure in the domain.
- **The nested-loop blowup.** The planner chose a nested loop — fine when the outer input is tiny and the inner side is indexed — but the outer input turned out huge, or the inner side isn't indexed, so it loops millions of times. Almost always downstream of a *bad row estimate*: the planner thought the outer side was small.
- **The estimate-vs-actual chasm.** A node estimated 10 rows and produced two million. The planner's *model* of your data is wrong — stale statistics, correlated columns it assumed independent, or a skewed value the histogram smoothed over — and every join decision above that node is poisoned by the error.
- **N+1 round trips.** Not a database problem at all — application code fetches a list of N items then fires one more query per item. Every individual query is fast; only the *count* is fatal, which is why it hides from every latency-based instrument.
- **Depth-dependent pagination.** `LIMIT … OFFSET n` that's instant on page 1 and crawls on page 5,000, because the engine still produces and discards every skipped row before returning the page. The latency scales with how deep the user has paged, not with page size.
- **The plan that flipped.** A query that was fine yesterday and is terrible today, with no code change. The planner's model shifted — new statistics, a data-volume threshold crossed, a *parameter-sensitive* cached plan reused for an atypical value — and it now chooses differently.
- **The write-side tax you forgot.** Reads got faster after you added three indexes; now inserts and bulk loads are mysteriously slow, because every index is a second structure maintained on every write. A self-inflicted failure that looks unrelated to the change that caused it.
- **The cache mirage.** A query is "fast" in testing and slow in production — you measured warm, the user hits cold, and the first-run disk reads you never saw dominate their experience.

## The triage sequence

The first fifteen minutes have an order, and the order is not arbitrary. Each step either fixes the problem cheaply or hands the next step a sharper question.

1. **Confirm it's real and scope it — get a number.** Before anything, reproduce the slowness and measure it, warm and cold, several times (rung 1). "Feels slow" is not a bug; a latency with a warm/cold split is. This also tells you whether you're chasing latency (one query too slow) or throughput (a fast query run too often), which are different problems with different fixes. Skipping this is how people optimize a query that was never the bottleneck.
2. **Check statistics freshness — the cheapest cause.** If the query degraded suddenly with no code change, ask whether the data shifted — a bulk load, a big delete, a partition that filled — since the last analyze. Refreshing statistics is the cheapest possible fix and it treats an actual cause; you do it early precisely because it's nearly free and rules out a whole class of "the planner went insane overnight." If it fixes it, you're done in two minutes.
3. **Read the actual plan — the source of truth.** `EXPLAIN ANALYZE` and go straight to two things: the single most expensive node, and the node with the widest estimate-vs-actual gap. Everything above rests on the plan; you are not allowed to hypothesize a cause you can't see in it. This is where "missing index vs. non-sargable predicate vs. bad estimate" gets decided, and those have completely different fixes.
4. **Match the fix to what the plan showed.** A full scan on a selective predicate → check sargability, then consider an index. A nested loop over a huge input → chase the row estimate that misled the planner, don't just force a different join. A wide estimate/actual gap → statistics, correlated columns, or skew. Apply *one* change addressing the *diagnosed* cause.
5. **Re-measure against the baseline and diff the plan.** Confirm the latency moved *and* the plan changed the way you predicted — a faster number with an unchanged plan means you got lucky with cache warmth, not with your fix. Keep or revert on the evidence.

The *why* of the order: freshness before structure because it's free and often decisive; the plan before the fix because the plan names the cause and the wrong fix for the right symptom wastes the afternoon; one change before re-measure because two changes make the measurement uninterpretable.

## Localizing the fault

The search space in this domain has two axes, and you bisect each differently.

**Which query?** When "the system is slow" and you don't know the culprit, don't guess — rank by *total* time consumed in the statement-statistics view and bisect the ranked list from the top. The biggest drain is rarely the query anyone complains about; it's a fast-looking query run ten thousand times a minute. One glance at the top of the total-cost list cuts the search from "every query in the system" to "the three that matter."

**Which node?** Within a single slow query, the plan tree *is* your bisection structure. Read from the leaves outward and find the node where cost concentrates — but more precisely, find where the estimate-vs-actual error is *introduced*, because errors compound upward. A join at the top looks wrong, but the lie started at a leaf scan that under-estimated its rows; fix the leaf and the join corrects itself. You bisect by asking, at each level, "is the row count already wrong here, or did it go wrong above me?"

**Which predicate?** When a `WHERE` clause has several conditions and you suspect one is non-sargable or mis-estimated, strip it to one predicate at a time and watch the plan. Removing the function-wrapped column and seeing the scan turn into an index scan localizes the sargability problem to that exact predicate in one move.

**Is it even the database?** Bisect the round trip. If the query is fast in `EXPLAIN ANALYZE` but the endpoint is slow, the time is in the app — N+1, serialization, or network distance to the database — not in the query. Timing the query in isolation versus timing the whole request cuts the problem cleanly in half: database-side or application-side.

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each.

- **The parameter-sensitive plan (the intermittent slow query).** The same query shape is fast for most parameter values and catastrophic for one — a customer with a million rows where everyone else has ten. The engine cached a plan optimized for the common case and reuses it for the outlier, or vice versa. It's a heisenbug because a plan captured after the fact, on a warm cache with a *typical* parameter, won't reproduce it. Corner it by capturing the plan *at the moment of slowness* (a moment-of-slowness log, where your engine offers one) with the *actual* offending parameter bound, then compare that plan to the fast one. The fix is usually to make the query less plan-sensitive or to force a re-plan for the atypical shape — but only after you've *seen* the two plans differ.
- **Correlated-columns underestimation.** Two predicates on columns that secretly move together — city and postal code, status and type — and the planner assumes independence, multiplies their selectivities, and estimates a hundredth of the true row count. It picks a nested loop for what it thinks is a handful of rows and then loops through millions. The tell is a huge estimate-vs-actual gap on a filter with two conditions. Corner it by telling the engine the columns are correlated via its extended/multi-column statistics mechanism; no single-column index touches this, which is why people flail against it.
- **The stale-statistics cliff.** A table gets bulk-loaded or a partition fills, statistics haven't caught up, and the planner still thinks the table is small or a value is rare. Plans that were fine collapse across the whole workload at once. It's insidious because *nothing in the query changed* — the failure is entirely in the planner's outdated model. Corner it by making freshness the first thing you check after any sudden, code-free regression, and by monitoring the analyze cadence on churny tables so you catch it before volume peaks.
- **The N+1 that scales with the database's distance.** N+1 is fast on a co-located test database and a catastrophe across an availability zone, because the cost is N network round trips, not N queries. It passes every local test and pages you in production. Corner it by counting round trips in the query log rather than trusting local latency, and by asserting a query-count ceiling in a test so the regression can't return silently.
- **The write-path regression from a read fix.** You added indexes to speed reads; weeks later, bulk imports and write bursts are slow, and nobody connects it to the read optimization because the symptom is a different subsystem. Corner it by always measuring the write path in the same before-and-after as the read — the staff engineer's benchmark has two numbers — and by treating every index as a standing tax you must be able to justify, dropping any the plan never uses.

## False trails

Symptoms in this domain that reliably point people at the wrong cause.

- **"The second run was fast, so I fixed it."** You didn't — the cache warmed. Cold-to-warm comparison is the most common self-deception in query tuning. Always compare like with like: cold-to-cold or warm-to-warm.
- **"The index exists, so the index is the problem's not it."** An index that exists but doesn't appear in the plan is doing nothing, and the usual reason is a *non-sargable* predicate hiding the column, not a defective index. People rebuild or re-tune the index when the query shape is what needs rewriting.
- **"Add an index" as a reflex for a bad estimate.** When the real cause is a wrong row estimate feeding a bad join choice, a new index treats the symptom and often doesn't even get used, while the correlated-columns or stale-stats root cause sits untouched. The plan's estimate-vs-actual gap, not the instinct to index, should decide.
- **"The slow report everyone complains about is the problem."** The total-cost ranking almost always shows the real drain is a frequent medium query nobody mentions. Optimizing the loud rare query feels productive and moves the needle least.
- **The absolute cost number in `EXPLAIN`.** It's unitless, engine-specific, and estimated — chasing a lower cost number instead of a lower measured latency optimizes the planner's guess, not your users' experience.
- **"The query is slow" when the query is fast.** If `EXPLAIN ANALYZE` shows the query returning in milliseconds but the page is slow, the database is a false trail entirely — the time is in N+1 round trips, serialization, or the network. Don't tune a query that isn't the bottleneck.

## When to stop debugging

Root-causing is a luxury of time you may not have. The staff move is knowing when to stop diagnosing and stabilize — and doing it without destroying the evidence you'll need afterward.

**Mitigate first when the bleeding is active.** If a bad plan is taking the system down *now*, you stabilize before you understand. The fastest levers, in rough order of reversibility: refresh the statistics (cheap, often instantly corrects a flipped plan, easy to reason about); kill the runaway query and let the caller retry; or, if a recent deploy or a new index changed the plan, roll that change back. Rolling back a plan-flipping change you shipped an hour ago beats spending an hour understanding *why* it flipped while users suffer. Stabilize on the highest-confidence, most-reversible lever available, then diagnose from calm.

**Stop root-causing when the cost of continuing exceeds the cost of the workaround.** If a keyset-pagination rewrite or a materialized view makes the pain disappear reliably and the true fix is an upstream schema change you can't safely make mid-incident, ship the workaround and schedule the real fix. Recognize the ceiling, too: sometimes a query is already as fast as its shape allows and the honest answer is upstream — a different access pattern, a cache, or simply not asking the database for that data on the hot path (rung 10). Continuing to tune a query at its floor is wasted motion.

**Preserve evidence while you stabilize.** The trap is that mitigation destroys the crime scene — you refresh statistics and the bad plan vanishes along with any chance of understanding it. Before you mitigate: capture the `EXPLAIN ANALYZE` output of the bad plan with its actual parameter values, snapshot the statement-statistics counters, and note the offending parameter and the timestamp. That captured plan is worth more than the fix itself, because it's what lets you prevent a recurrence instead of just surviving this one. A staff engineer stabilizes *and* walks away with the plan in hand — mitigation buys calm; the preserved evidence buys the permanent fix.

## See also

- [Tools — the instruments this playbook drives](./tools.md)
- [Concepts — the route up the ladder](./concepts.md)
- [L07: statistics, estimates, and why the plan is wrong](./lessons/L07-statistics-and-bad-estimates.md)
- [L09: hunting slow queries in production](./lessons/L09-hunting-slow-queries.md)
- [Debugging — the general discipline of systematic fault-finding](../debugging/_index.md)
- [Database Internals — the machinery a slow plan is really stressing](../database-internals/_index.md)
- [Backend Performance — query cost inside the wider latency budget](../backend-performance/_index.md)
