# Scaling Out: Replication, Sentinel, and Cluster
> **One box is a single point of failure**: distribute Redis across machines to survive hardware death, spread read load, and shard data that outgrows a single node's RAM.

**Tier:** Expert  ·  **Lesson handle:** Stand up a small replicated setup, trigger a failover (manually or via Sentinel) and observe the promotion and any lost writes, then reason about how Redis Cluster's hash slots would shard a real keyspace and which of your multi-key operations would break.

---

## Intuition

Picture a restaurant kitchen. One head chef (the primary) owns every ticket and calls every dish. Two sous-chefs (replicas) shadow every move — they hear every order called out and mirror the prep — but they don't take orders from the dining room directly. If the head chef collapses, a sous-chef can step up. Diners who only want to read the menu (read queries) can talk to a sous-chef directly. But here is the catch: the sous-chefs are always a few seconds behind. The head chef called "fire the risotto" but the word hadn't reached them yet when you walked in and asked what's being cooked. That lag — asynchronous replication — is the central tension of this lesson.

Now imagine the restaurant grows so large that one kitchen physically cannot hold all the food. You open three kitchens across the city (Redis Cluster), and you divide the menu into sections: kitchen A owns appetizers, kitchen B owns entrees, kitchen C owns desserts. A waiter taking an order knows exactly which kitchen to shout to. But a customer who orders a starter and a dessert in a single breath creates a problem: the order touches two kitchens at once, and neither kitchen can execute it atomically.

Those two analogies — **async lag** and **cross-shard atomicity** — are everything this lesson is about.

---

## What's actually happening

### Primary/Replica replication

When you configure a Redis instance as a replica of a primary with `REPLICAOF <host> <port>`, a two-phase handshake begins:

1. **Full sync (FULLRESYNC):** The replica connects. The primary forks itself, writes an RDB snapshot in the background, and streams that snapshot to the replica. While the snapshot is being generated and sent, the primary buffers new write commands in a backlog ring buffer (the `repl-backlog`).
2. **Partial sync (PSYNC):** Once the snapshot is loaded, the replica sends back its replication offset. From this point forward, the primary sends a continuous stream of write commands. If the replica disconnects briefly and reconnects, it can catch up from the backlog rather than triggering another full sync — as long as its offset is still within the backlog window.

Replication is **asynchronous**. The primary does not wait for replicas to acknowledge a write before confirming it to the client. The `WAIT numreplicas timeout` command lets you block until at least N replicas have caught up to the current offset, but this is advisory — it's a synchronization fence, not a hard commit guarantee, because a replica could still fail after acknowledging.

**Read scaling:** Replicas can serve read commands directly. Clients configure a list of replica addresses and send `GET`, `LRANGE`, `SMEMBERS`, and similar commands there. This works well for use cases that tolerate stale reads (caches, analytics, leaderboard views). It works poorly for anything that needs read-your-own-writes consistency, because the write went to the primary and the replica might not have applied it yet.

**Replication lag** is observable: `INFO replication` on any replica shows `master_last_io_seconds_ago` and `slave_repl_offset` versus the primary's `master_repl_offset`. The delta in offsets, divided by write throughput, gives you an approximate lag in seconds. Under heavy write load this can grow to seconds or more.

### Sentinel: monitoring, quorum, and failover

A single primary plus replicas is not self-healing. If the primary dies, a human (or a script) must manually promote a replica. Sentinel automates this.

Sentinel is a separate process (you run it with `redis-sentinel sentinel.conf`). You run an **odd number of Sentinel instances** — three is the canonical minimum — typically on separate machines from the Redis data nodes themselves.

Each Sentinel:
- Sends `PING` to the primary every `sentinel down-after-milliseconds` interval.
- If it stops responding, that Sentinel marks the primary **subjectively down (SDOWN)**.
- Sentinels gossip with each other. If a **quorum** (configurable, typically majority) of Sentinels agree the primary is unreachable, it becomes **objectively down (ODOWN)**.
- One Sentinel is elected leader among those that agree. The leader chooses the replica with the smallest replication lag (lowest offset delta) and sends it `REPLICAOF NO ONE`, promoting it to primary.
- The leader reconfigures remaining replicas to follow the new primary.
- The leader publishes the new primary address on Sentinel's Pub/Sub channel. Client libraries that are Sentinel-aware subscribe to this channel and transparently reconnect.

