# Database Internals: Debugging at Staff Level

> How the storage layer actually fails, the order you look at things when it does, and when a staff engineer stops root-causing and starts stabilizing — because the heap is bloating while you theorize.

Debugging database internals is different from debugging application code in one decisive way: the failures are *emergent*, crossing layers that each look healthy in isolation. A slow query is rarely a slow query. It is, as [rung 10](./lessons/L10-connection-pooling-and-data-tier-architecture.md) puts it, a long-running transaction holding back version cleanup, which bloats the heap, which collapses the buffer-pool hit ratio, which makes stale statistics pick worse plans, under a connection storm the pooler was misconfigured to allow. Staff-level debugging here is the ability to walk that chain in *both* directions — from symptom down to cause, and from a suspected cause up to the symptom it would produce — using the [instruments](./tools.md) to confirm each link instead of guessing.

## How this layer fails

The characteristic failure modes of database internals, specific to *this* domain and not generic "the service is down":

- **Plan flips.** A query that ran fine for months suddenly picks a catastrophic plan — a nested loop over millions of rows where it used to hash-join — because statistics went stale, a parameter sniffed a bad plan, or the data distribution crossed a selectivity threshold ([rung 5–6](./lessons/L05-reading-the-query-plan.md)). The query text never changed; the planner's *beliefs* did.
- **MVCC bloat and vacuum starvation.** Dead row versions accumulate faster than cleanup reclaims them ([rung 8](./lessons/L08-mvcc-and-isolation.md)), usually because one long-running transaction holds back the reclaim horizon for the *whole* database. Tables and indexes grow, scans read more pages for the same rows, and everything slowly gets heavier.
- **Buffer-pool thrashing.** The working set outgrows RAM ([rung 9](./lessons/L09-buffer-pool-and-memory-hierarchy.md)); the hit ratio collapses, eviction storms churn, and a workload that was memory-bound and fast becomes I/O-bound and slow — often triggered by a single big scan evicting everyone else's hot pages.
- **Lock and deadlock contention.** Transactions serialize behind a lock nobody meant to hold that long — a wide `UPDATE`, a hot row everyone touches, a transaction scoped far too broadly. Deadlocks abort one victim; lock *convoys* just quietly destroy throughput without any error at all.
- **Connection exhaustion.** Connection count, independent of query cost, topples the database ([rung 10](./lessons/L10-connection-pooling-and-data-tier-architecture.md)) — each connection is a backend process with memory and state, and a pooler in the wrong mode (or absent) lets an app open thousands.
- **Spill-to-disk.** A sort or hash operation exceeds its working-memory budget and spills ([rung 9](./lessons/L09-buffer-pool-and-memory-hierarchy.md)), silently converting an in-memory plan into an I/O-bound one. The query "works," just an order of magnitude slower, and only the plan detail reveals why.
- **Durability and WAL stalls.** Commits back up behind WAL flushes ([rung 7](./lessons/L07-write-ahead-log-and-durability.md)) — a slow disk, a checkpoint storm forcing dirty pages out all at once, or a synchronous replica that fell behind and is gating every commit.
- **Write amplification surprises.** Too many indexes, or an LSM store mid-compaction ([rung 4](./lessons/L04-lsm-tree-write-read-tradeoff.md)), turning a write-heavy workload's throughput into a background-I/O fight you didn't budget for.

## The triage sequence

The first fifteen minutes, in order, and *why* this order:

1. **Is anything long-running or stuck?** Open the live-session view and sort transactions by age. You look here *first* because a single old transaction is the highest-leverage cause in the whole domain — it simultaneously holds locks, pins the vacuum horizon, and can be the root of a chain that looks like five separate problems. If the oldest transaction is minutes old, you may have found everything at once. Ruling this in or out immediately reshapes the entire investigation.
2. **What is the engine waiting on?** Rank wait events across active sessions. This comes second because it *routes* the rest of your triage: I/O waits point you at cache/plans, lock waits at contention, WAL waits at durability. You are classifying the bottleneck before you spend time in any one tool — a minute here saves you fishing in the wrong pond for twenty.
3. **Did the workload change, or did the engine's beliefs change?** Check the statement digest delta over the incident window and the last-analyze timestamps on the hot tables. Third because once you know *what* it's waiting on, you need to know whether the cause is new load (more calls, a new query shape) or a plan flip on stable load (stale stats). These have opposite fixes and look identical from the latency graph.
4. **Is it memory-bound now?** Glance at the hit ratio against its baseline and at checkpoint activity. Fourth because thrashing is both a common root cause and a common *consequence* of the first three — confirming it early tells you whether you're chasing the disease or a symptom.

