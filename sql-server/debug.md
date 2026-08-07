# SQL Server: Debugging at Staff Level

> How a staff engineer diagnoses a misbehaving SQL Server — the failure taxonomy, the ordered first-15-minutes triage, how to bisect the search space, the classic nightmare bugs and how you corner each, the false trails that waste hours, and when you stop root-causing and stabilize instead.

The junior debugs SQL Server by staring at the query someone complained about and adding an index. The staff engineer treats the database as a system that fails in a *small number of characteristic ways*, recognizes the shape of the failure first, and only then reaches for the [instrument](./tools.md) that answers the question that shape raises. This playbook is that recognition, made explicit.

---

## How this layer fails

SQL Server rarely "breaks" in the crash sense. It degrades, stalls, or returns the right answer too slowly, and the failure almost always belongs to one of these families:

- **Cardinality-estimate failure.** The optimizer guessed a row count badly — stale statistics, a coarse histogram, a correlation it couldn't model — and built a plan that's correct but catastrophically wrong-shaped: nested loops over half a million rows, an under-granted memory operation that spills to tempdb. This is the single most common root cause of "one query got slow." See [L07](./lessons/L07-optimizer-execution-plans-statistics.md).
- **Parameter-sniffing failure.** A procedure got compiled and cached for one parameter value, and that plan is now serving a wildly different value it's terrible for. Same query text, same data, radically different performance depending on *which execution warmed the cache*. See [L05](./lessons/L05-programmability-procs-functions-error-handling.md).
- **Blocking and deadlocks.** A transaction holds a lock too long and a queue forms behind it (blocking), or two transactions each hold what the other needs and the engine kills one (deadlock). The symptom is timeouts and stalls, not slowness — throughput collapses while CPU sits idle. See [L08](./lessons/L08-transactions-isolation-locking-concurrency.md).
- **Missing or wrong indexing / non-SARGable predicates.** No usable index, or a predicate that wraps the column in a function or an implicit conversion so the seek degrades to a scan. The plan reads far more pages than the result set justifies. See [L06](./lessons/L06-indexes-clustered-nonclustered-covering.md).
- **Resource saturation.** IO subsystem, CPU, memory, or tempdb is genuinely maxed. Everything is slow at once, uniformly, rather than one query standing out. Often tempdb contention (`PAGELATCH_*`) or a memory-grant famine.
- **Plan-cache pathology.** Bloat from unparameterized ad-hoc SQL filling the cache, or a cached bad plan surviving because nothing evicted it. The regression appears without any code change — just a recompile that went the wrong way.
- **Non-set-based anti-patterns.** A cursor or a scalar function called per row (the classic `RBAR` — row by agonizing row) turning what should be one set operation into a million tiny ones. Correct results, linear-in-rows cost. See [L04](./lessons/L04-advanced-tsql-windows-and-ctes.md).

Naming the family *first* is the whole discipline — each one points at a different tool, and misclassifying sends you debugging the wrong thing for an hour.

---

## The triage sequence — the first 15 minutes

Order matters because each step either localizes the problem or hands off cleanly to the next. Do not skip ahead to the query someone named.

1. **Is it the whole server, or one query? — Wait statistics delta, first.** Snapshot `sys.dm_os_wait_stats`, wait a live interval, snapshot again, subtract. This one reading splits the entire problem space in half: uniform high waits across a resource category means a *server-wide* problem (saturation, tempdb, blocking storm); no dominant wait means it's a *specific query*. You look here first because the answer determines whether the next 14 minutes are spent server-wide or query-specific. Going straight to a plan skips this and you may tune a query while the real problem is a saturated disk.

2. **If a resource category dominates, follow it.** Locking waits (`LCK_M_*`) → jump to the live blocking DMVs (step 4). IO waits (`PAGEIOLATCH_*`, `WRITELOG`) → Query Store for the query burning the most reads. Memory (`RESOURCE_SEMAPHORE`) → look for large sorts/hash joins spilling. Tempdb (`PAGELATCH_*` on tempdb) → tempdb contention, not a query bug. The wait category *is* the routing table.

3. **Rank the actual cost — Query Store or the top-cost DMVs.** Whether server-wide or query-specific, find the queries by *total* resource consumption (per-execution cost × execution count), not by who complained. The loudest user rarely owns the biggest query. If this is an "it changed" incident, look immediately for a query with a *new second plan* — that's a regression, and it's your prime suspect.

4. **If blocking — find the head of the chain, now.** `sys.dm_os_waiting_tasks` (or sp_WhoIsActive) to find the one root session everyone is stacked behind. Look at what it's doing: almost always an open transaction sitting idle. Capture the evidence before you resolve it — the DMVs go blank the instant it clears.

