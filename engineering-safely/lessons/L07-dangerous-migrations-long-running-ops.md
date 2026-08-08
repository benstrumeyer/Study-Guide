# L07 — Dangerous Migrations and Long-Running Operations

> **"Just a quick migration"**: those four words are the opening line of a surprising number of postmortems.

**Tier:** Advanced  ·  **Lesson handle:** A realistic schema change written as an explicit expand/contract sequence (expand, backfill, switch, contract), with a one-line code/schema compatibility confirmation per step, a batched-backfill plan (batch size, commit cadence, pause, resumability), and the kill-switch condition that stops the backfill mid-run.

---

## Intuition

Picture renovating a house while a family still lives in it full-time.

The family needs a working bathroom every hour of every day. You cannot walk in on Monday morning, demolish the only bathroom, and then tell everyone construction will be done by Friday. That is not a renovation — that is an outage. Instead, a sensible contractor builds the new bathroom in the spare room first: it's plumbed, tiled, and the shower is running. Then the family migrates over, one person at a time, while the old bathroom is still there as a fallback. Once everyone has confirmed the new one works — the hot water heats, the drain drains, the towel bar is level — *then* the old bathroom comes out.

At no moment is the house without a working bathroom. At no moment is there a state from which you cannot reverse without consequence.

A database schema migration is the same operation. The schema is the plumbing. The running application is the family. The moment you demolish the old column before the new one is fully operational and every code path has switched over, you have pulled out the only working bathroom. Users hit errors. Alerts fire. Engineers wake up. The postmortem writes itself.

The naive engineer sees a migration as a single event: run the script, it changes the schema, done. The advanced engineer sees it as a *process* with distinct phases, each one safe to pause or reverse, each one compatible with the code that is currently deployed. The bathroom is never absent. The world never loses the ability to function.

---

## What's actually happening

### Why the "quick migration" is dangerous

When you issue a schema change against a large live table — rewriting a column type, renaming a column, adding a constraint, building a new index — the database has to do real work proportional to the size of the table. On a table with a few thousand rows, that work finishes before you finish your coffee. On a table with tens or hundreds of millions of rows, the same statement runs for minutes or hours. While it runs, the database holds a lock.

**Table locks block the world.** A lock held during a schema change typically prevents both reads and writes against that table — the exact tables your application is hitting on every request. Every web request that touches the table queues behind the migration. If the migration takes long enough, connection pools exhaust, timeouts cascade upward, and the application stops responding entirely. You have caused an outage by running what felt like routine maintenance.

Even without an outright lock, long-running transactions cause problems of their own. They hold open rows in the transaction log, preventing the database from reclaiming space. Replicas fall behind because they can't advance past the open transaction. If a timeout fires before the transaction commits, you get a partial rollback — and on very large operations, the rollback can take as long as the forward operation.

There is one more trap that catches teams regularly: the migration that runs *inside a deploy*. Some frameworks run schema migrations automatically as part of starting the new application version. If the migration is long, it holds an open transaction across the entire startup window. The old code is gone but the new code hasn't fully started. The schema is partially changed. No version of the application is serving traffic correctly. This is the simultaneous code-and-schema change in its most dangerous form.

### Expand/contract: the safe structure

The answer is to decompose the migration into a sequence of small steps, each of which leaves the system in a valid, deployable state. This pattern goes by several names — expand/contract, parallel change, the strangler fig for schemas — but the structure is the same:

**Phase 1 — Expand.** Add the new shape alongside the old without removing anything. If you are renaming a column, add the new column as nullable. If you are extracting a table, create the new table. If you are changing a type, add a column with the new type. Nothing reads the new shape yet; nothing writes to it yet. The schema now has both the old thing and the new thing, and the code only knows about the old thing. This is trivially safe to deploy and trivially safe to roll back — just drop what you added.

**Phase 2 — Backfill.** Populate the new shape from the old shape. This is the phase that does the real work, and it is also the phase where most teams get into trouble. See the batching section below. When the backfill is complete, the new column/table has all the data that the old one has, current as of the backfill job's last run. You may need to keep both in sync during this phase by writing to both in application code.

