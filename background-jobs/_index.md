# Background Jobs & Idempotency — Work That Survives Being Retried

> > Real queues deliver at least once — so correctness has to live in the work, not the delivery: a tour from moving work off the request to defending a whole asynchronous pipeline a retry can't corrupt.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: work that leaves the request](./lessons/L01-work-leaves-the-request.md)
- [L02: anatomy of a queue and a job](./lessons/L02-queue-and-job-anatomy.md)
- [L03: at-least-once is the default](./lessons/L03-at-least-once-default.md)
- [L04: idempotency: a write safe to repeat](./lessons/L04-idempotency-keys.md)
- [L05: retries, backoff, and the retry budget](./lessons/L05-retries-backoff-budget.md)
- [L06: poison pills and the dead-letter queue](./lessons/L06-poison-pills-dead-letter.md)
- [L07: designing jobs so a retry can't corrupt data](./lessons/L07-retry-safe-job-design.md)
- [L08: scheduling and cron hygiene](./lessons/L08-scheduling-cron-hygiene.md)
- [L09: the exactly-once boundary](./lessons/L09-exactly-once-boundary.md)
- [L10: designing and defending the whole pipeline](./lessons/L10-defending-the-whole-pipeline.md)