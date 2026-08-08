# L02 — Reading the Lock Behind the ALTER

## Intuition

Every `ALTER TABLE` you have ever run "just worked" until the day it didn't. The difference was never luck. It came down to two independent questions that most people collapse into one:

1. Does this statement rewrite the table's physical bytes, or does it just edit the catalog entry that describes the table?
2. What lock does it need to do that, and who is currently holding a lock that would make it wait?

A migration that touches only metadata can run in microseconds against a billion-row table. A migration that has to rewrite every row scales linearly with table size and I/O throughput, and it needs an exclusive lock for the entire time it's working. Confusing "instant" with "safe" is how a routine `ALTER TABLE` becomes a 45-minute outage during a Tuesday-afternoon deploy.

Here's the part that surprises even experienced engineers: the *rewrite* question and the *lock-wait* question are independent, and the second one is usually the one that actually pages someone. A genuinely instant, metadata-only `ADD COLUMN` can still take down a live service — not because the operation is slow, but because its lock request gets stuck in a queue behind a completely unrelated long-running query, and every ordinary request that arrives after it queues up too. The ALTER isn't the outage. The *wait* for the ALTER is the outage, and it's invisible until you know to look for it.

So the working discipline for this lesson is: before you run DDL against a table with live traffic, classify the operation (rewrite or metadata-only, and what lock it needs), then check who's already sitting on that table right now. Do both, every time, regardless of how "obviously safe" the statement looks.

## What's actually happening

**Metadata-only vs. table rewrite.** A table on disk is a stream of rows in a fixed physical layout, described by a catalog entry — in Postgres, `pg_attribute`/`pg_class`; in MySQL/InnoDB, the data dictionary plus per-table metadata embedded in the `.ibd` file. Some DDL changes only need to update that catalog entry: "column 4 is now type X." The existing rows are reinterpreted on the fly, and the operation's cost is independent of table size. Other DDL changes require every existing row to be physically rewritten in the new layout, because a column's byte width changed, a new column needs a real materialized value in every row, or the storage engine simply has no in-place path for that specific change. Those operations are proportional to table size, and a change that takes 3 seconds on a 10k-row dev table can take 3 hours on the 400M-row production table with the identical schema.

**The lock is a separate axis from the rewrite.** Both engines require some exclusive lock to change a table's definition, because you cannot have one connection reading the old schema while another writes the new one. What differs is how narrow that lock is and how long it's held:

- **Postgres** uses `ACCESS EXCLUSIVE` for most `ALTER TABLE` forms — the strongest lock in the system, incompatible with every other lock, including a plain `SELECT`'s `ACCESS SHARE`. It's held for the duration of whatever the statement is doing. If the statement is metadata-only, that duration is milliseconds. If it rewrites the table, that duration is the rewrite.
- **MySQL/InnoDB** uses a metadata lock (MDL) plus an internal DDL "algorithm" — `INSTANT`, `INPLACE`, or `COPY` — that determines whether concurrent reads/writes are allowed while the DDL runs. Even `ALGORITHM=INSTANT` still has to briefly acquire an exclusive MDL to flip the catalog, and that brief acquisition queues behind any transaction — even a read-only one — that's still holding a lock on the table.

That second bullet is the trap: **a lock-free algorithm does not mean a lock-free operation.** It only shrinks the dangerous window. Acquiring that window still has to wait in line, and while it waits, it blocks everything that shows up behind it.

