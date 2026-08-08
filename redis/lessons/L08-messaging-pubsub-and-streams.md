# Messaging: Pub/Sub and Streams
> **Two primitives, wildly different guarantees**: Redis gives you a fire-and-forget broadcast channel and a durable, replayable log — knowing which one to reach for is an architect-level decision.

**Tier:** Advanced  ·  **Lesson handle:** Build a work-queue with a Redis Stream and a consumer group where one worker crashes mid-job — demonstrate the message landing in the pending list and being reclaimed via XCLAIM, then contrast with how the same crash silently loses the message under Pub/Sub.

---

## Intuition

Picture two ways a receptionist can handle incoming calls.

**Pub/Sub** is the PA system. The receptionist picks up the microphone and announces "package at the front desk." Anyone listening in the building hears it. If you stepped out for coffee, you missed it — the announcement doesn't repeat, it isn't recorded, and nobody knows whether anyone heard. The moment the words leave the microphone, they are gone forever.

**Streams** is the message-book on the front desk — the kind that assigns each entry a timestamp and a sequential number. When a package arrives, the receptionist writes it down. Every courier, every delivery department, every audit trail can later read from that book at its own pace. If a department was at lunch, they come back and read where they left off. If a department marks an entry "handled" and then the person who handled it quits, a supervisor can see which entries were picked up but never checked off, and reassign them. The book grows until someone decides to tear out old pages.

Redis Pub/Sub is the PA system. Redis Streams is the message-book. They look superficially similar — both move data from a producer to consumers — but the operational consequences of choosing the wrong one are severe. Under Pub/Sub, a crashed worker means a silently dropped message. Under Streams, a crashed worker means a message sitting in a pending list, waiting to be reclaimed.

---

## What's actually happening

### Pub/Sub: the fire-and-forget channel

Redis Pub/Sub is built on three commands: `PUBLISH`, `SUBSCRIBE`, and `PSUBSCRIBE` (pattern subscribe).

When a client calls `SUBSCRIBE orders`, Redis registers that connection as a listener on the `orders` channel. Internally, Redis maintains a map of channel names to connected client sockets. When another client calls `PUBLISH orders "order:1234"`, Redis looks up every socket subscribed to `orders` and writes the message to each one — synchronously, in a single pass. There is no queue, no buffer, no log. If the write to a socket fails (the subscriber is slow, disconnected, or crashed), Redis does not retry. The message was delivered to the sockets that were open at the instant of the PUBLISH. Everyone else gets nothing.

This has a critical implication: **Pub/Sub is not a message queue**. It is a broadcast primitive. The message exists only in the instant of publication. Redis does not store it anywhere. A subscriber that connects one millisecond after the PUBLISH sees no trace of it.

Pattern subscriptions (`PSUBSCRIBE order.*`) work identically, but Redis matches the channel name against a glob pattern before deciding which clients to notify. The cost is a linear scan of all registered patterns, so wildcard-heavy deployments with thousands of channels can introduce latency.

Pub/Sub connections are stateful and blocking from the client's perspective: once a connection is in subscribe mode, it can only issue `SUBSCRIBE`, `UNSUBSCRIBE`, `PSUBSCRIBE`, `PUNSUBSCRIBE`, and `PING`. Any other command is rejected. Most client libraries give you a dedicated connection or thread for subscriptions as a result.

