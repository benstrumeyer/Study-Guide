# Accessibility and the Platform Contract

> **The core mental move**: the browser hands you accessibility for free when you honor the platform's contract — use the right element, preserve keyboard operability, convey state through semantics. You don't build accessibility into a UI; you stop breaking what the platform already provides.

**Tier:** Expert  ·  **Lesson handle:** Take a custom control built from `<div>`s (e.g., a fake dropdown or toggle). List every part of the platform contract it broke (focusability, keyboard operation, role/state announcement, label association). Rebuild it on the right native elements or ARIA so it works by keyboard and screen reader, and note what you got "for free" by honoring the platform.

---

## Intuition

The browser is not a blank canvas. Every native HTML element comes pre-loaded with behavior: a `<button>` is focusable by default, fires a `click` event on Enter and Space, announces itself as a button to assistive technology, and works with no mouse present. A `<label>` associated with an `<input>` gives the input an accessible name and widens the click target — for free. An `<a>` with an `href` is keyboard-reachable and signals "this goes somewhere" to a screen reader. You didn't write any of that. The platform provides it because those elements carry *semantic meaning* — a contract between the markup, the browser, and any assistive technology that interacts with the page.

Accessibility is mostly the discipline of **not breaking that contract**. When you reach for a `<div>` where a `<button>` belongs, you forfeit focus management, keyboard events, and semantic role in one stroke — and you have to buy them back manually, expensively, and incompletely. When you hide meaningful text behind a CSS class and forget to give an icon button a label, you've severed the connection between what sighted users see and what the accessibility tree exposes. When you open a modal and forget to move focus into it, keyboard and screen-reader users are still "standing outside the door."

This rung is expert-level not because the APIs are arcane but because doing it well requires understanding the platform's machinery deeply enough to recognize when an abstraction is quietly breaking a contract. A framework component that renders a `<div role="button">` instead of a real `<button>`, a CSS-in-JS library that purges a visually-hidden class it didn't recognize, a virtualized list that removes off-screen nodes from the DOM and strands a screen reader mid-navigation — none of these surface as obvious visual bugs. Catching them requires knowing what the platform was supposed to provide and noticing it's gone.

Accessibility is also, practically, what forces you to think precisely about what a component *is*. "It looks like a button" is not a specification. "It is a button — focusable, activatable by keyboard, labeled, announcing its pressed state" is.

---

## What's Actually Happening

### The accessibility tree

When the browser parses HTML, it builds two parallel trees: the DOM (the rendering tree) and the **accessibility tree** — a filtered, semantic representation of the page that assistive technology (screen readers, switch controls, voice control software) reads from. The accessibility tree is not the DOM. It strips presentational nodes and surfaces *roles*, *names*, *states*, and *properties* for each meaningful element.

- **Role** — what the element *is*: button, link, checkbox, dialog, navigation landmark. Comes from the HTML tag itself (implicit ARIA role) or from an explicit `role` attribute.
- **Name** — what the element *is called*: the text a screen reader announces. Computed from the element's content, a `<label>`, `aria-label`, or `aria-labelledby`.
- **State** — what condition it's currently in: checked, expanded, disabled, selected, pressed. Must be kept in sync with visual state or users of assistive technology and sighted users see different things.
- **Properties** — relationships and metadata: `aria-describedby` (extended description), `aria-controls` (which element this controls), `aria-owns` (logical ownership beyond DOM order).

The accessibility tree is what WCAG (Web Content Accessibility Guidelines) operates on. When WCAG 2.x says elements must have an accessible name or that state changes must be programmatically determinable, it means they must appear correctly in this tree. Browsers expose the accessibility tree through platform accessibility APIs (on macOS, Windows, Linux) which screen readers then consume. You don't address screen readers directly — you address the tree, and the reader consumes the tree.

### Semantic HTML: the contract's foundation

Native HTML elements carry implicit ARIA roles that are built into the browser. `<button>` implies `role="button"`, focusability, and keyboard activation on Enter/Space. `<nav>` implies `role="navigation"`. `<main>` implies `role="main"`. `<input type="checkbox">` implies `role="checkbox"` with a native checked state. These are not conventions — they're part of the HTML specification and browsers implement them.

