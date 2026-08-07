# System Design: Debugging at Staff Level

> A design fails in two places — on the whiteboard, where the reasoning is wrong before anything is built, and in production, where the tradeoff you named came due. This is the playbook for cornering both: the characteristic failure modes of scaled architectures, the order you look at things, and when a staff engineer stops root-causing and stabilizes.

"Debugging" in system design has two honest meanings, and a staff engineer works both. The first is debugging a *design* — catching the flawed reasoning at the whiteboard or in the design doc, before a line of code exists, when it is a hundred times cheaper to fix. The second is debugging the *running system* the design became, where the bill for every scaling tool — the cache's staleness, the replica's lag, the shard's hot key, the queue's redelivery — arrives as a real incident at 3am. The through-line from [concepts.md](./concepts.md) holds here too: almost every production failure at this layer is the surrender you accepted (consistency, simplicity, or cost) finally being collected. Debugging is often just *finding which bill came due.*

## How this layer fails — a taxonomy

These are the characteristic failure modes of scaled architectures — specific to the tools on this ladder, not generic "the server is down."

- **Read-your-writes violation (replication lag).** A user writes to the leader, immediately reads from a follower that's milliseconds behind, and their own change has vanished. The "I posted a comment and it disappeared" bug. It's intermittent, user-specific, and invisible in aggregate metrics because the write *succeeded* — the data is there, just not on the replica that answered.
- **Stale cache / invalidation failure.** The underlying data changed but a cached copy is still serving the old value — a lie with a TTL. Ranges from harmless (a URL mapping that never changes) to dangerous (a stale permission, a stale price, a stale balance). The nastier cousin is the cache that was never invalidated on write and will stay wrong until it happens to evict.
- **Hot key / hot shard.** One partition takes traffic wildly disproportionate to its share — a celebrity user, a viral short code, a Monday-morning range — and overloads a single machine while the rest of the fleet idles. The scheme looks perfectly balanced on paper and is on fire in one spot.
- **Queue backlog / consumer lag.** Producers outrun consumers and the backlog grows faster than it drains. A new failure mode that didn't exist before you added asynchrony: the work isn't lost, it's just arriving later and later, and "eventually" quietly becomes "hours."
- **Duplicate / out-of-order processing.** At-least-once delivery means a consumer sometimes sees a message twice or out of order; a non-idempotent consumer double-charges, double-sends, or corrupts state. The message system did exactly what it promised — the design assumed exactly-once, which doesn't exist.
- **Thundering herd / cache stampede.** A hot cache entry expires and a thousand concurrent requests all miss and hit the database simultaneously, or a restarted node comes back with a cold cache and gets flattened. The system was fine until the instant of expiry or restart.
- **Retry storm / metastable failure.** Something gets briefly slow, clients retry, retries add load, load makes it slower, more retries — the system stays down under a load it created, even after the original trigger is gone. It won't self-heal because the retries *are* the problem now.
- **Split brain / lost writes (multi-leader & leaderless).** A partition lets two nodes both accept writes, or a failover promotes a follower that was behind, and conflicting or dropped writes result. The availability you bought for write paths, billed as consistency.
- **Cross-shard query collapse.** A query that was trivial inside one database now fans out to every shard, and the tail shard decides the latency — or a transaction that needs two shards has no clean way to stay atomic. The scale you bought, billed as the easy queries you used to take for granted.

## The triage sequence — the first fifteen minutes

Order matters because it moves from cheap-and-common to expensive-and-rare, and because each step narrows the next. Don't skip ahead to the exotic cause while the boring one is unchecked.

