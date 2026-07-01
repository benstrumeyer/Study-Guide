# L07 — Read-Your-Writes & Consistency Under Caching

> **Your own save should never vanish from your own screen**: a cache sitting in front of a replica can return the pre-write value to the very user who just wrote it — and no data was lost, no bug was introduced, yet the experience is completely broken.

**Tier:** Advanced  ·  **Lesson handle:** A reproduction of a read-your-writes violation (cache or replica serving the pre-write value to the writer), a working fix using either post-write primary routing or synchronous invalidation, and a written placement on the strong-vs-eventual consistency spectrum.

---

## Intuition

Imagine you spend twenty minutes writing a long comment on a shared document, hit Save, and then immediately scroll back to the top to re-read it. The comment is gone. You scroll down. Still gone. You refresh. There it is.

What just happened? Your save went to the primary database, which accepted it, confirmed it, and began replicating it to the read replicas. The round-trip back to you said "saved." But the moment you scrolled back up, your read request hit a CDN edge or an application-layer Redis cache or a read replica — and that copy had not yet received the write. You got handed the old version of the document. Your own words, erased from your own view, for a few hundred milliseconds or a few seconds or, in a poorly-designed system, several minutes.

This is the read-your-writes violation. The data is safe. The replication will converge. No information was destroyed. And yet you, sitting at your keyboard, experienced your write disappearing. That experience corrodes trust in a product faster than almost any other failure, because it mimics the most frightening thing a user can imagine: the system silently losing their work.

The analogy that makes this visceral: you edit a Google Doc on your laptop, close the lid, open the doc on your phone thirty seconds later, and see yesterday's version. The laptop write reached Google's primary store. Your phone opened a CDN-served snapshot that hadn't been refreshed yet. From the doc's perspective, everything is fine. From your phone's perspective, your changes never happened. The laptop and the phone are reading from different points on the replication timeline.

This lesson is about understanding exactly why that gap exists, what it costs you, and how to close it surgically — without throwing away the cache that was giving you cheap, fast reads for everyone else.

---

## What's Actually Happening

### The consistency spectrum

"Consistency" in distributed systems is not a binary. It sits on a spectrum, and different points on that spectrum make different promises to the caller.

At the **strong consistency** end, every read reflects the most recent acknowledged write — always, for every caller, everywhere in the cluster. Achieving this requires that every read consult the authoritative source (or that writes block until all readers are synchronized), which is expensive and slow. A single-node relational database with no read replicas and no cache lives at this end: you write to it, you read from it, and the two operations see the same row.

At the **eventual consistency** end, a write is accepted and will propagate to all replicas and caches, but there is a window — potentially seconds, potentially longer — during which different readers see different values. The system promises convergence, not immediacy. Most large-scale read replicas, CDN caches, and Redis instances sitting in front of a primary database sit somewhere toward this end.

In between there are named points: **read-your-writes consistency** (a weaker guarantee than strong, but stronger than pure eventual) promises only that a given user always sees their own writes — not that they see every other user's writes immediately. Monotonic-read consistency promises that if you saw value V, you will never subsequently see a value older than V. Causal consistency promises that operations with a happens-before relationship appear in that order. These graduated guarantees let you pick the minimum strength you actually need, and pay for it rather than defaulting to the expensive full-strong option.

### Why a cache over a replica widens the staleness window

Without caching, replica lag is the only source of read-your-writes violations: you write to the primary, and before the write propagates to the replica, you read from the replica and see the old value. In many systems replica lag is tens of milliseconds — uncomfortable but usually brief.

