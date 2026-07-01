# Traces, Debugging, and Flake Elimination
> **Turn failures into evidence**: capture a trace on the first retry, replay it in the Trace Viewer to see exactly what the run did, and fix the root cause instead of adding retries.

**Tier:** Expert  ·  **Lesson handle:** Given a test that fails only in CI, download its trace, root-cause the flake in the Trace Viewer, fix the underlying timing/locator/isolation defect, and prove stability by repeating the test under load.

---

## Intuition

Imagine you are a forensic investigator called to a crime scene — except the crime happened yesterday, on a machine you were not watching, and all you have is a ZIP file. That ZIP file is Playwright's trace archive. Inside it is a complete recording of everything the browser did: every DOM mutation, every network packet sent and received, every console message, a screenshot at each action step, and precise timing for the whole run. You do not need to reproduce the failure; you have the run on tape.

This is the fundamental shift this lesson is about. Most engineers' first instinct when a test fails intermittently is to add `await page.waitForTimeout(2000)` and re-run until it goes green. That is the wrong instinct. A sleep is a confession that you do not understand why the test failed. It makes the suite slower and the flake only less frequent — not gone. The right instinct is: capture evidence, read it, identify the real cause, and surgically remove it.

Playwright's toolchain for doing this has three tiers:

1. **Trace Viewer** — for post-mortem analysis of a completed run (especially a CI failure you cannot reproduce locally).
2. **UI Mode** — for interactive watch-and-step debugging during development, when you are actively writing or fixing a test.
3. **Inspector and PWDEBUG** — for drop-in-debugger moments when you need to pause execution, step through API calls, and live-edit a locator to see what it matches.

Each tier serves a different moment. Knowing which tool to reach for — and not using a sleep when any of these three would do — is the mark of an expert Playwright user.

---

## What's actually happening

### The trace archive

When tracing is enabled, Playwright's test runner instruments every page context. After the test finishes (pass or fail), it serializes the collected data into a self-contained `.zip` file. That archive contains:

- **Action entries** — every `click`, `fill`, `goto`, `expect`, and so on, with wall-clock start time, duration in milliseconds, the locator string used, and pass/fail status.
- **DOM snapshots** — a full serialized capture of the DOM before and after each action. These are rendered as frozen, interactive HTML pages inside the viewer: you can inspect element attributes, computed styles, and the accessibility tree at any point in the run.
- **Screenshots** — one per action (when `screenshots: true`, which is the default when tracing is on).
- **Network log** — every HTTP request and response, including method, URL, status code, timing, request headers and body, and response headers and body.
- **Console messages** — `console.log`, `console.warn`, `console.error`, and `console.debug` output from the page, interleaved with Playwright's own internal auto-wait log entries.
- **Source location** — the exact line of your test file that triggered each action, with a link so the viewer can open it.

The viewer is a single-page app. You can open it two ways:

```bash
# Open a specific trace file
npx playwright show-trace path/to/trace.zip

# Open the last run's traces from the default output directory
npx playwright show-report
```

The second command opens the full HTML report, which embeds a "Traces" link next to every failed (or retried) test. Clicking that link launches the Trace Viewer in your browser for that specific test run.

### Trace capture policies

Traces are configured per-project in `playwright.config.ts` under `use.trace`. The value is a string (or an options object for fine-grained control). The meaningful string values are:

| Value | When a trace is saved |
|---|---|
| `'off'` | Never. |
| `'on'` | Always, every test, every run. |
| `'retain-on-failure'` | Only when the test ultimately fails (after all retries). |
| `'on-first-retry'` | Only on the first retry of a test that failed. |
| `'on-all-retries'` | On every retry (not the initial attempt, not the final pass). |

For CI, the canonical recommendation is `'on-first-retry'`. The logic: if a test passes on the first attempt you do not need a trace; if it fails and you have retries configured, the first retry produces the trace; if it fails all retries, you still have the trace from retry 1 to examine. This keeps artifact storage small while guaranteeing you always have evidence for flakes. If you do not use retries at all (for example, in a strict no-retry policy), use `'retain-on-failure'` instead.

The options object form gives you additional toggles: `screenshots`, `snapshots`, `sources`. Turning off `snapshots` dramatically reduces archive size if you only need timing and network data, though you lose the ability to inspect the DOM at each step.

```ts
// playwright.config.ts — production CI configuration
import { defineConfig } from '@playwright/test';

export default defineConfig({
  retries: process.env.CI ? 2 : 0,
  use: {
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'on-first-retry',
  },
});
```

