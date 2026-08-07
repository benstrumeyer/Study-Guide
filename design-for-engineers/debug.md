# Design for Engineers: Debugging at Staff Level

> The staff-level playbook for when the build doesn't match the design — a taxonomy of how design-to-code fails, the ordered first moves that localize the fault fast, the classic nightmare bugs of this seam, and the judgment to stabilize before you've finished root-causing.

"Debugging" in this domain rarely means a stack trace. It means a build that *looks wrong* — off, cheap, not-the-design, broken at a width, dead on the keyboard — and the discipline of turning that vague verdict into a specific, located, fixable defect. The doctrine underneath all of it is the one from [./concepts.md](./concepts.md): good UI is a small number of decisions applied consistently, so almost every "design bug" is a decision that drifted, an omitted decision, or the right decision expressed with the wrong primitive. The instruments you'll reach for are in [./tools.md](./tools.md); this guide is about the *method*.

## How this layer fails

The characteristic failure modes of the design-to-code seam, named specifically:

- **Value drift (the near-miss).** A gap is 15px where the scale says 16, a color is `#5a5a5a` where the token says `#5b5b5b`, a title is one step off the type scale. No single miss is visible; twenty of them aggregate into "this just isn't the design." This is the most common failure and the hardest to *see*, because the eye reliably misses sub-perceptual drift.
- **Off-scale values.** Not a near-miss on the right scale but a value from *no* scale — an arbitrary 13px margin, a one-off gray, a random 22px font. Reads as amateur even when nothing is "wrong," because the absence of a shared vocabulary is itself the defect.
- **Wrong-primitive layout.** The geometry looks right on the static content you tested, because you nudged it into place with magic margins or absolute positioning instead of expressing the designer's flex/grid intent. It collapses the instant content changes length or the viewport resizes — a latent bug disguised as a correct build.
- **The missing state.** The mock showed default; you built default. Empty, loading, error, disabled, selected, overflow, long-string, second-locale — each absent state is a bug that ships because the spec was silent, not because you made a mistake you could see.
- **Broken-breakpoint drift.** Pixel-perfect at the width the mock was designed at, visibly wrong at the widths it wasn't. "Looks fine on my machine" is this bug's native habitat.
- **The token leak.** A raw literal survived in component code, so the theming guarantee is quietly false — everything works until the re-skin or dark mode, when one element refuses to change and you're hunting a hardcoded hex.
- **The faithful-wrong token.** A semantic token aliases the wrong primitive, so a mistake is propagated with perfect discipline to every component that consumes the role. The build is *consistent* and *wrong* at the same time — the hardest wrongness to spot because consistency reads as intent.
- **Accessibility-floor failures.** Keyboard-inoperable controls, invisible focus (the reset killed the default and nothing replaced it), insufficient contrast, unlabeled inputs, missing focus management. Invisible to a mouse-using sighted developer glancing at the happy path — which is exactly who signed off on it.
- **Environment-dependent rendering.** A font that never loaded and fell back, shifting every metric; a `box-sizing` surprise; subpixel rounding; anti-aliasing differences across OS/browser. The value in your source is right; the value that rendered is not.

## The triage sequence — the first fifteen minutes

Order matters because each step either localizes the fault or rules out a whole class, cheapest and most-decisive first.

1. **Establish the two ground truths, side by side.** Open the *spec* (Inspect: what should render) and the *build* (DevTools Computed: what did render) for the same element. Most "it looks off" reports die here in thirty seconds: your source says 16, the computed value says something else, and now you have a concrete drift instead of a vibe. Do this *before* touching any value — tweaking by feel just trades one near-miss for another.

2. **Overlay against the mock.** Convert "off" into a *ranked* list. The eye can't be trusted for small drift, so put the build and mock in the same coordinate space and let the difference be visible. You now have a punch list ordered by visibility, not a mystery. This also immediately separates value-drift bugs from *missing-content* bugs (a state or element that isn't there at all).

3. **Resize and step the breakpoints.** Before you chase a pixel, confirm the bug isn't a broken-breakpoint or wrong-primitive failure. Drag the width; if the layout holds at design width but collapses narrow, you're not debugging a value — you're debugging the layout primitive, and no amount of margin-tweaking fixes it.

4. **Exercise the states.** Tab through it, trigger error, feed it empty and hostile data. If the "bug" is that a state is wrong or absent, you'll find it here, and it's a different class of fix than value drift — often a spec gap to raise, not a code defect to correct.

