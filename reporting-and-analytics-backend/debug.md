---
title: "Reporting & Analytics Backend — Debugging at Staff Level"
tags: [reporting-and-analytics-backend, debugging, replication-lag, incremental-aggregation, cache-stampede, restatement, grain, study-guide]
---

# Reporting & Analytics Backend — Debugging at Staff Level

> How this layer actually breaks — stale numbers, double-counted revenue, a dashboard strangling checkout — and the ordered moves a staff engineer makes to corner each one without making it worse.

Debugging the analytics backend is unlike debugging a transactional path, because most of its failures are *quiet*. A checkout bug throws an error someone sees; an analytics bug serves a wrong number that looks perfectly plausible, from a job that ran green, for months, until finance can't tie out revenue. The two questions that organize almost every incident here are **"is a report sharing fate with a transaction right now?"** (the loud failure) and **"is this number stale, wrong, or both?"** (the quiet one). Hold those two axes in your head and the taxonomy below sorts itself.

---

## How this layer fails

The characteristic failure modes of a reporting backend, specific to this domain:

- **Shared-fate contention — the report strangles checkout.** The Rung 1 incident in the flesh: a heavy analytical scan lands on the primary (or on a replica whose pool checkout also uses), holds connections and I/O, and transactions queue behind it. The symptom is transactional latency, but the cause is analytical load in the wrong place.
- **Stale-but-alive.** The dashboard loads, the numbers look reasonable, and they're simply old — because replication lag grew, a rollup job silently stopped advancing its watermark, or a cache TTL is longer than anyone agreed to. Nothing errors. The data just quietly stops being current while looking current.
- **Double-counted aggregates.** A non-idempotent incremental merge (Rung 6) re-ran after a failure and folded the same rows in twice; revenue inflates a little each time it happens. The number is *wrong*, not stale, and it drifts upward.
- **Non-additive measure summed as if additive.** Someone rolled up `COUNT DISTINCT` visitors by summing daily distinct counts, or averaged averages. The total is confidently, structurally wrong in a way no amount of freshness fixes.
- **Grain mismatch.** The dashboard asks for a slice finer than the rollup's grain (hourly from a daily rollup), so the answer is missing, wrong, or silently rounded to the coarser grain. Or the grain is too coarse to answer a new question and someone fakes it.
- **Late-arriving data and restatement gaps.** An event for last Tuesday shows up today; a naive watermark skips it, or a correction to a closed period never triggers a recompute, so history and present disagree.
- **Cache stampede.** A hot dashboard's entry expires and every viewer recomputes at once — a self-inflicted load spike that echoes back toward the replica and, if pools are shared, toward checkout.
- **Metric-definition divergence.** Two rollups both call themselves "revenue" and disagree, because they were built at different times with different filters (does it include tax? refunds? test orders?). Nothing is broken; everything is inconsistent.

---

## The triage sequence — the first fifteen minutes

Order matters because it moves from *most-harmful-and-cheapest-to-confirm* toward *subtle-and-expensive*, and because the first branch decides whether you're in a loud incident or a quiet one.

**First: is checkout hurting?** Look at transactional latency and error rates before anything analytics-specific. This is the branch point. If checkout is fine and only a report is wrong or slow, you are in a *quiet* incident and you have time — skip to localizing. If checkout is hurting, you are in a *loud* incident, the business is bleeding, and stabilizing comes before understanding. Why first: shared-fate contention is the only failure here that damages the business in real time, so you rule it in or out immediately.

**Second (loud branch): find the offender and its resource.** Open the active-query view and look for a long-running analytical statement on the primary — that's the report-in-the-wrong-place, and it's both cause and fix in one. Cross-check the connection-pool metric: if the pool is saturated with analytical connections, that's the quiet killer from Rung 1, where the box has capacity but no free connections. Why second: you must name the specific offending workload before you can safely kill or reroute it.

**Third (quiet branch): stale, wrong, or both?** Check replication lag and the rollup watermark-to-now gap. If both are healthy, the number isn't stale — it's *wrong*, and you move to the aggregation layer. If lag or the watermark gap is large, the number is stale-by-mechanism and you've likely found it without touching a line of code. Why third and in this order: staleness is far cheaper to confirm than wrongness, and confirming it first stops you from hunting a correctness bug that doesn't exist.

The discipline: don't reach for `EXPLAIN` or read aggregation SQL until this sequence has told you *which kind* of failure you have. Slow, stale, and wrong are three different bugs, and the fastest way to waste an hour is to debug the wrong one.

