# Message Queues & Event-Driven Architecture — Decoupling Systems in Time

> &gt; From "why not just call the other service?" to architecting an event-driven system and honestly defending what eventual consistency costs you.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: why async at all](./lessons/L01-why-async-at-all.md)
- [L02: the producer / consumer / broker triangle](./lessons/L02-producer-consumer-broker-triangle.md)
- [L03: queues vs logs — two different shapes](./lessons/L03-queues-vs-logs.md)
- [L04: topics, partitions, and consumer groups](./lessons/L04-topics-partitions-consumer-groups.md)
- [L05: delivery semantics and the exactly-once myth](./lessons/L05-delivery-semantics-exactly-once-myth.md)
- [L06: idempotent consumers](./lessons/L06-idempotent-consumers.md)
- [L07: the outbox / inbox pattern and dual-write](./lessons/L07-outbox-inbox-dual-write.md)
- [L08: dead-letter queues, retries, and backpressure](./lessons/L08-dlq-retries-backpressure.md)
- [L09: event schemas, versioning, and events vs commands](./lessons/L09-event-schemas-versioning-events-vs-commands.md)
- [L10: designing — and defending — the eventual-consistency tradeoff](./lessons/L10-eventual-consistency-tradeoff.md)