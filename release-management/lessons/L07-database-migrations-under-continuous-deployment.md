# L07 — Database Migrations Under Continuous Deployment

> **Schema is the hardest thing to roll back**: data persists after your code redeploys, and old and new code coexist on the fleet during every rolling or canary deploy — so a destructive migration can break one group of servers while the other is still healthy.

**Tier:** Advanced  ·  **Lesson handle:** A full expand/contract migration plan for a non-trivial schema change, written as an ordered list of deploys, with a note at each step explaining why both old and new code still work, where the backfill runs, which step is flag-gated, and when the contract step is finally safe.

---

## Intuition

Imagine a city needs to replace a major bridge. The bridge carries traffic twenty-four hours a day — closing it even overnight would strand thousands of commuters. The engineers can't simply tear it down and build a new one, because the moment the old bridge disappears there is nowhere to drive.

So they do something more patient. They build the new lanes alongside the old ones, on temporary pilings, while traffic continues flowing over the old deck. When the new lanes are structurally sound they redirect a small percentage of vehicles onto them — first trucks during off-peak hours, then all trucks, then passenger cars during off-peak, then everyone. Only after months of normal load on the new deck, with zero incidents, do they close the old lanes and begin demolition.

That is exactly what you do with a database schema change under continuous deployment. The database is the bridge. The "traffic" is the production queries your running code issues every second. You cannot close the bridge — you cannot take the database offline during a deploy. And during any rolling deploy or canary release, the old version of your application code and the new version coexist on the same fleet, hitting the same tables, at the same time.

The pattern that handles this is called **expand/contract**, sometimes called **parallel change**. Instead of making a single destructive transformation, you spread the migration across at least three separate deploys:

1. **Expand**: add the new shape alongside the old. The database now has both.
2. **Transition**: teach the code to write both shapes and read from the new shape (behind a flag so you can cut over gradually and reverse instantly).
3. **Contract**: once every server on the fleet is running the new code and the old shape is confirmed empty or unused, remove the old shape.

Old code never sees anything disappear. New code never depends on something that doesn't yet exist. The database is the bridge, and you never close it.

---

## What's actually happening

### Why rolling deploys make migrations dangerous

In rung 4 we saw that a rolling deploy creates a **coexistence window**: for several minutes (or longer on a large fleet) some servers run the old build and others run the new build. Both versions receive live traffic. Both query the same database.

If your migration drops a column at the same moment the new code deploys, the old servers — still serving requests — will execute `SELECT` and `INSERT` statements that reference the now-gone column and crash. If your migration adds a `NOT NULL` column with no default, the old servers' `INSERT` statements won't include that column and will fail constraint checks.

In rung 6 we saw that database mutations are among the most irreversible actions in a deploy. You can redeploy old code in seconds. You cannot un-run a `DROP COLUMN` that deleted gigabytes of data. The code rollback is fast; the data rollback might be impossible.

This is the core constraint: **every intermediate state of the database must be compatible with both the old code version and the new code version simultaneously**. The expand/contract pattern is the engineering discipline that guarantees this.

### The three phases in detail

#### Phase 1: Expand (additive change)

The expand step adds new structure to the database without removing or modifying any existing structure. It is purely additive. Examples:

- Adding a new nullable column to an existing table
- Adding a new table
- Adding a new index (ideally using a concurrent build to avoid blocking writes)
- Adding a new enum value in a system that supports it additively

Additive changes are safe for old code for a straightforward reason: old code doesn't know the new column or table exists. It issues queries that don't mention it. The database accepts those queries and simply leaves the new column at its default (usually `NULL`). The old code's reads return the rows they always returned; the new column is invisible to them.

After the expand deploy, your fleet might still be running only old code — that's fine. The schema is now in a state that both old and new code can work with.

#### Phase 2: Transition — dual-write and dual-read

Once the expanded schema is deployed and stable, you can deploy new application code that understands the new shape. But you don't cut over all at once. You enter a transition period with two characteristics:

**Dual-write**: The new code writes to both the old column and the new column on every mutation. An `UPDATE users SET email = ?, email_normalized = lower(?) WHERE id = ?` writes to both the original `email` column (keeping old code happy) and the new `email_normalized` column (populating the new shape). Old code only writes to `email`, which is fine — the new column will be missing or stale for rows that old servers touch, but the backfill will correct that.

