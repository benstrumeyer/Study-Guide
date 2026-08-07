# Chain of Custody in Motion

> Data at rest is protected by whatever controls someone already built around it. Data in motion is protected by whatever you remember to do in the next twenty minutes — and it lands wherever was convenient.

**Tier:** Intermediate
**Lesson handle:** Produce a movement record for a real transfer, including a timestamped destruction confirmation for every temporary copy it created.

## TL;DR

A migration doesn't produce one copy of the data — it produces a trail of them: a dump on someone's laptop, an unowned staging table, an S3 object left on default permissions, a CSV pasted into a Slack thread to "just check something quick," a file in `~/Downloads` nobody remembers creating. Each is a full-fidelity copy of the source with none of the source's controls. The discipline here is two things done together: route every artifact through one named, access-controlled, encrypted staging area instead of wherever was closest to hand, and verify the move itself with the same rigor a financial auditor would demand — row counts, checksums, referential integrity, business-rule checks — continuously during the move and again as a full reconciliation afterward. This lesson owns the auditable record of a transfer. The runbook for actually executing a safe migration lives in [processes/data-migration-safety](../../processes/data-migration-safety/_index.md) — read this lesson for what you must be able to prove, that one for how to do the mechanics.

## Intuition

Think about what happens physically when you move a couch. You don't need a chain of custody for the couch sitting in the living room — it's been there for years, everyone knows whose it is, the room has a lock on the door. The exposure is entirely in the move: the ten minutes it's sitting in the driveway, the moment it's half-on and half-off the truck, the stop at the storage unit that was supposed to be temporary and became six weeks.

Data behaves the same way. The production database has years of accumulated access controls, network boundaries, audit logging, and encryption-at-rest wrapped around it. The instant you `pg_dump` it, none of that travels with the file. The dump is just bytes on a disk — whichever disk happened to have the `psql` client installed. If that disk is your laptop, the couch is now sitting in your driveway with the encryption, the network firewall, and the audit trail left behind in the living room. The data didn't get less sensitive when it moved. It got less protected.

The reflex this lesson is building: every time production data changes location — including "just for a second," including "only I saw it," including "it's just for testing" — ask two questions. Where exactly did the copy land, and who is responsible for making it stop existing? If you can't answer both immediately, you already have an unaccounted-for copy, and unaccounted-for copies are how breaches happen — not because someone attacked you, but because a spreadsheet three exports removed from the original outlived everyone's memory of it.

## What's actually happening

A typical SQL Server → Postgres migration, done by a competent engineer under time pressure, generates artifacts nobody planned:

- A `.bak` or dump file lands wherever the export tool defaulted to — often a personal machine, because that's where the DBA tool is installed.
- A staging table gets created in the target database "temporarily" to hold the raw import before transformation — and outlives the migration because nobody owns dropping it.
- An intermediate CSV or Parquet file gets pushed to S3 for a batch job to pick up, into a bucket whose default ACL was never audited for this use case.
- Someone hits a discrepancy, exports ten rows to a CSV, and pastes it into Slack to ask a teammate "does this look right to you?" — and now PHI or account data is sitting in a chat history with its own retention and search index, subject to none of the database's controls.
- A `~/Downloads/export_final_v2.csv` sits on a laptop because someone needed to eyeball it once and forgot to delete it.

None of these are malicious. Each one, individually, felt like the fastest way to answer a real question in the middle of a real migration. The cumulative effect is that the "one" copy of sensitive data now has five or six shadow copies, none of which show up if you ask "who has access to the customer table" — because none of them *are* the customer table. They're derivatives, sitting outside every control that question was designed to check.

The fix isn't discipline in the moment — nobody successfully "remembers to be careful" under deadline pressure at 4pm on a Friday. The fix is removing the decision: there is exactly one place data-in-motion is allowed to sit, it is provisioned in advance, and using anywhere else is simply not the easy path anymore.

## The principle, stated precisely

**Every temporary copy created while moving data has a named staging location, a named owner, and a destruction deadline set at the moment it is created — and no exceptions are made for "just this once" copies that live outside that location.**

What this rules out:

- Dumping to whatever machine has the tooling installed, rather than to the designated staging host.
- Creating a staging table or bucket without deciding, before you create it, who drops it and by when.
- Pasting sample rows into chat to ask a question — sanitize or reference by row ID instead.
- "Temporary" artifacts that have no calendar entry, ticket, or job responsible for their deletion — if nothing is scheduled to delete it, it will not get deleted.
- Treating verification as "the job didn't error" — a silent truncation, a bad join, or a dropped batch all complete successfully while being wrong.

## The workflow (copy this)

```mermaid
flowchart LR
    A[Source: production DB] -->|extract| B["Named staging area\n(encrypted, access-controlled,\nowner + deletion deadline set at creation)"]
    B -->|transform / load| C[Target DB]
    B -.->|reconciliation pass| D{Counts, checksums,\nnull-rates, FK integrity\nall match?}
    D -->|yes| E[Destroy staging artifact\n+ log timestamp]
    D -->|no| F[Halt load, diagnose,\nsource untouched]
    C -.->|continuous checks during load| D
```
*Every artifact passes through one staging area with an owner and a deadline; nothing is destroyed until reconciliation passes.*

In practice, that means before you run anything:

1. **Name the staging area up front.** One bucket, one schema, one host — encrypted at rest, access-scoped to the people doing this specific migration, and nowhere else. Not "wherever `pg_dump` defaults to."
2. **Register every artifact the moment it's created.** A line in the migration ticket or a row in a tracking table: file/table name, owner, creation timestamp, destruction deadline. If you can't name an owner, you haven't earned the right to create the artifact yet.
3. **Run continuous checks during the move**, not just at the end — live row counts as batches complete, schema-drift detection if the source schema can change mid-migration, incremental checksums per batch, and all-or-nothing commit per batch so a failure doesn't leave a half-loaded partition indistinguishable from a complete one.
4. **Run the full reconciliation pass after completion** — see below for the technique set.
5. **Destroy every staging artifact on schedule and log the destruction with a timestamp.** This log entry is the artifact this lesson exists to produce.

## How you prove you held it

The checkable artifact is a **movement record**: one document (a ticket, a structured log, a row in a migrations-audit table) per transfer that lists every copy the transfer created, and closes each one out. A principle nobody can check is decoration — this is the check.

A minimal movement record has, per artifact:

| Artifact | Location | Owner | Created | Destruction deadline | Destroyed at | Verified by |
|---|---|---|---|---|---|---|
| `customers_export_2026-08-05.dump` | staging host `mig-stage-01:/data/` | B. Strumeyer | 2026-08-05 09:14 | 2026-08-08 | 2026-08-05 16:40 | row-count + checksum match, see reconciliation log #4471 |
| `staging.customers_raw` (Postgres) | target DB, `staging` schema | B. Strumeyer | 2026-08-05 09:20 | 2026-08-12 (after 1 wk retention for rollback) | 2026-08-12 09:00 | matches source per reconciliation #4471 |
| `s3://mig-bucket/batch-04.parquet` | S3, migration bucket, private ACL | B. Strumeyer | 2026-08-05 10:02 | 2026-08-08 | 2026-08-05 16:41 | included in reconciliation #4471 |

A migration with no such record and no such log is not verified — it's a claim. "The job said success" tells you the process didn't throw an exception. It says nothing about whether the numbers agree, and it says nothing about whether the dump file someone made along the way still exists on a laptop somewhere.

## The integrity technique set, in depth

This is the substance of "verified," not the process of running a job.

**Row-count comparison.** Compare counts on both sides, per table and, at real scale, per partition. Any variance must be traced to an explicit, named transformation rule — a documented dedup step, a documented filter ("we exclude soft-deleted rows") — never left as "close enough."

```sql
-- Source (SQL Server)
SELECT COUNT(*) AS source_count FROM dbo.customers WHERE is_deleted = 0;

-- Target (Postgres)
SELECT COUNT(*) AS target_count FROM customers;

-- Any difference must map to a named rule, e.g.:
-- source_count - target_count = (rows where is_deleted = 1, excluded by design)
```

