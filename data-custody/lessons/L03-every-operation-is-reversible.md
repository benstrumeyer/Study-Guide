# The Second Principle: Every Operation Is Reversible

> Reversibility is engineered before the operation runs, not discovered after it fails. If you can't write the undo, the operation isn't ready.

**Tier:** Novice
**Lesson handle:** L03-every-operation-is-reversible

## TL;DR

Before you run anything against sensitive data, write the exact command sequence that undoes it — and paste that sequence into the ticket. "We have backups" is not an answer to "what do you run"; a backup you have never restored is a hypothesis about the past, not a plan for the next twenty minutes. Point-in-time recovery (PITR) is a real mechanism with real limits: know how long it takes and when it was last proven to work. Underneath the dramatic recovery machinery sit cheap daily habits — soft delete, append-only correction rows, explicit transaction boundaries, and side-table snapshots by primary key — that make most operations reversible without ever touching a backup at all.

## Intuition

Picture two engineers, both about to run an UPDATE against a claims table. The first has confirmed the row count, drafted the WHERE clause, and hit enter. The second has done the same thing, but before hitting enter they wrote down: "if this is wrong, I run `UPDATE claims SET status = t.old_status FROM claims_undo_20260805 t WHERE claims.id = t.id`." Both engineers might type identical UPDATE statements. Only one of them has actually finished the job.

That's the whole lesson. Reversibility isn't a property some operations happen to have — it's a decision you make before the operation runs, expressed as a second piece of code sitting next to the first. If nobody wrote the second piece of code, the first one isn't ready to ship, no matter how correct its WHERE clause looks.

This is [L02](./L02-never-destroy-the-source.md)'s sibling principle. L02 said: don't destroy the source, so a disagreement between copies is still detectable. L03 says: for everything else — the update, the delete, the migration step that isn't a straightforward copy — design the exit before you take the entrance.

## What's actually happening

The failure mode this principle defends against isn't "the operation was wrong." Operations are sometimes wrong; that's expected of any process involving humans and production data. The failure mode is: the operation was wrong, and by the time anyone noticed, there was no clean way back — because "clean way back" was never designed, only assumed.

The assumption usually takes one of three forms, and all three are self-deception dressed as competence:

1. **"We have backups."** True, probably. But a backup is a claim about a process, not a proof of one. Has anyone actually restored from it in the last quarter? Into what, in how long, and did the restored data match anything real? If the answer is "I assume so," you don't have a backup strategy — you have an unfalsified hypothesis sitting in object storage.
2. **"I can always run the reverse query."** Maybe. But can you write that reverse query *right now*, before the forward one runs? If you can't, that's diagnostic: it usually means the forward operation destroys information the reverse would need (the old value, the row that existed, the mapping from old ID to new). An operation whose undo you can't articulate in advance is an operation you don't yet understand well enough to run.
3. **"It's just a small table, I'll fix it by hand if something's wrong."** This is the same self-deception at a smaller blast radius (see [L04](./L04-manage-blast-radius.md) for blast radius as its own principle) — "I'll figure out the fix under pressure, with less information than I have now, while people are asking me what happened" is not a fix strategy, it's a hope.

The correcting move is the same in all three cases: **the rollback is a deliverable, written at design time, verified before the forward operation runs — not improvised at incident time.**

## The principle, stated precisely

**Commitment:** Before any operation touches sensitive data, its reversal exists as a specific, runnable procedure — written down, and where practical, tested — and that procedure is attached to the ticket alongside the operation itself.

**What this rules out:**

