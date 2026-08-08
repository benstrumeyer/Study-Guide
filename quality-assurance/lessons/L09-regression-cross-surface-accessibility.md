# L09 — Regression Strategy, Cross-Surface and Accessibility Quality

> **Three ways a growing product silently rots**: every change risks breaking what worked, every new market adds a surface you haven't tested, and every feature built without ramps excludes a class of users — regression, cross-surface quality, and accessibility are the three quality problems that scale badly and punish neglect the most visibly.

**Tier:** Expert  ·  **Lesson handle:** A regression strategy document (critical-core suite + automated vs. smoke decision + change-scoping rule), a usage-data-justified support matrix, and an accessibility checklist pairing automated tooling with a real assistive-technology pass — all written for one real product.

---

## Intuition

Imagine a city that has been growing for fifteen years. Every year the construction crews add new towers, new bridges, new subway lines. The city looks impressive from the air. But nobody has gone back to check the foundations of the buildings that went up in year two. The old bridges have been rerouted around, not inspected. And every single building was designed for able-bodied people in a temperate climate — there are stairs everywhere, no ramps, and the heating systems assume moderate winters.

Now imagine three different failure modes hitting the city at the same time.

The first: a new tower is built in the financial district, and its foundation work vibrates a hairline crack through the supports of the old bridge three blocks away. Nobody checked the bridge. Six months later, the bridge collapses. Engineers call it "regression" — the city worked, you added something new, and now something old that used to work no longer does. The cause was the new addition. The victim was the old infrastructure.

The second: the city expands into the far north. The same building designs are deployed — the same materials, the same mechanical systems — because they worked fine in the temperate core. The first winter, pipes freeze, concrete spalls, and the heating systems fail entirely. The city had never tested its designs against that climate. It had a one-climate support matrix, implicit and unexamined, and called it universal.

The third: a resident who uses a wheelchair tries to get to work. The city's buildings are beautiful, functional for most residents, and completely impassable for her. The stairs are not a bug that anyone filed. Nobody thought to check. Accessibility was never treated as a quality dimension — it was treated as someone else's department, or as compliance paperwork, or simply not treated at all.

These three failure modes describe exactly what happens to software products that grow without deliberate strategy. Regression is the old bridge. Cross-surface quality is the frozen city. Accessibility is the missing ramp. And the expert move is to address all three not as reactive fire drills, but as designed, maintained, living strategies — each fitted to the actual users and actual failure modes of the specific product you're building.

---

## What's actually happening

### Regression: the problem of accumulated working software

Every time you change a line of code, you introduce a risk. Not the risk that the new feature is broken — your pre-release testing covers that. The risk is that something that worked before no longer works, because your change had effects you didn't anticipate.

This is regression. And the insidious thing about regression is that it scales in exactly the wrong direction. A product with ten features can be manually re-checked in an afternoon. A product with two hundred features, running on a CI pipeline that takes forty minutes, serving millions of users — you cannot re-test everything before every release. The combinatorial space of "every feature, every edge case, every integration" is orders of magnitude larger than any team's testing bandwidth.

The naive response to this is to automate everything. This leads to suites with thousands of tests, many of them testing low-value cases, many of them flaky, all of them expensive to maintain. The suite becomes a liability. Engineers start ignoring failures. The gate stops gating.

The disciplined response is to design a regression strategy. That strategy has three distinct components:

**1. The critical-core suite**

Every product has a set of flows that must never break. Not "it would be nice if they worked." Must. Never. Break. These are the flows that, if broken, would cause the company to stop generating revenue, or patients to receive incorrect information, or users to lose their data. These flows are the load-bearing walls of the city.

Identifying the critical core requires a conversation with the product, engineering, and business. "If exactly one thing broke in tonight's release and nobody noticed until morning, what would it be?" Run that question until you have a list of five to fifteen flows. These flows become the critical-core suite — tested on every merge, every deploy, every release candidate. They are not optional. They are the floor.

