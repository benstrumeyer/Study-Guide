# Accessibility: Tools — The Staff Engineer's Instrument Panel

> The instruments that let you *see* the second tree — the accessibility tree, the computed name, the announcement, the focus ring — because you cannot fix what you cannot perceive, and the whole discipline is about a range of humans you are not.

The hardest thing about accessibility is that the interface you built is not the interface your users receive. A blind user gets a *linearized stream of roles and names*; a keyboard user gets a *graph of tab stops*; a low-vision user gets your layout *reflowed at 400% zoom*. Your instruments exist to render those alternate realities back to you, the sighted mouse user, so you can judge them. A staff engineer's edge here is not knowing more rules — it's fluently reaching for the instrument that answers the question in front of them, and knowing exactly what each one is blind to. Every automated tool on this panel catches roughly a *third* of real issues (see [screen-reader testing](./lessons/L08-screen-reader-testing.md)); the panel's job is to make the other two-thirds cheap to find with your own eyes and ears.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| **Browser accessibility-tree inspector** (DevTools Accessibility pane) | "What role/name/state did my markup *actually* produce?" | Any time an element announces wrong or nothing — the ground truth for [the accessibility tree](./lessons/L01-accessibility-tree-semantic-html.md) |
| **axe DevTools / axe-core** | "Which WCAG violations can a machine prove from the DOM?" | First-pass sweep of a page or component; the engine you wire into CI |
| **Lighthouse (Accessibility category)** | "Roughly how bad is this page, as a single triage number?" | Quick health check, regression trend, a manager-legible score — never as the finish line |
| **WAVE / Accessibility Insights** | "Show me the violations laid over the live page, and walk me through a guided manual pass" | Visual audit on a rendered page; Insights' guided *Assessment* for the manual half machines can't do |
| **The keyboard (Tab / Shift+Tab / Enter / Space / arrows / Esc)** | "Can this be operated with no mouse, and does focus stay visible and sane?" | Every widget, every flow, before you trust anything else — the cheapest, highest-yield test you own |
| **Screen reader** (NVDA, JAWS, VoiceOver, TalkBack) | "What does this actually *sound* like to someone driving by ear?" | Verifying names are meaningful, reading order is sane, announcements fire — the only tool that hears |
| **Contrast checker / DevTools color picker** | "Does this text/background pair clear the required ratio?" | Any color decision; the picker shows pass/fail inline as you tweak |
| **DevTools rendering & device emulation** | "How does this behave under `prefers-reduced-motion`, `prefers-contrast`, forced colors, and 400% zoom?" | Testing the [long tail of preferences](./lessons/L09-motion-preferences-cross-at.md) without owning ten machines |
| **eslint-plugin-jsx-a11y / jest-axe / @axe-core/playwright / Storybook a11y addon** | "Can I catch the regressions automatically, at the earliest possible moment?" | Wiring accessibility into the [governed system](./lessons/L10-governed-accessibility-system.md) as a gate, not a chore |

---

## Core tools, deeply

### The accessibility-tree inspector — your ground truth

**What it is.** Every modern browser's DevTools has an Accessibility pane that shows you the node the browser handed to assistive technology: its computed **role**, its computed **name** and where that name came from in the precedence chain, its **states** (`expanded`, `checked`, `disabled`), and its position in the tree. This is the single most important instrument on the panel, because it is the *only* one that shows you the artifact your users actually consume rather than the DOM you wrote.

**How a staff engineer actually uses it.** Not as a last resort when something breaks — as a *verification reflex* while building. You wrote an icon button; before you move on, you select it and read the computed name off the pane. You added `aria-labelledby`; you confirm the name resolved to the string you expected and didn't silently fall through to empty because the referenced `id` had a typo. The tutorial usage is "open it when a bug is reported." The staff usage is treating "what does the accessibility tree say?" as the answer to almost every *why is this announcing wrong* question — you stop arguing about what the markup *should* produce and go read what it *did*.

**One power move.** When a name is wrong, walk the **name-computation precedence live** (visible text → `<label>` → `aria-labelledby` → `aria-label` → `title`). The pane shows you which source won. Nine times out of ten a "mystery" name is an `aria-label` you forgot overriding the visible text, or an `aria-labelledby` pointing at a stale id — and you *see* that instantly instead of theorizing.

