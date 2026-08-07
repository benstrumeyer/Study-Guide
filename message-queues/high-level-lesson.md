# Message Queues & Event-Driven Architecture — Decoupling Systems in Time

This is a standalone mini-course on message queues and event-driven architecture — from "why would I ever not just call the other service directly?" up to architect-level synthesis: designing a full event-driven system and honestly defending what it costs you. By the end you'll be able to reason about producers, brokers, and consumers; choose between queues and logs; scale throughput with partitions; navigate the delivery-semantics minefield; write idempotent consumers; solve the dual-write problem with the outbox pattern; build a full failure-handling envelope (retries, DLQs, backpressure); govern event schemas over time; and — the hardest skill — defend the eventual-consistency tradeoff to a skeptical colleague, including knowing when *not* to go async at all.

**How to use this lesson:** Read it top to bottom once — each level assumes the vocabulary of the ones below it. Then use it as a reference during our conversation: ask me to go deeper on any concept, quiz you, or walk through a design of your own using these patterns. Everything you need is self-contained here — no other files required.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain why a system uses a queue instead of a direct call — decoupling in time |
| 2 | Beginner | Trace one message's full lifecycle: publish → persist → fetch → process → ack |
| 3 | Novice | Distinguish queues (destructive read) from logs (retain-and-replay) |
| 4 | Novice | Scale throughput with topics, partitions, and consumer groups; reason about ordering |
| 5 | Intermediate | Define at-most/at-least/exactly-once and explain why exactly-once delivery is a myth |
| 6 | Intermediate | Design idempotent consumers so duplicate processing is harmless |
| 7 | Advanced | Solve the dual-write problem with the transactional outbox/inbox pattern |
| 8 | Advanced | Build the full failure envelope: retries, DLQs, backpressure |
| 9 | Expert | Govern event schemas over time; distinguish events from commands |
| 10 | Master | Design and defend a full event-driven system, including the eventual-consistency bill |

---

## Level 1 — Why Async At All

**Capability:** Explain in plain English why a system would put a message on a queue instead of calling another service directly, name the three core roles, and map an everyday example onto them.

**Concepts in this level's cluster:** temporal (time) coupling; synchronous vs asynchronous; producer / broker / consumer; fire-and-forget; the "does the caller need the result now?" heuristic; what you give up (observability of end-to-end flow).

### Teaching

A synchronous call — an HTTP request, a database query, a gRPC call — doesn't just depend on the callee's interface; it depends on the callee being *alive and responsive right now*. This is **temporal coupling**: both parties must be up at the same instant. If the callee is slow, the caller is slow — latency travels upstream. If the callee is down, the caller fails immediately. In a chain of services (checkout → payment → inventory → email → loyalty), this cascades: a blip in a service nowhere near the critical path can break the whole flow. Synchronous calls also *block* — the caller's thread sits idle, holding a connection open, a resource that under load becomes a cliff edge (pool exhaustion, timeout cascades).

The async shift is: the producer **deposits work into a durable broker and returns immediately** — it does not wait for the message to be received, processed, or even for a consumer to exist. The three roles are the skeleton of everything that follows: the **producer** creates and hands off the message; the **broker** is the durable intermediary holding it until a consumer is ready; the **consumer** reads and acts on it. Picture a restaurant order rail: the server (producer) clips a ticket to the rail (broker) and walks away; the cook (consumer) pulls it when free. If the cook falls behind, tickets pile up — visible, bounded, a signal (an early taste of **backpressure**) — but the server never freezes waiting at the pass.

What you gain: resilience to downstream outages (messages queue up rather than failing outright), spike smoothing (a burst becomes a growing backlog, not a wave of errors), and independent scaling and deployment of producer and consumer.

The critical caveat: **not everything should be async**. The test is the caller-needs-the-result-now heuristic — does the caller need the answer to continue its own work? A login check, a payment authorization result, a read-for-display query — these need synchronous answers; forcing them async adds complexity with no benefit. Async is for work the producer can genuinely walk away from.

What you give up the moment you go async is **end-to-end observability**. A synchronous call chain is traceable in one glance — a single trace ID, one log line tells the whole story. Once a queue is in the middle, the producer's job ends at deposit; there is no longer a single request you can watch travel start to finish. If the consumer silently fails, the producer never knows unless you build monitoring deliberately (queue depth, consumer lag, correlation IDs — foreshadowing Level 10).

**Prove it:** Take one synchronous call you know (e.g., "checkout calls the email service to send a receipt"). Write a half-page: what breaks when the callee is down/slow under the synchronous design; then rewrite as producer → queue → consumer, stating what improves and the new question that appears ("how do we know the email actually got sent?").

---

## Level 2 — The Producer / Consumer / Broker Triangle

**Capability:** Describe the full lifecycle of one message — publish, durable store, fetch, process, acknowledge — and reason about exactly where a message can be lost or duplicated.

**Concepts in this level's cluster:** acknowledgment (ack/nack); durability/persistence; in-flight message; visibility/lock timeout; redelivery; delivered vs processed; auto-ack vs manual ack; the ack-placement spectrum.

### Teaching

Think of a courier: you hand off a package (publish), the courier doesn't consider it delivered until the recipient signs (acknowledges). Until then, the courier holds a "redelivery slip" and will try again if nobody signs. That slip is the broker's insurance against silent loss — and the cost of that insurance is that packages can be delivered twice if a signature gets lost after the door is opened but before the pen touches paper.

