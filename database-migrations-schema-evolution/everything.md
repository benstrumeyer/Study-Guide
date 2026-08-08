Database Migrations Schema Evolution. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/high-level-lesson.md)
5. [What A Migration Actually Is](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/lessons/L01-what-a-migration-actually-is.md)
6. [Reading The Lock Behind The Alter](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/lessons/L02-reading-the-lock-behind-the-alter.md)
7. [Writing Migrations You Can Undo](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/lessons/L03-writing-migrations-you-can-undo.md)
8. [Decoupling Deploy From Migrate](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/lessons/L04-decoupling-deploy-from-migrate.md)
9. [The Expand Contract Pattern](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/lessons/L05-the-expand-contract-pattern.md)
10. [Backfills Moving Data Safely](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/lessons/L06-backfills-moving-data-safely.md)
11. [Choosing Online Schema Change Mechanism](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/lessons/L07-choosing-online-schema-change-mechanism.md)
12. [Testing Migrations Like Production Code](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/lessons/L08-testing-migrations-like-production-code.md)
13. [The Cutover Dual Writes Shadow Reads](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/lessons/L09-the-cutover-dual-writes-shadow-reads.md)
14. [Governing Migrations Across An Org](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/lessons/L10-governing-migrations-across-an-org.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/dictionary.md)
18. [Design](https://github.com/benstrumeyer/Study-Guide/blob/main/database-migrations-schema-evolution/_design.md)


Part 1. Index.

Database Migrations & Schema Evolution.

A 10 lesson study guide on shipping schema changes to a live, production database without downtime or data loss. It covers the expand contract pattern, deploy/migrate decoupling, online schema change tooling, resumable backfills, and the cutover mechanics (dual writes, shadow reads, feature flag flips) that make a migration safely reversible right up to the point of no return. The final lesson zooms out to org level migration governance across teams sharing a database.

Map.
Rubric, self assessment across 12 skill dimensions, from writing a single reversible migration to setting org wide migration policy.
Concepts, the concept ladder from "what a migration is" to "governing migrations across an org."
Dictionary, every term used across the lessons, defined.

Lessons.
L01 What a Migration Actually Is
L02 Reading the Lock Behind the ALTER
L03 Writing Migrations You Can Actually Undo
L04 Decoupling Deploy From Migrate
L05 The Expand Contract Pattern
L06 Backfills: Moving Data Without Melting the Database
L07 Choosing Your Online Schema Change Mechanism
L08 Testing Migrations Like Production Code
L09 The Cutover: Dual Writes, Shadow Reads, and the Flip
L10 The Architect: Governing Migrations Across an Org


Part 2. Rubric.

Rubric.

Rate yourself 1 10 on each dimension. Level anchors describe what that range of skill looks like in practice.


Part 3. Concepts.

Concept Ladder.

The route up, one rung at a time.
Migrations as versioned code, Schema changes stop being ad hoc ALTER statements typed into a console and become checked in, ordered files, tracked against a history table so every environment knows exactly which changes it has applied.
DDL locking and blocking risk, Not all schema changes cost the same: some are metadata only, others rewrite the whole table and hold a lock that blocks reads or writes for the duration. Knowing which is which per engine is what keeps a routine ALTER from taking down a live service.
Forward vs. reversible migrations, Every forward migration should have a matching "down" migration, but not everything can actually be undone, dropped columns and lost data don't come back, so reversibility has to be evaluated operation by operation.
Rollback strategy and the point of no return, Once a migration is irreversible, "rollback" stops being an option and "roll forward" becomes the only path, the skill is recognizing exactly where that line sits before you cross it.
Deploy migrate decoupling, Application deploys and schema migrations are two independent axes, not one atomic event. There's a window where old code and new code both have to work against whatever schema is currently live (N 1/N+1 compatibility).
Expand contract pattern, Instead of one risky cutover, a breaking schema change is spread across three independently deployable steps: expand (add, additive only), migrate (move data, switch reads), and contract (remove the old, now unused shape).
Backfills as a separate phase, Moving existing data into a new shape is its own operation, distinct from the schema change itself, and needs to run as a batched, throttled, checkpointed job so it doesn't overload the database or die un resumably mid run.
Online schema change tooling, For large tables, the choice isn't just "run the ALTER", it's deciding between an engine's native online DDL, a trigger/shadow table tool like gh ost or pt osc, or handling it entirely at the application level via expand contract.
Migration testing and rehearsal, A migration is production code and deserves the same rigor: CI gates that apply it, assert data integrity, and reverse it, plus a rehearsal run against production shaped data before it ever touches prod.
Dual writes and shadow verification, Before fully committing to a new schema or data path, write to both the old and new paths simultaneously and compare reads between them to prove the new path is correct without betting the system on it.
Cutover and feature flag gating, The final flip from old to new is gated behind a flag with a defined, instant revert switch, so cutover becomes a monitored, reversible event rather than a one way leap.
Org level migration governance, At scale, individual discipline isn't enough, an org needs a review process, clear ownership of shared tables, cross team coordination norms, and tooling investment so safe migrations are the default, not the exception.


Part 4. High Level Lesson.

Database Migrations & Schema Evolution, A Complete Mini Course.

Database schemas change constantly, but the databases holding them are live, in production, serving real traffic while the change happens. This course teaches you how to move a schema forward, safely, reversibly where possible, and at any scale from a solo side project to an org with dozens of teams sharing tables, without taking the system down. By Level 10 you'll be able to: write a real reversible migration, predict whether any given ALTER will lock a live table, design code that survives the gap between "schema changed" and "every server got the memo," split a risky change into safe stages, move existing data without melting the database, pick the right tool for a large table schema change, test a migration like it's production code, cut over live traffic from an old data shape to a new one with an instant undo switch, and set up the review process that makes all of this the default behavior of an entire engineering org.

The ten levels build on each other in a strict arc: L1, L2 give you the vocabulary and the core danger (locks). L3, L4 teach you to think about reversibility and about the fact that code deploys and schema migrations are two separate, out of sync timelines. L5, L6 give you the master pattern (expand contract) and the mechanics of moving data safely within it. L7 teaches you to choose the right tool for large tables. L8 makes all of this testable. L9 covers the highest stakes moment, the actual cutover of live traffic. L10 scales the whole discipline from one engineer's judgment to an organization's guardrails.

How to use this lesson.

Read top to bottom once, in order, each level assumes the previous one. Then use it as a reference: when you're about to write a migration, jump to the level that matches what you're doing (routine add column? L1, L2. Renaming something live? L5. Touching millions of rows? L6. Migrating traffic to a new shape? L9). Ask questions out loud as you go, this is designed for spoken back and forth.

The 10 Level Map.

Level 1, Migrations as Versioned Code.

Capability: Write a versioned, reversible migration file for a routine change without help.

Concepts in this level's cluster: migrations as versioned code; the migration history table; ordering and idempotent apply.

Teaching.

The problem L1 solves: a team deploying to a dozen environments needs to agree on what the schema currently looks like and move it forward without stepping on each other. The naive answer, SSH in, run, works exactly once, on exactly one database, remembered by exactly one person. It leaves zero trace, doesn't propagate to staging or CI, and six months later nobody can say with confidence what shape a given column is in on prod.

Migrations as versioned code is the fix: schema changes stop being commands you run and become artifacts you ship, a plain file (usually SQL, sometimes a DSL that compiles to SQL, as in Rails, Django, or Prisma), checked into the same git repo as your application code, reviewed through a PR like any other code change, and, crucially, immutable once merged. If you need to change your mind, you write a new migration; you never edit an already shipped one. This is the single most load bearing convention in the whole guide, and the one people break most often.

The second mechanism is the migration history table, schema migrations (Rails, golang migrate), flyway schema history, django migrations, alembic version (which, notably, stores only a single current head pointer rather than a full log, a real design tradeoff of audit history for simplicity). This table lives inside each target database and records which migrations have run against that specific instance. It matters because your dev laptop, staging, and prod are, at any given moment, honestly at different points in migration history, dev might have version 8 not yet merged, staging stuck at 6, prod at 7. None of these are wrong; each is an accurate record for that database. A single global "current version" flag couldn't represent this truthfully.

The third mechanism is ordering and idempotent apply. Migration files carry a strictly increasing identifier (zero padded integer or timestamp) so "apply migrations" has one unambiguous meaning: run every file whose identifier is greater than the highest one recorded in the history table, ascending. The runner's loop is: read pending files, read applied versions from the history table, run whichever are missing, record each as it succeeds. Be precise about what's idempotent here: the raw SQL usually is not idempotent ( errors the second time you run it), it's the orchestration around it that's idempotent, because the runner checks history before acting. Invoke the runner five times in a row; the first applies pending work, the rest see nothing pending and exit cleanly. This same pattern, idempotent orchestration around non idempotent statements, recurs in backfills (L6) and dual writes (L9).

One engine wrinkle worth knowing early: Postgres and SQL Server support transactional DDL (a migration can be wrapped in BEGIN/COMMIT and rolled back cleanly on failure); MySQL does not, DDL implicitly commits, so a migration failing on statement two leaves statement one permanently applied with no history row to explain it. This is why the history table often stores a checksum of the file's contents at apply time: if someone edits an already applied migration in place instead of writing a new one, the next environment to apply it detects a checksum mismatch and refuses, catching the single most common way teams quietly corrupt their own history.

Prove it: A migration file  alongside its predecessors in the repo, paired with the schema migrations table showing version/name/applied at/checksum rows, and a CLI transcript showing applying the pending file once and then reporting "no change" on every subsequent run.

Level 2, Reading the Lock Behind the ALTER.

Capability: Predict which DDL operations will lock/block a live table on a given engine.

Concepts in this level's cluster: DDL locking and blocking risk; table rewrite vs metadata change; engine specific lock semantics.

Teaching.

Every looks the same until the day it isn't. Two independent questions determine what actually happens: does the statement rewrite the table's physical bytes, or just edit the catalog entry describing it? And what lock does it need, and who's already holding a conflicting one? A metadata only change (updating the catalog) can run in microseconds against a billion row table. A table rewrite scales with table size and I/O, the identical SQL that takes 3 seconds in dev can take 3 hours in prod.

The lock question is the more dangerous one because it's invisible until you know to look. Postgres uses for most forms, the strongest lock, incompatible even with a plain SELECT. MySQL/InnoDB uses a metadata lock (MDL) plus an "algorithm" (INSTANT, INPLACE, COPY) that governs whether concurrent DML is allowed. Critically: a lock free algorithm does not mean a lock free operation, even INSTANT briefly needs an exclusive MDL to flip the catalog, and that brief acquisition queues behind anything already holding a lock on the table.

Here's the mechanism that actually causes outages, and it's worth internalizing as a trace: a reporting job opens a transaction and holds a read lock on orders. Thirty eight minutes later your deploy fires a metadata only that would take 2ms if granted, but it queues behind the reporting job's lock. Every request that arrives after the ALTER's queued request also queues, because lock grants are handled roughly in arrival order. The table is now frozen from the app's point of view. Three and a half minutes later the reporting job finishes, the ALTER runs in 2ms, and the queue drains in a burst. The ALTER wasn't the outage. The wait for the ALTER was the outage, and a genuinely instant operation caused it.

Why the two engines diverge: Postgres historically favored "always correct, sometimes slow", many ALTER forms defaulted to full rewrite under until specific fast paths were added release by release (PG11's fast being the big one). MySQL built a general online DDL framework since 5.6, expanding what qualifies for INSTANT/ almost every release (8.0.12 added instant ADD COLUMN; 8.0.29 added instant DROP/RENAME COLUMN). The upshot: lock risk is a property of (engine, version, exact clause shape, data), not of the SQL text, the same statement can be instant on one version and a multi hour rebuild on another. Managed engines (Aurora) push more operations into fast paths but don't change the underlying lock wait mechanism.

Key classification results worth internalizing (verify against your actual production version, don't extrapolate): on Postgres, nullable no default is always cheap; is cheap on PG11+ but a full rewrite on ≤PG10, and a volatile default (like gen random uuid) forces a rewrite regardless of version because each row needs a distinct materialized value. is a full rewrite unless the new type is binary coercible to the old (widening varchar, varchar and text). is cheap lock but defers disk cost (marks dead in catalog; bytes persist until vacuum). On MySQL, is INSTANT on 8.0.12+ but a full rebuild on older versions; didn't get INSTANT until 8.0.29, a sharp trap for anyone Postgres trained, since Postgres has been metadata only for drops for decades. type changes are usually COPY, a full shadow table build plus atomic rename.

One more Postgres specific pattern worth knowing cold: adding directly forces a full table scan under. The safe two step alternative is (instant, no scan) followed by (scans the table but only needs a much weaker lock that doesn't block reads/writes).

The working discipline: classify the exact statement (not a paraphrase, literal types and defaults matter), pin the engine version, check for existing long running transactions on the target table (pg stat activity / information schema.innodb trx) before touching it, set a lock timeout/lock wait timeout so a stuck ALTER fails fast instead of queuing forever, and rehearse against a production shaped copy, because a quiet staging environment reveals neither rewrite duration nor queue pileup risk.

Prove it: An annotated lock risk table for Postgres and MySQL covering ADD COLUMN (plain, with constant default, with volatile default), ADD INDEX, ALTER TYPE, and DROP COLUMN, classified by lock held, whether it rewrites, and risk level for your actual production engine version, plus a worked trace of the lock queue pileup scenario applied to a real ticket.

Level 3, Writing Migrations You Can Actually Undo.

Capability: Write a tested, reversible up/down pair for routine changes unaided.

Concepts in this level's cluster: forward vs. reversible migrations; rollback strategy and the point of no return.

Teaching.

Every migration tool ships with up and down. Almost nobody tests the down. It sits there unexercised until the night a deploy goes sideways and someone runs it for the first time in production, discovering it either errors on line one, or "succeeds" while quietly failing to restore data anyone actually needed back.

Reversibility is a spectrum, not a boolean, and it breaks into three buckets. Fully reversible, no information loss: add/drop a nullable column with no data written, create/drop an index, create/drop a table before anything writes to it, up then down returns a byte for byte equivalent state. Structurally reversible, with a caveat: renaming a column, the down can rename it back, but only if nothing wrote to the new name in the interim, which in a live rolling deploy is never guaranteed (this is exactly the L4 problem). Widening a type is reversible in principle but fails or truncates if any value now exceeds the old range. Not reversible, full stop, TRUNCATE, any destructive UPDATE. No SQL statement reconstructs data you didn't preserve. A "down migration" that just re adds a dropped column with the same name is not an undo, it's an empty column wearing the old column's name, and it will run without error, giving false confidence.

The critical distinction that separates bucket 3 from the others: reversibility of the schema and reversibility of the system are different things. Once application code has deployed that depends on the new schema, reads a new column, expects a new constraint, rolling the schema back breaks the running app even if the down.sql itself executes cleanly without error. This is the point of no return: the specific moment after which "roll back" stops being a real option regardless of what the SQL says. It isn't always the destructive migration itself, it can be earlier, the moment dependent code ships.

This gives you two genuinely different incident response strategies. Roll back (run the down migration) is fast but only safe for genuinely reversible operations, before dependent code makes it unsafe. Roll forward (write a new forward migration that fixes the problem) is slower to author under pressure but is the only option once you've crossed the point of no return, and often the safer choice even before that point, since it avoids reasoning about what got written to the new schema in the meantime. A mature practice defaults to roll forward as primary incident response and treats rollback as a narrow, pre verified exception.

When an operation truly can't be undone, you can still make it recoverable, which is the honest ceiling for anything in bucket 3. Three techniques: an archive table ( before the destructive step, cheap, one off snapshot); soft delete first, hard delete later (flip a deleted at flag or move rows to a shadow table, physically destroy only after a retention window with no complaints, this is expand contract's shape applied at the code level); or relying on existing durability, point in time recovery, WAL backups, CDC streams, but verify the retention window actually covers your migration's risk window before counting on it.

Recognizable failure patterns: "the Phantom Restore" (a cosmetic down.sql that restores shape but not data, discovered only when a rollback happens weeks later and support tickets start asking where data went); "the Orphaned Write" (a rename's down restores the old name, stranding data written under the new name during the gap); "the Late Discovery" (a column with "no readers" turns out to have a monthly reporting job that hadn't fired yet, survivable if you archived first, catastrophic if not).

Prove it: An up.sql/down.sql pair for a genuinely destructive change (e.g., dropping a deprecated column after confirming zero readers) that archives data before destroying it, documents exactly what the down does and doesn't restore, and is validated by a CI round trip test that runs up becomes seed data becomes snapshot becomes down becomes diff against the pre migration snapshot (not just "no error thrown").

Level 4, Decoupling Deploy From Migrate.

Capability: Design a deploy/migrate compatibility window (N 1/N+1) for a breaking schema change.

Concepts in this level's cluster: deploy migrate decoupling.

Teaching.

You have two independent levers: code and schema. They get talked about as one unit because they land in the same PR, but in production they are never one lever. The migration runs as its own step with its own duration; the code deploy runs as its own rolling process with its own duration. Nothing forces these timelines to align, and at any real scale (more than one pod, more than one region) they can't align, because "the deploy finished" for a rolling deploy means every last instance is on new code, and that's never a single instant.

So the actual question isn't "how do I make deploy and migrate atomic", you can't, and chasing that leads to permanent maintenance windows. The question is: given that old code and new code will both run against whatever schema exists at any given moment, which of the four combinations (old code no old schema, old code no new schema, new code no old schema, new code no new schema) are you willing to guarantee work, and which have you just never checked?

"Old code keeps running longer than you think" in more places than people assume: rolling/canary pods (minutes), autoscaling groups (a fresh instance from a stale AMI can resurrect old code hours later), background workers on a slower deploy cadence, read replicas lagging DDL replication, multi region deployments, and long lived external clients (mobile apps, third party integrations) you don't control the update cadence of at all.

The vocabulary, borrowed from API versioning: N+1 compatibility means old code must not break when the schema has already migrated forward. N 1 compatibility means new code must not break if it reaches the database before the migration has finished everywhere (a lagging replica, an un migrated region, a rollback that reverted code but not schema). Code satisfying both is dual schema tolerant: it reads defensively (falls back when a new column is absent/null), writes redundantly during the transition (dual writes old and new shapes), and gates reliance on the new shape behind a feature flag rather than the code deploy itself.

Not every change type is additive by default, this classification determines everything downstream. Adding a nullable column, a new table, or an index (built online) are additive: old code simply never references the new thing, so it's invisible to it. Renaming, changing a column's type, adding NOT NULL, or dropping something are not additive by default, old code's queries hard fail or new inserts get rejected. Anything in that second group needs an expand first rewrite (L5) before it's safe to decouple.

Walk through a real worked comparison: naively renaming email to email address in one migration fails 2 of 4 compatibility matrix cells, in both directions, there's no ordering of migrate then deploy or deploy then migrate that avoids an outage window, because the two failing cells sit on opposite sides of whichever order you pick. Compare that to the expand only version: add email address as a nullable column, have new code dual write both and coalesce read; now 3 of 4 cells pass, and the one remaining failure (new code reaching the database before the migration commits) is a single, one directional ordering dependency you enforce mechanically (a CI gate: "deploy depends on migration success") rather than an unenforceable timing coincidence you have to hope works out. That's the actual, measurable value expand contract buys you: it turns a timing problem into an ordering dependency.

The workflow: name the end state, work backward to the smallest additive first step; write code that tolerates schema before and after that step, gated by something flippable without a redeploy; enumerate all four matrix cells explicitly and don't skip the "crossed" ones nobody tests by default; fix any failing cell; sequence the release (migrate, confirm by querying the schema, not by trusting exit codes, then deploy); verify old code is actually gone (a runtime signal, not just "the pipeline says 100%") before relying on universal understanding of the new schema; only then schedule the destructive follow up as its own separate deploy/migrate pair.

Prove it: A written 2 no 2 compatibility matrix for a real breaking change (e.g., a column rename), tracing what actually happens in each of the four cells for both the naive single step attempt and the expand only alternative, with the remaining failure cell converted into an enforced CI ordering gate rather than an unverified assumption.

Level 5, The Expand Contract Pattern.

Capability: Execute a full expand contract sequence across multiple deploys.

Concepts in this level's cluster: expand contract pattern.

Teaching.

This is the master pattern the whole guide has been building toward. You need to rename user email to email. If you could stop the universe, do it, and restart, two minutes. You can't. Your app has multiple instances rolling out gradually, your database is serving live traffic, and every running process has the old column name compiled in until the rollout finishes. Rename in one migration and deploy the matching code in the same release, and there's a window, seconds to minutes, where old code expecting user email hits a schema that no longer has it. Every request during that window throws.

Expand contract (also called parallel change) refuses to let a single atomic move both change the schema and require code to match instantly. Instead it spreads the change across three independently deployable, independently revertible steps: expand (add the new thing alongside the old, nothing removed, old code untouched), migrate (move the data, flip the code to read/write the new thing, old thing still present as a safety net), contract (once confident, remove the old thing).

The core insight: a schema change and a code change are two different kinds of risk, and expand contract refuses to let you take both at once. By making the schema a strict superset during the transition, both old and new shapes existing simultaneously, you remove the "must happen at the same instant" requirement entirely. Old code uses the old shape, new code uses the new one, neither breaks. You're trading "one risky instant" for "a longer but safe window," which is almost always the right trade for a system serving live traffic.

Mechanically, for a rename: Expand adds email nullable (metadata only, doesn't touch user email), ships code that dual writes every write to both columns while reads still come from user email. This deploy is a no op from the user's perspective, and if you need to roll it back, you just drop an unused column, no data loss, no user impact. Migrate backfills email for pre existing rows (L6's discipline), verifies equivalence (a shadow read comparison, L9's discipline), then flips application reads to email, while still dual writing to user email as the instant revert path. This deploy is where the actual behavior change happens, and it's reversible: revert the read flip and you're back reading user email, which is still current because you never stopped writing it. Contract stops writing user email (a code deploy, checked for zero remaining readers via grep and query log audit across a full business cycle, not just a quick look), then, in a later, separate migration, drops the column. This is the one way door, saved for last precisely because the first two phases have already proven themselves in production.

Why three separate deploys and not fewer: the value scales with blast radius. A shared, high traffic, multi team table warrants independently deployable, independently revertible steps because getting the migrate step wrong (bad backfill, wrong read flip) is expensive, and separating steps means when something breaks you know exactly which deploy caused it and can revert that one without dragging unrelated work down with it.

The pattern generalizes far beyond renames: changing a column's type (add new typed column, dual write, backfill, switch reads, drop old); splitting one table into two; changing a foreign key's target; tightening a constraint like NOT NULL (backfill defaults first, verify zero violators, add the constraint as its own contract like step). The specific "old thing / new thing" changes, but additive first becomes verify in the middle becomes destructive last is the same lifecycle every time.

Prove it: Three separate migration+code PRs for a real rename or type change, Expand (additive migration + dual write code), Migrate (backfill script + read flip PR, with a defined bake time), Contract (stop writing code deploy followed by a separate DROP COLUMN migration), each independently shippable and independently revertible, with a tracked follow up ticket ensuring contract actually happens rather than leaving a permanent zombie column.

Level 6, Backfills: Moving Data Without Melting the Database.

Capability: Design and run a safe, resumable backfill on a large table.

Concepts in this level's cluster: backfills as a separate phase.

Teaching.

L5 taught you to add the new column additively, milliseconds, nobody noticed. Now you have to actually fill it for 40 million existing rows. That's not a schema change anymore, it's a data change, and at scale those behave nothing alike. If you write it like a one off script, a single over the whole table, you're not running a migration, you're running a denial of service attack against your own database.

Why the naive single statement approach breaks: it opens one enormous transaction that holds row/page locks for the entire duration (minutes to hours), blocking writers and sometimes readers; it generates a massive burst of WAL/binlog traffic that can stall replication and blow out lag SLAs; it bloats or fragments the table; and, the sneaky part, it cannot be paused. If it's 80% done and something goes wrong, you either let it finish or roll back the entire transaction, and on some engines rollback of a huge transaction takes longer than the original write did. You waited two hours to end up where you started, except the table is now locked for a third hour undoing it.

The fix is the same idea that shows up everywhere in distributed systems: stop treating this as one big atomic operation and treat it as a stream of small, independent, retryable units of work. A backfill is a background job, not a migration step, it has its own lifecycle (start, pause, resume, monitor, finish) and should survive a crash the way any production job would. The mental model: the schema migration is instant and cheap; the backfill is slow and expensive; never confuse the two, and never let the backfill hold a lock the schema migration wouldn't need.

Batching decomposes one giant UPDATE into thousands of small transactions, each touching a bounded slice, typically 500 to 20,000 rows depending on row width and table hotness. Each batch selects a bounded range still needing work, updates just that range in its own short transaction, commits, records where it left off, sleeps briefly, and repeats. This turns one lock held for two hours into ten thousand locks each held for milliseconds.

You need a stable row selection strategy. Best for large tables with sequential/indexed PKs: primary key range walking, fast, uses the index, trivially resumable since the checkpoint is the last id. Simpler but riskier at scale: predicate based, gets slower as the backfill progresses unless you add a partial index, because the database has to skip an ever growing pile of done rows. For prioritizing recent data: cursor/keyset pagination on a timestamp. Avoid OFFSET based pagination entirely, it re scans and discards every row before the offset on every query, starting fast and going quadratically slower. This is the single most common rookie mistake in backfill scripts.

Batching controls lock duration but not lock frequency, you can still hammer the table with back to back batches and cause the same contention, just spread across more transactions. Throttling adds deliberate slack: a fixed sleep between batches is simplest; adaptive throttling checks a live signal (replica lag, active connections, CPU/IO) before each batch and backs off if unhealthy. Adaptive throttling earns its complexity on any table read from during business hours, or any backfill expected to run many hours, a fixed sleep tuned for 2am traffic will still hammer the database if the job is still running at 10am peak.

The job will be interrupted, deploy restarts, failovers, someone Ctrl+C ing it for an incident. Two properties make that moment safe. Idempotent batches: running the same batch twice must produce the same result as once, add a guard like so re running after a crash is a no op for already done rows. Persisted checkpoint: the "where did I leave off" state must live in the database, not in worker memory, ideally committed in the same transaction as the batch's data write so a crash between the two can never leave them inconsistent. On restart, the job just reads the checkpoint and resumes, no manual bookkeeping, no re running from row 1.

Finishing well means verifying, not just terminating cleanly: "the loop exited without error" is not the same claim as "every row got processed correctly." Rows inserted during the backfill by concurrent traffic can slip past a cursor that already moved beyond their range. Always run an explicit completeness query (e.g., returns 0) as a separate verification step before scheduling the contract phase, and decide explicitly whether new row application code already populates the new column going forward (ideal) or whether the backfill needs to periodically re sweep to catch a moving target.

Prove it: A written backfill design doc for a real table, naming the row selection strategy, batch size and throttle interval (justified by a staging measurement, not a guess), the checkpoint table schema and idempotency guard, the resume after crash behavior, and an explicit completeness check query that must return zero before the contract phase is allowed to touch anything.

Level 7, Choosing Your Online Schema Change Mechanism.

Capability: Choose correctly between native online DDL, a shadow table tool, or app level expand contract based on table size/engine/operation.

Concepts in this level's cluster: online schema change tooling.

Teaching.

Writing the is the easy five minutes. The hard question is what the specific engine actually does, on this specific table, under this specific load, when it executes that statement. There isn't one universal answer, there are three concentric rings, each more expensive than the last: native online DDL (the engine itself has a fast path, you just run the correctly flagged statement); trigger/shadow table tools like gh ost or pt online schema change (the native path can't do this operation online at this size, so an external tool builds a parallel copy, keeps it synced with live writes, and atomically swaps it in); and application level expand contract (the change isn't physical at all, it's semantic, no DDL tool, however clever, can automate "the meaning of this data is changing while it's in use"; you spread it across deploys yourself, per L5).

Every operation falls into one of four categories. Category A, metadata only: adding a nullable column with no default, dropping a column, renaming, cheapest possible, milliseconds regardless of size, if the engine version actually implements it that way for that exact case. Category B, in place rebuild: adding a secondary index, widening a varchar, near zero blocking for the bulk of the work, but almost always a brief exclusive lock at start/end to swap the new structure in. Category C, full table rewrite: a non coercible type change, a volatile default, a row format change, every row must be read and rewritten, and native online support varies wildly by engine. Category D, semantic change: splitting a column's meaning, merging tables, changing what a shared column means across services, the risk isn't a lock at all, it's two versions of code disagreeing about what the data means while both are live.

Each engine's actual menu: MySQL/InnoDB exposes this directly via: INSTANT (8.0.12+, metadata only, sub second regardless of size), INPLACE (rebuilds structures in place, allows concurrent DML for most of the operation, brief MDL at start/commit), COPY (the dangerous fallback, full new table, full copy, historically blocks writes for the whole operation; this is what happens by default when neither faster path applies, and it must never happen silently on a large table). You verify by explicitly requesting the fast path, MySQL errors loudly if it can't honor that, which is the safe failure mode; the dangerous version of the mistake is omitting the clause and letting it silently fall back to COPY.

PostgreSQL has no knob, behavior is baked into the statement. is metadata only on PG11+ (stored in the catalog, applied lazily on read); a volatile default forces an immediate full rewrite with no warning. almost always takes and rewrites, unless binary coercible. builds without blocking writes at the cost of two full scans, can't run in a transaction block, and leaves an INVALID index behind if cancelled (you must manually drop and retry). The single highest leverage Postgres trick: splitting a constraint add into (instant) plus a separate (long but non blocking, under ).

SQL Server offers for index rebuilds and metadata only "fast default" column adds (2016 SP2+). The common thread across all three engines: "online" is a property of the (engine, version, exact operation, exact type, exact default) tuple, you check the specific case every time, you don't remember a blanket rule.

When native online DDL doesn't cover a case and it's still a purely physical change, reach for a shadow table tool. All of them (gh ost, pt osc) follow the same shape: create an empty shadow table with the new schema; copy existing rows across in small, throttled batches (chunked by PK range, the same batching/throttling discipline from L6); capture concurrent writes made during the copy (gh ost tails the replication binlog; pt osc installs triggers on the original table); once caught up, perform an atomic cutover (rename swap) that holds a brief exclusive lock only for the swap itself. Prefer gh ost where its foreign key/trigger limitations don't block you, it avoids the added per write trigger latency pt osc's trigger based capture imposes on an already hot table. Note gh ost's throttling deliberately pauses on replica lag, which is correct behavior but can make a migration crawl for days if replicas are chronically lagging for unrelated reasons, that looks like a hung migration but isn't.

For Category D, semantic changes, skip both rings entirely and use app level expand contract (L5): additive expand deploy, dual write/backfill (L6), contract deploy. No DDL cleverness fixes a meaning change; only sequencing your application code does.

The decision table shape to internalize: metadata only operations always get native online DDL, regardless of table size. Full rewrites on small/quiet tables can still use native DDL scheduled for a quiet window. Full rewrites that native DDL can't do online on large/hot tables need a shadow table tool. Semantic changes always need expand contract, at any size. And for tables shared across many consumers or org critical in nature, default to the more conservative mechanism even where native DDL "should" technically work, blast radius outweighs convenience.

Prove it: A completed decision table classification for a real pending schema change, the exact operation, the exact engine version, table size/load, landing on one of the three mechanisms with a written justification, plus a pre flight checklist covering lock timeout guards, FK/key checks for shadow table tools, and a documented abort/rollback plan specific to the chosen mechanism.

Level 8, Testing Migrations Like Production Code.

Capability: Write CI tests and a rehearsal process that catch a broken migration before prod.

Concepts in this level's cluster: migration testing and rehearsal.

Teaching.

You wouldn't merge an untested PR touching payment logic, but most teams merge migrations, code that mutates the one thing you can't just redeploy your way out of, with zero automated tests. It runs "fine" against a five row dev database, ships, and either times out acquiring a lock on the real 40M row table, or silently corrupts data because a backfill missed a partition, or breaks the rollback because down was never actually executed.

Migrations are code: they have inputs (current schema, current data), side effects (DDL, DML), and a failure mode worse than most bugs because it's stateful and it compounds. A bad app deploy rolls back in thirty seconds; a bad migration half applied against a live table can leave a schema no version of your code understands, data already transformed, and a rollback path that itself has to run against a wounded table.

There are three separate correctness questions, and most teams only check the first: does it apply without erroring (syntax, ordering)? Does it produce the intended schema and data state (integrity, row counts, constraints, nullability, referential integrity, no silent truncation)? Does the reverse actually reverse it, and does re applying forward still work (up becomes down becomes up must be a no op relative to the first up)? CI can answer all three cheaply on every PR, but only against a harness that behaves like production, the same engine and major version, never an in memory SQLite stand in, which silently permits things the real engine would reject.

Data integrity assertions are what teams skip most, because "did it apply" feels like enough, it isn't. Concrete checks worth encoding: row count before equals row count after (for anything not meant to delete rows); a new NOT NULL column has zero nulls across the whole table, not a sampled eyeball; a backfilled foreign key resolves with no orphans; a type change didn't truncate or overflow any existing value; and, the single most common migration day surprise, a uniqueness constraint you're about to add doesn't already have violating rows sitting in the table since some forgotten bug years ago.

The up becomes down becomes up cycle catches a specific, extremely common bug: down that doesn't fully undo up (a leftover index, an orphaned default), which then makes the second up fail or behave differently than the first. This is why the round trip has to be an actual CI job, not a code review assumption that the down looks obviously correct by inspection.

Production scale dry runs exist because CI databases lie about performance and lock behavior. A migration finishing in 40ms against 200 CI rows can hold an exclusive lock for 20 minutes against 80M real rows, queuing every write behind it (L2's mechanics). CI proves correctness; only a rehearsal against production shaped data proves safety. "Production shaped" doesn't require an unmasked copy, if the table holds PII, restoring it verbatim into staging is its own compliance incident. Anonymize on the way in (hash/shuffle sensitive columns while preserving row count, null distribution, and cardinality, an anonymized email column still needs to stay unique if the real one is, or you'll rehearse a uniqueness constraint against data that can never violate it), typically via a scheduled snapshot and scrub job refreshing staging on a cadence.

A second, easy to miss CI concern: testing the newest migration in isolation isn't the same as proving the whole ordered history still applies cleanly from an empty database. A fresh environment, a new hire's laptop, a disaster recovery restore, runs every migration from 0001 forward. If migration 47 quietly depended on a manual step someone ran by hand in production and never captured in the file, that dependency is invisible until a fresh bootstrap fails on it, usually during an incident. The cheap fix: periodically run the entire migration history against an empty database, not just the newest migration against a pre seeded baseline.

A decision table for how much rigor a given migration needs, from lightest to heaviest: adding a nullable column with no default needs only a CI up/down test and a row count check, skip the staging rehearsal. Adding NOT NULL with a backfill, or a type change, or a unique/check constraint needs full CI plus targeted integrity assertions (null check, violation scan, value fidelity check) plus a rehearsal if the table is large. Dropping a column/table needs confirmation of zero live readers (L5's contract phase discipline) plus a rehearsal if there's any doubt at all.

Prove it: A CI migration test job (apply up, snapshot, run integrity assertions, apply down, assert schema matches the pre migration baseline, re apply up, re run assertions) wired to run on every PR touching the migrations directory, paired with a staging rehearsal runbook (prep, rehearse, evaluate against explicit go/no go thresholds for duration/lock type/replication lag, sign off) for any migration touching a table over roughly a million rows.

Level 9, The Cutover: Dual Writes, Shadow Reads, and the Flip.

Capability: Design a dual write/shadow read cutover with a real revert path.

Concepts in this level's cluster: dual writes and shadow verification; cutover and feature flag gating.

Teaching.

You've expanded the schema, backfilled it, maybe used an online tool to do it without locking anything. Everything looks done. Don't just start reading from the new shape tomorrow, this is the point in the migration where the most expensive outages happen, because it's exactly where you stop trusting a system you've operated for years and start trusting one you finished backfilling nine minutes ago.

The fix mirrors how banks migrate you to a new account number: they don't close the old one and open the new one in the same transaction. They run both in parallel, deposit and withdraw from both, watch balances agree, and only then tell you to use the new one, with the old one still reachable in case something's wrong. A cutover has four strictly sequential phases, and skipping one is how "the backfill looked clean" turns into "we served wrong data for six hours."

Phase 1, Dual write: every write goes to old and new; reads still come from old. This has to start before shadow reads can happen, because you can't compare something that isn't being kept current. The single biggest way dual write fails is a write path nobody remembered, an admin console, a batch job, a support tooling script hitting the old table directly. Before writing a line of dual write code, grep for every writer of the table. Wrap both writes in the same transaction where possible, so a failure on the new path write rolls back the old path write too, you never want to commit a state where old and new disagree because one succeeded and the other didn't.

Phase 2, Shadow read: reads still come from old, but on a sampled or full percentage of requests you also fetch from new, diff the two, emit a metric, and discard the new result. You're scoring accuracy, not using the answer. Two details matter more than the happy path: shadow read errors must never become user facing errors (wrap the new path fetch so an exception there is a metric, not a 500, the entire point of this phase is being allowed to discover the new path throws on some input class without anyone but you noticing); and the diff has to be semantic, not textual, decide up front what "matches" means (NULL vs empty string, normalization rules) or you'll drown in false positive noise and stop trusting the metric. Run this phase long enough to cover real traffic shape, weekday/weekend, peak/trough, month end batch jobs, a shadow phase that only runs on a quiet Tuesday afternoon hasn't tested anything.

Before flipping, close the gap between the backfill's snapshot and when dual writes actually started, rows written in that window may be missing or stale in the new table, and this is a five minute reconciliation step people skip and then can't explain small persistent mismatches later.

Phase 3, Flag gated flip: reads switch to new, gated behind a feature flag you can flip back in milliseconds, not a code deploy you'd have to redo. Dual writes stay on as the safety net through this entire phase. Define go/no go criteria before looking at the dashboard, not after you've seen a number and are tempted to rationalize it: a common shape is shadow mismatch rate under some tight threshold (e.g. 0.01%) with every mismatch triaged and understood, new path error rate at or below the old path's baseline, new path latency within an agreed margin, and zero known backfill/dual write gaps. Ramp gradually, internal traffic, then 1%, 10%, 50%, 100%, holding hours at each step, not seconds, because a bad p99 doesn't show up in the first thirty requests.

Two genuinely different risks are being managed across these phases, and conflating them is the most common design mistake: correctness risk (does the new path produce the same answer for every row, including edge cases the backfill didn't anticipate?) is what shadow reads catch, before any user sees a wrong answer. Operational risk (does the new path hold up under production load, latency budgets, failure modes?) is what the ramped flag flip catches, before it's irreversible. Dual writes address neither directly, they're the mechanism keeping the two datasets converged long enough for the other two techniques to do their job.

Phase 4, Contract: once the flip has held at 100% for an agreed soak window (a week is a common default, long enough for a weekly batch job to touch every row) with zero reverts, stop writing the old path and hand off to L5's contract phase to drop it.

Prove it: A written cutover plan naming the dual write start time and every audited writer, the shadow read diff metric and its precise match definition, explicit flag flip go/no go criteria that must hold for a defined number of consecutive days before ramping, a staged ramp schedule with minimum soak time per step, and, the part that matters most at 2am, a named, pre tested instant revert switch (which flag, which owner, what "revert" concretely does to both the read and write paths).

Level 10, The Architect: Governing Migrations Across an Org.

Capability: Set org level migration policy/tooling that scales beyond one team.

Concepts in this level's cluster: org level migration governance.

Teaching.

Everything through L9 assumed a single team, a single service, one engineer who understood the whole blast radius of a change. That assumption dies at roughly 15, 20 engineers or 5, 6 services sharing infrastructure. Past that point the question stops being "is this migration safe" and becomes "how do we make it structurally hard for an unsafe migration to reach production, without slowing every team down to the pace of the most cautious reviewer." This is the shift from craft to governance, a senior engineer writes a good migration; a staff engineer designs the system that makes a bad one statistically improbable, at scale, without personally inspecting every construction site.

Three forces converge as an org grows, each independently breaking the "just trust the engineer" model. Blast radius decouples from authorship, a migration on orders written by Payments can lock a table that Fulfillment, Analytics, and a nightly ETL job all depend on, and the author may not know those consumers exist; tribal knowledge doesn't scale past the handful of people who lived through the last incident. Review quality becomes bimodal, some engineers have internalized L2/L5/L7 as instinct, others are three weeks in and don't know their engine's version specific ALTER behavior; without structure, migration safety becomes a coin flip dressed up as engineering judgment. Nobody owns the shared tables, a central users table or a legacy orders table that three teams write to is everyone's and therefore no one's, and migrations against it are where the worst incidents happen because the author reasons about their own use case and nobody reasons about the other consumers.

A worked incident makes this concrete: Team Growth adds a textbook correct, online built index on users.last active at. By every earlier lesson's standard, this is safe. What they don't know: Team Billing runs a nightly full table scan reconciliation job between 1am and 3am, and the index build, though lock safe, briefly doubles write amplification, colliding with Billing's job and timing it out. Nothing here was a technical mistake, the failure was purely organizational: no mechanism existed for Growth to know Billing depended on that table's I/O profile at that hour, or for Billing to have a say before it shipped. "The migration was technically correct" and "was this migration safe to ship" are different questions, and closing that gap is exactly what governance is for.

Governance builds in layers, each depending on the one below existing first. (1) A migration inventory, a central, queryable index of which migrations touched which tables, service, author, timestamp, because you cannot govern what you cannot see; without it, "who else touched users in 90 days" takes an afternoon of Slack archaeology, with it, it's a query. (2) Risk tiers based on mechanically detectable signals, not size or author. A one line NOT NULL with no default migration on a 200M row table is high risk; a 40 line migration adding three unused tables is low risk. A workable three tier shape: Low (additive, single team owned table, no rewrite) needs one code reviewer, no delay. Medium (type change, moderate size backfill, 2+ consumer teams) needs standard review plus async sign off from a migration literate reviewer, with an SLA. High (shared/frozen table, drop/rename, no known safe online path) needs synchronous review with the table owner, a scheduled rehearsal, and a documented rollback plan, with real advance notice.

(3) A shared table ownership model, one of three modes assigned per table and written down: single owning team, others are guests (works when one team is clearly primary); joint council, a standing rep per team group (works for genuinely shared infrastructure like users or feature flags); frozen, platform team only (a deliberate bottleneck for legacy tables that have already caused an incident). An unwritten ownership model degrades into "everyone's table, no one's table" the moment someone new joins, and modes aren't permanent; a table that stabilizes should graduate back out of Frozen, or the platform team ends up doing everyone's migrations forever.

(4) The review process as a gate, not a suggestion, CODEOWNERS/CI enforcement requiring sign off from the relevant owner/council for medium+ tier migrations, with a genuinely fast async path for low tier so people don't route around a process that's too heavy (the single biggest governance failure mode). Staff the "migration literate reviewer" as a rotation of several senior engineers, not one named DBA, a single person is both a bottleneck past a few dozen engineers and a single point of knowledge failure if they leave; rotation also spreads the underlying knowledge and naturally surfaces "nobody told me this table was shared" gaps, since a reviewer from a different team asks questions the requester's own team wouldn't think to.

(5) Instrumentation, track tier distribution (a healthy org sees most migrations land Low), median time to merge per tier against SLA, and migration attributable incidents split into "process was followed and still failed" (a checklist gap) versus "process was skipped" (an enforcement gap), these get different fixes. (6) A pre agreed escalation path, who has authority to kill a bad migration in production (the database on call, independent of who authored the migration, never gated on the author's approval, since they might be asleep or panicking), the specific kill mechanism per tool (pg cancel backend, manual trigger cleanup for pt osc), and a mandatory postmortem for any killed High tier migration that feeds back into recalibrating the tiers. (7) Invest in a self service platform last, only once you've run the manual process long enough to know exactly which mistakes recur and which checks a human is doing by rote; building the tool before living through incidents means encoding guesses instead of real failure modes.

The governance doc itself should be short enough to read in ten minutes and specific enough to enforce in CI, every item in its checklist traces back to an earlier level in this course (lock behavior to L2, reversibility to L3, N 1/N+1 to L4, expand contract to L5, backfill discipline to L6, rehearsal to L8). Governance isn't new knowledge; it's packaging the earlier lessons into something an org runs without every engineer having independently absorbed the whole course.

Prove it: A published, CI enforced migration governance document for a real org, risk tiers with auto detected signals and required sign off/SLA per tier, a shared table ownership registry (mode + owner per table), a required review checklist tying each item back to a specific earlier level, an escalation path naming kill authority and mechanism per tool, and a self service tooling roadmap phased to follow (not precede) a few months of lived process.

Glossary.
Migration, a single, immutable, version controlled file describing one schema change, reviewed and merged like application code.
Migrations as versioned code, treating schema changes as checked in, ordered, reviewed artifacts rather than ad hoc commands run against a live database.
Migration history table (schema migrations / flyway schema history / django migrations / alembic version), a table inside the target database recording which migrations have actually been applied there, independent of what exists in git.
Idempotent apply, the property that re invoking the migration runner repeatedly is safe because it checks history before acting, distinct from the underlying DDL statements being safe to re run.
Checksum / drift detection, a hash of a migration file stored at apply time, used to detect if the file was edited after the fact instead of superseded by a new migration.
DDL (Data Definition Language), the subset of SQL that changes structure (CREATE, ALTER, DROP) rather than data.
Schema drift, the state where a database's actual structure has diverged from what its migration history claims, almost always from a manual, unversioned change slipping in outside the migration flow.
DDL lock (ACCESS EXCLUSIVE / metadata lock), the lock a database takes while applying a schema change; an ACCESS EXCLUSIVE (Postgres) or full table lock blocks all reads/writes for the duration, while a metadata only lock is brief.
Table rewrite, a DDL operation requiring the database to rebuild a table's physical storage, slow and proportional to table size.
Metadata only change, a DDL operation that only updates the catalog, fast regardless of table size.
Lock queue pileup, the failure mode where a pending lock request blocks not only its own operation but every subsequent compatible request behind it, turning a millisecond change into a full outage.
Binary coercible, a Postgres type change whose new on disk representation is identical to the old one, allowing it to skip a rewrite.
Forward migration / down migration, the "up" script applying a change, and the script intended to reverse it; not every up has a down that can fully restore lost data.
Reversible / irreversible (destructive) operation, a change whose down migration restores both schema and data to their pre migration state, versus one that discards information no SQL statement can reconstruct without a separate backup.
Point of no return, the moment after which rolling back is no longer safe or possible, even if a down.sql technically exists, often the moment dependent code ships, not the destructive migration itself.
Roll back / roll forward, reverting via the down migration, versus fixing a problem by writing and deploying a new forward migration.
Archive/snapshot table, a table preserving data a destructive migration is about to remove, enabling a genuine (not cosmetic) restore.
Round trip test, running up then down against representative data and confirming the result matches the pre migration state.
N 1/N+1 compatibility, the requirement that both the previous and next code version function correctly against whichever schema version happens to be live during a rolling deploy.
Dual schema tolerant code, application code written to operate correctly against more than one schema shape at once.
Compatibility matrix, the 2 no 2 table of old, new code crossed with old, new schema, marked for what actually happens in each cell, used to prove a change is safe to decouple.
Expand contract pattern (parallel change), splitting a breaking schema change into an additive expand phase, a data/read migrate phase, and a destructive contract phase, each independently deployable and reversible until the last step.
Additive schema change, a change that only adds structure without altering or removing anything existing, making it inherently backward compatible.
Backfill, a data migration populating or transforming existing rows to match a new schema shape, run as its own batched, throttled, checkpointed phase separate from the DDL.
Batch / throttle, a bounded slice of rows processed in one short transaction; a deliberate pause between batches bounding load on the database.
Checkpointed batch job, a long running job that persists its progress so it can resume from where it left off after a crash instead of restarting from scratch.
Cursor/keyset pagination, paginating by an indexed value rather than a row count offset, staying fast regardless of progress; contrasted with OFFSET pagination's quadratic slowdown.
Online schema change, any technique for altering a table's schema while it remains readable and writable by production traffic.
Native online DDL, schema change support built into the engine itself avoiding long blocking locks for specific operations.
gh ost, GitHub's online MySQL schema migration tool; copies data into a shadow table via binlog tailing rather than triggers, cutting over atomically.
pt online schema change (pt osc), Percona's MySQL online schema change tool; uses triggers to keep a shadow table synced with live writes, then swaps it in.
Migration rehearsal, a dry run of a migration against production shaped (and ideally production scale) data, catching lock duration, performance, and correctness issues before prod.
Data integrity assertions, explicit, automated checks (row counts, null checks, orphan checks, constraint violation scans, value fidelity checks) verifying a migration produced the intended data state, not just that it ran without erroring.
Dual write, writing every change to both the old and new data path simultaneously during a transition, so the new path accumulates real data before anything reads from it exclusively.
Shadow read, reading from both paths and comparing results, without serving the shadow result, to verify the new path before cutting over.
Feature flag gating, wrapping the final cutover behind a flag so the flip can be toggled instantly without a deploy, and reverted just as instantly.
Ramp / staged rollout, increasing the percentage of traffic on the new path gradually rather than all at once, to bound blast radius.
Instant revert switch, the specific, pre tested action (usually a flag flip) that undoes a cutover without a deploy or data loss.
Soak window, the minimum duration a change must run at full traffic, under real variability, before being considered validated.
Cutover, the moment a system fully switches from an old data path/schema to a new one, the culmination of an expand contract or dual write sequence.
Zero downtime migration, a schema or data migration executed such that the application remains fully available throughout.
Org level migration governance, the combination of risk tiering, review process, ownership model, and tooling investment making migration safety a property of the system rather than of whichever individual is involved in a given PR.
Shared table ownership model, the explicit assignment of a governance mode (single owner, joint council, frozen/platform only) to any table with more than one consuming team.
Risk tier, a classification applied to a migration based on mechanically detectable signals (lock behavior, table sharing, row counts, reversibility) determining required review depth.
Escalation path, the pre agreed sequence of detection, kill authority, kill mechanism, and notification governing what happens when a migration goes wrong in production.


Part 5. What A Migration Actually Is.

L01, What a Migration Actually Is.

Turn an ad hoc schema tweak into a checked in, ordered migration file with a tracked history table.

Intuition.

Every schema eventually needs to change. The question this lesson answers isn't "how do I add a column", that's one line of SQL. The question is: how does a team of engineers, deploying to a dozen environments, agree on what the schema currently looks like, and safely move it forward without two people stepping on each other?

The naive answer is "someone SSHes in and runs." That works exactly once, on exactly one database, remembered by exactly one person. It falls apart the moment you have a second environment (staging), a third (a teammate's local Postgres), or a fourth (a disaster recovery replica you restore from backup once a year). None of those databases know what that one engineer typed into psql last Tuesday. Six months later nobody can answer "does prod actually have the orders.status column, and if so, was it added before or after the orders.customer id NOT NULL constraint?"

A migration is the fix: you stop treating schema changes as commands you run and start treating them as artifacts you ship, a file, checked into the same git repo as your application code, numbered so it has an unambiguous position in a sequence, and paired with a table inside the database itself that records which files have already been applied there. The file is the instruction. The table is the memory. Together they turn "what does this database's schema look like" from a question you answer by guessing into a question you answer by querying.

This is the same move version control made for source code twenty years ago: instead of mailing around app final v2 USE THIS ONE.zip, you get commits, an order, and a log. Migrations are commits for your schema. schema migrations is.

Everything else in this guide, locking behavior, rollback strategy, expand/contract, backfills, online DDL tooling, testing, dual writes, org governance, is really just "now that schema changes are versioned code, what discipline do we need to ship them safely at scale." This lesson is the foundation all of that stands on: get the versioning right first.

Concretely, a working migration system needs to be able to answer three questions at any moment, for any environment, without anyone having to remember or guess:
What does this database's schema look like right now?, answered by reading schema migrations.
What changes are pending that haven't been applied here yet?, answered by diffing the files in the repo against that same table.
Is it safe to apply them again if something interrupts the process?, answered by the check then apply loop in the next section.

If your current process can't answer all three without someone opening a database GUI and eyeballing columns, you don't have a migration system yet, you have a folder of SQL files and a hope.

What's actually happening.

Three mechanisms make up "a migration," and it's worth separating them because people often conflate them.

1. Migrations as versioned code. A migration is a plain file, usually SQL, sometimes a DSL that compiles to SQL (Rails' Ruby DSL, Django's Python operations, Prisma's schema diff), that lives in your application's git repository, in a (or ) directory, alongside the code that depends on the schema it describes. It goes through the same review process as any other code change: a pull request, a diff, a reviewer who reads the and asks "does this lock the table?" (that's L02). Once merged, the file is immutable. You don't edit after it has shipped to any environment, if you need to change your mind, you write. This is the single most load bearing convention in this whole lesson, and the one people break most often (see Pitfalls).

2. The migration history table. Every migration tool, Flyway, golang migrate, Rails' ActiveRecord, Django, Alembic, Knex, Prisma Migrate, node pg migrate, creates and maintains a table inside the target database that records which migrations have run against that specific database instance. Conventionally called schema migrations (Rails, golang migrate), flyway schema history (Flyway), django migrations (Django), or alembic version (Alembic, which only stores a single pointer to the current head rather than a full row per migration log, a real design difference worth knowing, because it trades audit history for simplicity). This table is the database's own record of its history, independent of what's in git. Why does that matter? Because your staging database, your prod database, your CI throwaway database, and the laptop of the engineer who's been on parental leave for six weeks are all, at any given moment, honestly at different points in migration history. The history table is how each one knows where it stands.

3. Ordering and idempotent apply. Migration files carry a strictly increasing identifier in their filename, a zero padded integer  or a timestamp, so that "apply migrations" has one unambiguous meaning: run every file whose identifier is greater than the highest one recorded in the history table, in ascending order. The migration runner's job, every time it's invoked, is:

That loop is what people mean by "idempotent apply", and it's worth being precise about what's idempotent and what isn't, because this is a common point of confusion:
The raw SQL inside the migration is usually not idempotent. will error the second time you run it, Postgres doesn't shrug and say "already there." (You can write defensively idempotent DDL with, but that's a style choice, not something the migration system gives you for free.)
The apply process is idempotent because the runner checks the history table before deciding to run anything. Invoke five times in a row and the first run applies pending migrations; the next four see nothing pending and exit cleanly. That's what lets you safely re run a deploy pipeline step, retry a flaky CI job, or re trigger a Kubernetes init container without fear of double applying.

This distinction, idempotent orchestration around non idempotent statements, is the same pattern you'll see again in L06 (backfills) and L09 (dual writes). It's worth internalizing here.

Tools differ in how a migration gets written, but every mainstream one implements these same three mechanisms underneath:

The imperative vs declarative line matters because it changes what a reviewer is actually reading in step 4 of the workflow below: with Flyway or golang migrate, the PR diff is the SQL that will run. With Django, Alembic, or Prisma, the PR diff is a generated artifact, you're reviewing the tool's translation of a model change, which means the reviewer's job includes double checking that the generated DDL matches what the author actually intended (auto generated migrations are a well known source of "the tool picked the wrong index to drop" surprises).

Why the history table has to be per database, not global. Make this concrete with three environments, all built from the same git history, all at genuinely different points:

None of these are wrong. Each one is an accurate record of what's actually true for that database. If the history were tracked globally, say, a single "current schema version" value shared across environments in a config file, this state would be unrepresentable; you'd be forced to lie about at least two of the three environments. Because each database owns its own schema migrations row set, run against any of them independently computes the correct answer: dev has nothing pending among merged migrations, staging needs to apply 7 and 8, prod needs to apply 8. That per database independence is what makes the mechanism scale to as many environments as you have, with zero coordination required beyond "the migration files exist in the repo everyone pulls from."

The workflow.

Concretely, here's what happens from "I need a new column" to "every environment has it," using a Postgres example and a generic migrate style CLI (the same shape applies to Flyway, node pg migrate, Alembic, etc., only the syntax around the SQL changes):
Determine the next version number. Look at the highest numbered file already in on main and increment it, or let the tool generate a timestamp for you. exists, so this one is.
Write the migration file with the actual DDL and a descriptive name.
Apply it locally against a dev database and eyeball the result, does the table look right, did anything unexpectedly lock or error.
Commit it and open a PR. A reviewer reads the diff like any other code change. (What they should be looking for, lock behavior, reversibility, backward compatibility, is the subject of L02, L04; for L01 the point is simply that it goes through review at all, the same as a or file.)
CI applies it against a fresh, empty test database as part of the pipeline, proving the migration runs cleanly from zero (L08 covers this in depth).
On deploy, the migration runner connects to the target database, diffs schema migrations against the files in the repo, and applies whatever's pending, recording a new row per migration as it goes.
If the deploy step is retried, network blip, pipeline re run, whatever, the runner reconnects, sees version 7 already recorded, and does nothing. No error, no double apply, no drama.

Two ordering pitfalls show up in step 1 that are worth naming now because they recur constantly on real teams:

Either scheme works. What doesn't work is no scheme, unordered filenames, or reusing a number because "that one got reverted so it's free again." The version has to be a single, monotonic, never reused axis, because it's the only thing the history table has to key off of.

One engine specific wrinkle worth flagging here (L02 goes deeper): Postgres and SQL Server support transactional DDL, the whole migration file, and all, can be wrapped in, and if anything fails partway through, the whole thing rolls back as if it never happened. MySQL famously does not, DDL statements implicitly commit, so a migration that fails on its second statement leaves the first one permanently applied with no history row recorded to say so. That's a real failure mode (see Pitfalls) and it's why the history table's checksum matters, not just its version number.

It's also worth being explicit about what the reviewer in step 4 is not yet doing at this stage of the lifecycle. They are not asking "will this migration lock orders for ten minutes on a table with 40 million rows" (L02), not asking "can we undo this if it's wrong" (L03), and not asking "will old application code still work while this is mid rollout" (L04). At the L01 level, the review is much narrower: is this a real migration file, correctly numbered, with a name that says what it does, and does it apply cleanly. Piling every later concern into this one review is how "add a migration" PRs balloon into hour long bikeshedding sessions, the ladder exists so each concern gets its own checkpoint instead of all of them landing on lesson one.

Produce the artifact.

Where it lives, alongside its predecessors in the repo:

The ad hoc way, for contrast, what this artifact replaces:

Functionally, that single command does the same thing to the table. What it doesn't do: leave a record anywhere that this happened, put the change through review, apply the same change to staging or CI, or give the next engineer any way to find out this column exists other than running and being surprised. That gap, same DDL, zero traceability, is the entire problem this lesson solves.

The migration file:

Notice what's not in this file: no. That line is intentionally left out, the migration runner adds it for you, atomically, as part of applying the file. If you hand write that INSERT yourself, you can end up with a history row that claims a migration succeeded when the DDL actually failed (or vice versa), which defeats the entire purpose of the table. The runner wraps the DDL and the bookkeeping insert in one transaction (where the engine allows it) so the two can never disagree.

The migration history table itself, created once by the tool the first time it runs against a fresh database:

The checksum column is doing real work: it's a hash of the migration file at the time it was applied. If someone later edits in place, instead of writing a new migration, the next environment to run will compute a checksum that doesn't match the recorded one and refuse to proceed. That's the tool catching the single most common way teams break their own history: rewriting the past instead of appending to it.

What the table looks like after a few migrations have shipped:

And a CLI transcript of the apply itself, so it's clear this is a boring, automatable step rather than a ritual:

That two line "no change" at the bottom is the whole payoff of this lesson. It's why you can wire into a deploy pipeline and re trigger that pipeline as many times as you want without fear.

One more turn of the crank, to make the ordering concrete. A week later, a teammate adds an index on the new column:

They run against the same database:

The runner didn't need to be told "just run the new one", it derived that from the diff between the files on disk and the rows in schema migrations, the same way it did in every earlier invocation. This is the whole mechanism from "What's actually happening" playing out a second time, and it's the reason the system scales to hundreds of migrations without anyone needing to remember what's already shipped where: the history table remembers, so nobody has to.

Pitfalls.

The first two rows deserve a bit more detail because they're the two that actually cost teams the most time in practice.

Schema drift is insidious because nothing fails when it happens, the manual just runs, prod gets its column, and life goes on until someone runs against prod for the next real migration and it errors with "column already exists," because the migration runner has no idea that column got added out of band. At that point you're debugging a mismatch between what git says the schema should be and what it actually is, usually under deploy window time pressure. The fix isn't clever tooling, it's a hard rule: nobody, including on call engineers doing "quick" incident fixes, runs DDL directly against a database that has a schema migrations table. If an incident genuinely requires an emergency schema change, it still gets written as a migration file, just one that ships faster than usual, not one that skips the mechanism entirely.

Editing an already applied file usually happens for an innocent reason: someone notices a typo or a better default value in a day after merging it, and the path of least resistance is to just fix the file in place rather than write a whole new migration for a one word change. The checksum check exists specifically to make that path not the path of least resistance, it turns a silent, hard to debug inconsistency (this environment applied the old version, that one applied the new one, and they now have subtly different schemas that both claim to be "version 7") into a loud, immediate CI failure the moment someone tries.

Terms used.
Migration, a single, immutable, version controlled file describing one schema change, reviewed and merged the same way as application code.
Migrations as versioned code, the practice of treating schema changes as checked in artifacts with an order and a review process, not as commands run ad hoc against a live database.
Migration history table (schema migrations / flyway schema history / django migrations / alembic version), a table inside the target database recording which migrations have actually been applied to that database, independent of what exists in the git repo.
Migration runner, the tool (Flyway, golang migrate, Alembic, Rails, Django, Prisma Migrate, node pg migrate, etc.) that diffs the history table against the files on disk and applies whatever's pending, in order.
Version / sequence identifier, the monotonic integer or timestamp prefix on a migration's filename that fixes its position in the apply order.
Idempotent apply, the property that invoking the runner repeatedly is safe, because it always checks the history table before acting; distinct from the DDL statements themselves being safe to re run.
Checksum / drift detection, a hash of a migration file's contents stored in the history table at apply time, used to detect if that file was edited after the fact.
Transactional DDL, an engine's ability to wrap schema altering statements in a transaction that can be rolled back on failure; present in Postgres and SQL Server, absent in MySQL, which is why MySQL migrations need more defensive handling (L02).
DDL (Data Definition Language), the subset of SQL that changes structure rather than data: CREATE, ALTER, DROP. Migrations are predominantly DDL, though L06 covers migrations that also carry data (DML).
Schema drift, the state where a database's actual structure has diverged from what its migration history claims, almost always caused by a manual, unversioned change slipping in outside the migration flow.
Declarative vs imperative migration tools, imperative tools (Flyway, golang migrate) take the exact SQL you write and run it; declarative tools (Prisma Migrate, and to a lesser extent Django/Alembic's autogenerate) take a desired end state schema and generate the diff SQL for you.

Going deeper.

This lesson only covers getting a change onto the ordered timeline safely. On a small table, in a low traffic app, that's genuinely close to the whole story, write the file, review it, let the runner apply it, done. Everything else in this guide exists because that story stops being sufficient once a table has real production traffic on it: the same that took 11ms in this lesson's demo can take an exclusive lock for minutes on a 40 million row table with the wrong Postgres version or the wrong syntax, and "just roll it back" stops being a safe thing to say the moment a backfill has started writing data. The rest of the guide is the discipline for that harder world./L02 reading the lock behind the alter.md, what that in the artifact above actually does to concurrent reads and writes, per engine, and which variants of "add a column" are instant metadata changes versus full table rewrites./L03 writing migrations you can undo.md, this lesson's artifact was forward only; L03 covers up/down pairs, and, more importantly, how to recognize the point where a migration crosses into "cannot actually be undone" (dropped columns, lossy type changes) regardless of whether a down.sql file exists./L04 decoupling deploy from migrate.md, why the migration and the code deploy that depends on it usually can't be the same event, and the N 1/N+1 compatibility window that falls out of that./L05 the expand contract pattern.md, the standard shape for spreading one logically "unsafe" change across several individually safe migrations and deploys./L06 backfills moving data safely.md, what happens when a migration needs to touch data, not just structure, on a table too large to update in one statement./L07 choosing online schema change mechanism.md, when native online DDL is enough and when you reach for shadow table tooling like or./L08 testing migrations like production code.md, turning step 5 of "The workflow" above ("CI applies it against a fresh database") into a real, production shaped test gate./L09 the cutover dual writes shadow reads.md, the mechanics of the riskiest kind of migration: moving live traffic from an old schema shape to a new one without a maintenance window./L10 governing migrations across an org.md, what "review the PR" (step 4 above) has to become once dozens of teams share tables and no single reviewer can hold the whole schema in their head.

Related corpus guides: and for engine specific DDL and locking behavior referenced above; and for how the apply step in "The workflow" fits into a broader deploy pipeline; for what's actually happening under the hood when a table gets altered; and for how schema decisions upstream of a migration get made in the first place.


Part 6. Reading The Lock Behind The Alter.

L02, Reading the Lock Behind the ALTER.

Intuition.

Every you have ever run "just worked" until the day it didn't. The difference was never luck. It came down to two independent questions that most people collapse into one:
Does this statement rewrite the table's physical bytes, or does it just edit the catalog entry that describes the table?
What lock does it need to do that, and who is currently holding a lock that would make it wait?

A migration that touches only metadata can run in microseconds against a billion row table. A migration that has to rewrite every row scales linearly with table size and I/O throughput, and it needs an exclusive lock for the entire time it's working. Confusing "instant" with "safe" is how a routine becomes a 45 minute outage during a Tuesday afternoon deploy.

Here's the part that surprises even experienced engineers: the rewrite question and the lock wait question are independent, and the second one is usually the one that actually pages someone. A genuinely instant, metadata only can still take down a live service, not because the operation is slow, but because its lock request gets stuck in a queue behind a completely unrelated long running query, and every ordinary request that arrives after it queues up too. The ALTER isn't the outage. The wait for the ALTER is the outage, and it's invisible until you know to look for it.

So the working discipline for this lesson is: before you run DDL against a table with live traffic, classify the operation (rewrite or metadata only, and what lock it needs), then check who's already sitting on that table right now. Do both, every time, regardless of how "obviously safe" the statement looks.

What's actually happening.

Metadata only vs. table rewrite. A table on disk is a stream of rows in a fixed physical layout, described by a catalog entry, in Postgres, pg attribute/pg class; in MySQL/InnoDB, the data dictionary plus per table metadata embedded in the file. Some DDL changes only need to update that catalog entry: "column 4 is now type X." The existing rows are reinterpreted on the fly, and the operation's cost is independent of table size. Other DDL changes require every existing row to be physically rewritten in the new layout, because a column's byte width changed, a new column needs a real materialized value in every row, or the storage engine simply has no in place path for that specific change. Those operations are proportional to table size, and a change that takes 3 seconds on a 10k row dev table can take 3 hours on the 400M row production table with the identical schema.

The lock is a separate axis from the rewrite. Both engines require some exclusive lock to change a table's definition, because you cannot have one connection reading the old schema while another writes the new one. What differs is how narrow that lock is and how long it's held:
Postgres uses for most forms, the strongest lock in the system, incompatible with every other lock, including a plain SELECT's. It's held for the duration of whatever the statement is doing. If the statement is metadata only, that duration is milliseconds. If it rewrites the table, that duration is the rewrite.
MySQL/InnoDB uses a metadata lock (MDL) plus an internal DDL "algorithm", INSTANT, INPLACE, or COPY, that determines whether concurrent reads/writes are allowed while the DDL runs. Even still has to briefly acquire an exclusive MDL to flip the catalog, and that brief acquisition queues behind any transaction, even a read only one, that's still holding a lock on the table.

That second bullet is the trap: a lock free algorithm does not mean a lock free operation. It only shrinks the dangerous window. Acquiring that window still has to wait in line, and while it waits, it blocks everything that shows up behind it.

Why the two engines diverge. Postgres has historically favored "always correct, sometimes slow", most non trivial variants defaulted to a full rewrite under until specific fast paths were added release by release (most notably PG11's fast ). MySQL/InnoDB built a general purpose Online DDL framework starting in 5.6 that classifies each DDL form by algorithm and required lock, and has expanded what qualifies for INSTANT/ almost every release since (8.0.12 added instant; 8.0.29 added instant and ). The practical consequence: the exact same SQL statement can be instant on one version and a multi hour rebuild on another. Lock risk is not a property of the SQL text, it's a property of (engine, version, exact clause shape, data). Verify against your actual production version; don't extrapolate from a blog post written against a different one, and don't assume a managed variant (Aurora, RDS, Cloud SQL) behaves identically to vanilla community edition without checking its release notes.

Worked example: how a 2 millisecond change becomes a 40 minute outage. This is the single most important trace to internalize, because the classification tables in this lesson will tell you an operation is "Low risk" and this is the scenario where that's still wrong:

A 2ms metadata only ALTER waits behind an unrelated open transaction, and every ordinary request behind it queues too.

This is why step 4 in the workflow below, checking for existing long running transactions before you run DDL, matters more than getting every row of the lock risk table memorized.

Managed engines change the numbers, not the mechanism. Aurora PostgreSQL and Aurora MySQL both advertise "fast DDL" optimizations that push several rewrite classified operations (notably some and length changing varchar cases) into a metadata only path that vanilla community edition doesn't have, but the lock wait mechanism described above is unchanged, because it's inherent to how MVCC and catalog consistency work, not an implementation detail Aurora patches around. Treat "we're on Aurora" as a reason to re verify the classification table, not a reason to skip checking for long running transactions before you run DDL.

The workflow.
Identify the exact DDL form, not just the operation family. and look similar and behave completely differently. Copy the literal statement you intend to run, defaults, types, and all, before you reason about it.
Pin the engine and version.

Behavior changed materially at PG11 and at MySQL 8.0.12 / 8.0.29, know which side of those lines your production database sits on.
Classify metadata only vs. rewrite, and the lock it needs, using the annotated table below (or the engine's own current docs, Postgres's reference and MySQL's "Online DDL Operations" table are both authoritative and versioned).
Check who's already holding locks on the table before you touch it. This step catches the failure mode from the worked example above, and it is the step people skip.

A long running transaction here, including a read only one, is the single biggest predictor of an ALTER caused outage, independent of whether the ALTER itself is classified as cheap.
Set a lock acquisition timeout so a stuck ALTER fails fast instead of queuing indefinitely and blocking everything behind it:

If the lock can't be acquired within the timeout, the statement errors instead of sitting in the queue. Pair this with a retry with backoff loop in the deploy script rather than a bare failure, the retry gives transient long running queries time to clear on their own.
If it rewrites, or needs a wide lock on a hot table, don't run it directly. Move to an online mechanism (, ) or split it into expand/contract phases. This lesson is about diagnosing the risk; L05 and L07 cover engineering around it once you've diagnosed it as dangerous.
Rehearse against a production shaped copy, same row count, same index set, ideally the same hardware class, because rewrite duration scales with table size and a 50k row staging table will not reveal a 40 minute production rewrite, and a quiet staging environment has no long running transactions to reveal queue pileup risk (see L08).

60 second decision checklist, for when you just need a go/no go before a deploy window:
I have the literal statement, not a paraphrase of it (exact types, exact default expressions).
I know the production engine version, not "whatever we usually run."
I've classified it as metadata only or rewrite using the table below, for that version.
I've queried for long running transactions on the target table right now.
I have a lock timeout/lock wait timeout set, not an open ended wait.
If it rewrites or needs a wide lock, I've routed it to L05/L07 instead of running it raw.
I've run it against a production shaped copy and measured actual duration.

If any box is unchecked, that's the risk you're carrying into the deploy, not a formality you skipped.

Produce the artifact.

Annotated lock risk table for the five operations named in this lesson. "Rewrite?" means the engine physically rewrites every existing row. "Lock" is the strongest lock held during the operation. "Scales with table size?" tells you whether duration is a function of row count, independent of lock queue wait time (which can dominate regardless of this column, see the worked example above).

Postgres.

MySQL (InnoDB, 8.0 baseline, version deltas called out explicitly).

Worked example, applying the table to a real ticket. Say a ticket asks for on a Postgres 13 database with an orders table at 300M rows. Row two of the Postgres table applies: PG13 is above the PG11 threshold, is a non volatile constant, so this is Low risk, metadata only, the danger isn't the rewrite, it's purely whether step 4 (checking pg stat activity) turns up a long running transaction on orders at deploy time. If it does, that's a "wait for it to clear or set lock timeout and retry" situation, not a "redesign the migration" situation. Contrast with the same ticket against a MySQL 5.7 database: there is INPLACE, not INSTANT, it rebuilds the table. On 300M rows that's a real duration operation, and the right move is checking L07 for an online tool rather than running it directly against production.

Pitfalls.
"It's just an ADD COLUMN, it's always instant."
True only above specific versions and only for constant, non volatile defaults. A, or a deploy target still running Postgres 10 / MySQL 5.7, turns "instant" into "full rewrite," and nobody notices until the table is big enough for it to matter.
Trusting as a guarantee instead of a request.
MySQL will error if it can't honor / for your exact statement, which is actually the safe failure mode, because it tells you loudly. The dangerous version of this mistake is omitting the clause entirely and letting MySQL silently fall back to COPY.
Lock queue pileup from an unrelated long running query.
The classic incident, detailed in the worked example above: a nightly analytics job or an app side SELECT left open in a transaction is still running when the migration fires. The migration's lock request queues behind it, and because lock grants queue in arrival order, every ordinary request behind the migration queues too. From the outside this looks like "the database is down." The on call engineer often can't find anything wrong with the migration itself, because the migration isn't slow, it's waiting.
/ surprise rewrite.
Widening a varchar feels the same as narrowing one, or converting text to int. One is metadata only; the others silently rewrite the whole table plus every dependent index. Test the exact type change on a production shaped copy, don't reason by category.
taking a full table scan under an exclusive lock (Postgres).
Adding directly forces Postgres to scan every row to prove no NULLs exist, under, for the whole scan. The safe two step pattern:

On PG12+, a subsequent can skip its own scan entirely, because the validated check constraint already proves the invariant.
Running DDL without a lock acquisition timeout during business hours.
Without lock timeout/lock wait timeout, a queued ALTER sits indefinitely, and so does everything behind it, until a human notices and manually kills a session. With a timeout set, the ALTER fails fast and loudly, and a retry loop (or the human) gets a clear signal instead of a silent stall.
failing and leaving an INVALID index behind.
It doesn't clean up after itself. An invalid index still consumes disk and can confuse the planner or cause errors on the next attempt, until you explicitly and retry.
Staging doesn't reproduce either risk axis.
A staging table with 1% of production's row count won't reveal rewrite duration, and a quiet staging environment has no long running transactions to reveal queue pileup risk. Rehearsing on a production shaped copy (L08) is the only way to see either failure mode before it's live.
Rebuild based DDL on MySQL replicas causing replication lag or false failover.
A COPY algorithm change, or a pre 8.0.29, replays as a rebuild on each replica. On statement based or even row based replication this can serialize behind normal traffic and spike replica lag, which can then trip lag based alerting or failover logic that has nothing to do with the migration's actual intent.
Postgres physical replicas stalling on AccessExclusiveLock replay.
Streaming replicas apply WAL records serially, including the AccessExclusiveLock acquisition for a rewrite based ALTER. While the replica replays that record, hot standby queries holding a conflicting lock on the same relation can be canceled outright (a "recovery conflict"), or replay itself pauses until max standby streaming delay is hit. A rewrite that's merely slow on the primary can turn into query cancellations or growing replica lag on every read replica downstream, mirror the MySQL replica risk above, don't assume it's MySQL only.

Terms used., the general hazard that a DDL statement needs some lock to run, that lock can conflict with ordinary application traffic, and the wait to acquire that lock can block far more traffic than the DDL's own work would suggest., the axis of whether a DDL operation only edits the catalog entry describing a table (cheap, size independent) or physically rewrites every existing row (expensive, proportional to table size and I/O)., the fact that lock strength, lock names, and which operations qualify for a cheap path are defined per engine and per version, not by the SQL standard; the same statement can be free on one engine/version and an outage on another., Postgres's strongest lock mode; conflicts with every other lock mode, including a plain SELECT's. Most forms take this.
ShareUpdateExclusiveLock, a weaker Postgres lock that conflicts with other DDL and with itself, but not with ordinary reads/writes; used by and.
Metadata lock (MDL), MySQL's mechanism for protecting table structure; every statement, including a plain SELECT inside an open transaction, holds an MDL on the tables it touches for the life of the transaction, which is exactly what a queued ALTER has to wait behind., MySQL's classification of how an is executed: INSTANT (catalog only), INPLACE (rebuilds in place, may or may not block concurrent DML), COPY (builds a full shadow table and swaps it in)., the concurrent DML permission MySQL grants (or is asked to grant) during an online DDL operation, independent of the algorithm used.
Lock queue pileup (lock queue starvation), the failure mode where a pending exclusive lock request blocks not only its own operation but every subsequent compatible request that arrives after it, because grants are processed roughly in arrival order.
Binary coercible, a Postgres type change is binary coercible when the new type's on disk representation is identical to the old one (e.g. widened, ), which is what allows the change to skip a rewrite.

Going deeper.
L01 What a Migration Actually Is./L01 what a migration actually is.md, the versioned code framing this lesson assumes.
L03 Writing Migrations You Can Actually Undo./L03 writing migrations you can undo.md, what happens after a lock risky change ships and needs to be reversed.
L05 The Expand Contract Pattern./L05 the expand contract pattern.md, how to turn a risky single step ALTER (like adding ) into a sequence of individually cheap, individually safe steps.
L06 Backfills: Moving Data Without Melting the Database./L06 backfills moving data safely.md, the batched/throttled alternative to letting a rewrite based ALTER do the work in one shot.
L07 Choosing Your Online Schema Change Mechanism./L07 choosing online schema change mechanism.md, when to reach for //CONCURRENTLY instead of the raw statement.
L08 Testing Migrations Like Production Code./L08 testing migrations like production code.md, how to rehearse a migration against a production shaped copy so rewrite duration and lock pileup risk both surface before they're live.
L10 The Architect: Governing Migrations Across an Org./L10 governing migrations across an org.md, turning this lesson's manual checklist into a review gate everyone follows., engine specific internals, MVCC, and catalog structure behind the lock behavior described here., storage engine fundamentals (row formats, page rewrites) that explain why some changes require a physical rewrite., index build mechanics referenced in the rows above., for when a lock queue pileup is happening live: how to identify and safely terminate the blocking session., broader operational practice for scheduling and monitoring risky schema changes against SLOs.


Part 7. Writing Migrations You Can Undo.

L03, Writing Migrations You Can Actually Undo.

Intuition.

Every migration tool ships with an up and a down. Almost nobody tests the down. It sits there, unexercised, a comment more than a contract, until the night a deploy goes sideways and someone runs for the first time in production and discovers it either errors out on line one or, worse, "succeeds" while quietly deleting the data everyone needed back.

The mental model that fixes this: a migration is not a single artifact, it's a pair. The forward half changes the schema; the reverse half is supposed to put you back exactly where you started. Writing the reverse half is not busywork you do to satisfy a linter, it's where you're forced to answer the only question that matters under pressure: if this goes wrong, is there a way back, and have I actually walked it?

Most migrations are trivially reversible, add a column, you can drop it; create a table, you can drop it; add an index, you can drop it. The dangerous ones are the ones that look reversible but aren't: drop a column (the data's gone, "undo" just recreates an empty column with the same name), rename a column (the down works, but any deploy that ran in between wrote to the new name and that data is now orphaned on rollback), change a type in a lossy direction ( becomes truncates; going back doesn't un truncate), or backfill and delete in the same migration (the delete is a point of no return baked into what looked like a routine step). Your job in this lesson is to learn the difference between "there's an inverse SQL statement" and "there's an actual way back," and to build the habit of writing and testing the down migration every time, not just when it's convenient.

What's actually happening.

Reversibility is a spectrum, not a boolean. Three buckets:
Fully reversible, no information loss. / on a nullable column with no data written yet. /. / before anything writes to it. Running up then down returns the database to a byte for byte equivalent schema and dataset.
Structurally reversible, but with a caveat. Renaming a column: the down migration can rename it back, but only if nothing wrote to the new name in the window between up and down, which in a live system with in flight deploys is never guaranteed (see L04 on deploy/migrate decoupling). Widening a type (int becomes bigint): reversible in principle, but if any value now exceeds int range, the down migration will fail or truncate. The SQL exists; whether it's safe to run depends on what happened to the data while the new schema was live.
Not reversible, full stop., TRUNCATE, any DELETE/UPDATE that overwrites values without keeping the old ones somewhere. There is no SQL statement that reconstructs data you didn't preserve. A "down migration" for a dropped column that just re adds the column with the same name and type is not an undo, it's an empty column wearing the old column's name. This is the trap: it looks like a valid down.sql, it runs without error, and it gives everyone false confidence that rollback works.

The point of no return. Every migration sequence has a moment after which "roll back" stops being a real option and the only path is "roll forward and fix it." That moment isn't always the migration that drops data, it can be earlier. Once application code has been deployed that depends on the new schema (reads a new column, expects a NOT NULL constraint, calls a new stored procedure), rolling the schema back breaks the running app, even if the down.sql itself would execute cleanly. Reversibility of the schema and reversibility of the system are different things. This is why rollback strategy has to account for what's deployed, not just what's migrated, a theme this lesson sets up and L04 (deploy/migrate decoupling) and L09 (cutover) build on directly.

A worked comparison across the three buckets, same table, three different operations:

The pattern to notice: reversibility isn't a property of the SQL keyword (ADD vs DROP vs RENAME), it's a property of whether information is destroyed and whether anything downstream depends on the new state before you'd roll back. Two migrations that look structurally similar ( twice, in different tables) can have very different real world reversibility depending on how quickly and how widely the new name gets consumed.

Two different "undo" strategies exist, and conflating them causes outages:
Roll back: run the down migration, returning the schema to its prior state. Fast, but only safe for genuinely reversible operations, and only before dependent code or data makes it unsafe.
Roll forward: write a new forward migration that fixes the problem, and deploy that. Slower to author under pressure, but it's the only option once you've crossed the point of no return, and it's often the safer option even before that point, because it doesn't require reasoning about "what got written to the new schema in the meantime."

A mature migration practice defaults to roll forward as the primary incident response and treats roll back as a narrow tool for the specific, verified reversible operations early in a deploy window, not a universal safety net.

How this shows up differently by tooling. The concept is universal; the mechanics differ:
Rails (ActiveRecord): reversible operations (add column, create table, add index) can use a single change method and Rails infers the down automatically. Irreversible operations (remove column, raw SQL via execute) require an explicit up/down pair, and Rails will raise if you use change for something it can't invert. That exception is a gift: it's the framework telling you "you're in bucket 3, stop and think," not an obstacle to route around with a bare rescue.
Django: migrations are auto generated from model diffs, and reverse operations are inferred the same way, RemoveField has no real inverse, so Django's reverse code for a RunPython data migration has to be written by hand, and if you omit it, migrate back will simply refuse to run that step. Same signal, same lesson: an omitted reverse isn't neutral, it's a hard stop.
Flyway / Liquibase: no automatic inference at all, you write versioned or undo SQL yourself, which is more work but forces the explicit reasoning this lesson is about; there's no framework magic to accidentally trust.
Alembic (SQLAlchemy): upgrade/downgrade are both hand written Python; nothing stops you from writing a downgrade that "succeeds" while being semantically wrong, which is exactly why the round trip test in the workflow below matters more than the tool's happy path.

The takeaway: whatever tool you use, treat "the framework generated a down for me" as a starting draft to audit against the checklist below, not a finished answer, inference tools are good at inverting shape, not at knowing whether data survives the round trip.

Turning "not reversible" into "recoverable": three ways to preserve data before you destroy it. None of these make an operation truly reversible, they make it recoverable, which is the honest ceiling for anything in bucket 3, but they're the difference between a bad afternoon and a genuine incident:
Archive table (used in the artifact below). before the destructive step. Cheapest to implement, easiest to reason about, but it's a manual, one off snapshot, it captures a moment, not an ongoing history.
Soft delete first, hard delete later. Instead of or DELETE, flip a deleted at timestamp or move rows to a deleted shadow table, and only run the physical destructive operation after a retention window has passed with no one needing the data back. This turns one irreversible migration into two migrations with a safety gap between them, the same expand contract shape as the code level version in L05.
Rely on existing durability instead of a bespoke snapshot. If your database already has point in time recovery, WAL based backups, or CDC (change data capture) streaming every write to a log, you may already have a recovery path for anything you're about to drop, but verify the retention window covers your migration's risk window before you count on it. "We have backups" is not the same claim as "we have a backup that still covers the row we need, three weeks from now."

Pick the technique that matches the blast radius: a rarely used internal column might only need option 3 (existing backups); a customer facing field everyone will ask about needs option 1 or 2, explicit and fast to query.

Named failure modes you'll recognize once you've seen them:
"The Phantom Restore." A ships with a down.sql that re adds the column. Six weeks later an incident forces a rollback. The down runs, everyone breathes out, until support tickets start arriving asking where a field's data went. The column came back; the data didn't. Nobody had run the round trip, so nobody knew until customers found out first.
"The Orphaned Write." A column gets renamed old name becomes new name. The down migration renames it back. In between, a deploy running the new code wrote several thousand rows under new name. The rollback "succeeds" and silently strands that data under a name the old code never reads.
"The Late Discovery." A team confirms legacy status (from the artifact scenario below) has no readers, drops it, and two weeks later finds a quarterly reporting job, run monthly, so it hadn't fired yet, that still selects it. Because the column was archived before dropping, this is a one line restore instead of a data recovery project. Without the archive step, it would have been the latter.
"The False Sense of Transactional Safety." A multi statement down migration is wrapped in and assumed to be all or nothing. On an engine where DDL implicitly commits mid transaction, the second statement fails after the first has already taken effect, leaving the schema in a state that matches neither the up nor the down version, and no automatic rollback undoes it.

Each of these is preventable with the same two habits: preserve data before you destroy it, and actually run the down migration before you trust it.

The workflow.

Use this sequence every time you write a migration, not just for the risky ones, the discipline is what catches the ones that only look safe.
Classify the operation before writing SQL. Is it additive (new column/table/index), destructive (drop/truncate), or transformative (rename/retype/reshape)? This determines everything downstream, additive operations get a fast path, destructive and transformative ones get the full checklist below.
Write the up migration. Keep it to one logical change. A migration that adds a column and backfills it and adds a constraint on it is three migrations wearing a trench coat, and it makes the down migration three times harder to reason about.
Write the down migration in the same commit, same PR. Not "I'll add it later." If you can't write a down, that's information, it tells you this operation needs the expand contract pattern (L05) instead of a single migration, not that the down is optional.
Ask the reversibility question explicitly (see checklist below) and record the answer in the migration's description/comment. Future you and the on call engineer at 2am need this written down, not re derived from first principles while a dashboard is red.
Test the round trip in CI or locally against a production shaped copy: run up, verify schema and sample data, run down, verify you're back to the pre migration state, same schema, same data, not just "no error thrown." An empty down.sql that drops a table without checking it's empty will "pass" a naive test and destroy data in the real run. If your migration tool supports it, wire this round trip into CI as a required check (see L08) rather than trusting individual authors to remember.
For anything destructive, decouple the destructive step from the deploy that makes it safe. Don't drop a column in the same release that stops writing to it, that's a same day double jump with no rollback window. Stop writing first (a code deploy), verify nothing broke for a real observation period (hours to days, not minutes), then drop the column in a later migration once you're confident nothing depends on it. This is the expand contract discipline previewed here and covered fully in L05.
If a step is genuinely irreversible, say so loudly, in the migration filename, a required comment field, or your team's migration review checklist, rather than shipping a down.sql that pretends otherwise. Silence here is what turns a known limitation into a 2am surprise.
Decide your incident response default before you need it, not during the incident. Write down, as team policy, "for irreversible migrations we roll forward; for the narrow set of verified reversible early window migrations we may roll back." Deciding this in the moment, under pressure, is how teams run a down.sql they never tested.

Produce the artifact.

Contrast case first, to calibrate. Here's what a genuinely trivial, fully reversible pair looks like, no archive table, no caveats, because nothing destructive happens in either direction:

That's the whole pair. No comments explaining data loss, because there isn't any, this is the bar every "simple" migration should be measured against. The moment you find yourself writing a paragraph of caveats in the down.sql, you've left this bucket and need the full checklist.

Now the real scenario: you're removing a deprecated legacy status text column from an orders table and replacing it with a new status v2 enum backed column that's been dual written for two weeks. This migration only runs after you've confirmed nothing reads legacy status anymore, so the drop itself is the last, safe step of an expand contract sequence, not a shortcut.

up.sql

down.sql

The one page "is this reversible?" decision checklist:

If any answer lands in the "not reversible" or "past the point of no return" column, your plan is roll forward, not rollback, write that down in the PR so the on call engineer doesn't waste an incident discovering it.

Wiring the round trip into CI, so it's not optional. The checklist above only works if someone actually runs it. A minimal CI job, pseudocode, adapt to your migration tool:

The key property: the assertion compares against a snapshot taken before the up migration ran, not against "no error was thrown." A down migration that runs cleanly but leaves the schema subtly different (missing an index, wrong default, wrong nullability) passes a naive smoke test and fails this one, which is the point. See L08 for wiring this pattern into a full migration testing pipeline, including production shaped data volumes and constraint checks beyond schema shape.

Pitfalls.
The cosmetic down migration. down.sql for a that just re adds the column with the same name and type, no data restoration. It runs clean, gives a false sense of safety, and loses data silently. Always ask "does this down actually restore the data, or just the shape?"
Never testing the round trip. A down migration that's never been executed is a hypothesis. Run it, in CI, against a seeded database, every time, not just for migrations you suspect are risky. The ones you don't suspect are the ones that bite.
Combining a backfill and a delete in one migration. in the same file means there's no checkpoint between "start trusting the new column" and "destroy the ability to check." Separate these into distinct migrations with a verification gap between them (see L06 on backfills as a separate phase).
Rolling back after code has moved on. The schema level down.sql might be perfectly reversible, but if a newer deploy already assumes the new schema, running the down migration breaks the running application, not just the database. Rollback decisions need to account for what's deployed, not just what's migrated, this is the seam between this lesson and L04.
Treating "the migration tool has a down method" as proof of reversibility. Frameworks (Rails, Django, Alembic, Flyway with undo scripts) make it syntactically easy to define a down, that says nothing about whether it's semantically correct. The tool enforces structure, not correctness.
Irreversible operations disguised as reversible. Type narrowing, precision changes (float becomes decimal), collation changes, and constraint tightening can all silently drop or reject data depending on what's already in the table. These need a data audit before you trust any down script for them, every single time, the audit result differs per environment.
No point of no return marker. If your migration history doesn't flag which migrations are genuinely irreversible, whoever's on call during an incident has to re derive that under pressure. Mark it in the filename or a required comment field, and enforce it in review (this feeds directly into L10's org level governance).
Rollback as the default incident response. Reaching for as the first move in every incident, without checking whether the specific migration in question is safe to reverse, turns a schema problem into a data loss incident. Roll forward should be the default; roll back is a narrow, pre verified exception.
Assuming the down migration is atomic just because it's wrapped in. Some engines (Postgres) run most DDL transactionally; others (MySQL for many DDL statements, historically) implicitly commit before and after DDL, so a "transaction" around a multi statement down migration doesn't actually give you all or nothing behavior. Know your engine's DDL transaction semantics before you rely on rollback within a migration as a safety net (see L02 for lock behavior, which is closely related).
Forgetting that "reversible" is a point in time property. A migration that was safely reversible the day it shipped can become irreversible six months later once three other features depend on the new shape. Down scripts age. If your rollback plan for an incident references a migration from months ago, re verify reversibility against today's dependencies, not the ones that existed when it was written.
Writing the down migration by mentally inverting the up migration instead of testing it. becomes looks obviously correct by inspection, and usually is, but "obviously correct by inspection" is exactly the failure mode this lesson is about. The round trip test exists precisely because inspection misses the cases where a default value, a trigger, or an existing constraint makes the "obvious" inverse behave differently than expected.

Terms used.
Forward migration (up): the script that applies a schema or data change, moving the database from version N to N+1.
Reverse migration (down): the script intended to undo a forward migration, returning the database from N+1 to N.
Reversible operation: a change where the down migration restores both the schema and the data to their pre migration state, verifiable by a round trip test.
Irreversible / destructive operation: a change that discards information (dropped columns/tables, truncates, lossy type narrowing) such that no SQL statement can reconstruct the original state without a separate backup.
Point of no return: the moment, which may be a migration, a deploy, or the passage of time with live writes, after which rolling back is no longer safe or possible, even if a down.sql technically exists.
Roll back: reverting to a prior state by running the down migration.
Roll forward: fixing a problem by writing and deploying a new forward migration, rather than reverting.
Archive/snapshot table: a table used to preserve data that a destructive migration is about to remove, enabling a genuine (not cosmetic) restore if needed.
Round trip test: running up then down against a representative dataset and confirming the result matches the pre migration state, used to validate that a down migration actually works.
Cosmetic down migration: a down script that restores schema shape but not data, syntactically an "undo," semantically a data loss disguised as a fix.
Restore (vs. undo): recovering previously preserved data from an archive/snapshot after a destructive operation; distinct from a true undo because it depends on the archive step having been taken in advance.
N 1/N+1 compatibility window: the period during a rolling deploy where old and new application code run against the same schema simultaneously; covered fully in L04, but it's the reason "the app already depends on the new schema" (checklist Q5) can happen before you expect it.
Expand contract pattern: spreading a schema change across an additive ("expand") phase and a later destructive ("contract") phase, separated by a verification window, so the irreversible step is never bundled with the change that makes it safe; covered fully in L05.

Going deeper.
Read your migration tool's actual down/downgrade implementation for a migration you consider "obviously safe" and try to break it: seed data, run up, mutate a row in a way your team plausibly would in production, then run down. See what survives.
Look at./release management/ index.md and./incident response/ index.md for how rollback decisions fit into a broader incident response process, the migration level checklist here is one input to a bigger "should we roll back or roll forward" call./postgresql/ index.md and./sql server/ index.md each have engine specific gotchas for what's truly atomic/reversible within a transaction (DDL transactionality differs, Postgres wraps most DDL in transactions safely, others don't), worth knowing before you trust a wrapper around a migration.
Next./L04 decoupling deploy from migrate.md, the point of no return problem in this lesson (Q5 in the checklist) is really a symptom of deploy and migrate being coupled; L04 covers the N 1/N+1 compatibility window that makes rollback safe or unsafe in the first place.
Also relevant./L05 the expand contract pattern.md, which is the structural answer to "how do I make an irreversible looking change reversible", spread the irreversible step across deploys instead of trying to make one migration do it all.

Self check exercises:
Pull up the last five migrations your team merged. For each, apply the decision checklist above. How many have a down migration that's actually been executed, versus one that was written and never run?
Take the artifact's up.sql/down.sql pair, seed a scratch database, run up, then simulate the "missed dependency" scenario by writing a row through the old column path after the up but before the down. Run the down and see exactly what gets lost, this is the fastest way to internalize why "restore" and "undo" aren't the same word.
Find a migration in your history classified as "reversible" by your framework's tooling (Rails change, Django auto reverse) and manually verify, using this lesson's checklist, whether it's actually safe to roll back today, not the day it shipped.

Sibling lessons in this guide.
L01./L01 what a migration actually is.md
L02./L02 reading the lock behind the alter.md
L03./L03 writing migrations you can undo.md (this lesson)
L04./L04 decoupling deploy from migrate.md
L05./L05 the expand contract pattern.md
L06./L06 backfills moving data safely.md
L07./L07 choosing online schema change mechanism.md
L08./L08 testing migrations like production code.md
L09./L09 the cutover dual writes shadow reads.md
L10./L10 governing migrations across an org.md


Part 8. Decoupling Deploy From Migrate.

L04, Decoupling Deploy From Migrate.

One line: Model deploy and migrate as two independent axes and design code that
tolerates both the old and new schema during the gap between them.

Intuition.

You have two levers on the machine: the code lever and the schema
lever. New engineers treat them like one lever, "we're shipping the change", because in a PR they land in the same commit, get reviewed together, and
get talked about as a single unit of work. In production they are never one
lever. The schema migration runs as its own step (a CI job, a manual, a Terraform apply) with its own start time and its own
duration. The code deploy runs as its own step (a rolling restart, a canary
ramp, an app store review) with its own start time and its own duration.
Nothing forces these two timelines to start or finish together, and at any
real scale, more than one pod, more than one region, more than one client
version in the wild, they can't finish together, because "finish" for a
rolling deploy means "every last instance, including the one that
autoscaling spun up from a stale image thirty seconds ago, is now running new
code," and that is not a single instant.

So the question this lesson answers is not "how do I make deploy and migrate
atomic", you can't, and chasing that is how you end up doing 2am maintenance
windows forever. The question is: given that old code and new code will
both run against whatever schema exists at that moment, and old schema and
new schema will both be hit by whatever code exists at that moment, which of
the four combinations are you willing to guarantee work, and which have you
just never checked?

That's the whole lesson. Everything below, the workflow, the artifact, the
pitfalls, is about making that check explicit instead of accidental.

What's actually happening.

Why the two axes drift apart in practice. A rolling deploy to even a
small fleet takes minutes: Kubernetes drains and replaces pods a few at a
time, a canary sits at 5% traffic for twenty minutes before promotion, a
blue/green swap still leaves the "blue" environment serving something
until DNS/load balancer weights fully shift. During that window, both code
versions are live simultaneously and both are hitting the same database.
Migrations have their own independent timeline: a metadata only
finishes in milliseconds (see L02), while a backfill of
a 200M row table, throttled to avoid saturating I/O, takes hours or days and
is itself a gradual process, some rows have the new column populated,
some don't, for the entire duration (see L06).

Where "old code" actually keeps running longer than you think:
Rolling/canary pods, the obvious case, minutes to tens of minutes.
Autoscaling groups, a traffic spike after your deploy "finished" can
launch a fresh instance from a launch template or AMI baked before the
deploy, resurrecting old code hours later.
Background workers and cron jobs, often deployed on a separate,
slower cadence than the request serving fleet.
Read replicas, can lag behind primary DDL replication, serving
old schema reads even after the primary reports the migration complete.
Multi region deployments, region B may not get the migration or the
code for minutes to hours after region A.
Long lived external clients, mobile apps, third party API
integrations, cached SDKs. You don't control when these update, so this
version of "old code" can mean a release from a year ago, not a minute ago.

Naming the axes. Borrowing vocabulary from Kubernetes API versioning and
event schema design: code must be compatible with the schema one step behind
it and one step ahead of it, this is N 1 / N+1 compatibility.
Concretely:
N+1 compatibility (old code, new schema): if the schema has already
migrated forward but some instances are still running the previous code
version, those old instances must not break.
N 1 compatibility (new code, old schema): if new code has started
rolling out before the migration has finished everywhere, a lagging
replica, an un migrated region, a rollback that reverted code but not
schema, that new code must not break either.

Code written to satisfy both is what this guide calls dual schema tolerant
code: it doesn't assume a single schema shape. It reads defensively (falls
back when a new column is absent or null), writes redundantly during the
transition (dual writes to both the old and new representation), and is
gated so the reliance on the new shape can be turned on independently of
the deploy of the code that knows about it, a feature flag, not a code
branch.

Deploy migrate decoupling is the design discipline of splitting every
schema affecting change into steps that are each safe in isolation, in
either arrival order, for the entire overlap window, rather than
designing one atomic "the change" and hoping the rollout finishes before
anyone notices the middle.

The workflow.
Name the end state, then work backward to an additive first step.
What should the schema and code look like when this is fully done? Now
ask: what's the smallest schema change that gets you partway there
without requiring any code to understand it yet? That's your expand
step (full multi release pattern in L05), this lesson proves that one
step is safe to decouple, not the whole arc.

Not every change type is equally additive by default, classify before
you write the migration:

Anything in the "No" rows needs an expand first rewrite before it's safe
to decouple: add then migrate then remove, never a single in place edit.
Write the code change to tolerate the schema both before and after that
step, gated by something you can flip without a deploy (env var,
feature flag, config table). Reads use a fallback/coalesce; writes go to
both the old and new shape if both still exist.
Enumerate the four combinations explicitly, old code no old schema,
old code no new schema, new code no old schema, new code no new schema, and for
each, write down what actually happens when that combination hits the
database. Don't skip the two "crossed" cells; they're the ones nobody
tests by default because in a passing CI run and a local dev environment,
code and schema are always in lockstep.
Fix any cell that fails by either changing the code (broaden the
tolerance) or changing the migration (make it more additive, split it
further) until all four pass, or until you've established a hard
ordering constraint you can enforce mechanically (e.g., "migration must
be confirmed complete before deploy starts" as a CI gate, not a hope).
Sequence the release: run the migration, confirm it (query the
schema, don't assume the job's exit code is enough), then start the
code deploy. Never merge the two into a single deploy step that a
rollback would try to undo as one unit, code rollback and schema
rollback need to be independently safe, which is exactly what your
matrix just proved or disproved.
Roll the code out fully and verify old code is actually gone before
you rely on the new schema being universally understood, check deploy
status and a runtime signal (see Pitfalls: version tagging), not just
"the deploy pipeline said 100%."
Only after that is it safe to schedule the destructive follow up
(dropping the old column, tightening a constraint), that's a new,
separate deploy/migrate pair with its own matrix, covered in L05.

Produce the artifact.

The real change: an auth service backed by Postgres has a users table
with an email column used for login. Product wants to rename it to
email address to match a new naming convention used elsewhere. The service
runs as a fleet of pods behind a load balancer with a rolling deploy (10%
canary, ramping to 100% over 30 minutes); the schema migration runs as a
separate CI step that must complete before the deploy job is allowed to
start.

Attempt 1, the naive rename (what most people try first):

Verdict: 2 of 4 cells fail, in both directions. There is no ordering of
"migrate then deploy" or "deploy then migrate" that avoids an outage window, the two failing cells sit on opposite sides of whichever order you pick.
A plain is fundamentally incompatible with a rolling
deploy, independent of how careful your release process is.

Old code pods keep querying the renamed column for the rest of the rollout window, failing every request until they're replaced.

Attempt 2, expand step with dual schema tolerant code:

Verdict: 3 of 4 cells pass. The one remaining failure is a single,
one directional ordering constraint, new code must never reach the database
before the migration commits, and that's something you enforce
mechanically with a CI gate ("deploy job depends on migration job success"),
not something you have to hope the rollout timing accidentally avoids.
That's the measurable improvement an expand only, dual tolerant step buys
you over a naive in place change: it collapses an unenforceable timing
problem into an enforceable ordering dependency.

Build your own matrix before you ship: write the actual query/DDL for
each cell, run it (or trace it) against each schema state, and mark
PASS/FAIL for real, not from intuition. If any cell fails for a reason
other than "new code before migration commits," your migration isn't
additive enough yet; split it further using the change type table above.

Pitfalls.

Terms used.
deploy migrate decoupling, treating code deployment and schema
migration as two independent processes with independent timelines, rather
than one atomic release, and designing so any interleaving of their
completion order is safe.
N 1 / N+1 compatibility, the requirement that new code work against
the previous (N 1) schema state, and that old code (from the previous
deploy, still running during rollout) work against the new (N+1) schema
state, for the full duration both can coexist in production.
dual schema tolerant code, application code written to operate
correctly against more than one schema shape at once: defensive/fallback
reads, redundant/dual writes, and reliance on a new shape gated by a flag
independent of the code deploy itself.
expand step, an additive only schema change (new nullable column, new
table, new index) that requires no code to understand it yet and is
therefore invisible to old code; see L05 for the full expand contract arc.
rolling deploy / canary, a deploy strategy that replaces or
introduces new code instances gradually rather than all at once,
guaranteeing an overlap window where both code versions are live.
feature flag gating, flipping behavior (e.g., "start reading from the
new column") via configuration rather than a code deploy, so reliance on a
schema change can be turned on/off independently of, and faster than, a
redeploy.
compatibility matrix, the 2 no 2 (or larger, for multi step migrations)
table of old, new code crossed with old, new schema, with each cell
marked for what actually happens, used to prove a change is safe to
decouple before shipping it.

Going deeper.

Sibling lessons: L03
Writing Migrations You Can Actually Undo, the rollback cell in this lesson's matrix depends on migrations being
reversible in the first place. L05
The Expand Contract Pattern, takes
the expand step proven safe here and carries it through backfill and the
destructive contract phase. L06
Backfills: Moving Data Without Melting the Database, the batched job that closes the gap between "column exists" and "column is
reliably populated" in the dual write window. L09
The Cutover: Dual Writes, Shadow Reads, and the Flip, goes deep on the dual write/shadow read mechanics only sketched here. L10
The Architect: Governing Migrations Across an Org, makes this matrix a mandatory checklist item in review, org wide.

Corpus guides./release management/ index.md for rolling deploy and
canary mechanics in depth./cicd pipelines/ index.md for wiring the
"migration must confirm before deploy starts" gate into your pipeline./backend architecture patterns/ index.md for feature flag and
dual write patterns as general architecture tools, not just migration tools./distributed systems/ index.md for why "atomic multi node rollout" is
a fundamentally unavailable guarantee, not a tooling gap./incident response/ index.md for what to do when you discover a
failing cell in production instead of in review.


Part 9. The Expand Contract Pattern.

L05, The Expand Contract Pattern.

Intuition.

You need to rename a column. user email should really be called email. In a world where you could stop the universe, take the database offline, rename the column, redeploy the app, and turn the universe back on, this would be a two minute job. You don't live in that world. Your app has multiple instances rolling out one at a time. Your database is serving live traffic during the deploy. And your ORM has the old column name compiled into every running process until the rollout finishes.

If you rename the column in one migration and ship the code that expects the new name in the same deploy, there is a window, seconds to minutes, depending on your rollout, where old code (expecting user email) is running against a schema that no longer has it. Every request that hits an old code instance during that window throws a 500. If the deploy fails partway and auto rolls back, now you've got old code stuck permanently pointed at a schema that isn't there anymore, and you're paging someone at 2am to manually reconcile it.

The expand contract pattern is the fix, and it's older than "expand contract" as a name, it's sometimes called parallel change. The idea: never make a single atomic move that both changes the schema and requires the code to match instantly. Instead, split the change into three deploys, each of which is safe on its own, each of which can sit in production for hours or days without breaking anything, and each of which you can halt or reverse independently.
Expand, add the new thing alongside the old thing. Nothing is removed. Old code keeps working exactly as before.
Migrate, move the data, flip the code to read/write the new thing, while the old thing is still there as a safety net.
Contract, once you're confident, remove the old thing.

Three PRs. Three deploys. Three points where you can stop, look around, and decide "yes, continue" or "no, revert this one step" instead of betting the whole rename on one shot.

Each phase is its own deploy that can bake or revert on its own before the next one begins.

What's actually happening.

The core insight is that a schema change and a code change are two different kinds of risk, and expand contract refuses to let you take both at once.

Why "atomic rename" fails in production. A column rename is DDL. On most engines this is fast, often just a catalog metadata update, no table rewrite (see L02 for which ALTERs are cheap vs. expensive). The danger isn't the ALTER's runtime. It's that the moment it commits, every piece of running code that references user email, in a SELECT, an INSERT, an ORM mapping, a reporting query, a downstream ETL job, starts failing. And "every piece of running code" is not one thing during a rolling deploy. It's a mix of old code and new code instances for the entire rollout window (see L04 for the N 1/N+1 compatibility window this creates). You cannot atomically swap the schema and every process's code at the same instant. Something is always briefly, or not so briefly, out of sync.

Expand contract removes the "must happen at the same instant" requirement entirely by making the schema a strict superset during the transition. Both the old name and the new name (or old shape and new shape) exist simultaneously. Old code uses the old one. New code uses the new one. Neither breaks. You're trading "one risky instant" for "a longer but safe window," which is almost always the correct trade in a system serving live traffic.

The three phases, mechanically, for a rename:
Expand, additive, non blocking on most engines, doesn't touch user email. Deploy application code that dual writes: every write to user email also writes the same value to email. Reads still come from user email. This deploy is a no op from the user's perspective. If you have to roll it back, you drop a column nobody reads from yet. No data loss, no user impact.
Migrate: Backfill email for all rows that existed before the dual write went live (see L06 for how to do this safely, batched, throttled, idempotent). Once backfilled and dual writes have been running long enough to prove email and user email agree, flip application reads to come from email instead of user email (keep writing both, for now, this is the dual write/shadow read discipline from L09). This deploy is where the actual behavior change happens, and it's reversible: revert the read flip and you're back to reading user email, which still has current data because you never stopped writing it.
Contract: Once reads have been on email for a while with no incidents, stop writing to user email (drop the dual write code), and in a later migration. This is the destructive, hard to reverse step, which is exactly why it's saved for last, done only after the first two phases have proven themselves in production, and done as its own deploy so a bad contract doesn't take the expand and migrate work down with it.

Why three separate deploys and not fewer. You could technically expand and migrate in the same PR. Some teams do, for low stakes tables. But the value of keeping them separate scales with the table's blast radius: a shared, high traffic, multi team table (users, orders, accounts) warrants three independently deployable, independently revertible steps because the cost of getting the migrate step wrong (bad backfill, wrong read flip) is high and you don't want to be untangling it while also worrying about whether the additive expand step is implicated. Separating them means when something breaks, you know from which deploy, and reverting one deploy doesn't force you to also revert unrelated ones.

What generalizes beyond renames. Expand contract isn't just for renames. Same pattern for:
Changing a column's type (VARCHAR to ENUM, INT to BIGINT): add new typed column, dual write, backfill, switch reads, drop old.
Splitting one table into two: write to both shapes, backfill, switch reads to new tables, stop writing old shape, drop old table.
Changing a foreign key's target: add new FK column, backfill, switch joins, drop old FK column.
Tightening a constraint (, a CHECK): can't just add the constraint if existing rows violate it, you expand by backfilling nulls to a default first, verify zero violators, then add the constraint as its own contract like step.

The name changes, the shape of "old thing / new thing" changes, but the three phase discipline, additive first, verify in the middle, destructive last, is the same lifecycle every time.

The workflow.
Identify what's additive and what's destructive in the change you want. Adding a column, adding a table, adding an index: additive, safe to ship alone. Dropping a column, dropping a table, renaming in place, tightening a constraint: destructive or blocking, must come last and only after the additive+migrate steps have proven out.
Design the transition state. For a rename, that's "both columns exist, dual write active." For a type change, that's "both columns exist, both populated, app reads the old one." Write this down before writing any code, it's the artifact both PRs number 1 and number 2 are building toward.
PR 1 (Expand): migration adds the new column/table/index (nullable or defaulted so it doesn't lock/block, see L02); application code changes to dual write. Ship it. It should be invisible to users. Bake time: hours to a few days, long enough to confirm dual writes are actually happening and not erroring silently.
Backfill (its own migration, own deploy or run, see L06): populate the new column for all pre existing rows. Batched, checkpointed, safe to pause/resume.
Verify equivalence. Before flipping reads, spot check or fully compare old vs. new values (a shadow read / dark read comparison, per L09). This is the step people skip and regret.
PR 2 (Migrate): flip application reads to the new column. Keep dual writing to the old column, this is your instant revert path if the new column turns out to have subtly wrong data or the flip surfaces an application bug. Bake time: long enough to be confident, often a full business cycle for a table that matters.
PR 3 (Contract): stop writing to the old column (small code change, separate from the DDL). Deploy and confirm nothing references it (grep the codebase, check query logs / slow query logs, check downstream consumers like ETL or reporting). Then, in a later migration, drop the old column. This is the one way door, treat it with the caution described in L03's rollback discussion.

Each of these three PRs should pass through your normal migration review and CI gates (L08) independently. Don't bundle them into one PR "to save time", that defeats the entire purpose.

Produce the artifact.

Real scenario: renaming users.user email to users.email on Postgres, with a Rails style app (the same shape applies to any ORM/migration framework).

PR 1, Expand: add column + dual write

Ship this alone. Verify in production logs/metrics that email is being populated on every new/updated row. Nothing user visible changes.

Migrate, backfill (separate script/job, see L06 for batching detail)

Run it, confirm returns 0.

PR 2, Migrate: flip reads to new column

Ship this. Bake for a defined period (e.g., one full week covering a billing cycle, if users.email feeds billing). Watch error rates and any downstream consumer of user email for drift.

PR 3, Contract: drop old column

Ship the code change (stop writing user email) first, confirm no errors and no remaining reader (grep the whole codebase, including reporting/BI queries and any downstream ETL, for user email). Then, in a later, separate migration, drop the column. Two separate deploys within "contract" for the same reason the other phases are separate: a code bug in "stop writing" is cheap to revert; a dropped column is not.

The 3 PR sequence, at a glance:

Pitfalls.
Skipping the bake time between phases. The entire value of expand contract comes from having a verified safe transition state sitting in production long enough to catch problems. Squashing all three PRs into one deploy window "because it's just a rename" reintroduces the exact atomic cutover risk you were trying to avoid.
Contracting too early. Dropping user email a day after flipping reads, before you've confirmed every downstream consumer (nightly ETL, a BI dashboard, a partner API that reads directly from a replica) has also moved off it. Grep isn't enough if other services or scheduled jobs touch the table, check query logs / pg stat statements over a full cycle (daily, weekly, monthly jobs) before contracting.
Dual write bugs that silently diverge. If the dual write logic has an edge case (e.g., only fires on save, not on update all or a raw SQL update used by an admin script or migration), email quietly drifts from user email for a subset of rows. The backfill catches the initial gap, but new drift after backfill goes undetected unless you have an ongoing equivalence check (L09) or a CHECK constraint / trigger as a backstop.
Making the "expand" step blocking. Adding a column with and no default, or with a default that isn't optimized on your engine version, can trigger a full table rewrite and long lock (see L02), defeating the "safe, invisible" promise of the expand phase. Add nullable first; enforce (if truly needed) as its own later step once backfilled, and check whether your engine supports adding via a + pattern to avoid a blocking scan.
Treating "contract" as optional and never doing it. Expand contract without the contract is just "expand and never clean up", you end up with a permanent zombie column, a dual write nobody remembers the reason for, and cognitive overhead for the next engineer wondering which of the two columns is real. Track the contract step as a tracked, scheduled follow up (a ticket with a target sprint), not a someday maybe.
Renaming instead of expand contracting because "it's such a small table." Small, low traffic, single consumer tables genuinely can sometimes take a direct rename in one deploy, that's a legitimate judgment call. The mistake is applying that same judgment to a shared, multi consumer, high traffic table out of habit or time pressure. Match the rigor to the blast radius.
Forgetting non application readers. Analytics warehouses, replication consumers (logical replication, CDC/Debezium pipelines), and cross team services reading your table directly are all "code that hasn't been updated yet" too, expand contract's safety net has to stay up long enough for them to migrate too, which is often much slower than your own app's deploy cycle.

Terms used.
Expand contract pattern: splitting a schema change into an additive "expand" phase, a data/read "migrate" phase, and a destructive "contract" phase, each independently deployable and reversible until the last step.
Additive first schema changes: preferring ADD over ALTER/DROP as the first move in any change, so the schema is always a strict superset during a transition and old code never breaks.
Multi deploy sequencing: deliberately spreading one logical change across several ordered, independently shippable deploys instead of one atomic cutover, so each step can be verified, bake, and be reverted on its own.
Dual writes: application code writing the same logical value to both the old and new schema shape simultaneously, so either can serve reads during the transition (detailed in L09).
Backfill: the batch job that populates the new column/table with derived values for rows that existed before the expand phase went live (detailed in L06).
Point of no return: the step (usually the DROP in contract) after which reverting requires more than a code/deploy revert, restoring dropped data needs a backup or full redo (see L03).
Shadow read / equivalence check: comparing old path and new path values before trusting the new path exclusively, catching dual write or backfill bugs before they become the sole source of truth (detailed in L09).

Going deeper.
L02 Reading the Lock Behind the ALTER, why the expand phase must stay to metadata only or low lock operations, and how to add without a blocking table scan.
L03 Writing Migrations You Can Actually Undo, the general theory of reversibility that the contract phase's "point of no return" is a specific instance of.
L04 Decoupling Deploy From Migrate, the N 1/N+1 compatibility window that expand contract is the concrete technique for surviving.
L06 Backfills: Moving Data Without Melting the Database, full detail on the batched, throttled, checkpointed backfill job used in the migrate phase.
L09 The Cutover: Dual Writes, Shadow Reads, and the Flip, the mechanics of dual writing and verifying equivalence before the read flip, referenced throughout this lesson.
L10 The Architect: Governing Migrations Across an Org, when expand contract becomes mandatory policy for shared tables, and how to get other teams' downstream consumers to actually migrate off the old column before you contract./data modeling/ index.md, schema design decisions that make future expand contract migrations easier or harder to begin with./release management/ index.md, deploy sequencing and feature flag infrastructure that expand contract's multi deploy cadence depends on./backend architecture patterns/ index.md, how service boundaries affect who else reads your table and needs to be accounted for before contracting.


Part 10. Backfills Moving Data Safely.

L06, Backfills: Moving Data Without Melting the Database.

One line: Separate the data migration from the schema migration and run it as a batched, throttled, resumable background job.

Intuition.

You've done the easy part. L05 the expand contract pattern L05 taught you to add the new column additively, sits next to the old. That took milliseconds. Nobody noticed.

Now you have to actually fill total cents for the 40 million existing rows. That's not a schema change anymore, it's a data change, and data changes at that scale behave nothing like DDL. A schema change touches metadata. A backfill touches every row. If you write it the way you'd write a one off script, you are not running a migration, you are running a denial of service attack against your own database.

Here's why. A naive single statement UPDATE over 40 million rows:
Opens one enormous transaction (on Postgres/SQL Server) that holds row/page locks for the entire duration, minutes to hours, blocking writers and sometimes readers on that table.
Generates a massive burst of WAL/binlog/transaction log traffic, which can fill disk, stall replication, and blow out your replica lag SLA.
Bloats the table (Postgres MVCC leaves dead tuples; needs a big autovacuum afterward) or fragments it (SQL Server page splits).
Cannot be paused. If it's 80% done and something goes wrong, disk fills, a lock timeout cascades, someone fat fingers a deploy, you either let it finish or roll back the entire transaction and lose all progress.
Has no way to answer "is it done yet" other than "did the statement return."

The fix is the same idea that shows up everywhere else in distributed systems: stop treating this as one big atomic operation and treat it as a stream of small, independent, retryable units of work. A backfill is a background job, not a migration step. It has its own lifecycle, start, pause, resume, monitor, finish, and it should survive a crash exactly the way any other production job would.

The mental model: the schema migration is instant and cheap; the backfill is slow and expensive; never confuse the two, and never let the backfill hold a lock that the schema migration wouldn't need to hold.

What's actually happening.

Why "just run an UPDATE" breaks in production.

Three separate physical constraints conspire against the naive approach, and they differ by engine, know which ones apply to yours.

That last row is the sneaky one. If a 40 million row single statement update fails at row 39 million for any reason, a constraint violation, a deadlock, someone killing the connection, your database now has to roll back 39 million rows of work, which on some engines takes longer than the update did. You waited two hours to end up exactly where you started, except the table is now locked for a third hour undoing it.

The batching model.

A backfill decomposes the single giant UPDATE into thousands of small transactions, each touching a bounded slice of rows, typically 500 to 20,000 rows depending on row width and table hotness. Each batch:
Selects a bounded range of rows that still need work.
Updates just that range, in its own short transaction.
Commits.
Records where it left off (the checkpoint).
Sleeps briefly to let replication, vacuum, and normal application traffic catch up.
Repeats.

This turns one lock held for two hours into ten thousand locks each held for tens of milliseconds. The application never sees a two hour stall, it sees a slightly busier table for however many hours the whole backfill takes, spread thin.

Picking your row selection strategy.

You need a stable way to say "give me the next N rows that still need work" without re scanning rows you've already done and without missing rows that arrive concurrently. Three common patterns, in order of preference:

1. Primary key range walking (best for large tables with sequential/indexed PKs).

Fast, uses the PK index, no full scan, trivially resumable, the checkpoint is the last id. This is the default choice for anything with a monotonic integer or UUIDv7 primary key.

2. Predicate based ("find the null ones"), simple but dangerous at scale.

Simple to write, but gets slower as the backfill progresses unless you have an index on (a partial index), because the database has to skip over an ever growing pile of already done rows to find the remainder. Fine for tables under a few million rows; add a partial index  if you go this route on anything bigger.

3. Cursor/keyset on an indexed timestamp (best when you want oldest/newest first, e.g. backfilling recent data first).

Use this when business priority says "new data matters more than old data" (e.g., backfill the last 90 days first so reporting is correct sooner, then mop up history).

Avoid OFFSET based pagination  for backfills. Offset pagination re scans and discards every row before the offset on every single query, it starts fast and gets quadratically slower as the backfill progresses. It is the single most common rookie mistake in backfill scripts.

Throttling: giving the database room to breathe.

Batching alone controls lock duration. It doesn't control lock frequency, you can still hammer the table with 5,000 row updates back to back with zero pause and cause the same replication lag and I/O contention you were trying to avoid, just spread across more transactions instead of one.

Throttling adds deliberate slack between batches:
Fixed sleep, simplest: between batches. Predictable, easy to reason about, easy to tune by hand.
Adaptive/feedback throttling, check a live signal before each batch and back off if it's unhealthy:
Replica lag (pg stat replication, ), pause if lag exceeds N seconds.
Active connections / lock wait count, pause if contention spikes.
CPU or I/O utilization on the primary, pause if above a threshold.

Adaptive throttling is worth the extra complexity on any table that's actively read from during business hours, or any backfill expected to run for many hours. A fixed sleep tuned for 2am traffic will still hammer the database if the job is still running at 10am peak.

Idempotency and checkpointing, the part that saves you at 3am.

The job will be interrupted. The deploy will restart the worker. The database will fail over. Someone will it to free up resources for an incident. The design question is not "how do I prevent interruption", you can't, it's "what happens the moment after."

Two properties make that moment safe:

Idempotent batches. Running the same batch twice must produce the same result as running it once. Prefer updates that are naturally idempotent:

The guard means re running this exact batch after a crash is a no op for rows already done, it only touches what's left. This is cheap insurance and you should add it even when you're confident the batch boundaries won't overlap.

Persisted checkpoint. The "where did I leave off" state must live outside the worker process, in the database, not in a variable in memory. A dedicated table works well and doubles as your monitoring surface:

The loop becomes: read checkpoint becomes process one batch becomes commit data change becomes commit checkpoint update (ideally in the same transaction as the batch, so a crash between the two can never leave them inconsistent) becomes sleep becomes repeat. On restart, the job reads last checkpoint from the table and picks up exactly where it stopped. No manual bookkeeping, no "which batch was I on" spreadsheet, no re running the whole thing from row 1.

The combination of range based batches, an idempotency guard, and a transactionally consistent checkpoint is what makes "kill 9 the worker mid backfill" a non event instead of an incident.

Data and checkpoint commit together, so a crash mid loop only ever replays one small batch, never the whole backfill.

The workflow.
Confirm the schema is already expanded. The new column/table must exist and be nullable/optional before backfill starts ( L05 the expand contract pattern L05 ). The backfill never creates schema, it only moves data into schema that's already there.
Size the table and estimate the run. (or an estimate from pg class.reltuples / information schema stats for huge tables, a real on 40M+ rows is itself expensive). Divide by batch size to get batch count; multiply by (batch time + sleep) to get a wall clock estimate. Tell people this number before you start.
Pick the row selection strategy, PK range walk, predicate with partial index, or timestamp cursor, based on table shape and business priority (see table above).
Choose batch size and throttle interval by testing on a staging replica of realistic size, not your 500 row dev fixture. Start conservative (small batch, longer sleep), measure replica lag and query latency impact, then tune up.
Build the checkpoint table and the idempotency guard into the batch query itself, not as an afterthought.
Add observability: log every N batches, expose somewhere a human can see it (dashboard, whatever's cheapest), and alert if the job stalls (no checkpoint movement for X minutes) or if.
Dry run on a production sized staging copy. Watch replica lag, lock wait times, and CPU under realistic concurrent load, not an idle staging box.
Run it during a low traffic window for the first hour, watching live metrics, then let it run unattended if it's stable, that's the whole point of building it as a resumable job instead of a maintenance window script.
Verify completeness with a count/checksum query before treating the backfill as done (see Pitfalls, "declared done without verifying").
Only then does the contract phase of L05 the expand contract pattern expand contract become safe to schedule, you cannot make the new column or drop the old column until every row has been backfilled.

Produce the artifact.

Artifact: Backfill job design doc for the orders.total cents example (adapt the specifics to your own table). Write this before you write the job, not after, it forces you to answer the questions that turn into 3am pages if left unanswered.

Pitfalls.
Running the backfill in the same deploy/migration step as the schema change. The schema change is milliseconds; the backfill is hours. Bundling them means your "migration" now holds a deploy pipeline hostage for hours, and a backfill failure blocks an unrelated deploy. Keep them as separate, independently triggerable jobs.
No idempotency guard on the batch UPDATE. Without (or equivalent), a crash and resume can double apply a transform. For that's catastrophic and silent, you won't notice until a customer's invoice is 100x too large.
Checkpoint and data write in separate transactions. If the data commits but the checkpoint update crashes before committing, you reprocess that batch, usually harmless with a good idempotency guard, but if the checkpoint commits and the data doesn't (crash between the two statements without a shared transaction), you skip a batch of rows forever and nobody notices until the completeness check, if you remembered to write one.
OFFSET based pagination. Quadratic slowdown as the backfill progresses; a job that takes 20 minutes at row 1 can take 6 hours by row 30 million. Always paginate by an indexed cursor value, never by row count offset.
No adaptive throttle, only a fixed sleep tuned for off peak hours. A backfill that starts at 2am and is still running at 10am will hammer the database exactly when it can least afford it, because the fixed sleep doesn't know traffic changed.
Declared done without verifying. "The job finished" (exit code 0, or the loop terminated) is not the same claim as "every row got processed correctly." Rows inserted during the backfill by concurrent application traffic can slip past a cursor that already moved beyond their PK/timestamp range. Always run a completeness query  as a separate, explicit verification step before the contract phase touches anything, this is the single most common way backfills quietly fail: the job "succeeds" but a few thousand rows never got touched because they were written between two of the job's queries.
Backfilling straight through the contract phase. Making the new column or dropping the old column before verification confirms 100% completion turns a recoverable "we missed some rows" into an unrecoverable "we deleted the source data we needed to fix it." Keep expand becomes backfill becomes verify becomes contract as four distinct, gated steps, not three.
Forgetting concurrently inserted rows entirely. If new orders rows are being written by the application throughout the multi hour backfill window, and the application code isn't yet dual writing total cents for new rows (see L09 the cutover dual writes shadow reads L09 ), your backfill will chase a moving target forever, or finish and immediately be "wrong" again for the next batch of inserts. Decide explicitly: does new row application code populate the new column already (ideal, then backfill only needs to sweep historical rows once), or does the backfill job need to re sweep periodically until cutover?
One backfill script reused unchanged for every table "because it worked last time." Batch size and throttle interval that were safe for a 2 million row table can be dangerously aggressive on a 200 million row hot table with tight foreign keys and cascading triggers. Re measure on staging every time; don't copy paste tuning constants across tables.
Ignoring triggers, foreign keys, and cascades on the target table. A total cents backfill on orders might fire an trigger that recalculates a materialized order totals summary table on every single row, multiplying your I/O load by whatever the trigger does. Know what fires before you run 8,400 batches through it.

Terms used.
Backfill, a data migration that populates or transforms existing rows to match a newly expanded schema, run separately from the DDL that created the schema.
Batch, a bounded slice of rows processed and committed together in one short transaction, rather than the whole table in one transaction.
Throttle, a deliberate pause (fixed or adaptive) between batches to bound the rate of load the backfill places on the database.
Checkpoint, a persisted marker (row id, timestamp, cursor) recording exactly how far a backfill has progressed, stored in the database so it survives a worker crash or restart.
Idempotent operation, an operation that produces the same end state whether it's applied once or applied multiple times; essential for safely retrying a batch after an interrupted job.
Cursor/keyset pagination, paginating by "give me rows after this indexed value" rather than by row count offset; stays fast regardless of how far into the table you are.
Replica lag, how far a read replica trails the primary in applying writes; a common throttle signal because a fast backfill on the primary can outrun replication capacity.
Dry run, executing the backfill (or a close simulation of it) against a production shaped staging copy to observe real timing and load before running it against production.
Completeness check, an explicit query run after the backfill loop exits to confirm every row was actually processed, distinct from the job merely terminating without error.

Going deeper.
Parallel workers. For very large tables, a single worker sweep can be too slow even at a healthy throttle rate. Splitting the PK range into N disjoint shards and running N workers in parallel (each with its own checkpoint row in backfill jobs, keyed by shard) multiplies throughput, but multiplies write contention too, and requires the shard boundaries to be genuinely disjoint or you reintroduce the double apply risk the idempotency guard was protecting against. Only reach for this once a measured single worker run is provably too slow for your maintenance window, not preemptively.
Online schema change tools that bundle backfill in. Tools like and (see L07 choosing online schema change mechanism L07 ) actually perform something backfill shaped internally, they copy rows from the old table to a shadow table in throttled batches while dual writing changes via triggers or binlog tailing. Understanding manual backfill design makes reading their throttle/chunk size flags  far more legible; they're solving exactly this problem, just fused with the DDL step.
Dual writes during backfill. If application code is updated to write the new column for new and updated rows before the backfill starts, the backfill only has to sweep genuinely stale historical rows once, and the "moving target" pitfall above disappears. This is the setup step for the fuller dual write/shadow read pattern in L09 the cutover dual writes shadow reads L09.
Backfills as first class background jobs. Everything in this lesson, batching, checkpointing, idempotency, adaptive throttling, is the same shape as any long running background job, not something unique to migrations. If your org has a job queue system (Sidekiq, Celery, a durable execution framework like Temporal), backfills are a natural fit for it instead of a bespoke script; see the background jobs guide for the general pattern this lesson specializes.
Governance: who's allowed to run a backfill against a shared table. At org scale, an uncoordinated backfill against a table three other teams also write to is how you get a surprise incident. L10 governing migrations across an org L10 covers the review and ownership process that catches this before it ships.

Related guides./background jobs/ index background jobs./database internals/ index database internals./postgresql/ index postgresql./sql server/ index sql server./sre reliability engineering/ index sre reliability engineering./distributed systems/ index distributed systems

Siblings: L01 what a migration actually is L01 What a Migration Actually Is L02 reading the lock behind the alter L02 Reading the Lock Behind the ALTER L03 writing migrations you can undo L03 Writing Migrations You Can Actually Undo L04 decoupling deploy from migrate L04 Decoupling Deploy From Migrate L05 the expand contract pattern L05 The Expand Contract Pattern L07 choosing online schema change mechanism L07 Choosing Your Online Schema Change Mechanism L08 testing migrations like production code L08 Testing Migrations Like Production Code L09 the cutover dual writes shadow reads L09 The Cutover L10 governing migrations across an org L10 The Architect


Part 11. Choosing Online Schema Change Mechanism.

L07, Choosing Your Online Schema Change Mechanism.

Intuition.

You've already decided what the migration should do, add a column, widen a type, add an index, enforce a new constraint. Writing the statement is the easy five minutes. The hard question, the one that actually determines whether your Tuesday afternoon is calm or a Slack fire, is: what does this specific engine do, on this specific table, under this specific load, when it executes this statement?

There isn't one answer to "how do I do a schema change safely." There are three tiers of mechanism, and picking the wrong one is either wasteful (spinning up a shadow table migration tool for a change that was free) or dangerous (running a "quick" that turns out to take an exclusive lock for forty minutes on your busiest table). Think of it as three concentric rings, each more expensive than the last:
Native online DDL, the database engine itself has a fast path for this exact operation. You just run the statement (correctly flagged/configured) and the engine does the hard work of not blocking anyone.
Trigger/shadow table tools (gh ost, pt online schema change, and their relatives), the engine's native path can't do this operation online at this table's size, so an external tool builds a parallel copy of the table, keeps it in sync with live writes, and atomically swaps it in.
Application level expand contract, the change isn't actually a physical storage change at all, it's a semantic one (splitting a column's meaning, merging two tables, changing what a shared column means to five different services). No DDL tool, however clever, can safely automate "the meaning of this data is changing while it's in use." You spread the change across deploys yourself (see L05).

The skill this lesson builds is triage: given an operation, an engine, and a table's size/traffic profile, know which ring you're in before you run anything.

What's actually happening.

Every (or index build, or constraint add) falls into one of a few physical categories, and each engine has a different menu of tricks for each category.

Category A, metadata only. The engine only needs to update its catalog/dictionary; no existing row is touched. Examples: adding a nullable column with no default (or a non volatile constant default in recent versions), dropping a column, renaming a column or table, dropping a default. This is the cheapest possible change, it should complete in milliseconds regardless of table size, if the engine version actually implements it that way for that exact case.

Category B, in place rebuild. The engine rewrites internal structures (an index, a page layout) but can do so while the table stays readable and writable, using a copy on write or shadow structure trick under the hood. Examples: adding a secondary index, widening a VARCHAR, adding a column with in MySQL. Usually near zero blocking for the bulk of the work, but almost always a brief exclusive metadata lock at the very start and/or end to swap the new structure in.

Category C, full table rewrite. Every row must be read and rewritten, changing a column's type in a way that isn't binary coercible, adding a column with a volatile default, changing a table's row format. Native support for doing this online varies wildly by engine, and on a large or hot table, this is where things go wrong if you use the naive path.

Category D, semantic change. Not a storage operation at all. "Split full name into first name/last name," "this column used to mean minutes, now it means seconds," "table orders is being decomposed into orders + order items." No engine feature makes this "online" because the risk isn't a lock, it's two versions of code disagreeing about what the data means while both are live.

Here's what each engine actually offers for A/B/C:

MySQL / InnoDB exposes this directly via:
INSTANT (8.0.12+): metadata only, sub second regardless of table size. Covers adding/dropping columns (any position since 8.0.29), renaming columns, changing a column default. Does not cover adding indexes, most type changes, or tables using certain row formats/features.
INPLACE: no full table copy, but does rebuild data/index structures in place; allows concurrent DML for most of the operation, with a short metadata lock (MDL) at start and commit. Covers most index adds/drops and many type changes.
COPY: the fallback, MySQL builds an entirely new table, copies every row, and (historically) blocks writes for the whole operation. This is what you get by default for operations neither INSTANT nor INPLACE supports, and it's the case you must never let happen silently on a large table.

PostgreSQL doesn't have an knob, every operation's lock/rewrite behavior is baked into the statement itself:
(PG 11+): metadata only, no rewrite, because Postgres stores the default in the catalog and applies it lazily on read for old rows. A volatile default (now, random, a sequence) forces an immediate full rewrite, same statement, wildly different cost, and Postgres won't warn you.: almost always takes (blocks all reads and writes) and rewrites the table, unless the conversion is binary coercible (e.g., dropping, widening to ).: builds the index without blocking writes, at the cost of two full table scans and a longer overall build time. It cannot run inside a transaction block, and if it's cancelled or fails partway, it leaves an INVALID index sitting on the table that you must manually.
Constraints: takes the exclusive lock only long enough to register the constraint (instant), then a separate scans existing rows under a much weaker lock that doesn't block writes. Splitting these two steps is the single highest leverage trick in Postgres online DDL.

SQL Server offers for index rebuilds (Enterprise; partial support added to Standard in later versions) and metadata only "fast default" column adds (2016 SP2+) for constant defaults on nullable or columns.

The common thread: "online" is not a property of the engine, it's a property of the (engine, version, exact operation, exact data type, exact default) tuple. You have to check the specific case, every time, not remember a blanket rule.

The workflow.

Walk every non trivial ALTER through this sequence before you touch production:
Classify the operation into Category A/B/C/D above. Be precise about the exact column type, nullability, and default expression, "add a column" is not one operation, it's a dozen different operations depending on those details.
Check table size and current load. Row count, on disk size, current QPS (especially write QPS), and whether the table has a maintenance window at all. A Category C rewrite on a 50k row config table is a non event; the same rewrite on a 500M row events table is a multi hour incident risk.
Check the engine's native online path for this exact case, on the exact version you run in production (not the latest docs). If native online DDL covers it cleanly and the table's size/load is within your comfort band, that's your answer, run it inside your normal migration tooling, guarded by a lock timeout (Postgres) or short lock wait timeout (MySQL) with retry, so a fast but blocked ALTER doesn't sit in a lock queue indefinitely (see Pitfalls).
If native online DDL doesn't cover it, and it's still a Category A/B/C purely physical change, reach for a trigger/shadow table tool. This is the domain of gh ost, pt online schema change, and equivalents. These tools all follow the same shape:
Create an empty shadow table with the new schema.
Copy existing rows across in small, throttled batches (chunked by primary key range).
Capture concurrent writes made during the copy and apply them to the shadow table too, either via triggers on the original table (pt osc) or by tailing the replication stream/binlog (gh ost).
Once the shadow table is caught up, perform an atomic cutover (rename swap) that holds a brief exclusive lock only for the swap itself, not for the whole migration.

gh ost and pt osc both copy rows into a shadow table while replaying concurrent writes, then swap it in with one brief lock.
If the operation is Category D, semantic, not physical, skip both of the above entirely and use app level expand contract (L05): additive expand deploy, dual write/backfill (L06), contract deploy. No amount of "online DDL" cleverness fixes a meaning change; only sequencing your application code does.
Regardless of path, rehearse it on a production shaped clone or read replica with representative data volume and load before running in production (L08), and know your abort/rollback plan for the specific mechanism (L03) before you start.

Produce the artifact.

Decision table: (table size, engine, operation type) becomes mechanism.

Pre flight checklist (run through this before executing any of the above).
Classified the exact operation (type, nullability, default expression) against the installed engine version's online DDL support matrix, not the latest docs.
Pulled current row count, table size on disk, index count, and write QPS for the target table.
Checked for long running transactions/queries against this table that could queue a fast metadata lock ALTER behind them (see Pitfalls).
Set a lock timeout (Postgres) / short lock wait timeout + retry loop (MySQL) so the migration fails fast and safely instead of hanging.
If using a shadow table tool: confirmed the table has a primary/unique key for chunking, checked FK constraints, and identified replicas to throttle against.
Rehearsed on a production shaped clone or replica with representative data volume and concurrent load (L08).
Documented the abort/rollback plan specific to the chosen mechanism (killing an in flight OSC tool run is not the same as rolling back a plain ALTER) (L03).
Obtained sign off from the table's owning team if the table is shared/critical (L10).

Pitfalls.

Lock queue pile up behind a "fast" ALTER. This is the single most common way a "this should be instant" migration takes down production. A metadata only still needs to acquire an exclusive metadata lock before it can do its (genuinely instant) work. If a long running query or open transaction already holds a lower level lock on that table, your ALTER queues behind it, and because most databases grant locks in request order, every subsequent query against that table (including plain SELECTs) then queues behind your waiting ALTER. The table effectively goes down, and the ALTER itself was never the slow part. Always guard with a short lock timeout and retry/backoff, never let a DDL statement wait indefinitely for a lock.

Trusting "online" to mean "zero application impact." Even a well behaved online operation consumes real CPU, IO, and (for MySQL) binlog write bandwidth for its duration, and a shadow table tool's initial backfill can measurably increase replica lag or contend with production traffic on IO bound tables. "Online" means "doesn't take a long exclusive lock," not "invisible."

Postgres volatile default silently forcing a full rewrite. is metadata only. looks almost identical and forces a full table rewrite under, because now is volatile and must be evaluated per row. Postgres gives no warning; the only way to catch this is knowing the rule and checking every default expression.

without CONCURRENTLY in Postgres. Plain takes a lock that blocks writes (not reads) for the full build duration, on a large table this can be minutes to hours. Forgetting the keyword is a one word mistake with an outage sized consequence. (And remember: a failed/cancelled CONCURRENTLY build leaves an INVALID index behind that you must clean up manually, it won't be used by the planner but will silently keep taking disk and write overhead until dropped.)

Shadow table tool on a table without a good key, or with foreign keys. gh ost and pt osc both require a primary or unique key to chunk the row copy efficiently; without one, the copy degrades to full table scans per chunk. Foreign keys are worse: gh ost has limited/no support for FK constrained tables in most configurations, and pt osc's constraint handling modes (rebuild constraints, drop and recreate) can leave a window where referential integrity isn't enforced, or can fail loudly mid migration. Know your table's FK graph before choosing a tool.

pt osc's trigger overhead on an already hot table. Because pt osc captures concurrent writes via INSERT/UPDATE/DELETE triggers on the original table, every write to that table now also fires a trigger for the migration's entire duration. On a table already near its write capacity ceiling, this can be the straw that causes timeouts, measure the added per write latency in a rehearsal, not in production.

gh ost throttling on lagging replicas stalling the migration indefinitely. gh ost (correctly) pauses its copy when replica lag exceeds a threshold, to avoid making replication worse. If your replicas are chronically lagging for unrelated reasons, the migration can crawl for days without ever finishing, this looks like a hung migration but is actually the tool doing its job. Fix the underlying lag or adjust throttle thresholds deliberately, don't just let it run unattended.

Reaching for OSC tooling before checking if the native path already handles it. MySQL 8.0's made a large fraction of historical gh ost use cases (simple column adds) unnecessary, teams that don't re check their engine's current capability keep paying the operational cost (extra infra, longer runbooks, cutover risk) of a shadow table migration for a change that's now genuinely free. Always re verify against the current engine version before defaulting to the heavier tool out of habit.

Using expand contract for a purely physical change. The inverse mistake: treating every schema change as if it needs a multi deploy dual write dance "to be safe." If the operation is genuinely Category A or B, forcing it through app level expand contract burns weeks of deploy cycles and application complexity for something the engine would have done in milliseconds. Match the mechanism to the actual risk, not to a blanket policy.

Skipping the production shaped rehearsal. Table size, index count, row width, and concurrent load all change the calculus above. A migration classified as "safe native DDL" against a staging table with 10k rows can behave completely differently against the 200M row production table with a very different index profile. Rehearse against a clone or replica sized and loaded like production before trusting the classification (L08).

Terms used.
Native online DDL, schema change support built directly into the database engine that avoids long blocking locks for specific operations (e.g., MySQL /INPLACE, Postgres, +). Coverage is exact case specific, not a blanket guarantee.
Trigger/shadow table tools (OSC tooling), external tools (gh ost, pt online schema change) that perform a full table rewrite online by building a parallel shadow table, backfilling it in batches, capturing concurrent writes (via triggers or binlog tailing), and atomically swapping it in.
/ INPLACE / COPY, MySQL's three tiers of execution: metadata only, in place rebuild with concurrent DML, and full blocking table copy, respectively.
lock, Postgres's strongest lock, held by operations like most statements, which blocks all reads and writes on the table for its duration., Postgres's non blocking index build; trades a longer build time and no transaction block restriction for not blocking writes, but can leave an INVALID index if interrupted.
Binlog tailing, gh ost's method of capturing concurrent writes made during migration by reading the MySQL replication stream instead of installing triggers, avoiding per write trigger overhead on the source table.
Cutover, the final atomic step of a shadow table migration where the original and shadow tables are swapped (typically via rename), the only point that takes a brief exclusive lock in an otherwise online process.
Lock queue pile up, the failure mode where a fast operation waiting for a lock blocks behind an existing long held lock, and every subsequent request then queues behind the waiting operation, turning a millisecond change into a full outage.
Throttling, a shadow table tool's mechanism (e.g., gh ost pausing on replica lag) for backing off its own copy rate to protect production load and replication health.
Expand contract pattern, the app level fallback (L05) for semantic schema changes: additive "expand" deploy, migrate/backfill, destructive "contract" deploy, spread across multiple releases instead of a single DDL statement.

Going deeper.

Sibling lessons in this guide:
L02 Reading the Lock Behind the ALTER, the lock behavior fundamentals this lesson builds the decision on
L03 Writing Migrations You Can Actually Undo, rollback/abort planning for whichever mechanism you pick
L05 The Expand Contract Pattern, full detail on the app level fallback (Category D)
L06 Backfills: Moving Data Without Melting the Database, the batching/throttling techniques shadow table tools and expand contract both rely on
L08 Testing Migrations Like Production Code, how to rehearse the mechanism you chose here before trusting it in production
L09 The Cutover: Dual Writes, Shadow Reads, and the Flip, the cutover step generalized beyond DDL tools
L10 The Architect: Governing Migrations Across an Org, when the "shared/critical table" row of the decision table applies

Existing corpus guides worth cross referencing:
database internals, how storage engines actually implement locks, MVCC, and page rewrites underneath these operations
postgresql and sql server, engine specific deep dives beyond what fits here
indexes, index build mechanics referenced throughout the Category B discussion
query optimization, diagnosing whether a long running query is the thing your ALTER is queuing behind
release management, coordinating the deploy windows and rollout gates that wrap around a chosen mechanism
sre reliability engineering and incident response, what to do when the wrong mechanism gets chosen anyway

External references worth knowing exist: gh ost's own documentation (github.com/github/gh ost) covers its throttling and cut over flags in detail; Percona's pt online schema change docs cover its trigger and foreign key handling modes; the Postgres and MySQL manuals' pages are the ground truth for what's metadata only versus rewrite triggering in your exact installed version, always check the version you run, not the version you remember.


Part 12. Testing Migrations Like Production Code.

L08, Testing Migrations Like Production Code.

Intuition.

You wouldn't merge an untested pull request that touches your payment logic. But most teams merge migrations, code that mutates the one thing you can't just redeploy your way out of, the database, with zero automated tests. The migration runs "fine" in a five row dev database, ships, and then either times out acquiring a lock on a 40M row production table, or silently corrupts data because a backfill missed a partition, or breaks the rollback because someone wrote down as a stub and never checked it actually reverses up.

Migrations are code. They have inputs (the current schema state, the data in the table), they have side effects (DDL, DML), and they have a failure mode that's worse than almost any other kind of bug: it's stateful and it compounds. A bad application deploy you roll back in thirty seconds. A bad migration that's half applied against a live table can leave you with a schema no version of your code understands, data that's already been transformed, and a rollback path that itself needs to run against a wounded table.

Treating migrations like production code means: they get CI gates, they get assertions about what must be true after they run, and, for anything above a certain blast radius, they get a rehearsal against a copy of the real thing before they touch it. This lesson is about building that gate.

What's actually happening.

There are three separate correctness questions a migration has to answer, and most teams only check the first one, if that:
Does it apply without erroring? (syntax, ordering, dependency correctness)
Does it produce the schema and data state you intended? (integrity, row counts, constraints, nullability, referential integrity, no silent truncation)
Does the reverse actually reverse it, and does re applying forward still work? (up becomes down becomes up must be a no op relative to the first up)

CI can answer all three cheaply, on every PR, before a human ever eyeballs it. The trick is building a harness that runs migrations against a database that behaves like production, same engine, same version, same constraints, not a mock, not an in memory SQLite stand in for your Postgres prod (a classic false confidence trap: SQLite silently permits things Postgres would reject, like altering a column type against a check constraint).

Data integrity assertions are the part teams skip most often, because "did it apply" feels like enough. It isn't. A migration that runs to completion is not the same as a migration that did the right thing. Concrete examples of what "right" means and needs to be asserted explicitly:
Row count before == row count after (for anything that isn't supposed to delete rows)
A newly added column actually has zero NULLs across the whole table, not just the sample you eyeballed
A backfilled foreign key actually resolves, no orphaned references
A type change (e.g., int becomes bigint) didn't truncate or overflow any existing value
Uniqueness/check constraints you're adding don't already have violating rows sitting in the table (this is the single most common migration day surprise, you write, and the migration fails at 2am in production because three rows have been duplicate since 2019 and nobody noticed until the constraint tried to enforce itself)

The third piece, production scale dry runs, exists because CI databases lie about performance and lock behavior. A migration that finishes in 40ms on a CI table with 200 rows can hold an exclusive lock for 20 minutes on a production table with 80M rows, during which every write to that table queues up behind it (see L02 for the lock mechanics). CI tells you the migration is correct. Only a rehearsal against production shaped data tells you it's safe to run. These are different questions and you need both gates.

One wrinkle worth naming up front: "production shaped" doesn't have to mean "an unmasked copy of production." If the table holds PII, emails, names, payment details, restoring it verbatim into staging is its own compliance incident waiting to happen. The fix isn't to skip the rehearsal, it's to anonymize on the way in: hash or shuffle the sensitive columns while preserving row count, null distribution, and value cardinality (an anonymized email column still needs to be unique if the real one is, or you'll rehearse a uniqueness constraint against data that can't actually violate it). Most teams build this as a scheduled snapshot and scrub job that refreshes staging nightly or weekly, so a rehearsal is always "restore this week's scrubbed snapshot" rather than a bespoke one off each time.

The workflow.

Step by step, for a migration of any real consequence:
Write the migration as a versioned, checked in file (per L01), with an up and a down (per L03), following expand/contract discipline if it's a breaking change (per L05).
Write the CI migration test job first, before you're confident the migration is right, this is TDD applied to schema. Define the assertions you expect to hold after up runs: row counts, constraint satisfaction, specific query results against seeded fixture data.
Run the CI job locally (or on a scratch branch) against a fresh copy of the real engine, a Dockerized Postgres/MySQL/SQL Server, migrated from a known baseline snapshot, not an empty schema. An empty schema hides every "existing data violates the new constraint" bug.
CI applies up, then runs the integrity assertions, then applies down, then re applies up again and reruns the assertions. This up becomes down becomes up cycle catches the extremely common bug where down doesn't fully undo up (leftover index, orphaned column default) which then makes the second up fail or behave differently than the first.
For anything touching a large or hot table (rule of thumb: 1M rows, or any table on the request critical path), don't stop at CI. Schedule or trigger a staging rehearsal: restore the most recent production snapshot (or an anonymized subset preserving row count and cardinality shape) into staging, run the migration there, and time it. This is where you discover the migration that's fine on 200 rows takes 45 minutes and an exclusive lock on 80M rows.
Capture the rehearsal numbers, duration, lock type held, replication lag introduced, disk growth, and use them to decide: chunked/batched migration (per L06), online DDL tool (per L07), or a maintenance window. This is a go/no go gate, not a formality.
Only after CI passes and (if triggered) the rehearsal is signed off does the migration merge and get scheduled for deploy.

There's a second CI concern that's easy to miss: testing the newest migration in isolation isn't the same as testing that the whole ordered history still applies cleanly from scratch. A fresh environment (a new hire's laptop, a newly spun up region, a disaster recovery restore) has to run every migration in sequence from migration 0001 forward. If migration 0047 quietly depends on a manual step someone ran by hand in production and never captured in the migration itself, that dependency is invisible until the day a fresh database tries to bootstrap and fails on 0047, usually during an incident, which is the worst possible time to discover it. The fix is cheap: CI should periodically (nightly, or on every merge to the migrations directory) run the entire migration history against an empty database, not just the newest one against a pre seeded baseline.

Who runs which gate also matters for how fast feedback comes back:

A decision table for how much of this pipeline a given migration needs:

Produce the artifact.

Part 1, CI migration test job. Example using a Postgres flavored migration tool (the pattern below is framework agnostic, Flyway, Liquibase, Alembic, Rails, Prisma Migrate, Knex, golang migrate all support "apply one migration, run SQL, apply another" scripting):

assert integrity.sh is the part that actually matters, it's where the migration's intent gets encoded as checkable fact, not just "did the SQL error out":

Part 2, Staging rehearsal runbook. This is a checklist a human (or a scheduled job) walks through before a large/risky migration ships:

Pitfalls.
Testing against SQLite when prod is Postgres/MySQL. SQLite's relaxed typing and lock model will pass migrations that fail, or lock catastrophically, on the real engine. Always test against the exact engine and major version you run in production.
Empty schema CI databases. A fresh, empty test database can't reveal "existing data violates the new constraint" bugs, which are the majority of real migration incidents. Seed fixtures with deliberately messy edge case data: NULLs, duplicates, boundary values, orphaned foreign keys.
Testing up and never actually running down. Teams write down as an afterthought and it silently bit rots, an index it should drop is left behind, a column default isn't restored. The first time anyone discovers down is broken is during a real incident, which is the worst possible time to find out.
Row count assertions with no shape assertions. Row count matching before/after doesn't catch a migration that changed values, truncated a bigint down to int, silently coerced a string, dropped precision on a decimal. Assert on specific values for known fixture rows, not just counts.
Rehearsing on a stale or synthetic snapshot. A staging DB seeded six months ago, or generated with faker, doesn't have production's real cardinality, skew, or bad data (that duplicate row from 2019). It will tell you the migration is fast and safe when it isn't. Rehearsals only earn their keep against genuinely production shaped data.
Treating CI green as sufficient for a 1M row table. CI proves correctness on a small fixture; it says nothing about duration or lock behavior at scale. Skipping the staging rehearsal for a "it passed CI" migration is exactly how a 20 minute table lock reaches production unannounced.
No idempotency check on backfills. If a backfill migration is interrupted (deploy timeout, pod restart) and re run, does it double process rows or error? CI should re apply up and confirm it's a no op the second time (see the up becomes down becomes up cycle above), and backfills specifically need a checkpoint/resume test (see L06).
Assertions that only check the happy path. "Constraint added successfully" isn't the same as "constraint added successfully AND rejects the exact bad row it's meant to reject." Add a negative test: attempt an insert that should now fail, and assert that it does.

Named failure modes worth recognizing on sight, because each has bitten a real team and each is exactly what the CI job and rehearsal runbook above are built to catch:
The silent truncation. on a column that actually holds values like (stored as numeric) doesn't error, it truncates to, quietly, for every row. Caught by a value fidelity assertion comparing a sample of before/after values, never by a row count check.
The constraint time bomb. fails at migration time in production, not in CI, because CI's fixture data was clean, because three real rows have been duplicates since a bug shipped two years ago. Caught by a pre apply violation scan, which is why the assertion script checks for it before trusting the constraint will succeed.
The vanishing rollback. down is written once, never executed, and six months later a bad forward migration needs to be reversed under incident pressure, and down throws because it references a column a later migration already dropped, or because it was never updated to match up's final form. Caught only by actually running down in CI on every PR, not by code review reading it and assuming it's correct.
The clean CI, catastrophic prod lock. The migration passes every CI assertion in 300ms against a 500 row fixture, then takes an lock for 25 minutes against the real 60M row table, stalling every write and tripping the on call pager. Caught only by the staging rehearsal timing the actual lock duration against production shaped row counts, this is precisely the gap CI alone cannot close, no matter how good the assertions are.

Terms used.
Migration testing and rehearsal: the two tier gate, cheap, fast CI correctness tests on every PR, plus a heavier production shaped staging rehearsal for high risk migrations before deploy.
Data integrity assertions: explicit, automated checks (row counts, null checks, orphan checks, constraint violation scans, value fidelity checks) that verify a migration produced the intended data state, not just that it ran without erroring.
Production scale dry run: applying the migration against a copy of the database that matches production's real row counts, data skew, and engine version, in order to measure lock duration, lock type, and replication impact before the real deploy.
Up/down pair: the forward (up) and reverse (down) halves of a migration; tested together via an up becomes down becomes up cycle to confirm the reverse is complete and the forward is re entrant (see L03).
Fixture data: deliberately seeded test rows, including edge cases like NULLs, duplicates, and boundary values, used in CI to surface bugs that an empty schema would hide.
Idempotency / re entrancy: the property that re running a migration (or a backfill step within it) produces the same end state without erroring or double applying, important when deploys can retry or restart mid migration.

Going deeper.
Precedes this lesson: L06 (backfills, the batching/checkpointing this lesson's rehearsal step validates) and L07 (online schema change tooling, what a rehearsal's lock duration numbers push you toward).
Follows this lesson: L09 (cutover, dual writes and shadow reads are, in effect, a live production rehearsal that runs continuously instead of once) and L10 (org wide governance, who owns the rehearsal runbook, and what tooling investment makes this cheap enough to do on every risky migration, not just the scary ones).
Related corpus guides./testing in ci/ index.md for general CI gate design patterns this lesson specializes for schema changes./cicd pipelines/ index.md for wiring a migration test job into a broader pipeline./release management/ index.md for how a staging rehearsal sign off fits into a release approval process./incident response/ index.md for what happens when a migration gets to production without this gate and something breaks anyway./database internals/ index.md and./indexes/ index.md for the engine level mechanics (locking, MVCC, index rebuild cost) that make production scale rehearsal necessary rather than optional./sre reliability engineering/ index.md for the broader discipline of rehearsing risky operations (game days, chaos testing) that this lesson's runbook borrows from.


Part 13. The Cutover Dual Writes Shadow Reads.

L09, The Cutover: Dual Writes, Shadow Reads, and the Flip.

Intuition.

You've expanded the schema (L05), backfilled the new column or table (L06), and picked
a tool to do it online without locking anything (L07). Everything looks done. The new
addresses table is fully populated. The new orders.address id foreign key is set on
every row. You could just. start reading from the new table tomorrow.

Don't. This is the point in the migration where the most expensive outages happen,
because it's the point where you stop trusting a system you've operated for years and
start trusting one you finished backfilling nine minutes ago.

The fix is the same one banks use when they migrate you to a new account number: they
don't close the old account and open the new one in the same transaction. They run both
in parallel for a while, deposit and withdraw from both, watch the balances agree, and
only then tell you "use the new account now", with the old one still open and reachable
in case something's wrong. That's the cutover: dual writes to keep both copies alive
and current, shadow reads to prove they agree without betting anything on it, and a
flag gated flip so the actual moment of truth is a config change, not a deploy, and
a config change you can undo in seconds, not a deploy you have to redo.

What's actually happening.

A cutover has four phases, and the whole point of this lesson is that they are
sequential and each one gates the next. Skipping a phase is how "the backfill looked
clean" turns into "we served wrong shipping addresses for six hours."

Each phase gates the next, and the flag flip can drop straight back to dual write in seconds if something's wrong.

The reason dual writes start before shadow reads is that you can't shadow compare
something that isn't being kept current. The reason the flip stays gated behind a flag
after code deploys is that a deploy takes minutes to roll out and roll back; a flag
flip takes milliseconds. You want the actual risky moment, "now real users get answers
from the new path", to be the cheapest, fastest thing to undo in the entire migration.

Two independent risks are being managed here, and conflating them is the most common
design mistake:
Correctness risk: does the new path produce the same answer as the old path, for
every row, including edge cases the backfill script didn't anticipate (nulls,
duplicate keys, concurrent updates, soft deleted rows)? Shadow reads exist to catch
this before any user sees a wrong answer.
Operational risk: does the new path hold up under production load, latency
budgets, and failure modes (connection pool exhaustion, replica lag, cold caches)?
The flag flip, soaked gradually, exists to catch this before it's irreversible.

Dual writes address neither of these directly, they're the mechanism that keeps the
two datasets converged long enough for the other two techniques to do their job.

The workflow.

Step 1, Wrap writes, don't scatter them.

Every code path that writes the old shape must also write the new shape, in the same
logical transaction where possible. The single biggest way this phase fails is a write
path nobody remembered: an admin console, a batch job, a support tooling script that
hits the old table directly. Before writing a line of dual write code, grep for every
writer of the table you're migrating off of.

Same transaction means a failure on the new path write rolls back the old path write
too, you never commit a state where old and new disagree because one write succeeded
and the other didn't. If the two tables genuinely can't share a transaction (different
databases, different services), you don't get this for free, see the pitfall on
cross system dual writes below.

Step 2, Reconcile the backfill against the dual write start point.

The backfill (L06) ran against a snapshot; dual writes started at some later timestamp.
Rows written between "backfill query started" and "dual writes went live" may be
missing from the new table or stale. Re run a narrow backfill pass bounded by
to close that gap before moving on. This is a
five minute step people skip and then can't explain why 40 rows disagree in step 3.

Step 3, Shadow read and diff, without using the result.

Reads still come from the old path. But on some sampled or full percentage of requests,
also read from the new path, diff the two, and emit a metric, then discard the new
result and return the old one to the caller.

Two details matter more than the happy path:
Shadow read errors must never become user facing errors. Wrap the new path fetch
so an exception there is a metric, not a 500. This is the entire reason to run a
shadow phase, you're allowed to find out the new path throws on some input class
without anyone noticing but you.
The diff has to be semantic, not textual. NULL vs, trailing whitespace,
vs if a normalization step is part of the migration, decide up
front what "matches" means, or you'll drown in false positive noise and stop trusting
the metric (see Pitfalls).

Run this phase long enough to cover your real traffic shape: weekday and weekend, peak
and trough, month end batch jobs, whatever periodic pattern actually exercises the rare
code paths. A shadow phase that only runs during a quiet Tuesday afternoon hasn't tested
anything.

Step 4, Define go/no go criteria before you look at the dashboard.

Decide the mismatch rate threshold and soak duration before the diff metric exists,
not after you've seen it and are tempted to rationalize a number. A common shape:

Step 5, Flip behind a flag, gradually, with dual writes still on.

The flip changes which result gets returned to the caller, nothing about the write
path changes yet.

Ramp the flag the same way you'd ramp any risky rollout: internal traffic first, then
1%, 10%, 50%, 100% of production reads, holding at each step long enough to see it under
real load (hours, not seconds, a bad p99 doesn't show up in the first thirty requests).
Dual writes keep running through all of this, so the old path stays correct and
instantly available the whole time the flag is ramping.

Step 6, Soak, then contract.

Once the flag has been at 100% for the agreed soak window (a week is a common default, long enough to see a weekly batch job or billing run touch every row) with no rollback,
you're done with the risky part. Cut over the write path to new table only, stop the
dual write, and hand off to L05's contract phase to drop the old columns.

Produce the artifact.

A cutover plan is a short, decision focused doc, not a design doc. It exists so that at
2 a.m. during the flip, nobody has to improvise the revert procedure. Fill in every
bracket before dual writes go live; an artifact filled in retroactively didn't do its
job.

That last section, the contract trigger, is what turns this from a one off
verification exercise into the closing move of the expand contract arc from L05: the
cutover is the gate that decides whether contract is safe to schedule, not a
substitute for it.

Pitfalls.

Silent write drift. The dual write isn't atomic across systems (e.g., old table in
Postgres, new store is a separate service or database) and one side fails while the
other succeeds, with no alert. Over weeks, the two datasets quietly diverge on exactly
the rows that hit the failure path (often the interesting edge cases: unicode, extreme
values, concurrent updates). Fix: every dual write failure on either side must alert,
not just log. If you can't get true transactional atomicity, use an idempotent
outbox/retry so a failed second write gets replayed rather than silently dropped.

The forgotten writer. Someone finds a fourth code path, an ETL job, a
one off script a data analyst runs quarterly, a webhook handler, that writes the old
table and was never updated to dual write. It doesn't show up until the shadow read
metric mysteriously has a small persistent mismatch rate nobody can explain, months
after the "clean" backfill. Fix: before dual writes go live, grep for every UPDATE/
INSERT/DELETE against the table across every repo and service, not just the
primary application code path.

Comparing apples read at different times. If the old path and new path reads in a
shadow comparison aren't at the same logical point in time (e.g., new path read hits a
replica with lag, or the two reads aren't in the same transaction/snapshot), you'll see
"mismatches" that are just races, not bugs. This destroys trust in the diff metric fast, people start ignoring it as "noisy." Fix: read both sides from the same isolation
level/snapshot where possible, or bucket and ignore mismatches on rows updated within
the last N seconds.

A diff metric too coarse or too noisy to act on. "Rows match: 94%" tells you
nothing about why 6% don't. Without breaking mismatches down by cause (null handling,
encoding, a specific enum value, a specific writer), the team can't tell "known
acceptable data quality quirk" from "the migration is actively broken," and the go/no go
decision becomes a vibe check. Fix: log enough detail on every mismatch (which field,
old value, new value, order id) to bucket and root cause them, and require the plan's
go/no go criteria to reference explained vs unexplained mismatches specifically.

Dual writes left on indefinitely. Every dual write is doubled write latency and
doubled failure surface, permanently, until someone remembers to remove it. Teams flip
the read path and consider the migration "done," leaving the write path dual writing
for a year. Fix: the contract trigger in the cutover plan is not optional, put a
tracked ticket and a calendar reminder on it the same day you flip the flag, not after.

Flipping the flag with no tested revert. The revert path ("set flag to 0%") looks
trivial on paper but has never actually been exercised. During a real incident, someone
discovers the flag doesn't propagate for 10 minutes because of an SDK caching bug, or
that reverting the read flag doesn't help because the write path already stopped
dual writing. Fix: rehearse the revert, flip to new, then flip back, during the
low stakes early ramp (1 10%), not for the first time during an incident at 100%.

Cutting over before the backfill to dual write gap is closed. Rows written in the
window between "backfill snapshot taken" and "dual writes deployed" are silently missing
from the new table. The shadow phase might not even catch this if those specific rows
aren't read often, they surface later as "random" 404s or nulls on the new path after
the flip. Fix: Step 2 of the workflow above is not optional; treat it as part of the
dual write deploy, not a follow up task.

Treating the flip as binary instead of ramped. Going 0% becomes 100% in one config push
means a latent bug under real production concurrency (lock contention, connection pool
sizing, a slow query plan on the new table under load the shadow phase's read and
discard pattern never generated) hits every user simultaneously. Fix: ramp with real
soak time at each step, shadow reads prove correctness, but only production read
traffic at scale proves the new path's operational behavior, and that's what the ramp
is for.

Terms used.
Dual write, writing the same logical change to both the old and new
representations of the data, keeping them convergent while the new path is unproven.
Shadow read, reading from the new path in parallel with the old path, comparing
results, and discarding the new result rather than serving it, a way to test
correctness with zero user facing risk.
Diff metric, the measured agreement rate between old path and new path results
during shadow reads; the primary signal used to decide whether the new path is trustworthy.
Feature flag (flip gate), a runtime toggleable switch controlling which path
serves reads, decoupled from deployment so it can be changed in seconds.
Ramp / staged rollout, increasing the percentage of traffic on the new path
gradually (1% becomes 10% becomes 50% becomes 100%) rather than all at once, to bound the blast radius
of an undiscovered problem.
Instant revert switch, the specific, pre identified, pre tested action (usually a
flag flip) that undoes the cutover without a deploy or data loss.
Soak window, the minimum duration a change must run at full traffic, under real
variability (peak load, batch jobs, weekly cycles), before it's considered validated.
Write fencing, ensuring only one path is authoritative for a given write at a
time, to prevent old and new writers from racing and clobbering each other.
Contract trigger, the explicit condition (soak held, zero unexplained mismatches)
that authorizes scheduling the destructive contract migration from L05.

Going deeper.
Backfill mechanics that must finish (and the timestamp boundary gap this lesson
reconciles)./L06 backfills moving data safely.md
The larger expand becomes migrate becomes contract arc this cutover sits inside, and what
"contract" removes once the flip has soaked./L05 the expand contract pattern.md
Online DDL/tooling choices that may run concurrently with a dual write window./L07 choosing online schema change mechanism.md
Rehearsing the cutover itself in CI/staging before doing it in production./L08 testing migrations like production code.md
Turning this into a reusable, reviewed pattern other teams adopt rather than
reinventing per migration./L10 governing migrations across an org.md
Deploy/schema compatibility windows that make dual writes necessary in the first
place./L04 decoupling deploy from migrate.md
Feature flag gated rollout mechanics and staged traffic ramps generally./release management/ index.md
Alerting design for a diff metric, paging thresholds, and on call revert authority./incident response/ index.md and./sre reliability engineering/ index.md
Applying this same dual write/shadow read/flip pattern to migrating between services
or datastores, not just within one schema./microservices/ index.md and./distributed systems/ index.md
Running the dual write reconciliation and backfill gap jobs as safe, retryable
background work./background jobs/ index.md


Part 14. Governing Migrations Across An Org.

L10, The Architect: Governing Migrations Across an Org.

Intuition.

Everything in L01 through L09 assumed a single team, a single service, and a single engineer who understood the whole blast radius of a schema change. That assumption dies the moment an org crosses roughly 15 20 engineers or 5 6 services sharing infrastructure. At that scale you stop asking "is this migration safe" and start asking "how do we make it structurally hard for an unsafe migration to reach production without someone who understands the risk looking at it first."

This is the shift from craft to governance. A senior engineer writes a good migration. A staff engineer designs the system that makes it statistically improbable for a bad migration to ship, without slowing every team down to the pace of the most cautious reviewer. The job is no longer "know the right answer", it's "build the guardrails, the shared vocabulary, and the paved road so that a mid level engineer on a team you've never talked to gets the same safety a principal engineer would have given themselves."

Think of it like city planning versus architecture. L01 L09 taught you to design a good building. This lesson is about zoning laws, building codes, and permit review, the stuff that keeps one bad building from taking down the block, at a scale where you can no longer personally inspect every construction site.

Put concretely: a senior engineer facing a risky migration asks "how do I write this safely?", they reach for expand contract, they pick the right online DDL tool, they write a rollback plan. A staff engineer facing the same org wide problem asks a different question entirely: "of the forty engineers who will write a migration like this next quarter, how many will independently reach for the right tool without being told, and what happens to the other thirty?" The senior engineer's skill doesn't transfer by osmosis, it transfers by being encoded into a process that catches the gap between what people know and what the org needs everyone to know, every time, regardless of who's on call that day.

What's actually happening.

Three forces converge as an org grows, and each one independently breaks the "trust the engineer" model that works fine on a five person team.

Blast radius decouples from authorship. A migration on orders written by the Payments team can lock a table that Fulfillment, Analytics, and the nightly ETL job all depend on. The person writing the may not know those three other consumers exist. Tribal knowledge ("don't touch orders between 2pm and 4pm, that's when the batch job runs") doesn't scale past the handful of people who lived through the last incident.

Review quality becomes bimodal. Some engineers internalize L02 (locking), L05 (expand contract), and L07 (online DDL tooling) as instinct. Others are three weeks into the job and don't know that rewrites the whole table on their particular Postgres version. Without a structural review process, migration safety becomes a function of who happened to write the PR and who happened to review it, a coin flip dressed up as engineering judgment.

Nobody owns the shared tables. In a monolith or a service owns its database microservice world, ownership is implicit, the team that owns the service owns the schema. But most orgs have a handful of tables that don't fit that model: a central users table, a feature flags table three teams write to, a legacy orders table nobody has fully decomposed yet. These tables are everyone's and therefore no one's. Migrations against them are where the worst incidents happen, because the migration author reasons about their own use case and nobody reasons about the other four.

Governance is the answer to all three: a review process that catches risk regardless of who's on either side of the PR, an ownership model that gives shared tables an actual owner (or an actual joint review requirement), and, eventually, a self service platform that encodes L01 L09 into tooling so the safe path is also the easy path.

A worked incident makes the abstraction concrete. Team Growth wants to add an index on users.last active at to speed up a new re engagement query. They write a clean, correct migration using their engine's online index build, by every lesson in L02 and L07, this is a textbook safe change. What they don't know: Team Billing runs a nightly reconciliation job that does a full table scan against users between 1am and 3am, and the index build, though "online" with respect to locking, still consumes significant I/O and briefly doubles write amplification on that table while it's building. The two operations collide, the reconciliation job times out, and Billing's on call gets paged for a job that "just stopped working" with zero visibility into why. Nothing here was a mistake in the sense L01 L09 talk about, the migration itself was well formed. The failure was purely organizational: no mechanism existed for Growth to know Billing depended on that table's I/O profile at that hour, and no mechanism existed for Billing to have a say before the change shipped. That is precisely the gap governance closes, and it's why "the migration was technically correct" is not the same question as "was this migration safe to ship."

The workflow.

Org level migration governance is built in layers, roughly in this order, because each layer depends on the one below it existing first.

1. Establish the migration inventory and history table as a first class asset. Every service's schema migrations (or equivalent) table, plus a central index of which migrations touched which tables, becomes queryable. You cannot govern what you cannot see. If Team A doesn't know Team B ran a migration against a shared table last Tuesday, you have no coordination, you have hope.

In practice this is usually a small cross service scraper: a scheduled job that reads each service's migration directory (or its schema migrations table via a read replica) and writes a normalized record, service, table(s) touched, operation type, author, timestamp, into a central store. It doesn't need to be sophisticated. What it enables is the question that governance is built to answer: "who else has touched users in the last 90 days, and were any of those migrations high risk?" Without this index, that question takes an afternoon of Slack archaeology. With it, it's a query, and it's the first thing the shared table council (step 3) should run before approving any change.

One normalized record, written by the scraper each time a migration applies anywhere:

2. Classify migrations by risk tier, not by size. A one line migration that adds a column with no default to a 200M row table is high risk. A 40 line migration that adds three new tables nobody reads from yet is low risk. Risk tiers should be mechanically detectable where possible:

This table is the seed of the review checklist you'll produce as the artifact.

3. Build the shared table ownership model. For every table with more than one consuming team, assign one of three governance modes:
Single owning team, others are guests. The owning team reviews all migrations; guest teams request changes through them. Works when one team is clearly primary (e.g., Payments owns transactions).
Joint council. No single team owns it; a standing small group (one rep per consuming team) reviews changes. Works for genuinely shared infrastructure tables like users or feature flags.
Frozen / migration only by platform team. The table is legacy, load bearing, and too dangerous for ad hoc changes. Only a designated platform/DBA adjacent team can migrate it, and everyone else goes through them. This is a deliberate bottleneck, chosen because the alternative (open access) has already caused an incident.

Write the mode down per table. An unwritten ownership model is the same as no ownership model the day someone new joins.

Choosing between the three modes is itself a decision worth making explicitly rather than by default:

The table is not permanent. A table that starts as a Frozen legacy asset because of a past incident should graduate back to Single owner or Joint council once it's been decomposed or stabilized, otherwise the "deliberate bottleneck" becomes an accidental one, and the platform team ends up doing every other team's migrations forever, which doesn't scale either.

4. Stand up the review process as a gate, not a suggestion. This usually means: a CODEOWNERS style mechanism (or CI check) that requires sign off from the relevant owner/council for medium+ tier migrations before merge, plus a lightweight async Slack/ticket protocol for low tier ones so you're not creating a bottleneck for genuinely safe changes. The single biggest governance failure mode is a process so heavy that engineers route around it, so the low tier must stay fast, or people will misclassify high risk changes as low risk just to avoid the queue.

Staff the migration literate reviewer role as a rotation, not a single person. A named DBA or "migration czar" becomes both a bottleneck (one person cannot review every medium tier PR org wide once you're past a few dozen engineers) and a single point of knowledge failure (they leave, and the org's migration safety walks out the door with them). A rotation of 4 6 senior engineers, one week on at a time, drawn from different teams, spreads the load and, as a side effect, spreads the L01 L09 knowledge itself. Rotating reviewers also naturally surface the "nobody told me this table was shared" gaps, because a reviewer from a different team will ask questions the requesting team's own reviewers wouldn't think to ask.

5. Instrument the process so you can tell if it's working. Track a small number of numbers monthly: the tier distribution (what fraction of migrations land in each tier, a healthy org should see the bulk in Low), median time to merge per tier (is Medium's 1 business day SLA actually being met, or is it silently becoming three days), and incident count attributable to migrations (did a High tier migration still cause a page, and if so was it despite the process or because the process missed something). These numbers are the feedback loop that keeps the tiering and checklist calibrated to reality instead of ossifying into whatever seemed right the day the doc was written.

6. Define the escalation path before you need it. When a migration goes bad in production, a lock that won't release, a backfill that's saturating replica I/O, a dropped column something still reads, there needs to be a pre agreed answer to: who has the authority to kill it, what's the kill command for this specific tool ( for a raw DDL, or for a shadow table tool that's mid copy), and who gets paged. This is L03's rollback thinking applied at the incident response layer (see the and corpus guides), decided in advance, not improvised at 2am by whoever's on call and has never seen this migration before.

7. Invest in the self service platform last, once you know what to encode. Steps 1 6 are process. Once the org has run that process for a few months, you know exactly which mistakes keep recurring and exactly which checks a human is doing by rote. That's what you automate, not before, or you'll build the wrong tool.

Produce the artifact.

Below is a real org level migration governance doc, the kind you'd publish to an internal wiki and actually enforce via CI/CODEOWNERS, not a document that exists to be read once and forgotten.

That document is deliberately short enough to read in ten minutes and specific enough to enforce in CI. Everything in sections 2 and 3 traces back to a concept from L01 L09, governance isn't a new body of knowledge, it's packaging the earlier lessons into something an org can run without every engineer having independently read this whole guide.

Pitfalls.

Writing a governance doc nobody enforces. A checklist that lives in a wiki and isn't wired into CODEOWNERS or CI is a suggestion, and suggestions get skipped under deadline pressure, which is exactly when they're needed most. If section 2's tiers aren't mechanically gating the PR, you don't have governance, you have a reading assignment.

Over tiering everything to High. The failure mode opposite to "no process" is "so much process nothing ships." If every migration requires synchronous review, engineers will either stop making necessary schema changes or start doing them outside the process (raw SQL run by hand against prod, the single worst outcome). Keep the Low tier genuinely fast, and audit the tier distribution quarterly; if 80% of migrations are landing in Medium/High, your classifier or your table ownership boundaries are wrong.

Ownership registry that's stale. Teams reorg, tables get new consumers, old owners move on. A registry that isn't reviewed on a cadence (quarterly, tied to a specific owning team) silently degrades into the same "everyone's table, no one's table" problem it was built to solve. Put a review date on the document itself, as in the example above.

No kill authority granted in advance. If the escalation path requires the migration author's approval to abort, and the author is asleep, in a meeting, or the one who introduced the bug and is now panicking, you've built an escalation path that doesn't escalate. Kill authority has to sit with the on call rotation for the database, independent of who wrote the migration.

Building the self service platform before you have the process. Teams with more platform engineering appetite than governance discipline sometimes jump straight to "let's build a migration tool" without first having lived through a few incidents and a few months of manual review. The tool ends up encoding guesses about what matters instead of the actual recurring failure modes. Phase the roadmap the way the artifact does, process first, automation second, and let the automation's scope be dictated by what you've actually seen go wrong.

Treating the shared table council as a rubber stamp. A joint review group that approves everything because no one wants to be the blocker is worse than no review, it creates false confidence. The council's job includes saying no, and that has to be a survivable outcome for the requesting team (i.e., there's a path to get an urgent change through faster, like an expedited High tier review, rather than a hard no with no alternative).

Ignoring the "why did this take three sign offs for a one line change" complaint. If engineers are frustrated by the process, that's signal, not noise. Sometimes it means the tiering is miscalibrated (fix the classifier). Sometimes it means the underlying tooling (Phase 2/3 in the roadmap) hasn't caught up yet and humans are doing what a linter should. Either way, governance that isn't periodically revisited against real complaints ossifies into bureaucracy that people build workarounds for.

Classifying by author instead of by change. It's tempting to wave a senior engineer's migration through without the checklist because "they know what they're doing." This defeats the entire point of a mechanical risk tier, a senior engineer is exactly as capable of missing a shared consumer they've never worked with as a junior one, and a review process with informal seniority carve outs will, over time, train your most experienced people to skip the parts of the checklist (blast radius naming, rollback documentation) that exist precisely to catch what an individual can't see alone. The tier should be a property of the migration, never of who's submitting it.

One governance doc trying to serve every engine and every team's tooling. An org running Postgres, MySQL, and SQL Server side by side cannot have a single lock behavior appendix, L02's "does this rewrite the table" answer differs by engine and version. If the governance doc hand waves this ("check if the operation is safe" with no per engine detail), engineers on the less common engine will either guess wrong or ignore the doc entirely because it clearly wasn't written with them in mind. Either maintain per engine appendices or scope the doc explicitly to the engines it actually covers and say so.

Terms used.
Org level migration governance, the combination of risk tiering, review process, ownership model, and tooling investment that makes migration safety a property of the system rather than of whichever individual happens to be involved in a given PR.
Cross team shared database coordination, the practice of explicitly tracking which teams consume a table they don't own, and routing schema changes to that table through a process all consumers have visibility into, rather than relying on the author to independently know every downstream reader.
Migration review process, the mechanized gate (CI tiering, required reviewers, checklists, SLAs) that determines how much scrutiny a given migration gets before it merges, calibrated by risk rather than by size or by who wrote it.
Self service migration platform, tooling (linting, automated rehearsal against production shaped data, request routing to the correct owner) that encodes the org's accumulated migration safety knowledge so that a correct, safe migration is also the path of least resistance, without removing human review from genuinely high risk changes.
Shared table ownership model, the explicit assignment of one of a small set of governance modes (single owner, joint council, frozen/platform only) to any table with more than one consuming team, written down and periodically reviewed.
Risk tier, a classification (e.g., low/medium/high) applied to a migration based on mechanically detectable signals (lock behavior, table sharing, row counts, reversibility) that determines the required review depth, distinct from and more useful than classifying by line count or author seniority.
Escalation path, the pre agreed sequence of detection, kill authority, kill mechanism, and notification that governs what happens when a migration goes wrong in production, designed so no one is improvising authority or commands during an incident.

Going deeper.
Every concept referenced in the checklist and pitfalls sections traces back to an earlier rung in this guide: locking, reversibility, deploy/migrate decoupling, expand contract, backfills, online DDL tooling, migration testing, and cutover mechanics. If any checklist item above feels unfamiliar, that's the lesson to go back and read, this one assumes you've internalized all nine.
Start with if you're arriving at governance without the foundational model of what a migration is and why it's versioned code in the first place.
For the incident response mechanics referenced in the escalation path (paging, postmortem structure, on call authority), see and, this lesson only covers what's migration specific.
For how release trains, feature flag rollout, and deploy pipelines interact with the deploy/migrate decoupling this whole guide depends on, see and.
For how to design services and shared tables so fewer things end up needing a joint review council in the first place, see, and, good service boundaries and good schema design are governance's best force multiplier, because they shrink the set of tables that need the heaviest tier of review.
For the CI gate mechanics (automated migration linting, gating merges on generated checks) see.
For engine specific lock behavior referenced by the classifier in section 2 of the artifact, see, and.
If your org runs backfills or migration jobs through an async worker system rather than inline in the deploy, see for how to govern those the same way, the risk tiering logic in this lesson applies just as well to a backfill queued as a job as to one run via a migration file.


Part 15. Debug.

Database Migrations & Schema Evolution: Debugging at Staff Level.
How to diagnose a migration that has already gone wrong on a live database, reading the difference between "slow," "stuck," and "half applied," localizing the fault to schema vs data vs code, cornering the classic nightmares (queue pileups, backfill/write races, N 1 skew), and knowing the moment to stop root causing and stabilize.

Debugging in this domain has a cruel property: the thing that's broken is usually stateful and shared, so a bad migration doesn't just fail, it changes the database out from under every other request, and the blast radius keeps growing while you think. You are rarely debugging a crash; you are debugging a database that is up but wrong, or up but frozen, and the clock is the real adversary. The staff move is to have a fixed triage order you follow before you form any theory, because the domain punishes improvisation harder than almost any other.

How this layer fails.

The characteristic failure modes here are specific, learn to recognize them by shape:
The lock queue freeze. A DDL statement (often a cheap one) requests a lock that conflicts with an already open transaction, queues behind it, and every ordinary request that arrives after the DDL queues too. The table goes from healthy to fully frozen in one instant, for a change that itself does almost no work. The migration isn't slow, the wait is the outage. This is L02's central failure, and it's the most common migration incident there is.
The surprise rewrite. A statement classified in your head as metadata only turns out, on this engine version and this exact clause, to rewrite every row under a wide lock, a defaulted, a pre 8.0.29 MySQL, an that isn't binary coercible. Fast on the 10k row dev table, hours on the 400M row prod table.
The half applied migration. The migration died partway, a statement failed, the connection dropped, the deploy timed out, leaving the schema in a state that is neither the old shape nor the new one, and possibly leaving the history table's last row lying about what actually happened. Now old code, new code, and the migration tool all disagree about what the schema is.
The backfill/write race. The backfill moves existing rows into the new shape, but rows written by live traffic after the cursor passed land in the old shape (or vice versa), so the backfill reports "done" while a trailing set of rows is permanently in the wrong shape. Silent, and invisible until something reads those specific rows.
N 1 / N+1 schema skew. During a rolling deploy, old code (N 1) and new code (N+1) run simultaneously against whichever schema is live. If a migration removed or renamed something the still running old code needs, or new code assumes a column the migration hasn't added yet, you get errors on a fraction of requests that tracks the deploy's rollout percentage, then resolves on its own as the rollout completes. Looks like a flapping, partial outage.
The irreversible "rollback." Someone runs the down migration to recover, but the forward migration was destructive (dropped a column, deleted rows). The down migration recreates the structure and silently leaves it empty or wrong. The rollback "succeeds" and makes things worse, you're now past the point of no return and pretending you aren't (L03).
Replica divergence and lag storms. A rewrite based change replays as a rewrite on every replica: Postgres streaming replicas stall on AccessExclusiveLock replay (canceling standby queries or pausing replay), MySQL replicas serialize a COPY rebuild behind normal traffic and spike lag. A migration that was merely slow on the primary becomes query cancellations and failover alarm noise across every downstream read replica.
Dual write inconsistency. During a transition, one of the two writes succeeds and the other fails, and now the old and new paths disagree for that row. The shadow read mismatch metric spikes, or worse, it doesn't because the comparison itself has a bug.

The triage sequence.

The first fifteen minutes, in order, and why this order:
Is the table frozen, or just slow? First question, because it forks everything. Open the activity inspectors immediately (pg stat activity +, or + information schema.innodb trx). If you see a pile of sessions all waiting on the same relation, this is a lock queue freeze, go to step 2. If sessions are running but slow, it's a rewrite or load problem, go to step 3. You look here first because a freeze is the highest severity, fastest growing failure and it has a specific, fast remedy.
If frozen: find the head of the queue. The blocker is almost never the migration, it's whatever the migration is waiting behind. Identify the oldest transaction holding a conflicting lock on the relation. This is the single decision that ends the outage: terminate that blocker (or the stuck DDL) and the queue drains in a burst. You do this before diagnosing why the migration was risky, because every second of freeze is full unavailability.
What did the migration actually do, and did it finish? Read the history table on the affected database and compare its last row to what the repo says should have run. Three cases: (a) it committed, the schema changed, now reason about that change's effects; (b) it's still running, it's a rewrite or a wait, back to steps 1, 2; (c) it's half applied, the history table and the real schema disagree, which is the worst case and the one you must not "fix" by re running blindly.
Correlate to the deploy timeline. Line up the symptom's start against the migration timestamp and the app deploy's rollout curve. If errors began mid rollout and affect a fraction of requests, suspect N 1/N+1 skew, not the migration mechanics. If they began exactly at the migration timestamp and affect all requests to a table, suspect lock or rewrite. The timeline tells you which layer to open next.
Check the replicas. Even if the primary looks fine now, a rewrite based change may still be replaying downstream. Look at replica lag and recovery conflict signals before you declare it over, a "resolved" primary incident can still be an active replica incident.

Only after these five do you start forming a root cause theory. The order exists because each step either ends the incident (2) or tells you which of the eight failure modes above you're in (1, 3, 4, 5), and forming a theory before you know the failure class is how people spend an hour fixing the wrong thing while the table stays down.

Localizing the fault.

The search space here has natural cut lines. Use them to halve the problem instead of staring at the whole system:
Schema layer vs. data layer vs. code layer. The first and biggest cut. Is the schema wrong (a column missing, a type changed, an index gone), is the data wrong (rows in the wrong shape, a backfill incomplete), or is the code wrong for a schema that's actually fine (N 1 skew, an app assuming a shape that isn't live yet)? A single query answers the schema question definitively, inspect the live table definition. A single count answers a lot of the data question, count rows still in the old shape. If both come back clean, the fault is in the code/schema compatibility layer, and you've eliminated two thirds of the surface in two queries.
All requests vs. a fraction of requests. A fault hitting 100% of requests to a table is a schema/lock problem, the database itself is in one wrong state. A fault hitting some requests is almost always skew: N 1/N+1 code running against a schema one of them doesn't expect, or a backfill that reached some rows and not others. The percentage often matches the deploy rollout percentage, that correlation is a fingerprint for N 1 skew specifically.
Bisect the migration, not just the symptom. If a migration bundles several statements, the half applied case tells you which statement was the last to commit, the history table plus the live schema is your bisection oracle. You don't re run the whole migration; you determine the exact statement it died on and resume from there (which is why idempotent, individually guarded statements matter so much).
Bisect the backfill by cursor position. For a suspected backfill race, the checkpoint is the bisector. Rows before the last checkpoint should be in the new shape; rows after should be in the old. Count the wrong shape rows on each side of the cursor: wrong shape rows below the cursor mean the backfill logic is buggy; wrong shape rows written after the run finished mean a write path race (the dual write isn't covering them). Same symptom, opposite fixes, and the cursor tells you which.
Old path vs. new path (during a cutover). When a dual write/shadow read transition misbehaves, the mismatch metric partitions the fault: read the specific rows that mismatch and ask which path is wrong. If the new path is consistently wrong, the migrate logic is buggy; if it's intermittent, suspect a write ordering race between the two writes.

The hard bugs.

The classics of this domain, and how a staff engineer corners each:
The queue pileup heisenbug (the unrelated long running query). The nightmare: the migration itself is provably cheap, the on call engineer stares at it and finds nothing wrong, because the migration isn't slow, it's waiting behind a nightly analytics job or an app side SELECT left open in a transaction. Cornering it: stop staring at the migration and look at the queue. The activity inspectors show the true head of line blocker, which has nothing to do with the migration. The tell is that the blocked thing and the blocking thing are unrelated. Prevention is a lock timeout so the DDL fails fast instead of anchoring the queue, plus long running transaction alerting so you see the blocker coming.
The prod only rewrite. Passes every test, runs in 3 seconds on staging, takes 3 hours in prod, because staging has 10k rows and prod has 400M, and the operation scales with table size on this engine version. Cornering it: never trust a duration measured on staging; the only instrument that reveals this is a rehearsal against a production shaped copy (same row count, same engine version and edition, Aurora/RDS are not vanilla) as in L08. Once you suspect it live, confirm by classifying the exact clause against the engine version, not the SQL family.
The silent backfill race. The backfill reports 100% done, dashboards are green, and weeks later a subset of rows turns out to have been in the wrong shape the whole time, the ones written by live traffic in the window between "backfill passed this ID" and "dual write turned on." Cornering it: reconstruct the ordering of three events per row range, backfill cursor passage, dual write activation, and the row's own write time. The race lives in any range where a row was written after the cursor but before dual writes covered it. The fix is sequencing (dual write before backfill, so no row escapes both), and the detection is a re run of the idempotent backfill that should touch zero rows if everything's consistent.
N 1/N+1 skew that "fixes itself." Errors appear mid deploy, affect a fraction of traffic, and vanish once the rollout completes, so by the time someone investigates, it's gone, and it looks like a flake. Cornering it: correlate the error rate against the deploy rollout curve; a fraction matching the rollout percentage is the fingerprint. The root cause is a migration that wasn't decoupled from the deploy (L04), old and new code couldn't both run against the live schema. It'll come back on the next deploy of the same change unless you re sequence it as expand contract.
The rollback that made it worse. The forward migration was destructive; someone ran the "down" to recover; the down recreated an empty column and the data is gone. Cornering it: the moment you're touching a down migration under pressure, stop and verify reversibility first, does this specific down actually restore data, or just structure? Past the point of no return, "rollback" is a trap and roll forward is the only real path. The evidence you need (the dropped data) may only exist in a backup or a replica that hasn't caught up yet, preserve those before doing anything else.

False trails.

Symptoms in this domain that reliably point people at the wrong cause:
"The migration is slow, so the migration is the problem." Usually false in a freeze. The migration is fast; it's the wait that's slow, and the true culprit is an unrelated open transaction. Chasing the migration's SQL wastes the whole incident.
"Staging ran it in seconds, so prod is safe." The most expensive false comfort in the domain. Staging's row count and quiet traffic hide both rewrite duration and queue pileup risk. A green staging run tells you the statement is syntactically fine and nothing more.
"The rollback succeeded, so we're recovered." A down migration can report success while silently failing to restore data (destructive forward) or while itself being a table rewrite that starts a second incident. "Exit code 0" is not "data is back."
" / means no lock, so lock can't be the issue." These shrink the dangerous window; they don't eliminate the brief exclusive lock at catalog flip or cut over, which still queues behind an open transaction. A "lock free" operation can still cause a lock queue freeze.
"Errors are intermittent, so it's a flaky app bug." Intermittent, fraction of traffic errors during or just after a deploy are the signature of N 1/N+1 schema skew, not a flake. Treating it as application flakiness means it silently recurs on every deploy of that change.
"Replicas are read only, they can't be affected by a schema change." False, replicas replay the schema change, and a rewrite or exclusive lock replay can cancel their queries or stall replication. A primary that's recovered can coexist with replicas still mid incident.

When to stop debugging.

The staff judgment call: root causing and stabilizing are different jobs, and in this domain stabilize first far more often than in stateless services, because every second of a frozen or diverging database compounds.
Mitigate first triggers. If a table is frozen (lock queue), you do not finish diagnosing why before you act, you terminate the head of line blocker (or the stuck DDL) to drain the queue, then diagnose from a recovered state. If a rewrite is mid flight and causing an outage, you kill it and route to an online mechanism (L07) rather than waiting hours for it to finish. If a cutover flag is causing errors, you flip it back first, that's the entire reason it's a flag (L09), and investigate after.
Rollback vs roll forward is a reversibility question, not a preference. Before you reach for a down migration under pressure, answer one question: is this change past the point of no return? If the forward migration was additive/non destructive, rollback is clean and fast, take it. If it was destructive, the down migration is a trap; roll forward to a fixed state instead, because "rolling back" a dropped column just recreates it empty (L03). Deciding this while the incident burns is why the reversibility of every migration should be settled before it ships.
Preserve evidence while you stabilize. Stabilizing destroys state, so capture it first, and this is cheap if you're deliberate. Before terminating the blocker, screenshot or dump the activity/lock inspector output (you'll want the exact blocker in the postmortem). Before running any down migration on a destructive change, confirm a backup or a lagging replica still holds the pre migration data, that replica may be the only copy of the dropped rows, and letting it catch up destroys your recovery source. Before flipping a cutover flag back, snapshot the shadow read mismatch metric so you can prove which path was wrong. The rule: one cheap capture per irreversible action, then act.

The mark of staff level work here isn't heroic live debugging, it's recognizing, fast, when the honest move is to stop investigating, put the database back into a known good state, preserve the evidence on the way, and do the root cause analysis once nothing is on fire.

See also.
Tools, the instruments (inspectors, timeouts, online tools, flags) this playbook drives.
Concepts, the concept ladder these failure modes map onto.
L02, Reading the Lock Behind the ALTER, the lock queue freeze, in full.
L04, Decoupling Deploy From Migrate, the source of N 1/N+1 skew and how to design it out., the general live incident discipline this specializes., the systematic debugging spine underneath this domain specific playbook., the availability goal every one of these bugs threatens.


Part 16. Tools.

Database Migrations & Schema Evolution: Tools.
The staff engineer's instrument panel for changing a live database's shape without dropping a request or losing a row, the frameworks that version the change, the inspectors that reveal the lock behind it, the tools that move data online, and the switches that make the cutover reversible.

There is no single "migration tool." A schema change that stays safe end to end passes through four different classes of instrument: the framework that turns your change into ordered, tracked code; the lock and activity inspectors that tell you whether it's safe to run right now; the online change mechanisms that move data while traffic keeps flowing; and the cutover switches (flags, dual write/shadow read harnesses) that make the final flip a monitored event instead of a leap. Knowing which instrument answers which question, and configuring the boring half before the incident, is the whole game.

The toolbox at a glance.

Core tools, deeply.

The migration framework, and the history table it lives or dies by.

What it is. A framework (Flyway, Liquibase, Alembic, Rails/ActiveRecord migrations, Django migrations, Prisma Migrate, golang migrate, sqitch, they differ in surface, not in soul) takes your schema change out of a console and makes it a versioned, ordered file. After each successful apply it records a row in a history table, Flyway's flyway schema history, the generic schema migrations, Alembic's alembic version, so every environment knows exactly which migrations it has run and which are still pending. That history table is the source of truth for which schema is live, which is the thing every other tool in this list quietly assumes you know.

How a staff engineer actually uses it. The tutorial teaches you the "apply" command. Staff use is about the history table as a diagnostic surface: when prod behaves as if it's on a different schema than your branch, you don't guess, you read the history table on prod and diff it against the ordered file list in the repo. You treat a framework's checksum mismatch or an out of order version as a drift alarm, not an annoyance to baseline away. And you never hand edit a migration file that's already applied in any environment; you write a new forward migration, because the history table's whole value is that an applied migration is immutable.

One power move. Split every migration into a schema migration and a data migration, tracked as separate versioned files. The framework wants to treat "add column + backfill it" as one step; a rewrite heavy backfill inside a DDL transaction is exactly how you get a multi hour lock. Separating them lets the fast DDL land instantly and the slow backfill run as its own throttled, resumable job (L06), same framework, two history rows, two independent blast radii.

Blind spot. The framework tells you what order to apply changes and whether one finished, it tells you nothing about lock cost or blast radius. It will happily run an that rewrites a 400M row table under and report success right up until the outage. It also can't judge reversibility: it will generate or accept a "down" migration for a that can never actually restore the dropped data (L03). The framework is a bookkeeper, not a safety system.

The lock & activity inspectors, your only real time X ray.

What it is. The engine's live view into who holds what: in Postgres, pg stat activity (every session, its state, how long its current query has run) joined against pg locks (which locks are granted and which are waiting, via the granted column); in MySQL, information schema.innodb trx (open InnoDB transactions and their age) and (every session with its Time). These are the instruments that reveal the failure mode L02 spends its length on: the lock queue pileup, where a metadata only ALTER that would take 2ms instead queues behind an unrelated long running transaction and freezes the whole table.

How a staff engineer actually uses it. Not once, but as a before and during pair. Before DDL: query for any non idle, long running transaction touching the target table, and for anything already waiting on a lock. A single open transaction, even a read only reporting SELECT, is the strongest predictor of an ALTER caused outage, so a hit here means "wait or reschedule," not "proceed carefully." During an incident where a table has gone silent: the same queries, run immediately, are how you find the head of line blocker and decide whether to terminate it.

One power move. Build the "who's blocking whom" query into a one keystroke saved snippet before you need it, joining the blocked session to the blocking session's PID and its query text. Mid incident, the difference between "the orders table is down and I don't know why" and "session 8814 running a 41 minute report is the head of the queue" is thirty seconds versus twenty minutes, and you cannot write that join calmly while the pager is going off.

Blind spot. The inspectors show you now. They can't predict that a nightly analytics job will still be running when your 2pm deploy fires, and they can't tell you a lock request is about to arrive. They're a snapshot, not a forecast, which is why they pair with a lock timeout (so a bad snapshot fails fast) rather than replacing it.

The lock acquisition timeout, the cheapest safety belt in the domain.

What it is. A session setting that bounds how long a statement will wait to acquire a lock before erroring: Postgres lock timeout, MySQL lock wait timeout. It does not make the DDL faster; it makes a stuck DDL fail loudly instead of sitting in the queue indefinitely with the entire application queued behind it.

How a staff engineer actually uses it. Wrapped around every production DDL, set to a small value (a couple of seconds), and paired with a retry with backoff loop in the deploy tooling rather than a bare failure. The reasoning: a failed acquisition usually means a transient long running query is in the way; a short timeout plus a retry gives that query time to clear on its own while guaranteeing you never convert a 2ms change into a 40 minute freeze. Staff engineers treat "ran DDL during business hours without a lock timeout" as a near miss to review, not a style preference.

One power move. Set lock timeout narrowly (just the lock wait) rather than reaching for statement timeout (the whole statement). You want a legitimately slow but granted rewrite to run to completion once it holds the lock; what you want to kill is the waiting. Conflating the two either aborts a healthy in progress rewrite or leaves the queue pileup door open.

Blind spot. A timeout protects against the wait, not against a change that's genuinely a table rewrite. Once the lock is granted, a rewrite still holds it for its full duration, the timeout is silent at that point. It's a guard on the queue, not on the work.

The online schema change tools, moving a mountain while people walk on it.

What it is. Mechanisms that alter a large table while it stays readable and writable: Postgres's built in, and the MySQL shadow table copiers (Percona Toolkit; keeps the shadow table in sync with triggers) and (GitHub; keeps it in sync by streaming the binlog, no triggers). All three trade a long exclusive lock for a slower, throttleable copy that only needs a brief exclusive window at the final cut over.

How a staff engineer actually uses it. The tool choice is the risk decision. 's trigger approach adds write overhead to the live table for the whole run and behaves badly if the table already has triggers; 's binlog approach avoids that and gives you an interactive control channel to throttle or pause a run in flight, which is why it's the default for the biggest, hottest tables. Staff engineers lean on the throttling controls, load thresholds and a throttle switch you can flip without killing the run, as the real feature: the goal is a copy that automatically backs off when replica lag or primary load climbs, so a multi hour migration never becomes a self inflicted incident. They also plan the cut over as its own moment: the brief exclusive lock at the swap is the one dangerous instant, so they gate it to a low traffic window and keep the activity inspectors open while it fires.

One power move. Rehearse the cut over, not just the copy, against a production shaped replica, and where the tool supports postponing the swap, let the copy finish early and trigger the final flip by hand at a moment you chose, with the lock inspectors already open. The copy phase is forgiving; the swap is where the brief lock lives, and it's the part staging never exercises.

Blind spot. These tools solve lock duration; they don't solve correctness or semantics. They can't tell you the type change you're copying into is lossy, they add real load and replication lag while they run (a slow copy on a busy primary is its own hazard), and will leave an INVALID index behind on failure that you must drop and retry by hand. They move data safely; they don't judge whether the move is right.

The backfill runner, a data migration is not a schema migration.

What it is. The batched, throttled, checkpointed job that populates or transforms existing rows into a new shape, whether it's a framework task, a background job worker, or a bespoke script. Its defining property is that it records progress (the last processed ID or a cursor) so a crash or pause resumes from where it stopped instead of restarting from zero.

How a staff engineer actually uses it. As a first class, observable job, never as a one shot. That means: bounded batch sizes, a deliberate pause between batches to let replicas catch up and other traffic breathe, a checkpoint after every batch, and a metric emitted per batch (rows done, rows remaining, current replica lag). The mental model is "a long running distributed job that happens to touch the database," which is exactly why L06 sends you toward the background jobs discipline.

One power move. Make the backfill idempotent and re runnable against already migrated rows, write it so running it twice over the same range is a no op (guard on "already in new shape"). Then you can safely resume after a crash, re run over a suspect range to prove correctness, and let it overlap with live dual writes without double applying. A backfill you can only run once is a backfill you can't recover.

Blind spot. The runner moves rows that already exist; it doesn't know whether new writes arriving during the run are landing in the new shape. That's the dual write's job. A backfill run in isolation always races the live write path, it can complete "successfully" while rows written after its cursor passed are still in the old shape.

Feature flags + the dual write / shadow read harness.

What it is. The cutover switches. A dual write sends every change to both old and new paths during the transition so the new path accumulates real data before anything reads from it. A shadow read reads from both and compares (without serving the shadow result) to prove the new path is correct. A feature flag gates the final flip so it toggles instantly, no deploy, and reverts just as instantly.

How a staff engineer actually uses it. As an evidence gathering apparatus, not just a switch. Shadow reads are run with a comparison metric, the mismatch rate between old and new, and the cutover is gated on that number reaching (and holding at) zero, not on a calendar date. The flag is chosen and tested for instant, deploy free revert specifically, because the whole point is that the flip is reversible right up to the point of no return (L03).

One power move. Emit and alert on the shadow read mismatch rate as a live metric before you flip anything. Discovering the new path is wrong from a graph during shadow reads costs you nothing; discovering it after cutover, from customer reports, costs you an incident and your rollback window.

Blind spot. The harness proves the new path matches the old path, it can't tell you the old path was right to begin with, and a dual write can mask a bug that exists identically in both. It also adds write amplification and a consistency question of its own (what if one write succeeds and the other fails?), so it's a transition tool to remove promptly, not a permanent architecture.

Choosing under pressure.
"I have a schema change to ship and I don't know if it's safe." Inspectors first, framework second. Classify the DDL (rewrite vs. metadata only, and the lock it needs) for your exact engine version, then query the activity inspectors for a long running transaction on the target table. Only once it's classified Low and the table is quiet do you let the framework run it, with a lock timeout set. This is the L02 discipline, and it comes before touching any migration file.
"The table is huge and the change is a rewrite." Skip the raw ALTER entirely and go to an online tool (L07): for a Postgres index, / for a MySQL table rewrite, or decompose into expand contract phases where each individual step is cheap. The framework still tracks it; the mechanism is the online tool.
"I'm changing what a column means, not just adding one." This is a cutover, not an ALTER. Reach for the expand contract sequence (L05) plus the dual write/shadow read harness (L09): expand to add the new shape, backfill the old rows, dual write new rows, shadow read to prove correctness, flip a flag, then contract. No single tool does this, it's the harness plus the backfill runner plus a flag, sequenced.
"The table is frozen right now and I'm on call." Inspectors, immediately, nothing else. Find the head of line blocker (the oldest transaction holding a conflicting lock), decide whether to terminate it, and hold off on any new DDL until the queue drains. Diagnosis before action, see the debugging playbook and.

Setup that pays rent.

The incident is not the time to add logging. Configure these while it's calm:
A saved "who's blocking whom" query, one keystroke away. The join from blocked session becomes blocking session becomes its query text and age, for both engines you run. You will need it mid incident, and you cannot compose it calmly then.
A default lock timeout / lock wait timeout in the migration tooling itself, so no human has to remember it per statement, plus a retry with backoff wrapper around DDL. Make the safe path the default path.
A CI migration gate (L08) that, on every migration PR, applies the migration to a production shaped fixture, asserts data integrity, and runs the down migration, so "does this reverse?" is answered by the pipeline, not discovered in prod.
Long running transaction alerting. An alert on any transaction open longer than N seconds against your hot tables. This is the single signal that most reliably predicts an ALTER caused outage, and it turns L02's manual "check before you deploy" into a standing tripwire.
A production shaped rehearsal environment, same row counts, same index set, same engine version and edition (Aurora/RDS/Cloud SQL are not vanilla). Rewrite duration and lock pileup risk are both invisible on a 1% scale staging table; a realistic copy is the only place they surface before they're live.
The history table wired into observability. A dashboard or check that shows each environment's applied migration count and latest version, so schema drift between prod and your branch is something you see, not something you discover when a query fails.

Configure the boring half in advance and a risky migration becomes a monitored, reversible, well instrumented event, which is exactly what "zero downtime" actually means in practice.

See also.
Concepts, the concept ladder these tools operate on.
Debugging at Staff Level, when a migration has already gone wrong and you need to diagnose it live., the broader availability discipline migrations are one instance of., the storage engine mechanics behind why some changes rewrite and some don't., the runner discipline a resumable backfill is built on.


Part 17. Dictionary.

Dictionary.

Expand contract (parallel change), A pattern for shipping a breaking schema change as three separate steps: expand (add the new, additive shape alongside the old), migrate (move data and switch reads/writes to the new shape), and contract (remove the now unused old shape). Each step is independently deployable and reversible until the contract step.

Backfill, A data migration that populates or transforms existing rows to match a new schema shape, run as its own phase separate from the DDL change itself, typically in batches over time rather than as a single statement.

Online schema change, Any technique for altering a table's schema while it remains readable and writable by production traffic, as opposed to taking the table offline or accepting a long lock.

DDL lock (ACCESS EXCLUSIVE / metadata lock), The lock a database engine takes while applying a schema change. An lock (Postgres) or full table lock blocks all reads and writes for the duration; a metadata only lock is brief and doesn't block normal traffic.

gh ost, GitHub's online schema migration tool for MySQL. It copies a table's data into a new shadow table via row by row streaming (not triggers) and cuts over atomically, avoiding the long locks of a direct ALTER.

pt online schema change (pt osc), A Percona Toolkit tool for MySQL online schema changes. It creates a shadow table, uses triggers to keep it in sync with live writes, copies existing rows in batches, then swaps the tables in.

Forward migration, The "up" half of a migration: the script that applies a schema or data change moving the database from one version to the next.

Down migration, The script that reverses a forward migration, returning the schema to its prior state. Not every forward migration has a down migration that can fully restore lost data.

Idempotent migration, A migration safe to apply more than once without changing the outcome or erroring, e.g. using guards, which matters when a migration run is retried after a partial failure.

schema migrations table, The history table a migration tool writes to after each successful migration, recording which migrations have already been applied so the tool knows what's left to run.

Dual write, Writing every change to both the old and new data path/schema simultaneously during a transition period, so the new path accumulates real data before anything reads from it exclusively.

Shadow read, Reading from both the old and new data path and comparing the results (without serving the shadow result to the user) to verify the new path produces correct data before cutting over.

Feature flag gating, Wrapping the final cutover to a new schema or data path behind a feature flag, so the flip can be toggled instantly without a code deploy, and just as instantly reverted.

N 1/N+1 compatibility, The requirement that, during a rolling deploy, the previous version of the code (N 1) and the next version (N+1) both function correctly against whichever schema version happens to be live at that moment.

Zero downtime migration, A schema or data migration executed such that the application remains fully available, no maintenance window, no failed requests, throughout the change.

Table rewrite, A DDL operation that requires the database to rebuild the entire table's physical storage (e.g. changing a column's type in some engines), which is slow and typically holds a heavier lock proportional to table size.

Metadata only change, A DDL operation that only updates the database's catalog/metadata without touching existing row data, making it fast regardless of table size (e.g. adding a nullable column in Postgres).

Point of no return, The specific step in a migration sequence after which the change can no longer be cleanly rolled back, typically once old data or the old schema shape has been destructively removed.

Migration rehearsal, A dry run of a migration against a copy of production shaped (and ideally production scale) data, used to catch lock duration, performance, and correctness issues before running it against the real database.

Cutover, The moment a system fully switches from an old data path/schema to a new one, the culmination of an expand contract or dual write sequence.

Checkpointed batch job, A backfill or long running data job that records its progress (e.g. the last processed ID) so that if it crashes or is paused, it can resume from where it left off instead of restarting from scratch.

Additive schema change, A schema change that only adds structure (a new column, table, or index) without altering or removing anything existing, making it inherently backward compatible with old code.

Destructive migration, A schema or data change that removes or overwrites something (dropping a column, deleting rows, changing a type in a lossy way) and therefore can't be fully undone once applied.


Part 18. Design.

Design Spec.

Slug:
Cluster:

Scope: Zero downtime migrations, expand contract pattern, online schema change, backfills, reversibility/rollback, migration testing, decoupling deploy from migrate.

Lesson Sequence.

Rubric Dimensions (12).
Can write a versioned, reversible migration file for a routine change without help
Can predict which DDL operations will lock/block a live table on a given engine
Can design a deploy/migrate compatibility window (N 1/N+1) for a breaking schema change
Can execute a full expand contract sequence across multiple deploys
Can design and run a safe, resumable backfill on a large table
Can choose the right online schema change mechanism for a given table/operation
Can write CI tests and a rehearsal process that catch a broken migration before prod
Can design a dual write/shadow read cutover with a real revert path
Can recognize the point of no return in a migration and plan the rollback around it
Can review someone else's migration PR and catch lock/reversibility/compatibility issues
Can coordinate a schema change across multiple services/teams sharing a database
Can set org level migration policy/tooling that scales beyond one team

Dictionary Terms (23).

expand contract (parallel change), backfill, online schema change, DDL lock (ACCESS EXCLUSIVE / metadata lock), gh ost, pt online schema change (pt osc), forward migration, down migration, idempotent migration, schema migrations table, dual write, shadow read, feature flag gating, N 1/N+1 compatibility, zero downtime migration, table rewrite, metadata only change, point of no return, migration rehearsal, cutover, checkpointed batch job, additive schema change, destructive migration.

Related Guides.
database internals
relational databases
postgresql
sql server
indexes
query optimization
backend architecture patterns
microservices
release management
cicd pipelines
testing in ci
incident response
sre reliability engineering
background jobs
distributed systems
data modeling

Missing Concept Guides.

None flagged in the design spec.
