# The First Principle: Never Destroy the Source

> A MOVE is a COPY and a DELETE welded together so tightly you can't inspect the seam. Pull them apart, and the gap between them is where safety lives.

**Tier:** Novice
**Lesson handle:** data-custody/lessons/L02-never-destroy-the-source.md

## TL;DR

Never move data — copy it, verify the copy independently, and delete the source later, on a different day, gated on a verification artifact a second person could sign off on. "The job didn't throw" is not verification. Real verification means someone measured both sides and can point at the measurement.

## Intuition

Think about how you'd feel handing a friend the only copy of an irreplaceable photo album to scan. You wouldn't say "here, mail me the album, and once the scans are in your inbox, throw the album out." You'd say "scan it, send me the scans, let me open every one and count them against what's in the album — and *then* you can recycle it." The interval between the scan and the recycling is the whole point. It's the window where a mistake is still just a mistake, not a loss.

Database migrations get treated with less care than a photo album, constantly. `SELECT ... INTO`, ETL jobs, `mongodump`/`mongorestore`, a script that reads rows from SQL Server and writes them to Postgres — all of it happens under time pressure, and the fastest-looking path is always the one that deletes the source as soon as the write succeeds, because "it obviously worked." Deleting the source at that moment converts every latent bug in your transfer logic — a truncated string, a silently coerced NULL, a timezone shift, a decimal that lost two digits of precision — from "an annoying thing to fix" into "permanently, unrecoverably gone." The principle in this lesson exists to make sure that conversion never happens by accident.

## What's actually happening

A MOVE operation — whether it's a literal `MOVE`/`RENAME`, or the informal pattern of "copy the rows, then `TRUNCATE` the source table" — fuses two logically separate actions: **copy** and **delete**. Fusing them removes your only chance to inspect the state in between. If the copy was subtly wrong, you find out only after the source is gone, at which point "subtly wrong" has become "permanently wrong."

Splitting COPY and DELETE into two operations, separated by time, buys you the one thing that matters: **a window in which both copies exist and disagreement between them is still detectable.** While both copies are live, any mismatch — a row count off by nine, a checksum that doesn't match, a column that's suddenly 40% NULL — is just information. The moment the source is gone, the same mismatch is an unanswerable question.

This is not a call for infinite caution or hoarding every table forever. It's a call for a specific, deliberate delay, gated on a specific, deliberate check.

## The principle, stated precisely

**The commitment:** I will not remove data from its source location until an independent verification artifact exists — one built by measuring both the source and the target — that a second person could review and agree with.

What this rules out, explicitly:

- Any script or migration job that deletes, truncates, or drops the source as its last automated step, with no human gate in between.
- Treating "the ETL job exited 0" or "the migration tool reported success" as verification. Exit code 0 means the process didn't throw an unhandled exception. It says nothing about whether the data that arrived is the data that left.
- Streaming a transfer directly from source to target with no retained intermediate artifact (e.g., piping `mysqldump` straight into a restore command over a network socket, with nothing written to disk). If the pipe breaks, drops rows, or corrupts data mid-stream, you have no artifact to compare against and no way to re-run the exact transfer that happened.
- Deleting the source "later" where "later" means "whenever I remember" rather than a scheduled step gated on a verification artifact existing.
- `UPDATE`-in-place or `DELETE`-after-read patterns that consume the source as they go, so a bug discovered at row 40,000 has already destroyed rows 1 through 39,999 of the source.

## The workflow (copy this)

Three separately-runnable steps. Each one should be a thing you could stop after, walk away from, and resume the next day without having lost anything.

**Step 1 — Copy.** Move data into the target without touching the source. Prefer forms that leave a durable, inspectable trace over forms that stream and discard.

```sql
-- Postgres → Postgres (or cross-schema), preferred over row-by-row app code:
-- leaves the source table completely untouched.
INSERT INTO target_schema.claims (id, tenant_id, amount_cents, filed_at)
SELECT id, tenant_id, amount_cents, filed_at
FROM   source_schema.claims
WHERE  filed_at >= '2026-01-01';
```

