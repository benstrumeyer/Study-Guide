# Consistency Tradeoffs and Architecting Redis-Backed Systems
> **The architect rung**: Redis is fast and expressive, but asynchronous replication means it is not a linearizable system of record — knowing exactly what that costs you is the difference between a good design and a silent disaster.

**Tier:** Master  ·  **Lesson handle:** Write a one-page design review for a proposed Redis-backed system (e.g., a rate limiter or a distributed lock) that names the exact consistency guarantee under failover, the failure modes, the mitigation (idempotency/reconciliation/fencing), and the explicit conditions under which you would NOT use Redis for it.

---

## Intuition

Imagine a whiteboard in a busy office. Everyone on the team can read and write to it instantly — no trips to the filing room, no waiting. It is fast precisely because it lives in the room with you, not in a vault somewhere. Now imagine the building has a fire drill. When everyone comes back, there is a new whiteboard, but the last thirty seconds of notes are gone because someone was still writing when the alarm went off.

That is Redis under failover in a sentence.

Redis is architected for speed. It keeps data in RAM, it processes commands on a single thread so there are no lock contortions, and it replicates to replicas asynchronously — meaning the primary sends a write to its replicas in the background, after acknowledging the write to your application. The moment you accept that picture, the rest of the lesson falls into place. The primary said "done" before the replica confirmed receipt. If the primary dies right then and the replica is promoted, the write is gone. No error was returned. Your application thinks it succeeded.

This is not a bug. It is an explicit design choice that prioritizes availability and throughput over the kind of durability guarantees a relational database provides. The mismatch between what developers expect ("I stored it, it's safe") and what Redis actually promises ("I stored it in RAM and will try to propagate it") is the root of nearly every dangerous Redis architecture decision.

At the master rung you stop asking "how do I use Redis" and start asking "what does Redis actually promise, and is that promise good enough for this use case?" Sometimes the answer is yes. Sometimes it is a firm no, and knowing when to say no is the senior skill.

---

## What's Actually Happening

### The Replication Model and Its Gap

When you write to a Redis primary, the command is executed immediately in memory and acknowledged to the client. The replication stream — a persistent connection carrying a log of commands — carries that write to each connected replica. The replica applies it asynchronously. The gap between "primary acknowledged" and "replica applied" is called **replication lag**. Under normal conditions on a local network it is measured in low milliseconds. Under load, a slow network, or a replica catching up after reconnecting, it can stretch to seconds or more.

When a primary fails and Sentinel or Cluster promotes a replica, any writes that were in the lag window are permanently lost. They do not reappear when the old primary comes back — in fact, if the old primary rejoins the cluster, it is demoted and its diverged log is discarded.

This means Redis replication is **eventually consistent** in the same sense the term is used in distributed systems: replicas will eventually converge to the primary's state, but there is no guarantee that any given write survives a failover.

### Linearizability Is Not the Default

A **linearizable** system guarantees that every operation appears to take effect atomically at a single point in time, and that point is between the operation's start and end. Once a write returns success, every subsequent read anywhere in the system sees that write. Redis is not linearizable by default because:

1. Replication is asynchronous, so a read from a replica after a successful primary write may return stale data.
2. Failover can roll back an acknowledged write.
3. Redis Cluster partitions its keyspace across nodes, and multi-key operations that cross slots are rejected — you cannot do an atomic read-modify-write across slot boundaries.

If your use case requires linearizability — say, incrementing a bank account balance, issuing a unique ID that must truly never repeat, or deciding whether a user has already claimed a one-time coupon — then Redis alone, without a reconciliation layer on top, is not sufficient.

### The WAIT Command and Its Ceiling

Redis provides the `WAIT` command: `WAIT <numreplicas> <timeout_ms>`. It blocks the client until at least `numreplicas` replicas have acknowledged all prior write commands from that connection, or until the timeout elapses. This looks like a durability knob: if `WAIT 1 100` returns `1`, at least one replica has the write.

The ceiling: `WAIT` is a **best-effort synchronization point**, not a transactional commit. It does not prevent split-brain scenarios. It does not make replication synchronous at the protocol level. If the primary crashes between the write being applied and `WAIT` returning, or if Sentinel fails over before `WAIT` completes, the guarantee evaporates. `WAIT` reduces the probability of data loss; it does not eliminate it. Treat it as a risk-reduction tool, not a correctness guarantee.

### Distributed Locking: the Controversy in Full

Distributed locks on Redis are one of the most debated patterns in backend engineering, and for good reason. The simple version — `SET lock_key client_id NX PX timeout` — is often used naively. Here is what can go wrong:

**The fencing problem.** A client acquires a lock with a TTL of five seconds. It starts doing work. Garbage collection pauses the process for six seconds. The lock expires. Another client acquires the same lock. The first client resumes, does not check whether it still holds the lock, and proceeds to write. Two clients believe they hold the lock simultaneously. This is not a Redis failure — it is a fundamental challenge of leased locks in distributed systems regardless of the backend.

**The failover problem.** A client acquires the lock on the primary. Before replication, the primary crashes. The replica is promoted. It does not have the lock key. Another client acquires the same lock. Now two clients hold the lock.

The **Redlock** algorithm, proposed by the Redis author, attempts to address the failover problem by acquiring a lock on a majority of N independent Redis instances (no shared replication). If the majority acquire succeeds with enough time remaining, the lock is considered held. Critics — most vocally Martin Kleppmann — argue that even Redlock is unsafe because it does not solve the fencing problem: a client can still act after its lock has logically expired if the process is paused, and there is no monotonically increasing fencing token that downstream systems can use to reject stale writes.

The practical takeaway: **for locks that guard correctness-critical, non-idempotent operations involving external systems, Redis alone is not sufficient.** A fencing token from a strongly consistent store (ZooKeeper, etcd, a database sequence) is the principled answer. Redis-based locks are appropriate for soft mutual exclusion — avoiding redundant work, throttling background jobs, coordinating non-critical sections — where occasional duplicate execution is tolerable.

### Atomicity Within a Single Instance

Where Redis excels is single-instance atomicity. Because it is single-threaded, a Lua script executes from start to finish without interleaving. A `MULTI/EXEC` transaction executes its queued commands atomically (though without rollback on error within the block, as covered in L7). `SET NX`, `INCR`, `GETSET` — all of these are atomic by construction.

Single-instance atomicity is a real and powerful guarantee. It is the foundation of correct rate limiters, deduplication windows, and leaderboards. The limit is that it does not survive instance failure without the persistence and replication caveats discussed in L5, L6, and L9.

### Capacity Planning Fundamentals

A system that works at one thousand requests per second may catastrophically fail at ten thousand. Redis capacity planning has three axes:

**Memory.** Redis memory usage is the sum of your data, plus per-key overhead (metadata, encoding overhead, hash-table pointers), plus the per-client output buffer for each connected client. Monitor `used_memory` and `used_memory_rss`. The gap between them (fragmentation) matters: a high `mem_fragmentation_ratio` (above roughly 1.5) means the OS allocator has fragmented physical pages and you are paying memory you cannot use. Set `maxmemory` with an appropriate eviction policy (L5) so Redis degrades gracefully rather than crashing the host.

**CPU.** Redis is single-threaded for command execution. CPU saturation shows up as latency increase rather than throughput crash. The metric to watch is `latency` from `INFO stats` and `LATENCY HISTORY`. A slow Lua script or a large `O(N)` command like `LRANGE` on a massive list will stall every other client for its duration. In newer Redis versions, some background operations (I/O, key expiration) can be offloaded to threads, but the command loop is still serial.

**Network.** At high throughput, the bottleneck is often the NIC or the connection overhead. Pipelining (L7) amortizes round-trip cost. Connection pooling prevents the thundering herd of connection establishment. Monitor `instantaneous_ops_per_sec` and `total_commands_processed`.

### Observability: The Three Numbers You Must Know

At any given moment an architect should be able to answer three questions about their Redis deployment:

1. **Hit rate.** `keyspace_hits / (keyspace_hits + keyspace_misses)`. A dropping hit rate on a cache is the first warning of a problem — it may mean your TTLs are too short, your keyspace grew beyond `maxmemory`, or a population of new keys is cold.

2. **Eviction rate.** `evicted_keys` in `INFO stats`. If you are evicting keys on a store where you cannot afford to lose data, your capacity plan is wrong. If you are evicting on a cache, that is expected behavior — but a sudden spike may indicate a usage change.

3. **Replication lag.** `master_repl_offset` minus `slave_repl_offset` (from `INFO replication`). This is in bytes, not seconds, but it is your proxy for the failover data-loss window. If lag is consistently nonzero and growing, something is wrong: a slow replica, a network partition, or the primary is writing faster than the replica can apply.

---

## The Workflow (Copy This)

This is the architectural evaluation procedure. Run through it before committing to Redis for any new stateful role.

**Step 1: Name the consistency requirement.**
Write one sentence that completes: "This system is broken if ___." Fill in a concrete failure. "This system is broken if the same coupon code can be redeemed twice." "This system is broken if a rate limit allows a burst 10% above the limit under failover." "This system is broken if a background job runs twice occasionally." The severity of the answer determines the rest.

