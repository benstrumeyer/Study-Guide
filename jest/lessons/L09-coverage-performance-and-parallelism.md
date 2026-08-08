# Coverage, Performance, and Parallelism
> **The suite is a system**: treat it like one — give it a runtime budget, a quality signal, and a tuning plan.

**Tier:** Expert  ·  **Lesson handle:** Add a coverage threshold gate to CI, then profile a slow suite — tune maxWorkers/shard, hunt down an open handle keeping the process alive, and document why a chased-up coverage number did or didn't improve real confidence.

---

## Intuition

Imagine a factory floor with two separate problems.

**Problem one: quality control.** You have a QC checklist. Management sees that the team is hitting 90% of checklist items and declares victory. But nobody asks *which* 90%. If the items being checked are the easy ones — light switches, not load-bearing welds — the number means nothing. That is coverage. A high percentage says "we ran code." It does not say "we caught anything important." The metric is a floor, not a ceiling. The moment a team optimizes for the number rather than the signal, Goodhart's Law kicks in: the measure becomes the goal and ceases to be a good measure.

**Problem two: throughput.** Your factory has twelve assembly stations but you run everything through one. Output is slow. You add workers, but now two stations are fighting over the same shared tool and occasionally one jams the other. That is Jest's parallelism story. More workers speeds things up — until shared resources cause interference, open connections hold the process hostage, or the overhead of spawning workers exceeds the benefit on a small suite.

This lesson is about both problems simultaneously: knowing what your numbers actually mean and knowing how to make the machinery run fast without falling apart.

---

## What's actually happening

### How Jest instruments for coverage

When you run `jest --coverage`, Jest does not simply count which lines you called. Under the hood it uses **Istanbul** (via `babel-jest` or `@jest/transform`) to rewrite every source file before execution. Istanbul inserts counters — tiny increment statements — at every statement boundary, branch point, and function entry. After all tests finish, Jest collects those counters and aggregates them into the four metrics:

```js
// Roughly what Istanbul's rewrite adds around your source (illustrative only —
// real output is keyed by generated statement/function ids, not literal names)
function add(a, b) {
  __coverage__['src/add.js'].f['0']++;   // this function was entered
  __coverage__['src/add.js'].s['1']++;   // this statement ran
  return a + b;
}
```

| Metric | What it counts |
|---|---|
| **Statements** | Every executable statement hit at least once |
| **Branches** | Every `if`/`else`, ternary, `&&`, `||`, `??` arm taken |
| **Functions** | Every function/method/arrow called at least once |
| **Lines** | Every source line touched (coarser than statements) |

Branches is almost always the hardest metric to raise and the most valuable to watch. An untested `else` branch is where bugs live. A function that is called but only with `null` inputs may show 100% function coverage while hiding bugs in its happy path.

**Istanbul's source maps** let Jest report coverage against your original TypeScript or JSX source even though the transformed JS is what actually ran. This works because the transform pipeline (configured in `transform` in `jest.config`) emits source maps that Istanbul reads back.

### The worker pool

Jest's test runner maintains a pool of Node.js child processes called **workers**. Each worker:

1. Receives a list of test files to run.
2. Loads those files in isolation — a fresh module registry per file.
3. Reports results back to the main process over an IPC channel.

The default number of workers is `max(1, cpus - 1)` — one less than the number of logical CPU cores, leaving one core free for the main process. This default is good for development machines. It is often wrong for CI.

**Worker isolation** is what makes `jest.resetModules()` work and why a `jest.mock()` in one file doesn't bleed into another. Each worker has its own Node module cache. But isolation has a cost: each worker must re-require your source files, re-run global setup, and re-initialize any module-level state. For large apps, this startup cost per worker is significant.

### The module/haste cache