**Checksums / hash totals.** SHA-256 is the commonly used default. Hash over data blocks or over a concatenation of key fields per row, then compare aggregate hash sets between source and target — this catches transposed values and silent truncation that a row count alone would miss.

```sql
-- Postgres: hash of concatenated key columns per row, aggregated
SELECT md5(string_agg(row_hash, '' ORDER BY id)) AS table_checksum
FROM (
  SELECT id, encode(digest(id::text || '|' || email || '|' || account_number, 'sha256'), 'hex') AS row_hash
  FROM customers
) t;
```

Run the equivalent query shape against the source with the same column order and compare the resulting aggregate hash.

**Aggregate sums on numeric fields.** For money columns especially — sum of `account_balance` on the source must equal the sum on the target, to the cent. This is the single check most likely to catch a dropped row or a duplicated one in a financial-domain migration.

```sql
SELECT SUM(balance_cents) FROM accounts;  -- run on both sides, compare exactly
```

**Per-column null-rate checks.** A silently failed type coercion — a date field that fails to parse, a foreign-key lookup that misses — shows up as a column that was 2% null on the source and is suddenly 40% null on the target. Row counts alone don't catch this; the row is still there, just wrong.

```sql
SELECT
  COUNT(*) FILTER (WHERE date_of_birth IS NULL)::float / COUNT(*) AS null_rate
FROM customers;
```

**Referential integrity re-check post-load.** Every foreign key that held on the source should still resolve on the target. An orphaned row after a migration is usually a batching bug, not a data-quality issue from the source.

```sql
SELECT c.id
FROM claims c
LEFT JOIN customers cu ON cu.id = c.customer_id
WHERE cu.id IS NULL;  -- should return zero rows
```

**Business-rule and calculated-field validation.** Spot-check derived values — an `account_age_days` computed column, a `total_claims_paid` rollup — against independently recomputed values on the target. This catches bugs in the transformation logic itself, which none of the above checks are designed to find.

### Two-phase validation

**During the move:** live row counts as each batch commits, schema-drift detection (did the source add a column mid-migration?), incremental checksums per batch rather than waiting for the whole table, and all-or-nothing commit per batch so a partial failure is visibly a failure, not a silently half-loaded table.

```sql
BEGIN;
INSERT INTO customers SELECT * FROM staging.customers_batch_04;
-- inspect count, spot rows, checksum this batch before proceeding
-- COMMIT only if this batch's checks pass; otherwise ROLLBACK and diagnose
COMMIT;
```

**After completion:** the full reconciliation pass — every check above run end-to-end across the whole dataset, not just the last batch, with the results written into the movement record.

Manual reconciliation does not scale and does not stay honest at any real volume — a human skimming a diff of ten thousand rows will miss the one that matters. Automate the check set into a script or CI job that produces the reconciliation artifact as its output, not as a side effect someone has to remember to capture.

```bash
# Example shell skeleton for a scripted reconciliation pass
pg_dump --data-only --table=customers target_db > /stage/target_customers.sql
# compare row counts, checksums, and null-rates programmatically, then:
echo "reconciliation #4471: PASS, $(date -u +%FT%TZ)" >> movement_record.log
```

## Produce the artifact

Take a real transfer you've run, or the next one you run, and produce the movement record described above:

1. List every artifact the transfer created — dump files, staging tables, exported files, anything that held a full or partial copy of the data outside the source and final target.
2. For each, record: location, owner, creation timestamp, destruction deadline set at creation (not decided afterward).
3. Attach the reconciliation results — row counts, checksum comparison, null-rate check, referential-integrity check — with a timestamp.
4. Destroy each artifact on schedule and log the destruction timestamp against it.
5. The finished record should let a second person, who was not involved in the migration, answer "does anything from this transfer still exist anywhere it shouldn't?" without asking you.

## Pitfalls

