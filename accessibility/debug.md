# Accessibility: Debugging at Staff Level — The Playbook

> Accessibility bugs are bugs in an interface you cannot see — they live in the accessibility tree, the focus graph, and the audio stream, so the entire skill is making the invisible failure visible fast, then cornering it in the layer where it actually lives.

Debugging accessibility is unusual because the "output" you're debugging is not on your screen. A normal frontend bug shows itself in the pixels; an accessibility bug shows itself only when you render the *alternate reality* — the linearized announcement, the tab-stop graph, the reflowed zoom. So the meta-skill is discipline about *which reality* a symptom lives in, because chasing an audio symptom (wrong announcement) through the pixels (CSS, layout) is how hours evaporate. This playbook assumes you've internalized the [concepts ladder](./concepts.md) and can drive the [instruments](./tools.md); it's about the *judgment* — where these systems characteristically break, what order to look, and when to stop root-causing and stabilize.

---

## How this layer fails — a taxonomy

Accessibility failures cluster into a handful of characteristic shapes. Naming them is half the debugging, because the shape tells you which instrument and which layer to go to.

- **The empty floor plan.** A control built from `<div onclick>` instead of a native element: no role, no name, not focusable, no keyboard activation. It looks and clicks fine; to AT it's invisible or inert. The most common failure in the whole discipline, and the root cause hiding under a dozen downstream symptoms.

- **The broken promise.** ARIA that *announces* a capability the code never *delivers*. `role="button"` on something with no keyboard handler and no `tabindex`; `aria-checked` that never updates; `role="tablist"` with no arrow-key navigation. ARIA changes only what's said, never what happens — so every role is a promise of behavior, and a broken promise is *worse* than plain markup because the user is now told a lie.

- **The desynced state.** `aria-expanded="false"` on a menu that's visibly open; `aria-selected` stuck on the wrong tab; `aria-invalid` that lingers after the field was fixed. The visual state and the exposed state drift apart, so the screen-reader user's model of the page is silently wrong.

- **The lost focus.** Focus vanishes (an element was removed while focused, dumping the user to the top of the document), gets **trapped** with no escape, leaps somewhere invisible, or — the classic — has no visible ring at all (`outline: none` with nothing restored). Any action that mutates the DOM is a suspect: dialog open/close, row deletion, route change, async content swap.

- **The silent change.** Something happened — an async error, a search result count, a success toast, a validation failure — and *nothing was announced* because there was no live region, or the live region was populated before AT was listening, or its politeness was wrong. The interface changed and the by-ear user never learned.

- **The correct-but-useless name.** Every automated tool passes: the name is computed, non-empty, spec-valid. It's just *meaningless* — "button," "link," "image," "$icon-name" — so the user hears words that don't tell them what the control does. Passes ≠ works.

- **The scrambled order.** Reading order or tab order that doesn't match the visual/logical flow, usually because CSS (flex/grid `order`, absolute positioning) rearranged the visual layer while the DOM order — which AT and Tab follow — stayed put.

- **The matrix-specific ghost.** Works perfectly in your screen reader, broken in another. An ARIA pattern the spec blesses that one AT/browser pairing implements differently. Real, maddening, and the reason native semantics are the safe default.

---

## The triage sequence — the first fifteen minutes

Order matters here more than in most debugging, because these failure layers *stack*: a keyboard failure makes a screen-reader test meaningless, and a wrong computed name makes an "unhelpful announcement" report a red herring. Work bottom-up through the stack the user actually experiences.

1. **Reproduce in the right reality first.** Before touching code, reproduce the bug in the medium it lives in. Announcement bug → put on the screen reader and hear it. Operation bug → unplug the mouse and feel it. Visual/contrast/zoom bug → set the emulation. This sounds obvious and is the most-skipped step: people debug audio bugs by staring at markup. Reproduce it the way the user hit it, or you're guessing.

2. **Read the accessibility tree.** Select the offending element in the DevTools Accessibility pane and read its *actual* computed role, name, and states. This one look collapses the huge ambiguity between "the markup is wrong," "the name computed from an unexpected source," and "the state is desynced." You stop theorizing about what *should* be produced and read what *was*. This is your first, cheapest, highest-information move.

3. **Confirm keyboard operability.** Tab to the thing. Can you reach it? Activate it? Is the focus ring visible? Is focus trapped or lost? Because keyboard is the substrate screen readers ride, a keyboard failure is almost always the *real* bug under a reported "screen reader can't use it" — fix the substrate before you chase the audio.

