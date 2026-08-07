# L01 — Test Data as a Controlled Variable

## Intuition

Picture two engineers debugging the same failing test. The first spends forty minutes stepping through business logic, adding breakpoints, second-guessing the algorithm — before discovering the fixture has a `user.created_at` timestamp from 2019, and a `WHERE created_at > NOW() - INTERVAL '30 days'` clause in the code quietly filters the user out. The second engineer, five minutes in, asks "what does the input actually look like right now?" and finds the same thing immediately.

The difference isn't skill. It's a habit of suspicion: **when a test fails or flakes, the data going in is a first-class suspect, not scenery.** Most engineers reflexively debug the code under test and only check the data as a last resort, after logic, after mocks, after "maybe it's a race condition." That ordering is backwards for a huge fraction of real failures.

Think of a science experiment. If you're testing whether a fertilizer works, you don't grow one plant in random soil you found outside and call the result meaningful — you control the soil, the water, the light, and vary only the fertilizer. Test data is the soil. If it's uncontrolled — pulled from a shared staging DB that other people mutate, generated with `Faker` without a fixed seed, copied from "whatever `.env` had at hand" — then your test isn't measuring your code anymore. It's measuring your code *plus* whatever the data happened to be *this run*. You've broken the experiment without realizing you were running one.

The reframe this lesson wants to install: **every test has an implicit hypothesis of the form "given data shaped like X, the system does Y."** If X isn't pinned down — isn't controlled, versioned, and legible — then a red test tells you almost nothing. It could be a real regression in Y. It could be a change in X. It could be an interaction between two tests fighting over the same row. Until you know which, you don't have a bug report, you have a mystery.

## What's actually happening

### Two failure populations that look identical

When a test goes red, there are two very different underlying causes, and CI output doesn't distinguish them:

- **Code-caused failure**: the production logic actually changed behavior in a way that violates the test's expectation. This is the failure you want — it's the entire point of writing tests.
- **Data-caused failure**: the logic under test is unchanged and correct, but the *data feeding the test* changed, was missing, arrived in a different order, leaked from another test, or drifted from what the assertions assumed.

A stack trace doesn't say "this is a data problem." An assertion diff doesn't say it either — `expected 3, got 2` looks the same whether the code under test dropped a row or a fixture lost a row. The only way to tell them apart is to already know, with confidence, what the input data was supposed to be. That confidence is exactly what "test data as a controlled variable" buys you.

Here's the tell: data-caused failures cluster around a small set of symptoms once you know to look for them.

| Symptom | Usual root cause |
|---|---|
| Test passes alone, fails in the full suite | Shared mutable fixture/table; test B's data collided with test A's |
| Test passes locally, fails in CI (or vice versa) | Environment-specific seed data, timezone/locale defaults, or a real DB with drift vs. an in-memory one |
| Test fails only on Mondays / after the 1st of the month / near midnight UTC | Data built relative to `now()` with no frozen clock, hitting a date boundary |
| Test fails intermittently with no code change | Non-deterministic generator (unseeded random, real UUID/timestamp in assertions), or ordering-dependent DB state |
| Test fails only when run after test X, never before it | Missing teardown; X's rows are still in the table when this test queries "all users" |
| New team member's tests fail on their machine only | Local DB seeded manually, months out of sync with the committed seed script |

If a failure matches one of these shapes, the first move is not "read the diff more carefully." It's "print/log the actual data the test received, right now, in this run" — and compare it to what you assumed. This is the single highest-leverage debugging habit this lesson teaches: **before debugging the code, dump the data.**

### Why data bugs disguise themselves as code bugs

Three properties of test data make it a natural hiding place for bugs:

1. **It's usually invisible in the diff.** A PR that changes application code shows up in `git diff`. A PR that silently changes what a fixture returns — because someone edited a shared factory default, or a migration added a new NOT NULL column with a generated default — often doesn't show up anywhere reviewers look.
2. **It's often shared across many tests.** A single `users` fixture file, a single seed script, a single "the demo org" row in a shared DB — one edit to that data ripples into dozens of unrelated tests, each of which looks like it independently broke.
3. **It's rarely versioned with the same rigor as code.** Code goes through review, is diffable, is typed, has a compiler or linter watching it. Test data frequently lives as ad hoc SQL someone ran once, a CSV nobody remembers the provenance of, or object literals copy-pasted and mutated in place across fifty test files. There's no single source of truth to point at and say "this is what the data contract is."

Put together: code bugs get caught by code review and diffs; data bugs sail through both, because nobody was looking at the data as an artifact with its own correctness properties.