**Phase 3 — Switch.** Move the application over to the new shape. This usually has two sub-steps: first move *readers* (SELECT paths), confirm correctness, then move *writers* (INSERT/UPDATE paths). By the time writers switch over, readers have already validated the new shape in production under real traffic. After this phase, all traffic reads and writes the new shape. The old shape still exists but is no longer used.

**Phase 4 — Contract.** Remove the old shape. Drop the old column, old table, old index. This is only safe after you have confirmed — through monitoring, query analysis, or code search — that nothing still touches the old shape. Contraction is usually fast because you are removing, not transforming.

The crucial property: at every step, the code that is currently deployed and the schema that is currently in the database are *mutually compatible*. Step 1 code runs fine against Step 2 schema. Step 2 code runs fine against Step 1 schema. You can deploy the new code, realize something is wrong, roll back the deploy, and the database is still in a shape the old code understands. The house always has a bathroom.

```mermaid
stateDiagram-v2
    [*] --> Expand
    Expand --> Backfill: new shape added,<br/>old code still compatible
    Backfill --> SwitchReaders: new shape fully populated
    SwitchReaders --> SwitchWriters: reads verified correct
    SwitchWriters --> Contract: old shape confirmed unused
    Contract --> [*]
```

*Each arrow is a deploy the old code would still survive — the only step with no way back is the last one.*

### Backward-compatibility as the throughline

The entire expand/contract structure rests on a single discipline: **at no point do you require the code and the schema to change in the same instant.**

This means:
- Adding a column? Make it nullable or give it a default, so old code that doesn't write it still works.
- Changing a column name? Keep the old name while the new one exists; remove the old name only after every code path has switched.
- Changing a foreign key structure? The new table must be readable and writable independently before old tables are removed.
- Adding a NOT NULL constraint? Only apply it after the backfill has confirmed there are no nulls and the code is already writing the value on every new row.

Teams that skip this discipline run into the hardest class of migration failure: the one where rolling back the code doesn't fix anything, because the schema is now in a shape the old code cannot use. At that point you have no safe intermediate state and the only path is forward — through a potentially broken system, under pressure, with users watching.

### Batching big data

The backfill phase is where the actual data volume lives, and it must be done in batches.

A single SQL statement that updates or inserts every row in a fifty-million-row table is a single enormous transaction. It holds locks for its entire duration. It bloats the write-ahead log. If it fails at row forty-nine million, you roll back from zero and have nothing to show for the work. If it succeeds, it produces a replication event so large that replicas may fall behind significantly, causing read traffic to hit stale data.

The alternative: update a few thousand rows at a time, commit after each batch, pause briefly between batches. The commit after each batch releases the lock, lets the database breathe, and gives replicas a chance to catch up. The pause — even a fraction of a second — prevents the backfill from monopolizing I/O and competing with live traffic. Each committed batch is durable: if the job fails at row three million, it restarts from row three million, not from zero.

Choosing a batch size is qualitative and depends on your database's typical row size, the table's index structure, and how much you can afford to slow other writers. Starting conservatively and increasing if performance headroom allows is safer than starting large and scaling back under pressure.

**Write-both during backfill.** If the backfill takes long enough that new rows are constantly arriving, you need the application to write to both the old and new shapes while the backfill runs. Otherwise the backfill finishes but any row created after the backfill started is missing from the new shape. The dual-write period lasts until the switch phase completes and the old write path is removed.

The checkpoint that makes this resumable is just a row a batch loop reads and updates on every commit:

```sql
CREATE TABLE migration_checkpoints (
  job_name   TEXT PRIMARY KEY,
  last_id    BIGINT NOT NULL DEFAULT 0,
  kill_flag  BOOLEAN NOT NULL DEFAULT false
);
```

