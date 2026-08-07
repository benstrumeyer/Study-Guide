# L01 — What a Migration Actually Is

*Turn an ad hoc schema tweak into a checked-in, ordered migration file with a tracked history table.*

## Intuition

Every schema eventually needs to change. The question this lesson answers isn't "how do I add a column" — that's one line of SQL. The question is: **how does a team of engineers, deploying to a dozen environments, agree on what the schema currently looks like, and safely move it forward without two people stepping on each other?**

The naive answer is "someone SSHes in and runs `ALTER TABLE`." That works exactly once, on exactly one database, remembered by exactly one person. It falls apart the moment you have a second environment (staging), a third (a teammate's local Postgres), or a fourth (a disaster-recovery replica you restore from backup once a year). None of those databases know what that one engineer typed into `psql` last Tuesday. Six months later nobody can answer "does prod actually have the `orders.status` column, and if so, was it added before or after the `orders.customer_id` NOT NULL constraint?"

A **migration** is the fix: you stop treating schema changes as commands you *run* and start treating them as artifacts you *ship* — a file, checked into the same git repo as your application code, numbered so it has an unambiguous position in a sequence, and paired with a table inside the database itself that records which files have already been applied there. The file is the *instruction*. The table is the *memory*. Together they turn "what does this database's schema look like" from a question you answer by guessing into a question you answer by querying.

This is the same move version control made for source code twenty years ago: instead of mailing around `app_final_v2_USE_THIS_ONE.zip`, you get commits, an order, and a log. Migrations are commits for your schema. `schema_migrations` is `git log`.

Everything else in this guide — locking behavior, rollback strategy, expand/contract, backfills, online DDL tooling, testing, dual writes, org governance — is really just "now that schema changes are versioned code, what discipline do we need to ship them safely at scale." This lesson is the foundation all of that stands on: get the *versioning* right first.

Concretely, a working migration system needs to be able to answer three questions at any moment, for any environment, without anyone having to remember or guess:

- **What does this database's schema look like right now?** — answered by reading `schema_migrations`.
- **What changes are pending that haven't been applied here yet?** — answered by diffing the files in the repo against that same table.
- **Is it safe to apply them again if something interrupts the process?** — answered by the check-then-apply loop in the next section.

If your current process can't answer all three without someone opening a database GUI and eyeballing columns, you don't have a migration system yet — you have a folder of SQL files and a hope.

## What's actually happening

Three mechanisms make up "a migration," and it's worth separating them because people often conflate them.

**1. Migrations-as-versioned-code.** A migration is a plain file — usually SQL, sometimes a DSL that compiles to SQL (Rails' Ruby DSL, Django's Python operations, Prisma's schema diff) — that lives in your application's git repository, in a `migrations/` (or `db/migrate/`) directory, alongside the code that depends on the schema it describes. It goes through the same review process as any other code change: a pull request, a diff, a reviewer who reads the `ALTER TABLE` and asks "does this lock the table?" (that's L02). Once merged, the file is **immutable**. You don't edit `0007_add_orders_status.sql` after it has shipped to any environment — if you need to change your mind, you write `0011_fix_orders_status_default.sql`. This is the single most load-bearing convention in this whole lesson, and the one people break most often (see Pitfalls).

**2. The migration-history table.** Every migration tool — Flyway, golang-migrate, Rails' ActiveRecord, Django, Alembic, Knex, Prisma Migrate, node-pg-migrate — creates and maintains a table *inside the target database* that records which migrations have run against *that specific database instance*. Conventionally called `schema_migrations` (Rails, golang-migrate), `flyway_schema_history` (Flyway), `django_migrations` (Django), or `alembic_version` (Alembic, which only stores a single pointer to the current head rather than a full row-per-migration log — a real design difference worth knowing, because it trades audit history for simplicity). This table is the database's *own* record of its history, independent of what's in git. Why does that matter? Because your staging database, your prod database, your CI throwaway database, and the laptop of the engineer who's been on parental leave for six weeks are all, at any given moment, honestly at *different points* in migration history. The history table is how each one knows where it stands.

**3. Ordering and idempotent apply.** Migration files carry a strictly increasing identifier in their filename — a zero-padded integer (`0007_...`) or a timestamp (`20260701160357_...`) — so that "apply migrations" has one unambiguous meaning: *run every file whose identifier is greater than the highest one recorded in the history table, in ascending order.* The migration runner's job, every time it's invoked, is:

```
pending = all migration files in repo, sorted by version
applied = SELECT version FROM schema_migrations
to_run  = pending WHERE version NOT IN applied
for each migration in to_run (ascending order):
    execute migration SQL
    INSERT INTO schema_migrations (version, name, applied_at, checksum)
```

That loop is what people mean by "idempotent apply" — and it's worth being precise about what's idempotent and what isn't, because this is a common point of confusion:

- The **raw SQL inside the migration is usually not idempotent.** `ALTER TABLE orders ADD COLUMN status text` will error the second time you run it — Postgres doesn't shrug and say "already there." (You *can* write defensively-idempotent DDL with `ADD COLUMN IF NOT EXISTS`, but that's a style choice, not something the migration system gives you for free.)
- The **apply process is idempotent** because the runner checks the history table *before* deciding to run anything. Invoke `migrate up` five times in a row and the first run applies pending migrations; the next four see nothing pending and exit cleanly. That's what lets you safely re-run a deploy pipeline step, retry a flaky CI job, or re-trigger a Kubernetes init container without fear of double-applying `0007`.

This distinction — idempotent *orchestration* around non-idempotent *statements* — is the same pattern you'll see again in L06 (backfills) and L09 (dual writes). It's worth internalizing here.

Tools differ in *how* a migration gets written, but every mainstream one implements these same three mechanisms underneath:

| Tool | Migration format | History table | Imperative or declarative |
|---|---|---|---|
| Flyway | Raw `.sql` files, `V<n>__name.sql` | `flyway_schema_history` | Imperative — you write the `ALTER` |
| golang-migrate | Raw `.sql`, paired `.up.sql`/`.down.sql` | `schema_migrations` | Imperative |
| Rails / ActiveRecord | Ruby DSL, timestamp-prefixed | `schema_migrations` | Imperative, compiles to SQL per adapter |
| Django | Python `operations = [...]`, auto-generated from model diff | `django_migrations` | Declarative-ish — you edit models, Django *generates* the migration file, which you then commit and can hand-edit |
| Alembic (SQLAlchemy) | Python `upgrade()`/`downgrade()` functions | `alembic_version` (single head pointer, not a row-per-migration log) | Same auto-generate-then-commit pattern as Django |
| Prisma Migrate | `.prisma` schema is the source of truth; tool diffs it and emits `.sql` migration files | `_prisma_migrations` | Fully declarative — you never hand-write the diff, only the desired end state |

The imperative-vs-declarative line matters because it changes *what a reviewer is actually reading* in step 4 of the workflow below: with Flyway or golang-migrate, the PR diff *is* the SQL that will run. With Django, Alembic, or Prisma, the PR diff is a generated artifact — you're reviewing the tool's translation of a model change, which means the reviewer's job includes double-checking that the generated DDL matches what the author actually intended (auto-generated migrations are a well-known source of "the tool picked the wrong index to drop" surprises).

**Why the history table has to be per-database, not global.** Make this concrete with three environments, all built from the same git history, all at genuinely different points:

```
dev (engineer's laptop):    schema_migrations shows up to version 8 (has a WIP migration not yet merged)
staging:                    schema_migrations shows up to version 6 (7 and 8 haven't deployed there yet)
prod:                       schema_migrations shows up to version 7 (7 just shipped; 8 hasn't been reviewed)
```

None of these are wrong. Each one is an accurate record of what's actually true *for that database*. If the history were tracked globally — say, a single "current schema version" value shared across environments in a config file — this state would be unrepresentable; you'd be forced to lie about at least two of the three environments. Because each database owns its own `schema_migrations` row set, `migrate up` run against any of them independently computes the correct answer: dev has nothing pending among merged migrations, staging needs to apply 7 and 8, prod needs to apply 8. That per-database independence is what makes the mechanism scale to as many environments as you have, with zero coordination required beyond "the migration files exist in the repo everyone pulls from."

## The workflow

Concretely, here's what happens from "I need a new column" to "every environment has it," using a Postgres example and a generic `migrate`-style CLI (the same shape applies to Flyway, node-pg-migrate, Alembic, etc. — only the syntax around the SQL changes):

1. **Determine the next version number.** Look at the highest-numbered file already in `migrations/` on `main` and increment it — or let the tool generate a timestamp for you. `0006_add_orders_customer_id.sql` exists, so this one is `0007`.
2. **Write the migration file** with the actual DDL and a descriptive name: `0007_add_orders_status.sql`.
3. **Apply it locally** against a dev database and eyeball the result — does the table look right, did anything unexpectedly lock or error.
4. **Commit it and open a PR.** A reviewer reads the diff like any other code change. (What they should be looking for — lock behavior, reversibility, backward compatibility — is the subject of L02–L04; for L01 the point is simply that it *goes through review at all*, the same as a `.py` or `.ts` file.)
5. **CI applies it against a fresh, empty test database** as part of the pipeline, proving the migration runs cleanly from zero (L08 covers this in depth).
6. **On deploy, the migration runner connects to the target database, diffs `schema_migrations` against the files in the repo, and applies whatever's pending**, recording a new row per migration as it goes.
7. **If the deploy step is retried** — network blip, pipeline re-run, whatever — the runner reconnects, sees version 7 already recorded, and does nothing. No error, no double-apply, no drama.

Two ordering pitfalls show up in step 1 that are worth naming now because they recur constantly on real teams:

| Numbering scheme | How collisions happen | How you avoid them |
|---|---|---|
| Sequential integer (`0007_`, `V7__`) | Two branches both add `0007_*.sql` off the same base; second one to merge either collides or silently gets misordered | CI check that fails the build if a duplicate/out-of-order version lands on `main`; or rebase-and-renumber before merge |
| Timestamp (`20260701160357_`) | Rare exact-timestamp collisions; more common: a migration written earlier gets *merged* later than one written after it, so file order and merge order disagree | Timestamps avoid the collision problem almost entirely, at the cost of the filename not reflecting merge order — the history table's insertion order is still the real source of truth, not the filename |

Either scheme works. What doesn't work is *no* scheme — unordered filenames, or reusing a number because "that one got reverted so it's free again." The version has to be a single, monotonic, never-reused axis, because it's the only thing the history table has to key off of.

One engine-specific wrinkle worth flagging here (L02 goes deeper): Postgres and SQL Server support **transactional DDL** — the whole migration file, `ALTER TABLE` and all, can be wrapped in `BEGIN ... COMMIT`, and if anything fails partway through, the whole thing rolls back as if it never happened. MySQL famously does **not** — DDL statements implicitly commit, so a migration that fails on its second statement leaves the first one permanently applied with no history row recorded to say so. That's a real failure mode (see Pitfalls) and it's *why* the history table's checksum matters, not just its version number.

It's also worth being explicit about what the reviewer in step 4 is *not* yet doing at this stage of the lifecycle. They are not asking "will this migration lock `orders` for ten minutes on a table with 40 million rows" (L02), not asking "can we undo this if it's wrong" (L03), and not asking "will old application code still work while this is mid-rollout" (L04). At the L01 level, the review is much narrower: is this a real migration file, correctly numbered, with a name that says what it does, and does it apply cleanly. Piling every later concern into this one review is how "add a migration" PRs balloon into hour-long bikeshedding sessions — the ladder exists so each concern gets its own checkpoint instead of all of them landing on lesson one.

## Produce the artifact

**Where it lives**, alongside its predecessors in the repo:

```
myapp/
  migrations/
    0005_create_orders_table.sql
    0006_add_orders_customer_id.sql
    0007_add_orders_status.sql   <- this lesson's artifact
  src/
    ...
```

**The ad hoc way, for contrast** — what this artifact replaces:

```
$ ssh prod-db-01
$ psql -U admin orders_production
orders_production=# ALTER TABLE orders ADD COLUMN status text NOT NULL DEFAULT 'pending';
ALTER TABLE
orders_production=# \q
```

Functionally, that single command does the same thing to the table. What it *doesn't* do: leave a record anywhere that this happened, put the change through review, apply the same change to staging or CI, or give the next engineer any way to find out this column exists other than running `\d orders` and being surprised. That gap — same DDL, zero traceability — is the entire problem this lesson solves.

**The migration file** — `migrations/0007_add_orders_status.sql`:

```sql
-- migrations/0007_add_orders_status.sql
-- Adds an order status column, defaulting existing and new rows to 'pending'.
-- Reviewed in PR #482.

ALTER TABLE orders
    ADD COLUMN status text NOT NULL DEFAULT 'pending';
```

Notice what's *not* in this file: no `INSERT INTO schema_migrations`. That line is intentionally left out — the migration runner adds it for you, atomically, as part of applying the file. If you hand-write that INSERT yourself, you can end up with a history row that claims a migration succeeded when the DDL actually failed (or vice versa), which defeats the entire purpose of the table. The runner wraps the DDL and the bookkeeping insert in one transaction (where the engine allows it) so the two can never disagree.

**The migration-history table itself**, created once by the tool the first time it runs against a fresh database:

```sql
CREATE TABLE schema_migrations (
    version     bigint       PRIMARY KEY,
    name        text         NOT NULL,
    applied_at  timestamptz  NOT NULL DEFAULT now(),
    checksum    text         NOT NULL,   -- hash of the migration file's contents
    applied_by  text         NOT NULL DEFAULT current_user
);
```

The `checksum` column is doing real work: it's a hash of the migration file at the time it was applied. If someone later edits `0007_add_orders_status.sql` in place — instead of writing a new migration — the next environment to run `migrate up` will compute a checksum that doesn't match the recorded one and refuse to proceed. That's the tool catching the single most common way teams break their own history: rewriting the past instead of appending to it.

**What the table looks like after a few migrations have shipped:**

```
 version |             name              |          applied_at          |  checksum  | applied_by
---------+--------------------------------+-------------------------------+------------+-------------
       5 | create_orders_table            | 2026-05-02 10:14:22.118+00   | b7a1f0...  | ci-deploy
       6 | add_orders_customer_id         | 2026-06-14 09:12:03.441+00   | a1b2c3...  | ci-deploy
       7 | add_orders_status              | 2026-07-01 16:03:57.902+00   | f9e8d7...  | ci-deploy
```

**And a CLI transcript of the apply itself**, so it's clear this is a boring, automatable step rather than a ritual:

```
$ migrate -database "$DATABASE_URL" -path ./migrations up
0006/u add_orders_customer_id (already applied, skipping)
0007/u add_orders_status (applied in 11ms)

$ migrate -database "$DATABASE_URL" -path ./migrations up
no change  # idempotent: re-running does nothing, exits 0
```

That two-line "no change" at the bottom is the whole payoff of this lesson. It's why you can wire `migrate up` into a deploy pipeline and re-trigger that pipeline as many times as you want without fear.

**One more turn of the crank, to make the ordering concrete.** A week later, a teammate adds an index on the new column:

```sql
-- migrations/0008_index_orders_status.sql
CREATE INDEX idx_orders_status ON orders (status);
```

They run `migrate up` against the same database:

```
$ migrate -database "$DATABASE_URL" -path ./migrations up
0007/u add_orders_status (already applied, skipping)
0008/u index_orders_status (applied in 4ms)
```

The runner didn't need to be told "just run the new one" — it derived that from the diff between the files on disk and the rows in `schema_migrations`, the same way it did in every earlier invocation. This is the whole mechanism from "What's actually happening" playing out a second time, and it's the reason the system scales to hundreds of migrations without anyone needing to remember what's already shipped where: the history table remembers, so nobody has to.

## Pitfalls

| Failure mode | What it looks like | Why it happens |
|---|---|---|
| **Schema drift via manual edits** | Prod has a column `staging` doesn't, and `schema_migrations` shows the same version on both | Someone ran `ALTER TABLE` directly against prod "just this once" instead of writing a migration — the history table is now lying |
| **Editing an already-applied file** | CI or prod refuses to deploy with a checksum mismatch error, or worse, silently behaves differently across environments | Migration `0007` was tweaked after some environments already applied the original version; each environment now has a *different actual schema* even though `schema_migrations` says "version 7" everywhere |
| **Version-number collisions** | Two PRs both introduce `0007_*.sql`; whichever merges second either fails a uniqueness check or silently reorders history | Two branches cut off the same base before either saw the other's migration; not caught until merge |
| **Non-transactional DDL failure (MySQL-class engines)** | Migration errors on statement 2 of 3; statement 1 is permanently applied; no history row exists; re-running the file now fails with "column already exists" | DDL auto-commits per-statement on engines without transactional DDL — there's no all-or-nothing to roll back to (L02 covers per-engine lock/transaction behavior) |
| **Confusing "idempotent apply" with "idempotent SQL"** | An engineer manually re-runs `ALTER TABLE ... ADD COLUMN` "to be safe" and it errors | The idempotency guarantee lives in the *runner's* check-then-apply loop against the history table, not in the DDL statement itself |
| **No review gate on migrations** | A migration merges and auto-deploys without anyone reading the lock behavior of the `ALTER TABLE` | Team treats `migrations/` as separate from "real code" instead of holding it to the same PR-review bar (sets up the failure modes L02 exists to prevent) |
| **Running migrations out of order across environments** | Dev has version 8 applied but staging is still stuck on 6 because 7 failed silently there | No CI gate enforcing "every environment applies migrations in the same order, and a failure blocks the pipeline" rather than being ignored |

The first two rows deserve a bit more detail because they're the two that actually cost teams the most time in practice.

**Schema drift** is insidious because nothing *fails* when it happens — the manual `ALTER TABLE` just runs, prod gets its column, and life goes on until someone runs `migrate up` against prod for the *next* real migration and it errors with "column already exists," because the migration runner has no idea that column got added out-of-band. At that point you're debugging a mismatch between what git says the schema should be and what it actually is, usually under deploy-window time pressure. The fix isn't clever tooling, it's a hard rule: nobody, including on-call engineers doing "quick" incident fixes, runs DDL directly against a database that has a `schema_migrations` table. If an incident genuinely requires an emergency schema change, it still gets written as a migration file — just one that ships faster than usual, not one that skips the mechanism entirely.

**Editing an already-applied file** usually happens for an innocent reason: someone notices a typo or a better default value in `0007` a day after merging it, and the path of least resistance is to just fix the file in place rather than write a whole new migration for a one-word change. The checksum check exists specifically to make that path *not* the path of least resistance — it turns a silent, hard-to-debug inconsistency (this environment applied the old version, that one applied the new one, and they now have subtly different schemas that both claim to be "version 7") into a loud, immediate CI failure the moment someone tries.

## Terms used

- **Migration** — a single, immutable, version-controlled file describing one schema change, reviewed and merged the same way as application code.
- **Migrations-as-versioned-code** — the practice of treating schema changes as checked-in artifacts with an order and a review process, not as commands run ad hoc against a live database.
- **Migration-history table** (`schema_migrations` / `flyway_schema_history` / `django_migrations` / `alembic_version`) — a table inside the target database recording which migrations have actually been applied *to that database*, independent of what exists in the git repo.
- **Migration runner** — the tool (Flyway, golang-migrate, Alembic, Rails, Django, Prisma Migrate, node-pg-migrate, etc.) that diffs the history table against the files on disk and applies whatever's pending, in order.
- **Version / sequence identifier** — the monotonic integer or timestamp prefix on a migration's filename that fixes its position in the apply order.
- **Idempotent apply** — the property that invoking the runner repeatedly is safe, because it always checks the history table before acting; distinct from the DDL statements themselves being safe to re-run.
- **Checksum / drift detection** — a hash of a migration file's contents stored in the history table at apply time, used to detect if that file was edited after the fact.
- **Transactional DDL** — an engine's ability to wrap schema-altering statements in a transaction that can be rolled back on failure; present in Postgres and SQL Server, absent in MySQL, which is why MySQL migrations need more defensive handling (L02).
- **DDL (Data Definition Language)** — the subset of SQL that changes structure rather than data: `CREATE`, `ALTER`, `DROP`. Migrations are predominantly DDL, though L06 covers migrations that also carry data (DML).
- **Schema drift** — the state where a database's actual structure has diverged from what its migration history claims, almost always caused by a manual, unversioned change slipping in outside the migration flow.
- **Declarative vs imperative migration tools** — imperative tools (Flyway, golang-migrate) take the exact SQL you write and run it; declarative tools (Prisma Migrate, and to a lesser extent Django/Alembic's autogenerate) take a desired end-state schema and generate the diff SQL for you.

## Going deeper

This lesson only covers *getting a change onto the ordered timeline safely*. On a small table, in a low-traffic app, that's genuinely close to the whole story — write the file, review it, let the runner apply it, done. Everything else in this guide exists because that story stops being sufficient once a table has real production traffic on it: the same `ALTER TABLE ADD COLUMN` that took 11ms in this lesson's demo can take an exclusive lock for minutes on a 40-million-row table with the wrong Postgres version or the wrong syntax, and "just roll it back" stops being a safe thing to say the moment a backfill has started writing data. The rest of the guide is the discipline for that harder world:

- **[[./L02-reading-the-lock-behind-the-alter.md]]** — what that `ALTER TABLE` in the artifact above actually does to concurrent reads and writes, per engine, and which variants of "add a column" are instant metadata changes versus full-table rewrites.
- **[[./L03-writing-migrations-you-can-undo.md]]** — this lesson's artifact was forward-only; L03 covers up/down pairs, and — more importantly — how to recognize the point where a migration crosses into "cannot actually be undone" (dropped columns, lossy type changes) regardless of whether a `down.sql` file exists.
- **[[./L04-decoupling-deploy-from-migrate.md]]** — why the migration and the code deploy that depends on it usually can't be the same event, and the N-1/N+1 compatibility window that falls out of that.
- **[[./L05-the-expand-contract-pattern.md]]** — the standard shape for spreading one logically "unsafe" change across several individually-safe migrations and deploys.
- **[[./L06-backfills-moving-data-safely.md]]** — what happens when a migration needs to touch data, not just structure, on a table too large to update in one statement.
- **[[./L07-choosing-online-schema-change-mechanism.md]]** — when native online DDL is enough and when you reach for shadow-table tooling like `gh-ost` or `pt-osc`.
- **[[./L08-testing-migrations-like-production-code.md]]** — turning step 5 of "The workflow" above ("CI applies it against a fresh database") into a real, production-shaped test gate.
- **[[./L09-the-cutover-dual-writes-shadow-reads.md]]** — the mechanics of the riskiest kind of migration: moving live traffic from an old schema shape to a new one without a maintenance window.
- **[[./L10-governing-migrations-across-an-org.md]]** — what "review the PR" (step 4 above) has to become once dozens of teams share tables and no single reviewer can hold the whole schema in their head.

Related corpus guides: `../postgresql/_index.md` and `../sql-server/_index.md` for engine-specific DDL and locking behavior referenced above; `../release-management/_index.md` and `../cicd-pipelines/_index.md` for how the apply step in "The workflow" fits into a broader deploy pipeline; `../database-internals/_index.md` for what's actually happening under the hood when a table gets altered; `../backend-architecture-patterns/_index.md` and `../data-modeling/_index.md` for how schema decisions upstream of a migration get made in the first place.
