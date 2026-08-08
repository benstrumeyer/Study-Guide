# L09 — Zero-Downtime Migration of a Live Model

> **A migration is not a cutover, it's a sequence of small reversible moves you could run at 3am without waking anyone up.**

**Tier:** Expert  ·  **Lesson handle:** A full expand-contract runbook for a real schema change — every step in order (expand, dual-write, batched backfill, shadow-read verification, flagged cutover, contract) with the explicit rollback written beside each step, and any destructive-lock DDL called out with the avoidance strategy.

---

## Intuition

Picture a bridge over a river that carries ten thousand cars a day. You need to replace the deck — the concrete is cracking, the geometry is wrong, the lanes are too narrow. You cannot close the bridge. Traffic never stops.

The naive plan is to jackhammer the deck at midnight, pour new concrete, and open it again at 6 AM. Everyone has seen how that ends: the pour takes longer than expected, the cure takes longer still, one lane never reopens, and the morning commute becomes a monument to optimism.

The engineering answer is entirely different. You build the new deck beside the old one, cantilevered out from the same piers. You open the new lanes to a trickle of traffic first — monitoring, comparing, catching cracks. Only once the new deck has proven itself under real load do you reroute all traffic onto it. The old deck, now carrying nothing, gets demolished at your leisure. At no point is the river uncrossable. At no point is the city held hostage to a single pour.

Expand-contract migration is that engineering answer, applied to a live database. The old schema is the crumbling deck. The new schema is the one you are building beside it. The traffic is your production writes. You never block them, never reroute them all at once, and you demolish the old shape only after the new shape has been carrying every car without complaint.

What makes this feel hard is that it forces you to think about time differently. A migration is not a moment — it is a duration, measured in deployments and monitored in dashboards. Every step must be designed to be in production simultaneously with the previous step. The system must be correct with the old code, with a mix of old and new code, and with only new code. That constraint is the lens through which every design decision in this lesson flows.

---

## What's actually happening

### The expand-contract pattern in one sentence

Expand-contract (also called parallel-change) means: first add the new shape to the schema without removing anything, then run both shapes in parallel long enough to prove the new one, then remove the old shape. The old path stays authoritative until the new path is verified. Abort at any point before the final contract step and you are back to baseline with no data loss.

### Why "additive until the last step" is the entire game

Every database migration that has ever eaten a production system violated one rule: it was destructive before it was proven. A column rename that drops the old column. An index creation that takes a table lock. A NOT NULL constraint added to a column that application code has not yet learned to populate. Each of these is a one-way door opened before anyone checked what was on the other side.

Expand-contract closes every door from the inside. Expanding the schema — adding a column, adding a table, adding an index — is almost always online and safe. The new column is NULL or defaulted, so existing rows are unaffected and existing queries that do not name it are unaffected. Existing write paths ignore it. The new shape exists and is harmless until you tell the application to use it. Contraction — dropping the old column — is the only destructive step, and it happens last, after you have proven beyond doubt that nothing reads or writes the old shape.

### The six moves

**Move 1: Expand.** Add the new shape. This means adding a new column, a new table, or a new index — whatever the migration requires. You do not rename anything. You do not remove anything. You do not add constraints that would reject currently-valid data (a NOT NULL without a default is a trap here, because existing rows have NULL and any deploy that touches those rows will fail the constraint). If a NOT NULL is eventually required, add the column as nullable now, backfill it, then add the constraint only after every row has a value.

Rollback for Expand: drop what you added. Because nothing reads or writes the new shape yet, this has zero application impact.

**Move 2: Dual-write.** Update the application to write to both the old shape and the new shape on every write path. The old shape remains authoritative — reads still come from it. The new shape is being populated going forward. This deploy is the first one where the new column or table starts receiving data. The dual-write must be exhaustive: every code path that mutates the entity must write both. A single missed path is a silent gap in the new shape that will cause a mismatch in the shadow read step.

