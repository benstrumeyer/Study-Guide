# NoSQL Stores: Debugging at Staff Level

> Debugging polyglot persistence is mostly one skill: deciding *which store, at which layer, is lying to you* — the cache serving stale bytes, the replica that hasn't caught up, the projection two hops behind the source of truth — and cornering it before you've burned an hour blaming the wrong box.

When you run five data-structure families at once, a bug almost never announces which store it lives in. "The data is wrong" could be a TTL eviction, an eventually-consistent replica read, a dual-write casualty, a hot partition dropping writes, or a wedged read-model worker — and the *symptom* looks identical from the frontend. The staff-level move is not knowing more store internals than everyone else. It's having an ordered method for cutting the search space so you spend your minutes on the store that's actually broken.

## How this layer fails — a taxonomy

These are the characteristic failure modes of *multi-store* systems specifically. Learn to recognize their signatures:

- **Stale reads from an eventually-consistent replica.** You wrote to the primary; a read hit a replica that hasn't received it yet. The data isn't lost — the two nodes simply disagree for a window (replica-A at `alice`, replica-B still at `bob`). Signature: the value is *correct if you read again a moment later*, and wrong only from certain nodes/sessions. This is not a bug in your code; it's the consistency model working as designed and your expectations not matching it. (See [per-store consistency models](./lessons/L07-eventual-consistency.md).)

- **Cross-store divergence from a dual-write.** You wrote to store A, then to store B, and the process died between the two. A is updated, B is not, and there is no coordinator to reconcile them. Signature: *permanent* inconsistency that never self-heals, one store's count exceeding the other's, and — crucially — you cannot tell from the outside whether you're in the safe case or the broken one. (See [outbox & dual-write hazards](./lessons/L08-outbox-dual-write.md).)

- **Read-model / projection lag.** The source store is correct, but the denormalized copy the query path reads is behind because the bus is backed up or the worker wedged. Signature: writes "succeed," the authoritative store has the data, but search/dashboard shows nothing — and the gap *grows over time* rather than staying constant.

- **Hot partition / hot key.** A partition key (wide-column) or cache key (Redis) with too little cardinality routes disproportionate traffic to one physical node. Signature: one node's latency spikes while the rest of the cluster idles; global capacity looks fine but writes throttle anyway. Throwing hardware at it changes nothing.

- **Cache-coherence bugs.** The cache and the source disagree because the write-key differs from the read-key, an invalidation was missed, or a TTL expired something you assumed was durable. Signature: stale reads that a cache flush "fixes" (temporarily), and a hit rate that doesn't match reality.

- **Schema-drift landmines (document stores).** A field your code assumes exists is absent or wrong-typed in a minority of records. Signature: an error that fires on *specific* documents only — usually older ones — and cannot be reproduced with a freshly created record.

- **Write-pattern punishment (columnar).** Row-at-a-time inserts into a columnar store trigger merge storms; queries slow because the engine is busy compacting small parts. Signature: read latency degrades under *write* pressure, which feels paradoxical if you're only looking at the read path.

## The triage sequence — the first 15 minutes

Order matters because each step is cheaper than the last and rules out a whole class of causes. Do them in this order and resist the urge to jump ahead to the interesting hypothesis.

1. **Read the authoritative store directly, first.** Before anything, go to the system of record (`psql`, or the primary node) and confirm the true value with your own eyes, bypassing every cache and projection. This one query splits the entire problem in half: if the source is *wrong*, your bug is upstream in the write path; if the source is *right*, your bug is in a cache, replica, or projection downstream. Everything after this depends on knowing which half you're in. Skipping this step is the single most common reason engineers waste an hour — they debug the projection when the source itself was never written.

2. **Ask "does it fix itself on re-read?"** Read the same key/document a second time, a moment later, ideally from a different node or session. If the value *converges* — wrong then right — you're looking at eventual-consistency lag or replication delay, not corruption. If it stays wrong, you have a durable divergence (dual-write casualty, missed write, or schema issue). This binary — *transient vs. permanent* — determines which taxonomy branch you're on and is nearly free to check.

3. **Locate the store, then the layer.** Now that you know source-vs-downstream and transient-vs-permanent, name the specific store and the specific seam. Cache miss? → `redis-cli` on the key. Divergence between two stores? → count both directly and check the outbox queue. Search empty? → is it lag (queue/worker) or query (mapping/relevance)? You are narrowing to *one hop* — commit, relay, replica, or query — not the whole system.

