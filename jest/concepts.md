---
tags: [jest, javascript, testing, concepts-ladder]
---

# Jest — JavaScript Testing Framework: Concepts Ladder

Jest is Facebook's (now Meta's) batteries-included JavaScript testing framework. It ships with a test runner, assertion library, mock system, and coverage tool in one package — so you can go from zero to a passing test suite without assembling separate tools. This ladder starts at the bare minimum and climbs to owning test strategy for an entire team.

---

## Rung 1 — [Beginner] Your First Test and the expect() Loop

**Cluster:** What a test runner is and does; installing and running Jest; the `test()` / `it()` function; the `expect(actual).matcher(expected)` shape; reading pass/fail output; `toBe` vs `toEqual` for primitives; the red-green feedback loop.

Write a `sum.test.js` that imports a real function, asserts its output with `expect().toBe()`, runs `jest`, makes it fail on purpose, then makes it pass — and can explain every line of the terminal output.

---

## Rung 2 — [Beginner] Matchers and Readable Assertions

**Cluster:** The matcher families: equality (`toBe` / `toEqual` / `toStrictEqual`), truthiness (`toBeTruthy` / `toBeNull` / `toBeDefined`), numbers (`toBeGreaterThan` / `toBeCloseTo`), strings and regex (`toMatch`), collections (`toContain` / `toHaveLength` / `toHaveProperty`), exceptions (`toThrow`); the `.not` modifier; choosing the matcher that produces the clearest failure message.

Take a suite full of `toBe(true)` assertions and rewrite each to the most specific matcher, then deliberately break the code to confirm every failure message now reads like a sentence a teammate could debug from.

---

## Rung 3 — [Novice] Structuring Suites and Lifecycle Hooks

**Cluster:** `describe` blocks and nesting; naming tests so failures read clearly; `beforeEach` / `afterEach` vs `beforeAll` / `afterAll` and their execution order; shared state and why a fresh fixture per test beats a shared mutable one; `test.only` / `test.skip` / `test.todo` and `.each` for table-driven cases; the AAA (Arrange-Act-Assert) shape.

Refactor a flat file of repetitive tests into `describe` blocks with hooks and a `test.each` table, then prove isolation by reordering tests and confirming none depend on a sibling's leftover state.

---

## Rung 4 — [Novice] Async Testing Done Right

**Cluster:** Testing promises and `async`/`await`; returning vs awaiting the assertion; `resolves` / `rejects` matchers; `expect.assertions(n)` and `expect.hasAssertions()` to guard against silently-skipped async asserts; the classic false-pass where a forgotten `return` makes an async test green; testing that a promise rejects.

Write a test for an async function that fetches data, first reproduce the silent-false-pass bug by dropping the `await`, then fix it and add `expect.assertions()` so the bug can never recur unnoticed.

---

## Rung 5 — [Intermediate] Mocks, Spies, and the mockReturn Family

**Cluster:** `jest.fn()` as the building block; spying on real methods with `jest.spyOn` and restoring them; controlling behavior with `mockReturnValue` / `mockResolvedValue` / `mockImplementation`; inspecting `mock.calls` and `mock.results`; `toHaveBeenCalledWith` and call-count matchers; `clearMocks` / `resetMocks` / `restoreMocks` and the difference between them; the line between verifying interactions and over-asserting on implementation detail.

Inject a mock dependency into a unit under test, assert it was called with the right arguments, stub its return value, then restore the original — and articulate why you spied instead of replacing the module wholesale.

---

## Rung 6 — [Intermediate] Module Mocks and Fake Timers

**Cluster:** `jest.mock()` for whole modules and how hoisting affects where the call must live; automock vs manual mocks in `__mocks__`; partial mocks with `requireActual`; mocking ESM vs CommonJS differences; fake timers (`useFakeTimers`) to advance `setTimeout` / `setInterval` / `Date`; `advanceTimersByTime` / `runAllTimers`; testing debounce/throttle/polling deterministically without real waiting.

Replace a network module with a manual `__mocks__` implementation, then test a debounced function using fake timers — advancing the clock instead of sleeping — so the test runs instantly and deterministically.

---

## Rung 7 — [Advanced] Snapshot Testing and Its Traps

**Cluster:** `toMatchSnapshot` and inline snapshots; what snapshots are good for (serializable output, component trees) and bad for (volatile data, giant blobs); the rubber-stamp failure mode where reviewers approve snapshot diffs blindly; property matchers for non-deterministic fields; obsolete snapshot detection and the `-u` update flag's risks; keeping snapshots small and reviewable.

Add a snapshot to a component, then introduce a regression and observe how easy it is to mask it with `-u`; rewrite the test using inline snapshots plus property matchers so the diff is small enough to actually review.

---

## Rung 8 — [Advanced] Config, Transforms, and TypeScript

**Cluster:** `jest.config` structure and key fields (`testEnvironment`, `testMatch`, `moduleNameMapper`, `setupFilesAfterEnv`); how transforms work (`babel-jest`, `ts-jest`, SWC-based transformers) and the tradeoff between type-checking transforms and fast type-stripping ones; `jsdom` vs `node` environments; path aliases and asset stubs; global setup files; presets for monorepos and React Native.

Stand up Jest on a TypeScript project from scratch — pick and justify a transform, wire `moduleNameMapper` for path aliases, set the right `testEnvironment`, and add a `setupFilesAfterEnv` file — then explain each config field to a teammate.

---

## Rung 9 — [Expert] Coverage, Performance, and Parallelism

**Cluster:** Coverage instrumentation and the four metrics (lines / branches / functions / statements); `coverageThreshold` gates in CI; why coverage is a floor not a goal (Goodhart's law on coverage); Jest's worker-pool parallelism and per-worker isolation; `--runInBand`, `maxWorkers`, and CI tuning; the haste/module cache; `--shard` for splitting across CI machines; diagnosing slow suites and flaky parallelism with `--detectOpenHandles`.

Add a coverage threshold gate to CI, then profile a slow suite — tune `maxWorkers` / `shard`, hunt down an open handle keeping the process alive, and document why a chased-up coverage number did or didn't improve real confidence.

---

## Rung 10 — [Master] Owning Test Strategy and When to Leave Jest

**Cluster:** Deciding what to unit-test vs integration-test vs leave to e2e (the testing pyramid as a budget); custom matchers and shared test utilities; flake-elimination policy and quarantine practices; choosing test boundaries that survive refactors; the Jest-vs-Vitest decision (native ESM/TS handling, Vite-based projects, speed, API compatibility) and migration cost; setting team-wide testing conventions and writing them down.

Author a one-page test-strategy doc for a real codebase — pyramid budget, mocking conventions, flake policy, custom-matcher library — and include a reasoned Jest-vs-Vitest recommendation with the migration tradeoffs spelled out (verify current capabilities against the docs).