**Failover window:** From the moment the primary goes silent to the moment a new primary is accepting writes is typically tens of seconds with default configuration. During that window, **no writes succeed** — the old primary is dead and the new one is not yet promoted. Any writes the old primary had received but not yet replicated to the chosen replica are **permanently lost**. This is the data loss window L06 and L08 hinted at.

```mermaid
sequenceDiagram
    participant P as Primary
    participant S1 as Sentinel 1
    participant S2 as Sentinel 2
    participant R as Replica

    S1->>P: PING
    P--xS1: no response
    S1->>S1: mark primary SDOWN
    S1->>S2: gossip, primary unreachable
    S2->>P: PING
    P--xS2: no response
    S2->>S2: mark primary SDOWN
    Note over S1,S2: quorum reached, primary is ODOWN
    S1->>R: REPLICAOF NO ONE
    R-->>S1: OK, promoted to primary
    S1->>S2: publish new primary address
```
*Sentinels gossip to reach quorum on the primary's failure before one of them elects and promotes a replacement.*

**Split-brain:** If a network partition isolates the primary from Sentinels but it can still reach some clients, it continues accepting writes for itself. Those writes will be lost when the partition heals and it is demoted. The `min-replicas-to-write` and `min-replicas-max-lag` directives on the primary mitigate this: if fewer than N replicas are caught up within the lag threshold, the primary stops accepting writes. This trades availability for safety.

### Redis Cluster: hash slots and sharding

When your dataset outgrows a single node's RAM, you need horizontal partitioning. Redis Cluster provides this natively without a proxy layer.

**Hash slots:** The keyspace is divided into **16,384 slots** (numbered 0–16383). Every key maps to a slot via `CRC16(key) mod 16384`. Every master node in the cluster owns a contiguous or non-contiguous subset of those slots. A three-primary cluster might divide slots roughly as: node A owns 0–5460, node B owns 5461–10922, node C owns 10923–16383.

To know which slot a key maps to you can run: `CLUSTER KEYSLOT mykey`. This is useful when designing your keyspace.

**MOVED and ASK redirections:** When a client sends a command to the wrong node for a given key, the node does not forward the command — it returns a `MOVED <slot> <host>:<port>` error. A cluster-aware client library caches a local slot map and redirects automatically. On a first connection or after resharding, the map may be stale, so redirections are expected and normal. During slot migration, the source node may return `ASK <slot> <host>:<port>` instead of `MOVED` — the distinction is that `ASK` is temporary (migration in progress) while `MOVED` is permanent. The client must send `ASKING` to the target node before replaying the command, telling the target to accept commands for a slot it does not yet officially own.

**Multi-key constraints:** Here is the hard wall. Redis Cluster **will refuse any command that touches keys in different slots**. `MSET key1 val1 key2 val2` fails if `key1` and `key2` hash to different slots. `SUNIONSTORE dest set1 set2` fails if `set1` and `set2` are in different slots. Lua scripts and transactions (MULTI/EXEC) are also constrained to a single slot. This is not a bug — it's a deliberate consequence of the sharding model; there's no way to atomically coordinate across two independent nodes without distributed transactions, and Redis Cluster does not implement those.

**Hash tags:** The escape hatch is hash tags. If a key contains `{...}`, only the part inside the braces is used for slot calculation. So `user:{1001}:profile` and `user:{1001}:settings` both hash to the same slot (the slot of `1001`), regardless of the surrounding text. This lets you co-locate related keys on the same node intentionally. Use hash tags surgically — overuse (hashing everything to `{app}`) defeats sharding by cramming all keys onto one slot.