Rollback for Dual-write: deploy the prior version of the application, which writes only to the old shape. The new shape may have stale or partial data, but nothing reads from it yet, so nothing breaks.

**Move 3: Backfill.** The dual-write covers all writes from this point forward. But every row written before the dual-write deploy is missing from the new shape. The backfill populates those rows. The backfill must run in small, throttled batches — never a single UPDATE across the whole table. A full-table UPDATE takes a long-running exclusive lock or at minimum floods the WAL and saturates replication. Batching by primary key range (or by a cursor), with a sleep between batches, keeps lock duration minimal and gives the database headroom to serve production queries between iterations. Target batch sizes that complete in well under a second. Monitor replication lag and CPU during the backfill; if either spikes, widen the sleep interval.

Rollback for Backfill: stop the backfill job. The new shape has partial data, but the old shape remains authoritative and nothing reads from the new shape yet.

**Move 4: Shadow read.** Now that every row exists in both shapes (old rows from the backfill, new rows from dual-write), you read from the new shape and compare the result to the authoritative result from the old shape. Shadow reads run in production on real traffic, but they run silently — the old path's result is what the caller receives. The new path's result is compared and any mismatch is logged. Shadow reads answer the question: is the new shape semantically equivalent to the old shape under real production load? This is where you catch the backfill bug that missed a timezone conversion, the dual-write path that forgot to handle a soft-deleted record, or the calculation that rounds differently in the new column type.

Shadow reads should run as a configurable percentage of traffic. Start at 1% and ramp to 100% as mismatch rate drops to zero and holds there for a meaningful window.

Rollback for Shadow read: remove or disable the shadow-read code path. Nothing has changed for callers.

**Move 5: Flagged cutover.** Once the mismatch rate has been zero for long enough that you trust the new shape, you flip a feature flag to make the new shape authoritative — reads now come from it. This is a runtime switch, not a deploy. If anything goes wrong — a latency spike, a logic error that shadow reads missed, a monitoring alert — the rollback is flipping the flag back. No deploy, no migration, no data loss. The old shape is still being written to by the dual-write and still contains correct data.

Rollback for Flagged cutover: flip the flag back. Reads return to the old shape instantly.

**Move 6: Contract.** Once the new shape has been authoritative for long enough — a full traffic cycle, a week of peak load, whatever your risk tolerance requires — you remove the old shape. This means stopping the dual-write to the old column or table, then dropping the old column or table. Dropping a column is typically fast but does produce a schema change. Dropping an index is usually online. Dropping a table is fast. All of this happens after you have confirmed — by searching the codebase, by examining query logs, by checking that no application code references the old column name — that nothing reads or writes the old shape.

Rollback for Contract: there is none, or rather the rollback becomes a new expand step. This is why contraction should never be rushed.

```mermaid
flowchart TD
    A[Expand<br/>add new shape] --> B[Dual-write<br/>write both shapes]
    B --> C[Backfill<br/>batched, throttled]
    C --> D[Shadow read<br/>compare, log mismatches]
    D --> E{"Mismatch rate<br/>zero and holding?"}
    E -- no --> D
    E -- yes --> F[Flagged cutover<br/>reads move to new shape]
    F --> G{"Stable under<br/>real traffic?"}
    G -- no, flip flag back --> F
    G -- yes, hold a full cycle --> H[Contract<br/>drop old shape]
```
*Every arrow forward is additive; every step through Flagged cutover has a cheap way back to baseline — only Contract does not.*

### Why the old path stays authoritative until the new path is proven

The asymmetry is intentional. The old path has weeks or months of production validation behind it. The new path has your unit tests and your backfill script. The moment you make the new path authoritative, any latent bug becomes a production incident. Keeping the old path authoritative until shadow reads pass means a bug in the new path costs you a log entry, not a customer-facing error.

### Engine-specific lock behavior

