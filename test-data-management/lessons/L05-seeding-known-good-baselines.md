# L05 — Seeding Known-Good Baselines

## Intuition

Picture three people staring at the same bug report on the same morning: an engineer running the app on their laptop, a CI job running the test suite on a fresh container, and a sales engineer clicking through a demo on staging before a call. If all three see different data — different user counts, different order histories, different "admin" account that may or may not exist — every conversation about the bug starts with ten minutes of "wait, what do you see on your end?" before anyone can even agree on what's broken.

A seed script is the fix for that. It's a program that stands up the *same* known state, from scratch, every single time, in any of those three places. Not "roughly the same." Not "similar enough." The same — same organizations, same user emails, same order totals, same edge cases baked in on purpose (a suspended user, a refunded order, an org with zero projects). Everyone who has ever run the seed script can reason about the data without opening a database client first, because the data is documented and guaranteed.

This is different from what most engineers reach for by default, which is "just point it at prod's staging replica" or "just click around in the app until it looks populated." Both of those give you data, but neither gives you a *contract*. The seed script's whole value is that it's a contract: run this, get this. That's what makes it safe to build tests on top of, demo on top of, and onboard new engineers on top of.

## What's actually happening

Two properties do all the work here, and they're easy to say and surprisingly easy to violate in practice.

**Deterministic** means the same run produces the same output every time, on every machine. No `Date.now()` baked into a "created 3 days ago" field unless it's derived from a fixed anchor date. No unseeded `Math.random()` or `faker.name()` calls that produce different names on every run. No reliance on auto-increment IDs that happen to start at 1 today but might start at 47 tomorrow because someone ran the script twice. Determinism is what lets a test assert `expect(user.email).toBe('admin@acme.test')` instead of `expect(user.email).toContain('@acme.test')`.

**Idempotent** means running the script twice (or ten times) leaves the database in the exact same state as running it once — it does not error out on duplicate keys, and it does not silently double the row count. This is the property people get wrong most often, because the naive version of a seed script is a pile of `INSERT` statements, and a pile of `INSERT` statements is idempotent exactly zero times. The second run either crashes on a unique-constraint violation or, worse, if constraints are loose, quietly creates a second "Acme Corp" with a different ID than the first, and now half your seeded relationships point at the wrong one.

Getting both properties requires a **stable natural key** for every seeded row — something business-meaningful and unique that doesn't change between runs, like an email address, an org slug, or a fixed UUID you hardcode in the seed file itself. You never seed by "create a new row" (`INSERT`); you seed by "make sure this row, identified by its natural key, looks like this" (`UPSERT`). The database's own auto-increment surrogate ID becomes an implementation detail nobody's seed logic should ever hardcode or depend on across runs.

The other thing "actually happening" here is a graph problem, not a list problem. Seed data is not five independent tables you can populate in any order — it's a dependency graph. Organizations must exist before users that belong to them. Users must exist before projects they own. Projects must exist before tasks assigned within them. If you write your seed rows in the wrong order, you get foreign-key violations, or worse, a database that lets you insert an orphaned row because the FK isn't enforced and now you have silently broken referential integrity that nobody notices until a query does an inner join and returns fewer rows than expected. Seeding is topological sort with side effects.

```mermaid
flowchart TD
    Org["Organization<br/>(slug)"] --> User["User<br/>(email, org_id)"]
    Org --> Project["Project<br/>(org_slug, project_slug)"]
    User --> Task["Task<br/>(project_id, title, assignee_id)"]
    Project --> Task
```
*Parents must exist before the children that reference them — the seed script's function-call order has to match this graph.*

### Seed vs. fixture — the distinction that gets muddled

This is worth being precise about, because "just use fixtures for everything" is a common and costly shortcut.

| | Seed data | Fixture data |
|---|---|---|
| **Scope** | The whole known-state world: every entity a dev/demo/CI environment needs to feel "real" | One scenario for one test, or a small family of tests |
| **Owner** | The platform/environment — a shared, documented contract | The test file — local, disposable, owned by whoever wrote the test |
| **Lifetime** | Persists across a session (you seed once, then poke around or run many tests against it) | Created and torn down per test, or per test file (see L03/L04) |
| **Change frequency** | Deliberately slow-moving — changing it breaks everyone's mental model | Changes freely with the test that owns it |
| **Failure mode if conflated** | Tests start asserting on rows they don't own, and break when someone else's PR tweaks the "shared" seed | Every test re-invents its own mini-org/mini-user, and nobody has a stable environment to demo against |

The rule of thumb: if a piece of data needs to be *discoverable and stable* for a human clicking through a UI or for many unrelated tests to reference by name, it's seed data. If a piece of data exists to make one specific test's assertion true, it's a fixture (see L02) and it belongs inline in that test or its factory call, not in the shared seed script. A seed script that has crept full of one-off rows added by individual PRs to make individual tests pass is the single most common way this discipline rots — every add makes the "known state" larger and less known.

