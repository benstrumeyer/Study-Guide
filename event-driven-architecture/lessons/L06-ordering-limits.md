# Ordering Guarantees and Their Limits
> Ordering is a per-key promise, not a global one — pick the key that carries the ordering your domain actually needs, and design consumers to shrug at everything else.

**Tier:** 6/10 - Order and Its Limits | **Lesson handle:** `ordering-limits`

## Intuition

Picture a busy restaurant kitchen with ten cooks working ten separate ticket rails. Tickets on rail 3 come off in the order they were clipped there — the kitchen guarantees that much. But there is no guarantee that a ticket clipped to rail 3 at 6:01pm finishes before a ticket clipped to rail 7 at 6:00pm. If a customer's appetizer and entrée land on different rails, the entrée might hit the pass before the appetizer. The kitchen isn't broken — it was never promising cross-rail ordering in the first place. It was only ever promising *within a rail*.

Kafka partitions are the rails. A topic's ordering guarantee is real, strong, and completely local: messages within a single partition are delivered to a consumer in the exact order they were written. Across partitions there is no guarantee at all — none, zero, not "usually," not "unless something goes wrong." Two messages sent to different partitions can arrive at their consumers in either order, and will, eventually, arrive out of order if you have enough traffic and enough partitions.

Rung 2 taught you that a partition is an append-only log with offsets as page numbers. This rung is about the question that follows immediately from that fact: *if only one rail has ordering, which rail does each fact belong on?* Get that wrong and you'll ship a system that works perfectly in every test you write — because tests rarely have enough concurrent partitions and enough load to expose the race — and then quietly corrupts state in production the first week real traffic hits it.

## What's actually happening

### The guarantee, precisely stated

Kafka's ordering guarantee is: **for a given partition, messages are appended in the order producers send them (once a send is acknowledged), and consumers read them off in that same append order.** That's the entire guarantee. It does not extend to:

- **Across partitions of the same topic.** Partition 0 and partition 1 are independent logs. There is no clock synchronizing them.
- **Across topics.** An order-placed event on `orders` and a payment-captured event on `payments` have no defined relative ordering, even if one causally follows the other.
- **After a message leaves the happy path.** A message that gets retried, sent to a retry topic, or dead-lettered (rung 7) loses its place in line. Its siblings that didn't fail keep moving.
- **Across a repartition.** If you increase a topic's partition count, the hash-to-partition mapping for every key changes. History written under the old partition count and new writes under the new count are not guaranteed to interleave the way you'd expect.

The guarantee you *do* get is strong enough to build real systems on, provided you understand exactly what it covers: same partition, same producer-to-broker path, no failure detours. That's it.

### Partition keys are the ordering lever

A producer doesn't choose a partition directly (usually) — it chooses a **key**, and Kafka hashes that key to select a partition (`hash(key) % partition_count`, conceptually — the real algorithm is a bit more involved but this is the mental model). Every message with the same key lands on the same partition, and therefore is ordered relative to every other message with that same key.

This means the ordering question in system design is really a key-selection question: **what identity do two events need to share in order for their relative order to matter?**

- For an e-commerce order, you probably key by `order_id`. `OrderPlaced`, `PaymentCaptured`, `OrderShipped` for the *same order* need to be seen in that sequence by any consumer building order state. Two different orders don't need ordering relative to each other — they're independent stories.
- For a bank account ledger, you key by `account_id`. Two debits against the same account absolutely must be applied in the order they occurred, or the balance is wrong. Two debits against *different* accounts have no ordering relationship.
- For IoT sensor readings, you key by `device_id`. A single device's readings need to arrive in time order to compute deltas correctly; readings from different devices are independent.

The pattern: key by the **aggregate** whose internal state transitions must stay consistent. If Kleppmann's book has a phrase for this, it's the same idea underlying his discussion of causality — the events that need ordering are the ones with a causal relationship, and the key is how you tell Kafka which events are causally linked.