1. **What changed?** First, always. Deploys, config flips, feature-flag flips, a traffic surge, a dependency's incident. The overwhelming majority of incidents are triggered by a change, and the fastest fix is often to reverse it. If a deploy correlates with the onset, you may be done before you've understood anything — roll back, then investigate at leisure.
2. **Is it everyone or someone?** Blast radius. All users or one shard's worth? All requests or only writes-then-reads? One region? This single question splits the taxonomy in half: "some users, intermittent, write-then-read" screams replication lag; "one slice of the keyspace" screams hot shard; "everyone, everything" points at a shared dependency or the edge.
3. **Read path or write path?** Which of the two arrows is broken? Writes failing but reads fine points at the leader, the queue, or a lock; reads failing but writes fine points at replicas, cache, or the query path. Keeping these separate (the habit from [tools.md](./tools.md)) is what makes this a two-second question instead of a two-hour one.
4. **Follow the request through the boxes, in order.** Client → edge/CDN → load balancer → app → cache → datastore → replicas/shards → queues. Walk the same diagram you designed, checking health and latency at each hop. The failure is at the first box where the numbers go wrong; everything downstream of a saturated box is a symptom, not the cause.
5. **Look at saturation before errors.** A resource near 100% utilization produces queueing delay that masquerades as a dozen unrelated errors. Check the utilization of the suspect box (CPU, connections, queue depth, replica lag) before you chase the error messages, because the errors are usually the saturation's shadow.

## Localizing the fault — cutting the search space in half

The distributed-systems move is to bisect by *dimension*, not by reading logs linearly. Each cut halves the space.

- **Bisect by layer.** Is the fault above or below a given box? Hit the cache directly, then the database directly. If the DB is fast and the cache is slow, the fault is at or above the cache. One probe eliminates half the stack.
- **Bisect by tenant / key.** Reproduce with a *specific* user or key that's failing versus one that isn't. If it's key-dependent, you've localized to a shard or a hot partition; if it's universal, the partition layer is exonerated and you look at shared infrastructure.
- **Bisect by time.** Pin the exact onset moment and line it up against the deploy/config/flag timeline. "It started at 14:32" plus "the flag flipped at 14:31" is a near-complete diagnosis. The correlation is the bisection.
- **Bisect the read/write split deliberately.** Force a read from the leader; if the anomaly vanishes, it was replica lag. Bypass the cache; if it vanishes, it was staleness. Each targeted bypass is a clean binary answer that removes a whole class of cause.
- **Bisect fan-out by shard.** For a cross-shard query that's slow, time it per shard. The tail shard is almost always one hot partition, and now you've turned "the query is slow" into "this one shard is slow," which is a different and solvable problem.

## The hard bugs — and how a staff engineer corners each

- **The intermittent read-your-writes ghost.** Reproduces only sometimes, only for the user who just wrote, never in a test that reads slowly. Corner it by *removing the timing luck*: read immediately after a write, from a follower, in a tight loop — now it's deterministic. The fix is a routing decision (read-after-write goes to the leader, or a session sticks to a consistent replica), not a code patch. Name it as lag, not as data loss, and the panic drains out of the room.
- **The cache stampede at expiry.** Invisible until a hot key expires, then a synchronized flood. Corner it by looking at DB load *at the moment of the latency spike* and correlating with TTL boundaries — the sawtooth aligned to your TTL is the fingerprint. Staff engineers defuse it before it bites (request coalescing so one miss populates for all, jittered/staggered TTLs, serving stale-while-revalidate) because reproducing it in prod is expensive and cruel.
- **The metastable retry storm.** The hardest, because the original trigger is *gone* and the system still won't recover — the retries are self-sustaining. Corner it by recognizing the shape: load stays pinned above capacity with no external cause, and healthy-looking clients are the source. You don't root-cause your way out live; you break the loop (shed load, disable retries, drain the queue) and *then* find the original spark. Trying to understand it before breaking the loop just prolongs the outage.
- **The hot shard that the scheme swears is balanced.** Aggregate shard metrics look even because they average over time; the hot shard is bursting. Corner it with per-key or per-partition traffic at fine granularity, not fleet averages. The fix is rarely a better hash — it's isolating the offender (split the hot key, replicate that partition, front it with a dedicated cache). Resharding is the plan you designed *before* this happened ([L07](./lessons/L07-partitioning-sharding-and-keys.md)), which is why it's a plan and not a panic.
- **The duplicate that only happens on redelivery.** Everything's correct until a consumer restarts, a visibility timeout lapses, or a rebalance replays messages — then a charge fires twice. Corner it by forcing the redelivery (kill a consumer mid-batch) rather than waiting for it. The fix is never "make delivery exactly-once" — that doesn't exist — it's idempotency: a dedup key so processing twice is harmless, the outbox pattern so producing and committing are atomic ([L08](./lessons/L08-queues-and-the-cdn-load-balancer-edge.md)).

