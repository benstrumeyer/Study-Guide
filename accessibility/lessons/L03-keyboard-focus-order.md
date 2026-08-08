# L03 — Keyboard Operability and Focus Order

> **The tab order is the interface**: for a significant slice of your users, the keyboard is the only way in — and if Tab can't reach a control, that control doesn't exist.

**Tier:** Novice  ·  **Lesson handle:** A keyboard-walkthrough log — one row per step, columns: step number | key pressed | expected outcome | actual outcome | fix applied.

---

## Intuition

Picture a hospital with a beautifully designed lobby. Wide corridors, clear signage, tasteful lighting. But the doors only open if you push a particular spot on the frame — a spot marked by a faint color-change that blends into the wall at any angle except dead-on. There are no handles. No buttons. No automatic sensors. If you're in a wheelchair, if your hands are full, if you simply can't see the invisible trigger, the door is a wall.

That's what a mouse-only web interface is. The visual affordances look fine to the person who already knows to hover and click. But hover and click are learned gestures tied to a specific input device. Pull out the mouse, and you need a completely different contract: a contract where every door has a handle you can reach by moving sequentially through space, every handle responds when you press it, and there's always a light shining on the handle you're standing in front of so you know where you are.

The keyboard is that secondary contract. Tab is the mechanism that moves you from handle to handle. The focus indicator is the light. The key handlers on each control are the action each handle performs. Remove any one of those three — reachability, operability, or visibility — and you've built a wall where a door should be.

Now add the people on the other side of that wall. Screen-reader users navigate with the keyboard by default; their software converts the focused element's identity and properties into speech or braille. People with motor disabilities may use a keyboard, a switch device, a sip-and-puff controller, or a head tracker — all of which emulate keyboard events. Power users who live in the terminal navigate web forms without touching the mouse because it's faster. Someone whose trackpad just died is trying to submit an expense report before the end of the quarter. These are not edge cases. They are your users.

This lesson is about learning to see your interface from the keyboard's perspective. That shift in viewpoint — unplugging the mouse and actually driving through a real flow — is the central skill. Everything else (tabindex semantics, focus styles, skip links) is scaffolding in service of that shift.

---

## What's actually happening

### The three-part contract

Keyboard operability is not one thing. It is three things that must all be true simultaneously:

**1. Reachability** — Tab gets you to every interactive control, in a sensible sequence, without getting stuck or forced to visit things in a confusing order.

**2. Operability** — Once focused, the control responds to the expected key. Buttons and links activate on Enter. Buttons also activate on Space. Radio buttons and related groups navigate with arrow keys. Checkboxes toggle on Space. If none of those keys do anything, the control is a decoration with a costume on.

**3. Visible focus** — At every point in the journey, one element and only one element has a visible focus ring (or equivalent indicator) that stands out from the surrounding content. If you can't see where you are, you might as well be navigating with your eyes closed.

WCAG groups these under the Operable principle. The relevant success criteria are SC 2.1.1 (Keyboard, Level A — all functionality available without a mouse), SC 2.1.2 (No Keyboard Trap, Level A — you can always Tab away), and SC 2.4.3 (Focus Order, Level A — the sequence makes sense), with SC 2.4.7 (Focus Visible, Level AA) covering the visible indicator. These are baseline requirements, not aspirations.

### How the browser builds tab order

The browser walks the DOM in document order — top to bottom, left to right as the HTML is written — and collects every element that is "focusable by default" into a tab sequence. Native interactive elements are focusable by default: `<a href>`, `<button>`, `<input>`, `<select>`, `<textarea>`, `<details>`. That's it. A `<div>`, a `<span>`, a `<p>`, a `<section>` — none of these are in the tab sequence unless you explicitly add them.

The tab sequence is a live view of the DOM order. If your HTML says button A comes before button B, Tab will hit A then B, regardless of how you've arranged them visually with CSS. That coupling — DOM order drives tab order — is foundational.

### tabindex: the dial with three useful positions

`tabindex` is an HTML attribute that modifies focusability. It has effectively three meaningful states:

**`tabindex` absent (default)** — The element follows its native focusability rules. Interactive elements are in the tab sequence. Non-interactive elements are not.

**`tabindex="0"`** — Adds the element to the tab sequence at its natural DOM position. You use this when you've built a custom interactive widget from a non-interactive element and you need it to be reachable by Tab. The presence of this attribute is a code smell worth investigating: it almost always means you've chosen a non-semantic element for something that has a semantic equivalent. A `<div tabindex="0">` that acts like a button should just be a `<button>`. But there are legitimate uses — a widget built entirely with custom elements, or a scroll container that needs to receive arrow keys.

