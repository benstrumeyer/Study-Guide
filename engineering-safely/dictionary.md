# Engineering Safely — Blast Radius, Reversibility & Dangerous Operations — Dictionary

Every term used across the ten lessons of this guide, defined in plain English — your quick-reference glossary from first instinct to architectural discipline.

---

- **Abort criteria**: The conditions defined in advance that should cause you to stop a change mid-execution and roll back rather than continue. Establishing abort criteria before starting a migration or deployment forces you to decide when "bad" is bad enough; without them, teams tend to keep pushing forward under pressure and turn a recoverable situation into a disaster.

- **Acknowledge (state-changing command)**: The deliberate mental pause — and often a physical one, like retyping a target name or passing an explicit flag — before executing a command that changes state. The purpose is to interrupt the autopilot that carries read habits into write contexts; it is a friction mechanism, not a formality.

- **Backfill**: A write operation that populates a new column, index, or data structure with values derived from existing data. Backfills are typically large, long-running, and touch rows that were written before the new structure existed; they must be done in batches to avoid locking the table or overwhelming the database.

- **Backup**: A copy of data (or infrastructure state) taken at a point in time and stored separately from the live system, so it can be used to restore the system if data is lost or corrupted. A backup has no value until it has been tested; an untested backup is an assumption, not a safety net.

- **Backward-compatible change**: A schema or API change that does not break existing consumers. Adding a nullable column, adding a new endpoint, or relaxing a constraint are backward-compatible; dropping a column that old code still reads is not. Backward compatibility is the prerequisite for safe, staged migrations.

- **Batch (batched operation)**: Breaking a large write — a backfill, a DELETE of millions of rows, a data migration — into smaller chunks processed sequentially, with pauses between them. Batching keeps any single statement's lock time short, allows progress reporting, and makes the operation resumable if it fails partway through.

- **Blameless stance**: A cultural and process posture in which post-incident reviews focus on system weaknesses and process failures rather than individual fault. The goal is to get honest timelines and accurate contributing factors; blame suppresses information and causes people to hide mistakes rather than report them early.

- **Blast radius**: The scope of damage a failed or mistaken operation can cause — how many users, records, services, or regions are affected. A blast radius can be measured spatially (one table vs. the whole database), numerically (one user vs. all users), or by severity (degraded feature vs. total outage).

- **Blue/green deployment**: A rollout strategy that maintains two identical production environments — "blue" (current live) and "green" (the new version) — and switches traffic atomically from one to the other. If the green environment has problems, rollback is a single traffic switch back to blue, making it fast and low-risk for stateless services.

- **Calibration (of caution)**: The discipline of matching the intensity of your safety process to the actual risk of an operation. Over-caution on trivial changes wastes time and trains people to ignore controls; under-caution on dangerous changes is how incidents happen. Good calibration means near-zero friction on two-way doors and meaningful ceremony on one-way doors.

- **Canary**: The smallest initial slice of production traffic or users that receives a new change first, before any wider rollout. The term comes from the practice of sending a canary bird into a mine to detect dangerous gases; if the canary dies, you don't send the miners. A canary deployment lets you observe real-world behavior at minimal blast radius before expanding.

- **Change plan**: A written, step-by-step description of what will happen during a change, including the sequence of actions, the expected state after each step, the verification checks, and the rollback procedure. A change plan converts an operation from a mental improvisation into a reviewable artifact.

- **Change window**: A pre-agreed time period during which potentially disruptive changes are permitted to be applied to production. Change windows are chosen to minimize impact — typically low-traffic periods — and give teams a shared expectation of when risk is deliberately elevated.

- **Check-before-act**: The pattern of reading current state immediately before writing, to confirm the world is as you assume before you change it. Examples include running `SELECT COUNT(*)` before a mass DELETE, running `terraform plan` before `apply`, and checking a resource's current configuration before patching it.

- **Concurrent / online index creation**: A database feature (available in PostgreSQL, MySQL, and others) that builds an index in the background without holding a long exclusive lock on the table. It allows reads and writes to continue during the build, at the cost of taking longer than a blocking build; it is the preferred approach for adding indexes to live, high-traffic tables.

- **Confirmation prompt**: An interactive pause built into a script or tool that requires the operator to explicitly type a word — often "yes", a resource name, or an environment name — before a destructive operation proceeds. Confirmation prompts are a guard against misfire; they force the operator to process what they are about to do.

- **Contract (expand/contract)**: The second phase of the expand/contract migration pattern. In the contract phase, after all consumers have been migrated to the new structure, the old columns, tables, or endpoints are removed. Contraction is the cleanup step; it must not happen until the expand phase is fully deployed and verified.