**Why the two engines diverge.** Postgres has historically favored "always correct, sometimes slow" — most non-trivial `ALTER TABLE` variants defaulted to a full rewrite under `ACCESS EXCLUSIVE` until specific fast paths were added release by release (most notably PG11's fast `ADD COLUMN ... DEFAULT`). MySQL/InnoDB built a general-purpose Online DDL framework starting in 5.6 that classifies each DDL form by algorithm and required lock, and has expanded what qualifies for `INSTANT`/`LOCK=NONE` almost every release since (8.0.12 added instant `ADD COLUMN`; 8.0.29 added instant `DROP COLUMN` and `RENAME COLUMN`). The practical consequence: **the exact same SQL statement can be instant on one version and a multi-hour rebuild on another.** Lock risk is not a property of the SQL text — it's a property of (engine, version, exact clause shape, data). Verify against your actual production version; don't extrapolate from a blog post written against a different one, and don't assume a managed variant (Aurora, RDS, Cloud SQL) behaves identically to vanilla community edition without checking its release notes.

**Worked example: how a 2-millisecond change becomes a 40-minute outage.** This is the single most important trace to internalize, because the classification tables in this lesson will tell you an operation is "Low risk" and this is the scenario where that's still wrong:

```
t+0:00   A reporting job opens a transaction and runs
         SELECT * FROM orders WHERE created_at > ...
         It holds an ACCESS SHARE lock on orders (Postgres) —
         or, on MySQL, an open transaction holds an MDL on
         orders for as long as the transaction stays open.
t+0:00   The job is slow (large scan, no index) and stays open.

t+38:12  Your deploy runs:
         ALTER TABLE orders ADD COLUMN priority int;
         This is metadata-only — it would take ~2ms if granted.
         It requests ACCESS EXCLUSIVE (or an exclusive MDL).
         That request conflicts with the reporting job's lock,
         so it queues instead of running.

t+38:12  Every request that arrives after the ALTER's queued
         request — SELECT, INSERT, UPDATE, all of it — queues
         behind the ALTER too, because lock grants are handled
         roughly in arrival order. The table is now, from the
         app's point of view, completely frozen.

t+41:47  The reporting job finally finishes and commits.
         The ALTER acquires its lock, runs in 2ms, releases.
         The queue drains in a burst. Connection pools that
         timed out during the freeze start reconnecting.

Total outage: ~3.5 minutes of full unavailability on `orders`,
caused by a job that had nothing to do with the migration,
for a change that itself took 2 milliseconds.
```

```mermaid
sequenceDiagram
    participant RJ as Reporting Job
    participant PG as Postgres
    participant DDL as Deploy (ALTER TABLE)
    participant REQ as Ordinary Requests

    RJ->>PG: SELECT ... FROM orders (opens transaction, stays open)
    DDL->>PG: ALTER TABLE orders ADD COLUMN priority int
    Note over PG: Requests ACCESS EXCLUSIVE, conflicts with reporting job, queues
    REQ->>PG: SELECT / INSERT / UPDATE on orders
    Note over PG: Queues behind the waiting ALTER too, table looks frozen
    RJ->>PG: COMMIT
    PG->>DDL: Lock granted, ALTER runs in 2ms
    PG->>REQ: Queue drains
```
*A 2ms metadata-only ALTER waits behind an unrelated open transaction, and every ordinary request behind it queues too.*

This is why step 4 in the workflow below — checking for existing long-running transactions before you run DDL — matters more than getting every row of the lock-risk table memorized.

**Managed engines change the numbers, not the mechanism.** Aurora PostgreSQL and Aurora MySQL both advertise "fast DDL" optimizations that push several rewrite-classified operations (notably some `ADD COLUMN` and length-changing `varchar` cases) into a metadata-only path that vanilla community edition doesn't have — but the lock-wait mechanism described above is unchanged, because it's inherent to how MVCC and catalog consistency work, not an implementation detail Aurora patches around. Treat "we're on Aurora" as a reason to re-verify the classification table, not a reason to skip checking for long-running transactions before you run DDL.

## The workflow

1. **Identify the exact DDL form**, not just the operation family. `ADD COLUMN col INT` and `ADD COLUMN col INT NOT NULL DEFAULT gen_random_uuid()` look similar and behave completely differently. Copy the literal statement you intend to run — defaults, types, and all — before you reason about it.

2. **Pin the engine and version.**

   ```sql
   -- Postgres
   SELECT version();
   -- MySQL
   SELECT @@version;
   ```

   Behavior changed materially at PG11 and at MySQL 8.0.12 / 8.0.29 — know which side of those lines your production database sits on.

3. **Classify metadata-only vs. rewrite**, and the lock it needs, using the annotated table below (or the engine's own current docs — Postgres's `ALTER TABLE` reference and MySQL's "Online DDL Operations" table are both authoritative and versioned).

4. **Check who's already holding locks on the table** before you touch it. This step catches the failure mode from the worked example above, and it is the step people skip.

   ```sql
   -- Postgres: anything long-running touching the target table
   SELECT pid, state, query_start, wait_event_type, query
   FROM pg_stat_activity
   WHERE state != 'idle' AND query ILIKE '%orders%';

   -- Postgres: anything already queued on a lock
   SELECT * FROM pg_locks WHERE granted = false;
   ```

   ```sql
   -- MySQL: open transactions and their age
   SELECT * FROM information_schema.innodb_trx;
   -- MySQL: full session list, look for long Time values
   SHOW PROCESSLIST;
   ```

   A long-running transaction here — including a read-only one — is the single biggest predictor of an ALTER-caused outage, independent of whether the ALTER itself is classified as cheap.

5. **Set a lock-acquisition timeout so a stuck ALTER fails fast instead of queuing indefinitely and blocking everything behind it:**

   ```sql
   -- Postgres
   SET lock_timeout = '2s';
   ALTER TABLE orders ADD COLUMN priority int;
   ```

   ```sql
   -- MySQL
   SET SESSION lock_wait_timeout = 2;
   ALTER TABLE orders ADD COLUMN priority int, ALGORITHM=INSTANT, LOCK=NONE;
   ```

   If the lock can't be acquired within the timeout, the statement errors instead of sitting in the queue. Pair this with a retry-with-backoff loop in the deploy script rather than a bare failure — the retry gives transient long-running queries time to clear on their own.

6. **If it rewrites, or needs a wide lock on a hot table, don't run it directly.** Move to an online mechanism (`CREATE INDEX CONCURRENTLY`, `pt-online-schema-change`, `gh-ost`) or split it into expand/contract phases. This lesson is about diagnosing the risk; L05 and L07 cover engineering around it once you've diagnosed it as dangerous.

7. **Rehearse against a production-shaped copy** — same row count, same index set, ideally the same hardware class — because rewrite duration scales with table size and a 50k-row staging table will not reveal a 40-minute production rewrite, and a quiet staging environment has no long-running transactions to reveal queue-pileup risk (see L08).

**60-second decision checklist**, for when you just need a go/no-go before a deploy window:

- [ ] I have the literal statement, not a paraphrase of it (exact types, exact default expressions).
- [ ] I know the production engine version, not "whatever we usually run."
- [ ] I've classified it as metadata-only or rewrite using the table below, for *that* version.
- [ ] I've queried for long-running transactions on the target table right now.
- [ ] I have a `lock_timeout`/`lock_wait_timeout` set, not an open-ended wait.
- [ ] If it rewrites or needs a wide lock, I've routed it to L05/L07 instead of running it raw.
- [ ] I've run it against a production-shaped copy and measured actual duration.

If any box is unchecked, that's the risk you're carrying into the deploy, not a formality you skipped.

## Produce the artifact

Annotated lock-risk table for the five operations named in this lesson. "Rewrite?" means the engine physically rewrites every existing row. "Lock" is the strongest lock held during the operation. "Scales with table size?" tells you whether duration is a function of row count, independent of lock-queue-wait time (which can dominate regardless of this column — see the worked example above).

### Postgres

| Operation | Lock held | Rewrite? | Scales with size? | Risk | Notes |
|---|---|---|---|---|---|
| `ADD COLUMN col TYPE` (nullable, no default) | `ACCESS EXCLUSIVE` | No | No | **Low** | Pure catalog edit. Milliseconds even on huge tables — *if* the lock is granted immediately. |
| `ADD COLUMN col TYPE NOT NULL DEFAULT <const>` | `ACCESS EXCLUSIVE` | No (PG11+) / **Yes (≤PG10)** | No (PG11+) / Yes (≤PG10) | **Low on PG11+, High on ≤PG10** | PG11 stores the default in `pg_attribute.attmissingval` and serves it virtually for existing rows — no rewrite needed. A **volatile** default (`gen_random_uuid()`, anything that must produce a distinct per-row value) forces a real rewrite even on PG11+, because each row needs a materialized value, not a shared virtual one. |
| `ADD INDEX` (`CREATE INDEX`, no `CONCURRENTLY`) | `SHARE` | No (index build, not table rewrite) | Yes (build time) | **High on write-heavy tables** | Blocks all `INSERT`/`UPDATE`/`DELETE` on the table for the full index-build duration; reads still work. `CREATE INDEX CONCURRENTLY` drops the lock to `ShareUpdateExclusiveLock` (blocks other DDL, not DML) at the cost of two table scans and no transaction-block support; a failed run leaves an `INVALID` index that must be manually dropped and retried. |
| `ALTER TYPE` (e.g. `int→bigint`, narrowing `varchar(n)`, `text→int`) | `ACCESS EXCLUSIVE` | **Yes**, unless the new type is binary-coercible to the old | Yes (unless binary-coercible) | **High** | Full table rewrite plus every dependent index gets rebuilt. Widening a `varchar` length constraint, or converting `varchar↔text`, is binary-coercible and metadata-only. Almost everything else — narrowing, cross-type conversions, precision changes — is not. Verify on a staging copy; don't rely on intuition about "similar" type changes. |
| `DROP COLUMN` | `ACCESS EXCLUSIVE` | No | No | **Low (lock), deferred cost** | Marks the column dead in the catalog (`attisdropped = true`); bytes stay on disk until a later `UPDATE` rewrites the row or `VACUUM FULL` reclaims space. The lock itself is brief even on huge tables — you're deferring disk cost, not lock cost. |

### MySQL (InnoDB, 8.0 baseline — version deltas called out explicitly)

| Operation | Algorithm | `LOCK=` | Rewrite? | Scales with size? | Risk | Notes |
|---|---|---|---|---|---|---|
| `ADD COLUMN col TYPE` | `INSTANT` (8.0.12+) / `INPLACE` (≤8.0.11) | `NONE` | No (8.0.12+) / No, but rebuilds table (≤8.0.11) | No (8.0.12+) / Yes (≤8.0.11) | **Low on 8.0.12+, Medium on older** | Instant path only updates the data dictionary. On 5.7 or early 8.0, this is a full table rebuild — non-blocking for DML thanks to the online-DDL log, but still I/O-heavy and can lag replicas. |
| `ADD COLUMN col TYPE NOT NULL DEFAULT <const>` | `INSTANT` (8.0.12+, same eligibility as plain `ADD COLUMN`) | `NONE` | No | No | **Low on 8.0.12+** | Same instant path, as long as the default is a true constant and the table/column combination is eligible (not first-in-row, compatible row format). Function-based or non-deterministic defaults may not qualify — test the exact statement rather than assuming. |
| `ADD INDEX` | `INPLACE` | `NONE` (typical secondary index) | No (index build only) | Yes (build time) | **Medium** | Concurrent DML is allowed via the online-DDL log during scan/sort/build; brief exclusive MDL only at start and at the final commit. Large tables mean a long build window during which a conflicting concurrent DDL, or a metadata-lock queue pileup (see the worked example), can still stall requests. |
| `MODIFY COLUMN` type change (e.g. `int→bigint`, most conversions) | `COPY` (most cases; a few narrow width-preserving changes are `INPLACE`) | `SHARED`, effectively exclusive at the final rename | **Yes** | Yes | **High** | Builds a full shadow copy of the table, then does an atomic rename. The copy phase is I/O-bound and proportional to table size; the final rename briefly needs an exclusive MDL that queues behind anything still touching the table, same pileup risk as Postgres. |
| `DROP COLUMN` | `INSTANT` (**8.0.29+ only**) / `INPLACE` (earlier) | `NONE` | No (8.0.29+) / No, but rebuilds table (earlier) | No (8.0.29+) / Yes (earlier) | **Low on 8.0.29+, Medium on older** | The sharpest engine/version trap in this table: Postgres has been metadata-only for `DROP COLUMN` for decades. MySQL only got there in 8.0.29. On anything older, dropping a column silently costs a full table rebuild that a Postgres-trained instinct won't anticipate. |

**Worked example — applying the table to a real ticket.** Say a ticket asks for `ALTER TABLE orders ADD COLUMN priority int NOT NULL DEFAULT 0;` on a Postgres 13 database with an `orders` table at 300M rows. Row two of the Postgres table applies: PG13 is above the PG11 threshold, `0` is a non-volatile constant, so this is **Low risk, metadata-only** — the danger isn't the rewrite, it's purely whether step 4 (checking `pg_stat_activity`) turns up a long-running transaction on `orders` at deploy time. If it does, that's a "wait for it to clear or set `lock_timeout` and retry" situation, not a "redesign the migration" situation. Contrast with the same ticket against a MySQL 5.7 database: `ADD COLUMN` there is `INPLACE`, not `INSTANT` — it rebuilds the table. On 300M rows that's a real-duration operation, and the right move is checking L07 for an online tool rather than running it directly against production.

## Pitfalls

- **"It's just an ADD COLUMN, it's always instant."**
  True only above specific versions and only for constant, non-volatile defaults. A `DEFAULT gen_random_uuid()`, or a deploy target still running Postgres 10 / MySQL 5.7, turns "instant" into "full rewrite," and nobody notices until the table is big enough for it to matter.

- **Trusting `LOCK=NONE` as a guarantee instead of a request.**
  MySQL will error if it can't honor `LOCK=NONE`/`ALGORITHM=INPLACE` for your exact statement — which is actually the *safe* failure mode, because it tells you loudly. The dangerous version of this mistake is omitting the clause entirely and letting MySQL silently fall back to `COPY`.

- **Lock-queue pileup from an unrelated long-running query.**
  The classic incident, detailed in the worked example above: a nightly analytics job or an app-side `SELECT` left open in a transaction is still running when the migration fires. The migration's lock request queues behind it, and because lock grants queue in arrival order, every ordinary request behind the migration queues too. From the outside this looks like "the database is down." The on-call engineer often can't find anything wrong with the migration itself, because the migration isn't slow — it's waiting.

- **`ALTER TYPE` / `MODIFY COLUMN` surprise rewrite.**
  Widening a `varchar` feels the same as narrowing one, or converting `text` to `int`. One is metadata-only; the others silently rewrite the whole table plus every dependent index. Test the exact type change on a production-shaped copy — don't reason by category.

- **`ADD CONSTRAINT ... NOT NULL` taking a full table scan under an exclusive lock (Postgres).**
  Adding `NOT NULL` directly forces Postgres to scan every row to prove no `NULL`s exist, under `ACCESS EXCLUSIVE`, for the whole scan. The safe two-step pattern:

  ```sql
  -- Step 1: instant, no scan
  ALTER TABLE orders ADD CONSTRAINT orders_priority_not_null
    CHECK (priority IS NOT NULL) NOT VALID;

  -- Step 2: scans the table, but only needs ShareUpdateExclusiveLock
  -- (doesn't block reads/writes)
  ALTER TABLE orders VALIDATE CONSTRAINT orders_priority_not_null;
  ```

  On PG12+, a subsequent `ALTER TABLE orders ALTER COLUMN priority SET NOT NULL;` can skip its own scan entirely, because the validated check constraint already proves the invariant.

- **Running DDL without a lock-acquisition timeout during business hours.**
  Without `lock_timeout`/`lock_wait_timeout`, a queued ALTER sits indefinitely, and so does everything behind it, until a human notices and manually kills a session. With a timeout set, the ALTER fails fast and loudly, and a retry loop (or the human) gets a clear signal instead of a silent stall.

- **`CREATE INDEX CONCURRENTLY` failing and leaving an `INVALID` index behind.**
  It doesn't clean up after itself. An invalid index still consumes disk and can confuse the planner or cause `already exists` errors on the next attempt, until you explicitly `DROP INDEX` and retry.

- **Staging doesn't reproduce either risk axis.**
  A staging table with 1% of production's row count won't reveal rewrite duration, and a quiet staging environment has no long-running transactions to reveal queue-pileup risk. Rehearsing on a production-shaped copy (L08) is the only way to see either failure mode before it's live.

- **Rebuild-based DDL on MySQL replicas causing replication lag or false failover.**
  A `COPY`-algorithm change, or a pre-8.0.29 `DROP COLUMN`, replays as a rebuild on each replica. On statement-based or even row-based replication this can serialize behind normal traffic and spike replica lag, which can then trip lag-based alerting or failover logic that has nothing to do with the migration's actual intent.

- **Postgres physical replicas stalling on `AccessExclusiveLock` replay.**
  Streaming replicas apply WAL records serially, including the `AccessExclusiveLock` acquisition for a rewrite-based `ALTER`. While the replica replays that record, hot-standby queries holding a conflicting lock on the same relation can be canceled outright (a "recovery conflict"), or replay itself pauses until `max_standby_streaming_delay` is hit. A rewrite that's merely slow on the primary can turn into query cancellations or growing replica lag on every read replica downstream — mirror the MySQL replica risk above, don't assume it's MySQL-only.

## Terms used

- **`ddl-locking-and-blocking-risk`** — the general hazard that a DDL statement needs some lock to run, that lock can conflict with ordinary application traffic, and the *wait to acquire* that lock can block far more traffic than the DDL's own work would suggest.
- **`table-rewrite-vs-metadata-change`** — the axis of whether a DDL operation only edits the catalog entry describing a table (cheap, size-independent) or physically rewrites every existing row (expensive, proportional to table size and I/O).
- **`engine-specific-lock-semantics`** — the fact that lock strength, lock names, and which operations qualify for a cheap path are defined per-engine and per-version, not by the SQL standard; the same statement can be free on one engine/version and an outage on another.
- **`ACCESS EXCLUSIVE`** — Postgres's strongest lock mode; conflicts with every other lock mode, including a plain `SELECT`'s `ACCESS SHARE`. Most `ALTER TABLE` forms take this.
- **`ShareUpdateExclusiveLock`** — a weaker Postgres lock that conflicts with other DDL and with itself, but not with ordinary reads/writes; used by `CREATE INDEX CONCURRENTLY` and `VALIDATE CONSTRAINT`.
- **Metadata lock (MDL)** — MySQL's mechanism for protecting table structure; every statement, including a plain `SELECT` inside an open transaction, holds an MDL on the tables it touches for the life of the transaction — which is exactly what a queued ALTER has to wait behind.
- **`ALGORITHM=INSTANT / INPLACE / COPY`** — MySQL's classification of how an `ALTER TABLE` is executed: `INSTANT` (catalog-only), `INPLACE` (rebuilds in place, may or may not block concurrent DML), `COPY` (builds a full shadow table and swaps it in).
- **`LOCK=NONE / SHARED / EXCLUSIVE`** — the concurrent-DML permission MySQL grants (or is asked to grant) during an online DDL operation, independent of the algorithm used.
- **Lock queue pileup (lock queue starvation)** — the failure mode where a pending exclusive lock request blocks not only its own operation but every subsequent compatible request that arrives after it, because grants are processed roughly in arrival order.
- **Binary coercible** — a Postgres type change is binary coercible when the new type's on-disk representation is identical to the old one (e.g. `varchar(n)` widened, `varchar↔text`), which is what allows the change to skip a rewrite.

## Going deeper

- L01 *What a Migration Actually Is* — ./L01-what-a-migration-actually-is.md — the versioned-code framing this lesson assumes.
- L03 *Writing Migrations You Can Actually Undo* — ./L03-writing-migrations-you-can-undo.md — what happens after a lock-risky change ships and needs to be reversed.
- L05 *The Expand-Contract Pattern* — ./L05-the-expand-contract-pattern.md — how to turn a risky single-step `ALTER` (like adding `NOT NULL`) into a sequence of individually cheap, individually safe steps.
- L06 *Backfills: Moving Data Without Melting the Database* — ./L06-backfills-moving-data-safely.md — the batched/throttled alternative to letting a rewrite-based `ALTER` do the work in one shot.
- L07 *Choosing Your Online Schema Change Mechanism* — ./L07-choosing-online-schema-change-mechanism.md — when to reach for `pt-online-schema-change`/`gh-ost`/`CONCURRENTLY` instead of the raw statement.
- L08 *Testing Migrations Like Production Code* — ./L08-testing-migrations-like-production-code.md — how to rehearse a migration against a production-shaped copy so rewrite duration and lock-pileup risk both surface before they're live.
- L10 *The Architect: Governing Migrations Across an Org* — ./L10-governing-migrations-across-an-org.md — turning this lesson's manual checklist into a review gate everyone follows.
- `../postgresql/_index.md` — engine-specific internals, MVCC, and catalog structure behind the lock behavior described here.
- `../database-internals/_index.md` — storage engine fundamentals (row formats, page rewrites) that explain why some changes require a physical rewrite.
- `../indexes/_index.md` — index build mechanics referenced in the `ADD INDEX` rows above.
- `../incident-response/_index.md` — for when a lock-queue pileup is happening live: how to identify and safely terminate the blocking session.
- `../sre-reliability-engineering/_index.md` — broader operational practice for scheduling and monitoring risky schema changes against SLOs.
