# L04 — Decoupling Deploy From Migrate

One-line: Model deploy and migrate as two independent axes and design code that
tolerates both the old and new schema during the gap between them.

## Intuition

You have two levers on the machine: the **code** lever and the **schema**
lever. New engineers treat them like one lever — "we're shipping the change"
— because in a PR they land in the same commit, get reviewed together, and
get talked about as a single unit of work. In production they are never one
lever. The schema migration runs as its own step (a CI job, a manual
`flyway migrate`, a Terraform apply) with its own start time and its own
duration. The code deploy runs as its own step (a rolling restart, a canary
ramp, an app-store review) with its own start time and its own duration.
Nothing forces these two timelines to start or finish together, and at any
real scale — more than one pod, more than one region, more than one client
version in the wild — they *can't* finish together, because "finish" for a
rolling deploy means "every last instance, including the one that
autoscaling spun up from a stale image thirty seconds ago, is now running new
code," and that is not a single instant.

So the question this lesson answers is not "how do I make deploy and migrate
atomic" — you can't, and chasing that is how you end up doing 2am maintenance
windows forever. The question is: **given that old code and new code will
both run against whatever schema exists at that moment, and old schema and
new schema will both be hit by whatever code exists at that moment, which of
the four combinations are you willing to guarantee work, and which have you
just never checked?**

That's the whole lesson. Everything below — the workflow, the artifact, the
pitfalls — is about making that check explicit instead of accidental.

## What's actually happening

**Why the two axes drift apart in practice.** A rolling deploy to even a
small fleet takes minutes: Kubernetes drains and replaces pods a few at a
time, a canary sits at 5% traffic for twenty minutes before promotion, a
blue/green swap still leaves the "blue" environment serving *something*
until DNS/load-balancer weights fully shift. During that window, both code
versions are live simultaneously and both are hitting the same database.
Migrations have their own independent timeline: a metadata-only
`ADD COLUMN ... NULL` finishes in milliseconds (see L02), while a backfill of
a 200M-row table, throttled to avoid saturating I/O, takes hours or days and
is *itself* a gradual process — some rows have the new column populated,
some don't, for the entire duration (see L06).

**Where "old code" actually keeps running longer than you think:**

- **Rolling/canary pods** — the obvious case, minutes to tens of minutes.
- **Autoscaling groups** — a traffic spike after your deploy "finished" can
  launch a fresh instance from a launch template or AMI baked *before* the
  deploy, resurrecting old code hours later.
- **Background workers and cron jobs** — often deployed on a separate,
  slower cadence than the request-serving fleet.
- **Read replicas** — can lag behind primary DDL replication, serving
  old-schema reads even after the primary reports the migration complete.
- **Multi-region deployments** — region B may not get the migration or the
  code for minutes to hours after region A.
- **Long-lived external clients** — mobile apps, third-party API
  integrations, cached SDKs. You don't control when these update, so this
  version of "old code" can mean a release from a year ago, not a minute ago.

**Naming the axes.** Borrowing vocabulary from Kubernetes API versioning and
event-schema design: code must be compatible with the schema one step behind
it and one step ahead of it — this is **N-1 / N+1 compatibility**.
Concretely:

- **N+1 compatibility** (old code, new schema): if the schema has already
  migrated forward but some instances are still running the previous code
  version, those old instances must not break.
- **N-1 compatibility** (new code, old schema): if new code has started
  rolling out before the migration has finished everywhere — a lagging
  replica, an un-migrated region, a rollback that reverted code but not
  schema — that new code must not break either.

Code written to satisfy both is what this guide calls **dual-schema-tolerant
code**: it doesn't assume a single schema shape. It reads defensively (falls
back when a new column is absent or null), writes redundantly during the
transition (dual-writes to both the old and new representation), and is
gated so the *reliance* on the new shape can be turned on independently of
the *deploy* of the code that knows about it — a feature flag, not a code
branch.

**Deploy-migrate decoupling** is the design discipline of splitting every
schema-affecting change into steps that are each safe in isolation, in
*either* arrival order, for the entire overlap window — rather than
designing one atomic "the change" and hoping the rollout finishes before
anyone notices the middle.

