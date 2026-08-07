# Playwright: End-to-End Testing, Zero to Suite Owner

Playwright is Microsoft's open-source, cross-browser end-to-end testing framework. It ships its own test runner (`@playwright/test`), bundled browser binaries for Chromium, Firefox, and WebKit, and a full toolset — Trace Viewer, UI mode, code generator — in one install. Its founding premise: E2E tests should be stable by default. Auto-waiting, isolated browser contexts, and deterministic tooling replace the sleep-and-retry patterns that made Selenium-era suites fragile.

By the end of this lesson you will be able to: scaffold and run a Playwright suite; understand *why* it doesn't need sleeps; write locators and assertions the way a screen reader "sees" a page; share setup through typed fixtures instead of brittle hooks; structure a growing suite with Page Objects; make network-dependent tests deterministic; reuse authenticated sessions across a whole suite; scale a suite across CI workers and machines; diagnose and eliminate flake using recorded evidence; and finally, own a production suite — visual regression, accessibility gating, and the policy that keeps a fast suite trustworthy for years.

The ten levels build directly on each other: 1–2 give you the runner and its waiting model: the physics of the tool. 3–4 give you the vocabulary (locators, assertions) and the isolation primitive (fixtures) every later pattern depends on. 5–6 are about structuring growing suites and taming the network. 7–8 are about running at scale — real auth, real CI. 9–10 are the "own it" tier: turning failures into evidence, and turning a working suite into durable infrastructure.

## How to use this lesson

Read top to bottom once for the full arc, then use it as a reference — ask to go deeper on any concept, or ask "quiz me on level N" to test retention. Every command, API name, and default mentioned here comes from the source guide; where the source explicitly says "verify against current docs" (defaults, experimental features), that hedge is preserved rather than treated as fact.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Scaffold a project, write/run a test, read the HTML report, use codegen |
| 2 | Beginner | Explain out-of-process architecture and auto-waiting; kill `waitForTimeout` |
| 3 | Novice | Use role-based locators and web-first (retrying) assertions correctly |
| 4 | Novice | Replace `beforeEach` blobs with typed, scoped, composable fixtures |
| 5 | Intermediate | Structure a suite with Page Objects + Component Objects delivered via fixtures |
| 6 | Intermediate | Intercept, mock, and replay network traffic to make tests deterministic |
| 7 | Advanced | Authenticate once via a setup project; reuse `storageState` suite-wide |
| 8 | Advanced | Tune workers, `fullyParallel`, sharding, and CI integration |
| 9 | Expert | Use Trace Viewer / UI Mode / Inspector to root-cause and eliminate flake |
| 10 | Master | Ship visual regression + accessibility gates; write suite-ownership policy |

---

## Level 1 — Beginner: Your First Test and the Runner Mental Model

**Capability:** Scaffold a project with `npm init playwright@latest`, write a `test()` block with a basic `expect`, run it with `npx playwright test`, and open the HTML report. Understand `@playwright/test` as a full runner, not a browser library. Know headed vs headless and have used `codegen`. Navigate `playwright.config.ts` without panic.

**Cluster:** install/scaffold, `test()`/`describe()`/`expect()`, `npx playwright test`, headed vs headless, the HTML report, `npx playwright codegen`.

### Teaching

The core mental shift: `@playwright/test` is not "a library for controlling browsers" — it is a *test runner*, structurally comparable to Jest or Vitest, except built so deeply into the browser layer that it knows whether a button is actually clickable before it tries. There's a lower-level `playwright` package for scripting/scraping where you manage browser lifecycle yourself, but in a test suite you import from `@playwright/test`, never `playwright` directly — mixing them up is a classic first mistake (you get missing `test`/`expect` errors, or tests that silently produce no reporter output).

Running `npm init playwright@latest` prompts for TypeScript/JS, a tests folder, GitHub Actions, and browser downloads, then produces `playwright.config.ts` (the single source of truth for browsers/projects, timeouts, base URL, retries, reporters), an example spec, and downloads Chromium/Firefox/WebKit binaries into a local cache (not `node_modules`) — Playwright-tuned builds, not whatever's on your system.

`test(name, async ({ fixtures }) => {...})` declares a test; the name shows up in reports, and the callback receives injected fixtures (the full subject of Level 4 — for now, just `page`). `test.describe()` groups tests under a heading for the report — purely organizational, it does **not** share state between tests (every test still gets a fresh context). `expect()` is the assertion entry point: against `Locator`/`Page` subjects, most matchers are **web-first** — they retry until true or timeout, rather than checking once. Against plain values, `expect` behaves like a normal one-shot Jest-style assertion. This retrying-vs-one-shot distinction is introduced here and becomes central in Level 3.

Headless (default, no rendered pixels, faster, what CI uses) vs headed (`--headed`, visible window, for watching tests run locally) are two configurations of the same test, not different test types — a test that only passes headed is hiding a real bug behind the UI.

The CLI surface worth knowing cold: `npx playwright test` (run everything), `--headed`, a specific file path, `-g "name"` (grep-filter by test name), `--project=chromium` (one browser), `--ui` (interactive UI mode with a built-in trace viewer), `--reporter=list`, and `npx playwright show-report` (open the last HTML report manually — it does **not** auto-open on a fully green run, only on failures, which surprises people into thinking no report was generated).

`codegen` (`npx playwright codegen <url>`) opens a live browser plus the **Playwright Inspector**, and emits Playwright code as you click and type — favoring role-based locators over brittle CSS where it can. Its output is a first draft, not a finished test: it captures *what you did*, not *what you meant to assert*. The job afterward is to name the test meaningfully, add real `expect()` assertions, strip noise the recorder added defensively, and clean up any CSS-selector fallbacks.

### Prove it

Scaffold a project, record a real flow with `codegen`, hand-edit it into a named test with real assertions (a URL assertion plus a content assertion, not just navigation), confirm it passes both `--headed` and headless, and open the HTML report to inspect its per-action timeline.

---

## Level 2 — Beginner: Architecture and Auto-Waiting

**Capability:** Explain how Playwright drives browsers out-of-process (CDP/WebSocket, bundled binaries), what a `BrowserContext` is and why each test gets its own, and the actionability checklist Playwright enforces before every action. Treat `waitForTimeout` as a code smell you can articulate the cost of.

