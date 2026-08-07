---
tags: [redis, study-guide, debugging]
---

# Redis: Debugging at Staff Level

> How an in-memory, single-threaded, asynchronously-replicated store actually fails — and the ordered moves that corner each failure instead of chasing symptoms.

Most Redis "bugs" are not bugs in Redis. They are collisions between four of its defining properties and an application that quietly assumed those properties away: it is **single-threaded** (one slow command stalls everyone), it lives **in RAM** (memory is a hard ceiling, not a soft one), it forgets on purpose (**TTLs and eviction** silently remove data), and it replicates **asynchronously** (an acknowledged write can still vanish on failover). A staff engineer debugging Redis is usually finding the place where the code trusted a guarantee Redis never made. This page is the playbook for doing that fast. It assumes [the tools page](./tools.md) for the instruments and [the concepts ladder](./concepts.md) for the vocabulary.

---

## How this layer fails

The characteristic failure modes of Redis are specific, and naming them is half the diagnosis:

- **Head-of-line blocking from one expensive command.** Because there is a single thread, an unbounded `HGETALL`, `SMEMBERS`, `LRANGE 0 -1`, `KEYS`, or a heavy Lua script does not merely make itself slow — it freezes *every other client* behind it. Latency spikes system-wide while the CPU is busy on one caller's O(N) request. This is the single most common "Redis is slow" root cause.

- **Memory-ceiling behavior change.** When the dataset reaches `maxmemory`, Redis's behavior *changes discontinuously* according to the eviction policy: it starts discarding keys (`allkeys-*`/`volatile-*`) or rejecting writes (`noeviction`). Neither is a crash, so it is easy to miss — the app just starts getting misses or write errors that weren't there yesterday.

- **Silent data disappearance.** A key that "should be there" isn't, because a TTL expired, an eviction policy dropped it under memory pressure, or a failover promoted a replica that never received the write. All three look identical from the application (`GET` returns nil) and none of them raise an error. Distinguishing *which* disappearance you're looking at is the whole game.

- **Persistence stalls masquerading as latency bugs.** A `BGSAVE` fork or an AOF rewrite on a large dataset copies memory pages under copy-on-write; on a big instance this fork and the subsequent write pressure stall the event loop periodically. The symptom is rhythmic latency spikes that SLOWLOG can't explain because no *command* was slow.

- **Replication lag and failover write-loss.** Replicas apply the primary's stream asynchronously. A lagging replica serves stale reads; a failover during that window promotes a replica missing the primary's most recent writes, and those writes are simply gone. The application saw a successful `SET` and is now staring at data that doesn't exist.

- **Stampede / thundering herd.** A hot key expires and hundreds of concurrent requests all miss at once, all fall through to the backend, and all try to recompute and rewrite it simultaneously — converting a cache into a load amplifier at exactly the worst moment.

- **Client-side and connection failures dressed as server problems.** Connection-pool exhaustion, a slow consumer with a ballooning output buffer, a client library inserting surprise round-trips, or timeouts set below the real p99 — all present as "Redis is broken" when Redis is fine.

- **Cross-slot and encoding surprises in Cluster.** A multi-key command that worked on a single instance fails once the keys hash to different slots; or a value silently falls out of its compact internal encoding as it grows, and memory jumps for no visible reason.

---

## The triage sequence — the first fifteen minutes

The order below is not arbitrary. It runs from the cheapest, most-likely, most-catastrophic-if-true checks toward the subtle ones, so you rule out the things that are both common *and* system-wide before you go spelunking.

1. **`INFO` first — read the vital signs before forming a theory.** In under a minute you are checking: is `used_memory` near `maxmemory` and is `evicted_keys` climbing (memory-ceiling behavior)? Did the last `BGSAVE`/AOF write succeed (`rdb_last_bgsave_status`, `aof_last_write_status`)? On a replica, is `master_link_status` up and `master_last_io_seconds_ago` small (replication healthy)? What is the hit rate and ops/sec? This first look eliminates or confirms the *whole-system* causes — memory pressure, failed persistence, broken replication — that would otherwise waste an hour of command-level hunting. You check it first because if it's the answer, nothing downstream matters.

2. **`SLOWLOG GET` — is one command shape eating the single thread?** If step 1 was clean, the next most common cause is head-of-line blocking. Read SLOWLOG not for the single slowest entry but for the *repeating* command shape, and look at its **arguments** — a slow `HGETALL user:42` is a data-model problem (an unbounded hash), not a Redis problem. This is second because it's the most likely command-level cause and the fix is concrete.

3. **`LATENCY HISTORY` / `LATENCY DOCTOR` — if latency is bad but SLOWLOG is clean.** A clean SLOWLOG under bad latency is itself a strong signal: the stall is *out-of-band*. LATENCY will time-stamp fork events, expiry cycles, and AOF activity and often name the cause. This is third because it catches exactly the residue the first two steps leave behind.

4. **Measure round-trip from the app host (`redis-cli --latency`).** Only now, having cleared server-internal causes, do you test the path between application and Redis. If server-side latency is clean but round-trip is bad, the fault is the network, the connection pool, or the client — a completely different investigation. Doing this earlier tempts you to blame the wire for a problem inside the server.

