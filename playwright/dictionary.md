---
title: "Playwright — End-to-End Testing: Dictionary"
tags: [playwright, testing, e2e, glossary]
created: 2026-06-13
---

# Playwright — End-to-End Testing: Dictionary

An exhaustive, alphabetically sorted glossary of Playwright terms of art. One bolded term per entry, 1–3 sentences, with brief examples where they add clarity. Verified against Playwright documentation as of June 2026.

---

## A

**Accessibility scan** — the practice of running an automated audit of ARIA roles, labels, and contrast within a Playwright test, typically via a third-party library such as `axe-core` combined with `@axe-core/playwright`. The audit catches violations like missing `alt` text or insufficient colour contrast that Playwright's built-in assertions do not cover. Example: `await checkA11y(page)` after mounting a component.

**Actionability checks** — a set of pre-conditions Playwright verifies before executing any interaction (click, fill, press, etc.). The element must be attached to the DOM, visible, stable (not animating), enabled, and—for clicks—not obscured by another element. If checks do not pass within the timeout, the action throws; you never need manual `waitForElement` guards before `locator.click()`.

**Auto fixture** — a fixture declared with `{ auto: true }` that is set up for every test in its scope automatically, without the test function needing to declare it in its parameter list. Useful for cross-cutting concerns like resetting a database or injecting console-error listeners. Declared via the tuple syntax: `myFixture: [async ({}, use) => { … }, { auto: true }]`.

**Auto-waiting** — Playwright's default behaviour of polling until an element or condition becomes ready before acting on it. Every `locator.*` action and every web-first assertion retries internally until it succeeds or the configured timeout expires. Auto-waiting eliminates the need for explicit `sleep`/`waitForTimeout` calls in the vast majority of tests.

**axe-core** — an open-source accessibility rules engine maintained by Deque Systems. Playwright does not ship built-in accessibility assertions; `@axe-core/playwright` is the officially recommended integration. It exposes `checkA11y(page | locator, options)` and throws detailed violation objects. See the Playwright accessibility guide for current setup instructions.

---

## B

**Baseline snapshot** — the reference image Playwright stores on disk the first time `expect(locator).toHaveScreenshot()` or `expect(page).toHaveScreenshot()` runs. Subsequent runs compare the live capture pixel-by-pixel against this baseline; failures indicate visual regressions. Baselines are committed to source control and updated intentionally with `--update-snapshots`.

**blob reporter** — a reporter format (`reporter: 'blob'`) that serialises a test run's complete results — including attachments, screenshots, and traces — into a single binary archive. Blob reports are the primary format for distributed CI sharding: each shard writes its own blob, and `merge-reports` combines them into a final HTML or other report. The output file path can be overridden via the `outputFile` option or the `PLAYWRIGHT_BLOB_OUTPUT_FILE` environment variable.

**Browser** — a Playwright object representing a single launched browser process (Chromium, Firefox, or WebKit). A `Browser` spawns one or more `BrowserContext` instances; it is not created directly in Playwright Test — the framework manages it via the `browser` built-in fixture. Call `browser.close()` to release the process.

**BrowserContext** — an isolated browsing session within a `Browser`, analogous to an incognito profile. Each context has its own cookies, localStorage, sessionStorage, cache, and permissions. Playwright Test creates a fresh `BrowserContext` for every test by default, achieving test isolation without launching a new browser process. Multiple contexts can run concurrently inside one browser.

---

## C

**Chaining locators** — composing a child `Locator` from a parent `Locator` by calling `.locator()` on it, narrowing the search scope. Example: `page.getByRole('list').locator('li')` finds all `<li>` elements only inside the matched list. Chaining avoids ambiguous global queries and keeps selectors readable.

**CI matrix** — a CI configuration (e.g., GitHub Actions `matrix:`) that fans out Playwright runs across combinations of browser, OS, or shard index. A typical matrix runs Chromium + Firefox + WebKit and may add Windows/macOS rows. Each cell is an independent job; `merge-reports` reassembles shard results into one report.

**codegen** — Playwright's built-in code-generation tool (`npx playwright codegen [url]`), which opens a browser and records user interactions as Playwright test code in real time. The generated code uses robust locators (`getByRole`, `getByLabel`, etc.). As of recent versions codegen also has a button for picking elements to generate aria snapshot assertions.

