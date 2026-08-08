# CSS: Debugging at Staff Level

> CSS bugs are almost never "the browser is broken" — they're a rule you can't see winning, a container you didn't declare, or a layout change you animated the expensive way. Staff-level debugging is knowing which of those it is in the first two minutes, and looking at the machine's own account instead of guessing.

The trap in CSS debugging is that the failure is *visible* — the box is the wrong size, the color is off, the animation stutters — so the instinct is to fix the *pixels* by adding declarations until they move. That's how `!important` metastasizes and how stylesheets rot into unmaintainable override wars. The staff move is the opposite: treat the visible symptom as a *reading*, ask what invisible mechanism produced it (cascade, containment, containing block, compositor layer), and go observe that mechanism directly with the instruments in [tools.md](./tools.md). This guide is the map from symptom to mechanism to cornered bug.

## How this layer fails

CSS has a small number of *characteristic* failure modes. Learn to recognize their signatures and most bugs pre-classify themselves.

- **Cascade losses.** Your rule matches but a more specific one (or a stray ID, or an `!important`, or an unlayered rule outranking your layer) silently overrides it ([L01](./lessons/L01-box-model-flexbox.md), [L03](./lessons/L03-custom-props-theming.md)). Signature: the value is *present* in the Styles pane but struck through.
- **Sizing surprises.** The element is a different size than its declared `width`/`height` because of `box-sizing`, margin collapse, a flex-shrink, or a grid track blown out by an intrinsic-width child ([L01](./lessons/L01-box-model-flexbox.md), [L02](./lessons/L02-grid-layout.md)). Signature: the cascade is clean but the geometry is wrong.
- **Containment failures.** A container query doesn't fire because `container-type` was never declared; a `%` height collapses because no ancestor has a resolved height; a `position: absolute` element anchors to the wrong box ([L04](./lessons/L04-container-queries.md), [L08](./lessons/L08-rendering-jank-lab.md)). Signature: the rule is correct but its *context* was never established.
- **Stacking / z-index defeat.** A child with `z-index: 9999` still renders under a sibling because it's trapped in a parent stacking context whose own z-index is lower ([L08](./lessons/L08-rendering-jank-lab.md)). Signature: an absurdly high z-index that "does nothing."
- **Rendering jank.** Animation stutters or scrolling repaints the world because you animated a layout/paint property instead of `transform`/`opacity`, or interleaved layout reads and writes ([L05](./lessons/L05-flip-list-animation.md), [L08](./lessons/L08-rendering-jank-lab.md)). Signature: Layout/Paint entries appearing every frame in the Performance panel.
- **Token-chain breaks.** A reskin updates everything except one component, because that component referenced a *primitive* directly instead of a semantic alias ([L09](./lessons/L09-token-pipeline.md), [L10](./lessons/L10-multi-brand-tokens.md)). Signature: one element stays the old brand's color while everything else changes.
- **Feature-support gaps.** A newer feature (OKLCH, container queries, view transitions) works on your machine and vanishes on an older browser with no error at all ([L04](./lessons/L04-container-queries.md), [L06](./lessons/L06-oklch-color-system.md), [L07](./lessons/L07-view-transitions.md)). Signature: "works for me," broken in the wild, zero console output.

## The triage sequence

The first fifteen minutes are about *classifying* the bug into one of the modes above, cheapest observation first. Order matters because each step rules out an entire category before you spend time inside it.

1. **Read the Console.** CSS rarely throws, but the console catches the adjacent causes — a 404 on a stylesheet or font, a JS error that stopped the code that was supposed to add a class, a CSP block on an inline style. Thirty seconds here saves you from debugging a rule that never loaded. *Why first:* it's the only step that can reveal "the CSS you're staring at isn't the CSS that ran."
2. **Is the value there but struck through, or absent entirely?** Open the Styles pane on the element. If your declaration is *present and struck through*, it's a **cascade loss** — go read the winning selector. If it's *absent*, your selector doesn't match the element at all (typo, wrong element, dynamic class that never applied). *Why second:* this single binary split separates "wrong rule won" from "my rule never entered the fight," and they have completely different fixes.
3. **Is the cascade clean but the geometry wrong?** If the winning value is what you authored yet the box is the wrong size or place, switch to the **Layout pane / grid-flex overlay** — this is a sizing or containment problem, not a cascade one ([L02](./lessons/L02-grid-layout.md), [L04](./lessons/L04-container-queries.md)). *Why third:* only worth entering once you've confirmed the right rule is actually applying; debugging layout while a cascade bug is masking it wastes both investigations.
4. **Is it a motion/paint symptom?** If the complaint is stutter, flicker, or scroll cost rather than a static wrong-ness, skip straight to the **Rendering drawer → Paint Flashing**, then the Performance panel ([L05](./lessons/L05-flip-list-animation.md), [L08](./lessons/L08-rendering-jank-lab.md)). *Why last in triage:* jank has a different toolchain entirely; you don't want to be in the Styles pane for a compositor problem.

