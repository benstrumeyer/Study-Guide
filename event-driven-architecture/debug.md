# Event-Driven Architecture: Debugging at Staff Level

> Debugging async isn't reading a stack trace — it's reconstructing a crime that happened in another service, minutes ago, out of order, possibly twice. This is the playbook for cornering bugs that leave no trace on your side of the wire.

Everything you learned about debugging synchronous code betrays you here. There's no call stack spanning the failure, because the producer that caused it returned successfully and went home. There's no single "here's where it threw," because the message that broke you was correct when it was sent and only wrong by the time it arrived. The bug reproduces on Tuesday and not on Wednesday because it depends on the *interleaving* of retries and rebalances, not on the input. You are always debugging **after the fact, across a boundary, with partial evidence** — so the whole discipline shifts from *stepping through* to *reconstructing a timeline*. This guide assumes the vocabulary and instruments of [concepts.md](./concepts.md) and [tools.md](./tools.md).

## How this layer fails

The failures here are specific to asynchrony, duplication, and disorder. Learn to recognize them by silhouette:

- **The silent dead consumer.** A consumer stops — crashed, deadlocked, rebalanced into limbo — and *nothing screams*, because a broken event listener whispers ([L01](./lessons/L01-events-vs-commands.md)). The producer is fine, the broker is fine, the log keeps growing. You find out days later when someone notices fraud scores are stale or a report is empty. The defining trait: the symptom surfaces far downstream and far later than the cause.

- **Duplicate processing.** At-least-once delivery guarantees you *will* see the same message twice ([L03](./lessons/L03-delivery-guarantees.md)) — the only question is whether your handler cared. When it didn't, you get double charges, double emails, double ledger entries. The tell: the effect happened N+1 times, the event was emitted once.

- **The dual-write ghost.** The database changed but the event never published (or vice versa) because someone wrote to two systems and hoped ([L05](./lessons/L05-outbox-and-cdc.md)). Downstream lives in a reality that never happened, or missed one that did. The tell: producer and consumer disagree about whether an event exists.

- **Head-of-line blocking behind a poison pill.** One message fails deterministically forever, and because ordering is preserved *in place* within a partition, every message behind it in that partition is frozen too ([L07](./lessons/L07-poison-pills-and-dlqs.md)). The tell: one partition's lag climbs to the sky while its siblings sit at zero.

- **Cross-partition ordering violations.** Two events that "obviously" happen in order — `AccountCreated` then `AccountUpdated` — landed on different partitions and got processed out of order, because ordering is a per-key promise, never a global one ([L06](./lessons/L06-ordering-limits.md)). The tell: an update arrives for a thing that "doesn't exist yet."

- **The stalled saga.** A multi-step business transaction got halfway — card charged, nothing shipped — and sits there, because a step failed and either the compensation never fired or the next trigger event was lost ([L08](./lessons/L08-sagas-and-compensation.md)). The tell: a business entity stuck in an intermediate state that no UI shows.

- **The deserialization storm.** A producer shipped a schema change consumers can't parse, and now an entire consumer group is crash-looping on every message of that type ([L10](./lessons/L10-schema-evolution-and-judgment.md)). The tell: sudden, total, correlated with a deploy.

## The triage sequence

The first fifteen minutes decide whether you spend one hour or six. The order below is not arbitrary — each step *cuts the search space* so the next step is cheaper, and each front-loads the cheapest, highest-information check.