`screenshot` and `video` follow the same option vocabulary as `trace`. Video complements traces for animations and transitions that DOM snapshots do not capture well, but it increases artifact size significantly. A common policy: traces always on CI retry, video only for the most unstable tests.

### The Trace Viewer panels in detail

Open a trace archive. You see four main panels:

**Timeline strip (top)** — a horizontal bar showing the wall-clock span of the entire test. Each action is a block; its width is proportional to duration. You can click any block or drag the range selector to zoom into a sub-interval. The strip also shows screenshot thumbnails so you can visually scan for the moment the UI broke.

**Actions list (left)** — every Playwright API call in chronological order. Each entry shows the method name, the locator or argument, and a green/red/orange status indicator. Orange means the action eventually succeeded but hit auto-wait retries before doing so — this is your primary signal for timing-related flake. Clicking an action row updates all other panels to reflect the state at that instant.

**DOM snapshot (center)** — an interactive rendering of the page at the selected action. Toggle between "Before" (state when Playwright started the action) and "After" (state when it completed). The locator that was used is highlighted with a colored overlay. If the locator matched zero or multiple elements, the overlay is absent or shows multiple highlights — immediate evidence of a bad selector.

**Network / Console / Source / Call tabs (right)** — context-sensitive detail for the selected action. Network shows all requests active during this action's time window. Console shows log lines emitted during the same window. Source shows the exact test source line. Call shows the raw arguments and return value of the Playwright API call, plus the full auto-wait log: every condition Playwright checked and its outcome at each polling interval.

The **Call tab's auto-wait log** is the single most diagnostic piece of information for flake. It reads like: `"waiting for locator('button[type=submit]') to be visible — attempt 1: not attached; attempt 4: attached, not visible; attempt 9: visible, enabled — action fired"`. If you see dozens of attempts before success, you know the element was racing the action. If you see zero attempts and the action fired immediately but the assertion failed, the issue is not visibility — it is state.

### UI Mode

UI Mode (`npx playwright test --ui`) opens a desktop application (an Electron shell wrapping the same Trace Viewer engine) that stays running while you edit your test files. It has a file tree on the left, a test list in the middle, and the familiar Trace Viewer panels on the right.

Key capabilities beyond what the static Trace Viewer offers:

- **Watch mode**: toggle the eye icon on a test file and it re-runs automatically on save. Each run appends a new trace entry to the history so you can compare before/after a code change.
- **Filter bar**: narrow the test list by file, describe block, title substring, or tag. Useful in large suites.
- **Step controls**: step forward and backward through actions with arrow keys; the DOM snapshot and all panels update in lockstep.
- **Locator editing**: click "Pick Locator", hover over any element in the snapshot, and the panel shows the recommended role-based locator. You can type a locator into the input field and the snapshot highlights matching elements live — ideal for verifying a locator before you paste it into your test.

UI Mode is the primary workflow tool during test authoring and local debugging. Use it instead of re-running the full CLI over and over.

### The Inspector and PWDEBUG

The Inspector is a lighter-weight GUI for drop-in debugging. Two ways to invoke it:

```bash
# Pause the whole test at every step (opens a GUI step-by-step debugger)
PWDEBUG=1 npx playwright test my-test.spec.ts

# Pause only at page.pause() calls in your test
npx playwright test my-test.spec.ts --headed
# (and add `await page.pause();` in your test source)
```

`PWDEBUG=1` sets headed mode, disables timeouts, and opens the Inspector automatically at the start of the run. The Inspector shows the current action, a "Resume" button, a "Step over" button, and the Pick Locator tool. It is useful when you want to run the test at human speed and inspect live state mid-execution — for example, when the DOM is highly dynamic and snapshots alone do not tell you what a locator would match at runtime.

`PWDEBUG=console` is a lighter variant: it exposes a `playwright` helper on the browser console (`window.playwright`) so you can call `playwright.$(selector)` from DevTools to test CSS and role selectors against the live page without stopping execution.

---

## The workflow (copy this)

This is the systematic flake-elimination loop. Apply it every time a test fails intermittently.

**1. Configure traces for CI.**
Ensure `playwright.config.ts` has `trace: 'on-first-retry'` and `retries: 2` in the CI environment. Commit this. Without traces, you are debugging blind.

**2. Let CI produce a failure.**
Do not try to reproduce locally first. If the failure is CI-specific, local reproduction will waste time and may not be possible. Trigger or wait for a CI run that catches the flake.

