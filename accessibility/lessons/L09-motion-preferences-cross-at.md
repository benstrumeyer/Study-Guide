# Rung 9 — Motion, Preferences, and Robust Cross-AT Design

> **A spec-valid interface can still fail real people**: expert-level accessibility means honoring human variation — vestibular disorders, OS-level preferences, zoom needs, mobile AT — and navigating the messy reality that ARIA support differs across the screen-reader/browser/OS combinations your users actually run.

**Tier:** Expert  ·  **Lesson handle:** A robustness note — the reduced-motion change, the zoom/reflow check result, and one ARIA support risk with its mitigation.

---

## Intuition

Imagine you have just finished building a concert hall. Every seat meets fire code. The acoustics are mathematically ideal. The sightlines pass the architect's checklist. Then opening night arrives and a third of the audience can't read the program because the venue only ordered it in 8-point print, the emergency lighting strobes at a frequency that triggers seizures in people with photosensitivity, and the aisle width — technically legal — is too narrow for any wheelchair made in the last decade.

The hall passed every formal test. It still fails the people inside it.

At rung nine, that is exactly where you are. You understand WCAG success criteria. You can write valid ARIA. You know how to manage focus in a modal. But the people who will use what you build are not reading your spec — they are living inside a body that may have a vestibular disorder that makes large parallax animations nauseating. They are running Windows with High Contrast Mode on because it is the only way their low-contrast visual field becomes legible. They are on a decade-old Android phone using TalkBack and Chrome, not the NVDA-plus-Firefox pairing you tested in QA. And when they zoom to 400% on a 1280-pixel screen, your beautifully responsive layout clips the submit button off the edge of the viewport.

Expert accessibility is not about passing the tests. It is about designing for the full distribution of humans and technology stacks that will arrive at your door — and making choices that degrade gracefully when the environment is not exactly what you assumed.

---

## What's actually happening

### Vestibular disorders and the physics of motion

The vestibular system is the part of the inner ear that tracks spatial orientation. When the brain's balance signal from the ear disagrees with what the eyes report — for example, a large parallax scroll effect moves the screen background at a different rate than the foreground — the mismatch can trigger genuine nausea, dizziness, or migraine. This is not a preference. It is a neurological response to conflicting spatial signals, and it can incapacitate someone for hours after a brief exposure.

The conditions that cause this range from Benign Paroxysmal Positional Vertigo to vestibular migraine to Meniere's disease. They are more common than most developers expect, and they are often invisible — the person looks fine, but a full-viewport slide animation just made their afternoon unbearable.

Motion in interfaces comes in many forms: parallax scrolling, full-viewport transitions that slide or zoom, auto-playing video, infinite-scroll animations, looping CSS animations, decorative spinning or pulsing elements. Any of these that is large-scale and sustained is a potential trigger.

The core principle here is: **motion must never be the only signal that something happened, and non-essential motion must be suppressible.** If the only way a user knows their cart item was added is that a bubble "flies" from the product image to the cart icon in the corner, a user who has disabled motion receives no feedback at all. You needed the motion to carry information; instead, you should have had both the motion for sighted users who enjoy it and a text update, a badge count change, or a status message that conveys the same information without animation.

### prefers-reduced-motion: what it is and how to honor it

`prefers-reduced-motion` is an OS-level preference. The user sets it once in their operating system or browser settings, and the media query fires for every site they visit. As an author you do not need to build a settings panel or a cookie preference; you just need to listen.

In CSS:

```css
@media (prefers-reduced-motion: reduce) {
  /* tame or remove non-essential animation */
}
```

Or, if most of your users prefer animation and only a fraction reduce it, you can write the no-motion case as the default and add motion for those who haven't reduced it:

```css
/* default: no motion */
.slide-in { opacity: 0; }

@media (prefers-reduced-motion: no-preference) {
  .slide-in {
    opacity: 0;
    transform: translateY(1rem);
    transition: opacity 300ms ease, transform 300ms ease;
  }
}

.slide-in.visible { opacity: 1; transform: none; }
```

This second pattern — "motion by exception" — is arguably more robust because it means users who have not touched their OS preference but are still sensitive never accidentally encounter motion.

