---
title: "MongoDB — Document Database: Debugging at Staff Level"
tags: [mongodb, database, study-guide, debugging]
---

# MongoDB: Debugging at Staff Level

> How MongoDB actually breaks in production — the failure taxonomy, the first-fifteen-minutes triage order, how to halve the search space, the classic nightmare bugs, the false trails that waste hours, and when to stop root-causing and stabilize instead.

Junior debugging of MongoDB is "the query is slow, add an index." Staff debugging is knowing *which class of failure* you're looking at before you touch anything, because the moves that fix a bad index plan will do nothing for a working set that outgrew RAM, and the moves that fix replication lag will actively hurt if the real problem is a runaway aggregation. This playbook is about recognizing the shape of the failure fast, then cornering it with the [instruments](./tools.md).

---

## How this layer fails

MongoDB's failures cluster into a handful of characteristic modes. Naming the mode is half the fix, because each has its own signature and its own tools.

- **Index-plan failures.** The query runs, returns correct data, and is slow — because it scanned when it should have sought. Sub-species: no usable index at all (`COLLSCAN`); an index exists but the query can't use it (a leading-field mismatch, or a regex/operator that defeats it); the right *fields* are indexed but in the wrong *order*, so MongoDB seeks but then sorts in memory. Correct results, wrong performance. This is the most common family and the most fixable.

- **The RAM cliff (working set eviction).** Everything was fine, data grew, and now the indexes-plus-hot-documents your app touches no longer fit in the storage engine's cache. Every query that used to hit memory now pages from disk. The signature is *global* slowdown with no code change and no single guilty query — the whole database degrades at once, gradually, then suddenly.

- **Schema-drift failures.** The document model is schemaless, so nothing stops half your documents from storing `price` as a number and the other half as a string, or an old shape missing a field the new code assumes exists. Queries return *wrong* or *partial* results rather than errors — a range filter silently skips the string-typed documents, an aggregation quietly drops the ones missing a field. The database is behaving exactly as told; the data is heterogeneous.

- **Write-concern and durability surprises.** A write "succeeded" from the app's point of view but vanished after a failover, because it was acknowledged by the primary only (`w: 1`) and hadn't replicated when the primary died. Or the opposite: writes are mysteriously slow because someone set `w: "majority"` on a hot path and every write now waits for a round-trip to a majority of nodes.

- **Replication and consistency failures.** Reads return stale data because a secondary is lagging and the read preference sends reads there. Or a failover took longer than expected and the app saw a window of write errors. The data is correct *somewhere*; you're just reading the wrong copy at the wrong time.

- **Sharding-distribution failures.** In a sharded cluster, one shard is hot and the rest are idle because the shard key funnels writes to a single chunk (the monotonic-key trap from Rung 9), or a query without the shard key scatter-gathers across every shard and is slow no matter how well each shard is indexed.

- **Contention and connection failures.** A long-running operation holds resources and queues everything behind it; or the connection pool is exhausted (leaked connections, or a burst that outran the pool) and requests fail while the database itself sits nearly idle.

---

## The triage sequence

The first fifteen minutes have an order, and the order exists because it moves from *cheapest and most common* to *rarest and most expensive*, and because some checks invalidate others.

**First: is this one query or the whole system?** This single question forks the entire investigation, so answer it before anything else. Glance at `mongostat` or your dashboard. If one collection or one operation type is pinned and everything else is calm, you have a *specific* problem — go to a targeted `explain`. If *everything* is slow at once, you have a *systemic* problem — a RAM cliff, a failover, a lock, or connection exhaustion — and chasing individual queries will waste the incident. Getting this fork right is the whole game; getting it wrong sends you `explain`-ing innocent queries while the cluster bleeds.

**Second: what changed?** Deploys, yes — but in MongoDB the answer is often *data*, not code. Did a collection cross a size threshold? Did a backfill or migration run? Did traffic shift shape? "Nothing changed" is almost never true; something grew, migrated, or shifted. Check deploy history *and* data-growth graphs together.

**Third: is the cluster itself healthy?** Before you blame a query, rule out the substrate. `rs.status()` — did a failover happen? Is a secondary lagging? Replication lag and a silent primary election explain a huge fraction of "spontaneous" weirdness, and they're a thirty-second check. If the topology moved, that's very likely your answer and no query is at fault.

**Fourth: now, and only now, the specific query.** Once you know it's a targeted problem on a healthy cluster, `explain("executionStats")` the suspect and read the examined-vs-returned ratio. This step is fourth, not first, precisely because the three cheaper checks above eliminate the systemic causes that a per-query `explain` is blind to.

