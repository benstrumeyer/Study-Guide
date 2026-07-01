# Decoupling Schema Change From Code Deploy

> Ship schema and code as separate, separately-reversible events, with code that tolerates both old and new schema during the overlap.

**Tier:** Novice · **Lesson handle:** A written deploy sequence (schema step, then code step, then contract step) for one real or hypothetical column change in the GEG panel stack, with rollback instructions for each step independent of the others.

---

## Intuition

Imagine you are moving furniture out of a room while a party is happening. You cannot stop the party, freeze every guest, swap the room layout, then restart. What you can do is slide one piece of furniture toward the door, check that nobody trips, slide another, check again. The party keeps going the entire time. The moment you try to do it all at once — darken the lights, move everything, turn the lights back on — is the moment someone falls.

A schema change in a live SaaS stack is the same problem. The "party" is the five satellites in Interpret's GEG integration estate: a CRM hub, an incentives-and-payments platform, a behavior-and-profile store, a survey tool, and a video-rescreening service. They are all reading and writing participant records while you are trying to rename a column, split a field, or add a foreign key. If you bundle the schema change and the dependent code into a single deploy event, you have just introduced a window where the schema is partially new but the code is still old — or the code is new but the schema is not there yet. Either way, one of those satellites throws a null-pointer error or a "column not found" and silently stops syncing PII into the wrong bucket.

**The escape hatch is treating the schema change and the code change as two separate, separately-reversible events with a stable overlap period between them.** During the overlap, the running code must be able to read and write successfully against either the old shape or the new shape. That constraint sounds intimidating, but it resolves to a small set of concrete rules that this lesson will make mechanical.

---

## What's Actually Happening

### Why bundling re-couples what you were trying to decouple

When a developer bundles a migration (`ALTER TABLE participants ADD COLUMN verified_at TIMESTAMPTZ`) and the dependent application code (`SELECT verified_at FROM participants`) into a single pull-request-plus-deploy, they feel like they are being tidy. The change is atomic: one PR, one deploy, one rollback if things go wrong. But "atomic" here is an illusion.

The migration runs first inside the deploy pipeline. It may take seconds on a small table or many minutes on a participants table with hundreds of thousands of rows and multiple live readers. While the migration is running, the old code is still serving traffic. If the migration fails halfway through, you now have a partially-altered schema and the old code still running against it. If the migration succeeds but the new code fails its health check, you roll back the code — but the schema is already changed. Rolling back code does not roll back a DDL statement that already committed.

This is the core asymmetry: **code rollback and schema rollback are not the same operation, and they do not travel together.** A Kubernetes rollout rollback re-deploys the previous container image. It does not issue a `ALTER TABLE participants DROP COLUMN verified_at`. So after the rollback, the old code is running against a schema it was not written for — or, more commonly, against a schema it tolerates by accident (if the column is additive) or breaks on (if something was dropped or renamed).

### The long transaction trap

There is a specific failure mode worth naming precisely because it looks safe and is not: the migration that holds an exclusive lock for the entire duration of a deploy swap.

Some teams wrap the entire migration in a single transaction to get atomicity: `BEGIN; ALTER TABLE ...; UPDATE participants SET ...; COMMIT;`. On a large table this transaction can run for minutes. During that window, Postgres is holding an `AccessExclusiveLock` on the table. Every read and every write to that table — from every satellite, every webhook handler, every survey-completion callback — is blocked, queued, and timing out. Your application is not "deploying," it is down. And because the transaction is still open when the new application code starts its health checks, you can end up with the new code trying to connect to a database that cannot answer.

The fix is never to hold a migration open across a code deploy. Migrations that touch large tables must complete, commit, and release their locks before the code that depends on them is deployed.

### Forward- and backward-compatible code

The word "compatible" gets used loosely. Here is what it means precisely in this context:

- **Backward-compatible code**: the new version of the code can run correctly against the *old* schema. It does not require the new column, the new table, or the new constraint to exist yet.
- **Forward-compatible code**: the *old* version of the code can run correctly against the *new* schema. It does not break if a column it does not know about has been added.

During an expand/contract migration, you need both. The expand migration (adding the new column) lands before the new code is deployed. So for a period, the old code is running against a schema that has a new column it does not use. That is fine — SELECT * does not break if there are extra columns, and an INSERT that does not name a column will use the column's default, which is why nullable-with-default is the required shape for any new column. The old code is forward-compatible.

Then the new code ships. It reads from both columns during the overlap (checking whether `verified_at` is populated before falling back to `legacy_verified`). That is the backward-compatibility leg: new code running against a schema that still has the old column.

### AI-generated integrations run on their own cadence

