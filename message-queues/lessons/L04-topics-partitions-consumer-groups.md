# Topics, Partitions, and Consumer Groups

> **One ordered stream can only go as fast as one reader**: partitions split a topic into parallel sub-streams, consumer groups assign exactly one reader per sub-stream, and ordering holds only within each lane — never across them.

**Tier:** Novice  ·  **Lesson handle:** A sketch of a 4-partition topic with consumer groups of 3, 4, and 6 consumers — labeling who owns what partition, which consumers sit idle, plus a partition-key choice and a hot-key mitigation note.

---

## Intuition

Picture the checkout area at a large grocery store on a busy Saturday afternoon. The store has one universal loyalty program — every transaction eventually goes into the same nightly summary — but there is no single checkout lane. There are eight lanes, each with its own conveyor belt and cashier.

Here is the rule the manager invented to keep customers happy: whenever a shopper arrives, a router above the entrance looks at their loyalty card number, hashes it, and sends them to a specific lane based on that hash. So customer #4471 always lands in lane 3, and customer #8820 always lands in lane 7. Because the same customer always goes to the same lane, the cashier in lane 3 sees all of customer #4471's transactions in arrival order — the bread comes before the butter, the beer comes before the chips, the returns are processed after the original purchases. The lane provides ordering for that customer's history.

Now imagine the store is swamped. You hire three extra cashiers. You cannot squeeze them into existing lanes — the lanes are already staffed one-to-one. A cashier assigned to a lane that already has a cashier would just get in the way; they would have to fight for the same items on the same conveyor belt. So those extra cashiers stand idle near the break room, ready but unable to contribute until a new lane is opened.

Meanwhile, lane 3 is chaos. Customer #4471 turns out to be a restaurant owner who shops for forty people at once. Every other lane is quick; lane 3 is backed up. No amount of hiring helps lane 3 specifically, because by the routing rule, only one cashier can ever work that lane. The routing guarantee that preserves ordering is the same thing that can cause congestion.

This is the entire mental model for topics, partitions, and consumer groups. A **topic** is the store. A **partition** is a lane — a fully independent, ordered sub-stream. The **partition key** is the loyalty card number that determines the lane. A **consumer group** is a shift of cashiers, where each cashier is assigned at most one lane. Parallelism scales with the number of lanes you build, not the number of cashiers you hire. And a bad key choice — one that routes an outsized share of traffic to a single lane — is the grocery equivalent of a restaurant owner showing up every ten minutes.

---

## What's actually happening

### The topic as a named container

A **topic** is a logical name for a stream of related messages. Think of it as the address you publish to and subscribe from: `order-placed`, `payment-processed`, `inventory-updated`. The topic itself is not where the bytes live. It is a namespace that wraps a set of partitions. When you publish to a topic, you are actually writing to one specific partition inside it. When you consume from a topic, you are reading from one or more of those partitions.

Before partitions existed, a log was just a single ordered file. A single reader could process it, but throughput was bounded by the throughput of that one reader. If messages arrived faster than the reader could handle them, the lag grew without limit. The only lever you had was to make the reader faster — vertical scaling, which has a ceiling.

Partitions are the answer to that ceiling.

### Partitions: independent ordered sub-streams

Each partition is an **ordered, append-only log**. Messages within a single partition are assigned monotonically increasing sequence numbers called **offsets**. Offset 0 is the first message ever written to that partition, offset 1 the second, and so on forever (subject to retention). A consumer reading partition 2 sees messages in exactly the order they were written to partition 2.

The critical word is "within." The broker does not coordinate ordering across partitions. Partition 0 has its own offset sequence starting at 0. Partition 1 has its own offset sequence starting at 0. Partition 2 has its own. If you write message A to partition 0 at time T and message B to partition 1 at time T+1ms, there is no mechanism that tells a reader "A was written before B." A consumer reading both partitions will interleave them in the order they happen to pull from each, which may not be chronological. This is not a bug in the system. It is an intentional design tradeoff: the system sacrifices cross-partition ordering to gain parallelism.

