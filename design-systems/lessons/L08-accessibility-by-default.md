# Accessibility Baked In by Default

> **The leverage point**: an accessibility bug in a system component is replicated across every product that uses it — and so is the fix.

**Tier:** Advanced  ·  **Lesson handle:** An accessibility audit of one component against a real checklist (semantics, keyboard, focus, contrast, reduced-motion), the fixes applied, and an automated a11y check wired into the component's test/review gate.

---

## Intuition

Picture a large apartment building constructed in the 1970s. Each unit has a tiny electric space heater bolted to the wall — not because the architect made a heating decision, but because nobody built central heat into the structure, so every tenant bought their own solution. The heaters are different brands, different capacities, some broken. Some apartments are always cold. The tenants who couldn't lift or install a heater just go cold.

Now picture the same building constructed with a central heating system. Every unit is warm by default. The tenant who uses a wheelchair, the tenant with arthritis, the tenant who moved in on a Tuesday with zero time to shop — all of them are warm. The warmth is a property of the building, not a property of each tenant's initiative.

Accessibility in a design system works exactly this way. When you put the a11y work inside the system's components — correct HTML semantics, keyboard interaction, focus management, ARIA where native falls short, contrast-safe color pairings, reduced-motion-aware animation tokens — every product that consumes the system gets those properties for free. The product team doesn't have to make a conscious choice, hire a specialist, or even know that `role="dialog"` needs `aria-modal`. They use `<Modal>`, and `<Modal>` already got that right.

The alternative is space heaters. Every product team litigates accessibility on their own. Some do it well. Many do not. Some don't do it at all. And because they're all building on the same underlying components — perhaps a component that has a broken focus trap or a color pairing that fails contrast — they're all building on the same flaw. The system amplifies both the problem and the fix.

This lesson is about building the plumbing.

---

## What's actually happening

### The amplification effect, in both directions

A design system is a multiplier. When a system component is used across fifteen product surfaces, any property of that component — good or bad — appears fifteen times. If your `<Button>` component doesn't expose a `type` attribute and defaults to `type="submit"` in an implicit form context, that bug is in fifteen places simultaneously. If your modal component doesn't trap focus, every modal in your product suite leaks focus into background content when opened.

The fix has the same leverage. You patch the focus trap in one place. Every modal, everywhere, is fixed on the next release. This is not an incremental improvement — it's the force multiplier that makes a11y tractable at scale.

The consequence is equally important: if your system has no a11y guarantees, the product teams are not starting from a neutral baseline. They are starting from whatever the system did, which is often actively incorrect — using `<div>` where `<button>` was needed, or relying on `onClick` for keyboard interaction while forgetting `onKeyDown`. Teams inherit incorrect semantics and have to unpick them, which is harder than building right the first time.

### Native semantics first — always

The most foundational concept in system-level a11y is that native HTML semantics must come first, before any ARIA consideration. Native HTML elements carry built-in behavior that ARIA cannot fully replicate: a `<button>` is keyboard-focusable by default, fires on both Enter and Space, announces its role to assistive technology, and participates correctly in form submission. A `<div>` with `role="button"` requires you to manually add tabindex, handle both keydown events, wire the ARIA, and verify that every browser/screen reader combination handles it. You've done more work to get a worse result.

The principle is sometimes stated as "no ARIA is better than bad ARIA." Incorrect ARIA is actively harmful — it overrides correct native semantics with wrong ones, creating an experience that is worse for screen reader users than if you had written nothing at all. The right hierarchy is: use the correct native element, then enhance with ARIA only where native falls short, never as a substitute for correct markup.

In a system context, this means your component implementation choices determine the semantic quality of every surface built on top. If your `<Tabs>` component renders its tab triggers as `<div>` elements, every product team using your tabs is shipping a keyboard and screen reader failure. If it renders them as `<button>` elements inside the correct ARIA tab pattern, every product team inherits the correct experience.

The auditable question for every system component is: what does the generated DOM look like, and does it use the correct semantic elements?

### Keyboard interaction

Keyboard access is the bedrock of accessibility — it serves users who cannot use a pointer device, screen reader users who navigate by keyboard, power users, and anyone using a device without a mouse. WCAG's focus on keyboard operability is extensive and specific for good reason.

