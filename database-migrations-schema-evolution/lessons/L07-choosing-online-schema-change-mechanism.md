# L07 — Choosing Your Online Schema Change Mechanism

## Intuition

You've already decided *what* the migration should do — add a column, widen a type, add an index, enforce a new constraint. Writing the `ALTER TABLE` statement is the easy five minutes. The hard question, the one that actually determines whether your Tuesday afternoon is calm or a Slack fire, is: **what does this specific engine do, on this specific table, under this specific load, when it executes this statement?**

There isn't one answer to "how do I do a schema change safely." There are three tiers of mechanism, and picking the wrong one is either wasteful (spinning up a shadow-table migration tool for a change that was free) or dangerous (running a "quick" `ALTER TABLE` that turns out to take an exclusive lock for forty minutes on your busiest table). Think of it as three concentric rings, each more expensive than the last:

1. **Native online DDL** — the database engine itself has a fast path for this exact operation. You just run the statement (correctly flagged/configured) and the engine does the hard work of not blocking anyone.
2. **Trigger/shadow-table tools** (gh-ost, pt-online-schema-change, and their relatives) — the engine's native path can't do this operation online at this table's size, so an external tool builds a parallel copy of the table, keeps it in sync with live writes, and atomically swaps it in.
3. **Application-level expand-contract** — the change isn't actually a physical storage change at all, it's a *semantic* one (splitting a column's meaning, merging two tables, changing what a shared column means to five different services). No DDL tool, however clever, can safely automate "the meaning of this data is changing while it's in use." You spread the change across deploys yourself (see L05).

The skill this lesson builds is triage: given an operation, an engine, and a table's size/traffic profile, know which ring you're in *before* you run anything.

## What's actually happening

Every `ALTER TABLE` (or index build, or constraint add) falls into one of a few physical categories, and each engine has a different menu of tricks for each category.

**Category A — metadata-only.** The engine only needs to update its catalog/dictionary; no existing row is touched. Examples: adding a nullable column with no default (or a non-volatile constant default in recent versions), dropping a column, renaming a column or table, dropping a default. This is the cheapest possible change — it should complete in milliseconds regardless of table size, *if* the engine version actually implements it that way for that exact case.

**Category B — in-place rebuild.** The engine rewrites internal structures (an index, a page layout) but can do so while the table stays readable and writable, using a copy-on-write or shadow-structure trick under the hood. Examples: adding a secondary index, widening a `VARCHAR`, adding a column with `ALGORITHM=INPLACE` in MySQL. Usually near-zero blocking for the bulk of the work, but almost always a brief exclusive metadata lock at the very start and/or end to swap the new structure in.

**Category C — full table rewrite.** Every row must be read and rewritten — changing a column's type in a way that isn't binary-coercible, adding a column with a volatile default, changing a table's row format. Native support for doing this *online* varies wildly by engine, and on a large or hot table, this is where things go wrong if you use the naive path.

**Category D — semantic change.** Not a storage operation at all. "Split `full_name` into `first_name`/`last_name`," "this column used to mean minutes, now it means seconds," "table `orders` is being decomposed into `orders` + `order_items`." No engine feature makes this "online" because the risk isn't a lock, it's *two versions of code disagreeing about what the data means while both are live*.

Here's what each engine actually offers for A/B/C:

**MySQL / InnoDB** exposes this directly via `ALGORITHM=`:
- `INSTANT` (8.0.12+): metadata-only, sub-second regardless of table size. Covers adding/dropping columns (any position since 8.0.29), renaming columns, changing a column default. Does *not* cover adding indexes, most type changes, or tables using certain row formats/features.
- `INPLACE`: no full table copy, but does rebuild data/index structures in place; allows concurrent DML for most of the operation (`LOCK=NONE`), with a short metadata lock (MDL) at start and commit. Covers most index adds/drops and many type changes.
- `COPY`: the fallback — MySQL builds an entirely new table, copies every row, and (historically) blocks writes for the whole operation. This is what you get by default for operations neither `INSTANT` nor `INPLACE` supports, and it's the case you must never let happen silently on a large table.

```sql
-- Verify what MySQL will actually do before you trust it:
ALTER TABLE orders ADD COLUMN priority SMALLINT DEFAULT 0,
  ALGORITHM=INSTANT, LOCK=NONE;
-- If INSTANT/NONE aren't valid for this exact change, MySQL errors out
-- instead of silently falling back to COPY. Use that as your canary.
```

**PostgreSQL** doesn't have an `ALGORITHM=` knob — every operation's lock/rewrite behavior is baked into the statement itself:
- `ADD COLUMN ... DEFAULT <constant>` (PG 11+): metadata-only, no rewrite, because Postgres stores the default in the catalog and applies it lazily on read for old rows. A **volatile** default (`now()`, `random()`, a sequence) forces an immediate full rewrite — same statement, wildly different cost, and Postgres won't warn you.
- `ALTER COLUMN TYPE`: almost always takes `ACCESS EXCLUSIVE` (blocks all reads and writes) and rewrites the table, *unless* the conversion is binary-coercible (e.g., dropping `NOT NULL`, widening `varchar(20)` to `varchar(50)`).
- `CREATE INDEX CONCURRENTLY`: builds the index without blocking writes, at the cost of two full table scans and a longer overall build time. It cannot run inside a transaction block, and if it's cancelled or fails partway, it leaves an `INVALID` index sitting on the table that you must manually `DROP INDEX`.
- Constraints: `ADD CONSTRAINT ... NOT VALID` takes the exclusive lock only long enough to register the constraint (instant), then a separate `VALIDATE CONSTRAINT` scans existing rows under a much weaker `SHARE UPDATE EXCLUSIVE` lock that doesn't block writes. Splitting these two steps is the single highest-leverage trick in Postgres online DDL.

```sql
-- Two-phase constraint add: near-zero blocking either step
ALTER TABLE orders ADD CONSTRAINT orders_total_nonneg
  CHECK (total_cents >= 0) NOT VALID;      -- instant
ALTER TABLE orders VALIDATE CONSTRAINT orders_total_nonneg; -- long, but non-blocking
```

**SQL Server** offers `WITH (ONLINE = ON)` for index rebuilds (Enterprise; partial support added to Standard in later versions) and metadata-only "fast default" column adds (2016 SP2+) for constant defaults on nullable or `NOT NULL` columns.

The common thread: **"online" is not a property of the engine, it's a property of the (engine, version, exact operation, exact data type, exact default) tuple.** You have to check the specific case, every time, not remember a blanket rule.

## The workflow

Walk every non-trivial `ALTER` through this sequence before you touch production:

1. **Classify the operation** into Category A/B/C/D above. Be precise about the exact column type, nullability, and default expression — "add a column" is not one operation, it's a dozen different operations depending on those details.
2. **Check table size and current load.** Row count, on-disk size, current QPS (especially write QPS), and whether the table has a maintenance window at all. A Category C rewrite on a 50k-row config table is a non-event; the same rewrite on a 500M-row `events` table is a multi-hour incident risk.
3. **Check the engine's native online path for this exact case**, on the exact version you run in production (not the latest docs). If native online DDL covers it cleanly and the table's size/load is within your comfort band, that's your answer — run it inside your normal migration tooling, guarded by a `lock_timeout` (Postgres) or short `lock_wait_timeout` (MySQL) with retry, so a fast-but-blocked `ALTER` doesn't sit in a lock queue indefinitely (see Pitfalls).
4. **If native online DDL doesn't cover it, and it's still a Category A/B/C purely-physical change**, reach for a trigger/shadow-table tool. This is the domain of gh-ost, pt-online-schema-change, and equivalents. These tools all follow the same shape:
   - Create an empty shadow table with the new schema.
   - Copy existing rows across in small, throttled batches (chunked by primary key range).
   - Capture concurrent writes made during the copy and apply them to the shadow table too — either via triggers on the original table (pt-osc) or by tailing the replication stream/binlog (gh-ost).
   - Once the shadow table is caught up, perform an atomic cutover (rename swap) that holds a brief exclusive lock only for the swap itself, not for the whole migration.

   ```mermaid
   sequenceDiagram
       participant Tool as OSC Tool
       participant Orig as Original Table
       participant Shadow as Shadow Table
       participant App as Application Writes

       Tool->>Shadow: CREATE TABLE with new schema
       Tool->>Orig: Copy existing rows in throttled batches
       Tool->>Shadow: Insert copied batch
       App->>Orig: Concurrent INSERT / UPDATE / DELETE
       Orig-->>Tool: Trigger fires or binlog event captured
       Tool->>Shadow: Apply captured write
       Note over Tool,Shadow: Repeat until shadow table is caught up
       Tool->>Orig: Atomic rename swap
       Tool->>Shadow: Shadow becomes the live table
   ```
   *gh-ost and pt-osc both copy rows into a shadow table while replaying concurrent writes, then swap it in with one brief lock.*
5. **If the operation is Category D — semantic, not physical — skip both of the above entirely** and use app-level expand-contract (L05): additive expand deploy, dual-write/backfill (L06), contract deploy. No amount of "online DDL" cleverness fixes a meaning change; only sequencing your application code does.
6. **Regardless of path, rehearse it** on a production-shaped clone or read replica with representative data volume and load before running in production (L08), and know your abort/rollback plan for the specific mechanism (L03) before you start.

## Produce the artifact

### Decision table: (table size, engine, operation type) → mechanism

| Table size / load | Operation type | Typical engines it applies to | Mechanism | Why |
|---|---|---|---|---|
| Any size | Metadata-only: add nullable/constant-default column, drop column, rename column/table, drop default | MySQL 8.0.12+ (`INSTANT`), Postgres 11+, SQL Server 2016 SP2+ | **Native online DDL** | Sub-second regardless of row count; no reason to reach for anything heavier |
| Small–medium (fits comfortably in a brief maintenance window, low QPS) | Full rewrite: type change, volatile default, `NOT NULL` without a fast-default path | Any | **Native online DDL**, scheduled for a quiet window if a full lock is unavoidable | Blast radius is small enough that even a blocking rewrite is tolerable |
| Any size | Index build | Postgres | **Native: `CREATE INDEX CONCURRENTLY`** | Purpose-built non-blocking path; no external tool needed |
| Any size | Index build | MySQL | **Native: `ALGORITHM=INPLACE, LOCK=NONE`** if supported for the index type; else shadow-table tool on large/hot tables | MySQL's in-place index build is usually sufficient; fall back only if it isn't available for the specific index type (e.g., some FULLTEXT/spatial cases) |
| Large / hot (multi-million+ rows, can't tolerate a blocking rewrite, no real maintenance window) | Full rewrite that native online DDL *can't* do online for this case (MySQL falls back to `COPY`; Postgres type change isn't binary-coercible) | MySQL primarily; Postgres rarely (CONCURRENTLY + NOT VALID cover most cases) | **Trigger/shadow-table OSC tool** — prefer gh-ost (binlog-based, replica-lag-aware throttling, no added trigger overhead); use pt-osc if gh-ost's FK/trigger limitations block you | Rewrite must happen without holding a long exclusive lock; shadow-table copy + async catch-up + atomic swap is the only way to do a true full rewrite online at this scale |
| Any size | Constraint add (`CHECK`, `FOREIGN KEY`) | Postgres | **Native: `NOT VALID` + `VALIDATE CONSTRAINT`** | Splits the instant catalog change from the long non-blocking validation scan |
| Any size | Semantic change: split/merge columns or tables, change what a shared column means, cross-service data-shape change | Any | **App-level expand-contract** (L05) | No DDL mechanism — native or tool-assisted — can encode "the meaning is changing while both old and new code run concurrently" |
| Any size, but shared across many consumers or org-critical | Any of the above | Any | Default to the **more conservative** mechanism (OSC tool or expand-contract) even where native DDL "should" technically work | Blast radius and unknown downstream assumptions outweigh the convenience of the fast path — de-risk via governance (L10) |

### Pre-flight checklist (run through this before executing any of the above)

- [ ] Classified the exact operation (type, nullability, default expression) against the *installed* engine version's online-DDL support matrix — not the latest docs.
- [ ] Pulled current row count, table size on disk, index count, and write QPS for the target table.
- [ ] Checked for long-running transactions/queries against this table that could queue a fast metadata-lock `ALTER` behind them (see Pitfalls).
- [ ] Set a `lock_timeout` (Postgres) / short `lock_wait_timeout` + retry loop (MySQL) so the migration fails fast and safely instead of hanging.
- [ ] If using a shadow-table tool: confirmed the table has a primary/unique key for chunking, checked FK constraints, and identified replicas to throttle against.
- [ ] Rehearsed on a production-shaped clone or replica with representative data volume and concurrent load (L08).
- [ ] Documented the abort/rollback plan specific to the chosen mechanism (killing an in-flight OSC tool run is not the same as rolling back a plain `ALTER`) (L03).
- [ ] Obtained sign-off from the table's owning team if the table is shared/critical (L10).

## Pitfalls

**Lock queue pile-up behind a "fast" `ALTER`.** This is the single most common way a "this should be instant" migration takes down production. A metadata-only `ALTER TABLE` still needs to *acquire* an exclusive metadata lock before it can do its (genuinely instant) work. If a long-running query or open transaction already holds a lower-level lock on that table, your `ALTER` queues behind it — and because most databases grant locks in request order, every *subsequent* query against that table (including plain `SELECT`s) then queues behind your waiting `ALTER`. The table effectively goes down, and the `ALTER` itself was never the slow part. Always guard with a short lock timeout and retry/backoff, never let a DDL statement wait indefinitely for a lock.

**Trusting "online" to mean "zero application impact."** Even a well-behaved online operation consumes real CPU, IO, and (for MySQL) binlog write bandwidth for its duration, and a shadow-table tool's initial backfill can measurably increase replica lag or contend with production traffic on IO-bound tables. "Online" means "doesn't take a long exclusive lock," not "invisible."

**Postgres volatile default silently forcing a full rewrite.** `ADD COLUMN status text DEFAULT 'pending'` is metadata-only. `ADD COLUMN created_at timestamptz DEFAULT now()` looks almost identical and forces a full table rewrite under `ACCESS EXCLUSIVE`, because `now()` is volatile and must be evaluated per-row. Postgres gives no warning; the only way to catch this is knowing the rule and checking every default expression.

**`CREATE INDEX` without `CONCURRENTLY` in Postgres.** Plain `CREATE INDEX` takes a lock that blocks writes (not reads) for the full build duration — on a large table this can be minutes to hours. Forgetting the keyword is a one-word mistake with an outage-sized consequence. (And remember: a failed/cancelled `CONCURRENTLY` build leaves an `INVALID` index behind that you must clean up manually — it won't be used by the planner but will silently keep taking disk and write overhead until dropped.)

**Shadow-table tool on a table without a good key, or with foreign keys.** gh-ost and pt-osc both require a primary or unique key to chunk the row copy efficiently; without one, the copy degrades to full-table scans per chunk. Foreign keys are worse: gh-ost has limited/no support for FK-constrained tables in most configurations, and pt-osc's constraint-handling modes (`rebuild_constraints`, drop-and-recreate) can leave a window where referential integrity isn't enforced, or can fail loudly mid-migration. Know your table's FK graph before choosing a tool.

**pt-osc's trigger overhead on an already-hot table.** Because pt-osc captures concurrent writes via `INSERT`/`UPDATE`/`DELETE` triggers on the *original* table, every write to that table now also fires a trigger for the migration's entire duration. On a table already near its write-capacity ceiling, this can be the straw that causes timeouts — measure the added per-write latency in a rehearsal, not in production.

**gh-ost throttling on lagging replicas stalling the migration indefinitely.** gh-ost (correctly) pauses its copy when replica lag exceeds a threshold, to avoid making replication worse. If your replicas are chronically lagging for unrelated reasons, the migration can crawl for days without ever finishing — this looks like a hung migration but is actually the tool doing its job. Fix the underlying lag or adjust throttle thresholds deliberately, don't just let it run unattended.

**Reaching for OSC tooling before checking if the native path already handles it.** MySQL 8.0's `ALGORITHM=INSTANT` made a large fraction of historical gh-ost use cases (simple column adds) unnecessary — teams that don't re-check their engine's current capability keep paying the operational cost (extra infra, longer runbooks, cutover risk) of a shadow-table migration for a change that's now genuinely free. Always re-verify against the *current* engine version before defaulting to the heavier tool out of habit.

**Using expand-contract for a purely physical change.** The inverse mistake: treating every schema change as if it needs a multi-deploy dual-write dance "to be safe." If the operation is genuinely Category A or B, forcing it through app-level expand-contract burns weeks of deploy cycles and application complexity for something the engine would have done in milliseconds. Match the mechanism to the actual risk, not to a blanket policy.

**Skipping the production-shaped rehearsal.** Table size, index count, row width, and concurrent load all change the calculus above. A migration classified as "safe native DDL" against a staging table with 10k rows can behave completely differently against the 200M-row production table with a very different index profile. Rehearse against a clone or replica sized and loaded like production before trusting the classification (L08).

## Terms used

- **Native online DDL** — schema-change support built directly into the database engine that avoids long blocking locks for specific operations (e.g., MySQL `ALGORITHM=INSTANT`/`INPLACE`, Postgres `CREATE INDEX CONCURRENTLY`, `NOT VALID`+`VALIDATE CONSTRAINT`). Coverage is exact-case-specific, not a blanket guarantee.
- **Trigger/shadow-table tools (OSC tooling)** — external tools (gh-ost, pt-online-schema-change) that perform a full table rewrite online by building a parallel shadow table, backfilling it in batches, capturing concurrent writes (via triggers or binlog tailing), and atomically swapping it in.
- **`ALGORITHM=INSTANT` / `INPLACE` / `COPY`** — MySQL's three tiers of `ALTER TABLE` execution: metadata-only, in-place rebuild with concurrent DML, and full blocking table copy, respectively.
- **`ACCESS EXCLUSIVE` lock** — Postgres's strongest lock, held by operations like most `ALTER COLUMN TYPE` statements, which blocks all reads and writes on the table for its duration.
- **`CREATE INDEX CONCURRENTLY`** — Postgres's non-blocking index build; trades a longer build time and no-transaction-block restriction for not blocking writes, but can leave an `INVALID` index if interrupted.
- **Binlog tailing** — gh-ost's method of capturing concurrent writes made during migration by reading the MySQL replication stream instead of installing triggers, avoiding per-write trigger overhead on the source table.
- **Cutover** — the final atomic step of a shadow-table migration where the original and shadow tables are swapped (typically via rename), the only point that takes a brief exclusive lock in an otherwise online process.
- **Lock queue pile-up** — the failure mode where a fast operation waiting for a lock blocks behind an existing long-held lock, and every subsequent request then queues behind the waiting operation, turning a millisecond change into a full outage.
- **Throttling** — a shadow-table tool's mechanism (e.g., gh-ost pausing on replica lag) for backing off its own copy rate to protect production load and replication health.
- **Expand-contract pattern** — the app-level fallback (L05) for semantic schema changes: additive "expand" deploy, migrate/backfill, destructive "contract" deploy, spread across multiple releases instead of a single DDL statement.

## Going deeper

Sibling lessons in this guide:
- L02 [Reading the Lock Behind the ALTER](./L02-reading-the-lock-behind-the-alter.md) — the lock-behavior fundamentals this lesson builds the decision on
- L03 [Writing Migrations You Can Actually Undo](./L03-writing-migrations-you-can-undo.md) — rollback/abort planning for whichever mechanism you pick
- L05 [The Expand-Contract Pattern](./L05-the-expand-contract-pattern.md) — full detail on the app-level fallback (Category D)
- L06 [Backfills: Moving Data Without Melting the Database](./L06-backfills-moving-data-safely.md) — the batching/throttling techniques shadow-table tools and expand-contract both rely on
- L08 [Testing Migrations Like Production Code](./L08-testing-migrations-like-production-code.md) — how to rehearse the mechanism you chose here before trusting it in production
- L09 [The Cutover: Dual Writes, Shadow Reads, and the Flip](./L09-the-cutover-dual-writes-shadow-reads.md) — the cutover step generalized beyond DDL tools
- L10 [The Architect: Governing Migrations Across an Org](./L10-governing-migrations-across-an-org.md) — when the "shared/critical table" row of the decision table applies

Existing corpus guides worth cross-referencing:
- [database-internals](../../database-internals/_index.md) — how storage engines actually implement locks, MVCC, and page rewrites underneath these operations
- [postgresql](../../postgresql/_index.md) and [sql-server](../../sql-server/_index.md) — engine-specific deep dives beyond what fits here
- [indexes](../../indexes/_index.md) — index build mechanics referenced throughout the Category B discussion
- [query-optimization](../../query-optimization/_index.md) — diagnosing whether a long-running query is the thing your `ALTER` is queuing behind
- [release-management](../../release-management/_index.md) — coordinating the deploy windows and rollout gates that wrap around a chosen mechanism
- [sre-reliability-engineering](../../sre-reliability-engineering/_index.md) and [incident-response](../../incident-response/_index.md) — what to do when the wrong mechanism gets chosen anyway

External references worth knowing exist: gh-ost's own documentation (github.com/github/gh-ost) covers its throttling and cut-over flags in detail; Percona's pt-online-schema-change docs cover its trigger and foreign-key handling modes; the Postgres and MySQL manuals' `ALTER TABLE` pages are the ground truth for what's metadata-only versus rewrite-triggering in your exact installed version — always check the version you run, not the version you remember.