In JavaScript you can read the preference imperatively:

```js
const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
```

This matters when you are driving animation via JavaScript (GSAP, React Spring, Framer Motion, vanilla requestAnimationFrame loops). The media query alone does not stop JavaScript animations; you have to check and gate them in your code.

**What "reduced" actually means** is worth thinking through carefully. WCAG success criterion 2.3.3 (AAA) asks that motion triggered by interaction can be disabled. The AA bar, backed by criterion 2.3.1, covers flashing at harmful frequencies. But best practice at expert level goes further: honor `prefers-reduced-motion: reduce` by removing or taming every non-essential animation, not just the ones WCAG technically requires.

"Taming" motion rather than removing it entirely is often the right call. A slow, gentle fade conveys the same "something appeared" signal that a fast slide did, without the large-scale spatial displacement that triggers vestibular responses. An instant visibility toggle is often fine for widgets (dropdown menus, accordions). A progress indicator's spinner can be replaced with a static hourglass icon. The test is: does the information the animation was conveying still reach the user?

What counts as essential motion? A video game where the motion is the product is obviously essential. A loading progress bar that shows actual progress (not just spinning decoration) conveys information that is lost if you freeze it. An animation that demonstrates a physical process — how a joint replacement works, how to fold origami — may be load-bearing enough that you should instead provide a text/static-image alternative rather than suppressing the video. These are judgment calls. Document them.

```mermaid
flowchart TD
    A[Animation in the interface] --> B{"Does removing it lose information?"}
    B -->|No, purely decorative| C["Remove or tame under<br/>prefers-reduced-motion: reduce"]
    B -->|Yes| D{"Can the info be shown via<br/>text, badge, or static image?"}
    D -->|Yes| E["Provide non-motion alternative,<br/>then reduce/remove the motion"]
    D -->|No, motion is the content| F["Treat as essential,<br/>keep motion, document why"]
```

*Whether an animation survives `prefers-reduced-motion: reduce` depends on whether its information can travel by another channel.*

### Other OS preferences: contrast, colors, transparency, text size

`prefers-reduced-motion` gets the most attention but it is one of a family of media features that express user preferences set at the OS level.

**`prefers-contrast`** has two values of practical interest: `more` (the user has requested higher contrast, common in Windows accessibility settings) and `less` (lower contrast, sometimes used by users with certain sensory sensitivities). You can adjust color choices in response. Be careful not to fight this preference by overriding it with something that looks "nicer" by your aesthetic standards but reduces the contrast the user specifically requested.

**`forced-colors`** and Windows High Contrast Mode deserve special attention because they actively override most of your color declarations. The OS replaces your palette with a small set of system colors — typically a very high-contrast pairing like bright yellow on black or white on black, with specific semantic roles for link colors, button colors, disabled text, and so on. This mode exists for users whose vision requires very high contrast to distinguish any detail at all.

The thing that breaks most often in forced-colors mode is **backgrounds-as-images used to convey information**. If you use `background-image` to display an icon or a meaningful graphic, that image is stripped in High Contrast Mode. The user sees nothing. Any icon delivered via a CSS background-image with no text alternative effectively vanishes. The fix is to either use an `<img>` with proper `alt`, an inline SVG with `aria-label`, or add a `forced-colors` media query that uses a CSS mask or border to ensure the element remains visible:

```css
@media (forced-colors: active) {
  .icon-button::before {
    /* CSS content icon replacement visible in forced-colors */
    border: 2px solid ButtonText;
  }
}
```

Similarly, custom focus indicators built entirely from `outline: none` plus a colored background change often vanish in High Contrast Mode, leaving users with no visible focus at all. Always ensure your focus styles include at least a contrasting outline that will survive color overrides.

**`prefers-reduced-transparency`** is a media query for users who find translucent or "frosted glass" UI elements visually confusing. Semi-transparent overlays can make text behind them harder to read. When this preference is set, replace semi-transparent surfaces with opaque equivalents.

