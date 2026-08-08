# L06 — Building an Accessible Component from a Spec

> **A mock shows you one moment**: the component exists in time across dozens of states and is used by people the mock never depicted.

**Tier:** Intermediate  ·  **Lesson handle:** Build one interactive component from a default-look-only spec: right native element/semantics, all interaction states with visible focus, keyboard-operable with no mouse, plus a note on contrast/target-size checks and the states the mock omitted.

---

## Intuition

Imagine you're given a photograph of a door. Front-on, good light, freshly painted red. The photographer clearly put care into it.

Now you're asked to build that door.

The photograph tells you the color, the approximate proportions, maybe the style of the handle. But doors do not exist only in front-on good light. They open. They close. They lock. They jam. People who are tall and people who use wheelchairs and people who can't grip well all need to get through the same door. In a fire, someone has to be able to exit even if they've never been to your building before. There are building codes — not because bureaucrats love paperwork but because every door that was ever built to look nice and then failed someone taught us something.

A mock is the photograph. It is the happy path, the default state, the good-light moment. It is not the component.

A component is the behavior across time: before the user touches it, while they are touching it, after something went wrong, while it's loading, while it's disabled, while it's selected. A component is behavior across users: the person mousing, the person on a phone, the person using a keyboard because their motor control doesn't allow a mouse, the person using a screen reader because they can't see the screen. A component is the implicit contract that every one of those users can get through the door.

Most mocks show you one or two states. The designer didn't forget the others out of negligence — mocks are a communication tool, not a specification of all behavior. The designer communicated the visual language and the dominant pattern. You have to derive the rest. That derivation is the bulk of Rung 6.

The great mistake engineers make is treating the one frame they were handed as the complete truth and shipping exactly that: a div that looks like a button, one visual state, no keyboard handling, the focus ring suppressed because it "looked bad," no loading state, no disabled state, a contrast ratio that passes on the designer's laptop in dark mode but fails in daylight on a phone. It looks fine in a demo. It is not fine for a meaningful fraction of the people who will use it.

---

## What's actually happening

### The native element is doing work you don't see

Open a browser, inspect a `<button>`. You got a lot for free.

It is focusable by default. The browser knows to put it in the tab order without any instruction from you. When it receives focus, the browser draws a focus ring. When the user presses Space or Enter on it, it fires a click event. Screen readers announce it as a button. Users who rely on voice control can say "click [button label]" and the browser knows what to do. The operating system's accessibility tree — the separate representation of your UI that assistive technologies traverse — has an entry for it with the right role and label.

None of that comes from your CSS. None of it required a line of JavaScript. It is the accumulated work of decades of browser engineering, operating system accessibility APIs, and assistive technology implementation, all coordinated around the shared contract that a `<button>` means "a thing you can activate."

Now use a `<div>` instead and style it to look the same.

You got nothing. Not in the tab order. No keyboard handler. No role. No announcement. You can recover all of this manually — `tabindex="0"`, `role="button"`, `onKeyDown` catching Enter and Space, `aria-pressed` for toggle states — but you are now maintaining code that reimplements what the browser would have given you for free, and you will miss edge cases. You will forget that Space should not scroll the page when focus is on your fake button. You will forget that the browser's native disabled state removes the element from the tab order and suppresses events automatically. You will get 70% of the way there and ship it, and it will fail someone.

The principle is: use the native element that means the thing you mean. A button activates something. An anchor navigates somewhere (and should have an `href`). An input accepts text. A label associates with its input. These are not style choices — they are semantic contracts that the entire accessibility stack relies on.

### ARIA: supplement, never substitute

ARIA (Accessible Rich Internet Applications) is a set of HTML attributes — roles, states, and properties — that let you communicate meaning to assistive technology where native HTML has no element for it. A modal dialog, a tree widget, a combobox with custom filtering, a live region that announces updates: these are cases where ARIA fills a gap.