Using semantic HTML means the browser fills in the accessibility tree correctly without any extra work. Using `<div>` and `<span>` for everything (div-soup) produces a flat, role-less accessibility tree. The elements exist in the DOM; they're invisible in the accessibility tree. From a screen reader's perspective, div-soup is a blank page punctuated by raw text fragments.

The hierarchy of preference: **native HTML element first**. If the native element does the job, use it — it costs nothing and the platform maintains it. Custom controls via ARIA are the last resort, not the first move.

### The keyboard as a first-class input

The keyboard is not a fallback for users who "can't use a mouse." It is the primary input for users with motor disabilities, for power users, for voice-control software that moves focus to trigger actions, and for automated testing tools. WCAG's Success Criterion 2.1.1 (Keyboard) requires that all functionality be operable by keyboard without requiring specific timings.

Native interactive elements are keyboard-operable by default: Tab cycles focus through them, Enter activates links and submits forms, Space activates buttons and checkboxes, arrow keys move within groups (radio buttons, select menus, tab lists). When you replace native elements with custom ones, you buy back this behavior yourself — `tabIndex="0"` to make the element focusable, `keydown` listeners for Enter/Space/arrow handling — and you must match the ARIA authoring practices pattern for that widget type (the WAI-ARIA Authoring Practices Guide specifies expected keyboard behavior for every widget pattern).

The rule: if a user can activate it with a mouse, they must be able to activate it with a keyboard. If they can navigate to it visually, they must be able to navigate to it with Tab or arrow keys.

### Focus management

Focus management is what you do when the page's interactive surface *changes* — a modal opens, a route navigates, a panel expands — and you must guide keyboard and screen-reader users to the right place.

Without focus management: a user activates a "Delete" button, a confirmation dialog appears visually, but focus is still on the (now-stale) button underneath the overlay. The user has no way to reach the dialog by keyboard. Tab takes them to the next thing behind the modal. For sighted keyboard users this is confusing; for screen-reader users it can make the dialog entirely inaccessible.

With focus management: when a modal opens, move focus to the first interactive element inside it (or to the dialog container itself). Trap Tab and Shift+Tab within the modal while it's open. When it closes, return focus to the trigger element that opened it.

