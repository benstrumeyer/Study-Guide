# Database Migrations & Schema Evolution: Tools

> The staff engineer's instrument panel for changing a live database's shape without dropping a request or losing a row — the frameworks that version the change, the inspectors that reveal the lock behind it, the tools that move data online, and the switches that make the cutover reversible.

There is no single "migration tool." A schema change that stays safe end-to-end passes through four different classes of instrument: the **framework** that turns your change into ordered, tracked code; the **lock-and-activity inspectors** that tell you whether it's safe to run *right now*; the **online-change mechanisms** that move data while traffic keeps flowing; and the **cutover switches** (flags, dual-write/shadow-read harnesses) that make the final flip a monitored event instead of a leap. Knowing which instrument answers which question — and configuring the boring half *before* the incident — is the whole game.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| Migration framework (Flyway, Liquibase, Alembic, Rails/ActiveRecord, Django, Prisma Migrate, golang-migrate, sqitch) | "Which changes has *this* environment applied, and in what order?" | Every schema change, always — the change isn't real until it's a checked-in, ordered, tracked file. |
| History table (`flyway_schema_history`, `schema_migrations`, Alembic `alembic_version`) | "What's the last migration this database ran, and did it finish cleanly?" | Reconciling drift, diagnosing a half-applied migration, confirming prod matches your branch. |
| Lock & activity inspectors (Postgres `pg_stat_activity`, `pg_locks`; MySQL `information_schema.innodb_trx`, `SHOW PROCESSLIST`) | "Who is holding a lock on this table right now, and what's queued behind me?" | The 60 seconds *before* you run any DDL against a live table — and mid-incident when the table is frozen. |
| Lock-acquisition timeout (`lock_timeout`, `lock_wait_timeout`) | "If I can't get the lock fast, will I fail loudly or stall everything silently?" | Wrapped around every production DDL statement, without exception. |
| Online schema-change tools (`CREATE INDEX CONCURRENTLY`, `pt-online-schema-change`, `gh-ost`) | "How do I rewrite a huge table while it stays readable and writable?" | Any change classified as a rewrite or wide-lock on a hot, large table (see [L07](./lessons/L07-choosing-online-schema-change-mechanism.md)). |
| Backfill runner (batched, checkpointed job — framework task or bespoke) | "How do I move existing rows into the new shape without melting the DB?" | Any data change that touches rows that already exist (see [L06](./lessons/L06-backfills-moving-data-safely.md)). |
| Feature flags + dual-write/shadow-read harness | "Is the new path actually correct, and can I revert the flip in one second?" | The migrate and cutover phases of expand-contract (see [L09](./lessons/L09-the-cutover-dual-writes-shadow-reads.md)). |
| CI migration gate | "Does this migration apply, preserve data, and reverse — before a human sees it?" | Every PR that adds a migration (see [L08](./lessons/L08-testing-migrations-like-production-code.md)). |

## Core tools, deeply

### The migration framework — and the history table it lives or dies by

**What it is.** A framework (Flyway, Liquibase, Alembic, Rails/ActiveRecord migrations, Django migrations, Prisma Migrate, golang-migrate, sqitch — they differ in surface, not in soul) takes your schema change out of a console and makes it a versioned, ordered file. After each successful apply it records a row in a **history table** — Flyway's `flyway_schema_history`, the generic `schema_migrations`, Alembic's `alembic_version` — so every environment knows exactly which migrations it has run and which are still pending. That history table is the source of truth for *which* schema is live, which is the thing every other tool in this list quietly assumes you know.

**How a staff engineer actually uses it.** The tutorial teaches you the "apply" command. Staff use is about the *history table as a diagnostic surface*: when prod behaves as if it's on a different schema than your branch, you don't guess — you read the history table on prod and diff it against the ordered file list in the repo. You treat a framework's checksum mismatch or an out-of-order version as a **drift alarm**, not an annoyance to baseline away. And you never hand-edit a migration file that's already applied in any environment; you write a new forward migration, because the history table's whole value is that an applied migration is immutable.