The critical-core suite should be automated where possible, because its value comes from running constantly. But "automated" does not mean "comprehensive." A smoke test that confirms the checkout flow completes end-to-end is far more valuable than two hundred unit tests that check internal logic the user never sees.

**2. Automated vs. manual smoke decisions**

Not every regression test should be automated, and not every regression test should be manual. The decision framework from rung 6 applies here directly: automate when the flow is stable, repeatable, and high-value; keep humans on exploration, judgment, and volatile specs.

For regression specifically, the calculus is: if this flow changes specification frequently, automating it creates maintenance debt faster than it catches bugs. If this flow is stable and has broken in the past due to unrelated changes, automation is a strong win. The signal is "has this broken before due to accidental regression" — if yes, that is a prime candidate for automation.

Manual smoke tests are appropriate for flows that require visual judgment, flows where the spec is in active development, or flows where the value is in a human experiencing the full interaction and noticing something is off. A manual smoke pass before release is not a failure of maturity — it is a deliberate choice to apply human judgment where tooling cannot.

**3. Scoping regression to the change**

This is the move that separates expert QA from mechanical QA. Rather than re-running the entire regression suite for every change, you scope regression to what a given change could plausibly touch.

Think about it the way rung 5 taught you to think about blast radius for a bug. A change to the payment module has a blast radius that includes checkout, order confirmation, receipt emails, refund flows, and any integration that calls the payment service. It does not have a blast radius that includes the user profile page, the search feature, or the mobile app's notification settings — unless there is a shared dependency between them, which you must reason about explicitly.

Scoping regression to the change means: run the critical-core suite always, then add the test areas that touch the modified code, its dependencies, and the features that depend on it. This requires understanding the architecture well enough to reason about dependencies — which is why regression strategy belongs at the expert tier.

The discipline is to document this scoping logic. Not just to do it intuitively, but to write it down: "Changes to the authentication module require regression of: login, logout, password reset, session management, any feature that requires auth state." This becomes a reference card that any engineer or QA person can use.

### Cross-surface quality: the combinatorial explosion

Every product runs somewhere. For a consumer web application, "somewhere" is a nearly infinite space: hundreds of browser versions, dozens of operating systems, thousands of device models, a dozen viewport ranges, multiple input modes. For a mobile app, it's OS versions, screen sizes, hardware capabilities, and carrier environments. For a desktop application, it's OS versions, hardware configurations, and display settings.

You cannot test all of this. The combinatorial space is not just large — it is effectively infinite. A support matrix is the deliberate, documented decision about which slices of that space you will test, which you will support at best effort, and which you will declare out of scope.

**Building a defensible support matrix from usage data**

The word "defensible" is doing real work here. A support matrix is not a guess. It is not based on personal preferences, or what's easy to test, or what the engineers happen to own. It is derived from real data about your real users.

The primary source is your analytics. Which browsers are your users actually using? Which OS versions? Which device categories? If you have a mobile app, which OS version distribution does your install base show? If you run a consumer site, your analytics will tell you that a certain percentage of your traffic comes from a specific browser version, and that percentage represents a population of real users you will either serve or fail.

The support matrix decision is a business decision as much as a technical one. If three percent of your traffic comes from a browser that requires significant additional testing and workarounds to support, the question is whether the cost of supporting it is worth the revenue or value represented by those users. The QA expert's job is not to make that decision — it is to make the data visible so the decision can be made consciously.

A minimal support matrix for a consumer web application might distinguish: fully tested and supported (the tier you run full regression on), best effort (you will investigate and fix bugs on a case-by-case basis), and out of scope (not supported, not tested, users will be informed or redirected). Documenting these tiers explicitly prevents the passive assumption that "we support everything" — which means you commit to nothing and fail everyone.

**Where cross-surface differences actually bite**

Different surfaces fail in different and predictable ways. Knowing the failure modes lets you design targeted tests.