**Cluster:** out-of-process architecture (CDP/WebSocket), bundled browser binaries, `BrowserContext` isolation, the five actionability checks (attached, visible, stable, enabled, receives events), why auto-waiting replaces sleeps, `waitForTimeout` as anti-pattern.

### Teaching

Three processes are alive during a test run: your test process (Node, running your code), the Playwright server (a thin lifecycle manager, usually embedded), and the actual bundled browser binary running as its own OS process. Your code never touches the browser directly — it talks over a **persistent WebSocket** using the **Chrome DevTools Protocol (CDP)** for Chromium (equivalent vendor protocols for Firefox/WebKit). This is fundamentally different from Selenium WebDriver Classic's one-HTTP-request-per-action model: the persistent channel means Playwright can inject JS, watch DOM mutations, and get precise animation-frame callbacks — all without polling on a timer. *That's* the substrate auto-waiting is built on.

The object hierarchy: `Browser` → `BrowserContext` → `Page` → `Frame`. A `BrowserContext` is an incognito-window-taken-to-an-extreme: fully isolated cookies, cache, localStorage, sessionStorage, service workers, permissions — nothing leaks between contexts even inside the same browser process, and creating one is cheap (milliseconds, no new process). This is *why* each Playwright test gets a fresh context by default, and it's structural isolation, not procedural (no logout-page navigation or storage-clearing hooks needed). A newcomer mistake: assuming tests in the same file share a session the way older tools might — they don't; test B never inherits test A's login.

**Actionability checks** are the pre-conditions Playwright verifies before firing any action, evaluated in a polling loop driven by the browser's own requestAnimationFrame cycle (not sleep-then-recheck):
- **Attached** — in the DOM, not detached by a re-render.
- **Visible** — non-empty bounding box, not `display:none`/`visibility:hidden`/zero-size.
- **Stable** — bounding box unchanged across consecutive animation frames (done animating).
- **Enabled** — not `disabled`.
- **Receives events** — a hit-test at the element's center confirms it (not something overlapping it) would get the pointer event.
- **Editable** — (for `fill`/`clear`) not `readonly`/`disabled`.

Which checks apply depends on the action (click needs stability + receives-events; fill needs editable). Default action timeout is 30 seconds (verify current docs — it's configurable and can shift between versions); if checks never pass, Playwright throws a `TimeoutError` naming which check failed.

Why `waitForTimeout` is the cardinal sin, concretely: it's wrong on slow machines (too short → flaky CI), wrong on fast machines (too long → wastes minutes across hundreds of tests), and it **hides the real problem** — if you think you need a sleep, something is either animating (stability check already handles it), loading over network (use `waitForResponse` or a web-first assertion), or your test is coupled to implementation timing rather than observable state. The sleep suppresses the symptom; the underlying flaky assumption survives. Note also that `page.waitForTimeout()` is Playwright's *own* fixed-duration pause — switching from raw `sleep` to `page.waitForTimeout` fixes nothing, it's the identical anti-pattern with a Playwright-flavored name. A related but subtler trap: `page.goto()` resolving (load event fired) does not mean the app has *hydrated* — a button can be visible and technically clickable in the DOM before its JS event listener attaches. The fix there is waiting for a signal that hydration completed (a specific element rendering), not more sleep.

### Prove it

Take a test littered with `waitForTimeout` calls, rewrite it to rely entirely on auto-waiting, and comment each remaining action with which actionability checks it now silently relies on. Run it three times to confirm the removed sleep wasn't masking a real race.

---

## Level 3 — Novice: Locators and Web-First Assertions

**Capability:** Reach for user-facing locators first (`getByRole`, `getByLabel`, `getByText`, `getByPlaceholder`), treat `getByTestId` as a deliberate escape hatch. Understand `Locator` as a lazy re-evaluated query, locator strictness, and web-first vs one-shot assertions.

**Cluster:** `Locator` as lazy query, the locator priority ladder (`getByRole` → `getByLabel` → `getByText` → `getByPlaceholder` → `getByAltText` → `getByTitle` → `getByTestId`), strict mode, filtering/chaining locators, web-first vs non-retrying assertions.

### Teaching

A `Locator` is a *recipe*, not a captured reference. `page.getByRole('button', { name: 'Submit' })` returns immediately without touching the DOM; only when you call `.click()`, `.fill()`, or pass it to `expect()` does Playwright evaluate the recipe against the live DOM — and it re-evaluates on every retry during auto-waiting and every polling cycle during assertion retrying. This is exactly why locators survive re-renders and navigation where a captured element handle would go stale: you're describing "the person in the red coat," not photographing the room once.

Playwright enforces **strict mode**: if a locator's recipe matches more than one element at action time, it throws a strict-mode-violation error rather than silently acting on the first match. This is a feature, not friction — an ambiguous locator usually means the test is targeting the wrong concept.

The locator priority ladder, in order: `getByRole(role, { name })` (queries the ARIA accessibility tree — the default, most robust choice because it reflects user-visible structure, not DOM internals); `getByLabel(text)` (form controls via associated `<label>`); `getByPlaceholder(text)`; `getByText(text)` (substring by default, `{exact:true}` for full match — best for non-interactive content); `getByAltText(text)`; `getByTitle(text)`; and finally `getByTestId(id)` — the deliberate escape hatch for elements with no accessible role, label, text, or alt (an icon-only button, a drag handle). The Playwright team explicitly positions `getByTestId` as a legitimate, stable app-test contract — not a cop-out — but the discipline is to use it *only* when semantic alternatives genuinely don't apply, and to leave a comment explaining why when you do (it's often a sign an `aria-label` is missing and worth fixing). Raw CSS/XPath selectors are still supported but are the last resort — they encode implementation details ("second button in a div with this exact class") rather than user-facing meaning, so a designer renaming a class breaks the test even though nothing the user cares about changed.

