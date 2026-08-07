# Message Queues & Event-Driven Architecture: Debugging at Staff Level

> When the request has no call stack and the bug lives in the gaps between services — how a staff engineer corners failures in a system built to hide them.

Debugging a message-queue system is a different craft from debugging a synchronous one, and the difference is the whole problem. Synchronously, a bug throws where it happens and a stack trace hands you the scene. Here, the "request" was shattered into producers, brokers, and consumers spread across time ([Rung 10](./concepts.md)), so the failure and its cause are usually in *different services, different logs, and different moments*. The mature posture is to stop looking for a stack trace that doesn't exist and start reasoning about a pipeline: where work enters, where it stalls, where it vanishes, where it multiplies.

## How this layer fails

The characteristic failure modes of messaging are specific, and naming them is half the battle:

- **Silent message loss.** Nothing errors. A message was acknowledged before its work was durably done ([Rung 2](./concepts.md)), so a crash between ack and completion erased it with no trace. Downstream simply never learns; the only symptom is missing data noticed hours later.
- **The lost publish (dual-write).** The database committed but the event never went out, or vice versa ([Rung 7](./concepts.md)). Two systems, no shared transaction, a crash in the gap. Downstream and upstream now permanently disagree, and nothing logged an error.
- **Duplicate side effects.** At-least-once delivery ([Rung 5](./concepts.md)) redelivered a message and a non-idempotent handler ran twice — a double charge, two emails, two rows. The broker did exactly what it promised; the *consumer* lacked idempotency ([Rung 6](./concepts.md)).
- **Consumer lag runaway.** Producers outrun consumers and the backlog climbs without bound. Left alone it becomes an unbounded-queue memory crash relocated into the future ([Rung 8](./concepts.md)).
- **The stuck partition / head-of-line block.** One poison message ([Rung 8](./concepts.md)) at the head of a partition that retries forever, blocking every message behind it. Throughput on that partition drops to zero while the rest of the topic looks fine.
- **The hot partition.** A low-cardinality or celebrity partition key ([Rung 4](./concepts.md)) funnels most traffic to one partition. Adding consumers does nothing because one partition = one consumer. Throughput is silently capped by key choice.
- **The rebalance storm.** A flapping consumer joins and leaves repeatedly, and the group re-assigns partitions on every flap ([Rung 4](./concepts.md)) — pausing processing and redelivering in-flight messages each time, manufacturing both lag and duplicates at once.
- **Schema-break poisoning.** A producer shipped a non-additive schema change ([Rung 9](./concepts.md)); consumers can't deserialize; the DLQ fills with one exception on one event type minutes after a deploy.
- **Ordering violations.** Two events for the same entity landed on different partitions (bad key choice) and were processed out of order, because order is guaranteed only *within* a partition ([Rung 4](./concepts.md)).

## The triage sequence — the first fifteen minutes

Order matters here because each step tells you which *branch* of the tree to descend, and doing them out of order wastes the minutes that count.

**First: consumer lag / backlog age.** Always. It's the single gauge that partitions the entire problem space. Lag flat and low means the pipeline is *flowing* — your bug is about correctness (loss, duplicates, ordering), not throughput, and you skip the whole capacity branch. Lag climbing means the pipeline is *stalling* — and now you care about where. You read it per-partition, never as a total, because the shape of the distribution is the diagnosis: even across all partitions points at the substrate or a global slowdown; concentrated on one or two points at a hot partition, a stuck message, or a wedged consumer instance.

**Second: the DLQ — depth and contents.** Because it answers the "correctness" branch that lag can't see. A DLQ filling in a step-change names a bad deploy by its timing; the *contents*, clustered by exception and schema version, name the cause. If lag is fine but data is missing downstream, the DLQ is where the missing work most likely died — and if it *isn't* there, you've just learned something crucial: this is a silent loss (early ack) or a lost publish (dual-write), not a processing failure.

**Third: the deploy/change timeline.** Almost every incident in this domain correlates to a change — a schema edit, a consumer deploy, a partition-count change, a key-logic change. Before diving into code, line up the incident's start against the deploy log. A schema-break poisoning and a rebalance storm both announce themselves as "started 3 minutes after the 14:02 release." Correlating first saves you from debugging code that was innocent until someone touched it.