The rule that practitioners have learned the hard way: using ARIA does not give you keyboard behavior. `role="button"` on a div tells the screen reader it is a button. It does not make the div focusable, and it does not make Space and Enter activate it. You have to wire that yourself. The native `<button>` wires it for you.

The right mental model is: native HTML first, ARIA only where native falls short. The moment you reach for ARIA to describe something a native element would have described, stop and ask whether you should just use the native element.

There are real ARIA use cases in component work. You might use `aria-expanded` on a button that toggles a disclosure widget, because HTML has no native `expanded` state. You might use `aria-describedby` to link an input to its helper text. You might use `aria-live` on a status region that should be read aloud when it updates. These are legitimate gaps. What is not legitimate is using `role="button"` on a div to avoid the "unstyled button" CSS overhead of resetting browser defaults.

A disclosure button using the native element plus the one ARIA attribute HTML has no equivalent for:

```html
<button type="button" aria-expanded="false" aria-controls="filters-panel" onclick="toggleFilters(this)">
  Filters
</button>
```

```js
function toggleFilters(btn) {
  const expanded = btn.getAttribute('aria-expanded') === 'true';
  btn.setAttribute('aria-expanded', String(!expanded));
  document.getElementById('filters-panel').hidden = expanded;
}
```

### Every state the mock didn't show

A spec for a button showed you: default. Maybe hover. Possibly disabled. Here is the full state surface of almost any interactive control:

**Default / rest.** The control at rest, not interacted with. This is what the mock showed you.

**Hover.** The mouse is over the control. Usually a subtle background shift or cursor change. Gives the user confirmation that this is interactive.

**Focus.** The keyboard focus ring. This is the most commonly broken state. It is legally required for accessibility in many jurisdictions and a practical necessity for any keyboard user. It must be visible. "Visible" means visually distinct in a way that communicates focus unambiguously — not a 1px outline in a color that barely differs from the background. The focus state the browser draws by default is often fine; the mistake is suppressing it with `outline: none` or `outline: 0` with no replacement.

**Active / pressed.** The instant the user is activating the control — mousedown, or during the keypress. A brief visual depression or darkening. Signals the interaction was received.

**Disabled.** The control exists but cannot be interacted with. In HTML, the `disabled` attribute on a native form element removes it from the tab order automatically and suppresses all events. Visually, the convention is reduced opacity or a subdued color. Semantically, a disabled button should not receive focus by tab (the browser handles this for native elements). A common mistake is using a class-based "disabled" on a div-based control that is still fully interactive to assistive technology.

**Loading.** The action was triggered and is in progress. The control often becomes temporarily non-interactive. The user needs feedback that something is happening. This is usually a spinner within the control, a change in label, or both. The accessible name should update (or an `aria-live` region should announce the state) so keyboard and screen reader users know the action was received.

**Error.** Something went wrong. The control (or a nearby message) needs to communicate what happened and what the user can do. For form inputs, this means the error message is programmatically associated with the input — typically via `aria-describedby` — so a screen reader user hears the error without having to hunt for it.

**Selected / checked / pressed (toggle states).** A button that toggles, a checkbox, a radio, a tab. These need `aria-pressed`, `aria-checked`, `aria-selected`, or — better — the native element that carries that state semantically (`<input type="checkbox">`, `<input type="radio">`).

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Hover: pointer enters
  Hover --> Idle: pointer leaves
  Idle --> Focus: keyboard tab
  Focus --> Idle: blur
  Focus --> Active: Enter or Space
  Hover --> Active: mousedown
  Active --> Loading: action triggered
  Loading --> Idle: success
  Loading --> Error: request fails
  Error --> Idle: retried
  Idle --> Disabled: control unavailable
  Disabled --> Idle: control re-enabled