**3. Download the trace artifact.**
In your CI provider (GitHub Actions, GitLab CI, etc.) find the test run's artifacts. Playwright writes traces to `test-results/<test-name>/trace.zip` by default, and the full HTML report bundles them. Download the report directory or the specific trace ZIP.

**4. Open the trace.**
```bash
npx playwright show-trace path/to/trace.zip
# or, for the full HTML report:
npx playwright show-report path/to/playwright-report
```

**5. Navigate to the failure point.**
In the Actions list, find the first red (failed) entry. Click it. Read the Call tab's auto-wait log carefully. Look for:
- Many polling attempts before the action fired → element was not ready → timing or isolation issue.
- Zero polling attempts but a failed assertion → element was present but in wrong state → race condition in application state.
- A network error in the Network tab coinciding with the action → backend or stub issue.
- A JavaScript error in the Console tab before the failure → app crash or unhandled rejection causing downstream failures.

**6. Classify the root cause.**
Most CI flake falls into one of five buckets:

| Bucket | Symptom in trace | Fix |
|---|---|---|
| Slow CI rendering | Many auto-wait retries, action eventually fires | Role-based locator; web-first assertion with adequate timeout |
| Race condition in app state | Assertion fires immediately but value is wrong | `await expect(locator).toHaveText(x)` (retrying) instead of `expect(await locator.textContent()).toBe(x)` (one-shot) |
| Test isolation leak | Test passes in isolation, fails when run after another test | Move shared state into fixtures with proper scope; use `storageState` cleanup |
| Hard-coded wait | `waitForTimeout` that is too short on loaded CI machines | Delete the sleep; use `waitForResponse`, `waitForSelector`, or a web-first assertion |
| Order dependency | Test assumes data created by a previous test exists | Each test creates its own data via API calls in a fixture; never depend on test order |

**7. Fix the root cause.**
Do not add a retry. Do not add a sleep. Make one targeted change that eliminates the underlying condition identified in step 6. See the "Produce the artifact" section for concrete patterns.

**8. Stress-test locally.**
```bash
# Run the fixed test 20 times, 4 workers, to surface any remaining flake
npx playwright test my-test.spec.ts --repeat-each=20 --workers=4
```
All 20 runs must pass. If any fail, return to step 5 with the new trace.

**9. Gate on it.**
Add a comment in the test source referencing the root cause. Optionally tag the test with a `@flake-fixed` tag and run the stress test in a nightly CI job for a week as a stability gate before removing the tag.

---

## Produce the artifact

Below is a worked example. The test fails in CI about 30% of the time: the "Submit order" button click appears to succeed, but the subsequent assertion that the order confirmation number is displayed fails. Locally it always passes.

### Before (flaky)

```ts
// checkout.spec.ts — BROKEN
test('completes checkout', async ({ page }) => {
  await page.goto('/cart');
  await page.click('button:has-text("Submit order")');
  // One-shot read — if the response hasn't arrived yet, this is empty string
  const confirmation = await page.locator('.confirmation-number').textContent();
  expect(confirmation).toMatch(/ORD-\d+/);
});
```

**What the trace shows:** The `click` action fires, the Call tab shows one auto-wait attempt (button was immediately actionable), and the action completes in 12ms. Then the `textContent()` call fires immediately and returns an empty string because the API response that populates the confirmation number has not arrived yet. The Network tab shows the POST to `/api/orders` is still in flight at the moment of the assertion.

This is a race condition between the click and the network response. The fix is not to wait longer — it is to wait for the *right thing*.

### After (fixed)

```ts
// checkout.spec.ts — FIXED
test('completes checkout', async ({ page }) => {
  await page.goto('/cart');

  // Wait for the API response before asserting on its result
  const responsePromise = page.waitForResponse(
    resp => resp.url().includes('/api/orders') && resp.status() === 201
  );
  await page.getByRole('button', { name: 'Submit order' }).click();
  await responsePromise;

  // Web-first assertion — retries until the text matches or times out
  await expect(page.locator('.confirmation-number')).toHaveText(/ORD-\d+/);
});
```

The `waitForResponse` promise is registered *before* the click so no response can be missed (a common ordering pitfall). The `toHaveText` is a web-first assertion that polls until the DOM shows the expected value, so even if rendering is slightly delayed on a slow CI runner, the assertion waits correctly.

### Capturing and reading a trace programmatically in a fixture

When you want trace configuration per-test rather than globally (for example, always tracing a known-flaky test regardless of retry count):

