# Migrating Between Isolation Levels
> Moving a tenant to a different rung of the isolation ladder — while it keeps serving traffic — without ever mixing its data with anyone else's.

**Tier:** 9/10 - Migrating Between Isolation Levels | **Lesson handle:** `migrating-isolation-levels`

## Intuition

Picture a tenant's data as a tenant living in an apartment building. Rung 3 on the ladder ("The Isolation Ladder") said the building has three floor plans: a shared studio with everyone's stuff labeled and stacked in one room (shared tables + `tenant_id`), a private room with a shared front door (schema-per-tenant), and a private house (database-per-tenant). Tenants change floor plans over time — a free trial customer becomes a regulated healthcare enterprise and needs their own house; a departing enterprise customer downgrades before churning further, or you consolidate an over-provisioned silo tenant back into the shared pool to save cost.

The naive way to move someone is: turn off the lights, carry every box to the new place by hand, turn the lights back on. That's a maintenance window, and for a live B2B product with a contractual uptime SLA, that's often not acceptable — and even a maintenance window doesn't protect you from the real danger, which isn't downtime, it's leaving a box behind, or delivering someone else's box to the new house by mistake.

This lesson is about doing the move while the tenant keeps working: write to both the old and new location during the move (dual-write), copy over what already existed (backfill), prove the two copies actually agree (verify), and only then flip the switch (cutover). It's the same shape as any live data migration — the twist specific to multi-tenancy is that the migration unit is a *tenant*, you run this procedure dozens or thousands of times independently, and a bug doesn't just corrupt data, it can leak Tenant A's rows into Tenant B's isolation boundary, which is the one failure this entire guide exists to prevent (see rung 1, "cross-tenant leak is contract-ending").

## What's actually happening