**One power move.** Split every migration into a *schema* migration and a *data* migration, tracked as separate versioned files. The framework wants to treat "add column + backfill it" as one step; a rewrite-heavy backfill inside a DDL transaction is exactly how you get a multi-hour lock. Separating them lets the fast DDL land instantly and the slow backfill run as its own throttled, resumable job ([L06](./lessons/L06-backfills-moving-data-safely.md)) — same framework, two history rows, two independent blast radii.

**Blind spot.** The framework tells you *what order* to apply changes and *whether* one finished — it tells you **nothing about lock cost or blast radius**. It will happily run an `ALTER TYPE` that rewrites a 400M-row table under `ACCESS EXCLUSIVE` and report success right up until the outage. It also can't judge reversibility: it will generate or accept a "down" migration for a `DROP COLUMN` that can never actually restore the dropped data ([L03](./lessons/L03-writing-migrations-you-can-undo.md)). The framework is a bookkeeper, not a safety system.

### The lock & activity inspectors — your only real-time X-ray

**What it is.** The engine's live view into who holds what: in Postgres, `pg_stat_activity` (every session, its state, how long its current query has run) joined against `pg_locks` (which locks are granted and which are waiting, via the `granted` column); in MySQL, `information_schema.innodb_trx` (open InnoDB transactions and their age) and `SHOW PROCESSLIST` (every session with its `Time`). These are the instruments that reveal the failure mode [L02](./lessons/L02-reading-the-lock-behind-the-alter.md) spends its length on: the lock-queue pileup, where a metadata-only `ALTER` that would take 2ms instead queues behind an unrelated long-running transaction and freezes the whole table.

**How a staff engineer actually uses it.** Not once, but as a *before-and-during* pair. **Before** DDL: query for any non-idle, long-running transaction touching the target table, and for anything already waiting on a lock (`pg_locks WHERE granted = false`). A single open transaction — even a read-only reporting `SELECT` — is the strongest predictor of an ALTER-caused outage, so a hit here means "wait or reschedule," not "proceed carefully." **During** an incident where a table has gone silent: the same queries, run immediately, are how you find the head-of-line blocker and decide whether to terminate it.

**One power move.** Build the "who's blocking whom" query into a one-keystroke saved snippet *before* you need it, joining the blocked session to the blocking session's PID and its query text. Mid-incident, the difference between "the `orders` table is down and I don't know why" and "session 8814 running a 41-minute report is the head of the queue" is thirty seconds versus twenty minutes — and you cannot write that join calmly while the pager is going off.

**Blind spot.** The inspectors show you *now*. They can't predict that a nightly analytics job will still be running when your 2pm deploy fires, and they can't tell you a lock request is *about* to arrive. They're a snapshot, not a forecast — which is why they pair with a `lock_timeout` (so a bad snapshot fails fast) rather than replacing it.

### The lock-acquisition timeout — the cheapest safety belt in the domain

**What it is.** A session setting that bounds how long a statement will *wait to acquire* a lock before erroring: Postgres `lock_timeout`, MySQL `lock_wait_timeout`. It does not make the DDL faster; it makes a *stuck* DDL fail loudly instead of sitting in the queue indefinitely with the entire application queued behind it.

**How a staff engineer actually uses it.** Wrapped around every production DDL, set to a small value (a couple of seconds), and paired with a **retry-with-backoff loop** in the deploy tooling rather than a bare failure. The reasoning: a failed acquisition usually means a transient long-running query is in the way; a short timeout plus a retry gives that query time to clear on its own while guaranteeing you never convert a 2ms change into a 40-minute freeze. Staff engineers treat "ran DDL during business hours without a lock timeout" as a near-miss to review, not a style preference.

**One power move.** Set `lock_timeout` narrowly (just the lock wait) rather than reaching for `statement_timeout` (the whole statement). You *want* a legitimately slow-but-granted rewrite to run to completion once it holds the lock; what you want to kill is the *waiting*. Conflating the two either aborts a healthy in-progress rewrite or leaves the queue-pileup door open.

**Blind spot.** A timeout protects against the *wait*, not against a change that's genuinely a table rewrite. Once the lock is granted, a rewrite still holds it for its full duration — the timeout is silent at that point. It's a guard on the queue, not on the work.

### The online schema-change tools — moving a mountain while people walk on it