**Component object** — an extension of the Page Object Model pattern where a class encapsulates a reusable UI component (e.g., a modal, a data table) rather than a whole page. The class holds locators and methods specific to that component and can be composed into page objects. This keeps large POMs from becoming monolithic.

**Component testing** — an experimental Playwright feature (`@playwright/experimental-ct-*` packages) that mounts individual framework components (React, Vue, Svelte, etc.) into a real browser for isolated testing. It provides a `mount` fixture; the underlying `page` and `context` fixtures are reused across tests in the same worker for speed. Check `playwright.dev/docs/test-components` for current framework support.

---

## D

**describe block** — a `test.describe('name', () => { … })` grouping that organises related tests and allows scoped `beforeAll`/`afterAll`/`beforeEach`/`afterEach` hooks. Describe blocks can be nested. `test.describe.configure({ mode: 'parallel' })` overrides parallelism just for that group.

---

## E

**expect** — the assertion entry point in Playwright Test, imported from `@playwright/test`. Calling `expect(value)` gives access to all matchers. For `Locator` and `Page` values, expect automatically uses web-first (async, retrying) matchers; for plain values it behaves synchronously like Jest. Example: `await expect(page.getByText('Done')).toBeVisible()`.

---

## F

**filtering locators** — narrowing a `Locator` that matches multiple elements using `.filter({ hasText, has, hasNotText, hasNot })`. Example: `page.getByRole('listitem').filter({ hasText: 'Checked' })` returns only list items containing that text. Filtering composes with chaining and is preferred over index-based access.

**fixture** — a named, automatically managed dependency injected into test functions via their parameter list. Playwright Test's built-in fixtures include `page`, `context`, `browser`, `browserName`, `request`, and `baseURL`. Custom fixtures are defined with `test.extend()`. Fixtures handle setup and teardown deterministically and support scoping, composition, and parallelism.

**flake / flaky test** — a test that passes and fails non-deterministically without code changes, usually due to timing issues, external state, or overly-specific selectors. Playwright's auto-waiting and web-first assertions eliminate most flake, but network latency or shared test state can still cause it. Common mitigations: increase timeout, isolate state via fixtures, use `--retries`, and track with a test quarantine.

**fullyParallel** — a `playwright.config.ts` option (`fullyParallel: true`) that runs individual tests — not just test files — in parallel across workers. By default, Playwright parallelises at the file level (all tests in a file run sequentially in one worker). `fullyParallel` spreads tests from a single file across workers, balancing load for large suites.

---

## G

**getByLabel** — `page.getByLabel(text)` — a locator strategy that finds a form control associated with a `<label>` element whose text matches. It resolves both explicit `for`/`id` associations and implicit wrapping. Preferred over CSS for form inputs because it mirrors how screen-reader users navigate.

**getByRole** — `page.getByRole(role, options?)` — the highest-priority locator strategy, querying the ARIA accessibility tree by role (e.g., `'button'`, `'textbox'`, `'heading'`) and optional attributes like `name`, `exact`, `checked`, `level`. It is the most robust selector because it reflects user-visible structure rather than internal DOM details.

**getByTestId** — `page.getByTestId(id)` — locates an element by its `data-testid` attribute (the attribute name is configurable via `testIdAttribute` in config). Useful when no semantic ARIA role or label is appropriate. Treat as a fallback; prefer `getByRole` or `getByLabel` for elements that have semantic meaning.

**getByText** — `page.getByText(text, options?)` — finds elements by their visible text content. The match is substring by default; pass `{ exact: true }` for a full-string match. Useful for asserting non-interactive text, but `getByRole` is preferred for interactive elements because text alone may match multiple nodes.

**getByPlaceholder** — `page.getByPlaceholder(text)` — locates an `<input>` or `<textarea>` by its `placeholder` attribute text. Handy when an input has a placeholder but no associated label.

**global setup** — one-time logic that runs before any test in the entire suite. The modern recommended approach is a *setup project* with `project.dependencies`; the legacy approach uses `globalSetup: './global-setup.ts'` in config. The setup-project approach is preferred because it integrates with the HTML report, allows traces, and supports fixtures.

---

## H