---

## Localizing the fault — cutting the search space in half

The reporting stack is a *layered pipeline* — source rows → replica → denormalized read model → rollup → cache → rendered report — and that linearity is a gift: you can bisect it. The question at every step is "does the number agree with the layer beneath it?"

- **Bisect by layer with the reconciliation query.** Pick a bounded, known period and compare the raw source's answer to the rollup's answer for that period. If they *agree*, every layer below the cache is innocent and the bug is in the cache or the query above — a whole half of the pipeline eliminated in one query. If they *disagree*, the bug is at or below the rollup, and you've cut the other way. This single comparison is the highest-leverage cut in the domain.
- **Then bisect the aggregation layer by time.** If source and rollup disagree, don't audit the whole rollup — reconcile period by period to find *which* periods drift. If only recent periods are wrong, suspect the incremental merge or late data. If an *old, closed* period changed, suspect a restatement that recomputed wrong, or a double-count from a re-run. The pattern of *which* periods disagree localizes the cause more than the size of the disagreement does.
- **Bisect "slow" by host.** Run the same query on the primary and on the replica. Same slowness on both means it's the query's shape (route to `EXPLAIN`, then denormalize or roll up). Slow only under production concurrency but fast in isolation means it's contention (route to isolation and pool separation), not the query itself.
- **Bisect "wrong" by measure.** When a dashboard has several numbers and only some are wrong, split additive measures (SUM, COUNT) from non-additive ones (COUNT DISTINCT, MEDIAN, percentiles). If only the non-additive ones are wrong, you've almost certainly found a measure being merged as if it were additive — a structural bug, not a data one.
- **Bisect stale-vs-wrong with a freshness probe.** Insert or identify a known recent fact and ask the report for it. If it's simply not there yet, you're looking at lag or watermark staleness. If it's there but the aggregate is off, you're looking at a correctness bug. This cleanly separates the two quiet failures that most often get confused.

---

## The hard bugs

**The double-count that drifts.** An incremental merge (Rung 6) isn't idempotent, so a failed-and-retried run folds the same rows in twice and revenue creeps upward a fraction each time. It's a nightmare because every individual run looks successful and the daily error is small enough to hide — you notice a quarter later when totals don't reconcile with the source of truth. How a staff engineer corners it: automated rolling-window reconciliation that alerts on drift *the day it starts*, then bisect by period to find the affected runs. The permanent fix is making the merge idempotent — keyed upserts or a deterministic recompute of the touched period — so a re-run is a no-op, not a re-add.

**The non-additive measure summed as additive.** Daily distinct-visitor counts summed into a monthly total; the number is always too high and no one can say by how much, because distinct counts genuinely cannot be added — the same visitor appears across days. It's a nightmare because it *looks* like ordinary aggregation and passes every "did the job run" check. How a staff engineer corners it: recognize the measure class from the symptom (a distinct/median/percentile that's off), confirm by reconciling against a from-raw distinct count for one period, and fix by either keeping the underlying detail to recompute distinctness at read time, or adopting a sketch structure (like HyperLogLog for approximate distinct counts) that *is* mergeable. The deeper fix is cultural: label every measure additive or not at design time.

**The stale rollup that looks alive.** A scheduled job stops advancing its watermark — a silent failure, a stuck upstream, an exception swallowed — but the dashboard keeps serving the last-good rollup, so everything looks current while the numbers freeze in the past. It's a heisenbug of attention: you only see it if you happen to notice the numbers haven't moved. How a staff engineer corners it: alert on the *watermark-to-now gap*, not merely on job failure, because the job "succeeding" while falling behind is exactly this bug. The gap metric turns an invisible freeze into a page.

**The cache stampede.** A wildly popular dashboard's cache entry expires and, in the same instant, every concurrent viewer misses and fires the expensive recompute together — the load spike caching was meant to prevent, now concentrated into one moment that can hammer the replica. It's prod-only and load-dependent, so it never reproduces in a quiet test. How a staff engineer corners it: read the cache hit-rate for the rhythmic crater synchronized with TTL expiry, confirm against a replica-load spike at the same instants, and fix with single-flight (only one request recomputes while others wait) or serve-stale-while-one-refreshes. Staggered TTLs stop the synchronized-expiry version.