A message moves through five stages. **Publish**: producer hands bytes to the broker and considers its job done — it doesn't wait for a consumer. **Persist**: the broker's most important job — it writes the message to durable storage (often replicated across machines) *before* acking the producer, so a broker crash doesn't lose it. This is what separates a real broker from a shout across a hallway. **Fetch**: the broker delivers (or the consumer polls), and the message becomes **in-flight** — handed to the consumer but not yet confirmed done. The broker starts a **visibility timeout**: if no ack arrives before it expires, the broker assumes the consumer died and redelivers. **Process**: the actual work — invisible to the broker, which only sees the clock, not whether you're mid-database-write or asleep in a loop. **Acknowledge**: the consumer signals "done," the broker deletes/marks the message consumed, and only now is the cycle genuinely complete.

The gap between **delivered and processed** is the single most important idea here. A message can be delivered (handed to the consumer) without being processed (work durably completed) — a crash in between produces either a lost message or a duplicate, depending on ack placement. The **ack** is the broker's *only* signal; it can't peek inside your process. An unacknowledged message isn't a bug — the broker redelivering it is the *feature* that makes the system reliable, because silence is treated as possible failure.

Where you place the ack is your first real design decision. **Ack before work** risks *silent loss*: crash between ack and completion, and the broker has already torn up the slip — no retry, no alarm, just gone. Only justify this when duplicate processing is dramatically worse than loss (rare). **Ack after work** risks *duplicates*: crash between completing work and acking triggers redelivery — this is the standard, expected model under at-least-once delivery. **Auto-ack** (a common client-library default) is a silent trap: it's ack-before-work under the hood, acking the instant the message is handed to your callback, before your handler even runs — always check your library's default.

Durability costs performance (disk writes, replication round-trips) — a real tradeoff, sometimes consciously relaxed for throughput, but that relaxation should be a deliberate choice, not an accident. And queue depth is not just a metric — a queue that only ever grows (producer outpacing consumer) is a diagnosis, the first taste of backpressure, developed fully at Level 8.

**Prove it:** Draw the lifecycle of one message as a sequence diagram (producer, broker, consumer), annotating a crash *before* ack and a crash *after* ack but before the next step — for each, state whether the result is a lost message, a duplicate, or neither.

---

## Level 3 — Queues vs Logs: Two Different Shapes

**Capability:** Articulate the deep structural difference between a queue and a log, and choose correctly between them for a given problem.

**Concepts in this level's cluster:** queue (destructive read); log (append-only, retain-and-replay); offset; retention; replay; fan-out; competing consumers; RabbitMQ, Amazon SQS, Apache Kafka as canonical shapes.

### Teaching

This is the single most clarifying distinction in the whole domain. A **queue** (RabbitMQ, Amazon SQS) is a to-do pile: a message is delivered, processed, acknowledged, and then *gone* — a **destructive read**. Once acked, the queue has no memory of it; you cannot ask "what did we handle last Tuesday?" A **log** (Apache Kafka and similar) is an append-only, ordered, durable sequence that *stays* — consumers don't delete on read, they track their own position (**offset**) and advance it. The data is retained for a **retention window** (time- or size-based) regardless of who has read it.

Picture a to-do pile on a navigator's desk versus a ship's logbook. Crew members tear notes off the pile and throw them away — nobody sees a note twice, nobody can go back. The logbook, by contrast, is never torn up: the first mate and second mate can both open to this morning's entry and read the same words; a week later the captain can rewind to any page.

The consequences cascade directly from this shape difference. **Fan-out is free on a log**: because reading doesn't destroy, many independent consumer groups can read the same stream at their own pace — a search indexer, an audit log, a fraud model, all reading in parallel with zero coordination. On a queue, true fan-out requires explicit duplication machinery (a fanout exchange copying the message into multiple queues). **Replay is possible on a log, impossible on a queue**: if a consumer bug corrupted three weeks of aggregation, a log lets you rewind the offset and reprocess — the data is still there. A queue's messages were acked and destroyed; there's nothing to replay from, so if you might ever need this, that alone should push you toward a log or an explicit archive. **Retention is bounded, not infinite** on a log — after the retention window, records are deleted; a consumer that falls too far behind will find its next-needed offset already gone ("offset out of range"). Neither shape is an infinite archive; genuine long-term storage needs an external archive (object storage, warehouse).

