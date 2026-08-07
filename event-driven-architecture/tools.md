# Event-Driven Architecture: Tools

> The staff engineer's instrument panel for async correctness — what each instrument reads, where it lies to you, and what to wire in *before* the pager goes off.

Tools in this domain are not a "learn Kafka's CLI" checklist. They are the small set of lenses that turn an invisible, asynchronous, retried, out-of-order system into something you can *see*. The failure you are chasing already happened, in another service, minutes ago, and left no stack trace on your side. These are the instruments that reconstruct it. Every one of them answers a specific question, and — this is the part tutorials skip — every one of them is blind to something important. Knowing the blind spot is what separates reading a dashboard from actually understanding the system.

Terminology here is the ladder's: topics, partitions, offsets, committed offset vs current position, consumer groups, lag, DLQs, the outbox, idempotency keys. If any of those are fuzzy, the instruments below won't mean much — climb [concepts.md](./concepts.md) first.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| **Consumer-group lag view** | Is a consumer keeping up, falling behind, or fully stalled? Which partition? | First move for "the downstream is stale / slow / silent" |
| **Topic + offset inspection** (console consumer, `--from-beginning`, offset seek) | What is *actually on the wire* — payload, key, headers, offset — at the byte level | When you suspect the message itself is wrong, or need to eyeball a specific offset |
| **The DLQ (as an instrument)** | Which messages failed permanently, and *why* — the error, source, offset, attempt count | Poison-pill hunts; "we dropped an order and don't know how" |
| **The processed-messages / idempotency table** | Did we already handle this key? Is a duplicate a re-delivery or a real second event? | Double-charge, double-email, "it ran twice" investigations |
| **The outbox table + relay/CDC lag** | Did a fact get written but never published? Where did the dual-write break? | Event "never arrived" but the DB clearly changed |
| **Distributed tracing across the async hop** | End-to-end: where along the producer→broker→consumer→saga chain did this business action die? | Any multi-service saga that stalled halfway |
| **Schema registry + compatibility check** | Will this schema change break consumers who deploy before/after the producer? | Before shipping any event shape change; deserialization storms |
| **Structured consumer logs with keys/offsets** | Reconstruct the timeline of one message's journey after the fact | Post-hoc forensics when nothing was traced live |

## Core tools, deeply

### Consumer-group lag — the single most load-bearing gauge you own

**What it is.** For every consumer group, per partition, the broker can tell you three numbers: the log-end offset (how far the log has grown), the committed offset (how far this group has durably acknowledged), and the difference between them — **lag**. Standard tooling exposes this directly; the Kafka distribution ships `kafka-consumer-groups.sh --describe --group <g>`, which lists each partition's current committed offset, the log-end offset, and the lag between them.

**How a staff engineer actually uses it.** The tutorial reads lag as one number and calls it "healthy" or "behind." You read the *shape* across partitions and the *derivative* over time. Flat lag that's non-zero but stable means the consumer is keeping pace at a steady backlog — annoying, not an incident. Lag climbing linearly on *every* partition means the consumer got slower or the producer got faster — a throughput problem. Lag climbing on *one* partition while the others sit at zero is the tell you actually care about: that partition is blocked, almost always by head-of-line blocking behind a poison pill (see [L07](./lessons/L07-poison-pills-and-dlqs.md)), or you have a hot partition from a bad key choice ([L06](./lessons/L06-ordering-limits.md)). The distribution across partitions is the diagnosis; the single aggregate number hides it.

**One power move.** Alert on lag *derivative and time-to-drain*, not absolute lag. "Lag > 10,000" fires constantly during normal backfills and trains everyone to ignore it. "Lag has increased for 10 consecutive minutes with no partition making forward progress" catches a stalled consumer while it still matters — and the "no forward progress" clause (committed offset not advancing) is what distinguishes a genuinely stuck consumer from a merely busy one.

**Its blind spot.** Lag cannot tell you the consumer is *wrong*. A handler that reads every message, throws it away, and commits the offset shows perfect zero lag while silently dropping data. Lag measures *keeping up*, never *correctness*. Recall the asymmetry from [L01](./lessons/L01-events-vs-commands.md): a broken event consumer whispers. Zero lag on a broken consumer is the loudest whisper there is.

### Topic and offset inspection — reading the wire directly

**What it is.** A console consumer that lets you print raw records from a topic — key, value, headers, partition, offset, timestamp — including replaying from the beginning or seeking to a specific offset without disturbing your production consumer groups (use a throwaway group id so you never commit over real progress).

**How a staff engineer actually uses it.** Not to "watch messages go by" — that's noise. You use it surgically: a consumer failed at partition 3, offset 88,412, so you seek to exactly that offset and read the one record that broke it. Is the payload malformed? Is the key null when your handler assumes it isn't? Is a header (schema version, trace id, idempotency key) missing? On a log, this is repeatable — the record is still there, reading doesn't delete ([L02](./lessons/L02-the-log-kafka-mechanics.md)) — so you can inspect the exact byte sequence that a poison pill choked on, as many times as you need.