- Running a mutating operation against production PII/PHI/financial data with no rollback script written, on the theory that "backups exist."
- Treating "I could restore from the nightly snapshot" as equivalent to "I have a tested restore procedure with a known duration."
- Irreversible operations (hard deletes, in-place overwrites that discard the old value, DDL that drops columns) run directly against live data with no staging step, when a reversible equivalent (soft delete, corrections row, add-then-later-drop) was available.
- Treating a passing test suite or "the job didn't error" as evidence the operation is safe to leave un-reversed (this is the same "the job said success" self-deception named in L02 — it means the process didn't throw, not that the result is correct).
- A rollback script that exists only in someone's head or shell history, not in the ticket, not reviewed, not runnable by someone other than its author.

## The workflow (copy this)

```text
1. Before writing the forward operation, write the reverse operation.
   - What does the reverse need to know that the forward is about to destroy?
   - If the answer is "the old value" or "which rows changed" — snapshot it
     first (see side-table pattern below). Don't skip this because the
     forward operation "should" be safe.

2. Paste both — forward and reverse — into the ticket before execution.
   Reviewer reads both, not just the forward.

3. State the blast radius and the reversal time budget:
   "If this is wrong in an hour, what exactly do I run, and how long
   does it take?" Answer in the ticket, not from memory during an incident.

4. Run the forward operation inside an explicit transaction where the
   engine supports it. Inspect before COMMIT (see transaction-boundary
   pattern below).

5. Record what ran, when, against what row count, and where the
   reversal artifact lives (side table, backup ID, WAL target LSN/time).

6. On a documented schedule, actually exercise a restore path — not
   the specific incident, the general capability — so "we have backups"
   is a demonstrated fact, not a belief.
```

```mermaid
flowchart LR
    A["Write the forward\noperation"] --> B["Write the reverse\noperation FIRST"]
    B --> C{"Can you write\nthe reverse?"}
    C -- "No" --> D["Not ready. Snapshot\nwhat the reverse needs\n(old values, row IDs)"]
    D --> B
    C -- "Yes" --> E["Paste both into\nthe ticket"]
    E --> F["Run forward inside\nexplicit transaction"]
    F --> G["Inspect before COMMIT"]
    G --> H["Record artifact +\nreversal location"]
```
*The undo is designed and written before the do; the transaction gives you one more inspection point after.*

## How you prove you held it

The checkable artifact for this principle is the ticket itself, not your memory of having been careful. A ticket for any mutating operation against sensitive data should contain, before execution:

- The forward statement (with the actual WHERE clause, not a paraphrase).
- The reverse statement or restore procedure, naming the specific snapshot/table/backup ID it depends on.
- The row count the forward operation is expected to touch (see [L04](./L04-manage-blast-radius.md) for the `COUNT(*)`-first habit that produces this number).
- The answer to: "if this is wrong in an hour, what exactly do I run, and how long does that take?"
- For anything relying on backup/PITR restore rather than an in-database undo: the date the restore path was last actually exercised, and its measured duration.

A second person should be able to read the ticket and run the reversal without asking you anything. If they'd have to ask you something, the artifact isn't finished.

## Produce the artifact

**Snapshot-by-primary-key before a batch update (Postgres), so the undo is a join:**

```sql
-- Before the change: snapshot exactly the rows about to be touched.
CREATE TABLE claims_undo_20260805 AS
SELECT id, status, updated_at
FROM claims
WHERE tenant_id = 42 AND status = 'pending_review';

-- The forward operation, inside an explicit transaction, inspected
-- before commit.
BEGIN;

UPDATE claims
SET status = 'escalated'
WHERE tenant_id = 42 AND status = 'pending_review';

-- Inspect: does the row count match what claims_undo_20260805 has?
SELECT count(*) FROM claims
WHERE tenant_id = 42 AND status = 'escalated';

COMMIT; -- only after the inspection above matches expectations

-- The reversal, if needed later — it's a join, not a guess:
UPDATE claims c
SET status = u.status
FROM claims_undo_20260805 u
WHERE c.id = u.id;
```

**Soft delete, with the hard delete as a separate, later, boring job:**

```sql
-- Forward operation: never a hard DELETE on first contact.
UPDATE accounts
SET deleted_at = now(), deleted_by = 'ben@company.com'
WHERE id = 88213;

-- Reversal, trivially, any time before the hard-delete job runs:
UPDATE accounts SET deleted_at = NULL, deleted_by = NULL WHERE id = 88213;

-- The hard-delete job (separate script, separate schedule, runs only
-- on rows soft-deleted more than N days ago — see L02 for why the
-- delete-later step is deliberately boring and separately gated):
DELETE FROM accounts
WHERE deleted_at IS NOT NULL AND deleted_at < now() - interval '30 days';
```

**Append-only / corrections-row thinking, as financial ledgers actually do it:**

```sql
-- Wrong instinct: UPDATE the balance in place. Now the old value is gone
-- and "what did we believe an hour ago" is unanswerable.

-- Ledger instinct: never overwrite a monetary fact, append a correction.
INSERT INTO ledger_entries (account_id, amount, entry_type, reason, created_at)
VALUES (88213, -42.50, 'correction', 'duplicate charge reversal', now());

-- The balance is always a SUM over ledger_entries, never a stored,
-- overwritten number. The reversal of a correction is just another
-- correction row — the history of what was believed, and when, survives.
```

**PITR, honestly, with the tool that checks it without a full restore:**

```bash
# Postgres: a base backup plus continuously archived WAL lets you replay
# forward to any target timestamp within your retention window.
# pg_verifybackup checks a base backup's integrity WITHOUT doing a full
# restore — run this regularly, it's cheap insurance that the base
# backup itself isn't silently corrupt.
pg_verifybackup /var/backups/pg_base_2026-08-05

# The actual restore-to-a-point-in-time is a separate, much more
# expensive operation: restore the base backup, then replay WAL up to
# recovery_target_time. That's the operation you should have TIMED,
# not assumed, before you need it during an incident.
```

```bash
# MySQL: base backup (e.g. mysqldump or a snapshot) plus binlog replay
# of events after the base backup's position, up to the target time.
mysqlbinlog --start-datetime="2026-08-05 09:00:00" \
            --stop-datetime="2026-08-05 09:42:00" \
            binlog.000123 | mysql -u root -p
```

SQL Server also supports point-in-time recovery via a full-plus-log backup chain, but its specific mechanics weren't verified for this lesson — check current Microsoft documentation before relying on a specific command sequence rather than the general shape described here.

**The restore drill — the thing that turns "we have backups" from a belief into a fact:**

```text
On a documented schedule (monthly is a common cadence):
1. Restore the latest backup into a throwaway, network-isolated
   scratch database — never restore an untested backup toward
   anything that could be mistaken for production.
2. Compare row counts on a handful of key tables against source.
3. Spot-check a small number of known records by primary key —
   values you can independently verify are correct.
4. Record: which backup, restore duration, what you checked, pass/fail.
5. Tear the scratch environment down. Nothing persists past the drill.
```

The point isn't the individual drill — it's that "how long does a restore take, and does it work" stops being a guess made during an incident and becomes a number you already have, dated, on file.

## Pitfalls

- **Writing the rollback after the forward operation, not before.** By definition this means you ran something you didn't yet know how to undo. If you only wrote the reverse once the forward one was already committed, you got lucky, not disciplined.
- **A rollback that depends on a backup you've never restored.** This is "we have backups" wearing a lab coat. Cite the last actual restore date or the rollback claim is unverified.
- **DELETE where soft-delete would do.** Once a row is gone, "reversible" now means "restore from backup," which is a much slower, much less certain path than a boring `deleted_at IS NULL` flip.
- **In-place UPDATE that discards the old value with no snapshot.** If you didn't capture the prior state somewhere (side table, corrections row, WAL), the update is only reversible by full restore — a heavier tool than the situation usually deserves.
- **Trusting `pg_verifybackup` (or equivalent) as proof the *restore* works.** It verifies the backup artifact's integrity, not that recovery to a target time actually succeeds in the stated duration. Both checks matter; they check different things.
- **Batch operations with no transaction boundary at all**, so a failure partway through leaves the data in a state that is neither the old state nor the new one — the worst outcome, because now there isn't even a clean "before" to roll back to.
- **Treating the restore drill as a one-time proof.** A backup path that worked in Q1 and hasn't been exercised since is back to being a hypothesis by Q3. Reversibility is a maintained capability, not a certificate you earn once.

## Common misconception

> "We take nightly backups, so anything can be undone."

A backup you have not restored is an assumption about the past, not a capability you currently hold. The question that actually matters isn't "do backups exist" — it's "what is the exact command sequence, how long does it take, and when did it last succeed against this system, verified by someone checking the restored data, not just the exit code." If you can't answer that with a date, you don't have reversibility — you have an untested belief that happens to be stored on a disk somewhere.

> "It's SELECT-based logic, so it's read-only and doesn't need a rollback plan."

The rollback principle applies to the *operation*, not just to writes. A migration that reads production, transforms, and writes elsewhere still needs the destination side reversible — and if the read informs a downstream decision (an escalation, a notification, a payout), that decision may need its own undo even though no row was mutated.

## Check yourself

<details>
<summary>1. You're about to run a batch UPDATE against 40,000 rows in a claims table. What's the first thing you write — not the UPDATE statement itself?</summary>

The reverse operation, or the snapshot step that makes a reverse operation possible (e.g., a `CREATE TABLE claims_undo_YYYYMMDD AS SELECT ... WHERE <same predicate>` capturing current values before the UPDATE runs). If you can't write the reverse, the forward operation isn't ready to run.
</details>

<details>
<summary>2. Your team says "we're fine, we have nightly backups." What two follow-up questions turn that from a belief into a verified fact?</summary>

"When did we last actually restore one, into what, and did we check the data?" and "How long does a restore-to-point-in-time actually take?" Without dated answers to both, "we have backups" is unfalsified, not verified.
</details>

<details>
<summary>3. Why is a hard DELETE worse for reversibility than a soft delete with `deleted_at`, even if both are followed eventually by the same physical removal?</summary>

The soft delete keeps the row (and its exact prior state) live and trivially reversible — flip `deleted_at` back to NULL — right up until the later, separately-scheduled hard-delete job runs. A hard DELETE collapses "undo" immediately to "full restore from backup," a slower and less certain path, from the very first moment.
</details>

<details>
<summary>4. What does `pg_verifybackup` actually verify, and what does it NOT tell you?</summary>

It verifies the integrity of a base backup — that the backup artifact itself isn't corrupt — without performing a full restore. It does NOT tell you that a point-in-time recovery using that backup plus WAL replay will actually succeed, nor how long that recovery takes. Those require an actual restore drill.
</details>

<details>
<summary>5. In the ledger/corrections-row pattern, how do you "undo" a correction that turns out to be wrong?</summary>

You append another correction row reversing it — you never edit or delete the original entry. The balance is a running sum over all entries, so the full history of what was believed and when remains intact, and the "undo" is itself just one more auditable row.
</details>

<details>
<summary>6. What's the actual test this whole lesson reduces to?</summary>

"If this is wrong in an hour, what exactly do I run?" If you can't answer that in one specific, runnable sentence before the operation executes, the operation isn't ready — regardless of how confident you are in the forward logic.
</details>

## Terms used

See [../dictionary.md](../dictionary.md) for: PITR (point-in-time recovery), WAL (write-ahead log), soft delete, blast radius, transaction boundary, snapshot (side-table sense), corrections row.

## Going deeper

- [L02 — Never Destroy the Source](./L02-never-destroy-the-source.md): the sibling principle — splitting COPY from DELETE to preserve an inspection window, and what "verified" actually means before you remove anything.
- [L04 — Manage Blast Radius](./L04-manage-blast-radius.md): the escalation ladder (COUNT → SELECT LIMIT → 1% in a transaction → throttled batch) that determines how much a single mistake, reversible or not, is allowed to touch.
- [../../resilience-failure-handling/_index.md](../../resilience-failure-handling/_index.md): rollback, retry, and recovery as a systems-reliability discipline — this lesson's operator-level habits sit on top of that foundation.
- [../../processes/data-migration-safety/_index.md](../../processes/data-migration-safety/_index.md): the full runbook mechanics for a safe migration, of which "write the rollback first" is one component.
- [../../database-migrations-schema-evolution/_index.md](../../database-migrations-schema-evolution/_index.md): reversible schema change specifically (down-migrations, additive-then-drop DDL patterns).