The discipline is: **whole-system health → single-thread contention → out-of-band stalls → the network.** Each step is cheap and each rules out a category, so by minute fifteen you've localized to a layer rather than a guess.

---

## Localizing the fault — cutting the search space in half

Redis debugging has a handful of clean bisections that turn a vague symptom into a bounded one:

- **Server or client? Latency from two vantage points.** Compare `redis-cli --latency` run *on the Redis host* against the same run *from the app host*. If the local number is fine and the remote number is bad, everything between the two — network, pool, client library — is suspect and Redis itself is exonerated. This single comparison eliminates half the possible causes in one move.

- **Data or timeline? SLOWLOG vs. LATENCY.** SLOWLOG sees only time spent *inside a command*; LATENCY sees stalls the event loop suffered *regardless of any command*. If the offender shows in SLOWLOG, it's a command/data-shape problem you fix in the app. If latency is bad but SLOWLOG is empty, it's an out-of-band event (fork, expiry, AOF, swap) you fix in configuration or provisioning. Which log lights up bisects the entire problem space.

- **Which disappearance? Reproduce the missing key deliberately.** When a key is unexpectedly gone, you have three suspects — TTL, eviction, failover. Check `TTL` on a sibling key that *should* still exist (is expiry firing too aggressively?); check `evicted_keys` in `INFO` and whether you're at `maxmemory` (eviction?); check replication and whether a failover happened in the window (lost write?). Each has a distinct fingerprint, and confirming one rules out the other two.

- **Primary or replica? Read the same key from both.** For "stale data" complaints, `GET` the key on the primary and on the replica the client actually reads from. If they differ, you've localized to replication lag, and `master_last_io_seconds_ago` quantifies it. If they agree, the staleness is in the application's own caching, not Redis.

- **Bisect the keyspace by prefix.** For "memory is growing" or "something is wrong with a feature's data," a `--scan --pattern 'feature:*'` census with `MEMORY USAGE` splits the keyspace by feature and points at the growing prefix, turning "Redis is full" into "the `stream:events:*` prefix stopped being trimmed."

- **Bisect a Lua/transaction problem by shrinking it.** A script or `MULTI/EXEC` block behaving wrongly gets cut in half: run the first few commands, inspect state, run the rest. Because per-command execution is atomic and ordered, you can reason precisely about the intermediate state at any cut point.

---

## The hard bugs

**1. The stampede (thundering herd).** A hot key expires; a burst of concurrent requests all miss, all recompute, all hammer the backend and each other. The nightmare property is that it is *load-triggered* — it only appears at the traffic level where the herd is big enough, so it never shows in testing and always shows on your biggest day. A staff engineer corners it by first *proving* it: watch `keyspace_misses` and backend call count spike in lockstep the instant a hot key's TTL fires. Then the fix is structural, not incidental — request coalescing / a short per-key recompute lock so exactly one caller rebuilds, jittered TTLs so a cohort of keys created together doesn't expire in the same instant, and probabilistic early recomputation so the value is refreshed *before* it expires. TTL alone never prevents this; that's the trap. See [the stampede lesson](./lessons/L04-caching-patterns-and-stampede-control.md).

**2. The failover write-loss window.** A client `SET`s a value, gets an OK, the primary dies before replicating it, a replica is promoted, and the write is gone — with no error anywhere. This is a true heisenbug of distributed Redis: it only manifests in the narrow window between an un-replicated write and a failover, so it's rare, non-reproducible on demand, and devastating when the data was a payment or a uniqueness claim. You corner it not by "fixing Redis" — asynchronous replication makes the loss *possible by design* — but by refusing to make Redis the system of record for anything that can't tolerate it: idempotency keys and fencing tokens so a replayed or lost operation is safe, reconciliation against a durable store as the real backstop, and `WAIT` to *reduce* (not eliminate) the window where the guarantee matters. The staff move is recognizing the class of data that must never live only in Redis. See [the consistency lesson](./lessons/L10-consistency-tradeoffs-and-system-design.md) and [consensus & replication](../consensus-replication/_index.md).