**The rule that trips everyone:** ordering is guaranteed within a partition, never across partitions. If your application correctness depends on seeing all messages for a given entity in order, every message for that entity must land in the same partition. That is exactly what the partition key controls.

### The partition key and the hash

When a producer publishes a message, it can attach a **partition key** — a string, usually derived from the entity the message concerns. The broker (or a client-side partitioner) takes that key, hashes it, and performs a modulo operation against the number of partitions. The result is the partition index.

```
partition_index = hash(key) % partition_count
```

Same key always produces the same hash. Same hash always produces the same index (as long as partition count does not change). Therefore: same key always routes to the same partition. This is what preserves per-entity ordering.

```javascript
await producer.send({
  topic: 'order-events',
  messages: [
    { key: orderId, value: JSON.stringify(event) }, // same orderId -> same partition
  ],
});
```
*Same key, same partition, every time — this is what preserves per-order ordering.*

Choosing the right key means asking: **whose order matters?** If you are building an order management system and you need all events for a given order — placed, payment-attempted, payment-confirmed, fulfillment-started, shipped — to arrive in sequence so your consumer can process them as a coherent state machine, then the key should be `order_id`. Every event for order 99124 lands in the same partition, in sequence. Events for order 99125 land in their own partition assignment, and the two orders proceed in parallel without interfering.

If you instead keyed on something irrelevant, like the current timestamp, you would scatter each order's events across random partitions. The consumer might see "shipped" before "placed" for the same order. Your state machine would break.

Common key choices by domain:
- E-commerce: `order_id` for order lifecycle events; `user_id` for user-level activity tracking.
- Financial systems: `account_id` for transaction history; `trade_id` for trade lifecycle.
- IoT / telemetry: `device_id` for per-device streams.
- Audit logs: `resource_id` to keep all changes to a resource together.

The key should be the natural identifier of the entity whose causal ordering your application depends on. If no ordering matters at all — if messages are truly independent — you can omit the key and let the broker round-robin across partitions for even distribution.

### Cardinality and the hot partition problem

**Cardinality** is the number of distinct values your key can take. An `order_id` that is a UUID has effectively infinite cardinality — billions of distinct values. A good hash distributes them roughly evenly across partitions. With four partitions and a high-cardinality key, each partition gets roughly 25% of traffic. Parallelism is real.

Low-cardinality keys cause trouble. If you key on a field that only has ten possible values — say, a `region` field with values like `us-east`, `us-west`, `eu-central` — and you have sixteen partitions, only ten partitions will ever receive any traffic. Six partitions are permanently empty. Worse, the traffic to those ten partitions may not be even — if 70% of your users are in `us-east`, one partition absorbs 70% of load while others sit nearly idle. You have parallelism on paper but not in practice.

The extreme version of this is the **hot partition** caused by a celebrity key. Imagine keying on `seller_id` in a marketplace. Most sellers generate modest traffic. But the marketplace has one seller — a major national retailer — that accounts for 40% of all transactions. Every message for that seller routes to the same partition. That one partition becomes a bottleneck: its consumer is perpetually behind, its disk fills faster, and no amount of adding more consumer instances helps it because by design only one consumer per group can read one partition.

Mitigations for hot partitions include:

- **Key salting.** For known hot keys, append a random suffix (e.g., `bigretailer-0`, `bigretailer-1`, ... `bigretailer-7`) and route to multiple partitions. This spreads the load but sacrifices strict ordering across the salted sub-keys — you get parallel processing at the cost of needing to merge or re-sequence downstream.
- **Topic isolation.** Give the hot entity its own dedicated topic with more partitions, processed by its own consumer group. This is operationally heavier but cleanly separates the blast radius.
- **Higher-cardinality composite key.** Instead of `seller_id` alone, key on `seller_id + product_category`. This multiplies cardinality and distributes the big seller's traffic across multiple partitions, though you still need to ensure ordering requirements are met at the right granularity.

There is no silver bullet. The right mitigation depends on whether you actually need ordering within the hot entity, how much operational complexity you can absorb, and how severe the imbalance is.