Composing locators: **chaining** (`page.getByRole('listitem').getByRole('button', {name:'Delete'})`) narrows into nested DOM scope; **`.filter({hasText, has, hasNotText, hasNot})`** narrows a locator by an extra condition without nesting (e.g. find the list item containing "Alice," don't nest a listitem inside a listitem — a common confusion is using chaining when you meant filtering); **`.and(other)`** requires both conditions on the same element; **`.or(other)`** matches either — useful for pages with two valid states, though heavy use signals unclear test intent.

Web-first assertions — `toBeVisible()`, `toHaveText()`, `toHaveValue()`, `toBeChecked()`, `toHaveCount()`, `toHaveAttribute()`, `toHaveClass()`, `toHaveURL()`, `toHaveTitle()` — re-evaluate the locator on each poll and retry until the condition holds or the assertion timeout (default 5s, verify current docs) expires, throwing a rich diff on timeout. Negated forms (`not.toBeVisible()`) also retry — they keep polling until the condition becomes *false*, which is the correct tool for "wait for the spinner to disappear," replacing a sleep-then-check pattern entirely. Contrast this with **non-retrying assertions**: `expect(value).toBe(x)` against an already-resolved plain value checks once, immediately. The rule of thumb: if the left side is a `Locator`, use a web-first assertion; if it's a value you've already extracted (like `.count()` or `.getAttribute()`), a plain assertion is fine — but using a one-shot extraction (`expect(await locator.textContent()).toBe(...)`) against dynamic content is one of the most common sources of flake, because it captures a single instant that can race the actual UI update.

### Prove it

Convert a suite of CSS/XPath selectors and non-retrying `expect`s into role-based locators with web-first assertions. Resolve every strict-mode violation by narrowing the locator (parent scoping, `.filter()`, adding `{name}`) rather than reaching for `.first()`; document why each surviving locator choice will hold up under a future DOM refactor.

---

## Level 4 — Novice: Fixtures and Test Isolation

**Capability:** Use built-in fixtures (`page`, `context`, `browser`, `request`); understand per-test isolation as the default guarantee. Write custom fixtures with `test.extend()`, understand `test` vs `worker` scope, dependency resolution, and why fixtures beat `beforeEach` blobs.

**Cluster:** built-in fixtures and their scopes, `test.extend()`, the `use()` setup/teardown pattern, fixture scopes, automatic fixtures, dependency resolution and ordering, fixtures vs `beforeEach`.

### Teaching

The function arguments `page`, `context`, `browser`, `request` you've been using since Level 1 are fixtures — values the runner provisions for you, not things you construct. Of the four built-ins, `browser` is **worker-scoped** (one launched process shared across all tests running in that worker — expensive, so reused), while `context` and `page` are **test-scoped** (fresh per test — cheap, so never shared). This scope split is the actual mechanism behind test isolation: every test gets its own `BrowserContext`, and that's what makes parallel execution safe without extra code.

`test.extend()` defines custom fixtures. Each fixture is an async function receiving its declared dependencies and a `use` callback: code *before* `await use(value)` is setup, the value is handed to the test at that call, and code *after* `use()` returns is teardown — guaranteed to run even if the test throws. This "compute setup, yield, cleanup" shape is the single idiom you reuse for every fixture you ever write.

Scope is declared with a tuple: `myFixture: [async ({}, use) => {...}, { scope: 'worker' }]`. `test`-scope (default) means fresh setup/teardown per test — full isolation, no sharing. `worker`-scope means set up once when the worker starts, torn down when it exits, shared across every test that worker runs — the right place for genuinely expensive, safely-shareable setup like an auth token or DB connection, and the *wrong* place for anything mutable that a test might change (a shared `{items: []}` object at worker scope lets tests pollute each other — keep mutable state test-scoped). Note also a hard runtime/type-level rule: a worker-scoped fixture cannot depend on a test-scoped fixture (like `page`), because the worker fixture outlives any individual test.

**Automatic fixtures** (`{ auto: true }`) are provisioned for every test even when not listed in the test's parameter list — useful for cross-cutting concerns like resetting a DB or capturing console errors, infrastructure every test needs silently.

The runner resolves the full fixture dependency graph before any test runs: if `loggedInPage` depends on `page` and `authToken`, it provisions dependencies first, runs the test, and tears down in strict reverse order — you never write ordering logic yourself.

Why this structurally beats `beforeEach`/shared globals: (1) `beforeEach` results usually land in `let` variables at describe scope — any test can mutate them, and test order starts to matter; (2) you can't cleanly compose two `beforeEach` blocks from different files without nesting; (3) understanding what a test needs means reading the whole `beforeEach` chain above it, whereas with fixtures the test's parameter list *is* the dependency list — fully self-documenting. Fixtures also guarantee teardown runs on test failure, where an `afterEach` never fires if its paired `beforeEach` threw partway through.

### Prove it

Replace a `beforeEach` blob and shared global state (a logged-in `page`, a seeded entity stored in module-scope `let`s) with typed custom fixtures. Prove isolation holds by running tests in random order with no shared side effects — verify teardown fires (even after a test deliberately breaks something the fixture created) by making cleanup idempotent.

---

## Level 5 — Intermediate: Page Object Model and Suite Structure

**Capability:** Structure suites with Page Object classes wrapping locators and exposing intent-revealing methods. Use Component Objects for reusable widgets. Combine POMs with fixtures. Know where assertions belong and resist god-objects.

**Cluster:** Page Object Model classes, component objects, assertion placement (POM vs spec), avoiding leaky abstractions/god-objects, wiring POMs through fixtures, POM-vs-inline-locator tradeoff.

### Teaching

A Page Object is an ordinary class whose constructor takes a `Page` and assigns locators to `readonly` properties — safe to do because locators are lazy (Level 3), so storing them doesn't capture a stale DOM handle. Methods express **user intent**, not mechanics: `loginPage.signInAs(email, password)`, not five chained `.fill()`/`.click()` calls scattered across a spec. The payoff is concrete: when the UI changes, you edit one class instead of hunting selectors across fifty test files.

Wiring: exactly the `test.extend()` mechanism from Level 4, just yielding a constructed class instance instead of a raw value (`loginPage: async ({ page }, use) => { await use(new LoginPage(page)); }`). Because the fixture depends on the built-in `page` fixture, isolation is automatic and free — POM objects are lightweight wrappers costing essentially nothing to create. Spec files then import `test`/`expect` from your `fixtures.ts`, never `@playwright/test` directly (a common mistake: importing from `@playwright/test` in a spec silently loses access to custom POM fixtures — make it a lint rule).

**Component objects** extend the same idea to reusable widgets spanning multiple pages — a nav bar, a modal, a data table — that a full Page Object composes rather than duplicates (`class DashboardPage { nav = new NavBar(page); ... }`). Keep nesting shallow: page → widget is the right depth; a chain like `dashboardPage.layout.sidebar.nav.userMenu.avatar.dropdown` has mapped DOM nesting into class hierarchy, and any DOM restructuring now cascades through multiple layers. Component objects should reflect user-meaningful structure, not literal markup nesting.

The assertion-placement debate has a clear default: **assertions live in the spec, not in POM action methods.** Putting `expect(page).toHaveURL('/dashboard')` inside `signInAs()` couples the method to one expected outcome — a test that deliberately expects login to *fail* now can't reuse that method without the buried assertion firing and failing spuriously. The accepted exception is a narrow **guard assertion** inside a navigation method, confirming you actually landed where expected before returning control — kept minimal and commented, since it exists to prevent confusing downstream cascade failures, not to do the test's real verification work.

The god-object trap: a single 40-locator, 25-method class covering the whole app means any UI change has a blast radius of the entire file, and finding what you need takes longer than reading the raw selectors would have. Split aggressively — one class per meaningful page or widget; if a class exceeds roughly 150 lines, it's probably modeling two surfaces. The opposite trap is POM-for-everything: building a `PasswordResetPage` class for a single never-repeated test pays an abstraction cost (a file to maintain, indirection to trace) with no benefit. The governing question is always "will this selector appear in more than one test file?" — if not, an inline locator is fine and requires no guilt.

### Prove it

Refactor a sprawling multi-step spec (login → search → add to cart, all raw `page.*` calls) into Page Objects delivered through fixtures, so the spec body reads as pure business intent — zero raw selectors visible anywhere in the test file.

---

## Level 6 — Intermediate: Network Interception and Mocking

**Capability:** Intercept requests with `page.route()`, fulfill/abort/modify, wait for and assert on responses, record/replay full traffic via HAR, and judge when to mock vs test against a real backend.

**Cluster:** `page.route(pattern, handler)`, `route.fulfill()`, `route.abort()`, `route.continue()` with overrides, `route.fetch()`, `page.waitForResponse()`, HAR recording/replay via `routeFromHAR`, mock-vs-real judgment.

### Teaching

`page.route(pattern, handler)` registers a handler in the browser's CDP network layer; before a matching request reaches the network, CDP pauses it and asks your Node process what to do. The handler receives a `Route` and a `Request`, and must resolve it with exactly one of: **`route.fulfill(options)`** (return a synthetic response — the request never leaves the machine; the shorthand `json: object` sets `Content-Type` and serializes automatically); **`route.abort(errorCode?)`** (kill it with a network error, default `'failed'`); **`route.continue(overrides?)`** (forward it, optionally with modified headers/URL/method/body — e.g. injecting an auth header on every API call); or **`route.fetch()` then `route.fulfill()`** (make the real call yourself, inspect/mutate the response, then return it — useful for injecting a synthetic item into a real API's response). If a handler branch never calls one of these (e.g. an `if (POST)` branch with no `else`), the unmatched requests hang until timeout — always resolve every branch.