## The workflow

1. **Write the contract before the code.** Decide, in a short markdown doc, exactly what the baseline contains: entity counts, the specific personas and their properties, and the deliberate edge cases. This document is not optional — it's the thing that makes the seed trustworthy. Nobody should have to read the seed script to know "is there a suspended user in here?"

2. **Model the dependency graph.** List every entity type you're seeding and its foreign-key dependencies. Order your seed functions to match: orgs → users → memberships → projects → tasks. If the graph has a cycle (rare, but e.g. a "created by" self-reference on org for its own founder), seed the row with nullable FKs first, then backfill in a second pass.

3. **Give every row a natural key.** Pick something stable and human-legible: `slug` for orgs, `email` for users, `(org_slug, project_slug)` composite for projects. Never key seed logic off an auto-increment `id`.

4. **Write upserts, not inserts.** Every write is "find-by-natural-key, then create-or-update." This is what buys idempotency. Wrap the whole run in a transaction so a failure partway through doesn't leave a half-seeded, inconsistent database.

5. **Parameterize by environment, don't fork the logic.** Local dev, CI, and demo/staging should run the *same* seed function. The only thing that differs is scale (CI might want a stripped-down "smoke" subset for speed) and destination (a `DATABASE_URL` env var), never the shape of the data. If CI's data and demo's data are structurally different, you've lost the entire point — bugs that show up in one won't reproduce in the other.

6. **Wire it into the places people actually run things.** `package.json` script (`npm run seed`), a CI step that runs before the test suite, and a documented one-liner in the README for local onboarding. If seeding requires tribal knowledge to invoke, it will be invoked inconsistently, which is the exact failure mode this lesson exists to prevent.

7. **Guard against pointing it at the wrong place.** A script this powerful (it can be run with a delete-then-recreate strategy for some entities) needs a cheap safety check — refuse to run if `NODE_ENV=production` or if the connection string doesn't match an allowlisted pattern for `*_dev` / `*_test` / `*_demo` databases.

8. **Verify, don't assume.** After seeding, run an assertion pass — row counts match the contract, no orphaned foreign keys, the specific personas exist with the specific properties the doc promises. Fold this into CI as a real check, not a manual eyeball.

## Produce the artifact

**The contract** (`seed/CONTRACT.md`) — the human-readable promise:

```markdown
# Seed Baseline Contract

Running `npm run seed` against any environment produces exactly:

- 3 organizations: `acme` (active), `initech` (active, zero projects — edge case),
  `globex` (suspended — edge case)
- 6 users:
  - `owner@acme.test`   — org owner on `acme`, verified email
  - `member@acme.test`  — regular member on `acme`
  - `suspended@acme.test` — member on `acme`, status=suspended (edge case)
  - `owner@initech.test` — org owner on `initech`, no projects yet
  - `owner@globex.test`  — org owner on suspended `globex`
  - `admin@platform.test` — platform-level superadmin, no org membership
- 4 projects, all under `acme`: `website-redesign`, `mobile-app`,
  `internal-tools`, `archived-project` (status=archived — edge case)
- 12 tasks distributed across the 3 non-archived acme projects, including
  1 task with no assignee (edge case) and 1 overdue task (due_date in the past)

All emails use the `.test` TLD (RFC 2606) — never a real deliverable domain.
Re-running the seed is safe and produces identical state (idempotent).
```

**The script** (`seed/seed.ts`), upsert-based, ordered by the dependency graph, keyed by natural keys:

```ts
import { PrismaClient } from '@prisma/client';

const db = new PrismaClient();

// Refuse to run against anything that isn't explicitly a dev/test/demo db.
function assertSafeTarget() {
  const url = process.env.DATABASE_URL ?? '';
  if (!/\/(\w+_)?(dev|test|demo)\b/.test(url)) {
    throw new Error(`Refusing to seed: DATABASE_URL does not look like a dev/test/demo db: ${url}`);
  }
}

// Fixed anchor date so "days ago" math is deterministic across runs and machines.
const ANCHOR = new Date('2026-01-15T00:00:00Z');
const daysFrom = (n: number) => new Date(ANCHOR.getTime() + n * 86_400_000);

async function seedOrgs() {
  const orgs = [
    { slug: 'acme',    name: 'Acme Corp',   status: 'active' },
    { slug: 'initech', name: 'Initech',     status: 'active' },
    { slug: 'globex',  name: 'Globex Corp', status: 'suspended' },
  ];
  for (const org of orgs) {
    await db.organization.upsert({
      where: { slug: org.slug },          // natural key, not id
      update: { name: org.name, status: org.status },
      create: org,
    });
  }
}

async function seedUsers() {
  const acme = await db.organization.findUniqueOrThrow({ where: { slug: 'acme' } });
  const initech = await db.organization.findUniqueOrThrow({ where: { slug: 'initech' } });
  const globex = await db.organization.findUniqueOrThrow({ where: { slug: 'globex' } });

  const users = [
    { email: 'owner@acme.test',     orgId: acme.id,    role: 'owner',  status: 'active' },
    { email: 'member@acme.test',    orgId: acme.id,    role: 'member', status: 'active' },
    { email: 'suspended@acme.test', orgId: acme.id,    role: 'member', status: 'suspended' },
    { email: 'owner@initech.test',  orgId: initech.id, role: 'owner',  status: 'active' },
    { email: 'owner@globex.test',   orgId: globex.id,  role: 'owner',  status: 'active' },
    { email: 'admin@platform.test', orgId: null,        role: 'superadmin', status: 'active' },
  ];
  for (const u of users) {
    await db.user.upsert({
      where: { email: u.email },        // natural key
      update: { orgId: u.orgId, role: u.role, status: u.status },
      create: u,
    });
  }
}

async function seedProjectsAndTasks() {
  const acme = await db.organization.findUniqueOrThrow({ where: { slug: 'acme' } });

  const projects = [
    { slug: 'website-redesign', orgId: acme.id, status: 'active' },
    { slug: 'mobile-app',       orgId: acme.id, status: 'active' },
    { slug: 'internal-tools',   orgId: acme.id, status: 'active' },
    { slug: 'archived-project', orgId: acme.id, status: 'archived' },
  ];
  for (const p of projects) {
    await db.project.upsert({
      where: { orgId_slug: { orgId: p.orgId, slug: p.slug } }, // composite natural key
      update: { status: p.status },
      create: p,
    });
  }

  const member = await db.user.findUniqueOrThrow({ where: { email: 'member@acme.test' } });
  const websiteProject = await db.project.findUniqueOrThrow({
    where: { orgId_slug: { orgId: acme.id, slug: 'website-redesign' } },
  });

  await db.task.upsert({
    where: { projectId_title: { projectId: websiteProject.id, title: 'Overdue: fix header layout' } },
    update: { dueDate: daysFrom(-10), assigneeId: member.id },
    create: {
      projectId: websiteProject.id,
      title: 'Overdue: fix header layout',
      dueDate: daysFrom(-10),
      assigneeId: member.id,
    },
  });
  await db.task.upsert({
    where: { projectId_title: { projectId: websiteProject.id, title: 'Unassigned: audit color contrast' } },
    update: { assigneeId: null },
    create: { projectId: websiteProject.id, title: 'Unassigned: audit color contrast', assigneeId: null },
  });
  // ...remaining 10 tasks, same upsert pattern, omitted for brevity
}

async function main() {
  assertSafeTarget();
  await db.$transaction(async () => {
    await seedOrgs();          // 1. no dependencies
    await seedUsers();         // 2. depends on orgs
    await seedProjectsAndTasks(); // 3. depends on orgs + users
  });
  console.log('Seed complete: known-good baseline established.');
}

main()
  .catch((e) => { console.error(e); process.exit(1); })
  .finally(() => db.$disconnect());
```

`package.json`:

```json
{
  "scripts": {
    "seed": "ts-node seed/seed.ts",
    "seed:verify": "ts-node seed/verify.ts"
  }
}
```

CI step (runs the same script, no fork in logic):

```yaml
- name: Seed known-good baseline
  run: npm run seed
  env:
    DATABASE_URL: postgres://test:test@localhost:5432/app_test
- name: Verify seed contract
  run: npm run seed:verify
```

`seed/verify.ts` is a short script that asserts the contract holds — counts match, the specific personas exist, no task references an assignee that isn't in the db — and exits non-zero if not. That turns the markdown contract from documentation into an enforced invariant.

## Pitfalls

