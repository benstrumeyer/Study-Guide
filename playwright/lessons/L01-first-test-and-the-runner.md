# Your First Test and the Runner Mental Model

> **The runner is the product**: Playwright is a full test runner — CLI, reporter, and assertion library — not just a browser automation library you bolt onto a test framework.

**Tier:** Beginner  ·  **Lesson handle:** Scaffold a fresh Playwright project, record one flow with codegen, then hand-edit it into a clean named test that passes headed and headless and opens its HTML report.

---

## Intuition

Imagine hiring a QA engineer on day one. You could hand them a browser API reference and say "figure it out." They'd eventually click through the right things, but they'd have no way to run tests systematically, no way to report results, and no way to re-run only failures.

That's the difference between the raw `playwright` library and `@playwright/test`. The library gives you the browser API. The test package gives you the QA engineer's entire workflow: a way to declare what a test *is*, a way to assert what *should* be true, a CLI to run everything and collect results, a full HTML dashboard to inspect what happened, and a code recorder so you can capture a real interaction as a starting draft.

The analogy that tends to stick: think of `@playwright/test` as Jest or Vitest for browsers, but built so deeply into the browser layer that it knows when a button is actually clickable before it tries to click it. That waiting intelligence is the subject of the next lesson — for now, just internalize that you are working with a *runner*, not a scripting library.

---

## What's actually happening

### The package split

When you run `npm init playwright@latest`, the create script installs `@playwright/test` — not the lower-level `playwright` package. `@playwright/test` re-exports everything you need: the `test` and `expect` globals, typed fixtures like `page` and `browser`, the CLI runner, and the reporter system. The lower-level `playwright` package is for non-test scripts (scraping, automation) where you manage your own browser lifecycle. In a test suite you almost never import from `playwright` directly.

### The scaffold

Running `npm init playwright@latest` in an empty directory:

1. Prompts you for TypeScript vs JavaScript, a tests folder name, whether to add a GitHub Actions workflow, and whether to download browsers.
2. Writes `playwright.config.ts` (or `.js`) — the single source of truth for which browsers to target, timeouts, base URL, retries, reporters, and more.
3. Creates an `example.spec.ts` (or `.js`) inside your chosen tests folder showing `test()`, `expect()`, and a simple page navigation.
4. Optionally creates `.github/workflows/playwright.yml`.
5. Downloads Chromium, Firefox, and WebKit browser binaries into a local cache (not `node_modules`) — these are Playwright-specific builds tuned for automation.

The resulting directory looks like:

```
my-project/
├── playwright.config.ts
├── package.json
├── tests/
│   └── example.spec.ts
└── tests-examples/
    └── demo-todo-app.spec.ts   ← a richer reference test
```

### The test function and expect

Every test is declared with `test()`:

```typescript
import { test, expect } from '@playwright/test';

test('page title matches', async ({ page }) => {
  await page.goto('https://playwright.dev');
  await expect(page).toHaveTitle(/Playwright/);
});
```

`test(name, async ({ fixtures }) => { ... })` — the name is what appears in the report, the async callback receives injected fixtures (more on those in L04). `page` is the most common fixture: a fresh browser page scoped to this test.

`expect()` is Playwright's assertion library. It works differently from Node assertion libraries: most matchers against a `Locator` or a `Page` object are **web-first** — they retry until the condition becomes true or the timeout expires, rather than checking once and failing immediately. You'll study this in depth in L03. For now just know that `toHaveTitle`, `toBeVisible`, `toHaveText`, and their siblings are *retrying*, not *snapshot*.

### describe blocks

`test.describe()` groups related tests under a heading that appears in the HTML report:

```typescript
test.describe('home page', () => {
  test('has hero section', async ({ page }) => { ... });
  test('navigation links work', async ({ page }) => { ... });
});
```

`describe` does not share state between tests — each test still gets a fresh browser context. It's purely organizational.

### Headed vs headless

