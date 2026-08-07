---
title: "Data Custody — Debug Playbook: When It Goes Wrong"
---

# Data Custody — Debug Playbook

This is the "custody has already been breached, or a data operation just went sideways" playbook. It is not a
tutorial on what data custody is (start at [`_index.md`](./_index.md) and [`L01-custody-is-earned-not-granted.md`](./lessons/L01-custody-is-earned-not-granted.md)
for that) — it is the runbook for the twenty minutes after you realize something has gone wrong, and the days
after that.

Engineering guidance, not legal advice. Every disclosure-timing claim below is qualitative; check current law and
your organization's counsel before acting on a real incident.

Distinct from [`incident-response`](../incident-response/_index.md), which owns the general incident lifecycle
(declare, triage, postmortem, comms cadence) from the moment an incident is declared onward. This playbook is
specifically about the moment *before* that — recognizing that a data-custody boundary was crossed, containing it
without destroying evidence, and getting to the disclosure decision honestly. Once declared, hand off to your
org's incident-response process.

## Failure taxonomy

Each entry: the **signature** (how you first notice it) and the **first containment move** (do this before
anything else, before you start "fixing").

### Deleted the source before verifying

**Signature**: a migration script ran `DROP TABLE`, `TRUNCATE`, or an unconditional `DELETE` against the source
immediately after the copy step, with no verification gate between them — this is the exact failure
[`L02-never-destroy-the-source.md`](./lessons/L02-never-destroy-the-source.md) exists to prevent. You discover it
when someone asks for a row that used to exist and it isn't in the target either, or the target's row count is
lower than the source ever had.

**First move**: stop touching both databases. Do not re-run the migration "to fix it" — if the copy step itself
was flawed, re-running against a now-empty source makes it unrecoverable. Check whether the source's underlying
storage still has the data recoverable (transaction log, WAL, snapshot, or backup taken before the delete) before
anyone writes to either side again.

### An UPDATE without a WHERE

**Signature**: row count affected by the last statement is the full table, not the expected subset. This is
usually caught in real time — the terminal echoes "142,857 rows affected" when you expected 40 — or discovered
afterward when unrelated records show the same value.

**First move**: do not run a second UPDATE to try to undo it by hand. If you have an open transaction that hasn't
committed, `ROLLBACK` immediately and only that. If it already committed, stop and move to point-in-time recovery
(see Recovery, below) rather than attempting a manual reverse-UPDATE — you don't reliably know the prior values
for every row, and a second freehand statement is exactly how a bad situation becomes two bad situations.

### A migration that silently truncated

**Signature**: the job reported success — no thrown exception, exit code 0 — but a numeric or text column is
truncated, a date lost its time component, or a string got cut at a column-width boundary. Usually found much
later, in an aggregate that doesn't reconcile or a user complaint about a wrong value. This is precisely why
"the job said success" is not verification (see [`L02`](./lessons/L02-never-destroy-the-source.md) and
[`L06-chain-of-custody-in-motion.md`](./lessons/L06-chain-of-custody-in-motion.md)).

**First move**: do not attempt to "correct" the truncated values by guessing or reformatting in place — you may be
destroying the last evidence of what the correct value should have been if the source is already gone. Confirm the
source copy (or backup) still holds the untruncated values before writing anything to the target.

### A backfill that double-applied

**Signature**: a backfill job re-ran (crashed and was restarted without an idempotency check, or was manually
triggered twice) and financial or count columns are now roughly double what they should be, or a `+=`-style
backfill applied twice to the same rows.

**First move**: freeze the backfill job (kill switch, disable the scheduler entry, revoke its credential if
necessary) before diagnosing scope. Do not run a compensating "divide by two" script until you have confirmed
*which* rows were double-applied — a backfill rarely double-applies uniformly, and a blanket correction can
under- or over-correct rows that were only touched once.

### An irreversible operation discovered too late

**Signature**: someone finds, days or weeks later, that an operation had no rollback path — a hard delete that
skipped the soft-delete step, an in-place transform with no snapshot, a `pg_dump` that was never taken before a
schema-destroying migration. There is no "first ten minutes" here in the usual sense; the window already closed.

