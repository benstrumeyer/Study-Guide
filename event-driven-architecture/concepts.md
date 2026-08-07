# Event-Driven Architecture — The Route Up

> Ten rungs from "what is an event" to architect-level judgment about async correctness. Transport (brokers, protocols, throughput) lives in the message-queues guide; this ladder is about **staying correct** when everything is asynchronous, retried, and out of order. Canon: Kleppmann, *Designing Data-Intensive Applications* ch. 11; Richardson, *Microservices Patterns*.

Each rung assumes only the rungs below it. Read the lesson, produce the artifact, self-check against the rubric, then climb.

---

## Rung 1 — Facts vs Orders
**Cluster:** what event-driven architecture is; events vs commands vs queries; messages as the unit of communication; event notification as the entry-level pattern; coupling — why "I announce what happened" decouples differently than "I tell you what to do"; producers, consumers, brokers at the vocabulary level.

**Handle:** *An event is a fact about the past; a command is an order about the future. Facts can have any number of listeners — orders need exactly one owner.*

Lesson: [L01 — Events vs Commands](./lessons/L01-events-vs-commands.md)

## Rung 2 — The Log
**Cluster:** Kafka-style log mechanics as the substrate everything else stands on: topics as append-only logs; partitions; offsets; consumer groups and rebalancing; committed offsets vs current position; retention vs log compaction and tombstones; why a log is not a queue (reading doesn't delete).

**Handle:** *A topic is a book that only grows: partitions are chapters, offsets are page numbers, and each consumer group keeps its own bookmark.*

Lesson: [L02 — The Log: Kafka Mechanics](./lessons/L02-the-log-kafka-mechanics.md)

## Rung 3 — Delivery Truths
**Cluster:** at-most-once, at-least-once, exactly-once as *delivery* semantics; the crash-between-process-and-ack window that makes duplicates inevitable; why exactly-once delivery across independent systems is a myth; what "exactly-once" actually means in Kafka's transactions (effectively-once within the Kafka-to-Kafka boundary); the honest contract: at-least-once delivery + idempotent processing = effectively-once outcomes.

**Handle:** *You can't have exactly-once delivery; you can only fake it — with at-least-once delivery plus a consumer that doesn't care about duplicates.*

Lesson: [L03 — Delivery Guarantees and the Exactly-Once Myth](./lessons/L03-delivery-guarantees.md)

## Rung 4 — The Idempotent Consumer
**Cluster:** idempotency as a property of the *handler*, not the transport; natural idempotency (set-to-value) vs manufactured idempotency (dedup); idempotency keys — who mints them, what scope they cover; the processed-messages table and why the dedup check and the business write must commit in the same local transaction; TTLs on dedup state; idempotency at the edges (payment APIs, email).

**Handle:** *Design every consumer so being told the same fact twice changes nothing — the second delivery should bounce off.*

Lesson: [L04 — Idempotency Keys and the Idempotent Consumer](./lessons/L04-idempotent-consumer.md)

## Rung 5 — Atomic Handoff
**Cluster:** the dual-write problem — updating your database and publishing an event are two systems, and no ordering of the two is safe; the transactional outbox pattern (outbox table written in the same local transaction, relay publishes later, at-least-once by design); polling relay vs log tailing; CDC qualitatively — Debezium-style tools reading the database's write-ahead log so committed changes *become* the event stream; outbox vs raw table-level CDC as the contract.

**Handle:** *Never write to two systems and hope. Write once — to your database — and let something reliable copy the fact out afterward.*

Lesson: [L05 — The Transactional Outbox and CDC](./lessons/L05-outbox-and-cdc.md)

## Rung 6 — Order and Its Limits
**Cluster:** what ordering is actually guaranteed (within one partition) and what is not (across partitions, topics, or after DLQ detours); partition keys as the ordering lever — same key, same partition, same order; choosing keys for real domains and the hot-partition tax; what rebalancing and repartitioning do to your assumptions; consumers that tolerate disorder: version/sequence numbers, last-write-wins on versions, buffering, commutative event design.

**Handle:** *Ordering is a per-key promise, not a global one — pick the key that carries the ordering your domain actually needs, and design consumers to shrug at everything else.*

Lesson: [L06 — Ordering Guarantees and Their Limits](./lessons/L06-ordering-limits.md)

## Rung 7 — Failure Lanes
**Cluster:** poison pills — messages that fail deterministically forever; head-of-line blocking when a partition retries one message in place; retry taxonomy (transient vs permanent failures, in-place retry vs retry topics with backoff); dead letter queues — what metadata a dead-lettered message must carry (source, offset, error, attempt count) to be diagnosed and replayed; the ordering cost of sidelining one message while its successors proceed; alerting on DLQ depth.

**Handle:** *Give every message two exits: the happy path and a well-lit failure lane. A message with nowhere to fail *to* will block everyone behind it.*

Lesson: [L07 — Poison Pills, Retries, and DLQs](./lessons/L07-poison-pills-and-dlqs.md)

## Rung 8 — Sagas
**Cluster:** why distributed transactions (2PC) don't survive contact with services; sagas — a sequence of local transactions, each publishing the trigger for the next; compensating transactions and why compensation is a new forward action, not a rollback; choreography (each service reacts to events, no coordinator) vs orchestration (a central state machine issues commands) and the trade — coupling and visibility vs single-point complexity; pivot steps and non-compensatable actions; countermeasures for saga anomalies (semantic locks, commutative updates, re-reads).

**Handle:** *A saga trades one big transaction for a chain of small ones plus an apology plan — and you must write the apologies before you ship the chain.*

Lesson: [L08 — Sagas: Choreography, Orchestration, Compensation](./lessons/L08-sagas-and-compensation.md)

## Rung 9 — Two Ways to Share State
**Cluster:** the spectrum of "how consumers learn state": event notification (thin event, call back for details) vs event-carried state transfer (fat event, consumers keep local replicas) vs event sourcing (the log *is* the truth; current state is a fold over events); projections and read models; replay, snapshots, and aggregate rehydration; eventual consistency of replicas; the honest costs of event sourcing — evolving an immutable history, replay time, ad-hoc queries — and why most systems want state transfer, not sourcing.

**Handle:** *Notification says "something happened, come look"; state transfer says "here's everything you need"; event sourcing says "the happenings ARE the database." Each step buys autonomy and pays in consistency.*

Lesson: [L09 — Event Sourcing vs Event-Carried State Transfer](./lessons/L09-event-sourcing-vs-state-transfer.md)

## Rung 10 — Contracts and Judgment
**Cluster:** events as published contracts; schema evolution — backward vs forward vs full compatibility, and which changes are safe when consumers deploy before or after producers; schema registries as the enforcement point; expand-migrate-contract for events; versioning strategies (new fields with defaults, upcasting, new topic versions); reviewing an event-driven design for the classic defects (hidden dual-writes, non-idempotent handlers, cross-partition ordering assumptions, compensation gaps); and the architect's veto — recognizing when synchronous calls or a shared database are the simpler correct answer.

**Handle:** *An event schema is an API you published to consumers you can't see and can't redeploy — evolve it like a public contract, and reach for events only when the decoupling is worth that contract.*

Lesson: [L10 — Schema Evolution and Architect Judgment](./lessons/L10-schema-evolution-and-judgment.md)
