# Expand / Contract (Parallel Change), Step by Step

> Add the new shape, backfill it, switch reads then writes through a deliberate dual-read/dual-write window, and only drop the old shape once the new one is proven.

**Tier:** Novice · **Lesson handle:** A written five-row phase table for one real or hypothetical schema change in Interpret's integration stack, one row per phase, each row naming the code state, the schema state, and what rollback looks like from that point.

---

## Intuition

Think about how a highway department replaces a bridge. They do not close the old bridge, tear it down, pour new concrete, and then reopen traffic. The cost of that approach — everything halted until the new thing is proven — is unacceptable when real vehicles (real data, real panel members, real survey jobs) depend on the crossing. What they actually do is build the new bridge alongside the old one, verify it under load with some traffic, gradually shift lanes over, and only demolish the old span once every vehicle is reliably using the new one and they have confirmed no stragglers.

Expand/Contract — sometimes called Parallel Change — is exactly that pattern applied to database schemas and the code that reads them. The "old bridge" is a column, table, or relationship in your current schema. The "new bridge" is the replacement shape you want to end up with. The technique forces you to build the new shape beside the old one, keep both alive and consistent while you shift traffic across, and only decommission the old shape after reconciliation has proven — not assumed — that the new shape is correct and complete. At no point in this sequence is the data unreadable. At no point does rolling back require a time-machine. That is the entire guarantee the technique provides, and it is the only guarantee that protects a live research panel where a failed migration is not just an inconvenience but a potential compliance incident.

---

## What's actually happening

Expand/Contract is a sequence of five phases, each of which leaves the system in a valid, rollback-safe state. Understanding what is true at the boundaries between phases is more important than memorizing the phase names.

**Phase 1 — Expand.** You add the new column (or table, or field) to the database. At this point the column is nullable and nothing reads it. Existing code is completely unaware of it. The schema now has both shapes, but only the old shape carries live data. This phase is always safe to deploy and always safe to roll back: dropping the new column has zero effect on running code.

**Phase 2 — Backfill.** You populate the new column from the old one, in throttled batches, without locking the table. When the backfill completes, both columns contain equivalent data, but the new column is still unread by application code. Rollback is still safe: the new column is inert. This phase is covered in detail in L05; for now, accept that it finishes with both columns carrying the same truth.

**Phase 3 — Switch Reads (dual-read with old fallback).** You deploy code that reads the new column first, falls back to the old column if the new one is null, and writes to the old column only (unchanged write path). This is the first phase where new code ships. The fallback means a partially-backfilled row is still readable without error. Rollback here is a code deploy reverting to the prior read logic — no schema change required.

**Phase 4 — Switch Writes (dual-write to both).** You deploy code that writes to both the old column and the new column on every mutation. The new column is now authoritative for reads; the old column is kept current as insurance. This redundancy looks wasteful, and it is — deliberately. It means any satellite system, webhook consumer, or reporting query that still references the old column continues to receive fresh data. You are buying time to audit every reader. Rollback is still a code deploy; both columns are current.

**Phase 5 — Contract.** You confirm via reconciliation (L07) that zero live code paths read the old column, that row counts and value distributions match between old and new, and that no satellite integration or background job references the old shape. Then — and only then — you stop writing to the old column (a code deploy), wait one full observation window, and drop it (a schema change). This is the one-way door. Once the old column is dropped, rollback requires restoring from backup or re-running the backfill in reverse. Earn this step.

```mermaid
stateDiagram-v2
    direction LR

    state "Expand\n(add new shape,\nnullable, unread)" as Expand
    state "Backfill\n(batched,\nthrottled)" as Backfill
    state "SwitchReads\n(dual-read,\nold fallback)" as SwitchReads
    state "SwitchWrites\n(dual-write\nto both)" as SwitchWrites
    state "Contract\n(stop old writes,\ndrop old shape)" as Contract

    [*] --> Expand : schema migration only
    Expand --> Backfill : code+schema compatible\nrollback safe here
    Backfill --> SwitchReads : code+schema compatible\nrollback safe here
    SwitchReads --> SwitchWrites : code+schema compatible\nrollback safe here
    SwitchWrites --> Contract : one-way door —\nrequires reconciliation\npass + approval
    Contract --> [*]

    Backfill --> Expand : revert: drop new column
    SwitchReads --> Backfill : revert: redeploy prior read code
    SwitchWrites --> SwitchReads : revert: redeploy prior write code
```

*The five expand/contract phases as states; back-arrows show that every phase before Contract is reversible with a routine deploy or schema rollback.*