## The workflow

1. **Name the end state, then work backward to an additive first step.**
   What should the schema and code look like when this is fully done? Now
   ask: what's the smallest schema change that gets you partway there
   *without requiring any code to understand it yet*? That's your expand
   step (full multi-release pattern in L05) — this lesson proves that one
   step is safe to decouple, not the whole arc.

   Not every change type is equally additive by default — classify before
   you write the migration:

   | Change type | Additive by default? | Why |
   |---|---|---|
   | Add nullable column | Yes | Old code never selects it; invisible to N-1 |
   | Add column with server default | Usually (engine-dependent, see L02) | Old code still ignores it; watch for full-table rewrite on older engines |
   | Add new table | Yes | Nothing references it until code does |
   | Add index | Yes (if built online/concurrently) | Doesn't change any query's result shape |
   | Rename column/table | **No** | Old code's queries reference the old name and hard-fail the instant it's gone |
   | Change column type | **No**, usually | Old code may send/expect the old representation (string vs int, precision) |
   | Add `NOT NULL` constraint | **No**, until backfilled | Old code's inserts that omit the column now fail |
   | Drop column/table | **No** | This is a *contract* step — only safe after N-1 code no longer references it (L05) |

   Anything in the "No" rows needs an expand-first rewrite before it's safe
   to decouple: add-then-migrate-then-remove, never a single in-place edit.

2. **Write the code change to tolerate the schema both before and after that
   step**, gated by something you can flip without a deploy (env var,
   feature flag, config table). Reads use a fallback/coalesce; writes go to
   both the old and new shape if both still exist.
3. **Enumerate the four combinations explicitly** — old-code×old-schema,
   old-code×new-schema, new-code×old-schema, new-code×new-schema — and for
   each, write down what actually happens when that combination hits the
   database. Don't skip the two "crossed" cells; they're the ones nobody
   tests by default because in a passing CI run and a local dev environment,
   code and schema are always in lockstep.