The *why* of this order: lag cheaply splits throughput-vs-correctness; the DLQ cheaply splits permanent-failure-vs-silent-loss; the timeline cheaply splits our-change-vs-the-world. Three cheap cuts, and you've usually narrowed a five-service mystery to one branch.

## Localizing the fault

The governing question is always: *where in the pipeline did the message stop being right?* You bisect the pipeline, not the code.

**Bisect along the message's path with the correlation ID.** This is the master technique. Take one affected entity — one order ID, one user ID — and follow its correlation ID ([Rung 10](./concepts.md)) hop by hop: did the producer emit it? Did the broker store it (is it in the topic/partition)? Did the consumer fetch it? Did the consumer complete it? The point where the trail goes cold is the fault boundary. This converts "somewhere in five services" into "between the producer and the broker" in a handful of lookups — the async equivalent of a stack trace, reconstructed by hand.

**Cut at the produced/consumed boundary first.** The cleanest single bisection: *is the message on the broker at all?* Inspect the topic/queue directly for the entity. If it's there, the producer did its job and the fault is downstream (consumer, or the consumer never got assigned the partition). If it's *not* there, the fault is upstream (a lost publish, a dual-write gap, a producer that threw). This one cut eliminates half the system and is almost always your second move after triage.

**For throughput problems, cut at the partition.** Per-partition lag isolates *which* partition is sick. Then cross-reference the assignment map ([tools](./tools.md)): if the sick partition follows one *consumer instance* as it rebalances, the instance is the fault (a wedged thread, a bad host); if the sick partition is the same *partition* regardless of owner, the fault is the *data* — a hot key or a poison message at its head.

**For duplicates, cut at broker-vs-producer.** Trace one duplicated entity. If the broker redelivered the *same* message (same offset/message ID), it's expected at-least-once behavior and the fix is downstream idempotency ([Rung 6](./concepts.md)). If two *distinct* messages exist for one logical event, the producer double-published — the fault is upstream, often a retry without an idempotency key on the produce side.

## The hard bugs

**The heisenbug that vanishes when you look.** A duplicate or ordering bug that reproduces in production but never in staging, because it only manifests under a *rebalance* or a *redelivery* — events that need real load, real consumer churn, or a real crash to trigger. Cornering it: stop trying to reproduce the timing and instead reason from invariants. Ask "is every handler idempotent?" and "is every ordering-sensitive flow keyed to one partition?" If the answer is no anywhere, you've found the bug without reproducing it — the race was always latent, and the fix is to make redelivery and reorder *harmless* rather than to prevent them.

**The silent loss with no error anywhere.** The worst bug in the domain, because there's no exception, no DLQ entry, no lag — just data that should exist and doesn't. Cornering it: you cannot search logs for an error that was never thrown, so you audit the *ack placement* ([Rung 2](./concepts.md)) and the *dual-write seam* ([Rung 7](./concepts.md)). Find every point where the code acknowledges or commits an offset, and ask "is the work durably done *before* this line?" Find every "save then publish" and ask "what happens if we crash between them?" The bug is a design flaw, located by reading the seams, not by watching the system.

**The poison message wedging a partition.** One malformed message the consumer can't process retries forever at the head of a partition, and everything behind it starves. It looks like a dead consumer but the consumer is alive and frantically retrying one message. Cornering it: per-partition lag pins the partition; the oldest-message-age spiking on exactly that partition confirms head-of-line blocking; then you inspect the head message itself. The fix is the retry bound plus DLQ routing ([Rung 8](./concepts.md)) that should have caught it — the incident *is* the missing failure envelope.

**The hot partition that caps throughput invisibly.** You add consumers and nothing improves. It masquerades as "the system won't scale" or "the broker is slow." Cornering it: the assignment view shows idle consumers or one partition carrying the lag; a histogram of messages-per-partition-key confirms a celebrity key. The trap is that every gauge except the *key distribution* looks like a capacity problem, tempting you to add hardware that can't help.