This is where many teams underestimate the work. Not all DDL is created equal. Adding a nullable column in PostgreSQL 11 and later is a metadata-only operation — it does not rewrite the table and does not take a long-duration lock. Adding a NOT NULL column without a default still rewrites the table in older versions. Creating an index with CONCURRENTLY avoids a full table lock but takes longer and requires a transaction-free environment for the final phase. In MySQL, an ALTER TABLE that changes a column type may be an in-place online operation or may copy the entire table depending on the engine version and the specific change — the documentation is the only reliable source for a given version.

The critical discipline is: before running any DDL on a table with production traffic, look up explicitly whether that operation takes a destructive lock in your specific engine version. If it does, you have options. You can create a shadow table with the new shape, copy data in batches, swap with a rename, and drop the old — a technique popularized by tools like gh-ost and pt-online-schema-change. You can split the change into sub-changes that are each individually safe. You can schedule the risky DDL during the lowest-traffic window of the week while keeping the application able to serve requests if the operation takes longer than expected.

The rule is: never run DDL that takes a destructive lock during peak traffic, and never run it at all without knowing in advance exactly what lock it takes and for how long.

### The runbook mindset

A runbook is not documentation you write after a migration succeeds. It is the plan you write before you start, and its most important column is the one labeled "rollback." For every step in the migration sequence, you write the rollback action beside it, you verify that the rollback action is actually executable, and you estimate how long it would take. If a step has no fast rollback, you do not take that step until you are certain.

The runbook is also the artifact that makes 3 AM safe. The on-call engineer executing step 4 of 6 at 3 AM should not be reasoning about semantics. They should be reading instructions and executing them. Every ambiguity in the runbook is a decision being deferred to the worst possible moment.

---

## The workflow (copy this)

1. **Name the change precisely.** Write one sentence: what column, table, or constraint is changing, and what it is changing to. "Rename `users.phone` (varchar) to `users.phone_e164` (varchar) with values normalized to E.164 format."

2. **Identify every write path.** Search the codebase for every location that writes to the affected entity. List them. This list is the scope of your dual-write work.

3. **Identify every read path.** Search for every location that reads the affected column or table. This list is the scope of your cutover work and your shadow-read coverage.

4. **Draft the six steps with rollbacks.** Fill in the runbook template (see artifact below) for your specific change.

5. **Flag every step that involves DDL.** For each DDL operation, look up whether it takes a destructive lock in your engine version. Mark it. Write the avoidance strategy (CONCURRENTLY, shadow-table copy, schedule for low traffic, etc.).

6. **Deploy Expand.** Run the DDL. Verify the new column or table exists. Verify no application errors. Keep for at least one full traffic cycle before proceeding.

7. **Deploy Dual-write.** Ship the application change. Verify writes appear in both shapes in production. Spot-check a sample of new rows. Keep for at least one full traffic cycle.

8. **Run Backfill.** Execute the batched backfill job. Monitor replication lag and database CPU throughout. Verify completion: row count in new shape should match expected count.

9. **Deploy Shadow read.** Enable shadow reads at 1%. Watch the mismatch log. Ramp to 10%, 50%, 100% as mismatches resolve. When mismatch rate holds at zero across a full traffic cycle, proceed.

10. **Flip the cutover flag.** Watch error rates, latency, and any business-logic monitors for five to fifteen minutes. If anything unusual appears, flip the flag back immediately.

11. **Hold and observe.** Keep the dual-write and the old shape intact for a full traffic cycle (minimum one week recommended for any high-traffic table). This is your free rollback window.

12. **Deploy Contract.** Remove the dual-write. Deploy. Confirm no references to the old shape in query logs. Run the DDL to drop the old column or table.

---

## Produce the artifact