In Interpret's estate, several integration bridges were generated by tools like Lovable, Base44, or Cursor. These do not have a centralized deploy pipeline. A bridge that pushes survey completions from SurveyTool into the CRM may be running on a serverless function that was last re-deployed six months ago. You cannot assume it will update when you update the core schema. The schema's overlap period must be long enough that every consumer — including the ones nobody remembers to notify — has had time to update or has been verified as tolerant of the new shape.

---

## The Workflow (Copy This)

The sequence below assumes you are adding a new column (`verified_at`) to replace an existing column (`legacy_verified`). Adapt the names; the order of steps is fixed.

```mermaid
flowchart TD
    A["1. Deploy expand migration\n(ADD COLUMN verified_at TIMESTAMPTZ\nDEFAULT NULL — additive, reversible)"]
    B["2. Deploy code v2\n(reads verified_at if not null,\nfalls back to legacy_verified;\nwrites to BOTH columns)"]
    C["3. Run backfill\n(populate verified_at from legacy_verified\nin throttled batches — see L05)"]
    D["4. Deploy code v3\n(reads verified_at only;\nwrites to verified_at only)"]
    E["5. Deploy contract migration\n(DROP COLUMN legacy_verified —\nonly after ALL satellites verified on v3+)"]

    A --> B --> C --> D --> E

    style A fill:#d4edda,stroke:#28a745
    style E fill:#f8d7da,stroke:#dc3545

    F["FORBIDDEN:\nBundle migration + code\nin one deploy"]
    G["FORBIDDEN:\nHold ALTER TABLE open\nwhile app swaps"]

    style F fill:#fff3cd,stroke:#ffc107
    style G fill:#fff3cd,stroke:#ffc107

    H["Satellites may lag here —\ncode v2 must tolerate\nold-shape readers/writers"]
    I["Satellites may lag here —\nverify ALL consumers\nbefore running step 5"]

    B -.->|"overlap period"| H
    D -.->|"verification window"| I
```

*Each arrow is a separately deployable, separately reversible event. The red step (contract) is irreversible — never run it until the green step has been stable and all consumers confirmed.*

**Step 1 — Expand migration (additive)**
Write a migration that only adds things. New column, nullable, with a sensible default. No renaming. No dropping. Deploy it independently, confirm it lands, confirm the old code still works. If this step goes wrong, roll it back with `DROP COLUMN` — no code change needed.

**Step 2 — Deploy code v2 (dual-read, dual-write)**
The new code reads `verified_at` when it is not null, falls back to `legacy_verified` otherwise. It writes to both columns. This code is deliberately redundant; the redundancy is the safety net. Old satellites that have not updated yet write to `legacy_verified`; code v2 picks it up on the fallback read. New satellites write to `verified_at`; code v2 reads it directly. No data is dropped.

**Step 3 — Backfill**
A background job (see L05 for the full treatment) copies `legacy_verified` into `verified_at` for rows that code v2 has not yet touched. This is where the old column's data migrates into the new column's shape. Do this in small batches with a sleep between them to avoid lock contention. Make the job idempotent: `WHERE verified_at IS NULL AND legacy_verified IS NOT NULL`. It can be re-run safely.

**Step 4 — Deploy code v3 (new shape only)**
Once the backfill is complete and reconciliation (L07) confirms that `verified_at` is populated everywhere it should be, deploy code that reads and writes only `verified_at`. This is the cut-over. If a rollback is needed here, you roll back to code v2 — the schema is unchanged, and v2 still knows how to read both columns.

**Step 5 — Contract migration (destructive)**
Only after every satellite is confirmed to be running code that does not touch `legacy_verified` do you drop the column. This is the irreversible step. Run a grep or a log scan to confirm zero references to `legacy_verified` across all active consumers before pulling the trigger.

---

## Produce the Artifact

Choose one real or plausible column change in the GEG panel stack. A good candidate: splitting `participant_name` (a single text field) into `first_name` and `last_name`, because the incentives platform needs to address payment checks correctly.

Write a deploy sequence document with these sections:

1. **Change description** — what column(s) are affected and why the change is needed.
2. **Step 1: Expand migration** — the exact SQL you would run, and how you would verify it landed safely.
3. **Step 2: Dual-read/dual-write code** — describe (in plain language or pseudocode) how the application logic would handle the overlap. Which fallback reads? Which dual-writes?
4. **Step 3: Backfill job** — describe the batch shape, the idempotency guard, and how you would throttle it.
5. **Step 4: Code cut-over** — what does rollback look like if this step fails?
6. **Step 5: Contract migration** — list every consumer you would need to verify before running the DROP, and what evidence you would collect.
7. **Rollback map** — a table: for each step, what is the rollback action, does it touch the schema, does it touch the code, and is it reversible?