Pick the wrong key — say, keying orders by `customer_id` when you actually needed `order_id` ordering, or worse, no key at all (round-robin, which spreads messages across all partitions for even load but destroys all ordering) — and you'll get intermittent, load-dependent bugs that are miserable to reproduce.

### The hot-partition tax

Ordering and load-balancing pull in opposite directions, and this is the central tension of this rung. The finer-grained your keys, the more evenly load spreads across partitions, and the more concurrency you get. The coarser your keys, the stronger your ordering guarantee, and the more likely you are to create a **hot partition** — one key so busy that its partition becomes a bottleneck no amount of adding consumers can fix, because a partition can only be actively read by one consumer per consumer group at a time (rung 2).

Classic case: an e-commerce platform keys events by `merchant_id` because merchant-level ordering matters for their reconciliation reports. One merchant does 80% of platform volume. That merchant's partition is now a serial bottleneck for a huge share of total traffic, while nine other partitions sit mostly idle. Adding more partitions doesn't help — the hot merchant's key still hashes to one partition.

There is no clever trick that dissolves this tension; it's a real tradeoff and the right answer depends on what ordering the domain truly needs versus what you assumed it needed out of caution. Two escape hatches worth naming honestly:

- **Narrow the key to what actually needs ordering.** If "merchant-level ordering" really only means "line items within one invoice must apply in order," key by `invoice_id`, not `merchant_id` — you get far more parallelism and you weren't using the coarser guarantee anyway.
- **Accept the hot partition and size for it.** Sometimes the domain genuinely needs the coarse key (a single sequential audit log for one big account, say). In that case you provision for the one partition's throughput ceiling and stop trying to spread it, rather than fighting the constraint.

There's no rule that resolves this automatically — it is judgment about your domain's actual causal dependencies, and it's exactly the kind of decision that separates "copied a tutorial's partition key" from "understood what needed ordering."

### What rebalancing and repartitioning do to your assumptions

**Consumer group rebalancing** (rung 2) reassigns which consumer instance owns which partition when the group's membership changes. It does not reorder anything inside a partition — offsets and their sequence are untouched. What it *can* do is create a window where two different consumer instances briefly process overlapping or reordered work relative to each other if commits aren't handled carefully, and it always creates a pause while the reassignment happens. For this rung, the important fact is narrower: rebalancing does not break within-partition ordering. It's a liveness/availability concern, not an ordering one.