```
*A control occupies exactly one interaction state at a time; the mock usually shows only Default.*

When you enumerate states, you are also enumerating questions. If the mock didn't show a loading state, you need to ask the designer or make a defensible decision. If it didn't show an error state, same question. Rung 8 is specifically about that negotiation. For now, know that your job is to enumerate what the mock omitted and fill the gaps — either by asking or by applying sensible defaults from the design system.

### The accessibility floor

There is a baseline below which a control is not usable regardless of how beautiful it is. Think of it as the building code, not the style guide.

**Text contrast.** Text must be readable against its background. The measure is contrast ratio — a number derived from the relative luminance of the two colors. WCAG defines thresholds at different levels; what matters for practical work is that low-contrast text is genuinely hard to read in real conditions: on phones in daylight, by users with low vision or color deficiency, on lower-quality screens. When you implement a component, check the text contrast of every state, not just the default. A disabled state that is light gray on white might look intentionally muted to you and be completely illegible to a low-vision user. The check is fast: browser devtools and browser extensions both surface contrast ratios. Make it a habit.

**Target size.** Interactive controls need to be large enough to activate without precise pointing. This matters most on touch screens. A tiny icon button, a checkbox reduced to its default 13px, a link whose tap area is only its text width — these create real friction for users with motor differences and are frustrating for everyone on a phone. The design may show a visually small control; your job is to ensure the interactive area is adequate even if the visible element is smaller, using padding to extend the hit area.

**Accessible name.** Every interactive control needs a label that assistive technology can announce. For a button with visible text, that text is usually the accessible name automatically. For an icon button with no text, you need to provide the name explicitly — via `aria-label`, or via a visually hidden span, or via `aria-labelledby`. An image inside a link needs alt text. An input needs a `<label>` element that is programmatically associated with it (not just visually adjacent text that happens to look like a label). A common failure is the icon button that renders as "button" with no name — the screen reader user hears "button" and has no idea what it does.

**Reduced motion.** Some users have vestibular disorders or motion sensitivities, and certain animations trigger nausea or disorientation. The operating system exposes a preference — "reduce motion" — and the web exposes it via the `prefers-reduced-motion` media query. Any animation you build — transitions, spinners, entrance animations — should be reduced or eliminated when this preference is set. This is not usually shown in the spec. It is your responsibility to implement it.

### Controlled vs. uncontrolled — a brief note on where state lives

This is a concept that matters when you're deciding the API of a component, not just its visual output.

A controlled component owns none of its own state. The parent tells it what state it is in via props, and any interaction triggers a callback up to the parent to update state. A checkbox that is always derived from `value={isChecked}` and calls `onChange` is controlled.

An uncontrolled component manages its own internal state. A disclosure widget that tracks open/closed internally without the parent knowing is uncontrolled.

Why this matters for Rung 6: when you build a component from a spec, you are implicitly making an API decision. If you hide all state internally, you make the component easy to drop in and hard to control from outside. If you externalize all state, you shift complexity to every consumer. The convention for most component libraries is to support both patterns — internal state by default, overridable by props.

For the artifact of this lesson, a brief comment in the component documenting which state is internal and which is exposed is sufficient. The deep dive on component API design is Rung 9.

---

## The workflow (copy this)

**Step 1: Identify the right native element.**
Look at what the component does, not what it looks like. Does it activate an action? Use `<button>`. Does it navigate? Use `<a href="...">`. Does it accept text? Use `<input>` or `<textarea>` with an associated `<label>`. Does it present a binary choice? Use `<input type="checkbox">`. Pick the element that carries the right meaning, then style it — not the other way around.

**Step 2: Enumerate all states.**
Write them down before you write a line of code. Default, hover, focus, active, disabled, loading, error, selected — apply the full list to your specific control and check which ones apply. For each state the mock showed, confirm you have the visual spec. For each state the mock omitted, either get clarity from the designer or document your defensible default and move on.

**Step 3: Pull tokens, not raw values.**
Every value you reach for — color, spacing, radius, shadow, type — should come from the token layer you learned in Rung 5. The background of the disabled state is not `#a0a0a0`; it is `color-text-disabled` or equivalent. This is what makes the component inherit dark mode, theming, and future design system changes for free.