```bash
# Postgres logical dump to a RETAINED FILE, not a streamed pipe into psql.
# The file is the artifact you'll verify against and the thing you keep
# until the delete step is authorized.
pg_dump --format=custom --file=/backups/claims_2026-08-05.dump \
  --table=claims mydb

# The bad version of this (avoid): streaming straight into the target
# with nothing retained if it fails partway:
#   pg_dump mydb | psql target_db      <-- no artifact, no replay, no diff
```

For SQL Server → Postgres, the same shape applies: export to a retained intermediate (BCP file, CSV, or a staging table) rather than a live cross-database link that both reads and can accidentally trigger a cleanup job on the source side.

**Step 2 — Verify.** Covered in depth in the next section. This step produces an artifact — a file, a query result set saved somewhere, a comment on the ticket — not just a feeling that it probably worked.

**Step 3 — Remove, later, on a different day, gated on the artifact.** The deletion of the source is its own change, ideally its own ticket, that references the verification artifact from Step 2 and cannot proceed without it existing. "Later" should mean a scheduled, deliberate step — not an automatic tail end of the same job that did the copy.

```mermaid
sequenceDiagram
    participant S as Source
    participant T as Target
    participant V as Verification artifact
    participant D as Second person

    Note over S,T: Day 1 - Copy
    S->>T: INSERT INTO target SELECT * FROM source
    Note over S,T: Both copies now exist

    Note over S,T: Day 1-2 - Verify (source untouched)
    S->>V: counts, checksums, sums, null-rates
    T->>V: counts, checksums, sums, null-rates
    V->>D: artifact reviewed and agreed with

    Note over S: Gap - disagreement still detectable here
    rect rgb(200,200,200)
    Note over S,T: The window: source is safe, mismatch is just data
    end

    Note over S,D: Day 3+ - Remove, only after D signs off
    D->>S: authorize deletion referencing artifact
    S--xS: source removed
```
*The copy and the removal are separated by a verification artifact and, ideally, a day — that gap is the whole point of the principle.*

## How you prove you held it

A principle nobody can check is decoration. Here is what "verified" means in enforceable terms, and what "the job said success" actually tells you, which is almost nothing:

> "The job said success" means the process did not throw an unhandled exception. It does not mean the right rows arrived, that they arrived with the right values, or that none were silently dropped, duplicated, or coerced into something else. A job can report success while having written zero rows, or while having truncated every VARCHAR column at 255 characters, or while having quietly turned every `NULL` amount into `0`.

Real verification is **independent measurement of both sides**, producing an artifact:

1. **Row counts, per table and per partition, with every variance named.** Not just `SELECT COUNT(*)` on each side — count within each meaningful partition (per tenant, per date range, per status) so an aggregate match doesn't hide a partition that's off by exactly the amount another partition is over by. Any variance must be traced to a specific, named transformation rule (a documented dedup step, a filter on `WHERE deleted_at IS NULL`) — never left as "close enough."

   ```sql
   -- Source
   SELECT tenant_id, count(*) AS source_count
   FROM   source_schema.claims
   GROUP  BY tenant_id;

   -- Target
   SELECT tenant_id, count(*) AS target_count
   FROM   target_schema.claims
   GROUP  BY tenant_id;

   -- Diff the two result sets. Every non-zero row needs a name, not a shrug.
   ```

2. **Checksums over key fields.** A SHA-256 (or similar) computed over a canonicalized concatenation of the row's key columns on each side, compared per row or aggregated. Catches transposition and encoding issues that a raw count would never surface.