The discipline is refusing to skip ahead. Every hour lost to a CSS bug I've watched came from someone editing declarations (step 3 behavior) before doing the strikethrough check (step 2) — fixing geometry when the real problem was a rule that never applied.

## Localizing the fault

The search space in CSS is "which of the hundreds of rules, and which of the dozens of ancestors, is responsible?" Cut it in half with these domain-specific bisections.

- **Binary-search the cascade with the Styles pane checkboxes.** Every matching rule has a toggle. Disable the top half of the winning rules; if the symptom changes, the culprit was in that half. This is faster than reading selectors when the cascade is deep.
- **Walk *up* the DOM for containment and stacking bugs.** Stacking-context, containing-block, BFC, and `%`-height failures are almost always caused by an *ancestor*, not the element itself ([L08](./lessons/L08-rendering-jank-lab.md)). Select the element, then click up the ancestor chain in the Elements tree checking each one's Computed values for the trigger: a `transform`/`opacity`/`filter`/`will-change` that created a stacking context, a `position: relative` that stole the containing block, an `overflow` that created a BFC. The offending ancestor is often several levels up and looks innocent.
- **Bisect the stylesheet by disabling whole `@layer`s or files.** For a "something on this page is off but I can't find it" bug, disable an entire cascade layer or a linked stylesheet and see if the symptom clears. That halves the search from "every rule" to "the rules in this bundle."
- **Delete-half in the DOM for layout blowouts.** When a grid or flex container overflows and you can't tell which child, delete half the children in the Elements tree (they restore on refresh). If the overflow persists, it's in the remaining half — usually one intrinsic-width child (a `<pre>`, an image, a long unbroken string) forcing a `minmax(auto, 1fr)` track wider than its share ([L02](./lessons/L02-grid-layout.md)). The fix is `minmax(0, 1fr)`.
- **Bisect a variable chain in the Computed pane.** When a themed value is wrong, expand the property and walk the `var()` chain down tier by tier ([L09](./lessons/L09-token-pipeline.md)). The tier where the value stops matching your intent is the broken link — most commonly a component reaching past the semantic layer to a primitive.

## The hard bugs

These are the nightmares — the ones that eat an afternoon. Each has a signature and a cornering technique.

### The stray ID that beats your whole design system

A single `#header` selector somewhere out-ranks every well-organized class you wrote, and it only bites on the one page that includes that legacy stylesheet ([L01](./lessons/L01-box-model-flexbox.md)). **Corner it:** find your declaration struck through in the Styles pane, read the winning selector's specificity tuple. The fix is structural, not `!important` — either lower the ID rule's power (rewrite it as a class or `:where(#header)` which zeroes its specificity) or, better, move your intended winner into a higher `@layer` so layer order decides instead of specificity ([L03](./lessons/L03-custom-props-theming.md)). The lasting fix is keeping specificity flat everywhere so no single selector can dominate.

### The z-index that does nothing

You set `z-index: 99999` and the element still hides behind a sibling. The number is a red herring: the element is trapped inside a parent **stacking context** (created by the parent's `opacity < 1`, `transform`, `filter`, `will-change`, or `position: fixed`), and it can only compete *within* that context ([L08](./lessons/L08-rendering-jank-lab.md)). **Corner it:** walk *up* the ancestor chain in Computed looking for a stacking-context trigger; the parent whose own z-index is too low is your bug. Fix by raising the *parent's* z-index, or by not creating the trapping context in the first place (use `isolation: isolate` deliberately where you *want* a context, and remove the accidental `transform`/`opacity` that made an unwanted one).

### The tooltip in the wrong place

An absolutely-positioned element anchors to the wrong box because its **containing block** is the nearest positioned ancestor, and an unnoticed `position: relative` several levels up silently captured it ([L08](./lessons/L08-rendering-jank-lab.md)). **Corner it:** from the element, walk up until you find the first ancestor with `position` other than `static` — that's what `top`/`left` resolve against. Either move the `position: relative` to the intended anchor, or remove the accidental one. This is one of the most common "it works in this component, breaks when nested" bugs.

### The animation that stutters only sometimes

A list reorder or transition is buttery on your machine and janky on a phone, because it's secretly animating a layout property (`top`, `left`, `width`, `height`) instead of `transform` ([L05](./lessons/L05-flip-list-animation.md)), or a loop is interleaving layout reads and writes ([L08](./lessons/L08-rendering-jank-lab.md)). **Corner it:** record the Performance panel during the animation. Layout/Paint entries appearing on *every* frame is the smoking gun — a compositor-only animation shows only Composite work. For the reorder specifically, this is what FLIP exists to fix: animate the `transform` delta, not the real geometry. For the read/write loop, the panel flags forced synchronous layout directly; batch all reads before all writes.

### The reskin that breaks in exactly one place

You swap the brand's primitive values and the whole app re-themes — except one button that stays the old color ([L09](./lessons/L09-token-pipeline.md), [L10](./lessons/L10-multi-brand-tokens.md)). **Corner it:** select the offending element, expand its `background` (or whatever's stale) in the Computed pane, and walk the `var()` chain. It will terminate at a *primitive* token instead of passing through a semantic alias — the component violated the "never reference a primitive directly" rule, so the swap never reached it. Fix the reference; the structural prevention is a lint/review rule that forbids primitive references in component code.