**Step 4: Build the default state.**
Implement the rest state from the spec. This is where most engineers stop. Don't stop.

**Step 5: Build every other state.**
Implement each enumerated state:
- Hover: typically a CSS `:hover` pseudo-class with a token-derived background change.
- Focus: `:focus-visible` with a visible ring. Do not use `:focus` alone (it fires on mouse click too, producing unwanted rings). Do not suppress the ring.
- Active: `:active` with a brief depression effect.
- Disabled: the `disabled` attribute on the native element (not just a class), plus the visual treatment.
- Loading: a spinner or label change, temporary non-interactivity, and an accessible announcement.
- Error: visible error message, programmatically associated with the control.
- Toggle states: `aria-pressed` / `aria-checked` where the native element doesn't carry the state.

**Step 6: Verify keyboard operability without touching the mouse.**
Close your hand. Tab to the component. Is it reachable? Can you activate it? Does the focus ring appear clearly? Can you tab past it? If it has a toggle state, does toggling work from the keyboard? If it has a loading or error state, can you trigger and observe those via keyboard? If anything required a mouse, fix it.

**Step 7: Run the accessibility checks.**
For each piece of text in or adjacent to the component: check the contrast ratio in devtools or an extension. For each interactive control: verify it has an accessible name. For icon buttons: confirm `aria-label` or a visually hidden label exists. For inputs: confirm `<label>` association. For animations or transitions: confirm `prefers-reduced-motion` is respected.

**Step 8: Write the omitted-states note.**
Document what the spec didn't show, how you resolved it (asked the designer, applied a default), and any states that remain open. This is the seed of Rung 8's push-back habit.

---

## Produce the artifact

The artifact is two things: a component states checklist completed for your specific control, and the component itself with a brief annotation.

```markdown
## Component States Checklist — [Component Name]

### Native element
- [ ] Used: `<______>`
- [ ] Reason it is the right element: ______

### States
| State    | In spec? | Visual treatment | Accessible behavior | Done? |
|----------|----------|-----------------|--------------------:|-------|
| Default  | yes/no   |                 |                     | [ ]   |
| Hover    | yes/no   |                 |                     | [ ]   |
| Focus    | yes/no   | visible ring    | :focus-visible      | [ ]   |
| Active   | yes/no   |                 |                     | [ ]   |
| Disabled | yes/no   |                 | disabled attr       | [ ]   |
| Loading  | yes/no   |                 | aria-live or label  | [ ]   |
| Error    | yes/no   |                 | aria-describedby    | [ ]   |
| Selected | yes/no   |                 | aria-pressed / etc. | [ ]   |

### Accessibility floor
- [ ] Text contrast checked for every state (including disabled and error)
- [ ] Target size adequate (especially on touch)
- [ ] Accessible name present on every control (visible text or aria-label)
- [ ] Labels programmatically associated with inputs (not just visually adjacent)
- [ ] prefers-reduced-motion respected for any animation

### Keyboard operability
- [ ] Reachable by Tab
- [ ] Activatable by Enter / Space (as appropriate)
- [ ] Focus ring visible
- [ ] No mouse required to reach any state

### Omitted states note
States the mock did not show:
- ______: resolved by [asked designer / applied default / left open — needs design]
- ______: resolved by ______

### State ownership
- Internal state: ______
- Exposed via props: ______
```

The component annotation (add as comments in the component file or a companion note):

```
// Native element: <button>
// — carries focusability, Enter/Space activation, and role="button" for free
//
// States implemented: default, hover, focus-visible, active, disabled, loading
// States that were not in the spec and were derived:
//   - loading: spinner + aria-live="polite" region announcing "Loading…"
//   - error: not applicable to this trigger (error surfaced in the form, not here)
//
// Accessibility:
//   - Accessible name: visible label text (no aria-label needed)
//   - Contrast: checked for default and disabled states
//   - Target size: min 44px height via padding
//   - prefers-reduced-motion: spinner replaced with static label when set
//
// State ownership:
//   - loading: controlled by parent via `isLoading` prop
//   - disabled: controlled by parent via `disabled` prop
```