A tenant's data lives at some isolation coordinate — a set of rows in a shared table filtered by `tenant_id`, or a schema, or an entire database. Migrating means moving all of that tenant's data (and only that tenant's data) to a new coordinate, while:

1. **The tenant keeps reading and writing** during the move (zero, or near-zero, downtime).
2. **No other tenant is ever touched** — the migration's blast radius is exactly one tenant.
3. **Nothing is lost or duplicated** — every row that existed before the move exists exactly once after it.
4. **The direction can go either way** — up the ladder (pool → bridge → silo, more isolation, usually triggered by compliance or a whale outgrowing shared capacity) or down the ladder (silo → pool, less isolation, usually triggered by cost — an over-provisioned dedicated database for a small tenant is expensive to run).

The mechanism that makes all four possible simultaneously is the classic **dual-write / backfill / verify / cutover** pattern, sometimes called an "expand-migrate-contract" migration when you also count the schema-change phases around it. It works because it never asks "old or new?" as a single atomic global flip — it makes the new location a live, continuously-updating mirror of the old one *before* anyone starts reading from it, and only then repoints reads.

```mermaid
stateDiagram-v2
    [*] --> Steady_old: tenant lives at old coordinate
    Steady_old --> DualWrite: enable dual-write\n(writes go to old + new)
    DualWrite --> Backfilling: copy historical rows\nold -> new
    Backfilling --> Verifying: backfill complete
    Verifying --> Backfilling: mismatch found,\nre-backfill delta
    Verifying --> Cutover: verified equal
    Cutover --> Steady_new: reads + writes now\nnew coordinate only
    Steady_new --> Decommission: stop dual-write,\ndrop old copy
    Decommission --> [*]
```
**Takeaway: the tenant never experiences a moment where "the data" isn't fully present at whichever location is currently being read from — reads only move once the new copy is proven equal.**

Each phase earns its place:

- **Dual-write** exists so that the backfill target isn't a moving target. If you only copied old→new once and then cut over, any write that landed between "copy finished" and "cutover happened" is lost. Dual-write closes that gap by making every new write land in both places from the moment the migration starts, so the backfill only has to catch up on *history*, not compete with *ongoing* writes.
- **Backfill** exists because dual-write only covers writes from now on — someone has to copy the millions of rows that already existed before the migration began. This is usually the slow part and the part you throttle to avoid noisy-neighbor effects on the shared pool (see rung 7).
- **Verify** exists because "I ran a copy script" is not evidence the copy is correct. Verification is the step most teams skip under time pressure, and it's the step that catches the bug that would otherwise become a support ticket or a compliance incident three months later.
- **Cutover** exists as a *single, fast, reversible* switch — ideally a config flag or a routing table entry — precisely because everything expensive and slow (backfill) already happened beforehand. The switch itself should be cheap and quick to flip back.

> **Common misconception:** "Dual-write means the migration is done once both writes succeed." No — dual-write only guarantees that *new* data lands in both places. It says nothing about the *existing* data the tenant already had before you turned dual-write on. Skipping backfill because "we're dual-writing now" is one of the most common ways teams ship a migration that silently drops history.

### Why per-tenant fan-out is the real complexity

A single tenant's migration is a solved, well-understood pattern. The actual operational difficulty in multi-tenancy is that you don't do this once — you do it as a *fan-out* across an arbitrary, growing number of tenants, each independently, each possibly at a different phase of the pipeline at the same moment. Tenant A might be mid-backfill while Tenant B is stuck at verify because of a reconciliation mismatch, while Tenant C finished cutover an hour ago and is now in decommission. You need:

- A **per-tenant migration state machine** (the diagram above, tracked as a row per tenant in a control-plane table — see rung 10), not a single global flag.
- **Idempotent, resumable steps**, because a migration that's 80% through backfill and then the worker crashes must resume, not restart from zero and not silently skip the remaining 20%.
- **Isolation of the migration process itself** — the backfill job for Tenant A must not accidentally read or write Tenant B's rows. The migration tooling is itself subject to the entire tenant-scoping discipline from rungs 4–6: it authenticates as (or is scoped to) exactly one tenant at a time.
- **Independent rollback per tenant** — if Tenant B's move goes wrong, Tenant A's completed migration must be unaffected.

```mermaid
flowchart TD
    A[Tenant requests\nisolation change] --> B{Direction?}
    B -->|Up the ladder\ne.g. pool -> silo| C[Provision new coordinate\nschema or database]
    B -->|Down the ladder\ne.g. silo -> pool| D[Reserve tenant_id slot\nin shared tables]
    C --> E[Enable dual-write]
    D --> E
    E --> F[Backfill historical rows]
    F --> G[Verify: row counts,\ncontent hashes, spot audits]
    G -->|Mismatch| F
    G -->|Match| H[Cutover: flip routing\nfor this tenant_id only]
    H --> I[Monitor error rate\nfor this tenant]
    I -->|Healthy| J[Decommission old copy\nafter retention window]
    I -->|Regressions| K[Rollback: flip routing\nback to old coordinate]
```
**Takeaway: this is a per-tenant pipeline with a monitored, reversible cutover step — not a single global switch flipped for everyone at once.**

## The workflow (copy this)

This is the procedure to run for **one tenant's** migration. Run it once per tenant; the control plane tracks which phase each tenant is in.

1. **Decide direction and target coordinate.** Is this tenant moving up (more isolation — new schema or new database) or down (less isolation — merging into shared tables)? Record the target explicitly in the control plane; never infer it implicitly from code branches scattered across the app.
2. **Provision the destination** before any data moves. Moving up: create the new schema/database, run migrations on it so its structure matches production schema version-for-version. Moving down: reserve the tenant's `tenant_id` in the shared tables and confirm no collision with an existing tenant (tenant IDs must be globally unique across every isolation tier you've ever used, or a downgrade can collide with someone already in the pool).
3. **Turn on dual-write for this tenant only.** Every write path the tenant touches (primary DB, and per rung 6, also caches/search/background jobs if those are also changing tier) now writes to both old and new locations. Guard this behind the tenant's ID, not a global flag — a bug in the dual-write guard is exactly the kind of bug that leaks into other tenants.
4. **Backfill historical data.** Copy every existing row for this tenant from old to new, in batches, throttled so the copy job doesn't become a noisy neighbor on the shared pool (rung 7). Make the backfill job idempotent — re-running a batch that already landed should be a safe no-op (upsert on primary key, not blind insert).
5. **Verify.** At minimum: row counts per table match. Better: a checksum or hash of row content per table matches. Best, for anything regulated or high-stakes: a sampled manual or automated audit of specific records. Do not proceed on "the counts look close."
6. **Re-sync the verify gap.** Because dual-write started at step 3, some writes land between "backfill started" and "verify passed" — verify against the *current* state of both copies, and if there's drift, re-run backfill for just the delta, then re-verify. Loop until verified equal.
7. **Cutover.** Flip the routing entry for this tenant's `tenant_id` so reads (and then, if not already dual-writing, writes) go to the new coordinate. This should be a single row update in a control-plane table, deployable/reversible in seconds, not a code deploy.
8. **Monitor.** Watch this tenant's error rate, latency, and any application-level correctness signals for a defined window (hours to days depending on how conservative you need to be) with rollback ready.
9. **Decommission.** Once you're confident (past your monitoring window, past any regulatory retention requirement for the old copy), stop dual-write and physically remove the old copy's data for this tenant — a real delete, not just "stop reading it," so it doesn't linger as a second, drifting copy that someone might read from by accident.

