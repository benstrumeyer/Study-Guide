# L05 — The Expand-Contract Pattern

## Intuition

You need to rename a column. `user_email` should really be called `email`. In a world where you could stop the universe, take the database offline, rename the column, redeploy the app, and turn the universe back on, this would be a two-minute job. You don't live in that world. Your app has multiple instances rolling out one at a time. Your database is serving live traffic during the deploy. And your ORM has the old column name compiled into every running process until the rollout finishes.

If you rename the column in one migration and ship the code that expects the new name in the same deploy, there is a window — seconds to minutes, depending on your rollout — where old code (expecting `user_email`) is running against a schema that no longer has it. Every request that hits an old-code instance during that window throws a 500. If the deploy fails partway and auto-rolls-back, now you've got old code stuck permanently pointed at a schema that isn't there anymore, and you're paging someone at 2am to manually reconcile it.

The expand-contract pattern is the fix, and it's older than "expand-contract" as a name — it's sometimes called parallel change. The idea: never make a single atomic move that both changes the schema and requires the code to match instantly. Instead, split the change into three deploys, each of which is safe on its own, each of which can sit in production for hours or days without breaking anything, and each of which you can halt or reverse independently.

1. **Expand** — add the new thing alongside the old thing. Nothing is removed. Old code keeps working exactly as before.
2. **Migrate** — move the data, flip the code to read/write the new thing, while the old thing is still there as a safety net.
3. **Contract** — once you're confident, remove the old thing.

Three PRs. Three deploys. Three points where you can stop, look around, and decide "yes, continue" or "no, revert this one step" instead of betting the whole rename on one shot.

```mermaid
stateDiagram-v2
    [*] --> Expand
    Expand --> Migrate : backfill done, dual-write proven
    Migrate --> Contract : reads flipped, bake time passed
    Contract --> [*] : old column dropped

    Expand : add new column, dual-write, old code unaffected
    Migrate : backfill data, verify equivalence, flip reads to new column
    Contract : stop writing old column, then drop it
```
*Each phase is its own deploy that can bake or revert on its own before the next one begins.*

## What's actually happening

The core insight is that a **schema change** and a **code change** are two different kinds of risk, and expand-contract refuses to let you take both at once.

**Why "atomic rename" fails in production.** A column rename is DDL: `ALTER TABLE users RENAME COLUMN user_email TO email;`. On most engines this is fast — often just a catalog metadata update, no table rewrite (see L02 for which ALTERs are cheap vs. expensive). The danger isn't the ALTER's runtime. It's that the moment it commits, every piece of running code that references `user_email` — in a SELECT, an INSERT, an ORM mapping, a reporting query, a downstream ETL job — starts failing. And "every piece of running code" is not one thing during a rolling deploy. It's a mix of old-code and new-code instances for the entire rollout window (see L04 for the N-1/N+1 compatibility window this creates). You cannot atomically swap the schema and every process's code at the same instant. Something is always briefly, or not-so-briefly, out of sync.

**Expand-contract removes the "must happen at the same instant" requirement entirely** by making the schema a strict superset during the transition. Both the old name and the new name (or old shape and new shape) exist simultaneously. Old code uses the old one. New code uses the new one. Neither breaks. You're trading "one risky instant" for "a longer but safe window," which is almost always the correct trade in a system serving live traffic.

**The three phases, mechanically, for a rename:**

- **Expand**: `ALTER TABLE users ADD COLUMN email <type>;` — additive, non-blocking on most engines, doesn't touch `user_email`. Deploy application code that **dual-writes**: every write to `user_email` also writes the same value to `email`. Reads still come from `user_email`. This deploy is a no-op from the user's perspective. If you have to roll it back, you drop a column nobody reads from yet. No data loss, no user impact.

- **Migrate**: **Backfill** `email` for all rows that existed before the dual-write went live (see L06 for how to do this safely — batched, throttled, idempotent). Once backfilled and dual-writes have been running long enough to prove `email` and `user_email` agree, flip application reads to come from `email` instead of `user_email` (keep writing both, for now — this is the dual-write/shadow-read discipline from L09). This deploy is where the actual behavior change happens, and it's reversible: revert the read flip and you're back to reading `user_email`, which still has current data because you never stopped writing it.