The logic of the order is leverage-first, then routing, then cause-classification, then a cross-check — you spend your scarcest early minutes on the checks most likely to collapse the whole problem to a single culprit.

## Localizing the fault

The core question in this domain is always *which layer* — and you cut the search space in half with deliberate bisections:

- **Plan vs. data.** Run the query with `EXPLAIN ANALYZE`. If the plan is sane but slow, the problem is *below* the planner: cache, I/O, or spill. If the plan is *wrong* (a giant estimate-vs-actual gap), the problem is *above* execution: statistics and selectivity. One reading splits the entire stack in two.
- **This query vs. the whole engine.** Run the suspect query in isolation on a quiet replica. Fast alone but slow in production? The problem is concurrency — locks, buffer contention, connection pressure — not the query. Slow even alone? It's the query or its plan. This separates "the query is bad" from "the environment is bad," which are wildly different fixes.
- **Cache-cold vs. cache-warm.** Run the query twice back to back. A huge first run and a fast second means the plan is fine and you're watching cold-cache I/O — a working-set/memory problem, not a query problem. Consistent slowness across both runs means the cost is in the plan itself.
- **Read path vs. write path.** Is the pain on `SELECT`s or on `INSERT`/`UPDATE`/`DELETE`? Write-side pain points at index maintenance ([rung 2](./lessons/L02-what-an-index-actually-is.md)), WAL/durability ([rung 7](./lessons/L07-write-ahead-log-and-durability.md)), or LSM compaction ([rung 4](./lessons/L04-lsm-tree-write-read-tradeoff.md)); read-side pain points at plans, indexes, and the buffer pool.
- **Before vs. after a change.** Bisect in *time*. Correlate the onset against your deploy log, a data-volume threshold, a stats refresh, or a config change. "It started at 14:03" plus "we deployed at 14:01" is worth more than an hour of plan reading.

The unifying move: every bisection above turns "the database is slow" — an unfalsifiable statement about a whole stack — into a claim about *one layer*, which you can then confirm with the tool that owns that layer.

## The hard bugs

The classic nightmares of this domain, and how a staff engineer corners each:

- **The parameter-sniffing plan flip.** A prepared statement or cached plan was compiled for one parameter value and reused for a wildly different one, so a plan that's perfect for `status = 'archived'` (rare) is a disaster for `status = 'active'` (most of the table). It's a heisenbug: it's fast when *you* run it because you pick a benign value. Corner it by capturing the plan *from the slow invocation* via the slow log's plan capture — never from your own hand-run — and compare it against the plan for the pathological parameter. The fix lives in statistics, plan-cache behavior, or forcing a re-plan, not in the SQL.
- **The invisible long-running transaction.** An app opened a transaction, then blocked on something outside the database — a slow API call, a debugger breakpoint, a stuck queue consumer — leaving it `idle in transaction`. It holds no query you'd notice, but it pins the vacuum horizon and bloats every table in the system. It's prod-only because it needs real concurrency and real app behavior to happen. Corner it by sorting the live-session view by transaction age and treating the oldest as guilty; the smoking gun is a session that's been open for minutes with *no active query*.
- **The slow, silent bloat spiral.** No single event; the database just gets heavier every week as dead tuples outpace vacuum. Queries read more and more pages for the same logical rows, the working set swells past RAM, and one day the hit ratio tips and latency falls off a cliff that *looks* sudden but was months in the making. Corner it by trending dead-tuple counts and table sizes over time, not by looking at a single reading — the diagnosis is in the slope.
- **The lock convoy with no error.** Under load, transactions serialize behind a lock on a hot row or a broad `UPDATE`, and throughput collapses — but nothing *errors*, because it's not a deadlock, just everyone politely waiting. Corner it by following the blocking chain in the lock view to its *head*: the session everyone waits behind is never the one paging you. The fix is almost always narrowing transaction scope or the write's row footprint.
- **The spill that only happens at scale.** A sort or hash join fits in working memory for your test data and spills to disk for production data volumes, turning an in-memory plan I/O-bound past some invisible threshold. Corner it by reading the plan's memory/spill detail on *production-sized* inputs — it's marked right there — and either raise the working-memory budget for that operation or reshape the query so the sort/hash input is smaller.