Jest maintains a **module map cache** on disk (the "haste" map, named after Facebook's internal module system). On first run it crawls your source tree and builds a map of module names to file paths. On subsequent runs it re-uses the cache, scanning only changed files. If the cache gets stale or corrupted — which can happen after a large refactor, a `node_modules` install, or a symlink change — you'll see confusing resolution errors. `jest --clearCache` nukes it.

### Open handles

When your test process exits, Node needs all pending I/O to be finished or explicitly closed. An **open handle** is anything that keeps the Node event loop alive after your tests are done: a database connection that was never closed, a `setInterval` that was never cleared, an HTTP server that was never shut down. Jest detects these with `--detectOpenHandles` and prints a warning showing the allocation stack trace. Without that flag, the symptom is a Jest process that hangs for several seconds (or forever) after all tests pass, printing `Jest did not exit one second after the test run has completed`.

### Sharding

`--shard=N/M` tells Jest: "treat this run as shard N of M total shards." Jest distributes test files across shards by a consistent hash of the file path. Each CI machine gets one shard, runs its slice, and you merge the results. This is the primary mechanism for scaling test suites beyond what a single machine can run in your time budget.

---

## The workflow (copy this)

### Step 1 — Baseline: measure before you tune

```bash
# Get a baseline timing with no parallelism tricks
npx jest --coverage --runInBand 2>&1 | tee baseline.txt
```

`--runInBand` forces everything into the main process, single-threaded. It is slow but gives you a clean baseline and rules out worker-coordination bugs. Note total time, slowest file, and coverage percentages.

### Step 2 — Add coverage thresholds to `jest.config`

Open (or create) `jest.config.js` (or `.ts`):

```js
/** @type {import('jest').Config} */
const config = {
  collectCoverage: true,
  coverageDirectory: 'coverage',
  coverageReporters: ['text', 'lcov', 'html'],

  // Instrument only the files you own — not node_modules, not generated files
  collectCoverageFrom: [
    'src/**/*.{ts,tsx,js,jsx}',
    '!src/**/*.d.ts',
    '!src/**/__mocks__/**',
    '!src/**/index.ts',       // barrel files add noise; adjust to your taste
  ],

  coverageThreshold: {
    global: {
      branches: 70,
      functions: 80,
      lines: 80,
      statements: 80,
    },
    // Per-file gates for critical modules:
    './src/payments/': {
      branches: 90,
      functions: 95,
      lines: 95,
      statements: 95,
    },
  },
};

module.exports = config;
```

With `coverageThreshold` set, Jest exits with a non-zero code when any metric falls below its gate. CI pipelines treat non-zero exit codes as failures. That is all the wiring you need.

**Important:** commit these thresholds as a floor, not a target. Start at something you already clear. Raise them deliberately when you add meaningful tests — not to fix a red CI metric.

### Step 3 — Profile slow tests with `--verbose` and `--testSequencer`

```bash
# See per-test timing in the output
npx jest --verbose 2>&1 | grep -E "✓|✗|✕|PASS|FAIL|ms" | sort -t'(' -k2 -rn | head -20
```

A faster approach: Jest's `--json` flag outputs structured results including per-test timing:

```bash
npx jest --json --outputFile=results.json
# then parse results.json for the slowest testFilePath entries
node -e "
  const r = require('./results.json');
  r.testResults
    .sort((a,b) => b.perfStats.runtime - a.perfStats.runtime)
    .slice(0, 10)
    .forEach(t => console.log(t.perfStats.runtime + 'ms\t' + t.testFilePath));
"
```

The slowest files are candidates for: (a) mocking expensive setup that belongs in integration tests, (b) breaking into smaller files, or (c) running in a different pool via `testPathPattern`.

### Step 4 — Tune `maxWorkers` for your environment

In `jest.config.js`:

```js
const config = {
  // For a local dev machine with 8 cores:
  maxWorkers: '50%',  // use 4 workers; leave headroom for the OS and editor

  // For a thin CI container with 2 vCPUs:
  maxWorkers: 2,

  // For a suite dominated by startup cost rather than test execution:
  // try runInBand — sometimes faster than the overhead of N workers
  // runInBand: true,  // uncomment and benchmark
};
```

The key insight: `maxWorkers` is not "more is better." Each worker costs startup time, memory, and IPC overhead. On a 2-vCPU CI runner, spawning 8 workers means 8 Node processes fighting over 2 cores. You will run slower than `--runInBand`. Benchmark both.

A practical heuristic: start with `maxWorkers: 2` on thin CI machines and raise it until timing stops improving.

### Step 5 — Shard across CI machines

In your CI configuration (GitHub Actions shown; adapt to your CI system):

```yaml
# .github/workflows/test.yml
jobs:
  test:
    strategy:
      matrix:
        shard: [1, 2, 3, 4]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npx jest --shard=${{ matrix.shard }}/4 --coverage
      - uses: actions/upload-artifact@v4
        with:
          name: coverage-shard-${{ matrix.shard }}
          path: coverage/
```

Then a merge job downloads all four coverage artifacts and combines them with `istanbul-merge` or `nyc merge` to produce a single report. Without the merge step, each shard only sees its slice of files, and your thresholds fire incorrectly.

```yaml
  merge-coverage:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with:
          pattern: coverage-shard-*
          merge-multiple: true
          path: all-coverage
      - run: npx nyc merge all-coverage merged-coverage.json
      - run: npx nyc report --reporter=lcov --temp-dir=. --report-dir=coverage
```

Verify the merge produces the same total-coverage number as a single-machine run before locking in the CI shard count.

### Step 6 — Hunt open handles

```bash
npx jest --detectOpenHandles
```

If Jest prints something like:

```
Jest did not exit one second after the test run has completed.
This usually means that there are asynchronous operations that weren't stopped in your tests. Consider running Jest with `--detectOpenHandles` to troubleshoot this issue.

●  OPEN HANDLES

  ●  Timeout

      7 |   beforeAll(async () => {
      8 |     db = await openConnection();
    > 9 |   });
```

You have a handle leak. The fix almost always lives in an `afterAll` that is missing or failing silently:

```js
// Bad — connection never closed
beforeAll(async () => {
  db = await openConnection();
});

// Good
beforeAll(async () => {
  db = await openConnection();
});

afterAll(async () => {
  await db.close();
});
```

For HTTP servers:

```js
let server;

beforeAll((done) => {
  server = app.listen(0, done); // port 0 = OS-assigned, no conflicts
});

afterAll((done) => {
  server.close(done);
});
```

For timers: use `jest.useFakeTimers()` in the test and restore with `jest.useRealTimers()` in `afterEach`. A real `setInterval` that was never cleared will keep the process alive.

### Step 7 — Validate your coverage gates mean something

After raising coverage, do a spot check:

1. Pick the three highest-impact modules in your codebase.
2. Open the HTML coverage report (`coverage/lcov-report/index.html`).
3. For each module, look at uncovered branches specifically — not lines.
4. Ask: "Is this branch reachable in production? Is it a real risk?" If yes and it is uncovered, the gate was in the wrong place.
5. Write a test for that branch. Notice whether the test revealed anything. Document your finding.

This is how you build the muscle of reading coverage as a map, not a score.

---

## Produce the artifact

Below is a complete, self-contained `jest.config.ts` and a companion GitHub Actions workflow that demonstrates everything from this lesson. Copy it, fill in the marked sections, and benchmark before committing the numbers.

### `jest.config.ts`

```ts
import type { Config } from 'jest';
import { cpus } from 'os';

// A reasonable default for CI: half the cores, minimum 1
const ciWorkers = Math.max(1, Math.floor(cpus().length / 2));

const config: Config = {
  // --- Transform ---
  preset: 'ts-jest',                     // or 'babel-jest' — see L08
  testEnvironment: 'node',

  // --- Discovery ---
  roots: ['<rootDir>/src'],
  testMatch: ['**/__tests__/**/*.ts', '**/*.test.ts', '**/*.spec.ts'],

  // --- Coverage ---
  collectCoverage: true,
  coverageDirectory: '<rootDir>/coverage',
  coverageReporters: ['text', 'lcov', 'html'],
  collectCoverageFrom: [
    'src/**/*.{ts,tsx}',
    '!src/**/*.d.ts',
    '!src/**/__mocks__/**',
    '!src/**/*.stories.ts',
    // FILL IN: add your generated-file exclusions here
  ],
  coverageThreshold: {
    global: {
      branches:   70,   // TUNE: raise deliberately, not reactively
      functions:  80,
      lines:      80,
      statements: 80,
    },
    // FILL IN: add per-path gates for your highest-risk modules
    // './src/auth/': { branches: 90, functions: 95, lines: 95, statements: 95 },
  },

  // --- Performance ---
  // Benchmark with runInBand first; only add workers when it helps
  maxWorkers: process.env.CI ? ciWorkers : '50%',

  // --- Reliability ---
  // Fail a test after this many ms; catches runaway async without open handles
  testTimeout: 10_000,

  // --- Module resolution ---
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
    // FILL IN: add path aliases to match your tsconfig.paths
  },

  // --- Setup ---
  // globalSetup:  './src/test-utils/globalSetup.ts',  // one-time DB spin-up
  // globalTeardown: './src/test-utils/globalTeardown.ts',
  // setupFilesAfterFramework: ['./src/test-utils/setup.ts'],
};

export default config;
```

### `.github/workflows/test.yml` (4-shard example)

```yaml
name: Test

on: [push, pull_request]

jobs:
  test:
    name: Test (shard ${{ matrix.shard }}/4)
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false      # let all shards finish so you see all failures
      matrix:
        shard: [1, 2, 3, 4]

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      - name: Run tests (shard ${{ matrix.shard }}/4)
        run: |
          npx jest \
            --shard=${{ matrix.shard }}/4 \
            --maxWorkers=2 \
            --coverage \
            --ci

      - name: Upload coverage shard
        uses: actions/upload-artifact@v4
        with:
          name: coverage-${{ matrix.shard }}
          path: coverage/

  coverage-report:
    name: Merge coverage + enforce thresholds
    needs: test
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: npm

      - run: npm ci

      - uses: actions/download-artifact@v4
        with:
          pattern: coverage-*
          merge-multiple: true
          path: all-coverage

      - name: Merge Istanbul JSON reports
        run: |
          npx nyc merge all-coverage merged/coverage-final.json
          npx nyc report \
            --reporter=text \
            --reporter=lcov \
            --temp-dir=merged \
            --report-dir=coverage

      - name: Enforce thresholds on merged report
        # Re-run Jest in --passWithNoTests mode just to evaluate thresholds
        # against the merged coverage JSON. Alternative: use nyc check-coverage.
        run: |
          npx nyc check-coverage \
            --temp-dir=merged \
            --branches=70 \
            --functions=80 \
            --lines=80 \
            --statements=80
```

### `scripts/profile-suite.sh` — quick profiling helper

```bash
#!/usr/bin/env bash
# Usage: ./scripts/profile-suite.sh
# Produces a sorted list of slowest test files.

set -euo pipefail

npx jest --json --outputFile=.jest-results.json --coverage=false "$@" || true

node - <<'EOF'
const results = require('./.jest-results.json');
results.testResults
  .map(t => ({ ms: t.perfStats.runtime, path: t.testFilePath.replace(process.cwd(), '') }))
  .sort((a, b) => b.ms - a.ms)
  .slice(0, 20)
  .forEach(({ ms, path }) => console.log(`${ms}ms\t${path}`));
EOF
```

---

## Pitfalls

### 1. Treating coverage as a goal rather than a floor

**Symptom:** Team celebrates hitting 80%. Coverage climbs to 80.1% by adding trivial getter tests and asserting `expect(user.name).toBeDefined()` on code that can never be undefined.

**Fix:** Introduce a code-review norm: every new test must assert on a real failure path or a real return value, not merely execute a line. Coverage that rises from writing these tests is a good sign. Coverage that rises from writing "existence" tests is noise. Review your branch coverage specifically — it is much harder to game.

### 2. Forgetting to merge coverage from shards

**Symptom:** CI is green per-shard but your coverage report shows 25% because each shard only sees its own slice of source files (the un-run files in that shard register as 0%).

**Fix:** Always merge shard coverage before evaluating thresholds. The `coverage-report` job in the workflow above shows the pattern. Use `nyc merge` or `istanbul-merge` to combine the `coverage-final.json` from each shard.

### 3. Wrong `maxWorkers` for the machine

**Symptom:** CI takes longer after you "parallelized" the suite. Or your dev machine fans spin at 100% and the run is slower than before.

**Fix:** Benchmark. The rule of thumb: if your tests are CPU-bound (heavy computation, lots of transforms), more workers help. If your tests are startup-bound (many imports, big modules, complex setup), workers add overhead faster than they remove wall-clock time. Try `--runInBand`, `maxWorkers=2`, and `maxWorkers='50%'` and pick the winner for each environment separately. Use `process.env.CI` to switch between dev and CI values.

### 4. Open handles from unclosed servers or DB connections

**Symptom:** Jest prints "Jest did not exit one second after the test run has completed." The process hangs for 30 seconds before forcibly exiting.

**Fix:** Run with `--detectOpenHandles`. Read the allocation stack trace — it tells you exactly where the handle was opened. Close it in `afterAll`. If the handle is in a third-party library you don't control, use `--forceExit` as a temporary band-aid while you file the upstream issue, but do not commit `--forceExit` as a permanent fix. It masks real resource leaks.

### 5. `--forceExit` committed as a permanent fix

**Symptom:** Someone added `--forceExit` to the test script years ago. Nobody remembers why. The suite has a real resource leak that is never fixed.

**Fix:** Remove `--forceExit`, run with `--detectOpenHandles`, find and close the handle. `--forceExit` is a code smell in a committed test script — it means "we have an open handle and gave up." The leak will eventually cause flakiness or data corruption in integration tests.

### 6. Narrow `collectCoverageFrom` that misses entire modules

**Symptom:** Coverage reports 95% but a whole directory of business logic is excluded because a glob pattern was wrong.

**Fix:** After setting `collectCoverageFrom`, open the HTML report and scroll through the file list. Every file that should be tested must appear in the list — with a number, even if that number is 0%. If a file is entirely missing from the report, your glob does not match it. Add it explicitly and fix the pattern.

### 7. Stale haste/module cache causing mysterious resolution errors

**Symptom:** Tests fail with `Cannot find module './foo'` even though the file definitely exists. Clearing `node_modules` doesn't help. The error appeared after a large rename or reorganization.

**Fix:** `npx jest --clearCache`. This nukes the haste map on disk and forces a full re-crawl. Then run again. If the error was cache-related, it disappears. Make `jest --clearCache` part of your "start fresh" runbook.

### 8. `testTimeout` too short for integration tests, too long for unit tests

**Symptom (too short):** Fast machines pass; slow CI machines fail with timeout errors on tests that are actually correct.

**Symptom (too long):** A test hangs due to a bug and your CI job runs for 10 minutes before failing.

**Fix:** Set a global `testTimeout` that is generous for your slowest legitimate test. For integration tests that call real external services, override per-suite with `jest.setTimeout(30_000)` at the top of the file. Never set a global timeout so long that a hung test would go unnoticed.

---

## Terms used

**Istanbul** — The coverage instrumentation library Jest uses internally. It rewrites source files to insert counter statements before execution, then aggregates those counters into coverage reports.

**Branch coverage** — A metric counting how many logical branches (both sides of every `if`, ternary, `&&`, `||`, `??`) were executed at least once. The hardest metric to raise and the most valuable to watch.

**Statement coverage** — A metric counting how many individual statements were executed. Coarser than branches; a statement can be "covered" even if one branch within it never ran.

**Function coverage** — A metric counting how many functions/methods were called at least once. Easy to game with trivial calls; does not verify the function behaved correctly.

**Line coverage** — A metric counting source lines touched. The coarsest metric; a multi-statement line counts as covered even if most of its logic ran.

**`coverageThreshold`** — A `jest.config` key that makes Jest exit non-zero when any coverage metric falls below the configured floor. The primary mechanism for making coverage a CI gate.

**Goodhart's Law** — "When a measure becomes a target, it ceases to be a good measure." In testing: once teams optimize for a coverage number, they write tests designed to hit lines, not to find bugs.

**Worker pool** — The set of Node.js child processes Jest spawns to run test files in parallel. Each worker has isolated module state.

**`maxWorkers`** — A `jest.config` / CLI option controlling the maximum number of workers. Accepts an integer (absolute) or a percentage string like `'50%'` (fraction of CPU cores).

**`--runInBand`** — A CLI flag that disables the worker pool and runs all tests serially in the main process. Useful for debugging, benchmarking, and environments where worker overhead exceeds the parallelism benefit.

**`--shard=N/M`** — A CLI flag that tells Jest to run only the Nth slice of M total slices. Used to distribute a large test suite across multiple CI machines.

**Open handle** — Any I/O resource (server, database connection, timer, socket) that keeps Node's event loop alive after tests finish. Causes Jest to hang after a successful run.

**`--detectOpenHandles`** — A CLI flag that makes Jest track and report the allocation stack trace of any handle still open when the process would otherwise exit.

**`--forceExit`** — A CLI flag that tells Jest to call `process.exit()` after tests finish, even if open handles remain. A code smell when committed permanently — it hides real resource leaks.

**Haste map / module cache** — Jest's on-disk cache mapping module names to file paths, built by crawling the source tree. Stale after large refactors; cleared with `jest --clearCache`.

**`--ci`** — A CLI flag designed for CI environments. It fails if snapshot files are missing (instead of creating them) and disables interactive output. Always use in CI pipelines.

**`nyc`** — Istanbul's command-line wrapper, useful for merging coverage reports from multiple shards and running threshold checks outside of Jest itself.

---

## Going deeper

**Profile before you optimize.** Every tuning decision in this lesson — shard count, worker count, test grouping — should be driven by a measurement, not a guess. Keep your profiling script (`profile-suite.sh`) in the repo and run it when the suite slows down. A suite that was fast six months ago and is slow today has a specific cause; find it before reaching for configuration knobs.

**Coverage quality over coverage quantity.** Mutation testing (tools like Stryker) goes one level deeper than Istanbul: it deliberately introduces bugs into your source code and checks whether your test suite catches them. A test suite that kills 80% of mutations is meaningfully better than one that kills 40%, regardless of what both suites' Istanbul coverage reports say. Consider adding mutation testing to your pipeline for the highest-risk modules — it is the most honest answer to "does this coverage actually mean anything?"

**The next rung — L10: Owning Test Strategy and When to Leave Jest** — zooms out from the mechanics of one suite to the architecture of a testing culture: what to test where (unit vs. integration vs. E2E), how to keep a suite trustworthy as the codebase grows, and when the accumulated cost of Jest's CommonJS-first model makes Vitest a rational migration target. Everything you tuned in this lesson — thresholds, workers, sharding — becomes an input to that larger tradeoff conversation.