**`tabindex="-1"`** — Makes the element programmatically focusable (you can call `.focus()` on it in JavaScript) but removes it from the natural Tab sequence. This is an essential tool for focus management: when you open a modal dialog, you call `.focus()` on a container or heading inside the dialog. That element needs `tabindex="-1"` so it can receive focus programmatically, but you don't want it cluttering the normal Tab flow. This is widely used and entirely correct.

**`tabindex` with any positive integer** — This is the problem. `tabindex="1"`, `tabindex="2"`, `tabindex="500"`. The way the browser processes positive tabindex values is to sort them in ascending numeric order and visit them all before it starts visiting the natural-order elements (those with `tabindex="0"` or native focusability). This means any positive tabindex value tears a hole in the natural reading order. An element with `tabindex="1"` anywhere on the page — in the footer — will be the first thing Tab visits. Elements with `tabindex="2"` go next, then `tabindex="3"`, and only then does the browser start at the top of the document and proceed in DOM order.

```mermaid
flowchart TD
  A["Browser begins Tab traversal"] --> B{"Any positive tabindex<br/>values on the page?"}
  B -->|Yes| C["Visit elements with positive tabindex,<br/>ascending numeric order"]
  C --> D["Then visit natural-order elements<br/>(tabindex=0 or native focusable),<br/>in DOM order"]
  B -->|No| D
```
*A single positive tabindex anywhere on the page jumps the queue, ahead of the entire natural DOM order.*

In practice, positive tabindex is almost always used by developers trying to fix a tab order that's already broken — broken because the DOM order doesn't match the visual order. The "fix" of adding positive tabindex values creates a second, competing order that becomes increasingly fragile and impossible to maintain. The real fix is to reorder the DOM so it matches the visual reading order, and then rely on the natural sequence. Positive tabindex is almost always a bug. There are extraordinarily rare situations in very specific widget types where it might be justified; for the purposes of this rung, treat it as always wrong until proven otherwise.

### The invisible danger of CSS reordering

Flexbox and CSS Grid give you `order`, `flex-direction: row-reverse`, `grid-template-areas` that place elements visually wherever you want regardless of where they appear in the HTML. This is powerful and genuinely useful for responsive layouts. It is also a focus-order time bomb.

Consider a two-column layout where the main content should visually appear on the left and a sidebar on the right, but to improve SEO you've put the sidebar HTML first in the document and then visually moved it right with `order: 2`. The visual reading order says: main content first, sidebar second. The tab order says: sidebar first (because it appears first in the DOM), main content second. Screen-reader users and keyboard users will visit the sidebar before they encounter the main content, which may be completely disorienting.

The rule is simple but requires discipline: the DOM order should match the visual reading order. Use CSS for visual presentation; let the HTML define the sequence. When you're tempted to use CSS reordering to fix a layout problem, check whether you're creating a tab-order mismatch at the same time.

### The cardinal sin: outline:none

Every browser applies a default focus ring to focused elements. It's usually a blue or black outline. It is often visually clunky and may not match your design system. So developers suppress it:

```css
* { outline: none; }
/* or */
:focus { outline: none; }
```

This is the single most common keyboard accessibility failure on the web. It removes the only visual signal that tells keyboard users where they are, with nothing put back. From the perspective of a keyboard user, this is like turning off all the lights in the building. The doors are still there. The handles are still there. You just can't see any of them.

The correct response to "the default focus ring is ugly" is not to remove it but to replace it with something better. A replacement focus style should:

- Be visible against both light and dark backgrounds (consider using `outline` with `box-shadow` for flexibility).
- Have sufficient contrast between the indicator and its surrounding background (WCAG recommends at least 3:1 for the focus indicator against adjacent colors at AA level under SC 2.4.11, enhanced focus in WCAG 2.2).
- Be large enough to actually see — at least two CSS pixels on all sides is a reasonable floor.

A common approach is a solid 2px or 3px outline in a high-contrast color, offset slightly from the element boundary:

```css
:focus-visible {
  outline: 3px solid #005fcc;
  outline-offset: 2px;
}
```