The critical property the entire sequence preserves is **compatibility at every step**: the combination of schema + running code is always valid. An old version of the code running against the new schema works. A new version of the code running against the old schema (one deploy behind) works. This is what allows satellite systems — Interpret's survey tool, its incentive/payment processor, its behavioral profile store — to lag by one release cycle without causing a read failure. The integration estate does not have to upgrade in lockstep.

---

## The workflow (copy this)

Here is the pattern written out as a checklist you can paste into a migration ticket. This is not abstract — it is the actual sequence of events, in order, with the verification step that gates each phase boundary.

**Pre-work**
- [ ] Write down the old shape (column name, type, nullable, default) and the new shape side by side.
- [ ] Identify every code path that reads the old shape: application queries, ETL jobs, webhook handlers, reporting queries, satellite integrations.
- [ ] Write the reconciliation query you will run after backfill: typically `SELECT COUNT(*) FROM table WHERE new_col IS NULL AND old_col IS NOT NULL` — it should return zero before you proceed to Phase 3.

**Phase 1 — Expand** (schema change, no code change)
- [ ] Write and review the `ALTER TABLE ... ADD COLUMN new_col TYPE NULL` migration.
- [ ] Run it in staging. Verify the column exists, is nullable, and contains only NULLs.
- [ ] Deploy to production. Confirm with a quick `SELECT` that no existing queries break.
- [ ] Gate: application error rate unchanged. ✓ Rollback: `ALTER TABLE ... DROP COLUMN new_col`.

**Phase 2 — Backfill** (background job, no read-path change)
- [ ] Write the backfill script: batches of N rows, keyed on primary key range, idempotent (`WHERE new_col IS NULL`), with a configurable sleep between batches.
- [ ] Run in staging against a production-sized dataset. Measure time and row lock pressure.
- [ ] Run in production. Monitor table lag, replication lag, and query latency throughout.
- [ ] Gate: `SELECT COUNT(*) FROM table WHERE new_col IS NULL AND old_col IS NOT NULL` returns 0. ✓

**Phase 3 — Switch Reads** (code deploy, no write-path change)
- [ ] Deploy: read logic becomes `COALESCE(new_col, old_col)` (or equivalent in ORM layer).
- [ ] Verify in staging that rows with null new_col return the old value transparently.
- [ ] Monitor read error rates and output values in production for one full observation window (at minimum one business day for a panel research stack with batch survey jobs).
- [ ] Gate: zero read errors, values match expected distribution. ✓ Rollback: redeploy prior read code.

**Phase 4 — Switch Writes** (code deploy, dual-write begins)
- [ ] Deploy: every `INSERT` and `UPDATE` now writes both `old_col` and `new_col`.
- [ ] Spot-check: create or update a test record, confirm both columns carry the new value.
- [ ] Run the reconciliation query again: still zero nulls in new_col for rows where old_col is populated.
- [ ] Gate: dual-write confirmed, reconciliation clean, no increase in write latency. ✓ Rollback: redeploy prior write code.

**Phase 5 — Contract** (requires ceremony; one-way door)
- [ ] Audit all code paths again. Search the codebase for the old column name. Search ETL configs, webhook definitions, and any AI-generated glue scripts for the old name.
- [ ] Run full reconciliation: row counts, null counts, value distribution comparison (L07).
- [ ] Get explicit sign-off from the ops stakeholder or DPO if PII is involved.
- [ ] Deploy: remove writes to old_col. Wait one observation window. Confirm no alerts.
- [ ] Run schema migration: `ALTER TABLE ... DROP COLUMN old_col`.
- [ ] Gate: no errors, reconciliation query confirms new_col is complete and consistent. ✓

---

## Produce the artifact

Write a five-row phase table for one schema change that is relevant to Interpret's integration stack. A good candidate: renaming `participants.panel_email` to `participants.contact_email` to normalize a field name that diverged between the CRM hub and a satellite survey tool.

| Phase | Schema state | Code state | What rollback looks like |
|-------|-------------|------------|--------------------------|
| Expand | `panel_email` + `contact_email` (null) | Reads `panel_email` only, ignores `contact_email` | `DROP COLUMN contact_email` — zero effect on running code |
| Backfill | Both columns populated | Still reads `panel_email` only | Same as Expand rollback; new column is inert |
| Switch Reads | Both columns populated | Reads `COALESCE(contact_email, panel_email)` | Redeploy prior read code — no schema change |
| Switch Writes | Both columns current | Writes both; reads `contact_email` first | Redeploy prior write code — both columns remain current |
| Contract | `contact_email` only | Reads and writes `contact_email` only | Restore from backup or re-run backfill in reverse; no easy rollback |

Fill in this table for your chosen change, then annotate each rollback cell with the actual command or deploy step required. The annotation is the artifact — it forces you to prove that rollback is concrete, not theoretical.

