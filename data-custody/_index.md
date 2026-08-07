# Data Custody

Custody is earned and held, not granted. This guide is for anyone who will run a query, a migration, or a script against data that describes real people and belongs to someone else's system of record — a treatment record, an account balance, a customer table someone trusted you to touch and nothing more. The credential you were handed is a liability you accepted, scoped to a task, not a badge of standing. Holding it well is a discipline, not a personality trait, and the discipline rests on three seed principles: **never destroy the source** (copy, verify, and only then remove — never move blind), **keep every operation reversible** (write the undo before the do, because "we have backups" is a hypothesis until it's been restored), and **manage blast radius** (a lost WHERE clause should cost you a mistake, not an incident). This guide completes the list those three principles start, carries it through the messiest terrain — data in motion, secrets, non-production copies, the moment you exceed your own custody — and ends with how to make the discipline durable across a team instead of dependent on one careful engineer.

Every principle here is paired with an artifact someone else can check: a verification report, a rollback script, a row count, a scoped credential's expiry. If it can't be checked, it isn't proven.

This is engineering guidance, not legal advice. What "personal data" and "PII" actually are, and their lifecycle from collection to deletion, belongs to [../data-privacy-pii-lifecycle/_index.md](../data-privacy-pii-lifecycle/_index.md). Which legal regimes apply, their specific obligations, and jurisdictional detail belong to [../privacy-compliance-law/_index.md](../privacy-compliance-law/_index.md). This guide does not re-teach either — it teaches the operating discipline of holding the data once you have access to it.

## Start here

Read the ladder in order — each rung assumes the ones before it. If you already run migrations against production, start at lesson 02; if you're new to holding any real data at all, start at lesson 01. Lessons 06–09 are the advanced terrain (movement, secrets, non-prod, and failure) and lesson 10 is how a team keeps all of it once you're not the only one enforcing it.

## The ladder

| Lesson | Tier | What you'll be able to do |
|---|---|---|
| [L01 — Custody Is Earned, Not Granted](./lessons/L01-custody-is-earned-not-granted.md) | Beginner | Name the difference between access and trust, act with the duty of care of someone being watched even when nobody is, and write a custody statement a grantor can correct. |
| [L02 — The First Principle: Never Destroy the Source](./lessons/L02-never-destroy-the-source.md) | Novice | Split copy from delete, define "verified" rigorously (counts, checksums, null-rates, referential integrity — not just "the job didn't throw"), and never delete from source until a second person could independently agree it's safe. |
| [L03 — The Second Principle: Every Operation Is Reversible](./lessons/L03-every-operation-is-reversible.md) | Novice | Write the rollback before the operation, treat an unrestored backup as unproven, run a documented restore drill, and use soft-delete, snapshotting, and explicit transactions as daily habits. |
| [L04 — The Third Principle: Manage Blast Radius](./lessons/L04-manage-blast-radius.md) | Intermediate | Run the count-then-sample-then-transact-then-batch ladder as a reflex, add tested dry-run and kill-switch mechanisms, and scope credentials so a mistake can't reach past its intended boundary. |
| [L05 — Completing the List — The Full Principle Set](./lessons/L05-completing-the-list.md) | Intermediate | State every remaining custody principle — least data, provenance, masking, no silent mutation, attributable action, retention, lawful basis, encryption, forgetting, third-party custody — each with its checkable artifact, and know why pseudonymisation and de-identification reduce risk without eliminating it. |
| [L06 — Chain of Custody in Motion](./lessons/L06-chain-of-custody-in-motion.md) | Intermediate | Route every transfer through named, owned, destruction-dated staging, run the full integrity-check set on data in flight, and produce a movement record that proves every temporary copy is gone. |
| [L07 — Secret Custody — The Keys Are Data Too](./lessons/L07-secret-custody.md) | Advanced | Treat credentials with the same custody as the rows behind them, rotate on a calendar rather than in an emergency, and know that deleting a secret from git history does nothing until it's rotated first. |
| [L08 — Non-Production Data — The Hardest Habit to Fix](./lessons/L08-non-production-data.md) | Advanced | Recognize why lower environments are the industry's most normalized bad practice, choose correctly among masking, tokenisation, synthetic data, and subsetting, and prove with a query whether a given environment holds real personal data. |
| [L09 — When It Goes Wrong — Exceeding Your Custody](./lessons/L09-when-it-goes-wrong.md) | Expert | Recognize the moment custody was exceeded — including the quiet versions — contain without destroying evidence, and work to the shortest applicable notification clock instead of sitting on it. |
| [L10 — Building a Custody Culture](./lessons/L10-building-a-custody-culture.md) | Master | Turn every principle into a checkable statement a pipeline can enforce instead of a vigilance requirement, install reflexes in juniors by performing the discipline visibly, and hold the line credibly when the fast unsafe path is on the table. |

## Companion guides

- [../data-privacy-pii-lifecycle/_index.md](../data-privacy-pii-lifecycle/_index.md) — what counts as PII and personal data, and its lifecycle from collection through deletion.
- [../data-protection/_index.md](../data-protection/_index.md) — the technical controls (encryption, access control, key management) that custody discipline relies on.
- [../privacy-compliance-law/_index.md](../privacy-compliance-law/_index.md) — the legal regimes (GDPR, HIPAA, state law) and their specific obligations.
- [../secrets-management/_index.md](../secrets-management/_index.md) — the storage mechanics for credentials and keys; this guide covers the custody posture around them.
- [../database-migrations-schema-evolution/_index.md](../database-migrations-schema-evolution/_index.md) — the mechanics of running a safe migration; this guide covers the auditable record around it.
- [../test-data-management/_index.md](../test-data-management/_index.md) — the tooling and processes for masking, subsetting, and synthetic data generation.
- [../incident-response/_index.md](../incident-response/_index.md) — handling a declared incident from that point onward.
- [../processes/_index.md](../processes/_index.md) — the runbooks and repeatable procedures custody habits get written into.
- [../occupational-hazards/_index.md](../occupational-hazards/_index.md) — the wider set of ways engineering work goes wrong under pressure.
- [../production-access-discipline/_index.md](../production-access-discipline/_index.md) — the access-granting and credential-issuance side of the custody relationship.