```python
while True:
    checkpoint = get_checkpoint("email_normalize")
    if checkpoint.kill_flag:
        break
    batch = db.query(
        "SELECT id, email FROM users WHERE id > %s ORDER BY id LIMIT 5000",
        [checkpoint.last_id],
    )
    if not batch:
        break
    for row in batch:
        db.execute(
            "UPDATE users SET email_normalized = %s WHERE id = %s",
            [normalize(row.email), row.id],
        )
    db.commit()
    update_checkpoint("email_normalize", last_id=batch[-1].id)
    time.sleep(0.05)
```

### Non-blocking modes

Most mature databases offer ways to build indexes and add constraints in a mode that does not hold the full table lock for the entire operation. Instead, the operation runs in multiple passes: it acquires a brief lock to set up, then does most of its work concurrently with live reads and writes, and acquires another brief lock at the end to finalize.

This is not magic — there are trade-offs. The concurrent mode usually takes longer wall-clock time because it has to handle changes that arrived while it was running. It may fail if conditions aren't right and need to be retried. But the blast radius is far smaller: instead of a full table lock for ten minutes, you have two brief pauses of a second or two with live traffic passing through in between.

Use non-blocking modes as the default for index creation and constraint addition on large live tables. Reserve the blocking mode for cases where you need the strongest guarantees and can afford to take the table offline — which, in a 24/7 system, is rarely.

### Long-running operation hygiene

Any operation whose runtime scales with the size of your data is a long-running operation, regardless of how simple the SQL looks. These operations need four things beyond what a normal query needs:

**Resumability.** If the operation is interrupted at the halfway point — by a network blip, a deploy, a crash, a DBA killing the query — it must be able to restart from where it left off, not from zero. This typically means tracking a cursor (a maximum ID processed so far) in a small checkpoint table or a persistent config key, updating it after each committed batch.

**Progress reporting.** Someone should be able to look at the running job and know approximately how far along it is and how long it has left. "Processed 3,200,000 of 47,000,000 rows" is useful. "Job running, status unknown" is anxiety. Progress reporting also helps you catch jobs that have stalled — still running, but making no forward progress — which is different from a job that is simply slow.

**A kill switch.** The job needs a condition it checks before each batch that, when set, causes it to stop cleanly: commit the current batch, update the checkpoint, and exit. This allows a human to halt the job mid-run without killing the database process, without leaving an open transaction, and without losing the work already done. The kill switch might be a flag in a config table, an environment variable, a file on disk, or any mechanism the job polls. What matters is that stopping is a clean, intentional operation, not a crash.

**Pairing with a change window.** If the backfill is large enough to visibly affect database performance — elevated latency, elevated replication lag, elevated CPU — schedule it during off-peak hours or a designated change window. Rung 9 covers change windows in depth; the key point here is that a large backfill running at 2 PM on a Tuesday is a different risk than the same backfill running at 3 AM on a Sunday, and that difference is often worth waiting for.

---

## The workflow (copy this)

Use this sequence for any non-trivial schema change against a live database.

1. **Define the before and after states.** Write down what the schema looks like today and what you want it to look like at the end. Identify every code path (application code, background jobs, scripts, reporting queries) that touches the affected tables.

2. **Design the expand/contract sequence.** Decompose the change into the four phases. For each phase, write a one-line statement of what the schema contains and what the code expects. Confirm that every phase is mutually compatible — that the code for phase N can run against the schema for phase N-1 and phase N+1.

3. **Plan the backfill.** Determine whether the backfill is trivial (small table, runs in seconds) or long-running (large table, runs in minutes or hours). For long-running backfills: choose a conservative batch size, decide on a commit cadence and a pause duration, design a checkpoint mechanism for resumability, decide where progress will be reported, and define the kill-switch condition.

4. **Check for non-blocking options.** For any index creation or constraint addition in the expand or contract phases, confirm whether your database offers a concurrent/online mode and plan to use it.

5. **Execute phase 1 (Expand).** Deploy the schema addition. Verify the schema is in the new state. Verify the running application is unaffected. No code change yet.