**OS text size and browser zoom** interact differently than many developers assume, and conflating them creates problems. OS text scaling (set in system accessibility settings) typically adjusts `rem` values without changing the viewport width. Browser zoom (Ctrl/Cmd + plus) scales the entire page, including layout, and effectively narrows the viewport. Both must produce readable, usable interfaces.

```mermaid
flowchart TD
    A["User asks for larger text"] --> B{"OS text scaling<br/>or browser zoom?"}
    B -->|OS text scaling| C["rem values grow,<br/>viewport width unchanged"]
    B -->|Browser zoom| D["Whole page scales,<br/>effective viewport narrows"]
    C --> E["Layout mostly unaffected"]
    D --> F["Fixed-width and absolute-position<br/>elements can overflow or clip"]
```

*The two preferences change different things, so a fix that survives OS text scaling can still fail at 400% browser zoom.*

### Zoom and reflow: the geometry of accessibility

WCAG Success Criterion 1.4.4 (Resize Text, AA) requires that text can be resized up to 200% without loss of content or functionality. WCAG 1.4.10 (Reflow, AA) goes further: content must be presentable without horizontal scrolling or clipping at a viewport width equivalent to 320 CSS pixels (which corresponds roughly to 400% zoom on a 1280px screen).

What actually breaks at high zoom:

**Fixed-width containers.** A `width: 1200px` layout that was fine at 100% zoom becomes a horizontal scroll disaster at 400% zoom because the effective viewport is only 320px wide. Every fixed-pixel width that exceeds the zoomed viewport creates overflow. The fix is relative units: `max-width` in `ch` or `%`, `width: 100%` on containers, flexbox and grid that wrap intelligently.

**Absolute positioning that escapes flow.** Elements positioned with `position: absolute` and fixed `left`/`top` pixel values do not reflow with text zoom. They stay put while everything else moves around them, creating overlaps. Reserve absolute positioning for things that genuinely need to escape flow (tooltips, dropdowns); use it sparingly in body-level layout.

**Clipped text in fixed-height containers.** A card with `height: 120px; overflow: hidden` clips when the user zooms to 200% and the text size doubles. Use `min-height` instead and allow the container to grow.

**Two-dimensional scrolling.** Horizontal scrolling for data tables or code blocks is acceptable (WCAG carves out an exception for content that requires two-dimensional layout). But page-level horizontal scrolling — needing to scroll both directions to read ordinary content — violates 1.4.10.

**Testing zoom** means actually zooming. Set your browser to 200%, then 400%. Resize the window to 320px wide. Scroll through every state of the interface: empty, filled, error, loading. The layouts that break at zoom almost always had some fixed-pixel assumption buried in a component no one thought to test. Finding them requires the manual check.

### Mobile and touch AT: TalkBack and VoiceOver for iOS

Rung 8 covered NVDA and VoiceOver on desktop. Rung 9 adds the mobile AT layer, because a significant and growing share of AT users access the web from phones.

**TalkBack** (Android) and **VoiceOver on iOS** are fundamentally gesture-based. They do not use a keyboard because most phones have no physical keyboard. Instead they use swipe gestures to navigate between elements, double-tap to activate, and various two-finger and three-finger gestures for page navigation, reading speed, and rotor navigation.

Both TalkBack and VoiceOver on mobile read from the accessibility tree, just like their desktop equivalents. The same fundamentals apply: semantic elements, accessible names, live regions for dynamic updates. But the interaction model differences matter for a few specific things.

**Gesture alternatives.** If your interface requires a custom gesture — pinch-to-rotate a map, a multi-finger swipe to dismiss a sheet, a drag-and-drop that requires a path gesture — you must provide a simpler alternative. WCAG Success Criterion 2.5.1 (Pointer Gestures, A) requires that any functionality that uses a multipoint or path-based gesture can also be achieved via a single-pointer mechanism (tap, double-tap, or tap and hold). This is not about AT — it is about motor accessibility generally — but it overlaps heavily with AT gesture alternatives because TalkBack and VoiceOver intercept complex gestures for their own navigation.

