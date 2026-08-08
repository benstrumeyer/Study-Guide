# Parallelism, Sharding, and CI Integration
> **Scale both ways**: workers compress wall-clock time on one machine; sharding compresses it across machines. Wire them together in CI and you get a single merged report that looks like one run.

**Tier:** Advanced  ·  **Lesson handle:** Stand up a GitHub Actions matrix that shards the suite across N machines, each running parallel workers, and merge the blob reports into a single HTML report uploaded as an artifact.

---

## Intuition

Picture a large jigsaw puzzle. One person working alone solves it in two hours. If you hand half the pieces to a friend sitting at the same table, you finish in one hour — that is vertical parallelism, two workers at the same desk. If you mail a box of pieces to someone across the country and both of you work simultaneously, then assemble the finished sections at the end, you finish even faster — that is horizontal sharding, two machines collaborating on separate slices and handing their results to a merge step.

Playwright implements exactly this two-axis model:

- **Workers** (vertical) — multiple Node.js worker processes spawned by the Playwright runner on the same machine, each owning one browser instance and pulling test files (or individual tests) from a shared queue.
- **Shards** (horizontal) — you spin up N completely independent CI jobs, each told "you are shard X of N total," and each job runs its own worker pool. At the end, a lightweight merge job gathers the shard reports and produces one unified HTML report.

The two dimensions multiply. Four shards, each using two workers, execute up to eight test files at the same time. On a large suite that is the difference between a ten-minute pipeline and a ninety-second one.

The final puzzle-assembly step is what Playwright calls **blob reports and merge-reports**: every shard produces a compact `.zip` that carries everything — results, traces, screenshot diffs — and the merge command stitches them into one HTML report as if a single runner had executed the whole suite.

---

## What's actually happening

### Worker processes

When Playwright starts, the main process reads your configuration and builds a list of test files. It then spawns worker processes — separate Node.js child processes. Each worker:

1. Opens a browser context.
2. Pulls the next test (or test file) from the shared queue maintained by the main process.
3. Runs it, reports results back, then pulls the next one.

Workers do not share memory. A global variable mutated in one worker is invisible to another. This is intentional: it forces isolation and eliminates the entire class of race conditions that plague shared-process test runners.

**Default behaviour**: Playwright runs test *files* in parallel but runs the tests *within a file* sequentially in a single worker. This is the safest default — it protects tests inside one file that were written with the assumption of sequential execution.

**`fullyParallel`**: Setting `fullyParallel: true` in the config (globally or per-project) tells Playwright to treat every individual test as independently schedulable, not just every file. This achieves the highest possible throughput but requires that all tests truly share no file-level state.

**`test.describe.configure({ mode })`**: You can override the parallelism mode at the describe-block level without changing the global config. `mode: 'parallel'` makes tests in that block run concurrently; `mode: 'serial'` forces them to run in sequence and skips later tests if an earlier one fails (useful for a deliberately ordered workflow, but a design smell in most suites).

### Worker count

The `workers` config option (or `--workers N` on the CLI) controls how many worker processes the runner spawns simultaneously. The default is "half the logical CPU cores available," which works well on a developer laptop. On CI the situation is more nuanced:

- GitHub Actions hosted runners expose a certain number of logical cores per runner tier. The exact count varies by runner type and can change; check the current GitHub Actions documentation for the specific runner you are using.
- Official Playwright docs suggest `workers: 1` in CI as the most conservative setting, citing stability and reproducibility — every test gets the full machine. Their own config examples also show `workers: process.env.CI ? 2 : undefined`, which is a reasonable middle ground for most hosted runners.
- If you are using sharding (and you should be for large suites), the worker count per shard is more important than global worker count. Two workers per shard on four shards equals eight concurrent browser contexts; that is generally within the resource budget of a standard hosted runner without starving it.

The practical rule: **start at 2 workers per shard in CI, measure wall-clock time and failure rate, then tune**. Flaky tests that only appear in CI are frequently a sign of over-parallelism starving the machine of CPU or memory.

### Sharding

When you run `npx playwright test --shard=2/4`, Playwright hashes all test files into four buckets and runs only the bucket assigned to shard 2. The hashing is deterministic: the same file always lands in the same shard for a given total, so shard assignments are stable across retries.