**Repartitioning** (changing a topic's partition count) is the one that actually breaks ordering assumptions, and it's easy to reach for without realizing the cost. The moment you add partitions, `hash(key) % partition_count` changes for essentially every key. A key that used to always land on partition 2 might now land on partition 5. Messages for that key written before the change are stuck on partition 2's history; messages written after go to partition 5. A consumer folding those two partitions together has no guarantee about their relative order anymore — you've silently split one ordered stream into two unordered ones.

This is why production Kafka topics are usually over-provisioned with partitions up front (rung 2's "size for headroom" advice) rather than resized reactively — resizing isn't free, and here specifically, it isn't safe for anything relying on key-based ordering.

### Designing consumers that tolerate disorder

Even with a well-chosen key, disorder happens: retries pull a message out of sequence relative to its neighbors, a producer retries a failed send and it lands later than it would have, a consumer restarts partway through a batch. A mature design treats "this arrived out of order" as an expected event, not an exception. Four real techniques, roughly cheapest to most involved:

1. **Version or sequence numbers.** Every event for an aggregate carries a monotonically increasing version (often the aggregate's own version counter, e.g. `order_version: 4`). The consumer keeps the highest version it has applied and discards — or holds for later — anything with a version it's already passed. This turns "did this arrive out of order" from a guess into a comparison.

2. **Last-write-wins on a version or timestamp.** For read-model projections where you only care about *current* state, not history, apply an incoming update only if its version/timestamp is newer than what's stored. Cheap, works well for state-transfer style events (rung 9's "fat event" pattern), and quietly correct even under reordering — an old update simply loses the comparison and is dropped.

3. **Buffering / reordering windows.** The consumer holds recently arrived events in a small window and reorders them by sequence number before applying, tolerating out-of-order arrival up to some bounded skew. This costs latency and memory and is usually reserved for cases where LWW would lose real information (e.g., you need every intermediate state, not just the final one).

4. **Commutative event design.** Design events so that applying them in any order produces the same result — e.g., `ItemAdded(sku, +1)` and `ItemRemoved(sku, -1)` as deltas that sum correctly regardless of application order, rather than `SetQuantity(5)` events whose correctness depends entirely on knowing which one is "last." This is the deepest fix because it removes the ordering dependency instead of working around it, but it only fits domains where the underlying operation is genuinely commutative (counts, sums, set-union style state) — you can't make "cancel this order" and "ship this order" commute no matter how you phrase them.

None of these are free. Version numbers require the producer to maintain and stamp them correctly, which is its own discipline. Buffering trades latency for correctness. Commutative design constrains your domain model. The point isn't to pick one reflexively — it's to recognize, for each consumer you build, whether it actually needs strict ordering (and therefore needs the partition key discipline above) or whether it can be built to not care, which is usually the more robust and more scalable choice when it's available.

```mermaid
flowchart TD
    P1["Producer sends event\nkey = order_id"] --> H{"hash(key) % partitions"}
    H -->|"order_id A"| PA["Partition 0"]
    H -->|"order_id B"| PB["Partition 1"]
    H -->|"order_id A (2nd event)"| PA
    PA --> C1["Consumer sees A's events\nin send order, guaranteed"]
    PB --> C2["Consumer sees B's events\nin send order, guaranteed"]
    C1 -.no ordering promise.-> C2
```
**Same key always maps to the same partition — ordering exists inside that lane, not between lanes.**

```mermaid
sequenceDiagram
    participant Prod as Producer
    participant P0 as Partition 0 (key=A)
    participant P1 as Partition 1 (key=B)
    participant Cons as Consumer

    Prod->>P0: Event A1 (t=1)
    Prod->>P1: Event B1 (t=2)
    Prod->>P0: Event A2 (t=3)
    Prod->>P1: Event B2 (t=4)
    P1-->>Cons: B1, B2 (in order)
    P0-->>Cons: A1, A2 (in order)
    Note over Cons: A1/A2 relative to B1/B2 arrival order is NOT guaranteed —<br/>consumer might see B1, A1, B2, A2 or any other interleave
```
**Within-partition order is preserved end to end; interleaving between partitions is unspecified.**

## The workflow (copy this)

When you're deciding how to key a topic (or reviewing someone else's choice), work through this in order:

1. **Name the events that have a causal or sequential dependency.** Ask: "if a consumer saw event Y before event X, would it compute something wrong?" If no pair of events in this topic has that property, you don't need a key at all — round-robin for max throughput.
2. **Find the smallest identity that covers every such pair.** Not "the customer" if "the order" is enough. Not "the account" if "the specific sub-ledger" is enough. Smaller identity = more partitions get used = less hot-partitioning risk.
3. **Check the skew.** Will any single key value dominate volume (a whale customer, a popular SKU, a busy device)? If yes, decide now whether that's acceptable (size for it) or whether the key needs to be split further (e.g., add a time-bucket suffix to the key if strict global ordering for that entity isn't actually required, only ordering within a bounded window).
4. **Design the consumer to double-check, not assume.** Even with a good key, attach a version/sequence number to events for that key so the consumer can detect and handle the rare out-of-order case (retries, DLQ replays) instead of silently trusting arrival order.
5. **Decide what happens on detected disorder**: drop-and-log (LWW), buffer-and-reorder, or reject-and-DLQ. Pick deliberately; don't leave it as undefined behavior.
6. **Write down the ordering assumption where the next engineer will find it** — a comment on the producer's key selection, or a line in the topic's schema doc, stating: "events for the same `<X>` are ordered; nothing else is." This is the single most-skipped step and the reason ordering bugs surface as "weird prod-only issues" a year later.