Rendering and layout is the most common failure surface. CSS that looks correct in a modern browser may render differently in an older version. Flexbox behavior, grid support, font rendering, subpixel rendering, print stylesheets — all of these can produce visual defects that are invisible in development and glaring in production. A layout test that snapshots a key page at multiple viewport widths catches most of these.

Input modes are a frequently ignored failure surface. A feature designed for mouse interaction often has gaps for touch users (hover states that never fire, small tap targets, swipe gestures that conflict with browser navigation) and gaps for keyboard users (focus order that's broken, interactive elements that aren't reachable, dialogs that trap keyboard navigation). Testing explicitly for touch on a real device, not just a simulated viewport, and for keyboard-only navigation is essential.

Capability differences are the third failure surface. An older browser may lack a CSS feature, a JavaScript API, or a Web API that your newer code depends on. A low-end device may not have the memory or CPU to run a complex JavaScript animation smoothly. A slow network connection may expose assumptions about asset loading that never surfaced on a fast local network. These are not hypothetical — they are the actual experience of users in emerging markets, on older hardware, or on mobile networks.

### Accessibility: the most neglected quality dimension

Accessibility is the area where the gap between what teams say and what teams do is widest. Most teams will agree, if asked, that accessibility matters. Far fewer teams have a first-class accessibility QA process. The result is that accessibility defects are among the most common class of escaped defects — found late, if found at all, often by users rather than QA.

The expert position is to treat accessibility as a quality dimension equivalent to functionality. A feature that is inaccessible to screen reader users is broken for screen reader users. It is not "compliant but functional" — it is broken.

**What accessibility quality actually covers**

Accessibility quality has several dimensions, each requiring different validation approaches:

Keyboard operability means every function of the product can be performed using a keyboard alone, without a mouse. This includes not just reaching interactive elements (via tab navigation), but performing every action, navigating every flow, and recovering from every error state — all without touching a pointing device. Many teams discover that their products have entire flows that are completely inaccessible by keyboard: date pickers that only work with mouse clicks, drag-and-drop interfaces with no keyboard alternative, modal dialogs that trap focus and can't be dismissed.

Screen-reader semantics means the product communicates its structure, roles, and state to users who can't see the screen. This is not about visual layout — it is about the meaning conveyed by markup and ARIA attributes. A button that says "Submit" and looks like a button is fine. A div that looks like a button but has no role, no accessible name, and isn't keyboard-focusable is broken for screen reader users. Headings that are used for visual styling rather than document structure break the navigation model that screen reader users depend on.

Focus management means that as the user navigates — particularly in dynamic experiences where content appears and disappears — focus is moved predictably and logically. When a modal opens, focus should move into the modal. When it closes, focus should return to the triggering element. When a form submits and shows an error, focus should move to the error message or the first invalid field. These behaviors are invisible to sighted mouse users and critical to keyboard and screen reader users.

Color contrast means the text and interactive elements on the screen have sufficient contrast ratio against their backgrounds for users with low vision or color vision deficiencies. This is one of the few accessibility dimensions where automated tooling is both reliable and comprehensive — contrast ratios are calculable from the rendered color values.

**Why automated accessibility checks alone are not enough**

This is a critical point that even teams with good intentions frequently misunderstand. There are automated accessibility checking tools that scan a page and report violations. These tools are valuable. They are also insufficient.

The tools can reliably catch things that are mechanically checkable: missing alt text, color contrast violations, form inputs without labels, invalid ARIA attribute values. These are the checklist items — necessary but not sufficient.

```javascript
import AxeBuilder from "@axe-core/playwright";

test("checkout page has no automatically detectable a11y violations", async ({ page }) => {
  await page.goto("/checkout");
  const results = await new AxeBuilder({ page }).analyze();
  expect(results.violations).toEqual([]);
});
```
*This catches missing labels and contrast failures — it will not tell you whether the custom date picker is operable with a screen reader.*

What automated tools cannot reliably check: whether the logical reading order in the DOM matches the visual reading order, whether custom widgets (date pickers, sliders, carousels) are actually operable with a screen reader, whether focus management in a complex interactive flow is sensible, whether error recovery is possible for keyboard users, whether the product makes sense at all when heard rather than seen.