- **Headless** (default): The browser runs without drawing any pixels. Faster, no window required. This is what CI uses.
- **Headed**: The browser window opens so you can watch the test run. Add `--headed` to the CLI command.

```
npx playwright test --headed
```

You can also set `headless: false` in `playwright.config.ts` under `use:` to make headed the default for local development, which some teams do.

### The CLI

```
npx playwright test                        # run all tests, all configured browsers, headless
npx playwright test --headed               # headed mode
npx playwright test tests/home.spec.ts     # one file
npx playwright test -g "page title"        # filter by test name (grep)
npx playwright test --project=chromium     # one browser only
npx playwright test --ui                   # UI mode (interactive, with trace viewer built in)
npx playwright test --reporter=list        # different reporter (dot, line, list, html, json...)
npx playwright show-report                 # open the last HTML report manually
```

The `--ui` flag opens an interactive mode where you can watch tests run, see a live action log, and even time-travel through actions. It's excellent during development but is not the same as the recorded HTML report.

### The HTML report

After each run, Playwright writes an HTML report to `playwright-report/` by default. It opens automatically if any test fails; you can open it manually any time:

```
npx playwright show-report
```

The report is a self-contained local web app — no server needed. It shows pass/fail/skip per test, duration, the steps that ran inside each test, and (with traces enabled) screenshots and network captures. Filtering by browser, status, and tag makes it practical for large suites. Check the current docs for the exact report format for your version, as the UI evolves across releases.

### Codegen

Codegen records your browser interactions and emits them as Playwright test code:

```
npx playwright codegen https://example.com
```

This opens two windows: a browser window (where you interact with the site) and the Playwright Inspector (which shows the generated code in real time). When you click, type, or navigate, the Inspector appends the corresponding Playwright call. When done, you copy the code from the Inspector into a `.spec.ts` file.

Codegen is smart about locators: it tries to pick role-based, user-facing selectors (`getByRole`, `getByLabel`, `getByText`) over fragile CSS selectors. That said, the output is a **first draft**, not a finished test. It captures *what you did* mechanically — it does not know *what you meant to assert*. Your job after recording is to:

1. Give the test a meaningful name.
2. Add `expect()` assertions for the things that actually matter.
3. Remove noise (extra `waitForURL` calls, redundant clicks, boilerplate the recorder added defensively).
4. Clean up any CSS selectors the recorder fell back to when no better locator was available.

---

## The workflow (copy this)

Follow these steps exactly, in order, to produce the lesson artifact.

**Step 1 — Scaffold a new project**

In an empty directory (not inside an existing Node project):

```
mkdir pw-first-test && cd pw-first-test
npm init playwright@latest
```

Accept the defaults: TypeScript, `tests` folder, yes to GitHub Actions, yes to install browsers. This takes a couple of minutes while browsers download.

**Step 2 — Run the bundled example to prove the setup works**

```
npx playwright test
```

You should see output like:

```
Running 6 tests using 5 workers
  6 passed (8s)
```

The exact numbers depend on the example tests included in your version. If everything is green, your setup is healthy.

**Step 3 — Open the HTML report**

```
npx playwright show-report
```

Browse the report. Click a test to see its steps expanded. Close the browser tab when done.

**Step 4 — Record a flow with codegen**

```
npx playwright codegen https://playwright.dev
```

In the browser window that opens:
- Click "Docs" in the top navigation.
- Click "Getting Started" (or any docs link).
- Stop when you land on a page with a clear `<h1>`.

In the Playwright Inspector, click the copy button to copy the generated code.

**Step 5 — Create your test file**

Create `tests/playwright-docs.spec.ts` and paste the recorded code. It will look roughly like:

```typescript
import { test, expect } from '@playwright/test';

test('test', async ({ page }) => {
  await page.goto('https://playwright.dev/');
  await page.getByRole('link', { name: 'Docs' }).click();
  await page.getByRole('link', { name: 'Getting Started' }).click();
  await page.waitForURL('**/docs/intro');
});
```