**First move**: do not pretend a rollback exists. State plainly what was and wasn't preserved, and move directly
to Assessing blast radius to scope exactly what is unrecoverable versus what can be reconstructed from adjacent
systems (audit logs, upstream source-of-truth systems, replicas that lag behind the change).

### A credential committed to git

**Signature**: `git log -p` or a scanning tool (Gitleaks, TruffleHog, GitHub secret scanning) surfaces a
connection string, API key, or password in a commit — possibly already pushed, possibly already merged.

**First move**: **rotate the credential first.** Do not start with `git filter-repo`/BFG history rewriting — per
[`L07-secret-custody.md`](./lessons/L07-secret-custody.md), removing the string from history does nothing to the
credential itself, which is already valid at the issuing system and already held by anyone who cloned or scraped
the repo before the rewrite. Revoke and reissue, confirm the old value is dead (a test call against the old
credential should now fail), *then* clean history if the org still wants that for hygiene.

### Production data copied into staging

**Signature**: someone notices real customer or patient names, working emails, or real account balances in a
non-production environment — often surfaced by an unmasked value appearing in a screenshot, a test-run email
actually delivering, or a routine non-prod sensitivity scan (see
[`L08-non-production-data.md`](./lessons/L08-non-production-data.md)) finding a match.

**First move**: restrict access to the non-prod environment immediately (it has weaker controls by design — that
is the whole problem). Do not simply delete the copy yet; you first need to know how long it has been there, who
had access, and whether it left that environment (synced to a developer's laptop, exported to a CSV, logged) before
you can scope the incident.

### PII in logs or error reports

**Signature**: a log line, error-tracking event, or APM trace contains a name, SSN, account number, or full
request/response body with sensitive fields — usually found when reviewing logs for an unrelated bug, or by a
log-scrubbing audit.

**First move**: identify every sink the log line reached — the log aggregator, any downstream export, any
third-party error-tracking service (this is also a "third-party custody is still your custody" case per
[`L05-completing-the-list.md`](./lessons/L05-completing-the-list.md)) — before deciding whether deletion is even
possible everywhere it landed. Stop the leak at the source (fix the logging statement) as a parallel, not
substitute, action.

### An export sent to the wrong recipient

**Signature**: a report, CSV, or database extract was emailed, shared via a link, or granted to a person or group
who should not have had access — wrong distribution list, a stale permission on a shared drive, a copy-paste
error on a recipient address.

**First move**: attempt to revoke access at the sharing layer immediately (recall the email if the mail system
supports it, revoke the share link, remove the permission) — understanding this may not fully undo exposure if the
recipient already opened or downloaded it. Record exactly what was sent, to whom, and when; this is the first fact
the disclosure decision will need.

### Retention blown past

**Signature**: a scheduled deletion job silently stopped running (cron disabled, credential expired, job
throwing and alerting nobody), and an audit or a query later shows records older than the documented retention
window still present — in the primary table, in backups, or in an analytics copy.

**First move**: do not mass-delete the overdue records immediately as a reflex — first confirm none of them are
subject to a legal hold or an open dispute that requires their retention despite the policy, and record how long
the retention job had been silently failing (this duration is itself a fact the disclosure decision needs).

## The first ten minutes

1. **Halt the job.** Kill the running process, disable the scheduled task, or revoke the actor's active session —
   whichever stops new writes fastest. Do this before diagnosing root cause.
2. **Revoke the credential**, if the operation ran under one that is still live, per the blast-radius controls in
   [`L04-manage-blast-radius.md`](./lessons/L04-manage-blast-radius.md). A credential that caused unintended writes
   should not remain usable while you investigate.
3. **Preserve evidence before cleaning anything up.** This is the single most important discipline in this
   playbook, and it is the one under the most pressure to skip.

**Why preserving evidence comes before cleanup**: the access logs, the query history, the exact row set touched,
the timestamp of the first bad write — these are the only record of what actually happened, and they are also
exactly what remediation tends to overwrite. If you restore from backup before capturing the current (bad) state,
you can no longer answer "how many rows were affected" or "was this read by anyone before I noticed." If you
rotate a credential before pulling its access log for the window in question, you may lose the ability to
distinguish "touched by the bug" from "touched by a person." Scoping a breach or a bad migration depends on
evidence that a hasty fix destroys. Capture first:

```sql
-- capture a frozen snapshot of the affected rows before touching anything further
CREATE TABLE incident_2026_08_05_snapshot AS
SELECT * FROM claims WHERE updated_at >= '2026-08-05 14:00:00';
```

```bash
# capture access/audit logs for the affected window before rotating credentials
# (adapt to your logging system — this is illustrative, not a specific product's syntax)
audit-log export --from "2026-08-05T14:00:00Z" --to "2026-08-05T14:45:00Z" --user svc_migration > incident_access_log.json
```

Only after both are captured do you move to remediation.

## Assessing blast radius

Real queries to answer "what was touched, how many rows, whose data, over what window" — the same discipline as
the four-step ladder in [`L04`](./lessons/L04-manage-blast-radius.md), run in reverse as forensics rather than as a
pre-flight check.

```sql
-- how many rows, and over what window
SELECT COUNT(*), MIN(updated_at), MAX(updated_at)
FROM claims
WHERE updated_at BETWEEN '2026-08-05 14:00:00' AND '2026-08-05 14:45:00';
```

```sql
-- whose data — never trust "internal test records only" as an assumption; check it
SELECT tenant_id, COUNT(*) AS rows_affected
FROM claims
WHERE updated_at BETWEEN '2026-08-05 14:00:00' AND '2026-08-05 14:45:00'
GROUP BY tenant_id
ORDER BY rows_affected DESC;
```

```sql
-- did this touch data classified as sensitive (PHI, PANs, etc.) — join to your classification,
-- don't assume by table name alone
SELECT c.tenant_id, c.id, c.updated_at
FROM claims c
JOIN data_classification dc ON dc.table_name = 'claims' AND dc.sensitivity = 'PHI'
WHERE c.updated_at BETWEEN '2026-08-05 14:00:00' AND '2026-08-05 14:45:00';
```

```sql
-- who read this patient's record last month? — the attributable-action query from L05,
-- now used to answer "was this actually accessed by anyone, or just technically exposed"
SELECT actor, accessed_at, query_text
FROM access_log
WHERE record_id = 'patient-12345'
  AND accessed_at >= now() - interval '30 days'
ORDER BY accessed_at;
```

The distinction between "exposed" and "actually read" matters enormously to the disclosure decision — a
misconfigured permission that nobody used in the exposure window is a different conversation than one an
unauthorized party queried. Don't assume either way; check the access log.

## Recovery

Three recovery mechanisms, in the order you'd typically reach for them:

**Point-in-time recovery (PITR).** For Postgres, this means replaying WAL from a base backup to the timestamp
immediately before the bad write, using `pg_verifybackup` to check the backup's integrity before you commit to a
restore. For MySQL, replaying binlog events after a base backup to the target point in time. (SQL Server also
supports point-in-time restore via backup chains; the exact mechanics are not asserted here — verify against
current SQL Server documentation before relying on it.) Always restore into a scratch/throwaway instance first —
never directly over a live system — compare row counts and spot-check known records, and only then decide how to
apply the recovered state back.

**Restoring from a verified backup.** If you have practiced the restore drill from
[`L03-every-operation-is-reversible.md`](./lessons/L03-every-operation-is-reversible.md) — restore into scratch,
compare, tear down, on a schedule — this is a known quantity with a known duration. If you haven't, this incident
is the first time you're finding out whether the backup actually works, which is precisely the "a backup you have
never restored is a hypothesis" trap the lesson warns about. Budget extra time and do not promise a recovery ETA
before the scratch restore has actually succeeded.

**Replaying from source.** If the bad operation was a migration or copy *into* a system, and the source of truth
is untouched (this is why [`L02`](./lessons/L02-never-destroy-the-source.md) insists the source survives), the
cleanest recovery is often to discard the target state entirely and re-run the copy correctly, rather than trying
to surgically repair the bad target.

**Reconciling after.** Whichever path you take, close with the same two-phase validation discipline as a normal
migration (per [`L06-chain-of-custody-in-motion.md`](./lessons/L06-chain-of-custody-in-motion.md)): row counts,
checksums on key fields, aggregate sums on money columns, referential integrity, and spot-checks of known records,
with every variance traced to a named cause before you call the recovery complete.

## The disclosure decision

**Containment is not cover-up.** The moment you quietly restore the data and don't mention it, a mistake becomes
misconduct — not because the original error was dishonest, but because the decision to stay silent is. The
organization may hold notification obligations (to regulators, to affected individuals, to customers) that rest on
facts only you currently hold, and in several regimes a clock is already running from the moment of discovery,
whether or not anyone else knows yet.

Multiple clocks can run at once, and they don't wait for each other:

- **GDPR**: notification to the supervisory authority without undue delay, and where feasible not later than 72
  hours after becoming aware of a qualifying breach.
- **HIPAA**: a 60-day window from discovery for notifying affected individuals, subject to law-enforcement delay
  requests and any stricter state law.
- **US state law**: all 50 states have their own breach-notification statutes with differing deadlines; California
  moved to a fixed 30-calendar-day deadline effective January 1, 2026, replacing an older "most expedient time
  possible" standard — one example of a broader trend toward fixed clocks. Do not assume other states match this;
  check the specific state's current statute.

None of the above is legal advice, and none of it is a substitute for actually checking current law and your
organization's counsel for a real incident. The operative *practical* engineering rule, independent of which
regime ends up applying, is: **work to the shortest applicable deadline**, and recognize that this is impossible
if the one engineer who knows the facts sits on them.

Who needs to be told, in roughly the order they need to know: your manager or team lead, security/incident-response
function, legal/compliance, and — depending on scope — affected customers or regulators, in that order and on
whatever timeline your org's incident process specifies. See [`incident-response`](../incident-response/_index.md)
for the mechanics of that escalation once declared.

Early honest reporting is the professional standard, not because it minimizes the reporter's discomfort, but
because every hour of delay is an hour a disclosure clock keeps running unaddressed, and because containment
executed by someone with full information is more effective than containment executed by someone hiding what they
did. See [`L09-when-it-goes-wrong.md`](./lessons/L09-when-it-goes-wrong.md) for the fuller argument, and
[`L10-building-a-custody-culture.md`](./lessons/L10-building-a-custody-culture.md) for why this only works in an
organization where reporting a mistake is survivable.

## The hard ones

**A partial restore that leaves the system internally inconsistent.** You restore table A to a prior point in
time to undo a bad write, but table B — which has foreign keys into A, or was written by the same transaction
boundary — was not restored, because it wasn't touched by the original bad operation. Now A and B disagree: an
order exists in B pointing to a customer row in A that the restore just removed, or a payment total in B no longer
sums to the line items now present in A. There is often no clean fix — you either restore a wider scope than the
original damage (undoing legitimate writes that happened to B in between) or you accept the inconsistency and
reconcile it by hand, row by row, with the same rigor as a migration reconciliation. Decide this deliberately,
document the tradeoff you chose, and re-run referential-integrity and business-rule checks afterward — don't
declare the restore complete just because the restore command exited zero.

**A reversal that itself loses newer writes.** The rollback you engineered in advance (per
[`L03`](./lessons/L03-every-operation-is-reversible.md)) assumed nothing legitimate had written to the same rows
since the bad operation. If real user activity happened in between — a customer updated their address, a payment
posted — a naive rollback silently discards it. This is why the snapshot-into-a-side-table technique from L03
matters: diff the current state against the snapshot before reversing, identify which rows changed *after* the bad
operation for reasons unrelated to it, and carry those legitimate changes forward rather than blindly restoring
the whole set to its pre-incident state.

## False trails

- **"The job said success, so it's fine."** Exit code zero means the process didn't throw — it says nothing about
  whether the data is correct. Treat a "successful" run with no independent verification artifact as unverified,
  not as evidence of correctness.
- **"It's probably just the test data, not real customer records."** Verify this with a query against your
  classification metadata or a direct look at the rows — don't assume based on the environment name or the
  table's apparent purpose. Non-prod environments accumulate real data more often than anyone expects (see
  [`L08`](./lessons/L08-non-production-data.md)).