**Target sizes.** WCAG 2.5.5 (Target Size, AAA) and the updated 2.5.8 (Target Size Minimum, AA in WCAG 2.2) address touch target dimensions. Small tap targets — icon buttons, close X buttons, inline links in dense text — are consistently the most common cause of motor accessibility failures on mobile. The practical guidance: make interactive targets large enough that a shaking or imprecise finger can reliably activate the intended element without hitting its neighbor. Spacing between targets matters as much as the target itself.

**TalkBack and VoiceOver differ in their ARIA support.** Just as NVDA and JAWS differ in how they handle certain ARIA patterns on desktop, TalkBack (backed by Chrome's accessibility engine on Android) and VoiceOver (backed by WebKit on iOS) handle ARIA properties with sometimes different results. An `aria-live` region that fires reliably in NVDA/Firefox may be delayed or dropped in TalkBack/Chrome. A custom combobox pattern that works perfectly in VoiceOver/Safari may misbehave in TalkBack. This is the mobile dimension of the interoperability matrix.

### The interoperability matrix: why "valid per spec" is not enough

Here is the uncomfortable expert reality: ARIA support across the combinations of screen reader, browser, and operating system is not uniform. It never has been. The specification describes what should happen. The implementations describe what does happen. The gap between those two is non-trivial and shifts with every product update.

The combinations in widest use among AT users have historically clustered around a few dominant pairings: JAWS with Chrome on Windows, NVDA with Firefox or Chrome on Windows, VoiceOver with Safari on macOS, VoiceOver with Safari on iOS, and TalkBack with Chrome on Android. These are not the only pairings, but they represent a large share of real-world usage. Each of these combinations has a slightly different set of supported ARIA features, a different virtual/browse mode behavior, a different set of quirks with live regions, and different behavior with complex widget patterns like comboboxes.

The specific gaps shift over time as screen readers and browsers update. What was broken in NVDA with a certain pattern two years ago may now work. What works in JAWS today may be broken in a future update. **This is why fabricating specific numbers would be dishonest** — a benchmark from any particular point in time becomes stale. What matters is understanding the shape of the problem and knowing how to navigate it.

The shape of the problem:

- **Newer ARIA features take time to percolate.** A role or property added to the ARIA spec may take a year or two before all major AT/browser combinations support it reliably. Treating it as production-safe the week it ships is a mistake.
- **Complex widget patterns have more surface area for divergence.** A `<button>` with an accessible name works correctly everywhere. A custom combobox with `role="combobox"`, `aria-controls`, `aria-activedescendant`, and managed focus has many more moving parts and therefore many more places where a specific AT/browser pair might not implement it identically.
- **VoiceOver on iOS and macOS differ from each other** in subtle ways despite sharing a name. What holds for the desktop may not hold for the mobile version.
- **Browse mode vs. focus mode** behavior differs between NVDA and JAWS, affecting how users navigate your content and which keystrokes are available. A pattern designed specifically around JAWS's virtual cursor behavior may surprise NVDA users.

### Robust, gracefully-degrading design strategy

Given all of this, how do you design for reliability across the matrix without testing every possible combination?

**First: prefer native semantics.** A native `<button>` element does not rely on ARIA to announce itself as a button — the browser's accessibility tree populates its role directly from the element type. A `<div role="button">` requires ARIA processing, focus management, and keyboard event handling to approximate what `<button>` does for free. Native elements have decades of AT support. They are the most battle-tested path. At every design decision point, ask whether a native element can do the job before reaching for ARIA.

**Second: choose well-supported patterns over cutting-edge ones.** The WAI-ARIA Authoring Practices Guide (APG) publishes patterns; not all of them have equal AT support in practice. A disclosure widget (a `<button>` that toggles `aria-expanded` on a sibling region) is simpler and more broadly supported than a full `menubutton` pattern. For navigation that can be implemented as either, the disclosure approach degrades more gracefully. Choose boring, well-supported ARIA over exciting, spec-new ARIA when your user base is broad.

**Third: treat newer ARIA features as progressive enhancement.** If you use a new ARIA property that only some AT handle well, ensure the interface is still operable without that property. The additional information it provides when supported is a bonus. The core function should not depend on it. This is graceful degradation applied to AT support.

```mermaid
flowchart TD
    A["Widget relies on a new<br/>or less-supported ARIA property"] --> B{"Is core function still operable<br/>if AT ignores that property?"}
    B -->|Yes| C["Ship it, property is a bonus<br/>on top of a working baseline"]
    B -->|No| D["Simplify the pattern or add a<br/>fallback before shipping"]
```

*A new ARIA property is safe to ship only when the widget still works for whoever's AT doesn't recognize it.*

**Fourth: test the pairings your users actually run.** If your analytics suggest most of your AT users are on Windows (which is common — a large share of JAWS and NVDA users are there), test more thoroughly on those pairings. If your product is a mobile consumer app, TalkBack and VoiceOver-iOS may deserve the most testing time. Testing two or three real pairings in real browsers reveals the cross-AT gaps that automated tools cannot find. One passing pairing proves nothing about the others.

**Fifth: prefer announcement methods with broad support.** `aria-live="polite"` on a region, updated by changing its text content, is very broadly supported for dynamic announcements. Complex role combinations for live regions (like `role="status"` or `role="alert"`) have more implementation variance. When in doubt, test your chosen approach across at least two AT pairings before shipping.

**Sixth: document ARIA risk explicitly in your component library.** When you use a pattern that has known AT support variability, note it in the component's documentation: "This combobox pattern is known to behave differently in VoiceOver/iOS; test on that pairing before launching." This turns institutional knowledge into something actionable rather than letting it live only in one engineer's head.

---

## The workflow (copy this)

**Goal:** Deliver a robustness note for one motion-heavy or zoom-fragile interface section and one ARIA-driven widget.

1. **Identify your motion inventory.** List every animation in the component or page: CSS transitions, keyframe animations, JavaScript-driven motion, auto-playing video, scroll-triggered effects. Flag each as essential (conveys information that would be lost without it) or decorative (purely aesthetic).

2. **Add the reduced-motion path.** For each decorative animation, write a `prefers-reduced-motion: reduce` media query block that removes or tames it. For animations that carry information, ensure the information is also conveyed through a non-motion means (text, badge count, visible state change, live region announcement). Test by enabling the OS preference (on macOS: System Settings > Accessibility > Display > Reduce Motion; on Windows: Settings > Ease of Access > Display > Show animations in Windows) and walking through every interaction.

3. **Verify reflow at zoom.** Set browser zoom to 200%. Check that no content clips, no text overflows its container, no horizontal scrollbar appears on body content. Then set zoom to 400% and repeat. Note every place a fixed-pixel width or height caused a layout failure. Convert those values to relative units or `min-height` equivalents. Re-check.

4. **Check High Contrast Mode.** On Windows, enable High Contrast (Settings > Ease of Access > High Contrast) or use a browser extension that simulates forced-colors. Walk through your UI. Identify any icon or meaningful graphic delivered via CSS `background-image` that disappears. Identify any focus indicator that vanishes. Fix by adding `forced-colors: active` media query overrides or switching to foreground-color-safe patterns.

5. **Identify your most fragile ARIA pattern.** Pick one complex widget in your interface — combobox, custom menu, carousel with custom controls, date picker. Ask: how many ARIA properties is this pattern relying on for its core function? Which of those are newer or less universally supported? What happens in a AT/browser combination where that property is ignored or misbehaved?

6. **Choose the robust alternative or add a fallback.** Either simplify the ARIA pattern (reduce reliance on newer properties), or document a specific fallback behavior for AT combinations where the pattern is fragile (e.g., ensure the underlying functionality is reachable without the custom widget).

7. **Test across at least two AT pairings.** Walk through the motion changes and the ARIA widget in a second AT/browser pairing beyond the one you normally use. Note any behavioral difference. Decide whether it is a showstopper or an acceptable degradation.

8. **Write the robustness note** (see artifact below).

---

## Produce the artifact

```
ROBUSTNESS NOTE — [Component / Page Name]
Generated: [date]

=== MOTION ===

Motion inventory:
  - [animation name/description]: [essential | decorative]
  - [animation name/description]: [essential | decorative]
  ...

Reduced-motion path added:
  □ Decorative animations removed/tamed under prefers-reduced-motion: reduce
  □ Each decorative animation: information it conveyed is available without motion
      [list any that carry information and how the non-motion channel was provided]
  □ JS-driven animations gated on matchMedia('(prefers-reduced-motion: reduce)')
  □ Tested with OS reduce-motion preference enabled

Essential motion retained:
  [List any animations deemed essential and why — or "none"]

=== ZOOM / REFLOW ===

Checked at 200% zoom:  [ pass / fail ]
  Issues found: [description or "none"]
  Fixes applied: [description or "n/a"]

Checked at 400% zoom (320px effective viewport):  [ pass / fail ]
  Issues found: [description or "none"]
  Fixes applied: [description or "n/a"]

Fixed-pixel values converted to relative units:
  [list specific properties changed, e.g., "card height: 120px → min-height: 7.5rem"]

=== HIGH CONTRAST / FORCED COLORS ===

Tested with forced-colors / High Contrast Mode: [ yes / no ]
  Background-image icons that disappeared: [list or "none"]
  Focus indicators that vanished: [list or "none"]
  Fixes applied: [description or "n/a"]

=== ARIA INTEROPERABILITY ===

Widget under review: [widget name, e.g., "custom combobox in Search field"]
ARIA properties it relies on for core function:
  - [e.g., aria-activedescendant for option focus]
  - [e.g., aria-expanded on the trigger]
  - [e.g., aria-controls linking trigger to listbox]

Known support concern:
  [Specific property or pattern + which AT/browser pairing is known to handle it
   differently, described qualitatively — e.g., "aria-activedescendant on combobox
   has historically behaved inconsistently in VoiceOver/iOS; option focus may not
   be announced as expected."]

Mitigation chosen:
  [ ] Simplified to a more native/less ARIA-dependent pattern: [describe]
  [ ] Added fallback behavior: [describe how core function remains accessible
      if the ARIA feature is ignored]
  [ ] Documented in component library with test note for at-risk pairing
  [ ] Tested in second AT pairing: [which pairing] — result: [pass / degraded / fail]

=== TEST COVERAGE ===

AT pairings tested this sprint:
  1. [Screen reader] + [Browser] + [OS] — [brief result]
  2. [Screen reader] + [Browser] + [OS] — [brief result]

Gaps acknowledged:
  [Pairings not yet tested that are relevant to your user base]
```

---

## Pitfalls

**Pitfall 1: Ignoring prefers-reduced-motion entirely**
The tell: your site has smooth scroll, parallax hero sections, slide-in cards, and a floating cart animation — and none of it changes when the user has reduced motion enabled. You thought "it's just a preference, not a requirement."
Fix: audit every animation on the page. Add `@media (prefers-reduced-motion: reduce)` blocks or write the motion-by-exception pattern from the start. Check it yourself by toggling the OS setting.

**Pitfall 2: Motion as the only feedback signal**
The tell: you added a delightful animation where a product thumbnail "flies" into the shopping cart icon when a user clicks "Add to cart." No aria-live region fires. No badge count updates. No text changes. A user with reduced motion — or a user who blinked — has no idea if the action succeeded.
Fix: decouple the information from the motion. The cart badge should update its count (and its accessible label) regardless of whether the fly-to animation plays. An aria-live region can announce "Item added to cart" without any animation at all.

**Pitfall 3: Fixed pixel values that shatter at zoom**
The tell: your layout looks fine in all your design comps and all your browser screenshots at 100% zoom. At 400% zoom, the login form's password field is half off-screen and the submit button is clipped behind the viewport edge.
Fix: audit every `width`, `height`, and `font-size` set in hard pixels on layout-critical elements. Replace fixed widths with `max-width` in `%` or `ch`. Replace fixed heights with `min-height`. Use `rem` for font sizes. Test at zoom before shipping.

**Pitfall 4: Background-image icons that vanish in forced-colors mode**
The tell: your icon system uses CSS `background-image: url(icon.svg)` for decorative and functional icons alike. In Windows High Contrast Mode, all those icons disappear because forced-colors strips background images. Navigation controls become blank squares.
Fix: deliver icons via `<img>` with `alt`, inline `<svg>` with `aria-label`, or CSS `mask-image` (which can work in forced-colors because the mask shape is applied using the text color, not stripped). Where CSS background icons remain, add a `forced-colors: active` fallback that makes the element shape visible another way.

**Pitfall 5: Tiny touch targets**
The tell: your desktop UI has compact icon buttons — a small close X in the corner of a toast notification, a kebab menu icon that is 16×16 pixels, inline pagination dots that are 8px circles with 4px gaps between them. You designed them for a mouse. On mobile, users are tapping with a finger that covers 40–60 pixels.
Fix: set minimum touch target dimensions. 44×44 CSS pixels is the widely cited floor, but target size includes any transparent padding or margin you add around a visually small element — the invisible tappable area can exceed the visible element. Ensure tight groupings of small controls have enough spacing that tapping one does not hit an adjacent one.

**Pitfall 6: One passing AT pairing declared as "AT tested"**
The tell: your QA process says "tested with screen reader" and the report shows it was tested in VoiceOver/Safari on macOS. That is exactly one of the five or six relevant pairings. Your custom combobox works in that pairing. It fails silently in NVDA/Firefox because `aria-activedescendant` is not triggering option announcements as expected in that combination.
Fix: explicitly name which pairings were tested. Acknowledge the ones that were not. Prioritize a second pairing that is genuinely different from your first — e.g., if you tested VoiceOver/Safari/macOS, also test NVDA or JAWS on Windows. Different screen readers on the same browser often reveal different gaps.

**Pitfall 7: Deploying a bleeding-edge ARIA pattern with no fallback**
The tell: you implement a new ARIA pattern that was just added to the APG. It works beautifully in your local VoiceOver. You ship it. Users on older JAWS versions or NVDA report that the widget is completely inoperable — the new ARIA roles are unrecognized and the fallback behavior is... nothing. The div is not keyboard-focusable at all without the role doing its job.
Fix: treat new ARIA features as progressive enhancement. Ensure the core function of any widget is operable even if the ARIA layer is stripped. For a custom combobox: the input should remain typeable and the listbox options should be reachable by some means, even if the ARIA-enhanced UX does not fully engage. When relying on a newer ARIA feature, note it explicitly and confirm what happens in the at-risk pairings.

---

## Terms used

- **Vestibular disorder** — A condition affecting the inner ear's balance system that can cause nausea, dizziness, or migraine in response to large-scale visual motion, such as parallax scrolling or full-viewport slide transitions.

- **prefers-reduced-motion** — A CSS media feature that reflects an OS-level user preference for less motion. When set to `reduce`, the user has indicated that non-essential animations should be tamed or removed.

- **prefers-contrast** — A CSS media feature reflecting a user's preference for more or less contrast. The `more` value indicates the user wants higher contrast than the default; `less` indicates the opposite.

- **Forced-colors / High Contrast mode** — An OS accessibility mode (most associated with Windows High Contrast Mode) in which the operating system overrides most author-defined colors with a small set of high-contrast system colors. Backgrounds-as-images are stripped; only foreground elements with color values that map to system color keywords remain visible.

- **Zoom / reflow** — Zoom is the browser or OS scaling of the rendered page. Reflow refers to whether content reorganizes into a single-column (or otherwise non-horizontally-scrolling) layout at high zoom levels. WCAG 1.4.10 requires content to reflow at 320 CSS pixel equivalent width without horizontal scrolling.

- **Target size** — The dimensions of an interactive control's tappable/clickable area, including any padding that expands the hit zone beyond the visible element. Small target sizes cause motor accessibility failures, especially on touch interfaces.

- **Gesture alternative** — A simpler interaction mechanism that provides the same function as a complex or multipoint gesture. WCAG 2.5.1 requires that any functionality relying on a multipoint or path-based gesture also have a single-pointer alternative.

- **TalkBack** — Google's built-in screen reader for Android. It is gesture-based, intercepts touch events for navigation (swipe to move between elements, double-tap to activate), and uses the Chromium accessibility engine when paired with Chrome.

- **VoiceOver** — Apple's built-in screen reader, available on macOS (keyboard-driven) and iOS/iPadOS (gesture-driven). VoiceOver/iOS and VoiceOver/macOS share a name but have behavioral differences in ARIA support and gesture interaction.

- **NVDA** — NonVisual Desktop Access, a free open-source Windows screen reader. Commonly tested paired with Firefox or Chrome. Uses a virtual/browse cursor model similar to JAWS.

- **JAWS** — Job Access With Speech, a commercial Windows screen reader with the largest enterprise install base. Paired most commonly with Chrome. Has its own implementation choices that sometimes differ from NVDA.

- **Interoperability matrix** — The set of screen-reader + browser + OS combinations relevant to your user base. ARIA feature support and widget behavior differ across cells of this matrix; testing one cell does not prove another cell works.

- **Graceful degradation** — A design strategy in which a feature is built to work optimally in well-supported environments and to fall back to a less rich but still functional experience in environments with limited support, rather than breaking entirely.

- **Progressive enhancement** — The complement to graceful degradation: start with a minimal baseline that works everywhere, then layer enhanced functionality on top for environments that support it. Applying this to ARIA means ensuring the baseline widget works without the ARIA enhancement.

- **Assistive technology (AT)** — Software or hardware that helps people with disabilities interact with computers. Screen readers, magnification software, switch access, and voice control tools are all AT.

- **ARIA** — Accessible Rich Internet Applications, a set of HTML attributes (roles, states, and properties) that add accessibility semantics to elements that have none natively. Subject to varying support across the interoperability matrix.

- **aria-activedescendant** — An ARIA property on a composite widget's container (such as a listbox or combobox input) that points to the ID of the currently focused option within that container, as an alternative to physically moving DOM focus to each option.

- **WAI-ARIA Authoring Practices Guide (APG)** — W3C-published guidance on building accessible widgets with ARIA, including interaction models and code examples. The patterns described have varying degrees of real-world AT support.

- **Live region** — An element marked with `aria-live` (or a live region role like `role="status"`) that causes screen readers to announce updates to its content without the user explicitly navigating to it. Broadly supported but with behavioral variation across AT pairings.

- **Semantic HTML** — HTML elements used according to their meaning rather than their default visual appearance. Semantic elements (button, nav, h1, label) contribute correct roles to the accessibility tree automatically.

---

## Going deeper

**Read:**
- MDN's documentation on `prefers-reduced-motion` — covers the media query syntax and the values with browser support notes.
- The WCAG Understanding documents for 1.4.4 (Resize Text), 1.4.10 (Reflow), 2.3.3 (Animation from Interactions), and 2.5.1 (Pointer Gestures) — each "Understanding" document explains the intent and gives real-world examples beyond the success criterion text itself.
- The WebAIM Screen Reader User Survey — published periodically, it surveys which AT and browser pairings real users rely on, and which ARIA features they report problems with. Use it to prioritize which cells of the interoperability matrix matter most for your audience.
- Eric Bailey's writing on `prefers-reduced-motion` — concrete, practical, and avoids the trap of treating it as a checkbox.

**Practice:**
- Take a landing page with scroll-triggered animations. Enable reduced motion on your OS and walk through every scroll interaction. Identify what information was carried only by motion and add non-motion equivalents.
- Set your browser to 400% zoom and resize the window to 320px wide. Find the first layout that breaks and trace the offending CSS property. Fix it with a relative unit.
- Enable Windows High Contrast Mode (or a browser DevTools forced-colors simulation) on a component library. Find the first element that disappears or becomes invisible. Fix it.
- Run your most complex ARIA widget in a second AT/browser pairing you do not normally test. Document what is different.

**Bridge to Rung 10:** At rung nine, you know how to make any individual interface robust. The problem is that "any individual interface" becomes "every pull request, every new component, every design handoff" across a team of ten, twenty, or fifty engineers. No expert can personally review every change. Rung 10 is about making the organization itself the accessibility enforcer — encoding these patterns into a design system that prevents the mistakes by default, into CI gates that catch regressions before they ship, and into a definition of done that no ticket can close without accessibility evidence. The skills you built across rungs 1–9 become the specification. Rung 10 is about making them the default.