**Competing consumers** — multiple workers sharing load, each job going to exactly one worker — is the native model on a queue: spin up ten workers, the broker distributes automatically. On a log, this requires deliberate design via **consumer groups** (Level 4's subject): naively connecting ten consumers to a log means all ten read everything, which may be fine (independent consumers) or a disaster (workers expected to split tasks).

The workflow: ask whether the message is "work to be done once" (queue) or "a fact others need to know about" (log); ask whether any consumer needs to replay history (if yes, log); count your distinct consumer types (one → queue is simpler; many independent → log is natural). State the shape explicitly *before* picking a product — choosing Kafka or SQS first and discovering the shape mismatch weeks later is the most common failure mode in this domain.

**Prove it:** Write a one-page "shape decision" for two scenarios — e.g., "send each user a welcome email once" and "let analytics, search-indexing, and fraud all react to every order" — picking queue or log for each and justifying via remove-on-read vs retain-and-replay and single- vs many-consumer.

---

## Level 4 — Topics, Partitions, and Consumer Groups

**Capability:** Explain how throughput scales horizontally via partitions, and reason correctly about ordering, hot keys, and consumer-group scaling limits.

**Concepts in this level's cluster:** topic; partition; partition key and hashing; cardinality; hot partition; consumer group; rebalancing; ordering guarantee (within-partition only); fan-out via multiple consumer groups.

### Teaching

A single ordered log can only go as fast as one reader. **Partitions** solve this by splitting a **topic** into independent, ordered sub-streams — each with its own offset sequence starting at 0. The rule everyone eventually trips over: **ordering is guaranteed only within a partition, never across partitions**. If message A lands in partition 0 and message B in partition 1, no mechanism tells a reader "A came first" — the system sacrifices cross-partition ordering to buy parallelism.

Which partition a message lands in is decided by the **partition key**: the broker hashes the key and takes it modulo the partition count. Same key → same hash → same partition, always (while partition count is stable) — this is what preserves per-entity ordering. Choose the key by asking "whose order matters?" — usually a natural entity ID (`order_id`, `user_id`, `device_id`). Key on the wrong thing (a timestamp, an irrelevant field) and you scatter one entity's events across partitions, breaking any state machine that depends on their sequence.

**Cardinality** — the number of distinct values a key can take — determines whether that spreading actually works. A high-cardinality key (a UUID) spreads evenly. A low-cardinality key (a `region` field with ten values on sixteen partitions) leaves partitions permanently empty. The extreme failure is the **hot partition**: one "celebrity" key value (a mega-retailer's `seller_id`) dominates traffic, and that single partition becomes a bottleneck no amount of added consumers can relieve — because by design only one consumer per group reads one partition. Mitigations: **key salting** (append a random suffix to spread the hot key across partitions, sacrificing strict ordering across the salted pieces), **topic isolation** (give the hot entity its own topic), or a **higher-cardinality composite key**. None is free; document the tradeoff you accept.

**Consumer groups** assign work: within a group, each partition is owned by exactly one consumer at a time. Add consumers up to the partition count and parallelism scales linearly; add a fifth consumer to a four-partition topic and it sits **idle** — connected, ready as failover, but processing nothing. This makes partition count a capacity decision you make early and change reluctantly: repartitioning a live topic reroutes keys to different partitions, breaking ordering assumptions and requiring a real migration, not a config tweak. A reasonable heuristic: provision for your anticipated peak parallelism plus headroom, since over-provisioning partitions is cheap and under-provisioning is expensive to fix later.

**Rebalancing** happens whenever group membership changes (a consumer joins, leaves, or crashes) — assignments are revoked and re-derived, causing a brief processing pause. The hidden bite: any in-flight, unacknowledged messages on a revoked partition get redelivered to whoever picks it up next — meaning rebalances routinely cause duplicates, reinforcing why consumers must be built idempotent from day one (Level 6). Finally, **multiple consumer groups can independently read the same topic**, each tracking its own offset — this is fan-out without coordination, the direct payoff of the log shape from Level 3.

**Prove it:** Sketch a topic with 4 partitions and consumer groups of 3, 4, and 6 consumers, labeling exactly which partitions each consumer owns (including idle ones at 6). Pick a partition key for an "order events" stream and describe a hot-key scenario plus its mitigation.

---

## Level 5 — Delivery Semantics and the Exactly-Once Myth

**Capability:** Precisely define at-most-once, at-least-once, and exactly-once; explain why exactly-once delivery across independent systems is provably impossible; and correctly interrogate any vendor's "exactly-once" claim.

**Concepts in this level's cluster:** at-most-once; at-least-once; exactly-once delivery vs exactly-once processing; the two-generals problem / lost-acknowledgment argument; transactional boundary; delivered vs processed (revisited).

### Teaching

Imagine mailing a friend a check and never hearing back. Did it arrive? You can't know — you can only resend (risking a duplicate payment) or not (risking the debt never being settled). There is no third option without your friend proactively confirming receipt through some *other* reliable channel — and that channel has the same uncertainty problem one level down. This is the entire lesson in miniature.

**At-most-once**: delivered zero or one times — never duplicated, but can be silently dropped (no retry). **At-least-once**: delivered one or more times — never lost, but can be duplicated (the sender keeps retrying until acked). **Exactly-once**: delivered precisely once — the dream, and, in the strict sense, impossible to guarantee across independently operating systems connected by an unreliable network.

Why: if a producer sends a message and the acknowledgment is lost in transit, the producer cannot distinguish "never received" from "received, but the ack got lost." It must choose — resend (risking a duplicate if the original *did* arrive) or don't (risking loss if it didn't). No protocol can close this gap without a shared transactional mechanism, and that's the **two-generals problem**: two parties across an unreliable channel can never achieve perfect mutual certainty, because any confirmation message is itself subject to loss.

Because missing work is usually catastrophic (an order that never reaches fulfillment; money that moved but isn't in the ledger) while duplicate work is usually manageable (a competent system can detect and reject a repeat), almost every serious broker — RabbitMQ, SQS, Kafka — defaults to **at-least-once**. At-most-once is reserved for genuinely low-stakes, lossy data (sampled telemetry, live game frames).

The crux is separating **exactly-once delivery** (impossible across systems) from **exactly-once processing** (achievable): make the *effect* of processing happen once, even though the message may arrive more than once. That's idempotency — the subject of Level 6. When a vendor claims "exactly-once," it is almost always scoped to a narrow **transactional boundary** — typically a broker coordinating its own offset commit and output write atomically within its own storage. The moment your consumer steps outside that boundary — calls a payment API, writes to a separate database — you are back to at-least-once, whether the marketing page says so or not. The right reflex to any exactly-once claim: *exactly-once within what boundary, and what happens at its edge?*

The posture that survives contact with reality: **assume duplicates will happen routinely, and design processing logic that doesn't care.** This is simpler and more robust than any attempt to prevent duplicates at the infrastructure level (which usually means brittle, expensive distributed transactions that still fail at their own edges).

**Prove it:** Write a crisp half-page defining all three semantics, walking through the lost-acknowledgment impossibility argument, and restating a real or imagined "exactly-once" product claim as the precisely scoped guarantee it actually is — naming where it ends.

---

## Level 6 — Idempotent Consumers

**Capability:** Design a consumer that processes the same message twice with no harmful effect, using the right dedup mechanism for the situation.

**Concepts in this level's cluster:** idempotency; naturally idempotent vs non-idempotent operations; idempotency key (natural vs synthetic); dedup table; conditional writes (insert-if-not-exists, compare-and-set, unique constraints); check-then-act race; retention/GC window; intent-record pattern for non-transactional side effects.

### Teaching

A subway turnstile with memory: scan a ticket's barcode twice, and the second scan is recognized and becomes a no-op — no double charge, no second ride. A turnstile with no memory would open the gate twice. Your consumers are those turnstiles, and at-least-once delivery guarantees the second scan *will* happen routinely — not as an exotic edge case, but as ordinary production behavior (network hiccups, consumer restarts, rebalances, visibility-timeout expirations).

First, classify the operation. **Naturally idempotent operations** — `UPDATE orders SET status = 'PAID'`, an upsert keyed on a stable ID, a delete-by-ID — produce the same end state no matter how many times they run; if your whole handler is built from these, you're done, just document it. **Non-idempotent operations** — `balance = balance + 50`, `INSERT` without a uniqueness guard, sending an email, charging a card — accumulate damage on replay and require active engineering.

The core move, regardless of implementation, is always: (1) attach a stable unique identifier to the unit of work, (2) remember which identifiers have been processed, (3) check memory before acting and skip if already seen. The **idempotency key** should preferentially be a **natural key** from the business domain (an `order_id`, a `payment_id`) rather than a **synthetic key** (a producer-generated UUID) — because natural keys are semantically meaningful and, critically, must be *stable across retransmits*. A synthetic key that's regenerated on every retry attempt is worthless — the dedup check will never fire because every "duplicate" looks new.

The **dedup table** is the general-purpose mechanism: a table recording processed keys, checked before acting. The check and the insert must happen inside the *same database transaction* as the side effect — checking outside a transaction opens a **check-then-act race**, where two concurrent deliveries both see "not yet processed" and both proceed. A **unique constraint** on the key column is the backstop: even if two transactions race past the check, only one insert succeeds; the other gets a catchable constraint violation. **Conditional writes** — insert-if-not-exists/`ON CONFLICT DO NOTHING`, **compare-and-set** on a version column, unique constraints directly on the target table — often replace a separate dedup table entirely, making the storage layer itself the gatekeeper, which is more robust than any application-level check.

The hard case is **non-transactional side effects** — sending an email, calling a payment gateway — that can't participate in a database transaction (you can't roll back a sent email). The pattern: record intent (a "pending" row) in a transaction, commit, *then* perform the side effect, then confirm (mark it done) in a second transaction. If a crash happens between record and effect, you know on restart the effect wasn't confirmed and can decide case-by-case (check whether the provider offers its own idempotency key — many payment gateways and transactional email providers do). The worst pattern is performing the effect first and recording second — a crash in between leaves an unrecorded success that gets retried into a genuine duplicate.

**Retention** of the dedup store is a business tradeoff disguised as a technical parameter: too short and a legitimately late redelivery (after an extended outage or a manual DLQ replay) slips through unrecognized; too long and storage/query costs climb unbounded. Size the window to the realistic maximum redelivery period plus a safety margin, and garbage-collect (ideally by dropping date-partitioned chunks rather than row-by-row deletes).

**Prove it:** Take one non-idempotent handler (e.g., "charge the customer and email a receipt"), rewrite it idempotent: name the idempotency key, choose a dedup mechanism, show where the check sits relative to the side effect, and state the retention window.

---

## Level 7 — The Outbox/Inbox Pattern and Dual-Write

**Capability:** Identify and solve the dual-write problem using the transactional outbox pattern, and explain why the consumer still needs its own dedup step.

**Concepts in this level's cluster:** dual-write problem; two-phase commit (and why it's avoided); transactional outbox; outbox table; message relay (polling vs Change Data Capture); inbox pattern; atomic local transaction; at-least-once relay.