**Dual-read or flag-gated read cutover**: The new code can read from either shape. Initially it reads from the old column to maintain safety. Behind a feature flag (the tie-in to rungs 2, 3, and 5), the read path flips to the new column. You can roll this flag out to internal users, then a small percentage, then everyone — with the ability to kill-switch it instantly if the new column has data quality problems. This is the flag-gated cutover.

This phase is also where the **backfill** runs.

#### The backfill

The expand step added a new column, but every existing row has `NULL` in it. Before you can read from the new column reliably, existing data must be populated. This is the backfill.

Backfilling safely means not doing it in a single `UPDATE` statement. A statement like `UPDATE users SET email_normalized = lower(email)` on a table with millions of rows will:

- Hold a lock on every modified row for the duration of the transaction (potentially seconds or minutes)
- Spike replication lag on any read replicas
- Compete with production queries for I/O and CPU
- Be impossible to resume if interrupted partway through

The safe approach is a **batched backfill**: process rows in small chunks (hundreds or low thousands), with a deliberate pause between batches to let the database breathe. The batching logic should be **idempotent** — if interrupted, it should be safe to restart from where it left off, typically by tracking progress against a monotonically increasing primary key and skipping rows that already have a non-null value.

A rough shape of safe batching logic (pseudocode, not tied to any specific ORM or engine):

```
last_id = 0
batch_size = 500
loop:
  rows = SELECT id, email FROM users
         WHERE id > last_id AND email_normalized IS NULL
         ORDER BY id
         LIMIT batch_size
  if rows is empty: break
  UPDATE users
    SET email_normalized = lower(email)
    WHERE id IN (ids from rows)
  last_id = max(id from rows)
  sleep(50ms)  -- throttle: yields I/O time to production queries
```

The sleep between batches is not optional on large tables. Without it, the backfill process can consume enough I/O that production queries time out. The right batch size and sleep duration depend on your table size, hardware, and the cost of the transformation — profile it in a staging environment with production-like data volumes before running it in production.

Run the backfill as a background job or a separate process, not inline with the application deploy. It may take hours on a large table. That's acceptable — the dual-write phase ensures that new rows arriving during the backfill are written to both columns.

#### Flag-gated read cutover

Once the backfill has completed (verify this before proceeding — query for rows where `email_normalized IS NULL`), flip the read-cutover flag. New code that was reading from `email` now reads from `email_normalized`. Monitor error rates and data-quality metrics. If something is wrong, flip the flag off instantly — this is your kill-switch for the read path, costing nothing in terms of deploys.

After the flag is fully rolled out and has baked at 100% traffic for a reasonable period (days for a high-stakes system, hours for a lower-risk one), you can move toward stopping the dual-write.

#### Stop writing the old column

Deploy code that writes only to the new column. Old code is no longer on the fleet — you've completed the transition period. The old column is now receiving no new writes.

Before contracting, do one more check: confirm that old code is truly gone from the fleet. In a canary system, wait until the canary expand is 100% before you start this step.

#### Phase 3: Contract

Once every server on the fleet writes only to the new column, the old column is frozen. After a safe bake period — long enough that you're confident no lingering old-code processes are still writing to it, and that no scheduled jobs or async workers reference it — drop the old column.

The contract step is a `DROP COLUMN` or `DROP TABLE`. Depending on your database engine and the table's size, this may be instantaneous (some engines just update catalog metadata) or it may cause a brief table rewrite. Check your specific engine's documentation for the behavior of `DROP COLUMN` on your table size.

The bake period before contracting is not optional. Async workers, reporting scripts, ETL jobs, and third-party integrations may all reference the old column and are not part of your application deploy. Audit every consumer before contracting.

```mermaid
stateDiagram-v2
    [*] --> OldShapeOnly
    OldShapeOnly --> Expanded: add new column (nullable)
    Expanded --> DualWrite: deploy new code, start backfill
    DualWrite --> ReadCutover: backfill complete, flag flipped
    ReadCutover --> OldWritesStopped: deploy code that writes only new shape
    OldWritesStopped --> Contracted: bake period elapses, old column dropped
    Contracted --> [*]

    ReadCutover --> DualWrite: flag flipped back (kill-switch)
```

*The schema is in exactly one of these shapes at a time; only the read-cutover step is instantly reversible.*

### Dangerous DDL: what to avoid in a single-shot migration

Certain DDL statements in common relational databases cause problems during continuous deployment. The exact behavior varies by database engine and version — always consult your engine's documentation — but these patterns are broadly risky:

**Adding a NOT NULL column with a default value, all in one statement.** On many older engine versions (and still on some), this causes the engine to rewrite every row in the table to add the default value, holding a full table lock for the duration. On a table with tens of millions of rows this can lock writes for minutes. The safe alternative: add the column as nullable, backfill the existing rows, then add the NOT NULL constraint in a separate step after the backfill is complete. Some modern engines can add a NOT NULL constraint without a rewrite if the column already has a default and all rows already have a non-null value — verify this for your version before relying on it.

**Renaming a column directly.** A rename is a destructive change from old code's perspective — old code will look for the old name and get a "column not found" error the moment the rename lands. The safe path is add-new-column, dual-write, backfill, flag-gated read cutover, stop-writing-old, drop-old. No rename DDL needed; you've effectively renamed it via the expand/contract sequence.

**Changing a column's type destructively.** Changing `VARCHAR(50)` to `VARCHAR(200)` is usually safe (widening). Changing `VARCHAR` to `INTEGER` is not — it's a destructive type coercion. Use expand/contract: add a new column of the target type, backfill with the transformation, cut over reads and writes, drop the old column.

**Building an index without a concurrent option.** A standard `CREATE INDEX` statement on a large table locks writes to that table for the duration of the index build. Most major relational engines have a concurrent index build option (the naming varies by engine) that builds the index in the background without holding a write lock. The tradeoff is a longer build time and some additional I/O overhead, but it keeps production writes unblocked. Always check your engine's concurrent index build documentation and verify whether concurrent builds are safe in your replication configuration.

**Long-running transactions touching large tables.** Any transaction that scans or modifies a large fraction of a table holds locks, blocks replication slots, and grows rollback segments. Keep transactions short. The backfill's batched approach is the right model: small transactions, explicit commits, intentional pauses.

### Worked example: a column rename

Let's walk through the complete sequence for a concrete case: renaming the `username` column in a `users` table to `display_name`. Here is the expand/contract sequence, written as ordered deploys.

**Deploy 0 (Expand):** Run the DDL migration: `ALTER TABLE users ADD COLUMN display_name VARCHAR(255)`. This is additive. Old code ignores `display_name`. No code changes in this deploy.

*Why both versions work:* Old code queries `username`, which still exists. New code (not yet deployed) will understand `display_name`, which now exists. Neither is broken.

**Deploy 1 (Dual-write + new code):** Deploy application code that, on every write to `users`, sets both `username = ?` and `display_name = ?`. On reads, it still reads from `username` (read cutover has not happened yet). Launch the batched backfill as a background job: populate `display_name` from `username` for all existing rows.

*Why both versions work:* Old code is still on part of the fleet (the coexistence window). It reads and writes only `username`, which is still there. New code writes both columns, so rows it touches are kept in sync.

**Between deploys:** Monitor backfill progress. Wait until `SELECT COUNT(*) FROM users WHERE display_name IS NULL` returns zero.

**Flag gate (read cutover):** Enable the `use-display-name-read` flag for internal users, then ramp to 1%, 10%, 100%. New code begins reading from `display_name`. Monitor for data anomalies. If anything looks wrong, flip the flag off — no deploy needed.

**Deploy 2 (Stop dual-write):** Deploy code that writes only to `display_name`. Old code is no longer on the fleet. `username` receives no new writes.

*Why both versions work:* At this point the fleet is fully on new code. "Old code" is no longer present. This step is safe once you've confirmed the canary has fully expanded.

**Bake period:** Wait a minimum of one full business day (longer if you have weekly batch jobs). Confirm no remaining consumers reference `username` in queries — search your codebase, ETL scripts, reporting queries, and third-party integrations.

**Deploy 3 (Contract):** Run the DDL: `ALTER TABLE users DROP COLUMN username`. Old column is gone. Migration complete.

*Why this is now safe:* No code on the fleet, in the backlog, or in scheduled jobs references `username`. The column is empty of meaningful writes. Dropping it is safe.

### Sequencing NOT NULL constraints

A common variation: adding a new required field (one that must never be null). The dangerous wrong way: `ALTER TABLE orders ADD COLUMN region VARCHAR(50) NOT NULL DEFAULT 'us-east'`. On many database engines and table sizes, this rewrites the table.

The safe sequence:

1. **Deploy 0:** `ADD COLUMN region VARCHAR(50) NULL` — nullable, no default, additive.
2. **Deploy 1 (Dual-write):** New code writes `region` on every insert/update. Backfill existing rows with their correct values (not just a blanket default — do the actual logic to derive `region` for historical rows).
3. **After backfill verified:** `ALTER TABLE orders ALTER COLUMN region SET NOT NULL` — adding the NOT NULL constraint after all rows have a value. On many engines this is a metadata-only operation if the engine can verify no nulls exist in a non-blocking catalog check. Verify your engine's behavior.
4. **Contract (if needed):** If there was a transitional column or extra logic, clean it up.