**Step 2: Trace the failure path.**
Ask: what happens to this state if the primary dies right after an acknowledged write? Draw the sequence:
- Write acknowledged by primary.
- Primary crashes before replication.
- Replica promoted.
- Replica does not have the write.
- Your application reads — what does it see? What does it do with that?

If the answer to "what does it do with that?" is "issues a duplicate charge" or "allows an invalid action," Redis as the sole source of truth is the wrong choice.

**Step 3: Identify the mitigation.**
For every failure you found in Step 2, name the mitigation:
- **Idempotency key in the database of record.** Even if Redis loses the write, the authoritative store has a uniqueness constraint. Redis is a fast lane; correctness lives in the slow lane.
- **Reconciliation job.** A periodic sweep compares Redis state to the database and corrects divergence. This bounds the inconsistency window but does not eliminate it.
- **Fencing token.** For locking scenarios, the resource being protected checks an ever-increasing token before applying the write. A stale lock holder's token is rejected.
- **Idempotent consumers.** For Streams and Pub/Sub (L8), design consumers so re-processing a message produces the same outcome.

**Step 4: State the residual risk explicitly.**
After your mitigations, what can still go wrong and how likely is it? "Under a primary failure, at most N seconds of rate-limit state may be lost, which could allow a brief burst above the limit. This is acceptable for the use case." Or: "This is not acceptable — escalate to a stronger consistency store."

**Step 5: State the conditions under which you would NOT use Redis.**
This is the discipline that separates an architect from a developer who defaults to the technology they know. Write down: "We would not use Redis for this role if: [conditions]." See the Produce the Artifact section for a worked example.

**Step 6: Define your observability baseline.**
Before you ship, specify: what hit rate triggers an alert? What eviction rate is acceptable? What replication lag SLA do you set? What is the on-call runbook for each alarm?

---

## Produce the Artifact

Below is a one-page design review template, filled in for a concrete example: a **distributed rate limiter**. This is the artifact you write at the end of this lesson. After reading it, write your own for a different system (a distributed lock gating a payment operation, an inventory reservation, or a session store).

---

### Design Review: Redis-Backed Rate Limiter

**System:** API gateway rate limiter, 1000 req/min per user, enforced at edge nodes.

**Redis role:** Store per-user request counts with a sliding or fixed window. Each edge node increments a key on each request and checks the count against the limit.

---

**Consistency guarantee under normal operation**

Within a single Redis instance, `INCR` is atomic. A Lua script that implements the sliding window — increment, expire, check — executes without interleaving. Under normal operation the rate limiter is correct: no two concurrent requests can race past the limit on a single instance.

**Consistency guarantee under failover**

Redis replication is asynchronous. On primary failure, writes in the replication lag window are lost. After failover:

- Counts reset to the last replicated snapshot.
- Users who had already consumed quota in the lost window appear to have fresh quota.
- This means a brief burst above the stated limit is possible immediately after failover.

The window of risk is bounded by the replication lag at the moment of failure — typically low milliseconds on a healthy cluster, potentially seconds under load. `WAIT 1 200` before returning a rate-limit decision reduces this window but does not eliminate it.

**Failure modes**

| Failure | Effect | Severity |
|---|---|---|
| Primary crashes, lag window lost | Brief burst above limit | Low-Medium |
| Network partition between edge nodes and Redis | Requests fail open or fail closed depending on error handling | High |
| Lua script takes > 1ms at P99 | Latency spike for all users sharing the instance | Medium |
| Eviction of rate-limit keys under memory pressure | Keys gone = counter reset = burst allowed | Medium |
| Clock skew between edge nodes | Inconsistent window boundaries | Low |

**Mitigations**

- **Accept the brief burst.** For most APIs, allowing a 1–2 second burst above the limit on failover is acceptable. Document this as the SLA: "Rate limiting is accurate to within one replication lag window on failover events." Do not over-engineer a soft limit.
- **Fail closed on Redis unavailability.** If Redis is unreachable, return 429. This is safer than fail-open (unlimited traffic). Expose a configuration flag to switch to fail-open for internal tooling where downtime is worse than overuse.
- **Set `maxmemory-policy noeviction` on the rate-limit instance.** If the rate-limit store fills up, you want an error you can alert on — not silent key eviction that resets counters.
- **Use a dedicated Redis instance or logical database** for rate limiting, isolated from cache workloads that have a legitimate eviction policy.
- **Instrument `keyspace_misses` on rate-limit keys.** A miss means the key expired normally (expected) or was evicted (not expected). Alert on evictions.

