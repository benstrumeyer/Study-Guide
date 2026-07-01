---
tags: [playwright, javascript, typescript, testing, e2e, concepts-ladder]
---

# Playwright — End-to-End Testing: Concepts Ladder

Playwright is Microsoft's open-source, cross-browser end-to-end testing framework. It ships its own test runner (`@playwright/test`), bundled browser binaries for Chromium, Firefox, and WebKit, and a rich toolset — Trace Viewer, UI mode, code generator — all in one install. The design premise is that E2E tests should be stable by default: auto-waiting, isolated contexts, and deterministic tooling replace the sleep-and-retry patterns that made Selenium-era suites fragile. This ladder starts at scaffold-and-run and climbs to owning a production-grade suite.

---

## Rung 1 — [Beginner] Your First Test and the Runner Mental Model

**Cluster:** Install and project scaffold (`npm init playwright@latest`), the `test()` / `describe()` / `expect()` API, running with `npx playwright test`, headed vs headless mode, the HTML report, and `npx playwright codegen` for recording interactions. Understanding that `@playwright/test` is a full test runner — not just a browser-control library — with its own process model, parallelism, and reporters built in.

Record a real flow with `codegen`, then hand-edit it into a clean named test with a descriptive title and explicit assertions; confirm it passes both headed and headless, and open the HTML report to read the per-action timeline.

---

## Rung 2 — [Beginner] Architecture and Auto-Waiting

**Cluster:** How Playwright drives browsers — out-of-process via the CDP/WebSocket protocol with bundled browser binaries — the `BrowserContext` as an isolated incognito-like session, and the five actionability checks Playwright enforces before every action: attached to the DOM, visible, stable (not animating), enabled, and receives pointer/keyboard events. Why auto-waiting replaces manual sleeps. The cardinal sin of `page.waitForTimeout()` and why it is a smell, not a solution.

Take a test littered with `waitForTimeout` calls and rewrite it to rely entirely on Playwright's auto-waiting; add a comment on each action naming which actionability checks it silently enforces, and verify the rewritten test is faster and more stable than the original.

---

## Rung 3 — [Novice] Locators and Web-First Assertions

**Cluster:** The `Locator` object as a lazy, re-evaluated query — not a captured element handle — so it always reflects the current DOM. The user-facing locator priority Playwright recommends: `getByRole`, `getByLabel`, `getByText`, `getByPlaceholder`, `getByAltText`, `getByTitle`, then `getByTestId` as the deliberate escape hatch. Strictness: a locator that matches multiple elements throws by default. Filtering and chaining locators to narrow matches. Retrying web-first assertions — `expect(locator).toBeVisible()`, `toHaveText()`, `toHaveValue()`, `toBeChecked()` — which poll until the condition is true or the timeout expires, versus non-retrying `expect(value)` assertions that check once and fail immediately.

Convert a suite of CSS/XPath selectors and non-retrying assertions into role-based locators with web-first assertions; resolve every strict-mode violation without resorting to `.first()`, and document why each locator choice survives a future DOM refactor.

---

## Rung 4 — [Novice] Fixtures and Test Isolation

**Cluster:** Built-in fixtures: `page` (fresh page per test), `context` (fresh `BrowserContext` per test), `browser` (shared browser process per worker), and `request` (an `APIRequestContext` for HTTP calls). Per-test context isolation as the default guarantee. Custom fixtures via `test.extend()`, fixture scopes (`'test'` vs `'worker'`), automatic dependency resolution and teardown ordering, and the `use()` callback pattern for setup/cleanup. Why fixtures beat `beforeEach` blobs and shared mutable globals — they compose, they're typed, and teardown is guaranteed even on test failure.

Replace a `beforeEach` blob and shared global state with typed custom fixtures — a logged-in page and a seeded entity — and prove each test still runs in full isolation by running them in random order with no shared side effects.

---

## Rung 5 — [Intermediate] Page Object Model and Suite Structure

**Cluster:** Page Object Model (POM) classes that wrap locators and actions, exposing intent-revealing methods (`loginPage.submitCredentials(user, pass)`) instead of raw selectors in spec files. Component objects for reusable widgets like nav bars or modals. The debate on keeping assertions out of POMs versus including them for shared flows; avoiding leaky abstractions and god-objects. Combining POMs with fixtures so objects arrive pre-wired and typed. The tradeoff between POM indirection and readable inline locators — knowing when POM adds clarity and when it adds friction.

Refactor a sprawling multi-step spec into Page Objects delivered through fixtures so the test body reads as business intent with zero raw selectors visible; the spec file should read like a user story, not a CSS selector hunt.

---

## Rung 6 — [Intermediate] Network Interception and Mocking