4. **Fix any cell that fails** by either changing the code (broaden the
   tolerance) or changing the migration (make it more additive, split it
   further) until all four pass, or until you've established a hard
   ordering constraint you can enforce mechanically (e.g., "migration must
   be confirmed complete before deploy starts" as a CI gate, not a hope).
5. **Sequence the release**: run the migration, confirm it (query the
   schema, don't assume the job's exit code is enough), *then* start the
   code deploy. Never merge the two into a single deploy step that a
   rollback would try to undo as one unit — code rollback and schema
   rollback need to be independently safe, which is exactly what your
   matrix just proved or disproved.
6. **Roll the code out fully and verify old code is actually gone** before
   you rely on the new schema being universally understood — check deploy
   status *and* a runtime signal (see Pitfalls: version tagging), not just
   "the deploy pipeline said 100%."
7. **Only after that** is it safe to schedule the destructive follow-up
   (dropping the old column, tightening a constraint) — that's a new,
   separate deploy/migrate pair with its own matrix, covered in L05.

## Produce the artifact

**The real change:** an auth service backed by Postgres has a `users` table
with an `email` column used for login. Product wants to rename it to
`email_address` to match a new naming convention used elsewhere. The service
runs as a fleet of pods behind a load balancer with a rolling deploy (10%
canary, ramping to 100% over ~30 minutes); the schema migration runs as a
separate CI step that must complete before the deploy job is allowed to
start.

**Attempt 1 — the naive rename (what most people try first):**

```sql
-- one-shot migration, no expand/contract
ALTER TABLE users RENAME COLUMN email TO email_address;
```

```sql
-- new code, deployed after the migration
SELECT email_address FROM users WHERE id = $1;
INSERT INTO users (email_address, ...) VALUES ($1, ...);
```

| | **old schema** (`email`) | **new schema** (`email_address`) |
|---|---|---|
| **old code** (reads/writes `email`) | PASS — baseline, both agree | **FAIL** — `column "email" does not exist`. Every old-code pod still running during the rolling deploy hits this on every login and every write, from the moment the migration commits until the last old pod is replaced. |
| **new code** (reads/writes `email_address`) | **FAIL** — `column "email_address" does not exist`. Hits if the deploy pipeline races ahead of the migration, or a rollback reverts code while the migration has already run forward, or a replica/region hasn't applied it yet. | PASS — the intended end state |

**Verdict: 2 of 4 cells fail, in both directions.** There is no ordering of
"migrate then deploy" or "deploy then migrate" that avoids an outage window
— the two failing cells sit on opposite sides of whichever order you pick.
A plain `RENAME COLUMN` is fundamentally incompatible with a rolling
deploy, independent of how careful your release process is.

```mermaid
sequenceDiagram
    participant Old as Old-code Pod
    participant DB as orders table
    participant Mig as Migration Job
    participant New as New-code Pod

    Old->>DB: SELECT email FROM orders
    DB-->>Old: OK
    Mig->>DB: ALTER TABLE orders RENAME COLUMN email TO email_address
    Note over DB: Rename commits instantly, no rewrite
    Old->>DB: SELECT email FROM orders
    DB-->>Old: ERROR, column "email" does not exist
    New->>DB: SELECT email_address FROM orders
    DB-->>New: OK
```
*Old-code pods keep querying the renamed column for the rest of the rollout window, failing every request until they're replaced.*

**Attempt 2 — expand step with dual-schema-tolerant code:**

```sql
-- migration: purely additive, nullable, no code needs to know about it yet
ALTER TABLE users ADD COLUMN email_address text;
```

```sql
-- new code: reads with fallback, writes to both columns
SELECT COALESCE(email_address, email) AS email FROM users WHERE id = $1;
INSERT INTO users (email, email_address, ...) VALUES ($1, $1, ...);
UPDATE users SET email = $1, email_address = $1 WHERE id = $2;
```

| | **old schema** (`email` only) | **new schema** (`email` + `email_address`) |
|---|---|---|
| **old code** (only knows `email`) | PASS — baseline | **PASS** — old code's queries never reference `email_address`; the new nullable column is simply invisible to it. Adding a column doesn't break code that doesn't select it. |
| **new code** (dual-writes both, coalesce-reads) | **FAIL** — `INSERT ... (email, email_address, ...)` fails because `email_address` doesn't exist yet. Only reachable if the code deploy starts before the migration is confirmed done. | PASS — dual write succeeds; coalesce read works for both backfilled and not-yet-backfilled rows |

**Verdict: 3 of 4 cells pass.** The one remaining failure is a single,
one-directional ordering constraint — new code must never reach the database
before the migration commits — and that's something you enforce
mechanically with a CI gate ("deploy job depends on migration job success"),
not something you have to hope the rollout timing accidentally avoids.
That's the measurable improvement an expand-only, dual-tolerant step buys
you over a naive in-place change: it collapses an unenforceable *timing*
problem into an enforceable *ordering* dependency.

**Build your own matrix before you ship:** write the actual query/DDL for
each cell, run it (or trace it) against each schema state, and mark
PASS/FAIL for real — not from intuition. If any cell fails for a reason
other than "new code before migration commits," your migration isn't
additive enough yet; split it further using the change-type table above.

## Pitfalls

| Failure mode | What it looks like | Why it happens |
|---|---|---|
| Same-PR, same-instant assumption | "The migration and the code shipped together, so they're safe together" | Different pipelines, different durations — merging in one PR doesn't merge the runtime timelines |
| Untested rollback cell | Rolling back code after the schema already migrated forward causes new failures | Everyone tests forward (old→new); almost nobody tests new-schema × old-code until an incident forces it |
| Long-lived clients outside your control | A mobile app or third-party integration breaks weeks after your "30-minute" rollout window closed | The real N-1 window is however long it takes every client to update, not your deploy pipeline's duration |
| Autoscaling resurrects old code | A fresh instance from a stale launch template/AMI appears hours after the deploy reports 100% | "Deploy finished" per your CD tool and "no old code is running" are different, unverified claims |
| Replica lag hides schema state | New code reads from a replica that hasn't applied the DDL yet, even though the primary and migration job both report success | DDL replication lag isn't surfaced by a green migration job |
| Stale queued messages | A job enqueued by old code is processed by new code (or vice versa) and the payload shape doesn't match | The same compatibility problem, just in a message schema instead of a table schema — version payloads the same way |
| ORM/connection-pool schema caching | A long-running process holds a schema reflection cached from before a later migration ran, and generates wrong SQL | Some ORMs introspect the schema once at boot instead of per-query; test this cell with a process alive across the migration boundary, not just fresh restarts |
| Skipping the backfill-complete gate | The old column gets dropped before every row is backfilled and every write path confirmed dual-writing | Racing straight to contract without the L06 backfill-complete signal is the single most common source of incidents in this pattern |
| Silent-wrong graded as PASS | A fallback read returns `NULL` instead of erroring, and a smoke test calls that a pass | Mark a cell FAIL if it produces *incorrect* results, not only if it throws — a quiet wrong answer is worse than a loud error |

## Terms used

- **deploy-migrate-decoupling** — treating code deployment and schema
  migration as two independent processes with independent timelines, rather
  than one atomic release, and designing so any interleaving of their
  completion order is safe.
- **N-1 / N+1 compatibility** — the requirement that new code work against
  the previous (N-1) schema state, and that old code (from the previous
  deploy, still running during rollout) work against the new (N+1) schema
  state, for the full duration both can coexist in production.
- **dual-schema-tolerant code** — application code written to operate
  correctly against more than one schema shape at once: defensive/fallback
  reads, redundant/dual writes, and reliance on a new shape gated by a flag
  independent of the code deploy itself.
- **expand step** — an additive-only schema change (new nullable column, new
  table, new index) that requires no code to understand it yet and is
  therefore invisible to old code; see L05 for the full expand-contract arc.
- **rolling deploy / canary** — a deploy strategy that replaces or
  introduces new-code instances gradually rather than all at once,
  guaranteeing an overlap window where both code versions are live.
- **feature flag gating** — flipping behavior (e.g., "start reading from the
  new column") via configuration rather than a code deploy, so reliance on a
  schema change can be turned on/off independently of, and faster than, a
  redeploy.
- **compatibility matrix** — the 2×2 (or larger, for multi-step migrations)
  table of {old, new} code crossed with {old, new} schema, with each cell
  marked for what actually happens, used to prove a change is safe to
  decouple before shipping it.

## Going deeper

Sibling lessons: L03
[Writing Migrations You Can Actually Undo](./L03-writing-migrations-you-can-undo.md)
— the rollback cell in this lesson's matrix depends on migrations being
reversible in the first place. L05
[The Expand-Contract Pattern](./L05-the-expand-contract-pattern.md) — takes
the expand step proven safe here and carries it through backfill and the
destructive contract phase. L06
[Backfills: Moving Data Without Melting the Database](./L06-backfills-moving-data-safely.md)
— the batched job that closes the gap between "column exists" and "column is
reliably populated" in the dual-write window. L09
[The Cutover: Dual Writes, Shadow Reads, and the Flip](./L09-the-cutover-dual-writes-shadow-reads.md)
— goes deep on the dual-write/shadow-read mechanics only sketched here. L10
[The Architect: Governing Migrations Across an Org](./L10-governing-migrations-across-an-org.md)
— makes this matrix a mandatory checklist item in review, org-wide.

Corpus guides: [[../release-management/_index.md]] for rolling-deploy and
canary mechanics in depth; [[../cicd-pipelines/_index.md]] for wiring the
"migration must confirm before deploy starts" gate into your pipeline;
[[../backend-architecture-patterns/_index.md]] for feature-flag and
dual-write patterns as general architecture tools, not just migration tools;
[[../distributed-systems/_index.md]] for why "atomic multi-node rollout" is
a fundamentally unavailable guarantee, not a tooling gap;
[[../incident-response/_index.md]] for what to do when you discover a
failing cell in production instead of in review.