Add a cache in front of the replica (or in front of the primary, but keyed on the replica's data) and you have compounded the problem. Now the staleness window is not just "how long before the replica catches up" — it is "how long before the replica catches up AND the cache entry expires or is explicitly invalidated." If your Redis TTL is five minutes and replication lag is fifty milliseconds, a user can see their pre-write value for the full five minutes, even though the replica itself converged fifty milliseconds after the write.

The cache amplified the replica lag into a user-facing staleness window that is orders of magnitude longer.

Here is the exact sequence of events that produces a violation:

```
t=0:    User writes record R to primary DB.
        Primary acknowledges write: R.version = 42.
t=1ms:  Read replica receives replication event; R.version = 42 on replica.
t=5ms:  Cache entry for key "record:R" still holds R.version = 41 (TTL not expired).
t=10ms: User's next request reads key "record:R" from cache.
        Cache returns R.version = 41.
        User sees pre-write value. Violation.
t=300s: Cache TTL expires. Next read misses, hits replica, gets R.version = 42.
        Violation window closes after 5 minutes.
```

The replica was fine after one millisecond. The cache held the lie for five minutes.

### Why it feels like a bug even when it is "working as designed"

When engineers first encounter a read-your-writes violation in production, the common instinct is to blame the replication: "the replica is lagging." But if you add a cache without updating its invalidation logic, the replica can be perfectly in sync and the violation persists because the cache entry is still live.

This is the insidious part. Every component is doing exactly what it was designed to do:

- The primary database accepted the write and replicated it correctly.
- The replica applied the replication event at normal speed.
- The cache is serving a value that was valid when it was written, under its normal TTL, saving origin load for the thousands of other users reading the same record.

No component has a bug. The system-level contract, however, was never defined or enforced. Nobody decided what consistency guarantee the read path should make to the writer.

### The two main fix strategies

There are two fundamentally different approaches to fixing a read-your-writes violation under caching. They sit at different points on the effort-vs-correctness axis and protect different populations.

#### Fix 1 — Session pinning (post-write primary routing)

After a user writes, for a bounded window, route that user's reads directly to the primary (or bypass the cache layer entirely). Everyone else continues to get cheap cached reads. The writer gets strong consistency; the crowd gets eventual consistency.

This is sometimes called a **sticky read** or a **write token**. The implementation typically looks like this:

1. When a write completes, set a short-lived flag in the user's session or in a per-user metadata store: "this user wrote at timestamp T; route their reads to primary until T + N seconds."
2. On every read request, check that flag. If set and within the window, bypass the cache and query the primary directly.
3. After the window expires, the user's reads return to the normal cache-first path.

The window should be at least as long as your worst-case replication lag plus some safety margin. For most well-tuned replica configurations this is a few seconds; in a cross-region setup it might be tens of seconds.

Session pinning is cheap when writes are infrequent relative to reads (which is almost always true). A user saves a document every few minutes; they read dozens of times per minute. The pinning window affects perhaps one or two reads per save event.

The cost is architectural complexity: you need a place to store the per-user write token (the user's session is natural if you have one; a per-user Redis key with a short TTL also works), and your read routing layer needs to consult it. In a microservices architecture this may mean passing the token downstream as a header and having each service that touches the cache honor it.

#### Fix 2 — Synchronous invalidation (or write-through)

Rather than changing where the writer's reads go, change what happens during the write: before (or as part of) acknowledging the write, evict or update the relevant cache entries. When the writer's next read comes in, the cache is empty (or fresh), so it misses through to the replica or primary and fetches the new value.

**Synchronous invalidation** means the write handler calls `cache.delete("record:R")` before returning 200 to the client. The next read is a cache miss, hits the data store, and repopulates with the current value.

**Write-through** means the write handler both writes to the primary and writes the new value into the cache atomically (or as close to atomically as your system allows). The next read hits the cache and finds the fresh value directly.

Synchronous invalidation is simpler and safer than write-through. Write-through requires that the cache entry and the database row stay in sync even if the write partially fails, which introduces its own consistency hazards. Invalidation avoids that: you are not trying to put a value in the cache, only to remove a stale one. A miss is always safe; a stale hit is the thing you are trying to prevent.

The cost of synchronous invalidation: you have coupled your write path to your cache topology. The service handling the write must know which cache keys are affected by which writes. For simple, narrow writes ("update record R" evicts "record:R") this is easy. For wide, denormalized writes ("update user profile" that affects cache keys in the user service, the feed service, the notification service, and the search index) this becomes a fan-out problem that compounds with each service boundary.

This is not a reason to avoid synchronous invalidation — it is a reason to design your cache key schema carefully and document it. The discipline of writing down "a write to table X evicts keys in pattern Y" is the same discipline that makes a caching layer maintainable.

### Which fix to choose

The two strategies are not mutually exclusive. They protect different populations and have different coupling costs.

| Dimension | Session pinning | Synchronous invalidation |
|---|---|---|
| Who is protected | The writer only | Any reader who arrives after the write |
| Cache hit rate impact | Minimal (affects one user for a few seconds) | Causes one miss per write for all readers |
| Coupling | Write path flags a session token | Write path must enumerate affected cache keys |
| Failure mode if broken | Writer sees stale value briefly | Cache hit returns pre-write value to everyone |
| Best for | High-read, low-write records; simple key schemas | Records where any user might need freshness fast |

For most user-facing write flows, session pinning is the right default: it is cheap, it is targeted, and it does not require the write path to know about cache topology. For records that other users also need to see fresh (a leaderboard update, a status change, a shared document's latest version), synchronous invalidation or write-through is also necessary — the consistency guarantee is owed to more than just the writer.

A mature caching strategy often uses both: invalidate on write (for wide freshness) and pin the writer's session as a belt-and-suspenders fallback for the window between invalidation and re-population.

### Placing these fixes on the consistency spectrum

It helps to be explicit about what guarantee you are actually providing after each fix.

**No fix:** eventual consistency. Reads converge to the written value after TTL expiry. The writer may see their pre-write value for the full TTL window.

**Session pinning only:** read-your-writes consistency for the writer. Other users still get eventual consistency. The writer's session sees the new value immediately; everyone else sees it after TTL expiry or invalidation.

**Synchronous invalidation only:** approaching strong consistency for the writer's own key. The cache is evicted before the write is acknowledged, so the next read (by anyone) repopulates fresh from the data store. This is not full strong consistency — there is still a narrow window between the eviction and the re-population where two concurrent readers could race — but it is practically indistinguishable from strong for most workloads.

**Synchronous invalidation + session pinning:** belt-and-suspenders. Writer gets read-your-writes via both pinning and fresh cache; other readers get near-strong for the affected key.

**Write-through:** the cache is the source of truth for the next read window. Approaches strong consistency but introduces its own consistency hazards if the write or the cache write fails halfway.

None of these approaches gives you true global strong consistency across all keys for all readers. For that, you would need to remove the cache from the read path entirely, which defeats the purpose. The discipline of Rung 7 is being precise about which users you owe which consistency guarantee, and implementing the minimum mechanism to fulfill that promise.

### Replication lag is not zero, and clocks are not synchronized

Two dangerous assumptions hide in systems that never had to confront read-your-writes violations at scale.

**Assumption 1: replica lag is negligible.** In a single-datacenter setup with a healthy replica, lag is typically milliseconds. But under write bursts, under replica catch-up after a failover, or across datacenters, lag can stretch to seconds or longer. A session pinning window of "two seconds" that was designed for a local replica may be dangerously short for a cross-region replica. Measure p99 replication lag under load, not just the average.

**Assumption 2: the writer's clock matches the replica's applied-through timestamp.** If your session pinning uses wall-clock time ("route to primary until now + 5 seconds"), you are relying on the clocks of the application server and the replica being synchronized. In distributed systems they may drift. Using a logical timestamp (a monotonically increasing sequence number from the primary, attached to the write acknowledgment, compared against the replica's `applied_through` sequence number) is more reliable than wall-clock duration — but also more complex to implement.

For most application-layer session pinning, wall-clock with a generous safety margin is fine. For systems where correctness matters more than simplicity (financial records, medical data, audit logs), invest in logical timestamps.

---

## The Workflow (copy this)

Use this workflow to reproduce a read-your-writes violation in a controlled environment, choose and apply a fix, verify the writer now sees their own write, and document your placement on the consistency spectrum.

**Step 1: Reproduce the violation.**
Set up a minimal environment where a write goes to a primary data store and reads are served from a cache with a non-trivial TTL. Confirm the cache is populated with the pre-write value. Submit a write. Immediately read the same key from the cache. Observe the pre-write value being returned. Record the exact sequence of events (what was written, when, what was read, when).

**Step 2: Characterize the staleness window.**
Measure: how long does the violation persist? This is `max(replica_lag, TTL_remaining)`. For a fresh cache entry on a fast replica, this is approximately the TTL. Document this number. It is the user-facing cost of the current design.

**Step 3: Decide which consistency guarantee you owe.**
Answer these questions in writing:
- Who needs to see this write immediately — only the writer, or all users?
- How long is an acceptable staleness window for non-writers?
- Is this a user-trust-critical field (the user just saved their own data) or a derived/aggregated field?

**Step 4: Choose your fix strategy.**
- If only the writer needs immediate freshness: implement session pinning.
- If all readers need freshness after a write: implement synchronous invalidation.
- If both: implement both.

**Step 5: Implement session pinning (if chosen).**
On write acknowledgment, record a "wrote at" marker in the user's session (or a per-user short-TTL Redis key). On every read for that user within the pinning window, bypass the cache and read from the primary. Expire the marker after `max_replica_lag + safety_margin`.

**Step 6: Implement synchronous invalidation (if chosen).**
In the write handler, after the primary write succeeds and before returning to the caller, call `cache.delete(affected_keys)`. Document which cache keys are invalidated by which write operations. Test that the eviction call is in the write transaction's success path, not a background job.

**Step 7: Verify the fix.**
Repeat Step 1. The writer should now see their new value on the very next read. If using session pinning, confirm that other users (with no write token) still get the cache-served value until TTL expiry or invalidation.

**Step 8: Write your spectrum placement.**
In your architecture notes, record: "After this write, the writer sees their value with [read-your-writes / near-strong] consistency. Other users see the updated value within [N seconds / on next cache miss / immediately after invalidation]. This is acceptable because [rationale]."

---

## Produce the Artifact

Your artifact for this lesson is a three-part document. It does not need to be code — it can be prose, pseudocode, or a combination. The goal is to show the violation and the fix clearly enough that another engineer could reproduce both.

```
## Read-Your-Writes Violation & Fix

### Part 1 — Reproduction

**Setup:**
- Primary DB: [describe, e.g. "Postgres primary on node A"]
- Cache: [describe, e.g. "Redis instance, TTL = 300s"]
- Read path: check Redis → on miss, query Postgres read replica → populate Redis

**Write event:**
- User writes: [e.g. "POST /profile, sets display_name = 'Alice'"]
- Primary DB confirms write at t=0.

**Violation observed:**
- At t=50ms, user GETs /profile.
- Redis returns cache entry written at t=-30s (before the write).
- Response: display_name = 'Bob' (pre-write value).
- Violation window: until Redis TTL expires (~270s remaining).

---

### Part 2 — Fix Applied

**Strategy chosen:** [Session pinning / Synchronous invalidation / Both]

**If session pinning:**
- On write acknowledgment, set session flag: wrote_at = t=0, window = 10s.
- Reads within 10s from this user bypass Redis, query Postgres primary directly.
- At t=10s, flag expires; user's reads return to normal cache-first path.
- Other users: unaffected, still get Redis-served reads.

**If synchronous invalidation:**
- Write handler calls cache.delete("profile:<user_id>") before returning 200.
- User's next GET /profile misses Redis, hits Postgres replica (now synced), gets display_name = 'Alice'.
- Redis is repopulated with fresh value.
- All users who read after the write get the fresh value.

**Verification:**
- After fix: user immediately sees display_name = 'Alice' on next GET.
- Cache miss rate: [1 additional miss per write event, acceptable given write frequency]

---

### Part 3 — Spectrum Placement

**Consistency guarantee delivered:**
- To the writer: [read-your-writes consistency] — writer always sees their own write immediately.
- To other users: [eventual consistency, bounded by TTL] — see fresh value within [N] seconds.

**Position on spectrum:**
Strong ←————————————————————→ Eventual
         [X] read-your-writes (writer)
                              [X] eventual (other readers, TTL-bounded)

**This is acceptable because:**
[e.g. "This is a user profile field. The writer needs to see their change immediately
for trust reasons. Other users seeing a slightly stale name for a few minutes is
inconsequential. If we needed other users to see it immediately (e.g. a permissions
change), we would also add synchronous invalidation."]
```

---

## Pitfalls

**Pitfall 1: Pinning the session forever.**
The tell: session pinning logic that sets a "route to primary" flag but never clears it, because "we want to be safe." Every user who ever writes gets permanently routed to the primary. Cache hit rate collapses. The primary takes on all read load. You have defeated the entire purpose of the cache.
Fix: pin for a bounded, measured window — specifically `max_expected_replica_lag + safety_margin`. Measure actual replica lag under load (not just average lag, but p99 under write burst). Set the window to that. Expire the flag. Monitor it.

**Pitfall 2: Invalidating the wrong key, so the stale entry survives.**
The tell: you add cache invalidation to the write handler, re-test the violation, and the user still sees their pre-write value. You check Redis and the stale entry is still there. The invalidation was calling `cache.delete("profile:user_123")` but the cache key was actually namespaced as `"v2:profile:user_123"` or hashed differently.
Fix: write a test that confirms the specific key being invalidated in the write handler is exactly the key being read in the read handler. Print both keys. They must be identical strings. Key generation should live in a single shared function, not be re-derived independently in each code path.

**Pitfall 3: Assuming replica lag is negligible.**
The tell: you set a pinning window of 500ms "because the replica is always fast," and then users start reporting read-your-writes violations in production after a replica failover, or during a write burst, when lag spikes to several seconds.
Fix: measure p99 replication lag under your worst expected write load, not just in a quiet environment. Make the pinning window configurable and set it conservatively. Add a monitoring alert if replication lag exceeds your window, because at that point your read-your-writes guarantee is silently broken.

**Pitfall 4: Fixing the writer's view but not other users who also need freshness.**
The tell: you implement session pinning and close the bug ticket. Three weeks later a new incident arrives: a user changes their account permissions from "admin" to "viewer," but their colleague (a different user, no write token) still sees the admin badge for five minutes because the cache entry for "user permissions" has a five-minute TTL and was never invalidated.
Fix: distinguish between consistency guarantees owed to the writer and to all readers. Permissions, account status, security-relevant fields — these often require synchronous invalidation for all readers, not just pinning for the writer. Session pinning is not a complete answer for data that affects other users' behavior.

**Pitfall 5: Clock skew breaking the session pinning window.**
The tell: you implement "route to primary for 5 seconds after write," using wall-clock time on the application server. In a distributed deployment, application servers have slightly different system clocks. The server that handled the write timestamps the token at T; the server that handles the next read sees the token and computes "T + 5s" using its own clock, which is 3 seconds ahead. The window appears to have already expired. The reader gets the cached stale value.
Fix: use a consistent time source (NTP-synchronized clocks are usually sufficient for windows of several seconds; for tighter windows, use a monotonic sequence number from the write acknowledgment). If the system is single-region with a single app server cluster, clock skew is rarely a problem. If it is multi-region or multi-datacenter, budget for it.

**Pitfall 6: Invalidating in a background job, not in the write path.**
The tell: the write handler enqueues a "invalidate cache for record R" job and returns 200. The job runs asynchronously, typically within a second — fast enough that it looks fine in testing, but under queue backlog or worker failure, the job can be delayed minutes or fail silently.
Fix: synchronous invalidation must be synchronous. The cache.delete call must be in the write path, before the 200 is returned. If the cache delete fails, decide whether that should fail the write or log and continue (for most use cases, log-and-continue is fine — a stale cache is bad but not catastrophic — but make that decision explicitly, not accidentally).

---

## Terms Used

- **Read-your-writes consistency:** A consistency guarantee stating that after a user performs a write, all subsequent reads by that same user will reflect that write. Does not guarantee that other users see the write immediately.

- **Consistency spectrum:** The range from strong consistency (every read reflects the latest write, globally) to eventual consistency (reads will converge to the latest write, but may temporarily return older values). Named intermediate points include read-your-writes, monotonic reads, and causal consistency.

- **Strong consistency:** A guarantee that any read, by any user, immediately reflects the most recent acknowledged write. Requires all reads to consult the authoritative source or for writes to block until all copies are synchronized.

- **Eventual consistency:** A guarantee that all replicas and caches will converge to the same value given sufficient time and the absence of new writes — but no bound is placed on when that convergence happens.

- **Replica:** A copy of a database that receives changes asynchronously from the primary. Read replicas offload read traffic from the primary but may be behind by some amount of replication lag.

- **Replication lag:** The time delay between a write being acknowledged on the primary and that write being applied on a replica. Under normal conditions this is milliseconds; under load or across regions it can be seconds.

- **Session pinning:** A strategy where, after a user writes, that user's subsequent reads are routed directly to the primary (or bypass the cache) for a bounded window, ensuring read-your-writes consistency for the writer without changing the read path for other users.

- **Synchronous invalidation:** A strategy where the write handler evicts the relevant cache entries before acknowledging the write to the caller. The next read for any user on those keys will be a cache miss, hitting the data store fresh.

- **Write-through:** A cache population strategy where a write operation simultaneously updates both the primary data store and the cache, so the cache always holds the current value. More complex than invalidation; introduces risks if the two writes are not atomic.

- **Staleness:** The condition of a cache entry holding a value that no longer matches the current value in the source of truth. A stale entry is not incorrect at the time it was cached — it has since been invalidated by a write.

- **Read path:** The sequence of components consulted when handling a read request — typically: cache check → on miss, data store read → cache populate → return value.

- **Write path:** The sequence of operations executed when handling a write request — typically: validate → write to primary → (optionally) invalidate cache → acknowledge.

- **Origin:** The authoritative data store that the cache is in front of — typically a primary database or a service that owns the data.

- **Cache miss:** A cache lookup that finds no entry (or an expired entry) for the requested key, requiring the system to fetch the value from the origin.

- **TTL (time-to-live):** The duration for which a cache entry is considered valid. After expiry, the next read is a cache miss and the entry is repopulated fresh.

- **Invalidation:** The act of removing or marking as invalid a cache entry, so that the next read for that key will fetch a fresh value from the origin rather than returning the stale cached value.

- **Consistency:** In the context of caching and distributed systems, the degree to which all readers of a piece of data see the same, current value. A highly consistent system offers fewer opportunities for readers to see stale data.

---

## Going Deeper

**Read:**
- The original description of read-your-writes consistency and the other session guarantees appears in Bayou-era distributed systems literature. "Dynamo: Amazon's Highly Available Key-Value Store" (SOSP 2007) gives a production account of the tradeoff between availability and consistency that underlies these decisions — worth reading even though the system is specific, because the framing is general.
- Pat Helland's "Immutability Changes Everything" discusses why event-based invalidation (which appears in Rung 8) is a more natural fit for eventual-consistency systems than TTL-based expiry.

**Practice:**
- Build the reproduction described in the artifact section against a local Postgres instance with a standby replica and a Redis cache. Measure the actual staleness window. Then implement session pinning (a short-TTL Redis key per user, consulted at read time) and verify the window closes for the writer.
- Try implementing synchronous invalidation for the same key. Now remove the session pinning. Does the writer still see their write immediately? Why or why not? (Hint: there is a window between eviction and re-population.)
- Intentionally break the invalidation by using a different key name in the write handler versus the read handler. Observe that the stale entry survives. Fix it.

**Bridge to Rung 8 — Cold-start safety and tag-based invalidation:**
Rung 7 addressed what happens when a hot, populated cache returns the wrong value to the writer. Rung 8 addresses the complementary problem: what happens when the cache is completely empty — after a deployment, a flush, or a cache cluster failure — and every key is cold simultaneously. The stampede problem from Rung 5 returns, but now it is not one expired key, it is every key at once. Rung 8 also introduces tag-based invalidation: rather than enumerating specific cache keys in the write handler (which breaks down when a single write affects dozens of keys across services), you tag cache entries at write time and evict entire tag groups with a single operation. These two problems — cold-start safety and precise fan-out invalidation — are the advanced invalidation problems that follow naturally from the correctness work in Rung 7.