**Cluster:** Intercepting requests with `page.route(pattern, handler)`, fulfilling with mock JSON responses (`route.fulfill()`), aborting (`route.abort()`), and modifying in-flight requests (`route.continue()` with overrides). Waiting for and asserting on responses with `page.waitForResponse()` and `expect(response).toBeOK()`. Recording and replaying full page traffic with HAR files via `page.routeFromHAR()` — capture once, replay deterministically. Deciding when to mock the backend (flaky third-party APIs, billing endpoints, rate-limited services) versus testing against a real one (critical integration paths).

Make one flaky test deterministic by intercepting its backend calls: mock a fragile third-party endpoint with `route.fulfill()` and replay a captured HAR for the rest of the page's network traffic; measure before/after flake rate.

---

## Rung 7 — [Advanced] Auth and Session Reuse

**Cluster:** `storageState` as a serialized snapshot of cookies, `localStorage`, and `sessionStorage` written to a JSON file. Authenticating once in a dedicated setup project (via `project.dependencies`) and reusing the saved session across all test projects — so no test ever touches the login UI. Project dependencies to express setup→test ordering; teardown projects for post-suite cleanup (e.g., deleting seeded data). Per-role storage states for multi-user flows. Handling token expiry with a pre-test freshness check. Why the project-dependency model beats the legacy `globalSetup` function: setup runs as a real test project, so it appears in the HTML report, can be retried on failure, and is observable in the Trace Viewer.

Build a setup project that logs in once and writes `storageState` to a file; wire the main test projects to declare it as a dependency; prove the suite never performs a browser login per test, even when running fully parallel.

---

## Rung 8 — [Advanced] Parallelism, Sharding, and CI Integration

**Cluster:** Worker processes as isolated Node.js processes; file-level parallelism by default; `fullyParallel: true` to parallelize within files; `test.describe.configure({ mode: 'serial' })` to opt a block back to sequential. Choosing worker counts relative to CI runner core counts. Horizontal sharding across machines with `--shard=N/M` flags; the blob reporter (`reporter: 'blob'`) writing binary shard artifacts; `npx playwright merge-reports --reporter html ./all-blob-reports` to recombine shards into one HTML report. Retries (`retries: 2`) and the `process.env.CI` flag. Caching browser binaries in CI. Uploading trace/report artifacts for post-failure inspection.

Stand up a GitHub Actions matrix that shards the suite across multiple machines, each running parallel workers, and merges the blob reports into a single HTML report uploaded as a workflow artifact — verifiable by downloading the artifact after a failure.

---

## Rung 9 — [Expert] Traces, Debugging, and Flake Elimination

**Cluster:** The Trace Viewer — DOM snapshots at every action step, the action timeline, network waterfall, console logs, and source location — accessible offline via `npx playwright show-trace`. Capture policies: `trace: 'on-first-retry'` (recommended for CI), `'on'`, `'off'`, `'retain-on-failure'`. Video and screenshot capture policies alongside trace. UI mode (`npx playwright test --ui`) for watch-and-debug with live re-run. The Playwright Inspector launched via `PWDEBUG=1` — headed mode, zero timeout, step-through, live locator editing, and actionability log. A systematic flake-elimination method: reproduce the failure in isolation (often with `--repeat-each`), identify the cause (actionability timing, state leak between tests, ordering dependency, environment-specific rendering), fix the root, and gate on stability under load. Distinguishing a test bug from an actual app bug.

Given a test that fails only in CI, download its trace artifact, root-cause the flake using the Trace Viewer's DOM snapshots and network timeline, fix the underlying timing or isolation defect, then prove stability by running the test repeatedly with `--repeat-each` both locally and in CI.

---

## Rung 10 — [Master] Visual, Accessibility, and Suite Ownership

**Cluster:** Visual regression with `expect(page).toHaveScreenshot()` — pixel-level baseline images committed to git, masking dynamic regions with the `mask` option, disabling CSS animations via the `stylePath`/`style` option or a global stylesheet, and the CI rendering trap (baselines must match the CI renderer, so baselines are typically generated in CI and committed from there). `toMatchAriaSnapshot()` for locking down the accessible element tree structure. Accessibility scans integrating `@axe-core/playwright` — running `AxeBuilder` against a page and asserting `violations` is empty for WCAG compliance. The architect's view: where E2E sits in the test pyramid and its cost per test, suite speed budgets, ownership and triage culture (who investigates a red build), a quarantine process for known-flaky tests, and a stable-vs-coverage strategy. Component testing's availability as a first-class but separately positioned Playwright offering.

Add masked, animation-disabled visual baselines and an `@axe-core/playwright` accessibility gate to a critical user flow; then write a one-page suite-ownership policy covering speed budget, flake quarantine workflow, and baseline-update procedure — something a new team member could act on without asking.