6. **Execute phase 2 (Backfill).** Run the backfill job (batched, with pauses, with checkpoint). Monitor progress. Confirm completion: every row that should have the new value does. If you are dual-writing in application code, confirm that new rows are already being written to both shapes.

7. **Execute phase 3a (Switch readers).** Deploy code that reads from the new shape. Monitor error rates and correctness. Keep writes going to both shapes (or to the old shape with an application-level sync) until you confirm reads are clean.

8. **Execute phase 3b (Switch writers).** Deploy code that writes only to the new shape. Monitor. At this point the old shape is frozen — it is no longer receiving new data, and nothing reads it.

9. **Confirm nothing still touches the old shape.** Query logs, search code, check reporting tools and background jobs. This step is easy to skip and expensive to skip wrong.

10. **Execute phase 4 (Contract).** Drop the old column, table, or index. Verify.

---

## Produce the artifact

For every schema change you run through this process, produce a document that follows this template. Keep it in your change plan, PR description, or runbook.

```
## Schema Change: <brief name>

### Before / After
- Before: <one-sentence description of schema today>
- After: <one-sentence description of desired end state>

### Affected code paths
- [ ] <path 1 — e.g., UserRepository.findByEmail()>
- [ ] <path 2 — e.g., nightly sync job>
- [ ] <path 3 — e.g., admin reporting query>

---

### Expand/Contract Sequence

**Step 1 — Expand**
Schema action: <e.g., "Add column users.email_normalized (nullable text)">
Code at deploy: <e.g., "Still reads/writes users.email only — ignores new column">
Compatibility check: Old code + new schema → compatible? YES / NO
Rollback: <e.g., "DROP COLUMN users.email_normalized">

**Step 2 — Backfill**
Backfill action: <e.g., "Populate email_normalized = lower(trim(email)) for all rows">
Batch size: <e.g., "5,000 rows per batch">
Commit cadence: <e.g., "Commit after each batch">
Pause between batches: <e.g., "50ms">
Checkpoint mechanism: <e.g., "Track max(id) processed in migration_checkpoints table">
Progress reporting: <e.g., "Log processed/total count every 10 batches">
Kill-switch condition: <e.g., "Stop if migration_checkpoints.kill_flag = true OR p99 write latency > 200ms">
Dual-write required? YES / NO — <if yes, describe what code writes to both shapes>

**Step 3a — Switch readers**
Code change: <e.g., "UserRepository.findByEmail() reads from email_normalized">
Compatibility check: New code + new schema (both columns present) → compatible? YES / NO
Rollback: <e.g., "Revert code deploy — schema still has both columns">

**Step 3b — Switch writers**
Code change: <e.g., "All INSERT/UPDATE paths write email_normalized, stop writing email">
Compatibility check: New code + new schema → compatible? YES / NO
Rollback: <e.g., "Revert code deploy — schema still has both columns">
Confirmation before proceeding to Contract:
- [ ] Logs show zero reads from old column for 24+ hours
- [ ] Code search finds no references to old column name

**Step 4 — Contract**
Schema action: <e.g., "DROP COLUMN users.email">
Compatibility check: New code + contracted schema → compatible? YES / NO
Rollback: None available after DROP — confirm above checklist before executing.

---

### Kill-Switch Details
Condition to trigger: <e.g., "p99 write latency exceeds 200ms sustained for 5 minutes">
How to set it: <e.g., "UPDATE migration_checkpoints SET kill_flag = true WHERE job = 'email_normalize'">
Effect: <e.g., "Backfill commits current batch, records checkpoint, exits cleanly">
```

---

## Pitfalls

**Pitfall 1: Rewriting a large table in a single statement**
The tell: You write `ALTER TABLE users MODIFY COLUMN email VARCHAR(512)` (or equivalent) against a table with tens of millions of rows and move on, expecting it to take a few seconds.
Fix: Any statement that rewrites every row is a long-running operation by definition. Decompose it into expand/contract: add the new column, backfill in batches, switch readers and writers, drop the old. Never assume an ALTER is cheap on a large table.

