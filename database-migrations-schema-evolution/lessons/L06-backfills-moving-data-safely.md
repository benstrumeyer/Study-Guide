# L06 — Backfills: Moving Data Without Melting the Database

One-line: Separate the data migration from the schema migration and run it as a batched, throttled, resumable background job.

## Intuition

You've done the easy part. [[L05-the-expand-contract-pattern|L05]] taught you to add the new column additively — `orders.total_cents BIGINT NULL` sits next to the old `orders.total_dollars NUMERIC`. That `ALTER TABLE` took milliseconds. Nobody noticed.

Now you have to actually fill `total_cents` for the 40 million existing rows. That's not a schema change anymore — it's a data change, and data changes at that scale behave nothing like DDL. A schema change touches metadata. A backfill touches every row. If you write it the way you'd write a one-off script — `UPDATE orders SET total_cents = total_dollars * 100` — you are not running a migration, you are running a denial-of-service attack against your own database.

Here's why. A naive single-statement `UPDATE` over 40 million rows:

- Opens one enormous transaction (on Postgres/SQL Server) that holds row/page locks for the entire duration — minutes to hours — blocking writers and sometimes readers on that table.
- Generates a massive burst of WAL/binlog/transaction-log traffic, which can fill disk, stall replication, and blow out your replica lag SLA.
- Bloats the table (Postgres MVCC leaves dead tuples; needs a big autovacuum afterward) or fragments it (SQL Server page splits).
- Cannot be paused. If it's 80% done and something goes wrong — disk fills, a lock timeout cascades, someone fat-fingers a deploy — you either let it finish or roll back the *entire* transaction and lose all progress.
- Has no way to answer "is it done yet" other than "did the statement return."

The fix is the same idea that shows up everywhere else in distributed systems: stop treating this as one big atomic operation and treat it as a stream of small, independent, retryable units of work. A backfill is a background job, not a migration step. It has its own lifecycle — start, pause, resume, monitor, finish — and it should survive a crash exactly the way any other production job would.

The mental model: **the schema migration is instant and cheap; the backfill is slow and expensive; never confuse the two, and never let the backfill hold a lock that the schema migration wouldn't need to hold.**

## What's actually happening

### Why "just run an UPDATE" breaks in production

Three separate physical constraints conspire against the naive approach, and they differ by engine — know which ones apply to yours.

| Constraint | Postgres | MySQL/InnoDB | SQL Server |
|---|---|---|---|
| Transaction size | Long transaction holds `xmin` back, blocks vacuum, bloats table | Long transaction grows the undo log; can hit `innodb_log_file_size` pressure | Long transaction holds locks in the log, blocks log truncation, can blow the transaction log |
| Lock duration | Row-level locks held until commit | Row-level (or gap) locks held until commit | Row/page locks escalate to table lock past a threshold (~5,000 locks by default) |
| Replication impact | One huge WAL burst; logical replication subscribers can lag hard | One huge binlog event group; replicas apply serially and can fall far behind | One huge log record; Always On secondaries can lag |
| Undo/rollback cost | N/A (MVCC, no undo needed but cleanup after) | Rollback of a huge transaction can take *longer* than the original write | Rollback replays the whole log segment — can take longer than the forward pass |

That last row is the sneaky one. If a 40-million-row single-statement update fails at row 39 million for any reason — a constraint violation, a deadlock, someone killing the connection — your database now has to *roll back* 39 million rows of work, which on some engines takes longer than the update did. You waited two hours to end up exactly where you started, except the table is now locked for a third hour undoing it.

### The batching model

A backfill decomposes the single giant `UPDATE` into thousands of small transactions, each touching a bounded slice of rows — typically 500 to 20,000 rows depending on row width and table hotness. Each batch:

1. Selects a bounded range of rows that still need work.
2. Updates just that range, in its own short transaction.
3. Commits.
4. Records where it left off (the checkpoint).
5. Sleeps briefly to let replication, vacuum, and normal application traffic catch up.
6. Repeats.