**Cluster topology:** Every primary node in a cluster can (and in production should) have one or more replicas. Replica promotion within the cluster is automatic: replicas run an internal election when they detect their primary is gone. Cluster has its own internal quorum mechanism using a gossip protocol — nodes exchange `PING`/`PONG` messages and mark each other as failed when enough nodes agree they are unreachable. If an entire primary fails with no surviving replicas for its slot range, the cluster marks that slot range as unavailable and stops serving those keys entirely. This is called a **cluster down** state for the affected slots.

**Resharding:** Moving slots between nodes is live and non-blocking. The `redis-cli --cluster reshard` command migrates keys from source to target one slot at a time using `MIGRATE`. During migration of a slot, the `ASK` redirection protocol keeps clients functional. Resharding is how you add capacity — spin up a new node pair (primary + replica), then migrate some slot ranges to it.

### HyperLogLog: approximate cardinality at scale

At the scale where Redis Cluster makes sense, you often also need to count distinct items cheaply — unique visitors per page, distinct IPs hitting an endpoint, unique search queries today. Storing every distinct value in a Set and calling `SCARD` works at small scale but breaks down when the set contains millions of items.

HyperLogLog (HLL) is a probabilistic data structure that estimates the cardinality of a set using a fixed, small amount of memory (under 12 KB per key, regardless of how many distinct items you've added). The trade-off is accuracy: it introduces a small, bounded standard error (verify the current documented error rate in Redis docs rather than relying on this text). For "how many unique users visited today," a small error is almost always acceptable. For "did this specific user visit today," HLL is the wrong tool — use a Bloom filter or a real Set.

The commands are minimal:
- `PFADD key element [element ...]` — add one or more elements (returns 1 if the internal representation changed, 0 if not, but this is approximate).
- `PFCOUNT key [key ...]` — return the estimated cardinality. When multiple keys are given, it returns the estimated cardinality of their union.
- `PFMERGE destkey sourcekey [sourcekey ...]` — merge multiple HLLs into one.

HLL fits naturally into distributed Redis because you can maintain per-shard HLLs (one HLL per cluster node for a given metric) and merge them with `PFMERGE` into a single estimate. Each shard's HLL fits in under 12 KB; merging is cheap. This is far more memory-efficient than trying to union Sets across shards.

In a Cluster context: hash your HLL keys with a hash tag if you need to `PFMERGE` server-side, so all the source keys land on the same slot. If you only need cross-shard merges periodically (e.g., nightly rollups), you can do it client-side by reading each HLL and merging in application code.

---

## The workflow (copy this)

### Part 1 — Replicated primary/replica setup

**Step 1: Start two Redis instances on different ports.**

```bash
# Terminal 1 — primary on default port
redis-server --port 6379 --loglevel verbose

# Terminal 2 — replica on port 6380
redis-server --port 6380 --replicaof 127.0.0.1 6379 --loglevel verbose
```

**Step 2: Confirm replication is live.**

```bash
redis-cli -p 6379 INFO replication
# Look for: role:master, connected_slaves:1

redis-cli -p 6380 INFO replication
# Look for: role:slave, master_host:127.0.0.1, master_link_status:up
```

**Step 3: Write to the primary, read from the replica.**

```bash
redis-cli -p 6379 SET greeting "hello from primary"
redis-cli -p 6380 GET greeting
# => "hello from primary"
```

**Step 4: Observe replication lag under artificial write pressure.**

```bash
# Write a burst of keys to the primary
redis-cli -p 6379 DEBUG SLEEP 0   # no-op just to confirm connection
for i in $(seq 1 10000); do
  redis-cli -p 6379 SET "key:$i" "$i" > /dev/null
done

# Check offsets
redis-cli -p 6379 INFO replication | grep master_repl_offset
redis-cli -p 6380 INFO replication | grep slave_repl_offset
# They may briefly differ; re-run until they converge
```

**Step 5: Manual failover — promote the replica.**

```bash
# Simulate primary death (ctrl-C on terminal 1, or:)
redis-cli -p 6379 DEBUG SEGFAULT   # intentionally crashes the primary

# Promote the replica
redis-cli -p 6380 REPLICAOF NO ONE
redis-cli -p 6380 INFO replication
# role:master — replica is now primary

# Write a key to the new primary
redis-cli -p 6380 SET "after_failover" "yes"
```

**Step 6: Check for lost writes.**

```bash
# Bring the old primary back and check whether it has the key written to it
# just before the crash — it likely does NOT if replication hadn't caught up.
redis-server --port 6379
redis-cli -p 6379 GET "key:9999"   # may or may not be present
```

**Step 7: Reattach the old primary as a replica of the new one.**

```bash
redis-cli -p 6379 REPLICAOF 127.0.0.1 6380
redis-cli -p 6379 INFO replication
# role:slave, master_host:127.0.0.1:6380
```

---

### Part 2 — Sentinel failover (conceptual walkthrough)

A full Sentinel lab requires three machines or three ports on a single machine (one for the primary, one for the replica, three for Sentinels). The config is worth reading through even if you run it on a single machine.

**sentinel.conf (minimal, one of three):**

```conf
port 26379
sentinel monitor mymaster 127.0.0.1 6379 2
sentinel down-after-milliseconds mymaster 5000
sentinel failover-timeout mymaster 60000
sentinel parallel-syncs mymaster 1
```

`sentinel monitor mymaster 127.0.0.1 6379 2` says: watch a primary named `mymaster` at 127.0.0.1:6379, and require a quorum of 2 Sentinels to declare it ODOWN.

**Start three Sentinels:**

```bash
redis-sentinel sentinel1.conf
redis-sentinel sentinel2.conf   # port 26380 in conf
redis-sentinel sentinel3.conf   # port 26381 in conf
```

**Check Sentinel state:**

```bash
redis-cli -p 26379 SENTINEL masters
redis-cli -p 26379 SENTINEL slaves mymaster
redis-cli -p 26379 SENTINEL sentinels mymaster
```

**Trigger failover:**

```bash
# Kill the primary
redis-cli -p 6379 DEBUG SEGFAULT

# Watch Sentinel logs — you will see:
# +sdown, +odown, +vote-for-leader, +elected-leader,
# +failover-state-select-slave, +promoted-slave,
# +failover-state-reconf-slaves, +switch-master
```

After ~5 seconds (configured `down-after-milliseconds`), Sentinel promotes the replica and reconfigures itself. The `SENTINEL get-master-addr-by-name mymaster` command will now return the new primary's address.

---

### Part 3 — Hash slot reasoning (no cluster required)

Even without running a full cluster, reason through your keyspace:

**Step 1: Calculate slots for your keys.**

```bash
redis-cli CLUSTER KEYSLOT user:1001
redis-cli CLUSTER KEYSLOT user:1002
redis-cli CLUSTER KEYSLOT session:abc123
```

**Step 2: Identify which multi-key operations you currently use.**

List every place in your application that calls: `MSET`, `MGET`, `SUNION`, `SINTER`, `ZUNIONSTORE`, `RENAME`, Lua scripts touching multiple keys, or MULTI/EXEC blocks with keys that might hash differently.

**Step 3: Apply hash tags to co-locate where needed.**

```bash
# Before: these could hash to different slots
SET user:1001:profile "..."
SET user:1001:settings "..."

# After: guaranteed same slot
SET {user:1001}:profile "..."
SET {user:1001}:settings "..."

redis-cli CLUSTER KEYSLOT "{user:1001}:profile"
redis-cli CLUSTER KEYSLOT "{user:1001}:settings"
# Same number
```

**Step 4: Accept that some cross-entity operations must move to the application.**

```bash
# This WILL fail in a cluster if the keys are in different slots:
SUNIONSTORE result:combined tags:user:1001 tags:user:1002

# Application-side replacement:
# 1. SMEMBERS tags:user:1001  -> set_a
# 2. SMEMBERS tags:user:1002  -> set_b
# 3. union = set_a | set_b in application code
# 4. SADD result:combined ...union members...
```

---

### Part 4 — HyperLogLog for approximate cardinality

```bash
# Track unique visitors to a page
redis-cli PFADD page:home:visitors:2024-01-15 user:1001 user:1002 user:1003
redis-cli PFADD page:home:visitors:2024-01-15 user:1001  # duplicate — no effect
redis-cli PFCOUNT page:home:visitors:2024-01-15
# => 3

# Add more visitors throughout the day
redis-cli PFADD page:home:visitors:2024-01-15 user:1004 user:1005
redis-cli PFCOUNT page:home:visitors:2024-01-15
# => 5 (approximately)

# Merge multiple days for a weekly count
redis-cli PFMERGE page:home:visitors:week-3 \
  page:home:visitors:2024-01-15 \
  page:home:visitors:2024-01-16 \
  page:home:visitors:2024-01-17

redis-cli PFCOUNT page:home:visitors:week-3
# Estimated union cardinality

# Memory comparison: check HLL key size
redis-cli DEBUG OBJECT page:home:visitors:2024-01-15
# serializedlength will be tiny — under 12KB regardless of cardinality
```

---

## Produce the artifact

Fill in the following template for your own system. The goal is a replication/cluster design document that you could hand to another engineer.

```markdown
## Redis Scaling Design — [Your System Name]

### Current state
- Redis version: ___
- Node count: ___  (primary + replicas)
- Dataset size (redis-cli INFO memory -> used_memory_human): ___
- Approximate write ops/sec: ___
- Approximate read ops/sec: ___

### Replication topology
- Primary: [host:port]
- Replicas: [host:port, host:port, ...]
- Replication lag (observed from INFO replication, under load): ___ ms
- min-replicas-to-write: ___ (set to 1 to prevent split-brain writes)
- min-replicas-max-lag: ___ seconds

### Sentinel config
- Sentinel instances: [host:port, host:port, host:port]
- Quorum: ___ (majority of sentinels)
- down-after-milliseconds: ___
- Acceptable failover window: ___ seconds
- Client library used (must be Sentinel-aware): ___

### Cluster readiness audit
Multi-key operations in this codebase that would break in a cluster:
| Command | Keys involved | Fix |
|---------|--------------|-----|
| MGET    | user:* profile:*  | Apply hash tags: {user:ID}:profile |
| SUNIONSTORE | tags:a tags:b | Move union to application layer |
| Lua script | key1, key2 | Ensure both use same hash tag |

### Hash tag strategy
Pattern: {<entity_type>:<entity_id>}:<attribute>
Examples:
  - {order:8821}:items
  - {order:8821}:status
  - {session:xyz}:data

### HyperLogLog usage
Metrics using HLL instead of Sets:
| Metric | Key pattern | Acceptable error? |
|--------|------------|-------------------|
| Daily unique visitors | page:{slug}:uv:{date} | Yes |
| Distinct search terms | search:terms:{date} | Yes |
| Exact user presence check | (do NOT use HLL) | N/A — use Set |

### Failure mode register
| Scenario | Expected behavior | Recovery action |
|----------|------------------|-----------------|
| Primary OOM | Eviction per policy (L05) | Alert + scale up |
| Primary crash | Sentinel promotes replica in ~N sec, writes lost in window | Monitor repl offset before shutdown |
| Network partition | min-replicas-to-write blocks primary writes | Alert on write refusals |
| Replica lag spike | Stale reads from replica | Route time-sensitive reads to primary |
| Cluster node failure (with replica) | Replica auto-promoted by cluster | Alert on failover |
| Cluster node failure (no replica) | Slot range goes dark | Pre-provision replicas for every shard |
```

---

## Pitfalls

### 1. Treating async replication as synchronous

**Mistake:** Writing to the primary and immediately reading from a replica, expecting the read to reflect the write.

```python
# WRONG — replica may not have applied the write yet
redis_primary.set("user:1001:balance", 500)
balance = redis_replica.get("user:1001:balance")  # may return old value
```

**Fix:** Read from the primary when you need read-your-own-writes consistency. Route reads to replicas only for use cases that tolerate stale data. If you need a synchronization fence before reading from a replica, use `WAIT 1 100` (wait for at least 1 replica to acknowledge, with a 100ms timeout) — but understand this is best-effort, not a guarantee.

---

### 2. Configuring Sentinel with an even quorum or fewer than three Sentinels

**Mistake:** Running two Sentinels. If the machine running one Sentinel goes down alongside the primary, you only have one Sentinel left — below quorum. No failover occurs. You're worse off than a manual setup.

**Fix:** Always run an odd number of Sentinels (three is the standard). Set quorum to `(N/2) + 1` rounded down — so 2 for three Sentinels, 3 for five. Never run Sentinels on the same machine as the Redis data nodes they monitor; a dead machine takes both with it.

---

### 3. Multi-key operations across slots in Redis Cluster

**Mistake:** Taking existing code that uses `MGET`, `MSET`, `SUNIONSTORE`, or Lua scripts and pointing it at a cluster without auditing the key access patterns.

```bash
# This will return a CROSSSLOT error in cluster mode:
MGET user:1001:name user:1002:name
```

**Fix:** Audit every multi-key operation before migrating to cluster. Apply hash tags to co-locate keys that must be accessed together. Move operations that inherently span entities (like set unions across different user IDs) to the application layer.

---

### 4. Overusing hash tags and defeating sharding

**Mistake:** Using a single generic hash tag for all keys, such as `{app}:user:1001`, `{app}:order:5`, `{app}:product:7`. Every key hashes to the same slot. You have a cluster but all traffic goes to one node.

**Fix:** Hash tags should be the smallest unit that needs co-location. For user data, `{user:1001}` is appropriate — it puts all of one user's data together. Avoid global tags. Periodically run `redis-cli --cluster check` and inspect slot distribution; highly uneven distribution is a sign of overused tags.

---

### 5. Forgetting that PFADD is approximate — using HLL for membership tests

**Mistake:** Using HLL to answer "has user 1001 visited today?" — i.e., a membership query. HLL cannot answer this. It only answers "how many distinct items have been added?" You cannot enumerate the items it has seen.

**Fix:** For membership queries, use a Set (exact) or a Bloom filter (approximate, membership-only). Use HLL only for cardinality estimates where a small error rate is acceptable and you never need to ask "is X in here?"

---

### 6. Missing the failover window in monitoring and alerting

**Mistake:** Assuming Redis is "always available" behind Sentinel and not alerting on write errors during the failover window.

**Fix:** Application code that writes to Redis must handle connection errors and READONLY errors (a replica that receives a write before Sentinel updates the client's primary address returns READONLY). Implement retries with backoff. Alert on sustained write failure rates. The failover window is measurable — instrument it.

---

### 7. Not pre-provisioning replicas for every cluster shard

**Mistake:** Running a Redis Cluster where some primary shards have no replicas to save on instance costs. When that shard's primary dies, the slot range goes unavailable and the cluster stops serving keys in those slots.

**Fix:** Every primary shard in a production cluster should have at least one replica. Budget for this from the start. The cluster's `cluster-require-full-coverage` directive (default: yes) means if any slot has no responsible node, the whole cluster refuses commands. You can set this to `no` to degrade gracefully, but that is a deliberate availability trade-off with data integrity implications.

---

## Terms used

**Primary (master):** The Redis node that accepts writes and replicates to replicas.

**Replica (slave):** A read-only node that mirrors the primary's dataset via replication. Can serve reads directly.

**Async replication:** The primary confirms a write to the client before replicas acknowledge it. Replicas catch up as fast as the network allows.

**Replication offset:** A monotonically increasing byte count representing how much of the replication stream each node has consumed. Comparing primary and replica offsets reveals lag.

**Replication backlog:** A ring buffer on the primary that stores recent commands. Allows a reconnecting replica to catch up without a full sync, as long as it hasn't fallen too far behind.

**FULLRESYNC:** A full synchronization where the primary sends an RDB snapshot to the replica from scratch. Triggered on initial connection or when the replica has fallen too far behind to use the backlog.

**PSYNC:** Partial synchronization — the replica resumes from its last known offset using the backlog. Much cheaper than FULLRESYNC.

**WAIT:** A command that blocks the client until N replicas have acknowledged all prior writes up to the current offset, or a timeout expires.

**Sentinel:** A separate Redis process that monitors a primary/replica topology and automatically promotes a replica when the primary fails.

**SDOWN (Subjectively Down):** A single Sentinel's opinion that the primary is unreachable.

**ODOWN (Objectively Down):** A quorum of Sentinels agrees the primary is unreachable. Triggers failover.

**Quorum:** The minimum number of Sentinels that must agree before declaring a primary ODOWN and electing a failover leader.

**Failover window:** The time between the primary becoming unreachable and a new primary being ready for writes. Writes are unavailable during this window.

**Split-brain:** A network partition where the old primary continues to accept writes on one side while Sentinels promote a new primary on the other. Writes to the old primary are lost when the partition heals.

**min-replicas-to-write:** A primary configuration directive that stops accepting writes if fewer than N replicas are in sync within the lag threshold. Prevents split-brain data divergence.

**Redis Cluster:** Redis's native horizontal sharding mode. Divides the keyspace into 16,384 hash slots distributed across multiple primary nodes.

**Hash slot:** A number from 0 to 16383. Every key maps to exactly one slot via CRC16(key) mod 16384.

**MOVED:** A cluster error response indicating that the key belongs to a different node. The client should update its slot map and retry against the returned address.

**ASK:** A cluster error response during slot migration indicating the key is temporarily on the target node. The client must send ASKING before retrying.

**Hash tag:** The substring `{...}` in a key name. Only the braced portion is used for slot calculation, allowing related keys to be co-located on the same slot.

**Resharding:** Moving slots (and their keys) from one cluster node to another. Done live using MIGRATE; ASK redirections keep clients functional during migration.

**cluster-require-full-coverage:** A cluster directive. When yes (default), the cluster refuses all commands if any slot has no responsible node. When no, only keys in the unavailable slot range are refused.

**HyperLogLog (HLL):** A probabilistic data structure that estimates set cardinality using a small, fixed amount of memory. Commands: PFADD, PFCOUNT, PFMERGE.

**PFADD:** Adds elements to a HyperLogLog. Returns 1 if the internal approximation changed.

**PFCOUNT:** Returns the estimated cardinality of the HLL (or the union of multiple HLLs).

**PFMERGE:** Merges multiple HLLs into a single destination HLL representing their union.

**Cardinality:** The number of distinct elements in a set.

**Cluster gossip:** The protocol by which cluster nodes exchange health information via PING/PONG messages. Used to detect node failures and trigger replica promotion within the cluster.

---

## Going deeper

This lesson covered the mechanics of scaling Redis outward — async replication, Sentinel-driven failover, and hash-slot sharding. Each of these introduces a new category of failure that the single-node model does not have: replication lag, failover windows, split-brain, and cross-slot atomicity violations.

The natural next question is: **given all of these distributed failure modes, what can you actually guarantee — and when should you not use Redis at all?** L10 (the master rung) synthesizes every prior lesson into honest reasoning about Redis's consistency model, the real guarantees under failover, and how to write a design review that states clearly what Redis is and is not providing. It confronts naive distributed locking, the WAIT-is-not-synchronous problem, and the conditions for choosing — or rejecting — Redis as a component.

**Further reading:**
- Redis official docs: Replication, Sentinel, Cluster — read the "known limitations" sections carefully; they are not marketing copy.
- The Redis Cluster specification (redis.io/docs/reference/cluster-spec) for hash slot internals and the MOVED/ASK protocol state machine.
- The HyperLogLog algorithm paper by Flajolet et al. for the probabilistic foundations — understanding why the error bound is what it is removes the magic.
- Antirez's blog posts on Redis Sentinel design decisions, especially on quorum and split-brain — they explain the tradeoffs more honestly than most documentation.
- Martin Kleppmann's "Designing Data-Intensive Applications," chapters on replication and distributed transactions — Redis's model becomes much clearer when compared to systems with stronger guarantees.
