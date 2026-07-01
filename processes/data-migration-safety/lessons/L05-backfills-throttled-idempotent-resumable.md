# Backfills: Throttled, Idempotent, Resumable Batches

> Populate the new shape with many small, throttled, re-runnable batches keyed by a cursor — never a single locking UPDATE.

**Tier:** Intermediate · **Lesson handle:** A working backfill script (or pseudocode spec) that processes rows in cursor-keyed batches, throttles between commits, guards against double-writes, persists its cursor, and exposes a kill switch and progress log.

---

## Intuition

Picture a hospital that needs to relabel every paper chart in a records room — ten thousand charts. One approach: lock the records room at 9 a.m., pull every chart at once, relabel them all, and reopen at 5 p.m. Nobody can access a chart all day. That is what a single `UPDATE participants SET new_col = derive(old_col)` does to a million-row table: it holds a write lock, blocks live research traffic, and turns your migration into a planned outage you forgot to plan.

The smarter approach: send one clerk in during off-hours, have them relabel fifty charts at a time, then step out for two minutes, then come back for the next fifty. If the clerk gets sick and goes home, a replacement picks up from the last labelled chart — they do not start from chart one. If a supervisor walks in and says "stop for now," the clerk can put down the folder and leave immediately. That is a throttled, resumable, idempotent backfill. The records room stays open for patients the entire time; progress just happens quietly in the background.

In Interpret's context the "records room" is the GEG participant database. A backfill that stomps all over it at full speed is not just a performance problem — it is a reliability risk for live survey invitations, a data integrity risk for the incentives/payments satellite, and, if it goes wrong mid-run, potentially a correctness disaster you cannot easily detect. The right backfill is designed to be stopped, restarted, audited, and proven correct before the old column is ever dropped.

---

## What's actually happening

### Why a single UPDATE is a lock, not a gift

A `UPDATE participants SET normalized_email = lower(trim(email))` across a million rows is not one fast operation — it is one long transaction. The database engine must hold row-level (or in some engines, page-level) locks on every row it touches until the transaction commits. During that window, any query that needs to write to those rows — say, a webhook from the survey tool updating a participant's last-seen timestamp — blocks and waits. If the backfill takes four minutes, that webhook times out. In a system wired with AI-generated glue code that already has thin error handling, a four-minute stall triggers retries, which create duplicate events, which corrupt your event log. You have now caused two problems while trying to fix one.

The fix is to commit in small increments. Each batch takes locks, does its work, and releases them — a window measured in milliseconds, not minutes. Between batches, the table is fully available.

### The cursor, not OFFSET

The naive "small batch" pattern uses `LIMIT 1000 OFFSET 0`, then `LIMIT 1000 OFFSET 1000`, and so on. This is broken. Each `OFFSET N` query forces the database to scan and discard N rows before returning anything. At offset 500,000, you are scanning half a million rows to deliver a thousand. Runtime grows quadratically. On a busy table, late batches become slow enough to cause the lock contention you were trying to avoid.

The correct pattern uses an ordered, indexed cursor column — typically the primary key or a `created_at` timestamp. Each batch selects rows WHERE `id > last_processed_id ORDER BY id LIMIT 1000`. When the batch commits, you record the maximum `id` you just processed. Next batch starts there. The scan is always a fast index seek, whether you are on batch one or batch five thousand.

### Idempotency: the re-run guarantee

An idempotent operation produces the same result no matter how many times you run it. For a backfill, this means: if batch 47 runs twice (because your script crashed after committing but before persisting the cursor), the second run must not write garbage or double-count.

Two standard techniques: first, a `WHERE new_col IS NULL` guard — only process rows where the new column has not yet been populated. If batch 47 already filled those rows, the second run finds zero eligible rows and does nothing. Second, an `INSERT ... ON CONFLICT DO UPDATE` (upsert) pattern — if the row already exists with the correct value, the upsert is a no-op. Both are valid; `WHERE new_col IS NULL` is simpler and almost always sufficient.

Idempotency is not just a convenience for engineers — it is load-bearing for the payments satellite. If the backfill is populating a `normalized_payout_amount` column in the incentives ledger and a batch runs twice due to a network blip, a non-idempotent script could write a doubled value. Real participants get double-credited or double-debited. That is a compliance event, a trust event, and possibly a financial reconciliation nightmare. The idempotency guard is what separates "we have a data bug" from "we accidentally sent $40,000 to panelists."

### Resumability: the cursor must be durable

If you store the cursor only in memory and the process crashes, you restart from zero. On a large backfill, restarting from zero means re-processing every row you already finished — wasted time at best, a correctness risk at worst (though the idempotency guard makes the re-processing safe, it still burns database I/O and delays completion).

The cursor belongs in durable storage: a dedicated row in a `backfill_state` table, a file on disk, a record in a key-value store. After each batch commits, you update the cursor value in the same (or a subsequent) transaction. On restart, the script reads the cursor first and jumps straight to where it left off.

A `backfill_state` table entry might look like:

```sql
CREATE TABLE backfill_state (
  job_name        TEXT PRIMARY KEY,
  last_cursor     BIGINT,
  rows_processed  BIGINT,
  status          TEXT,        -- 'running', 'paused', 'done'
  updated_at      TIMESTAMPTZ
);
```

This table is also where your kill switch lives. The backfill script checks `status` before each batch. If an operator flips `status = 'paused'`, the next batch sees it and exits cleanly. No `kill -9`, no partial batch, no panic.

### Throttling: be a polite guest

A backfill with no sleep between batches will saturate the database CPU and I/O. Your live survey invitations and webhook processors are running on the same database. They will slow down, time out, and retry — creating exactly the kind of quiet, hard-to-detect failure mode that is most dangerous in an AI-glue-heavy stack.

A simple `sleep(200ms)` between batches reduces average throughput significantly but spreads the load out over hours rather than minutes. The right value depends on your database's headroom: if you have monitoring, watch query latency on live traffic during a test backfill run and tune until live traffic is unaffected. If you lack monitoring, err toward longer sleeps. The backfill is not on a deadline; the live research traffic is.

For more sophisticated control, implement a token-bucket or a rows-per-second cap. But for most backfills on a mid-size panel database, a fixed sleep between batches is sufficient and far easier to reason about.

### Progress logging and the kill switch

A backfill is a long-running production job. Treat it like one. Log after every batch: how many rows processed in this batch, cumulative rows processed, current cursor value, elapsed time, estimated rows remaining. These logs are your ops visibility — they tell you the job is alive, how fast it is going, and whether it is about to finish or has stalled silently.

The kill switch is not optional. At some point someone will notice the backfill is contending with a high-priority survey launch, or a vendor webhook is misbehaving, or an incident is underway and everyone wants the database calm. The ability to pause with a single row update — and resume from exactly that point — is what makes a backfill safe to run alongside live production work.

---

## The workflow (copy this)

```
1. CREATE backfill_state row: job = 'backfill_normalized_email', last_cursor = 0, status = 'running'

2. LOOP:
   a. Read cursor from backfill_state WHERE job = 'backfill_normalized_email'
   b. If status = 'paused' or 'done': exit loop
   c. SELECT id, email
        FROM participants
       WHERE id > {cursor}
         AND normalized_email IS NULL   -- idempotency guard
       ORDER BY id
       LIMIT {batch_size}              -- e.g. 500

   d. If zero rows returned: mark status = 'done', log completion, exit

   e. For each row: compute normalized_email = lower(trim(email))

   f. UPDATE participants
         SET normalized_email = {computed}
       WHERE id = {row.id}
         AND normalized_email IS NULL  -- double-check guard in the write

   g. new_cursor = MAX(id) from this batch

   h. UPDATE backfill_state
         SET last_cursor = {new_cursor},
             rows_processed = rows_processed + {batch_count},
             updated_at = NOW()
       WHERE job = 'backfill_normalized_email'

   i. LOG: "batch done | cursor={new_cursor} | batch={batch_count} | total={rows_processed}"

   j. SLEEP {throttle_ms}             -- e.g. 200ms
```

Notes on the above:
- Steps (f) and (h) can be wrapped in one transaction to guarantee atomicity. If the transaction fails, the cursor does not advance and the next iteration retries the same batch — safe because of the idempotency guard.
- `batch_size` should be chosen so each batch commits in well under one second. Start with 500 and tune.
- The sleep at step (j) runs even if the batch returned zero rows (it will exit next iteration anyway), so no special-casing needed.

---

## Produce the artifact

Write a backfill script or pseudocode spec for a concrete Interpret-shaped scenario: backfilling `normalized_email = lower(trim(email))` into the GEG `participants` table.

The artifact must include:

1. **Cursor initialization** — reads from `backfill_state`; initializes to 0 if the job does not yet exist.
2. **Batch SELECT** — keyed by `id > cursor`, filtered by `WHERE normalized_email IS NULL`, `ORDER BY id LIMIT N`.
3. **Idempotency guard** — the `WHERE normalized_email IS NULL` clause appears in both the SELECT and the UPDATE (or the upsert).
4. **Cursor persistence** — after each successful batch commit, `backfill_state` is updated.
5. **Kill switch check** — reads `status` from `backfill_state` at the top of each loop iteration; exits if `'paused'` or `'done'`.
6. **Throttle** — an explicit sleep or delay between batches.
7. **Progress log** — at minimum: current cursor, rows processed this batch, cumulative rows processed.
8. **Completion marker** — when the SELECT returns zero rows, status is set to `'done'`.

You do not need to run this against a real database. The artifact is the specification itself — written clearly enough that a second engineer could implement it from scratch without asking you a single question.

---

## Pitfalls

**Using OFFSET instead of a cursor.** Performance degrades quadratically. A backfill that takes 10 minutes on small data can take 10 hours on production scale. Always key by an indexed column.