```ts
// fixtures/traced.ts
import { test as base, expect } from '@playwright/test';

export const test = base.extend({
  page: async ({ page }, use, testInfo) => {
    await page.context().tracing.start({ screenshots: true, snapshots: true, sources: true });
    await use(page);
    const failed = testInfo.status !== testInfo.expectedStatus;
    if (failed) {
      await page.context().tracing.stop({
        path: testInfo.outputPath('trace.zip'),
      });
    } else {
      await page.context().tracing.stop(); // discard
    }
  },
});
```

The `testInfo.outputPath('trace.zip')` call places the archive inside the per-test output directory that Playwright's HTML reporter already knows about, so it shows up in the report automatically.

### Stress test scaffold

Add this to your CI pipeline as a separate job that runs the previously-flaky test repeatedly:

```yaml
# .github/workflows/flake-stress.yml (GitHub Actions excerpt)
stress-test:
  runs-on: ubuntu-latest
  steps:
    - uses: actions/checkout@v4
    - run: npm ci && npx playwright install --with-deps
    - run: |
        npx playwright test checkout.spec.ts \
          --repeat-each=20 \
          --workers=4 \
          --reporter=list
    - uses: actions/upload-artifact@v4
      if: failure()
      with:
        name: stress-trace
        path: playwright-report/
```

### Reading a trace from the command line (quick triage)

If you are in a headless environment and cannot open the browser-based viewer, Playwright's `--reporter=json` can dump a machine-readable summary. But for genuine triage, always use the visual viewer — the DOM snapshot is not recoverable from JSON output.

---

## Pitfalls

**Pitfall 1 — Enabling `trace: 'on'` in CI permanently.**
This records a trace for every test on every run. For a large suite this produces gigabytes of artifacts per run, overwhelms artifact storage, and slows down the runner due to I/O. Fix: use `'on-first-retry'` in CI and `'on'` only temporarily during local debugging of a specific test.

**Pitfall 2 — Starting the trace after the action you need to observe.**
If you instrument tracing inside a test (via `page.context().tracing.start()`), you must start it *before* the step you want to capture. A common mistake is starting it at the top of a `beforeEach` but the interesting state transition happens during the fixture's `use()` call before `beforeEach` runs. Fix: start tracing in the fixture, before `await use(page)`.

**Pitfall 3 — Registering `waitForResponse` after `click`.**
```ts
// WRONG — the response might arrive before you register the listener
await page.click('button');
await page.waitForResponse('/api/orders'); // can miss a fast response
```
The response can complete before the `waitForResponse` call is reached. Fix: always register the promise *before* the action that triggers the network request:
```ts
const responsePromise = page.waitForResponse('/api/orders');
await page.click('button');
await responsePromise;
```

**Pitfall 4 — Using one-shot reads in assertions.**
```ts
// WRONG — one snapshot, no retry
expect(await page.locator('.count').textContent()).toBe('3');
```
If the DOM updates asynchronously, this races. Fix: always use web-first assertions:
```ts
await expect(page.locator('.count')).toHaveText('3');
```
The distinction was covered in L03, but it is worth repeating here: the one-shot form is the single most common source of CI-only flake in otherwise well-written suites.

**Pitfall 5 — Concluding a test bug is an app bug (or vice versa).**
The Trace Viewer shows you what the browser did, not what your app should have done. If the DOM snapshot shows the confirmation number genuinely not present, two explanations are possible: (a) the test did not wait long enough — a test bug, or (b) the API genuinely failed — an app bug. Read the Network tab. If the request succeeded (200/201 status, correct response body), the delay was on the rendering path and the fix is in the test. If the request returned a 500, the app is broken and the test is correctly catching it. Never patch a test to paper over an app regression.

**Pitfall 6 — Treating `--repeat-each` stress runs as the final proof.**
Twenty local passes is strong evidence, not a guarantee. CI machines have different CPU/memory contention. After landing the fix, watch the next five CI runs of the full suite before removing any quarantine annotations.

**Pitfall 7 — Opening a trace ZIP in the wrong version of the viewer.**
Trace format versions can differ between Playwright releases. If you open a trace produced by Playwright 1.40 in a viewer from Playwright 1.30, some panels may be empty or the file may fail to load. Fix: always use `npx playwright show-trace` from the same version of Playwright that produced the trace (check `package.json`).