**Its blind spot.** It shows you a *snapshot of one node at one instant*. It cannot tell you whether the reading *order* of the whole page makes sense, whether an announcement *fired at a useful moment*, or whether the name — though correctly computed — is *meaningful to a human* ("button" is a perfect computed name and a useless one). It shows correctness, not experience.

### axe-core (and axe DevTools) — the honest robot

**What it is.** The de-facto standard automated rules engine. It inspects the rendered DOM and accessibility tree against a library of deterministic WCAG checks — missing names, insufficient contrast it can compute, invalid ARIA, misused roles, duplicate ids — and reports violations with the specific criterion and a remediation pointer. It ships as a browser extension for interactive use and as a library you embed in tests.

**How a staff engineer actually uses it.** As a *floor, not a ceiling*, and with its scope deliberately narrowed. The tutorial usage is "run it on the page, fix the red items, celebrate zero." The staff usage is running it *per component* in isolation so the results are attributable and un-drowned, wiring it into CI so the floor never drops (see below), and — crucially — treating a clean axe run as the *beginning* of review, never the end. A staff engineer knows axe returning zero means "no machine-detectable violations," a sentence with heavy emphasis on *machine-detectable*.

**One power move.** Scope axe to the **exact subtree you changed** (a single component's root node) rather than the whole document. You get a signal about *your* diff instead of inheriting every legacy violation on the page, which is what makes it viable as a per-PR gate that people don't immediately learn to ignore.

**Its blind spot.** It cannot judge *meaning* or *sequence*. It cannot know that your accessible name "Submit" is attached to the cancel button, that your reading order jumps around, that your live region announced at the wrong time, or that your custom widget's keyboard model is subtly wrong. It reports what it can prove and stays silent on everything it can't — and most of accessibility lives in that silence.

### Lighthouse — the triage number

**What it is.** A page-level auditor (built into Chrome DevTools and runnable headless) whose Accessibility category runs a curated subset of axe checks and rolls them into a single 0–100 score.

**How a staff engineer actually uses it.** As a *coarse triage and trend* instrument, never as an acceptance test. Its value is the one-glance "is this page catastrophic or basically-okay?" and the ability to watch the number over time as a regression tripwire. Its danger is the number's false authority: a 100 is achievable on a page a screen-reader user cannot use at all, because the score only reflects what its subset of automated checks can see. A staff engineer quotes Lighthouse to *start* a conversation with a skeptical stakeholder and then immediately reframes toward manual testing — because letting "we hit 100" become the definition of done is how teams ship confident inaccessibility.

**One power move.** Use it as the *cheap regression sentinel* in a scheduled or CI run to catch the day someone deletes a batch of labels — then route the actual remediation work through axe (for detail) and manual AT (for truth). Lighthouse tells you *that* something moved; it is bad at telling you *what to do*.

**Its blind spot.** Same structural blindness as axe (it *is* an axe subset), plus a score that flattens severity — a missing form label and a redundant landmark can move the number similarly, so the number cannot prioritize for you.

### The keyboard — the test you already own

**What it is.** No install, no extension: Tab and Shift+Tab to move, Enter and Space to activate, arrow keys inside composite widgets, Escape to dismiss. It exercises the [tab-order spine](./lessons/L03-keyboard-focus-order.md) that a huge population depends on and every screen-reader user rides.

**How a staff engineer actually uses it.** As the *first* functional test of any interactive thing, before opening a single tool — because keyboard operability is a prerequisite for screen-reader operability, so a keyboard failure makes every later test moot. The staff habit: unplug the mouse (or refuse to touch it) and drive the real primary flow. You are watching for four failure shapes: the vanished **focus ring** (`outline: none` with nothing restored — the most common own-goal in frontend), the **keyboard trap** (focus enters somewhere it can't leave), the **reachable-but-dead** control (Tab lands on it, Enter does nothing — the signature of a `<div>` wearing `role="button"`), and **focus that leaps off-screen** or into a hidden region.

**One power move.** After any action that changes the page — opening a dialog, deleting a row, submitting a form — *stop and ask "where is focus now?"* and Tab once to find out. Managing that answer deliberately (into the dialog on open, back to the trigger on close, onto the next sane element after a deletion) is the entire craft of [focus management](./lessons/L07-focus-management-widgets.md), and the keyboard is how you feel it.

**Its blind spot.** It confirms you *can* operate the interface; it says nothing about what that operation *sounds* like. A flow can be perfectly keyboard-navigable and still announce garbage. For that you need the next tool.

### The screen reader — the only tool that hears

**What it is.** The actual assistive technology your users run: **NVDA** (free) or **JAWS** with Chrome/Firefox on Windows, **VoiceOver** with Safari on macOS, **TalkBack** and **VoiceOver** on mobile. It turns your interface into a linear stream of speech and lets you navigate by heading, by landmark, by the rotor/elements list, and by Tab.

**How a staff engineer actually uses it.** As the *arbiter of "works" versus "passes."* Automated tools passed; now you put the headphones on and drive a real flow, narrating what you hear. The staff engineer is specifically listening for the things no machine catches: a name that is *computed correctly but useless*, a reading **order** that scrambles the sense, an **announcement that never fired** (an async error, a loading state, a success toast), and verbosity that buries the signal. You do not need JAWS-power-user fluency — you need enough NVDA or VoiceOver to move by headings, list the landmarks, and Tab a flow while listening critically.

**One power move.** Learn the difference between **browse/virtual mode and focus/forms mode** and watch for the *unexpected* switch. When a screen reader stops passing your keystrokes through to your custom widget (or starts), that transition is where a huge class of custom-widget bugs hides — a `role` you set is pulling the AT into forms mode without you supplying the keyboard behavior that mode assumes. Feeling that mode flip is a genuinely senior skill.

**Its blind spot.** It reports *one* pairing's behavior. NVDA+Firefox is not JAWS+Chrome is not VoiceOver+Safari; ARIA support and quirks vary across the [interoperability matrix](./lessons/L09-motion-preferences-cross-at.md). "Works in my screen reader" is a real data point and an incomplete one — which is exactly why native semantics, being the most reliably supported across the whole matrix, are the safe default.

### Contrast & color instruments

**What it is.** The DevTools color picker shows the computed **contrast ratio** for a text/background pair inline with a pass/fail against the required threshold as you edit; standalone checkers and the color-blindness emulation in DevTools' rendering panel cover the rest.

**How a staff engineer actually uses it.** Two ways. First, ratio-checking is a *design-time* activity folded into the token/theme work, not a post-hoc audit — you set the palette so it passes and encode that in the [design system](../design-systems/_index.md) rather than re-checking every screen. Second, and more subtly, they use color-blindness emulation to hunt the rule that catches everyone: **meaning riding on color alone** (see [names, color, and contrast](./lessons/L04-accessible-names-color-contrast.md)). A red-only error border, a status that's just a green dot, chart series distinguished only by hue — emulation makes these leap out.

**One power move.** Toggle DevTools' color-vision-deficiency emulation and *look for information that vanished*. If a state becomes indistinguishable, you've found a color-alone dependency that needs a redundant cue (icon, text, shape) — and you found it in seconds instead of waiting for a bug report from a color-blind user.

**Its blind spot.** It checks the pairing you point it at. It won't find the text sitting over a busy background image, the color that changes under a dark-mode theme you didn't test, or contrast in states (hover, disabled, focus) you didn't remember to check.

### Preference & zoom emulation

**What it is.** DevTools can emulate media preferences — `prefers-reduced-motion`, `prefers-contrast`, forced-colors — and let you drive browser zoom to the reflow point, so you can test the [long tail of human variation](./lessons/L09-motion-preferences-cross-at.md) without owning every OS setting and device.

**How a staff engineer actually uses it.** To verify two specific promises. One: that a `prefers-reduced-motion` path exists and *preserves the information the motion carried* rather than just deleting the animation and leaving a dead gap. Two: that the layout **reflows usably at the required zoom** — no horizontal scrolling, no clipped content, no controls pushed off-screen. They test these deliberately because both are invisible at default settings and both routinely regress.

**Its blind spot.** Emulation approximates; it is not the real OS setting on real hardware with real AT, and it cannot cover the mobile AT and target-size dimension at all. Treat it as a fast first pass, not proof.

---

## Choosing under pressure — which tool first

- **"An element announces wrong or announces nothing."** Go straight to the **accessibility-tree inspector** and read the computed role and name. Don't theorize about the markup — read what it produced, then walk the name precedence to find what won. This resolves the majority of "why does the screen reader say that" tickets in under a minute.

- **"Is this new component ready to merge?"** Sequence, don't parallelize: **keyboard first** (can you operate it, is focus visible and un-trapped), then **axe on the component subtree** (any machine-provable violations), then a **screen-reader pass** of its primary interaction (does it sound right). Keyboard first because it's the cheapest and a failure there invalidates the rest; screen reader last because it's the truth but the slowest.

- **"A whole page or product needs auditing."** Start with **axe or WAVE** for the machine-findable floor and a violation map, glance at **Lighthouse** for a triage number and the worst offenders, then spend your real time in **keyboard + screen reader** on the critical flows — because you already know tools found only a third, and the audit's value is the two-thirds they didn't.

- **"This looks fine but a low-vision or vestibular user complained."** Reach for **preference and zoom emulation** and the **color-vision emulation**: turn on `prefers-reduced-motion`, push zoom to the reflow point, and simulate color deficiency. These failure classes are invisible at your default settings, which is exactly why they shipped.

---

## Setup that pays rent

The staff move is that *the incident is not the time to add the instrument*. You wire accessibility feedback into the workflow *before* you need it, so problems surface at the cheapest possible moment — a red squiggle in the editor beats a failed CI check beats a QA bug beats a user complaint beats a legal letter, and the cost rises by an order of magnitude at each step. This is the tooling half of building the [governed system](./lessons/L10-governed-accessibility-system.md); the human half (manual AT in the definition of done, accessibility acceptance criteria, design reviews that include keyboard and contrast from the first mock) is what the automation cannot replace.

- **Lint at author time.** Put `eslint-plugin-jsx-a11y` (or the equivalent for your framework) in the editor and the pre-commit path. It catches the trivially-preventable class — an image with no `alt`, an `onClick` on a non-interactive element with no keyboard handler, a bogus ARIA attribute — *as you type*, which is the cheapest catch there is.

- **Assert in unit and component tests.** Wire the axe engine into your test runner (`jest-axe` and the like) so components are asserted accessible in isolation. A component test is where a violation is most attributable and cheapest to fix, because it's pinned to exactly the code that caused it.

- **Gate in CI, honestly.** Run axe in end-to-end tests (`@axe-core/playwright` and equivalents) against real rendered flows, and make it a *gate* — but scope it and set the bar so people don't route around it. Pair it with a **standing manual-AT step in the definition of done**, because a green CI that only runs automation is precisely the trap that lets a team believe a Lighthouse-100 page is shippable.

- **Instrument the component library.** If you have a design system, add the accessibility addon to its component workbench (e.g. the Storybook a11y addon) so every documented pattern is checked at the source. Fixing `<Dialog>` once — focus trap, return-focus, ARIA — and governing it means every downstream developer gets accessibility for free, which is the whole point of the [governed system](./lessons/L10-governed-accessibility-system.md): make shipping accessible UI *easier* than shipping inaccessible UI.

- **Have the manual toolchain installed and rehearsed.** Know which screen reader you'll reach for on each OS, have it installed *now*, and have run at least one real flow with it — so when a bug demands "hear it," you're testing the interface, not fighting an unfamiliar tool.

---

## See also

- [Debugging at Staff Level](./debug.md) — the playbook for when accessibility breaks in ways these instruments only hint at
- [Concepts ladder](./concepts.md) — the 10-rung route these tools serve
- [Dictionary](./dictionary.md) — every term used above, defined
- [Design systems](../design-systems/_index.md) — where accessible-by-default patterns live so the tools have less to catch
- [Interface craft](../interface-craft/_index.md) — the broader craft of building interfaces humans operate
- [Web performance](../web-performance/_index.md) — Lighthouse's other half, and why the audit number is triage not truth