```
EXPAND-CONTRACT RUNBOOK
=======================
Change: [one sentence describing the migration]
Table:  [table name]
Estimated traffic (reads/writes per second): [number]
Lowest-traffic window: [day + time]

WRITE PATHS AFFECTED:
  - [file:line or service:method]
  - [file:line or service:method]

READ PATHS AFFECTED:
  - [file:line or service:method]
  - [file:line or service:method]

------------------------------------------------------------
STEP 1 — EXPAND
------------------------------------------------------------
DDL to run:
  [exact SQL statement]

Lock type (check your engine docs): [metadata-only / row-exclusive / table-rewrite]
If destructive lock: [avoidance strategy — CONCURRENTLY / shadow-table copy / schedule off-peak]

What to verify after:
  - New column/table exists
  - No application errors in logs
  - Existing queries unaffected

ROLLBACK: DROP COLUMN / DROP TABLE [name]; no application change needed.

------------------------------------------------------------
STEP 2 — DUAL-WRITE
------------------------------------------------------------
Deploy: [branch or version that writes to both shapes]

What to verify after:
  - New rows have a value in the new shape
  - Spot-check: SELECT old_col, new_col FROM table ORDER BY id DESC LIMIT 20;
  - Error rate unchanged

ROLLBACK: Deploy prior version. New shape may have partial data; nothing reads it yet.

------------------------------------------------------------
STEP 3 — BACKFILL
------------------------------------------------------------
Batch query (run in a loop until no rows remain):
  UPDATE table
  SET new_col = [transform(old_col)]
  WHERE id BETWEEN :cursor AND :cursor + :batch_size
    AND new_col IS NULL;

Batch size: [target < 500ms per batch]
Sleep between batches: [start at 50ms, widen if replication lag spikes]
Monitor: replication lag, database CPU, rows remaining

What to verify after:
  - SELECT COUNT(*) FROM table WHERE new_col IS NULL; → 0
  - Sample spot-check for semantic correctness

ROLLBACK: Stop the backfill job. Old shape remains authoritative; no impact.

------------------------------------------------------------
STEP 4 — SHADOW READ
------------------------------------------------------------
Deploy: [branch or version with shadow-read instrumentation]

Shadow read ramp:
  - 1%: watch for mismatches in logs
  - 10%: [date/time]
  - 50%: [date/time]
  - 100%: [date/time — only after zero mismatches at 50%]

Mismatch log location: [log stream / dashboard link]
Pass criteria: zero mismatches across one full traffic cycle at 100%

ROLLBACK: Remove or disable shadow-read code path. No data impact.

------------------------------------------------------------
STEP 5 — FLAGGED CUTOVER
------------------------------------------------------------
Feature flag: [flag name and system]
Action: set flag to TRUE (new shape authoritative)

Watch for 15 minutes:
  - Error rate: [dashboard link]
  - p99 latency: [dashboard link]
  - Business logic monitors: [list]

ROLLBACK: set flag to FALSE. Reads return to old shape instantly.

------------------------------------------------------------
STEP 6 — CONTRACT
------------------------------------------------------------
Pre-conditions (all must be true):
  [ ] New shape has been authoritative for >= [N] days
  [ ] No references to old_col in query logs for >= [M] hours
  [ ] Codebase search confirms no reads of old_col

Deploy: [branch or version that removes dual-write]

DDL to run (schedule at low-traffic window if lock is destructive):
  ALTER TABLE table DROP COLUMN old_col;

Lock type: [check engine docs]

ROLLBACK: A rollback here requires a new Expand step. This is why we do not rush.
=======================
```

---

## Pitfalls

**Pitfall 1: Big-bang cutover with no parallel path — "The Fast Flip."**
The tell: the migration plan has exactly one step, labeled "rename the column in a transaction." The old shape disappears the instant the new shape appears. Any bug in the new shape, any application server still running the old code, any job that ran during the deploy window — all of them encounter a schema that no longer matches their expectations. The incident begins immediately and the rollback requires another risky DDL operation under pressure.
Fix: expand first, always. The new shape must exist and be populated before the old shape is touched. There is no scenario where skipping the parallel period is worth it on a high-traffic table.

