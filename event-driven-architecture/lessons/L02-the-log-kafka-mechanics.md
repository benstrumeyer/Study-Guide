# The Log: Kafka Mechanics
> A topic is a book that only grows: partitions are chapters, offsets are page numbers, and each consumer group keeps its own bookmark.

**Tier:** 2/10 - The Log | **Lesson handle:** `the-log-kafka-mechanics`

## Intuition

Rung 1 gave you the vocabulary: events are facts, commands are orders. This rung asks a more mechanical question — when you "publish an event," where does it actually go, and what does "reading" it mean?

The everyday mental model for messaging is a queue: you put something in, a worker takes it out, and it's gone. That model is wrong for Kafka, and the wrongness matters. A Kafka topic is not a queue. It's a log — an append-only sequence of records that sits on disk and does not get shorter when you read it. Reading a log is like reading a book: you can start on page one, you can start on page 400, you can read it twice, and none of that changes what's printed on the pages. Every pattern in the rest of this guide — replay, idempotent consumers, event sourcing, ordering — is a consequence of that one design choice. If you don't have the log model solid, the later rungs will feel like arbitrary rules instead of things that follow logically.

## What's actually happening

**A topic is a named log, split into partitions.** When you create a topic, you don't get one file — you get N independent, ordered, append-only logs called partitions. Each partition is its own log, on its own set of disks, potentially on a different broker (Kafka server) than its siblings. The topic is just the name that groups those partitions together.

**A partition is append-only and immutable.** Producers write records to the *end* of a partition. Once written, a record's position never changes. There's no update-in-place, no delete-a-specific-record. This is the same trick a write-ahead log (WAL) or a git commit history uses: append-only structures are cheap to write sequentially, cheap to replicate, and trivial to reason about, because history never rewrites itself.

**An offset is a record's position within its partition.** It's just an integer — 0, 1, 2, 3... — assigned in write order, unique *within that partition* (not unique across the whole topic; partition 0's offset 42 and partition 1's offset 42 are unrelated records). The offset is how you address "give me the record at this exact position," the same way a page number addresses a spot in a book.

**Ordering is guaranteed within a partition, not across partitions.** Kafka appends records to a partition strictly in arrival order, and any consumer reading that partition sees them in that same order. But two different partitions have no relationship to each other's ordering — they're independent logs being written and read independently. (This becomes the whole subject of Rung 6; for now, just absorb that "ordering" is a per-partition promise, never a topic-wide one.)

**Producers choose a partition per record, usually via a key.** If a record has a key (e.g. `customer_id`), Kafka hashes the key to deterministically pick a partition — so every record with that key lands in the same partition, in write order, forever. That's the mechanism, not yet the design question of *which* key to choose (Rung 6 territory). Keyless records get spread round-robin for load balance, with no ordering promise between them at all.

**Reading does not delete.** This is the single biggest departure from a queue. A traditional message queue (think classic RabbitMQ semantics) treats "delivered and acked" as "gone" — the message is removed once a consumer has it. A Kafka partition doesn't care who has read what. The data sits there regardless of how many consumers have looked at it, until retention policy removes it (see below). Multiple independent consumer groups can each read the same topic from the beginning, in parallel, and none of them affects what any other group sees.

**Consumers track their own position — the broker doesn't push, consumers pull.** Because reading doesn't mutate the log, *something* has to track "how far has this consumer gotten." That's the consumer's job, not the broker's: a consumer holds a **current position** in memory (the next offset it will fetch) and periodically **commits** that offset back to Kafka as a durable checkpoint. The committed offset and the current position are different things — current position is "where I am reading from *right now*, in this process's memory"; committed offset is "the last position I told Kafka I've durably finished processing." If a consumer crashes after advancing its in-memory position but before committing, it will reprocess those in-between records on restart. That gap is the origin of at-least-once delivery, which Rung 3 builds on directly.

**Consumer groups share the read load, one partition per consumer at a time.** A consumer group is a named set of consumer instances that divide up a topic's partitions among themselves — each partition is assigned to exactly one consumer *within* the group at a time, so the group as a whole processes every partition, but any single partition is never read concurrently by two members of the same group. Different groups are fully independent of each other; the "same partition, same order" guarantee applies per group, not globally. This is also why you can't usefully have more active consumers in a group than partitions in the topic — the extras sit idle, because there's nothing left to assign them.

**Rebalancing reassigns partitions when group membership changes.** When a consumer joins or leaves a group (crash, deploy, scale-up), Kafka triggers a rebalance: partitions get redistributed among the remaining/new members. During a rebalance, consumption pauses briefly while ownership is resolved. The practical implication: a consumer must expect to lose and gain partitions over its lifetime, and must not assume it "owns" a partition permanently — its committed offsets are what let a *different* consumer instance pick up a reassigned partition without reprocessing from scratch (mostly — see Rung 3 for why "mostly" is doing real work in that sentence).