4. **Only now, judge the announcement.** With role/name/state confirmed correct and keyboard confirmed working, listen critically: is the name *meaningful*, did the change *announce*, is the order sane? By reaching this step last, you've eliminated the layers underneath, so an announcement complaint that survives to here is a *genuine* announcement bug, not a shadow of a broken name or a dead control.

The why of the order: each step removes a whole class of false explanation for the next. Skipping to step 4 is how you "fix" an announcement five times and never touch the empty floor plan underneath.

---

## Localizing the fault — cutting the search space

- **Bisect the tree, not the file.** The accessibility tree is a tree; binary-search it. Is the whole region wrong or one node? Select the container, then a child, then a grandchild in the Accessibility pane until the role/name/state goes from right to wrong. The node where it flips is your fault site — far faster than reading source top to bottom.

- **Native-swap bisection.** Suspect a custom control? *Temporarily replace it with the native element* it's imitating (`<div role="button">` → real `<button>`) and see if the symptom vanishes. If it does, the bug is in everything you rebuilt by hand to replace native semantics — and you've just proven the [empty-floor-plan](./lessons/L01-accessibility-tree-semantic-html.md) diagnosis instead of suspecting it.

- **Strip the ARIA.** For a mis-announcing element, *remove all ARIA* and read the tree again. If the native baseline is correct, your ARIA is the culprit and you re-add it one attribute at a time, checking the announcement after each — isolating exactly which attribute broke the promise. "No ARIA is better than bad ARIA" is also a *debugging* tactic, not just a design rule.

- **Automated-vs-manual delta.** Run axe, then test manually, and *diff the two*. Anything axe reports is machine-findable and usually mechanical to fix. Anything you found by ear that axe *didn't* — the useless name, the scrambled order, the un-announced change — is in the two-thirds automation is blind to, and tells you where the *real* review effort belongs. The gap itself is a localization signal.

- **DOM-order vs visual-order split.** For scrambled reading/tab order, view the page with CSS layout in mind and ask "does DOM order match visual order?" When they disagree, a CSS reordering (flex/grid `order`, absolute positioning) is rearranging pixels while AT and Tab follow the source — so the fix is in the DOM structure, not more `tabindex` band-aids.

- **Halve the matrix.** For a bug that appears in one AT/browser pairing, hold one variable and swap the other: same browser, different screen reader, then same screen reader, different browser. Which swap makes it disappear tells you whether you're looking at a browser bug, an AT bug, or a genuine ARIA-support gap — and therefore whether to work around it or report it upstream.

---

## The hard bugs

The nightmares of this domain — the ones that eat days — are almost all about *timing*, *state synchronization*, or the *matrix*. Here's how a staff engineer corners each.

- **The live region that never speaks.** You added `aria-live`, the change happens, silence. The corner: live regions announce *changes to content inside a region that already existed when AT started watching*. If you *create* the region and populate it in the same tick, there was nothing to observe changing. The fix pattern is a **stable, empty live region present in the DOM up front**, into which you later write the message — and you debug it by confirming the region existed *before* the update, not by fiddling with politeness. (See [screen-reader testing](./lessons/L08-screen-reader-testing.md).)

- **The focus that lands in the void.** A dialog closes, or a row is deleted, and focus silently returns to `<body>` — the user is teleported to the top of the page with no idea where they are. This is a heisenbug to the sighted developer because *the pixels look fine*; you only feel it by Tabbing after the action. The corner: treat every DOM mutation as owning a focus decision, and after any close/delete/swap, deliberately ask "where is focus now?" and move it somewhere sane (the trigger, the next row, a heading). (See [focus management](./lessons/L07-focus-management-widgets.md).)

- **The desync race.** State and `aria-*` drift because they're updated by different code paths or the ARIA update lost a race with a re-render. Symptom: intermittent, "sometimes announces expanded when collapsed." The corner: make the ARIA state a *derived function of the single source of truth*, not a second variable you hand-maintain — so it cannot drift by construction. Chasing the specific race is whack-a-mole; removing the second source of truth kills the whole class.