**Why this order.** Source-first is the highest-information, lowest-cost probe you have; it halves the space. Transient-vs-permanent halves it again and tells you whether to even *look* at the consistency model. Only then do you spend a tool-specific probe, because by now you know which panel to walk up to. Reversing the order — reaching for the fancy store-specific tool first — means you often diagnose a real-but-irrelevant condition (a hot partition that exists but isn't causing *this* ticket).

## Localizing the fault — bisection strategies

The whole game is cutting the search space in half. In a multi-store system the natural cut-points are the *seams between stores and the stages of the pipeline*:

- **Bisect along the write→read path by store, not by code.** The canonical cut is source-store vs. everything downstream (step 1 above). If the source is correct, walk the pipeline stage by stage: source → bus → worker → projection. Query each stage's state directly (`psql` for source, Bull-Board for the queue, the search index for the projection) and find the *first* stage where the data is missing. The bug is in the hop *into* that stage. This turns "the data is wrong somewhere" into "the worker isn't consuming," which is a fixable statement.

- **Bisect the outbox queue to isolate commit vs. relay.** When two stores diverge, the outbox table is your bisection point: if the event row exists but is un-relayed, the *commit* worked and the *relay* is behind or dead — look downstream at the worker. If the event row is *absent*, the write never captured the intent — look upstream at the transaction. One query splits "replication problem" from "write problem."

- **Bisect nodes to isolate consistency from corruption.** Read the same key from multiple replicas/nodes. If they *disagree*, it's replication lag (a convergence problem — wait or trigger read-repair). If they *all agree on the wrong value*, it's not a consistency problem at all — the wrong value was durably written, and you're hunting a write-path bug. This cut separates "the store is catching up" from "the store faithfully stored garbage."

- **Bisect the document set to isolate schema drift.** When only *some* records error, bisect by age or shape: does a freshly created record reproduce it? If new records are fine and old ones break, it's drift — narrow with Compass's schema view to the field and the percentage of records missing it. The cut is *new vs. old data*, which points straight at a past migration or a prior app version.

- **Bisect the query to isolate pruning/relevance.** For a slow OLAP query, `EXPLAIN` bisects "my query is wide" from "my cluster is slow" — if it reads columns you never named, the query is the problem. For a mis-ranked search, the scoring breakdown bisects "wrong mapping" from "wrong query" — read whether the field was even analyzed the way you assumed.

## The hard bugs

The nightmares of this domain — and how a staff engineer corners each.

- **The read-your-own-writes heisenbug.** A user saves a setting, the page reloads, and it's the *old* value — but only sometimes, and never when you're watching in staging. This is a session-consistency gap: the write hit the primary, the reload read a lagging replica. It's a heisenbug because retrying "fixes" it (the replica caught up) and because low-traffic staging has near-zero lag. **Cornering it:** stop trying to reproduce it by luck. Reason about it structurally — confirm the read path can hit a different node than the write path, then check whether the store offers a session/consistent-read guarantee you're not using. The fix is architectural (pin the read to the primary for read-after-write paths, or use a consistent read), not a retry. The bug is real even when you can't make it happen on command.

- **The silent dual-write casualty.** Everything looks healthy — writes return 200, no errors — but the two stores have been slowly diverging for weeks because a small fraction of second-writes fail after the first succeeds. It's a nightmare because there's *no error* to grep for and no compensating transaction; the gap is invisible until someone reconciles counts. **Cornering it:** you cannot debug this reactively per-incident — you instrument it. A standing divergence gauge (count in A vs. count in B, or outbox-queue depth) makes the invisible visible. Then the real fix is to eliminate the dual write entirely with the outbox pattern so the second write can't be lost. You're not fixing an instance; you're removing the failure mode. (See [L08](./lessons/L08-outbox-dual-write.md).)

- **The hot partition that hardware won't fix.** Writes start throttling. You add nodes / raise provisioned capacity. Nothing improves. This is maddening because every capacity metric says you have headroom — globally you do, but all traffic is hashing to one partition. **Cornering it:** `nodetool tablestats` (or the store's partition metrics) to see the size skew — one partition dwarfing the median is the tell. The fix is *key design*: shard the key with a synthetic suffix to spread writes across partitions, accepting scatter-gather reads. The instinct to scale out is exactly wrong; the problem is cardinality, not capacity.

- **The cache stampede.** A popular key expires; hundreds of concurrent requests all miss simultaneously, all recompute the same expensive value, and all slam the source store at once — a self-inflicted thundering herd triggered by a *single* TTL expiry. It's prod-only because it needs concurrency staging can't produce. **Cornering it:** `redis-cli MONITOR` during the event shows the signature directly — a burst of identical misses on one key. The fix is coordination (a single recompute behind a lock, or staggered/jittered TTLs), not a bigger source store. The store isn't slow; you're asking it the same question a thousand times in one instant.