The only way to discover these barriers is to actually use a screen reader. Not to simulate it — to use it. To navigate through your checkout flow using only VoiceOver or NVDA and a keyboard. To try to fill out your form without using a mouse. To listen to what your product sounds like. This is uncomfortable and slow the first time. It is also one of the most effective debugging sessions a QA person or developer can do.

A first-class accessibility QA process pairs automated tooling — integrated into CI to catch the checkable items early — with a manual assistive-technology pass on key flows before each significant release. The AT pass covers: keyboard-only navigation of the critical flows, screen reader navigation of the same flows, and a check of any new dynamic interactions.

**The compliance vs. quality distinction**

Accessibility standards like WCAG exist and provide useful structure. But treating accessibility purely as compliance — checking boxes against a standard — produces accessible-on-paper products that are still painful to use. The expert framing is: does a user of assistive technology have a comparable experience? Not an identical experience — a comparable one. Can they complete the task? Is it reasonable? Is the information equivalent?

This is a quality judgment, not a compliance audit. And like all quality judgments, it requires human evaluation of a real experience.

### The unifying expert move: fit the strategy to this product

A consumer travel site, an internal HR tool, and a medical device management application have different regression strategies, different support matrices, and different accessibility obligations — not because the principles differ, but because their users, failure modes, and consequences differ.

The consumer travel site has millions of users across an enormous range of devices. Its regression strategy has a large automated critical-core suite (search, booking, payment, confirmation). Its support matrix covers a wide range of browsers because the data demands it. Its accessibility obligations are both legal and ethical — failing a screen reader user means they can't book travel.

The internal HR tool has a known user population using company-managed devices. Its support matrix is narrow by design — IT controls the browser and OS version. Its regression strategy can be leaner because the change rate and blast radius are lower. Its accessibility obligations are still real — employees with disabilities use it — but the audit context differs.

The medical device management application may have a narrow user base but catastrophic failure consequences. Its regression strategy is comprehensive and conservative — the critical-core suite covers almost everything, automated regression runs on every change, manual verification is required before every release. Its support matrix is specified by the regulatory context, not just analytics. Accessibility may be required by law and by the clinical context.

The expert doesn't have a template. The expert has a framework for thinking about which product they're building, who the users are, and what the failure modes look like — and then designs each strategy accordingly.

---

## The workflow (copy this)

**Step 1: Identify the critical core**

Gather: a product person, an engineer, and someone from customer support (they know what breaks people). Ask: "If exactly one flow broke silently tonight and we discovered it at 9am tomorrow through customer reports, which flow would we most regret?" Write down every answer. Then ask: "What are the flows that, if broken, generate revenue loss, data loss, or safety risk?" Combine these lists. You now have a candidate critical-core list of flows.

Narrow it to the five to fifteen flows that are truly must-never-break. Be ruthless. If everything is critical, nothing is. Document each flow with: the user action, the expected outcome, and the signal that indicates it is broken.

**Step 2: Decide automated vs. manual for critical-core**

For each flow in the critical core, answer three questions:
- Has this broken before due to unrelated changes? (yes = strong automation candidate)
- Is the spec stable, or does it change frequently? (unstable spec = lean manual)
- Does this flow require visual or experiential judgment to verify? (yes = include a human in the loop)

Assign each flow: fully automated, automated with manual visual check, or manual smoke only. Document the rationale.

**Step 3: Define the change-scoping rule**

Write a reference card: "When a change touches [area], regression must cover [areas]." Do this for each major area of your codebase: authentication, payments, data storage, core UI, integrations, notifications, and any other significant domain. The format is simple — a table with two columns: "Change Area" and "Regression Scope." This card becomes the default for any engineer or QA person asking "what do I need to re-test?"

**Step 4: Pull usage data and build the support matrix**