**The late-arriving fact and the restatement it demands.** An event timestamped last Tuesday arrives today; a naive high-watermark keyed on arrival misses it, or a correction to a closed period is appended to *today* instead of recomputing *Tuesday*, so the rollup and the source permanently disagree for that period. It's nasty because the disagreement is in *history*, which no one re-checks. How a staff engineer corners it: bisect by period to find the drifting closed period, then confirm it's late data (source has rows the rollup's window skipped) versus a restatement (source changed after the period closed). The fix is a watermark that accounts for event-time versus arrival-time, plus an explicit restatement path that *recomputes* an affected period rather than appending to the present.

---

## False trails — symptoms that point at the wrong cause

- **"The number is wrong" — but it's just stale.** The most common misdirection in the domain. A missing recent order looks like a correctness bug and sends people auditing aggregation SQL, when replication lag or a lagging watermark is quietly doing exactly what it does. Always rule out staleness (lag + watermark gap) *before* suspecting wrongness — it's cheaper to check and it's usually the answer.
- **"The query is slow, add an index."** An index helps a point lookup; the reporting query is a wide aggregating scan, which is precisely what an index does *not* rescue (Rung 2). Chasing indexes on an OLAP query burns hours for no gain. The scan wants a rollup or a denormalized read model, not an index.
- **"Two dashboards disagree, so one has a bug."** Often neither is broken — they encode *different definitions* of the same word (one "revenue" includes tax or test orders, the other doesn't). This masquerades as a data bug but is a metric-definition divergence; the fix is a single agreed definition, not a code hunt.
- **"CPU looks fine, so it's not a resource problem."** The quiet killer is the *connection pool*, not CPU — a few long analytical reads can starve checkout of connections while the box looks only warm. Judging contention by CPU alone hides the exact failure Rung 1 warns about; check pool saturation too.
- **"It reproduces fine in staging, so it's not load."** The stampede and the contention failures are load-and-concurrency bugs that vanish at low traffic. A clean staging repro can falsely exonerate the real production cause; some bugs here only exist at fan-out.
- **"The job succeeded, so the data is right."** A green run proves the job *ran*, not that it produced correct numbers — idempotency bugs and non-additive sums succeed loudly while being wrong. Success is not correctness; only reconciliation is.

---

## When to stop debugging

The loud incident and the quiet incident have opposite stopping rules, and knowing which you're in is the whole judgment.

**Loud incident (checkout is hurting): stabilize first, root-cause later.** When a report is strangling the transactional system, the business is losing money every second you spend understanding *why*. The staff move is to stop root-causing and stabilize immediately: kill the offending analytical query, reroute reporting off the primary, or shed the analytics load outright. You do not owe anyone a diagnosis while checkout is timing out — you owe them a working checkout. Only once transactions are safe do you return to *why* it happened. Mitigate first is not defeat here; it's the correct order of operations, because analytics must never share fate with a transaction and the fastest way to restore that separation is to sever the load, not to explain it.

**Quiet incident (only the numbers are wrong): contain the blast radius, then take your time.** A wrong dashboard number isn't burning money by the second, so you have room to root-cause properly — but a wrong number that *drives decisions* is dangerous in a slower way. The move is to stop trusting the number before you stop debugging it: mark the report as suspect or take it down so no one acts on bad data, *then* investigate at a sane pace. A double-count you half-fix under pressure is worse than a dashboard that honestly says "under investigation."

**Preserving evidence while you stabilize.** The tension is that killing a query or rolling back a rollup destroys the state that would explain the bug. So before you mitigate: capture the offending statement and its plan from the active-query view; snapshot the rollup's current (wrong) values and its watermark position before you recompute or roll back; save the reconciliation output that proved the discrepancy. In the loud case, note the pool and query state as you sever the load — a screenshot's worth of metrics is enough. The rule: stabilize the business immediately, but spend the extra thirty seconds to photograph the crime scene, because a rollup recomputed in a panic erases the exact drift you'll need to explain in the post-mortem and to keep it from recurring.

The reflex to resist in both cases is heroically root-causing while harm continues. Stabilize the transactional system, contain the bad number, preserve what you can — *then* debug in the calm you just bought.

---

## See also

- [Tools — the instrument panel](./tools.md) — the instruments this playbook reaches for.
- [Concepts ladder](./concepts.md) — the ten rungs whose failure modes these are.
- [Caching](../caching/_index.md) — stampede control and TTL discipline in depth.
- [Query Optimization](../query-optimization/_index.md) — diagnosing the slow scan when the bug is shape, not load.
- [Data Engineering & Warehousing](../data-engineering-warehousing/_index.md) — where these failure modes go once you graduate to a warehouse.