## Produce the artifact

Write the **per-tenant migration runbook table** you'd actually use to track a fan-out migration. This is the artifact that makes the difference between "we have a migration script" and "we have a controlled process for migrating N tenants independently."

| Field | Purpose | Example |
|---|---|---|
| `tenant_id` | The unit of migration | `t_9f2a` |
| `direction` | up or down the ladder | `pool -> schema` |
| `phase` | current state-machine position | `backfilling` |
| `dual_write_enabled_at` | timestamp dual-write started | `2026-07-01T14:02Z` |
| `backfill_watermark` | last successfully-copied row/cursor, for resumability | `row_id=88213` |
| `verify_status` | pass / fail / not-yet-run | `fail (2 mismatches)` |
| `verify_last_run_at` | when verification last ran | `2026-07-03T09:00Z` |
| `cutover_at` | when reads/writes flipped, null until done | `null` |
| `rollback_ready` | whether the old copy is still intact and reachable | `true` |
| `decommission_at` | when the old copy was deleted, null until done | `null` |
| `owner` | human accountable for this tenant's migration | `platform-oncall` |

Sketch this as a real table (in your control-plane schema — this belongs with the tenant record described in rung 10, not bolted onto the primary application database) with one row per in-flight or completed migration. Add an index on `phase` so you can query "show me every tenant stuck in `verify_status=fail`" — that query is your dashboard.

## Pitfalls

- **Skipping backfill because dual-write is on.** Dual-write only protects writes made *after* it was enabled. Every row that existed before is still only in the old location until backfill copies it.
- **A global cutover flag instead of a per-tenant one.** If your feature flag is `use_new_billing_schema=true` for the whole app rather than scoped to `tenant_id`, you cannot cut over tenants independently, and a bug affects everyone simultaneously — the opposite of the point of tenant-scoped migration.
- **Verifying only row counts.** Two tables can have the same row count and still have wrong content (a backfill bug that copies the wrong column, or truncates a field). Count checks catch missing/duplicate rows; they do not catch corrupted rows.
- **Backfill jobs that aren't idempotent.** A crash-and-resume that re-runs a batch and inserts duplicates (instead of upserting) turns "resume the migration" into "manually clean up duplicate rows," and duplicates in a billing or audit table are their own incident.
- **Forgetting the other subsystems from rung 6.** If a tenant is moving to a dedicated database, but their cache keys, search index, and background job queue are still scoped to the old shared infrastructure, you've moved the primary data but left the tenant straddling two isolation tiers everywhere else — often invisibly, until a stale cache read serves old-location data after cutover.
- **No rollback path.** If cutover is a code deploy instead of a control-plane flag flip, "roll back" means "deploy again," which is slow exactly when you need it to be fast — during a live incident on one tenant's migration.
- **Deleting the old copy too early.** Decommissioning before your monitoring window (or a compliance-mandated retention period) has elapsed removes your only fallback if a problem surfaces after cutover.
- **Treating "in-progress" as a stable state.** A tenant should not sit indefinitely in `dual-write enabled, backfill incomplete` — every day in that state is a day writes go to two places and a bug in the dual-write path has double the surface area to go wrong.
- **Reusing the same migration tooling across tenants without re-verifying isolation.** The migration script itself needs to be scoped to one `tenant_id` per run — a loop over "all tenants due for migration" that shares a single unscoped connection or credential is the same class of bug rung 4 warned about, just relocated into your tooling instead of your application.

## Terms used