**What it is.** Mechanisms that alter a large table while it stays readable and writable: Postgres's built-in `CREATE INDEX CONCURRENTLY` (and `REINDEX CONCURRENTLY`), and the MySQL shadow-table copiers `pt-online-schema-change` (Percona Toolkit; keeps the shadow table in sync with **triggers**) and `gh-ost` (GitHub; keeps it in sync by **streaming the binlog**, no triggers). All three trade a long exclusive lock for a slower, throttleable copy that only needs a brief exclusive window at the final cut-over.

**How a staff engineer actually uses it.** The tool choice *is* the risk decision. `pt-osc`'s trigger approach adds write overhead to the live table for the whole run and behaves badly if the table already has triggers; `gh-ost`'s binlog approach avoids that and gives you an interactive control channel to throttle or pause a run in flight, which is why it's the default for the biggest, hottest tables. Staff engineers lean on the **throttling controls** — load thresholds and a throttle switch you can flip without killing the run — as the real feature: the goal is a copy that automatically backs off when replica lag or primary load climbs, so a multi-hour migration never becomes a self-inflicted incident. They also plan the **cut-over as its own moment**: the brief exclusive lock at the swap is the one dangerous instant, so they gate it to a low-traffic window and keep the activity inspectors open while it fires.

**One power move.** Rehearse the *cut-over*, not just the copy, against a production-shaped replica — and where the tool supports postponing the swap, let the copy finish early and trigger the final flip by hand at a moment you chose, with the lock inspectors already open. The copy phase is forgiving; the swap is where the brief lock lives, and it's the part staging never exercises.

**Blind spot.** These tools solve *lock duration*; they don't solve *correctness* or *semantics*. They can't tell you the type change you're copying into is lossy, they add real load and replication lag while they run (a slow copy on a busy primary is its own hazard), and `CREATE INDEX CONCURRENTLY` will leave an `INVALID` index behind on failure that you must drop and retry by hand. They move data safely; they don't judge whether the move is right.

### The backfill runner — a data migration is not a schema migration

**What it is.** The batched, throttled, **checkpointed** job that populates or transforms existing rows into a new shape — whether it's a framework task, a background-job worker, or a bespoke script. Its defining property is that it records progress (the last processed ID or a cursor) so a crash or pause resumes from where it stopped instead of restarting from zero.

**How a staff engineer actually uses it.** As a *first-class, observable job*, never as a one-shot `UPDATE ... WHERE`. That means: bounded batch sizes, a deliberate pause between batches to let replicas catch up and other traffic breathe, a checkpoint after every batch, and a metric emitted per batch (rows done, rows remaining, current replica lag). The mental model is "a long-running distributed job that happens to touch the database," which is exactly why [L06](./lessons/L06-backfills-moving-data-safely.md) sends you toward the background-jobs discipline.

**One power move.** Make the backfill **idempotent and re-runnable against already-migrated rows** — write it so running it twice over the same range is a no-op (guard on "already in new shape"). Then you can safely resume after a crash, re-run over a suspect range to prove correctness, and let it overlap with live dual-writes without double-applying. A backfill you can only run once is a backfill you can't recover.

**Blind spot.** The runner moves rows that *already exist*; it doesn't know whether *new* writes arriving during the run are landing in the new shape. That's the dual-write's job. A backfill run in isolation always races the live write path — it can complete "successfully" while rows written after its cursor passed are still in the old shape.

### Feature flags + the dual-write / shadow-read harness

**What it is.** The cutover switches. A **dual write** sends every change to both old and new paths during the transition so the new path accumulates real data before anything reads from it. A **shadow read** reads from both and *compares* (without serving the shadow result) to prove the new path is correct. A **feature flag** gates the final flip so it toggles instantly — no deploy — and reverts just as instantly.

**How a staff engineer actually uses it.** As an *evidence-gathering* apparatus, not just a switch. Shadow reads are run with a comparison metric — the mismatch rate between old and new — and the cutover is gated on that number reaching (and holding at) zero, not on a calendar date. The flag is chosen and tested for *instant, deploy-free revert* specifically, because the whole point is that the flip is reversible right up to the point of no return ([L03](./lessons/L03-writing-migrations-you-can-undo.md)).

**One power move.** Emit and alert on the shadow-read **mismatch rate as a live metric** before you flip anything. Discovering the new path is wrong from a graph during shadow reads costs you nothing; discovering it after cutover, from customer reports, costs you an incident and your rollback window.

