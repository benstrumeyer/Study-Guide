# Database Migrations & Schema Evolution: Debugging at Staff Level

> How to diagnose a migration that has already gone wrong on a live database — reading the difference between "slow," "stuck," and "half-applied," localizing the fault to schema-vs-data-vs-code, cornering the classic nightmares (queue pileups, backfill/write races, N-1 skew), and knowing the moment to stop root-causing and stabilize.

Debugging in this domain has a cruel property: the thing that's broken is usually *stateful and shared*, so a bad migration doesn't just fail — it changes the database out from under every other request, and the blast radius keeps growing while you think. You are rarely debugging a crash; you are debugging a database that is *up but wrong*, or *up but frozen*, and the clock is the real adversary. The staff move is to have a fixed triage order you follow before you form any theory, because the domain punishes improvisation harder than almost any other.

## How this layer fails

The characteristic failure modes here are specific — learn to recognize them by shape:

- **The lock-queue freeze.** A DDL statement (often a *cheap* one) requests a lock that conflicts with an already-open transaction, queues behind it, and every ordinary request that arrives after the DDL queues too. The table goes from healthy to fully frozen in one instant, for a change that itself does almost no work. The migration isn't slow — the *wait* is the outage. This is [L02](./lessons/L02-reading-the-lock-behind-the-alter.md)'s central failure, and it's the most common migration incident there is.

- **The surprise rewrite.** A statement classified in your head as metadata-only turns out, on *this* engine version and *this* exact clause, to rewrite every row under a wide lock — a `≤PG10` defaulted `ADD COLUMN`, a pre-8.0.29 MySQL `DROP COLUMN`, an `ALTER TYPE` that isn't binary-coercible. Fast on the 10k-row dev table, hours on the 400M-row prod table.

- **The half-applied migration.** The migration died partway — a statement failed, the connection dropped, the deploy timed out — leaving the schema in a state that is *neither* the old shape nor the new one, and possibly leaving the history table's last row lying about what actually happened. Now old code, new code, *and* the migration tool all disagree about what the schema is.

- **The backfill/write race.** The backfill moves existing rows into the new shape, but rows written by live traffic *after* the cursor passed land in the old shape (or vice versa), so the backfill reports "done" while a trailing set of rows is permanently in the wrong shape. Silent, and invisible until something reads those specific rows.

- **N-1 / N+1 schema skew.** During a rolling deploy, old code (N-1) and new code (N+1) run simultaneously against whichever schema is live. If a migration removed or renamed something the still-running old code needs — or new code assumes a column the migration hasn't added yet — you get errors on a *fraction* of requests that tracks the deploy's rollout percentage, then resolves on its own as the rollout completes. Looks like a flapping, partial outage.

- **The irreversible "rollback."** Someone runs the down migration to recover, but the forward migration was destructive (dropped a column, deleted rows). The down migration recreates the *structure* and silently leaves it empty or wrong. The rollback "succeeds" and makes things worse — you're now past the point of no return and pretending you aren't ([L03](./lessons/L03-writing-migrations-you-can-undo.md)).

- **Replica divergence and lag storms.** A rewrite-based change replays as a rewrite on every replica: Postgres streaming replicas stall on `AccessExclusiveLock` replay (canceling standby queries or pausing replay), MySQL replicas serialize a `COPY` rebuild behind normal traffic and spike lag. A migration that was merely slow on the primary becomes query cancellations and failover-alarm noise across every downstream read replica.

- **Dual-write inconsistency.** During a transition, one of the two writes succeeds and the other fails, and now the old and new paths disagree for that row. The shadow-read mismatch metric spikes, or worse, it doesn't because the comparison itself has a bug.

## The triage sequence

The first fifteen minutes, in order, and *why* this order:

1. **Is the table frozen, or just slow?** First question, because it forks everything. Open the activity inspectors immediately (`pg_stat_activity` + `pg_locks WHERE granted = false`, or `SHOW PROCESSLIST` + `information_schema.innodb_trx`). If you see a pile of sessions all *waiting* on the same relation, this is a lock-queue freeze — go to step 2. If sessions are *running* but slow, it's a rewrite or load problem — go to step 3. You look here first because a freeze is the highest-severity, fastest-growing failure and it has a specific, fast remedy.

2. **If frozen: find the head of the queue.** The blocker is almost never the migration — it's whatever the migration is *waiting behind*. Identify the oldest transaction holding a conflicting lock on the relation. This is the single decision that ends the outage: terminate that blocker (or the stuck DDL) and the queue drains in a burst. You do this *before* diagnosing why the migration was risky, because every second of freeze is full unavailability.

3. **What did the migration actually do, and did it finish?** Read the history table on the affected database and compare its last row to what the repo says should have run. Three cases: (a) it committed — the schema changed, now reason about *that* change's effects; (b) it's still running — it's a rewrite or a wait, back to steps 1–2; (c) it's *half-applied* — the history table and the real schema disagree, which is the worst case and the one you must not "fix" by re-running blindly.