---

## The workflow (copy this)

Use this sequence every time you identify a schema change that needs to land under continuous deployment.

**Step 1: Classify the change.**
Ask: is this purely additive (new nullable column, new table, new index)? If yes, it may be safe to land in a single deploy — but still think through the coexistence window. If it modifies or removes existing structure, it requires expand/contract.

**Step 2: Identify every consumer.**
List every code path, ETL job, reporting query, scheduled job, and third-party integration that reads from or writes to the affected table or column. This list determines your bake period before contracting.

**Step 3: Design the expand/contract steps.**
Write them out as an ordered list of deploys, noting at each step: what DDL runs, what code changes ship, and why old code and new code both work at that intermediate state.

**Step 4: Identify dangerous DDL and replace it.**
For each DDL statement in your plan, ask: does this lock tables or rewrite rows? If yes, find the safe alternative (concurrent index build, nullable-then-constrain, etc.).

**Step 5: Place the flag gate.**
Identify the read cutover step. This is where a feature flag (scoped to a small percentage, then ramped) controls which column or table path the application reads from. This is your instant rollback lever for the read transition.

**Step 6: Design the backfill.**
Write the batched backfill logic. Confirm it is idempotent and resumable. Estimate the row count and choose a batch size and sleep duration appropriate for your production load. Plan to run it as a background job, not inline with a deploy.

**Step 7: Define the contract trigger.**
State explicitly: what conditions must be true before you drop the old column? Typical conditions: all servers on fleet are running new code, all consumers confirmed updated, backfill verified complete (zero nulls), flag at 100% for at least N days, and no alerts have fired on new shape.

**Step 8: Execute, monitor, document.**
Land each deploy, monitor key metrics between steps, and document the completion of each phase so the team knows the sequence's current state.

---

## Produce the artifact

Copy this template and fill it in for your migration:

```
EXPAND/CONTRACT MIGRATION PLAN
Change: [describe the schema change in one sentence]
Table(s): [list affected tables]
Estimated row count: [approximate]
Consumers: [list every code path / job / tool that reads or writes the affected shape]

---

DEPLOY 0 — EXPAND
DDL: [exact statement(s)]
Code changes: [none / describe]
Why old code works: [explain]
Why new code works: [explain]
Post-deploy check: [what you verify before proceeding]

---

BACKFILL (runs between Deploy 0 and Deploy 1)
Batching key: [column used to paginate, e.g. primary key id]
Batch size: [number of rows per batch]
Throttle: [sleep between batches]
Idempotency check: [how you skip already-backfilled rows]
Completion check: [query that returns zero when done]

---

DEPLOY 1 — DUAL-WRITE + NEW CODE
Code changes: [describe dual-write logic]
Flag gate: [flag name and initial state]
Why old code works: [explain]
Why new code works: [explain]
Post-deploy check: [verify dual-write is populating new column]

---

FLAG ROLLOUT — READ CUTOVER
Flag name: [name]
Rollout stages: internal → 1% → 10% → 100%
Bake time per stage: [hours / days]
Rollback trigger: [what metric or error rate causes you to flip flag off]
Completion check: [flag at 100%, no errors, data-quality assertions pass]

---

DEPLOY 2 — STOP WRITING OLD SHAPE
Code changes: [remove dual-write, write only new column]
Why safe: [old code fully gone from fleet]
Post-deploy check: [confirm old column receives no new writes; spot-check rows]

---

CONTRACT TRIGGER — CONDITIONS BEFORE DROPPING OLD SHAPE
[ ] All servers confirmed on new code (canary at 100%)
[ ] All consumers in consumer list updated and confirmed
[ ] Backfill verified complete (zero nulls / zero stale rows)
[ ] Read-cutover flag at 100% for [N] days with no rollbacks
[ ] No alerts fired on new shape
[ ] [Any engine-specific checks, e.g. replication lag is zero]

---

DEPLOY 3 — CONTRACT
DDL: [DROP COLUMN / DROP TABLE / etc.]
Notes on engine behavior: [locking / rewrite risk for this DDL on your engine + table size]
Post-deploy check: [confirm old column is gone, application healthy]

---

ROLLBACK NOTES
Expand step rollback: [dropping newly added column is safe at this point because old code never used it]
After dual-write started: [code rollback to pre-dual-write code; new column may have partial data but will be cleaned on re-run]
After read cutover: [flip flag off; no deploy needed]
After contract: [rollback is only possible via point-in-time restore or recreating the column from backups — this is your point of no return]
```