Important caveat: **sharding distributes by file, not by test count, unless `fullyParallel` is enabled**. If one file contains 200 tests and three files contain 5 tests each, a naive four-shard split will be badly unbalanced. With `fullyParallel: true` the scheduler distributes individual tests, which yields much better balance.

### The blob reporter and merge-reports

After each shard finishes, you need its results. The **blob reporter** writes a `.zip` file (into `./blob-report/` by default) containing the full structured result set for that shard: test outcomes, durations, error messages, and all attachments (traces, screenshots). The file is named deterministically: `report-<hash>-<shard_number>.zip`.

A separate job (the merge job) downloads all shard blobs into one directory, then runs:

```
npx playwright merge-reports --reporter html ./all-blob-reports
```

This produces the standard HTML report in `./playwright-report/` as if a single runner had done everything. The merge step itself is fast — it is just file stitching, not re-running tests.

```mermaid
flowchart TD
    A["Shard 1/4 worker pool"] --> B1["blob-report-1.zip"]
    C["Shard 2/4 worker pool"] --> B2["blob-report-2.zip"]
    D["Shard 3/4 worker pool"] --> B3["blob-report-3.zip"]
    E["Shard 4/4 worker pool"] --> B4["blob-report-4.zip"]
    B1 --> M["merge-reports job"]
    B2 --> M
    B3 --> M
    B4 --> M
    M --> H["single HTML report"]
```
*Each shard runs and reports independently; the merge job is the only step that needs all of them.*

You can also produce other output formats at merge time:

```
npx playwright merge-reports --reporter json,html ./all-blob-reports
```

### Retries and the CI flag

`retries: process.env.CI ? 2 : 0` is the canonical pattern. On CI, flakes happen: network hiccups, timing on slow runners, browser startup races. Two retries are a reasonable buffer. Locally, you want zero retries so failures surface immediately rather than silently passing on the third attempt.

Playwright sets `process.env.CI` automatically when it detects a CI environment (it reads `CI=true` from the environment, which GitHub Actions sets by default). You do not need to set it yourself.

`maxFailures: process.env.CI ? 10 : undefined` is a companion setting: bail the run after 10 failures rather than executing the remaining 500 tests in a broken-build situation. This saves runner minutes and makes broken-build signals arrive faster.

### Caching browser binaries

The official Playwright documentation explicitly recommends **against** caching browser binaries in CI. The reasoning: the time to restore a cache is comparable to the time `npx playwright install --with-deps` takes to download, and the OS-level dependencies (required on Linux) cannot be cached through the normal actions/cache mechanism. The simpler, more reliable approach is always to install fresh.

---

## The workflow (copy this)

This is the end-to-end procedure for wiring parallelism and sharding into a real pipeline.

**1. Audit your suite for parallelism safety**

Run locally with `--workers 4` and compare results to `--workers 1`. Any test that passes at 1 but fails at 4 has a shared-state dependency. Fix those first. Common causes: shared database rows without unique IDs, shared files in `/tmp`, shared in-memory singletons in the app under test.

**2. Decide on fullyParallel**

If tests within files are genuinely isolated, add `fullyParallel: true` to your `playwright.config.ts`. This unlocks balanced sharding. If any file contains ordered, dependent tests you cannot refactor, leave it off (those files will run serially within their shard).

**3. Configure the blob reporter for CI**

In `playwright.config.ts`:

```typescript
export default defineConfig({
  fullyParallel: true,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 2 : undefined,
  maxFailures: process.env.CI ? 10 : undefined,
  reporter: process.env.CI ? 'blob' : 'html',
  // ... rest of config
});
```

The `reporter: process.env.CI ? 'blob' : 'html'` line ensures blob output in CI and a human-readable HTML report locally. You can also always produce both:

```typescript
reporter: [
  ['blob'],
  ['html', { open: 'never' }],
],
```

**4. Write the GitHub Actions workflow**

Two jobs: the sharded test matrix, and the merge job that runs after.