1. **Read consumer-group lag first — always.** One glance separates three completely different investigations: **stalled** (lag climbing, committed offset frozen — the consumer is dead or wedged), **slow** (lag climbing, offset still advancing — a throughput problem), or **fine** (lag flat — the bug is *not* "can't keep up," it's correctness, look elsewhere). You look here first because it's one query and it eliminates two-thirds of the possibility space instantly.

2. **Read the per-partition shape.** If lag is bad, *is it one partition or all of them?* One partition screaming while the rest sleep is head-of-line blocking behind a poison pill, or a hot partition — a fundamentally different bug than all-partitions-climbing, which is a slow or overwhelmed consumer. You do this second because it's free (same view as step 1) and it forks the entire rest of the investigation.

3. **Split at the broker: did the event even exist?** For any "downstream didn't react" symptom, check the outbox / producer side *before* diving into consumers. No outbox row = dual-write bug on the producer; unpublished old row = broken relay; cleanly published = the bug is downstream. You do this third because it's cheap and it decides *which half of the system* you're debugging — there's no point tracing a consumer for an event that was never sent.

4. **Locate the fault on the wire.** Now that you know it's a consumer problem on a specific partition, seek to the exact offset it's stuck on and read the raw record. Malformed? Wrong key? Missing header? This is the first step that costs real attention, which is why it's fourth — you've already narrowed to one partition and one offset.

5. **Follow the trace across the hop.** For multi-service sagas, pull the trace id and find *where the chain goes dark*. The last successful hop before the gap is your fault location.

The through-line: **cheapest and most-eliminating checks first.** Lag before wire-reading, producer-side before consumer-side, narrow before deep. Staff engineers resist the urge to jump straight to reading message payloads — that's step four, not step one, and doing it first means reading thousands of correct messages looking for the one that isn't.

## Localizing the fault — bisection in an async system

You can't set a breakpoint, so you bisect by *cutting the pipeline in half* and asking which side the fault lives on. The moves that halve the search space here:

- **Bisect at the broker.** The single most powerful cut: is the bad message *on the topic* or not? Read the topic directly. If the event is present and correct on the wire, the producer is exonerated — the entire upstream half is clean, and you debug consumers. If it's absent or malformed on the wire, the consumer is exonerated — debug the producer and its outbox. One read splits the system.

- **Bisect by offset — replay a window.** Because a log doesn't delete on read ([L02](./lessons/L02-the-log-kafka-mechanics.md)), you can point a throwaway consumer group at a range of offsets and replay it in a safe environment. Narrow the window: does the bug reproduce in offsets 0–1000? 500–1000? 750–1000? You're binary-searching the exact message that triggers it — the log is your recording, and replay is your rewind button.

- **Bisect by partition.** If one partition misbehaves and others don't, the fault correlates with whatever routes messages to *that* partition — a key range, a hot tenant, a specific customer. The partition boundary is a natural cut line; the shared attribute of that partition's traffic is your suspect.

- **Bisect by consumer version.** DLQ entries and structured logs carrying the consumer's commit sha let you ask: did failures start at a specific deploy? A DLQ spike that begins exactly at one version localizes the bug to that diff without touching the messages at all.

- **Bisect the saga by step.** A stalled saga is a state machine; find the last completed local transaction. Everything up to it worked, everything after didn't — the fault is in the transition out of that state, either the step that should have fired next or the event that should have triggered it.

## The hard bugs

These are the nightmares — the ones that eat afternoons. Each needs a specific cornering technique, because brute force doesn't work on any of them.

**The duplicate that only sometimes duplicates.** At-least-once means duplicates are rare-but-inevitable, appearing only when a consumer crashes in the window between doing the work and committing the offset ([L03](./lessons/L03-delivery-guarantees.md)). You can't reproduce it on demand because it needs a crash at exactly the wrong microsecond. **How to corner it:** don't try to reproduce — *interrogate the idempotency table*. Query for keys processed more than once, or effects with no dedup row. The evidence of the race is durably recorded even though the race itself is unrepeatable. Then check the one thing that matters: are the dedup write and the business write in the *same local transaction*? If not, you've found it, and no amount of retrying will "fix" it — the fix is atomicity ([L04](./lessons/L04-idempotent-consumer.md)).

**The out-of-order heisenbug.** `AccountUpdated` processed before `AccountCreated`, but only in prod, only under load, never when you step through it. The cause is that the two events took different partitions and raced ([L06](./lessons/L06-ordering-limits.md)); load makes the interleaving worse. Debugging by adding logs changes the timing and hides it — the classic heisenbug. **How to corner it:** stop trying to observe the race live. Reconstruct the order *from the data* — compare the event timestamps or sequence/version numbers against the offsets they landed on. If a higher-version event sits at a lower offset in the partition your consumer read in order, you've proven cross-partition disorder. The fix is a key change (co-locate the ordered events on one partition) or a consumer that tolerates disorder via version checks — not more logging.

**The prod-only deserialization storm.** Works in staging, explodes in prod, because staging's producer and consumer deployed together while prod's didn't — a schema change reached consumers that hadn't updated ([L10](./lessons/L10-schema-evolution-and-judgment.md)). **How to corner it:** read the offending offset with a *raw* deserializer — your typed consumer can't show you the message it's dying on. Compare the schema version in the header against what the consumer expects. The mismatch is the whole bug. Then check the registry's compatibility mode: a properly-configured registry would have rejected this at publish time, so its absence or misconfiguration is the deeper root cause.

**The silent consumer that was dead for three days.** No error, no DLQ entry, no alert — the consumer simply stopped and the log grew past it. **How to corner it:** this one is caught by *setup, not debugging*. If you're discovering it by hand, the committed offset is your evidence: it froze at a timestamp, and that timestamp is your time-of-death. Everything after that offset is unprocessed backlog. The real lesson is that this bug should have paged you on day one via lag-derivative alerting — you're not debugging it, you're doing an autopsy, and the fix is the alert that would have made the autopsy unnecessary.

**The stalled saga with a missing compensation.** A step failed, the forward chain stopped, and the money's already gone because compensation is a *new forward action* that has to be explicitly written — it is not an automatic rollback ([L08](./lessons/L08-sagas-and-compensation.md)). **How to corner it:** find the last completed step via the saga's state and the trace. Then ask the sharp question: was the compensation for the *failed* step ever authored and triggered? Half of these bugs are not "compensation broke" but "compensation was never written for this branch" — a design gap, not a runtime fault. Cornering it means auditing the apology plan, not the happy path.

## False trails

These symptoms reliably point people at the wrong cause. Recognizing them saves hours of digging in the wrong service.

- **"The consumer is slow" → blaming the consumer.** High lag looks like a slow consumer, but check the per-partition shape first. If it's one partition pinned while others idle, the consumer isn't slow *at all* — it's blocked on a poison pill, or drowning a hot partition. Optimizing the handler does nothing; the message or the key is the problem.

- **"We're getting duplicates, so delivery is broken."** Duplicates aren't a broker bug — at-least-once *promises* them ([L03](./lessons/L03-delivery-guarantees.md)). Chasing "why is Kafka sending twice" is a dead end; the broker is behaving exactly as designed. The real defect is a non-idempotent handler. The fix is downstream of the duplicate, not upstream.

- **"The event is wrong, so the consumer is buggy."** A malformed or wrong-valued event on the wire exonerates the consumer entirely — it's faithfully processing garbage. The bug is in the producer's logic or a broken dual-write. Reading the wire (bisect at the broker) prevents you from debugging the innocent half of the system.

- **"It's a broker/infrastructure problem."** The reflex under pressure is to blame Kafka. It's almost never Kafka. The broker delivered the message; your handler, your ordering assumption, your dual-write, or your schema change is the fault. Reaching for "infra is flaky" is how afternoons get wasted staring at healthy broker metrics.

- **"Reprocessing fixed it, so it was transient."** Replaying the DLQ and having it succeed can mean the failure was transient — or it can mean you fixed nothing and the poison pill will be back the moment the same input recurs. A "fix" that's really just a retry of a deterministic failure is a false all-clear.

## When to stop debugging

Staff-level judgment is knowing that **root-causing and stabilizing are different jobs, and the incident is not the time for the first one.** When customers are being double-charged or a partition has been wedged for twenty minutes, your obligation is to stop the bleeding, not to understand it. The rule: *mitigate first, root-cause later — but preserve the evidence on your way out.*

Concretely, stop root-causing and stabilize when:

- **A poison pill is blocking a partition.** Don't debug it in place while everything behind it starves. Route it to the DLQ (or manually advance past it) to unblock the partition *now*, then diagnose the dead-lettered message at leisure. The DLQ is precisely the mechanism that lets you separate "unblock production" from "understand the failure."

- **A bad deploy is causing a deserialization storm.** Roll back the producer (or consumer) first. A schema incompatibility is a deploy problem; the fastest correct action is to return to the last compatible version, not to hotfix the schema under fire.

- **A saga is stranding money or inventory.** Trigger the compensation or manually complete/abort the stuck instances to return entities to a consistent state before you investigate why the automation didn't.

**Preserving evidence while you mitigate** is the part amateurs skip and staff engineers never do — because the log is your recording. Before you skip a poison pill, *capture its offset and payload* (the record stays on the log, but note where it is). Before you roll back, *note the offending offset and schema version* so you can reproduce in staging. Before you replay a DLQ, *snapshot the DLQ contents* so a botched replay doesn't destroy the failure set. The whole reason the log-based substrate is forgiving ([L02](./lessons/L02-the-log-kafka-mechanics.md)) is that mitigation rarely destroys evidence — the messages are still there, offsets are stable, replay is available. Use that. Stabilize fast, knowing the crime scene is preserved on disk and you can come back to solve it once the customers stop hurting.

## See also

- [tools.md](./tools.md) — the instruments this playbook reads
- [concepts.md](./concepts.md) — the ten-rung ladder and its vocabulary
- [resilience-failure-handling](../resilience-failure-handling/_index.md) — retries, timeouts, and failure design in the large
- [incident-response](../incident-response/_index.md) — running the incident, comms, and blameless postmortems
- [distributed-systems](../distributed-systems/_index.md) — the deeper why behind ordering, duplication, and partial failure
