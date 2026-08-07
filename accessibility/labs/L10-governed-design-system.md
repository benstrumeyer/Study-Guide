# Governed a11y design system

> A design system becomes an accessibility lever only when every primitive ships with a conformance contract, a CI gate blocks regressions, and AT-test results are tracked per component — so "accessible" is a measurable property, not a goal.

## Intuition

Think of a design system as a **foundry**. Instead of each product team casting their own buttons and dialogs by hand, the foundry produces certified parts. Certification means: color contrast checked, keyboard patterns verified against the WAI-ARIA Authoring Practices Guide, screen-reader behavior tested on VoiceOver and NVDA, and the results stamped on the part.

A product team that reaches into the foundry's catalog gets accessibility for free — not because they did the work, but because the foundry did it once, correctly, and the CI gate prevents anyone shipping a part that lost its certification. That's governed accessibility at scale: the burden shifts from every product team doing a11y audits to one platform team maintaining a conformance pipeline.

## What's actually happening

**Governed primitives** are UI components built with a11y as a hard constraint, not an afterthought. Each one encodes:

- **ARIA semantics** — `role`, `aria-label`, `aria-labelledby`, `aria-expanded`, `aria-controls` — so assistive technology understands what the widget is and what state it is in.
- **Keyboard contract** — which keys work, in what order, following the APG patterns (e.g., a dialog traps focus and closes on Escape; a tab list uses arrow keys).
- **Focus management** — focus moves to the right place when UI state changes (dialog open → first focusable element; dialog close → trigger that opened it).
- **Token-driven contrast** — color choices come from design tokens that are tested to meet WCAG 1.4.3 (4.5:1 for normal text, 3:1 for large text and UI components).

**Conformance reporting** means every primitive has a machine-readable record of which WCAG success criteria it satisfies, at what severity if it fails, and whether it has been manually verified under AT (VoiceOver, NVDA, iOS VoiceOver, TalkBack, Dragon, Switch Control). This record travels with the component through every release.

**The CI gate** runs axe-core (or a similar engine) against a component fixture, checks the report for critical/serious violations, and fails the build if any are found. This makes regressions visible immediately — a developer refactoring a button's markup cannot accidentally break contrast or remove a role and land the change without notice.

WCAG 2.1 AA is the baseline. It is also the legal floor in most jurisdictions (ADA in the US, EAA in the EU, AODA in Ontario). Conformance reporting gives legal/compliance teams a paper trail.

## Walkthrough

The PoC shows two halves side by side.

**Left — component playground.** Three primitives render live: a primary Button, a ghost Button, and a Dialog. Below them, two "inject violation" checkboxes let you deliberately break the governed contracts:

- **"Button: low-contrast text"** swaps the button's colors to a foreground/background pair with a 1.97:1 contrast ratio, well below the 4.5:1 WCAG 1.4.3 threshold. The button looks similar but fails the criterion.
- **"Dialog: missing role + aria-labelledby"** strips `role="dialog"` and `aria-labelledby` from the dialog container. A screen reader no longer knows it entered a dialog, cannot find the dialog's name, and does not constrain virtual cursor navigation.

Toggle either checkbox and the report on the right updates instantly — no page reload, no separate tool run.

**Right — conformance report.** Four components (Button, Dialog, TextInput, Tabs) each have an expandable row:

- A **status icon** (pass / fail / warn) summarizes the component.
- An **AT-unverified badge** flags Tabs, which passes automated checks but has not been manually verified against NVDA — a real distinction that governs which components are safe for product use today vs "use with care."
- Expanding a row shows each violation: WCAG criterion, severity label, and a description precise enough to file a ticket or fix the code. The Dialog with injected faults shows two critical/serious violations; fixing the toggle removes them both.

The **conformance summary bar** at the top aggregates pass/fail/warn counts into a percentage score and an AT-tested ratio. This is the dashboard a platform team watches across all components at every release.

**Key interactions to explore:**

1. Open the dialog (clean state) — notice it receives focus, announces the title in a screen reader, and pressing Escape closes it and returns focus to the trigger button.
2. Enable "Dialog: missing role," reopen — the same dialog now has zero ARIA semantics. Screen readers read it as a generic container.
3. Enable "Button: low-contrast text" — the button appearance barely changes visually, but the report immediately shows a "Serious" violation.
4. Expand any failing component row to see exactly what a governed audit surfaces to the team that must fix it.

## Tools

- **React (`useState`, `useId`, `useRef`)** — state drives which violation flags are active; `useId` generates stable IDs for `aria-labelledby`/`aria-controls` without collision; `useRef` targets the close button for programmatic focus.
- **`role="dialog"` / `aria-modal` / `aria-labelledby`** — the ARIA attributes that make a modal dialog understandable to screen readers; use them on every modal-like surface.
- **`focus-visible` (CSS)** — scopes focus rings to keyboard navigation only; use it via Tailwind's `focus-visible:` prefix so mouse users don't see rings while keyboard/AT users get prominent ones.
- **axe-core** — the open-source accessibility rules engine behind the Deque axe browser extension and most CI a11y tools; run it programmatically in Jest/Playwright tests to catch WCAG violations as part of your build.
- **Deque axe DevTools (browser extension)** — run a full axe scan on any page and see violations annotated directly in the DOM; use it when triaging a new component or auditing an existing one.
- **NVDA + Firefox / VoiceOver + Safari** — the AT combinations most widely used by screen-reader users; test modals, menus, and form fields manually because automated tools miss interaction-state bugs (e.g., focus not being restored on dialog close).
- **Chrome DevTools → Accessibility panel** — shows the computed accessibility tree for any element; use it to verify that `role`, `name`, and `state` are what AT will actually read.
- **Chrome DevTools → Rendering → "Emulate vision deficiencies"** — simulate color blindness and low vision; use it during design review to catch contrast failures before code is written.
- **`prefers-reduced-motion` media query** — gates animations for users who have vestibular disorders; the Dialog's scale animation should check this and skip or reduce motion.
- **WCAG 2.1 AA (W3C)** — the normative reference; criterion numbers (1.4.3, 4.1.2, 2.1.1, etc.) map directly to what axe reports, so reading the spec once makes every violation self-explanatory.
