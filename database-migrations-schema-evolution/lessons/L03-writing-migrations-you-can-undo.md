# L03 — Writing Migrations You Can Actually Undo

## Intuition

Every migration tool ships with an `up` and a `down`. Almost nobody tests the `down`. It sits there, unexercised, a comment more than a contract — until the night a deploy goes sideways and someone runs `migrate down` for the first time in production and discovers it either errors out on line one or, worse, "succeeds" while quietly deleting the data everyone needed back.

The mental model that fixes this: a migration is not a single artifact, it's a *pair*. The forward half changes the schema; the reverse half is supposed to put you back exactly where you started. Writing the reverse half is not busywork you do to satisfy a linter — it's where you're forced to answer the only question that matters under pressure: **if this goes wrong, is there a way back, and have I actually walked it?**

Most migrations are trivially reversible — add a column, you can drop it; create a table, you can drop it; add an index, you can drop it. The dangerous ones are the ones that *look* reversible but aren't: drop a column (the data's gone — "undo" just recreates an empty column with the same name), rename a column (the down works, but any deploy that ran in between wrote to the new name and that data is now orphaned on rollback), change a type in a lossy direction (`varchar(500)` → `varchar(50)` truncates; going back doesn't un-truncate), or backfill-and-delete in the same migration (the delete is a point of no return baked into what looked like a routine step). Your job in this lesson is to learn the difference between "there's an inverse SQL statement" and "there's an actual way back," and to build the habit of writing and testing the down migration every time, not just when it's convenient.

## What's actually happening

**Reversibility is a spectrum, not a boolean.** Three buckets:

1. **Fully reversible, no information loss.** `ADD COLUMN` / `DROP COLUMN` on a nullable column with no data written yet. `CREATE INDEX` / `DROP INDEX`. `CREATE TABLE` / `DROP TABLE` before anything writes to it. Running up then down returns the database to a byte-for-byte-equivalent schema and dataset.

2. **Structurally reversible, but with a caveat.** Renaming a column: the down migration can rename it back, but only if nothing wrote to the *new* name in the window between up and down — which in a live system with in-flight deploys is never guaranteed (see L04 on deploy/migrate decoupling). Widening a type (`int` → `bigint`): reversible in principle, but if any value now exceeds `int` range, the down migration will fail or truncate. The SQL exists; whether it's *safe to run* depends on what happened to the data while the new schema was live.

3. **Not reversible — full stop.** `DROP COLUMN`, `DROP TABLE`, `TRUNCATE`, any `DELETE`/`UPDATE` that overwrites values without keeping the old ones somewhere. There is no SQL statement that reconstructs data you didn't preserve. A "down migration" for a dropped column that just re-adds the column with the same name and type is not an undo — it's an empty column wearing the old column's name. This is the trap: it *looks* like a valid down.sql, it runs without error, and it gives everyone false confidence that rollback works.

**The point of no return.** Every migration sequence has a moment after which "roll back" stops being a real option and the only path is "roll forward and fix it." That moment isn't always the migration that drops data — it can be earlier. Once application code has been deployed that *depends* on the new schema (reads a new column, expects a NOT NULL constraint, calls a new stored procedure), rolling the schema back breaks the running app, even if the down.sql itself would execute cleanly. Reversibility of the schema and reversibility of the *system* are different things. This is why rollback strategy has to account for what's deployed, not just what's migrated — a theme this lesson sets up and L04 (deploy/migrate decoupling) and L09 (cutover) build on directly.

**A worked comparison across the three buckets, same table, three different operations:**

| Operation | Bucket | Why | What the down migration can honestly promise |
|---|---|---|---|
| `ALTER TABLE orders ADD COLUMN gift_note text NULL` | Fully reversible | No existing data touched; column starts empty | `ALTER TABLE orders DROP COLUMN gift_note` — exact pre-state restored |
| `ALTER TABLE orders RENAME COLUMN ship_addr TO shipping_address` | Structurally reversible, with caveat | The rename itself is symmetric, but any code deployed against the new name during the window will have written/read under it | `RENAME COLUMN shipping_address TO ship_addr` restores the *name*, but only correct if nothing wrote under the new name in between — verify via query logs, don't assume |
| `ALTER TABLE orders DROP COLUMN internal_notes` | Not reversible | Data is gone the instant the statement commits | None, unless you archived the data first — and even then it's a *restore*, not an *undo* |

The pattern to notice: reversibility isn't a property of the SQL keyword (`ADD` vs `DROP` vs `RENAME`), it's a property of *whether information is destroyed* and *whether anything downstream depends on the new state before you'd roll back*. Two migrations that look structurally similar (`RENAME COLUMN` twice, in different tables) can have very different real-world reversibility depending on how quickly and how widely the new name gets consumed.

**Two different "undo" strategies exist, and conflating them causes outages:**

- **Roll back**: run the down migration, returning the schema to its prior state. Fast, but only safe for genuinely reversible operations, and only before dependent code or data makes it unsafe.
- **Roll forward**: write a *new* forward migration that fixes the problem, and deploy that. Slower to author under pressure, but it's the only option once you've crossed the point of no return, and it's often the safer option even before that point, because it doesn't require reasoning about "what got written to the new schema in the meantime."

A mature migration practice defaults to roll-forward as the primary incident response and treats roll-back as a narrow tool for the specific, verified-reversible operations early in a deploy window — not a universal safety net.

**How this shows up differently by tooling.** The concept is universal; the mechanics differ:

- **Rails (ActiveRecord)**: reversible operations (`add_column`, `create_table`, `add_index`) can use a single `change` method and Rails infers the down automatically. Irreversible operations (`remove_column`, raw SQL via `execute`) require an explicit `up`/`down` pair — and Rails will raise `ActiveRecord::IrreversibleMigration` if you use `change` for something it can't invert. That exception is a gift: it's the framework telling you "you're in bucket 3, stop and think," not an obstacle to route around with a bare rescue.
- **Django**: migrations are auto-generated from model diffs, and reverse operations are inferred the same way — `RemoveField` has no real inverse, so Django's `reverse_code` for a `RunPython` data migration has to be written by hand, and if you omit it, `migrate` back will simply refuse to run that step. Same signal, same lesson: an omitted reverse isn't neutral, it's a hard stop.
- **Flyway / Liquibase**: no automatic inference at all — you write versioned or undo SQL yourself, which is more work but forces the explicit reasoning this lesson is about; there's no framework magic to accidentally trust.
- **Alembic (SQLAlchemy)**: `upgrade()`/`downgrade()` are both hand-written Python; nothing stops you from writing a `downgrade()` that "succeeds" while being semantically wrong, which is exactly why the round-trip test in the workflow below matters more than the tool's happy path.

The takeaway: whatever tool you use, treat "the framework generated a down for me" as a starting draft to audit against the checklist below, not a finished answer — inference tools are good at inverting *shape*, not at knowing whether *data* survives the round trip.

**Turning "not reversible" into "recoverable": three ways to preserve data before you destroy it.** None of these make an operation truly reversible — they make it *recoverable*, which is the honest ceiling for anything in bucket 3 — but they're the difference between a bad afternoon and a genuine incident:

1. **Archive table (used in the artifact below).** `CREATE TABLE x_archive AS SELECT ...` before the destructive step. Cheapest to implement, easiest to reason about, but it's a manual, one-off snapshot — it captures a moment, not an ongoing history.
2. **Soft delete first, hard delete later.** Instead of `DROP COLUMN` or `DELETE`, flip a `deleted_at` timestamp or move rows to a `_deleted` shadow table, and only run the physical destructive operation after a retention window has passed with no one needing the data back. This turns one irreversible migration into two migrations with a safety gap between them — the same expand-contract shape as the code-level version in L05.
3. **Rely on existing durability instead of a bespoke snapshot.** If your database already has point-in-time recovery, WAL-based backups, or CDC (change data capture) streaming every write to a log, you may already have a recovery path for anything you're about to drop — but *verify the retention window covers your migration's risk window* before you count on it. "We have backups" is not the same claim as "we have a backup that still covers the row we need, three weeks from now."

Pick the technique that matches the blast radius: a rarely-used internal column might only need option 3 (existing backups); a customer-facing field everyone will ask about needs option 1 or 2, explicit and fast to query.

**Named failure modes you'll recognize once you've seen them:**

- *"The Phantom Restore."* A `DROP COLUMN` ships with a down.sql that re-adds the column. Six weeks later an incident forces a rollback. The down runs, everyone breathes out — until support tickets start arriving asking where a field's data went. The column came back; the data didn't. Nobody had run the round trip, so nobody knew until customers found out first.
- *"The Orphaned Write."* A column gets renamed `old_name` → `new_name`. The down migration renames it back. In between, a deploy running the new code wrote several thousand rows under `new_name`. The rollback "succeeds" and silently strands that data under a name the old code never reads.
- *"The Late Discovery."* A team confirms `legacy_status` (from the artifact scenario below) has no readers, drops it, and two weeks later finds a quarterly reporting job — run monthly, so it hadn't fired yet — that still selects it. Because the column was archived before dropping, this is a one-line restore instead of a data-recovery project. Without the archive step, it would have been the latter.
- *"The False Sense of Transactional Safety."* A multi-statement down migration is wrapped in `BEGIN/COMMIT` and assumed to be all-or-nothing. On an engine where DDL implicitly commits mid-transaction, the second statement fails after the first has already taken effect, leaving the schema in a state that matches neither the up nor the down version — and no automatic rollback undoes it.

Each of these is preventable with the same two habits: preserve data before you destroy it, and actually run the down migration before you trust it.

## The workflow

Use this sequence every time you write a migration, not just for the risky ones — the discipline is what catches the ones that only look safe.

1. **Classify the operation before writing SQL.** Is it additive (new column/table/index), destructive (drop/truncate), or transformative (rename/retype/reshape)? This determines everything downstream — additive operations get a fast path, destructive and transformative ones get the full checklist below.
2. **Write the up migration.** Keep it to one logical change. A migration that adds a column *and* backfills it *and* adds a constraint on it is three migrations wearing a trench coat, and it makes the down migration three times harder to reason about.
3. **Write the down migration in the same commit, same PR.** Not "I'll add it later." If you can't write a down, that's information — it tells you this operation needs the expand-contract pattern (L05) instead of a single migration, not that the down is optional.
4. **Ask the reversibility question explicitly** (see checklist below) and record the answer in the migration's description/comment. Future-you and the on-call engineer at 2am need this written down, not re-derived from first principles while a dashboard is red.
5. **Test the round trip in CI or locally against a production-shaped copy**: run up, verify schema and sample data, run down, verify you're back to the pre-migration state — same schema, same data, not just "no error thrown." An empty down.sql that drops a table without checking it's empty will "pass" a naive test and destroy data in the real run. If your migration tool supports it, wire this round trip into CI as a required check (see L08) rather than trusting individual authors to remember.
6. **For anything destructive, decouple the destructive step from the deploy that makes it safe.** Don't drop a column in the same release that stops writing to it — that's a same-day double-jump with no rollback window. Stop writing first (a code deploy), verify nothing broke for a real observation period (hours to days, not minutes), *then* drop the column in a later migration once you're confident nothing depends on it. This is the expand-contract discipline previewed here and covered fully in L05.
7. **If a step is genuinely irreversible, say so loudly** — in the migration filename (`0047_DESTRUCTIVE_drop_legacy_status.sql`), a required comment field, or your team's migration review checklist — rather than shipping a down.sql that pretends otherwise. Silence here is what turns a known limitation into a 2am surprise.
8. **Decide your incident-response default before you need it, not during the incident.** Write down, as team policy, "for irreversible migrations we roll forward; for the narrow set of verified-reversible early-window migrations we may roll back." Deciding this in the moment, under pressure, is how teams run a down.sql they never tested.

## Produce the artifact

**Contrast case first, to calibrate.** Here's what a genuinely trivial, fully reversible pair looks like — no archive table, no caveats, because nothing destructive happens in either direction:

```sql
-- up.sql — Migration 0043: add priority flag to orders
-- Reversibility: FULLY REVERSIBLE. Column is nullable, no backfill, no
-- constraint. Safe to roll back at any point before code depends on it.
ALTER TABLE orders ADD COLUMN is_priority boolean NULL;
```

```sql
-- down.sql — Migration 0043 DOWN
ALTER TABLE orders DROP COLUMN is_priority;
```

That's the whole pair. No comments explaining data loss, because there isn't any — this is the bar every "simple" migration should be measured against. The moment you find yourself writing a paragraph of caveats in the down.sql, you've left this bucket and need the full checklist.

**Now the real scenario:** you're removing a deprecated `legacy_status` text column from an `orders` table and replacing it with a new `status_v2` enum-backed column that's been dual-written for two weeks. This migration only runs *after* you've confirmed nothing reads `legacy_status` anymore — so the drop itself is the last, safe step of an expand-contract sequence, not a shortcut.

**`up.sql`**

```sql
-- Migration 0047: drop deprecated legacy_status column
-- Preconditions verified before running:
--   - status_v2 has been backfilled for 100% of rows (see migration 0043)
--   - no application code reads or writes legacy_status
--     (last reader removed in deploy #812, confirmed via query log audit)
-- Reversibility: NOT REVERSIBLE. See down.sql for what "down" actually gives you.

BEGIN;

-- Safety net: archive the column's data before destroying it, in case
-- we discover a dependency we missed. Cheap insurance, one-time cost.
CREATE TABLE orders_legacy_status_archive AS
SELECT id AS order_id, legacy_status, now() AS archived_at
FROM orders;

ALTER TABLE orders DROP COLUMN legacy_status;

COMMIT;
```

**`down.sql`**

```sql
-- Migration 0047 DOWN
-- IMPORTANT: this is NOT a true undo. It restores the column shape and
-- the data as of the moment of the up migration (from the archive table),
-- but it does NOT restore:
--   - any writes to legacy_status that happened between up and now
--     (there shouldn't be any, since nothing writes to it anymore, but
--      if this assumption was wrong, this down migration will silently
--      lose those writes)
--   - the column's original position in the table, constraints, or
--     any index that existed on it (none did here — check your own case)
-- If this migration has been live for more than a few hours, prefer
-- roll-forward (re-add the column as a new migration) over running this.

BEGIN;

ALTER TABLE orders ADD COLUMN legacy_status text;

UPDATE orders o
SET legacy_status = a.legacy_status
FROM orders_legacy_status_archive a
WHERE a.order_id = o.id;

-- Archive table intentionally NOT dropped here — keep it until you're
-- certain the down path won't be needed again.

COMMIT;
```

**The one-page "is this reversible?" decision checklist:**

| # | Question | If yes | If no |
|---|---|---|---|
| 1 | Does the up migration delete, overwrite, or truncate any existing data? | Go to Q2 | Likely fully reversible — write the symmetric down and test the round trip |
| 2 | Is the deleted/overwritten data preserved somewhere (archive table, snapshot, event log) before the destructive step? | Down migration can restore from the archive — but label it "restore from archive," not "undo" | **Not reversible.** Do not ship a down.sql that pretends otherwise. Require an explicit sign-off to proceed, and default to expand-contract so the destructive step happens only after a no-rollback confirmation window |
| 3 | Does the operation rename or repurpose an existing name (column/table/index) that other code might reference during the deploy window? | Treat as reversible only if you can guarantee no writes hit the new name before rollback (usually via deploy/migrate decoupling, L04) | If you can't guarantee that, treat as irreversible for planning purposes |
| 4 | Does the operation narrow a type or constraint (shorter string, tighter NOT NULL, smaller numeric range) in a way that could reject or truncate data already written under the new schema? | Down is reversible only for rows written before the narrowing; audit for violations before trusting rollback | Treat rollback as unsafe until audited |
| 5 | Has application code already been deployed that depends on the new schema (reads a new column, assumes a new constraint)? | **You are past the point of no return for schema rollback**, regardless of what down.sql says — rolling back breaks the running app | Rollback is still viable if the SQL itself is reversible |
| 6 | Have you actually *run* up then down against a production-shaped dataset and diffed the result? | Proceed with confidence | Do this before merging — an untested down.sql is a guess, not a plan |

If any answer lands in the "not reversible" or "past the point of no return" column, your plan is roll-forward, not rollback — write that down in the PR so the on-call engineer doesn't waste an incident discovering it.

**Wiring the round trip into CI, so it's not optional.** The checklist above only works if someone actually runs it. A minimal CI job — pseudocode, adapt to your migration tool:

```
migrate up --target 0047
seed_data --preserve-existing        # add rows exercising the changed column
snapshot schema+sample_data as "after_up"
migrate down --target 0046
snapshot schema+sample_data as "after_down"
diff "after_down" against "before_up"   # captured before step 1
assert diff.only_expected_changes(["orders_legacy_status_archive"])  # e.g. archive table is an allowed leftover
```

The key property: the assertion compares against a snapshot taken *before* the up migration ran, not against "no error was thrown." A down migration that runs cleanly but leaves the schema subtly different (missing an index, wrong default, wrong nullability) passes a naive smoke test and fails this one — which is the point. See L08 for wiring this pattern into a full migration-testing pipeline, including production-shaped data volumes and constraint checks beyond schema shape.

## Pitfalls

- **The cosmetic down migration.** `down.sql` for a `DROP COLUMN` that just re-adds the column with the same name and type, no data restoration. It runs clean, gives a false sense of safety, and loses data silently. Always ask "does this down actually restore the *data*, or just the *shape*?"
- **Never testing the round trip.** A down migration that's never been executed is a hypothesis. Run it — in CI, against a seeded database — every time, not just for migrations you suspect are risky. The ones you don't suspect are the ones that bite.
- **Combining a backfill and a delete in one migration.** `UPDATE ... SET new_col = old_col; ALTER TABLE ... DROP COLUMN old_col;` in the same file means there's no checkpoint between "start trusting the new column" and "destroy the ability to check." Separate these into distinct migrations with a verification gap between them (see L06 on backfills as a separate phase).
- **Rolling back after code has moved on.** The schema-level down.sql might be perfectly reversible, but if a newer deploy already assumes the new schema, running the down migration breaks the *running application*, not just the database. Rollback decisions need to account for what's deployed, not just what's migrated — this is the seam between this lesson and L04.
- **Treating "the migration tool has a down() method" as proof of reversibility.** Frameworks (Rails, Django, Alembic, Flyway with undo scripts) make it syntactically easy to define a down — that says nothing about whether it's *semantically* correct. The tool enforces structure, not correctness.
- **Irreversible operations disguised as reversible.** Type narrowing, precision changes (`float` → `decimal`), collation changes, and constraint tightening can all silently drop or reject data depending on what's already in the table. These need a data audit before you trust any down script for them, every single time — the audit result differs per environment.
- **No point-of-no-return marker.** If your migration history doesn't flag which migrations are genuinely irreversible, whoever's on call during an incident has to re-derive that under pressure. Mark it in the filename or a required comment field, and enforce it in review (this feeds directly into L10's org-level governance).
- **Rollback as the default incident response.** Reaching for `migrate down` as the first move in every incident, without checking whether the specific migration in question is safe to reverse, turns a schema problem into a data-loss incident. Roll-forward should be the default; roll-back is a narrow, pre-verified exception.
- **Assuming the down migration is atomic just because it's wrapped in `BEGIN/COMMIT`.** Some engines (Postgres) run most DDL transactionally; others (MySQL for many DDL statements, historically) implicitly commit before and after DDL, so a "transaction" around a multi-statement down migration doesn't actually give you all-or-nothing behavior. Know your engine's DDL transaction semantics before you rely on rollback-within-a-migration as a safety net (see L02 for lock behavior, which is closely related).
- **Forgetting that "reversible" is a point-in-time property.** A migration that was safely reversible the day it shipped can become irreversible six months later once three other features depend on the new shape. Down scripts age. If your rollback plan for an incident references a migration from months ago, re-verify reversibility against *today's* dependencies, not the ones that existed when it was written.
- **Writing the down migration by mentally inverting the up migration instead of testing it.** `ADD COLUMN` → `DROP COLUMN` looks obviously correct by inspection, and usually is — but "obviously correct by inspection" is exactly the failure mode this lesson is about. The round-trip test exists precisely because inspection misses the cases where a default value, a trigger, or an existing constraint makes the "obvious" inverse behave differently than expected.

## Terms used

- **Forward migration (up)**: the script that applies a schema or data change, moving the database from version N to N+1.
- **Reverse migration (down)**: the script intended to undo a forward migration, returning the database from N+1 to N.
- **Reversible operation**: a change where the down migration restores both the schema *and* the data to their pre-migration state, verifiable by a round-trip test.
- **Irreversible / destructive operation**: a change that discards information (dropped columns/tables, truncates, lossy type narrowing) such that no SQL statement can reconstruct the original state without a separate backup.
- **Point of no return**: the moment — which may be a migration, a deploy, or the passage of time with live writes — after which rolling back is no longer safe or possible, even if a down.sql technically exists.
- **Roll back**: reverting to a prior state by running the down migration.
- **Roll forward**: fixing a problem by writing and deploying a *new* forward migration, rather than reverting.
- **Archive/snapshot table**: a table used to preserve data that a destructive migration is about to remove, enabling a genuine (not cosmetic) restore if needed.
- **Round-trip test**: running up then down against a representative dataset and confirming the result matches the pre-migration state, used to validate that a down migration actually works.
- **Cosmetic down migration**: a down script that restores schema shape but not data — syntactically an "undo," semantically a data loss disguised as a fix.
- **Restore (vs. undo)**: recovering previously preserved data from an archive/snapshot after a destructive operation; distinct from a true undo because it depends on the archive step having been taken in advance.
- **N-1/N+1 compatibility window**: the period during a rolling deploy where old and new application code run against the same schema simultaneously; covered fully in L04, but it's the reason "the app already depends on the new schema" (checklist Q5) can happen before you expect it.
- **Expand-contract pattern**: spreading a schema change across an additive ("expand") phase and a later destructive ("contract") phase, separated by a verification window, so the irreversible step is never bundled with the change that makes it safe; covered fully in L05.

## Going deeper

- Read your migration tool's actual `down`/`downgrade` implementation for a migration you consider "obviously safe" and try to break it: seed data, run up, mutate a row in a way your team plausibly would in production, then run down. See what survives.
- Look at [[../release-management/_index.md]] and [[../incident-response/_index.md]] for how rollback decisions fit into a broader incident response process — the migration-level checklist here is one input to a bigger "should we roll back or roll forward" call.
- [[../postgresql/_index.md]] and [[../sql-server/_index.md]] each have engine-specific gotchas for what's truly atomic/reversible within a transaction (DDL transactionality differs — Postgres wraps most DDL in transactions safely, others don't) — worth knowing before you trust a `BEGIN/COMMIT` wrapper around a migration.
- Next: [[./L04-decoupling-deploy-from-migrate.md]] — the point-of-no-return problem in this lesson (Q5 in the checklist) is really a symptom of deploy and migrate being coupled; L04 covers the N-1/N+1 compatibility window that makes rollback safe *or* unsafe in the first place.
- Also relevant: [[./L05-the-expand-contract-pattern.md]], which is the structural answer to "how do I make an irreversible-looking change reversible" — spread the irreversible step across deploys instead of trying to make one migration do it all.

**Self-check exercises:**

1. Pull up the last five migrations your team merged. For each, apply the decision checklist above. How many have a down migration that's actually been executed, versus one that was written and never run?
2. Take the artifact's `up.sql`/`down.sql` pair, seed a scratch database, run up, then simulate the "missed dependency" scenario by writing a row through the old column path after the up but before the down. Run the down and see exactly what gets lost — this is the fastest way to internalize why "restore" and "undo" aren't the same word.
3. Find a migration in your history classified as "reversible" by your framework's tooling (Rails `change`, Django auto-reverse) and manually verify, using this lesson's checklist, whether it's actually safe to roll back today — not the day it shipped.

### Sibling lessons in this guide

- L01 [[./L01-what-a-migration-actually-is.md]]
- L02 [[./L02-reading-the-lock-behind-the-alter.md]]
- L03 [[./L03-writing-migrations-you-can-undo.md]] (this lesson)
- L04 [[./L04-decoupling-deploy-from-migrate.md]]
- L05 [[./L05-the-expand-contract-pattern.md]]
- L06 [[./L06-backfills-moving-data-safely.md]]
- L07 [[./L07-choosing-online-schema-change-mechanism.md]]
- L08 [[./L08-testing-migrations-like-production-code.md]]
- L09 [[./L09-the-cutover-dual-writes-shadow-reads.md]]
- L10 [[./L10-governing-migrations-across-an-org.md]]