**When Pub/Sub is appropriate:**
- Live dashboards and leaderboard refreshes where a missed update is immediately superseded by the next one.
- Chat room broadcasts where a user who was offline at the time simply missed the message (and you're okay with that).
- Cache invalidation signals where the worst case of a missed signal is a slightly stale read — not a lost job.
- Internal coordination signals (e.g., "configuration changed, reload your local copy") where every receiver is expected to be alive and the signal is just a hint.

The common thread: the value of the message degrades to zero almost immediately, and delivery to a crashed receiver is meaningless because there is nothing to recover.

### Streams: the append-only log

Redis Streams, introduced after Pub/Sub had been in production for years, were designed to fix everything Pub/Sub deliberately left out.

A Stream is a data structure that lives at a key, like a List or Sorted Set. It is an append-only log of entries. Each entry has:

- An **ID**, formatted as `<millisecond-timestamp>-<sequence>`. For example: `1718308800000-0`. You can also pass `*` and Redis will generate the ID for you. IDs are monotonically increasing, which means the Stream is inherently ordered by arrival time.
- A set of **field-value pairs** — the payload, structured like a Hash.

```
XADD jobs * type image_resize file_id f9a3b2 priority high
# Redis replies: "1718308800000-0"
```

That entry is now durably part of the Stream (subject to persistence settings from L06). It survives restarts. It can be read by any number of consumers. It can be read again. It will sit there until explicitly trimmed.

**XREAD** is the basic read: give me entries from a stream starting after some ID.

```
XREAD COUNT 10 STREAMS jobs 0-0
# returns up to 10 entries starting from the very beginning
```

Pass `$` as the ID to get only new entries arriving after the read — effectively a blocking Pub/Sub replacement, but with the ability to reconnect and resume from a known position.

```
XREAD BLOCK 0 STREAMS jobs $
# blocks until a new entry arrives
```

This is already a major improvement over Pub/Sub: a consumer that crashes and restarts can replay from its last known ID. But it still doesn't handle the case of two workers sharing the load, or of a worker that pulled a message and then died before finishing it.

### Consumer groups: the at-least-once work queue

Consumer groups are the mechanism that turns a Stream into a proper work queue with delivery tracking.

```
XGROUP CREATE jobs workers $ MKSTREAM
```

This says: create a group named `workers` on the `jobs` stream, starting from the latest entry (new jobs only). `MKSTREAM` creates the stream if it doesn't exist yet.

Now workers read via `XREADGROUP` instead of `XREAD`:

```
XREADGROUP GROUP workers alice COUNT 5 STREAMS jobs >
```

The `>` is a special ID meaning "give me entries that no one in this group has been delivered yet." Redis marks each delivered entry as **pending** in the group's Pending Entries List (PEL). The PEL is the key data structure here: it records, per consumer, which entries have been delivered but not yet acknowledged.

When the worker finishes the job:

```
XACK jobs workers 1718308800000-0
```

This removes the entry from the PEL. From the group's perspective, the job is done.

If the worker crashes after receiving the entry but before sending XACK, the entry stays in the PEL forever (or until someone reclaims it). It is not lost. It is not redelivered automatically. It waits.

```mermaid
stateDiagram-v2
    [*] --> Pending: XREADGROUP delivers entry
    Pending --> Acknowledged: XACK
    Pending --> Reclaimed: XCLAIM / XAUTOCLAIM<br/>after idle timeout
    Reclaimed --> Pending: delivered to new consumer
    Reclaimed --> DeadLettered: delivery count exceeds MAX_RETRIES
    Acknowledged --> [*]
    DeadLettered --> [*]
```
*An entry sits in exactly one state at a time — the PEL is what makes "delivered but not yet done" a first-class, queryable state instead of a silent gap.*

**XPENDING** lets you inspect the damage:

```
XPENDING jobs workers - + 10
```

This returns up to 10 pending entries in the group, their IDs, the consumer they were delivered to, how long ago they were delivered (in milliseconds), and how many times they have been delivered. That last number is the **delivery count** — it increments each time the entry is claimed. A delivery count above 1 is your signal that something went wrong on a previous attempt.

**XCLAIM** reclaims a stalled entry:

```
XCLAIM jobs workers bob 60000 1718308800000-0
```

"Transfer ownership of entry `1718308800000-0` to consumer `bob`, but only if it has been pending for at least 60,000 milliseconds (60 seconds)." The 60-second minimum idle time prevents two workers from claiming the same entry simultaneously due to a race: if `alice` is merely slow, not dead, you don't want `bob` to steal her work mid-execution.

There is also `XAUTOCLAIM` (added later), which does the XPENDING + XCLAIM loop in a single command — scan the PEL for entries idle longer than N milliseconds and hand them to a new consumer. Useful for a supervisor goroutine that sweeps for stale work periodically.

```
XAUTOCLAIM jobs workers bob 60000 0-0 COUNT 10
```

### Capped streams and trimming

Streams grow forever unless you cap them. Two mechanisms:

**MAXLEN on XADD:**
```
XADD jobs MAXLEN ~ 100000 * type image_resize file_id f9a3b2
```

The `~` means "approximately 100,000 entries" — Redis trims lazily in whole radix-tree nodes rather than precisely, which is much cheaper and usually fine. Use `=` for exact trimming (more expensive).

**XTRIM explicitly:**
```
XTRIM jobs MAXLEN ~ 100000
```

You can also trim by minimum ID (i.e., keep everything after a certain timestamp):
```
XTRIM jobs MINID ~ 1718222400000
```

A common pattern is to trim based on a minimum ID derived from "the oldest message I know any consumer group has processed," ensuring you don't trim entries that are still in someone's PEL.

### The delivery count and the poison-pill problem

Every time an entry is claimed (by XCLAIM or XAUTOCLAIM), its delivery count increments. A well-behaved consumer checks this on receipt:

```python
for entry_id, fields in entries:
    delivery_count = get_delivery_count(group, entry_id)
    if delivery_count > MAX_RETRIES:
        move_to_dead_letter_stream(fields)
        client.xack("jobs", "workers", entry_id)
    else:
        process(fields)
        client.xack("jobs", "workers", entry_id)
```

Without this guard, a message that consistently crashes workers — a malformed payload, a dependency that is permanently down — will be reclaimed and redelivered forever, killing one worker after another. Redis does not do this check for you. You must build it.

---

## The workflow (copy this)

This walkthrough demonstrates the full crash-and-reclaim cycle. Use `redis-cli` in two terminal windows plus a third for the "supervisor" that detects the stall.

**Step 1 — Create the stream and consumer group**

```
127.0.0.1:6379> XGROUP CREATE jobs workers $ MKSTREAM
OK
```

**Step 2 — Publish a job**

```
127.0.0.1:6379> XADD jobs * type resize file_id abc123 priority normal
"1718308800000-0"
```

Note the ID Redis assigned.

**Step 3 — Worker alice claims the job**

In a second terminal (representing alice's process):

```
127.0.0.1:6379> XREADGROUP GROUP workers alice COUNT 1 STREAMS jobs >
1) 1) "jobs"
   2) 1) 1) "1718308800000-0"
         2) 1) "type"
            2) "resize"
            3) "file_id"
            4) "abc123"
            5) "priority"
            6) "normal"
```

Alice has the job. Now simulate alice crashing: close that terminal without sending XACK.

**Step 4 — Inspect the pending list**

Back in your first terminal, after some time has passed (or immediately):

```
127.0.0.1:6379> XPENDING jobs workers - + 10
1) 1) "1718308800000-0"
   2) "alice"
   3) (integer) 45231        <- milliseconds since delivery
   4) (integer) 1            <- delivery count
```

The message is pending. Alice has had it for 45 seconds and counting. Nobody else in the group has been told about it.

**Step 5 — Bob reclaims it (supervisor or another worker)**

```
127.0.0.1:6379> XCLAIM jobs workers bob 30000 1718308800000-0
1) 1) "1718308800000-0"
   2) 1) "type"
      2) "resize"
      3) "file_id"
      4) "abc123"
      5) "priority"
      6) "normal"
```

The 30000 means: only claim this if it has been idle at least 30 seconds. XCLAIM returns the entry so bob can act on it immediately.

**Step 6 — Bob processes it and acknowledges**

```
127.0.0.1:6379> XACK jobs workers 1718308800000-0
(integer) 1
```

The PEL entry is gone. From the group's perspective, the job is complete.

**Step 7 — Confirm the PEL is clean**

```
127.0.0.1:6379> XPENDING jobs workers - + 10
(empty array)
```

Now contrast with Pub/Sub:

**Step 8 — Pub/Sub demonstration of message loss**

Terminal A subscribes:
```
127.0.0.1:6379> SUBSCRIBE jobs_pubsub
```

Terminal B publishes:
```
127.0.0.1:6379> PUBLISH jobs_pubsub "resize:abc123"
(integer) 1    <- one subscriber received it
```

Now kill terminal A. Publish again:
```
127.0.0.1:6379> PUBLISH jobs_pubsub "resize:def456"
(integer) 0    <- zero subscribers, message gone
```

No trace. No pending list. No reclaim. Gone.

---

## Produce the artifact

Below is a minimal Python sketch of a consumer with crash recovery. Fill in the `process_job` function with your actual work:

```python
import redis
import time

STREAM = "jobs"
GROUP = "workers"
CONSUMER = "worker-1"          # unique per process/pod
BLOCK_MS = 5000                # block up to 5s waiting for new messages
CLAIM_IDLE_MS = 60_000         # reclaim after 60s idle
MAX_RETRIES = 3

r = redis.Redis(decode_responses=True)

# Ensure group exists; ignore error if already created
try:
    r.xgroup_create(STREAM, GROUP, id="$", mkstream=True)
except redis.exceptions.ResponseError:
    pass


def process_job(entry_id, fields):
    """Replace with real work. Raise on failure."""
    print(f"Processing {entry_id}: {fields}")
    time.sleep(1)  # simulate work


def reclaim_stalled():
    """Sweep the PEL for entries idle longer than CLAIM_IDLE_MS."""
    results = r.xautoclaim(
        STREAM, GROUP, CONSUMER,
        min_idle_time=CLAIM_IDLE_MS,
        start_id="0-0",
        count=10,
    )
    # xautoclaim returns (next_start_id, entries, deleted_ids)
    _, entries, _ = results
    for entry_id, fields in entries:
        handle_entry(entry_id, fields)


def handle_entry(entry_id, fields):
    # Check delivery count via XPENDING for this specific ID
    pending = r.xpending_range(STREAM, GROUP, entry_id, entry_id, count=1)
    delivery_count = pending[0]["times_delivered"] if pending else 1

    if delivery_count > MAX_RETRIES:
        print(f"DEAD LETTER: {entry_id} failed {delivery_count} times")
        r.xadd("jobs_dead_letter", fields | {"original_id": entry_id})
        r.xack(STREAM, GROUP, entry_id)
        return

    try:
        process_job(entry_id, fields)
        r.xack(STREAM, GROUP, entry_id)
    except Exception as e:
        print(f"Failed {entry_id}: {e}. Will be reclaimed later.")
        # Do NOT ack — leave in PEL for reclaim


def main():
    while True:
        # First sweep for stalled entries from crashed peers
        reclaim_stalled()

        # Then read new work assigned to this consumer
        response = r.xreadgroup(
            groupname=GROUP,
            consumername=CONSUMER,
            streams={STREAM: ">"},
            count=5,
            block=BLOCK_MS,
        )
        if not response:
            continue

        for _stream, entries in response:
            for entry_id, fields in entries:
                handle_entry(entry_id, fields)


if __name__ == "__main__":
    main()
```

Key points in this sketch:
- The consumer calls `reclaim_stalled()` at the top of every loop iteration. In a real deployment you might do this less frequently (every N seconds) to avoid thundering-herd reclaims when a group restarts.
- `handle_entry` reads the delivery count and routes to a dead-letter stream after too many retries.
- A crash anywhere inside `process_job` leaves the PEL entry intact. The next call to `xautoclaim` will pick it up.

---

## Pitfalls

**Pitfall 1 — Using Pub/Sub for work queues**

The most common mistake: starting with Pub/Sub because the API is simpler, discovering that messages vanish whenever a worker restarts or lags, and then scrambling to add compensating logic. Pub/Sub has no solution for this. Rewrite to Streams.

Fix: If the message must be processed exactly (or at least) once, and the consumer might crash, use Streams with a consumer group. Pub/Sub is for notifications where loss is tolerable.

**Pitfall 2 — Never calling XACK**

If your consumers never acknowledge entries, the PEL grows without bound. Eventually XPENDING returns huge ranges, XCLAIM sweeps are slow, and the Stream cannot be safely trimmed (because acknowledged position tracks group lag, not stream length).

Fix: Always XACK after successful processing. On failure, let the entry stay in the PEL — but also build a reclaim loop with a dead-letter outlet so PEL length stays bounded.

**Pitfall 3 — Trimming the stream while entries are still pending**

If you aggressively trim old entries from the stream, and those entries are still in the PEL (because a consumer crashed before ACKing), the entries become zombie PEL references — they point to IDs that no longer exist in the stream. XCLAIM on a non-existent ID is a no-op. The work is lost.

Fix: Before trimming, either confirm that all consumer groups have acknowledged past the trim point, or use MINID trimming tied to the minimum acknowledged offset across all groups. Many teams keep a trim offset variable and update it only after querying XPENDING to confirm the PEL is empty up to that point.

**Pitfall 4 — Setting CLAIM_IDLE_MS too low**

If your idle threshold is 5 seconds but processing a job legitimately takes 10 seconds, a healthy worker's in-progress jobs get stolen by a supervisor. The worker finishes and tries to XACK an entry it no longer owns — which is a no-op. The stolen job then gets processed again by the claimant, producing duplicate side effects.

Fix: Set CLAIM_IDLE_MS to at least 2–3x your P99 processing time. Consider heartbeating long-running jobs by touching a key with a TTL so the supervisor knows the worker is alive.

**Pitfall 5 — One consumer group name shared across unrelated services**

Consumer groups are namespaced within a stream, but group membership has no access control. If two separate services accidentally use the same group name on the same stream, they compete for entries — each service sees only a fraction of the messages, with no error.

Fix: Use explicit, service-scoped group names. `GROUP CREATE jobs payments-service $` and `GROUP CREATE jobs email-service $` are independent. Each gets its own full copy of every future entry.

**Pitfall 6 — Blocking XREAD without a timeout in production**

`XREAD BLOCK 0 STREAMS jobs $` blocks forever. If the Redis connection silently drops (TCP keepalive miss, load balancer timeout), your consumer hangs indefinitely without receiving new messages or errors, depending on client library behavior.

Fix: Use a finite block time (e.g., `BLOCK 5000`) and loop. Check the return value for `nil` (timeout, no messages) versus an actual response. This also gives you a heartbeat window to run housekeeping like `reclaim_stalled()`.

**Pitfall 7 — Treating Redis Streams as a replacement for Kafka**

Redis Streams are excellent for moderate-throughput, single-datacenter work queues where you want persistence without running another service. They are not a replacement for Kafka or Pulsar when you need: cross-datacenter replication, very high throughput with back-pressure guarantees, long-term message retention measured in days or weeks, exactly-once semantics with transactional producers, or rich consumer-group semantics across hundreds of consumers.

Fix: Audit your requirements honestly before committing. Redis Streams are genuinely enough for a very large class of problems. When they are not, acknowledge it early — retrofitting Kafka later is expensive.

---

## Terms used

**Pub/Sub**
A publish-subscribe messaging pattern where a publisher sends messages to a named channel and all currently connected subscribers receive them. Redis Pub/Sub has no persistence, no delivery guarantee, and no concept of a queue.

**PUBLISH / SUBSCRIBE / PSUBSCRIBE**
The three Pub/Sub commands. PUBLISH sends to a channel; SUBSCRIBE registers interest in a named channel; PSUBSCRIBE registers interest in channels matching a glob pattern.

**Stream**
A Redis data structure that is an append-only log of entries, each identified by a monotonically increasing ID and carrying a set of field-value pairs. Streams persist across restarts (subject to persistence configuration) and support range queries, consumer groups, and trimming.

**Entry ID**
A Stream entry identifier in the form `<timestamp-ms>-<sequence>`. IDs are always increasing. Passing `*` to XADD lets Redis generate the ID.

**XADD**
The command to append an entry to a Stream.

**XREAD**
Read entries from one or more Streams, starting from a given ID. Can block waiting for new entries.

**Consumer group**
A named group of consumers sharing read progress on a Stream. Each entry delivered to a group is delivered to exactly one consumer in the group at a time, enabling parallel processing without duplication.

**XGROUP CREATE**
Creates a consumer group on a Stream, establishing a starting position.

**XREADGROUP**
Like XREAD, but routes entries to a specific consumer within a group and records them as pending until acknowledged.

**Pending Entries List (PEL)**
The per-group, per-consumer record of entries that have been delivered but not yet acknowledged. This is the data structure that makes at-least-once delivery possible — a crashed consumer's entries remain in the PEL until reclaimed.

**XACK**
Acknowledges that a consumer has successfully processed an entry, removing it from the PEL.

**XPENDING**
Inspects the PEL for a consumer group, showing pending entry IDs, owning consumer, idle time, and delivery count.

**Delivery count**
The number of times an entry has been delivered (initially 1, increments on each XCLAIM). A delivery count above your retry threshold is the signal to dead-letter the entry.

**XCLAIM**
Transfers ownership of a pending entry from one consumer to another, subject to a minimum idle time. Used to reclaim work from crashed consumers.

**XAUTOCLAIM**
Sweeps the PEL in a single command, claiming all entries idle longer than a threshold and returning them for processing. A convenience wrapper around the XPENDING + XCLAIM pattern.

**MAXLEN / MINID**
Trim parameters for Streams. MAXLEN caps the number of entries; MINID removes entries older than a given ID. The `~` modifier enables approximate trimming for better performance.

**Dead-letter stream**
A secondary Stream used to hold entries that have exceeded their retry limit, allowing operators to inspect or replay them manually without blocking the main queue.

**At-least-once delivery**
A delivery guarantee where a message will be delivered one or more times — never zero. The "or more" happens when a consumer crashes after receiving but before acknowledging. Idempotent consumers handle this correctly.

---

## Going deeper

**Idempotency in consumers.** At-least-once delivery means your `process_job` function must be safe to call twice with the same payload. Common techniques: check a "processed" flag in a database keyed on the entry ID before doing work; use upsert semantics on the downstream write; or store processed IDs in a Redis Set with a TTL covering your maximum retry window.

**XINFO for operational visibility.** `XINFO GROUPS jobs` shows the lag (entries in the stream not yet delivered to the group) and the last-acknowledged entry per group. `XINFO CONSUMERS jobs workers` shows each consumer's pending count and idle time. Both are essential for dashboards and alerting.

**Comparing Redis Streams to Kafka at a system level.** Kafka's log-based architecture offers multi-datacenter replication via MirrorMaker, configurable retention in days or terabytes, and exactly-once semantics via transactional producers. Redis Streams offer lower operational overhead (no ZooKeeper, no broker fleet), sub-millisecond append latency on a single node, and native integration with the rest of your Redis data. The decision is largely: do you need the Kafka guarantees badly enough to justify the Kafka operational surface?

**Rung 9 preview.** Everything in this lesson assumed a single Redis node. The next rung asks: what happens to your consumer group when that node goes down? Replication, Sentinel, and Cluster each change the failure semantics in ways that ripple back into the messaging guarantees you just built. Specifically, asynchronous replication means a replica that becomes primary after a failover may be missing the last few milliseconds of Stream entries — the ones that were in the PEL on the crashed primary. At-least-once becomes maybe-zero in that window. Rung 9 makes this concrete.