- **The mode-switch ambush.** Your custom widget works until the screen reader silently flips between browse/virtual and focus/forms mode, and suddenly keystrokes you expected are swallowed (or ones you didn't are passed through). Prod-only-feeling because it depends on AT internals invisible in DevTools. The corner: understand that certain roles *pull* AT into forms mode expecting you to supply that mode's keyboard model — so either honor the [ARIA Authoring Practices](./lessons/L07-focus-management-widgets.md) pattern for that role completely, or don't claim the role. The mode flip is a *consequence* of a role you set; find the role, honor its full contract.

- **The matrix-only ghost.** Green everywhere you test, a bug report from a pairing you don't run. The corner: reproduce on the *actual* pairing (or the closest you can stand up), then apply matrix-halving to classify it. Resist "fixing" it by piling on more ARIA — that usually breaks the pairings that *were* working. The durable fix is retreating toward native semantics, the most reliably supported layer across the whole [interoperability matrix](./lessons/L09-motion-preferences-cross-at.md).

---

## False trails — symptoms that point at the wrong cause

- **"axe is green, so it's accessible."** The single most expensive false trail. Green means no *machine-provable* violations; it is silent on meaning, order, announcement timing, and keyboard *quality*. A page can score a perfect Lighthouse 100 and be unusable by ear. Green axe is a floor you cleared, not a finish line — never let it end the investigation.

- **"The screen reader says the wrong name — must be the ARIA."** Often the name computed from a source you forgot: visible text won over your `aria-label`, or an `aria-labelledby` pointed at a stale/duplicate id and fell through to empty. Read the *name source* in the accessibility tree before you touch ARIA; the fix is frequently in a completely different attribute than the one you're staring at.

- **"Tab order is wrong — I'll add `tabindex` to fix it."** Positive `tabindex` almost always makes it *worse*, creating a parallel order that fights the DOM and rots on the next change. The real cause is nearly always a DOM order that doesn't match visual order (CSS reordering) — fix the source order, don't paper over it with `tabindex`.

- **"It's broken in one screen reader, so my code is broken."** Maybe — but it might be that AT/browser pairing's own ARIA-support gap. Halve the matrix before you "fix" code that's actually correct; a spec-valid pattern with a known support hole in one engine is a *robustness* decision, not necessarily a code bug.

- **"The animation is the accessibility problem, so I'll delete it."** Deleting motion under `prefers-reduced-motion` but leaving a dead gap can *remove information the motion carried* (that something loaded, moved, succeeded). The real requirement is to *convey the same information without the motion*, not to strip it and leave nothing.

- **"No error announced, so the live region is broken."** Frequently the live region is fine and the real problem is *timing* — you populated it before it existed in the DOM, or in the same tick, so there was no observed change. Check region lifecycle before you rewrite the region.

---

## When to stop debugging — mitigate first, preserve evidence

Accessibility bugs sit on a spectrum, and a staff engineer reads which end they're on before deciding whether to keep root-causing. Most accessibility defects are *not* live outages — they're barriers that have, unfortunately, often been present for a while — so the usual urgency calculus differs from a downed service. But two situations flip you into stabilize-first mode:

- **When you're actively *shipping* the regression.** If a deploy just made a critical flow (sign-up, checkout, the thing that pays rent) unusable by keyboard or AT, you are now *introducing* a barrier under a legal and procurement obligation. Roll back or feature-flag off the change *first*, restore the previously-working experience, and root-cause on your own time. Don't hold a barrier live for users to "understand it fully" — the accessible-yesterday state is the safe harbor.

- **When the barrier is total and a partial mitigation exists.** If a widget is completely inoperable by keyboard, a *degraded but operable* fallback (revealing a plain native control, a "switch to accessible view," even temporarily swapping the custom widget for its native equivalent) beats a perfect fix that ships next sprint — because a user blocked *today* cannot wait for your elegant solution. Mitigate the total block, then engineer the real fix.

**Preserving evidence while you stabilize.** The rollback erases the broken state from prod, so capture it *before* you revert: record what the accessibility tree showed (role/name/state of the failing node), capture the screen-reader speech output or a narrated recording of the failing flow, save the exact AT+browser+OS pairing it reproduced on, and note the keyboard steps to trigger it. Accessibility repros are pairing-dependent and easy to lose — "it was broken in NVDA+Firefox on this build" is the difference between reproducing it in a test harness later and never seeing it again. File it against the specific WCAG success criterion and the affected user group (see [POUR and the standard](./lessons/L02-pour-and-wcag.md)) so the fix lands with a testable acceptance criterion rather than a vague memory.

The staff judgment underneath all of this: root-causing is a means, not the goal. The goal is that a real human can operate the interface. If stabilizing gets a blocked user unblocked *now* while you preserve enough to fix it *right* later, that's not giving up on the debug — that's doing the job in the correct order.

---

## See also

- [Tools](./tools.md) — the instruments this playbook drives
- [Concepts ladder](./concepts.md) — the 10-rung route these failures map onto
- [L07: focus management and composite widgets](./lessons/L07-focus-management-widgets.md) — where the focus and mode-switch nightmares live
- [L08: screen-reader experience and testing](./lessons/L08-screen-reader-testing.md) — hearing the bugs the tools can't
- [Debugging](../debugging/_index.md) — the general discipline this specializes
- [Design systems](../design-systems/_index.md) — where fixing a pattern once prevents the whole bug class