### Consumer groups: assigning work

A **consumer group** is a logical grouping of consumer instances that collectively consume a topic. The broker tracks one offset per partition per consumer group. The fundamental rule is: **within a consumer group, each partition is assigned to exactly one consumer at a time.**

This is a competing-consumers pattern with a twist: the competition is resolved at partition granularity before messages are delivered, not message-by-message. When consumer A in group `order-processors` is assigned partition 2, it is the sole reader of that partition for the group. No other consumer in `order-processors` will ever receive a message from partition 2 as long as A holds the assignment.

This design is what makes ordering safe. Because only one consumer processes a given partition at a time, the within-partition ordering guarantee survives end-to-end. Consumer A sees messages from partition 2 in offset order. Consumer B sees messages from partition 1 in offset order. They are independent.

The assignment of partitions to consumers within a group is managed by the broker through a process called **rebalancing**.

### Scaling up to partition count — and not beyond

Suppose your topic has four partitions. You start with a consumer group of one instance. That single instance is assigned all four partitions. It processes everything, but it is a throughput bottleneck.

You add a second consumer. Rebalancing occurs. The broker reassigns: two partitions to consumer 1, two partitions to consumer 2. Throughput roughly doubles (assuming the consumers themselves are not the bottleneck).

You add a third consumer. Rebalancing: partitions might be distributed 2-1-1. You add a fourth consumer. Now it is 1-1-1-1. Every consumer holds exactly one partition. Maximum parallelism achieved.

You add a fifth consumer. There are only four partitions. The fifth consumer receives no partition assignment. It sits idle. It is connected, registered in the group, ready to take over if one of the active consumers fails — but right now it does nothing productive.

You add a sixth, seventh, eighth consumer. Still idle. More instances do not create more throughput. The partition count is the parallelism ceiling.

This is why partition count is a capacity decision that deserves real thought upfront. It is not freely adjustable after the fact. In most systems, increasing partition count is possible but disruptive: the hash function now maps keys to different partitions, destroying the ordering guarantee for in-flight messages and breaking the assumption that same-key implies same-partition. Active consumers need to rebalance. Downstream state that was keyed by partition assignment may need to be rebuilt. Think of partition count as load-bearing architecture — you can change it, but it is expensive enough that you want to get it close to right the first time.

A reasonable heuristic: set partition count to the maximum parallelism you anticipate needing within the next year or two, rounded up to a convenient number. If you expect to process this topic with at most twelve consumer instances at peak, set twelve partitions. Build in headroom rather than cutting it tight. The cost of over-provisioning partitions (a little extra metadata, a little extra storage overhead) is much lower than the cost of repartitioning a live topic.

### Rebalancing: a brief pause with a hidden bite

Whenever the membership of a consumer group changes — a consumer starts up, a consumer crashes, a consumer is deliberately shut down for a deploy — the broker triggers a rebalance. During a rebalance, all partition assignments are revoked and re-derived from scratch. This typically means a brief pause in processing while consumers negotiate their new assignments.

The hidden bite is **in-flight message redelivery.** When partition assignments are revoked, any messages that a consumer had fetched but not yet acknowledged are considered unprocessed. The new consumer assigned to that partition will receive them again. This means rebalancing can cause duplicates — messages processed once before the rebalance and once after.

This is not a catastrophic flaw; it is a predictable consequence of at-least-once delivery semantics (covered in depth at Rung 5). But it matters in two ways:
1. It means your consumers should be written with idempotency in mind from the start — processing the same message twice should be safe. (That is the subject of Rung 6.)
2. It means you should be thoughtful about when and how you deploy. Rolling restarts of consumer fleets trigger repeated rebalances. Some systems support protocols that allow individual consumers to rejoin with their previous assignment (sometimes called sticky assignment), reducing churn.

Monitoring rebalance frequency and duration is a useful health signal. A consumer group that rebalances constantly — perhaps due to a single slow consumer timing out its heartbeat — can spend more time in pause than in processing.