```yaml
name: Playwright Tests

on:
  push:
    branches: [main, master]
  pull_request:
    branches: [main, master]

jobs:
  playwright-tests:
    timeout-minutes: 60
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        shardIndex: [1, 2, 3, 4]
        shardTotal: [4]
    steps:
      - uses: actions/checkout@v5

      - uses: actions/setup-node@v5
        with:
          node-version: lts/*

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps

      - name: Run Playwright tests
        run: npx playwright test --shard=${{ matrix.shardIndex }}/${{ matrix.shardTotal }}

      - name: Upload blob report
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v4
        with:
          name: blob-report-${{ matrix.shardIndex }}
          path: blob-report
          retention-days: 1

  merge-reports:
    if: ${{ !cancelled() }}
    needs: [playwright-tests]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5

      - uses: actions/setup-node@v5
        with:
          node-version: lts/*

      - name: Install dependencies
        run: npm ci

      - name: Download blob reports
        uses: actions/download-artifact@v5
        with:
          path: all-blob-reports
          pattern: blob-report-*
          merge-multiple: true

      - name: Merge into HTML report
        run: npx playwright merge-reports --reporter html ./all-blob-reports

      - name: Upload HTML report
        uses: actions/upload-artifact@v4
        with:
          name: html-report--attempt-${{ github.run_attempt }}
          path: playwright-report
          retention-days: 14
```

**5. Verify artifact availability**

After a successful run, open the Actions tab in GitHub, find the workflow run, and download `html-report--attempt-1`. Open `index.html` locally. Confirm all shards' tests appear and the shard breakdown is visible in the run metadata.

**6. Tune shard count**

The right number of shards is the smallest number that keeps total CI time under your budget. Four shards is a sensible starting point for suites with 200–500 tests. Very large suites (1000+) may need 8–16. Very small suites (< 50 tests) gain nothing from sharding and only add merge overhead — run them on one machine with workers only.

---

## Produce the artifact