---

## Pitfalls

**Pitfall 1: The div-as-button — the most expensive shortcut in UI engineering.**
The tell: a `<div>` or `<span>` that looks like a button, often because the engineer wanted to avoid fighting browser button styles. A quick search for `div onClick` in a codebase surfaces them immediately.
Fix: use `<button>`. Reset the browser styles you don't want (`background: none; border: none; padding: 0; cursor: pointer`) — it takes five lines of CSS. You will recover keyboard handling, focus management, Enter/Space activation, screen reader announcement, and disabled-state behavior automatically, and you will not need to maintain any of it.

**Pitfall 2: The suppressed focus ring.**
The tell: `outline: none` or `outline: 0` in the stylesheet with no replacement. Sometimes accompanied by `*:focus { outline: none }` — a global rule that removes the ring from every focusable element on the page.
Fix: replace, do not remove. Use `:focus-visible` to add a ring that only appears on keyboard navigation (not on mouse click, which is the aesthetic complaint that drove the suppression). The ring should be visually obvious — a 2px or 3px offset ring in a high-contrast color works on almost any background.

**Pitfall 3: Missing loading and error states.**
The tell: the component implements default and maybe hover, and the loading/error states are handled with a completely different UI bolted on elsewhere, or not at all.
Fix: enumerate states before building. Loading and error are first-class states of almost any interactive control that triggers async work. Build them into the component. If the spec didn't show them, derive them (loading: spinner or label change; error: message below the control, associated via `aria-describedby`).

**Pitfall 4: ARIA slapped on instead of a native element.**
The tell: `<div role="button">`, `<span role="checkbox">`, or `<div role="link">` when a native element was available.
Fix: remove the role, use the element. ARIA roles on divs do not carry keyboard behavior — they only inform assistive technology of the role. Every time you add `role="button"` to a div you also owe keyboard listeners, focus management, and all the native behavior you bypassed. The native element gives you all of that for free. The only legitimate ARIA-on-div patterns are for widgets that have no native HTML equivalent.

**Pitfall 5: Failing contrast on non-default states.**
The tell: the default state passes contrast checks, but the disabled state's light gray text on white background, or the placeholder text in an input, or the text inside a loading state does not.
Fix: check every text-bearing state against the background it appears on. Disabled text is typically expected to have lower contrast by convention, but the degree matters — genuinely illegible text serves nobody. Check placeholder text, helper text, error text, and badge/tag text as well, not only the primary label.

**Pitfall 6: Tiny tap targets and icon buttons with no name.**
The tell: a 16px icon with an 18px click area, or an icon button that announces only "button" to a screen reader.
Fix for targets: extend the hit area with padding even if the visible element stays small. A 44px-ish minimum interactive area is the widely accepted floor on touch interfaces. Fix for names: any button without visible text needs `aria-label="[what it does]"` or a visually hidden text node. "Close," "Open menu," "Delete item," "Toggle sidebar" — the name should describe the action, not the icon.

---

## Terms used

- **Semantics (HTML)** — the built-in meaning of a native element that browsers and assistive technology rely on. A `<button>` is semantically "a thing you activate"; a `<a href>` is semantically "a thing you navigate to." Semantics are carried by the element choice, not by its visual appearance.

- **Native element** — a standard HTML element (`button`, `a`, `input`, `label`, `select`, `textarea`) that carries semantics and default behavior for free: focusability, keyboard operability, appropriate roles, and built-in state management.

- **ARIA** — Accessible Rich Internet Applications. Attributes that add roles, states, and properties to HTML where native semantics are insufficient. A supplement to native HTML, not a replacement. Using ARIA does not confer keyboard behavior.