- **"I already fixed it quietly, no need to escalate now."** As covered above, this is precisely the containment
  vs. cover-up line. Fixing it does not retroactively make disclosure unnecessary if a notification obligation was
  triggered by the original event.
- **"Deleting it from git history means it's handled."** Only true for the code artifact, never for the
  credential itself. If a secret was in the commit, rotation is the fix; history cleanup is hygiene on top.
- **"We restored from backup, so the incident is over."** A completed restore is not the same as a verified
  restore. Run the reconciliation pass — counts, checksums, spot-checks — before declaring recovery done, and
  separately confirm whether anyone read the bad data before the restore, which the restore itself does nothing to
  undo.

## Prevention that would have caught it

Map back to the disciplines that, if followed, would have caught or prevented each failure mode above before it
became an incident:

- Copy-verify-then-remove with a real verification artifact would have caught the deleted-source and
  silently-truncated cases before the source was gone (L02).
- A written rollback script, pasted into the ticket before the operation ran, turns "an UPDATE without a WHERE"
  into a five-minute recovery instead of a PITR exercise (L03).
- The four-step ladder — count, sample, transaction-scoped 1%, throttled batch — makes an unbounded UPDATE nearly
  impossible to run by reflex (L04).
- A provenance column and a run log make a double-applied backfill detectable immediately, by run ID, rather than
  discovered downstream in a reconciliation report (L05).