Patterns can be a glob string (`**/api/v2/weather*`), a regex, or a predicate function; matching is against the full URL. `page.route` scopes to one page; `context.route` scopes to every page in that `BrowserContext` — typically attached inside a fixture so a whole test group gets consistent mocking without repetition.

`page.waitForResponse(urlOrPredicate)` returns a Promise resolving to the first matching `Response` — critically, it must be **created before** the action that triggers the request (`const p = page.waitForResponse(...); await page.click(...); const resp = await p;`), because if you await the click first, the response may have already arrived and you'll wait forever. This ordering pitfall recurs throughout later levels (it resurfaces verbatim in Level 9's flake-debugging examples) — it's one of the highest-value habits to internalize early.

**HAR** (HTTP Archive) is a JSON capture of full request/response pairs from a real session. Record with `page.routeFromHAR(path, { update: true })` — this makes real network calls and writes them to the file; run once, commit the HAR, then drop the flag. Replay with `page.routeFromHAR(path)` (no `update`) — matching requests are served from the archive with zero real network calls, so the real call happens exactly once and every subsequent run is deterministic and instant. The `notFound` option controls behavior when a request isn't in the HAR: `'abort'` (loud failure — good for CI, catches a stale HAR immediately) vs `'fallback'` (passes through to the real network — good for partially-recorded sessions but risks silently hitting a live endpoint you didn't intend to call). An important caveat: Service Workers intercept requests *before* Playwright's CDP layer sees them, so `page.route`/HAR replay silently misses anything a Service Worker handles — the fix is `serviceWorkers: 'block'` on the browser context, especially important with HAR.

The judgment call — mock vs real — is not "always mock": mock at the boundary of what you don't control (third-party APIs, flaky staging, rate-limited or billing endpoints, non-deterministic data like live weather); run your own API for real (or a contract-tested fake) where the integration itself is what you're verifying, since mocking everything only proves your UI renders a hardcoded payload correctly and tells you nothing about your actual backend's real shape.

### Prove it

Make one flaky test deterministic: mock a fragile third-party endpoint with `route.fulfill()`, replay a captured HAR for the rest of the page's own traffic, and measure the before/after flake rate.

---

## Level 7 — Advanced: Auth and Session Reuse

**Capability:** Authenticate once in a dedicated setup project, serialize `storageState`, reuse it across all test projects via `project.dependencies`. Understand teardown projects, per-role storage states, and token-expiry handling.

**Cluster:** `storageState` (cookies + localStorage + sessionStorage snapshot), setup projects via `project.dependencies`, teardown projects, per-role storage states, token expiry, why setup-project beats legacy `globalSetup`.

### Teaching