---

## Pitfalls

**Pitfall 1: The one-shot destructive migration coupled to a deploy.**
The tell: your migration script drops or renames a column in the same commit as the code that expects the new schema. The deploy's coexistence window means old servers fail the moment the migration runs.
Fix: always land the expand step as a separate, code-only deploy. The migration script and the new application code should never deploy in the same unit if the migration removes anything old code references.

**Pitfall 2: NOT NULL with a default on a large table locks production.**
The tell: your migration script contains `ADD COLUMN foo INTEGER NOT NULL DEFAULT 0` and runs on a table with many millions of rows. The deploy takes much longer than expected, and write latency spikes during the migration window.
Fix: split into add nullable column → backfill → add NOT NULL constraint separately. Check your database engine's documentation for whether it can validate the NOT NULL constraint without a table rewrite if all rows already have a non-null value.

**Pitfall 3: A rename that breaks the half of the fleet still on old code.**
The tell: you run `ALTER TABLE users RENAME COLUMN username TO display_name` and immediately the old servers start logging "column not found" errors.
Fix: never rename directly. Use the full expand/contract sequence: add new column, dual-write, backfill, flag-gated read cutover, stop old writes, drop old column.

**Pitfall 4: The backfill runs as one giant transaction.**
The tell: your migration script has a single `UPDATE ... WHERE ...` that touches every row. Replication lag spikes, write latency climbs, and if the script is interrupted you have to restart from scratch.
Fix: batched backfill with explicit commits, a throttle between batches, and an idempotent resume condition. Run it as a background job, not a synchronous migration.

**Pitfall 5: Contracting before all consumers have cut over.**
The tell: you drop the old column after confirming the application is migrated, but three days later the weekly reporting ETL crashes because it still references the old column name.
Fix: build your consumer list before you start the migration. Include every ETL, batch job, reporting query, analytics tool, and third-party integration that touches the affected table. Confirm each one is updated before declaring the contract conditions met.

**Pitfall 6: Old code still writes the old column during the transition, and you don't account for it in the backfill.**
The tell: you run the backfill and it completes, but after the read cutover you find a subset of rows with null or stale values in the new column. Investigation shows old servers were still running during the backfill and writing to the old column without updating the new one.
Fix: dual-write in new code handles new rows written by new servers. But old servers only write the old column. Your backfill needs to be re-run (or run continuously) until the transition period is over and old servers are gone. Alternatively, treat the completion of the backfill as a trigger to be run after Deploy 2 (once old code is off the fleet), not between Deploy 0 and Deploy 1.

**Pitfall 7: Building an index without a concurrent option.**
The tell: adding an index to a high-traffic table blocks writes for the duration of the index build, causing a latency spike visible in dashboards.
Fix: use your database engine's concurrent or online index build option. The syntax and availability vary by engine — consult the documentation for your specific engine and version. Verify that concurrent index builds are safe in your replication setup (some configurations have caveats).

---

## Terms used

- **Schema migration (DDL):** A change to the structure of a database — adding or removing columns, tables, indexes, or constraints — as opposed to a change to data (DML). DDL stands for Data Definition Language.

- **Expand/contract (parallel change):** A database migration pattern that spreads a schema change across multiple deploys. The expand step adds new structure without removing old structure. The contract step removes old structure only after all consumers have migrated to the new structure.

- **Additive change:** A schema modification that adds new structure (column, table, index) without modifying or removing existing structure. Safe for old code because old code ignores what it does not reference.

- **Coexistence window:** The period during a rolling or canary deploy when both old and new versions of application code are running simultaneously and hitting the same database. A migration must be valid for both versions throughout this window. (Introduced in rung 4.)

- **Dual-write:** A pattern in which application code, during the transition phase, writes data to both the old column/table and the new column/table on every mutation. Keeps both shapes populated and consistent during the migration period.

- **Dual-read:** A pattern in which application code can read from either the old or new shape, typically controlled by a feature flag. Allows incremental validation of the new shape before committing to it.

- **Read cutover:** The moment the application switches its read path from the old column or table to the new one. In expand/contract, this is flag-gated so it can be reversed instantly without a redeploy.

- **Backfill:** The process of populating existing rows with values for a newly added column, or transforming existing data to fit a new schema shape. Must run on all rows that existed before the expand step.