### A worked example: the same red test, two different roots

Say a discount-pricing test starts failing in CI:

```ts
test("applies 10% loyalty discount for members older than 1 year", () => {
  const member = {
    id: "m_1",
    joinedAt: "2024-06-15T00:00:00Z",
    tier: "loyal",
  };
  const price = applyDiscount(member, 100);
  expect(price).toBe(90);
});
```

`expected 90, got 100` — the discount didn't apply. There are two candidate explanations, and the failure looks identical either way:

- **Code-caused**: someone touched `applyDiscount` and it now requires `tier === "gold"` instead of `"loyal"` — a real regression (or an intentional change the test hasn't caught up to).
- **Data-caused**: the test suite runs with a frozen clock set to `2025-06-20`, so `joinedAt` was "more than a year ago" when the test was written. Someone later changed the global test clock config to `2025-06-10` for an unrelated reason, and now the member is 4 days *short* of a year — the code never changed at all.

The fix path diverges completely depending on which it is. Debugging `applyDiscount`'s logic when the real problem is a shared clock config wastes time and, worse, can lead to "fixing" the function to match the accidental data (`>= 360 days` instead of `>= 365`), which quietly breaks the real business rule to make a red test go green. The five-minute version of this diagnosis: log `member.joinedAt` and the value `Date.now()` resolves to *inside the test*, compare the delta to 365 days by hand, and you know which bucket you're in before touching `applyDiscount.ts` at all. That's the "dump the data before debugging the code" habit paying for itself concretely.

### The data-construction spectrum (overview — depth in L02+)

Not all test data is built the same way, and the four common approaches sit on a spectrum from "fastest to write, worst to maintain" to "slowest to set up, best to maintain." This lesson only needs you to recognize the rungs; L02 goes deep on choosing and building them.

1. **Inline literals** — a JSON blob or object literal typed directly into the test (`{ id: 1, name: "Bob", age: 30 }`). Zero indirection, but every test re-invents the shape, and a schema change means editing N call sites.
2. **Fixtures** — static, shared data files (YAML/JSON/SQL) loaded before tests run. Removes duplication, but fixtures are often broad ("the standard user") and get silently depended on by unrelated tests, creating coupling.
3. **Factories** — functions that construct valid objects with sensible defaults, overridable per test (`buildUser({ age: 17 })`). Centralizes the "what does a valid User look like" knowledge in one place; a schema change means editing one factory, not fifty tests.
4. **Builders** — factories with a fluent/composable API for constructing complex, nested, or relational data step by step (`aUser().withOrders(3).pastDue().build()`). Best for entities with many optional facets and invariants that literals and flat factories can't express cleanly.

The spectrum isn't "always use builders" — it's a promotion path. Start with inline literals for a one-off test. The moment two or three tests want the same shape, promote it to a factory. The moment the factory's argument list balloons past four or five options because of nested/relational complexity, promote it to a builder. The mistake to avoid in both directions: over-building infrastructure for data three tests will ever use, and under-building it once fifty tests silently depend on the same hand-copied literal.

### Named failure modes worth recognizing on sight

A handful of data-caused failure patterns recur so often across languages and stacks that it's worth being able to name them the instant you see the symptom, the same way "N+1 query" or "off-by-one" are named on sight for code bugs.

| Name | Mechanism | Typical fix (pointer) |
|---|---|---|
| **The leaky autoincrement** | Tests assert on a hardcoded ID (`expect(user.id).toBe(1)`) that only holds if no earlier test inserted a row first | Assert on returned/looked-up values, not assumed IDs; or reset the sequence per test (L04) |
| **The timezone bomb** | Data built with local time, asserted against UTC (or vice versa); passes for months, fails once daylight saving shifts or a CI runner's TZ differs from a dev machine's | Always construct and assert dates in UTC explicitly; freeze the clock (L03/L04) |
| **The shared demo org** | One "test org" row in a long-lived environment that dozens of tests/manual QA all mutate; whoever runs last wins | Treat shared environments as read-only for tests, or give every test its own ephemeral tenant (L04) |
| **The silently-cascading migration** | A new NOT NULL column with a DB-level default masks that the *application* never sets it; fixtures already satisfy the constraint by accident, hiding a real bug | Don't let fixtures paper over columns the app itself is responsible for populating; assert on app-set fields explicitly |
| **The stale golden file** | A snapshot/golden output was approved once and never revisited; the code now legitimately produces different (correct) output, but the diff is treated as noise and rubber-stamped | Golden data needs an explicit review ritual, not a blind `--update-snapshots` (L08) |
| **The order-dependent suite** | Test file B assumes test file A already inserted a row; runs green in CI's fixed order, red the moment anyone parallelizes or reorders the suite | Each test creates its own data; no test should depend on execution order (L03) |

These aren't exhaustive — L03 through L09 each dig into the mechanism and fix behind several of these — but recognizing the *shape* of the failure the moment you see it is what separates "another flaky test, rerun it" from "I know exactly what class of bug this is."

### "Designed, not accreted" — what that actually means operationally

"Accreted" test data is data nobody chose on purpose. It arrived by accident: someone wrote a quick literal to make a test pass on a Tuesday, another engineer copy-pasted it into a new test file because it was nearby, a third engineer tweaked one field of the copy to make their case pass, and eighteen months later there are eleven near-identical near-duplicate blobs of "a user" scattered through the suite, each with slightly different, undocumented assumptions baked in (this one has `verified: true`, that one doesn't; nobody knows if that's load-bearing).

"Designed" test data means someone can answer, for any test, three questions without spelunking:

- **Where did this data come from?** (a named factory/builder call, not "scroll up 200 lines")
- **What is this data's default shape, and what does this specific test deliberately deviate from?** (overrides should read like a diff against a known baseline: `buildOrder({ status: 'refunded' })` tells you exactly what's non-default)
- **Who owns changing it when the schema changes?** (a factory has one file to update; eleven inline literals have eleven silent edit sites, and nobody update-checks that they're all still valid together)

Designing test data doesn't mean every test needs a builder from day one. It means treating "how will this data be constructed, and will it still make sense in a year" as part of writing the test — the same way you'd think about naming a variable or choosing where to put a function, not an afterthought you clean up "later."

## The workflow

This is the operational loop for treating test data as a controlled variable, whether you're writing a new test or diagnosing an existing flaky one.

**1. Before writing a test, name the data's role out loud.**
For each test, decide: is this data the *subject* (the thing whose behavior you're verifying) or *scaffolding* (data that needs to exist for the subject to be reachable, but isn't itself under test)? A checkout test's subject might be "a cart with one item over the free-shipping threshold"; the user, the store config, and the shipping zones are scaffolding. Scaffolding should use the most boring, most default-heavy construction method available (factory with zero overrides). The subject should be constructed explicitly, with every field that matters to the assertion visible at the call site.

**2. Prefer the minimum construction method that avoids duplication — don't default to the fanciest one.**
Use the spectrum from the previous section as a decision rule, not a preference:

| If… | Use |
|---|---|
| This exact shape is used once, in one test | Inline literal |
| This shape is reused verbatim, unmodified, by 2+ tests | Static fixture |
| This shape is reused but tests need to vary 1-3 fields | Factory with overrides |
| This shape has real relational/nested complexity (parent + children, state machines, multi-step invariants) | Builder |

Applied to the pricing example above, the promotion looks like this in practice — note how the override at the call site becomes the *only* thing a reader needs to check:

```ts
// test/factories/member.ts
export function buildMember(overrides: Partial<Member> = {}): Member {
  return {
    id: `m_${nextId()}`,
    joinedAt: subDays(frozenNow(), 400).toISOString(), // "loyal enough" by default
    tier: "loyal",
    ...overrides,
  };
}

// the test, after promotion
test("applies 10% loyalty discount for members older than 1 year", () => {
  const member = buildMember(); // default is already >1yr old, on purpose
  expect(applyDiscount(member, 100)).toBe(90);
});

test("does not discount members under 1 year", () => {
  const member = buildMember({ joinedAt: subDays(frozenNow(), 30).toISOString() });
  expect(applyDiscount(member, 100)).toBe(100);
});
```

Both tests now read their intent directly from the override (`400 days` vs `30 days`, relative to a frozen clock), instead of a bare ISO string a reader has to mentally diff against "today." That's the concrete payoff of "designed, not accreted."

**3. Make non-determinism explicit and controlled, not eliminated by luck.**
If a test needs "today's date," don't call `new Date()` and hope; freeze the clock (`sinon.useFakeTimers()`, `freezegun`, `Clock.fixed(...)` — mechanism is language-specific, principle is universal). If a test needs a random ID, seed the RNG or generate deterministically. The goal isn't "never use randomness" — generative/property-based data (L06) deliberately uses it — the goal is that *when a run fails, you can reproduce the exact same input on the next run* by capturing the seed.

**4. Audit what the assertion actually depends on, and trim the data to that.**
A common accretion pattern: a fixture accumulates fields over time ("oh, add `phoneNumber` too, some other test needs it") until it's a kitchen-sink object nobody can reason about, and every test using it is implicitly coupled to every field any other test added. If your assertion only cares about `total`, don't let the cart object carry six unrelated fields whose presence or absence could silently start mattering (e.g., a `NOT NULL` migration where the fixture happens to already set that column, hiding a real production bug where the app itself forgets to).

**5. When a test fails, check the data before the logic.**
Concretely: log or print the actual object(s) the assertion received, not just the diff of the final field. Ask "is this the shape I designed, or did something else touch it?" Grep for other tests or `beforeEach`/`afterEach` hooks touching the same table or fixture file. If it's a DB-backed test, run `SELECT * FROM <table>` in the test's own transaction (or against the ephemeral DB) at the point of failure rather than trusting what you assumed was seeded. This single step — verifying the data before trusting the code trace — is usually what separates a five-minute fix from a forty-minute one.

**6. Tag every data source you introduce with an owner and a risk note.**
This is what turns "I have a vague feeling this fixture is scary" into something the team can act on. The artifact below operationalizes this.

## Produce the artifact

**Artifact: a one-page audit of a real test suite's data origins, each tagged with risk.**

Pick a real suite you have access to (your current project's, or a well-known open-source repo if you're doing this as a standalone exercise). For every distinct place test data originates — factories, fixture files, inline literals repeated across files, seed scripts, "the shared staging DB," snapshot files — list it as a row and tag it. Keep it to one page; the point is a fast map, not exhaustive documentation.

Suggested table format:

| Data source | Where it lives | What consumes it | Risk tag(s) | Note |
|---|---|---|---|---|
| `buildUser()` factory | `test/factories/user.ts` | ~40 test files | none (healthy) | Owned, one call site to update per schema change |
| `fixtures/orders.yaml` | `test/fixtures/orders.yaml` | `checkout.spec.ts`, `refunds.spec.ts` | **coupled** | Both suites mutate rows in the same array index; refunds tests fail if checkout suite runs first |
| Inline `{status:'active',...}` literal | copy-pasted in 7 files | 7 unrelated test files | **unowned** | No factory; a new required field means 7 manual edits, easy to miss one |
| `NOW() - 1 day` timestamps | `seed.sql` | integration suite | **stale/flaky** | Not frozen; boundary tests near midnight UTC intermittently fail |
| Prod DB snapshot from Q2 | shared staging Postgres | manual QA + some e2e | **unowned, PII risk** | No one knows who refreshes it; contains real customer emails |
| `faker.name()` unseeded | `test/helpers/random.ts` | property-style unit tests | **flaky** | No seed captured on failure; can't reproduce a red run locally |

**Risk tag vocabulary** (use these four, consistently, so the audit is scannable):
- **flaky** — non-deterministic; can pass/fail on identical code
- **stale** — drifts from reality over time without anyone noticing (dates, prices, schema)
- **coupled** — shared mutable state across tests/suites that shouldn't know about each other
- **unowned** — no single file/person/factory is responsible for it; changes require hunting

**How to do the audit in practice (roughly 45–90 minutes for a mid-size suite):**
1. Grep the test directory for the suite's DB setup / fixture-loading calls (`beforeEach`, `setup()`, `seed`, `fixture`, `factory`, import statements pulling in JSON/YAML files).
2. Grep for repeated inline object literals with 4+ shared field names — that's a strong signal of an un-promoted duplicate that should be a factory.
3. For each source found, ask the three ownership questions from "Designed, not accreted" above, and assign risk tags based on the answers.
4. Sort the table by risk severity (unowned + coupled first — those cause the worst multi-test cross-contamination) and hand it to the team as a punch list; each row becomes a candidate ticket for L02–L05's techniques (factories, isolation, reset strategy, seeding).

The deliverable isn't fixing everything — it's making the invisible visible in one artifact a team can act on.

## Pitfalls

- **Debugging the code first, every time.** The single most expensive habit this lesson exists to break. If a test is red and nothing in the actual business logic changed recently, check the data before you check the algorithm.
- **"It works on my machine" as a shrug instead of a diagnosis.** That phrase almost always means the data differs between environments, not that the code is nondeterministic by nature. Treat it as a lead, not an excuse.
- **Copy-pasting a fixture "just this once."** The second copy is the moment it should become a factory. Every copy after that is silent technical debt that looks like zero cost per copy and compounds badly.
- **Building elaborate builder infrastructure for data three tests will ever touch.** The spectrum is a promotion ladder, not a mandate to start at the top. Over-engineering test-data tooling for a small suite wastes time that should go toward actually testing more behavior.
- **Kitchen-sink fixtures.** Adding "just one more field" to a shared fixture because one new test needs it, without checking whether that field's presence changes behavior for the dozens of other tests silently depending on the fixture's exact shape.
- **Trusting `NOW()` / real random / real UUIDs in assertions or data construction without freezing/seeding them.** This is the single largest source of "flaky" labels applied to tests that are actually deterministic bugs in disguise.
- **Treating a shared staging/demo database as test data.** It has no reset guarantee, no ownership, and often contains real or real-shaped PII. It belongs in the "unowned" + possibly "PII risk" bucket by default until proven otherwise (see L07).
- **Confusing "the test passed" with "the data was valid."** A test can pass while asserting against garbage data that happens to satisfy the assertion by coincidence (e.g., an empty array where you expected specific values, and the assertion was `expect(result.length).toBeGreaterThanOrEqual(0)`). Passing tests deserve occasional data audits too, not just failing ones.
- **No paper trail for why a specific data shape exists.** Six months later nobody remembers if `age: 17` in that factory override was deliberately testing a minor-user edge case or a typo. A one-line comment or a well-named builder method (`.asMinor()`) preserves intent that a bare literal doesn't.

## Terms used

- **Controlled variable** — in an experiment, a factor deliberately held fixed (or deliberately and knowingly varied) so that observed changes in the outcome can be attributed to the one thing you meant to test. Applied here: test data should be a variable you control, not one that drifts by accident.
- **Data-caused failure** — a test goes red because the input data changed, was missing, leaked from another test, or was non-deterministic — while the code under test is actually correct.
- **Code-caused failure** — a test goes red because the logic under test genuinely changed behavior in a way that violates the expectation; the "real" kind of failing test.
- **Inline literal** — test data written directly at the point of use as a plain object/array/JSON blob, with no shared construction function behind it.
- **Fixture** — a static, shared data file or predefined object set loaded before tests run, reused across multiple tests without per-test customization built in.
- **Factory** — a function that constructs a valid instance of an entity with sensible defaults, allowing individual fields to be overridden per call site.
- **Builder** — a factory-like construct with a fluent/chainable API, suited to entities with nested or relational complexity and multiple composable states.
- **Hermetic test** — a test fully self-contained and isolated from other tests and external mutable state (full depth in L03).
- **Flaky test** — a test that produces different pass/fail outcomes across runs without any code change, usually traceable to uncontrolled data or timing.
- **Seeding** — populating a data store with a known, deterministic starting dataset before tests (or a demo environment) run (full depth in L05).
- **PII (personally identifiable information)** — data that can identify a specific real person (name, email, SSN, etc.); a risk category for any data source copied from production (full depth in L07).
- **Golden data** — a stored, approved "known correct" output or dataset that later runs are diffed against (full depth in L08).

## Going deeper

- ../writing-good-tests/_index.md — general principles of what makes a test worth trusting, which this lesson specializes into the data dimension
- ../tdd/_index.md — test-driven development, where designing the input data *is* often designing the interface
- ../testing-strategy/_index.md — where test data concerns fit relative to the test pyramid and overall suite shape
- ../integration-e2e-testing/_index.md — the layer where data-caused failures are most common and hardest to diagnose, because more real infrastructure is in the loop
- ../testing-in-ci/_index.md — why "works locally, fails in CI" is so often a data/environment problem, not a code problem
- ../data-modeling/_index.md — the schema and invariants your test data has to faithfully represent
- ../relational-databases/_index.md and ../database-internals/_index.md — for understanding what "state" actually means at the storage layer, relevant once you move into L03/L04
- ../privacy-compliance-law/_index.md — the regulatory backdrop for why "just copy prod data into test" is a bigger liability than it looks (see L07)
- ../design-docs-adrs/_index.md — how to write the ADR once your team formalizes a test-data standard (see L10)
- Next: [L02 — Factories, Builders, and a Shared Test-Data Toolkit](./L02-factories-builders-shared-toolkit.md) — goes deep on the construction spectrum this lesson only introduced
- Then: [L03 — Hermetic Tests and the Isolation Contract](./L03-hermetic-tests-isolation-contract.md) — the "coupled" and "unowned" risk tags from this lesson's artifact get their own dedicated fix