**HAR file** — an HTTP Archive file (JSON format) capturing all network requests and responses during a session. Playwright can record HAR via `page.routeFromHAR()` / `browserContext.routeFromHAR()`, or via `context.recordHar()`. Replaying a HAR during tests mocks the network without a live server.

**headed mode** — running tests with a visible browser window (`--headed` CLI flag or `headless: false` in config). Used during local debugging to watch tests execute; slows down CI. Playwright Inspector and `PWDEBUG` also trigger headed mode.

**headless mode** — the default: browsers run without a visible GUI, consuming less memory and CPU. All browsers Playwright supports (Chromium, Firefox, WebKit) operate headlessly; Chromium uses a dedicated headless implementation distinct from the legacy `--headless` Chrome flag.

**HTML reporter** — Playwright's built-in test reporter (`reporter: 'html'`) that generates a self-contained, interactive HTML site showing pass/fail status, timings, retries, screenshots, videos, and embedded Trace Viewer links. Generated in the `playwright-report/` directory by default. Run `npx playwright show-report` to serve it locally.

---

## L

**Locator** — the core abstraction for referencing page elements. A `Locator` is a lazy, auto-retrying handle to one or more elements matching a selector — it does not query the DOM until an action or assertion is performed. Unlike element handles, locators survive navigation and re-renders. All user-facing locator strategies (`getByRole`, `getByLabel`, etc.) return a `Locator`.

---

## M

**masking** — a `toHaveScreenshot` / `toMatchSnapshot` option that blacks out specified regions before comparison, suppressing noise from dynamic content such as timestamps, ads, or user avatars. Pass `mask: [locator1, locator2]` to the screenshot options. Masked pixels are replaced with a solid colour (magenta by default) in both baseline and live captures.

**merge-reports** — the CLI command (`npx playwright merge-reports --reporter html ./all-blob-reports`) that aggregates multiple blob report archives — typically one per CI shard — into a single unified report. Run after all shards complete, pointed at a directory containing their blob files.

---

## P

**page** — the primary built-in fixture in Playwright Test: a `Page` object representing a single browser tab, isolated inside a fresh `BrowserContext` per test. It is the entry point for navigation (`page.goto()`), interaction (`page.click()`), locators (`page.getByRole()`), and network control (`page.route()`).

**page.route()** — intercepts network requests matching a URL pattern or glob and lets the test handler them: abort, fulfill with mock data, or pass through. Example: `page.route('**/api/users', route => route.fulfill({ json: mockUsers }))`. Interception applies only to the current page; use `context.route()` for context-wide interception.

**page.waitForResponse()** — waits for a network response matching a URL, glob, or predicate and returns the `Response` object. Useful for synchronising test actions with XHR/fetch calls. Example: `const resp = await page.waitForResponse('**/api/save'); await page.click('#save-btn');` — note the `await` pattern where `waitForResponse` is called *before* the triggering action.

**page.waitForTimeout()** — pauses test execution for a fixed number of milliseconds. This is an explicit, unconditional sleep and is considered a code smell in almost all cases — prefer auto-waiting locator actions or `waitForResponse`/`waitForURL`. Legitimate uses are rare (e.g., waiting for a CSS animation with no observable DOM change).

**Page Object Model (POM)** — a design pattern where each page (or significant section) of the application is represented by a class that encapsulates its locators and user-action methods. Tests call methods like `loginPage.login(user, pass)` rather than embedding locator details inline. This centralises selector maintenance and improves test readability.

**project** — a named test configuration block inside the `projects` array of `playwright.config.ts`. Each project can specify a browser, device emulation, base URL, extra options, and dependencies. Projects are the unit of parallelism across browsers and environments; a single `npx playwright test` run executes all projects unless filtered.

**project dependencies** — the `dependencies: ['project-name']` field on a project that ensures the named project's tests complete successfully before the dependent project begins. Used to sequence a `setup` project (auth, seeding) before functional tests. If setup fails, dependent projects are skipped.

**PWDEBUG** — an environment variable (`PWDEBUG=1`) that launches tests in debug mode: the browser is headed, timeouts are disabled, and Playwright Inspector opens automatically. `PWDEBUG=console` instead makes a `playwright` helper object available in the browser's DevTools console for ad-hoc selector queries.

---

## R