Pull three months of analytics: browser + OS + device breakdown by sessions (not just users — sessions weight by actual usage). Identify the cutoffs: the top tiers that collectively account for a business-meaningful percentage of traffic. Be explicit about the threshold — you are making a judgment call about which users you will invest in supporting.

Create three tiers:
- Tier 1 (Fully tested): run full regression here on every release
- Tier 2 (Best effort): investigate reported bugs, no proactive regression
- Tier 3 (Out of scope): document and communicate to users if relevant

Write the matrix down and share it. It exists to make the implicit explicit.

**Step 5: Define the accessibility scope and tooling**

Identify which flows are in scope for accessibility QA. At minimum: the critical-core flows. Ideally: any new feature before it ships.

Integrate an automated accessibility checker into your CI pipeline. Configure it to run against the pages in scope on every pull request. Treat violations as blocking on the same basis as functional defects — do not normalize accessibility failures as "we'll fix later."

Define the manual AT pass checklist: which flows, which assistive technologies (at minimum a screen reader), which keyboard-only pass. Commit to running this before each significant release.

**Step 6: Write the artifact**

Combine everything into a single reference document — the combined regression strategy, support matrix, and accessibility checklist. This document lives in your team's documentation alongside the test plan. It is reviewed and updated when the product changes significantly.

---

## Produce the artifact

```markdown
# Regression Strategy, Support Matrix & Accessibility Checklist
## Product: [Product Name]   Last updated: [Date]   Owner: [Name]

---

## 1. Critical-Core Suite

Flows that must never break. Tested on every deploy.

| Flow | User Action | Pass Signal | Automation Status |
|------|------------|-------------|-------------------|
| [e.g., User checkout] | Add item → checkout → payment → confirmation | Order created, confirmation email sent | Automated (E2E) |
| [e.g., User login] | Enter credentials → submit | Dashboard loads, session active | Automated |
| [e.g., Password reset] | Request reset → receive email → reset → login | Login succeeds with new password | Automated |
| [Add more flows...] | | | |

---

## 2. Regression Scoping by Change Area

When a change touches this area, run the critical-core suite PLUS the listed areas.

| Change Area | Additional Regression Scope |
|-------------|----------------------------|
| Authentication / session | Login, logout, password reset, any gated feature, API auth |
| Payment / billing | Checkout, order history, refunds, subscription management |
| Data storage / models | Any feature that reads or writes affected entities |
| Core UI / shared components | All flows using the changed component |
| Notifications / emails | Email receipt, notification preferences, unsubscribe |
| [Add areas relevant to your product] | |

---

## 3. Support Matrix

Derived from: [analytics source], [date range], [session count].

| Tier | Definition | Browsers / OS / Devices | Regression Included? |
|------|-----------|------------------------|----------------------|
| Tier 1 — Fully supported | Full regression, bugs fixed proactively | [e.g., Chrome ≥ last 2 major, Safari ≥ last 2, Firefox ≥ last 2 / macOS 12+, Windows 10+ / iOS 16+, Android 12+] | Yes — every release |
| Tier 2 — Best effort | Bugs investigated on report, no proactive testing | [e.g., Chrome 100–109, older Safari, Samsung Browser] | No |
| Tier 3 — Out of scope | Not tested, not fixed | [e.g., IE, Opera Mini, Android < 10] | No |

Data: Tier 1 covers [X]% of sessions. Tiers 2–3 cover remaining [Y]%.

---

## 4. Accessibility Checklist

### 4a. Automated checks (run in CI on every PR)

- [ ] No missing image alt text
- [ ] All form inputs have associated labels
- [ ] Color contrast meets minimum ratio for all text on affected pages
- [ ] No invalid ARIA attribute values
- [ ] Heading hierarchy is logical (no skipped levels)
- [ ] No automated tool violations at error level

### 4b. Manual AT pass (run before each significant release)

**Keyboard-only navigation:**
- [ ] All interactive elements are reachable by Tab
- [ ] Focus is visible on every focusable element
- [ ] Modals and dialogs trap focus while open, release it on close
- [ ] No keyboard trap outside of modals
- [ ] Every critical-core flow can be completed without a mouse
- [ ] Error states can be reached and recovered using keyboard only

**Screen reader pass** (using [VoiceOver / NVDA / TalkBack]):
- [ ] Page titles are descriptive and unique
- [ ] Heading structure allows navigation to major sections
- [ ] All images have meaningful alt text or are marked decorative
- [ ] All form fields announce their label and any error state
- [ ] Dynamic content updates are announced (success messages, errors)
- [ ] Custom interactive widgets (dropdowns, date pickers, tabs) are operable
- [ ] Every critical-core flow produces sensible audio output throughout

**Other checks:**
- [ ] Touch targets are large enough on mobile (generally ≥ 44×44 CSS pixels)
- [ ] Content reflows correctly at 200% browser zoom without horizontal scroll
- [ ] No content is conveyed by color alone

---

## 5. Review cadence

- Critical-core suite: automated on every merge
- Regression scoping: applied by the engineer or QA person on each PR
- Support matrix: reviewed quarterly or when analytics shift significantly
- Accessibility checklist (automated): CI gate, every PR
- Accessibility checklist (manual AT pass): before every significant release or at minimum monthly
```