**One power move.** When a consumer is crash-looping on deserialization, read the offending offset with a *raw bytes / string* deserializer instead of your typed schema. The typed consumer can't even show you the message — it dies deserializing it. Raw mode reveals the truth: a producer shipped a version your consumers can't parse, or a non-JSON byte slipped into a JSON topic. You cannot diagnose a deserialization failure with the deserializer that's failing.

**Its blind spot.** It shows you the message, never *why it was produced that way*. The wire is downstream of the bug. A perfectly-formed event carrying wrong data looks identical to a correct one — the fault is in the producer's logic or a broken dual-write, and no amount of staring at the topic reveals it.

### The DLQ as a diagnostic instrument, not a graveyard

**What it is.** The dead-letter queue is usually described as "where failed messages go." Reframe it: it's your **structured failure log for the async layer**, and it's only as useful as the metadata you attach. A dead-lettered message that carries its source topic, original partition and offset, the exception, and the attempt count ([L07](./lessons/L07-poison-pills-and-dlqs.md)) is a complete incident report. One that carries only the bare payload is a mystery you can't solve.

**How a staff engineer actually uses it.** DLQ *depth over time* is a first-class signal — a sudden spike means a class of messages started failing deterministically, and the shared attribute of everything in the DLQ (same schema version? same customer? same code path?) is your root cause staring back at you. You group the DLQ, you don't read it linearly. And you treat replay as a deliberate act: fix the handler, then replay from the DLQ, re-entering through the idempotency layer so replayed messages that *did* partially succeed the first time don't double-apply.

**One power move.** Put the schema version and the deploy/commit sha of the consumer into every DLQ entry. When a DLQ spike correlates perfectly with one consumer version, you've found the regression without bisecting anything — the instrument named the culprit.

**Its blind spot.** The DLQ only knows about failures loud enough to *route* there. A message that was silently dropped — swallowed exception, `catch` that logs nothing, a consumer that committed past it — never reaches the DLQ. The most dangerous data loss is invisible to the very tool built to catch it.

### The idempotency / processed-messages table

**What it is.** The table your idempotent consumer writes to in the same local transaction as its business effect ([L04](./lessons/L04-idempotent-consumer.md)): one row per processed idempotency key. As an instrument, it answers the retro question "did we already handle this?" with a definitive yes/no per key.

**How a staff engineer actually uses it.** In a double-effect investigation (customer charged twice, two shipping labels), this table is the arbiter. Two rows for one logical key means your key scope is wrong — you thought the key was unique per business action but it wasn't. Zero rows for a key that clearly ran means the dedup write and the business write were *not* in the same transaction, so a crash between them re-ran the effect — the exact bug the same-transaction rule exists to prevent. The table doesn't just dedupe; it records the ground truth of what was processed and when.

**One power move.** When you suspect a duplicate-processing bug, don't reason about it — query this table for keys with a count greater than one, or for business rows that have no matching processed-key row. The discrepancy *is* the bug, localized to a key you can then trace end to end.

**Its blind spot.** It's blind to messages that never reached the handler at all. If the producer never emitted the event (a broken outbox), there's no key, no row, and nothing here looks wrong — the table faithfully reports that it processed everything it *saw*. For the "event never arrived" class you need the outbox, below.

### The outbox table and relay/CDC lag

**What it is.** The outbox ([L05](./lessons/L05-outbox-and-cdc.md)) is the table you write in the same transaction as your state change, which a relay (polling or CDC/log-tailing) later publishes. As an instrument, its *unpublished-row age* tells you whether the publish path is healthy: rows should be written and drained within seconds.

**How a staff engineer actually uses it.** "The event never arrived" splits cleanly into two questions this table answers. Is there an outbox row for the business action? If **no**, the bug is upstream — the write path didn't insert the outbox row in the same transaction, i.e. someone reintroduced a dual-write. If **yes but old/unpublished**, the relay is broken or lagging — the fact was captured correctly but nothing is copying it out. That single lookup cuts the search space in half before you touch the broker.

**One power move.** Monitor the age of the oldest unpublished outbox row as a standing metric. A rising oldest-age means your relay stalled — and you learn it from the *producer* side, minutes before consumers start alerting that their world went stale.

**Its blind spot.** The outbox proves a fact was captured and handed off; it says nothing about whether consumers *processed* it correctly downstream. It's the on-ramp instrument, blind to everything past the broker.

### Distributed tracing across the async hop

**What it is.** Trace context (a trace id, propagated in message headers) that stitches one business action's journey across every service it touches — the synchronous call that started it, the event published, the consumer that picked it up, the next event, the saga step after that. Without it, each service has its own logs and no shared thread. (See the [opentelemetry](../opentelemetry/_index.md) guide for the propagation mechanics.)

