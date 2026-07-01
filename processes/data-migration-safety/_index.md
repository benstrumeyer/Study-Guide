# Data Migration Safety — Expand/Contract, Backfills & Reconciliation

> Migrations are the most common self-inflicted outage and the riskiest thing you can do to a live panel's PII, so every change must be split into reversible steps, backfilled in safe batches, proven by reconciliation, and never collapse the human relationships hidden in the data.

## Map
- [Rubric (rate yourself 1-10)](./rubric.md)
- [Concepts ladder (the route up)](./concepts.md)
- [Dictionary (every term)](./dictionary.md)

## Lessons
- [L01: Why a Naive Schema Change Is an Outage](./lessons/L01-why-naive-schema-change-is-an-outage.md)
- [L02: The Migration Mindset: Reversible Steps, Not One Big Edit](./lessons/L02-migration-mindset-reversible-steps.md)
- [L03: Expand / Contract (Parallel Change), Step by Step](./lessons/L03-expand-contract-parallel-change.md)
- [L04: Decoupling Schema Change From Code Deploy](./lessons/L04-decoupling-schema-change-from-deploy.md)
- [L05: Backfills: Throttled, Idempotent, Resumable Batches](./lessons/L05-backfills-throttled-idempotent-resumable.md)
- [L06: No Big-Bang: The Replayable Pipeline (Stage → Map → Encrypt → Load → Reconcile)](./lessons/L06-replayable-migration-pipeline.md)
- [L07: Reconciliation Is the Proof It Worked](./lessons/L07-reconciliation-is-the-proof.md)
- [L08: Identity Resolution: One Human, Five System IDs, One Canonical UUID](./lessons/L08-identity-resolution-canonical-uuid-crosswalk.md)
- [L09: The Minors Modeling Problem: Consent Owner ≠ Data Subject](./lessons/L09-minors-consent-owner-vs-data-subject.md)
- [L10: Quarantine, DPO Disposition, and a Migration Culture That Can't Blow Up](./lessons/L10-quarantine-dpo-disposition-and-culture.md)