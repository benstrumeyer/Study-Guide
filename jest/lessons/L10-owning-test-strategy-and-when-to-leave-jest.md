# Owning Test Strategy and When to Leave Jest

> **The architect's lens**: A test suite is a codebase. It needs a budget, a style guide, and a clear theory of what it is protecting — and sometimes it needs a new runtime.

**Tier:** Master  ·  **Lesson handle:** Author a one-page test-strategy doc for a real codebase — pyramid budget, mocking conventions, flake policy, custom-matcher library — and include a reasoned Jest-vs-Vitest recommendation with the migration tradeoffs spelled out.

---

## Intuition

Imagine you are the head of security for a large building. You have three layers of protection: door locks, security guards, and cameras. Each layer catches different threats at a different cost. Locks are cheap, instantaneous, and catch 80 % of problems. Guards are expensive, slow to respond, but can reason about ambiguous situations. Cameras are a last resort — they tell you what went wrong after the fact, and they are the most expensive to review.

You do not staff twenty guards for every door. You do not install cameras inside individual filing cabinets. You allocate each layer at the grain of threat it was designed to catch, then write a policy that tells every new employee exactly which layer to reach for on which kind of threat.

A test suite works the same way. Unit tests are locks: fast, cheap, surgical. Integration tests are guards: slower, more realistic, catch the gaps between components. End-to-end tests are cameras: slow, expensive, but they prove the product actually works for a user. The job of a lead engineer or tech lead is to write that policy and defend it — not just write good individual tests.

This lesson is about that job. You will leave with a one-page test-strategy document you can hand to any engineer on your team, and you will be able to make a principled call about whether Jest is still the right runtime for your project.

---

## What's actually happening

### The testing pyramid as a budget

The pyramid is not a suggestion about ratios — it is a statement about economics. Fast, isolated tests are cheap enough to run thousands of them. Slow, networked tests are expensive enough that you can only afford dozens. The "budget" framing forces you to think about each test in terms of what it costs and what it insures against.

**Unit tests** run in process, mock all I/O, and assert on a single logical unit. They cost milliseconds each and tell you whether your logic is correct in isolation. They do not tell you whether two units work together, and they do not tell you whether your mocks match reality.

**Integration tests** run against real subsystems — a real database, a real HTTP client, a real queue — but still under controlled inputs. They cost seconds each and tell you whether your components compose correctly. They are the layer most teams under-invest in: too slow for the unit-test slot, not realistic enough for the e2e slot, so they get skipped entirely.

**End-to-end tests** drive the product through a real browser or CLI against a real (or staging) backend. They cost tens of seconds each and tell you whether a user can accomplish a goal. They are also the most fragile: they break on CSS changes, timing issues, and environment drift.

The insight is that most teams have the pyramid inverted: many slow e2e tests, few fast unit tests, and almost no integration tests. This produces a suite that is simultaneously slow and untrustworthy — it catches UI regressions but misses logic bugs, and it takes so long to run that engineers skip it.

**A healthy budget for a mid-size codebase looks roughly like:** thousands of unit tests (suite completes in under two minutes locally), hundreds of integration tests (suite completes in under ten minutes in CI), dozens of e2e tests (suite runs nightly or on release branches). The exact numbers are less important than the ratio and the time budget.

### Test boundaries that survive refactors

A test that breaks when you rename an internal variable is not testing behavior — it is testing implementation. The most durable tests assert on:

- **Public contracts**: what a function returns given specific inputs, what an HTTP endpoint responds with, what a UI renders for a given state.
- **Observable side effects**: that a record was saved, that an email was enqueued, that a metric was incremented.
- **Error conditions**: that a thrown error has the right message or type when preconditions are violated.

They do not assert on:
- Which private methods were called internally.
- How many times an internal helper ran.
- The internal shape of a data structure that is never exposed outside the module.

The rule of thumb: if you can change the implementation without changing the observable behavior, the test should not break.

### Mocking conventions

Teams fight constantly about mocking because there is no universal answer — but there is a discipline. The convention you write down matters less than the fact that you write it down and apply it consistently.

A workable convention has three layers:

1. **Fake at the boundary, not inside the unit.** Mock the HTTP client, not the function that calls the HTTP client. Mock the database adapter, not the service that uses the adapter. This keeps mocks thin and focused on the seam between your code and the world.

2. **Prefer fakes over mocks for complex collaborators.** A fake is a working in-memory implementation of an interface (an in-memory database, an in-memory queue). A mock is a Jest spy that returns canned values. Fakes are more work upfront but are dramatically less brittle — they behave like the real thing rather than like whatever you happened to stub.

3. **Never mock what you do not own.** If you mock `fs.readFile` directly, you are asserting on Node's internal API surface. When Node's behavior changes, your mock lies. Instead, wrap `fs.readFile` in a thin adapter you own, and mock the adapter.

### Flake elimination policy

Flaky tests are a trust tax. Every engineer who sees a red build and thinks "probably just a flake, I'll re-run" is paying interest on a debt that compounds. Left unchecked, flakiness turns a suite from a safety net into an obstacle.

A concrete policy has three parts:

**Quarantine**: a flaky test is moved to a `__flaky__` suite immediately, not fixed "when we get to it." The quarantine suite runs in CI but does not gate merges. This stops the trust tax from spreading without throwing away the test.

**Triage SLA**: every quarantined test gets a ticket with a fix-or-delete deadline. Two weeks is a reasonable default. If you cannot fix it in two weeks, delete it — a deleted test is better than a lied-to engineer.

**Root cause taxonomy**: when a test is fixed, record why it was flaky. Common causes are: relying on wall-clock time instead of fake timers (fix: use `jest.useFakeTimers`), shared global state between tests (fix: reset in `afterEach`), non-deterministic ordering of async operations (fix: explicit awaits or `waitFor`), and test-order dependencies (fix: randomize test order and reproduce the failure). The taxonomy helps you notice systemic patterns and address them at the infrastructure level.

### Custom matchers and shared test utilities

When you find yourself writing the same assertion logic in multiple test files, that is a signal to extract a custom matcher. Jest's `expect.extend()` API lets you register matchers that produce readable failure messages.

A custom matcher has three responsibilities:
1. Evaluate the assertion and return `{ pass: boolean }`.
2. Return a `message` function that produces a clear failure description when `pass` is false (and when `pass` is true, for the `.not` case).
3. Live in a shared setup file so every test file can use it without importing it.

Beyond matchers, a shared test utilities module typically provides: factory functions that create test fixtures with sensible defaults, a `renderWithProviders` helper (for React projects) that wraps components in the necessary context providers, a `createTestServer` helper that spins up a lightweight HTTP server for integration tests, and seed/teardown helpers for test databases.

Keeping these utilities in a dedicated directory (commonly `test/utils/` or `src/__test-utils__/`) and treating them with the same code-review rigor as production code is what separates a well-maintained suite from a pile of copy-pasted boilerplate.

---

## The workflow (copy this)

This is the process for authoring a test strategy and making the Jest-vs-Vitest call for an existing codebase.

**1. Audit what you have**

Run `jest --coverage --coverageReporters=json-summary` and note the coverage breakdown by file. More useful than the number itself: look at which files have zero coverage (untested public API) and which have coverage but no meaningful assertions (tests that pass regardless of behavior). Also run `jest --listTests | wc -l` to count how many test files exist, then time the full suite cold.

**2. Map the pyramid**

For each test file, classify it: unit (no I/O, all collaborators mocked), integration (real subsystem, controlled inputs), or e2e (browser/CLI, real backend). Count each category. If you have more e2e tests than integration tests, the pyramid is inverted.

**3. Identify the boundary seams**

List the five or six places in your codebase where your code touches the outside world: the HTTP client, the database adapter, the third-party SDK calls, the filesystem access, the time/date functions. These are your canonical mock boundaries. Write them down.

**4. Audit your mocks**

Search the codebase for `jest.mock(`. For each mock, ask: is this at a boundary seam (good), or is it mocking something your code owns internally (smell)? Flag the internal mocks for refactoring.

**5. Write the flake list**

Look at the last thirty CI runs and find every test that has failed at least once without a code change. That is your quarantine list. File a ticket for each.

**6. Write the one-page strategy doc** (artifact below)

**7. Make the Jest-vs-Vitest call** (section below)