**Step 6 — Hand-edit into a clean test**

Transform the raw recording into a meaningful test:

```typescript
import { test, expect } from '@playwright/test';

test.describe('Playwright docs site', () => {
  test('navigating to Getting Started lands on the intro page', async ({ page }) => {
    await page.goto('https://playwright.dev/');
    await page.getByRole('link', { name: 'Docs' }).click();
    await page.getByRole('link', { name: 'Getting Started' }).click();

    await expect(page).toHaveURL(/intro/);
    await expect(page.getByRole('heading', { level: 1 })).toBeVisible();
  });
});
```

Changes made from the raw recording:
- Wrapped in a `describe` block with a clear subject.
- Renamed the test from `'test'` to something that reads like a sentence.
- Replaced `waitForURL` with the web-first `toHaveURL` assertion.
- Added an assertion that the `<h1>` heading is visible — this confirms the page rendered content, not just that the URL changed.
- Removed any superfluous steps the recorder added.

**Step 7 — Run headed to watch it work**

```
npx playwright test tests/playwright-docs.spec.ts --headed --project=chromium
```

Watch the browser open, navigate, and close. Confirm the test passes.

**Step 8 — Run headless to confirm it passes without a window**

```
npx playwright test tests/playwright-docs.spec.ts --project=chromium
```

No window should appear. Test should still pass.

**Step 9 — Open the report and inspect your test**

```
npx playwright show-report
```

Find your test in the report. Expand its steps. Notice each `await` call appears as a numbered step with timing. This is the foundation for debugging failures later.

---

## Produce the artifact

After completing the workflow, your `tests/playwright-docs.spec.ts` should look like this (adapt URLs/locators to match what the live site actually renders when you record — the docs site changes):

```typescript
import { test, expect } from '@playwright/test';

test.describe('Playwright docs site', () => {
  test('navigating to Getting Started lands on the intro page', async ({ page }) => {
    // Navigate to the home page
    await page.goto('https://playwright.dev/');

    // Use the top nav to reach docs
    await page.getByRole('link', { name: 'Docs' }).click();

    // Go to the Getting Started entry point
    await page.getByRole('link', { name: 'Getting Started' }).click();

    // Assert the URL changed to the intro page
    await expect(page).toHaveURL(/intro/);

    // Assert a heading rendered — confirms content loaded, not just URL
    await expect(page.getByRole('heading', { level: 1 })).toBeVisible();
  });
});
```

**Acceptance criteria:**
- `npx playwright test tests/playwright-docs.spec.ts --headed --project=chromium` passes (you see the browser).
- `npx playwright test tests/playwright-docs.spec.ts --project=chromium` passes (headless, no window).
- `npx playwright show-report` opens and shows the test with its two assertion steps visible.

---

## Pitfalls

### Pitfall 1: Importing from `playwright` instead of `@playwright/test`

**Symptom:** TypeScript errors about missing `test` or `expect`, or tests that run but produce no output in the reporter.

**Fix:** Always import from `@playwright/test`:
```typescript
// WRONG
import { chromium } from 'playwright';

// RIGHT
import { test, expect } from '@playwright/test';
```

The library package and the test package are separate. The test package re-exports everything you need.

### Pitfall 2: Treating codegen output as a finished test

**Symptom:** A test that "passes" but asserts nothing — it just navigates and returns. A passing test with no assertions is not a test; it's a script.

**Fix:** Every test needs at least one `expect()` call that verifies something meaningful about the page state. The first thing to add after recording is usually a URL assertion and a content assertion.

### Pitfall 3: Using `waitForTimeout` (hard-coded sleep) when things seem flaky

**Symptom:** You add `await page.waitForTimeout(2000)` after a click because the next assertion sometimes fails. The test becomes slower and still occasionally fails.

**Fix:** Do not add sleeps. Playwright's web-first assertions already retry. If `toBeVisible()` times out, the right response is to investigate *why* the element isn't appearing — not to sleep longer. This is the central message of L02.