## False trails — symptoms that point at the wrong cause

- **"The database is slow" when the database is idle.** High end-to-end latency with a bored database usually means queueing *in front of* the DB — connection-pool exhaustion, a saturated app tier, or lock contention. The DB is the victim of a backlog, not the cause. Check pool utilization and wait time before you tune a single query.
- **Blaming the newest component.** The cache or queue you added last is the reflexive suspect, but it's often faithfully exposing a pre-existing bug (a non-idempotent handler, a race) that only surfaced under the concurrency the new component enabled. The trigger is not always the cause.
- **"It's a network problem."** The universal escape hatch. Real partitions happen, but "network" is more often a misread of replica lag, a timeout that's actually saturation downstream, or a retry storm. Demand the specific evidence (packet loss, partition, DNS) before accepting it, because it's the diagnosis people reach for when they've stopped looking.
- **The coincidental deploy.** A deploy near the onset is a strong signal — but not proof. Sometimes the deploy is innocent and a traffic surge or an upstream incident is the real trigger. Roll back anyway if it might help (it's cheap and reversible), but keep looking; don't let the rollback close the investigation if symptoms persist.
- **Averages hiding the tail.** A healthy mean latency with users screaming means your pain lives at p99 — one hot shard, one slow replica, one GC pause. The average is the most reliable liar in the room; look at the distribution, not the mean.

## When to stop debugging — mitigate first, root-cause later

The staff judgment call is that *understanding is not the goal during an incident — stability is.* A junior engineer keeps digging for the root cause while users suffer; a staff engineer stabilizes first and investigates second, and knows exactly when to make that switch.

**Switch to mitigation the moment these are true:** users are actively harmed, and you have a lever that stops the harm without needing to understand the cause. Roll back the correlated deploy, flip the feature flag off, shed load, fail over, serve stale from cache, drain the queue. You do not need to know *why* to know that reversing the last change or reducing the load will help. Reach for the reversible lever first, always.

**Preserve evidence while you stabilize** — because mitigation destroys the crime scene. Before you roll back or restart, capture what the post-mortem will need: a snapshot of the metrics at peak, a sample of failing request IDs, the current queue depth and replica lag, a thread/heap dump if a node is wedged, the exact timeline of what flipped when. A restart that clears the wedged state also clears the evidence; grab it in the same motion. Then stabilize, breathe, and root-cause from the artifacts instead of from the live fire.

**The deeper judgment — sometimes the simple design was already right.** Not every incident demands a new component. The staff move is often to remove complexity (turn off the clever cache tier that's causing the stampede) rather than add more, and to resist the reflex to over-build a fix in the adrenaline of the moment. The best post-incident change is frequently smaller than the system that failed. Fix the trigger, harden the one weak seam, and refuse to bolt on architecture the numbers don't justify.

## See also

- [Tools](./tools.md) — the instruments (estimation, the diagram, the tradeoff ledger) you debug *with*.
- [Concepts ladder](./concepts.md) — every failure here is a bill from a tradeoff named there.
- [Resilience & failure handling](../resilience-failure-handling/_index.md) — designing so these failure modes degrade gracefully instead of cascading.
- [Incident response](../incident-response/_index.md) — the operational discipline around mitigate-first and evidence preservation.
- [Distributed systems](../distributed-systems/_index.md) — the theory under lag, split brain, and delivery semantics.
