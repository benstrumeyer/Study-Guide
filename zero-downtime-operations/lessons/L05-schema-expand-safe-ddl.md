# Schema Expand: Additive Migrations and Safe DDL Ordering
> The expand phase, applied to your database: add new structure without ever taking a lock that blocks production traffic, and ship it before any code depends on it.

**Tier:** 5/10 - Schema Expand | **Lesson handle:** `schema-expand-safe-ddl`

## Intuition

Picture your production database as a bookshelf that a librarian is actively re-shelving books on, all day, every day, with no closing hours. You've been asked to add a new shelf. You have two ways to do it.

The clumsy way: rope off the whole room, tell every patron to wait, bolt the new shelf into place, then reopen. Fast for you, miserable for everyone waiting outside. That's a locking migration — `ALTER TABLE` variants that take an exclusive lock and hold it while they rewrite the table, blocking every read and write for the duration.

The disciplined way: bring in the new shelf while the room stays open, position it so it doesn't block foot traffic, and don't put anything on it yet. Patrons keep browsing. Nobody notices construction happened until you mention it later. That's an additive migration — you extend the schema in a way that existing queries never see and never wait on.

This lesson is entirely about the second way. It's the schema-specific instance of Expand from Lesson 2's expand-migrate-contract shape: you're doing the "expand" beat, and only the expand beat. Nothing here talks to old data yet (that's Lesson 6, batched backfills) and nothing here talks about switching reads to the new column (that's Lesson 8, flagged cutover). Right now the only question is: how do I get new schema onto a live table without anyone feeling it, and in what order do I ship it relative to the code that will eventually use it?

## What's actually happening

Two independent problems live under "safe schema change," and conflating them is where most incidents start.

**Problem 1: Does the DDL statement itself block traffic while it runs?**

Every DDL statement needs *some* lock on the table it touches — the question is what kind, and whether that lock's duration is proportional to table size (bad) or roughly instant (good). Modern Postgres and MySQL/InnoDB both support genuinely non-blocking versions of the common operations, but the safety is opt-in — you have to ask for it, or in some cases explicitly avoid the operations that force a rewrite.

- **Add a nullable column with no default, or a default that the engine can apply as metadata-only:** effectively instant. Postgres (11+) and MySQL (8.0+, with `ALGORITHM=INSTANT` for supported cases) can add a column without rewriting every existing row, because the engine can represent "this column doesn't exist in old rows" cheaply and materialize the default at read time.
- **Add a column with a volatile default, or one requiring a full rewrite in your engine/version:** this can force a table rewrite, which takes a long-held lock proportional to table size. On a large hot table, that's the "roped-off room" scenario. Check your specific engine version's behavior — this is exactly the kind of detail that changes between major versions, so verify against current docs rather than assuming.
- **Add an index:** a plain `CREATE INDEX` takes a lock that blocks writes for the build duration. Both Postgres (`CREATE INDEX CONCURRENTLY`) and MySQL (`ALGORITHM=INPLACE` online DDL, or tools like `gh-ost`/`pt-online-schema-change` for engines/versions where in-place isn't enough) offer non-blocking builds that take longer wall-clock time but don't hold a blocking lock the whole way. Concurrent index builds can fail partway (leaving an invalid index) — that's a known, expected failure mode, not a surprise; check for it and retry.
- **Add a foreign key or check constraint:** validating a constraint against every existing row can lock the table for the scan. The pattern that avoids this: add the constraint `NOT VALID` (Postgres) or in a similarly deferred mode, which takes only a brief lock to register the constraint for *new* writes, then run `VALIDATE CONSTRAINT` separately — a step that takes a much lighter lock and can run while traffic continues.
- **Add a new table:** essentially always safe and instant — nothing references it yet.
- **Rename or change the type of an existing column, drop a column, add a `NOT NULL` without a safe path:** these are not additive. They're breaking, they usually require a table rewrite or immediately affect existing readers, and they don't belong in this lesson at all — they're the "contract" work from later rungs, done only after nothing reads the old shape anymore.

The through-line: **additive-safe DDL is DDL that doesn't require the engine to touch every existing row, or that defers the every-row work to a separate, lock-light step.** When you can't get there in one statement, split it into a cheap structural statement plus a background validation/build step.

**Problem 2: Does the *code* that will use the new schema get deployed before or after the schema exists?**

This is the ordering rule, and it's absolute: **the additive migration ships and completes before any code that references the new schema is deployed.** Never the reverse, and never "at the same time" if your migration and deploy aren't atomically coupled — and they almost never are, because migrations run against one shared database while code rolls out gradually across many instances (Lesson 4).

Why this direction and not the other? Think through what breaks if you get it backwards. Deploy code that does `INSERT INTO orders (..., discount_code) VALUES (...)` before the `discount_code` column exists, and every instance running the new binary throws on every write the moment it starts — not a gradual rollout risk, a hard outage from second one. Whereas deploy the column first, before any code references it: old code ignores the new column entirely (it's nullable, nothing requires it), new code works once it rolls out, and there's no moment where a running binary expects something the database doesn't have.

This asymmetry is why "migrate first, deploy second" isn't a style preference — it's the only ordering where the failure mode of a *partial* rollout is "unused extra column" instead of "every write fails." Given that a rolling deploy guarantees a window where old and new code run side by side (Lesson 4), and given that database changes and code changes are never truly atomic, this is the only sequencing where that window is safe.

```mermaid
sequenceDiagram
    participant Eng as Engineer
    participant DB as Database
    participant Old as Old code (running)
    participant New as New code (deploying)

    Eng->>DB: 1. Run additive migration (add column, nullable)
    DB-->>Eng: Migration complete
    Note over Old,DB: Old code still running, ignores new column
    Eng->>New: 2. Deploy new code (references new column)
    Note over Old,New: Rolling deploy: old + new coexist
    New->>DB: Reads/writes new column successfully
    Old->>DB: Reads/writes as before, unaffected
    Note over Old,New: 3. Rollout completes, old code fully replaced
```
**Migration completes fully before deploy starts — so every instance, old or new, always finds schema it can handle.**

Put those two problems together and you get the full discipline of this lesson: pick DDL that doesn't lock, and sequence it strictly ahead of the code that depends on it. Get either one wrong and you've turned a routine schema change into an incident — either a lock-induced stall while the migration runs, or a crash loop because code shipped ahead of its schema.

There's a subtlety worth naming: "ships before" means the migration has *finished* — including any deferred validation step — before the dependent deploy *begins*, not just that someone clicked "run migration" first. If your `CREATE INDEX CONCURRENTLY` is still building when the new code that assumes the index exists starts hammering unindexed queries, you've recreated the exact problem you were avoiding, just with worse timing. Treat "migration complete" as a checked gate, not a fire-and-forget step.

> **Common misconception:** "I added the column with `ALTER TABLE ADD COLUMN`, so it's safe — that's the modern non-blocking syntax." The statement being *capable* of running instantly doesn't mean it *will*. A non-null default that requires a rewrite in your engine, a column type that isn't metadata-only-representable, or simply an older engine version can turn the same-looking statement into a full table lock. "Additive" describes the column's relationship to existing readers (they can ignore it) — it does not automatically describe the lock behavior of the statement that creates it. Always check what your specific engine/version does with your specific statement, ideally against a production-sized copy, not against a syntax reference.

## The workflow (copy this)

1. **Identify the additive change.** New column (nullable, or with a cheap default), new index, new table, or a constraint added as `NOT VALID`/deferred. If what you actually want is a rename, a type change, or a `NOT NULL` tightening, stop — that's a multi-step parallel-change project (see Lesson 10), not a single migration.
2. **Write the migration to avoid full-table locks.** Nullable column with no default, or a default your engine applies as metadata-only. Indexes built concurrently/online. Constraints added `NOT VALID` then validated as a separate step. Confirm the exact lock behavior for your engine version — don't assume from memory or from a different database's docs.
3. **Test the migration's timing against a realistic copy of production data.** Row count and index count change lock duration and build time non-linearly. A migration that's instant on your 200-row dev database can hold a lock for minutes on a 200-million-row production table if you got the "safe" flag wrong.
4. **Ship the migration alone, with nothing else in the same deploy.** No code changes bundled in the same release. The point is to create a clean, verifiable gate: migration ships, migration completes, *then* the next release begins.
5. **Verify the migration actually completed before touching deploy.** For concurrent index builds, confirm the index is valid, not just present (a failed concurrent build can leave an invalid index that silently isn't being used). For deferred constraint validation, confirm `VALIDATE CONSTRAINT` (or equivalent) finished, not just that the constraint was registered.
6. **Confirm the new schema is inert to current code.** Old code should not need to know the column, index, or table exists. If existing code errors or behaves differently the moment the column appears, it's not actually additive — you have a hidden coupling to find and fix before proceeding (e.g. a `SELECT *` that breaks on schema drift, or an ORM that eagerly maps every column and now expects a default it doesn't have).
7. **Only now, deploy code that reads or writes the new schema.** This is a separate release from step 4, sequenced strictly after. It can be a rolling deploy — that's fine, because the schema was already safe for old code to ignore.
8. **Leave migrate and contract for later.** This lesson stops at "new structure exists and code can start using it." Backfilling old data into the new shape is Lesson 6. Cutting over reads/writes and eventually dropping the old shape are Lessons 7, 8, and 10.

## Produce the artifact

The guide's running example is a zero-downtime column rename. Do the expand half of it now: renaming `customers.name` to `customers.full_name` without ever having a moment where `name` doesn't exist and `full_name` isn't ready.

The core move for a rename is deliberately boring: you don't rename anything yet. Renaming a column in place is a breaking change (every reader using the old name breaks the instant it happens), so the expand step is instead to *add a new column* that will eventually hold the same data under the new name, while the old column stays fully alive.

```sql
-- Migration: expand — add the new column, nullable, no default.
-- Ships alone. Nothing reads or writes it yet.
ALTER TABLE customers ADD COLUMN full_name text;

-- Index it if the eventual query pattern needs it — build online/concurrently
-- so it doesn't block writes to customers while it builds.
CREATE INDEX CONCURRENTLY idx_customers_full_name ON customers (full_name);
```

Two lines, and both are intentionally unremarkable — that's the point of a good expand step. `full_name` starts `NULL` for every existing row; that's expected and fine, because nothing reads it yet. The `CONCURRENTLY` index build takes longer in wall-clock time than a plain `CREATE INDEX` would, but it never blocks a write to `customers` while it's building, which is the trade you want on a live table.

What ships in this same release, and what doesn't:

| Ships now (expand) | Does not ship now |
|---|---|
| `ADD COLUMN full_name` | Any code reading `full_name` |
| `CREATE INDEX CONCURRENTLY` on it | Any code writing `full_name` |
| — | Backfilling existing rows' `name` into `full_name` (Lesson 6) |
| — | Dual-write logic keeping both columns in sync (Lesson 7) |
| — | Dropping `name` (Lesson 10 — the contract step, far later) |

After this migration is verified complete — column present, index valid — the *next* release is allowed to reference `full_name`, and only in ways that tolerate it being `NULL` for every row that predates the backfill (Lesson 7 covers exactly this: dual-write so new rows get both columns, while Lesson 6 backfills the old ones). Nothing in this lesson's artifact writes application code yet — that would be jumping ahead to the migrate phase. The deliverable here is the migration itself, sequenced and verified, sitting inertly in production, waiting for the next release to build on it.

## Pitfalls

- **Bundling the migration and the dependent code in one deploy.** Even if your platform runs migrations before app code within a single release, a rolling deploy still means some instances are on old code while the migration completes — and if the release process runs the migration and rollout concurrently rather than gating one on the other, you've silently recreated the exact race this lesson exists to prevent. Force a real gate: migration ships and is confirmed complete, *then* the code release begins, as two separably-verifiable steps.
- **Trusting the "safe" syntax without checking your engine's actual behavior.** `ADD COLUMN ... DEFAULT` is instant in some engine-versions and a full rewrite in others; `CREATE INDEX CONCURRENTLY` can silently fail and leave an invalid index; a `NOT VALID` constraint still needs its `VALIDATE CONSTRAINT` step run and confirmed, or you've only mostly protected new writes. When unsure, verify current docs for your engine version rather than relying on a rule of thumb from a different database or an old version.
- **Skipping the production-scale test.** Lock duration for a rewrite-triggering statement scales with row count; index build time scales with row and index count. A migration that's invisible on staging data can hold a lock for a materially long time on production volume. Test against a copy that's actually representative in size.
- **Forgetting that a "safe" column isn't safe if existing code eagerly touches every column.** `SELECT *` plus an ORM that maps every field, or a serializer that assumes a fixed column set, can turn an inert new column into a breaking change for old code — not because the DDL was unsafe, but because the coupling was hidden. Additive schema is only additive if the code around it is actually tolerant of unknown/new columns.
- **Treating "the migration ran" and "the migration finished" as the same event.** Concurrent/online operations return control to you before the background work (index build, constraint validation) is done. Deploying dependent code before that background work completes reintroduces exactly the race this lesson is built to close.
- **Doing a rename in place because "it's just metadata."** Even when a rename feels cheap to the database, it's not additive to your readers — every query, ORM mapping, and downstream consumer using the old name breaks the moment it takes effect. Renames get the full expand-migrate-contract treatment (this lesson's `ADD COLUMN` approach is the expand half of exactly that), never a single in-place `ALTER ... RENAME`.

## Terms used

- **Non-blocking DDL** — a schema-change statement whose lock, if any, doesn't hold for a duration proportional to table size; it either completes near-instantly or defers the expensive part to a separate, lighter-locking step.
- **Table rewrite** — the database physically rewriting every row of a table to apply a schema change, typically requiring a lock held for the rewrite's duration.
- **Concurrent/online index build** — an index-creation mode that avoids blocking writes to the table by building the index incrementally alongside live traffic, at the cost of longer wall-clock build time and the possibility of a failed, invalid result that must be checked for.
- **`NOT VALID` constraint** — a constraint registered so it applies to all *new* writes immediately (cheap, brief lock) while existing rows are checked later in a separate, lighter validation step.
- **Additive-safe** — a schema change that existing, unmodified code can run against without error or behavior change, typically because it only adds new, nullable, unreferenced structure.
- **Migration gate** — the checkpoint where a migration is confirmed fully complete (not just started) before any dependent deploy is allowed to begin.

## Going deeper

- Read your database engine's current documentation on `ALTER TABLE` lock behavior for your specific version — this is one of the most version-sensitive areas in all of database operations, and it genuinely changes across major releases. Don't rely on a blog post or a past project's experience without rechecking.
- Look up `CREATE INDEX CONCURRENTLY` (Postgres) or online DDL / `gh-ost` / `pt-online-schema-change` (MySQL) in detail, including their specific failure modes — what an interrupted or failed build leaves behind, and how to detect and clean it up.
- The next lesson (Batched Backfills) picks up immediately where this one stops: once `full_name` exists, how do you get every existing row's data into it without a giant single `UPDATE` locking or overloading the table.

## Check yourself

1. Why must the additive migration complete before the dependent code deploys, rather than the two happening together or in the reverse order?
2. `ALTER TABLE customers ADD COLUMN loyalty_tier text DEFAULT 'bronze'` — is this migration guaranteed to be non-blocking? What determines the answer?
3. You ran `CREATE INDEX CONCURRENTLY` and it returned successfully. What's one thing you still need to check before you consider the migration complete?
4. Why is `ALTER TABLE customers RENAME COLUMN name TO full_name` not an additive-safe change, even though the database can execute it as a cheap metadata operation?
5. What's the difference between adding a constraint as `NOT VALID` versus adding it normally, and why does the difference matter for a live table?

<details><summary>Answers</summary>

1. Because a rolling deploy guarantees old and new code run side by side, and migration + deploy are never truly atomic. If code referencing new schema deploys before the schema exists, every instance running it fails immediately. If the schema deploys first and is inert to old code, the coexistence window is safe in both directions until the new code fully rolls out.
2. No — it depends on the engine and version. Some engines/versions can apply a constant default as metadata-only (instant); others require rewriting every row to populate the default (a lock proportional to table size). You must check your specific engine's current documented behavior, not assume from the syntax.
3. Whether the index build actually succeeded and the index is valid — a concurrent/online build can fail partway and leave an invalid index that silently isn't usable, even though the `CREATE INDEX` command itself returned without a hard error.
4. Because "additive-safe" is about whether existing readers can ignore the change, not about how cheap the database finds it. A rename breaks every existing query, ORM mapping, or consumer using the old name the instant it takes effect — there's no way for old code to "not notice." A real rename needs the full expand (add new column) → migrate (backfill, dual-write) → contract (drop old column) treatment, not a single in-place statement.
5. Adding a constraint normally validates it against every existing row as part of the same statement, which can hold a lock for the scan's duration. Adding it `NOT VALID` registers it for new writes only, with a brief lock, and defers the full-table check to a separate `VALIDATE CONSTRAINT` step that takes a lighter lock and can run while traffic continues — splitting one expensive locking operation into a cheap one plus a background one.

</details>

## TL;DR

- Schema Expand is the schema-specific instance of the Expand beat: add new structure additively, touch nothing that already exists, and stop there — migrate and contract are separate later lessons.
- Two independent problems: (1) does the DDL statement itself block traffic, and (2) is the migration sequenced strictly before the code that depends on it.
- Non-blocking DDL: nullable columns with cheap/metadata-only defaults, concurrent/online index builds, constraints added `NOT VALID` then validated separately. Full rewrites and plain index builds hold blocking locks proportional to table size.
- The ordering rule is absolute and asymmetric: migration ships and *completes* before dependent code deploys — never together, never reversed. Reversing it turns a rolling deploy into an immediate crash loop.
- "Completed" means the deferred/background part (index build, constraint validation) actually finished and was verified, not just that the statement was issued.
- Test migrations against production-scale data — lock and build duration scale non-linearly with row/index count and won't show up on small dev data.
- Renames, type changes, and `NOT NULL` tightening are not additive — they need the full expand-migrate-contract treatment across multiple lessons, not a single statement.
- The zero-downtime column rename starts here: add the new column (`full_name`) inert and unused; the next lessons backfill it, dual-write to it, and eventually cut over.