The complete `playwright.config.ts` for a CI-ready suite with parallelism, sharding, retries, and the blob reporter:

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',

  // Every test is an independent unit — no file-level shared state
  fullyParallel: true,

  // Fail fast on CI after 10 failures; no limit locally
  maxFailures: process.env.CI ? 10 : undefined,

  // 2 retries in CI to absorb flakes; 0 locally for immediate feedback
  retries: process.env.CI ? 2 : 0,

  // 2 workers per shard in CI; use available CPUs locally
  workers: process.env.CI ? 2 : undefined,

  // Blob on CI so merge-reports can combine shards; HTML locally
  reporter: process.env.CI ? 'blob' : 'html',

  use: {
    baseURL: 'http://localhost:3000',
    // Capture traces on first retry so failures have evidence
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },

  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
  ],
});
```

And the companion `.github/workflows/playwright.yml` is the full YAML shown in step 4 above. The artifact name `html-report--attempt-${{ github.run_attempt }}` is deliberate: if you re-run failed jobs, you get a new artifact rather than clobbering the first run's report, so you can compare the two.

---

## Pitfalls

**Shared state between worker processes**

The most common source of parallelism-induced flakes. If your test helpers write to a shared file path (`/tmp/test-output.json`), every worker clobbles the others' files. Fix: generate unique paths per test using the test's title or a UUID, or use Playwright fixtures to scope temporary resources to the test's `testInfo.outputDir`, which is already unique per test.

**Unbalanced shards without fullyParallel**

You enable four shards but one shard consistently takes three times longer than the others. This happens when one test file contains a disproportionate number of tests and `fullyParallel` is off, so the entire file lands in one shard. Fix: either enable `fullyParallel` (preferred) or split the large file into multiple smaller files.

**`fail-fast: false` forgotten on the matrix**

Without `fail-fast: false`, GitHub Actions cancels all running shard jobs the moment one fails. The merge job then has incomplete blob data and either fails or produces a misleading report. Always set `fail-fast: false` on the matrix so all shards run to completion and the report reflects every failure.

**Uploading the report only on success**

Using `if: success()` (or omitting the `if` entirely, which defaults to `success()`) on the artifact upload step means you lose the report for failed runs — exactly when you need it most. Always use `if: ${{ !cancelled() }}`. This uploads on success and on failure, but not if the job was manually cancelled.

**Setting workers too high on hosted runners**

More workers than the runner has CPU cores causes context-switching overhead that makes tests slower, not faster, and causes timing-sensitive assertions to flake. On a standard GitHub Actions hosted Linux runner, 2 workers per shard is a safe starting point. Check current GitHub documentation for the core count of the specific runner tier you are using before pushing past 2.

**Caching browser binaries**

It seems like it would speed up installs. The official guidance is that it rarely saves meaningful time and introduces cache-invalidation complexity (the cache key must encode the exact Playwright version, and OS dependencies on Linux cannot be cached at all). Skip it and always run `npx playwright install --with-deps`.

**Retries masking real flakes**

`retries: 2` is not a cure. It is a buffer. A test that passes on the third attempt every time is a flaky test, and retries are hiding it. Playwright marks retried-and-passed tests distinctly in the HTML report — review them regularly. Lesson 9 covers flake elimination in depth.

**Blob artifact retention too long**

Blob reports are only needed for the merge job, which runs immediately after the shard jobs. Setting `retention-days: 1` on blob artifacts keeps storage costs down. The final HTML report is what you want to keep for longer — `retention-days: 14` or more.

**merge-multiple: true omitted on the download step**

`actions/download-artifact` without `merge-multiple: true` will place each artifact in its own subdirectory (`all-blob-reports/blob-report-1/`, `all-blob-reports/blob-report-2/`, etc.). Playwright's merge-reports command expects all `.zip` files to be in a single flat directory. Adding `merge-multiple: true` flattens them automatically.

---

## Terms used

**Worker process** — A child Node.js process spawned by the Playwright runner. Each worker owns one browser instance and executes tests pulled from a shared queue. Workers do not share memory.

**`fullyParallel`** — A config flag that tells Playwright to treat every individual test as independently schedulable across workers, not just every file. Enables balanced sharding.

**`test.describe.configure({ mode })`** — An API call inside a test file or describe block that overrides the parallelism mode for that scope. `'parallel'` runs tests concurrently; `'serial'` forces sequential execution and skips later tests on failure.

**Shard** — One slice of the total test suite, identified by `--shard=X/Y`. Each shard is a completely independent process (typically a separate CI job) that runs its assigned tests and produces a blob report.

**`--shard=X/Y`** — The CLI flag passed to `npx playwright test`. X is the 1-based index of this shard; Y is the total number of shards. Playwright deterministically assigns test files to shards by hashing.

**Blob reporter** — A Playwright reporter that writes a `.zip` file containing the full structured result set for one shard: outcomes, durations, error details, and all attachments. Designed to be the input for merge-reports.

**`npx playwright merge-reports`** — The CLI command that reads a directory of blob `.zip` files (one per shard) and produces a unified report in any output format (`html`, `json`, etc.). Run once per CI pipeline after all shards complete.

**`fail-fast: false`** — A GitHub Actions matrix strategy option that prevents GitHub from cancelling running matrix jobs when one job fails. Required for sharding so all shards complete and the merge job has a complete dataset.

**`if: ${{ !cancelled() }}`** — A GitHub Actions step condition that runs the step on success and on failure, but not if the job was manually cancelled. The correct condition for artifact upload steps.

**`merge-multiple: true`** — An option on `actions/download-artifact` that flattens multiple matching artifacts into a single directory rather than placing each in its own subdirectory.

**`retries`** — The number of times Playwright re-runs a failed test before marking it as a failure. Distinct from re-running the whole suite; each retry is the same test on the same worker. Results of retried tests are tracked separately in reports.

**`maxFailures`** — A config option that aborts the run after N test failures. Prevents a completely broken suite from consuming all available runner minutes.

**`trace: 'on-first-retry'`** — A `use` option that records a Playwright trace only when a test is being retried. This means every retried failure has a trace attached, without the storage overhead of tracing every test.

---

## Going deeper

This lesson wired the pipeline. The next rung — Lesson 9, *Traces, Debugging, and Flake Elimination* — teaches you what to do with the artifacts once the pipeline delivers them: replaying traces in the Trace Viewer, using UI mode during development, and following a disciplined loop that fixes the root cause of flakes rather than absorbing them with retries.

For pipeline tuning beyond what this lesson covers: read the GitHub Actions documentation on hosted runner hardware specs (core counts change with pricing tiers and are not reproduced here), and study the Playwright release notes for changes to the sharding algorithm — the hash-based file distribution has been refined across versions and `fullyParallel` sharding behavior in particular has evolved.

Two references to bookmark:
- [Playwright parallelism docs](https://playwright.dev/docs/test-parallel) — workers, fullyParallel, serial mode
- [Playwright sharding docs](https://playwright.dev/docs/test-sharding) — --shard flag, blob reporter, merge-reports, full GitHub Actions YAML
