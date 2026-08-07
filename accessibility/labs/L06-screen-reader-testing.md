# Screen-reader testing

> Screen readers, color contrast, and OS media preferences — the three verification layers that separate a component that *looks* accessible from one that *is* accessible.

## Intuition

A screen reader is a navigator reading a city map to a passenger who can't see the road. The map is the **accessibility tree** — a stripped, role-labeled version of your DOM that the browser builds and hands to the OS. Your HTML and ARIA are the cartography: correct semantics produce a useful map; missing labels, wrong roles, or muted live regions leave the navigator guessing at unlabeled streets.

Color contrast is simpler: it's the difference in brightness between ink and paper. WCAG defines the minimum gap, because even fully-sighted users read in glare, age, or fatigue — a ratio that only barely passes is a design that fails real people.

OS preferences (`prefers-reduced-motion`, `prefers-color-scheme`) are the user's own settings, respected system-wide. Ignoring them in your CSS is overriding a deliberate accommodation.

## What's actually happening

**The accessibility tree.** The browser parses your DOM and constructs a parallel, pruned tree with standardized roles (`button`, `dialog`, `listbox` …), states (`expanded`, `checked`, `invalid` …), and properties (`label`, `description`, `live` …). This tree is exposed via platform APIs — AXObserver on macOS, IAccessible2/UI Automation on Windows — and screen readers subscribe to it. Your ARIA attributes *augment or override* the inferred roles; they never touch the visual DOM.

**Live regions.** `aria-live="polite"` instructs the AT to queue and speak the element's content the next time the user is idle. `aria-live="assertive"` interrupts immediately — reserved for errors and urgent alerts. The announcement fires on DOM mutation, not on initial render. `aria-atomic="true"` makes the reader announce the full region rather than just the changed node.

**Color contrast (WCAG 2.1 §1.4.3 / 1.4.6).** The formula converts RGB to *relative luminance* (a perceptual brightness, gamma-expanded), then computes the ratio `(L_lighter + 0.05) / (L_darker + 0.05)`. Normal text needs **4.5:1** for AA, **7:1** for AAA. Large text (18pt / 14pt bold) needs **3:1** for AA, **4.5:1** for AAA. Non-text UI elements (icons, borders, input outlines) need 3:1 for AA.

**`prefers-reduced-motion`.** Set by the OS "reduce motion" accessibility setting. Respect it with `@media (prefers-reduced-motion: reduce) { … }` in CSS or `window.matchMedia('(prefers-reduced-motion: reduce)').matches` in JS. The right response is usually to eliminate or shorten transitions, not remove them entirely.

**`prefers-color-scheme`.** Read from the OS appearance setting. Use CSS custom properties + a `@media (prefers-color-scheme: dark)` block or a data-attribute toggle so both themes are shipped from the same stylesheet.

## Walkthrough

The demo has four tabs, each targeting one verification dimension.

**Contrast tab.** A live WCAG contrast checker. Pick a foreground and background with the color pickers or type hex values. The `contrastRatio()` function implements the full WCAG formula: hex → linear RGB → relative luminance → ratio. Four conformance badges update in real time — AA Normal (4.5:1), AA Large (3:1), AAA Normal (7:1), AAA Large (4.5:1). The preview renders your exact color pair so you can see the text as a user would.

**SR Test Script tab.** A runnable manual test checklist mapping common screen-reader commands to their VoiceOver (macOS) and NVDA (Windows) equivalents. Each row can be marked Pass / Fail / Skip — results tally at the top. The "Trigger announcement" button mutates an `aria-live="polite"` region so you can actually run step 3 ("trigger a status update") with a real screen reader active. Expand any row to see the exact key sequence and expected announcement — this is the script you'd hand to a QA engineer.

**Patterns tab.** Two pattern explorations:

- *Disclosure button* — a show/hide component with `aria-expanded` wired to the button and `aria-controls` pointing to the panel. When closed, the panel is `hidden` (removed from the accessibility tree), not just visually hidden. The animation respects the content lifecycle: framer-motion expands to height `auto` without fighting `hidden`.
- *Image alt text examples* — three images side-by-side: an informative image with a descriptive alt, a decorative image with `alt=""` (which tells the screen reader to skip it), and a missing-alt image flagged as inaccessible. The contrast with an empty vs missing `alt` is the most common a11y mistake in production codebases.

**Preferences tab.** Reads `window.matchMedia` for both `prefers-reduced-motion` and `prefers-color-scheme` on mount and subscribes to changes. The values reflect your real OS settings — toggle "Reduce Motion" in System Preferences / Windows Settings and watch the badge flip live. This is exactly the pattern your production code should use: subscribe to the `change` event rather than reading once.

## Tools

- **VoiceOver (macOS / iOS)** — `Cmd + F5` to toggle; `VO` = `Ctrl + Option`. Use the VoiceOver Rotor (`VO + U`) to browse headings, links, and form controls as a power user would. Test here first when on a Mac.
- **NVDA (Windows, free)** — the most-used screen reader globally. `Insert` is the NVDA modifier. Use NVDA + Space to toggle Browse vs Focus mode; many widget patterns only work correctly in Focus mode. Essential for cross-platform testing.
- **JAWS (Windows, commercial)** — dominant in enterprise/government. Behavior differs from NVDA on complex widgets; test both when targeting regulated industries.
- **axe DevTools (browser extension)** — automated rule checker; catches ~30–40% of WCAG issues in one click. Run it before any manual SR test. Available free in Chrome and Firefox.
- **Chrome DevTools → Accessibility panel** — shows the accessibility tree for any selected element, its computed role, name, and state. Use it to debug why a screen reader says the wrong thing.
- **Chrome DevTools → Rendering panel → "Emulate CSS media feature prefers-reduced-motion"** — force the reduced-motion state without changing your OS setting; same for `prefers-color-scheme`. Use during development to verify both code paths.
- **`color-contrast` DevTools picker** — in Chrome DevTools Elements panel, clicking a color swatch shows the live contrast ratio against the background and flags WCAG pass/fail. The fastest way to audit contrast in the inspector.
- **Lighthouse → Accessibility audit** — automated accessibility score in Chrome DevTools (Lighthouse tab); runs axe-core under the hood. Good for CI baselines but not a substitute for manual testing.
- **`window.matchMedia`** — JS API to read and subscribe to any CSS media feature. The pattern: call `.matches` for current state, add a `'change'` listener for live updates, and clean up the listener on unmount.