The same pattern applies to: route changes (move focus to the new page's heading or a skip-nav target), inline expansions (move focus to the newly visible content), toast notifications (either announce via a live region or focus the message). The question to ask at every UI state change: "where is a keyboard user's focus right now, and is that still the right place?"

```mermaid
sequenceDiagram
    participant User
    participant Trigger as Delete button
    participant Modal as Confirmation dialog

    User->>Trigger: Activates (click or keyboard)
    Trigger->>Modal: Opens
    Modal->>Modal: Move focus to first interactive element
    Note over Modal: Tab and Shift+Tab trapped inside
    User->>Modal: Confirms or cancels
    Modal->>Trigger: Return focus to trigger element
```

*Without the explicit "move focus" step, focus stays on the now-hidden trigger and Tab carries the user past the dialog entirely.*

### ARIA as a last resort — and a promise

ARIA (Accessible Rich Internet Applications) is a specification that lets you annotate the accessibility tree explicitly: `role`, `aria-*` attributes for state and properties. It exists to cover cases the native HTML vocabulary doesn't handle — complex widgets like date pickers, comboboxes, tree views, and data grids that have no native HTML equivalent.

The first rule of ARIA is: **do not use ARIA if a native HTML element or attribute already provides the semantics you need.** `<button>` beats `<div role="button">` unconditionally. Not because ARIA is wrong but because every `aria-*` attribute you write is a *promise you must keep*: if you declare `role="checkbox"` you must implement checkbox keyboard behavior; if you write `aria-expanded="false"` you must toggle it to `"true"` when the element expands; if you write `aria-label="Close"` you own the accessible name and must keep it accurate. Native elements fulfill their own promises automatically; ARIA ones don't. Stale ARIA is actively misleading — it is worse than no ARIA, because the accessibility tree now contains a lie.

When ARIA is warranted, it is powerful. `aria-live` regions let you announce dynamic content (status messages, validation errors, loading completions) to screen readers without moving focus. `aria-describedby` links a control to its extended description. `aria-owns` and `aria-controls` express relationships the DOM structure can't capture. But they remain tools of last resort for semantic gaps, not a substitute for reaching for the right element first.

### Accessible names

Every interactive element and every image must have an **accessible name** — the string the accessibility tree exposes as the element's label. Without it the screen reader announces "button" with no context, or reads the raw URL of an image, or announces nothing at all.

How a name is computed (in priority order, per the ARIA spec's accessible name computation algorithm):
1. `aria-labelledby` — points to other element(s) whose text content becomes the name.
2. `aria-label` — an explicit string override.
3. A `<label>` element associated via `for`/`id` or wrapping the control.
4. The element's own text content (for buttons, links, headings).
5. A `title` attribute (unreliable; screen readers handle it inconsistently).
6. `alt` text on `<img>`.

An icon button with no text, no `aria-label`, and no `aria-labelledby` has no accessible name. From the accessibility tree it is "button" — indistinguishable from every other nameless button on the page. Naming every control is not optional; it is the minimum bar for accessibility.

```mermaid
flowchart TD
    A["aria-labelledby present?"] -->|yes| N1["Name = referenced element(s) text"]
    A -->|no| B["aria-label present?"]
    B -->|yes| N2["Name = aria-label string"]
    B -->|no| C["Associated label element?"]
    C -->|yes| N3["Name = label text"]
    C -->|no| D["Element has own text content?"]
    D -->|yes| N4["Name = text content"]
    D -->|no| E["title attribute present?"]
    E -->|yes| N5["Name = title (unreliable)"]
    E -->|no| F["alt on img present?"]
    F -->|yes| N6["Name = alt text"]
    F -->|no| N7["No accessible name"]
```

*The browser stops at the first source it finds, so a higher-priority empty attribute silently shadows a lower-priority one that would have worked.*

### How framework abstractions break the contract

Frameworks and component libraries introduce a layer between the mental model and the DOM, and that layer can quietly sever the platform contract in ways that don't produce visual regressions.

Common patterns that break it:

- **Rendering a `<div>` or `<span>` instead of the right element.** A UI library's `<Button>` that renders a `<div role="button" tabIndex="0">` gets focusability and role right but misses native form association, default submit behavior inside `<form>`, and OS-level accessibility shortcuts for buttons. A `<Link>` that renders a `<div>` instead of `<a>` loses keyboard reachability by default and "open in new tab" affordances.
- **Synthetic click handlers on non-interactive elements.** `onClick` on a `<div>` fires from mouse click but not from keyboard activation. Sighted mouse users never notice; keyboard users are stranded.
- **CSS-only visibility toggles that leave content in the accessibility tree.** `visibility: hidden` and `display: none` remove elements from the accessibility tree; `opacity: 0` or `transform: scale(0)` do not. A "hidden" tooltip made invisible via opacity is still announced by screen readers.
- **Virtualized lists that remove off-screen DOM nodes.** When the nodes a screen reader is navigating are removed from the DOM to save memory, the cursor strands. Accessible virtualization requires careful use of `aria-setsize`, `aria-posinset`, and `aria-rowcount` to preserve context.
- **Missing focus traps in modals.** React portals render the modal outside the main DOM tree, which doesn't automatically trap focus. The component must implement the trap or use a library that does.

The mental model: every abstraction layer is a place the contract can be silently dropped. Own the contract at each boundary. When you reach for a library component, check what it actually renders and what it exposes to the accessibility tree — not just how it looks.

---

## The Workflow (copy this)

To audit or build a component for platform-contract compliance:

**Step 1: Name the element's role.** What is this, semantically? A button? A link? A checkbox? A region? If the answer is "a div that looks like a button," replace it with the right element before doing anything else.

**Step 2: Check focusability and keyboard operation.** Can you reach it with Tab? Can you activate it with Enter or Space (or the correct keys for its role)? Can you navigate within it (arrow keys for grouped controls) per the WAI-ARIA Authoring Practices pattern for this widget?

**Step 3: Verify the accessible name.** Inspect the accessibility tree in browser DevTools (Chrome: Accessibility panel; Firefox: Accessibility tab). Does every interactive element and image have a non-empty, accurate accessible name? Is it computed from content, label, or aria-label — not missing?

**Step 4: Audit ARIA for promises kept.** For every `aria-*` attribute: is it accurate right now, and is it updated in every state change? A stale `aria-expanded` or an `aria-checked` that doesn't match the visual state is a lie to the accessibility tree.

**Step 5: Trace focus through every state change.** Walk through the interaction mentally: modal opens → where does focus go? Dialog closes → where does it return? Route navigates → is there a skip-nav target or heading to focus? Inline content expands → is the new content reachable?

**Step 6: Test with the keyboard and with a screen reader.** Automated tooling (axe, Lighthouse) catches roughly 30–40% of accessibility issues; the rest require keyboard-only navigation and a screen reader pass (NVDA + Firefox, or VoiceOver + Safari are the most common pairings). What you find by using the interface without a mouse will tell you more than any static analysis.

```mermaid
flowchart TD
    S1["1. Name the element's role"] --> S2["2. Check focusability and keyboard operation"]
    S2 --> S3["3. Verify the accessible name"]
    S3 --> S4["4. Audit ARIA for promises kept"]
    S4 --> S5["5. Trace focus through every state change"]
    S5 --> S6["6. Test with keyboard and screen reader"]
```

*Each step assumes the ones before it passed, so a div masquerading as a button (Step 1) invalidates everything checked afterward.*

---

## Produce the Artifact

The artifact is a **platform-contract audit** of a div-soup custom control, followed by a rebuild.

**Before — the div-soup toggle:**

```html
<div class="toggle" onclick="handleToggle()">
  <div class="toggle-thumb"></div>
</div>
```

Contract violations:
- No focus: a `<div>` is not in the tab order. Keyboard users cannot reach it.
- No keyboard activation: `onclick` fires from mouse click; pressing Enter or Space does nothing.
- No role: the accessibility tree sees a generic group, not a switch or checkbox.
- No state: nothing announces whether the toggle is on or off.
- No accessible name: no label, no `aria-label`, no associated `<label>`. Screen reader announces nothing useful.

**After — rebuilt on the platform:**

```html
<label>
  <input type="checkbox" role="switch" />
  Enable notifications
</label>
```

What you got for free:
- **Focusability** — `<input>` is in the tab order natively.
- **Keyboard activation** — Space toggles a checkbox; Enter submits the enclosing form if present.
- **Role and state** — `role="switch"` with `type="checkbox"` tells the accessibility tree this is a toggle switch; the browser maintains `aria-checked` in sync with `.checked` automatically.
- **Accessible name** — the wrapping `<label>` provides it; clicking the label text also activates the control.
- **Visual customization still possible** — CSS can style the `<input>` with `appearance: none` and build any visual design on top; the semantic contract is preserved underneath.

Where ARIA was genuinely warranted: `role="switch"` is an ARIA role layered onto a native checkbox to signal "this is a toggle, not a simple true/false checkbox." The keyboard behavior and state management of the underlying checkbox (`checked`/`indeterminate`) still powers it — ARIA adds the semantic nuance, not the behavior.

---

## Pitfalls

### Pitfall 1: Div-soup interactive elements

Using `<div>` or `<span>` for interactive controls silently removes them from the tab order, strips their keyboard behavior, and leaves the accessibility tree role-less. The fix: use the right native element first. Reach for ARIA only when no native element fits.

### Pitfall 2: Stale ARIA state

An `aria-expanded`, `aria-checked`, or `aria-selected` that doesn't update when the visual state changes is a lie to the accessibility tree. The fix: treat ARIA state attributes as data — keep them in sync exactly as you keep visual state in sync. They are not annotations; they are part of the rendered output.

### Pitfall 3: Unmanaged focus on UI state changes

Opening a modal, navigating a route, or expanding a panel without moving focus leaves keyboard users stranded in the wrong place. The fix: at every significant UI state change, explicitly route focus to the appropriate target — first interactive element in a dialog, heading of a new page, trigger element when a dialog closes.

### Pitfall 4: Accessible name gaps

Icon buttons, image links, and decorative-looking controls with no visible text often have no accessible name. The fix: every interactive element must have a non-empty accessible name — via content, `<label>`, or `aria-label`. Audit the accessibility tree in DevTools, not just the visual design.

### Pitfall 5: Opacity/transform hiding vs display:none

Hiding content visually with `opacity: 0` or `transform: scale(0)` while leaving it in the DOM keeps it in the accessibility tree and announced by screen readers. The fix: use `display: none` or `visibility: hidden` to remove content from both visual rendering and the accessibility tree together; use `opacity`/`transform` only for transition animations where the element is also removed from the tab order (`tabIndex="-1"`) and flow.

### Pitfall 6: Trusting a component library's defaults

A library's `<Button>`, `<Modal>`, or `<Select>` may render the right element or may not — and defaults change between versions. The fix: inspect what the library actually renders to the DOM and the accessibility tree for each component you adopt. Ownership of the contract doesn't transfer to the library; it stays with you.

### Pitfall 7: Treating accessibility as a checklist, not a model

Running an automated axe scan and calling it done misses the majority of real issues. The fix: use automation to catch the obvious violations, then test with keyboard-only navigation and a screen reader. The question is not "does the linter pass" but "can a keyboard-only user operate this, and does the screen reader tell an accurate story?"

---

## Terms Used

- **Accessibility tree** — the browser's semantic representation of the page, consumed by assistive technology; parallel to the DOM but filtered to roles, names, states, and properties.
- **ARIA (Accessible Rich Internet Applications)** — a W3C specification for annotating the accessibility tree with roles, states, and properties when native HTML semantics are insufficient.
- **WAI-ARIA Authoring Practices Guide (APG)** — W3C reference that specifies expected keyboard behavior and ARIA patterns for custom widgets (combobox, disclosure, dialog, etc.).
- **WCAG (Web Content Accessibility Guidelines)** — the W3C standard that defines accessibility requirements; organized by principle (Perceivable, Operable, Understandable, Robust) and success criteria with A / AA / AAA conformance levels.
- **Role** — what an element *is* in the accessibility tree (button, checkbox, dialog); comes from the HTML tag or an explicit `role` attribute.
- **Accessible name** — the string that labels an element in the accessibility tree; computed from content, `<label>`, `aria-label`, or `aria-labelledby`.
- **State** — a dynamic property of an element in the accessibility tree (checked, expanded, disabled); must stay in sync with visual state.
- **Focus management** — explicitly routing keyboard focus when the page's interactive surface changes (modal opens/closes, route navigates, panel expands).
- **Focus trap** — confining Tab/Shift+Tab to a bounded region (e.g., an open modal) while it is active, so keyboard users cannot wander behind it.
- **Live region** (`aria-live`) — an area of the page whose text changes are announced by screen readers without requiring focus to move to it; used for status messages, errors, notifications.
- **Skip navigation** — a visually hidden link at the top of the page that lets keyboard users jump past repeated navigation to the main content.
- **Div-soup** — markup that uses non-semantic block/inline elements (`<div>`, `<span>`) for interactive controls, producing a role-less accessibility tree.

---

## Going Deeper

**What to read next:**

- MDN, "Accessibility" — the reference for individual element semantics, ARIA roles and properties, and keyboard behavior expectations; use it as a lookup table.
- W3C WAI-ARIA Authoring Practices Guide — the canonical reference for widget keyboard patterns (combobox, dialog, disclosure, tabs, tree, etc.); read the pattern for any custom widget before building it.
- WCAG 2.1 Quick Reference — filter to Level AA; the success criteria are more concrete than the full spec and map directly to testable behaviors.
- Marcy Sutton, "The Accessibility of Styled System Props" and her testing methodology posts — practical, framework-level thinking about where the contract breaks in component systems.

**Practice:**

Pick any custom component in a codebase you work in — a dropdown, a modal trigger, a tab list. Open Chrome DevTools, navigate to the Accessibility panel, and inspect the accessibility tree for it. Does every interactive element have a role? An accessible name? Does state update when you interact? Then navigate it using only the keyboard. Whatever you can't do by keyboard is a contract violation. Fixing one real component teaches more than reading ten guides.

**Bridge to Rung 10:**

One component with correct semantics is a start. Rung 10 asks how you make these guarantees hold across a large codebase and many engineers — which is partly a design-system problem (encoding the contract once into governed components), partly an architecture problem (choosing rendering strategies that don't strip semantics), and partly a governance problem (shared standards, automated gates, and code review that owns the contract at scale).
