# Event-Driven Architecture — The Route Up

> Ten rungs from "what is an event" to architect-level judgment about async correctness.

- [Rubric](./rubric.md)
- [Concepts](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-Level Lesson](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|---|---|
| 1 | [Events vs Commands](./lessons/L01-events-vs-commands.md) | Facts vs orders, and why that split decouples systems differently |
| 2 | [The Log: Kafka Mechanics](./lessons/L02-the-log-kafka-mechanics.md) | Topics, partitions, offsets, consumer groups as the substrate |
| 3 | [Delivery Guarantees and the Exactly-Once Myth](./lessons/L03-delivery-guarantees.md) | Why at-least-once + idempotency is the only honest contract |
| 4 | [Idempotency Keys and the Idempotent Consumer](./lessons/L04-idempotent-consumer.md) | Designing handlers that shrug off duplicate delivery |
| 5 | [The Transactional Outbox and CDC](./lessons/L05-outbox-and-cdc.md) | Solving the dual-write problem reliably |
| 6 | [Ordering Guarantees and Their Limits](./lessons/L06-ordering-limits.md) | What ordering you actually get, and how to design around the rest |
| 7 | [Poison Pills, Retries, and DLQs](./lessons/L07-poison-pills-and-dlqs.md) | Failure lanes that keep one bad message from blocking everyone |
| 8 | [Sagas: Choreography, Orchestration, Compensation](./lessons/L08-sagas-and-compensation.md) | Replacing distributed transactions with local ones plus apologies |
| 9 | [Event Sourcing vs Event-Carried State Transfer](./lessons/L09-event-sourcing-vs-state-transfer.md) | The spectrum of how consumers learn state, and its costs |
| 10 | [Schema Evolution and Architect Judgment](./lessons/L10-schema-evolution-and-judgment.md) | Treating events as public contracts, and knowing when not to use them |