- **Destroy (infrastructure)**: A Terraform and general infrastructure term for permanently deleting a resource — a database, a server, a network — in a way that cannot be undone by re-applying configuration. Destroys are one-way doors; they require the same deliberate ceremony as dropping a production database.

- **Dimension (rollout dimension)**: The axis along which a staged rollout is sliced — user ID, region, cohort, account tier, traffic percentage. Choosing the right rollout dimension matters because it determines which users are exposed first and how meaningful the canary signal is; a poorly chosen dimension can make a bad canary invisible.

- **Dry-run**: A mode in which a command computes and reports what it *would* do without actually doing it. Dry-runs are the essential preview step before any destructive or wide-scope operation; `--dry-run`, `plan`, `--check`, and similar flags all implement this pattern. Reading the dry-run output — rather than just running it to feel responsible — is what makes it valuable.

- **Expand (expand/contract)**: The first phase of the expand/contract migration pattern. In the expand phase, you add the new structure (new column, new table, new endpoint) alongside the old one, and update writers to populate both. The system runs in a compatible state where old and new consumers can both function; no old code is broken yet.

- **Expand/contract (parallel change)**: A two-phase migration pattern for making backward-incompatible changes safely in a live system. Phase one (expand) adds the new structure without removing the old; phase two (contract) removes the old structure after all consumers have migrated. The pattern avoids the need for a coordinated big-bang cutover.

- **Feature flag**: A conditional in code that controls whether a feature or code path is active for a given user, session, or environment, without requiring a new deployment. Feature flags decouple deployment (putting code in production) from release (making it visible), and enable both canary rollouts and instant kill switches.

- **Force-push**: A `git push --force` or equivalent that overwrites remote history with local history, discarding any commits on the remote that are not in the local branch. Force-pushes destroy history for anyone else working on that branch; they are one-way doors on shared branches and require explicit team awareness.

- **--force-with-lease**: A safer alternative to `--force` for git pushes. It only overwrites the remote if the remote ref still matches the value the pusher last fetched — meaning it will refuse to push if someone else has pushed in the meantime, preventing silent history overwriting.

- **Guard (guarded script)**: A check at the start of a script that confirms required preconditions before executing — verifying the correct environment, a required argument, a minimum database version, or an explicit user confirmation. Guards prevent a script from misfiring in the wrong context; they make the safe path the default path.

- **Hard delete**: A database delete that physically removes a row from the table, making recovery impossible without a backup. Contrast with soft delete. Hard deletes are appropriate for truly transient or low-value data; for user-generated or business-critical data, they are one-way doors.

- **History rewrite**: Any git operation — rebase, amend, reset, filter-branch — that changes the SHA of existing commits. History rewrites on branches shared with others require force-pushing and can cause data loss; they demand explicit coordination and are generally prohibited on main/master branches in team settings.

- **Idempotency**: The property of an operation that produces the same result whether run once or many times. An idempotent script can be safely re-run after a partial failure without causing double-writes, duplicate records, or inconsistent state. Idempotency is the primary safety property of migration and deployment scripts.

- **Irreversible action**: An operation whose effects cannot be undone after the fact — not by rollback, not by restore, not by any automated means. Dropping a table without a backup, overwriting a file with no version history, and sending an email to a million users are all irreversible. Recognizing irreversibility before acting is the foundational instinct this guide teaches.

- **Kill switch**: A mechanism — typically a feature flag, a configuration value, or an emergency endpoint — that can immediately disable a feature or code path in production without a deployment. Kill switches are the emergency stop lever; they are the difference between a bad rollout that takes hours to stop and one that takes seconds.

- **Lock (table/row lock)**: A database mechanism that prevents concurrent access to a row or table during a write operation. Short locks are normal and harmless; long locks — held during a slow migration or a large ALTER TABLE — can block all reads or writes to the table, causing cascading queue buildup and effectively taking the table offline.

- **Long-running operation**: Any operation — a migration, a bulk delete, a large data export, a blocking schema change — that takes long enough to hold locks, consume resources, or risk interruption. Long-running operations need batching, progress reporting, resumability, and abort criteria; they should never be run as a single atomic statement against live data.

- **Mitigation vs root cause (deferred-fix discipline)**: The practice of distinguishing between stopping the bleeding (mitigation — rolling back, disabling a feature, reverting a config) and fixing the underlying cause (root cause fix). Mitigation should be fast; root cause analysis happens after the system is stable. Conflating the two under pressure causes people to attempt repairs while the system is still on fire.

- **Non-blocking mode**: A way of executing a database operation — particularly index creation or schema changes — that allows normal read/write traffic to continue concurrently. Non-blocking operations are slower than their blocking equivalents but keep the system available; they are the standard approach for schema changes on live tables.