The reason for the order: `explain` cannot see a failover, the profiler cannot see a lock you could catch live in `currentOp`, and none of them can see that the working set simply stopped fitting in RAM. You check the wide, cheap, systemic signals first so you don't spend twenty minutes optimizing a query that was never the problem.

---

## Localizing the fault

Debugging is search, and search is bisection. In MongoDB the cuts are specific.

- **Bisect the pipeline.** A slow or wrong aggregation is a sequence of stages. Truncate it — run the first stage alone, check the count and shape, add the next, check again. The stage where the document count explodes (a bad `$lookup`, an `$unwind` on a huge array) or where results go wrong (a `$match` after a `$project` that renamed the field) is your culprit. You're halving the pipeline each time instead of staring at the whole thing.

- **Bisect the filter.** A query that's slow or returns surprising results has multiple predicates. Strip it to a single predicate and check the `explain` and the count. Add predicates back one at a time. The one that flips the plan from `IXSCAN` to `COLLSCAN`, or that silently drops the documents you expected, is the one defeating the index or hitting the schema drift.

- **Bisect the data by shape, not just by value.** When results are wrong, don't assume the query is wrong — interrogate the *data*. Group the collection by the BSON *type* of the suspect field, or count documents where the field is missing. If 30% of your documents store the field as a string and your range query only matches numbers, the query is correct and the data is the bug. This cut catches schema drift that every query-level investigation misses.

- **Bisect by node.** Reproduce the query against the primary and against a specific secondary. If it's fast on one and slow on the other, the problem isn't the query — it's that node's cache state, indexes, or lag. If stale reads only appear from secondaries, your read preference plus replication lag is the fault, not the data.

- **Bisect by shard.** In a sharded cluster, a slow query is either targeted (one shard) or scatter-gather (all shards). `explain` on a sharded collection shows you which shards participated. If the answer is "all of them" for a query you expected to hit one, the query is missing the shard key or the key doesn't support your access pattern — and no per-shard tuning will fix it.

---

## The hard bugs

These are the ones that eat afternoons. Each has a way in.

**The intermittently slow query (the plan-cache heisenberg).** A query is fast for hours, then slow, then fast again, with no code change. MongoDB caches query plans and re-evaluates them periodically; a plan chosen when the data or parameters looked one way can become wrong as the data shifts, and a cache reset can flip it back. It's a heisenbug because `explain` at any single moment may show the *good* plan and hide the problem. Corner it by capturing `explain` during the *slow* window specifically (the profiler's `system.profile` preserves the plan that actually ran on the slow op, even after the cache moves on), and by comparing the winning plan against the all-plans view to see whether a better candidate existed and was passed over. The durable fix is often an index that makes the good plan unambiguous so the optimizer can't waver.

**The RAM cliff.** The nightmare precisely because there's no guilty query and no bad deploy — every query is individually reasonable, and the system still falls off a performance cliff as the working set outgrows the cache. It masquerades as "the database got slow" and tempts you into an endless index hunt that yields nothing, because indexing isn't the problem — the indexes themselves stopped fitting in RAM. Corner it by checking the storage-engine cache pressure and page-fault trend in `serverStatus()` against collection and index sizes. The tell is that *disk* activity climbed while *query shapes* stayed constant. Fixes are structural: prune indexes to shrink the footprint, add RAM, or shard to spread the working set — not a new index.

**The lost write after failover.** A write the app believes succeeded is simply gone. It happened because the write was acknowledged by the primary alone and the primary died before replicating it; the new primary never had it. This is maddening because there's no error anywhere — the write "worked," the failover "worked," and yet data is missing. Corner it by auditing the write concern on the path that lost data: `w: 1` on anything you can't afford to lose is the bug. The fix is `w: "majority"` on durability-critical writes, accepting the latency cost — a Rung 7 tradeoff made concrete by an incident.

**The heterogeneous-shape silent wrong answer.** An aggregation or query returns results that are subtly, confidently wrong — a total that's too low, a count that's off — and every individual document looks fine. The cause is that a slice of the collection has a different shape or type than the query assumes, so those documents are silently excluded or mis-typed. It survives review because the query is *correct for the documents you looked at*. Corner it by profiling the field's actual types and presence across the whole collection, not a sample. The fix is data (a normalizing migration) plus a guard (schema validation going forward) so the drift can't recur.