**Pitfall 2: Unthrottled backfill — "The Well Poisoner."**
The tell: the backfill is a single UPDATE statement run directly from a migration script. It completes in eight minutes, during which replication lag climbs to ninety seconds, query latency doubles, and the on-call pager fires for three unrelated-looking alerts. The backfill "worked" but it saturated the write path for the duration.
Fix: batch by primary key range with an explicit sleep between batches. Monitor replication lag in real time. Have a kill switch (a flag or a process you can SIGTERM) that stops the job immediately if metrics worsen. Size batches so each one completes in well under a second.

**Pitfall 3: Skipping shadow reads — "Trusting the Test Suite."**
The tell: the dual-write and backfill completed cleanly in staging. The shadow-read step is skipped because "the unit tests cover this." Cutover flips, and within minutes errors surface for a class of rows that the staging data never included — a legacy format, a NULL in an unexpected position, a timezone edge case that only exists in old production records.
Fix: shadow reads exist precisely because staging never fully represents production data. Run them. Even a 1% sample across a full traffic cycle covers millions of rows. Mismatch rate dropping to zero and holding is the only signal that the new path is semantically equivalent under real conditions.

**Pitfall 4: Contracting before all readers are migrated — "The Early Demolition."**
The tell: the new shape has been authoritative for three days, the team is eager to clean up, and the old column is dropped. A background job that runs weekly — a billing reconciliation, a data export — was not in the read-path inventory. It runs the next morning and throws column-not-found errors on a table it has accessed for two years.
Fix: the read-path inventory must be exhaustive. Beyond the codebase search, watch query logs for the old column name for a full representative cycle — which means at least a week for anything that might run weekly. Only after zero hits in query logs across that window is it safe to contract.

**Pitfall 5: Destructive DDL on a hot table at peak — "The Lock That Ate Production."**
The tell: it is Tuesday at 2 PM. Someone runs ALTER TABLE orders ADD COLUMN legacy_flag boolean NOT NULL DEFAULT false. On this engine version, this operation rewrites the table. The table has forty million rows. The rewrite takes eleven minutes. Every query that touches the orders table queues behind the lock. The queue depth grows faster than it drains. The site times out.
Fix: before any DDL on a large table, look up exactly what lock it takes and whether an online/concurrent variant exists for your engine and version. If it takes a table rewrite, schedule it at the lowest-traffic window of the week. If even that is unacceptable, use a shadow-table copy tool that performs the migration as a series of batched inserts with no long-duration lock.

**Pitfall 6: No rollback step in the runbook — "The One-Way Door."**
The tell: the runbook lists six steps. None of them has a rollback action. The runbook is really just a to-do list. When something goes wrong in step four, the team spends twenty minutes arguing about what can be safely undone and in what order, while production traffic takes the hit.
Fix: rollback is not optional documentation. Write it before you start. Verify it is actually executable. The question "what do I do if this step fails?" must have a crisp, tested answer. If a step has no fast rollback, that is a design flaw in the migration plan, not a documentation gap.

**Pitfall 7: Forgetting a write path — "The Invisible Updater."**
The tell: the dual-write covers the main API. Shadow reads look perfect at 100%. Cutover completes without incident. Two weeks later, a data quality report shows a class of rows where the new column is stale. Investigation reveals a background worker — a webhook processor, a third-party sync job, an admin script — that writes directly to the table and was not in the original write-path inventory.
Fix: the write-path inventory requires active discovery, not just a code search. Check: API handlers, background jobs, migration scripts, admin tools, ETL pipelines, database triggers (which may write to related tables), and any external systems with direct database access. Run the dual-write in shadow mode first (log what would be written to the new shape) and compare to the actual write volume on the old shape. A discrepancy in write counts reveals missed paths before cutover.

---

## Terms used

- **Zero-downtime migration** — changing a live schema without taking the system offline, by sequencing additive changes so the old and new shapes coexist at every intermediate step.