3. **Aggregate sums on numeric/money columns.** If `claims.amount_cents` sums to a different total on the target than the source, you have a truncation, a rounding, or a duplication bug — and you want to know that while the source still exists to re-derive the correct number from.

   ```sql
   SELECT sum(amount_cents) FROM source_schema.claims;
   SELECT sum(amount_cents) FROM target_schema.claims;
   ```

4. **Per-column null-rate comparison.** A silently failed type coercion (a date parse that swallowed errors, a foreign key join that didn't match) shows up as a column that was 2% NULL in the source suddenly being 40% NULL in the target — and nothing else about the migration will surface that on its own.

   ```sql
   SELECT
     count(*) FILTER (WHERE filed_at IS NULL)::float / count(*) AS null_rate
   FROM target_schema.claims;
   -- Compare against the same query on the source.
   ```

5. **Referential integrity on the target.** Confirm foreign keys resolve — a `claims.patient_id` that no longer finds a `patients.id` is invisible in a row count but is a real data-loss event for anyone querying the target later.

6. **End-to-end spot-checks of known records.** Pick a handful of records you can describe from memory or from a support ticket — a specific claim number, a specific account — and manually confirm every field matches between source and target. Automated checks catch systematic errors; spot-checks catch the one weird row that the automated checks weren't built to notice.

**The rule, stated as a gate:** nothing is deleted from the source until an artifact combining 1–6 exists somewhere durable — a file, a ticket comment, a saved query result — and a second person, not just the person who ran the migration, has looked at it and agrees it says what it appears to say.

## Produce the artifact

A minimal but real artifact is a short markdown or text file, checked into the migration ticket, that looks like this:

```
Migration: claims table, SQL Server -> Postgres, 2026-08-05
Source: SqlServerProd.dbo.Claims (WHERE FiledAt >= '2026-01-01')
Target: postgres_prod.claims_schema.claims

Row counts (source / target), by tenant:
  tenant 1001: 48213 / 48213  OK
  tenant 1002: 19004 / 19004  OK
  tenant 1003: 7711  / 7702   MISMATCH -> traced to 9 soft-deleted rows
                               (IsDeleted=1) excluded by design; filter confirmed
                               against migration script line 42.

Sum(AmountCents): source 8842011300 / target 8842011300  MATCH

Null-rate FiledAt: source 0.3% / target 0.3%  MATCH
Null-rate PatientId: source 0.0% / target 0.0%  MATCH

Referential check: 0 orphaned patient_id in target  OK

Spot-check (5 known claims by claim_number): all fields match  OK

Reviewed by: [second person], 2026-08-05
Source deletion authorized: NOT YET (schedule for 2026-08-08, after 3-day hold)
```

That file — not the migration job's exit code — is what gates Step 3.

## Pitfalls

- **Treating a streamed pipe as a copy.** If your "copy" is `mysqldump | mysql` or an ETL tool with "sync" mode and no retained intermediate, a mid-stream failure leaves you with neither a complete source-side artifact nor a complete target — and no way to know which rows made it. Retain the intermediate file.
- **Verifying against the wrong baseline.** If you compute your target checksum from the same buggy transform that computed the target data, you'll get a matching checksum for wrong data. Verification queries should run independently against the raw source, not through the migration code path.
- **Letting "later" mean "never scheduled."** A source table that was supposed to be deleted "after we verify" and is still sitting there eight months later isn't caution — it's an unmanaged extra copy of sensitive data with none of the deletion discipline it was promised. Schedule the deletion as its own dated step once the artifact exists.
- **Skipping partition-level counts because the aggregate matched.** Aggregates can match by coincidence when one partition is missing rows another partition duplicated. Always check the granularity where a real transformation rule (like a tenant filter) would actually show up.
- **Confusing "the storage cost of keeping both copies" with "the cost of losing one."** Storage is cheap and bounded. Irrecoverable loss of production data — PHI, financial records — is neither. When the two costs get weighed against each other under deadline pressure, that comparison itself is the tell that a corner is about to be cut.

## Common misconception

> "The migration tool has built-in validation, so I don't need to run my own checks."

Most tool-provided "validation" confirms that the tool completed its own internal steps without erroring — it is the same category of signal as "the job said success." It rarely does independent, orthogonal measurement against both source and target using logic separate from the transfer logic itself. Treat tool-reported validation as a nice-to-have, not a replacement for the checks in this lesson.

> "We took a backup before we started, so deleting the source right after the copy is fine — we can always restore."

A backup you haven't tested restoring is a hypothesis, not a safety net (see [L03](./L03-every-operation-is-reversible.md)). Even a good backup restores you to *before the migration*, not to *a verified, working target you can compare against* — it doesn't tell you whether today's copy was correct, it just rewinds the clock. That's a materially weaker guarantee than a verification artifact plus a live source you can still query.

## Check yourself

<details>
<summary>1. A colleague says the migration script returned exit code 0 and asks if it's safe to drop the source table. What do you tell them?</summary>

Exit code 0 only means the process didn't throw. It says nothing about row counts, sums, null rates, or whether the right data actually arrived. Ask for the verification artifact — independent counts and checksums on both sides — before any deletion is authorized.
</details>

<details>
<summary>2. Why does verification need to happen per-partition (e.g., per tenant) rather than just as a single aggregate count?</summary>

Aggregate counts can match by coincidence — one partition missing rows can offset another partition that duplicated rows. Per-partition counts catch mismatches that cancel out in the aggregate.
</details>

<details>
<summary>3. You piped `pg_dump` directly into `psql` on the target with no intermediate file, and the connection dropped partway through. What's the problem with this setup, independent of the drop itself?</summary>

With no retained intermediate artifact, there's nothing to verify against and nothing to safely re-run — you don't know which rows made it across, and you have no durable file to checksum or replay. The fix is dumping to a retained file first, then loading from that file.
</details>

<details>
<summary>4. A column that was 2% NULL in the source is 35% NULL in the target, but the row counts match exactly. What likely happened, and would a row-count check alone have caught it?</summary>

Likely a silently failed transform on that specific column — a date parse or a join that didn't match for many rows, writing NULL instead of erroring. Row counts alone would not catch this; it requires a per-column null-rate comparison.
</details>

<details>
<summary>5. Why is "we have a backup" not equivalent to "we verified the migration"?</summary>

A backup restores you to the state before the migration, and only if it has actually been tested — it says nothing about whether the migration's output is correct. Verification is an independent measurement of the migration's actual result; a backup is just a rewind option.
</details>

<details>
<summary>6. Someone wants to add the source table deletion as the last automated step of the migration script itself, right after the copy succeeds. What's wrong with that design, and what should it look like instead?</summary>

It fuses copy and delete back together, removing the inspection window the whole principle depends on, and it gates deletion on "the script didn't throw" rather than on a reviewed verification artifact. Deletion should be its own separately-run, separately-scheduled step that explicitly requires the artifact to exist and a second person's sign-off first.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for definitions of: verification artifact, blast radius, staging area, checksum, referential integrity, PITR.

## Going deeper

- [L03 — Every Operation Is Reversible](./L03-every-operation-is-reversible.md) — designing the undo before the do, and why an untested backup is a hypothesis.
- [L04 — Manage Blast Radius](./L04-manage-blast-radius.md) — the containment side of custody: how much one mistake can touch.
- [L06 — Chain of Custody in Motion](./L06-chain-of-custody-in-motion.md) — the integrity technique set (checksums, aggregate sums, two-phase validation) applied across a full multi-artifact transfer.
- [../../processes/data-migration-safety/_index.md](../../processes/data-migration-safety/_index.md) — the mechanics of running a safe migration end to end; this lesson owns the custody principle behind one of its steps, not the runbook itself.
- [../../database-migrations-schema-evolution/_index.md](../../database-migrations-schema-evolution/_index.md) — schema change as its own discipline, distinct from data custody.