Note the use of `:focus-visible` rather than `:focus`. This is the modern refinement. `:focus` fires for every focus event — including when a mouse user clicks a button, which briefly gives it a focus ring that looks odd. `:focus-visible` is smarter: the browser uses heuristics to decide whether the focus ring is actually needed for the current user context. For users navigating by keyboard, it shows. For mouse users clicking buttons, it typically suppresses. This means you can write a strong, clearly visible focus style using `:focus-visible` without alienating mouse users who find the ring visually noisy. You still need a fallback for browsers that don't support `:focus-visible` (add a `:focus` rule as the baseline, then override with `:focus-visible`), but support is now broad.

The bottom line: never remove `outline` without immediately adding something equally visible. Treat any CSS that sets `outline: none` or `outline: 0` as a potential bug, and go looking for what replaces it.

### Skip links: the first focusable element

Imagine Tab-navigating through a site with a navigation bar containing fourteen links, a search bar, a login button, and a cart icon. Those twenty or so tab stops exist on every single page. Every time a keyboard user loads any page, they must Tab through all of them before reaching the main content. For a user doing this all day, that's an enormous tax.

The fix is the skip link: a link, typically the very first focusable element in the document, that says "Skip to main content" (or similar). When activated, it moves focus to the `<main>` element (or a targeted `id`). Keyboard users who want to skip the header can Tab once and press Enter. Mouse users never see it at all because it's visually hidden until focused.

The implementation pattern:

```html
<a href="#main-content" class="skip-link">Skip to main content</a>
<!-- ... navigation ... -->
<main id="main-content" tabindex="-1">
  ...
</main>
```

```css
.skip-link {
  position: absolute;
  left: -9999px;
  top: auto;
  width: 1px;
  height: 1px;
  overflow: hidden;
}
.skip-link:focus {
  position: fixed;
  top: 0;
  left: 0;
  width: auto;
  height: auto;
  overflow: visible;
  /* strong, visible focus style */
}
```