### Teaching

The bug that bites every event-driven service eventually: a handler updates its database *and* publishes a message — two separate systems, two separate operations, no shared transaction. Picture an accountant who records an invoice in the ledger, then walks to mail a letter about it, and faints halfway there: the ledger says the debt exists but the client never got notified. Faint before writing the ledger entry instead, and the client gets billed for something your own records don't show. A crash between the two writes leaves the world in one of two corrupted states: the DB changed but the event never went out, or the event went out but the DB transaction rolled back.

You genuinely cannot span a local database commit and a remote broker publish in one atomic transaction without a distributed coordination protocol like **two-phase commit** — and 2PC is largely avoided in modern systems because it's slow (locks held across systems for the protocol's duration), fragile (a crashed coordinator can leave both sides blocked indefinitely), and most brokers don't implement the required protocol anyway. The honest conclusion: this is genuinely impossible to solve by coordinating two systems directly — you have to reframe the problem.

The **transactional outbox** reframes it by refusing to touch two systems at all. Add an `outbox` table to the *same database* as your business data. In the *same local transaction* that writes the business change, insert the would-be event as a row in the outbox. That commit is atomic by ordinary ACID guarantees — either both rows land or neither does. You've converted an impossible distributed-transaction problem into a solved local-transaction problem. Typical outbox columns: `id` (the message's idempotency key downstream), `aggregate_type`/`aggregate_id`, `event_type`, `payload`, `created_at`, `sent_at` (null until published), and optionally a `sequence` for per-aggregate ordering.