- **Trusting "the job completed" as verification.** Completion means it didn't throw. It says nothing about whether the numbers agree.
- **A staging table with no drop date.** If nothing is scheduled to remove it, it becomes permanent by default, and permanent-by-accident is exactly the unaccounted-for copy this lesson is about.
- **Default bucket/object ACLs.** An S3 bucket created quickly for "just this migration" frequently inherits broader permissions than anyone intended to grant, and nobody circles back to check.
- **Screenshots and pasted rows in chat as a debugging shortcut.** It feels lightweight; it is a permanent, searchable, unencrypted-by-your-controls copy of real data sitting in a system with its own retention policy you don't control.
- **Checking counts but not checksums.** A table can have the exact right row count and still have transposed or corrupted values in some rows — count agreement alone is a weak signal.
- **Treating "in transit" as covered by TLS alone.** TLS protects the wire; it says nothing about where the file sits once it lands.

## Common misconception

> "We deleted the temp files when we finished, so it's fine." Deletion after the fact, remembered informally, is not the same as a destruction deadline set at creation and confirmed with a timestamp. The first depends on someone's memory holding under deadline pressure; the second is a check anyone can audit later. If there's no log entry showing the deletion happened and when, you cannot actually distinguish "we deleted it" from "we meant to."

> "Masking the data in staging solves the exposure." Masking addresses whether the *staging copy itself* is sensitive — it does nothing about the raw dump or CSV that existed for the ten minutes before masking ran, and does nothing about whether that raw copy actually got destroyed. See [L08](./L08-non-production-data.md) for masking specifically; this lesson is about accounting for every copy regardless of whether it was masked.

## Check yourself

**1. A migration script completes without errors. Is the migration verified?**
<details><summary>Answer</summary>No. Completion without an exception only means the process didn't throw — it says nothing about whether row counts, checksums, null-rates, and referential integrity actually agree between source and target. Verification requires an independent reconciliation pass whose results are recorded.</details>

**2. You export ten rows to a CSV to ask a teammate whether a value looks right. What should you have done instead?**
<details><summary>Answer</summary>Reference the rows by primary key/ID and let your teammate query them directly in an environment with the same access controls as the source, or route the export through the named staging area with an owner and destruction deadline — not a chat message, which has its own retention and search index outside your control.</details>

**3. Row counts match exactly between source and target. Is that sufficient verification?**
<details><summary>Answer</summary>No. Matching counts can coexist with transposed values, silently truncated fields, or corrupted rows. Checksums over key fields, aggregate sums on numeric columns, and null-rate checks catch classes of error that row counts alone cannot.</details>

**4. A staging table created during a migration is still in the database three months later. Who is at fault?**
<details><summary>Answer</summary>Whoever created it without registering an owner and a destruction deadline at creation time. "I meant to drop it" is not a control — a scheduled deadline recorded up front is.</details>

**5. During a migration, a batch fails partway through. What should already be true so this isn't a crisis?**
<details><summary>Answer</summary>The batch should have been wrapped in an explicit transaction with all-or-nothing commit, so the failure leaves the target in its pre-batch state rather than a half-loaded, ambiguous one — and the source should still be untouched, per <a href="./L02-never-destroy-the-source.md">never destroying the source</a>.</details>

**6. Why is a null-rate check useful when a row-count check already passed?**
<details><summary>Answer</summary>A row can survive the migration and still be wrong — a failed type coercion or a missed foreign-key lookup can turn a populated column into NULL without changing how many rows exist. Null-rate comparison catches this class of silent corruption that row counts cannot see.</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: staging area, reconciliation, checksum, referential integrity, PITR, blast radius, movement record.

## Going deeper

- [processes/data-migration-safety](../../processes/data-migration-safety/_index.md) — the runbook mechanics of executing a safe migration; this lesson owns the auditable record, that one owns the how-to.
- [database-migrations-schema-evolution](../../database-migrations-schema-evolution/_index.md) — schema-change specifics when the move also changes structure, not just location.
- [L02: Never Destroy the Source](./L02-never-destroy-the-source.md) — the copy-verify-then-remove sequence this lesson's staging discipline depends on.
- [L04: Manage Blast Radius](./L04-manage-blast-radius.md) — scoping the credentials used during the move itself.
- [L08: Non-Production Data](./L08-non-production-data.md) — masking and subsetting when a staging copy is destined for a lower environment rather than straight destruction.
- [test-data-management](../../test-data-management/_index.md) — if any artifact from this transfer is repurposed as test data rather than destroyed.