This turns one lock held for two hours into ten thousand locks each held for tens of milliseconds. The application never sees a two-hour stall — it sees a slightly busier table for however many hours the whole backfill takes, spread thin.

### Picking your row-selection strategy

You need a stable way to say "give me the next N rows that still need work" without re-scanning rows you've already done and without missing rows that arrive concurrently. Three common patterns, in order of preference:

**1. Primary-key range walking (best for large tables with sequential/indexed PKs).**

```sql
-- checkpoint table tracks last_id processed
SELECT id FROM orders
WHERE id > :last_checkpoint_id
ORDER BY id
LIMIT 5000;
```

Fast, uses the PK index, no full scan, trivially resumable — the checkpoint *is* the last id. This is the default choice for anything with a monotonic integer or UUIDv7 primary key.

**2. Predicate-based ("find the null ones") — simple but dangerous at scale.**

```sql
UPDATE orders SET total_cents = total_dollars * 100
WHERE total_cents IS NULL
LIMIT 5000;
```

Simple to write, but `WHERE total_cents IS NULL` gets slower as the backfill progresses unless you have an index on `total_cents IS NULL` (a partial index), because the database has to skip over an ever-growing pile of already-done rows to find the remainder. Fine for tables under a few million rows; add a partial index (`CREATE INDEX CONCURRENTLY ... WHERE total_cents IS NULL`) if you go this route on anything bigger.

**3. Cursor/keyset on an indexed timestamp (best when you want oldest/newest first, e.g. backfilling recent data first).**

```sql
SELECT id FROM orders
WHERE created_at > :last_checkpoint_ts
   OR (created_at = :last_checkpoint_ts AND id > :last_checkpoint_id)
ORDER BY created_at, id
LIMIT 5000;
```

Use this when business priority says "new data matters more than old data" (e.g., backfill the last 90 days first so reporting is correct sooner, then mop up history).

Avoid `OFFSET`-based pagination (`LIMIT 5000 OFFSET 500000`) for backfills. Offset pagination re-scans and discards every row before the offset on every single query — it starts fast and gets quadratically slower as the backfill progresses. It is the single most common rookie mistake in backfill scripts.

### Throttling: giving the database room to breathe

Batching alone controls lock *duration*. It doesn't control lock *frequency* — you can still hammer the table with 5,000-row updates back-to-back with zero pause and cause the same replication lag and I/O contention you were trying to avoid, just spread across more transactions instead of one.

Throttling adds deliberate slack between batches:

- **Fixed sleep** — simplest: `sleep(200ms)` between batches. Predictable, easy to reason about, easy to tune by hand.
- **Adaptive/feedback throttling** — check a live signal before each batch and back off if it's unhealthy:
  - Replica lag (`pg_stat_replication`, `SHOW SLAVE STATUS`) — pause if lag exceeds N seconds.
  - Active connections / lock wait count — pause if contention spikes.
  - CPU or I/O utilization on the primary — pause if above a threshold.

Adaptive throttling is worth the extra complexity on any table that's actively read from during business hours, or any backfill expected to run for many hours. A fixed sleep tuned for 2am traffic will still hammer the database if the job is still running at 10am peak.

### Idempotency and checkpointing — the part that saves you at 3am

The job **will** be interrupted. The deploy will restart the worker. The database will fail over. Someone will `Ctrl+C` it to free up resources for an incident. The design question is not "how do I prevent interruption" — you can't — it's "what happens the moment after."

Two properties make that moment safe:

**Idempotent batches.** Running the same batch twice must produce the same result as running it once. Prefer updates that are naturally idempotent:

```sql
UPDATE orders SET total_cents = total_dollars * 100
WHERE id BETWEEN :start_id AND :end_id
  AND total_cents IS NULL;   -- guard: only touch un-backfilled rows
```