A separate **relay** process reads unsent outbox rows and actually publishes them, marking each `sent_at` only upon confirmed broker acknowledgment — never speculatively. Two flavors: a **polling publisher** (simple, portable, latency bounded by poll interval, modest continuous DB load) or **Change Data Capture (CDC)**, which tails the database's own transaction log for lower latency but couples you to the outbox table's schema — a later column rename can silently break the CDC pipeline unless coordinated. The relay can crash and retry freely, which means publication is **at-least-once by design** — a feature, not a flaw, but it means duplicates *will* reach consumers.

That's why the **inbox pattern** is the mirror-image, consumer-side complement: the consumer records the incoming message's ID in an inbox table (via `ON CONFLICT DO NOTHING` or equivalent) in the same transaction as the business logic it triggers — the same idempotency machinery from Level 6, now given its outbox-adjacent name. Together: one atomic local transaction records both the business change and the intent to publish; the relay is a retryable at-least-once loop; the consumer's inbox absorbs the resulting duplicates. Each piece is individually tractable; the composition is correct end to end.

**Prove it:** Design an outbox for one write path (e.g., "place order" must reliably emit `OrderPlaced"). Specify the outbox table columns, the single local transaction, the relay mechanism and how it marks rows sent, and explain why the consumer still needs an inbox despite all this care.

---

## Level 8 — Dead-Letter Queues, Retries, and Backpressure

**Capability:** Design the full failure-handling envelope around a consumer: retry policy, DLQ trigger and metadata, alert/replay procedure, and backpressure stance.

**Concepts in this level's cluster:** transient vs permanent (poison) failure; exponential backoff; jitter (thundering herd); dead-letter queue (DLQ); redrive/replay; head-of-line blocking; bounded queue; load shedding vs slowing producers vs buffering; prefetch; concurrency limit.

### Teaching

A returns desk at a busy store: a payment terminal glitch is a **transient failure** — wait a beat and retry, it'll probably clear. A receipt for a product discontinued three years ago is a **permanent/poison failure** — no amount of retrying will make it processable, and it must be set aside (not looped on) so it doesn't block the forty customers behind it. When the line itself is overwhelmed, you need an explicit policy — close the door, ask people to slow down, or open more chairs — never "ignore it and hope."

**Retry** must never be immediate-and-unbounded. **Exponential backoff** widens the wait between attempts (1s, 2s, 4s, 8s… up to a ceiling), giving a struggling dependency progressively more room to recover. But backoff alone creates a **thundering herd**: if a dependency dies and every consumer independently computes the same backoff schedule, they all retry in lockstep and re-slam the dependency the instant it limps back up. **Jitter** — randomizing the actual wait within the backoff window (`random(0, min(cap, base * 2^attempt))`) — spreads retries into a trickle instead of a synchronized wave. This is not optional cosmetics; skipping it is a routine cause of "recovers, then immediately dies again" incidents.

Retries must be **bounded** — a finite max-attempt count, after which the message is routed to a **dead-letter queue (DLQ)**. The DLQ is a quarantine, not a graveyard: it needs an alert (non-zero depth should page someone, not sit silently), rich metadata (original payload verbatim, the error and stack trace, attempt count, timestamps, source location, correlation ID — enough for an engineer to reproduce the failure without guesswork), and a disciplined process: inspect → root-cause → **fix the underlying cause first** → only then **redrive/replay** the dead-lettered messages. Replaying before fixing just recycles the same failures back into the DLQ.

In an ordered system (a Kafka partition, a strictly-ordered queue), a single poison message at the head causes **head-of-line blocking** — everything behind it stalls, even messages that would succeed — which is why bounding retries and moving to a DLQ matters more urgently in ordered systems than unordered ones.

The tie-back to Level 6 is load-bearing: **every retry is a potential duplicate delivery.** Retries are only safe on an idempotent consumer. Add a retry policy to a non-idempotent handler and you haven't reduced failures — you've multiplied them, silently, because the consumer appears to succeed each time while corrupting data underneath.

**Backpressure** addresses the case where the consumer is simply too slow, and messages pile up. An **unbounded queue** doesn't solve this — it just relocates the eventual crash (OOM, disk exhaustion) to a worse moment. A **bounded queue** forces an honest, deliberate choice for what happens when full: **load shedding** (reject/drop new messages — fast, lossy, appropriate when freshness beats completeness), **slowing producers** (signal upstream to back off — correct when no work should be lost, but requires producer cooperation), or **buffering** (absorb transient spikes up to a limit — not a fix for a sustained throughput deficit). Real systems often combine all three at increasing saturation. On the consumer side, **prefetch** (how many unacked messages the broker hands over at once) and **bounded concurrency** (how many messages a consumer processes in parallel) are the tuning knobs that make a precise, capacity-planning-ready claim possible: "at most N in flight, at most M concurrent."

**Prove it:** Design the full failure envelope for one consumer: retry policy (max attempts, backoff curve, jitter), the DLQ trigger and its metadata, the alert and replay procedure, and the backpressure stance (bounded queue size, prefetch/concurrency limit, and which saturation response you choose and why).

---

## Level 9 — Event Schemas, Versioning, and Events vs Commands

**Capability:** Govern the contract layer of an event-driven system over time — distinguish events from commands, evolve schemas without breaking consumers, and stage breaking changes safely.

**Concepts in this level's cluster:** event vs command; schema; additive change; backward vs forward compatibility; schema registry (and compatibility modes); staged breaking-change rollout (dual-publish); thin vs fat events; event ownership.

### Teaching

Infrastructure rarely kills these systems — **schema rot** does. Think of a schema as a legal contract every consumer has "signed" the moment they deployed code parsing it; you can't quietly rewrite a clause after the fact, because consumers deploy on their own uncoordinated schedules, and the queue will happily keep delivering old-shaped or new-shaped messages to whoever's listening, forever.

**Events vs commands** is the first distinction, and mislabeling one as the other quietly corrupts your coupling model. An **event** is a fact about the past (`OrderPlaced`, `PaymentReceived`) — the producer doesn't know or care who consumes it; new consumers can subscribe without the producer changing anything; the coupling is inverted (consumers depend on the producer, never the reverse). A **command** (`PlaceOrder`, `ProcessRefund`) is an instruction directed at one specific executor — explicit, directional coupling, which is fine as long as you're honest that it's there. The practical test: *does the producer care who processes this and whether they succeed?* If yes, it's a command; if the producer would be equally happy with zero or ten consumers, it's an event.

Because you can never redeploy all consumers simultaneously, schemas must evolve without breaking readers. The **additive-only rule**: add new fields as optional with sensible defaults; never remove, rename, or repurpose an existing field's meaning, never change its type. This buys **backward compatibility** (new schema readable by old consumer code) and **forward compatibility** (old schema readable by new consumer code) simultaneously — both matter because you cannot guarantee deployment order across teams.

A **schema registry** enforces these rules mechanically at publish time — a producer submits its schema, the registry checks compatibility (modes: Backward, Forward, Full, or None) against the prior version, and rejects the publish before any consumer ever sees a broken message. This pushes the error to the cheapest possible moment — deploy time for the producer — rather than the most expensive (a consumer crashing in production, far from the source of the mistake).

When an additive change genuinely isn't enough (a truly confusing field name, an unavoidable structural change), the answer is never a flag-day cutover. It's a **staged migration**: publish a new schema version (`v2`) *alongside* the untouched old one; enter a **dual-publish** window where both are emitted simultaneously; let consumer teams migrate to `v2` at their own pace over days or weeks; once all consumers confirm migration, stop publishing `v1`; wait out the retention window; retire `v1` from the registry (archived, not deleted, for audit).

A related, orthogonal design axis is **thin vs fat events**. A **thin event** carries just an identifying reference (an ID); consumers fetch current state themselves — small payloads, always-current data, but couples consumers to your API and risks a thundering herd of callbacks plus staleness in the gap between event and fetch. A **fat event** carries the full payload as a snapshot at event time — self-contained, replay-friendly (a year-old event still has the state it had then), but larger and risks leaking your internal data model into a public contract if you're not deliberate about which fields to include. Choose per stream, and when going fat, design the payload as a genuine public API — domain fields, not database column names — so an internal refactor doesn't ripple out to every consumer.

Finally, **event ownership**: exactly one team owns a given stream's schema and its evolution. Without a clear owner, schemas drift — multiple teams add incompatible fields, nobody removes deprecated ones because nobody knows who depends on them.

**Prove it:** Pick one event (e.g., `OrderPlaced`), write its v1 schema, then specify three changes — one safe additive change, one breaking change staged as v2 alongside v1, and a thin-vs-fat decision with coupling/staleness reasoning. State the compatibility rules a registry should enforce for this stream.

---

## Level 10 — Designing and Defending the Eventual-Consistency Tradeoff

**Capability:** Architect a non-trivial event-driven system end to end and honestly defend its hardest cost — that you've traded a legible synchronous world for one that's eventually consistent and far harder to debug — while knowing when *not* to go async at all.

**Concepts in this level's cluster:** eventual consistency vs strong consistency; read-your-own-writes; optimistic UI; lost call stack; correlation ID; distributed tracing (span/trace); provenance/observability; saga; choreography vs orchestration; knowing when to stay synchronous.

### Teaching

This final level isn't a new technique — it's composing everything below into one coherent design and being honest about the bill. Imagine a company that outgrew a single hallway (walk to Legal, wait, get the answer, done — one clear traceable path) into a city of independent couriers (drop an envelope, a courier ferries it across town, Legal processes it whenever it gets there). The city scales and survives outages beautifully. But you can no longer point to one hallway and watch an envelope travel start to finish — you have to stitch together fragments from many logs across time and space.

**What event-driven buys you** (recap, now load-bearing): temporal decoupling (availability becomes an individual property, not a joint one), resilience through buffering (spikes become backlog, not crashes), independent scaling, and cheap fan-out. **What it costs**: strong consistency becomes **eventual consistency** — different parts of the system will converge to the same state given enough time, but may be temporarily inconsistent right now. This is not abstract; it produces concrete UX bugs. **Read-your-own-writes**: a user changes their email, gets redirected to a profile page reading from a lagging replica, sees the old value, assumes the change failed, and resubmits — creating a duplicate event your idempotency layer now has to absorb. Mitigations are design decisions, not patches: **optimistic UI** (show the desired state immediately, roll back on failure), an honest pending-state screen ("your order is being confirmed") rather than lying with stale data, version/etag checks, or routing that user's reads to the primary for a brief window post-write.

The other half of the bill is the **lost call stack**. A synchronous system's single stack trace captures the complete causal history of a request. An event-driven request is scattered across producers, brokers, and consumers, over time — there's no single trace to read. The mature response is to design provenance in from the start, not bolt it on after an incident makes the gap painfully obvious (provenance is much harder to retrofit across a dozen already-running services than to build in from day one). **Correlation IDs** stamped at the point of request entry and propagated onto every downstream message and log line let you reconstruct "what happened to order 12345" from fragments. **Distributed tracing** builds a **trace** out of individual **spans** (one unit of work each — one handler invocation, one message processed) linked by parent references into a timeline; the W3C TraceContext standard is the common propagation mechanism. Structured logging with consistent required fields (correlation ID, message ID, topic, outcome) is the raw material underneath both.

The deepest master skill is **knowing when not to go async**. When the caller genuinely needs the result to proceed (a payment authorization — the checkout page can't say "we'll let you know"), when the latency budget is tight and the call is simple (a fast account-tier lookup), when failing loudly and immediately matters more than buffering (safety-critical commands), or when the operational complexity of a broker, schema registry, and DLQ machinery simply isn't justified by the traffic scale — the right answer is a plain synchronous call, and saying so plainly in a design review is senior judgment, not timidity.

Composing the whole guide: choose shape (queue vs log) per stream first; choose partition keys before partition counts; pick delivery semantics honestly (at-least-once plus idempotency is the default); back every at-least-once consumer with real idempotency; protect every dual-write with an outbox; wrap every consumer in a full failure envelope (retries, DLQ, backpressure); govern every schema in a registry with additive-only discipline; and stamp provenance on everything from day one. A skeptical principal engineer will ask concrete questions — "how is this simpler than an HTTP call?" (it isn't; it's more resilient, and the requirements have to justify the overhead), "how eventually consistent, with what SLA?" (answer with real numbers: normal-load lag, peak-load lag, failure-mode lag), and "under what conditions would you reverse this?" (a good answer names observable thresholds — consumer lag exceeding an SLA, DLQ rate crossing a percentage, team operational burden outweighing traffic scale — not vague hand-waving). Naming those reversal conditions, and including at least one deliberately synchronous boundary with its reasoning, is what separates a master's design from someone who learned a pattern and applies it everywhere.

**Prove it:** Produce an end-to-end design dossier for a non-trivial event-driven system: the queue-vs-log choice per stream, partition keys and ordering needs, delivery semantics and idempotency scheme, the outbox/inbox plan, the DLQ/retry/backpressure envelope, event schemas with a versioning policy, and a candid "What this costs us" section covering the concrete eventual-consistency UX impacts, the lost-call-stack debugging plan (correlation IDs, tracing), and at least one place you deliberately chose a synchronous call instead — with reasoning a reviewer could challenge.

---

## Glossary

- **Acknowledgment (ack/nack):** Signal from consumer to broker confirming successful processing (ack) or failure requiring redelivery (nack).
- **Additive change:** A schema change that only adds optional fields, leaving existing ones intact — safe in both compatibility directions.
- **Amazon SQS:** Managed cloud queue; at-least-once delivery, optional FIFO, DLQ integration; consumers poll.
- **Apache Kafka:** Distributed append-only log platform; topics divided into partitions; consumers track offsets and can replay.
- **At-least-once / At-most-once / Exactly-once:** The three delivery guarantees — respectively "one or more," "zero or one," and (mostly mythical across systems) "exactly one."
- **Atomic local transaction:** A single database transaction committing multiple writes as all-or-nothing — the mechanism behind the transactional outbox.
- **Auto-ack vs manual ack:** Auto-ack fires the moment a message is handed to the consumer (risky, ack-before-work); manual ack is explicit and safer.
- **Asynchronous / Synchronous:** Deposit-and-continue vs call-and-block communication styles.
- **Backpressure:** Mechanism by which a saturated system signals upstream to slow down, preventing unbounded queue growth.
- **Backward / Forward compatibility:** New schema readable by old consumers / old schema readable by new consumers.
- **Bounded queue:** A queue with a fixed max capacity, forcing an explicit saturation policy.
- **Breaking change:** A schema change (removal, rename, type change) that can break existing consumers.
- **Broker:** The durable middleware holding messages between producer and consumer.
- **Cardinality:** Number of distinct values a partition key can take; determines even load distribution.
- **Change Data Capture (CDC):** Tailing a database's transaction log to emit row-change events, an alternative outbox-relay mechanism.
- **Check-then-act race:** Concurrency bug where checking and acting are non-atomic, letting two processes both proceed.
- **Choreography vs orchestration:** Event-reactive services with no central director vs a coordinator directing each step.
- **Command:** A message instructing one specific recipient to act (imperative, directional coupling).
- **Compare-and-set (CAS):** Atomic write that succeeds only if current value matches expectation.
- **Competing consumers:** Multiple consumers drawing from the same queue/partition, each message going to exactly one.
- **Concurrency limit:** Cap on simultaneous message processing per consumer.
- **Conditional write:** A write that succeeds only under a stated precondition (insert-if-not-exists, CAS).
- **Consumer / Producer:** The processes reading/writing messages, respectively.
- **Consumer group:** Named set of consumers collectively reading a topic; each partition assigned to one member.
- **Correlation ID:** Unique ID propagated across a request's downstream messages/logs for tracing.
- **Dead-letter queue (DLQ):** Holding queue for messages that exhausted retries; a human-inspectable quarantine.
- **Dedup table:** Table recording processed idempotency keys for skip-on-repeat logic.
- **Delivered vs processed:** Reaching the consumer vs the work actually completing durably.
- **Distributed tracing:** Following one logical request across services via linked spans forming a trace.
- **Dual-publish:** Publishing both old and new schema versions during a migration window.
- **Dual-write problem:** The impossibility of atomically updating a DB and publishing to a broker as one operation.
- **Durability/persistence:** Surviving a crash because data was committed to stable (often replicated) storage.
- **Event:** A fact about the past, broadcast with no specific intended recipient.
- **Event ownership:** One team as the authoritative owner of an event type's schema and evolution.
- **Eventual consistency:** Convergence to the same state over time, with possible temporary disagreement.
- **Exactly-once delivery vs processing:** The impossible network-level guarantee vs the achievable consumer-side outcome (via idempotency).
- **Exponential backoff / Jitter:** Growing retry delays / randomizing them to avoid synchronized retry storms.
- **Fan-out:** One message reaching multiple consumers/queues.
- **Fat event / Thin event:** Full-payload event vs ID-only reference requiring a follow-up fetch.
- **Fire-and-forget:** Producer sends with no delivery confirmation mechanism (at-most-once).
- **Hot partition:** A partition overloaded because many keys hash to it or one celebrity key dominates.
- **Idempotency / Idempotency key:** An operation safe to repeat / the stable ID used to detect repeats.
- **In-flight message:** Delivered but not yet acknowledged; at risk of redelivery.
- **Inbox pattern:** Consumer-side mirror of the outbox — recording processed message IDs to dedup.
- **Jitter:** (see Exponential backoff) — randomness preventing thundering herds.
- **Load shedding:** Dropping/rejecting work when saturated, rather than queuing indefinitely.
- **Log:** Append-only, offset-tracked, retain-and-replay data structure (contrast: queue).
- **Lost call stack:** The absence of a single traceable call chain in async systems; replaced by correlation IDs/tracing.
- **Message relay:** Background process publishing outbox rows to the broker and marking them sent.
- **Natural vs synthetic key:** Business-derived idempotency key vs a generated one; natural keys survive retries better.
- **Network partition:** Communication failure between nodes; central to the two-generals impossibility result.
- **Observability / Provenance:** Inferring system state from outputs; recorded lineage of an event's origin and path.
- **Offset:** Position marker within a log partition that a consumer tracks and advances.
- **Optimistic UI:** Showing expected results immediately, reconciling with the server's actual response later.
- **Ordering guarantee:** Holds within a partition only, never across partitions.
- **Outbox table:** Table storing messages-to-be-published, written in the same transaction as business data.
- **Partition / Partition key:** A topic's independent ordered sub-stream / the value that routes a message to one.
- **Permanent (poison) message:** A message that will never succeed regardless of retries; must be dead-lettered.
- **Polling publisher:** A relay that periodically queries the outbox table for unsent rows.
- **Prefetch:** How many unacked messages the broker hands a consumer at once.
- **Producer:** The service creating and publishing messages.
- **Provenance:** (see Observability above.)
- **Queue:** Destructive-read data structure — a message vanishes once acked (contrast: log).
- **RabbitMQ:** Widely used AMQP-based message broker implementing queue semantics.
- **Read-your-own-writes:** The expectation that a client's own subsequent read reflects its own prior write.
- **Rebalancing:** Reassigning partition ownership among consumers when group membership changes.
- **Redelivery:** Broker resending a message after a missed ack or expired visibility timeout.
- **Redrive / Replay:** Moving DLQ messages back for reprocessing / resetting a log offset to reprocess history.
- **Retention:** How long a broker retains messages (removed on ack for queues; time/size window for logs).
- **Saga:** Managing a long-running distributed transaction via a sequence of local transactions and compensations.
- **Schema / Schema evolution / Schema registry:** The formal message contract / its controlled change over time / the service enforcing compatibility on publish.
- **Serialization format:** The encoding (JSON, Avro, Protobuf, etc.) used to transmit/store a message.
- **Span / Trace:** One timed unit of work / the complete linked set of spans for one logical request.
- **Strong consistency:** Every read reflects the latest write, as if on a single node.
- **Temporal (time) coupling:** The requirement that both parties in a synchronous call be alive at the same instant.
- **Thin event:** (see Fat event above.)
- **Thundering herd:** Synchronized surge of retries/reconnects overwhelming a recovering dependency.
- **Topic:** A named logical stream backed by one or more partitions.
- **Transactional boundary:** The scope of systems participating in one atomic transaction.
- **Transactional outbox:** The pattern solving dual-write by writing the message intent inside the local business transaction.
- **Transient failure:** A temporary, self-correcting failure that justifies retry.
- **Two-generals problem:** The proof that guaranteed mutual agreement over an unreliable channel is impossible.
- **Unique constraint:** A DB-level rule rejecting duplicate values, used as an idempotency backstop.
- **Upsert:** Insert-or-update executed atomically, often naturally idempotent when keyed on a stable ID.
- **Versioning:** Assigning identifiers to schema versions so producers/consumers know which contract they speak.