## Produce the artifact

Write a **one-page ordering contract** for one real (or realistic) topic you know — pick something like `order-events`, `payment-events`, or a topic from your own system. Include:

1. **Topic name and its events** (3-5 event types).
2. **The partition key**, and one sentence justifying why that's the smallest identity that covers every ordering-sensitive pair of events on this topic.
3. **A named hot-key risk**: is there a realistic key value that could dominate traffic? What's the mitigation, or is it accepted?
4. **The consumer's disorder policy**: which of the four techniques (version comparison, LWW, buffering, commutative design) does the consumer use, and why that one over the others for this domain.
5. **One explicit non-guarantee**: name a pair of events on this topic (or across topics) that a naive reader might assume are ordered but are not, and state it plainly, e.g. "`OrderPlaced` on `orders` and `InventoryReserved` on `inventory` have no defined relative order even though inventory reservation is triggered by order placement."

This artifact is what a real system design doc's "ordering" section looks like — it should be checkable by another engineer in under two minutes.

## Pitfalls

- **Assuming topic-level ordering.** "It's all one topic, so it's in order" is the single most common mistake. It's only in order per-partition, and unless you set `partitions=1` (which caps your entire topic's throughput to one consumer), your topic has multiple partitions and therefore no whole-topic ordering.
- **Keying by nothing, then being surprised by disorder.** Unkeyed (round-robin) production maximizes throughput and spreads load perfectly — and gives you zero ordering. Fine for truly independent events; a footgun if you assumed it would "mostly" preserve order because messages are usually fast.
- **Keying too coarse "to be safe."** Keying everything by a single tenant ID or a constant "just in case" collapses your whole topic onto one partition, which caps throughput at whatever one partition/one consumer can do — you've traded a real design decision for an availability problem.
- **Trusting repartitioning to be a safe scaling knob.** Bumping partition count on a live topic changes the key-to-partition mapping for everything going forward, silently splitting previously-ordered streams. If you must repartition, plan for a cutover (new topic, drain old one, or accept a defined disorder window), don't do it live and hope.
- **Forgetting that retries and DLQ detours break order too.** A message that fails and gets retried via a separate retry topic (rung 7) leaves its partition's sequence — its siblings keep moving while it's parked. If your consumer assumed strict order, a retried message landing later than events that logically followed it will violate that assumption. This is the rung-6/rung-7 seam: design the consumer for disorder *because* failure handling guarantees it eventually.
- **Confusing rebalancing with reordering.** A rebalance pausing/reassigning partitions is a liveness concern; it does not shuffle a partition's contents. Don't diagnose ordering bugs by blaming rebalances — look at your key selection and repartition history instead.

> **Common misconception:** "Kafka guarantees ordering" — full stop, no qualifier — is the trap. Kafka guarantees ordering *within a partition, for a given key, on the happy path*. Every other axis (across partitions, across topics, after a retry detour, across a repartition) is explicitly unordered. Treat "Kafka preserves order" as always meaning "...for messages sharing a key that never left the happy path," and say that qualifier out loud every time, because it's the part everyone forgets under deadline pressure.

## Terms used

