# Database Query Optimization — Making Slow Queries Fast in Practice

> > From "the query feels slow" to a disciplined, evidence-driven loop that proves every query fast — reading plans, designing indexes, and hunting the queries that actually hurt.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: slow is a measurement, not a feeling](./lessons/L01-slow-is-a-measurement.md)
- [L02: reading explain without fear](./lessons/L02-reading-explain.md)
- [L03: your first useful index](./lessons/L03-first-useful-index.md)
- [L04: sargability — writing queries an index can use](./lessons/L04-sargability.md)
- [L05: composite, covering, and partial indexes](./lessons/L05-composite-covering-partial-indexes.md)
- [L06: joins and the n+1 trap](./lessons/L06-joins-and-n-plus-one.md)
- [L07: statistics, estimates, and why the plan is wrong](./lessons/L07-statistics-and-bad-estimates.md)
- [L08: pagination, denormalization, and reads at scale](./lessons/L08-pagination-and-denormalization.md)
- [L09: hunting slow queries in production](./lessons/L09-hunting-slow-queries.md)
- [L10: a repeatable optimization discipline](./lessons/L10-repeatable-optimization-discipline.md)