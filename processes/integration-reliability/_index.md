# Integration Reliability — Webhooks, Idempotency & Not Losing Data Between Systems

> In a glue stack the dangerous outage is the silent one — a webhook that quietly stopped, a token that expired, a sync that died halfway — so you engineer every integration to fail loud, re-run clean, and account for every record.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: What an Integration Actually Is — and Why Glue Breaks Quietly](./lessons/L01-what-an-integration-is-and-why-glue-breaks-quietly.md)
- [L02: The Failure Surface — Every Way a Wire Between Two Systems Can Snap](./lessons/L02-the-failure-surface-of-a-wire-between-two-systems.md)
- [L03: Webhooks — Receiving Events Without Dropping or Trusting Them Blindly](./lessons/L03-webhooks-receiving-events-safely.md)
- [L04: Idempotency — The Property That Lets You Re-Run Without Wrecking Data](./lessons/L04-idempotency-the-property-that-lets-you-rerun.md)
- [L05: Retries, Backoff & Jitter — Trying Again Without Making It Worse](./lessons/L05-retries-backoff-and-jitter.md)
- [L06: Dead-Letter Queues — Catching What Failed So Nothing Falls Into the Void](./lessons/L06-dead-letter-queues-nothing-into-the-void.md)
- [L07: Sync & ETL — Moving Data in Bulk Without Mangling It on the Way In](./lessons/L07-sync-and-etl-without-mangling-data.md)
- [L08: Lineage & Reconciliation — Proving Every Record Arrived, Exactly Once](./lessons/L08-lineage-and-reconciliation-prove-exactly-once.md)
- [L09: Living With Third Parties — Rate Limits, API Changes & Graceful Degradation](./lessons/L09-living-with-third-parties-limits-changes-degradation.md)
- [L10: Designing a Reliable Integration End-to-End — and Making Failure Loud](./lessons/L10-designing-a-reliable-integration-and-making-failure-loud.md)