### Multiple consumer groups, same topic

One of the elegant properties of the log model is that **multiple consumer groups can independently consume the same topic**. Each group maintains its own per-partition offset. Group A's progress does not affect Group B's progress. The broker retains messages according to the topic's retention policy, not according to whether any particular group has consumed them.

This enables fan-out without coordination: a single `order-placed` topic can be consumed independently by a consumer group that handles fraud checks, another that sends confirmation emails, another that updates inventory. Each group starts from its own position, advances at its own pace, and can replay from any past offset within the retention window.

This is a fundamentally different model from a traditional queue, where a message is consumed once and gone. In a queue, fan-out requires the broker to explicitly copy the message to multiple queues (or the application to publish to multiple queues). In a partitioned log, fan-out is free — it is just a matter of adding a new consumer group pointing at the same topic.

---

## The workflow (copy this)

Use this sequence every time you are designing a topic that needs to scale.

**Step 1: Identify the ordering requirement.**
Ask: "Which entity's events must arrive in order for my consumer to be correct?" Name it explicitly. Is it `order_id`? `user_id`? `device_id`? If there is genuinely no ordering requirement, note that explicitly — you will round-robin and get the simplest possible setup.

**Step 2: Choose the partition key.**
Set the partition key to the identifier of that entity. Verify that the key has high enough cardinality to distribute evenly. If you are not sure, estimate: how many distinct values of this key exist in your system? Thousands or more is typically fine. Dozens or fewer is a red flag.

**Step 3: Identify potential hot keys.**
Ask: "Is there any single key value — or small set of values — that generates disproportionately high traffic?" If yes, name them now and decide: salting, topic isolation, or composite key. Document the tradeoff you accepted.

**Step 4: Set the partition count.**
Estimate your target parallelism at peak load — the maximum number of consumer instances you expect to run simultaneously for this topic. Add 50% headroom. Round up to a clean number. This is your partition count.

**Step 5: Size your consumer group(s).**
Each consumer group should have at most as many active consumers as there are partitions. Decide if you want idle standby instances (extra consumers beyond partition count) for fast failover — they are not wasteful, they are insurance.

**Step 6: Sketch the ownership map.**
Draw the partitions as boxes. Assign consumers to partitions. Any consumer that gets no assignment is idle — label it. If you have multiple consumer groups, draw each group's assignment separately. Verify that within each group, every partition has exactly one owner.

**Step 7: Note the rebalance implication.**
Write down: "If consumer X leaves or restarts, partitions Y and Z will rebalance. In-flight messages on those partitions may be redelivered. My consumer handles this because: ___." Fill in the blank now.

---

## Produce the artifact

Below is a template for the partition/consumer ownership sketch. Fill it in for your actual topic. The example uses a 4-partition topic with three different consumer groups.

```
Topic: order-events
Partition count: 4
Partition key: order_id  (high cardinality — UUID; no hot-key risk identified)

Partitions:
  P0  [offset 0..ongoing]
  P1  [offset 0..ongoing]
  P2  [offset 0..ongoing]
  P3  [offset 0..ongoing]

─────────────────────────────────────────────────────────────────
Consumer Group A: "fraud-checker"  (3 consumers)

  Consumer A1  →  P0, P1   (assigned 2 partitions)
  Consumer A2  →  P2       (assigned 1 partition)
  Consumer A3  →  P3       (assigned 1 partition)

  Note: A1 holds 2 partitions because 4 partitions / 3 consumers
  does not divide evenly. One consumer will always hold an extra.

─────────────────────────────────────────────────────────────────
Consumer Group B: "email-sender"  (4 consumers)

  Consumer B1  →  P0   (1:1 assignment — maximum parallelism)
  Consumer B2  →  P1
  Consumer B3  →  P2
  Consumer B4  →  P3

─────────────────────────────────────────────────────────────────
Consumer Group C: "analytics-ingest"  (6 consumers)

  Consumer C1  →  P0   (assigned)
  Consumer C2  →  P1   (assigned)
  Consumer C3  →  P2   (assigned)
  Consumer C4  →  P3   (assigned)
  Consumer C5  →  IDLE (no partition available — standby only)
  Consumer C6  →  IDLE (no partition available — standby only)

  Note: C5 and C6 provide failover headroom. If C1 crashes,
  the broker rebalances and C5 takes over P0. No action needed.

─────────────────────────────────────────────────────────────────
Partition key decision:
  Key: order_id
  Why: all lifecycle events for a single order must arrive in
       sequence (placed → payment → fulfilled → shipped).
  Cardinality: UUID, effectively unbounded — no hot-key risk.

Hot-key check:
  No single order_id dominates traffic. If this were keyed on
  seller_id instead, seller "BigCo" (40% of volume) would hot-
  partition P2 (example hash). Mitigation if seller_id were
  required: composite key seller_id+order_category to spread
  BigCo's traffic across multiple partitions at the cost of
  ordering only within category, not across all of BigCo.

Rebalance note:
  If any consumer restarts, in-flight messages on its assigned
  partition(s) may be redelivered. Consumers must be idempotent
  or use dedup — see Rung 6.
```

