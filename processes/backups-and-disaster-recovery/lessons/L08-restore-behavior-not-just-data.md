# Restoring Data Is Not Restoring Behavior — The Schema/Code Trap

> Rolling the database back under today's code can produce corruption worse than the incident you were recovering from — because data and the code that reads it evolve together.

**Tier:** Advanced · **Lesson handle:** A one-page "restore compatibility matrix" for your three highest-risk integrations, listing each migration applied in the last 90 days, whether it is reversible, and what happens to satellite systems if you roll the DB back past it.

---

## Intuition

Imagine you run a library. Every book has a card catalog entry, and every librarian knows the card catalog format — author on line 1, title on line 2, Dewey code on line 3. One week you reorganize: you merge author and title into a single "description" field to make room for a new "digital ISBN" field. The librarians all learn the new format. Now picture a flood that ruins three days of catalog updates. You restore last week's backup. Suddenly the catalog has the old two-field layout again — but your librarians are still trained on the new one-field layout. Every lookup breaks. You didn't just lose three days of data; you created a mismatch between the people (code) and the records (data) that is actively worse than a gap.

That is the schema/code trap in one image. A database backup is a frozen snapshot of a data shape at a point in time. The application code that runs against it is a separate artifact with its own timeline. When those two timelines diverge — because you restored an old snapshot, or because new code already wrote new-shape records before you rolled the DB back — the system doesn't just have missing data. It has data that looks plausible but means something different to the reader than it did to the writer. That category of corruption is the hardest kind to detect, because queries succeed, rows exist, and no exception is thrown. The wrong answer is returned quietly.

For Interpret's GEG panel — where participant records link across a CRM hub, an incentives/payments satellite, a behavior-profile store, and potentially a biometric video service — this matters acutely. A naive database rollback performed during incident response could leave the payments satellite holding new-format payout records while the CRM is back to last week's participant schema. The sync job that connects them was written against one shape; now it silently maps fields to the wrong columns. A panelist gets paid twice. Or not at all. Or a COPPA age-gate field that was refactored into a new table is suddenly gone, and the screening logic stops enforcing it. None of these failures throw an error. They just drift.

---

## What's actually happening

**Migrations and code are a committed pair.** Every time a developer runs a database migration — adding a column, dropping one, changing a field's type from `string` to `enum`, splitting one table into two — they are making a contract change. The new code assumes the new shape. The old code assumed the old shape. These are not interchangeable.

Most modern application frameworks (Rails, Django, Laravel, Prisma) track applied migrations in a table (`schema_migrations`, `_prisma_migrations`) inside the same database. When you restore a backup, that table rolls back too. The application then "thinks" the old migrations are the current state. If the running code was compiled against the new schema, every query that touches the changed columns is now executing against assumptions that no longer hold.

**Forward-only migrations are the common case.** A dropped column cannot be un-dropped from a backup rollback — the data that was in it is gone. A column whose type changed from `VARCHAR` to `JSONB` may have new-format data written by new code already sitting in production; rolling back the DB doesn't un-write those rows, it just changes the column type underneath them, making the existing data unreadable. An `enum` field that gained a new value will cause old code to throw a parse error whenever it encounters that value in a restored but partially-forward-written dataset.

**The window of dual writes is the danger zone.** The most treacherous moment is when new code has already been deployed and has started writing new-shape records, and then you try to roll the database back to before the migration. You now have a hybrid: old-schema table definition, but some rows written by new code with new assumptions baked in. The application sees a table that looks like the old schema but contains rows it cannot parse. This is not hypothetical — it is exactly the window that opens during a botched migration rollback in a live system.

**AI-generated glue code amplifies the risk.** Interpret's satellite integrations — incentives platforms, behavior-profile APIs, survey tools — are often connected by sync jobs and webhook handlers that were AI-generated: written quickly, tested lightly, and encoding a very specific field-shape assumption. That Lovable- or Cursor-generated webhook handler that maps `participant.consent_tier` to the payments platform's `eligibility_level` field? It was written against the schema that existed the day it was generated. If the DB is rolled back past a migration that renamed `consent_tier`, that webhook now maps a non-existent field. The mapping produces `null`. The payments platform silently marks every participant ineligible. No exception. No alert. Just wrong data propagating through a pipeline that looks healthy.