**The hot shard.** In a sharded cluster, throughput is a fraction of what the hardware should deliver, and the cause is that one shard absorbs most of the writes while the others idle — the monotonic-shard-key trap, where every new document's key sorts to the same chunk. It's a hard bug because each shard is individually healthy and correctly indexed; the *distribution* is the fault. Corner it by comparing per-shard operation counts — a lopsided distribution is the smoking gun. The fix (hashed sharding, or a better compound key) is painful because the shard key is the hardest thing to change in the whole system, which is exactly why Rung 9 calls it the most consequential decision.

---

## False trails

These symptoms reliably point people at the wrong cause. Knowing them saves the afternoon.

- **"CPU is high, so it's a CPU problem."** In MongoDB, high CPU is very often a *symptom* of `COLLSCAN`s and in-memory sorts caused by a missing index — the CPU burns because the query is doing work it shouldn't have to. Adding cores treats the symptom; the index removes the work. Chase the query plan before the hardware.

- **"Reads are slow, so the read query is bad."** If reads slowed *system-wide*, the cause may be write-side: a heavy write load, an index build, or a migration saturating the same cache and I/O the reads need. The read query's `explain` looks fine because the read query is fine. Look at what the *writes* are doing.

- **"Data is missing, so we lost data."** Before declaring data loss, rule out that you're reading a lagging secondary (the data exists on the primary, just not yet on that copy) or that a schema-drift filter is silently excluding it (the data exists but your query's type assumption skips it). Genuine loss is rarer than reading the wrong copy or asking the wrong question.

- **"Adding the index the advisor suggested didn't help, so indexing isn't the issue."** The advisor optimizes the query it saw; if the real problem is the RAM cliff, a *new* index makes the footprint *worse* and can degrade things further. A suggested index that doesn't help — or hurts — is a signal to check whether you're indexing your way into a memory problem.

- **"The aggregation is slow, so aggregation is slow."** Usually one stage is slow — an early-missing `$match` moving millions of documents downstream, or a `$lookup` with no supporting index on the joined collection. Bisect the pipeline before concluding the framework is the bottleneck.

---

## When to stop debugging

Staff engineers root-cause bugs; they do *not* root-cause during an outage while users are erroring. The judgment is knowing which mode you're in.

**Mitigate first when the bleeding is active.** If a runaway operation is holding the database hostage, `killOp` it *now* and understand it *after*. If a bad deploy shifted query patterns and the cluster is degrading, roll back *now* — the rollback is faster and safer than diagnosing under load, and it restores the last-known-good state you can then compare against. If a secondary's lag is breaking reads, temporarily route reads to the primary to stop the stale-data errors while you fix the lag at leisure. The rule: stabilize on a timescale of minutes, root-cause on a timescale of hours.

**But preserve the evidence while you stabilize**, because the fastest mitigations also destroy the clues:

- Before you `killOp`, capture the operation's shape, namespace, and client from `currentOp`. Once it's killed, that's gone.
- Before you roll back, snapshot the query plans and `serverStatus` counters from the degraded state — the profiler's `system.profile` window and an `explain` of the suspect query — so you can diagnose the bad version without having to reproduce the outage.
- Before you route reads away from a lagging secondary, note its lag and the oplog window, so you understand *why* it fell behind rather than just papering over it.
- If you suspect data corruption or drift, `mongodump` the affected collection *before* you run any fixing migration. The migration is your fix and also your evidence-destroyer; freeze a copy first.

The test for "stop and stabilize": if the time-to-mitigate is much shorter than the time-to-root-cause, and users are actively affected, mitigate — then investigate from the preserved evidence with the pressure off. A root cause found calmly from a good `system.profile` snapshot is worth more than one wrenched out during the outage, and it costs the users nothing.

---

## See also

- [Tools](./tools.md) — the instrument panel this playbook drives
- [Concepts ladder](./concepts.md) — the model each failure mode distorts
- [L07: replica sets, consistency, read/write concerns](./lessons/L07-replica-sets-consistency-read-write-concerns.md) — the durability and staleness failures
- [L09: sharding and horizontal scale](./lessons/L09-sharding-and-horizontal-scale.md) — the hot-shard and scatter-gather failures
- [L10: operating, tuning, and when not to use MongoDB](./lessons/L10-operating-tuning-and-when-not-to-use-mongodb.md) — the RAM cliff and operational picture
- [../query-optimization/_index.md](../query-optimization/_index.md) — index-plan reasoning that generalizes beyond MongoDB
- [../postgresql/_index.md](../postgresql/_index.md) — the relational counterpart worth debugging in contrast
- [../database-internals/_index.md](../database-internals/_index.md) — why the working set, oplog, and storage cache behave as they do