---

## Pitfalls

**Pitfall 1: Expecting global ordering across partitions**
The tell: your consumer logic reads messages from multiple partitions and assumes chronological order across all of them. It processes "payment-confirmed" before "order-placed" for the same order and corrupts state.
Fix: route all events for a given entity to the same partition by using the entity's identifier as the partition key. Accept that cross-entity ordering does not exist and design your consumer to not require it.

**Pitfall 2: Scaling consumers beyond partition count**
The tell: a team adds more consumer instances to "speed up processing" and wonders why lag is not decreasing. Monitoring shows several consumers sitting at zero messages/sec.
Fix: check partition count first. If you have twelve consumers on a four-partition topic, eight of them are idle. Either increase partition count (carefully, with a migration plan) or remove the surplus consumers and stop paying for them.

**Pitfall 3: Low-cardinality partition key**
The tell: you key on `status` (values: `pending`, `processing`, `complete`) and discover that only three of your sixteen partitions receive any traffic. Thirteen partitions sit empty. Your theoretical parallelism is sixteen; your actual parallelism is three.
Fix: choose a key that reflects the actual entity, not an attribute of it. `order_id` has millions of distinct values; `status` has three. If you must route by status for some reason, accept you only need three partitions.

**Pitfall 4: Hot/celebrity key concentrating traffic**
The tell: one partition's consumer is perpetually behind while all others are idle. The slow partition's key value belongs to a single high-volume entity. Adding more consumers does not reduce the lag on that partition.
Fix: apply salting (append a numeric suffix to spread that key across multiple partitions) at the cost of losing strict single-entity ordering, or isolate the hot entity into its own topic. Document the tradeoff. Do not paper over it.

**Pitfall 5: Ignoring rebalance pauses and in-flight redelivery**
The tell: after a rolling restart of your consumer fleet, your database has duplicate records or your downstream service received the same event twice. Nobody anticipated that messages in flight during a rebalance would be redelivered.
Fix: design consumers to handle redelivery gracefully from day one. This means either true idempotent operations (where processing the same message twice produces the same result as processing it once) or an explicit deduplication check. Redelivery during rebalancing is not rare — it happens every time you deploy.

**Pitfall 6: Treating partition count as easily changed**
The tell: you start with four partitions to keep things simple. Traffic doubles. You decide to increase to eight. You run the change. Messages for `order_id X` that previously hashed to partition 2 now hash to partition 6. Your consumer's per-partition state (e.g., a running aggregate keyed by partition) is wrong. You also discover that Kafka's repartitioning does not redistribute existing messages — only new ones land on the new partitions.
Fix: treat partition count as a long-term capacity decision. Estimate generously upfront. Accept that repartitioning a live topic with ordering-sensitive consumers is a migration project, not a configuration tweak.

---

## Terms used