This document is what you bring to the operations lead. It answers her implicit question: "If something goes wrong at 2 a.m., who does what, and does fixing the code risk the data?"

---

## Pitfalls

**Pitfall 1: Running the contract migration the same day as the expand migration.**
You feel confident; the backfill ran fast; nothing broke. But the AI-generated webhook bridge that nobody updated is still writing to `legacy_verified`. It will start erroring silently the moment you drop it. The overlap period exists precisely for the consumers you do not know about. Wait at least one full release cycle — longer if satellites deploy slowly.

**Pitfall 2: Using `NOT NULL` on the new column in the expand migration.**
A `NOT NULL` constraint without a default forces every existing row to have a value at migration time. On a large table, that means a table rewrite or a long lock. Always add the column as `NULL DEFAULT NULL` (or with a safe sentinel default), enforce `NOT NULL` later as a separate migration after the backfill is complete.

**Pitfall 3: Writing the backfill as a single UPDATE.**
`UPDATE participants SET verified_at = legacy_verified WHERE verified_at IS NULL` on a table with 500,000 rows takes a long lock and blocks reads for the duration. Batch it. See L05.

**Pitfall 4: Rolling back code v3 without checking code v2 compatibility.**
If you roll back to code v2 after the contract migration has already run (step 5), code v2 will try to write to `legacy_verified` — which no longer exists. Never run the contract migration until you are confident you will never need to roll back to code that references the old column.

**Pitfall 5: Assuming one satellite's health check covers all five.**
In a fragmented SaaS estate, each integration has its own deployment cadence. The CRM hub deploying code v3 successfully does not mean the incentives bridge has updated. Verify per-satellite, not per-deploy.

---

## Terms Used

**Expand migration** — A schema change that only adds new objects (columns, tables, indexes). Safe to run before the code that uses them is deployed because existing code ignores the new objects.

**Contract migration** — A schema change that removes or renames objects. Unsafe to run until all code that references the old objects is gone and verified.

**Dual-read** — Application logic that checks the new column first and falls back to the old column, so it works correctly regardless of which shape a given row was written in.

**Dual-write** — Application logic that writes to both the old and new column simultaneously during the overlap period, ensuring consistency for consumers on either shape.

**Forward-compatible code** — Old code that continues to work correctly after an expand migration has run, because the new column it ignores has a safe default.

**Backward-compatible code** — New code that continues to work correctly if the schema has not yet been updated, typically by falling back to old column names.

**Lock contention** — The state in which a DDL statement holds an exclusive lock on a table, blocking all concurrent reads and writes until the lock is released.

**Overlap period** — The window between the expand migration and the contract migration during which both the old and new shape exist in the database simultaneously.

**Idempotent job** — A job that can be run multiple times without producing different results on repeated runs; a backfill job that checks `WHERE verified_at IS NULL` before writing is idempotent.

**Satellite** — One of the downstream SaaS systems (incentives, behavior/profile, survey, video-rescreening) that integrates with the CRM hub via REST or webhooks; each has its own deploy cadence.

---

## Going Deeper

The formal name for the technique described in steps 1–5 is **parallel change** (sometimes called **expand/contract**). Martin Fowler's *Refactoring Databases* (Ambler and Sadalage) is the canonical reference, though it predates the current generation of managed Postgres services. The principles transfer directly.

For Postgres-specific considerations — specifically how different DDL operations acquire locks and for how long — the [PostgreSQL documentation on explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html) is precise and worth reading. Tools like `pg_repack` and Postgres 12+'s `ADD COLUMN ... DEFAULT` optimization (which avoids a full table rewrite for non-volatile defaults) are worth knowing before you touch a production participants table.

For the AI-generated integration problem specifically: because bridges built with Lovable, Base44, or similar tools do not have a conventional CI/CD pipeline, the safest assumption is that they will never auto-update. Treat them as frozen consumers. Your overlap period must outlast any reasonable human-intervention timeline — meaning someone must actively go find the bridge, understand it, update it, and re-deploy it. Budget weeks, not days.

The connection to PanelOps and the human-approval gate: a destructive contract migration (`DROP COLUMN`) on a table containing PII or consent records is exactly the class of action that should require a second human to approve before execution. A "migration approval queue" where the DBA or the operations lead signs off on any step-5 migration is not bureaucracy — it is the architectural guarantee that no one person, and no automated script, can irreversibly alter the shape of participant data without oversight. That is the same philosophy as Shellphone's decline-before-execute gate, applied one layer down in the stack.