- **Partition** — one append-only log within a topic; the unit at which Kafka's ordering guarantee applies (rung 2).
- **Partition key** — the value a producer supplies that determines which partition a message is hashed to; same key, same partition, every time.
- **Hot partition** — a partition receiving disproportionate traffic because its key (or a small set of keys hashing to it) dominates volume, creating a throughput bottleneck no amount of extra partitions or consumers can relieve.
- **Rebalancing** — a consumer group reassigning partition ownership among its members when membership changes; affects liveness/availability, not within-partition order.
- **Repartitioning** — changing a topic's partition count, which changes the key-to-partition hash mapping and can silently split a previously-ordered stream across two partitions with no defined relative order between them.
- **Idempotency key / version number** — a monotonically increasing marker on events for the same aggregate, letting a consumer detect and react to out-of-order arrival (ties to rung 4's idempotent consumer).
- **Last-write-wins (LWW)** — a conflict/ordering resolution strategy that applies an update only if its version or timestamp is newer than the currently stored one, discarding stale out-of-order updates.
- **Commutative event** — an event whose effect (typically a delta/relative change) produces the same result regardless of the order it's applied in relative to other events on the same entity.
- **Round-robin production** — sending messages across all partitions roughly evenly with no key, maximizing throughput and parallelism at the cost of any ordering guarantee.

## Going deeper

- Kleppmann, *Designing Data-Intensive Applications*, ch. 11 ("Stream Processing") — the ordering and causality discussion underpinning this rung; also see his treatment of "total order broadcast" in ch. 9 for why global ordering across partitions is a fundamentally harder (and usually unnecessary) problem than per-key ordering.
- Richardson, *Microservices Patterns* — the correlated discussion of message ordering in the context of choreographed sagas (rung 8), where losing per-aggregate order can break a saga's state machine.
- Kafka's own documentation on partitioning and the producer's default partitioner behavior is worth reading directly once you're picking real keys — the exact hashing algorithm and the behavior of the "sticky" partitioner for null-keyed messages have version-specific nuances not worth memorizing here but worth knowing exist.

## Check yourself

1. A topic has 6 partitions. Two events for the same `order_id` are produced 10 seconds apart. What ordering guarantee, if any, do you have about a consumer seeing them?
2. Why does adding partitions to a live topic put existing ordering assumptions at risk, even though no partition's own contents get reordered?
3. A team keys all events by `tenant_id` "to keep things simple and consistent." One tenant is 60% of platform volume. What's going wrong, and what's one way to fix it without abandoning tenant-level guarantees where they're actually needed?
4. Name two different techniques a consumer could use to stay correct when it receives events out of order, and describe a scenario where each is the better fit than the other.
5. True or false, with justification: "If I never repartition and always key consistently, my consumer group rebalancing is safe to ignore for ordering purposes." 

<details>
<summary>Answers</summary>

1. Guaranteed in order — same key means same partition, and within a partition Kafka preserves send order regardless of the time gap, as long as both sends succeeded on the happy path (no retry detour for either).
2. Because the key-to-partition hash mapping depends on partition count. Changing partition count changes where new messages for a given key land, while old messages for that key stay on their original partition. A consumer reading "all events for this key" now has to reconcile two partitions' histories with no defined relative order between them — the stream got silently split.
3. The single hot `tenant_id` collapses onto one partition and becomes a throughput ceiling no added partitions or consumers can relieve for that tenant's traffic. A fix: narrow the key to the actual ordering-sensitive unit inside a tenant (e.g., `order_id` or `account_id`) rather than the whole tenant, if tenant-wide ordering was never actually required — only re-examine and keep the coarse key where cross-entity ordering within the tenant is a genuine requirement.
4. E.g., last-write-wins on a version number — best for a read-model projection that only needs current state and can safely discard stale out-of-order updates. Vs. buffering/reordering window — best when you need every intermediate state applied in true order (e.g., a financial ledger balance) and dropping "stale" updates would lose real information.
5. True, for ordering specifically — rebalancing changes which consumer instance is reading a partition, not the sequence of records inside it, so it doesn't disturb the guarantee described in this lesson. (It's not "safe to ignore" for availability/liveness — a rebalance pauses consumption briefly — but that's a different concern from ordering.)

</details>

## TL;DR

Kafka orders messages within a single partition, for messages sharing a key, on the happy path — and guarantees nothing else. Partition keys are the design lever: pick the smallest identity that covers every pair of events with a real causal dependency, watch for a key value dominating volume into a hot partition, and never treat repartitioning as a free scaling knob since it silently reshuffles the key-to-partition mapping. Because retries, DLQ detours, and coarse keys all create real disorder, build consumers that detect and handle out-of-order arrival on purpose — via version comparison, last-write-wins, buffering, or commutative event design — rather than consumers that quietly assume arrival order equals truth.