- **Expand-contract** — a migration pattern that adds the new shape first (expand), runs both shapes in parallel, then removes the old shape last (contract); also called parallel-change. The old shape is never removed before the new shape is proven.

- **Parallel-change** — another name for the expand-contract pattern, emphasizing that old and new paths run simultaneously for a period.

- **Dual-write** — writing to both the old shape and the new shape on every write path during a migration, so both remain current from the moment of dual-write deploy forward. Every write path must be covered; a missed path creates a silent gap.

- **Backfill** — populating the new shape with rows that existed before the dual-write deploy. Must run in small, throttled batches to avoid saturating the database or holding long-duration locks.

- **Shadow read** — reading from the new path in production and comparing the result to the authoritative result from the old path, logging mismatches without affecting the caller. The primary verification mechanism before cutover.

- **Cutover** — the moment the new shape becomes authoritative for reads, controlled by a feature flag. The flag makes cutover instant and rollback instant.

- **Feature flag** — a runtime switch that controls whether the new or old path is authoritative, enabling cutover without a deploy and rollback without a migration.

- **Contract** — the final step of expand-contract: removing the old shape from the schema after all readers and writers have been migrated and the new shape has been authoritative long enough to be trusted.

- **Destructive lock** — a schema-change lock that blocks reads or writes on a table for the duration of the DDL operation. Must be identified before running on a live table and avoided or sequenced around.

- **Runbook** — a step-by-step operational plan with the rollback action written beside each step, designed to be executed under pressure without requiring real-time reasoning.

- **Additive change** — a schema change that adds to the schema without removing or modifying existing structures; the only kind safe to run before the new shape is proven.

- **Replication lag** — the delay between a write on the primary and its appearance on replicas; an unthrottled backfill can drive this high, making replicas stale and triggering alerts.

- **Online DDL** — a DDL operation that avoids long-duration exclusive locks by performing the table change incrementally while allowing concurrent reads and writes (e.g., CREATE INDEX CONCURRENTLY in PostgreSQL).

- **Table rewrite** — a DDL operation that creates a new copy of the table with the desired schema and swaps it in; takes a long-duration lock and is proportional to table size.

---

## Going deeper

**Read:**
- The PostgreSQL documentation section on ALTER TABLE, specifically which operations are online versus table-rewriting in your current major version. The behavior changed materially across major releases and the documentation is the only reliable source.
- The documentation for gh-ost (GitHub's online schema change tool for MySQL) explains the shadow-table copy technique in production-grade detail, even if you are not using MySQL — the pattern applies broadly.
- "Evolutionary Database Design" by Martin Fowler and Pramod Sadalage is the original articulation of the parallel-change pattern and remains the clearest account of why database migrations must be treated as a collaboration between schema and application code.

**Practice:**
- Take any previous schema change you have run and reconstruct it as an expand-contract runbook. For each step, write the rollback. Note which steps had no fast rollback — those are the places a real incident would have been painful.
- Implement a shadow-read framework in a test application: read from both paths, compare, and log mismatches. Run it against seeded data with a deliberate semantic difference (a rounding error, a missing case) and verify the mismatch log catches it.
- Deliberately run an unthrottled UPDATE on a large test table and observe replication lag. Then run the same update in 500-row batches with a sleep and compare the lag profile. This makes the abstract concrete.

**Bridge to Rung 10:**
Everything in this lesson assumed the schema lives in a single database and the migration is a single-service concern. Rung 10 removes that assumption. When the schema contract spans services — when Service A publishes events that Service B consumes, and both have their own data stores — the coordination problem becomes harder in every dimension. The expand-contract principle still applies, but now the "dual-write" period is measured in how long it takes every downstream consumer to migrate, and the "contract" step cannot happen until you know every consumer has caught up. Sagas, the transactional outbox, and event versioning are the tools that make cross-service schema evolution safe. The runbook mindset — every step reversible, every step additive — carries forward unchanged.