**How a staff engineer actually uses it.** A saga stalled halfway ([L08](./lessons/L08-sagas-and-compensation.md)) — the order was charged but never shipped. Tracing is the instrument that shows you *which hop* is missing: the trace lights up through payment, shows `PaymentCaptured` published, and then simply stops — the fulfillment consumer never picked it up, or picked it up and died before the next step. The gap in the trace is the location of the fault. Without tracing you're grepping five services' logs by timestamp and praying.

**One power move.** Propagate the trace id (and the idempotency key) in message *headers*, not the payload body. Headers survive schema evolution, are readable without deserializing the whole event, and let your console consumer and DLQ entries carry the thread even when the body can't be parsed.

**Its blind spot.** Tracing shows you *where* the chain broke, rarely *why*. The trace ends at the fulfillment consumer — it can't tell you the consumer OOM'd, hit a poison pill, or was rebalanced away mid-batch. It localizes; it doesn't diagnose. Hand off from trace to lag/DLQ/logs at the broken hop.

## Choosing under pressure

The instinct under an incident is to open every dashboard at once. Don't. Each of these situations has a *correct first instrument*, and reaching for it first saves you ten minutes of thrashing.

- **"Downstream data is stale / the consumer seems stuck."** → **Consumer-group lag, first.** One glance tells you stalled (lag climbing, committed offset frozen) vs slow (lag climbing, offset still advancing) vs fine (lag flat). And the per-partition shape immediately points you at head-of-line blocking vs a throughput problem. Everything else is premature until you know which of those you have.

- **"An event never arrived / a downstream never reacted."** → **Outbox table, first.** Split the world at the broker before you dive in: no outbox row means the bug is a dual-write on the producer; an old unpublished row means the relay is broken. Only if the row was published cleanly do you move to the consumer's lag and DLQ.

- **"Something happened twice — double charge, double email, double ship."** → **Idempotency / processed-messages table, first.** It's the arbiter of what was actually processed. Two rows per key = key-scope bug; a re-run with no dedup row = the same-transaction rule was violated. This beats reasoning about the race in your head.

- **"A consumer is crash-looping or a partition is wedged."** → **The offending offset on the wire, then the DLQ.** Seek to the exact offset the consumer died on and read it raw. It's a poison pill until proven otherwise — a message that fails deterministically forever and blocks everyone behind it in that partition ([L07](./lessons/L07-poison-pills-and-dlqs.md)). The DLQ (if you wired one) already caught siblings of it and grouped them for you.

## Setup that pays rent

The staff move that everything above depends on: **the incident is not the time to add instrumentation.** Every tool in this guide is only available if you wired it *before* you needed it. Async systems leave no stack trace on your side of the wire — the evidence has to be captured continuously or it's gone. Configure these while it's calm:

- **Consumer-lag monitoring with a derivative-based alert**, per group, ideally per partition. Not "lag high" — "lag climbing and committed offset not advancing." This is the single highest-leverage thing to set up, because the whole class of "silent broken consumer" failures ([L01](./lessons/L01-events-vs-commands.md)) is invisible without it.

- **A DLQ on every consumer, carrying full diagnostic metadata**: source topic, partition, offset, exception, attempt count, schema version, consumer commit sha. A DLQ with just the payload is a graveyard; a DLQ with metadata is an incident report that writes itself. Alert on DLQ depth *rate of change*, and treat a spike as a page.

- **Trace context propagated in message headers** across every producer and consumer, from day one. You cannot retrofit a trace onto a message that already flowed. Put the trace id and idempotency key in headers so they survive schema changes and are visible without deserializing.

- **Outbox oldest-unpublished-row age as a standing metric.** This gives you producer-side warning of a broken publish path, minutes ahead of consumer-side staleness alerts.

- **A schema registry with a compatibility mode set on purpose** (backward, forward, or full — chosen against your actual deploy order; see [L10](./lessons/L10-schema-evolution-and-judgment.md)). This turns "we shipped a breaking event change and consumers started throwing" from a production incident into a rejected CI check. It's the cheapest incident you'll ever prevent.

- **Structured consumer logs that always include key, partition, offset, and idempotency key** on every processed message. When live tracing wasn't enough, these logs are how you reconstruct one message's timeline after the fact — but only if the fields are there. A log line that says "processed order" without the offset is a log line that can't be joined to anything.

The pattern across all six: they cost almost nothing to add during quiet time and are impossible to add during an incident. That asymmetry — cheap now, unavailable later — is the whole reason a staff engineer sets them up before the system has ever misbehaved.

## See also

- [debug.md](./debug.md) — the debugging playbook these instruments feed into
- [concepts.md](./concepts.md) — the ten-rung ladder and its vocabulary
- [message-queues](../message-queues/_index.md) — the transport layer underneath (brokers, protocols, throughput)
- [opentelemetry](../opentelemetry/_index.md) — trace propagation mechanics across the async hop
- [incident-response](../incident-response/_index.md) — running the incident these tools surface
