# Distributed Systems Fundamentals — When the Network Stops Being Invisible

> > The network is unreliable, slow, and partitionable — this guide removes the reliable-network assumption every other guide quietly depends on, and teaches you to design as if the network is exactly as hostile as it really is.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: the network is not a function call](./lessons/L01-network-is-not-a-function-call.md)
- [L02: the eight fallacies and the shape of partial failure](./lessons/L02-fallacies-and-partial-failure.md)
- [L03: timeouts, retries, backoff, and jitter](./lessons/L03-timeouts-retries-backoff-jitter.md)
- [L04: idempotency: making retries safe](./lessons/L04-idempotency-safe-retries.md)
- [L05: the two generals, exactly-once, and honest guarantees](./lessons/L05-two-generals-and-honest-guarantees.md)
- [L06: time, clocks, and ordering](./lessons/L06-time-clocks-and-ordering.md)
- [L07: consistency models as a spectrum](./lessons/L07-consistency-models-spectrum.md)
- [L08: cap as a daily dial, and replication](./lessons/L08-cap-as-a-dial-and-replication.md)
- [L09: consensus and agreement under failure](./lessons/L09-consensus-and-agreement.md)
- [L10: composing a distributed system honestly](./lessons/L10-composing-a-distributed-system.md)