`storageState` is a JSON snapshot — cookies (including HttpOnly/Secure ones JS can't read but the browser still sends), per-origin `localStorage`, and `sessionStorage` — captured via `page.context().storageState({ path })`. When a new `BrowserContext` is created with `storageState: 'file.json'` in its options, Playwright replays the entire snapshot into that fresh context before any navigation; the server sees a request with valid cookies attached and treats the session as already authenticated. Crucially, this does **not** mean reusing one context across tests — Level 4's isolation guarantee is fully intact. What changes is only what a *fresh* context is initialized with; network state, page history, and everything else stays fresh per test.

The **project-dependency model**: a `playwright.config.ts` project can declare `dependencies: ['setup']`. The runner runs the named dependency first (in full, with retries), and only proceeds to the dependent project if it passed — both show up in the HTML report. This is explicitly the modern replacement for the legacy `globalSetup` function, which runs in a bare Node process with none of the test-runner scaffolding: its failures are opaque, it can't be retried with `--last-failed`, it doesn't appear as a named report step, and it can't use `test`/`expect`. A setup *project* is a real Playwright project — its login test is traceable, retryable, and observable exactly like any other test.

A setup test looks like: navigate to `/login`, fill credentials from `process.env` (never hardcoded — inject as CI secrets), click sign-in, **wait for a reliable post-login signal** (`page.waitForURL('/dashboard')` is the most reliable, because it waits through all redirect hops), then call `page.context().storageState({ path })`. That ordering matters: serializing too early — before the redirect chain and cookie-setting complete — silently captures a logged-out state, and tests using it will start unexpectedly logged out even though "setup passed."

A `teardown: 'cleanup-project-name'` declaration on the setup project runs a separate project *after* all dependents finish, regardless of pass/fail — the right place to revoke tokens or delete seeded test data (`finally`-block semantics).

Multi-role suites use separate storage files per role (`ADMIN_AUTH_FILE`, `USER_AUTH_FILE`) written by independent `setup(...)` calls in the same setup project (Playwright can run these in parallel, halving setup time), wired as the `storageState` default per project, or overridden per-`describe` block with `test.use({ storageState: ADMIN_AUTH_FILE })` for suites that need multiple roles inside one spec file.

Token-expiry handling has three tiers depending on session lifetime: rely on a CI-only long-lived-session server flag (simplest); add a token-refresh call via the `request` fixture in a `beforeEach`; or — for the rare case where even per-suite reuse doesn't cover mid-run expiry — authenticate once **per worker** via a worker-scoped fixture rather than per-suite or per-test, trading some setup cost for guaranteed freshness within a worker's lifetime.

### Prove it

Build a setup project that logs in once and writes `storageState`; wire the main test projects to declare it as a dependency; prove the suite never performs a browser login per test even under full parallelism (e.g. temporarily assert no test ever navigates to `/login`).

---

## Level 8 — Advanced: Parallelism, Sharding, and CI Integration

**Capability:** Understand worker processes and file-level-by-default parallelism, `fullyParallel`, serial-mode overrides, tuning worker counts, horizontal sharding with the blob reporter and `merge-reports`, retries, and CI artifact hygiene.

**Cluster:** worker processes, `fullyParallel: true`, `test.describe.configure({ mode: 'serial' })`, worker-count tuning, `--shard=N/M`, blob reporter, `merge-reports`, `retries`, `process.env.CI`, browser-binary caching (or not), artifact upload.

### Teaching

Two independent scaling axes. **Workers** (vertical): separate Node.js child processes, each owning its own browser instance, each pulling the next test/file from a shared queue and reporting back — no shared memory between workers, which structurally eliminates a whole class of cross-test race conditions. Default behavior is **file-level** parallelism: files run in parallel across workers, but tests *within* one file run sequentially in a single worker (the safe default, protecting files written assuming sequential execution). `fullyParallel: true` (global or per-project) treats every individual test as independently schedulable across workers — highest throughput, but requires tests to truly share no file-level state. `test.describe.configure({ mode: 'parallel' | 'serial' })` overrides this locally per block; `'serial'` forces sequence and skips later tests on an earlier failure — useful for a deliberately ordered workflow, but a design smell in most suites.

Worker count (`workers` config / `--workers N`) defaults to roughly half the logical CPU cores locally. On CI, official guidance leans conservative — some Playwright examples even show `workers: 1` for maximum stability/reproducibility, others use `process.env.CI ? 2 : undefined` as a middle ground. When sharding is in play, per-shard worker count matters more than a single global number; the practical rule given is **start at 2 workers per shard in CI, measure wall-clock and failure rate, then tune** — CI-only flakiness is frequently over-parallelism starving CPU/memory, not a real test bug.

**Sharding** (horizontal) splits the suite across independent CI jobs: `--shard=2/4` runs only the deterministic bucket assigned to shard 2 of 4 (same file always lands in the same shard for a given total, so retries land consistently). Critical caveat: sharding distributes by **file**, not by test count, unless `fullyParallel` is enabled — one 200-test file and three 5-test files split across 4 shards badly imbalances load unless `fullyParallel` lets the scheduler distribute individual tests.

Each shard writes a **blob report** (`reporter: 'blob'`) — a `.zip` archive bundling every result, screenshot, and trace for that shard, deterministically named `report-<hash>-<shard>.zip`. A separate merge job downloads all shard blobs into one flat directory and runs `npx playwright merge-reports --reporter html ./all-blob-reports`, producing the standard HTML report as if a single runner had done everything — the merge itself is just fast file-stitching, no re-running tests.

`retries: process.env.CI ? 2 : 0` is the canonical split: real flakes (network hiccups, slow-runner timing) get a buffer on CI, while locally you want zero retries so failures surface immediately instead of silently passing on attempt three. Playwright detects and sets `process.env.CI` automatically. `maxFailures: process.env.CI ? 10 : undefined` bails a badly-broken run early, saving runner minutes.

On caching browser binaries: official guidance is explicitly **against** it in CI — cache-restore time is comparable to a fresh `npx playwright install --with-deps`, and Linux OS-level dependencies can't be cached through the normal `actions/cache` mechanism anyway, so a fresh install is simpler and just as fast.

A full GitHub Actions pattern: a matrix job with `strategy.fail-fast: false` (essential — without it, one shard failing cancels all other shards mid-run, leaving the merge job with incomplete data) running `--shard=${{matrix.shardIndex}}/${{matrix.shardTotal}}` and uploading its blob report with `if: ${{ !cancelled() }}` (uploads on both success and failure — using bare `if: success()` loses exactly the report you need when something breaks) and short `retention-days` (blobs are only needed briefly by the merge job); then a `merge-reports` job that downloads all blob artifacts with `merge-multiple: true` (without it, `actions/download-artifact` nests each artifact in its own subdirectory, which `merge-reports` doesn't expect) and uploads the final HTML report with a longer retention.

### Prove it

Stand up a GitHub Actions matrix that shards the suite across multiple machines, each running parallel workers, and merges the blob reports into a single HTML report uploaded as a workflow artifact — verify by downloading the artifact after a run and confirming every shard's tests are represented.

---

## Level 9 — Expert: Traces, Debugging, and Flake Elimination

**Capability:** Use Trace Viewer to root-cause a CI-only failure via DOM snapshots, timeline, network, and console; configure capture policies deliberately; use UI mode and the Inspector; follow a systematic flake-elimination method that fixes root causes rather than masking them.

**Cluster:** Trace Viewer (DOM snapshots, action timeline, network waterfall, console, source), trace/screenshot/video capture policies (`on-first-retry`, `on`, `off`, `retain-on-failure`), UI mode, Playwright Inspector / `PWDEBUG=1`, systematic flake-elimination method, distinguishing test bugs from app bugs.

### Teaching

A trace archive is a self-contained `.zip`, written after a test finishes (pass or fail, if enabled), containing: **action entries** (every click/fill/goto/expect with start time, duration, locator string, pass/fail); **DOM snapshots** before/after each action, rendered as interactive frozen pages you can inspect attributes and computed styles on; **screenshots** per action; a full **network log** (method, URL, status, timing, headers, bodies); **console messages** interleaved with Playwright's own internal wait log; and **source location** linking back to the exact test line. Open it with `npx playwright show-trace path/to/trace.zip` or via a "Traces" link embedded next to every failed/retried test in the HTML report.

The viewer's four panels: the **timeline strip** (action blocks sized by duration, with screenshot thumbnails to visually scan for the break point); the **actions list** (chronological API calls; orange status means the action eventually succeeded but only after auto-wait retries — your primary timing-flake signal); the **DOM snapshot** (toggle Before/After, locator highlighted — zero or multiple highlights is immediate evidence of a bad selector); and the **Network/Console/Source/Call tabs**. The **Call tab's auto-wait log** is the single most diagnostic artifact here: a line like `"attempt 1: not attached; attempt 4: attached, not visible; attempt 9: visible, enabled — action fired"` tells you the element was racing the action; zero attempts followed by a failed assertion tells you the issue isn't visibility, it's application *state*.

Capture policies live under `use.trace`: `'off'` (never), `'on'` (every test, every run — explicitly discouraged as a permanent CI setting because it produces gigabytes of artifacts and slows the runner via I/O), `'retain-on-failure'` (only if the test ultimately fails after all retries — the right choice if you run with zero retries), `'on-first-retry'` (the canonical CI recommendation: if a test passes first try you don't need evidence; if it fails, the first retry captures a trace, guaranteeing evidence for every flake at a fraction of `'on'`'s storage cost), and `'on-all-retries'`. `screenshot` and `video` follow the same policy vocabulary; video is heavier but captures animations/transitions DOM snapshots handle poorly — a common compromise is trace-always-on-retry with video reserved for the most unstable tests.

**UI Mode** (`npx playwright test --ui`) is an Electron app wrapping the same Trace Viewer engine, built for active development: watch mode (auto-rerun on save, appending a new trace entry each run for before/after comparison), a filter bar, step-forward/backward controls syncing all panels, and a live **locator-picker** — hover an element, get the recommended role-based locator, or type a locator and see matches highlighted live before pasting it into a test.

The **Inspector**, triggered by `PWDEBUG=1`, forces headed mode, disables all timeouts, and opens automatically with Resume/Step-over controls and the same Pick-Locator tool — useful for slowing a run to human speed against a highly dynamic DOM. `PWDEBUG=console` is lighter: it exposes a `playwright` helper (`window.playwright`) in DevTools so you can test selectors from the console without pausing execution. Critically, `PWDEBUG=1` must never leak into CI config — with timeouts disabled, a paused run hangs indefinitely until the CI job itself times out.

The systematic flake-elimination loop: configure `trace: 'on-first-retry'` and real `retries` in CI beforehand (you cannot debug blind); let CI actually produce the failure rather than burning time trying to reproduce locally first; download and open the trace; find the first red action and read its Call-tab auto-wait log; classify the root cause into one of five buckets — slow CI rendering (many retries, eventual success → use a role locator + adequately-timed web-first assertion), a race in app state (assertion fires immediately with a wrong value → swap a one-shot read for a retrying `toHaveText`), a test-isolation leak (passes alone, fails after another test → move shared state into properly-scoped fixtures), a hard-coded wait too short for loaded CI machines (delete it, use `waitForResponse`/a web-first assertion), or an order dependency (a test assumes data a prior test created → have each test create its own data via a fixture); fix the *root cause*, never add a retry or a sleep as the fix; then stress-test with `--repeat-each=20 --workers=4` locally, and — because local stress runs are strong evidence, not a guarantee, given CI's different CPU/memory contention — watch the next several real CI runs before removing any quarantine tag.

Distinguishing a test bug from an app bug: the trace shows what the browser *did*, not what the app *should* have done. If the Network tab shows the underlying request actually succeeded (200/201, correct body) and only the rendering lagged, that's a test-timing bug to fix in the test. If the request itself returned a 500, the app is genuinely broken and the test is correctly catching a real regression — never patch the test to paper over that.

### Prove it

Given a test that fails only in CI, download its trace artifact, root-cause the flake using the Trace Viewer's DOM snapshots and network timeline, fix the underlying timing/isolation defect at the source, then prove stability by running the fixed test repeatedly with `--repeat-each` both locally and across several subsequent CI runs.

---

## Level 10 — Master: Visual, Accessibility, and Suite Ownership

**Capability:** Add visual regression baselines with masking and animation-freezing, add `@axe-core/playwright` accessibility gates, and reason at the architect level about test-pyramid placement, speed budgets, flake quarantine, and baseline-update process.

**Cluster:** `expect(page).toHaveScreenshot()`, masking, animation-disabling (`animations:'disabled'`, `stylePath`), the CI rendering trap and platform-specific baselines, `toMatchAriaSnapshot()`, `@axe-core/playwright` / `AxeBuilder`, test-pyramid placement, speed budgets, flake quarantine, stable-vs-coverage strategy, component testing's positioning.

### Teaching

`toHaveScreenshot(name, options?)` is Playwright's built-in visual regression assertion. First run: no baseline exists, so it captures one, writes it to `__screenshots__` (or your configured `snapshotDir`/`snapshotPathTemplate`), and **fails deliberately** — forcing you to review and commit the image rather than silently trusting whatever rendered. Subsequent runs pixel-compare a fresh capture against the committed baseline using `pixelmatch` in YIQ color space; `threshold` (default 0.2, per-pixel tolerance) and `maxDiffPixels` (an absolute cap) control sensitivity, settable per-assertion or globally under `expect.toHaveScreenshot` in config.

**Masking** (`mask: [locator1, locator2]`) paints a locator's bounding box a solid color before comparison, normalizing dynamic content (timestamps, avatars, live counters) so it can't cause spurious diffs — it doesn't skip the region, it neutralizes it in both images. **Animation handling**: `animations: 'disabled'` is the default and freezes CSS animations/transitions before capture, but it does *not* catch JavaScript-driven animation (a carousel, a skeleton loader mid-frame) — for that you inject a global freeze stylesheet via `stylePath`, and separately wait for an explicit "content loaded" signal before the shot fires.

The **CI rendering trap** is the single most common visual-test failure mode: anti-aliasing, font hinting, and GPU compositing differ across macOS/Linux/Windows, so a baseline captured on a developer's Mac will show hundreds of "different" pixels on Linux CI even though nothing actually changed. The fix is structural, not tolerance-tuning: **generate and update baselines inside the same Docker/CI environment that runs the tests**, never locally, and commit what comes out of that container. If you must support multiple platforms, `snapshotPathTemplate` can bake `{platform}`/`{projectName}` into the file path so each OS/browser combination maintains its own baseline set. `toMatchAriaSnapshot()` is a related but distinct tool that locks down the accessible element-tree *structure* rather than pixels — useful where you care that the right roles/labels exist, not that the rendering is pixel-identical.

Accessibility: Playwright ships no built-in a11y assertions; the officially recommended integration is `@axe-core/playwright`, wrapping Deque's `axe-core` engine (the same engine behind Lighthouse and browser extensions) via a chainable `AxeBuilder`. Usage: `new AxeBuilder({page}).withTags([...]).exclude(...).analyze()`, then `expect(results.violations).toEqual([])`. `.withTags()` scopes the scan to WCAG rule sets (`wcag2a`, `wcag2aa`, `wcag21a`, `wcag21aa` are the common baseline set — verify the current tag list, it expands with axe releases); `.exclude()` and `.disableRules()` let you carve out known/third-party violations, but each exclusion should carry a linked ticket and an expiry — it's easy for a "temporary" disabled rule to become permanent while real regressions hide behind it. A related pitfall: running axe against a page that's silently in a broken/error state (a JS crash collapsed half the DOM) can *pass* trivially because axe only scans what's actually present — always assert a real content element is visible before running the scan, so you know you're auditing a correctly-rendered page.

At the architect level: the **test pyramid** places E2E at the narrow, expensive apex — typically 5–10% of total test count — covering only flows the business genuinely cannot ship without, while unit/integration tests do the bulk of the verification work cheaply. An E2E suite that takes 45 minutes and flakes 15% of the time is described as *worse than no suite at all*, because it trains engineers to stop trusting (and eventually stop waiting for) the signal. A **speed budget** is a hard, stated ceiling (e.g. "critical path ≤10 min, full suite ≤20 min with sharding") that acts as a forcing function: a PR that would breach it forces a real conversation about sharding more or whether the new test belongs at the E2E layer at all — without a stated number, suites drift toward slow by default. **Flake quarantine** is a defined, *time-boxed* process, not an informal "we'll get to it": a test needing a retry to pass on two consecutive CI days gets auto-tagged and moved off the blocking pipeline into its own project, a ticket is filed against the last author, and there's a hard deadline (commonly one sprint) after which an unfixed quarantined test is simply deleted — deletion here is framed as *keeping the suite trustworthy*, not as failure. The **baseline-update workflow** mirrors flake quarantine's discipline: an intentional UI change fails the visual test, CI uploads the diff artifact, a human reviewer confirms the change is deliberate, and only then does a CI-triggered job (never a local machine) regenerate and commit new baselines.

Finally, **component testing** (`@playwright/experimental-ct-*` for React/Vue/Svelte/etc.) mounts individual framework components into a real browser in isolation via a `mount` fixture, reusing the underlying `page`/`context` fixtures across tests in a worker for speed. It's explicitly flagged as experimental as of the source material's writing (2025–2026) — worth tracking, positioned between unit and E2E in the pyramid, but its exact framework support and API stability should be checked against current docs before production adoption.

### Prove it

Add masked, animation-disabled visual baselines plus an `@axe-core/playwright` accessibility gate to a critical user flow. Then write a one-page suite-ownership policy — speed budget, flake-quarantine workflow, baseline-update procedure — specific enough that a new team member could act on it without asking anyone a follow-up question.

---

## Glossary

**Accessibility scan** — an automated audit of ARIA roles, labels, and contrast within a test, typically via `axe-core` + `@axe-core/playwright`; catches things like missing `alt` text or insufficient contrast that Playwright's own assertions don't cover.

**Actionability checks** — the pre-conditions (attached, visible, stable, enabled, receives-events, editable) Playwright verifies before firing any interaction. If unmet within the timeout, the action throws rather than acting on a not-ready element.

**Auto fixture** — a fixture declared `{ auto: true }`, set up for every test in scope without needing to be listed in the test's parameters.

**Auto-waiting** — Playwright's default polling-until-ready behavior for every locator action and web-first assertion; eliminates the need for manual sleeps in the vast majority of tests.

**axe-core** — the open-source accessibility rules engine (Deque Systems) that `@axe-core/playwright` wraps; Playwright itself ships no a11y assertions.

**Baseline snapshot** — the reference image `toHaveScreenshot()` stores on first run; subsequent runs diff against it pixel-by-pixel.

**blob reporter** — a reporter (`reporter: 'blob'`) that serializes an entire shard's results, including attachments, into one binary archive — the input format for `merge-reports`.

**Browser** — a single launched browser process (Chromium/Firefox/WebKit); spawns `BrowserContext`s; managed via the `browser` fixture, not instantiated directly in Playwright Test.

**BrowserContext** — an isolated, incognito-like session (own cookies/storage/cache/permissions) within a `Browser`. Fresh per test by default — the mechanism behind test isolation.

**Chaining locators** — composing a child `Locator` via `.locator()` on a parent, narrowing the search into nested DOM scope.

**CI matrix** — a CI config fanning out runs across browser/OS/shard combinations; `merge-reports` reassembles the results.

**codegen** — `npx playwright codegen [url]`; records interactions as Playwright code in real time via the Playwright Inspector, favoring robust locators.

**Component object** — a Page Object variant modeling a reusable widget (modal, nav bar, table) rather than a whole page; composed into Page Objects.

**Component testing** — the experimental `@playwright/experimental-ct-*` feature that mounts individual framework components in a real browser; check current docs for framework support and stability.

**describe block** — `test.describe('name', fn)`; groups tests for reporting/scoped hooks; shares no state between contained tests.

**expect** — the assertion entry point; web-first (retrying) against `Locator`/`Page`, one-shot against plain values.

**Filtering locators** — `.filter({hasText, has, hasNotText, hasNot})`, narrowing a multi-match locator without nesting.

**Fixture** — a named, runner-managed dependency injected via a test's parameter list; setup before `use()`, teardown after; scoped `test` or `worker`.

**Flake / flaky test** — a test that passes/fails non-deterministically with no code change, usually from timing, external state, or over-specific selectors.

**fullyParallel** — config flag making Playwright parallelize individual tests (not just files) across workers.

**getByLabel / getByRole / getByTestId / getByText / getByPlaceholder** — the semantic locator strategies, in priority order role > label > placeholder > text > alt > title > testId, each finding elements the way a real user (or screen reader) would identify them.

**global setup** — one-time pre-suite logic; the modern approach is a setup project with `project.dependencies`, superseding the legacy `globalSetup` function (no report visibility, no retries, no fixtures).

**HAR file** — an HTTP Archive JSON capture of a session's full request/response traffic; recorded/replayed via `routeFromHAR`.

**headed / headless mode** — visible-window vs no-GUI browser execution; headless is default and correct for CI.

**HTML reporter** — the built-in self-contained interactive report (`playwright-report/`), opened with `npx playwright show-report`; auto-opens only on failure.

**Locator** — the lazy, auto-retrying, re-evaluated handle to matching elements; the DOM isn't queried until an action or assertion actually fires.

**masking** — blacking out a region before screenshot comparison to suppress noise from dynamic content.

**merge-reports** — `npx playwright merge-reports --reporter html ./dir`; combines per-shard blob archives into one unified report.

**page** — the primary fixture, a `Page` (browser tab) isolated inside a fresh `BrowserContext` per test.

**page.route() / page.waitForResponse() / page.waitForTimeout()** — network interception entry point; a Promise resolving to the first matching response (must be registered before the triggering action); and the fixed-duration sleep that is a code smell in almost every case.

**Page Object Model (POM)** — classes encapsulating a page's locators and user-meaningful action methods, so tests call intent-revealing methods instead of embedding selectors.

**project / project dependencies** — a named config block (browser, base URL, options) in `projects`; `dependencies: ['name']` sequences one project to complete before another starts (used for setup→test ordering).

**PWDEBUG** — env var launching debug mode: headed, no timeouts, Inspector auto-opened; `PWDEBUG=console` exposes a lighter DevTools-console helper instead.

**request interception** — catching outgoing HTTP before it reaches the network via `page.route()`/`context.route()`, resolved with `abort()`, `fulfill()`, or `continue()`.

**retries** — automatic re-execution of a failed test (`retries: 2`); a diagnostic buffer for real flake, never a substitute for fixing a deterministic failure.

**route fulfillment / routeFromHAR** — responding to an intercepted request with synthetic data via `route.fulfill()`; replaying recorded traffic from a HAR file via `routeFromHAR()`.

**selector** — a raw string (CSS/XPath/ARIA/text) identifying elements; the public API of choice is the semantic locator methods, not hand-written selector strings.

**setup project** — a project whose sole purpose is prerequisite work (auth, seeding) run before dependents via `dependencies`; the current recommended replacement for `globalSetup`.

**sharding** — splitting the suite across CI machines with `--shard=N/total`; each shard writes a blob report, later merged.

**speed budget** — an informal but enforced ceiling on suite runtime, used to gate parallelism/sharding decisions and test-pyramid placement.

**storageState** — a JSON snapshot of cookies/localStorage/sessionStorage; passed to new `BrowserContext`s to restore a logged-in session without repeating the login UI flow.

**strict mode / strict mode violation** — Playwright's default: a locator resolving to more than one element during a single-element action throws, rather than silently acting on the first match.

**teardown project** — a project (`teardown: 'name'`) run after all dependents finish, pass or fail, for cleanup (deleting seeded data, revoking tokens).

**test fixture / test isolation** — a test-scoped fixture (default scope, fresh per test); the property that each test starts from clean, independent state, achieved primarily through per-test `BrowserContext`s.

**test pyramid** — many cheap unit tests at the base, fewer integration/component tests in the middle, a lean E2E layer at the top; over-investing at the E2E layer slows the whole feedback loop.

**test quarantine** — tagging known-flaky tests to exclude them from blocking CI while tracking and time-boxing their fix-or-delete resolution.

**test.extend()** — the API creating an extended `test` object carrying custom fixtures, used exactly like the built-in `test` in spec files.

**timeout** — four distinct layers: `actionTimeout` (per action), `navigationTimeout` (per navigation), `expect.timeout` (per assertion), `test.timeout` (whole test) — each independently configurable.

**toHaveScreenshot** — the visual regression assertion; first run creates a baseline, subsequent runs pixel-diff against it with configurable `threshold`, `maxDiffPixels`, `mask`, `animations`, `stylePath`.

**Trace Viewer** — the replay UI (`npx playwright show-trace` or `trace.playwright.dev`) showing action timeline, before/after DOM snapshots, network log, console, and source location for a recorded run.

**trace on-first-retry** — `trace: 'on-first-retry'`, the recommended CI policy: record a trace only when a test is retried, guaranteeing evidence for every flake without tracing every passing test.

**UI mode** — `npx playwright test --ui`; an interactive split-pane runner (test list + live Trace Viewer) for watch-and-debug local development.

**visual regression** — the class of test catching unintended UI change via screenshot comparison over time; `toHaveScreenshot` is the primary Playwright mechanism.

**waitForResponse / waitForTimeout** — see `page.waitForResponse()` / `page.waitForTimeout()` above.

**web-first assertion** — any `expect(locator).*` assertion that polls and retries until the condition holds or times out, rather than checking the DOM once.

**WebSocket mocking** — intercepting `WebSocket` connections via `page.routeWebSocket()`, enabling full offline testing of real-time features.

**worker process / worker-scoped fixture** — an independent OS process running a subset of tests, each with its own browser instance; a fixture set up once per worker and shared across all tests that worker runs, torn down only when the worker exits.

**XPath selector** — a `//`- or `xpath=`-prefixed selector string; expressive but brittle and verbose; semantic locators are strongly preferred in almost all cases.