**request interception** — catching outgoing HTTP requests before they reach the network, using `page.route()` or `context.route()`. The handler receives a `Route` object and can call `route.abort()`, `route.fulfill()`, or `route.continue()` (optionally with overridden headers, body, etc.). Used for mocking APIs, simulating errors, and blocking analytics calls.

**retries** — automatic re-execution of a failed test. Configured globally (`retries: 2`) or per-test/describe (`test.describe.configure({ retries: 1 })`). On each retry Playwright records a fresh trace (when `trace: 'on-first-retry'` is set). Retries help catch genuine network flake but should not substitute for fixing deterministic failures.

**route fulfillment** — responding to an intercepted request with synthetic data via `route.fulfill({ status, headers, body, json, path, response })`. `json: object` is a convenience shorthand that sets the correct `Content-Type` and serialises the object. Fulfilling short-circuits the network entirely; the browser receives the mock response as if from the server.

**routeFromHAR** — `page.routeFromHAR(harPath, options?)` / `browserContext.routeFromHAR(harPath, options?)` — replays recorded HTTP traffic from a HAR file, fulfilling matching requests from the archive instead of hitting the network. Options include `url` (glob filter) and `update` (to refresh the HAR from live traffic). Introduced as a first-class API to simplify network mocking from recordings.

---

## S

**selector** — a string that identifies DOM elements. Playwright supports CSS selectors, XPath, text selectors, ARIA selectors (`role=button[name="Submit"]`), and React/Vue component selectors (via plugins). Raw selector strings are used internally by `Locator`; the preferred public API is the semantic locator methods (`getByRole`, etc.) rather than hand-written selector strings.

**setup project** — a project in `playwright.config.ts` whose sole purpose is to run prerequisite code (authentication, database seeding) before dependent projects. It is declared with `testMatch` pointing at setup files and referenced via `dependencies` on other projects. This is the current recommended replacement for the legacy `globalSetup` hook.

**sharding** — splitting a test suite across multiple CI machines using `--shard=N/total`. Each machine runs a subset of tests (`--shard=1/4` runs the first quarter). Shards write blob reports; `merge-reports` combines them. `fullyParallel: true` improves shard balance by distributing individual tests rather than whole files.

**speed budget** — an informal ceiling on how long a test suite is allowed to take, used to guide decisions about parallelism, sharding, and which tests belong in E2E vs. unit/integration layers (the test pyramid). If the E2E suite exceeds the budget, common remedies are adding shards, increasing workers, or moving slower tests to component/unit level.

**storageState** — a JSON snapshot of cookies, localStorage, and sessionStorage captured via `browserContext.storageState({ path })`. Saved state can be passed to `BrowserContext` creation options (`storageState: 'auth.json'`) to restore a logged-in session without re-running login UI flow in every test. The `storageState` fixture can be overridden per project for multi-role suites.

**strict mode** — Playwright's default behaviour for locators: if a locator resolves to more than one element at the moment an action is performed, it throws a "strict mode violation" error rather than silently acting on the first match. This prevents tests from accidentally passing against the wrong element. Opt into a multi-element locator intentionally with `.all()` or `.nth()`.

---

## T

**teardown project** — a project configured to run *after* other projects complete, used for cleanup (removing test data, revoking tokens). Declared by setting `teardown: 'project-name'` on the project that should trigger it. The teardown project runs even when tests fail, mirroring `finally` semantics.

**test fixture** — see *fixture*. Specifically in Playwright Test, "test fixture" denotes a test-scoped fixture (the default scope): it is set up fresh before each test and torn down immediately after, regardless of pass or fail.

**test isolation** — the property that each test begins from a clean, independent state with no residual side effects from previous tests. Playwright achieves this primarily via per-test `BrowserContext` creation. Additional isolation strategies include resetting database state in `beforeEach`, using `storageState` files, and avoiding shared mutable variables across tests.

**test pyramid** — a mental model for balancing test types: many unit tests at the base (fast, cheap, isolated), fewer integration/component tests in the middle, and a lean set of E2E tests at the top (slow, expensive, end-to-end). Playwright occupies the top layer; over-investing there slows feedback loops. Speed budgets enforce this balance.