**Blind spot.** The harness proves the new path *matches* the old path — it can't tell you the *old* path was right to begin with, and a dual-write can mask a bug that exists identically in both. It also adds write amplification and a consistency question of its own (what if one write succeeds and the other fails?), so it's a transition tool to remove promptly, not a permanent architecture.

## Choosing under pressure

- **"I have a schema change to ship and I don't know if it's safe."** Inspectors first, framework second. Classify the DDL (rewrite vs. metadata-only, and the lock it needs) for your exact engine *version*, then query the activity inspectors for a long-running transaction on the target table. Only once it's classified Low *and* the table is quiet do you let the framework run it — with a `lock_timeout` set. This is the [L02](./lessons/L02-reading-the-lock-behind-the-alter.md) discipline, and it comes before touching any migration file.

- **"The table is huge and the change is a rewrite."** Skip the raw `ALTER` entirely and go to an online tool ([L07](./lessons/L07-choosing-online-schema-change-mechanism.md)): `CREATE INDEX CONCURRENTLY` for a Postgres index, `gh-ost`/`pt-osc` for a MySQL table rewrite, or decompose into expand-contract phases where each individual step is cheap. The framework still tracks it; the *mechanism* is the online tool.

- **"I'm changing what a column *means*, not just adding one."** This is a cutover, not an `ALTER`. Reach for the expand-contract sequence ([L05](./lessons/L05-the-expand-contract-pattern.md)) plus the dual-write/shadow-read harness ([L09](./lessons/L09-the-cutover-dual-writes-shadow-reads.md)): expand to add the new shape, backfill the old rows, dual-write new rows, shadow-read to prove correctness, flip a flag, then contract. No single tool does this — it's the harness plus the backfill runner plus a flag, sequenced.

- **"The table is frozen right now and I'm on call."** Inspectors, immediately, nothing else. Find the head-of-line blocker (the oldest transaction holding a conflicting lock), decide whether to terminate it, and hold off on any new DDL until the queue drains. Diagnosis before action — see [the debugging playbook](./debug.md) and `../incident-response/_index.md`.

## Setup that pays rent

The incident is not the time to add logging. Configure these while it's calm:

- **A saved "who's blocking whom" query, one keystroke away.** The join from blocked session → blocking session → its query text and age, for both engines you run. You will need it mid-incident, and you cannot compose it calmly then.

- **A default `lock_timeout` / `lock_wait_timeout` in the migration tooling itself**, so no human has to remember it per-statement, plus a retry-with-backoff wrapper around DDL. Make the safe path the default path.

- **A CI migration gate** ([L08](./lessons/L08-testing-migrations-like-production-code.md)) that, on every migration PR, applies the migration to a production-shaped fixture, asserts data integrity, and runs the down migration — so "does this reverse?" is answered by the pipeline, not discovered in prod.

- **Long-running-transaction alerting.** An alert on any transaction open longer than N seconds against your hot tables. This is the single signal that most reliably predicts an ALTER-caused outage, and it turns [L02](./lessons/L02-reading-the-lock-behind-the-alter.md)'s manual "check before you deploy" into a standing tripwire.

- **A production-shaped rehearsal environment** — same row counts, same index set, same engine *version and edition* (Aurora/RDS/Cloud SQL are not vanilla). Rewrite duration and lock-pileup risk are both invisible on a 1%-scale staging table; a realistic copy is the only place they surface before they're live.

- **The history table wired into observability.** A dashboard or check that shows each environment's applied-migration count and latest version, so schema drift between prod and your branch is something you *see*, not something you discover when a query fails.

Configure the boring half in advance and a risky migration becomes a monitored, reversible, well-instrumented event — which is exactly what "zero-downtime" actually means in practice.

## See also

- [Concepts](./concepts.md) — the concept ladder these tools operate on.
- [Debugging at Staff Level](./debug.md) — when a migration has already gone wrong and you need to diagnose it live.
- `../zero-downtime-operations/_index.md` — the broader availability discipline migrations are one instance of.
- `../database-internals/_index.md` — the storage-engine mechanics behind why some changes rewrite and some don't.
- `../background-jobs/_index.md` — the runner discipline a resumable backfill is built on.
