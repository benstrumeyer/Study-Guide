# Database Migrations & Schema Evolution — A Complete Mini-Course

Database schemas change constantly, but the databases holding them are live, in production, serving real traffic while the change happens. This course teaches you how to move a schema forward — safely, reversibly where possible, and at any scale from a solo side project to an org with dozens of teams sharing tables — without taking the system down. By Level 10 you'll be able to: write a real reversible migration, predict whether any given `ALTER` will lock a live table, design code that survives the gap between "schema changed" and "every server got the memo," split a risky change into safe stages, move existing data without melting the database, pick the right tool for a large-table schema change, test a migration like it's production code, cut over live traffic from an old data shape to a new one with an instant undo switch, and set up the review process that makes all of this the default behavior of an entire engineering org.

The ten levels build on each other in a strict arc: L1–L2 give you the vocabulary and the core danger (locks). L3–L4 teach you to think about reversibility and about the fact that code deploys and schema migrations are two separate, out-of-sync timelines. L5–L6 give you the master pattern (expand-contract) and the mechanics of moving data safely within it. L7 teaches you to choose the right tool for large tables. L8 makes all of this testable. L9 covers the highest-stakes moment — the actual cutover of live traffic. L10 scales the whole discipline from one engineer's judgment to an organization's guardrails.

## How to use this lesson

Read top to bottom once, in order — each level assumes the previous one. Then use it as a reference: when you're about to write a migration, jump to the level that matches what you're doing (routine add-column? L1–L2. Renaming something live? L5. Touching millions of rows? L6. Migrating traffic to a new shape? L9). Ask questions out loud as you go — this is designed for spoken back-and-forth.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Foundation | Write a versioned migration file with a tracked history table instead of ad hoc SQL |
| 2 | Foundation | Predict which DDL operations lock/block a live table on a given engine |
| 3 | Core skill | Write a genuinely reversible up/down migration pair and know when reversibility is impossible |
| 4 | Core skill | Design a deploy/migrate compatibility window (N-1/N+1) for a breaking change |
| 5 | Core skill | Execute a full expand-contract sequence across multiple deploys |
| 6 | Core skill | Design and run a safe, resumable backfill on a large table |
| 7 | Advanced | Choose the right online-schema-change mechanism for a given table/operation |
| 8 | Advanced | Write CI tests and a rehearsal process that catch a broken migration before prod |
| 9 | Advanced | Design a dual-write/shadow-read cutover with a real revert path |
| 10 | Mastery | Set org-level migration policy/tooling that scales beyond one team |

---

## Level 1 — Migrations as Versioned Code

**Capability:** Write a versioned, reversible migration file for a routine change without help.

**Concepts in this level's cluster:** migrations-as-versioned-code; the migration-history table; ordering and idempotent apply.

### Teaching

The problem L1 solves: a team deploying to a dozen environments needs to agree on what the schema currently looks like and move it forward without stepping on each other. The naive answer — SSH in, run `ALTER TABLE` — works exactly once, on exactly one database, remembered by exactly one person. It leaves zero trace, doesn't propagate to staging or CI, and six months later nobody can say with confidence what shape a given column is in on prod.

**Migrations-as-versioned-code** is the fix: schema changes stop being *commands you run* and become *artifacts you ship* — a plain file (usually SQL, sometimes a DSL that compiles to SQL, as in Rails, Django, or Prisma), checked into the same git repo as your application code, reviewed through a PR like any other code change, and — crucially — **immutable** once merged. If you need to change your mind, you write a new migration; you never edit an already-shipped one. This is the single most load-bearing convention in the whole guide, and the one people break most often.

The second mechanism is the **migration-history table** — `schema_migrations` (Rails, golang-migrate), `flyway_schema_history`, `django_migrations`, `alembic_version` (which, notably, stores only a single current-head pointer rather than a full log — a real design tradeoff of audit history for simplicity). This table lives *inside* each target database and records which migrations have run *against that specific instance*. It matters because your dev laptop, staging, and prod are, at any given moment, honestly at different points in migration history — dev might have version 8 not yet merged, staging stuck at 6, prod at 7. None of these are wrong; each is an accurate record for that database. A single global "current version" flag couldn't represent this truthfully.

The third mechanism is **ordering and idempotent apply**. Migration files carry a strictly increasing identifier (zero-padded integer or timestamp) so "apply migrations" has one unambiguous meaning: run every file whose identifier is greater than the highest one recorded in the history table, ascending. The runner's loop is: read pending files, read applied versions from the history table, run whichever are missing, record each as it succeeds. Be precise about what's idempotent here: the *raw SQL* usually is not idempotent (`ADD COLUMN` errors the second time you run it) — it's the *orchestration* around it that's idempotent, because the runner checks history before acting. Invoke the runner five times in a row; the first applies pending work, the rest see nothing pending and exit cleanly. This same pattern — idempotent orchestration around non-idempotent statements — recurs in backfills (L6) and dual writes (L9).

One engine wrinkle worth knowing early: Postgres and SQL Server support transactional DDL (a migration can be wrapped in BEGIN/COMMIT and rolled back cleanly on failure); MySQL does not — DDL implicitly commits, so a migration failing on statement two leaves statement one permanently applied with no history row to explain it. This is why the history table often stores a **checksum** of the file's contents at apply time: if someone edits an already-applied migration in place instead of writing a new one, the next environment to apply it detects a checksum mismatch and refuses — catching the single most common way teams quietly corrupt their own history.

**Prove it:** A migration file (`migrations/0007_add_orders_status.sql`) alongside its predecessors in the repo, paired with the `schema_migrations` table showing version/name/applied_at/checksum rows, and a CLI transcript showing `migrate up` applying the pending file once and then reporting "no change" on every subsequent run.

---

## Level 2 — Reading the Lock Behind the ALTER

**Capability:** Predict which DDL operations will lock/block a live table on a given engine.

**Concepts in this level's cluster:** DDL locking and blocking risk; table-rewrite-vs-metadata-change; engine-specific lock semantics.

### Teaching

Every `ALTER TABLE` looks the same until the day it isn't. Two independent questions determine what actually happens: does the statement rewrite the table's physical bytes, or just edit the catalog entry describing it? And what lock does it need, and who's already holding a conflicting one? A **metadata-only** change (updating the catalog) can run in microseconds against a billion-row table. A **table rewrite** scales with table size and I/O — the identical SQL that takes 3 seconds in dev can take 3 hours in prod.