## False trails

Symptoms in this domain that reliably send people at the wrong cause:

- **"CPU is low, so the database is fine."** The opposite is the tell. Low CPU with high latency means the engine is *waiting* — on I/O, a lock, or the WAL — which is exactly the dangerous state. Idle CPU during a slowdown should raise your alarm, not lower it.
- **"The hit ratio is 99%, so it's not a cache problem."** A high average hides a lethal tail. That 1% can be your hottest table thrashing under pressure. Watch the *trend against baseline*, not the absolute number.
- **"The planner is ignoring my index; force it."** Usually the planner is *right* — for a low-selectivity predicate or a small table, a scan genuinely beats thousands of scattered index fetches ([rung 5](./lessons/L05-reading-the-query-plan.md)). The real bug is almost always stale statistics feeding a bad estimate. Forcing the index papers over the lie instead of correcting it, and it will betray you when the data shifts.
- **"This one query is slow, so this query is the problem."** It may be the *victim*, blocked behind someone else's lock or starved of cache by a different query's big scan. The loudest query is frequently innocent; always check whether it's waiting rather than working.
- **"We added an index and it got slower."** Entirely possible and not a paradox — every index taxes every write ([rung 2](./lessons/L02-what-an-index-actually-is.md)), and on a write-heavy table a new index can cost more than it saves. "Add an index" is not a free action.
- **"Restarting fixed it, so it's transient."** A restart clears the buffer pool, kills the idle-in-transaction session, and resets connection count — it masks bloat, thrashing, and connection exhaustion alike. If a restart "fixes" it, that's evidence about the *category* of cause, not proof the problem is gone; it will return.

## When to stop debugging

Root-causing is a luxury the incident may not afford, because in this domain the system degrades *while you investigate* — the heap bloats, the queue deepens, the pool saturates. The staff judgment is knowing when to switch from *understanding* to *stabilizing*:

- **Mitigate first when the cause is actively compounding.** If a long-running or idle-in-transaction session is pinning the vacuum horizon, terminate it *now* and diagnose the app later — every minute it lives makes the bloat worse. If a runaway query is thrashing the pool for everyone, cancel it before you study it.
- **Rollback first when onset correlates with a change.** If the slowdown started at a deploy, a config change, or a stats refresh, revert *that* and confirm recovery before theorizing about internals. Time-correlation is strong enough evidence to act on; you can understand *why* the change hurt after the bleeding stops.
- **Shed load when the pool is saturated.** Connection exhaustion ([rung 10](./lessons/L10-connection-pooling-and-data-tier-architecture.md)) is stabilized by capping or shedding connections at the pooler, not by making individual queries faster mid-incident. Fix the config; root-cause the traffic later.

Critically, a staff engineer preserves evidence *while* mitigating, because the mitigation destroys the crime scene: before you kill the session, capture its query, its transaction age, and what it's waiting on; before you restart or fail over — which clears the buffer pool and every live view — snapshot the wait-event mix, the statement digest delta, the blocking chain, and the hit ratio. The rule is: **stabilize the system, but photograph it first.** A recovered service with no captured evidence guarantees you'll debug the exact same incident again next week, because you traded the root cause for a few hours of calm.

## See also

- [Tools](./tools.md) — the instrument panel this playbook drives
- [Concepts ladder](./concepts.md) — the mental model every failure mode here maps back to
- [Query optimization](../query-optimization/_index.md) — deep on the plan-flip and statistics failures
- [Incident response](../incident-response/_index.md) — the general discipline of mitigate-first and evidence preservation
- [Backend performance](../backend-performance/_index.md) — where these internal failures surface as user-facing latency