**Retention decides when old records actually disappear.** A log that only grows would eventually fill every disk on earth, so Kafka gives you two retention strategies, and topics can only use one:
- **Time/size-based retention** — delete whole segments of the log older than N days (or once the partition exceeds N bytes), regardless of content. This is the default and the right choice for event streams where old facts stop being useful ("orders placed more than 7 days ago").
- **Log compaction** — instead of deleting by age, Kafka keeps only the *most recent* record for each key, discarding older records with that same key. This turns the log into something closer to a durable key-value store: you can replay it from the start and end up with current state, not full history. Compaction is what makes a topic usable as a changelog for a table (this becomes relevant for CDC in Rung 5).

**A tombstone is how compaction expresses deletion.** Since compaction keeps "latest per key," how do you delete a key entirely? You publish a record with that key and a `null` value. Compaction treats a null-value record as a signal to eventually remove *all* records for that key, including the tombstone itself, after a grace period. It's the log's equivalent of a delete statement, but it still has to be logged as a fact first — you can't silently rewrite history, you can only publish a new fact that says "this key is gone now."

> **Common misconception:** "Kafka is a message queue, just a faster one." It is not. A queue's job is to hand a message to exactly one worker and discard it. A Kafka partition's job is to preserve an ordered history that any number of independent readers can traverse at their own pace, replay, or ignore. The queue-style "one consumer, one delivery, then gone" behavior you might want is something you *build* on top of the log using consumer groups and offset commits — it isn't what the log does by default.

## The workflow (copy this)

When you're handed a new event stream to design or reason about, work through these questions in order — each one only makes sense once the prior one is answered:

1. **What's the topic, and what fact does one record represent?** (e.g. topic `order-events`, one record = "this order transitioned to this status.")
2. **Does this data need a key, and if so, what is it?** If you need same-entity records to stay in relative order, they need the same key (Rung 6 goes deep on choosing it well; for now, the rule of thumb is "the entity whose history must stay ordered").
3. **How many partitions?** More partitions = more parallelism (more consumers can work concurrently), but also weaker cross-record ordering and more per-partition overhead. Start with a number that gives you real headroom for consumer parallelism without going absurd (tens, not thousands, for most workloads).
4. **Retention or compaction?** Ask: "do I need the full history, or just the latest state per key?" History → time/size retention. Latest-value-as-changelog → compaction.
5. **One consumer group or several?** Each independent *use* of the stream (e.g. "billing reacts to this" vs "analytics ingests this") should be its own consumer group, because groups don't affect each other's read position at all.
6. **What does the consumer do on restart?** Decide explicitly whether it resumes from its last committed offset (normal case), or needs to seek to a specific point (start of retention window, a specific timestamp, or the very beginning) — this is a real API decision (`earliest`/`latest`/explicit seek), not an afterthought.

```mermaid
flowchart TD
    A[Producer writes record] --> B{Has a key?}
    B -->|Yes| C["hash(key) selects partition\nsame key -> same partition, ordered"]
    B -->|No| D[Round-robin across partitions\nno cross-record ordering]
    C --> E[Append to partition log\nassigned next offset]
    D --> E
    E --> F[Consumer group A reads\nfrom its committed offset]
    E --> G[Consumer group B reads\nfrom its own committed offset]
    F --> H[Commit new offset after processing]
    G --> I[Commit new offset after processing]
```
**Two independent consumer groups read the same immutable log at their own pace — reading never removes anything.**

## Produce the artifact

Write a one-page design note (plain text or markdown, no code needed) for a topic called `shipment-events`, covering:

1. One sentence defining the fact one record represents.
2. Your partition key choice and a one-line justification (what stays ordered, and why that ordering matters to a real consumer).
3. Partition count with a one-line justification tied to expected consumer parallelism.
4. Retention choice (time/size vs compaction) with a one-line justification.
5. A short table listing every consumer group you'd expect (e.g. `warehouse-service`, `customer-notifications`, `analytics-pipeline`), and for each: does it need history or just latest state, and does it resume from committed offset or need a special seek behavior on first run.

This artifact is deliberately small — the goal is to prove you can walk the six-question workflow above on a fresh scenario, not to produce Kafka configuration.

## Pitfalls