- **Batched backfill:** A backfill that processes rows in small, explicitly committed chunks rather than in a single large transaction. Avoids long-held locks, controls I/O load, and is resumable if interrupted.

- **Idempotency:** A property of an operation meaning that running it multiple times produces the same result as running it once. An idempotent backfill can be re-run safely without corrupting data.

- **Table lock:** A lock held by a DDL or DML operation that prevents other queries from reading from or writing to a table for the duration of the operation. Long table locks can cause cascading write failures in production.

- **Table rewrite:** A DDL operation that rewrites every row in a table, typically triggered by type changes or adding NOT NULL columns with defaults on certain database engines. Causes a full table lock for the duration.

- **NOT NULL constraint sequencing:** The safe pattern for adding a NOT NULL constraint: first add the column as nullable, backfill all existing rows, then add the NOT NULL constraint in a separate operation after verifying no nulls exist.

- **Concurrent index build:** An index creation mode available in many database engines that builds the index in the background without holding a write lock on the table for the full duration. Slower than a standard index build but non-blocking to production traffic.

- **Long-running transaction:** A transaction that remains open for an extended period, holding locks on all rows it has touched. In high-traffic systems, long transactions cause lock contention, replication lag, and cascading latency.

- **Flag-gated cutover:** The use of a feature flag to control the moment when application code switches from the old schema path to the new schema path. Provides instant reversibility without a redeploy. (Connects to rungs 2, 3, 5, and 6.)

- **Bake time:** A period of observation after a change is made during which no new changes are applied, allowing confidence to build that the change is stable before proceeding to the next phase. In expand/contract, the bake time before contracting confirms no consumers still reference the old shape.

- **Contract step:** The final phase of expand/contract in which old structure (the column, table, or index that is no longer used) is dropped from the database. Safe only after all consumers have confirmed migration to the new shape.

- **Irreversible action / side effect:** An action that cannot be undone by rolling back code — the effect persists in the data layer. Dropping a column is irreversible once committed, because the data is gone. (Introduced in rung 6.)

- **Deploy:** The act of getting new code onto servers. Distinct from release, which is the act of exposing new behavior to users. (Introduced in rung 1.)

- **Rolling deploy:** A deploy strategy that replaces instances one by one, creating a coexistence window during which both old and new code are serving traffic. (Covered in rung 4.)

- **Canary deploy:** A deploy strategy that routes a small fraction of traffic to the new version, enabling comparison before full rollout. Creates a similar coexistence window. (Covered in rung 4.)

- **Kill-switch:** A feature flag that, when flipped off, immediately reverts behavior without a redeploy. In this lesson, the read-cutover flag acts as a kill-switch for the new schema read path. (Covered in rung 6.)

---

## Going deeper

**Read:**
- The classic Martin Fowler article on parallel change (Evolutionary Database Design) is the foundational text for the expand/contract pattern. It goes deeper on the relationship between database evolution and continuous integration.
- Your database engine's official documentation on DDL locking behavior. The details matter enormously and vary between engines and versions. Look specifically for: `ALTER TABLE` locking semantics, online/concurrent DDL options, and NOT NULL constraint behavior. Do not rely on general advice here — read the docs for your exact version.
- Database migration tools (such as Flyway, Liquibase, or similar) have documentation on versioned migrations and repeatable scripts that can help you manage the per-deploy DDL execution.

**Practice:**
- Take a real table in a staging environment with a large row count (import production data if you have a sanitized dump). Attempt the dangerous one-shot rename. Observe the lock duration. Then redo it using expand/contract and compare.
- Write a batched backfill script and test what happens when you interrupt it midway. Confirm it resumes correctly and produces the correct final result.
- Wire up the read-cutover flag for a schema transition in a development environment and verify that flipping it off instantly reverts the read path with zero redeploys.

**Bridge to rung 8:**
The expand/contract sequence you've now mastered works beautifully when a single service owns the table. In rung 8, the problem multiplies: you have multiple services that share a schema (or worse, that communicate through a schema), and their deploys are not synchronized. A producer service expanding its schema may land weeks before the consumer service catches up. A shared event schema versioned in one service must remain readable by consumers that haven't deployed yet. The column rename you choreographed across three deploys of one service now requires three coordinated deploys across two or more services with their own release cadences, potentially running on a release train. Rung 8 is about release coordination at scale — and the schema coexistence problem you've solved here is the foundational case study for understanding why coordination and API versioning become load-bearing at that scale.
