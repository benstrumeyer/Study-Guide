# Accessibility (a11y) by Design — Building Interfaces Everyone Can Operate

Accessibility is the discipline of building interfaces that work for the full range of humans who might use them — screen-reader users, keyboard-only users, low-vision and color-blind users, people with vestibular disorders, people on old phones with cracked screens — *designed in from the start*, not retrofitted after a complaint. This is a 10-level climb from the raw mechanics of how browsers expose meaning to assistive technology, up to running accessibility as a governed organizational system. By the end you will be able to: read and audit the accessibility tree; build fully keyboard-operable interfaces; name every control correctly and never rely on color alone; use ARIA sparingly and correctly; build accessible forms with real error recovery; construct custom widgets (dialogs, menus, comboboxes) with correct focus management; test with real screen readers instead of just automated tools; design for motion sensitivity, zoom, and the messy cross-AT ecosystem; and finally, make accessibility the organizational default rather than a heroic individual act.

Each level builds on the ones below it — you cannot manage focus in a custom dialog (Level 7) until keyboard order (Level 3) and semantic HTML (Level 1) are reflexes. Tools (axe, Lighthouse) only ever catch a fraction of real problems; the thinking in this lesson finds the rest.

## How to use this lesson

Read it top to bottom once, then use it as a reference during voice Q&A — ask "explain the five rules of ARIA again" or "walk me through the modal focus lifecycle" and dig into any level. Every concept named in the level map below is explained in that level's Teaching section — nothing is dropped, just compressed for a single sitting.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Read the accessibility tree; use semantic HTML instead of div-soup |
| 2 | Beginner | Use POUR + WCAG as the concrete standard for "accessible" |
| 3 | Novice | Make every interface fully keyboard-operable with a visible focus indicator |
| 4 | Novice | Guarantee accessible names on every control; never use color alone |
| 5 | Intermediate | Use ARIA judiciously — the five rules, and completing the contract a role implies |
| 6 | Intermediate | Build accessible forms with real error identification and recovery |
| 7 | Advanced | Build custom composite widgets (dialogs, menus, tabs) with correct focus management |
| 8 | Advanced | Test with real screen readers and understand the automation ceiling |
| 9 | Expert | Design for motion sensitivity, zoom/reflow, and the cross-AT interoperability matrix |
| 10 | Master | Govern accessibility as a system: design system, CI gates, audits, VPAT |

---

## Level 1 — The Accessibility Tree and Semantic HTML

**Capability:** You reach for the right native element first and can read the accessibility tree in DevTools to verify what you actually produced.

**Cluster:** the accessibility tree (AX tree), DOM, role, accessible name, state/value, structure/position, semantic HTML, landmarks, heading hierarchy, generic role, alt text, decorative vs informative images, text alternative, assistive technology (AT), screen reader.

### Teaching

Every HTML document you write produces two trees. The **DOM** is the tree you already know — what JavaScript touches, what CSS styles, what DevTools' Elements panel shows. In parallel, the browser derives a second, filtered structure called the **accessibility tree (AX tree)**: a role-enriched, name-computed structure exposed to the OS's accessibility APIs (UI Automation on Windows, the Accessibility API on macOS/iOS). Screen readers and other **assistive technology (AT)** consume *only* the AX tree — never the pixels, never raw HTML. These two trees can diverge wildly: elaborate, beautifully styled DOM can produce an empty AX tree, and vice versa.