**3. The periodic fork stall.** Every N minutes, latency spikes across all clients for a few hundred milliseconds, then recovers. SLOWLOG is clean because no command was slow. This is the persistence fork: `BGSAVE` or AOF rewrite copies pages under copy-on-write, and on a large instance the fork itself plus the ensuing memory pressure stalls the event loop. It's a prod-only bug because it scales with dataset size and write rate — invisible on a small test set. You corner it by correlating `LATENCY HISTORY` spike timestamps against the persistence schedule; when they line up with fork events, you've found it. The remedies are operational (persist on a replica rather than the serving primary, tune the save policy, provision for the fork's memory overhead), not a code fix.

**4. The synchronized expiry avalanche.** Millions of keys created in the same burst (a bulk import, a cache warm) with the same TTL all expire in the same instant, and the background expiry cycle plus the sudden flood of misses spikes both CPU and backend load simultaneously. It's insidious because the cause happened *hours earlier* at write time, not when the pain appears. You corner it by spotting the pattern — a latency/miss spike at a fixed interval after a known bulk write — and prevent it by jittering TTLs at creation so the expiry is spread across a window instead of a spike.

**5. The encoding cliff and the slow-growing giant key.** A hash, set, or sorted set sits happily in its compact internal encoding until it crosses the size threshold, "upgrades" to the general representation, and memory (and per-operation cost) jumps. Meanwhile a list or stream that a producer forgot to cap grows without bound until a formerly-instant `LRANGE`/`HGETALL` becomes a thread-freezing O(N) monster. Both are slow-motion bugs — nothing is wrong until, one day, it is. You corner them with `OBJECT ENCODING` to confirm a structure fell out of its compact form and `--bigkeys` to surface the giant, then trace back to the code path that stopped bounding growth (a missing `MAXLEN` on a stream, an `LTRIM` that never runs, a set that only ever gets `SADD`).

---

## False trails

These are the symptoms that reliably send people to the wrong cause:

- **"Redis is slow" ⇒ people scale Redis up.** Almost always it is *one* O(N) command head-of-line-blocking the single thread, or an out-of-band fork stall. Adding RAM or CPU doesn't help a single thread stuck on one caller's `HGETALL`. SLOWLOG/LATENCY find the real cause; provisioning masks it at best.

- **"The key vanished" ⇒ people suspect a bug in their write path.** The write was fine; a TTL expired it, eviction dropped it under memory pressure, or a failover lost it. Chasing the writer wastes hours — check expiry, eviction, and failover *first*.

- **High latency ⇒ people blame the network.** Sometimes true, but if Redis's own `LATENCY HISTORY` shows internal stalls, the network is innocent. Measure both vantage points before touching the network.

- **Low hit rate ⇒ people raise TTLs.** If eviction is dropping hot keys under memory pressure, longer TTLs make it *worse* by keeping more data resident. The real fix is more memory headroom or a better eviction policy — check `evicted_keys` before touching TTLs.

- **"Pub/Sub is dropping messages" ⇒ people debug Redis.** Pub/Sub is fire-and-forget by design: a subscriber not connected at publish time never receives the message, and there is no bug to find. The real answer is that Pub/Sub was the wrong tool and the use case needed Streams. See [the messaging lesson](./lessons/L08-messaging-pubsub-and-streams.md) and [message queues](../message-queues/_index.md).

- **A multi-key command "broke after we scaled" ⇒ people suspect corruption.** In Cluster, keys on different hash slots can't participate in one multi-key command; the fix is hash tags to co-locate them, not a data-integrity investigation.

- **`mem_fragmentation_ratio` looks high ⇒ people think there's a leak.** High RSS relative to logical memory is fragmentation, a different problem from data growth, with different remedies. Reading the wrong number sends the fix in the wrong direction.

---

## When to stop debugging

A staff engineer knows that root cause is a luxury the customer isn't paying for during an outage. The judgment is: **stabilize first when the system is actively hurting, root-cause after, and never lose the evidence in between.**

Stop root-causing and mitigate now when: the instance is at or over `maxmemory` and writes are failing or hot data is being evicted; latency is degrading every client and you have a rollback or a traffic shed available; a failover has left you unsure whether data is consistent; or a stampede is amplifying load in real time. In each case the mitigation is faster and safer than the diagnosis — raise the ceiling or shed load or roll back the deploy that changed key behavior — and the fault will still be there to study once customers stop feeling it.

But mitigate *without destroying the evidence*, because in-memory state is uniquely perishable — a restart erases the very keyspace, counters, and buffered logs you'd need to understand what happened. So before you restart or fail over: capture `INFO` (all sections), pull `SLOWLOG` and `LATENCY HISTORY` (both are in-memory ring buffers that a restart wipes and traffic overwrites), snapshot the relevant metrics window, and if the mystery is in the data, take an RDB snapshot *before* changing anything so the smoking gun is preserved on disk. Prefer mitigations that keep evidence: shedding traffic or failing reads over to a replica preserves the sick primary's state for autopsy, whereas a hard restart destroys it.

The line to hold: reach for a permanent config or code change *only* after the fire is out. Changing the eviction policy, the persistence schedule, or a key's TTL in the middle of an incident, under pressure, without knowing the cause, is how a one-hour outage becomes a three-hour one. Stabilize, preserve, *then* diagnose. See [SRE reliability engineering](../sre-reliability-engineering/_index.md) for the incident discipline this sits inside.

---

## See also
- [Tools — the instrument panel](./tools.md)
- [Concepts ladder](./concepts.md)
- [Caching patterns & stampede control (L04)](./lessons/L04-caching-patterns-and-stampede-control.md)
- [Consistency tradeoffs & system design (L10)](./lessons/L10-consistency-tradeoffs-and-system-design.md)
- Sibling guides: [Caching](../caching/_index.md) · [Message queues](../message-queues/_index.md) · [SRE reliability engineering](../sre-reliability-engineering/_index.md)