**Pitfall 8 — Using `PWDEBUG=1` in CI accidentally.**
`PWDEBUG=1` disables all timeouts, so a test that pauses waiting for Inspector input will hang indefinitely and time out the CI job. Ensure this variable is never set in CI environment definitions. Fix: treat `PWDEBUG` as a local-only debugging tool and document it as such in your contribution guide.

---

## Terms used

**Trace archive (.zip)** — The self-contained file Playwright writes after a test that contains DOM snapshots, screenshots, network log, console log, and action timing for the entire run.

**Trace Viewer** — The browser-based GUI (`npx playwright show-trace`) for replaying and inspecting a trace archive. Shows action timeline, DOM snapshots, network, console, and source panels.

**`trace: 'on-first-retry'`** — Capture policy that records a trace only on the first retry of a failing test; the recommended CI default for balancing evidence capture against artifact storage.

**`trace: 'retain-on-failure'`** — Capture policy that saves the trace only when a test ultimately fails (after all retries). Use when retries are disabled.

**DOM snapshot** — A frozen, fully-serialized copy of the page's DOM captured at a specific action step, rendered interactively in the Trace Viewer so you can inspect elements as they appeared at that exact instant.

**Auto-wait log** — The per-action log in the Trace Viewer's Call tab showing every actionability condition Playwright checked, and how many polling attempts it made before proceeding. The primary evidence source for timing-related flake.

**UI Mode (`--ui`)** — An Electron application wrapping the Trace Viewer engine with watch mode, file tree, test list, and live locator editing. Used during active test development.

**Inspector** — A lightweight GUI debugger invoked via `PWDEBUG=1` or `await page.pause()` that lets you step through Playwright API calls and pick/test locators against a live browser.

**`PWDEBUG=1`** — Environment variable that switches Playwright to interactive debug mode: headed, timeouts disabled, Inspector opened automatically at run start.

**`PWDEBUG=console`** — Lighter variant that exposes `window.playwright` in the browser console, allowing selector testing without pausing execution.

**`waitForResponse`** — Playwright API that returns a Promise resolving to the first network response matching a URL pattern or predicate. Must be registered before the action that triggers the request.

**One-shot read** — A pattern like `await locator.textContent()` that captures DOM state at a single instant with no retry; a common cause of CI-only flake in assertions.

**Web-first assertion** — An `expect(locator).toXxx()` assertion that retries until the condition is true or the timeout is reached; the correct tool for all DOM-state assertions.

**`--repeat-each=N`** — CLI flag that runs each matched test N times in the same process; used for stress-testing a fix before declaring a flake eliminated.

**Stress test** — Running a test many times (typically 20+) under conditions that approximate CI (multiple workers, limited resources) to verify that a flake fix holds statistically.

**Flake quarantine** — A tagging convention (e.g., `@quarantine`) that marks a known-flaky test for special handling: skipped from the blocking gate, tracked separately, and flagged for root-cause investigation.

**Test isolation** — The property that a test produces the same result regardless of which tests ran before it or in parallel with it; achieved by giving each test its own data, browser context, and server state.

**`page.context().tracing.start/stop`** — The programmatic tracing API for per-test or per-fixture trace control, as an alternative to the global `use.trace` config.

---

## Going deeper

- **Playwright Trace Viewer docs** (`playwright.dev/docs/trace-viewer`) — the canonical reference for all panel descriptions and keyboard shortcuts in the viewer.
- **Playwright Debugging Tests docs** (`playwright.dev/docs/debug`) — full reference for `PWDEBUG`, `page.pause()`, VS Code integration, and the Inspector.
- **UI Mode docs** (`playwright.dev/docs/test-ui-mode`) — details on watch mode, filtering, and the locator picker workflow.
- **Tracing API reference** (`playwright.dev/docs/api/class-tracing`) — `tracing.start()` options (`screenshots`, `snapshots`, `sources`), `tracing.startChunk()` for multi-segment traces, and `tracing.stop()`.
- **BrowserStack flaky test guide** — practical taxonomy of flake root causes with code examples.
- **`--repeat-each` and `--workers` CLI flags** — `playwright.dev/docs/test-cli` lists all runner flags with descriptions; useful for building stress-test invocations.

**Bridge to L10:** You now know how to turn a failure into a diagnosis and a diagnosis into a fix. L10 — Visual, Accessibility, and Suite Ownership — completes the picture by adding visual regression and accessibility coverage, then stepping back to ask: how do you keep a suite healthy over months and years? Speed budgets, flake-quarantine policy, triage runbooks, and the organizational habits that prevent test rot are the final rung of this curriculum.