- **Plain `INSERT` instead of `upsert`.** Works once, then explodes on unique-constraint violation the second time anyone runs it — including CI on a re-triggered job.
- **Keying off auto-increment IDs.** Hardcoding `orgId: 1` in seed code works until seed order changes or a migration resets the sequence, and then every downstream row points at the wrong org silently (if FKs aren't validated) or loudly (if they are). Always resolve by natural key at seed time.
- **Non-deterministic values.** `faker.person.fullName()` or `new Date()` without a fixed seed/anchor means two runs of "the same" seed produce different data, which breaks any test or demo script that asserts on specific values.
- **Wrong dependency order.** Seeding tasks before the project they belong to exists throws an FK violation; seeding users before orgs does the same. Get the topological order right and keep it explicit in the script (numbered comments help future editors).
- **Letting fixtures leak into the shared seed.** A dev adds "just one more test user" to the shared seed script to make their PR's test pass. Multiply by fifty PRs and the "known-good baseline" is now three hundred rows nobody can explain, and unrelated tests start colliding on data they didn't know existed. Keep test-specific data in fixtures/factories (L02), not the seed.
- **Seed and schema drifting apart.** A migration adds a `NOT NULL` column; the seed script wasn't updated and now fails, or worse, succeeds by inserting nulls the ORM silently defaults, producing seed rows that violate the intent of the new column.
- **No safety rail on target database.** A seed script that includes any destructive step (truncate-then-seed, delete-by-natural-key-then-recreate) and can be pointed at a prod connection string by a stray env var is a production incident waiting to happen. Always assert the target looks like dev/test/demo before writing.
- **Treating "seeded" and "verified" as the same thing.** The script exiting 0 only means no exception was thrown, not that the data matches the documented contract. Without a verify step, a subtle bug (wrong count, missing edge case) sits undetected until a human notices the demo looks off.
- **Time-relative data going stale.** "Task due yesterday" seeded with `new Date() - 1 day` was true the day it was written and false forever after in CI logs, screenshots, and bug reports that reference it. Anchor to a fixed date and compute offsets from that anchor (see the `daysFrom` helper above), and if the application logic itself cares about "real now" vs. seeded dates, be explicit about which one a given test needs.
- **Demo/staging drifting from what CI seeds.** If someone hand-edits data in the demo environment "just for this one sales call" and never runs the seed script again, the demo silently diverges from the contract, and the next re-seed (or the next engineer who assumes the contract holds) gets a nasty surprise. Re-seeding should be routine, not scary — which is only possible if idempotency is actually solid.

## Terms used

- **Seed script** — a program that populates an environment (local, CI, demo) with a complete, documented baseline dataset representing a "known world," as opposed to test-specific data for a single scenario.
- **Idempotent** — running the operation multiple times produces the same end state as running it once; no duplicate rows, no errors on re-run.
- **Deterministic** — given the same inputs, always produces the same outputs; no reliance on wall-clock time, unseeded randomness, or execution order to determine values.
- **Upsert** — "update if exists, insert if not," keyed by a natural key; the mechanism that makes seed writes idempotent.
- **Natural key** — a stable, business-meaningful identifier (email, slug, composite of both) used to identify a row across runs, as opposed to a database-generated surrogate ID that can differ run to run.
- **Referential integrity** — the guarantee that foreign-key references point at rows that actually exist; seed scripts must respect entity dependency order to avoid violating it.
- **Fixture** — test-scoped data created (and usually torn down) for one test or a small family of tests, owned by that test rather than shared across the environment (see L02).
- **Known-good baseline** — the specific, documented dataset a seed script guarantees to produce; the "contract" referenced throughout this lesson.
- **Hermetic** — a test or environment that depends only on what it explicitly sets up, with no reliance on ambient/leftover state (see L03); a solid seed baseline is one input to hermetic environments, not a substitute for hermetic tests.

## Going deeper

- L01 [Test Data as a Controlled Variable](./L01-test-data-as-a-controlled-variable.md) — why seed data must be as deliberate as production code, not an afterthought.
- L02 [Factories, Builders, and a Shared Test-Data Toolkit](./L02-factories-builders-shared-toolkit.md) — where fixture-scoped data belongs when it shouldn't live in the shared seed.
- L03 [Hermetic Tests and the Isolation Contract](./L03-hermetic-tests-isolation-contract.md) — why a shared seed baseline is not a substitute for per-test isolation.
- L04 [Resetting Database State Between Tests](./L04-resetting-database-state-between-tests.md) — the reset strategies that typically run *after* a seed has established the starting baseline.
- L06 [Synthetic Data at Scale](./L06-synthetic-data-at-scale.md) — when a dozen seeded rows isn't enough and you need thousands with realistic shape.
- L09 [Test Data Across Environments](./L09-test-data-across-environments.md) — keeping the seed contract from drifting between local, CI, and demo/staging over time.
- Existing corpus: [environments](../../environments/_index.md) — how environment parity concerns interact with what gets seeded where.
- Existing corpus: [relational-databases](../../relational-databases/_index.md) and [data-modeling](../../data-modeling/_index.md) — the FK/schema fundamentals that referential integrity in seed data rests on.
- Existing corpus: [testing-in-ci](../../testing-in-ci/_index.md) — wiring the seed step into pipeline stages correctly.
- Existing corpus: [design-docs-adrs](../../design-docs-adrs/_index.md) — the contract doc pattern used above is a lightweight ADR-style artifact worth formalizing for larger baselines.