### The feature that vanishes in the wild

OKLCH colors, container queries, or view transitions work perfectly for you and silently do nothing for a user on an older browser — with no console error, because unsupported CSS is simply ignored ([L04](./lessons/L04-container-queries.md), [L06](./lessons/L06-oklch-color-system.md), [L07](./lessons/L07-view-transitions.md)). **Corner it:** you can't reproduce it in your modern browser, so you reason about support (caniuse) and test the fallback branch by toggling the enhancement off in the Styles pane. The fix is authoring `@supports` fallbacks up front and, for view transitions, feature-detecting `startViewTransition` and running the same DOM-mutation callback unwrapped where it's absent.

## False trails

Symptoms in CSS that reliably send people at the *wrong* cause:

- **"It's a z-index bug" is usually a stacking-context bug.** People add more nines. The real cause is an ancestor's context trapping the element ([L08](./lessons/L08-rendering-jank-lab.md)). More nines never help across a context boundary.
- **"The width is wrong so `width` is wrong."** Often the `width` rule is winning perfectly and the culprit is `box-sizing`, a collapsed margin adding phantom space, a flex-shrink, or a grid track — a *sizing* mechanism, not a cascade one ([L01](./lessons/L01-box-model-flexbox.md), [L02](./lessons/L02-grid-layout.md)). Debugging the declaration wastes time; check the Layout pane.
- **"Extra space between elements = padding/margin I forgot."** Between block siblings it's frequently **margin collapse** producing the *larger* of two margins, which people try to fix by adding margin (making it worse) instead of removing one side or switching the parent to flex/grid where margins don't collapse ([L01](./lessons/L01-box-model-flexbox.md)).
- **"The container query is broken."** The query is fine; `container-type` was never declared on the ancestor, or you're trying to query a container from a sibling/ancestor instead of a descendant ([L04](./lessons/L04-container-queries.md)). Container queries only flow downward.
- **"`!important` will fix the override."** It suppresses the symptom and creates a worse one — now *nothing* can override that rule without another `!important`, and you've started an arms race ([L03](./lessons/L03-custom-props-theming.md)). The real fix is almost always specificity discipline or `@layer` ordering.
- **"The animation is slow so the CSS is heavy."** Frequently the cost is *Scripting*, not style — a runtime CSS-in-JS library injecting `<style>` tags on every render ([L08](./lessons/L08-rendering-jank-lab.md)). The Performance panel's purple/yellow segments, not the stylesheet size, tell the truth.

## When to stop debugging

Root-causing is a luxury of a stable page. When a CSS bug is *actively degrading* production — a broken layout hiding the checkout button, a reskin that shipped one unreadable component, an animation pinning a low-end device at 100% CPU — the staff move is to **stabilize first and root-cause after**, because the cost of the outage exceeds the value of the immediate explanation.

The judgment call: if the bug is cosmetic and contained (a slightly-off shadow, a spacing nit), keep root-causing — there's no fire. If it blocks a user action, corrupts the visual system broadly, or you've spent more time hunting than a rollback would take, stop and mitigate. Concretely, mitigation for CSS usually means **reverting the offending stylesheet/token change** (the fastest, since CSS deploys are typically static assets you can roll back independently of app code), or shipping a **narrow, explicit override** in a high `@layer` that visibly patches the symptom — ugly, commented as temporary, but restoring function.

**Preserve evidence while you stabilize.** Before you roll back, capture what you'll need to root-cause afterward: screenshot the broken state across the browsers/viewports where it reproduces; save the failing element's Styles and Computed panes (or a full DevTools capture); note the exact deploy/commit that introduced it; if it's a token break, save the resolved `var()` chain that terminated wrong. A rollback that leaves you unable to reproduce the bug in staging has traded an outage for a mystery. The staff engineer stabilizes the user's experience *and* keeps the trail warm — mitigate the symptom, preserve the reading, then find the mechanism on your own schedule.

## See also

- [tools.md](./tools.md) — the instrument panel these techniques drive
- [high-level-lesson.md](./high-level-lesson.md) — the 10-level CSS ladder and shared vocabulary (this guide's concept spine; there is no separate `concepts.md`)
- [documentation.md](./documentation.md) — the condensed reference
- Sibling guides: [../web-performance/_index.md](../web-performance/_index.md) · [../browser-rendering-pipeline/_index.md](../browser-rendering-pipeline/_index.md) · [../debugging/_index.md](../debugging/_index.md) · [../design-systems/_index.md](../design-systems/_index.md)