**The out-of-order processing that corrupts state.** An entity's events applied in the wrong order — a `Cancelled` processed before the `Created` it cancels. It's intermittent and data-dependent. Cornering it: confirm the two events for that entity landed on *different partitions* (the partition-key bug, [Rung 4](./concepts.md)), because cross-partition ordering was never guaranteed. The fix is upstream in the key choice, not in the consumer — a consumer cannot reorder what the broker handed it out of order.

## False trails

- **"The broker is slow."** Usually it isn't. Broad even lag across everything can be the broker, but concentrated lag is almost always a hot partition, a wedged consumer, or a stuck message. Blaming the broker sends you tuning infrastructure while the real fault is a partition key. Rule the substrate out with broker health metrics *before* accusing it.
- **"Zero lag, so we're healthy."** Zero lag means offsets are advancing, not that work is correct ([tools](./tools.md)). A consumer dropping messages and committing shows perfect lag while losing everything. Lag is a liveness gauge, not a correctness gauge.
- **"Duplicates mean the broker is broken."** Duplicates are the *designed* behavior of at-least-once delivery ([Rung 5](./concepts.md)). Chasing the broker for "sending twice" wastes the incident; the real gap is a non-idempotent consumer.
- **"The DLQ is empty, so nothing failed."** An empty DLQ only rules out *permanent, caught* failures. Silent losses and lost publishes never reach the DLQ. Reading emptiness as health is how silent-loss bugs survive for weeks.
- **"It's a consumer bug."** When the symptom is out-of-order or missing data, the instinct is to debug the consumer — but the fault is frequently *upstream* in the partition key or the producer's publish. A consumer can only process what and in what order it was given.

## When to stop debugging

The staff judgment is knowing that root cause is a luxury and stability is the obligation. You stop root-causing and stabilize when the backlog is actively growing (every minute of investigation is more lag to drain later), when duplicates or losses are actively corrupting downstream state, or when the correlation to a recent deploy is strong enough to act on without full understanding.

**The mitigations, roughly in order of reach-for:**

- **Roll back the suspect deploy.** If the incident tracks a release, reverting is faster and safer than diagnosing forward. A schema break or a bad consumer deploy is *fixed* by rollback, and you root-cause afterward from the preserved evidence.
- **Pause the consumer.** For a poison message wedging a partition or a consumer corrupting state, stopping consumption halts the damage. In a log-shaped system this is safe because messages are *retained* ([Rung 3](./concepts.md)) — nothing is lost, you resume after the fix. This is a headline advantage of logs over queues during incidents.
- **Scale consumers / raise concurrency** to drain a lag runaway — but only once you've confirmed it's genuine throughput and not a hot partition (where scaling does nothing) or a stuck message (where scaling adds workers that all block on the same poison).
- **Divert to the DLQ deliberately.** Route the failing class of message aside to unblock the line, accepting that you'll replay it after the fix.

**Preserving evidence while you stabilize** is the discipline that separates a stop from a cover-up. Before you roll back or purge, capture the state: snapshot the DLQ contents (they're your failing payloads), record the current per-partition offsets and lag, save the correlation IDs of known-affected entities, and *never* purge a queue or reset an offset to make a symptom disappear without first copying what's in it. The log-shaped system helps you here — because it retains rather than destroys, the evidence is still on the broker after you've mitigated, and you can replay history into a staging consumer to root-cause at leisure. The move is: stabilize production, then reconstruct the crime from the retained record — not stabilize *by destroying* the record.

## See also

- [Tools](./tools.md) — the instrument panel these techniques read.
- [Concepts ladder](./concepts.md) — the ten rungs whose failure modes appear above.
- [Event-driven architecture](../event-driven-architecture/_index.md) — the broader architectural context these queues live inside.
- [Resilience & failure handling](../resilience-failure-handling/_index.md) — retries, backoff, and the failure envelope as a general discipline.
- [Queueing theory & capacity planning](../queueing-theory-capacity-planning/_index.md) — the math behind lag, backlog, and why bounded queues matter.