Every node in the AX tree carries four things: **role** (what kind of thing it is — button, link, heading, textbox, checkbox — or `generic` for a meaningless `<div>`/`<span>`); **accessible name** (what it's called — computed from text content, `<label>`, `aria-label`, etc.); **state/value** (checked, expanded, disabled, current slider value — live properties); and **structure/position** (heading level, list position, landmark membership).

Native HTML elements populate all four for free. `<button>` gets role `button`, a name from its text, keyboard activation on Enter *and* Space, and a spot in tab order — zero extra code. `<a href>` gets role `link` and Enter-activation. `<h1>`–`<h6>` produce a navigable **heading hierarchy** that screen reader users jump through like a table of contents. **Landmarks** (`<nav>`, `<main>`, `<header>`, `<footer>`, `<aside>`, a labelled `<section>`) let users jump between page regions the way a sighted user visually scans layout. `<label for>` programmatically names its input.

A `<div>` gives you the **generic role** — nothing. No name, no state, not in tab order, unannounced. Building a fake button from `<div onclick>` means manually re-adding: a role, `tabindex="0"` for focusability, keydown handlers for *both* Enter and Space, a name source, and a disabled state — five or six extra steps, each an opportunity for a bug, just to claw back to parity with what `<button>` gives away free. This is a concrete engineering-cost argument, not a style preference.

**alt text** is the one thing native `<img>` cannot infer on its own, because the browser can't know what a picture depicts. The rule: if removing the image would lose information, it's **informative** — write meaningful alt text describing purpose/content. If it's pure decoration, use `alt=""` (empty string, not a missing attribute) so the AX tree skips the node entirely — this is the **decorative vs informative image** distinction. `alt`, `aria-label`, and label-derived names are all forms of **text alternative** — any textual substitute for non-text content.

To verify any of this, open DevTools: Chrome/Edge's Elements panel has an Accessibility tab (enable "full-page accessibility tree" to see the whole structure); Firefox has a dedicated Accessibility panel with a picker. Check role, name, state, and structure for every interactive/informational element — this thirty-second habit is the whole skill of Level 1. "It looks like a button" is not accessible; "the AX tree says role=button, name=Save" is.

**Prove it:** Take a div-soup page (fake button, fake heading, unlabelled input, alt-less image). Open the AX tree inspector; for each element record its current role/name/state versus what it would be with the correct native element — then rebuild it correctly and re-verify.

---

## Level 2 — POUR and the Standard

**Capability:** You can name what "accessible" concretely means and read a WCAG success criterion for what it requires and who it protects.

**Cluster:** POUR (Perceivable, Operable, Understandable, Robust), WCAG, success criterion, conformance level (A/AA/AAA), programmatically determinable, captions/transcripts.

### Teaching

"Make it accessible" is useless without a taxonomy — like being told to "make it safe" with no building code. **POUR** is that taxonomy, and **WCAG** (Web Content Accessibility Guidelines, published by the W3C) is the building code: principles → guidelines → **success criteria** (testable pass/fail statements) → **conformance levels**.

**Perceivable** — users can receive the information through *some* available sense: text alternatives for images, captions/transcripts for audio-visual media, sufficient contrast, information not conveyed by color alone. Protects blind/low-vision users, Deaf/hard-of-hearing users, colorblind users, and situational cases (bright sunlight, noisy rooms).

**Operable** — users can drive the interface: full keyboard access, enough time to complete tasks, no seizure-triggering flashing, navigation aids (skip links, headings, landmarks). Protects motor-disability users, switch/voice-control users, and — since screen readers route through the keyboard — most AT users generally. This is the most commonly failed principle and the most directly testable.

**Understandable** — content and operation make sense: readable language, predictable behavior, and (critically, and commonly skipped) real **error recovery** — not just "the form rejected your input" but "here's what's wrong and how to fix it." Protects cognitive-disability users, non-fluent readers, and honestly everyone under stress.

**Robust** — the interface survives across the diversity of browsers and AT, now and as they evolve — primarily through valid HTML and correct ARIA. Something can be *visually* perceivable but not **programmatically determinable** — a div-built dropdown looks right on screen but is a wall of static text to a screen reader. Robust is what makes information actually reach AT, not just sighted eyes.

WCAG's hierarchy: **Principles** (POUR, four, too broad to test) → **Guidelines** (goals, still not directly testable) → **Success criteria** (the actual testable unit — "does this pass or fail?") → **Conformance level**: **A** is the minimum floor (failing it locks users out entirely); **AA** is the practical, legally-referenced target (includes all of A) — this is what "WCAG AA compliant" means; **AAA** is aspirational, sometimes literally impossible for whole page types, pursued selectively. WCAG 2.2 is the current normative version, adding focus-visibility, authentication, and target-size criteria on top of 2.0/2.1; WCAG 3.0 is in development with a different scoring model but isn't normative yet — treat any specific claim about it as provisional.

Read any success criterion in three passes: paraphrase it in plain English, name specifically who it protects, and decide how you'd test it (automatable? manual inspection? real AT?). Automated tools like axe/Lighthouse catch roughly a third to forty percent of issues by most estimates — a real but partial slice. WCAG conformance is a floor, not a ceiling — passing is the start of design work, not the end, especially for Understandable, which is about quality of experience more than binary checks.

**Prove it:** Pick one real screen. For each POUR principle, write one concrete observable requirement, name the specific user it protects, and look up the matching WCAG success criterion and its level.

---

## Level 3 — Keyboard Operability and Focus Order

**Capability:** You can operate any interface you build with keyboard alone, and fix one that you can't.

**Cluster:** tab order, focus indicator, focus-visible, tabindex (0 / -1 / positive), reading order, skip link, keyboard dead-end, keyboard operability, roving tabindex (preview).

### Teaching

For a huge population — screen-reader users, motor-disability users, power users, anyone with a dead trackpad — the **tab order** *is* the interface. Keyboard operability is three things that must all hold at once: **reachability** (Tab reaches every control in a sensible sequence), **operability** (the focused control responds to the expected key — Enter/Space for buttons, arrows for radio groups), and **visible focus** (you can always see where you are). WCAG covers this under Operable: SC 2.1.1 Keyboard (A), 2.1.2 No Keyboard Trap (A), 2.4.3 Focus Order (A), 2.4.7 Focus Visible (AA).

The browser builds tab order by walking the DOM in document order, collecting elements that are focusable by default — only `<a href>`, `<button>`, `<input>`, `<select>`, `<textarea>`, `<details>`. Everything else (`<div>`, `<span>`, `<p>`) is excluded unless you add it. **This means DOM order drives tab order, period** — CSS visual position is irrelevant to Tab.

**tabindex** has three meaningful states. Absent = native rules apply. `tabindex="0"` adds a non-natively-focusable element to the tab sequence at its DOM position — a smell that usually means you should have used a native element instead. `tabindex="-1"` makes something focusable *only* via `.focus()` in JavaScript, removed from natural Tab flow — essential later for **focus management** (moving focus into a dialog, into an error summary). **Any positive tabindex** (`1`, `2`, `500`) is a bug: the browser visits all positive-tabindex elements first, in ascending numeric order, *before* starting the natural DOM-order pass — tearing a hole in reading order. Positive tabindex is almost always a failed attempt to patch a **reading order** mismatch; the real fix is reordering the DOM to match the visual order (careful with CSS `order`/flex-direction/grid-template-areas, which can silently create exactly this mismatch).

The single most common keyboard failure on the web is `outline: none` with nothing put back — it blinds keyboard users to their own position, like turning off every light in the building. The modern fix uses `:focus-visible` instead of `:focus` — it shows a ring for keyboard navigation but suppresses the (visually noisy) ring on mouse clicks, e.g. `:focus-visible { outline: 3px solid #005fcc; outline-offset: 2px; }`. Never remove `outline` without a visible, sufficiently-contrasted (3:1 per SC 2.4.11) replacement.

A **skip link** is the first focusable element on the page — visually hidden until focused — letting keyboard users jump past repeated navigation straight to `<main>` (required by SC 2.4.1 Bypass Blocks). Implementation needs `tabindex="-1"` on the `<main>` target so it can actually receive programmatic focus.

Three named failure shapes to hunt for: the **keyboard dead-end** (focus enters something and can't Tab out — distinct from an *intentional* modal focus trap, which must have a documented Escape); **reachable but not operable** (focus lands, but Enter/Space do nothing — usually a `<div onclick>` with no keydown handler); and **focus that vanishes** (an element with focus is removed from the DOM — e.g. after form submit — and focus falls to `<body>` or nowhere, or lands somewhere invisible/off-screen). All three require deliberate fixes: replace divs with buttons, remove positive tabindex, and explicitly move focus after DOM changes.

**Prove it:** Unplug the mouse and complete a real flow using only Tab/Shift+Tab/Enter/Space/arrows. Log every place you got stuck or lost the focus ring, and fix each: restore a visible focus style, correct DOM order, remove positive tabindex.

---

## Level 4 — Accessible Names, Color, and Contrast

**Capability:** Every control announces what it is and why; color never carries meaning alone.

**Cluster:** accessible name computation (precedence chain), accessible description, contrast ratio, color-is-not-alone, non-text contrast, forced-colors/High Contrast mode.

### Teaching

A control with a role but no name is a phone menu with unlabeled buttons — you know something is pressable, not what it does. The browser computes the **accessible name** via a strict precedence chain, first non-empty source wins: (1) `aria-labelledby` (points at other elements' text by ID — highest priority, keeps the name in sync with visible text); (2) `aria-label` (a literal invisible string — use only when there's genuinely no visible text to reference, since it can diverge from what sighted users and voice-control users see); (3) native `<label>` association (the right tool for form fields — bonus: clicking the label focuses the input); (4) visible text content, or `alt` for image-buttons; (5) `title` — a weak last resort, inconsistently announced and invisible on touch/keyboard. Critically: **an empty `aria-labelledby` reference suppresses the entire fallback chain** — it doesn't skip to `aria-label`.

The **accessible description** (via `aria-describedby`, pointing at other elements by ID) is a *supplementary* companion announced after the name — hints, constraints, errors. Never substitute it for a name.

Common name failures: icon-only buttons with empty names (fix: `aria-label` or a visually-hidden text span); unlabeled inputs (screen reader says "edit text" — fix: real `<label>`); vague link text like "click here"/"read more" (meaningless out of context in a screen reader's link list — write destination-describing text); placeholder-as-label (vanishes on typing, low contrast, unreliable as a name source — never a substitute for `<label>`).

**Contrast ratio** is a measured luminance difference, 1:1 (none) to 21:1 (black/white) — never eyeballed. Normal text needs 4.5:1 at AA; large text (≈18pt, or 14pt bold) needs 3:1; **non-text contrast** (borders, icons, focus rings that convey information) also needs 3:1 at AA. Disabled-state contrast is often exempted, but use judgment — invisible-looking disabled controls waste users' time hunting for something they can't perceive.

**Color is not alone** (WCAG's "color is not alone" principle, SC 1.4.1): meaning must never ride on color as the sole channel. A red-only error border is invisible to the ~1-in-12 men with red-green color deficiency, to low-vision users, and to anyone in **forced-colors/High Contrast mode** (an OS override that strips author colors to a small system palette — background-image icons often vanish here entirely). The fix pattern is always: color *plus* icon *plus* text — three redundant cues, color reinforcing rather than carrying. Applies identically to status dots (add a text label), charts (add direct labels/patterns), links in body text (keep the underline — don't rely on color alone to signal "linkness"), and required-field asterisks (pair with a "(required)" legend).

**Prove it:** Audit one component: list every control's computed accessible name (fix empty/unhelpful ones); find every color-only signal and add a redundant cue; check every text/UI color pairing against its contrast threshold.

---

## Level 5 — Judicious ARIA and the Five Rules

**Capability:** You use ARIA correctly, which mostly means using it rarely — and you complete every contract a role implies.

**Cluster:** ARIA, five rules of ARIA, roles/states/properties, aria-label/aria-labelledby/aria-describedby, aria-expanded/aria-checked/aria-selected, live regions (aria-live, aria-atomic), aria-hidden, role="presentation"/"none".

### Teaching

**ARIA** is a purely semantic layer — an attribute vocabulary that edits what's *announced* in the AX tree. It attaches no behavior: no focusability, no keyboard handling, no event listeners. `role="button"` on a `<div>` makes a screen reader say "button" while the div stays completely dead to Enter/Space and Tab. This is why the guiding metaphor matters: ARIA is a narrator describing a stage, not a stagehand operating the props — announcing a button that doesn't work is *worse* than saying nothing, because the user now expects behavior that isn't there.

**The five rules of ARIA**, the W3C's distilled wisdom: (1) **prefer a native HTML element over ARIA** whenever one expresses the needed semantics — this subsumes everything else; (2) **don't change native semantics** unless you truly have no choice — `role="presentation"` on a `<button>` strips its implicit meaning and is usually destructive; (3) **all interactive ARIA controls must be keyboard operable** — choosing an interactive role is a promise to also supply focusability and the matching keystrokes; (4) **never put `role="presentation"`/`role="none"` or `aria-hidden="true"` on a focusable element** — a screen reader user tabbing to a "ghost" gets silence and is stranded; (5) **every interactive element needs an accessible name**.

The blunt corollary: **no ARIA beats bad ARIA**. A plain unstyled `<div>` is ignored and misleads no one. A `<div role="button">` with no keyboard handling actively lies to the user. Before adding any ARIA attribute, ask whether you can maintain its *full* contract — if not, a plain element is genuinely better.

ARIA divides into three categories with different maintenance burdens. **Roles** (`role="button"`, `role="tab"`, `role="dialog"`) are mostly static and each implies a full behavioral contract from the WAI-ARIA Authoring Practices — choosing a role means committing to its keyboard pattern (Level 7 goes deep here). **States** (`aria-expanded`, `aria-checked`, `aria-selected`, `aria-disabled`) are dynamic and **must update synchronously** the instant the visible UI changes — a stale `aria-expanded="false"` on a visibly-open panel is one of the most common production ARIA bugs. **Properties** (`aria-label`, `aria-labelledby`, `aria-describedby`, `aria-controls`, `aria-owns`) describe relationships and are mostly static; their main failure mode is referencing IDs that don't exist.

**Live regions** announce dynamic content changes without focus moving. `aria-live="polite"` queues the announcement until the user pauses — right for the vast majority of updates (status text, result counts). `aria-live="assertive"` interrupts immediately — reserve it for genuinely urgent, time-critical messages; overuse creates noise users learn to tune out. `aria-atomic="true"` announces the whole region on any change rather than just the changed fragment — important when a partial announcement (just "3") would be meaningless without context ("3 items in cart"). **The single most common live-region bug**: the region must already exist in the DOM, marked `aria-live`, *before* content is injected — creating the container and its content in the same operation means many screen readers never register it as live and never announce it.

`aria-hidden="true"` removes an element and its whole subtree from the AX tree — legitimately useful for decorative icons and redundant boilerplate, but never on anything focusable (rule 4 again), and remember children inherit the hidden state even if they remain focusable in the DOM.

Roles warranting special caution: `role="application"` switches AT out of normal reading/browse mode into one where all keystrokes pass straight through — appropriate for genuinely app-like widgets (a spreadsheet, a rich text editor) and almost never for ordinary content; misapplying it strips users of their normal navigation commands.

**Prove it:** Take an over-ARIA'd component. For each attribute, decide: delete it in favor of a native element, or keep it and complete the contract (focusability, keyboard handler, synced state). Document the before/after announcement.

---

## Level 6 — Accessible Forms and Error Messaging

**Capability:** Everyone can complete a form and recover from mistakes — not just the happy path.

**Cluster:** label (for/id, wrapping), fieldset/legend, aria-describedby for hints, type/inputmode/autocomplete, required + programmatically determinable purpose, aria-invalid, error summary, validation timing.

### Teaching

Forms directly gate whether users accomplish the reason they came: sign up, pay, apply. A silent red outline on failed validation is paint to a screen reader — the AX tree doesn't broadcast color, so without deliberate work the screen-reader user hears nothing at all.

Every field needs a programmatically-associated **label** — the `for`/`id` pair or wrapping association, both giving the input its accessible name and (bonus) making the label text part of the click target. **Placeholder is never a label** — it disappears the instant typing starts, fails contrast by default, and has no durable programmatic association; use it only for supplementary example text alongside a real visible label.

**fieldset/legend** groups related fields (a radio set, a checkbox set, a compound address) so the group's context is announced with each item — without it, a screen reader lands on a radio and announces "Email, radio button, 1 of 3" with no idea what the question was. Never replace `<fieldset>` with a styled `<div>` just to remove its default border — strip the border with CSS, keep the element.

Instructions and hints attach via `aria-describedby` pointing at a *visible* (never `display:none`) hint paragraph — floating instructions with no explicit association are invisible to AT no matter how close they sit visually.

Input semantics matter beyond validation: `type="email"`/`type="tel"`/`type="url"` shape the mobile keyboard and native validation; `inputmode` fine-tunes the keyboard without changing semantics (e.g. `inputmode="numeric"` on a `type="text"` postal-code field, avoiding `type="number"`'s odd stepper/leading-zero behavior); `autocomplete` tokens (`email`, `street-address`, `new-password`, etc.) make a field's **programmatically determinable purpose** explicit — required at AA under SC 1.3.5 — and meaningfully reduce cognitive/motor load via browser autofill. Required fields need both the `required` attribute (announced by AT) and visible text — never a red asterisk alone.

**Error handling is the hard, most-skipped half**, and it has four cooperating parts: (1) **`aria-invalid="true"`** on the failing field, cleared the moment it's corrected — never leave it stale on a now-valid field; (2) the **error message associated via `aria-describedby`**, appended alongside any existing hint id (`aria-describedby="email-hint email-error"`), so the field announces label → invalid → hint → error; (3) an **error summary** — a block (usually `tabindex="-1"` so it's programmatically focusable) at the top of the form listing every error as an in-page link (`href="#field-id"`) to jump directly there, which receives `.focus()` immediately after a failed submit so the screen reader announces it right away — this is the primary discovery mechanism, more reliable than any live region; (4) don't double up an `aria-live` region announcing the *same* content as the focused summary — that produces double announcements; choose one mechanism.

**Validation timing** is a deliberate accessibility tradeoff: **on-submit** is the safest default — no interruption, one clear moment to build the summary and move focus; **on-blur** gives earlier feedback but must fire only after a field has been *touched and left*, never on first blur of an empty required field or mid-typing; **live/async** validation (username availability) should use `aria-live="polite"`, debounced, never on every keystroke. A pragmatic default: on-submit everywhere, on-blur added selectively for tricky formats, async live regions only where a server check is unavoidable.

**Prove it:** Build or fix a small form with a grouped field set and real validation. Label and describe every field; on failed submit associate each error with its field, set `aria-invalid`, and ensure the screen-reader user is told what failed and taken to (or pointed at) the first error. Note your validation-timing choice and why.

---

## Level 7 — Focus Management and Composite Widgets

**Capability:** You build interactions the platform has no native element for — dialogs, menus, tabs, comboboxes — with correct focus management from scratch.

**Cluster:** WAI-ARIA Authoring Practices Guide (APG), modal dialog lifecycle (open/trap/close/return), inert, composite widget, roving tabindex vs aria-activedescendant, aria-expanded/aria-selected/aria-checked/aria-current, aria-modal/aria-haspopup, combobox.

### Teaching

HTML gives you `<a>`, `<button>`, `<input>`, `<select>`, `<textarea>`, `<details>` — full packages of role, name computation, keyboard behavior, focus movement. Beyond those, you're building **composite widgets** — modals, menus, tablists, comboboxes, trees — from `<div>`s that donate *zero* behavior. This is where the gap between "took a one-day course" and "senior accessibility engineer" is widest: it's not attribute memorization, it's owning the entire interaction contract.

The **WAI-ARIA Authoring Practices Guide (APG)** is the closest thing to an authoritative spec for these patterns — for each named widget it defines the role tree, the full keystroke table, and the required state transitions. Screen reader users have internalized these conventions over years; deviating from them breaks their mental model. Always look up the pattern before inventing your own.

**The modal dialog lifecycle has four non-negotiable moments.** *Open*: move programmatic focus into the dialog (`.focus()` on the first focusable element, or the dialog container itself if content must be read first) — never let the user discover it by Tabbing past everything else. *Trap*: while open, Tab/Shift+Tab must cycle only within the dialog's focusable elements — query the focusable set, and on Tab-from-last redirect to first, Shift+Tab-from-first redirect to last; without this, a screen reader user Tabs into the background page believing they're still inside the dialog. *Close*: Escape must close it — this convention is so deeply ingrained that breaking it traps users. *Return*: on close (however triggered), focus must return to whatever `document.activeElement` was *before* opening — save that reference before you open. Skipping return-focus drops the user to `<body>`, losing their place entirely.

Trapping Tab isn't sufficient on its own — a screen reader's browse/virtual mode can navigate the whole DOM via arrow keys and headings, bypassing Tab entirely. The fix is making the background genuinely **inert**: either `aria-hidden="true"` on everything outside the dialog, or the modern single-attribute tool, `inert`, which simultaneously removes descendants from tab order, from interaction, and from the AX tree. `aria-modal="true"` on the dialog is a *hint* to AT, not a substitute for actual inert/aria-hidden — use both.

**Composite widgets** (tablist, menu, listbox, tree, toolbar) follow a different rule: the whole group is **one Tab stop**; arrow keys navigate *within* it. This mirrors desktop app conventions — without it, Tabbing through a ten-tab tablist would take ten Tab presses. Two implementation techniques: **roving tabindex** — exactly one item holds `tabindex="0"` at a time, all others `tabindex="-1"`; arrow keys move which item holds it and call `.focus()` on it, so DOM focus physically moves. This is the recommended default (tablists, menus, toolbars, trees) and works broadly across AT. **`aria-activedescendant`** — DOM focus stays permanently on the container, which carries `aria-activedescendant="id-of-active-item"`; the screen reader is responsible for announcing the referenced item, and you must separately drive the visible highlight since focus never visibly moves. Use this only where roving tabindex is impossible — chiefly the **combobox**, where the input itself must retain typing focus while arrows move through a popup listbox. Combobox is the notoriously hard case (spec has gone through multiple revisions, AT behavior varies) — study the APG reference implementation or use a well-tested library rather than building from scratch.

**State truthfulness** is the other half of the contract: `aria-expanded` on the trigger (true/false, synced with visibility, in the *same* event handler that toggles the panel — never lagging behind a CSS transition); `aria-selected` on tabs/options, tracking roving focus, not just Tab/Enter; `aria-checked` on custom checkbox/radio-like elements; `aria-current` for "the current item in a set" (breadcrumb page, wizard step) — distinct from `aria-selected`, not interchangeable. Every ARIA state is a live announcement channel — the DOM update and the state update must happen atomically.

Concretely: a **tablist** role tree is `role="tablist"` containing `role="tab"` buttons (`aria-selected`, `aria-controls` pointing to a panel) plus separate `role="tabpanel"` elements (`aria-labelledby` pointing back to their tab); Right/Left Arrow move between tabs (wrapping), Home/End jump to first/last. A **menu** is `aria-haspopup="menu"` + `aria-expanded` on the trigger button, `role="menu"` containing `role="menuitem"`s; Down/Up Arrow navigate (wrapping), Escape closes and returns focus to the trigger, Tab closes the menu and moves to the next page element (it's one tab stop). A **dialog** is `role="dialog"` + `aria-modal="true"` + `aria-labelledby` pointing at its heading.

**Prove it:** Build a modal dialog and one menu or tablist to the relevant APG pattern. For the dialog: move focus in on open, trap Tab inside, close on Escape, return focus to the trigger on close. For the menu/tablist: single tab stop with arrow-key navigation (state which of roving-tabindex/aria-activedescendant you used and why) and correct roles/states.

---

## Level 8 — Screen-Reader Experience and Testing With AT

**Capability:** You test with real assistive technology and design the actual experience, not just conformance.

**Cluster:** the automation ceiling, NVDA/JAWS/VoiceOver/TalkBack, heading/landmark navigation, rotor/elements list, browse-virtual mode vs focus/forms mode, live-region timing/verbosity, manual AT test plan.

### Teaching

Automated tools (axe-core, Lighthouse, eslint-plugin-jsx-a11y) reason about individual DOM nodes at a snapshot — they reliably catch missing labels, contrast failures, invalid ARIA values. What they structurally cannot judge: whether a name is *meaningful* rather than merely present ("Graphic 47" passes a check but tells a user nothing); whether **reading order** (governed by DOM order) actually matches logical sequence when CSS repositions things visually; whether a live-region announcement fires at a *useful moment* rather than too early, too late, or never; whether the whole flow *makes sense by ear* when experienced sequentially rather than skimmed visually; whether mode-switch transitions happen correctly for a custom widget. Practitioner consensus puts automated coverage around a third of real issues — the rest requires driving actual AT and listening. This is **the automation ceiling**, and closing the gap is Level 8's entire subject.

The screen readers and their common pairings: **NVDA** (free, open-source, Windows) pairs with Firefox/Chrome and has a large user base precisely because it's free — test this first if you can only test one Windows reader. **JAWS** (commercial, Windows, large enterprise/government base) has its own history of workarounds and doesn't always agree with NVDA on the same markup. **VoiceOver** (built into macOS/iOS/iPadOS) pairs with Safari; VoiceOver on iOS is the dominant reader for mobile blind users, and macOS/iOS VoiceOver differ subtly from each other despite the shared name. **TalkBack** (Android, gesture-based, pairs with Chrome). Practical minimum: NVDA+Chrome on Windows, VoiceOver+Safari on macOS.

Real users don't read pages linearly — they skim with structural navigation, the same way sighted users visually scan. **Heading navigation** (H key in NVDA/JAWS) jumps heading to heading — this is *why* proper heading hierarchy from Level 1 has direct UX consequences, not just formal correctness. **Landmark navigation** (D key) jumps between page regions. The **rotor** (VoiceOver, VO+U) or **Elements List** (NVDA/JAWS, Insert/NVDA+F7) opens a structured list of headings, links, form fields — this is exactly why "click here" link text is a concrete usability failure: scanned out of context in a links list, it's meaningless.

The most confusing concept for developers who haven't used a screen reader: Windows readers have two modes. **Browse/virtual mode** is the default for reading — the screen reader intercepts most keystrokes for navigation (H = next heading, not the letter H). **Focus/forms mode** activates inside a text field or interactive widget — keystrokes pass through to the page (H types the letter H). This switch is automatic for native elements and *breaks silently* for custom widgets: a combobox listbox that never triggers the mode switch leaves arrow keys captured by browse mode instead of reaching the widget, and the user experiences total unresponsiveness with no error.

Live-region behavior only reveals itself by ear: **timing** (an announcement firing before its context, or after the user has already moved on, is technically present and functionally useless); **content** ("Updated" vs "3 results found for 'blue jacket'" — a judgment call automation can't make); **accumulated announcements** (rapid-fire updates get queued, batched, or dropped); **double announcements** (focus movement and a live region both announcing the same thing). None of this shows up in a static DOM check.

**The workflow**: define the flow in writing before opening the screen reader; configure the environment (don't mute the speech — the speech *is* the test, not the visual highlight or log); skim with structure navigation first (H, D, rotor) to check the outline before driving the task; **narrate aloud** exactly what you hear at each step, like a test pilot calling out instrument readings — this narration is your record; pause and inspect the DOM/AX tree whenever something sounds wrong to separate a structural bug from a timing/meaning bug; repeat on a second AT pairing when possible, since some issues are pairing-specific.

**Prove it:** Drive a real flow with an actual screen reader, narrating aloud. Capture three things tooling did not catch (an unhelpful name, an out-of-order read, an announcement that never fired). Write a short manual AT test plan: the listen-and-verify steps a reviewer should run before ship.

---

## Level 9 — Motion, Preferences, and Robust Cross-AT Design

**Capability:** You design for the long tail of human variation and the messy interoperability reality across AT/browser/OS combinations.

**Cluster:** vestibular disorders, prefers-reduced-motion, prefers-contrast, forced-colors mode, zoom/reflow, target size, gesture alternatives, mobile AT (TalkBack/VoiceOver-iOS), the interoperability matrix, graceful degradation, progressive enhancement.

### Teaching

A spec-valid interface can still fail real people — a concert hall that meets fire code but has 8-point programs and seizure-triggering strobe lighting still fails its audience. Level 9 is about the long tail beyond what a checklist verifies.

**Vestibular disorders** (the inner-ear balance system) cause genuine nausea, dizziness, or migraine when a large-scale visual motion signal disagrees with the body's balance sense — parallax scroll, full-viewport slide transitions, auto-play video. This is neurological, not preference, and it can incapacitate someone for hours. The governing rule: **motion must never be the sole signal that something happened, and non-essential motion must be suppressible.** Honor **`prefers-reduced-motion`** — an OS-level setting you simply read via CSS media query (`@media (prefers-reduced-motion: reduce) { … }`) or `matchMedia` in JS (for JS-driven animation libraries, since the CSS query alone doesn't stop `requestAnimationFrame` loops). "Motion by exception" — writing the no-motion case as default and adding motion only under `prefers-reduced-motion: no-preference` — is often the more robust pattern. "Reduced" usually means *tamed* (a slow fade instead of a fast slide) rather than removed outright, as long as the conveyed information survives; a genuinely essential animation (demonstrating a physical process) may need a static/text alternative instead of just suppression.

Sibling OS preferences: **`prefers-contrast`** (`more`/`less`) — respect the user's explicit request rather than overriding it with something that looks nicer to you. **`forced-colors`/High Contrast mode** overrides your entire palette with a small system palette — the thing that breaks most often is **background-images used to convey information**, which get stripped entirely, leaving blank squares; fix with real `<img alt>`, inline SVG with `aria-label`, or a `forced-colors: active` media query fallback. Custom focus indicators built purely from `outline: none` + background-color change often vanish here too. **`prefers-reduced-transparency`** — replace frosted-glass overlays with opaque equivalents when requested.

**Zoom and reflow**: SC 1.4.4 requires text resizable to 200% without loss; SC 1.4.10 requires content to reflow — no horizontal scroll or clipping — at a 320px-equivalent viewport (≈400% zoom on a 1280px screen). What breaks: fixed-pixel-width containers (use `%`/`ch`/`max-width` instead); `position: absolute` elements with fixed pixel offsets that don't reflow with text; fixed-height containers with `overflow: hidden` that clip growing text (use `min-height`). Two-dimensional scrolling is acceptable for data tables/code blocks but not for ordinary page content. You test this by actually zooming to 200% then 400% and resizing to 320px wide — there's no substitute.

**Mobile/touch AT** — TalkBack and VoiceOver-iOS are gesture-based (swipe between elements, double-tap to activate), reading the same AX tree as their desktop cousins but with a different interaction model. **Gesture alternatives** (SC 2.5.1): any multipoint or path-based gesture (pinch-rotate, multi-finger swipe) needs a single-pointer equivalent, because complex gestures conflict with AT's own gesture vocabulary. **Target size** (SC 2.5.8 AA, 24×24 CSS px minimum, commonly cited practical floor closer to 44×44 including invisible padding): small icon buttons designed for a precise mouse cursor are the most common mobile motor-accessibility failure — spacing between adjacent small targets matters as much as their size.

**The interoperability matrix**: ARIA support is genuinely uneven across the real combinations users run — JAWS+Chrome, NVDA+Firefox/Chrome, VoiceOver+Safari (mac and iOS, which differ from each other), TalkBack+Chrome. "Valid per spec" is not "works in the pairings your users actually run," and any specific benchmark of what's broken where goes stale quickly as browsers and AT update — treat that shape of the problem as durable even as specifics shift. Design strategy for this reality: **prefer native semantics first** (decades of battle-tested AT support beats any ARIA reconstruction); **choose well-supported APG patterns over cutting-edge ones** (a simple disclosure beats a fragile full menu pattern where either would work); treat new ARIA features as **progressive enhancement** — the core function must remain operable if the AT ignores the new attribute (this is **graceful degradation** applied to AT support); **test the pairings your actual users run**, not just the one you find easiest; and **document known AT risk explicitly** in your component library so institutional knowledge doesn't live in one engineer's head.

**Prove it:** Take one motion-heavy or zoom-fragile interface. Add a `prefers-reduced-motion` path that removes/tames motion without losing the information it conveyed, and verify reflow at the required zoom. Pick one ARIA-driven widget, name a specific cross-AT/browser support concern, and the more robust alternative or fallback you'd choose.

---

## Level 10 — Accessibility as a Governed System

**Capability:** You make accessibility the default state of a whole organization, so engineers fall into the pit of success instead of having to be heroes every single PR.

**Cluster:** pit of success, design system/component library, CI accessibility gate (lint/component-test/e2e layers), accessibility acceptance criteria, definition of done, a11y champions, accessibility audit, severity/prioritization, remediation plan, VPAT/ACR, the business and legal case.

### Teaching

Nine rungs of individual discipline don't scale: no engineer holds all of it in working memory under deadline pressure, and when something's missed there's typically no catch — a behavior-focused test suite doesn't check ARIA, a visual-mockup-focused designer doesn't check keyboard flow. The result is the pattern every accessibility practitioner recognizes: a product that's fine at launch, then silently accumulates a11y debt until a legal notice or procurement block forces an expensive remediation sprint. Governance closes that loop — not by replacing competence, but by making competence the path of least resistance.

**The pit of success**: an accessible-by-default **design system/component library** is the single highest-leverage move. A `<Dialog>` component that already implements the full APG role tree, roving-focus/keyboard contract, correct `aria-selected`/`aria-expanded` wiring, and tested focus-trap-and-return behavior means a developer *has to go out of their way* to ship something inaccessible — they'd need to rebuild from bare divs to get it wrong. This requires upfront investment (each pattern reviewed against real screen readers, per Level 8) and ongoing governance (a11y review as a gate on every component PR; breaking accessibility treated as a breaking change; the component's a11y contract documented alongside its props).

**Automation as the floor, not the ceiling** — three CI layers, all blocking: **lint** (`eslint-plugin-jsx-a11y` at author time, catching missing alts, unlabeled controls, div-click-handlers — fastest feedback); **component tests** (axe-core against rendered DOM in Jest/RTL/Vitest, catching computed-style contrast and dangling ARIA ID references); **e2e** (axe via Playwright/Cypress against the fully integrated, post-interaction page — catches things like a live region that never receives content). All three belong as blocking merge checks — they stop regression, they don't raise the bar. Reiterating Level 8's honesty: automation catches roughly a third to half of WCAG failures by most estimates; it cannot judge reading-order sense, announcement timing, or whether a name is *meaningful*.

**Human practices catch the rest**, embedded in delivery rather than bolted on as an audit: **manual AT testing in the definition of done** for any story touching interactive UI (drive the flow with VoiceOver/NVDA, confirm task completion by keyboard+ear alone); **accessibility acceptance criteria** written as specific testable statements on the story ("modal traps focus and returns it to the trigger on close" — not a vague "should be accessible"); **design review that explicitly covers a11y** (contrast of every pairing including placeholder/disabled text, keyboard/focus flow, error-state path) — catching a keyboard-incompatible design at the Figma stage is far cheaper than after implementation; **a11y champions** embedded per team so knowledge doesn't bottleneck on one specialist; **periodic full audits** on a cadence (annually, or ahead of major releases) that catch what day-to-day practice misses.

An **escalation path for user-reported barriers** matters because internal practices will still miss things disabled users encounter live: a published accessibility statement with a real contact channel, a triage queue with assigned ownership and severity-driven SLAs, tracked to closure. Without this, reports fall into a void — legally and reputationally costly.

**Auditing an existing product**: scope to the key user flows that gate real value (signup/login, primary creation/search flow, critical settings, support path) rather than attempting everything at once. Combine three methods — automated scan, keyboard-only walkthrough, and screen-reader walkthrough — each catches failures the others miss. Map every finding to its WCAG criterion (this drives triage legibility and feeds the eventual conformance report) and rate **severity** by actual user impact: blocker (task impossible) > major (possible with significant difficulty) > minor (degraded but completable) — severity times frequency gives rough priority.

**Remediation planning**: blockers first, then sequence by effort-to-impact — quick wins (a missing alt, an unlabeled button) land fast; structural fixes (rebuilding a combobox to the APG pattern, adding a focus trap) take longer. Crucially, **fix the shared component once rather than seventeen page instances** — the design-system leverage argument again. Assign real ownership and timelines; track to verified closure (a finding marked "fixed" without AT re-verification is worse than useless — false confidence).

**VPAT/ACR** (Voluntary Product Accessibility Template / Accessibility Conformance Report): a structured disclosure of conformance per success criterion (Supports / Partially Supports / Does Not Support / Not Applicable), required by many enterprise and government procurement processes. A credible ACR reflects an actual audit — claiming blanket "Supports" without real testing is conformance theater that collapses under buyer due diligence at the worst possible moment (deal-death, late in the sales cycle). An honest ACR showing partial support with a remediation timeline is *more* credible, not less.

**The business and legal case**: accessibility is a legal requirement in many jurisdictions with sector-dependent stringency (public-sector/federally-funded programs face the most, but enforcement trends have been rising broadly — verify current legal specifics for your jurisdiction rather than treating any cited figure as fixed). The durable argument bundles legal risk with things stakeholders already track: procurement gates (a missing/poor ACR is a lost, calculable deal); market size (disability — permanent, temporary, and situational — touches nearly everyone at some point); and quality signal (accessible products tend to have cleaner DOM, better SEO, better cross-device robustness, since a11y debt and general frontend debt share root causes). Lead with dollar-denominated arguments for cost-focused stakeholders; "it's the right thing to do" is true but shouldn't be your only argument.

**Prove it:** Write a one-page accessibility governance sketch for a real product/team: which patterns live accessibly in the design system, what automated checks gate CI and what they can't catch, the human steps in the definition of done, how user-reported barriers get triaged. Then audit one existing flow and produce a short prioritized remediation list (issue, affected user, WCAG criterion, severity, fix).

---

## Glossary

- **Accessibility tree (AX tree)** — the parallel structure the browser derives from the DOM and exposes to AT via platform accessibility APIs; contains only role, name, state/value, and structure — what AT actually consumes.
- **Accessible name** — the computed label AT announces for an element, via the precedence chain: `aria-labelledby` → `aria-label` → native label → text content/alt → `title`.
- **Accessible description** — supplementary text (via `aria-describedby`) announced after name and role; hints, constraints, errors.
- **Assistive technology (AT)** — software/hardware helping people with disabilities use computers: screen readers, switch controls, voice control, braille displays.
- **Screen reader** — AT that converts the AX tree to speech/braille; examples: NVDA, JAWS, VoiceOver, TalkBack.
- **DOM** — the browser's in-memory tree of the HTML document; source from which the AX tree is derived but not identical to it.
- **Semantic HTML** — elements chosen for meaning (`<button>`, `<nav>`, `<h2>`) rather than as generic styling containers; carries built-in roles/behaviors.
- **Role** — what kind of thing an element is in the AX tree (`button`, `link`, `heading`, `generic`, etc.).
- **State/value** — live properties (checked, expanded, invalid, current value) that must be kept synchronized with reality.
- **Landmark** — a named navigable page region (`nav`, `main`, `header`, `footer`, `aside`, labelled `section`/`form`).
- **Heading hierarchy** — sequential `<h1>`–`<h6>` structure used for screen-reader navigation; should not skip levels.
- **Generic role** — the meaningless role of `<div>`/`<span>` with no ARIA.
- **alt text / text alternative / decorative vs informative image** — textual substitutes for non-text content; empty `alt=""` removes decorative images from the AX tree.
- **POUR** — Perceivable, Operable, Understandable, Robust: WCAG's four organizing principles.
- **WCAG** — Web Content Accessibility Guidelines; the W3C's testable accessibility standard, currently 2.2.
- **Success criterion / conformance level (A/AA/AAA)** — WCAG's testable unit and its severity/legal-target tier (AA is the common legal target).
- **Programmatically determinable** — a property expressed in code/markup, not just visually, so AT can consume it.
- **Captions/transcripts** — text alternatives for time-based media.
- **Tab order / reading order** — the DOM-order-driven sequence of keyboard focus; should match visual reading order.
- **Focus indicator / focus-visible** — the visible marker of current keyboard focus; `:focus-visible` shows it for keyboard nav while suppressing noisy mouse-click rings.
- **tabindex (0 / -1 / positive)** — `0` adds natural-order focusability; `-1` allows only programmatic focus; positive values create a competing, almost-always-buggy explicit order.
- **Skip link** — first focusable page element letting keyboard users bypass repeated navigation.
- **Keyboard dead-end** — a place focus enters and cannot leave via standard keys; a Level A failure unless it's an intentional, escapable trap.
- **Keyboard operability** — full functionality reachable and operable via keyboard alone.
- **Contrast ratio** — measured luminance difference, 1:1 to 21:1; AA thresholds 4.5:1 normal text, 3:1 large text/non-text UI.
- **Color is not alone** — meaning must never rely solely on color; needs a redundant icon/text/shape cue.
- **Non-text contrast** — the contrast requirement for meaningful UI components (borders, icons, focus rings), not just text.
- **Forced-colors/High Contrast mode** — OS override replacing author colors with a small system palette; strips background-image icons.
- **ARIA** — Accessible Rich Internet Applications; W3C vocabulary of roles/states/properties supplementing HTML where native semantics fall short; changes announcements only, never behavior.
- **Five rules of ARIA** — prefer native HTML; don't override native semantics needlessly; interactive ARIA must be keyboard operable; never hide a focusable element; every interactive element needs a name.
- **Roles, states, properties** — ARIA's three attribute categories: mostly-static type, dynamic must-sync condition, and mostly-static relationship/description info.
- **aria-label / aria-labelledby / aria-describedby** — direct name string / name-by-reference / description-by-reference.
- **aria-expanded / aria-checked / aria-selected / aria-current** — dynamic state attributes for disclosure, checkbox-like, selection-set, and current-item semantics respectively.
- **Live region / aria-live (polite/assertive) / aria-atomic** — a DOM region AT monitors for changes and announces; polite queues, assertive interrupts; atomic controls whole-vs-partial re-announcement. Must exist in the DOM before content is injected.
- **aria-hidden / role="presentation"/"none"** — remove an element (and subtree, for aria-hidden) from the AX tree; never on anything focusable.
- **Label / fieldset+legend** — programmatic field naming and field-group naming/context.
- **Placeholder** — hint text inside an input; never a substitute for a real label.
- **inputmode / autocomplete tokens** — mobile-keyboard hinting without changing semantic type; standardized purpose tokens enabling autofill (required at AA for personal-info fields).
- **aria-invalid** — state signaling a field currently fails validation; clear it once corrected.
- **Error summary** — a focusable, top-of-form block listing every validation error as a jump-link to its field.
- **Validation timing** — on-submit / on-blur (touched fields only) / live-async; each has different accessibility tradeoffs.
- **Composite widget** — a multi-item interactive component (tablist, menu, listbox, tree) that is one Tab stop with internal arrow-key navigation.
- **WAI-ARIA Authoring Practices (APG)** — the W3C's reference patterns (role trees, keystroke maps, states) for composite widgets.
- **Modal dialog / focus trap / return focus / inert** — an overlay requiring attention before returning to the page; confines Tab inside while open; restores focus to the trigger on close; the attribute making background content simultaneously non-focusable, non-interactive, and AT-invisible.
- **Roving tabindex / aria-activedescendant** — two techniques for single-tab-stop + arrow-navigation; the former physically moves DOM focus, the latter keeps focus on a container while announcing a referenced child (the right tool for comboboxes).
- **aria-modal / aria-haspopup** — a hint that background content is inert / that a trigger opens a specific popup type.
- **Combobox** — a filterable text input + popup listbox; the hardest common composite pattern, relying on aria-activedescendant.
- **Browse/virtual mode vs focus/forms mode** — the Windows screen-reader mode where keys navigate structure vs. the mode where keys pass through to the app; automatic for native elements, prone to silently breaking for custom widgets.
- **Rotor/elements list** — VoiceOver's/NVDA-JAWS's structured jump-list of headings, links, landmarks, form fields.
- **Verbosity** — user-configurable level of announced detail; design should not depend on any specific verbosity setting.
- **axe-core / Lighthouse / eslint-plugin-jsx-a11y** — automated tools catching a real but partial (roughly a third to half) slice of WCAG violations.
- **Vestibular disorder** — inner-ear balance condition triggered by large-scale visual motion; the reason for honoring reduced-motion.
- **prefers-reduced-motion / prefers-contrast / prefers-reduced-transparency** — OS-level media-query preferences to honor rather than override.
- **Zoom/reflow** — content must remain usable, without horizontal scroll/clipping, at high zoom / narrow effective viewport (SC 1.4.4, 1.4.10).
- **Target size / gesture alternative** — minimum tappable dimensions for touch controls; a single-pointer equivalent for any complex multipoint/path gesture.
- **Interoperability matrix** — the real (and shifting) set of screen-reader/browser/OS combinations with genuinely different ARIA support/behavior.
- **Graceful degradation / progressive enhancement** — designing so a baseline works everywhere and enhancements layer on top without breaking that baseline when unsupported.
- **Pit of success** — a system designed so the easiest path is also the correct (accessible) one.
- **Design system/component library** — the shared, governed set of components where baking in accessibility once fixes it everywhere it's used.
- **CI accessibility gate** — automated checks (lint/component-test/e2e) blocking merge on new violations — a regression floor, not a full conformance guarantee.
- **Accessibility acceptance criteria / definition of done** — testable a11y conditions written into stories/tickets so accessible implementation isn't deferred.
- **Accessibility audit / severity / remediation plan** — a structured evaluation combining automated scan + keyboard walk + AT walkthrough, findings rated by user-impact severity, sequenced into a prioritized fix backlog (component fixes over instance fixes).
- **VPAT / Accessibility Conformance Report (ACR)** — the standardized document disclosing per-criterion conformance, used in enterprise/government procurement; credible only when it reflects a real audit.
