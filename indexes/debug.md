---
title: Index Architecture — Debugging at Staff Level
type: note
status: canonical
created: 2026-07-24
tags:
  - type/note
  - topic/data-structures
  - topic/databases
  - topic/debugging
---

# Index Architecture: Debugging at Staff Level

> How to diagnose index pathologies when the symptom is "the database is slow" and the cause is buried three layers down in the buffer pool, the planner's cost model, or a compaction backlog you can't see from SQL.

Index bugs are rarely *wrong answers* — the index almost always returns the correct rows. They are *performance* bugs and *availability* bugs: a query that was instant yesterday now scans a table, a write path that stalls under load, a lookup whose latency doubled because a background merge fell behind. Because the mechanism is invisible from the query text, the failure looks like magic. This playbook is about refusing the magic — turning "it's slow" into a specific, located, mechanical fault in the structures described in [overview.md](./overview.md), [btree.md](./btree.md), and [lsm.md](./lsm.md).

## How this layer fails

The characteristic failure modes here are specific and worth naming, because each one has a different fingerprint and a different fix:

- **Plan flip.** The planner silently stops using an index and switches to a sequential scan (or a worse index). Nothing changed in your code; the *statistics* changed underneath it. The symptom is a step-function latency regression with no deploy to blame. This is the single most common index incident.
- **The index that can't be used.** The index exists and is perfect, but a query-shape mistake defeats it — a function wrapped around the column (`WHERE lower(email) = ...` with no matching expression index), an implicit type cast, a leading-wildcard `LIKE`, or a predicate that doesn't touch the index's leading column. The planner isn't wrong; the query is un-indexable as written.
- **Write amplification.** Every additional index taxes every insert, update, and delete. Ten indexes on a hot table means one logical write becomes eleven physical B-Tree maintenance operations plus WAL for each. The symptom is degrading *write* throughput that no read-side tuning touches.
- **Bloat and fragmentation.** Churn-heavy tables leave B+Tree leaves half-empty and full of dead index entries pointing at vacuumed heap tuples (see the VACUUM path in [concurrency.md](./concurrency.md)). The index grows, cache efficiency drops, and scans that touch more pages get slower for no visible reason.
- **LSM read/space/write amplification.** The three-way tradeoff of [lsm.md](./lsm.md) turns pathological: too many overlapping L0 SSTables means a point-read checks a dozen files; compaction falling behind means write stalls; too-aggressive compaction means write amplification burns your disk. Reads and writes degrade in *opposite* directions depending on which knob slipped.
- **Latch and lock contention.** Under high concurrency, the crabbing protocol serializes on hot pages — the root, or a monotonically-increasing key's rightmost leaf (the "right-edge insert" hotspot). The symptom is throughput that flatlines as you add writers, with CPU idle and threads parked on latches.
- **Phantoms and visibility mismatches.** An index scan returns entries pointing at heap tuples invisible to your snapshot (MVCC, per [concurrency.md](./concurrency.md)), or a gap-lock/predicate-lock interaction causes surprising blocking or serialization failures.

## The triage sequence: the first 15 minutes

Order matters because each step either localizes the fault or rules out an entire class, cheaply, before you spend expensive attention.

**First — pull the plan, not the code.** `EXPLAIN (ANALYZE, BUFFERS)` on the slow query (see [tools.md](./tools.md)). You are asking one question: *is the planner even choosing the index?* If it's doing a `Seq Scan` you expected to be an index scan, you are in a plan-flip or un-indexable-query situation and the next steps diverge immediately. If it *is* using the index and still slow, you're in a cost/cache/bloat situation. This one look bisects the entire problem space in half.

**Second — read estimated-vs-actual rows.** Still in that plan output. A huge gap between the planner's estimated rows and the actual rows is the tell for stale statistics, and stale statistics cause plan flips. You look here second because if the estimates are wrong, *everything downstream is reasoning from fiction* and there's no point analyzing cost until you fix the planner's model. If the estimate is off by orders of magnitude, your next move is `ANALYZE`, then re-plan — often the whole incident evaporates.

**Third — check what changed.** Now, and only now, correlate against time. Did a bulk load, a large delete, a partition swap, or an autovacuum-off window precede the regression? Plan flips are almost always downstream of a *data event*, not a code event. You do this third because the plan output tells you *which* statistic to suspect, so you know what kind of data event to look for.

**Fourth — separate cache from structure.** If the index is being used and estimates are right but it's still slow, split logical from physical: check the cache-hit counters (`pg_statio_*`) and the index's physical health (`pgstatindex` for bloat, or the LSM level layout). Either the working set fell out of RAM, or the index is bloated and touching too many pages. These are different fixes (more RAM / cluster-friendly ordering vs `REINDEX` / compaction) and the counters tell you which.