4. **Correlate to the deploy timeline.** Line up the symptom's start against the migration timestamp *and* the app deploy's rollout curve. If errors began mid-rollout and affect a *fraction* of requests, suspect N-1/N+1 skew, not the migration mechanics. If they began exactly at the migration timestamp and affect *all* requests to a table, suspect lock or rewrite. The timeline tells you which layer to open next.

5. **Check the replicas.** Even if the primary looks fine now, a rewrite-based change may still be replaying downstream. Look at replica lag and recovery-conflict signals before you declare it over — a "resolved" primary incident can still be an active replica incident.

Only after these five do you start forming a root-cause theory. The order exists because each step either *ends* the incident (2) or *tells you which of the eight failure modes above you're in* (1, 3, 4, 5) — and forming a theory before you know the failure class is how people spend an hour fixing the wrong thing while the table stays down.

## Localizing the fault

The search space here has natural cut lines. Use them to halve the problem instead of staring at the whole system:

- **Schema layer vs. data layer vs. code layer.** The first and biggest cut. Is the *schema* wrong (a column missing, a type changed, an index gone), is the *data* wrong (rows in the wrong shape, a backfill incomplete), or is the *code* wrong for a schema that's actually fine (N-1 skew, an app assuming a shape that isn't live yet)? A single query answers the schema question definitively — inspect the live table definition. A single count answers a lot of the data question — count rows still in the old shape. If both come back clean, the fault is in the code/schema-compatibility layer, and you've eliminated two-thirds of the surface in two queries.

- **All requests vs. a fraction of requests.** A fault hitting *100%* of requests to a table is a schema/lock problem — the database itself is in one wrong state. A fault hitting *some* requests is almost always skew: N-1/N+1 code running against a schema one of them doesn't expect, or a backfill that reached some rows and not others. The percentage often *matches the deploy rollout percentage* — that correlation is a fingerprint for N-1 skew specifically.

- **Bisect the migration, not just the symptom.** If a migration bundles several statements, the half-applied case tells you *which* statement was the last to commit — the history table plus the live schema is your bisection oracle. You don't re-run the whole migration; you determine the exact statement it died on and resume from there (which is why idempotent, individually-guarded statements matter so much).