- **The lagging projection that looks like data loss.** A user creates an order; search shows nothing; they file a "you lost my data" ticket. The data is safe in the source store — the read-model worker wedged and the projection is stale. **Cornering it:** resist reindexing (it treats the symptom). Go to Bull-Board's failed-jobs tab; a cluster of identical failures is your root cause, usually a bad join query or a downstream store rejecting a document. Fix the worker, let the backlog drain, and the "lost" data reappears — because it was never lost. (See [L10](./lessons/L10-unified-read-model.md).)

## False trails — symptoms that point at the wrong cause

- **"A cache flush fixed it" ≠ the cache was the bug.** Flushing forces a re-read from source, which papers over *any* downstream staleness — including a real replication or projection problem that will simply come back. Flushing that "works" is evidence you have a coherence problem *somewhere*, not proof the cache logic is wrong. Don't close the ticket.

- **"Retrying fixed it" ≠ transient blip.** In an eventually-consistent system, a retry succeeding is the *expected* behavior of a stale replica catching up. It's not noise to shrug off — it's a signal that a read-after-write path is reading the wrong node. Treat a retry-fixes-it as a consistency-model mismatch to design away, not a flake to ignore.

- **Slow OLAP query → "we need a bigger cluster."** Nine times out of ten the query is reading columns it shouldn't (a `SELECT *`, a filter that defeats the sort key) or ingestion merge-storms are stealing IO. `EXPLAIN` before you upsize; the cluster is usually innocent.

- **Throttled writes → "provision more capacity."** If it's a hot partition, more global capacity does nothing — the ceiling is per-partition. The metric that looks fine (global utilization) is the one lying to you; look at per-partition skew instead.

- **Empty search results → "reindex everything."** Reindexing is slow, disruptive, and treats a projection-lag symptom as a corruption problem. Check the worker/queue first; the index is usually fine and just waiting for a stuck worker.

- **An error on "the data" → assume the store.** In document stores it's often *drift* — the store is fine, but a minority of records don't match your code's assumed shape. The tell is that new records work and only old ones break; that's a code-vs-data-history problem, not a database fault.

## When to stop debugging — mitigate first, preserve evidence

Root-causing is a luxury you spend when the system is stable. When it isn't, a staff engineer stabilizes first and investigates after. Stop root-causing and mitigate when:

- **A dual-write has already diverged and is actively serving wrong data.** Don't keep tracing *why* mid-incident — reconcile or fail over the affected reads to the authoritative store, then root-cause the relay from evidence afterward. Users seeing correct-but-slower data beats users seeing fast-but-wrong data.

- **A hot partition or stampede is degrading a shared node.** Shed or reroute the offending traffic (rate-limit the hot key, fail the expensive recompute over to a cached-stale value) to protect everything *else* sharing that node, before you perfect the key redesign. The blast radius is the emergency; the key model is the follow-up.

- **A wedged worker is growing an unbounded backlog.** Restart the worker to stop the projection falling further behind, *but capture the failed job payloads first.* Don't let the urge to root-cause hold the projection hostage — but don't discard the evidence in the restart either.

**How to stabilize without destroying the evidence.** The tension is real: the fastest mitigation (flush the cache, restart the worker, reset the store) is often the thing that erases the proof of what went wrong. So preserve before you mitigate. Snapshot the diverged counts from both stores (`psql` and the AWS CLI) and the un-relayed outbox rows before you reconcile. Copy the failed-job payloads out of Bull-Board before you restart the worker. Grab a short `redis-cli MONITOR` capture or the relevant log window before you flush. The discipline is a two-beat rhythm: *capture the crime scene, then clear the road.* An incident you mitigated but can't explain is an incident that will page you again next week — the ten seconds you spend preserving evidence is what buys the permanent fix.

## See also

- [./tools.md](./tools.md) — the instrument panel these moves reach for
- [./high-level-lesson.md](./high-level-lesson.md) — the ten-level overview and shared vocabulary (this guide has no separate concepts.md)
- [./L07-eventual-consistency.md](./lessons/L07-eventual-consistency.md) — the consistency models behind stale-read bugs
- [./L08-outbox-dual-write.md](./lessons/L08-outbox-dual-write.md) — eliminating cross-store data loss
- [./L10-unified-read-model.md](./lessons/L10-unified-read-model.md) — the read-model pipeline and its lag failures
- [Distributed systems](../distributed-systems/_index.md) — the theory under replication, consistency, and partitioning
- [Incident response](../incident-response/_index.md) — the mitigate-first / preserve-evidence discipline in general
