# a11y CI gate

> Accessibility is not a feature you add at the end — it's a quality bar you enforce at the merge gate, the same way you enforce tests and type safety.

## Intuition

Imagine your team agrees on a code style guide. You don't *trust* that everyone will follow it — you add ESLint to CI and fail the build when they don't. Accessibility works the same way. Without automation, a11y regressions slip in silently: a developer replaces a `<button>` with a styled `<div>`, another drops an image with no `alt`, and neither shows up in a code review.

The axe-core CI gate is the enforcement layer. It runs automated accessibility checks against every component on every PR. If anything violates WCAG AA, the build fails and the merge is blocked — exactly like a failing unit test. This is what turns accessibility from a nice-to-have into an org-level invariant.

## What's actually happening

**axe-core** is Deque's open-source accessibility rules engine. It takes a DOM node, walks the accessibility tree, and checks rules derived from WCAG 2.0/2.1/2.2 and WAI-ARIA specs. Each rule produces a verdict: `pass`, `violation`, `incomplete` (needs human review), or `inapplicable`. Violations come tagged with an **impact level** — `critical`, `serious`, `moderate`, or `minor` — and a WCAG success criterion.

In a real CI pipeline the typical setup is:

1. **Build Storybook** — every component gets its own isolated story, so axe can test it outside the full application.
2. **`@axe-core/storybook`** (or `jest-axe` / `playwright/axe`) — runs axe against each story's rendered DOM.
3. **Fail on `critical` / `serious`** — most teams block on those two and warn on `moderate` / `minor`, because the critical ones (missing labels, missing alt text, keyboard traps) have the biggest real-world impact.
4. **Publish a structured report** — post the violation list as a PR comment so developers see exactly what to fix without leaving GitHub.

**What axe catches automatically (~30–40% of WCAG issues):**
- Missing or empty alt text on images
- Form inputs without associated labels
- Interactive elements that are not keyboard-operable (`<div onclick>` instead of `<button>`)
- Insufficient color contrast (4.5:1 for normal text, 3:1 for large)
- Missing landmark roles, empty headings, duplicate IDs

**What axe cannot catch (requires manual or screen-reader testing):**
- Whether alt text is *meaningful* (axe can't tell if "photo.jpg" describes what the image shows)
- Focus order that is technically valid but logically confusing
- Dynamic announcements that arrive at the wrong time
- Complex widget patterns where the ARIA is syntactically correct but behaviorally wrong

Automated gates are not a replacement for manual audits — they're a floor that guarantees a minimum standard.

## Walkthrough

The PoC simulates a full CI pipeline run against three Storybook components — two with real violations, one clean.

**Running the pipeline:** press "Run pipeline" and watch the steps execute in sequence. Each step lights up, runs briefly, then settles to pass or fail. The two failing components block the final gate step, marking the pipeline failed and displaying the block message.

**ImageCard** has one critical violation: the `<img>` element is missing an `alt` attribute entirely. A screen reader will announce the filename or the URL, which is meaningless to a user. WCAG 1.1.1 (Level A) requires all non-decorative images to have text alternatives. The fix is one attribute — `alt="descriptive text"` — or `alt=""` if the image is purely decorative.

**LoginForm** has three violations:
- Two `<input>` elements rely on `placeholder` as their label. Placeholders disappear on focus and are not consistently announced by screen readers. The fix is a real `<label>` element associated via `for`/`id` or wrapping the input.
- The "Sign in" button is a `<div onclick>`, which is not in the tab order by default and is not announced as a button by screen readers. Replace with `<button>` — that's it.
- The placeholder text has insufficient color contrast at 2.4:1. WCAG 1.4.3 requires 4.5:1 for normal text. Use a real label instead, or darken the placeholder color.

**NavMenu** passes — it uses a semantic `<nav>` with `aria-label`, a `<ul>` with `role="list"`, and real `<a>` elements. There is nothing for axe to flag.

**Clicking a component card** opens the axe report for that component: the raw HTML under test, each violation expandable to show its WCAG criterion, the failing node, and the exact fix. This is what the PR comment would look like.

**The legal landscape panel** shows the four main regulatory frameworks that make accessibility a legal requirement, not just a best practice. ADA litigation in the US has created case law treating public websites as places of public accommodation. The EU's EAA came into effect in June 2025. Organizations that fail to meet WCAG AA can face litigation, regulatory fines, and reputational damage — which is why the CI gate is not optional at org scale.

## Tools

- **axe-core** — the rules engine; runs in-browser or in Node, returns structured violation objects with WCAG mappings and suggested fixes. Use it anywhere you can access a DOM: `jest-axe` for unit tests, `@axe-core/playwright` for end-to-end, `@axe-core/storybook` for component-level gates.
- **`@axe-core/storybook`** — wraps axe-core as a Storybook addon; runs automatically when you open a story in development and on every story in CI. Best entry point for component libraries.
- **`jest-axe`** — integrates axe into Jest tests via `render()` + `toHaveNoViolations()`; use when you want a11y assertions at the unit-test layer alongside behavioral tests.
- **`@axe-core/playwright`** / **`axe-playwright`** — runs axe on full page renders in Playwright E2E tests; catches issues that only appear when multiple components compose together.
- **Deque axe DevTools (browser extension)** — the DevTools-integrated version of axe-core; use it to inspect violations interactively in the browser, highlight failing elements, and see the accessibility tree alongside the DOM.
- **Chrome DevTools → Accessibility panel** — shows the computed accessibility tree for any selected element; use it to verify ARIA roles, states, properties, and label associations without leaving DevTools.
- **Chrome DevTools → Lighthouse** — built-in audit runs a subset of axe rules plus additional heuristics; use it for a quick full-page scan with a scored report, especially during manual audits.
- **NVDA (Windows) / VoiceOver (macOS/iOS)** — free screen readers for manual testing of the 60–70% of issues axe cannot catch; use after every significant UI change to verify focus order, live region announcements, and widget keyboard patterns.
- **axe-linter / eslint-plugin-jsx-a11y** — static analysis in the editor and as a lint gate; catches simple issues (missing alt, non-interactive elements with click handlers) before runtime. Run as a pre-commit hook for the fastest feedback loop.
- **WAVE (browser extension)** — visual overlay of accessibility issues directly on the page; useful for non-engineers in design review and QA because findings are spatially overlaid on the UI.
