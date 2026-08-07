# Event-Driven Architecture — Rate Yourself 1-10

> Read each level top to bottom. Your level is the **highest one where every descriptor is true without looking anything up**. Be honest — the ladder only works if you start on the right rung. This guide covers the *correctness* side of async (the message-queues guide covers transport).

## Level 1 — Facts vs Orders
- You can explain the difference between an event ("OrderPlaced" — a fact about the past) and a command ("PlaceOrder" — a request to do something) without conflating them.
- You can say in one sentence why a service emitting events is more loosely coupled than a service calling another service's API.
- You can name one real system you've touched that publishes or consumes messages, even if you've never written a producer or consumer yourself.

## Level 2 — The Log
- You can sketch a Kafka-style topic as an append-only log split into partitions, and explain what an offset is.
- You can explain what a consumer group is and what happens when you add a second consumer to a group on a 4-partition topic.
- You can say what log compaction keeps and what it throws away, and why a compacted topic is not a full history.

## Level 3 — Delivery Truths
- You can define at-most-once, at-least-once, and exactly-once *delivery*, and state which one real systems actually give you end-to-end (at-least-once) and why.
- You can explain why "exactly-once" marketing claims usually mean "effectively-once processing inside one system's boundary," not exactly-once delivery across systems.
- You can walk through the specific failure (consumer crashes after processing but before committing its offset) that makes duplicates unavoidable.

## Level 4 — The Idempotent Consumer
- You can design a consumer that survives redelivery: you can explain idempotency keys, where they come from, and where the dedup record must be stored relative to the side effect.
- You can spot non-idempotent handlers on sight ("increment balance", "send email", "append row") and say how you'd make each safe.
- You know why storing "processed message IDs" in a separate store from the business write reintroduces the very race you were fixing.

## Level 5 — Atomic Handoff
- You can explain the dual-write problem (write to DB *and* publish to broker — one can fail) and why "publish inside the transaction" or "publish then write" both break.
- You can describe the transactional outbox pattern end to end: outbox table, same-transaction insert, relay, at-least-once publish.
- You can explain qualitatively how CDC tools like Debezium tail the database's write-ahead log to turn committed rows into events, and when you'd pick CDC over a polling relay.

## Level 6 — Order and Its Limits
- You can state exactly what ordering Kafka guarantees (within a partition, per producer) and everything it does not (across partitions, across topics, across retries with multiple in-flight batches).
- You can choose a partition key for a real domain (per-order, per-customer) and explain the hot-partition and repartitioning consequences of that choice.
- You can describe at least one strategy for a consumer that receives events out of order (version numbers, buffering, designing events to commute).

## Level 7 — Failure Lanes
- You can explain what a poison pill is and why naive retry on one halts an entire partition (head-of-line blocking).
- You can design a retry policy with backoff and a dead letter queue, and say what metadata a DLQ'd message must carry to be diagnosable and replayable.
- You have an answer for "what happens to ordering when one message goes to the DLQ and its successors don't?" — and you know it's a trade, not a free fix.

## Level 8 — Sagas
- You can explain why 2PC across services is a dead end and how a saga replaces one distributed transaction with a sequence of local transactions plus compensations.
- You can design both a choreographed saga (events, no coordinator) and an orchestrated saga (central state machine) for the same flow, and argue when each wins.
- You can explain why compensation is not rollback (the email was sent; you can only send a correction) and identify the steps in a flow that cannot be compensated.

## Level 9 — Two Ways to Share State
- You can contrast event-carried state transfer (fat events, consumers keep local replicas) with event notification (thin events, consumers call back) and with event sourcing (the event log *is* the source of truth), and place a real system in the right bucket.
- You can explain projections/read models and what replaying an event-sourced aggregate actually involves, including why snapshots exist.
- You can articulate the real costs of event sourcing (schema evolution over an immutable log, replay time, querying) well enough to have talked someone out of it at least once — or know you could.

## Level 10 — Contracts and Judgment
- You can run schema evolution for events in production: backward vs forward compatibility, what a schema registry enforces, and which changes are safe when consumers deploy before or after producers.
- You can review a proposed event-driven design and find the dual-writes, the non-idempotent consumers, the ordering assumptions that break under rebalancing, and the saga steps with no compensation — from the diagram, before any code exists.
- You can argue *against* event-driven architecture for a given problem — you know when a synchronous call or a shared database is the simpler, more correct choice, and you can defend that to a room that wants Kafka.