### Pitfall 4: Running `npx playwright test` in a directory with no `playwright.config.ts`

**Symptom:** Playwright cannot find any tests and exits with zero results, or throws a config error.

**Fix:** Always run from the project root where `playwright.config.ts` lives, or pass `--config path/to/playwright.config.ts` explicitly.

### Pitfall 5: Thinking headed mode is required for CI and headless is a nice-to-have

**Symptom:** Confusion about why the CI run "doesn't open a browser."

**Fix:** Headless is the correct mode for CI — it's faster and requires no display server. Headed mode is a local development convenience. Tests must pass in both modes. If a test only passes headed, there's a real bug hiding behind the UI.

### Pitfall 6: Leaving the test name as `'test'`

**Symptom:** The HTML report shows a list of tests all named `'test'`. When one fails, you can't tell which feature broke.

**Fix:** Always give tests a sentence-style name that describes the user intent, not the implementation. `'user can navigate from home to Getting Started docs'` beats `'test'` or `'nav works'`.

### Pitfall 7: The HTML report doesn't open automatically after a passing run

**Symptom:** You run the tests, they all pass, and no browser window opens. You think the report wasn't generated.

**Fix:** By default the HTML reporter opens automatically only when there are failures. After a fully-green run, open it manually:
```
npx playwright show-report
```
The report was generated either way — it's in `playwright-report/`.

---

## Terms used

**`@playwright/test`**
The full Playwright test runner package. Includes `test`, `expect`, built-in fixtures, the CLI, and the reporter system. Distinct from the lower-level `playwright` package.

**`test(name, fn)`**
The function used to declare a test case. `name` appears in reports and CLI output. `fn` is an async function that receives fixtures.

**`test.describe(name, fn)`**
Groups related tests under a heading. Purely organizational — does not share state between the contained tests.

**`expect(subject)`**
Playwright's assertion function. Against `Page` and `Locator` subjects most matchers are *web-first* (retrying). Against plain values they behave like standard one-shot assertions.

**Fixture (`page`, `browser`, `context`)**
Values injected into your test function by the runner. `page` is a fresh `Page` object scoped to the test. Fixtures are the subject of L04.

**Headed mode**
Browser runs with a visible window. Enabled with `--headed`. Used during development to watch tests run.

**Headless mode**
Browser runs without rendering any pixels to screen. Default. Correct for CI and generally faster.

**`playwright.config.ts`**
The project configuration file. Controls browsers (projects), base URL, timeouts, retries, reporters, and `use` options that apply globally or per project.

**HTML report**
A self-contained local dashboard generated in `playwright-report/` after each run. Open with `npx playwright show-report`. Shows test results filterable by browser, status, and tag, with per-test step expansion.

**Codegen**
The built-in test recorder. Run with `npx playwright codegen <url>`. Opens a browser and the Playwright Inspector, which emits Playwright code as you interact with the page.

**Playwright Inspector**
The GUI panel that appears alongside the browser during `codegen`. Shows generated code in real time and lets you copy it. Also appears when debugging with `PWDEBUG=1`.

**Web-first assertion**
An assertion that retries until true (up to a timeout) rather than checking once. Examples: `toHaveTitle`, `toHaveURL`, `toBeVisible`, `toHaveText`. The subject of L03.

**`npx playwright show-report`**
The CLI command that opens the last-generated HTML report in your default browser.

---

## Going deeper

You now have a working Playwright project, a hand-written test that runs both headed and headless, and an HTML report you can inspect. The surface you've touched — `test`, `expect`, the CLI, and the HTML report — is the skeleton every future lesson builds on.

The single most important question left unanswered: when you `await page.getByRole('link', ...).click()`, how does Playwright know the link is ready to click? What happens if the link is in the DOM but hidden, or disabled, or behind a loading spinner? That is the subject of **L02: Architecture and Auto-Waiting** — where you build the mental model of actionability conditions and understand why hard-coded sleeps are the root cause of almost every flaky Playwright suite.