- **Role / state (ARIA)** — what an element is (`role="dialog"`, `role="button"`) and its current condition (`aria-expanded="true"`, `aria-checked="false"`), communicated to assistive technology. Native elements carry implicit roles; ARIA makes them explicit or adds them to otherwise-role-less elements.

- **Focus management** — deliberately controlling which element holds keyboard focus and ensuring that focus is always visible and logical. Includes not trapping focus where it should not be trapped, and moving focus intentionally when a UI changes (a modal opens, an error appears).

- **Keyboard operability** — every interactive control reachable and activatable without a mouse: Tab to reach it, Enter or Space to activate it (as appropriate to the element), Arrow keys to navigate within composite widgets. The test is simple: unplug the mouse and use the product.

- **Interaction state** — a distinct behavioral/visual condition a control occupies: hover, focus, active, disabled, loading, error, selected. Each state is a separate design and implementation concern.

- **Contrast ratio** — the measured difference between the luminance of text and its background, used to determine readability. A higher number means greater contrast. WCAG defines thresholds; what matters practically is that failing contrast ratios produce text that is genuinely hard to read in real-world conditions.

- **Target size** — how large the interactive/tappable area of a control is. Visually small controls can have large target areas via padding. Small target sizes create friction for all users and genuine barriers for users with reduced motor precision.

- **Accessible name** — the label a screen reader announces when focus arrives on a control. For buttons with visible text, the text is usually the accessible name. For icon buttons, it must be provided explicitly via `aria-label` or a visually hidden label.

- **prefers-reduced-motion** — a media query (`@media (prefers-reduced-motion: reduce)`) that reflects a user's operating system setting to reduce or eliminate animations. Components with transitions, spinners, or entrance animations should honor it.

- **WCAG** — the Web Content Accessibility Guidelines. The broadly adopted standard defining what makes web content accessible. Organized by principle, guideline, and success criteria at multiple conformance levels. A component's accessibility floor is defined by the success criteria relevant to it.

- **Controlled vs. uncontrolled** — whether a component's state is owned by its parent (controlled: parent provides current value and handles changes) or held internally (uncontrolled: component manages its own state). The choice affects the component's API and the flexibility it offers to consumers.

- **Design QA** — a repeatable pass that compares a built component or screen to its specification across every dimension to find defects. Rung 7's topic.

- **Interaction state** — (see above; also defined in the dictionary as: a visual/behavioral state of a control: hover, focus, active, disabled, loading, error, selected).

---

## Going deeper

**Read (qualitative, no invented specifics):**
- The WCAG Understanding documents for the success criteria around keyboard accessibility, focus appearance, contrast, target size, and motion — read them to understand the reasoning behind the requirements, not just the thresholds.
- The ARIA Authoring Practices Guide (the APG) — particularly the patterns for widgets that have no native HTML equivalent. Reading the button and checkbox patterns first will show you how much the native elements give you for free by comparison.
- Your design system's component documentation — look at how the components you depend on document their accessible name strategy, their keyboard interaction model, and which ARIA attributes they use and why.

**Practice:**
- Take a component you shipped recently. Tab through it without a mouse. Did focus land on it? Was the ring visible? Did Enter or Space work? What did a screen reader announce when focus arrived? Fix whatever is broken.
- Pick one icon button in your codebase. Find every one that lacks an `aria-label`. Add them. Run a screen reader over them and hear the difference.
- Pick one form in your codebase. Inspect every input. Is there a `<label>` with a `for` attribute matching the input's `id`, or is the label association implicit via wrapping? Fix any that are only visually adjacent.

**Bridge to Rung 7:**
You have now built the component correctly — right semantics, all states, keyboard operability, the accessibility floor. The next question is: does it actually match the spec? Rung 7 is Design QA — the repeatable, systematic pass that compares your build to the mock across every measurable dimension: spacing, color, type, radius, elevation, responsive behavior. The techniques of Rung 7 turn "I think it looks right" into a ranked punch list, and they catch the near-misses that a quick visual glance hides. The component you built in this lesson is the thing you will audit in the next.