The *why* of this order: steps 1–2 are the cheapest and resolve the majority of reports (drift). Step 3 catches the class that *looks* like drift but isn't (primitive/reflow), so you don't waste the next hour tweaking values on a layout that's structurally wrong. Step 4 catches the class the spec never described. You go decision → visible-diff → structure → behavior, narrowing from "what value" to "what's structurally wrong" to "what's behaviorally missing."

## Localizing the fault — cutting the search space in half

The design-to-code seam has clean bisection lines; use them instead of scanning.

- **Bisect intent vs. render.** The single most powerful cut: is the value *wrong in your source*, or *right in your source but wrong after the cascade resolved it*? DevTools Computed answers this in one click and halves the problem — either you typed the wrong thing (fix the source) or something overrode/inherited/box-model'd it (walk the cascade up from the winning rule).
- **Bisect literal vs. token.** Is the wrong value hardcoded, or is it a token resolving wrong? If it's a token, is the *primitive* wrong (then it's wrong everywhere — a faithful-wrong bug) or is the *semantic alias* pointing at the wrong primitive (then only this role is wrong)? Following the token graph one hop at a time isolates whether you have a local defect or a system-wide one.
- **Bisect content vs. container.** Does the layout break because of *what's inside* (a long string, many items) or *the box itself* (wrong width behavior, wrong primitive)? Swap in trivial content: if it now looks right, the container is fine and your bug is unhandled content variation. If it's still wrong, the container/primitive is the fault.
- **Bisect self vs. inherited.** Is this element's style its own, or inherited from an ancestor (line-height, font, color, box-sizing cascading down)? Toggle the element's own rules off in DevTools; if the wrong value persists, it's coming from above.
- **Bisect by breakpoint.** If it's right at one width and wrong at another, the bug lives in the rule that changes between them — a media query, a flex-wrap, a min/max — not in the base styles. Binary-search the widths to find where it flips.
- **Bisect by state.** If default is right and error/hover/disabled is wrong, the bug is in the state's styling or its logic, not the base component. Isolate the state in the workbench so you're not reproducing it through the app each time.

## The hard bugs

The classic nightmares of this domain and how a staff engineer corners each.

- **The aggregate near-miss ("it looks cheap but every value checks out").** No single defect is visible, yet the screen reads as not-the-design. Cornering it: stop trusting the eye entirely and pixel-diff or overlay every dimension — spacing, type size, line-height, color, radius — against the spec at the same width. The bug is *distributed* across a dozen sub-perceptual drifts; only measurement surfaces it, and only fixing all of them lifts the aggregate verdict. Chasing "the one wrong thing" fails because there isn't one.

- **The faithful-wrong token.** A semantic token aliases the wrong primitive, so the whole surface is consistently, confidently wrong — and consistency *reads as intent*, so nobody suspects it. Cornering it: when many elements share a drift, suspect the *shared source*, not each element. Follow one wrong element up its token graph to the primitive; if the primitive is wrong, you've found the single edit that fixes hundreds of components. The tell is that the drift is *identical* everywhere — random per-element drift is literals; uniform drift is a shared token.

- **The fallback-font heisenbug.** The intended font never loaded (wrong name, missing weight, network), so a fallback rendered with different metrics — and now your letter-spacing, line-height, and box widths are all subtly off, and it *sometimes* looks right depending on cache and timing. Cornering it: check the Computed font-family for what *actually* rendered versus what you specified; if they differ, every downstream metric bug is one symptom, not many. Reproduce by clearing cache / throttling so the fallback shows deterministically instead of intermittently.

- **The keyboard-dead control that looks perfect.** A clickable `<div>` styled to pixel-perfection: flawless in the overlay, completely broken for anyone not using a mouse — unfocusable, un-activatable by keyboard, unannounced. It passes every *visual* check because the failure is behavioral. Cornering it: the keyboard pass is the only detector — Tab to it; if you can't reach or activate it, no visual fidelity matters. The root cause is almost always the wrong element; the fix is the native element, not a pile of ARIA compensating for its absence.

- **The invisible-focus regression.** A CSS reset (or a `:focus { outline: none }` someone added to kill the "ugly" ring) removed the focus indicator and nothing replaced it. Everything works with a mouse; keyboard users are lost with no visible cursor. Cornering it: tab through and *watch* — if focus moves invisibly, grep the codebase for outline suppression and confirm every interactive element has a visible focus style. It hides because the developer testing it never left the mouse.