The `AND total_cents IS NULL` guard means re-running this exact batch after a crash is a no-op for rows already done — it only touches what's left. This is cheap insurance and you should add it even when you're confident the batch boundaries won't overlap.

**Persisted checkpoint.** The "where did I leave off" state must live *outside* the worker process — in the database, not in a variable in memory. A dedicated table works well and doubles as your monitoring surface:

```sql
CREATE TABLE backfill_jobs (
  job_name        TEXT PRIMARY KEY,
  last_checkpoint TEXT NOT NULL,      -- last_id, last_ts, whatever your cursor is
  rows_processed  BIGINT NOT NULL DEFAULT 0,
  status          TEXT NOT NULL DEFAULT 'running',  -- running | paused | completed | failed
  started_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  error_detail    TEXT
);
```

The loop becomes: read checkpoint → process one batch → commit data change → commit checkpoint update (ideally in the *same* transaction as the batch, so a crash between the two can never leave them inconsistent) → sleep → repeat. On restart, the job reads `last_checkpoint` from the table and picks up exactly where it stopped. No manual bookkeeping, no "which batch was I on" spreadsheet, no re-running the whole thing from row 1.

The combination of range-based batches, an idempotency guard, and a transactionally-consistent checkpoint is what makes "kill -9 the worker mid-backfill" a non-event instead of an incident.

```mermaid
flowchart TD
    A[Read last checkpoint] --> B[Select next batch of rows]
    B --> C[Update batch, guarded by idempotency check]
    C --> D[Commit batch + checkpoint in one transaction]
    D --> E{More rows pending?}
    E -->|Yes| F[Sleep / throttle]
    F --> B
    E -->|No| G[Run completeness check]
    G --> H[Mark job completed]

    Z{"Worker restarts mid-run"} -->|status = failed| M[Wait for manual review]
    Z -->|status = running, stale| B
```
*Data and checkpoint commit together, so a crash mid-loop only ever replays one small batch, never the whole backfill.*

## The workflow