5. **Only now open the specific query's actual plan.** With a named suspect from steps 3–4, capture its *actual* execution plan and hunt the estimated-vs-actual row divergence. That divergence is the root; the expensive operator is the symptom.

The logic of the order: cheap and broad before expensive and narrow. Wait stats take seconds and halve the space. A plan takes minutes to read and only helps once you know *which* query deserves the minutes.

---

## Localizing the fault — cutting the search space in half

- **Server vs. query** is the first and biggest cut, and wait stats make it (above). Never proceed without it.
- **Estimate vs. actual, inside a plan.** Once you're in a plan, read right-to-left following arrow thickness. The first place a thin (low-estimate) arrow balloons into a fat (high-actual) one is where cardinality estimation broke. Everything downstream of that point is collateral; everything upstream is fine. That single read bisects a 40-operator plan down to one operator.
- **Sniffing vs. genuinely-slow query.** Run the suspect query with the *literal values* inline versus through the parameterized proc. If the literal version is fast and the proc is slow, you've isolated parameter sniffing — the query is fine, the cached plan is wrong for this value. If both are slow, it's a real query/index problem. This one experiment cleanly separates two families that look identical from the outside.
- **Data-volume bisection.** Slow query on a big table? Run it against a `TOP`-limited or date-ranged slice and watch whether cost scales linearly or explodes. Linear points at a scan you can index away; super-linear points at a join order or a spill that a better plan fixes.
- **Cache-state bisection.** Suspect a bad cached plan? Force a fresh compile for that one statement and compare. If the fresh compile is fast, the cached plan was the problem (sniffing or a stale-stats plan that never got evicted). *Scope this to the single query* — never clear the whole server's plan cache to test one query on a production box; that recompiles everything and turns your test into an outage.
- **Isolation bisection for concurrency bugs.** Reproduce with exactly two sessions and hand-sequence their statements. Two sessions are enough to recreate almost any blocking chain or deadlock, and full manual control over statement order is what lets you see the exact resource cycle that a live storm hides in noise.

---

## The hard bugs

**The parameter-sniffing heisenbug.** The query is fast when *you* test it and slow when the app runs it — or vice versa — and it flips unpredictably after a recompile. The mechanism: whichever parameter value happened to compile the plan gets a plan optimized for *its* row count, and every other value inherits it. A value expecting 3 rows and a value expecting 3 million share one plan; one of them suffers. **How you corner it:** the literal-vs-parameter experiment above proves it in one shot. Then confirm in Query Store that the same query has multiple plans with wildly different runtime stats. The fix is a judgment call from [L05](./lessons/L05-programmability-procs-functions-error-handling.md) — recompile per execution, optimize for a representative value, or split the atypical case out — but *proving it's sniffing* is the hard part, and the experiment nails it.

**The plan regression that appeared with no deploy.** "Nobody changed anything and it got 20× slower overnight." Nobody changed the *code* — but a statistics auto-update crossed a threshold, the optimizer recompiled, and it picked a worse plan. **How you corner it:** Query Store's plan history shows a new plan ID appearing at a specific timestamp with degraded metrics. That timestamp, correlated with a statistics-update time, is the whole story. Force the old plan to stop the bleeding, then fix why the estimate went wrong. This is *the* bug Query Store exists for.

**The intermittent deadlock.** Twice a week, two sessions die with a deadlock error, never reproducible on demand. **How you corner it:** don't try to catch it live — the deadlock graph is already recorded in the `system_health` Extended Events session by default. Pull the graph, read the two processes, their held-and-requested locks, and the resource cycle. The fix is almost always making both transactions acquire resources in the *same order*, or adding an index so one of them stops taking the lock it's fighting over (see [L08](./lessons/L08-transactions-isolation-locking-concurrency.md)).

**The idle-transaction blocking storm.** Timeouts cascade across the app; CPU is near zero. An application opened a transaction and never committed — a lost `COMMIT`, an unhandled exception that skipped the rollback, a connection that went to lunch mid-transaction. Everyone queues behind a session that isn't even doing anything. **How you corner it:** the blocking chain from `sys.dm_os_waiting_tasks` points at a head session whose request is *sleeping* with an open transaction. The database is healthy; the *application's* transaction handling is the bug. The staff read is that this is an app-tier defect wearing a database costume.

**The scalar-function / cursor cliff.** A query is fine at 10,000 rows and falls off a cliff at 10 million — cost grows linearly with row count instead of staying flat. A scalar UDF or a cursor is executing *per row*, and per-row overhead that's invisible at small scale dominates at large scale. **How you corner it:** the plan may hide it (older versions show a scalar UDF as a nearly-free operator — itself a false trail). Watch for cost scaling with row count, and rewrite to a set-based single pass or an inlineable form per [L04](./lessons/L04-advanced-tsql-windows-and-ctes.md). The tell is the *shape* of the scaling curve, not any single measurement.

