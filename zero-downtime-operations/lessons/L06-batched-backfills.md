# Batched Backfills: Moving Existing Data Without Feeling It
> Backfilling is the migrate step of expand-migrate-contract: a long-running, resumable job that copies existing rows into the new shape in small, throttled bites while production keeps serving traffic.

**Tier:** 6/10 - Batched Backfills | **Lesson handle:** `batched-backfills`

## Intuition

You've already done the expand step from the last lesson: the new column exists, nullable, sitting empty next to the old one. Now every *new* row gets written correctly by dual-write code you haven't shipped yet — but every row that existed *before* your migration ran is still sitting there with the new column empty. Nobody wrote a value into it because nobody knew it existed yet.

That gap — rows that predate the schema change — is what a backfill closes. And the entire craft of backfilling is this: you have to touch every one of those rows, on a table that a live application is simultaneously reading from and writing to, without the two activities colliding.

Think of it like re-carpeting a hallway that people are still walking through. You don't rip up the whole floor at once — nobody could get past. You lay a few planks, let foot traffic resume, lay a few more. If someone trips on plank forty, you don't start over from plank one — you pick up at forty-one. And if two different work crews accidentally start recarpeting at the same time, laying a plank twice shouldn't buckle the floor. That's batching, checkpointing, and idempotency, in one image. Throttling is the additional discipline of not laying planks so fast that you knock over the people walking past — respecting the production database's capacity for concurrent work.

## What's actually happening

A backfill is a data migration that runs against a live table, so it inherits four constraints that a one-shot offline script never has to think about:

**It must be batched.** `UPDATE users SET new_col = f(old_col)` with no `WHERE` clause touches every row in one transaction. On a table with a few thousand rows that's fine. On a table with tens of millions, that single transaction holds locks and generates write-ahead-log/redo volume for as long as it runs — and depending on your engine and isolation level, it can block ordinary reads and writes on the rows it touches for the whole duration. The fix is mechanical: chunk the work into ranges (an ID range, a keyset window, a time window) and run each chunk as its own short transaction, with production traffic getting a turn between chunks.

**It must be throttled.** Batching alone isn't enough if you fire batch after batch back-to-back with no pause — you've just replaced one giant lock with a continuous stream of medium locks and kept the replication lag or CPU pinned regardless. Throttling means inserting deliberate pauses (fixed sleep, or better, adaptive: check replica lag or a load metric before firing the next batch) so the backfill yields the database to production work between chunks.

**It must be checkpointed.** A backfill over a large table might run for hours. It *will* get interrupted — deploy, crash, someone fat-fingers a kill command, a network blip to the job runner. If the job has no memory of where it left off, an interruption means either restarting from row zero (wasteful and slow) or, worse, someone assumes it finished and it silently didn't. A checkpoint is just durable bookkeeping of "last successfully completed batch was ID range [40000, 41000)" — stored somewhere that survives the job's own death: a row in a control table, a value in Redis, a cursor file. On restart, the job reads the checkpoint and resumes from there instead of the beginning.

**It must be idempotent.** Checkpointing tells you where to resume, but it doesn't protect you from partial batches — what if the batch that updated rows [40000, 41000) succeeded in the database but crashed before the checkpoint write recorded that fact? On restart you'll re-run that batch. If re-running `UPDATE new_col = old_col + 1` twice gives you `old_col + 2`, you've corrupted data. Idempotent operations — `SET new_col = f(old_col)` rather than `SET new_col = new_col + delta`, or an upsert keyed on primary key rather than a blind insert — make re-running a batch a no-op if it already ran. This is what makes "at least once" batch execution safe instead of "exactly once or bust."

These four properties compose into a single loop, and that loop is the actual artifact of this lesson.

```mermaid
flowchart TD
    A[Read last checkpoint] --> B{More rows to process?}
    B -- no --> Z[Backfill complete]
    B -- yes --> C[Select next batch by key range]
    C --> D[Apply idempotent update to batch]
    D --> E{Batch succeeded?}
    E -- no --> F[Log error, stop or retry batch]
    E -- yes --> G[Write checkpoint = end of this batch]
    G --> H[Check load / lag metric]
    H --> I{Under threshold?}
    I -- no --> J[Sleep / back off]
    J --> H
    I -- yes --> B
```
**Every batch is select, mutate, checkpoint, throttle-check — in that order, so a crash anywhere leaves the checkpoint behind the true state, never ahead of it.**