---

## Pitfalls

**Pitfall 1: Re-test-everything regression**
The tell: "We run the full suite on every PR" — and the suite takes four hours, nobody reads the failures, and it routinely has twenty flaky tests. The suite has become theater. Fix: Define the critical core explicitly. Run only that on every PR. Run the full suite on a cadence (nightly, pre-release) where failures are actually investigated. A regression suite that nobody trusts is worse than no suite, because it provides false confidence and wastes time.

**Pitfall 2: No critical core defined**
The tell: The regression suite exists, but if asked "what are the five flows that must never break?", nobody can answer consistently. Everything is equally important, so nothing is prioritized. Fix: Run the critical-core identification exercise with product and business stakeholders. Write it down. The written list forces the conversation that was previously implicit.

**Pitfall 3: Support matrix by gut, not data**
The tell: The matrix says "Chrome, Firefox, Safari, and Edge" with no version ranges, no data citation, and no tier definition — because it was written by an engineer who uses those four browsers personally. Fix: Pull three months of analytics. The matrix must have a data source and a date. If you can't cite data, the matrix is a guess and should be labeled as such until you can.

**Pitfall 4: Accessibility as a last-minute scramble**
The tell: Accessibility is not mentioned in sprint planning, not in the definition of done, not in the CI pipeline — and two weeks before a compliance deadline, there is a fire drill. Fix: Add automated accessibility checks to CI now. Add the keyboard and screen reader pass to the definition of done for new features. The cost of remediation after the fact is dramatically higher than catching issues during development.

**Pitfall 5: Relying on automated accessibility checks alone**
The tell: "We run axe on every PR, so we're covered." The team reports zero automated violations and ships a product that is genuinely unusable with a screen reader, because the custom date picker has no keyboard interaction and announces nothing meaningful. Fix: Automated tools catch the mechanically checkable violations. Real barrier discovery requires a human with a screen reader navigating the actual flows. Both are necessary; neither alone is sufficient.

**Pitfall 6: One generic checklist for every product**
The tell: The accessibility checklist, the support matrix, and the critical-core suite are copy-pasted from a template and have never been edited for this product. They reference features that don't exist and omit features that do. Fix: Every product deserves its own tailored artifact. The template is a starting structure. The actual checklist is populated by someone who understands the specific product's users, flows, and failure modes.

**Pitfall 7: Never scoping regression to the change**
The tell: Every PR triggers either the full suite (too slow, ignored) or just unit tests for the changed file (misses cross-area regressions). The team has never written down which areas are connected. Fix: Build the change-scoping reference card. It takes a few hours the first time and saves significant investigation time when regressions occur.

---

## Terms used