**Observability SLAs**

- Replication lag alert: > 100ms sustained for 30 seconds.
- P99 command latency alert: > 5ms.
- Evicted keys alert: any nonzero value on the rate-limit instance.
- Hit rate: not applicable (rate-limit keys intentionally expire; misses are expected).

**Conditions under which we would NOT use Redis for this role**

1. **If the rate limit is a hard financial or legal control** (e.g., metered billing where overages above the limit result in incorrect invoices): Redis's failover window makes it unacceptable as the sole enforcer. The authoritative count must live in a strongly consistent store (PostgreSQL with a row lock, or a counter in a CP system). Redis can serve as a fast pre-check to reduce database load, but the database is the source of truth.
2. **If the cluster has no replication at all** (single standalone node): a node restart wipes all counts. Acceptable only for development or non-critical internal tooling.
3. **If the business requires zero false negatives** (no user is ever allowed above the limit, even transiently): the asynchronous replication model disqualifies Redis. Move to a synchronous CP store or accept the tradeoff consciously.

---

**Write your own design review now.** Choose one of these systems:
- A distributed lock controlling access to a payment processor (one charge per order)
- An inventory reservation system (decrement stock, never go negative)
- A session token store for authentication

For each, complete all sections: normal-operation guarantee, failover guarantee, failure mode table, mitigations, observability SLAs, and the explicit rejection conditions.

---

## Pitfalls

**Pitfall 1: Treating an acknowledged write as durable.**
The fix: Never use Redis as the sole record of a write that cannot be lost. If you write to Redis and then return success to the user without writing to a durable store, you have made Redis your database. Add a synchronous write to a durable store, or accept that the data has a loss window.

**Pitfall 2: Using `KEYS *` in production to inspect state.**
The fix: `KEYS` blocks the server for O(N) time across the full keyspace. Use `SCAN` with a cursor and a `MATCH` pattern. This was covered in L3, but it is worth repeating here because it appears in debugging and monitoring scripts that developers run "just once" in production.

**Pitfall 3: Assuming Redlock is safe for correctness-critical locks.**
The fix: For any lock guarding a non-idempotent operation on an external resource (database write, payment charge, file creation), use a fencing token from a strongly consistent store. Redis-based locks are appropriate for soft coordination only. Read the Kleppmann critique of Redlock before committing to it in a high-stakes context.

**Pitfall 4: Running cache and durable state on the same instance with an eviction policy.**
The fix: Cache data should live on a Redis instance with an appropriate eviction policy (allkeys-lru, allkeys-lfu). Durable state — rate-limit counters, session tokens, locks — should live on a separate instance with `noeviction`, so that memory pressure on the cache never silently deletes your application state.

**Pitfall 5: Setting TTLs without modeling what a miss means.**
The fix: Every TTL is an implicit assertion: "If this key is missing, [behavior X] is acceptable." Before setting a TTL, finish that sentence. If the answer is "the user gets an error" or "the counter resets to zero and the user can bypass the limit," you either need a longer TTL, persistence, or a different data store.

**Pitfall 6: Not planning for Lua script latency.**
The fix: A Lua script that calls external resources, loops over thousands of keys, or performs expensive computation blocks the entire Redis server for its duration. Profile scripts before deploying. Set a soft limit on script execution time. Prefer short, targeted scripts over omnibus logic.

**Pitfall 7: Using Cluster for multi-key atomic operations without hash tags.**
The fix: Redis Cluster assigns each key to a hash slot, and multi-key operations (MGET, MSET, transactions, Lua scripts) must have all keys in the same slot. Use **hash tags** — a substring in curly braces in the key name — to force co-location: `{user:1234}:counter` and `{user:1234}:lock` will always share a slot. Without this, multi-key operations return CROSSSLOT errors in production.

**Pitfall 8: Conflating Pub/Sub fire-and-forget with a durable queue.**
The fix: If a subscriber is disconnected when a Pub/Sub message is published, the message is lost. Use Redis Streams with consumer groups (L8) if your use case requires at-least-once delivery. Use a dedicated message broker if you need complex routing, replay, or strong ordering guarantees across a cluster.

**Pitfall 9: No runbook for "Redis is down."**
The fix: Before you ship Redis into the critical path, write and test the degraded-mode behavior. Does your application fail open or fail closed? Does it queue writes and replay them? Does it fall back to the database? "We'll figure it out when it happens" is not an architecture.