The logic of the order: **plan → estimates → data event → physical**. You move from the cheapest, highest-information observation (the plan) toward the more expensive structural investigations, and each step tells you whether the next one is even relevant.

## Localizing the fault: cutting the search space in half

The whole game is bisection — every probe should eliminate roughly half of what's left.

- **Read path vs write path.** The first and biggest cut. Is the symptom on `SELECT` latency or on `INSERT`/`UPDATE`/`DELETE` throughput? They fail through entirely different machinery (the read path and write path of [btree.md](./btree.md) and [lsm.md](./lsm.md)) and share almost no fixes. Ask this first and you've halved the domain.

- **Planner vs executor.** Within a slow read: is the planner *choosing wrong* (plan flip, un-indexable query) or *choosing right but executing slow* (cache miss, bloat, correlation)? `EXPLAIN` alone answers the first; `EXPLAIN ANALYZE` with buffers answers the second. This cut separates "fix the statistics/query" from "fix the physical layout."

- **Logical vs physical I/O.** Within slow execution: are the pages coming from RAM (`idx_blks_hit`) or disk (`idx_blks_read`)? A plan that touches the right number of pages but reads them all from disk is a *caching* problem; a plan that touches far too many pages is a *structure* problem. The hit/read split bisects these cleanly.

- **Binary-search the predicate.** For a multi-condition query that won't use an index, strip predicates one at a time and re-plan. The predicate whose removal makes the index "come back" is the un-indexable one — the function wrap, the cast, the leading wildcard. You've localized the exact clause without reading a line of application code.

- **Bisect by data volume.** For "it got slow as we grew," find the threshold. Plan the query against a small slice and the full table. If the plan is identical but slower, it's a scaling-of-a-good-plan problem (working set vs RAM). If the plan *changes* at some size, you've found the exact row-count where the cost model crosses over — usually the point where a bulk load left statistics stale.

- **LSM: bisect by level.** For a slow LSM read, the per-level file layout tells you where the key lives. If reads are checking many L0 files, the fault is compaction lag at the top; if they're descending cleanly to one file per level, the structure is healthy and the problem is elsewhere.

## The hard bugs

**The overnight plan flip (the statistics heisenbug).** The query was fast for months, then at 2am it started seq-scanning. Nothing deployed. The killer is that by the time you look, the trigger — a nightly bulk load that skewed `n_distinct`, or an autovacuum that didn't run — may have been papered over by a later `ANALYZE`, so you can't reproduce it. A staff engineer corners it by *capturing the plan at the moment of slowness* (auto-explain logging, set up in advance per [tools.md](./tools.md)) rather than re-running by hand later against different statistics. With the logged plan you see the estimate that was wrong, and you trace it to the data event that produced it. The fix is rarely the index; it's making statistics refresh reliably after the data event.

**The parameter-sensitive plan.** The *same* query text is fast for one parameter value and catastrophic for another, because one value hits a common value in the MCV list (planner expects many rows, picks a scan) and the other hits a rare value (expects few, picks the index) — and a cached/prepared plan locks in the wrong choice for the value it's now getting. This is a genuine heisenbug: it disappears when you `EXPLAIN` by hand with a "normal" value. You corner it by testing with the *actual pathological parameter* from the logs, and by recognizing the fingerprint — bimodal latency correlated with input value. Fixes involve plan-cache mode changes or restructuring so the planner re-plans per value.

**The right-edge insert hotspot (the contention bug).** A table keyed on a monotonically increasing value (timestamp, serial ID) sends every insert to the *same* rightmost leaf page. Under concurrency the crabbing protocol of [concurrency.md](./concurrency.md) serializes every writer on that one page's latch. It looks like a mystery throughput ceiling: CPU idle, disk idle, threads parked. You corner it by looking at *where* the latch waits concentrate (engine status dump) — they'll cluster on one page. The fix is to break the monotonicity (hash-partition the key space, or use a non-sequential key), spreading inserts across many leaves.

**The invisible-bloat slowdown.** A high-churn table's index quietly fragments — leaves half-full of dead entries pointing at vacuumed tuples. Every scan touches more pages than the live row count justifies, so latency creeps up with no plan change and no obvious cause. It's insidious because the plan looks *identical* to the fast version; only the page counts grew. You corner it with `pgstatindex` (leaf density / dead-tuple ratio) and confirm with the buffers count in `EXPLAIN ANALYZE` — same plan, far more buffers than rows. The fix is `REINDEX CONCURRENTLY` and healthier vacuum settings.