**8. Extract the first custom matcher**

Find the most-repeated assertion pattern in your test files. Extract it into `test/utils/matchers.ts`, register it via `expect.extend()` in your Jest/Vitest setup file, and replace all the inline copies.

---

## Produce the artifact

Below is a filled-in template for the one-page test-strategy document. Fill in the bracketed sections with your codebase's specifics.

```markdown
# Test Strategy — [Project Name]

_Last updated: [date]. Owner: [team or person]._

## Pyramid budget

| Layer       | Count target  | Suite time target | Gate          |
|-------------|---------------|-------------------|---------------|
| Unit        | ~[N] tests    | < 2 min locally   | Blocks merge  |
| Integration | ~[N] tests    | < 10 min in CI    | Blocks merge  |
| E2E         | ~[N] tests    | < 30 min nightly  | Blocks release|

Ratio goal: roughly 10 unit tests for every 1 integration test,
and 10 integration tests for every 1 e2e test.

## Boundary seams (canonical mock points)

All I/O is mocked at these seams and nowhere else:

- `src/infra/httpClient.ts` — all outbound HTTP
- `src/infra/db.ts` — all database access
- `src/infra/queue.ts` — all async job enqueuing
- `src/infra/clock.ts` — `Date.now()` and `setTimeout` wrappers
- [add yours]

**Rule:** Never mock a module you did not write. Wrap it first,
then mock the wrapper.

## What to test

**Test:** public function contracts, HTTP response shapes,
observable side effects (DB writes, queue pushes, metric increments),
error conditions on invalid inputs.

**Do not test:** private helpers, internal data shapes that
never leave a module, implementation choices that do not
change observable behavior.

## Mocking conventions

1. Use `jest.fn()` / `vi.fn()` for simple one-off collaborators.
2. Use in-memory fakes (see `test/fakes/`) for stateful
   collaborators (database, queue, cache).
3. Prefer `jest.spyOn` over `jest.mock` for collaborators
   that live in the same package — it is less likely to
   silently disconnect from the real implementation.
4. Always call `jest.resetAllMocks()` in `afterEach`
   (configured globally in `jest.config.ts`).

## Flake policy

- A test that fails in CI without a code change is flaky.
  Move it to `__flaky__` within 24 hours.
- Quarantined tests run in CI but do not gate merges.
- Every quarantined test has a ticket with a 14-day fix-or-delete SLA.
- When fixed, record the root cause in the ticket for pattern tracking.

## Custom matchers and shared utilities

All shared test code lives in `test/utils/`. Do not duplicate
assertion logic across test files — extract a matcher instead.

Current custom matchers (in `test/utils/matchers.ts`):
- `toBeValidUUID()` — asserts a string matches UUID v4 format
- `toMatchApiShape(schema)` — asserts a response body matches
  a Zod schema and prints the diff on failure
- [add yours]

## Coverage gates

- Overall line coverage floor: [e.g., 80 %]
- New files without tests block merge (enforced by CI diff coverage)
- Coverage number is a floor, not a target. A test that
  inflates coverage without asserting on behavior is worse
  than no test.

## What lives outside Jest

- Browser rendering regression: [Playwright / Chromatic / other]
- Performance regression: [k6 / Lighthouse CI / other]
- Contract tests: [Pact / other]
- Accessibility: [axe-core in integration tests / other]
```

### The custom matcher example

Here is a concrete `toBeValidUUID` custom matcher that illustrates the pattern:

```typescript
// test/utils/matchers.ts
import { expect } from '@jest/globals'; // or 'vitest'

const UUID_V4_REGEX =
  /^[0-9a-f]{8}-[0-9a-f]{4}-4[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$/i;

expect.extend({
  toBeValidUUID(received: unknown) {
    const pass =
      typeof received === 'string' && UUID_V4_REGEX.test(received);

    return {
      pass,
      message: () =>
        pass
          ? `Expected "${received}" not to be a valid UUID v4`
          : `Expected "${received}" to be a valid UUID v4`,
    };
  },
});

// Augment the TypeScript types so autocomplete works
declare module '@jest/globals' {
  interface Matchers<R> {
    toBeValidUUID(): R;
  }
}
```

