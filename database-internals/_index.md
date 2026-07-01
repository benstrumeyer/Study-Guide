# Database Internals — The Layer Beneath Your ORM

> > The machinery under the query: B-trees and LSM-trees, the planner, the write-ahead log, MVCC, and the buffer pool — turning schema and index design from cargo-cult into informed decisions.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: the page and the row](./lessons/L01-the-page-and-the-row.md)
- [L02: what an index actually is](./lessons/L02-what-an-index-actually-is.md)
- [L03: inside the b-tree](./lessons/L03-inside-the-b-tree.md)
- [L04: the lsm-tree and the write/read tradeoff](./lessons/L04-lsm-tree-write-read-tradeoff.md)
- [L05: reading the query plan](./lessons/L05-reading-the-query-plan.md)
- [L06: statistics, selectivity, and cardinality](./lessons/L06-statistics-selectivity-cardinality.md)
- [L07: the write-ahead log and durability](./lessons/L07-write-ahead-log-and-durability.md)
- [L08: mvcc and how isolation is implemented](./lessons/L08-mvcc-and-isolation.md)
- [L09: the buffer pool and memory hierarchy](./lessons/L09-buffer-pool-and-memory-hierarchy.md)
- [L10: connection pooling and production data-tier architecture](./lessons/L10-connection-pooling-and-data-tier-architecture.md)