**Pitfall 2: Requiring simultaneous code and schema change**
The tell: Your migration removes a column, and your deploy requires the new code at the same instant — if you roll back the code, the schema is broken; if the schema reverts, the code is broken.
Fix: Design every migration step so the current deployed code is compatible with both the pre-step and post-step schema. If you cannot state that compatibility out loud, the step is too large — split it.

**Pitfall 3: One giant backfill transaction**
The tell: Your backfill script opens a single transaction, runs `UPDATE users SET email_normalized = lower(trim(email))`, and commits at the end.
Fix: Batch the backfill. Commit after each batch. Pause between batches. The goal is that each commit is small and fast, lock time per batch is minimal, and failure at any point loses only the current uncommitted batch.

**Pitfall 4: Adding a NOT NULL constraint or default that scans and locks the whole table**
The tell: You add `ALTER TABLE users ALTER COLUMN status SET NOT NULL` after a backfill and assume it's cheap because "the data is already there."
Fix: On large tables, adding a NOT NULL constraint can still require a full table scan to verify. In databases that support it, validate the constraint in a mode that checks data without holding the full lock, or use a check constraint marked as not valid and then validate it separately in a non-blocking pass.

**Pitfall 5: No resumability — failure restarts from zero**
The tell: Your backfill job processes rows in a loop. It fails at row 8 million out of 50 million. You restart it. It starts from row 1.
Fix: After every committed batch, record the highest ID (or equivalent cursor) processed into a persistent checkpoint. On startup, read the checkpoint and begin from where you left off. The restart cost is one batch, not the entire job.

**Pitfall 6: Dropping the old column before confirming nothing still reads it**
The tell: You are confident the application code no longer references the old column, so you run the contract step. A week later a data analyst reports that their reporting query — which connects directly to the database — has been broken since the drop.
Fix: Before contracting, search more broadly than your application code: background jobs, cron scripts, BI tools, analytics pipelines, admin interfaces. Query your slow-query log or query analysis tooling for recent references to the column name. Give it enough time at the "writers switched, old column frozen" stage to catch slow-running jobs.

**Pitfall 7: Running the heavy backfill at peak traffic**
The tell: The backfill job is tested and correct, so you kick it off Monday morning when the business opens. By 10 AM the database is at 90% CPU and write latency has doubled.
Fix: Large backfills compete with live traffic for I/O, CPU, and replication bandwidth. Run them during off-peak hours. Use your kill-switch condition to abort automatically if latency degrades past a threshold even during off-peak runs.

---

## Terms used

- **Backfill:** A data operation that populates a new column, table, or field from existing data — typically run as a separate step after the schema change that created the target, and before the code switch that starts relying on it.

- **Backward-compatible change:** A schema change (or code change) that can coexist with the previous version of the other side — the new schema works with old code, or the new code works with old schema — so that deployments and migrations can be sequenced independently rather than atomically.

- **Batch (batched operation):** A unit of work that processes a limited number of rows, commits the result, and then repeats — as opposed to processing all rows in a single transaction. Batching limits lock duration, reduces replication lag, and makes operations resumable.

- **Blast radius:** The scope of harm that a mistake can cause — how many users, tables, services, or data records are affected if the operation goes wrong.

- **Concurrent / online index creation:** A mode offered by some databases for building indexes and adding constraints that allows normal reads and writes to continue during most of the operation, rather than holding a full table lock for its entire duration.

- **Contract (expand/contract):** The final phase of a parallel change migration: removing the old shape (column, table, index) after all code has switched to the new shape and nothing still depends on the old one.

- **Expand (expand/contract):** The first phase of a parallel change migration: adding the new shape alongside the old without removing anything, so the schema is backward-compatible with the currently deployed code.

- **Expand/contract (parallel change):** A migration pattern that decomposes a breaking schema change into four safe phases — Expand, Backfill, Switch, Contract — so that code and schema are mutually compatible at every intermediate step and the operation can be paused or rolled back at any phase boundary.