- **Isolation ladder** — the spectrum of tenant isolation strategies (shared tables → schema-per-tenant → database-per-tenant), introduced in rung 3.
- **Dual-write** — writing every new record to both the old and new data location simultaneously during a migration, so the backfill only needs to cover history.
- **Backfill** — the batch process of copying a tenant's pre-existing data from the old location to the new one.
- **Verify (reconciliation)** — confirming the old and new copies of a tenant's data agree, via row counts, content hashes, or sampled audits, before cutover.
- **Cutover** — the moment reads (and remaining writes) are repointed from the old location to the new one; ideally a fast, reversible control-plane flip.
- **Watermark** — a cursor or checkpoint marking how far a resumable backfill has progressed, so a crashed job can resume instead of restarting.
- **Fan-out** — running the same migration procedure independently across many tenants, each tracked through its own phase of the pipeline.
- **Control plane** — the system of record for tenant metadata and lifecycle state (introduced fully in rung 10), which is where per-tenant migration state belongs.
- **Blast radius** — the scope of impact if something goes wrong; a well-isolated per-tenant migration keeps blast radius to one tenant.
- **Decommission** — permanently removing the old copy of a tenant's data after a migration is verified stable, closing the window where two copies could drift.

## Going deeper

- Study how database replication tooling (logical replication / change-data-capture systems) implements the same dual-write-then-cutover shape at the row level — it's the same pattern one layer down the stack, and understanding CDC will make your own dual-write implementation more robust.
- Look at how large SaaS platforms document their "tenant tiering" or "customer migration" runbooks publicly (several cloud providers and larger B2B SaaS companies have published engineering blog posts on moving customers between shared and dedicated infrastructure) — the phase names differ but the expand/migrate/contract shape recurs.
- Read up on the general "expand-contract" (or "parallel change") pattern from schema-migration literature — this lesson's dual-write/backfill/verify/cutover sequence is a tenant-scoped instance of that broader technique.
- Rung 10 ("Tenant Lifecycle and Multi-Tenancy Architecture") is the natural next stop — it's where the per-tenant control-plane table this lesson's artifact belongs actually lives, alongside provisioning and offboarding.

## Check yourself

1. Why is dual-write alone insufficient to complete a migration — what specifically does it fail to cover?
2. A teammate proposes cutting over all tenants at once with a single global flag once their migration script finishes running. What's wrong with that plan?
3. Verification shows matching row counts between old and new copies. Is that sufficient to proceed to cutover? Why or why not?
4. Why must the backfill job be idempotent, and what's the concrete failure if it isn't?
5. A tenant is moving from a shared pool up to a dedicated database. Besides the primary database rows, what else needs to move or be re-scoped for the migration to be complete?

<details><summary>Answers</summary>

1. Dual-write only guarantees that writes made *after* it was enabled land in both locations. It does nothing for data that already existed before the migration started — that history has to be copied separately via backfill.
2. A single global flag can't cut over tenants independently, so every tenant is affected simultaneously if something goes wrong — this eliminates the entire point of a per-tenant migration, which is to keep blast radius to one tenant and allow independent rollback.
3. No. Matching row counts only proves no rows are missing or duplicated; it says nothing about whether the row *content* matches. A backfill bug that copies the wrong column or truncates data can produce a table with the correct count and wrong contents. Use content hashing or sampled audits in addition to counts.
4. Because backfill jobs can crash and need to resume from a watermark rather than restart from zero. If re-running an already-completed batch isn't idempotent (e.g., blind INSERT instead of upsert), resuming after a crash creates duplicate rows instead of safely no-op'ing.
5. Everything scoped per-tenant in rung 6 that lives outside the primary database — caches, background job queues, search indexes, object storage, rate limit counters, and logs — needs to be moved or re-pointed to the new isolation tier too, or the tenant ends up straddling two isolation levels in ways that are easy to miss until something serves stale or cross-tier data after cutover.

</details>

## TL;DR

- Migrating a tenant's isolation level (up or down the ladder) must happen with zero downtime and zero cross-tenant contamination — the standard tool is dual-write → backfill → verify → cutover.
- Dual-write covers new writes going forward; backfill is required separately to copy pre-existing history — skipping backfill is the most common mistake.
- Verification must check content, not just row counts, before cutover is safe to trigger.
- Cutover should be a fast, reversible control-plane flip scoped to one `tenant_id`, not a code deploy or a global flag.
- Real multi-tenancy migration is a *fan-out*: many tenants, each independently tracked through its own phase, each with its own rollback path.
- Migration tooling itself must respect tenant scoping — a migration script that reads/writes across tenants unscoped reintroduces the exact leak this whole guide is about preventing.
- Everything scoped per-tenant elsewhere (caches, search, jobs, storage — rung 6) must move too, or the tenant straddles isolation tiers invisibly.
- Don't decommission the old copy until past your monitoring window and any retention requirement — it's your rollback path.
- Track migration state explicitly in a per-tenant control-plane table (phase, watermark, verify status, cutover time) rather than implicitly in code branches.