**The unit of recovery is a version pair.** The correct mental model is: you do not recover a database. You recover a system state, which is defined by (data snapshot at time T) + (application code version that wrote that snapshot). You cannot mix-and-match. If you restore the DB to time T, you must also be able to deploy the application version that was running at time T. If you cannot do that — because the deployment artifact is gone, or the infrastructure to run it no longer exists, or a third-party API it called has changed its contract — then rolling the DB back is not a recovery option. It is a new disaster.

**Roll-forward-with-a-fix is usually the safer path.** Experienced engineers default to this: instead of undoing the migration that caused the problem, they write a new migration that corrects the damage, deploy it forward, and treat the original failure as a data integrity event to remediate. This is often less satisfying than "just put it back how it was," but it avoids the version-pair problem entirely. The code and data remain in sync at the current version; the fix is additive; every satellite that already processed new-shape records continues to work. The tradeoff is that the fix must be correct, because you cannot undo a forward correction either.

**Secure the way back before you take the risk.** The discipline required here is pre-migration: before any schema change that is irreversible or high-risk, you take a snapshot AND you verify that you can restore code+data together to that snapshot on a staging environment. That means the deployment artifact for the current code version is archived somewhere accessible. It means you have a written answer to "if this migration goes wrong, what exactly are we rolling back to, and can we run that version?" If you cannot answer that question before the migration runs, you are taking a risk you have not priced.

---

## The workflow (copy this)

**Before any schema-changing migration:**

1. **Snapshot the database** at the version pair boundary — label it with the app version and migration number, not just a timestamp.
2. **Archive the deployment artifact** for the current application version (Docker image tag, Vercel deployment ID, Lambda function version ARN — whatever your stack uses). Record it next to the snapshot label.
3. **Answer the rollback question in writing:** "If we roll back, we restore snapshot `v2.14.1 / migration_042` and deploy image `api:2.14.1`. Satellites that have already processed new-shape records: none (migration not yet run). Satellites that will break if we roll back after the migration runs: incentives webhook handler (field `consent_tier` → `eligibility_level` mapping)."
4. **Run the migration in staging first.** Verify the application starts, reads correctly, and that all satellite sync jobs produce correct output against the migrated schema.
5. **Run production migration.** Keep the deployment artifact and snapshot accessible for 72 hours minimum.

**If something breaks after a migration:**

1. **Stop and assess before rolling back.** Have new-code instances already written new-shape rows? Check the migration log and application logs for write activity since the migration ran. If yes, rolling back the DB is likely to create a worse state than rolling forward.
2. **Prefer roll-forward.** Write a corrective migration. Deploy the fix. Validate satellite outputs.
3. **If rollback is truly the right call:** (a) Deploy the archived old application version first, (b) then restore the snapshot, (c) then verify every satellite integration is producing correct output with the old code + old data. Do not restore the DB and leave new code running, even temporarily.

**Document the version pair for every environment** in a lightweight table you can consult during an incident:

| Environment | DB snapshot label | App version | Migration watermark | Rollback viable? |
|---|---|---|---|---|
| Production | `2026-06-15T04:00Z / m042` | `api:2.14.1` | 042 | Yes, artifact archived |
| Staging | `2026-06-20T08:00Z / m047` | `api:2.19.0` | 047 | Yes, artifact archived |

---

## Produce the artifact

Produce a one-page **restore compatibility matrix** for your three highest-risk integrations (for Interpret: CRM hub ↔ incentives platform, CRM hub ↔ behavior-profile store, survey tool ↔ participant record).

For each integration, list:
- Every schema migration applied in the last 90 days (migration ID, date, what changed)
- Whether the migration is reversible (can the DB be rolled back past it without data loss or shape corruption?)
- What happens to this satellite integration if you roll the DB back past this migration (field mapping breaks, sync job produces nulls, webhook handler errors, COPPA gate disappears, etc.)
- Whether the deployment artifact for the pre-migration app version is archived and accessible

The matrix should be readable by a non-technical operations owner in five minutes. Its purpose is not to be a complete audit — it is to make the rollback decision during an incident fast and safe. The person declaring "we're rolling back" needs to be able to look at this page and know immediately: "rolling back past migration 042 will break the payments webhook, so we are rolling forward instead."

---

## Pitfalls