- A named, access-controlled staging area with an owner and destruction deadline on every temporary artifact
  prevents the CSV-in-a-Slack-thread and unowned-staging-table versions of exposure (L06).
- Rotation as a routine, tested calendar habit — not an emergency-only response — means a committed credential is
  a known, rehearsed drill rather than a first-time scramble (L07).
- A non-prod sensitivity scan that fails the build catches production data in staging before a person stumbles
  onto it (L08).
- A pre-flight custody review and a written disclosure trigger list, prepared before you need them, are what make
  the first ten minutes of a real incident look like a rehearsed drill instead of an improvisation
  (L09, L10).

## See also

- [`L02-never-destroy-the-source.md`](./lessons/L02-never-destroy-the-source.md) — why the source must outlive the
  copy, and what "verified" actually means
- [`L03-every-operation-is-reversible.md`](./lessons/L03-every-operation-is-reversible.md) — engineering the undo
  before the do, and the restore-drill discipline this playbook's Recovery section leans on
- [`L04-manage-blast-radius.md`](./lessons/L04-manage-blast-radius.md) — the escalation ladder and scoped
  credentials that limit how bad a mistake can get in the first place
- [`L07-secret-custody.md`](./lessons/L07-secret-custody.md) — full detail on the rotate-first order for a
  committed credential
- [`L09-when-it-goes-wrong.md`](./lessons/L09-when-it-goes-wrong.md) — the fuller lesson this playbook operationalizes
- [`L10-building-a-custody-culture.md`](./lessons/L10-building-a-custody-culture.md) — why honest reporting depends
  on a culture that makes it survivable
- [`../incident-response/_index.md`](../incident-response/_index.md) — the general incident lifecycle from
  declaration onward
- [`../processes/data-migration-safety/_index.md`](../processes/data-migration-safety/_index.md) — the mechanics of
  a safe migration, which this playbook assumes as prevention
- [`../resilience-failure-handling/_index.md`](../resilience-failure-handling/_index.md) — broader failure-handling
  discipline beyond data custody specifically
