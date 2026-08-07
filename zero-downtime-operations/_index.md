# Zero-Downtime Operations

> The unified expand-contract / parallel-change discipline across schema, API, and clients.

A 10-rung ladder from beginner to mastery.

- [Rate yourself](./rubric.md)
- [The route up (concepts)](./concepts.md)
- [Dictionary](./dictionary.md)
- [High-level lesson (mobile mini-course)](./high-level-lesson.md)

## Lessons

| # | Lesson | What you get |
|---|--------|--------------|
| 1 | [The Coexistence Problem: Why You Can't Change Two Things at Once](./lessons/L01-the-coexistence-problem.md) | A live system can never change atomically — old and new code always overlap during a deploy, and downtime is just the naive escape from that overlap. |
| 2 | [Parallel Change: The Expand-Migrate-Contract Shape](./lessons/L02-parallel-change-expand-contract.md) | The universal three-beat discipline — add the new shape additively, move everyone over, then remove the old — done as separate deployable steps. |
| 3 | [Compatible Changes: Additive-Safe vs Breaking](./lessons/L03-compatible-changes.md) | Classifying changes as additive-safe or breaking across schema, API, and events, and writing tolerant readers so a mixed-version fleet keeps working. |
| 4 | [Deploy Mechanics: Rolling, Blue-Green, Canary, and Draining](./lessons/L04-deploy-mechanics-rolling-blue-green-canary.md) | How new bytes reach the fleet, the coexistence window each strategy creates, and the draining and health-check plumbing that prevents dropped requests. |
| 5 | [Schema Expand: Additive Migrations and Safe DDL Ordering](./lessons/L05-schema-expand-safe-ddl.md) | Adding columns, indexes, and tables to a live database with non-locking DDL, and the rule that the additive migration ships before the code that uses it. |
| 6 | [Batched Backfills: Moving Existing Data Without Feeling It](./lessons/L06-batched-backfills.md) | Running the data-migration phase as a batched, throttled, checkpointed, idempotent job that survives a crash and never overloads production. |
| 7 | [Dual-Write and Dual-Read: Proving the New Path in the Shadow of the Old](./lessons/L07-dual-write-dual-read.md) | Writing to both shapes during the transition, shadow-reading and diffing to prove correctness, and reconciling partial-write drift. |
| 8 | [Flagged Cutover and the Rollback Plan](./lessons/L08-flagged-cutover-and-rollback.md) | Gating the read/write switch behind a flag for an instant reversible flip, with pre-agreed abort criteria and a plan around the point of no return. |
| 9 | [Evolving APIs and Events for Clients You Don't Control](./lessons/L09-evolving-apis-and-events.md) | Extending the parallel-change discipline to API and event contracts, dependency-ordered deploys, and clients like mobile apps you can't force-upgrade. |
| 10 | [The Architect: Orchestrating a Full Multi-Surface Parallel Change](./lessons/L10-orchestrating-multi-surface-change.md) | Choreographing schema, API, events, and un-upgradeable clients through one zero-downtime change — the canonical column rename — and knowing when a maintenance window is the honest call. |