- **Regression**: A defect introduced into previously working functionality by a new change. The feature worked before; it no longer does.
- **Regression suite**: The collection of tests run to detect regression. May be automated, manual, or both.
- **Smoke test**: A lightweight pass over the most critical functionality — enough to confirm the build is broadly working, not enough to validate edge cases.
- **Blast radius**: The scope of features and flows that a given change could plausibly affect, used to scope regression effort.
- **Critical-core suite**: The subset of the regression suite covering must-never-break flows, run on every deploy or merge.
- **Support matrix**: The documented, tiered declaration of which browsers, OS versions, devices, and viewports a product officially tests and supports.
- **Cross-browser testing**: Testing a product across multiple browsers to identify rendering, behavior, or API compatibility differences.
- **Cross-device testing**: Testing a product across multiple device types, screen sizes, and hardware capabilities.
- **Accessibility (a11y)**: The quality of a product being usable by people with a range of abilities, including those who rely on assistive technology.
- **Keyboard operability**: The ability to perform all product functions using only a keyboard, without a pointing device.
- **Screen reader**: Assistive technology that reads on-screen content aloud and provides navigation commands for users who cannot see the screen.
- **Screen-reader semantics**: The meaning conveyed to a screen reader by a page's HTML structure, roles, names, and ARIA attributes.
- **Focus management**: The practice of programmatically moving keyboard focus to the appropriate element as the UI state changes.
- **Color contrast**: The luminance ratio between foreground (text) and background colors, which must meet minimum thresholds for users with low vision or color vision deficiencies.
- **Assistive technology**: Any hardware or software that helps users with disabilities interact with technology, including screen readers, switch access, magnification software, and voice control.
- **Flaky test (flakiness)**: A test that produces inconsistent results (passes sometimes, fails sometimes) without any change to the code — unreliable and corrosive to suite trust.
- **Escaped defect**: A defect not caught during the QA process, discovered in production by users.
- **Definition of done**: The agreed set of conditions a piece of work must meet to be considered complete and shippable.
- **Entry criteria / Exit criteria**: Conditions that must be true before a testing phase begins (entry) or before it can be declared complete (exit).
- **Risk-based testing**: The practice of allocating testing effort proportionally to the likelihood and impact of failure, rather than covering everything equally.
- **Severity**: The technical impact of a defect — how badly it affects the system.
- **Priority**: The urgency with which a defect should be addressed — how soon it needs to be fixed relative to business needs.

---

## Going deeper

**Read:**
- The WCAG documentation (Web Content Accessibility Guidelines) is the canonical reference for accessibility standards. Reading the "Understanding WCAG" companion documents is more useful than the spec itself — they explain the intent and provide test procedures for each criterion.
- Heydon Pickering's writing on inclusive design and ARIA is among the most practical accessible content on screen-reader semantics and custom widget patterns.
- The concept of a "test impact analysis" — tools that analyze code changes and predict which tests are affected — is a more sophisticated approach to change-scoped regression. Understanding what these tools do (and don't do) is useful context.

**Practice:**
- Close your mouse. Navigate your own product using only the Tab key and Enter/Space/arrow keys. Try to complete the checkout flow, reset your password, and close a modal. Note every place where you get stuck.
- Install a screen reader (VoiceOver is built into macOS and iOS; NVDA is free for Windows). Navigate to your product's homepage. Tab through it. Listen to what gets announced. Try to understand what the page is communicating to someone who cannot see it.
- Pull three months of browser and device analytics for a product you're working on. Write a support matrix. Notice how much it differs from the implicit assumptions the team has been operating under.

**Bridge to rung 10:** Everything you've built in this lesson — the critical-core suite, the change-scoping rule, the support matrix, the accessibility checklist — is a strategy for one product. Rung 10 is about scaling this across an organization: making these artifacts the default rather than the exception, writing the guardrails that mean every new product starts with a critical core already defined, every new feature is accessibility-reviewed before it ships, and the support matrix is updated automatically when analytics shift. The move from expert to master is from "I know how to do this well for my product" to "I've made it the default for how our organization builds."