For system components, keyboard interaction has two layers.

The first is basic operability: every interactive element must be reachable by Tab, and its action must be triggerable. For buttons, that means Enter and Space. For links, Enter. For form controls, the appropriate key. This is mostly handled correctly if you use native elements — native `<button>` and `<a>` handle this without any JavaScript.

The second is interaction patterns: composite widgets like menus, tabs, comboboxes, trees, and date pickers have defined arrow-key navigation patterns. These patterns are not guesswork — the ARIA Authoring Practices Guide (APG) is a reference that specifies, for each widget type, which keys do what. A menu opened with Enter should navigate its items with the up and down arrows, should close on Escape, and should return focus to the trigger on close. A tab list should move between tabs with left and right arrows, not Tab. Getting these patterns right is genuinely complex work.

This complexity is exactly why the system is the right place to solve it. The keyboard interaction for a disclosure widget, a combobox, or a date picker needs to be implemented correctly once. Every product team should not be independently re-implementing arrow key navigation for a menu — that's how you get ten different menu keyboard behaviors across your product suite, nine of which are wrong.

### Focus management in overlays, menus, and dialogs

Focus management is where teams most commonly fail in practice, and it is one of the highest-impact a11y properties a system can own.

When a user opens a modal dialog, three things must happen:

1. Focus must move into the dialog, to a logical starting point (usually the first focusable element, or the dialog's heading).
2. Focus must be trapped inside the dialog — Tab and Shift+Tab must cycle only through focusable elements within the dialog, not escape to background content.
3. When the dialog closes, focus must return to the element that triggered it.

None of this happens automatically. All of it requires explicit implementation. If focus is not trapped, a keyboard user pressing Tab will navigate through background content while the dialog is open — visually the dialog is there, but their focus cursor has left it. Screen readers may announce background content as if the dialog isn't present. This is a severe usability failure for keyboard and screen reader users.

The same patterns apply, with variations, to dropdown menus, popovers, drawers, and tooltips. Each has defined behavior for where focus goes when opened, how it is constrained, and where it returns on close.

A system component that handles focus management correctly does something profound: product teams cannot accidentally break it. The `<Modal>` component opens, traps focus, and returns focus on close. The product team doesn't write that code. They don't forget to write it. They don't get it half-right. They just use the component.

### ARIA — the finishing layer, not the foundation

ARIA (Accessible Rich Internet Applications) is a set of HTML attributes that provide semantic information to assistive technology. The important word is "additional" — ARIA can only add or override semantic meaning; it cannot change how an element behaves or make an element keyboard operable.

For a system component author, ARIA has specific legitimate uses:

**Labeling**: `aria-label` and `aria-labelledby` connect an element to its label when the visual relationship is not expressed in the DOM structure. An icon button with no visible text needs an `aria-label`. A form field whose label is a floating label might need `aria-labelledby` pointing at the label element.

**Live regions**: `aria-live` announces dynamic content changes to screen readers without a focus move — status messages, toast notifications, loading states, error messages that appear without a page navigation.

**Expanded/collapsed state**: `aria-expanded` communicates whether a disclosure or accordion section is open or closed.

**Relationships**: `aria-controls`, `aria-owns`, and `aria-describedby` express relationships between elements that are structurally separate in the DOM.

**Composite widget roles**: for elements that do not have a native HTML equivalent — tab lists, trees, grids — ARIA provides role, state, and property attributes that define the widget semantics when combined with correct keyboard handling.

The system author's job is to know which of these each component needs and to apply them correctly and consistently. The product team's job is to provide the content — the label text, the live region message — not to know which ARIA attributes make it work.

One specific trap for system authors: never add ARIA to paper over a broken semantic. A `<div>` with `role="button"` that has no keyboard handler is more broken with the ARIA than without it, because now assistive technology announces it as a button but it still doesn't work with a keyboard. Fix the element first.

### Token-level guarantees

Accessibility lives not only in component behavior but in the visual properties encoded in tokens. Three areas matter most.

**Contrast**: color combinations where text appears over a background must meet contrast ratio thresholds defined by WCAG. The specific thresholds differ by text size and weight — larger, heavier text can meet accessibility at a lower ratio than small body text. The token system is the right enforcement layer here. If your semantic tokens define color pairings — `color-text-primary` used over `color-background-surface` — then the system can pre-validate those pairings at design time and at build time. The component consuming `color-text-primary` inherits a contrast-safe pairing without knowing what the raw hex values are.

This means a11y contrast analysis is most efficiently done at the token level, not the component level. Validate that every defined semantic foreground/background pairing meets the appropriate threshold. Components using those pairings are then compliant automatically. Checking contrast component-by-component after the fact is inefficient and misses the system-level leverage.

**Reduced motion**: some users configure their OS to prefer reduced motion, either because vestibular disorders make animation physically uncomfortable or nauseating, or simply by preference. CSS and JavaScript both provide ways to detect this preference. The right place to honor it is in your motion tokens. If your system defines transition duration and easing as tokens, you can define a reduced-motion variant of those tokens that collapses durations to near-zero or uses a simple opacity fade instead of translate/scale animations. Any component consuming motion tokens correctly gets this behavior for free. Product teams do not have to write `@media (prefers-reduced-motion)` queries for every animation they use.

**Target size**: interactive controls need to be large enough to activate reliably, especially on touch surfaces. WCAG defines minimum target size criteria. The right way to enforce this in a system is through your spacing and sizing tokens: define minimum heights and widths for interactive components at the token level, use those tokens in component styles, and document the expectation. A button component that uses `size-control-min-height` inherits compliant touch targets in every product without the product team making a size decision.

### Build vs. hand-roll: the case for headless primitives

The keyboard interaction patterns for composite widgets are genuinely hard to get right. Menus, comboboxes, date pickers, tree views, multi-select listboxes — each has specific, nuanced keyboard requirements that vary by operating system, browser, and screen reader combination. Getting them fully correct requires extensive testing across a matrix of combinations.

Several open-source libraries exist specifically to solve this problem: they supply the behavioral and accessibility layer for common widgets — keyboard handling, focus management, ARIA attributes — with no styling opinions. Your system's styled components wrap the headless primitive and provide the visual layer. This is the headless (unstyled) primitive pattern.

The argument for building on a headless primitive library rather than hand-rolling these behaviors is straightforward: the maintainers of those libraries have tested across the combinations, fixed the edge cases, and track changes in browser and assistive technology behavior over time. Hand-rolling a combobox keyboard handler is a substantial investment; maintaining it as browser implementations change is an ongoing one.

The argument for hand-rolling is control — a headless library brings its own API shape, its own opinions about state management, and its own bundle cost. Some design systems prefer to own the full implementation.

For most teams, building on a well-maintained headless library for complex interactive widgets is the responsible choice. The accessibility quality that library provides would cost significant investment to match from scratch, and the ongoing maintenance burden is real. For simpler interactive elements — buttons, checkboxes, basic form controls — native HTML handles the accessibility and there's nothing to hand-roll.

The system author's decision is: for each component type, what is the right foundation? Native HTML (always the first preference), headless primitive (for complex interactive patterns), or custom implementation (for patterns not covered by available libraries)?

### Automation versus manual testing

Automated a11y tools — axe-core and similar libraries — can detect a specific, well-defined set of accessibility violations: missing image alt text, insufficient contrast ratios (when checking static color values), missing form labels, duplicate IDs, invalid ARIA roles or attribute combinations, elements that aren't keyboard focusable but have interactive roles. These are real bugs, and catching them automatically is valuable.

But automated tools are famously limited in coverage. Focus order, whether focus is trapped correctly in a modal, whether an ARIA live region is actually announcing at the right time, whether a keyboard pattern matches user expectations — these require human testing, ideally with actual assistive technology.

For a design system, the right testing regime has both layers. Automated axe-style checks run in the component test suite and in CI, catching violations on every PR. Manual testing — with keyboard only, with a screen reader, against the component's specific interaction checklist — happens before a component ships and before any significant change to its behavior.

The automated check is the gate that prevents regressions. The manual check is how you verify the component was correct in the first place.

The critical organizational point is that these checks must be gates, not suggestions. An a11y failure in the automated check should block the PR. Not generate a warning. Not appear in a report someone reviews quarterly. Block the PR. A system that allows a11y regressions to ship has no systemic guarantee — it just has good intentions.

### The spectrum

It helps to see a11y practice as a spectrum rather than a binary:

**Afterthought**: a11y is fixed reactively, if at all. No checklist, no automation. The system has no a11y guarantees. Product teams are on their own.

**Per-component manual checks**: each component is audited against a checklist before shipping. Keyboard tested. Screen reader tested. But no automation, so regressions silently accumulate between audits.

**Systematic gates plus token guarantees**: automated checks run on every PR and block on violations. Components are built on correct semantics and headless primitives. Token pairings are pre-validated for contrast. Motion tokens encode reduced-motion. Target sizes are enforced. The system provides a documented a11y guarantee.

The goal of this lesson is to help you operate at the third level, where a11y is structural rather than procedural.

---

## The workflow (copy this)

This workflow takes one component from zero through a full a11y hardening. It is repeatable for every component in your system.

**Step 1 — Define the component's a11y contract**

Before writing or auditing any code, write down what the component must do. Use the five checklist categories: semantics, keyboard interaction, focus management, contrast, and reduced-motion. For a modal dialog, for example: correct role and aria-modal, triggers must be native buttons, focus moves in on open and returns on close, Tab cycles only within, Escape closes and returns focus, all text meets contrast thresholds, enter/exit animation respects prefers-reduced-motion.

This contract becomes the manual audit checklist and informs what the automated check will catch.

**Step 2 — Audit the current implementation against each category**

Inspect the generated DOM. Does the component use correct HTML elements, or is it div soup? Assign roles manually if needed — do they match what ARIA requires for this widget type?

Keyboard test in a real browser with mouse disconnected. Tab to the component. Trigger it. Navigate within it. Close it. Check: can you reach it? Can you operate it? Does focus go where expected? Does it come back?

Open a screen reader and test. Navigate to the component. Does it announce correctly? Are labels present? Are state changes announced?

Check contrast. Take the foreground and background token values this component uses and compute the ratio, or use a tool to check the rendered output.

Check animation. Set your OS to prefer reduced motion. Does the component still animate?

For each finding, note: what is broken, which category it falls in, severity.

**Step 3 — Fix in priority order: semantics, keyboard, focus, ARIA, tokens**

Fix native semantics first. Swap `<div role="button">` for `<button>`. Swap `<div role="heading" aria-level="2">` for `<h2>`. Any other repair depends on this foundation being correct.

Fix keyboard interaction next. For simple components, using native elements usually solves this. For composite widgets, implement the correct keyboard pattern per the APG or integrate a headless primitive.

Fix focus management. Implement the open/close focus choreography for overlays. Verify it with keyboard-only testing.

Add or correct ARIA last. With correct semantics and keyboard behavior in place, ARIA fills the gaps: labels, live regions, state attributes.

Fix token-level issues: update contrast-failing color pairings in tokens (not in the component — fix it at the token source). Add reduced-motion handling to motion tokens and verify components consume them.

**Step 4 — Write the automated check**

Add an axe-core based test (or your toolchain's equivalent) to the component's test file. At minimum: render the component in each major state (default, open, disabled, error, loading) and assert no violations. If your test runner supports it, run the check against the component's interactive states.

Wire this check into CI so it runs on every PR to this component.

**Step 5 — Document the a11y contract**

Add an a11y section to the component's documentation. List: the keyboard interactions, the ARIA attributes the component sets, what the consumer is responsible for providing (labels, descriptions), and known limitations. This documentation is part of the component's public API.

**Step 6 — Establish the gate**

Confirm that the automated check is configured as a required CI check — not advisory. Update the PR template or component contribution checklist to include manual a11y verification. Define what "done" means for a11y before a component is considered shippable.

---

## Produce the artifact

```markdown
# A11y Audit: [Component Name]
Auditor: [name]  Date: [date]  WCAG target level: AA

---

## 1. Semantics

- [ ] Correct HTML element used (no div/span where button/a/input applies)
- [ ] Element type matches announced role in screen reader
- [ ] Headings in logical hierarchy if any heading is present
- [ ] Form inputs associated with visible labels (via for/id or aria-labelledby)
- [ ] Images have alt text (decorative images have alt="")

Findings:
- [ ] PASS / [ ] FAIL: [describe issue and fix applied]

---

## 2. Keyboard interaction

- [ ] Component reachable via Tab (or Shift+Tab)
- [ ] All actions triggerable without a mouse
- [ ] Standard key: Enter/Space for buttons, Enter for links
- [ ] Composite widget arrow-key navigation correct per ARIA APG pattern
- [ ] Escape closes overlays and menus
- [ ] No keyboard trap (unless intentional modal trap — see focus management)

Findings:
- [ ] PASS / [ ] FAIL: [describe issue and fix applied]

---

## 3. Focus management

- [ ] On overlay/dialog open: focus moves to logical first element
- [ ] Focus is trapped inside open dialogs (Tab/Shift+Tab cycle within)
- [ ] On overlay/dialog close: focus returns to triggering element
- [ ] Menus: focus moves to first item on open, returns to trigger on close
- [ ] No focus loss (focus ends on body after interaction)
- [ ] Focus visible in all states (not suppressed globally)

Findings:
- [ ] PASS / [ ] FAIL: [describe issue and fix applied]

---

## 4. ARIA

- [ ] No ARIA used where a native element would suffice
- [ ] No invalid ARIA role/attribute combinations
- [ ] aria-label or aria-labelledby present for unlabeled interactive elements
- [ ] aria-expanded used for disclosure patterns
- [ ] aria-live used for dynamic content announcements
- [ ] aria-disabled used (not just disabled attribute) where appropriate
- [ ] Required ARIA widget roles, states, properties present for composite widgets

Findings:
- [ ] PASS / [ ] FAIL: [describe issue and fix applied]

---

## 5. Contrast

- [ ] Default text over background: meets AA threshold for text size
- [ ] Placeholder text: meets threshold
- [ ] Disabled state: meets minimum or is explicitly documented as decorative
- [ ] Focus indicator: clearly visible against surrounding surfaces
- [ ] Non-text interactive elements (icons, borders): meets non-text contrast threshold
- [ ] All color pairings use semantic token pairs (not hardcoded hex)

Token pairings checked:
| Foreground token | Background token | Compliant? |
|---|---|---|
| [token name] | [token name] | [ ] PASS / [ ] FAIL |

Findings:
- [ ] PASS / [ ] FAIL: [describe issue and fix applied]

---

## 6. Reduced motion

- [ ] Component uses motion tokens (duration/easing) — no hardcoded transitions
- [ ] Motion tokens include reduced-motion variants (duration near-zero or cross-fade)
- [ ] Tested with OS reduced-motion preference enabled
- [ ] No animation that carries meaning (information conveyed without animation too)

Findings:
- [ ] PASS / [ ] FAIL: [describe issue and fix applied]

---

## 7. Target size

- [ ] All interactive controls meet minimum target size (height and width)
- [ ] Touch targets use system spacing/sizing tokens, not arbitrary values
- [ ] Adjacent targets have sufficient spacing to avoid mis-taps

Findings:
- [ ] PASS / [ ] FAIL: [describe issue and fix applied]

---

## Automated check wired

```js
// Example using @axe-core/react or vitest-axe equivalent
import { render } from '@testing-library/react';
import { axe, toHaveNoViolations } from 'jest-axe';
// or your framework's equivalent

expect.extend(toHaveNoViolations);

describe('[ComponentName] accessibility', () => {
  it('has no axe violations in default state', async () => {
    const { container } = render(<ComponentName />);
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });

  it('has no axe violations in open/active state', async () => {
    const { container } = render(<ComponentName isOpen />);
    const results = await axe(container);
    expect(results).toHaveNoViolations();
  });

  // Add one test per major state: disabled, error, loading, etc.
});
```

CI gate configured: [ ] Yes — this check is required, not advisory
PR template updated: [ ] Yes — manual a11y checklist included

---

## Overall verdict

[ ] PASS — all categories pass, automated check wired, gate active
[ ] CONDITIONAL — specific items deferred with documented justification and ticket
[ ] FAIL — blocking issues present, component not ready to ship
```

---

## Pitfalls

**Pitfall 1: ARIA bolted over broken semantics**

The tell: a component uses a structural element like `<div>` or `<span>` for interactive content, then wraps it in ARIA roles and attributes to "fix" it. The implementation looks like it's trying — there's a `role="button"`, maybe even an `aria-label` — but the underlying element has no keyboard behavior, no native action semantics, and the ARIA is fighting against rather than enhancing the structure.

Fix: audit the component's generated DOM before touching ARIA. Identify every interactive element and verify it uses a native HTML element with the correct built-in behavior. Swap `<div role="button">` for `<button>`. Only after semantics are native and correct should you add ARIA for the gaps native HTML genuinely cannot fill.

**Pitfall 2: Focus not managed in overlays**

The tell: opening a modal or dropdown doesn't move focus into it. Tab key navigates through background content while the overlay is visually present. Closing the overlay leaves focus on `document.body` or on an element unrelated to the one that triggered opening. Keyboard and screen reader users experience the overlay as either invisible or inescapable depending on what was broken.

Fix: implement explicit focus management for every overlay-type component — dialogs, drawers, menus, popovers. Define the open and close choreography in the component: focus moves in on open, is constrained during open, returns to trigger on close. Test with keyboard only before shipping. Consider using a headless primitive library whose focus trap is already tested across browsers and screen readers.

**Pitfall 3: Contrast checked by eye**

The tell: a designer or developer looks at a color combination and judges it "readable enough." No ratio is computed. The combination looks fine on a calibrated monitor in a bright office but fails at the contrast thresholds WCAG defines. The pairing ships, and large numbers of users with low-vision conditions, or anyone using the product in suboptimal conditions, experience degraded legibility.

Fix: validate contrast ratios computationally. Do this at the token level — enumerate every semantic foreground/background pairing and run a contrast calculation against the threshold appropriate for the text size and weight. Make this part of your design token build process, not a post-hoc check. Color pairings that fail are corrected in the token source, which propagates the fix everywhere those tokens are used.

**Pitfall 4: Reduced motion ignored**

The tell: the product has rich animations — transitions, micro-interactions, entrance effects. When a user with a vestibular disorder enables their OS's reduced-motion preference, nothing changes. The animations continue. The user experiences discomfort, motion sickness, or worse. This is not a hypothetical — it is a real medical consideration for a real portion of your user base.

Fix: ensure your motion tokens include a reduced-motion variant. Define durations at near-zero (not exactly zero — a tiny duration prevents jarring snaps) and replace translate/scale animations with simple opacity transitions for the reduced-motion case. Every component that uses motion tokens inherits this automatically. Add it to the a11y checklist and test it with OS reduced-motion enabled before shipping any animated component.

**Pitfall 5: Tiny targets with no enforcement**

The tell: icon buttons, toggle controls, or compact UI elements are sized to their content with no minimum touch target applied. On mobile, users mis-tap frequently. Users with motor control differences miss the target almost every time. The design looks clean but is functionally inaccessible on touch.

Fix: define minimum target size values in your spacing and sizing token system. Apply those tokens as minimum height and minimum width to all interactive controls in the component layer. Document the requirement. Include target size in the component audit checklist. This is one of the lower-effort a11y wins available — a few token definitions and consistent application in component styles prevent the entire class of problem.

**Pitfall 6: No automated gate, so regressions silently ship**

The tell: the system had its components audited at some point in the past. The audit was thorough. But since then, a dozen PRs have modified component internals — a refactor changed how a button's inner element is structured, a new state was added without updating ARIA, a variant was added with a color pairing that no one checked. There is no automated check, so no one noticed. The a11y that existed when the audit ran may no longer exist today.

Fix: an audit without an ongoing gate is a snapshot, not a guarantee. Wire automated axe-style checks into the component test suite for every component in the system, and make those checks required CI gates. The purpose is not to catch everything — automated tools have limited coverage — but to catch regressions in the things they can catch, automatically, on every change. The manual audit is how you verify initial correctness. The automated gate is how you preserve it.

---

## Terms used

- **Accessibility (a11y)**: the property of being usable by people with disabilities; baked into system components so every consumer inherits it.

- **WCAG**: the Web Content Accessibility Guidelines whose success criteria (contrast, focus visibility, target size) components are held accountable to. AA is the standard practical target; specific numerical thresholds vary by criterion.

- **Semantics (native)**: using correct HTML elements so assistive technology understands a component before any ARIA is added. A `<button>` communicates role, supports keyboard activation, and participates in forms; a `<div>` does none of these without manual instrumentation.

- **ARIA**: accessibility attributes used only where native HTML semantics genuinely fall short — for labeling, state, live regions, and complex widget roles. Incorrect ARIA is actively harmful; it should never substitute for correct markup.

- **Focus management**: controlling keyboard focus correctly, especially for overlays, menus, and dialogs — moving focus in on open, trapping it during open, and returning it on close.

- **Contrast ratio**: the measured luminance difference between foreground and background, governed by token pairings to meet accessibility thresholds. Validated computationally, not by eye.

- **Reduced motion**: the user OS preference to minimize animation, honored through motion tokens that collapse durations and substitute less-disorienting animation styles.

- **Target size**: the minimum interactive area for a control, enforced via spacing and sizing tokens to ensure reliable activation on touch and for users with motor control differences.

- **Accessibility gate**: an automated or manual a11y check in the test/review pipeline that blocks releases with regressions. The gate turns a one-time audit into an ongoing guarantee.

- **Headless (unstyled) primitive**: a component that supplies correct behavior and accessibility with no styling — keyboard handling, focus management, ARIA — wrapped by a thin styled layer. Used for complex interactive widgets where getting these behaviors right from scratch is high-cost and high-risk.

- **Motion tokens**: duration and easing values that standardize animation across the system and encode reduced-motion behavior so components inherit the preference automatically.

- **Interaction state**: a visual state a component must handle: hover, focus, focus-visible, active, disabled, loading. Each state must be keyboard and screen reader accessible, not just pointer-driven.

- **Design system**: the contract binding tokens, components, documentation, and governance into one coherent source of truth for UI — and in the context of this lesson, the amplifier that propagates both a11y bugs and a11y fixes across every consuming product.

- **Semantic token (alias token)**: a token named for its role (color-text-primary) that points at a primitive — the layer at which contrast guarantees are enforced by pre-validating every foreground/background pairing.

---

## Going deeper

**Read:**
- The ARIA Authoring Practices Guide (APG) at the W3C — it contains the authoritative keyboard interaction patterns for every composite widget type. Bookmark it. Every tab list, menu, combobox, and tree you build should trace back to it.
- axe-core documentation — understand what the tool can and cannot detect. The list of rules it checks is extensive and the documentation of each rule explains the underlying WCAG criterion.

**Practice:**
- Take one system component with non-trivial interaction — a dropdown menu, a modal, a combobox — and run through the full audit checklist in this lesson by hand. Then wire the automated check. The muscle memory of keyboard-testing a real component is worth more than any amount of conceptual reading.
- Disable all pointer devices and use your product for ten minutes. Notice every place you get stuck. Those are the highest-priority keyboard gaps.
- Enable a screen reader on your development machine (VoiceOver on macOS, NVDA on Windows) and navigate through one component. Hear how it announces. Compare what you hear to what a sighted user sees.

**Bridge to Rung 9 — Governance, Contribution, and Versioning:**

The a11y work in this lesson creates a new question: who is responsible for maintaining it? When a contributor proposes a new component, who verifies it meets the a11y bar before it enters the system? When a product team wants an exception — a component that doesn't meet the standard contrast threshold because a brand color can't move — who decides? When a breaking change to a component's ARIA structure is necessary, how is it communicated and how are consumers migrated?

These are governance questions, and they are the subject of Rung 9. The a11y guarantee the system makes is only as strong as the governance model that enforces it. An accessibility gate with no one responsible for keeping it active is a gate that will be bypassed when it's inconvenient. The next rung builds the operating model — contribution standards, review roles, release process, and versioning — that keeps every guarantee the system makes, including its a11y guarantees, alive over time.