**The compaction-lag write stall (the prod-only bug).** On an LSM store, everything is fine in staging and fine at low load, but under production write pressure the p99 write latency periodically spikes to seconds. Flushes are outrunning compaction; L0 files pile up; the engine throttles or stalls writers to let compaction catch up (the mechanism in [lsm.md](./lsm.md)). It's prod-only because it needs sustained real write volume to trigger. You corner it by plotting L0 file count and compaction debt over time from the RocksDB `LOG` — the write-latency spikes line up exactly with L0 touching its stall threshold. The fix is compaction-thread and trigger tuning, never a query or index change.

## False trails

These symptoms reliably send people at the *wrong* cause — recognizing them saves hours:

- **"Add an index."** The reflexive fix that's often wrong. If the planner is mis-estimating rows, a new index just gives it another option to mis-cost. If the query is un-indexable as written (function wrap, cast, leading wildcard), a plain index on the column *cannot* help. Always confirm the planner would *use* a new index before building it — the estimate gap, not the missing index, is usually the real bug.

- **Blaming the index for a heap problem.** A slow "index scan" is frequently slow because of the *heap fetches* it triggers, not the index traversal. Low correlation between index order and heap order means every leaf pointer is a random heap page (see [query-planner.md](./query-planner.md)). People tune the index; the real lever is heap clustering or a covering/index-only scan.

- **The warm-cache benchmark.** A change "fixes" the slow query in testing because the second run served everything from RAM. It'll be just as slow in production on a cold cache. Any index benchmark that doesn't control for cache residency is measuring the cache, not the index.

- **Correlation with a deploy.** The regression *started* around a deploy, so the deploy gets blamed — but the real trigger was a coincidental bulk load or an autovacuum window that shifted statistics. Timing correlation is not causation here; check the *data* events, not just the *code* events.

- **"The database is slow" = needs a bigger box.** Vertical scaling papers over a bloated index or a stale-statistics plan flip for a while, then the problem returns at the new scale. Rule out the cheap structural fixes before signing off on hardware.

- **Locks when it's latches (or vice versa).** People see "blocking" and reach for transaction-lock tools when the contention is actually short-term *latch* serialization on a hot page — a physical, not logical, problem (the distinction is drawn sharply in [concurrency.md](./concurrency.md)). The two look similar in symptom and have completely different fixes.

## When to stop debugging

The staff move is knowing that root-causing and stabilizing are *different jobs*, and production stability comes first. You stop root-causing and mitigate when the bleeding is ongoing and the mitigation is cheap and reversible:

- **A plan flip is actively burning production.** Do not spend an hour understanding *why* the statistics drifted while every query seq-scans. Mitigate first: run `ANALYZE` on the affected table to refresh statistics (often an instant fix), or if that doesn't take, use the engine's plan-stabilization mechanism to pin the known-good plan. *Then* root-cause the drift at leisure.

- **A new index or migration made things worse.** Roll back. `DROP INDEX` / drop the change and restore the previous behavior before you investigate. A reversible change that regressed production is a rollback, not a debugging session.

- **An LSM write stall is throttling users.** Relieve the immediate pressure (throttle the write source, or adjust compaction concurrency to drain the backlog) before you dig into why compaction fell behind. Availability now beats understanding now.

**Preserve evidence while you stabilize.** This is what separates a staff engineer from someone who just makes the pager stop. *Before* you run the fixing `ANALYZE` or the `REINDEX`, capture the state that will otherwise be destroyed: save the bad plan (`EXPLAIN` output), snapshot the current `pg_stats` for the affected columns, record the index bloat numbers, grab the relevant slice of the storage-engine `LOG`. The fix erases the crime scene — the stale statistics get overwritten, the bloat gets compacted away. If you mitigate without capturing, you've traded a recurring incident for a one-time reprieve, because you'll have no way to build the prevention. Capture, then stabilize, then root-cause from the captured evidence.

## See also

- [tools.md](./tools.md) — the instruments that power every step of this playbook
- [overview.md](./overview.md) — the domain's concepts and vocabulary (this guide has no `concepts.md`; `overview.md` is its terminology anchor)
- [btree.md](./btree.md) — the read/write/split machinery behind bloat, hotspots, and contention
- [lsm.md](./lsm.md) — the compaction and amplification behavior behind LSM write stalls
- [concurrency.md](./concurrency.md) — latches vs locks, crabbing, and MVCC visibility
- [../database-internals/_index.md](../database-internals/_index.md) — the storage-engine layer these failures live inside
- [../caching/_index.md](../caching/_index.md) — the buffer-pool and working-set behavior behind cold-cache regressions
