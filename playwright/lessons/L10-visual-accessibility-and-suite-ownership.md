# Visual, Accessibility, and Suite Ownership
> **The architect's finishing move**: lock down what users see, prove every screen is reachable, and write the policy that keeps a fast suite trusted forever.

**Tier:** Master  ·  **Lesson handle:** Add masked, animation-disabled visual baselines and an axe-core accessibility gate to a critical flow, then write a one-page suite-ownership policy (speed budget, flake quarantine, baseline-update workflow) for the team.

---

## Intuition

Imagine you are a museum curator. You have spent months arranging the galleries — the unit tests that verify individual sculptures, the integration tests that confirm each room flows into the next. Now, on the morning before opening, you do two final walkthroughs.

The first is photographic: you shoot every gallery from the doorway, print the photos, and pin them to the wall. Every future morning you take the same shots and hold them up against the prints. If a painting has moved an inch, the difference is immediately visible. You are not reading code or running logic; you are comparing light patterns. That is visual regression.

The second walkthrough is with a colleague who uses a screen reader. They move through the gallery and call out every unlabeled sculpture, every doorway without a ramp, every placard written in illegible grey-on-white. Their checklist maps to WCAG — the accessibility standard that defines what "reachable" means for all users. That is an axe-core scan.

After both walkthroughs, you write the museum's maintenance policy: how often baselines get updated, who owns a wing when a sculpture is flagged as moved, what "closed for repairs" looks like when a room is temporarily broken. That policy is suite ownership.

All three — visual, accessibility, ownership — are about protecting a working thing from entropy. They are not afterthoughts. They are the curator's discipline.

---

## What's actually happening

### Visual regression: `toHaveScreenshot`

Playwright's built-in visual assertions live in `@playwright/test`. When you call:

```ts
await expect(page).toHaveScreenshot('checkout.png');
```

the runner does the following:

1. **First run (no baseline):** It captures the screenshot, writes it to a `__screenshots__` directory next to your test file (or the path configured by `snapshotDir` / `snapshotPathTemplate`), and fails the test with a message telling you a new baseline was written. This is intentional — you must review and commit the baseline.
2. **Subsequent runs:** It captures a fresh screenshot, pixel-compares it to the committed baseline using [pixelmatch](https://github.com/mapbox/pixelmatch), and fails if the difference exceeds your tolerance.

```mermaid
stateDiagram-v2
    [*] --> NoBaseline
    NoBaseline --> BaselineWritten: first run captures the screenshot
    BaselineWritten --> TestFails: run fails so a human reviews it
    TestFails --> Committed: reviewer approves, baseline goes into git
    Committed --> Compare: every subsequent run
    Compare --> Pass: pixel diff under threshold
    Compare --> Fail: pixel diff exceeds threshold or maxDiffPixels
    Fail --> Committed: intentional change, baseline regenerated in CI
```
*A baseline is never "just there" — it moves through review and commit before it can gate a run.*

The comparison engine works in YIQ color space. The `threshold` option (default `0.2`) controls how much perceived color difference a single pixel can have before it counts as different. `maxDiffPixels` sets an absolute cap on how many pixels can differ. Both can be set per-assertion or globally in `playwright.config.ts` under `expect.toHaveScreenshot`.

**Animations** are disabled by default (`animations: 'disabled'`), which tells Playwright to freeze CSS animations and transitions before the shot. If you have JavaScript-driven animations you need to handle those explicitly — typically by waiting for them to finish or injecting a style that stops them.

**Masking** replaces a locator's bounding box with a solid rectangle (magenta by default) before comparison. The mask does not skip the region; it normalizes it so a dynamic value like a timestamp or a user avatar cannot cause a spurious diff.

**`stylePath`** injects one or more CSS files into the page before capture. This is the recommended way to globally suppress animations when `animations: 'disabled'` is not enough:

```css
/* test-utils/freeze.css */
*, *::before, *::after {
  animation-duration: 0s !important;
  animation-delay: 0s !important;
  transition-duration: 0s !important;
  transition-delay: 0s !important;
}
```

### The CI rendering trap

The single most common failure mode for visual tests is **platform-dependent rendering**. Anti-aliasing, font hinting, subpixel rendering, and even GPU compositing differ between macOS, Linux, and Windows. A baseline captured on a developer's MacBook will fail on a Linux CI runner — not because the UI changed, but because the pixels are physically different.

The canonical solution: **generate and update baselines in CI, not locally.** Playwright's official Docker image (`mcr.microsoft.com/playwright`) pins the browser binaries, system fonts, and rendering stack to a known state. Run your visual tests inside that container in CI, and commit the baselines that come out of it. Developers who want to update baselines run `--update-snapshots` in the same Docker container, or merge a PR that has CI regenerate them.

If you need per-platform baselines (for example, you must run on macOS runners), Playwright's `snapshotPathTemplate` lets you bake the OS and browser into the path:

```ts
// playwright.config.ts
snapshotPathTemplate: '{testDir}/__screenshots__/{testFilePath}/{arg}-{platform}-{projectName}{ext}',
```

This means `checkout-linux-chromium.png` and `checkout-darwin-chromium.png` are separate files, each maintained by the CI that matches that platform.

### Accessibility: `@axe-core/playwright` and `AxeBuilder`

The official integration package is `@axe-core/playwright`. It wraps Deque's [axe-core](https://github.com/dequelabs/axe-core) engine — the same engine powering browser extensions and Lighthouse — and exposes a chainable `AxeBuilder` class.

```ts
import { checkA11y } from 'axe-playwright'; // community wrapper
// or the official Playwright package:
import AxeBuilder from '@axe-core/playwright';
```

The official `@axe-core/playwright` path is what Playwright's own documentation recommends. `AxeBuilder` takes a `{ page }` argument and is chainable:

```ts
const results = await new AxeBuilder({ page })
  .withTags(['wcag2a', 'wcag2aa', 'wcag21a', 'wcag21aa'])
  .exclude('#third-party-widget')
  .analyze();

expect(results.violations).toEqual([]);
```

`analyze()` injects axe-core into the page at call time, runs the full scan, and returns an `AxeResults` object. The `violations` array is what you assert against. Each violation has an `id` (rule name), `impact` (`minor`, `moderate`, `serious`, `critical`), and `nodes` array:

```json
{
  "id": "color-contrast",
  "impact": "serious",
  "description": "Elements must meet minimum color contrast ratio thresholds",
  "nodes": [
    {
      "html": "<button class=\"btn-ghost\">Cancel</button>",
      "target": ["button.btn-ghost"],
      "failureSummary": "Fix any of the following: contrast ratio is 2.1, expected 4.5"
    }
  ]
}
```

**`withTags`** scopes the scan to specific WCAG rule sets. `wcag2a` and `wcag2aa` are the baseline; `wcag21a` and `wcag21aa` add the 2.1 additions (mobile accessibility, reflow, non-text contrast). Check the current axe-core docs for the full tag list — it expands with each axe release.

**Known violations** (third-party widgets you cannot fix, or issues filed in a backlog) can be excluded with `.exclude()` or filtered via `disableRules`:

```ts
new AxeBuilder({ page })
  .disableRules(['color-contrast'])  // document why in a comment
  .analyze();
```

Use `disableRules` sparingly, with a linked ticket and expiry comment. It is easy for a disabled rule to become permanent.

### Suite ownership: the architect's view

By the time you reach rung 10, your suite has become infrastructure. Infrastructure needs policy, not just code.

**Test pyramid placement.** E2E tests are the most expensive layer: slow to run, environment-sensitive, expensive to maintain. They belong at the apex of the pyramid — typically 5–10% of your total test count — covering only the flows the business cannot ship without. Unit and integration tests do the heavy lifting. When a product team asks "why don't we just write an E2E for everything?", the answer is: because the cost compounds. An E2E suite that takes 45 minutes and flakes 15% of the time is worse than no E2E suite, because it trains the team to ignore it.

**Speed budgets.** A speed budget is a hard number: "our full E2E suite must finish in under N minutes in CI." Without a number, suites drift toward slow. A common starting point is 10 minutes for the critical path, 20 minutes for the full suite with sharding. Once you have a budget, you have a forcing function: when a PR would push you over, you either shard more aggressively or you ask whether the new test is necessary at the E2E layer.

**Flake quarantine.** A flaky test is a test that sometimes passes and sometimes fails without any change to the product. Retries (covered in rung 9) are a diagnostic tool, not a fix. The ownership policy defines: if a test needs a retry to pass in CI for two consecutive days, it is quarantined automatically (tagged `@quarantine` or moved to a separate project in `playwright.config.ts`) and a ticket is created with the owner's name. The quarantined test still runs — it just does not block the pipeline. The owner has a deadline (typically one sprint) to fix or delete it. Tests that stay quarantined past the deadline are deleted. This sounds harsh; it is necessary.

**Baseline-update workflow.** Visual baselines committed in git are a form of snapshot — they encode intentional appearance. When a designer changes a button color, the visual test will fail. That is not a bug; it is the system working. The workflow for intentional changes: open a PR, let CI fail and upload the diff artifact, the reviewer confirms the visual change is intentional, then re-run with `--update-snapshots` in the CI container, commit the new baselines, and merge. Never update baselines locally and push them — the rendering environment mismatch will cause spurious failures for everyone else.

---

## The workflow (copy this)

**Phase 1: Add visual coverage**

1. Install nothing — `toHaveScreenshot` is built into `@playwright/test`.
2. Create `test-utils/freeze.css` with the animation-freezing rules above.
3. In `playwright.config.ts`, configure the snapshot path and global screenshot options:

```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  snapshotPathTemplate: '{testDir}/__screenshots__/{testFilePath}/{arg}-{projectName}{ext}',
  expect: {
    toHaveScreenshot: {
      animations: 'disabled',
      stylePath: './test-utils/freeze.css',
      threshold: 0.2,
      maxDiffPixels: 50,
    },
  },
});
```

4. Write your first visual test, masking dynamic regions:

```ts
// tests/checkout.visual.spec.ts
import { test, expect } from '@playwright/test';

test('checkout page matches baseline', async ({ page }) => {
  await page.goto('/checkout');
  await page.waitForLoadState('networkidle');

  await expect(page).toHaveScreenshot('checkout-full.png', {
    mask: [
      page.locator('[data-testid="order-timestamp"]'),
      page.locator('[data-testid="user-avatar"]'),
      page.locator('.ad-slot'),
    ],
  });
});
```

5. Run once to generate baselines: `npx playwright test --update-snapshots`. Review every generated image manually. If they look right, `git add` the `__screenshots__` directory and commit.

6. In your CI pipeline, run tests normally (no `--update-snapshots`). On failure, upload the `test-results` directory as an artifact — it contains the actual screenshot, the expected baseline, and the diff image side-by-side.

**Phase 2: Add accessibility coverage**

7. Install: `npm install --save-dev @axe-core/playwright`
8. Create an accessibility fixture so you can reuse the configured builder:

```ts
// tests/fixtures/a11y.ts
import { test as base } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

type A11yFixtures = {
  makeAxeBuilder: () => AxeBuilder;
};

export const test = base.extend<A11yFixtures>({
  makeAxeBuilder: async ({ page }, use) => {
    const factory = () =>
      new AxeBuilder({ page }).withTags([
        'wcag2a',
        'wcag2aa',
        'wcag21a',
        'wcag21aa',
      ]);
    await use(factory);
  },
});

export { expect } from '@playwright/test';
```

9. Use the fixture in your critical-flow specs:

```ts
// tests/checkout.a11y.spec.ts
import { test, expect } from '../fixtures/a11y';

test('checkout flow has no accessibility violations', async ({ page, makeAxeBuilder }) => {
  await page.goto('/checkout');

  const results = await makeAxeBuilder()
    .exclude('#live-chat-widget') // third-party, ticket #1234
    .analyze();

  expect(results.violations).toEqual([]);
});

test('checkout page — serious/critical violations only gate', async ({
  page,
  makeAxeBuilder,
}) => {
  await page.goto('/checkout');

  const results = await makeAxeBuilder().analyze();

  const blocking = results.violations.filter((v) =>
    ['serious', 'critical'].includes(v.impact ?? '')
  );

  // Print a readable summary before asserting
  if (blocking.length > 0) {
    console.table(
      blocking.map((v) => ({
        id: v.id,
        impact: v.impact,
        nodes: v.nodes.length,
        description: v.description,
      }))
    );
  }

  expect(blocking).toHaveLength(0);
});
```

**Phase 3: Write the ownership policy**

10. Add a `TESTING.md` (or a section in `CONTRIBUTING.md`) with the team policy. See the "Produce the artifact" section below for the full template.

---

## Produce the artifact

### 1. Visual test with masking and animation freeze

```ts
// tests/critical-flow.visual.spec.ts
import { test, expect } from '@playwright/test';

test.describe('critical flow — visual baselines', () => {
  test.beforeEach(async ({ page }) => {
    // Ensure consistent state: logged in, cart populated
    await page.goto('/checkout?test_mode=true');
    await page.waitForLoadState('networkidle');
  });

  test('checkout summary panel', async ({ page }) => {
    await expect(page.locator('[data-testid="summary-panel"]')).toHaveScreenshot(
      'summary-panel.png',
      {
        animations: 'disabled',
        stylePath: './test-utils/freeze.css',
        mask: [
          page.locator('[data-testid="item-price"]'), // varies by session
          page.locator('[data-testid="delivery-eta"]'), // live calculation
        ],
        maxDiffPixels: 30,
      }
    );
  });

  test('full page — above the fold', async ({ page }) => {
    await expect(page).toHaveScreenshot('checkout-atf.png', {
      clip: { x: 0, y: 0, width: 1280, height: 800 },
      animations: 'disabled',
      stylePath: './test-utils/freeze.css',
      mask: [page.locator('[data-testid="user-greeting"]')],
    });
  });
});
```

### 2. Accessibility gate fixture + spec

```ts
// tests/fixtures/a11y.ts  (see Phase 2 above)

// tests/critical-flow.a11y.spec.ts
import { test, expect } from '../fixtures/a11y';

test.describe('critical flow — accessibility gate', () => {
  test('checkout page: no WCAG 2.1 AA violations', async ({
    page,
    makeAxeBuilder,
  }) => {
    await page.goto('/checkout');
    await page.waitForLoadState('networkidle');

    const results = await makeAxeBuilder()
      .exclude('#live-chat-widget')
      .analyze();

    expect(results.violations).toEqual([]);
  });

  test('order confirmation page: no WCAG 2.1 AA violations', async ({
    page,
    makeAxeBuilder,
  }) => {
    await page.goto('/order-confirmed?id=test-123');
    await page.waitForLoadState('networkidle');

    const results = await makeAxeBuilder().analyze();
    expect(results.violations).toEqual([]);
  });
});
```

### 3. Suite-ownership policy (one-pager)

```markdown
# E2E Suite Ownership Policy

## Speed budget
- Critical-path suite (smoke): ≤ 10 minutes in CI (4 shards, 2 workers each)
- Full suite: ≤ 20 minutes in CI (8 shards, 2 workers each)
- If a PR's new tests push past budget: either add a shard or justify why
  the test belongs at the E2E layer at all.

## Test pyramid
- E2E tests cover only flows the business cannot ship without.
- Target: E2E tests are ≤ 10% of total test count.
- New features start with unit and integration coverage. E2E is added for
  the critical path only after unit/integration exist.

## Flake quarantine
1. Any test that requires a retry to pass in CI on 2 consecutive days is
   automatically tagged `@quarantine` via a CI script.
2. A ticket is auto-created and assigned to the last author.
3. The quarantined test runs in a separate Playwright project
   (`quarantine`) that does NOT block the pipeline.
4. Owner has one sprint (2 weeks) to fix or delete.
5. Tests quarantined past the deadline are deleted on the next sprint start.
   Deletion is not failure — it is keeping the suite trusted.

## Visual baseline update workflow
1. When a visual test fails due to an intentional UI change, open a PR.
2. CI uploads the diff artifact automatically on visual failure.
3. Reviewer views the diff, confirms the change is intentional, and
   leaves a "baselines LGTM" comment.
4. Author triggers the "Update Baselines" CI job (runs Playwright in Docker
   with --update-snapshots), which commits the new .png files to the branch.
5. PR is merged normally. Baselines are NEVER updated from a local machine.

## Accessibility gate
- Every new page-level E2E test must include a WCAG 2.1 AA axe scan.
- `serious` and `critical` violations block merge.
- `moderate` and `minor` violations are filed as tickets, not merge blockers,
  unless the page is covered by a legal/compliance requirement.
- Third-party widget exclusions must have a linked ticket and a review date.

## Ownership
- Each test file has an `@owner` annotation in its describe block.
- Owners are team names (e.g., `@checkout-team`), not individuals.
- The `#e2e-alerts` Slack channel receives CI failure notifications.
- Weekly: the on-call engineer reviews the quarantine list and flake rate.
- Monthly: the suite lead reviews the speed budget and pyramid ratios.
```

---

## Pitfalls

### 1. Generating baselines locally, committing them, watching CI fail forever

**What happens:** Your Mac renders fonts with subpixel smoothing that Linux CI does not. Every visual test fails in CI with a diff that looks fine to human eyes but has hundreds of differing pixels.

**The fix:** Establish a rule on day one — baselines live in the Docker environment. Either run `docker run --rm -v $(pwd):/work mcr.microsoft.com/playwright npx playwright test --update-snapshots` locally, or let a CI job generate them. Check current Playwright docs for the exact Docker image tag and recommended workflow, as the image naming has evolved.

### 2. Not masking dynamic content, then papering over with huge `maxDiffPixels`

**What happens:** A timestamp, avatar, or counter changes every run, so you set `maxDiffPixels: 5000` to make it pass. Now real regressions are also masked.

**The fix:** Mask dynamic regions precisely. Keep `maxDiffPixels` at a small, meaningful number (single digits to low tens). If you find yourself raising it to suppress noise, that is a signal you need more masks, not more tolerance.

### 3. Asserting `results.violations.toEqual([])` on a page you haven't fixed yet

**What happens:** You add the axe test before fixing known violations. It fails immediately, so you disable the rule, then disable another, until `disableRules` is a list of ten items.

**The fix:** Use the impact filter pattern from Phase 2 — assert only on `serious` and `critical` to unblock CI, file tickets for the rest, and set a roadmap to tighten the gate over time. Document in the policy exactly which violations are temporarily excluded and why.

### 4. Treating `animations: 'disabled'` as a complete solution for JS-driven animations

**What happens:** CSS animations freeze, but a JavaScript-driven carousel or skeleton loader is still mid-frame when the shot fires. You get a screenshot that shows a partially-loaded skeleton, and the diff is massive.

**The fix:** Add `page.waitForSelector('[data-testid="content-loaded"]')` or similar before the screenshot, so the component has settled into its final state. Combine with `stylePath` for CSS freeze and explicit waits for JS-driven transitions.

### 5. Running axe on a page in an error state

**What happens:** The page has an uncaught JS error that collapses half the DOM. Axe scans what's there, finds no violations in the broken half (because it's gone), and the test passes. Meanwhile the page is broken.

**The fix:** Always assert on at least one content element before running axe — `await expect(page.locator('h1')).toBeVisible()` — so you know the page rendered correctly before you scan it.

### 6. No speed budget → suite drifts to 45 minutes

**What happens:** Over 18 months, every new feature gets an E2E test. The suite grows from 50 tests to 400. CI runtime climbs from 8 minutes to 45. Engineers stop waiting for CI and merge optimistically. The suite stops being a gate and becomes a post-merge notification.

**The fix:** Set the budget before you need it. The moment you have a budget number, adding tests becomes a conversation about architectural fit, not just coverage.

### 7. Flake quarantine with no expiry → quarantine list grows forever

**What happens:** Quarantined tests accumulate. After six months, 30 tests are quarantined. Nobody remembers why. The pipeline is "passing" but the quarantine project is a graveyard of ignored signals.

**The fix:** Hard expiry enforced by CI. A script reads the `@quarantine` tag and the date it was added (stored in a comment or a JSON sidecar). Tests past their deadline fail the quarantine project loudly, forcing a delete-or-fix decision.

---

## Terms used

**`toHaveScreenshot(name, options?)`**
The Playwright assertion that captures a screenshot, stores or compares against a named baseline, and fails on pixel differences exceeding the configured tolerance. The first run writes the baseline; all subsequent runs compare.

**Baseline**
The committed reference screenshot that `toHaveScreenshot` compares against. Baselines are first-class code artifacts — they belong in git, they are reviewed in PRs, and they are regenerated intentionally, not automatically.

**`mask`**
An option on `toHaveScreenshot` accepting an array of `Locator` objects whose bounding boxes are painted over with a solid color before comparison, preventing dynamic content from causing spurious diffs.

**`stylePath`**
An option that injects a CSS file into the page before the screenshot fires. Used to freeze animations and transitions that `animations: 'disabled'` does not cover.

**`animations: 'disabled'`**
The default mode for `toHaveScreenshot` — Playwright pauses CSS animations and transitions to a fixed state before capture.

**`threshold`**
A per-pixel color difference tolerance (0–1, default 0.2) used by the pixelmatch comparator. Lower is stricter.

**`maxDiffPixels`**
An absolute count of pixels that may differ before the comparison fails. Unset by default. Use a small, explicit value rather than a large suppression number.

**`snapshotPathTemplate`**
A config option that controls where baseline files are stored. Supports tokens like `{platform}`, `{projectName}`, `{testFilePath}` — enabling per-OS, per-browser baseline directories.

**`@axe-core/playwright`**
The official npm package that integrates the axe-core accessibility engine with Playwright. Exports `AxeBuilder`, a chainable class for scoping and running accessibility scans.

**`AxeBuilder`**
The main class from `@axe-core/playwright`. Instantiated with `{ page }`, configured with chained methods (`.withTags()`, `.include()`, `.exclude()`, `.disableRules()`), and run with `.analyze()`.

**`.analyze()`**
The method that injects axe-core into the page and runs the full scan. Returns an `AxeResults` object containing `violations`, `passes`, `incomplete`, and `inapplicable` arrays.

**`.withTags(tags)`**
Scopes the axe scan to rules matching specific WCAG tags (e.g., `'wcag2a'`, `'wcag2aa'`, `'wcag21aa'`). Without this, axe runs all rules including experimental ones.

**`violations`**
The `AxeResults` array you assert against. Each entry has `id` (rule name), `impact` (`minor` | `moderate` | `serious` | `critical`), `description`, and `nodes` (the affected DOM elements).

**Speed budget**
A hard time limit for how long the E2E suite may take in CI. Functions as a forcing function: when adding tests would breach the budget, the team must decide whether to shard more or challenge the test's placement in the pyramid.

**Flake quarantine**
A defined process for isolating tests that intermittently fail: tagging them, removing them from the blocking pipeline, assigning an owner, and enforcing a fix-or-delete deadline.

**Test pyramid**
The layered model where unit tests are the wide base (many, fast, cheap), integration tests are the middle, and E2E tests are the narrow apex (few, slow, expensive). E2E tests belong at 5–10% of total test count.

**`snapshotDir`**
A config option (alternative to `snapshotPathTemplate`) that sets the root directory for all screenshot baselines.

**pixelmatch**
The image comparison library Playwright uses internally for `toHaveScreenshot`. Compares images pixel-by-pixel in YIQ color space.

---

## Going deeper

You have now completed the full Playwright curriculum. The logical next studies branch in three directions:

**1. Component testing (experimental boundary).** Playwright's component testing (`@playwright/experimental-ct-react` and its equivalents for Vue, Svelte) mounts individual components in a real browser without a full application stack. As of 2025–2026 this feature is marked experimental — check the current Playwright docs for stability status and API surface before adopting it in production. It sits between unit and E2E in the pyramid and is worth watching.

**2. Deeper accessibility engineering.** axe-core catches automated-detectable violations — roughly 30–40% of WCAG issues. The rest require manual audits, user testing with assistive technology, and keyboard-navigation walkthroughs. The [WCAG 2.1 specification](https://www.w3.org/TR/WCAG21/) and the [ARIA Authoring Practices Guide](https://www.w3.org/WAI/ARIA/apg/) are the primary references. Playwright can drive keyboard-navigation tests (`page.keyboard.press('Tab')`) and focus assertions (`await expect(locator).toBeFocused()`).

**3. Observability and analytics.** Tools like [Currents](https://currents.dev) and [Playwright's built-in blob reporter with merge](https://playwright.dev/docs/test-sharding) give you per-test flake rates, duration trends, and CI cost attribution over time. At scale, the ownership policy is only as strong as the data feeding it. Connecting your suite to an observability layer closes the loop between policy and reality.

**Bridge to what you've built.** You started in rung 1 with a single recorded test and a fuzzy understanding of what "the runner" meant. You now have a mental model that spans the full stack: out-of-process execution, auto-waiting, role locators, fixture composition, page objects, network control, auth reuse, parallel sharding, trace-driven debugging, visual regression, accessibility gating, and the organizational policy that keeps it all honest. The suite is only as good as the culture around it. Write the policy. Hold the budget. Trust the gate.