- **Bisect the backfill by cursor position.** For a suspected backfill race, the checkpoint *is* the bisector. Rows before the last checkpoint should be in the new shape; rows after should be in the old. Count the wrong-shape rows on each side of the cursor: wrong-shape rows *below* the cursor mean the backfill logic is buggy; wrong-shape rows written *after* the run finished mean a write-path race (the dual-write isn't covering them). Same symptom, opposite fixes, and the cursor tells you which.

- **Old path vs. new path (during a cutover).** When a dual-write/shadow-read transition misbehaves, the mismatch metric partitions the fault: read the specific rows that mismatch and ask which path is wrong. If the *new* path is consistently wrong, the migrate logic is buggy; if it's *intermittent*, suspect a write-ordering race between the two writes.

## The hard bugs

The classics of this domain, and how a staff engineer corners each:

- **The queue-pileup heisenbug (the unrelated long-running query).** The nightmare: the migration itself is provably cheap, the on-call engineer stares at it and finds nothing wrong, because the migration *isn't* slow — it's waiting behind a nightly analytics job or an app-side `SELECT` left open in a transaction. **Cornering it:** stop staring at the migration and look at the *queue*. The activity inspectors show the true head-of-line blocker, which has nothing to do with the migration. The tell is that the blocked-thing and the blocking-thing are unrelated. Prevention is a `lock_timeout` so the DDL fails fast instead of anchoring the queue, plus long-running-transaction alerting so you see the blocker coming.

- **The prod-only rewrite.** Passes every test, runs in 3 seconds on staging, takes 3 hours in prod — because staging has 10k rows and prod has 400M, and the operation scales with table size on *this* engine version. **Cornering it:** never trust a duration measured on staging; the only instrument that reveals this is a rehearsal against a production-*shaped* copy (same row count, same engine version and edition — Aurora/RDS are not vanilla) as in [L08](./lessons/L08-testing-migrations-like-production-code.md). Once you suspect it live, confirm by classifying the exact clause against the engine version, not the SQL family.

- **The silent backfill race.** The backfill reports 100% done, dashboards are green, and weeks later a subset of rows turns out to have been in the wrong shape the whole time — the ones written by live traffic in the window between "backfill passed this ID" and "dual-write turned on." **Cornering it:** reconstruct the *ordering* of three events per row range — backfill cursor passage, dual-write activation, and the row's own write time. The race lives in any range where a row was written after the cursor but before dual-writes covered it. The fix is sequencing (dual-write *before* backfill, so no row escapes both), and the detection is a re-run of the idempotent backfill that should touch zero rows if everything's consistent.

- **N-1/N+1 skew that "fixes itself."** Errors appear mid-deploy, affect a fraction of traffic, and vanish once the rollout completes — so by the time someone investigates, it's gone, and it looks like a flake. **Cornering it:** correlate the error rate against the deploy rollout curve; a fraction matching the rollout percentage is the fingerprint. The root cause is a migration that wasn't decoupled from the deploy ([L04](./lessons/L04-decoupling-deploy-from-migrate.md)) — old and new code couldn't both run against the live schema. It'll come back on the *next* deploy of the same change unless you re-sequence it as expand-contract.

- **The rollback that made it worse.** The forward migration was destructive; someone ran the "down" to recover; the down recreated an empty column and the data is gone. **Cornering it:** the moment you're touching a down migration under pressure, *stop and verify reversibility first* — does this specific down actually restore data, or just structure? Past the point of no return, "rollback" is a trap and roll-forward is the only real path. The evidence you need (the dropped data) may only exist in a backup or a replica that hasn't caught up yet — preserve those before doing anything else.

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The migration is slow, so the migration is the problem."** Usually false in a freeze. The migration is *fast*; it's the wait that's slow, and the true culprit is an unrelated open transaction. Chasing the migration's SQL wastes the whole incident.

- **"Staging ran it in seconds, so prod is safe."** The most expensive false comfort in the domain. Staging's row count and quiet traffic hide *both* rewrite duration and queue-pileup risk. A green staging run tells you the statement is *syntactically* fine and nothing more.

- **"The rollback succeeded, so we're recovered."** A down migration can report success while silently failing to restore data (destructive forward) or while *itself* being a table rewrite that starts a second incident. "Exit code 0" is not "data is back."

- **"`LOCK=NONE` / `ALGORITHM=INSTANT` means no lock, so lock can't be the issue."** These shrink the dangerous window; they don't eliminate the brief exclusive lock at catalog-flip or cut-over, which still queues behind an open transaction. A "lock-free" operation can still cause a lock-queue freeze.

- **"Errors are intermittent, so it's a flaky app bug."** Intermittent, fraction-of-traffic errors during or just after a deploy are the *signature* of N-1/N+1 schema skew, not a flake. Treating it as application flakiness means it silently recurs on every deploy of that change.

- **"Replicas are read-only, they can't be affected by a schema change."** False — replicas *replay* the schema change, and a rewrite or exclusive-lock replay can cancel their queries or stall replication. A primary that's recovered can coexist with replicas still mid-incident.

## When to stop debugging

The staff judgment call: root-causing and stabilizing are different jobs, and in this domain **stabilize first** far more often than in stateless services, because every second of a frozen or diverging database compounds.

- **Mitigate-first triggers.** If a table is frozen (lock-queue), you do *not* finish diagnosing why before you act — you terminate the head-of-line blocker (or the stuck DDL) to drain the queue, then diagnose from a recovered state. If a rewrite is mid-flight and causing an outage, you kill it and route to an online mechanism ([L07](./lessons/L07-choosing-online-schema-change-mechanism.md)) rather than waiting hours for it to finish. If a cutover flag is causing errors, you flip it back *first* — that's the entire reason it's a flag ([L09](./lessons/L09-the-cutover-dual-writes-shadow-reads.md)) — and investigate after.

- **Rollback-vs-roll-forward is a reversibility question, not a preference.** Before you reach for a down migration under pressure, answer one question: is this change *past the point of no return*? If the forward migration was additive/non-destructive, rollback is clean and fast — take it. If it was destructive, the down migration is a trap; roll forward to a fixed state instead, because "rolling back" a dropped column just recreates it empty ([L03](./lessons/L03-writing-migrations-you-can-undo.md)). Deciding this *while* the incident burns is why the reversibility of every migration should be settled before it ships.

- **Preserve evidence while you stabilize.** Stabilizing destroys state, so capture it first — and this is cheap if you're deliberate. Before terminating the blocker, screenshot or dump the activity/lock inspector output (you'll want the exact blocker in the postmortem). Before running any down migration on a destructive change, confirm a backup or a lagging replica still holds the pre-migration data — that replica may be the *only* copy of the dropped rows, and letting it catch up destroys your recovery source. Before flipping a cutover flag back, snapshot the shadow-read mismatch metric so you can prove which path was wrong. The rule: one cheap capture per irreversible action, then act.

The mark of staff-level work here isn't heroic live debugging — it's recognizing, fast, when the honest move is to stop investigating, put the database back into a known-good state, preserve the evidence on the way, and do the root-cause analysis once nothing is on fire.

## See also

- [Tools](./tools.md) — the instruments (inspectors, timeouts, online tools, flags) this playbook drives.
- [Concepts](./concepts.md) — the concept ladder these failure modes map onto.
- [L02 — Reading the Lock Behind the ALTER](./lessons/L02-reading-the-lock-behind-the-alter.md) — the lock-queue freeze, in full.
- [L04 — Decoupling Deploy From Migrate](./lessons/L04-decoupling-deploy-from-migrate.md) — the source of N-1/N+1 skew and how to design it out.
- `../incident-response/_index.md` — the general live-incident discipline this specializes.
- `../debugging/_index.md` — the systematic-debugging spine underneath this domain-specific playbook.
- `../zero-downtime-operations/_index.md` — the availability goal every one of these bugs threatens.