---

## Pitfalls

**Skipping the observation window between phases.** Each phase boundary needs a full cycle of the system's normal activity before you declare it stable. For a panel research tool, "normal activity" might include overnight batch jobs that pull participant data, scheduled survey sends, and webhook deliveries from the incentive processor. If your observation window is only 30 minutes during a quiet afternoon, you have not seen the system under representative load.

**AI-generated glue code that hardcodes the old column name.** Interpret's estate includes Lovable-generated, Base44-generated, and Cursor-generated integration scripts. These are the most likely places to find stale column references after a rename, because they were not written with migration discipline in mind. Search every generated file for the old name before running Contract. A grep across the entire repo is not optional.

**Forgetting that dual-write has a performance cost.** Writing to two columns on every mutation is intentionally redundant. On a high-write table this doubles the write amplification for that column. Monitor write latency during Phase 4 and set a threshold at which you would pause and investigate before proceeding.

**Treating Contract as "just another deploy."** Contract is irreversible without a restore operation. Treat it like a production release of a critical feature: written sign-off, a 30-minute standby window after the schema drop, and a rollback plan documented before you run it. If your organization requires change-advisory-board approval for production schema changes (many research and healthcare-adjacent orgs do), Contract is the step that triggers that process.

**Leaving the dual-write phase in place indefinitely.** Some teams complete Phases 1–4, then leave both columns alive "just in case" and never run Contract. This is not safe long-term: it creates schema debt, confuses future engineers, and means reconciliation can never definitively confirm which column is authoritative. Set a deadline for Contract when you finish Phase 4.

**Assuming the backfill finished correctly without checking.** The gate condition at the end of Phase 2 (`WHERE new_col IS NULL AND old_col IS NOT NULL` returns 0) must actually be run. Do not proceed to Phase 3 on the assumption the script finished cleanly. Scripts fail silently. Rows get inserted mid-backfill. Check the count.

---

## Terms used

**Expand/Contract (Parallel Change)** — A migration strategy that adds the new schema shape alongside the old one, keeps both in sync through a dual-write window, then removes the old shape only after the new one is proven. Also called Parallel Change in refactoring literature.

**Dual-read** — A read pattern that queries the new column first and falls back to the old column if the new value is null. Used in Phase 3 to make the new shape readable without requiring a complete backfill before the code deploy.

**Dual-write** — A write pattern that updates both the old column and the new column on every mutation. Used in Phase 4 to keep both shapes current while auditing all readers.

**Nullable (in Expand context)** — The new column is defined with no NOT NULL constraint during the Expand phase specifically so that rows written before the backfill completes do not cause constraint violations.

**Observation window** — A deliberate waiting period between phases during which the system runs under real production load. The window must be long enough to capture all periodic jobs, webhooks, and batch processes that interact with the table.

**COALESCE** — A SQL function that returns the first non-null value from a list of arguments. The idiomatic dual-read expression is `COALESCE(new_col, old_col)`.

**Compatible at every step** — The property that any version of the code (current or one release behind) running against any version of the schema (current or one step behind) produces correct results. Expand/Contract is designed to maintain this property at every phase boundary.

**Contract (phase)** — The final, irreversible phase in which the old column is first unwritten (code deploy) and then dropped (schema migration). Requires reconciliation proof and explicit sign-off.

**Reconciliation query** — A query that verifies the new shape contains everything the old shape contained: typically a null count, a row count, and a value-distribution spot-check.

---

## Going deeper

The five-phase structure described here is a disciplined application of the Parallel Change refactoring pattern (Martin Fowler, *Refactoring*, 2nd ed., and the bliki entry at martinfowler.com/bliki/ParallelChange.html). The database-migration variant is elaborated in Evolutionary Database Design (Fowler and Sadalage), which frames the guiding rule as "every migration step must be backward compatible."

The "compatible at every step" property is what most zero-downtime deployment frameworks implicitly require: platforms like Heroku and Fly.io can run two versions of your container simultaneously during a rolling deploy, and if your schema change broke backward compatibility, the old container crashes against the new schema. Expand/Contract is the technique that prevents that class of incident.

For Interpret's AI-generated glue stack specifically, the audit step in Contract deserves extra rigor. Generated code often reflects the schema that existed at generation time, not the schema you are migrating to. A reasonable practice: after every Contract that renames a column, run a full-repo search for the old name as part of the migration PR checklist, and require a reviewer to confirm zero hits before merging.

L04 picks up the next natural question: if the schema change and the code change are separate events, how do you order and track them so neither gets deployed without the other? L07 covers reconciliation in depth — what queries to write, what discrepancy thresholds are acceptable, and who signs off.