1. **Confirm the schema is already expanded.** The new column/table must exist and be nullable/optional before backfill starts ([[L05-the-expand-contract-pattern|L05]]). The backfill never creates schema — it only moves data into schema that's already there.
2. **Size the table and estimate the run.** `SELECT count(*)` (or an estimate from `pg_class.reltuples` / `information_schema` stats for huge tables — a real `count(*)` on 40M+ rows is itself expensive). Divide by batch size to get batch count; multiply by (batch time + sleep) to get a wall-clock estimate. Tell people this number before you start.
3. **Pick the row-selection strategy** — PK range walk, predicate with partial index, or timestamp cursor — based on table shape and business priority (see table above).
4. **Choose batch size and throttle interval** by testing on a staging replica of realistic size, not your 500-row dev fixture. Start conservative (small batch, longer sleep), measure replica lag and query latency impact, then tune up.
5. **Build the checkpoint table and the idempotency guard** into the batch query itself, not as an afterthought.
6. **Add observability**: log every N batches, expose `rows_processed / total_rows` somewhere a human can see it (dashboard, `SELECT * FROM backfill_jobs`, whatever's cheapest), and alert if the job stalls (no checkpoint movement for X minutes) or if `status = 'failed'`.
7. **Dry-run on a production-sized staging copy.** Watch replica lag, lock wait times, and CPU under realistic concurrent load, not an idle staging box.
8. **Run it during a low-traffic window for the first hour**, watching live metrics, then let it run unattended if it's stable — that's the whole point of building it as a resumable job instead of a maintenance-window script.
9. **Verify completeness** with a count/checksum query before treating the backfill as done (see Pitfalls — "declared done without verifying").
10. **Only then** does the contract phase of [[L05-the-expand-contract-pattern|expand-contract]] become safe to schedule — you cannot make the new column `NOT NULL` or drop the old column until every row has been backfilled.

## Produce the artifact

**Artifact: Backfill job design doc** for the `orders.total_cents` example (adapt the specifics to your own table). Write this *before* you write the job, not after — it forces you to answer the questions that turn into 3am pages if left unanswered.

```markdown
# Backfill Design: orders.total_dollars -> orders.total_cents

## Scope
- Table: orders (≈42,000,000 rows, growing ~15,000 rows/day)
- Source column: total_dollars NUMERIC(10,2)
- Target column: total_cents BIGINT NULL (already added via expand migration, 2026-06-14)
- Transform: total_cents = ROUND(total_dollars * 100)

## Row selection strategy
- Primary-key range walk on orders.id (bigint, sequential, indexed).
- Query shape:
    SELECT id FROM orders
    WHERE id > :last_checkpoint_id
    ORDER BY id
    LIMIT :batch_size;

## Batch size
- 5,000 rows per batch.
- Rationale: staging test (45M-row clone) showed 5,000-row batches complete
  in ~180ms and keep max lock wait under 20ms with concurrent app traffic
  replayed at 1.2x production QPS. 20,000-row batches pushed p99 write
  latency on the orders table from 8ms to 41ms — too hot.

## Throttle / sleep interval
- Fixed 250ms sleep between batches as the floor.
- Adaptive guard: before each batch, check replica lag
  (pg_stat_replication.replay_lag on read-replica-1). If lag > 5s,
  sleep an additional 2s and re-check before proceeding. If lag > 30s
  for 3 consecutive checks, auto-pause the job (status='paused') and
  page #data-eng.

## Checkpoint column / mechanism
- backfill_jobs table, job_name = 'orders_total_cents_20260701'.
- last_checkpoint stores the last orders.id processed (as TEXT, cast to bigint).
- Checkpoint update and data UPDATE happen in the same transaction:
    BEGIN;
      UPDATE orders SET total_cents = ROUND(total_dollars * 100)
      WHERE id BETWEEN :batch_start AND :batch_end
        AND total_cents IS NULL;
      UPDATE backfill_jobs
      SET last_checkpoint = :batch_end, rows_processed = rows_processed + :n,
          updated_at = now()
      WHERE job_name = 'orders_total_cents_20260701';
    COMMIT;

## Idempotency guard
- AND total_cents IS NULL on every batch UPDATE — re-running any batch
  after a crash is a no-op for already-completed rows.
- Batch boundaries are derived from checkpoint at read time, so no two
  in-flight batches can overlap under normal (single-worker) operation.

## Resume-after-crash behavior
- On worker start: SELECT last_checkpoint FROM backfill_jobs WHERE job_name = ...
- If no row exists, insert one with last_checkpoint = 0 (job start).
- If status = 'failed', do NOT auto-resume — require manual status reset
  to 'running' after the on-call engineer reviews error_detail.
- If status = 'running' but updated_at is >10 min stale (previous worker
  died without updating status), safe to resume automatically — the
  idempotency guard makes re-processing the last in-flight batch harmless.

## Concurrency
- Single worker process. No parallel workers for v1 (table is not wide
  enough to justify the coordination complexity of partitioned parallel
  workers — see Going Deeper).

## Verification (definition of done)
- SELECT count(*) FROM orders WHERE total_cents IS NULL; must return 0.
- Spot-check: SELECT count(*) FROM orders WHERE total_cents <> ROUND(total_dollars*100);
  must return 0 (catches transform bugs, not just missed rows).
- Only after both checks pass: file the contract-phase migration to make
  total_cents NOT NULL and schedule the drop of total_dollars per L05.

## Estimated runtime
- 42,000,000 rows / 5,000 per batch = 8,400 batches.
- ~180ms batch + 250ms sleep = ~430ms/batch => ~60 minutes steady-state,
  plus adaptive-throttle pauses. Budget 2 hours wall clock.

## Rollback
- This job only writes to the new, unused-by-application-code column.
  If something goes wrong mid-run, the safe action is: set status='paused',
  investigate, and either resume or truncate total_cents back to NULL
  and start over. The old column and all reads/writes against it are
  untouched — there is no reader depending on total_cents yet.
```

## Pitfalls

- **Running the backfill in the same deploy/migration step as the schema change.** The schema change is milliseconds; the backfill is hours. Bundling them means your "migration" now holds a deploy pipeline hostage for hours, and a backfill failure blocks an unrelated deploy. Keep them as separate, independently-triggerable jobs.
- **No idempotency guard on the batch UPDATE.** Without `WHERE total_cents IS NULL` (or equivalent), a crash-and-resume can double-apply a transform. For `x = x * 100` that's catastrophic and silent — you won't notice until a customer's invoice is 100x too large.
- **Checkpoint and data write in separate transactions.** If the data commits but the checkpoint update crashes before committing, you reprocess that batch — usually harmless with a good idempotency guard, but if the checkpoint commits and the data doesn't (crash between the two statements without a shared transaction), you *skip* a batch of rows forever and nobody notices until the completeness check — if you remembered to write one.
- **OFFSET-based pagination.** Quadratic slowdown as the backfill progresses; a job that takes 20 minutes at row 1 can take 6 hours by row 30 million. Always paginate by an indexed cursor value, never by row-count offset.
- **No adaptive throttle, only a fixed sleep tuned for off-peak hours.** A backfill that starts at 2am and is still running at 10am will hammer the database exactly when it can least afford it, because the fixed sleep doesn't know traffic changed.
- **Declared done without verifying.** "The job finished" (exit code 0, or the loop terminated) is not the same claim as "every row got processed correctly." Rows inserted *during* the backfill by concurrent application traffic can slip past a cursor that already moved beyond their PK/timestamp range. Always run a completeness query (`WHERE total_cents IS NULL`) as a separate, explicit verification step before the contract phase touches anything — this is the single most common way backfills quietly fail: the job "succeeds" but a few thousand rows never got touched because they were written between two of the job's queries.
- **Backfilling straight through the contract phase.** Making the new column `NOT NULL` or dropping the old column *before* verification confirms 100% completion turns a recoverable "we missed some rows" into an unrecoverable "we deleted the source data we needed to fix it." Keep expand → backfill → verify → contract as four distinct, gated steps, not three.
- **Forgetting concurrently-inserted rows entirely.** If new `orders` rows are being written by the application throughout the multi-hour backfill window, and the application code isn't yet dual-writing `total_cents` for new rows (see [[L09-the-cutover-dual-writes-shadow-reads|L09]]), your backfill will chase a moving target forever, or finish and immediately be "wrong" again for the next batch of inserts. Decide explicitly: does new-row application code populate the new column already (ideal — then backfill only needs to sweep historical rows once), or does the backfill job need to re-sweep periodically until cutover?
- **One backfill script reused unchanged for every table "because it worked last time."** Batch size and throttle interval that were safe for a 2-million-row table can be dangerously aggressive on a 200-million-row hot table with tight foreign keys and cascading triggers. Re-measure on staging every time; don't copy-paste tuning constants across tables.
- **Ignoring triggers, foreign keys, and cascades on the target table.** A `total_cents` backfill on `orders` might fire an `AFTER UPDATE` trigger that recalculates a materialized `order_totals` summary table on every single row — multiplying your I/O load by whatever the trigger does. Know what fires before you run 8,400 batches through it.

## Terms used

- **Backfill** — a data migration that populates or transforms existing rows to match a newly-expanded schema, run separately from the DDL that created the schema.
- **Batch** — a bounded slice of rows processed and committed together in one short transaction, rather than the whole table in one transaction.
- **Throttle** — a deliberate pause (fixed or adaptive) between batches to bound the rate of load the backfill places on the database.
- **Checkpoint** — a persisted marker (row id, timestamp, cursor) recording exactly how far a backfill has progressed, stored in the database so it survives a worker crash or restart.
- **Idempotent operation** — an operation that produces the same end state whether it's applied once or applied multiple times; essential for safely retrying a batch after an interrupted job.
- **Cursor/keyset pagination** — paginating by "give me rows after this indexed value" rather than by row-count offset; stays fast regardless of how far into the table you are.
- **Replica lag** — how far a read replica trails the primary in applying writes; a common throttle signal because a fast backfill on the primary can outrun replication capacity.
- **Dry run** — executing the backfill (or a close simulation of it) against a production-shaped staging copy to observe real timing and load before running it against production.
- **Completeness check** — an explicit query run after the backfill loop exits to confirm every row was actually processed, distinct from the job merely terminating without error.

## Going deeper

- **Parallel workers.** For very large tables, a single-worker sweep can be too slow even at a healthy throttle rate. Splitting the PK range into N disjoint shards and running N workers in parallel (each with its own checkpoint row in `backfill_jobs`, keyed by shard) multiplies throughput — but multiplies write contention too, and requires the shard boundaries to be genuinely disjoint or you reintroduce the double-apply risk the idempotency guard was protecting against. Only reach for this once a measured single-worker run is provably too slow for your maintenance window, not preemptively.
- **Online schema change tools that bundle backfill in.** Tools like `gh-ost` and `pt-online-schema-change` (see [[L07-choosing-online-schema-change-mechanism|L07]]) actually perform something backfill-shaped internally — they copy rows from the old table to a shadow table in throttled batches while dual-writing changes via triggers or binlog tailing. Understanding manual backfill design makes reading their throttle/chunk-size flags (`--chunk-size`, `--max-lag`) far more legible; they're solving exactly this problem, just fused with the DDL step.

  ```bash
  gh-ost \
    --host=db-primary.internal --database=shop --table=orders \
    --alter="ADD COLUMN total_cents BIGINT" \
    --chunk-size=1000 --max-lag-millis=1500 \
    --allow-on-master --execute
  ```
- **Dual writes during backfill.** If application code is updated to write the new column for *new and updated* rows before the backfill starts, the backfill only has to sweep genuinely stale historical rows once, and the "moving target" pitfall above disappears. This is the setup step for the fuller dual-write/shadow-read pattern in [[L09-the-cutover-dual-writes-shadow-reads|L09]].
- **Backfills as first-class background jobs.** Everything in this lesson — batching, checkpointing, idempotency, adaptive throttling — is the same shape as any long-running background job, not something unique to migrations. If your org has a job queue system (Sidekiq, Celery, a durable-execution framework like Temporal), backfills are a natural fit for it instead of a bespoke script; see the background-jobs guide for the general pattern this lesson specializes.
- **Governance: who's allowed to run a backfill against a shared table.** At org scale, an uncoordinated backfill against a table three other teams also write to is how you get a surprise incident. [[L10-governing-migrations-across-an-org|L10]] covers the review and ownership process that catches this before it ships.

Related guides: [[../background-jobs/_index|background-jobs]], [[../database-internals/_index|database-internals]], [[../postgresql/_index|postgresql]], [[../sql-server/_index|sql-server]], [[../sre-reliability-engineering/_index|sre-reliability-engineering]], [[../distributed-systems/_index|distributed-systems]]

---

Siblings: [[L01-what-a-migration-actually-is|L01 What a Migration Actually Is]] · [[L02-reading-the-lock-behind-the-alter|L02 Reading the Lock Behind the ALTER]] · [[L03-writing-migrations-you-can-undo|L03 Writing Migrations You Can Actually Undo]] · [[L04-decoupling-deploy-from-migrate|L04 Decoupling Deploy From Migrate]] · [[L05-the-expand-contract-pattern|L05 The Expand-Contract Pattern]] · [[L07-choosing-online-schema-change-mechanism|L07 Choosing Your Online Schema Change Mechanism]] · [[L08-testing-migrations-like-production-code|L08 Testing Migrations Like Production Code]] · [[L09-the-cutover-dual-writes-shadow-reads|L09 The Cutover]] · [[L10-governing-migrations-across-an-org|L10 The Architect]]