The lock question is the more dangerous one because it's invisible until you know to look. Postgres uses `ACCESS EXCLUSIVE` for most `ALTER TABLE` forms — the strongest lock, incompatible even with a plain `SELECT`. MySQL/InnoDB uses a metadata lock (MDL) plus an "algorithm" (`INSTANT`, `INPLACE`, `COPY`) that governs whether concurrent DML is allowed. Critically: **a lock-free algorithm does not mean a lock-free operation** — even `INSTANT` briefly needs an exclusive MDL to flip the catalog, and that brief acquisition queues behind anything already holding a lock on the table.

Here's the mechanism that actually causes outages, and it's worth internalizing as a trace: a reporting job opens a transaction and holds a read lock on `orders`. Thirty-eight minutes later your deploy fires a metadata-only `ADD COLUMN` that would take 2ms if granted — but it queues behind the reporting job's lock. Every request that arrives *after* the ALTER's queued request also queues, because lock grants are handled roughly in arrival order. The table is now frozen from the app's point of view. Three and a half minutes later the reporting job finishes, the ALTER runs in 2ms, and the queue drains in a burst. **The ALTER wasn't the outage. The wait for the ALTER was the outage**, and a genuinely instant operation caused it.

Why the two engines diverge: Postgres historically favored "always correct, sometimes slow" — many ALTER forms defaulted to full-rewrite under `ACCESS EXCLUSIVE` until specific fast paths were added release by release (PG11's fast `ADD COLUMN ... DEFAULT` being the big one). MySQL built a general online-DDL framework since 5.6, expanding what qualifies for `INSTANT`/`LOCK=NONE` almost every release (8.0.12 added instant ADD COLUMN; 8.0.29 added instant DROP/RENAME COLUMN). The upshot: lock risk is a property of (engine, version, exact clause shape, data), not of the SQL text — the same statement can be instant on one version and a multi-hour rebuild on another. Managed engines (Aurora) push more operations into fast paths but don't change the underlying lock-wait mechanism.

Key classification results worth internalizing (verify against your actual production version — don't extrapolate): on Postgres, `ADD COLUMN` nullable-no-default is always cheap; `ADD COLUMN NOT NULL DEFAULT <constant>` is cheap on PG11+ but a full rewrite on ≤PG10, and a *volatile* default (like `gen_random_uuid()`) forces a rewrite regardless of version because each row needs a distinct materialized value. `ALTER TYPE` is a full rewrite unless the new type is binary-coercible to the old (widening varchar, varchar↔text). `DROP COLUMN` is cheap-lock but defers disk cost (marks dead in catalog; bytes persist until vacuum). On MySQL, `ADD COLUMN` is `INSTANT` on 8.0.12+ but a full rebuild on older versions; `DROP COLUMN` didn't get `INSTANT` until 8.0.29 — a sharp trap for anyone Postgres-trained, since Postgres has been metadata-only for drops for decades. `MODIFY COLUMN` type changes are usually `COPY` — a full shadow-table build plus atomic rename.

One more Postgres-specific pattern worth knowing cold: adding `NOT NULL` directly forces a full-table scan under `ACCESS EXCLUSIVE`. The safe two-step alternative is `ADD CONSTRAINT ... CHECK (col IS NOT NULL) NOT VALID` (instant, no scan) followed by `VALIDATE CONSTRAINT` (scans the table but only needs a much weaker `SHARE UPDATE EXCLUSIVE` lock that doesn't block reads/writes).

The working discipline: classify the exact statement (not a paraphrase — literal types and defaults matter), pin the engine version, check for existing long-running transactions on the target table (`pg_stat_activity` / `information_schema.innodb_trx`) before touching it, set a `lock_timeout`/`lock_wait_timeout` so a stuck ALTER fails fast instead of queuing forever, and rehearse against a production-shaped copy — because a quiet staging environment reveals neither rewrite duration nor queue-pileup risk.

**Prove it:** An annotated lock-risk table for Postgres and MySQL covering ADD COLUMN (plain, with constant default, with volatile default), ADD INDEX, ALTER TYPE, and DROP COLUMN — classified by lock held, whether it rewrites, and risk level for your actual production engine version — plus a worked trace of the lock-queue-pileup scenario applied to a real ticket.

---

## Level 3 — Writing Migrations You Can Actually Undo

**Capability:** Write a tested, reversible up/down pair for routine changes unaided.

**Concepts in this level's cluster:** forward vs. reversible migrations; rollback strategy and the point of no return.

### Teaching

Every migration tool ships with `up` and `down`. Almost nobody tests the `down`. It sits there unexercised until the night a deploy goes sideways and someone runs it for the first time in production — discovering it either errors on line one, or "succeeds" while quietly failing to restore data anyone actually needed back.

**Reversibility is a spectrum, not a boolean**, and it breaks into three buckets. **Fully reversible, no information loss**: add/drop a nullable column with no data written, create/drop an index, create/drop a table before anything writes to it — up then down returns a byte-for-byte-equivalent state. **Structurally reversible, with a caveat**: renaming a column — the down can rename it back, but only if nothing wrote to the *new* name in the interim, which in a live rolling deploy is never guaranteed (this is exactly the L4 problem). Widening a type is reversible in principle but fails or truncates if any value now exceeds the old range. **Not reversible, full stop**: `DROP COLUMN`, `DROP TABLE`, `TRUNCATE`, any destructive `UPDATE`. No SQL statement reconstructs data you didn't preserve. A "down migration" that just re-adds a dropped column with the same name is not an undo — it's an empty column wearing the old column's name, and it will run without error, giving false confidence.

The critical distinction that separates bucket 3 from the others: reversibility of the *schema* and reversibility of the *system* are different things. Once application code has deployed that *depends* on the new schema — reads a new column, expects a new constraint — rolling the schema back breaks the running app even if the down.sql itself executes cleanly without error. This is the **point of no return**: the specific moment after which "roll back" stops being a real option regardless of what the SQL says. It isn't always the destructive migration itself — it can be earlier, the moment dependent code ships.

This gives you two genuinely different incident-response strategies. **Roll back** (run the down migration) is fast but only safe for genuinely reversible operations, before dependent code makes it unsafe. **Roll forward** (write a new forward migration that fixes the problem) is slower to author under pressure but is the only option once you've crossed the point of no return — and often the safer choice even before that point, since it avoids reasoning about what got written to the new schema in the meantime. A mature practice defaults to roll-forward as primary incident response and treats rollback as a narrow, pre-verified exception.

When an operation truly can't be undone, you can still make it *recoverable*, which is the honest ceiling for anything in bucket 3. Three techniques: an **archive table** (`CREATE TABLE x_archive AS SELECT ...` before the destructive step — cheap, one-off snapshot); **soft-delete first, hard-delete later** (flip a `deleted_at` flag or move rows to a shadow table, physically destroy only after a retention window with no complaints — this is expand-contract's shape applied at the code level); or **relying on existing durability** — point-in-time recovery, WAL backups, CDC streams — but verify the retention window actually covers your migration's risk window before counting on it.

Recognizable failure patterns: "the Phantom Restore" (a cosmetic down.sql that restores shape but not data, discovered only when a rollback happens weeks later and support tickets start asking where data went); "the Orphaned Write" (a rename's down restores the old name, stranding data written under the new name during the gap); "the Late Discovery" (a column with "no readers" turns out to have a monthly reporting job that hadn't fired yet — survivable if you archived first, catastrophic if not).

**Prove it:** An up.sql/down.sql pair for a genuinely destructive change (e.g., dropping a deprecated column after confirming zero readers) that archives data before destroying it, documents exactly what the down does and doesn't restore, and is validated by a CI round-trip test that runs up → seed data → snapshot → down → diff against the pre-migration snapshot (not just "no error thrown").

---

## Level 4 — Decoupling Deploy From Migrate

**Capability:** Design a deploy/migrate compatibility window (N-1/N+1) for a breaking schema change.

**Concepts in this level's cluster:** deploy-migrate decoupling.

### Teaching

You have two independent levers: **code** and **schema**. They get talked about as one unit because they land in the same PR — but in production they are never one lever. The migration runs as its own step with its own duration; the code deploy runs as its own rolling process with its own duration. Nothing forces these timelines to align, and at any real scale (more than one pod, more than one region) they *can't* align, because "the deploy finished" for a rolling deploy means every last instance is on new code, and that's never a single instant.

So the actual question isn't "how do I make deploy and migrate atomic" — you can't, and chasing that leads to permanent maintenance windows. The question is: **given that old code and new code will both run against whatever schema exists at any given moment, which of the four combinations (old-code×old-schema, old-code×new-schema, new-code×old-schema, new-code×new-schema) are you willing to guarantee work, and which have you just never checked?**

"Old code keeps running longer than you think" in more places than people assume: rolling/canary pods (minutes), autoscaling groups (a fresh instance from a stale AMI can resurrect old code hours later), background workers on a slower deploy cadence, read replicas lagging DDL replication, multi-region deployments, and long-lived external clients (mobile apps, third-party integrations) you don't control the update cadence of at all.

The vocabulary, borrowed from API versioning: **N+1 compatibility** means old code must not break when the schema has already migrated forward. **N-1 compatibility** means new code must not break if it reaches the database before the migration has finished everywhere (a lagging replica, an un-migrated region, a rollback that reverted code but not schema). Code satisfying both is **dual-schema-tolerant**: it reads defensively (falls back when a new column is absent/null), writes redundantly during the transition (dual-writes old and new shapes), and gates *reliance* on the new shape behind a feature flag rather than the code deploy itself.

Not every change type is additive by default — this classification determines everything downstream. Adding a nullable column, a new table, or an index (built online) are additive: old code simply never references the new thing, so it's invisible to it. Renaming, changing a column's type, adding NOT NULL, or dropping something are **not** additive by default — old code's queries hard-fail or new inserts get rejected. Anything in that second group needs an expand-first rewrite (L5) before it's safe to decouple.

Walk through a real worked comparison: naively renaming `email` to `email_address` in one migration fails 2 of 4 compatibility-matrix cells, in both directions — there's no ordering of migrate-then-deploy or deploy-then-migrate that avoids an outage window, because the two failing cells sit on opposite sides of whichever order you pick. Compare that to the expand-only version: add `email_address` as a nullable column, have new code dual-write both and coalesce-read; now 3 of 4 cells pass, and the one remaining failure (new code reaching the database before the migration commits) is a single, one-directional *ordering* dependency you enforce mechanically (a CI gate: "deploy depends on migration success") rather than an unenforceable *timing* coincidence you have to hope works out. That's the actual, measurable value expand-contract buys you: it turns a timing problem into an ordering dependency.

The workflow: name the end state, work backward to the smallest additive first step; write code that tolerates schema before and after that step, gated by something flippable without a redeploy; enumerate all four matrix cells explicitly and don't skip the "crossed" ones nobody tests by default; fix any failing cell; sequence the release (migrate, confirm by querying the schema — not by trusting exit codes — then deploy); verify old code is actually gone (a runtime signal, not just "the pipeline says 100%") before relying on universal understanding of the new schema; only then schedule the destructive follow-up as its own separate deploy/migrate pair.

**Prove it:** A written 2×2 compatibility matrix for a real breaking change (e.g., a column rename), tracing what actually happens in each of the four cells for both the naive single-step attempt and the expand-only alternative, with the remaining failure cell converted into an enforced CI ordering gate rather than an unverified assumption.

---

## Level 5 — The Expand-Contract Pattern

**Capability:** Execute a full expand-contract sequence across multiple deploys.

**Concepts in this level's cluster:** expand-contract pattern.

### Teaching

This is the master pattern the whole guide has been building toward. You need to rename `user_email` to `email`. If you could stop the universe, do it, and restart — two minutes. You can't. Your app has multiple instances rolling out gradually, your database is serving live traffic, and every running process has the old column name compiled in until the rollout finishes. Rename in one migration and deploy the matching code in the same release, and there's a window — seconds to minutes — where old code expecting `user_email` hits a schema that no longer has it. Every request during that window throws.

**Expand-contract** (also called *parallel change*) refuses to let a single atomic move both change the schema and require code to match instantly. Instead it spreads the change across three independently deployable, independently revertible steps: **expand** (add the new thing alongside the old — nothing removed, old code untouched), **migrate** (move the data, flip the code to read/write the new thing, old thing still present as a safety net), **contract** (once confident, remove the old thing).

The core insight: a schema change and a code change are two different kinds of risk, and expand-contract refuses to let you take both at once. By making the schema a strict superset during the transition — both old and new shapes existing simultaneously — you remove the "must happen at the same instant" requirement entirely. Old code uses the old shape, new code uses the new one, neither breaks. You're trading "one risky instant" for "a longer but safe window," which is almost always the right trade for a system serving live traffic.

Mechanically, for a rename: **Expand** adds `email` nullable (metadata-only, doesn't touch `user_email`), ships code that dual-writes every write to both columns while reads still come from `user_email`. This deploy is a no-op from the user's perspective, and if you need to roll it back, you just drop an unused column — no data loss, no user impact. **Migrate** backfills `email` for pre-existing rows (L6's discipline), verifies equivalence (a shadow-read comparison, L9's discipline), then flips application reads to `email` — while *still* dual-writing to `user_email` as the instant revert path. This deploy is where the actual behavior change happens, and it's reversible: revert the read flip and you're back reading `user_email`, which is still current because you never stopped writing it. **Contract** stops writing `user_email` (a code deploy, checked for zero remaining readers via grep and query-log audit across a full business cycle, not just a quick look), then — in a later, separate migration — drops the column. This is the one-way door, saved for last precisely because the first two phases have already proven themselves in production.

Why three separate deploys and not fewer: the value scales with blast radius. A shared, high-traffic, multi-team table warrants independently deployable, independently revertible steps because getting the migrate step wrong (bad backfill, wrong read flip) is expensive, and separating steps means when something breaks you know exactly which deploy caused it and can revert that one without dragging unrelated work down with it.

The pattern generalizes far beyond renames: changing a column's type (add new-typed column, dual-write, backfill, switch reads, drop old); splitting one table into two; changing a foreign key's target; tightening a constraint like NOT NULL (backfill defaults first, verify zero violators, add the constraint as its own contract-like step). The specific "old thing / new thing" changes, but additive-first → verify-in-the-middle → destructive-last is the same lifecycle every time.

**Prove it:** Three separate migration+code PRs for a real rename or type change — Expand (additive migration + dual-write code), Migrate (backfill script + read-flip PR, with a defined bake time), Contract (stop-writing code deploy followed by a separate DROP COLUMN migration) — each independently shippable and independently revertible, with a tracked follow-up ticket ensuring contract actually happens rather than leaving a permanent zombie column.

---

## Level 6 — Backfills: Moving Data Without Melting the Database

**Capability:** Design and run a safe, resumable backfill on a large table.

**Concepts in this level's cluster:** backfills as a separate phase.

### Teaching

L5 taught you to add the new column additively — milliseconds, nobody noticed. Now you have to actually fill it for 40 million existing rows. That's not a schema change anymore, it's a data change, and at scale those behave nothing alike. If you write it like a one-off script — a single `UPDATE ... SET x = y` over the whole table — you're not running a migration, you're running a denial-of-service attack against your own database.

Why the naive single-statement approach breaks: it opens one enormous transaction that holds row/page locks for the entire duration (minutes to hours), blocking writers and sometimes readers; it generates a massive burst of WAL/binlog traffic that can stall replication and blow out lag SLAs; it bloats or fragments the table; and — the sneaky part — it **cannot be paused**. If it's 80% done and something goes wrong, you either let it finish or roll back the *entire* transaction, and on some engines rollback of a huge transaction takes *longer* than the original write did. You waited two hours to end up where you started, except the table is now locked for a third hour undoing it.

The fix is the same idea that shows up everywhere in distributed systems: stop treating this as one big atomic operation and treat it as a stream of small, independent, retryable units of work. A backfill is a **background job**, not a migration step — it has its own lifecycle (start, pause, resume, monitor, finish) and should survive a crash the way any production job would. The mental model: **the schema migration is instant and cheap; the backfill is slow and expensive; never confuse the two, and never let the backfill hold a lock the schema migration wouldn't need.**

**Batching** decomposes one giant UPDATE into thousands of small transactions, each touching a bounded slice — typically 500 to 20,000 rows depending on row width and table hotness. Each batch selects a bounded range still needing work, updates just that range in its own short transaction, commits, records where it left off, sleeps briefly, and repeats. This turns one lock held for two hours into ten thousand locks each held for milliseconds.

You need a stable **row-selection strategy**. Best for large tables with sequential/indexed PKs: **primary-key range walking** (`WHERE id > :last_checkpoint_id ORDER BY id LIMIT n`) — fast, uses the index, trivially resumable since the checkpoint *is* the last id. Simpler but riskier at scale: **predicate-based** (`WHERE new_col IS NULL LIMIT n`) — gets slower as the backfill progresses unless you add a partial index, because the database has to skip an ever-growing pile of done rows. For prioritizing recent data: **cursor/keyset pagination on a timestamp**. Avoid **OFFSET-based pagination** entirely — it re-scans and discards every row before the offset on every query, starting fast and going quadratically slower. This is the single most common rookie mistake in backfill scripts.

Batching controls lock *duration* but not lock *frequency* — you can still hammer the table with back-to-back batches and cause the same contention, just spread across more transactions. **Throttling** adds deliberate slack: a fixed sleep between batches is simplest; **adaptive throttling** checks a live signal (replica lag, active connections, CPU/IO) before each batch and backs off if unhealthy. Adaptive throttling earns its complexity on any table read from during business hours, or any backfill expected to run many hours — a fixed sleep tuned for 2am traffic will still hammer the database if the job is still running at 10am peak.

The job **will** be interrupted — deploy restarts, failovers, someone Ctrl+C-ing it for an incident. Two properties make that moment safe. **Idempotent batches**: running the same batch twice must produce the same result as once — add a guard like `AND total_cents IS NULL` so re-running after a crash is a no-op for already-done rows. **Persisted checkpoint**: the "where did I leave off" state must live in the database, not in worker memory, ideally committed in the *same transaction* as the batch's data write so a crash between the two can never leave them inconsistent. On restart, the job just reads the checkpoint and resumes — no manual bookkeeping, no re-running from row 1.

Finishing well means verifying, not just terminating cleanly: "the loop exited without error" is not the same claim as "every row got processed correctly." Rows inserted *during* the backfill by concurrent traffic can slip past a cursor that already moved beyond their range. Always run an explicit completeness query (e.g., `WHERE total_cents IS NULL` returns 0) as a separate verification step before scheduling the contract phase — and decide explicitly whether new-row application code already populates the new column going forward (ideal) or whether the backfill needs to periodically re-sweep to catch a moving target.

**Prove it:** A written backfill design doc for a real table — naming the row-selection strategy, batch size and throttle interval (justified by a staging measurement, not a guess), the checkpoint table schema and idempotency guard, the resume-after-crash behavior, and an explicit completeness-check query that must return zero before the contract phase is allowed to touch anything.

---

## Level 7 — Choosing Your Online Schema Change Mechanism

**Capability:** Choose correctly between native online DDL, a shadow-table tool, or app-level expand-contract based on table size/engine/operation.

**Concepts in this level's cluster:** online schema change tooling.

### Teaching

Writing the `ALTER TABLE` is the easy five minutes. The hard question is what the specific engine actually does, on this specific table, under this specific load, when it executes that statement. There isn't one universal answer — there are three concentric rings, each more expensive than the last: **native online DDL** (the engine itself has a fast path — you just run the correctly-flagged statement); **trigger/shadow-table tools** like gh-ost or pt-online-schema-change (the native path can't do this operation online at this size, so an external tool builds a parallel copy, keeps it synced with live writes, and atomically swaps it in); and **application-level expand-contract** (the change isn't physical at all, it's *semantic* — no DDL tool, however clever, can automate "the meaning of this data is changing while it's in use"; you spread it across deploys yourself, per L5).

Every operation falls into one of four categories. **Category A — metadata-only**: adding a nullable column with no default, dropping a column, renaming — cheapest possible, milliseconds regardless of size, *if* the engine version actually implements it that way for that exact case. **Category B — in-place rebuild**: adding a secondary index, widening a varchar — near-zero blocking for the bulk of the work, but almost always a brief exclusive lock at start/end to swap the new structure in. **Category C — full table rewrite**: a non-coercible type change, a volatile default, a row-format change — every row must be read and rewritten, and native online support varies wildly by engine. **Category D — semantic change**: splitting a column's meaning, merging tables, changing what a shared column means across services — the risk isn't a lock at all, it's two versions of code disagreeing about what the data *means* while both are live.

Each engine's actual menu: **MySQL/InnoDB** exposes this directly via `ALGORITHM=`: `INSTANT` (8.0.12+, metadata-only, sub-second regardless of size), `INPLACE` (rebuilds structures in place, allows concurrent DML for most of the operation, brief MDL at start/commit), `COPY` (the dangerous fallback — full new table, full copy, historically blocks writes for the whole operation; this is what happens by default when neither faster path applies, and it must never happen silently on a large table). You verify by explicitly requesting the fast path (`ALGORITHM=INSTANT, LOCK=NONE`) — MySQL errors loudly if it can't honor that, which is the *safe* failure mode; the dangerous version of the mistake is omitting the clause and letting it silently fall back to COPY.

**PostgreSQL** has no `ALGORITHM=` knob — behavior is baked into the statement. `ADD COLUMN ... DEFAULT <constant>` is metadata-only on PG11+ (stored in the catalog, applied lazily on read); a *volatile* default forces an immediate full rewrite with no warning. `ALTER COLUMN TYPE` almost always takes `ACCESS EXCLUSIVE` and rewrites, unless binary-coercible. `CREATE INDEX CONCURRENTLY` builds without blocking writes at the cost of two full scans, can't run in a transaction block, and leaves an `INVALID` index behind if cancelled (you must manually drop and retry). The single highest-leverage Postgres trick: splitting a constraint add into `ADD CONSTRAINT ... NOT VALID` (instant) plus a separate `VALIDATE CONSTRAINT` (long but non-blocking, under `SHARE UPDATE EXCLUSIVE`).

**SQL Server** offers `WITH (ONLINE = ON)` for index rebuilds and metadata-only "fast default" column adds (2016 SP2+). The common thread across all three engines: "online" is a property of the (engine, version, exact operation, exact type, exact default) tuple — you check the specific case every time, you don't remember a blanket rule.

When native online DDL doesn't cover a case and it's still a purely physical change, reach for a **shadow-table tool**. All of them (gh-ost, pt-osc) follow the same shape: create an empty shadow table with the new schema; copy existing rows across in small, throttled batches (chunked by PK range — the same batching/throttling discipline from L6); capture concurrent writes made during the copy (gh-ost tails the replication binlog; pt-osc installs triggers on the original table); once caught up, perform an atomic cutover (rename swap) that holds a brief exclusive lock only for the swap itself. Prefer gh-ost where its foreign-key/trigger limitations don't block you — it avoids the added per-write trigger latency pt-osc's trigger-based capture imposes on an already-hot table. Note gh-ost's throttling deliberately pauses on replica lag, which is correct behavior but can make a migration crawl for days if replicas are chronically lagging for unrelated reasons — that looks like a hung migration but isn't.

For Category D — semantic changes — skip both rings entirely and use app-level expand-contract (L5): additive expand deploy, dual-write/backfill (L6), contract deploy. No DDL cleverness fixes a meaning change; only sequencing your application code does.

The decision-table shape to internalize: metadata-only operations always get native online DDL, regardless of table size. Full rewrites on small/quiet tables can still use native DDL scheduled for a quiet window. Full rewrites that native DDL can't do online on large/hot tables need a shadow-table tool. Semantic changes always need expand-contract, at any size. And for tables shared across many consumers or org-critical in nature, default to the *more conservative* mechanism even where native DDL "should" technically work — blast radius outweighs convenience.

**Prove it:** A completed decision-table classification for a real pending schema change — the exact operation, the exact engine version, table size/load — landing on one of the three mechanisms with a written justification, plus a pre-flight checklist covering lock-timeout guards, FK/key checks for shadow-table tools, and a documented abort/rollback plan specific to the chosen mechanism.

---

## Level 8 — Testing Migrations Like Production Code

**Capability:** Write CI tests and a rehearsal process that catch a broken migration before prod.

**Concepts in this level's cluster:** migration testing and rehearsal.

### Teaching

You wouldn't merge an untested PR touching payment logic, but most teams merge migrations — code that mutates the one thing you can't just redeploy your way out of — with zero automated tests. It runs "fine" against a five-row dev database, ships, and either times out acquiring a lock on the real 40M-row table, or silently corrupts data because a backfill missed a partition, or breaks the rollback because `down()` was never actually executed.

Migrations are code: they have inputs (current schema, current data), side effects (DDL, DML), and a failure mode worse than most bugs because it's stateful and it compounds. A bad app deploy rolls back in thirty seconds; a bad migration half-applied against a live table can leave a schema no version of your code understands, data already transformed, and a rollback path that itself has to run against a wounded table.

There are three separate correctness questions, and most teams only check the first: **does it apply without erroring** (syntax, ordering)? **Does it produce the intended schema and data state** (integrity — row counts, constraints, nullability, referential integrity, no silent truncation)? **Does the reverse actually reverse it, and does re-applying forward still work** (up → down → up must be a no-op relative to the first up)? CI can answer all three cheaply on every PR, but only against a harness that behaves like production — the same engine and major version, never an in-memory SQLite stand-in, which silently permits things the real engine would reject.

Data-integrity assertions are what teams skip most, because "did it apply" feels like enough — it isn't. Concrete checks worth encoding: row count before equals row count after (for anything not meant to delete rows); a new NOT NULL column has zero nulls across the *whole* table, not a sampled eyeball; a backfilled foreign key resolves with no orphans; a type change didn't truncate or overflow any existing value; and — the single most common migration-day surprise — a uniqueness constraint you're about to add doesn't already have violating rows sitting in the table since some forgotten bug years ago.

The up→down→up cycle catches a specific, extremely common bug: `down` that doesn't fully undo `up` (a leftover index, an orphaned default), which then makes the *second* `up` fail or behave differently than the first. This is why the round-trip has to be an actual CI job, not a code-review assumption that the down looks obviously correct by inspection.

Production-scale dry runs exist because CI databases lie about performance and lock behavior. A migration finishing in 40ms against 200 CI rows can hold an exclusive lock for 20 minutes against 80M real rows, queuing every write behind it (L2's mechanics). CI proves *correctness*; only a rehearsal against production-shaped data proves *safety*. "Production-shaped" doesn't require an unmasked copy — if the table holds PII, restoring it verbatim into staging is its own compliance incident. Anonymize on the way in (hash/shuffle sensitive columns while preserving row count, null distribution, and cardinality — an anonymized email column still needs to stay unique if the real one is, or you'll rehearse a uniqueness constraint against data that can never violate it), typically via a scheduled snapshot-and-scrub job refreshing staging on a cadence.

A second, easy-to-miss CI concern: testing the *newest* migration in isolation isn't the same as proving the *whole ordered history* still applies cleanly from an empty database. A fresh environment — a new hire's laptop, a disaster-recovery restore — runs every migration from 0001 forward. If migration 47 quietly depended on a manual step someone ran by hand in production and never captured in the file, that dependency is invisible until a fresh bootstrap fails on it, usually during an incident. The cheap fix: periodically run the entire migration history against an empty database, not just the newest migration against a pre-seeded baseline.

A decision table for how much rigor a given migration needs, from lightest to heaviest: adding a nullable column with no default needs only a CI up/down test and a row-count check, skip the staging rehearsal. Adding NOT NULL with a backfill, or a type change, or a unique/check constraint needs full CI plus targeted integrity assertions (null-check, violation scan, value-fidelity check) plus a rehearsal if the table is large. Dropping a column/table needs confirmation of zero live readers (L5's contract-phase discipline) plus a rehearsal if there's any doubt at all.

**Prove it:** A CI migration-test job (apply up, snapshot, run integrity assertions, apply down, assert schema matches the pre-migration baseline, re-apply up, re-run assertions) wired to run on every PR touching the migrations directory, paired with a staging rehearsal runbook (prep, rehearse, evaluate against explicit go/no-go thresholds for duration/lock-type/replication-lag, sign-off) for any migration touching a table over roughly a million rows.

---

## Level 9 — The Cutover: Dual Writes, Shadow Reads, and the Flip

**Capability:** Design a dual-write/shadow-read cutover with a real revert path.

**Concepts in this level's cluster:** dual writes and shadow verification; cutover and feature-flag gating.

### Teaching

You've expanded the schema, backfilled it, maybe used an online tool to do it without locking anything. Everything *looks* done. Don't just start reading from the new shape tomorrow — this is the point in the migration where the most expensive outages happen, because it's exactly where you stop trusting a system you've operated for years and start trusting one you finished backfilling nine minutes ago.

The fix mirrors how banks migrate you to a new account number: they don't close the old one and open the new one in the same transaction. They run both in parallel, deposit and withdraw from both, watch balances agree, and only then tell you to use the new one — with the old one still reachable in case something's wrong. A **cutover** has four strictly sequential phases, and skipping one is how "the backfill looked clean" turns into "we served wrong data for six hours."

**Phase 1 — Dual write**: every write goes to old and new; reads still come from old. This has to start before shadow reads can happen, because you can't compare something that isn't being kept current. The single biggest way dual-write fails is a write path nobody remembered — an admin console, a batch job, a support-tooling script hitting the old table directly. Before writing a line of dual-write code, grep for *every* writer of the table. Wrap both writes in the same transaction where possible, so a failure on the new-path write rolls back the old-path write too — you never want to commit a state where old and new disagree because one succeeded and the other didn't.

**Phase 2 — Shadow read**: reads still come from old, but on a sampled or full percentage of requests you *also* fetch from new, diff the two, emit a metric, and **discard** the new result. You're scoring accuracy, not using the answer. Two details matter more than the happy path: shadow-read errors must never become user-facing errors (wrap the new-path fetch so an exception there is a metric, not a 500 — the entire point of this phase is being allowed to discover the new path throws on some input class without anyone but you noticing); and the diff has to be *semantic*, not textual — decide up front what "matches" means (NULL vs empty string, normalization rules) or you'll drown in false-positive noise and stop trusting the metric. Run this phase long enough to cover real traffic shape — weekday/weekend, peak/trough, month-end batch jobs — a shadow phase that only runs on a quiet Tuesday afternoon hasn't tested anything.

Before flipping, close the gap between the backfill's snapshot and when dual writes actually started — rows written in that window may be missing or stale in the new table, and this is a five-minute reconciliation step people skip and then can't explain small persistent mismatches later.

**Phase 3 — Flag-gated flip**: reads switch to new, gated behind a feature flag you can flip back in milliseconds — not a code deploy you'd have to redo. Dual writes **stay on** as the safety net through this entire phase. Define go/no-go criteria *before* looking at the dashboard, not after you've seen a number and are tempted to rationalize it: a common shape is shadow mismatch rate under some tight threshold (e.g. 0.01%) with every mismatch triaged and understood, new-path error rate at or below the old path's baseline, new-path latency within an agreed margin, and zero known backfill/dual-write gaps. Ramp gradually — internal traffic, then 1%, 10%, 50%, 100%, holding hours at each step, not seconds, because a bad p99 doesn't show up in the first thirty requests.

Two genuinely different risks are being managed across these phases, and conflating them is the most common design mistake: **correctness risk** (does the new path produce the same answer for every row, including edge cases the backfill didn't anticipate?) is what shadow reads catch, before any user sees a wrong answer. **Operational risk** (does the new path hold up under production load, latency budgets, failure modes?) is what the ramped flag flip catches, before it's irreversible. Dual writes address neither directly — they're the mechanism keeping the two datasets converged long enough for the other two techniques to do their job.

**Phase 4 — Contract**: once the flip has held at 100% for an agreed soak window (a week is a common default, long enough for a weekly batch job to touch every row) with zero reverts, stop writing the old path and hand off to L5's contract phase to drop it.

**Prove it:** A written cutover plan naming the dual-write start time and every audited writer, the shadow-read diff metric and its precise match definition, explicit flag-flip go/no-go criteria that must hold for a defined number of consecutive days before ramping, a staged ramp schedule with minimum soak time per step, and — the part that matters most at 2am — a named, pre-tested instant-revert switch (which flag, which owner, what "revert" concretely does to both the read and write paths).

---

## Level 10 — The Architect: Governing Migrations Across an Org

**Capability:** Set org-level migration policy/tooling that scales beyond one team.

**Concepts in this level's cluster:** org-level migration governance.

### Teaching

Everything through L9 assumed a single team, a single service, one engineer who understood the whole blast radius of a change. That assumption dies at roughly 15–20 engineers or 5–6 services sharing infrastructure. Past that point the question stops being "is this migration safe" and becomes "how do we make it structurally hard for an unsafe migration to reach production, without slowing every team down to the pace of the most cautious reviewer." This is the shift from craft to governance — a senior engineer writes a good migration; a staff engineer designs the system that makes a bad one statistically improbable, at scale, without personally inspecting every construction site.

Three forces converge as an org grows, each independently breaking the "just trust the engineer" model. **Blast radius decouples from authorship** — a migration on `orders` written by Payments can lock a table that Fulfillment, Analytics, and a nightly ETL job all depend on, and the author may not know those consumers exist; tribal knowledge doesn't scale past the handful of people who lived through the last incident. **Review quality becomes bimodal** — some engineers have internalized L2/L5/L7 as instinct, others are three weeks in and don't know their engine's version-specific ALTER behavior; without structure, migration safety becomes a coin flip dressed up as engineering judgment. **Nobody owns the shared tables** — a central `users` table or a legacy `orders` table that three teams write to is everyone's and therefore no one's, and migrations against it are where the worst incidents happen because the author reasons about their own use case and nobody reasons about the other consumers.

A worked incident makes this concrete: Team Growth adds a textbook-correct, online-built index on `users.last_active_at`. By every earlier lesson's standard, this is safe. What they don't know: Team Billing runs a nightly full-table-scan reconciliation job between 1am and 3am, and the index build — though lock-safe — briefly doubles write amplification, colliding with Billing's job and timing it out. Nothing here was a technical mistake — the failure was purely organizational: no mechanism existed for Growth to know Billing depended on that table's I/O profile at that hour, or for Billing to have a say before it shipped. "The migration was technically correct" and "was this migration safe to ship" are different questions, and closing that gap is exactly what governance is for.

Governance builds in layers, each depending on the one below existing first. **(1) A migration inventory** — a central, queryable index of which migrations touched which tables, service, author, timestamp — because you cannot govern what you cannot see; without it, "who else touched `users` in 90 days" takes an afternoon of Slack archaeology, with it, it's a query. **(2) Risk tiers based on mechanically detectable signals, not size or author.** A one-line NOT NULL-with-no-default migration on a 200M-row table is high risk; a 40-line migration adding three unused tables is low risk. A workable three-tier shape: **Low** (additive, single-team-owned table, no rewrite) needs one code reviewer, no delay. **Medium** (type change, moderate-size backfill, 2+ consumer teams) needs standard review plus async sign-off from a migration-literate reviewer, with an SLA. **High** (shared/frozen table, drop/rename, no known-safe online path) needs synchronous review with the table owner, a scheduled rehearsal, and a documented rollback plan, with real advance notice.

**(3) A shared-table ownership model**, one of three modes assigned per table and written down: *single owning team, others are guests* (works when one team is clearly primary); *joint council*, a standing rep-per-team group (works for genuinely shared infrastructure like `users` or `feature_flags`); *frozen, platform-team-only* (a deliberate bottleneck for legacy tables that have already caused an incident). An unwritten ownership model degrades into "everyone's table, no one's table" the moment someone new joins — and modes aren't permanent; a table that stabilizes should graduate back out of Frozen, or the platform team ends up doing everyone's migrations forever.

**(4) The review process as a gate, not a suggestion** — CODEOWNERS/CI enforcement requiring sign-off from the relevant owner/council for medium+ tier migrations, with a genuinely fast async path for low-tier so people don't route around a process that's too heavy (the single biggest governance failure mode). Staff the "migration-literate reviewer" as a rotation of several senior engineers, not one named DBA — a single person is both a bottleneck past a few dozen engineers and a single point of knowledge failure if they leave; rotation also spreads the underlying knowledge and naturally surfaces "nobody told me this table was shared" gaps, since a reviewer from a different team asks questions the requester's own team wouldn't think to.

**(5) Instrumentation** — track tier distribution (a healthy org sees most migrations land Low), median time-to-merge per tier against SLA, and migration-attributable incidents split into "process was followed and still failed" (a checklist gap) versus "process was skipped" (an enforcement gap) — these get different fixes. **(6) A pre-agreed escalation path** — who has authority to kill a bad migration in production (the database on-call, independent of who authored the migration — never gated on the author's approval, since they might be asleep or panicking), the specific kill mechanism per tool (`pg_cancel_backend`, `gh-ost -kill`, manual trigger cleanup for pt-osc), and a mandatory postmortem for any killed High-tier migration that feeds back into recalibrating the tiers. **(7) Invest in a self-service platform last** — only once you've run the manual process long enough to know exactly which mistakes recur and which checks a human is doing by rote; building the tool before living through incidents means encoding guesses instead of real failure modes.

The governance doc itself should be short enough to read in ten minutes and specific enough to enforce in CI — every item in its checklist traces back to an earlier level in this course (lock behavior to L2, reversibility to L3, N-1/N+1 to L4, expand-contract to L5, backfill discipline to L6, rehearsal to L8). Governance isn't new knowledge; it's packaging the earlier lessons into something an org runs without every engineer having independently absorbed the whole course.

**Prove it:** A published, CI-enforced migration governance document for a real org — risk tiers with auto-detected signals and required sign-off/SLA per tier, a shared-table ownership registry (mode + owner per table), a required review checklist tying each item back to a specific earlier level, an escalation path naming kill authority and mechanism per tool, and a self-service tooling roadmap phased to follow (not precede) a few months of lived process.

---

## Glossary

- **Migration** — a single, immutable, version-controlled file describing one schema change, reviewed and merged like application code.
- **Migrations-as-versioned-code** — treating schema changes as checked-in, ordered, reviewed artifacts rather than ad hoc commands run against a live database.
- **Migration-history table** (`schema_migrations` / `flyway_schema_history` / `django_migrations` / `alembic_version`) — a table inside the target database recording which migrations have actually been applied there, independent of what exists in git.
- **Idempotent apply** — the property that re-invoking the migration runner repeatedly is safe because it checks history before acting, distinct from the underlying DDL statements being safe to re-run.
- **Checksum / drift detection** — a hash of a migration file stored at apply time, used to detect if the file was edited after the fact instead of superseded by a new migration.
- **DDL (Data Definition Language)** — the subset of SQL that changes structure (`CREATE`, `ALTER`, `DROP`) rather than data.
- **Schema drift** — the state where a database's actual structure has diverged from what its migration history claims, almost always from a manual, unversioned change slipping in outside the migration flow.
- **DDL lock (ACCESS EXCLUSIVE / metadata lock)** — the lock a database takes while applying a schema change; an ACCESS EXCLUSIVE (Postgres) or full table lock blocks all reads/writes for the duration, while a metadata-only lock is brief.
- **Table rewrite** — a DDL operation requiring the database to rebuild a table's physical storage, slow and proportional to table size.
- **Metadata-only change** — a DDL operation that only updates the catalog, fast regardless of table size.
- **Lock queue pileup** — the failure mode where a pending lock request blocks not only its own operation but every subsequent compatible request behind it, turning a millisecond change into a full outage.
- **Binary coercible** — a Postgres type change whose new on-disk representation is identical to the old one, allowing it to skip a rewrite.
- **Forward migration / down migration** — the "up" script applying a change, and the script intended to reverse it; not every up has a down that can fully restore lost data.
- **Reversible / irreversible (destructive) operation** — a change whose down migration restores both schema and data to their pre-migration state, versus one that discards information no SQL statement can reconstruct without a separate backup.
- **Point of no return** — the moment after which rolling back is no longer safe or possible, even if a down.sql technically exists — often the moment dependent code ships, not the destructive migration itself.
- **Roll back / roll forward** — reverting via the down migration, versus fixing a problem by writing and deploying a new forward migration.
- **Archive/snapshot table** — a table preserving data a destructive migration is about to remove, enabling a genuine (not cosmetic) restore.
- **Round-trip test** — running up then down against representative data and confirming the result matches the pre-migration state.
- **N-1/N+1 compatibility** — the requirement that both the previous and next code version function correctly against whichever schema version happens to be live during a rolling deploy.
- **Dual-schema-tolerant code** — application code written to operate correctly against more than one schema shape at once.
- **Compatibility matrix** — the 2×2 table of {old, new} code crossed with {old, new} schema, marked for what actually happens in each cell, used to prove a change is safe to decouple.
- **Expand-contract pattern (parallel change)** — splitting a breaking schema change into an additive expand phase, a data/read migrate phase, and a destructive contract phase, each independently deployable and reversible until the last step.
- **Additive schema change** — a change that only adds structure without altering or removing anything existing, making it inherently backward-compatible.
- **Backfill** — a data migration populating or transforming existing rows to match a new schema shape, run as its own batched, throttled, checkpointed phase separate from the DDL.
- **Batch / throttle** — a bounded slice of rows processed in one short transaction; a deliberate pause between batches bounding load on the database.
- **Checkpointed batch job** — a long-running job that persists its progress so it can resume from where it left off after a crash instead of restarting from scratch.
- **Cursor/keyset pagination** — paginating by an indexed value rather than a row-count offset, staying fast regardless of progress; contrasted with OFFSET pagination's quadratic slowdown.
- **Online schema change** — any technique for altering a table's schema while it remains readable and writable by production traffic.
- **Native online DDL** — schema-change support built into the engine itself avoiding long blocking locks for specific operations.
- **gh-ost** — GitHub's online MySQL schema migration tool; copies data into a shadow table via binlog-tailing rather than triggers, cutting over atomically.
- **pt-online-schema-change (pt-osc)** — Percona's MySQL online schema-change tool; uses triggers to keep a shadow table synced with live writes, then swaps it in.
- **Migration rehearsal** — a dry run of a migration against production-shaped (and ideally production-scale) data, catching lock duration, performance, and correctness issues before prod.
- **Data-integrity assertions** — explicit, automated checks (row counts, null checks, orphan checks, constraint-violation scans, value-fidelity checks) verifying a migration produced the intended data state, not just that it ran without erroring.
- **Dual write** — writing every change to both the old and new data path simultaneously during a transition, so the new path accumulates real data before anything reads from it exclusively.
- **Shadow read** — reading from both paths and comparing results, without serving the shadow result, to verify the new path before cutting over.
- **Feature flag gating** — wrapping the final cutover behind a flag so the flip can be toggled instantly without a deploy, and reverted just as instantly.
- **Ramp / staged rollout** — increasing the percentage of traffic on the new path gradually rather than all at once, to bound blast radius.
- **Instant-revert switch** — the specific, pre-tested action (usually a flag flip) that undoes a cutover without a deploy or data loss.
- **Soak window** — the minimum duration a change must run at full traffic, under real variability, before being considered validated.
- **Cutover** — the moment a system fully switches from an old data path/schema to a new one, the culmination of an expand-contract or dual-write sequence.
- **Zero-downtime migration** — a schema or data migration executed such that the application remains fully available throughout.
- **Org-level migration governance** — the combination of risk tiering, review process, ownership model, and tooling investment making migration safety a property of the system rather than of whichever individual is involved in a given PR.
- **Shared-table ownership model** — the explicit assignment of a governance mode (single owner, joint council, frozen/platform-only) to any table with more than one consuming team.
- **Risk tier** — a classification applied to a migration based on mechanically detectable signals (lock behavior, table sharing, row counts, reversibility) determining required review depth.
- **Escalation path** — the pre-agreed sequence of detection, kill authority, kill mechanism, and notification governing what happens when a migration goes wrong in production.