- **Contract**: Once reads have been on `email` for a while with no incidents, stop writing to `user_email` (drop the dual-write code), and in a later migration, `ALTER TABLE users DROP COLUMN user_email;`. This is the destructive, hard-to-reverse step — which is exactly why it's saved for last, done only after the first two phases have proven themselves in production, and done as its own deploy so a bad contract doesn't take the expand and migrate work down with it.

**Why three separate deploys and not fewer.** You could technically expand and migrate in the same PR. Some teams do, for low-stakes tables. But the value of keeping them separate scales with the table's blast radius: a shared, high-traffic, multi-team table (users, orders, accounts) warrants three independently-deployable, independently-revertible steps because the cost of getting the migrate step wrong (bad backfill, wrong read flip) is high and you don't want to be untangling it while also worrying about whether the additive expand step is implicated. Separating them means when something breaks, you know from which deploy, and reverting one deploy doesn't force you to also revert unrelated ones.

**What generalizes beyond renames.** Expand-contract isn't just for renames. Same pattern for:
- Changing a column's type (`VARCHAR` to `ENUM`, `INT` to `BIGINT`): add new-typed column, dual-write, backfill, switch reads, drop old.
- Splitting one table into two: write to both shapes, backfill, switch reads to new tables, stop writing old shape, drop old table.
- Changing a foreign key's target: add new FK column, backfill, switch joins, drop old FK column.
- Tightening a constraint (`NOT NULL`, a `CHECK`): can't just add the constraint if existing rows violate it — you expand by backfilling nulls to a default first, verify zero violators, then add the constraint as its own contract-like step.

The name changes, the shape of "old thing / new thing" changes, but the three-phase discipline — additive first, verify in the middle, destructive last — is the same lifecycle every time.

## The workflow