---

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **High CPU is not always a query problem.** It can be a plan-cache full of unparameterized ad-hoc SQL forcing constant recompilation, or excessive parallelism from a bad cardinality estimate. Chasing "the CPU-heavy query" misses that the *compiles* are the cost.
- **The missing-index green hint in a plan is a suggestion, not a diagnosis.** It's the optimizer saying "an index here would have helped *this plan*," ignorant of your write costs, your existing indexes it could combine, and every other query on the table. Blindly creating every suggested index is how tables end up with forty overlapping indexes that cripple writes. Treat it as one input, weighed against [L06](./lessons/L06-indexes-clustered-nonclustered-covering.md).
- **The highest-cost-percentage operator in a plan is often innocent.** That percentage is an *estimate*; if the estimate is wrong (which is exactly why you're debugging), the cost attribution is wrong too. The real culprit is usually the estimate-vs-actual divergence upstream, not the fat operator downstream.
- **`CXPACKET` waits do not mean "parallelism is bad."** They're usually a *symptom* of a bad cardinality estimate causing an over-parallelized plan. Lowering the parallelism threshold to "fix" them masks the real cardinality problem — you've silenced the smoke alarm.
- **"It's slow" measured by wall-clock time lies.** A warm vs. cold buffer cache, a busy neighbor on a shared instance, one lucky parallel run — all move elapsed time by multiples. Someone reports a 5-second query that runs in 0.5 for you; nothing changed but the cache. Measure logical reads, which are deterministic, before believing a timing.
- **The query the user complained about is rarely the biggest problem.** The loudest user owns a visible query, not necessarily an expensive one. Total-cost ranking routinely surfaces a different, quieter query consuming ten times the resources.
- **Blaming the database for an `ASYNC_NETWORK_IO` wait.** That wait means the *client* isn't consuming results fast enough — the app is looping row-by-row over a result set, or the network is slow. The server did its job and is waiting on the application.

---

## When to stop debugging

Staff-level judgment is knowing that root cause is a luxury you sometimes can't afford in the moment. When production is actively degraded, you **stabilize first and root-cause after** — but you do it in a way that preserves the evidence.

**Stabilize first when:** users are timing out *now*, a plan regression is actively bleeding, or a blocking storm is cascading. The reversible stabilization levers, cheapest first:

- **Force the last-known-good plan in Query Store.** The fastest, most reversible fix in the toolbox — no code change, no deploy, fully undoable. If the incident is a plan regression, this ends it in seconds.
- **Kill the head of a blocking chain** (after capturing its details) to release the queue — but understand you're rolling back its transaction, so know what it was doing first.
- **Roll back the recent change** if the incident began right after a deploy, an index change, or a statistics update. Correlation with a change time is strong enough signal to revert without full root cause.

**Preserve evidence while you stabilize** — this is the part juniors skip and then can't investigate later:

- Before you force a plan, *save both plans* and their Query Store metrics. Forcing the good one hides the bad one you still need to understand.
- Before you kill a blocking head, *screenshot or save* the full blocking chain, the head's open-transaction state, and its running statement. The live DMVs go blank the instant you kill it.
- The deadlock graph is already in `system_health`, but note the timestamp and correlate it with your statistics-update and deploy history *now*, while the correlation is fresh.
- Snapshot the current wait-stat delta before you change anything, so you can prove afterward that your fix moved the needle on the *workload*, not just on one query in isolation — the discipline from [L09](./lessons/L09-performance-tuning-at-scale.md).

The staff mindset: mitigation buys you the calm to root-cause properly. A forced plan and a saved regression pair is a *better* debugging position than a live outage — you've stopped the pain *and* kept the evidence. The failure mode to avoid is the opposite of both: thrashing at root cause while users suffer, *or* mitigating so carelessly that you destroy the only record of what happened.

---

## See also

- [Tools](./tools.md) — the instruments this playbook drives, each in depth.
- [Concepts ladder](./concepts.md) — the theory every failure family rests on.
- [L07: optimizer, execution plans, statistics](./lessons/L07-optimizer-execution-plans-statistics.md) — cardinality and plan-choice root causes.
- [L08: transactions, isolation, locking, concurrency](./lessons/L08-transactions-isolation-locking-concurrency.md) — blocking and deadlock diagnosis.
- [L09: performance tuning at scale](./lessons/L09-performance-tuning-at-scale.md) — the measure-first methodology this triage sequence embodies.