**test quarantine** — the practice of tagging known-flaky or temporarily broken tests so they are excluded from blocking CI while still being tracked. Playwright has no built-in quarantine command, but teams implement it via `test.skip()`, conditional `--grep` exclusions, or third-party reporters that mark tests as quarantined. The goal is to prevent one broken test from blocking everyone else while the root cause is investigated.

**test.extend()** — `base.extend<T>(fixtures)` — the API for creating a new, extended `test` object that adds or overrides fixtures. The returned `test` is used in spec files exactly like the built-in `test`. Example: `const test = base.extend({ myPage: async ({ page }, use) => { … } })`. Compose multiple extends to layer fixtures from different modules.

**timeout** — the maximum time (ms) Playwright waits before giving up on an action or assertion. There are four distinct timeout layers: `actionTimeout` (per action), `navigationTimeout` (per navigation), `expect.timeout` (per assertion), and `test.timeout` (total per test). Each has a separate default and can be overridden globally in config or locally per call.

**toHaveScreenshot** — `expect(locator | page).toHaveScreenshot(name?, options?)` — a visual regression assertion that captures the current pixel state and compares it to a stored baseline. Options include `threshold` (per-pixel colour tolerance), `maxDiffPixels`, `maxDiffPixelRatio`, `mask`, `animations: 'disabled'`, and `stylePath` (inject custom CSS before capture). The first run creates the baseline; subsequent runs diff against it.

**Trace Viewer** — a rich debugging UI (accessible at `trace.playwright.dev` or via `npx playwright show-trace`) that replays a recorded trace file. It shows a timeline of actions, DOM snapshots before and after each action, network log, console messages, and source location. Traces are the primary post-mortem tool for CI failures.

**trace on-first-retry** — the recommended CI tracing strategy: `trace: 'on-first-retry'` in `playwright.config.ts` records a trace only when a test is retried (i.e., it failed once). This avoids the overhead of recording traces for every passing test while ensuring a trace is always available for any test that flaked or failed.

---

## U

**UI mode** — an interactive test runner (`npx playwright test --ui`) that provides a split-pane interface: test list on the left, live Trace Viewer on the right. Tests can be run individually, filtered, and watched for file changes. Introduced as a local-development alternative to the CLI for iterative test authoring.

---

## V

**visual regression** — a class of test that catches unintended UI changes by comparing screenshots over time. In Playwright, `toHaveScreenshot` is the primary mechanism. The workflow: commit baseline images, run tests in CI, review pixel diffs on failures, and update baselines intentionally when changes are approved. Masking and `animations: 'disabled'` reduce noise.

---

## W

**waitForResponse** — see *page.waitForResponse()*.

**waitForTimeout** — see *page.waitForTimeout()*.

**web-first assertion** — any `expect(locator).*` assertion that automatically retries until the condition is met or the timeout expires, rather than checking the DOM state only once. Examples: `toBeVisible()`, `toHaveText()`, `toHaveValue()`, `toBeChecked()`. Web-first assertions are the primary mechanism for synchronising tests with async UI state without explicit waits.

**WebSocket mocking** — intercepting `WebSocket` connections via `page.routeWebSocket()` (available in recent Playwright versions). The handler can send messages to the client, intercept client messages, or close the connection — enabling full offline testing of real-time features without a live server.

**worker process** — an OS process spawned by Playwright Test to run a subset of tests. Workers are independent; each starts its own browser instance. Playwright reuses a worker across multiple test files when possible to amortise browser startup cost. The number of workers is controlled by `workers` in config (defaults to half the CPU cores) or via `--workers=N` on the CLI.

**worker-scoped fixture** — a fixture declared with `{ scope: 'worker' }` that is set up once per worker process and shared across all tests running in that worker. Useful for expensive resources like authenticated `BrowserContext` or database connections that are safe to share. Torn down when the worker exits, not between tests.

---

## X / Z

**XPath selector** — a selector string beginning with `//` or `xpath=` that Playwright evaluates against the DOM. XPath can express relationships CSS cannot (e.g., parent traversal), but it is brittle and verbose. Playwright strongly recommends semantic locators (`getByRole`, etc.) over XPath in almost all cases.

---

*Verify exact option names, default values, and any recently added APIs against the official Playwright documentation at [playwright.dev](https://playwright.dev), as the framework releases frequently.*