1. **Identify what's additive and what's destructive** in the change you want. Adding a column, adding a table, adding an index: additive, safe to ship alone. Dropping a column, dropping a table, renaming in place, tightening a constraint: destructive or blocking, must come last and only after the additive+migrate steps have proven out.
2. **Design the transition state.** For a rename, that's "both columns exist, dual-write active." For a type change, that's "both columns exist, both populated, app reads the old one." Write this down before writing any code — it's the artifact both PRs #1 and #2 are building toward.
3. **PR 1 (Expand):** migration adds the new column/table/index (nullable or defaulted so it doesn't lock/block — see L02); application code changes to dual-write. Ship it. It should be invisible to users. Bake time: hours to a few days, long enough to confirm dual-writes are actually happening and not erroring silently.
4. **Backfill** (its own migration, own deploy or run — see L06): populate the new column for all pre-existing rows. Batched, checkpointed, safe to pause/resume.
5. **Verify equivalence.** Before flipping reads, spot-check or fully compare old vs. new values (a shadow-read / dark-read comparison, per L09). This is the step people skip and regret.
6. **PR 2 (Migrate):** flip application reads to the new column. Keep dual-writing to the old column — this is your instant revert path if the new column turns out to have subtly wrong data or the flip surfaces an application bug. Bake time: long enough to be confident — often a full business cycle for a table that matters.
7. **PR 3 (Contract):** stop writing to the old column (small code change, separate from the DDL). Deploy and confirm nothing references it (grep the codebase, check query logs / slow-query logs, check downstream consumers like ETL or reporting). Then, in a later migration, drop the old column. This is the one-way door — treat it with the caution described in L03's rollback discussion.

Each of these three PRs should pass through your normal migration review and CI gates (L08) independently. Don't bundle them into one PR "to save time" — that defeats the entire purpose.

## Produce the artifact

Real scenario: renaming `users.user_email` to `users.email` on Postgres, with a Rails-style app (the same shape applies to any ORM/migration framework).

**PR 1 — Expand: add column + dual write**

```sql
-- migration: 20260701_01_add_email_column.sql
ALTER TABLE users ADD COLUMN email VARCHAR(255);
-- No NOT NULL, no default requiring a rewrite — nullable, fast, metadata-only add.
```

```ruby
# app/models/user.rb
class User < ApplicationRecord
  before_save :dual_write_email

  private

  def dual_write_email
    # Keep both columns in sync on every write.
    if user_email_changed? && !email_changed?
      self.email = user_email
    elsif email_changed? && !user_email_changed?
      self.user_email = email
    end
  end
end
```

```ruby
# All reads still go through user_email — untouched.
def self.find_by_email(addr)
  find_by(user_email: addr)
end
```

Ship this alone. Verify in production logs/metrics that `email` is being populated on every new/updated row. Nothing user-visible changes.

**Migrate — backfill (separate script/job, see L06 for batching detail)**

```ruby
# script/backfill_email.rb
User.where(email: nil).in_batches(of: 1000) do |batch|
  batch.update_all("email = user_email")
  sleep(0.1) # throttle to avoid replica lag / lock contention
end
```

Run it, confirm `SELECT count(*) FROM users WHERE email IS NULL AND user_email IS NOT NULL;` returns 0.

**PR 2 — Migrate: flip reads to new column**

```ruby
# app/models/user.rb
def self.find_by_email(addr)
  find_by(email: addr)   # was: user_email
end
```

```ruby
before_save :dual_write_email
# unchanged — still writing both, this is the safety net.
```

Ship this. Bake for a defined period (e.g., one full week covering a billing cycle, if `users.email` feeds billing). Watch error rates and any downstream consumer of `user_email` for drift.

**PR 3 — Contract: drop old column**

```ruby
# app/models/user.rb
# Remove dual_write_email entirely — email is now the sole source of truth.
```

```sql
-- migration: 20260715_01_drop_user_email_column.sql
ALTER TABLE users DROP COLUMN user_email;
```

Ship the code change (stop writing `user_email`) first, confirm no errors and no remaining reader (grep the whole codebase, including reporting/BI queries and any downstream ETL, for `user_email`). Then, in a later, separate migration, drop the column. Two separate deploys within "contract" for the same reason the other phases are separate: a code bug in "stop writing" is cheap to revert; a dropped column is not.

**The 3-PR sequence, at a glance:**

| PR | Migration (DDL) | App code change | Reversible how | Bake time |
|---|---|---|---|---|
| 1. Expand | `ADD COLUMN email` (nullable) | Dual-write both columns | Revert deploy; drop unused column, no data lost | Hours–days |
| — Migrate step | Backfill script (not a schema change) | — | Idempotent, safe to re-run/pause | Until verified 0 gaps |
| 2. Migrate | none | Flip reads to `email`; keep dual-write | Revert deploy, reads go back to `user_email` (still current) | Days–weeks |
| 3. Contract | `DROP COLUMN user_email` (own migration, after code deploy) | Remove dual-write code | Code revert is easy; DDL revert requires restoring from backup/re-adding + backfilling | Point of no return |

## Pitfalls

- **Skipping the bake time between phases.** The entire value of expand-contract comes from having a verified-safe transition state sitting in production long enough to catch problems. Squashing all three PRs into one deploy window "because it's just a rename" reintroduces the exact atomic-cutover risk you were trying to avoid.
- **Contracting too early.** Dropping `user_email` a day after flipping reads, before you've confirmed every downstream consumer (nightly ETL, a BI dashboard, a partner API that reads directly from a replica) has also moved off it. Grep isn't enough if other services or scheduled jobs touch the table — check query logs / `pg_stat_statements` over a full cycle (daily, weekly, monthly jobs) before contracting.
- **Dual-write bugs that silently diverge.** If the dual-write logic has an edge case (e.g., only fires on `save`, not on `update_all` or a raw SQL update used by an admin script or migration), `email` quietly drifts from `user_email` for a subset of rows. The backfill catches the initial gap, but new drift after backfill goes undetected unless you have an ongoing equivalence check (L09) or a `CHECK` constraint / trigger as a backstop.
- **Making the "expand" step blocking.** Adding a column with `NOT NULL` and no default, or with a default that isn't optimized on your engine version, can trigger a full table rewrite and long lock (see L02) — defeating the "safe, invisible" promise of the expand phase. Add nullable first; enforce `NOT NULL` (if truly needed) as its own later step once backfilled, and check whether your engine supports adding `NOT NULL` via a `CHECK NOT VALID` + `VALIDATE CONSTRAINT` pattern to avoid a blocking scan.
- **Treating "contract" as optional and never doing it.** Expand-contract without the contract is just "expand and never clean up" — you end up with a permanent zombie column, a dual-write nobody remembers the reason for, and cognitive overhead for the next engineer wondering which of the two columns is real. Track the contract step as a tracked, scheduled follow-up (a ticket with a target sprint), not a someday-maybe.
- **Renaming instead of expand-contracting because "it's such a small table."** Small, low-traffic, single-consumer tables genuinely can sometimes take a direct rename in one deploy — that's a legitimate judgment call. The mistake is applying that same judgment to a shared, multi-consumer, high-traffic table out of habit or time pressure. Match the rigor to the blast radius.
- **Forgetting non-application readers.** Analytics warehouses, replication consumers (logical replication, CDC/Debezium pipelines), and cross-team services reading your table directly are all "code that hasn't been updated yet" too — expand-contract's safety net has to stay up long enough for *them* to migrate too, which is often much slower than your own app's deploy cycle.

## Terms used

- **Expand-contract pattern**: splitting a schema change into an additive "expand" phase, a data/read "migrate" phase, and a destructive "contract" phase, each independently deployable and reversible until the last step.
- **Additive-first schema changes**: preferring `ADD` over `ALTER`/`DROP` as the first move in any change, so the schema is always a strict superset during a transition and old code never breaks.
- **Multi-deploy sequencing**: deliberately spreading one logical change across several ordered, independently-shippable deploys instead of one atomic cutover, so each step can be verified, bake, and be reverted on its own.
- **Dual writes**: application code writing the same logical value to both the old and new schema shape simultaneously, so either can serve reads during the transition (detailed in L09).
- **Backfill**: the batch job that populates the new column/table with derived values for rows that existed before the expand phase went live (detailed in L06).
- **Point of no return**: the step (usually the `DROP` in contract) after which reverting requires more than a code/deploy revert — restoring dropped data needs a backup or full redo (see L03).
- **Shadow read / equivalence check**: comparing old-path and new-path values before trusting the new path exclusively, catching dual-write or backfill bugs before they become the sole source of truth (detailed in L09).

## Going deeper

- L02 *Reading the Lock Behind the ALTER* — why the expand phase must stay to metadata-only or low-lock operations, and how to add `NOT NULL` without a blocking table scan.
- L03 *Writing Migrations You Can Actually Undo* — the general theory of reversibility that the contract phase's "point of no return" is a specific instance of.
- L04 *Decoupling Deploy From Migrate* — the N-1/N+1 compatibility window that expand-contract is the concrete technique for surviving.
- L06 *Backfills: Moving Data Without Melting the Database* — full detail on the batched, throttled, checkpointed backfill job used in the migrate phase.
- L09 *The Cutover: Dual Writes, Shadow Reads, and the Flip* — the mechanics of dual-writing and verifying equivalence before the read-flip, referenced throughout this lesson.
- L10 *The Architect: Governing Migrations Across an Org* — when expand-contract becomes mandatory policy for shared tables, and how to get other teams' downstream consumers to actually migrate off the old column before you contract.
- ../data-modeling/_index.md — schema design decisions that make future expand-contract migrations easier or harder to begin with.
- ../release-management/_index.md — deploy sequencing and feature-flag infrastructure that expand-contract's multi-deploy cadence depends on.
- ../backend-architecture-patterns/_index.md — how service boundaries affect who else reads your table and needs to be accounted for before contracting.