Notice the ordering in that diagram: the checkpoint is written *after* the batch succeeds, never before and never combined with it in a way that could commit one without the other. If you checkpoint before the update, and the update fails, you've told future-you the batch is done when it isn't — silent data loss. If the checkpoint write and the data update aren't atomically related, you want the checkpoint to be the thing that might get lost on crash, not the thing that might get double-recorded — because losing a checkpoint just means redoing a safe (idempotent) batch, while a false checkpoint means permanently skipped rows.

> **Common misconception:** "I'll run the backfill once, off-hours, during a maintenance window, and skip all this batching complexity." Two problems. First, this whole guide's premise is that you don't get a maintenance window — that's the discipline we're building toward eliminating. Second, even in a maintenance window, a single unbatched `UPDATE` over a huge table can still exceed your lock timeout, blow out your transaction log, or simply run so long that the maintenance window expires with the migration half-applied and no clean way to know which half.

The other thing that's "actually happening" here that's easy to miss: the backfill is racing against your dual-write code, not standing in for it. Once dual-write ships (next lesson), every *new* write already lands in both the old and new shape. The backfill's job is narrower than "populate the new column" — it's specifically "populate the new column *for rows written before dual-write went live*." That means the backfill query should filter on something like `new_col IS NULL` or a `migrated_at IS NULL` marker, not blindly sweep the whole table — rows already touched by dual-write don't need reprocessing, and reprocessing them wastes capacity and risks clobbering a value dual-write already wrote with a stale derivation from the old column. Ordering dual-write-before-backfill (or at minimum, having the backfill skip anything dual-write already claimed) is what keeps the two processes from fighting over the same rows.

## The workflow (copy this)

1. **Confirm the expand step already shipped.** The new column/table must exist in production before any backfill code runs against it. If it doesn't, stop — go back to the Schema Expand lesson.
2. **Write the backfill as an idempotent, checkpointed batch job**, not an ad hoc script:
   - Select the next batch by a stable key (usually primary key range or a `WHERE new_col IS NULL ORDER BY id LIMIT N` pattern).
   - Compute and write the new value with a pure function of existing data — same input always produces the same output.
   - Use an upsert or conditional `SET` so re-applying a batch is a no-op.
3. **Persist the checkpoint outside the job's memory** — a control-table row, not a local variable — written only after the batch's data mutation is confirmed committed.
4. **Throttle between batches.** Start with a fixed sleep (e.g., pause N milliseconds every batch) for simplicity; upgrade to adaptive throttling (check replication lag or DB CPU before firing the next batch) if the table is large or hot.
5. **Size batches conservatively and measure.** Start small (hundreds to low thousands of rows per batch depending on row size and index cost), watch lock wait times and replica lag during a canary run, then tune up or down.
6. **Make the job resumable by construction**: killing the process mid-run and restarting it should produce the same end state as letting it run uninterrupted. Test this directly — kill it on purpose in staging.
7. **Emit progress signal** (rows processed / rows remaining, or percent complete) so a human can tell "still running" from "stuck" from "done."
8. **Define and check a completion condition** — zero rows matching the backfill's `WHERE` clause — before you're allowed to write the contract migration that drops the old column. The contract step must never run on a schedule; it runs on a *verified-empty backfill queue*.

## Produce the artifact

Take one real (or realistic) table from something you work on, and write out — as a short design note, not necessarily runnable code — the batched, checkpointed backfill plan for one column. Cover:

- The batch selection query (what's the `WHERE` clause and ordering key).
- The idempotent update expression.
- Where the checkpoint lives and what it stores.
- The throttle mechanism and a rough starting batch size / pause interval.
- The completion check that gates the eventual contract step.

Here's a worked example to calibrate against — backfilling a new `email_normalized` column (lowercased, trimmed) derived from an existing `email` column on a `users` table with tens of millions of rows:

```sql
-- Control table for checkpointing (created once, outside the loop)
CREATE TABLE backfill_checkpoints (
  job_name    text PRIMARY KEY,
  last_id     bigint NOT NULL,
  updated_at  timestamptz NOT NULL DEFAULT now()
);
INSERT INTO backfill_checkpoints (job_name, last_id)
VALUES ('users_email_normalized', 0)
ON CONFLICT DO NOTHING;
```

```text
loop:
  last_id = SELECT last_id FROM backfill_checkpoints WHERE job_name = 'users_email_normalized'

  batch = SELECT id, email FROM users
          WHERE id > last_id AND email_normalized IS NULL
          ORDER BY id
          LIMIT 1000

  if batch is empty:
      mark job complete, exit loop

  begin transaction:
      for row in batch:
          UPDATE users SET email_normalized = lower(trim(row.email))
          WHERE id = row.id AND email_normalized IS NULL
      UPDATE backfill_checkpoints SET last_id = max(batch.id), updated_at = now()
          WHERE job_name = 'users_email_normalized'
  commit

  check replica_lag_seconds < 5
  if not, sleep and recheck before continuing
  else sleep base_pause_ms (e.g. 200ms)
```

Why this holds up against the four constraints: batched (1000-row `LIMIT`), throttled (lag check plus fixed pause), checkpointed (`last_id` persisted in its own committed statement inside the same transaction as the data write, so they succeed or fail together), and idempotent (the `WHERE email_normalized IS NULL` guard on the update means re-running the same batch after a crash touches zero already-migrated rows). The completion check is simply: does `SELECT count(*) FROM users WHERE email_normalized IS NULL` return 0.

## Pitfalls

- **Unbounded `UPDATE ... WHERE` with no batch limit.** Even a well-intentioned `WHERE new_col IS NULL` clause with no `LIMIT` still tries to lock and rewrite every matching row in one go on many engines. Always cap batch size explicitly.
- **Checkpointing before confirming the write committed.** If the checkpoint advances independent of (or ahead of) the actual data mutation, a crash between the two leaves rows silently unmigrated with the job believing it's further along than it is. Keep checkpoint-advance and data-write in the same transactional unit, or checkpoint strictly after a confirmed commit.
- **Non-idempotent update expressions.** Anything of the form `new_col = new_col + x` or `counter = counter + 1` breaks the moment a batch gets retried. Prefer `SET new_col = f(source_columns)` — a pure recomputation — over incrementing/accumulating logic.
- **No throttle, or a throttle that ignores actual load.** A fixed small sleep might still be too aggressive on a table under heavy concurrent write load at peak traffic. Watch a real signal (replication lag, lock wait time, error rate) and back off adaptively, especially for the first production run of a new backfill job.
- **Backfilling before dual-write ships, with no plan to reconcile.** If the backfill finishes and then dual-write goes live afterward, that's fine — but if it's the other way and they overlap, make sure the backfill's `WHERE` clause skips rows dual-write has already claimed, or you'll waste cycles and risk racing your own dual-write logic on the same row.
- **Treating "job exited" as "job succeeded."** A crashed job and a completed job both stop running. Only a completion check against actual data state (row count matching the target predicate is zero) should authorize moving to the next phase — never "the process isn't running anymore."
- **Running the backfill against a replica used for read traffic without accounting for replication lag.** Heavy batch writes on the primary can widen replica lag, and if other parts of the system read from that replica assuming near-real-time freshness, they'll observe a stale view during the backfill window. This is itself a form of the coexistence problem from lesson 1 — worth watching for even inside a single migration phase.
- **No idea how big "big" is.** Not measuring row count or average row size before choosing a batch size means guessing blind. A quick `SELECT count(*)` and a look at average row width up front turns batch sizing from guesswork into an estimate you can defend.

## Terms used

- **Backfill** — the job that populates a newly added column/table with derived or copied values for rows that existed before the migration.
- **Batching** — splitting one large data operation into many smaller ones, each scoped to a bounded key range or row count.
- **Throttling** — deliberately limiting the rate of work (via sleeps or adaptive backoff on a load signal) so a background job doesn't starve production traffic of database capacity.
- **Checkpointing** — durably recording progress (e.g., the last successfully processed key) outside the job's own process memory, so a restart can resume instead of restarting from scratch.
- **Idempotency** — the property that applying an operation more than once produces the same result as applying it once; essential for safely retrying a batch after a crash.
- **Replication lag** — the delay between a write landing on a primary database and that write becoming visible on a read replica; a common throttle signal for backfill jobs.
- **Keyset pagination** — paging through a large table using `WHERE id > last_id ORDER BY id LIMIT N` instead of `OFFSET`, which stays fast and stable as the table grows and avoids re-scanning skipped rows.

## Going deeper

- Look up how your specific database engine's `UPDATE` statement interacts with locking at scale (row-level vs. page-level vs. table-level locking behavior differs meaningfully between engines and even between versions) — this directly informs safe batch sizing on your actual stack.
- Read your job scheduler or workflow engine's documentation on "at-least-once" vs. "exactly-once" execution semantics — most production schedulers guarantee only at-least-once, which is precisely why idempotency isn't optional.
- If you operate at a scale where backfills are common, it's worth building (or adopting) a small reusable "backfill runner" abstraction — batch iterator, checkpoint store, throttle policy, and progress reporting as shared infrastructure — rather than re-deriving this loop by hand in every migration.

## Check yourself

1. Why does the checkpoint get written *after* the batch's data mutation commits, rather than before or atomically bundled as "doesn't matter which order"?
2. A backfill job updates `total_spent = total_spent + order_amount` for historical orders. What's wrong with this, specifically in the context of a job that might retry a batch?
3. Your backfill has been running for an hour and the process is no longer showing up in your job list. What's the one check that tells you whether it actually finished versus just died?
4. Why should the backfill's batch-selection query filter out rows already touched by dual-write, rather than reprocessing every row in the table?
5. Name two different signals you could throttle on, and explain why a fixed sleep interval alone might not be sufficient during a traffic spike.

<details>
<summary>Answers</summary>

1. If the checkpoint advanced *before* the mutation commits, a crash in between leaves the checkpoint claiming rows are migrated when they aren't — silent, permanent data loss on restart (the job skips those rows forever). Writing the checkpoint after (or atomically with, in the same transaction as) the data write means the worst case on crash is redoing a batch, which idempotency makes safe.
2. It's not idempotent. If the batch commits the data update but the job crashes before recording the checkpoint, restart will reprocess the same orders and add `order_amount` a second time, corrupting `total_spent`. It should instead be a pure recomputation, e.g. `total_spent = (SELECT sum(amount) FROM orders WHERE user_id = ...)`, or gated so a second application is a no-op.
3. Query the actual completion condition directly against the data — e.g., `SELECT count(*) FROM table WHERE new_col IS NULL` (or whatever the backfill's target predicate is). A nonzero count means it died partway; zero means it's genuinely done. The absence of a running process tells you nothing on its own.
4. Because dual-write is already correctly populating the new column for any row it touches going forward; reprocessing those rows wastes capacity and, worse, risks the backfill overwriting a dual-write-authored value with a stale derivation computed from the old column at a different point in time — a race the filter avoids entirely.
5. Replication lag and lock wait time (or DB CPU/error rate) are both viable signals. A fixed sleep assumes constant baseline load; during a traffic spike the same batch size and pause that were safe at 2am can meaningfully compete with production queries at peak, so an adaptive throttle that checks real load before firing the next batch degrades gracefully where a fixed sleep just plows ahead.

</details>

## TL;DR

- A backfill is the "migrate" beat of expand-migrate-contract: populating the new shape for rows that predate the migration, while production keeps running.
- Four non-negotiable properties: **batched** (bounded chunks, never a single sweeping statement), **throttled** (yield capacity back to production between batches, ideally on an adaptive signal), **checkpointed** (durable progress marker outside the job's memory, written after the mutation commits), **idempotent** (re-running any batch is safe — no accumulation logic).
- Checkpoint-write ordering matters: after the data mutation commits, never before — a lost checkpoint just means a safe retry; a false checkpoint means silently skipped rows.
- Filter the backfill's batch query to skip rows already populated (by dual-write or a prior partial run) — it's not "reprocess everything," it's "close the gap."
- "The process stopped running" is not a completion signal. Only a direct check against the data (target predicate matches zero rows) authorizes moving on to cutover/contract.
- Test resumability for real: kill the job mid-run in staging and confirm restart produces the same end state as an uninterrupted run.
- Size batches from measurement (row count, row width, observed lock/lag behavior on a canary run), not guesswork.