- **Treating offset commit as "processing complete."** Committing an offset only tells Kafka "don't redeliver this to me by default." If your commit happens before your business logic finishes (or in a different transaction than your business write), a crash between the two leaves you either skipping work or double-processing it. This is exactly the seam Rung 3 and Rung 4 exist to close — don't try to solve it yet, just notice the seam now.
- **Assuming more partitions is free.** Partitions aren't just a "more parallelism" knob; each one is overhead (open file handles, replication traffic, memory on the broker) and each one weakens ordering guarantees relative to fewer partitions. Picking partition count is a real tradeoff, not a maximize-it decision.
- **Choosing a key that creates a hot partition.** If 80% of your traffic shares one key value (e.g. keying warehouse events by `warehouse_id` when one warehouse does most of the volume), that one partition becomes a bottleneck no amount of adding consumers can fix, because only one consumer per group can ever read one partition at a time.
- **Expecting compaction to delete history immediately.** Compaction runs periodically on closed log segments, not synchronously on write — "latest value only" is eventually true, not instantly true. A consumer reading mid-compaction can still see old values for a key.
- **Confusing "committed offset" with "current position" when reasoning about failure.** They diverge exactly at the moment that matters — a crash. Always ask "what's committed" when asking "what will be redelivered," not "what has this process seen."

## Terms used

- **Topic** — a named stream, implemented as a set of partitions.
- **Partition** — one append-only, ordered log within a topic; the unit of ordering and parallelism.
- **Offset** — a record's integer position within its partition.
- **Producer / Consumer** — the process writing records / the process reading them.
- **Consumer group** — a named set of consumers that divide a topic's partitions among themselves; each partition is owned by one member of the group at a time.
- **Committed offset** — the durably-recorded "I've finished through here" checkpoint for a consumer group on a partition.
- **Current position** — the in-memory next-offset-to-fetch tracked by a running consumer; not yet durable.
- **Rebalancing** — reassignment of partition ownership within a consumer group when membership changes.
- **Retention** — deletion of records after a time/size threshold, regardless of key.
- **Log compaction** — retention strategy that keeps only the latest record per key instead of deleting by age.
- **Tombstone** — a null-value record for a key, signaling compaction to eventually remove that key's history.
- **Broker** — a single Kafka server; a cluster is many brokers, each hosting some partitions.

## Going deeper

Kleppmann, *Designing Data-Intensive Applications*, ch. 11 ("Stream Processing") frames the log as a generalization of the write-ahead logs used inside databases for replication — the same append-only-log idea that keeps a database replica in sync is what keeps Kafka consumers in sync with a topic. That framing is worth sitting with: it's why "the log is the source of truth, and a database table is just one materialized view of it" (Rung 9's territory) isn't a metaphor, it's closer to literally what CDC tools do (Rung 5).

If you want to go past this lesson's scope: the actual replication mechanics (leader/follower partitions, ISR — in-sync replica sets, and how a cluster tolerates broker failure) live in the message-queues guide referenced at the top of this ladder, not here — this rung deliberately stays at "what a single logical partition does," not "how Kafka keeps that partition durable across machines."

## Check yourself

1. Why is it wrong to say "Kafka deletes a message once it's been consumed"? What actually determines when a record disappears?
2. Two consumers are in the same consumer group, reading a 4-partition topic. A third consumer joins the group. What happens, and what is that event called?
3. You publish records for `customer_id=42` on Monday and Tuesday. Are you guaranteed they're read in that order? What has to be true about your producer's key choice for that guarantee to hold?
4. What's the difference between a consumer's "current position" and its "committed offset," and why does that gap matter after a crash?
5. You need a topic that always reflects each customer's *current* shipping address, replayable from scratch to rebuild that mapping. Retention or compaction — and why?

<details>
<summary>Answers</summary>

1. It's wrong because reading a partition never removes anything — records disappear only via retention (age/size cutoff) or compaction (superseded by a newer record with the same key). Any number of consumer groups can read the same records independently; consumption has no effect on the log's contents.
2. A rebalance is triggered: the group's partitions get redistributed among all three consumers (each still owning at most, and now likely fewer, partitions than before), and consumption on affected partitions pauses briefly while the new assignment is settled.
3. Yes, but only if both records share the same key (`customer_id=42`) — same key always hashes to the same partition, and within one partition, write order is preserved and delivered in that order. If they were keyless (round-robin partitioning), no ordering guarantee would exist between them.
4. Current position is the in-memory "next offset I'll fetch," updated as the consumer processes records but never persisted until committed. Committed offset is the last position durably checkpointed back to Kafka. On crash, anything advanced in current position but not yet committed gets redelivered on restart — that gap is the mechanical reason at-least-once delivery exists.
5. Compaction — you want "latest value per key" (per customer_id), not full history, and you want it replayable to rebuild the mapping from scratch, which is exactly compaction's use case (a changelog you can replay into current state).

</details>

## TL;DR

A Kafka topic is a set of append-only, ordered logs called partitions, not a queue — reading never deletes. Offsets number a record's position within its partition; producers pick a partition (usually via key-hashing, which is also your ordering lever); consumers pull and track their own progress, distinguishing an in-memory current position from a durably committed offset. Consumer groups split partition ownership among their members and rebalance when membership changes. Old data leaves only through retention (age/size) or compaction (latest-per-key, with tombstones marking deletion) — never through being read.