- **Kill switch:** A condition or flag the running job checks before each batch that, when set, causes the job to stop cleanly — committing the current batch, recording a checkpoint, and exiting without leaving open transactions or losing progress.

- **Lock (table/row lock):** A mechanism the database uses to prevent conflicting concurrent operations. A table-level lock blocks all reads and/or writes against the entire table for its duration. Long-running migrations that acquire table locks can cause full application outages.

- **Long-running operation:** Any operation whose wall-clock duration scales with data volume rather than a fixed cost — large backfills, full-table rewrites, index builds, bulk imports. Requires batching, resumability, progress reporting, and a kill switch.

- **Non-blocking mode:** A way of running a schema operation (index build, constraint add) that acquires only brief locks and allows concurrent reads and writes during most of its execution, as opposed to the default locking mode.

- **One-way door:** An action that is difficult or impossible to reverse once taken. Dropping a column without a backup is a one-way door. Expand/contract ensures that no individual migration phase is a one-way door until the contract step, which is taken only after all prior steps are confirmed safe.

- **Parallel change:** Synonym for expand/contract. The pattern of running old and new shapes in parallel — both existing, both potentially active — during a migration, so neither the code nor the data is ever caught without a valid counterpart.

- **Progress reporting:** Emitting information about how far a long-running operation has advanced — rows processed, percentage complete, estimated time remaining — so operators can monitor it and detect stalls.

- **Resumability:** The property of a long-running operation that allows it to restart from its last checkpoint rather than from the beginning when interrupted. Achieved by persisting a cursor (e.g., maximum row ID processed) after each committed batch.

- **Rollback:** Reverting a change — whether a code deploy, a schema migration, or a data operation — to the previous known-good state. Expand/contract preserves rollback as an option at every phase boundary until the contract step.

- **Transaction (BEGIN/ROLLBACK):** A database unit of work with all-or-nothing semantics. Long open transactions hold locks, prevent log truncation, and cause replication lag; batched operations commit frequently to avoid this.

- **Write operation:** Any operation that changes state — INSERT, UPDATE, DELETE, ALTER, DROP. Write operations carry risk that read operations do not; schema migrations are write operations against the structure itself.

---

## Going deeper

**Read:**
- Study the expand/contract (parallel change) pattern in the context of zero-downtime deployments — it appears in literature on continuous delivery and database refactoring. The core insight is that database changes must be treated as a separate deployment dimension from code changes, with their own deployment sequence.
- Read your database's documentation on concurrent index creation and constraint validation modes. The exact syntax varies; the qualitative principle — that a non-locking path exists and has its own trade-offs — is universal across major relational databases.
- Review how your database handles replication lag during large transactions. Understanding *why* large transactions cause lag will sharpen your intuition for appropriate batch sizes and pause durations.

**Practice:**
- Take a real schema change from your codebase — even a simple one you've already done — and rewrite it as an explicit four-phase expand/contract sequence. For each phase, state the schema contents and confirm code compatibility.
- Write a minimal batched-backfill script (in whatever language your team uses) that includes a checkpoint table, a kill-switch check, and basic progress logging. Run it against a copy of a large table. Time each batch. Observe replication lag behavior.
- Set up an intentional failure: start your resumable backfill, kill it mid-run, restart it, and confirm it picks up from the checkpoint. The resume path is only trustworthy once you've exercised it.

**Bridge to Rung 8:**
Rung 7 is about making *migrations* safe — decomposing them into reversible phases and batching the data work. But migrations don't run themselves: they are run by *scripts*. And scripts introduce their own class of danger. A migration script that is not idempotent will corrupt data if re-run. A migration script without guards can be triggered accidentally against the wrong environment. A script that force-pushes or destroys resources on its first error can do irreversible harm before anyone notices. Rung 8 is about building the scripts themselves to be safe: idempotent by construction, hard to misfire, and designed for the whole class of operations — schema changes, infrastructure teardown, history rewrites — that share the property of being powerful enough to ruin your day if run at the wrong moment or against the wrong target.