- **One-way door**: A decision or action that cannot be reversed once taken. Jeff Bezos popularized the framing: one-way doors deserve deliberate process and ceremony before you walk through them; two-way doors do not. Dropping a database, terminating long-lived infrastructure, and sending irreversible communications are one-way doors.

- **Parallel change**: See expand/contract. The name emphasizes that both old and new structures coexist during the migration, allowing the system to run in a compatible state without a hard cutover.

- **Percentage / phased rollout**: A staged deployment strategy that routes a specific percentage of traffic or users to a new version, gradually increasing the percentage as confidence grows. Percentages give a quantitative handle on blast radius — "1% of users" is a concrete scope — and make it easy to pause, roll back, or accelerate the rollout based on metrics.

- **Plan step (terraform plan)**: The dry-run phase of a Terraform workflow that shows exactly which resources will be created, modified, or destroyed without making any changes. Reading the plan output carefully — especially the destroy lines — is the essential check-before-act for infrastructure changes.

- **Pre-mortem**: A structured exercise conducted before a change in which participants imagine the change has already failed and work backward to identify plausible failure modes. Unlike a post-mortem (which happens after failure), a pre-mortem surfaces risks while there is still time to add mitigations, abort criteria, or extra safeguards.

- **Preview mode**: A general term for any mechanism — dry-run, plan, simulation, sandbox execution — that shows the effect of an operation before it is applied. Preview modes are the primary tool for validating scope and intent before committing a write.

- **Production**: The live environment that serves real users and holds real data. Operations in production have real consequences — real data can be lost, real users can be affected, real revenue can be impacted. The word "production" on a command line is a signal to raise your caution level regardless of how routine the operation feels.

- **Progress reporting**: Feedback emitted during a long-running operation indicating how far it has progressed — rows processed, percentage complete, estimated time remaining. Progress reporting is both a usability feature and a safety feature; it lets operators detect when an operation is running unexpectedly slowly or generating unexpected errors, before it completes.

- **Quadrant (blast-radius × reversibility)**: The two-by-two mental model that plots any operation on two axes: how wide the blast radius is (narrow to wide) and how reversible the action is (reversible to irreversible). The dangerous quadrant is wide-and-irreversible — large scope, hard to undo — and is where almost all major incidents live.

- **Read operation**: Any operation that retrieves data without changing it — a SELECT, a GET, a read-only API call. Reads are generally safe to run freely; they cannot cause data loss or state corruption. Distinguishing reads from writes is the first instinct this guide cultivates.

- **Replace (resource replacement)**: A Terraform behavior (shown as `-/+` in plan output) in which a resource must be destroyed and recreated rather than modified in place. Replacements are one-way doors disguised as modifications; they appear in plan output and must be reviewed carefully, especially for stateful resources like databases.

- **Required target argument**: A script design pattern in which the script refuses to run unless the operator explicitly provides the target environment or resource name as a command-line argument. Requiring the target prevents accidentally running a production script against production when you meant to run it against staging; it forces conscious intent.

- **Resumability**: The property of an operation that can be interrupted partway through and restarted from where it left off, rather than from the beginning. Resumable operations — typically implemented by tracking a cursor or last-processed ID — are essential for long-running batches that may be interrupted by timeouts, network failures, or operator abort.

- **Reversibility**: The ease and completeness with which an operation's effects can be undone. Reversibility exists on a spectrum: fully reversible (transaction rollback), easily reversible (redeploy old version), partially reversible (restore from backup, losing recent writes), and effectively irreversible (no backup, no undo). Assessing reversibility before acting is the second axis of the blast-radius quadrant.

- **Ring deployment**: A staged rollout strategy that expands through a series of predefined "rings" — typically internal employees, beta users, a small regional slice, then progressively larger percentages of the full user base. Each ring is a gate; the rollout only advances if health metrics at the current ring are acceptable.

- **Rollback**: The act of reverting a change — a deployment, a migration, a configuration update — to a prior known-good state. Rollback has two distinct dimensions: rolling back code (redeploying the previous version) and rolling back data (restoring a prior state of the database). These are often independent and both must be considered.

- **Rollback-first thinking**: The discipline of verifying that a tested, working rollback path exists before starting a risky change, rather than assuming you can roll back if needed. Rollback-first thinking means you run the rollback procedure in staging, not just the forward change; you do not start the risk until the exit door is confirmed open.

- **Rollback of behavior vs data**: The distinction between reverting code behavior (deploying the previous binary — fast and usually complete) and reverting data state (restoring a database to a prior snapshot — lossy and slower). Code rollback without data rollback can leave the system in an inconsistent state; understanding which is needed is essential to a complete incident response.