**No idempotency guard on the payments satellite.** If the backfill writes to any column that feeds into payout calculations, a non-idempotent write on retry = financial data corruption. The `WHERE new_col IS NULL` guard costs nothing; skipping it costs potentially everything.

**Storing the cursor only in memory.** A crash restarts from row one. With the idempotency guard this is safe but extremely wasteful. On a multi-million-row table this can mean hours of unnecessary re-work.

**No kill switch.** If an incident starts mid-backfill and you cannot pause the job without killing the process, you are adding database load during an incident. A `status` check at the top of each iteration is five lines of code and infinite peace of mind.

**Batch size too large.** A batch of 50,000 rows might still take thirty seconds to commit — long enough to block live traffic. Keep batches small. The overhead of more round-trips is negligible compared to the cost of a blocked webhook.

**No progress logging.** A backfill that runs silently for four hours and then fails looks identical to a backfill that has been dead for four hours. Log every batch. If the log goes quiet, you know immediately something is wrong.

**Throttle is too aggressive.** A zero-millisecond sleep is no throttle at all. Even a 50ms sleep between 500-row batches gives the database breathing room. If you see live query latency rising during a backfill test, increase the sleep before you tune the batch size.

**Running without confirming the idempotency guard works on the actual schema.** Test with a single batch on a non-production copy. Verify the guard catches a re-run. Then run on production. Never assume.

---

## Terms used

**Backfill** — the process of populating a new column (or new table) with values derived from existing data, row by row, after the column has been added.

**Cursor (backfill cursor)** — a value, typically the primary key of the last processed row, used to page through the table without OFFSET. Durable across restarts.

**Idempotent** — an operation that can be applied multiple times and always produces the same result. A backfill batch is idempotent if re-running it leaves the data in the same state as running it once.

**Resumable** — a backfill is resumable if it can be stopped at any batch boundary and restarted from where it stopped, rather than from the beginning.

**Throttle** — a deliberate delay (sleep) between batches to limit how fast the backfill consumes database resources, protecting live traffic from starvation.

**Kill switch** — a mechanism (typically a status flag in a state table) that allows an operator to pause or stop a running backfill without killing the process or leaving a partial batch uncommitted.

**Batch size** — the number of rows processed in a single transaction. Should be small enough that the transaction commits in a fraction of a second.

**`WHERE new_col IS NULL` guard** — the idempotency mechanism: only process rows where the backfill has not yet written a value. Re-running the batch finds zero eligible rows and does nothing.

**Upsert** — an `INSERT ... ON CONFLICT DO UPDATE` pattern. An alternative idempotency mechanism when the backfill writes to a separate table rather than updating in place.

**`backfill_state` table** — a small metadata table that holds the current cursor, row counts, status, and timestamps for each backfill job. The source of truth for resumability and the kill switch.

**Token bucket** — a more sophisticated throttling algorithm that caps throughput at a fixed rate (e.g., 2,000 rows/second) rather than using a fixed sleep. Overkill for most panel-scale backfills, useful when the target rate matters precisely.

---

## Going deeper

**Why the idempotency guard must appear in the write, not just the read.** If two backfill workers (e.g., two processes spun up accidentally) both SELECT the same batch before either commits, the `WHERE new_col IS NULL` in the SELECT will not protect you — both see the same null rows. The guard in the UPDATE `WHERE id = ? AND new_col IS NULL` means only the first writer succeeds; the second finds zero rows updated and moves on. This is the difference between "probably fine" and "provably safe."

**Backfills on the payments satellite require extra paranoia.** The incentives/payments integration is a ledger. Ledgers are append-only by design — you do not overwrite entries, you add correction entries. If your backfill is touching a column that feeds into payouts, consider whether the backfill should write to a new column that code reads separately, and whether a senior engineer and the operations lead should sign off on the script before it runs. The blast radius of a double-write in a ledger is not a data bug; it is a financial integrity event.

**Long backfills and vacuum/autovacuum interaction.** In Postgres, a long-running transaction (or many short ones in rapid succession) can delay autovacuum from reclaiming dead rows. This causes table bloat, which slows future queries. Throttled batches help here too — small commits give autovacuum room to run between them. If the table is very large and the backfill will take days, monitor bloat explicitly.

**Backfill observability in an AI-glue stack.** Interpret's integrations are largely AI-generated. Glue code often lacks structured logging. If you are writing a backfill script that will run alongside these integrations, make your progress logs structured (JSON lines) and send them to whatever log aggregator the team uses. A backfill job that emits `{"job":"backfill_normalized_email","cursor":450000,"batch":500,"total":450000,"elapsed_s":180}` every 500 rows is trivially alertable. A backfill job that emits `Processing...` is not.

**When to backfill during off-hours vs. continuously.** Off-hours backfills are tempting because the database is quieter. They are also risky because there is no one watching. A continuously-running throttled backfill during business hours, with a kill switch and progress logs visible to the team, is safer: if something goes wrong, you notice immediately and pause in seconds. Off-hours backfills fail quietly and you discover the problem at 9 a.m. when the table is half-populated and the code deploy that reads the new column went out at midnight.