**"The migration is just adding a column, it's safe to roll back."** Adding a column is reversible at the schema level, but if new code has already written data into that column, rolling back drops the column and loses that data permanently. "Reversible migration" and "safe rollback at any point in time" are not the same thing.

**Restoring the DB without restoring the code first.** The most common way this trap is triggered in real incidents: the on-call engineer restores the database snapshot, then realizes the running application is now mismatched, and deploys the old code as a second step. In the gap between those two actions, new-code instances are running queries against the old schema. If any write goes through in that window, the state is now neither-old-nor-new. Always restore code first, then data, if you are doing a full version-pair rollback.

**Trusting the migration table in the restored DB.** After a restore, the `schema_migrations` table reflects the old state. If your deployment pipeline checks migration status before deploying, it may try to re-run migrations that were already applied in production between the snapshot and the incident. This can double-apply migrations and corrupt data in a completely new way. Understand your framework's migration replay behavior before restoring.

**AI-generated sync jobs with hardcoded field names.** A webhook handler generated by Cursor or Codex eighteen months ago has field names baked in as string literals. It will not throw an error when the field it expects doesn't exist — it will silently produce `null` or an empty string and write that to the destination system. After any data restore, validate satellite outputs explicitly, not just application health checks.

**Assuming "no errors in the logs" means the restore worked.** The schema/code trap produces silent wrong answers. An integration test that checks whether the incentives payout job runs without exceptions will pass. Only a test that checks whether the output values are correct will catch the corruption.

---

## Terms used

**Schema migration** — A versioned, tracked change to a database's structure (adding/removing columns, changing types, renaming tables). Applied in sequence; tracked in a migrations table.

**Migration watermark** — The identifier of the highest-numbered migration that has been applied to a given database instance. The boundary between "what the DB knows" and "what the DB doesn't know yet."

**Version pair** — The combination of (database snapshot at migration watermark N) + (application code version that was current when that snapshot was taken). The atomic unit of a recoverable system state.

**Forward-only migration** — A schema change that cannot be meaningfully undone without data loss (e.g., dropping a column, changing a type, splitting a table). The opposite of a fully reversible migration.

**Roll-forward-with-a-fix** — The recovery strategy of applying a new corrective migration to move the system to a known-good new state, rather than attempting to roll the database backward. The default preference when new-shape data has already been written.

**Deployment artifact** — The versioned, deployable package of application code: a Docker image, a serverless function version, a build output. Must be archived alongside DB snapshots to make version-pair rollbacks possible.

**Field-shape assumption** — An implicit contract baked into code (especially AI-generated glue code) about what fields exist, what they're named, and what type they hold. Violated silently when schema changes occur beneath the code.

**Silent corruption** — Data integrity failure that produces no exception and no error log, but returns wrong values. The characteristic failure mode of schema/code mismatches.

---

## Going deeper

The version-pair discipline described here is a specific application of a broader concept in distributed systems called **schema evolution**. The canonical treatments are Martin Kleppmann's *Designing Data-Intensive Applications* (Chapter 4, "Encoding and Evolution") and the Avro/Protobuf documentation on backward/forward compatibility. Both are worth reading if you operate systems where multiple services read the same data store.

For Postgres specifically, the WAL (write-ahead log) used for point-in-time recovery (covered in L05) replays every individual write, including the DDL statements that implement migrations. This means a PITR restore to a point before a migration will replay the DB to a schema state that pre-dates that migration — exactly the situation this lesson describes. The WAL is not aware of your application code version. That awareness is your job to supply.

The "secure the way back before you take the risk" principle is also the argument for **expand/contract migrations** (sometimes called the parallel-change pattern): rather than dropping the old column immediately, you add the new column, dual-write to both during a transition window, migrate reads to the new column, then drop the old column in a separate later migration. At every step, rolling back requires only reverting one small change. The cost is slower migrations and temporary schema messiness; the benefit is a clean rollback path that doesn't destroy data. For high-stakes panel data — participant consent records, age verification, payout eligibility — this is worth the overhead.

Finally: the matrix you produce in this lesson's artifact is not a one-time document. It becomes stale every time a migration runs. The discipline is to update it as part of your migration runbook, not as a retroactive audit. If the operations owner who owns Interpret's integration estate can look at that matrix before an incident and already know which rollbacks are viable and which are not, the decision under pressure becomes a lookup, not a judgment call made in a fog of uncertainty.