- **RPO (recovery point objective)**: The maximum acceptable amount of data loss measured in time — "we can tolerate losing at most 15 minutes of transactions." RPO drives backup frequency and replication lag requirements. A business with RPO of zero needs synchronous replication; a business with RPO of 24 hours can survive on daily backups.

- **RTO (recovery time objective)**: The maximum acceptable time to restore service after a failure — "we must be back online within 30 minutes." RTO drives the design of restore procedures, runbooks, and the need for hot standby vs. cold restore. RTO and RPO together define what your backup and recovery system must be able to deliver.

- **Scoped SELECT**: A SELECT query with a WHERE clause that precisely targets the rows you intend to affect before running the corresponding write operation against them. Running a scoped SELECT first is the canonical check-before-act pattern for database writes; the row count it returns should match your expectation exactly.

- **Snapshot**: A point-in-time copy of a filesystem, database, or disk volume that can be used to restore state. Snapshots differ from backups in that they are typically taken at the storage or infrastructure layer, are fast to create and restore, and are often stored in the same system as the data they protect (making them vulnerable to the same failures unless copied elsewhere).

- **Soft delete**: Marking a row as deleted — typically by setting a `deleted_at` timestamp or an `is_deleted` flag — rather than physically removing it. Soft deletes preserve the data and enable recovery without a full restore; they are reversible by clearing the flag. The tradeoff is that queries must filter out soft-deleted rows and the table grows over time.

- **Staged rollout**: Any deployment strategy that exposes a change to a small fraction of users or systems first, monitors for problems, and expands incrementally rather than flipping all traffic at once. Staged rollouts shrink the blast radius of a bad change to the fraction currently exposed; they are the operationalization of the two-axis quadrant model.

- **Test-restore**: The act of actually running a restore from a backup to verify that the backup is valid, complete, and produces a working system. A backup that has never been test-restored is unverified; test-restores should be done on a regular schedule and before any particularly risky operation.

- **Theater (safety theater)**: The performance of a safety step without actually engaging with its output — running `--dry-run` and ignoring the results, running a linter whose warnings are always dismissed, or doing a "review" that always approves. Safety theater creates false confidence while providing none of the protection the step was designed to give.

- **Transaction (BEGIN/ROLLBACK)**: A database mechanism that groups multiple SQL statements into a single atomic unit — either all statements commit or all are rolled back. Wrapping a destructive operation in a transaction (BEGIN; DELETE ...; SELECT COUNT(*); ROLLBACK;) lets you preview its effect and bail out cleanly before committing; it is a powerful dry-run technique for SQL.

- **Two-person rule**: A process control requiring that two people independently review and authorize a particularly dangerous operation before it is executed. One person performs the action; a second person verifies the plan, watches the execution, or independently approves the change. The two-person rule catches errors that the actor's own cognitive blindspot misses.

- **Two-way door**: A decision or action that can be reversed if it turns out to be wrong. Two-way doors should be decided and executed quickly, with minimal ceremony; over-processing them is waste. The risk is misclassifying a one-way door as two-way, which removes the ceremony from something that actually deserved it.

- **Unscoped statement (missing WHERE)**: A SQL write — UPDATE, DELETE, INSERT INTO ... SELECT — with no WHERE clause, causing it to affect every row in the table. Unscoped statements are among the most common causes of mass data loss; good tools, linters, and habits all aim to catch the missing WHERE before it executes.

- **Verified backup**: A backup that has been confirmed to be restorable and to produce a consistent, correct system state, either through a test-restore or through automated validation. An unverified backup may be corrupt, incomplete, or from an unexpected point in time; only verified backups provide real safety.

- **Wide-and-irreversible corner**: The dangerous upper-right quadrant of the blast-radius × reversibility matrix — operations that affect many things and cannot be undone. This is where the most severe incidents live: dropping the production database, unscoped DELETEs without backups, mass-emailing all users incorrectly. Finite caution belongs here.

- **WHERE clause**: The SQL filter condition that limits which rows a statement affects. The WHERE clause is the primary scoping mechanism for database writes; its absence turns any UPDATE or DELETE into a table-wide operation. Reviewing the WHERE clause carefully — and running the equivalent SELECT first — is the foundational check-before-act for SQL.

- **Write operation**: Any operation that changes state — a SQL INSERT, UPDATE, or DELETE; a file write; an API POST, PUT, PATCH, or DELETE; a Terraform apply; a git push. Writes change the world; reads do not. The moment you recognize an operation as a write, a different level of deliberateness applies.