The `tabindex="-1"` on the `<main>` element is important: it allows the element to receive programmatic focus (from the link's activation moving focus there), but doesn't add `<main>` to the natural Tab sequence. Without it, some browsers will not actually move focus to the element when the link is followed, only scroll it into view, meaning the next Tab will land somewhere unpredictable.

```mermaid
sequenceDiagram
  participant U as Keyboard User
  participant B as Browser
  participant P as Page

  U->>B: Press Tab (first press)
  B->>P: Focus the skip link
  P-->>U: "Skip to main content" becomes visible
  U->>B: Press Enter
  B->>P: Activate the link
  P->>P: Move focus to main element (tabindex -1)
  P-->>U: Focus lands in main content, nav bar bypassed
```
*One Tab, one Enter, and the fourteen-link nav bar never has to be visited.*

WCAG SC 2.4.1 (Bypass Blocks, Level A) requires a mechanism to skip repeated navigation. A visible skip link is the most straightforward implementation.

### The three failure shapes

Beyond `outline: none` and broken tab order, keyboard operability failures cluster into recognizable shapes:

**The keyboard dead-end.** The user Tabs into an element and cannot Tab out. The canonical example is a custom date picker or embedded iframe that captures Tab and never releases it. WCAG SC 2.1.2 (No Keyboard Trap, Level A) is absolute about this: if focus enters a component, the user must be able to exit it with standard keys (Tab, Shift+Tab, or a documented key like Escape). Note: some components legitimately need to trap focus — a modal dialog should trap focus while it's open, to prevent keyboard users from reaching content behind it. But that trap must be intentional, confined to the component's active state, and released when the user presses Escape or activates a close button. An unintentional trap — one from which there is no documented escape — is a Level A failure.

**Reachable but not operable.** Tab reaches the element. It gets a focus ring. But pressing Enter or Space does nothing. This happens when developers attach interactivity to non-interactive elements using only mouse events (`onclick` in many JavaScript frameworks will fire on keyboard Enter for `<button>` and `<a>`, but not for `<div>` or `<span>`). A `<div>` with a click handler and no `keydown` or `keypress` handler is not keyboard operable. It looks focused. It is not operable. The fix is nearly always: use a `<button>` instead of the `<div>`. The browser handles all the key event wiring for native elements automatically.

**Focus that vanishes or lands on something invisible.** After certain interactions — submitting a form, dismissing a notification, navigating a single-page application route — the previously focused element is removed from the DOM. Focus then falls back to the `<body>` element (or to nowhere, depending on the browser). The user has no idea where they are. A related variant: focus moves to an element that's off-screen or inside a CSS `overflow: hidden` container, where it exists but can't be seen. The fix requires deliberate focus management: when you remove the element that had focus, decide where focus should go next and move it there programmatically.

---

## The workflow (copy this)

This is the keyboard-walkthrough method. Do it manually, without automation, for every primary user flow you own.

**Step 1: Define the flow.**
Pick one complete user flow — "log in", "add item to cart and check out", "submit a support ticket". Write it down as a numbered list of user intents: (1) open login form, (2) enter email, (3) enter password, (4) submit, (5) land on dashboard.

**Step 2: Unplug the mouse.**
Physically disconnect or disable the pointing device. This is non-negotiable. You cannot simulate keyboard-only navigation while the mouse is connected because you'll instinctively reach for it when something is hard. If you're on a laptop, turn off the trackpad.

**Step 3: Start at the browser address bar.**
Press Tab once. The first thing that receives focus should be the skip link (if the page has one). Press Tab again to move through the page. Note what you see.

**Step 4: Navigate through the entire flow.**
Use Tab to move forward, Shift+Tab to move backward. Use Enter to activate links and buttons. Use Space to activate buttons and toggle checkboxes. Use arrow keys for radio button groups, select menus, sliders, and any widget that documents arrow-key navigation. If you don't know which key a widget expects, that's a finding in itself.

**Step 5: Log every anomaly.**
For every step where something doesn't work as expected, add a row to the walkthrough log (see artifact below). Categories of anomaly:
- Focus indicator missing or invisible
- Focus in wrong order relative to visual layout
- Key press does nothing
- Focus gets stuck (can't Tab away)
- Focus lands somewhere unexpected (off-screen, hidden element, body)
- Control not reachable at all

**Step 6: Inspect the DOM for root causes.**
For each logged anomaly, open the browser DevTools. Look at:
- Whether the element is a native interactive element or a custom one
- Whether `tabindex` attributes are present, and what their values are
- Whether CSS is applying `outline: none` or `visibility: hidden` or `display: none` in a way that affects focusability
- Whether JavaScript event handlers cover keyboard events or only mouse events

**Step 7: Fix in priority order.**
Level A failures (dead-ends, unreachable controls, invisible focus) first. Then ordering problems. Then missing skip link. Apply fixes to the code — not to the log.

**Step 8: Repeat with fixes applied.**
A second walkthrough after fixes verifies nothing was broken and all logged issues are resolved.

---

## Produce the artifact

Copy this template into a document or spreadsheet. Complete one row per Tab stop or user action in the flow you're testing.

```
# Keyboard Walkthrough Log
Flow: [Name of the flow you're testing]
Date: [Date]
Tester: [Your name]
Browser: [Browser + version]
Mouse disabled: [Yes / No]

| Step | Key(s) Pressed       | Expected Outcome                        | Actual Outcome                          | Issue Type                  | Fix Applied                                     | Status  |
|------|----------------------|-----------------------------------------|-----------------------------------------|-----------------------------|--------------------------------------------------|---------|
| 1    | Tab                  | Focus on skip link, visible             | Focus on skip link, visible             | None                        | —                                               | Pass    |
| 2    | Tab                  | Focus moves to nav logo link            | No visible focus indicator              | Invisible focus              | Added :focus-visible outline to .logo-link       | Fixed   |
| 3    | Tab                  | Focus moves to first nav item           | Focus jumps to footer (wrong order)     | Focus order mismatch         | Removed tabindex="5" from footer link            | Fixed   |
| 4    | Tab                  | Focus on "Log In" button                | Focus on non-interactive div            | Reachable, not operable      | Replaced div with <button>                       | Fixed   |
| 5    | Enter                | Login form opens                        | Nothing happens                         | No key handler               | Replaced onclick div with <button>               | Fixed   |
| 6    | Tab                  | Focus moves to email field              | Focus moves to email field              | None                        | —                                               | Pass    |
| 7    | Tab                  | Focus moves to password field           | Focus moves to password field           | None                        | —                                               | Pass    |
| 8    | Tab                  | Focus moves to Submit button            | Focus disappears (invisible focus)      | Invisible focus (outline:0)  | Removed outline:0 from button:focus rule         | Fixed   |
| 9    | Enter                | Form submits, focus moves to dashboard  | Form submits, focus falls to <body>     | Focus lost after route change| Moved focus to <h1> on dashboard via .focus()   | Fixed   |
| ...  | ...                  | ...                                     | ...                                     | ...                         | ...                                              | ...     |

Issue Types: Invisible focus | Focus order mismatch | Keyboard dead-end | Reachable not operable | Focus lost/off-screen | Control unreachable
```

Fill in every row until you've completed the full flow. A "Pass" in every Status cell means the flow is keyboard-operable. Keep this log as a living document — re-run it after significant UI changes.

---

## Pitfalls

**Pitfall 1: outline: none (or outline: 0) with nothing put back.**
The tell: you Tab through the page and at some point your place in the interface simply vanishes. No ring, no underline, no color shift — nothing. DevTools will show something like `button:focus { outline: none; }` in a global stylesheet, often written years ago by someone annoyed at the default browser ring.
Fix: Find every instance of `outline: none` or `outline: 0` in the stylesheet. For each one, determine whether there is a visible replacement focus style. If not, add one using `:focus-visible`. The replacement must be visible against the element's background and surrounding content.

**Pitfall 2: Positive tabindex values.**
The tell: Tab visits things in an order that doesn't match what you see on screen. A footer link gets focus before the header logo. A modal close button gets focus before the modal itself opens. DevTools reveals `tabindex="1"`, `tabindex="3"`, `tabindex="10"` scattered across the page, often set by different people at different times with no coordination.
Fix: Remove all positive tabindex values. Then reorder the DOM so the HTML source matches the visual reading order. In most cases the natural tab sequence will immediately become correct.

**Pitfall 3: Click handler without keyboard handler on a non-native element.**
The tell: you Tab to the element, it gets a focus ring (meaning someone added `tabindex="0"`), but pressing Enter or Space does nothing. The element is visually styled as a button or link but is implemented as a `<div>` or `<span>`.
Fix: Replace the element with a native `<button>` or `<a>`. The browser handles the key events. If the element truly must be a non-native element (rare), add explicit `keydown` event listeners for both Enter (key code 13) and Space (key code 32) that call the same handler as the click event.

**Pitfall 4: Focus order determined by CSS reordering.**
The tell: your layout uses flexbox or grid, and the visual order of elements differs from their DOM order. Tab follows the DOM order, not the visual order. Users navigate in a sequence that contradicts what they see.
Fix: Reorder the HTML to match the visual reading order. Use CSS only for fine-tuning presentation within that order (margins, padding, visual alignment). If you find yourself writing `order: -1` to move something to the top visually, ask whether that element should simply be first in the HTML.

**Pitfall 5: Controls only reachable on hover.**
The tell: Tab-navigating never reaches a menu item, a tooltip trigger, a card action button, or a table row control. These elements exist in the DOM (sometimes) or are conditionally rendered only when a mouse hover event fires, which means keyboard users can never trigger the render condition.
Fix: Either make the control always present in the DOM (visually hidden is fine, `display: none` is not), or ensure the keyboard-focus state of the parent triggers the same reveal as mouse hover. For reveal-on-hover patterns, the focused parent should receive `:focus-within` styles that show child controls.

**Pitfall 6: Modal that lets Tab escape behind it.**
The tell: a modal dialog is open, but Tab moves focus out of the modal and into the page behind it. The modal is visually blocking the background, but keyboard users can reach and activate things behind it.
Fix: implement a focus trap — while the modal is open, Tab and Shift+Tab must cycle within the modal's focusable elements only. On Escape (or activating the close button), the modal closes and focus returns to the element that triggered it. This is covered in depth in Rung 7, but recognizing the failure shape is the Rung 3 skill. The quick version: listen for Tab on the last focusable element in the modal and redirect it to the first; listen for Shift+Tab on the first and redirect to the last.

```mermaid
stateDiagram-v2
  [*] --> PageFocus
  PageFocus --> ModalOpen: Trigger activates modal
  ModalOpen --> ModalOpen: Tab on last element wraps to first
  ModalOpen --> ModalOpen: Shift+Tab on first element wraps to last
  ModalOpen --> PageFocus: Escape or close button, focus returns to trigger
  PageFocus --> [*]
```
*While the modal is open the trap holds focus inside it, but the exit is always documented and always works.*

---

## Terms used

- **DOM (Document Object Model)** — The browser's in-memory tree representation of the HTML document. Tab order follows DOM source order by default.

- **Keyboard operability** — The property of an interface where all interactive functionality is available using a keyboard alone, with no requirement for a pointing device.

- **Tab order** — The sequence in which focusable elements receive keyboard focus as the user presses Tab (forward) or Shift+Tab (backward).

- **Focus indicator** — A visible visual signal — typically an outline, ring, underline, or color change — that shows which element currently has keyboard focus.

- **focus-visible** — A CSS pseudo-class that matches an element when the browser determines that showing a focus indicator is appropriate for the current input modality (keyboard navigation), without showing it for mouse clicks where it would look noisy.

- **tabindex** — An HTML attribute controlling whether and how an element participates in keyboard focus. Value `0` adds the element to the natural DOM-order sequence; value `-1` makes it programmatically focusable but not Tab-reachable; positive values create an explicit priority order that almost always causes bugs.

- **Skip link** — A visually hidden link, placed as the first focusable element on a page, that allows keyboard users to jump past repeated navigation directly to the main content. Required by WCAG SC 2.4.1 (Bypass Blocks, Level A).

- **Reading order** — The sequence in which content is intended to be encountered, matching the visual layout's left-to-right, top-to-bottom flow (in LTR languages). DOM order should match reading order so keyboard navigation is predictable.

- **Keyboard dead-end** — A state where focus enters an element or component and cannot be moved away with standard keyboard keys (Tab, Shift+Tab, Escape). A Level A failure under WCAG SC 2.1.2 (No Keyboard Trap).

- **Roving tabindex** — A focus-management pattern for composite widgets (tab panels, toolbars, radio groups) where only one item at a time has `tabindex="0"` (and is thus in the Tab sequence) while all others have `tabindex="-1"`. Arrow keys move the active item and shift which element holds `tabindex="0"`. Covered in depth at Rung 7.

- **POUR** — The four accessibility principles from WCAG: Perceivable, Operable, Understandable, Robust. Keyboard operability lives under the Operable principle.

- **WCAG** — Web Content Accessibility Guidelines. The internationally recognized technical standard for web accessibility, organized into success criteria with conformance levels A, AA, and AAA. Level AA is the common compliance target.

- **Success criterion** — An individual, testable requirement in WCAG. Each criterion has a conformance level (A, AA, or AAA).

- **Conformance level (A / AA / AAA)** — The severity/priority tier of a WCAG success criterion. A is the minimum baseline; AA is the common legal and organizational target; AAA is the highest but not required in full.

- **Assistive technology (AT)** — Software or hardware that adapts a computer interface for people with disabilities. Screen readers, switch devices, head trackers, sip-and-puff controllers, and braille displays are all assistive technologies.

- **Screen reader** — An assistive technology that converts on-screen content to synthesized speech or braille output, used primarily by people who are blind or have low vision. Screen readers navigate the interface using keyboard events.

- **Operable** — One of the four POUR principles. Content must be operable: all functionality must be available from a keyboard, users must have enough time to interact, content must not cause seizures, and navigation must be provided to help users find content.

---

## Going deeper

**Read:**
- WCAG success criteria 2.1.1 (Keyboard), 2.1.2 (No Keyboard Trap), 2.4.1 (Bypass Blocks), 2.4.3 (Focus Order), 2.4.7 (Focus Visible), and 2.4.11 (Focus Appearance) are the specific checkpoints this lesson maps to. Read each criterion and its understanding document at w3.org — the understanding documents contain the failure techniques that give you concrete test cases.
- The WAI-ARIA Authoring Practices Guide (APG) at w3.org/WAI/ARIA/apg has keyboard interaction patterns for every widget type. Even at Rung 3 it's worth scanning to understand what expected key behavior looks like for selects, radio groups, and disclosure widgets.

**Practice:**
- Pick any publicly available site with a navigation header and a form. Disable the mouse. Complete one end-to-end task (search for something, fill in a contact form). Fill in the walkthrough log honestly.
- Run the browser DevTools' accessibility panel while Tab-navigating and watch which element gets highlighted in the DOM as you Tab. This builds the mental model of how Tab order and DOM order connect.
- Search your own codebase (or a codebase you're learning) for `outline: none`, `outline: 0`, and positive `tabindex` values. Count how many you find. That number is a rough proxy for keyboard accessibility debt.

**Bridge to Rung 4:**
Rung 3 makes the interface reachable and operable. But "reachable" is not the same as "intelligible." When a keyboard user (or screen-reader user) Tabs to your custom button or input, their assistive technology will announce what it found — and what it announces comes from the control's accessible name. An icon button with no label is technically focusable and operable, but announces as nothing. A color-coded status badge that keyboard users can Tab to says nothing about what the colors mean. Rung 4 takes you into the accessible name computation — how the browser decides what to call a control — and into contrast ratios and the rule that color must never be the sole carrier of meaning. The two rungs together make a control that is both reachable and understandable.