Register it in `jest.config.ts`:

```typescript
export default {
  setupFilesAfterFramework: ['<rootDir>/test/utils/matchers.ts'],
  // ...
};
```

Now every test file can write `expect(user.id).toBeValidUUID()` without an import, and the failure message is clear.

---

## The Jest-vs-Vitest decision

This is the section most teams skip. They pick a tool in year one and never revisit it. At the master level, you make this call deliberately and document it.

### What Vitest actually is

Vitest is a test runner built on top of Vite. It uses the same transform pipeline that Vite uses for your application code, which means it handles TypeScript and ESM natively through the same config you already have. The API is intentionally compatible with Jest — `describe`, `it`, `expect`, `vi.fn()` (equivalent to `jest.fn()`) — so the learning curve is low if your team already knows Jest.

The key differences are architectural, not surface-level.

### When Vitest has a genuine advantage

**You are already using Vite.** This is the strongest signal. If your app is a React/Vue/Svelte project built with Vite, running Jest means you have two separate transform pipelines: one for your app (Vite) and one for your tests (Jest's transform config). Path aliases defined in `vite.config.ts` have to be duplicated in `moduleNameMapper`. TypeScript configuration sometimes diverges. Vitest eliminates this entirely — it reads your `vite.config.ts` directly.

**You have ESM modules and the Jest ESM story is painful.** Jest's ESM support exists but requires explicit configuration (`"transform": {}`, `"extensionsToTreatAsEsm"`, running with `--experimental-vm-modules`), and some third-party packages that ship only as ESM cause cryptic errors. Vitest is built around ESM from the ground up and handles these packages transparently.

**Suite startup time is a bottleneck.** Vitest uses Vite's dependency pre-bundling and HMR infrastructure to run tests, which means subsequent runs (in watch mode) are dramatically faster — only the files that changed are re-transformed. For large codebases in active development, this matters.

**You want in-source tests.** Vitest supports a convention where test code lives in the same file as the source, excluded from production builds via Vite's `define` config. This is a style preference, but teams that like it really like it.

### When Jest is still the right call

**You are not using Vite.** If your backend is Express or Fastify, your tooling is webpack or esbuild, and you have no Vite dependency, there is no transform-unification benefit. Jest's transform story is mature enough that it is not meaningfully painful.

**You have a large existing Jest suite.** The API compatibility between Jest and Vitest is high but not perfect. `jest.mock()` hoisting behavior differs subtly from `vi.mock()`. Some Jest-specific matchers or reporters have no Vitest equivalent. `@types/jest` and `@jest/globals` typings do not apply to Vitest. A migration of thousands of test files is not free, and the risk of subtle behavioral changes is real.

**You rely on Jest-specific ecosystem tooling.** Some coverage reporters, CI integrations, and IDE plugins are built against Jest's specific reporter format. Vitest has coverage support (via v8 or istanbul) and its own reporter format, but if your CI dashboard or team tooling is tightly coupled to Jest's output, factor in that switching cost.

**Your team has deep Jest expertise.** Tooling is not chosen in a vacuum. A team that knows Jest's timer faking, module mock hoisting, and `--runInBand` debugging patterns will ship faster on Jest than on Vitest, even if Vitest is technically cleaner. The right tool for a team is partly a function of the team.

### Migration cost, honestly assessed

A Vitest migration for a codebase with hundreds of test files typically involves:

1. Replace `jest` package with `vitest` and `@vitest/coverage-v8` (or istanbul).
2. Update `jest.config.ts` to `vite.config.ts` (or `vitest.config.ts`).
3. Replace `jest.fn()` with `vi.fn()`, `jest.mock()` with `vi.mock()`, `jest.spyOn()` with `vi.spyOn()` — mostly mechanical, can be scripted with a codemod.
4. Replace `import { expect } from '@jest/globals'` with `import { expect } from 'vitest'` in files that need explicit imports.
5. Audit every `jest.mock()` call for hoisting differences — this is the step that cannot be fully automated.
6. Update CI scripts and coverage thresholds.
7. Re-tune reporter output for any CI dashboards that parse Jest's format.

Steps 1–4 and 6–7 are a few hours of work on a large codebase. Step 5 is where time is actually spent — budget at minimum a day, possibly a week, depending on how heavily the suite relies on module mocking.

### The recommendation template

Here is how to write the recommendation section of your strategy doc:

```markdown
## Runtime: Jest vs Vitest

**Current runtime:** Jest [approximate version family]

**Recommendation:** [Stay on Jest | Migrate to Vitest]

**Rationale:**

[If staying on Jest:]
We are not using Vite for application bundling, so there is no
transform-unification benefit. Our suite runs in under [N] minutes,
ESM edge cases are handled by [approach], and the migration cost
of [N] test files outweighs the benefit. We will revisit if we
adopt Vite or if Jest's ESM story creates ongoing friction.

[If migrating to Vitest:]
We use Vite for [React/Vue/etc.] bundling and currently maintain
duplicate path-alias config between vite.config.ts and jest.config.ts.
[N] third-party ESM-only packages require --experimental-vm-modules.
Watch-mode startup time is [N] seconds, which is [degrading dev flow].
The migration is estimated at [N] days and the path aliases and ESM
wins are worth it. Migration plan: [link to ticket].

**Non-negotiables before migration:**
- Full test run passes before and after migration on CI
- Coverage report format confirmed compatible with [CI tool]
- At least two engineers pair on the `vi.mock()` hoisting audit
```

---

## Pitfalls

**Pitfall: Coverage percentage as a proxy for quality**

A test that calls every line of code but asserts nothing will achieve 100 % line coverage and catch zero bugs. Coverage measures which lines ran, not whether the assertions were meaningful. Set a floor to prevent obvious gaps, but enforce diff coverage (new code must be tested) rather than chasing an aggregate number. The strategy doc should say this explicitly so the floor does not become a target.

**Fix:** In your CI config, use a coverage threshold as a merge gate, and separately require that new files introduced in a PR have coverage above a higher threshold. This catches regressions without creating incentives to write meaningless tests.

---

**Pitfall: One giant integration test file**

Teams that discover integration tests are valuable sometimes create one enormous test file that spins up the whole application and runs every scenario through it. This is slow, hard to debug, and violates isolation — one failure blocks diagnosis of everything downstream.

**Fix:** Each integration test file should test one subsystem or one API surface. Use `beforeAll` to spin up only what that subsystem needs, not the entire application. Keep files under a few hundred lines.

---

**Pitfall: Mocking at the wrong layer — mocking what you own**

A common pattern: `jest.mock('../../services/UserService')`. Now you are mocking an internal module, which means the test is asserting on the boundary between two internal modules rather than the boundary between your code and the world. When you refactor and inline `UserService`, the mock becomes stale and the test silently lies.

**Fix:** Only mock at the boundary seams defined in your strategy doc. If you find yourself mocking an internal module, that is a smell that either the boundary seam needs to move, or the dependency should be injected rather than imported directly.

---

**Pitfall: Vitest migration that "mostly works"**

Teams that do a partial Vitest migration leave some test files on Jest and some on Vitest. Now you have two configs, two runtimes, two sets of import paths, and subtle behavioral differences between them. This is worse than either choice alone.

**Fix:** A migration is a single sprint, not an ongoing background task. Use a feature flag or branch strategy to do the full migration atomically. If the codebase is too large to migrate at once, pick a module boundary (e.g., one package in a monorepo) and migrate that package completely before touching the next.

---

**Pitfall: Quarantine without a deadline**

A quarantine policy without a deadline becomes a quarantine policy without teeth. Tests accumulate in the flaky bucket, the bucket never drains, and engineers stop believing the non-quarantined suite is actually reliable because they know the "known flaky" label is applied loosely.

**Fix:** The SLA is non-negotiable. When the deadline passes, the test is deleted. The ticket gets closed with "deleted, not fixed." The behavior it was testing is either covered by a different test or added to the backlog to be tested properly. A deleted test is honest. A perpetually quarantined test is a lie.

---

**Pitfall: Custom matchers with opaque failure messages**

A custom matcher that returns `{ pass: false, message: () => 'assertion failed' }` is worse than a raw `expect(x).toBe(y)` because the raw form at least shows you the actual and expected values.

**Fix:** The `message` function is the most important part of a custom matcher. It should tell the engineer exactly what was received and what was expected. Use Jest's `this.utils.printReceived()` and `this.utils.printExpected()` helpers (available as `expect.utils` in Vitest) to get the same colored diff formatting that built-in matchers produce.

---

**Pitfall: Writing the strategy doc once and never updating it**

A test strategy that reflects the architecture from two years ago will have the wrong boundary seams, the wrong pyramid targets, and the wrong tool recommendations. Engineers will ignore it because it does not match reality.

**Fix:** Treat the strategy doc like a living document with an explicit owner and a review cadence (quarterly is usually enough). When the architecture changes — a new third-party service, a move from REST to GraphQL, a migration from a monolith to microservices — the strategy doc is part of the migration checklist.

---

## Terms used

**Testing pyramid** — A model that organizes tests into three layers (unit, integration, e2e) by speed and scope, with the implication that fast, cheap tests should outnumber slow, expensive ones.

**Test boundary / seam** — The interface between code you own and code or infrastructure you do not own (an HTTP client, a database driver, the clock). The seam is where mocks belong.

**Fake** — An in-memory working implementation of an interface (e.g., an in-memory database that satisfies the same interface as your real database adapter). Fakes are more realistic than mocks but more work to build.

**Mock** — A test double that records calls and returns canned values. In Jest/Vitest, created with `jest.fn()` / `vi.fn()`.

**Quarantine** — A designated suite for flaky tests that run in CI but do not gate merges, preventing flakiness from spreading trust debt while keeping the test alive during triage.

**Flake / flaky test** — A test that sometimes passes and sometimes fails without any code change, usually due to timing dependencies, shared state, or non-deterministic behavior.

**Custom matcher** — A user-defined `expect` extension registered via `expect.extend()` that encapsulates a reusable assertion and produces a clear failure message.

**Coverage floor / threshold** — A minimum coverage percentage enforced in CI; below it, the build fails. Distinct from a coverage target, which implies that higher is always better.

**Diff coverage** — A CI practice of measuring coverage only over lines added or changed in a pull request, rather than aggregate project coverage. Prevents regressions without incentivizing meaningless tests on old code.

**Vitest** — A Vite-native test runner with a Jest-compatible API. Uses the same transform pipeline as Vite, giving it native ESM and TypeScript support without separate configuration.

**Hoisting** — Jest's behavior of moving `jest.mock()` calls to the top of the module before imports are evaluated. Vitest's `vi.mock()` does the same but with subtle differences that can cause behavioral divergence during migration.

**Transform** — The step in the test runner pipeline that converts source files (TypeScript, JSX, ESM) into JavaScript the test runner can execute. In Jest, configured via `transform` in `jest.config.ts`. In Vitest, handled automatically by Vite's plugin pipeline.

**In-source tests** — A Vitest convention that allows test code to live in the same file as production code, stripped from production builds. Not a Jest feature.

**SLA (Service Level Agreement)** — In the context of flake policy, a committed deadline (e.g., 14 days) by which a quarantined test must be fixed or deleted.

---

## Going deeper

With the strategy authored and the tool decision made, the next frontier is the organizational layer: how do you get a team to actually follow the strategy, how do you automate its enforcement, and how do you evolve it as the product scales?

**Read next:**

- The Vitest documentation's migration guide (verify against current docs — the API compatibility guarantees have evolved and the migration codemod tooling changes with each release).
- Google's "Testing on the Toilet" articles — short, opinionated, and grounded in the experience of maintaining test suites at very large scale.
- "Working Effectively with Legacy Code" by Michael Feathers — the canonical reference for adding tests to code that was not written to be tested, including the seam concept that this lesson borrows from.

**The frontier beyond this curriculum:** once you own a strategy and a tool recommendation, the next step is measuring the suite's value over time — tracking flake rates, suite runtime trends, coverage deltas, and the correlation between test failures and production incidents. A test suite that you cannot measure is a test suite you cannot improve.

You have now completed the full ten-rung ladder. The first lesson asked you to write one passing test. This lesson asked you to set and defend the strategy for a whole codebase. The distance between those two things is not a set of techniques — it is a shift in perspective: from "does this test pass" to "does this suite protect us."