**Pitfall 10: Ignoring memory fragmentation.**
The fix: A high `mem_fragmentation_ratio` (check `INFO memory`) means the OS allocator has fragmented physical pages and your effective memory capacity is lower than `maxmemory`. Defragmentation can be enabled in newer Redis versions. Monitor this metric and include it in capacity planning; a sudden fragmentation spike often precedes OOM conditions.

---

## Terms Used

**Replication lag** — The delay between a write being applied on the primary and the same write being applied on a replica. Measured in bytes of replication offset or estimated milliseconds; determines the data-loss window on failover.

**Linearizability** — A correctness property where every operation appears to take effect atomically at a single moment in time between its invocation and response. Redis does not provide linearizability across replication by default.

**WAIT** — A Redis command that blocks the client until a specified number of replicas have acknowledged all prior writes from that connection, or until a timeout. A best-effort synchronization tool, not a transactional commit.

**Fencing token** — A monotonically increasing number associated with a lock acquisition, passed to the protected resource. The resource rejects writes from lock holders presenting a token lower than the highest seen, preventing stale lock holders from corrupting state.

**Redlock** — A distributed locking algorithm that acquires a lock on a majority of N independent Redis instances to tolerate single-node failure. Subject to the fencing problem; appropriate only for soft coordination where occasional duplicate execution is tolerable.

**Split-brain** — A scenario where two nodes simultaneously believe they are the authoritative primary, leading to conflicting writes and diverged state.

**Fail open / fail closed** — Fail open means granting access when the enforcing system is unavailable; fail closed means denying access. Rate limiters should generally fail closed. Authentication systems almost always should.

**Hash tag** — A substring enclosed in `{...}` in a Redis key name. Redis Cluster uses only the hash-tag portion to compute the hash slot, allowing multiple keys to be co-located on the same node and eligible for multi-key atomic operations.

**mem_fragmentation_ratio** — The ratio of `used_memory_rss` (memory held by the OS for Redis) to `used_memory` (memory Redis believes it is using). A high ratio indicates fragmentation; effective capacity is lower than configured `maxmemory`.

**Idempotency** — A property of an operation such that applying it multiple times produces the same result as applying it once. Idempotent operations are safe to retry after a failure without fear of duplicate effects; they are the primary defense against the "was the write applied?" uncertainty that distributed systems introduce.

**Reconciliation** — A process (often a periodic background job) that compares two stores or states and corrects divergences. The fallback correctness mechanism when real-time consistency is not achievable.

**Eviction** — The removal of a key by Redis when `maxmemory` is reached, according to the configured eviction policy. Different from key expiration (TTL-driven). Eviction is silent by default and must be monitored via `evicted_keys`.

**noeviction** — An eviction policy that returns an error on write commands when `maxmemory` is reached, rather than silently removing keys. Appropriate for stores where data loss via eviction is unacceptable.

---

## Going Deeper

This lesson synthesized the full Redis curriculum. If you want to push further:

**Understand the CP/AP tradeoff formally.** Read the original CAP theorem paper by Eric Brewer and the follow-up by Gilbert and Lynch, then read Kyle Kingsbury's "Call Me Maybe" series on Redis — it documents real-world consistency failures under partition. This grounds everything in this lesson in empirical evidence.

**Read the Kleppmann vs. Antirez debate on Redlock.** Martin Kleppmann's "How to do distributed locking" and Salvatore Sanfilippo's response are both available online. Reading both sides gives you the vocabulary and the arguments to make an informed call in a design review.

**Study etcd and ZooKeeper.** These are CP stores that provide linearizable writes, watch notifications, and leader election with fencing tokens. Knowing what they offer and at what latency cost clarifies exactly when to reach for them instead of Redis.

**Operate Redis in staging under failure injection.** Use tools like `tc netem` to introduce network delay, kill primaries intentionally, and observe failover behavior. Reading about replication lag is one thing; watching your application drop writes in a controlled environment builds the instinct that makes you a better architect.

**Design your own hybrid architecture.** The pattern that works in practice: Redis as a fast lane for reads and soft controls (cache, rate limiting, session), a relational database as the system of record for correctness-critical state, and a reconciliation or dual-write layer that keeps them aligned. Designing and stress-testing this boundary is the graduate-level exercise that no lesson can replace — it requires your specific use case, your failure budget, and your team's operational maturity.

> This is the final rung of the Redis curriculum. The mental model to carry forward: Redis is one of the most useful tools in the stack, and it will silently betray you the moment you ask it to be something it is not. The architect's job is to know the exact boundary, state it clearly in design documents, and build the mitigations that live outside that boundary. Every tradeoff documented here is a tradeoff you can own — the ones that hurt are the ones no one wrote down.