- **The breakpoint-only collapse.** Perfect at design width, broken narrow, because the layout used a fixed geometry or the wrong primitive instead of expressing reflow intent. Cornering it: don't debug it at the width where it looks fine. Binary-search the widths to find where it flips, then inspect the rule active at that width — the fix is usually replacing a fixed dimension or absolute position with a flex/grid primitive that reflows, not adding another media-query patch.

## False trails

Symptoms in this domain that reliably point people at the wrong cause:

- **"The color is wrong" → chasing the hex, when the real cause is opacity, a blend, or a wrong-state token.** The literal hex is right; it's rendering over a tinted surface, at reduced opacity, or the hover/disabled token swapped in. Check the *computed, composited* result, not the source hex.
- **"The spacing is off" → adding margin, when the real cause is inherited line-height or box-sizing.** You add margin to fix a gap that's actually vertical rhythm from an inherited line-height, or padding eaten by a box-sizing mismatch. Now it's right here and wrong everywhere else. Measure the computed box before adding anything.
- **"It's broken on mobile" → writing a mobile override, when the real cause is a wrong primitive.** The narrow-width break is a symptom of a layout that never reflowed properly; a mobile-specific patch masks it at one width and it re-breaks at the next. The fix is the primitive, not another breakpoint.
- **"The font looks wrong" → tweaking size/weight, when the intended font never loaded.** You adjust metrics to compensate for a fallback, and it snaps back to wrong the moment the real font loads. Confirm *which font rendered* first.
- **"The designer's value is wrong" → 'correcting' it silently, when it was a deliberate decision.** Not every off-scale value is a mistake; some are intentional. Silently overriding it breaks trust and ships something unapproved. It's a *question to raise*, not a bug to fix on your own — see [./lessons/L08-pushing-back-on-design.md](./lessons/L08-pushing-back-on-design.md).
- **"CI a11y passed, so it's accessible" → shipping a keyboard-dead component.** The auditor catches the machine-detectable slice; a green result is a floor, not a certificate. Operability and announcement quality still need the manual pass.

## When to stop debugging — mitigate first, preserve evidence

Root-causing is not always the priority. The staff judgment is knowing when to *stabilize* and finish the diagnosis later.

- **Stop and revert when the drift is shipping and the cause isn't obvious in minutes.** If a token re-point or a shared-source edit visibly broke a swath of the product, the correct first move is to revert to the known-good state — restore the users' experience, *then* diagnose in a branch. A distributed visual regression across many surfaces is exactly the case where root-causing live costs more than it saves.
- **Mitigate-first when the failure is an accessibility floor breach in production.** An invisible focus or a keyboard-dead control is a real barrier for real users right now; ship the smallest correct fix (restore the focus style, swap to the native element) to lift the floor, and treat the deeper "why did this pass review" as a separate, non-urgent thread.
- **Preserve evidence while you stabilize.** Before you revert, capture what the broken state *was*: a screenshot or pixel-diff of the drift, the computed values that were wrong, the exact token or commit involved, the widths/states where it reproduced. A visual bug is trivially lost — one CSS change and the evidence is gone forever — so snapshot before you fix. If you have visual-regression baselines, the failing diff *is* your evidence; save it.
- **Know the difference between a code defect and a spec gap.** If the "bug" is a missing state or an off-scale value that might be intentional, debugging harder won't resolve it — the answer lives with the designer, not in the cascade. Stop, write the specific question, and route it as a push-back rather than grinding on a problem the code can't answer.

The throughline: the incident is not the time to prove you're clever. It's the time to restore the known-good surface, keep the evidence, and move the real diagnosis somewhere it can't hurt a user. That's the same judgment the tools guide encodes as "set up the gate before you need it" — [./tools.md](./tools.md).

## See also

- [./tools.md](./tools.md) — the instrument panel that catches these failures before a user does
- [./concepts.md](./concepts.md) — the ten-rung ladder; every bug here is a rung concept that drifted
- [../design-systems/_index.md](../design-systems/_index.md) — token architecture behind the leak and faithful-wrong bugs
- [../accessibility/_index.md](../accessibility/_index.md) — the floor behind the keyboard-dead and invisible-focus bugs
- [../debugging/_index.md](../debugging/_index.md) — the general systematic-debugging discipline this specializes for the design seam