- **Topic** — A named logical stream of messages. A topic is backed by one or more partitions. Producers publish to a topic; consumers subscribe to a topic. The topic itself is just a label — the data lives in its partitions.

- **Partition** — An independent, ordered, append-only sub-stream within a topic. Each partition has its own offset sequence starting at 0. Ordering is guaranteed within a single partition; there is no ordering guarantee across different partitions.

- **Partition key** — A value attached to a message by the producer. The broker hashes this value and uses it to determine which partition the message is assigned to. The same key always routes to the same partition, preserving per-key ordering.

- **Consumer group** — A named set of consumer instances that collectively consume a topic. Within a group, each partition is assigned to exactly one consumer at a time. Different groups maintain independent offsets and do not interfere with each other.

- **Offset** — A monotonically increasing integer that identifies a message's position within a single partition. The consumer's offset represents how far through the partition it has read. The broker tracks committed offsets per partition per consumer group.

- **Rebalancing** — The process by which a broker reassigns partition ownership among consumers in a group when group membership changes (a consumer joins, leaves, or is considered failed). Rebalancing involves a brief pause in consumption and may cause in-flight messages to be redelivered.

- **Hot partition** — A partition that receives a disproportionately high share of traffic because many messages share the same partition key. A hot partition becomes a throughput bottleneck regardless of how many consumer instances the group has.

- **Cardinality** — The number of distinct values a key field can take. High-cardinality keys (UUIDs, order IDs) distribute messages evenly across partitions. Low-cardinality keys (status fields, boolean flags) concentrate messages on a small number of partitions.

- **Parallelism** — The number of consumer instances that can simultaneously process messages from a topic within a single consumer group. Parallelism is bounded by partition count — you cannot have more active consumers than partitions.

- **Ordering guarantee** — The assurance that messages will be delivered to a consumer in the order they were produced. In a partitioned log, this guarantee holds only within a single partition, not across partitions or across the topic as a whole.

- **In-flight message** — A message that has been fetched from the broker by a consumer but not yet acknowledged. In-flight messages are at risk of redelivery if the consumer fails, disconnects, or loses its partition assignment during a rebalance.

- **Fan-out** — The pattern where a single topic is consumed independently by multiple consumer groups, each processing the same messages for different purposes. Each group maintains its own offset, so fan-out is free and non-destructive in a log-based system.

---

## Going deeper

**Read:**
- Rung 3 of this guide covers the foundational difference between queues and logs — why a partitioned log retains messages after consumption, enabling replay and multiple consumer groups. If anything in this lesson about offsets or retention felt fuzzy, revisit Rung 3 before continuing.
- Rung 5 directly follows from this lesson: once you understand that rebalancing causes redelivery and that at-least-once is the default, you need a precise vocabulary for delivery semantics — what at-most-once, at-least-once, and exactly-once actually mean, and why the last one is mostly a myth.

**Practice:**
- Sketch the partition ownership map for three different consumer group sizes against a 6-partition topic: a group of 3, a group of 6, and a group of 9. Label every assignment and idle consumer. Then change the partition count to 5 and redo the group-of-3 sketch — notice where the uneven split falls.
- For a system you are familiar with or working on, identify one event stream. Write down the ordering requirement, choose a partition key, check its cardinality, and identify whether any celebrity key risk exists. If it does, pick a mitigation and write a one-paragraph justification.
- Intentionally think through one rebalance scenario: if consumer B2 in a 4-partition, 4-consumer group crashes, which partitions rebalance? Which messages might be redelivered? What would your consumer need to do to handle that safely?

**Bridge to Rung 5:**
Rung 5 — *Delivery Semantics and the Exactly-Once Myth* — picks up exactly where redelivery leaves you uncomfortable. You now know that rebalancing causes duplicates and that the broker delivers at-least-once by default. Rung 5 defines this precisely, explains why exactly-once *delivery* across a network boundary is provably impossible (the two-generals problem), and shows why the achievable and useful target is exactly-once *processing* — making the consumer idempotent enough that duplicate delivery is harmless. That lesson is where the "so what do I actually do about it?" answer lives.
