# L07 — Focus Management and Composite Widgets

> **The platform stops helping here**: composite widgets are interactions HTML has no native element for, so you own the entire focus lifecycle, keystroke contract, and state machine that the browser used to give you for free.

**Tier:** Advanced  ·  **Lesson handle:** A widget spec — role tree, keystroke map, state table, and focus lifecycle diagram — for a modal dialog plus one menu or tablist, both built to the relevant WAI-ARIA Authoring Practices pattern.

---

## Intuition

Imagine you are a hotel concierge whose job is to escort every guest, blindfolded, through the building. When someone walks in the front door, you guide them to the right room, open the door, and say "you're in room 412." While they're inside, they can move freely between the bathroom, the closet, and the bed — but they cannot accidentally wander into someone else's room, because you're standing at the door. When they're done, you escort them back to exactly where they were standing before they checked in.

That is focus management for a modal dialog: move focus in on open, contain it inside, Escape escorts the guest back out, and you return them to the exact spot — the triggering button — where they started.

Now imagine the same hotel has a revolving door at the entrance and a row of elevator buttons inside. You don't walk up to each button individually — there's one panel, and you press arrows to highlight each floor, then Enter to confirm. One interaction zone, arrow keys move within it. That's roving tabindex: a composite widget is a single tab stop, and arrow keys navigate inside it.

Everything you will learn in this lesson is that metaphor made concrete in HTML, ARIA attributes, and JavaScript event handlers. The patterns are not arbitrary — they map to decades of keyboard interaction conventions that screen reader users have internalized. Diverge from them and you create a building where the blindfolded guest can't find the bathroom.

---

## What's actually happening

### Why HTML runs out

The HTML specification gives you a handful of interactive elements: `<a>`, `<button>`, `<input>`, `<select>`, `<textarea>`, `<details>`. Each one ships with a complete package: a role, a name computation algorithm, keyboard behavior, and visual feedback. When you press Space on a `<button>`, the browser fires a click event — you did not wire that. When you Tab away from an `<input>`, focus moves to the next interactive element in DOM order. You get all of this for free.

But now you need a dialog that overlays the page, a menu that opens from a button, a tablist that switches panels, a combobox with a filterable dropdown, or a tree view for a nested file explorer. No HTML element models these. You're going to build them from `<div>`s and `<span>`s, which means the browser donates zero behavior. No keyboard handling. No announced role. No focus movement. You start from nothing.

This is where the work gets genuinely hard, and where the gap between a senior accessibility engineer and someone who took a one-day a11y course is widest. It isn't a matter of remembering attributes — it's owning the whole interaction contract.

### The WAI-ARIA Authoring Practices Guide (APG)

The W3C publishes the WAI-ARIA Authoring Practices Guide, a living document that specifies named patterns: dialog, menu, menubar, tabs, combobox, listbox, tree, disclosure, accordion, and more. For each pattern, the APG defines:

- The **role tree** — which ARIA roles go on which elements and how they nest.
- The **expected keyboard behavior** — a complete keystroke table.
- The **states and properties** that must be kept truthful at all times.
- Reference implementations you can study (though not always copy directly into production without auditing).

The APG is the closest thing this field has to an authoritative specification for custom widgets. When you build a dialog, you do not invent its keyboard contract — you implement the one the APG specifies, because screen reader users have internalized those conventions. A screen reader user who reaches a modal dialog expects Tab and Shift+Tab to cycle inside it, Escape to close it, and focus to go back where it came from. If you deviate, you break their mental model.

The first step in building any composite widget is: look it up in the APG first.

### The focus lifecycle for overlays

A modal dialog has a lifecycle with four moments that you must handle explicitly.

**1. Open.** When the dialog is triggered — say, the user clicks a "Delete account" button — the dialog appears in the DOM (or becomes visible if it was already rendered but hidden). You must immediately move programmatic focus into the dialog. The conventional target is the first focusable element inside the dialog, or the dialog element itself if no focusable child is appropriate for the context. You do this with `.focus()` called in JavaScript, after the dialog is visible in the DOM.

Why not let the user Tab to it? Because the dialog may not be positioned after the trigger in DOM order. Even if it is, the content behind the dialog is still in the tab order — the user would have to Tab past every interactive element on the page to reach the dialog, not knowing it's there. Moving focus is how you announce to assistive technology that a new context has appeared.

**2. Trap.** While the dialog is open, Tab and Shift+Tab must cycle only among elements inside the dialog. This is called a focus trap. Without it, Tab will eventually leave the dialog and land on the page behind it. A sighted user can see they've left the dialog. A screen reader user cannot — they'll start reading the background page while believing they're still inside the dialog, which is deeply disorienting.

Implementing a trap means listening to `keydown` on the dialog container, intercepting Tab and Shift+Tab, and clamping the focus destination to the set of focusable elements inside the dialog. The standard approach: query all focusable descendants, identify the first and last, and if Tab is pressed on the last redirect to the first, and if Shift+Tab is pressed on the first redirect to the last.

**3. Close.** Escape must close the dialog. This is a universal convention so deeply ingrained that breaking it is a critical failure — screen reader users will press Escape expecting to dismiss an overlay, and if nothing happens they will be trapped. Your `keydown` handler should listen for Escape and treat it identically to clicking the dialog's explicit close button.

**4. Return.** When the dialog closes — however it closes, whether by Escape, a confirm button, or a cancel button — focus must return to the element that triggered the dialog. You save a reference to `document.activeElement` immediately before opening the dialog, then call `.focus()` on that saved reference when the dialog closes.

If you skip this step, focus is left somewhere undefined. Sometimes it drops to the body element, which means the user's position in the page is lost — they must start over from the top. For a screen reader user, this is the equivalent of someone hanging up the phone mid-conversation and making you call back from scratch.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: trigger activated<br/>save activeElement, focus moves in
    Open --> Open: Tab / Shift+Tab, trapped inside dialog
    Open --> Closed: Escape, Cancel, or Confirm<br/>focus returns to saved trigger
    Closed --> [*]
```

*The four moments — open, trap, close, return — are the complete contract; skipping any one breaks it for someone.*

### Making the background inert

Returning focus is necessary but not sufficient. While the dialog is open, a keyboard user who manages to Tab out of the trap (if you have a bug) should not be able to interact with the background. More importantly, a screen reader in browse/virtual mode can navigate the entire DOM without using Tab — by arrow keys, by headings, by landmarks. A focus trap doesn't stop that.

The solution is to mark all content outside the dialog as `aria-hidden="true"` while the modal is open. This removes that content from the accessibility tree entirely, so AT cannot navigate to it. When the dialog closes, you remove `aria-hidden`.

A cleaner modern approach is the `inert` attribute. Setting `inert` on an element (or its container) does three things at once: it makes all descendants non-focusable, non-interactive, and hidden from assistive technology. You can set `inert` on every major section of the page except the dialog container. When the dialog closes, remove `inert` from those sections. Browser support for `inert` is now broad enough to use with a polyfill fallback if you need to support older environments.

The combination of moving focus into the dialog, trapping Tab/Shift+Tab, handling Escape, returning focus on close, and marking the background inert is the complete modal contract. Miss any one of these and the experience breaks for someone.

### Composite widgets: single tab stop + arrow navigation

Dialogs are overlays — they get focus moved to them explicitly. A different category of widget is the composite: a group of related items where the whole group is one Tab stop, and arrow keys move among items within it. Examples: tablist, menu, radiogroup, listbox, tree, toolbar, grid.

Why one Tab stop? Because if every tab in a tablist were individually tabbable, a user pressing Tab to move through the page would have to press it once for each tab before escaping the tablist. A page with ten tabs would require ten Tab presses just to get past the navigation. The convention — borrowed from desktop application behavior — is that the whole widget is one stop, you Tab into it, arrows move inside, and Tab exits.

Screen reader users who have internalized desktop keyboard conventions expect this. When they Tab into a tablist and press Right Arrow, they expect to move to the next tab. If nothing happens, they assume the widget is broken.

### Two techniques: roving tabindex vs aria-activedescendant

There are two standard approaches to implementing the single-tab-stop + arrow-navigation pattern.

**Roving tabindex** works like a spotlight. Exactly one item in the composite widget has `tabindex="0"` at any given time — the currently active item. All other items have `tabindex="-1"`. When the user presses an arrow key, your JavaScript handler:

1. Sets `tabindex="-1"` on the currently active item.
2. Sets `tabindex="0"` on the new target item.
3. Calls `.focus()` on the new target item.

DOM focus physically moves to the new item. The screen reader announces whatever that item contains. This approach works broadly across all assistive technologies and is the recommended default for most composite widgets: tablists, menus, toolbars, trees.

The trade-off: DOM focus is actually moving on every arrow keypress. If your items are complex components that have expensive effects on focus (focus styling animations, scroll-into-view operations, event handler chains), this can feel heavy. It also means you have multiple elements in the DOM that can receive focus, just not from Tab.

**aria-activedescendant** works differently. DOM focus stays permanently on the container element (the listbox, the combobox input, the tree root). The container has `aria-activedescendant="id-of-current-item"`. When the user presses an arrow key, your JavaScript handler:

1. Updates `aria-activedescendant` on the container to point to the new item's ID.
2. Updates visual highlight styling to show the new active item.
3. Does NOT call `.focus()` anywhere — focus stays on the container.

The screen reader is responsible for reading the change to `aria-activedescendant` and announcing the referenced element to the user. The user never experiences focus moving — only the announced content changes.

The trade-off: browser and screen reader support for `aria-activedescendant` is sometimes inconsistent. Some combinations do not reliably announce the newly active descendant. You are also responsible for managing the visible highlight entirely in CSS/JS, because DOM focus no longer drives it. If you implement `aria-activedescendant` without visually highlighting the active descendant, keyboard-only users get no feedback at all.

The practical guidance: use roving tabindex as your default. Use `aria-activedescendant` for comboboxes and search inputs where the input itself must retain focus while a popup listbox of suggestions is navigated — that's the case where `aria-activedescendant` is genuinely the right tool.

```mermaid
flowchart TD
    Q{"Must an input keep DOM focus<br/>while items are navigated?"}
    Q -->|"No (tablist, menu, toolbar, tree)"| R["Roving tabindex<br/>DOM focus moves to each item"]
    Q -->|"Yes (combobox, search suggestions)"| A["aria-activedescendant<br/>focus stays on the container"]
```

*Roving tabindex is the default; aria-activedescendant is reserved for the one case where focus can't leave the input.*

### State truthfulness

Building the keyboard behavior is one half of the contract. The other half is keeping ARIA state attributes synchronized with the actual visual/interaction state at all times.

**`aria-expanded`** goes on the trigger element — the button that opens a menu, disclosure, or accordion panel. It is `"false"` when the controlled content is hidden, `"true"` when visible. When the user opens the menu, you set `aria-expanded="true"` on the button. When they close it, back to `"false"`. This tells a screen reader user whether the thing they just activated is open or closed. Without it, pressing the button produces no announcement of what happened.

**`aria-selected`** goes on tab elements within a tablist, and on options within a listbox. The currently active tab has `aria-selected="true"`, all others `aria-selected="false"`. You update these as the user arrows between tabs — do not set `aria-selected` only when Tab is pressed or Enter is pressed. It must track the roving focus.

**`aria-checked`** goes on custom checkbox-like elements and radio-like elements that aren't real `<input type="checkbox">` or `<input type="radio">` elements. If you're building a custom checkbox with a `<div>`, it needs `role="checkbox"` and `aria-checked="true"` or `"false"`. Toggle it on Space keypress.

**`aria-current`** indicates the current item in a set — the current page in a breadcrumb, the current step in a wizard, the current item in a directory tree. Use `aria-current="page"` for navigation, `aria-current="step"` for wizards. This is not the same as `aria-selected` and the two are not interchangeable.

The general rule: every ARIA state attribute is a live announcement channel. The moment the DOM updates visually, the ARIA state must update in the same operation. Letting them drift produces a maddening experience where the screen reader announces "expanded" for a menu that's visually closed, or "tab two selected" when tab three is visually highlighted.

### Tablist in detail

A tablist follows this role tree:

```
div[role="tablist"]
  ├── button[role="tab"][aria-selected="true"][aria-controls="panel-1"][id="tab-1"]
  ├── button[role="tab"][aria-selected="false"][aria-controls="panel-2"][id="tab-2"]
  └── button[role="tab"][aria-selected="false"][aria-controls="panel-3"][id="tab-3"]
div[role="tabpanel"][aria-labelledby="tab-1"][id="panel-1"]
div[role="tabpanel"][aria-labelledby="tab-2"][id="panel-2"][hidden]
div[role="tabpanel"][aria-labelledby="tab-3"][id="panel-3"][hidden]
```

The APG specifies the keyboard contract:
- **Tab** moves focus into the tablist (to the selected tab), then Tab again exits to the first focusable element in the current panel.
- **Right Arrow / Left Arrow** moves between tabs (wrapping at the ends).
- **Home / End** move to the first and last tab respectively.
- Optionally, tabs can be **automatically activated** (panel switches on arrow key) or **manually activated** (panel only switches on Enter/Space). Automatic activation is the simpler implementation; manual activation is sometimes preferred for tabs that trigger expensive data loads.

The roving tabindex implementation here: the selected tab has `tabindex="0"`, unselected tabs have `tabindex="-1"`. When Right Arrow is pressed on the active tab, set that tab to `tabindex="-1"`, set the next tab to `tabindex="0"`, call `.focus()` on it, and if automatically activating, switch the visible panel and update `aria-selected`.

### Menu in detail

A menu (triggered from a button) follows this role tree:

```
button[aria-haspopup="menu"][aria-expanded="false"][aria-controls="my-menu"]
ul[role="menu"][id="my-menu"]
  ├── li[role="menuitem"] — Navigation
  ├── li[role="menuitem"] — Settings
  └── li[role="menuitem"] — Sign out
```

Menu keyboard contract from the APG:
- **Enter or Space on the trigger button** opens the menu and moves focus to the first menuitem.
- **Down Arrow / Up Arrow** move among menuitems (Down wraps to first from last, Up wraps to last from first).
- **Home / End** move to first and last menuitem.
- **Escape** closes the menu and returns focus to the trigger button.
- **Enter or Space on a menuitem** activates it and closes the menu (focus returns to trigger, or moves to a new context if navigation occurred).
- **Tab** closes the menu and moves focus to the next element in the page tab order (the menu is a single tab stop).

The trigger button has `aria-haspopup="menu"` — this tells AT there is a menu popup. `aria-expanded` tracks whether the menu is open. `aria-controls` links to the menu element (though `aria-controls` support in AT is inconsistent, it's still a good practice to include).

```mermaid
sequenceDiagram
    participant U as User
    participant B as Trigger button
    participant M as Menu

    U->>B: Enter or Space
    B->>M: open, focus moves to first menuitem
    U->>M: Down Arrow
    M->>M: move focus to next menuitem
    U->>M: Escape
    M->>B: close, focus returns to trigger
```

*Whichever path closes the menu, focus lands back on the button that opened it.*

The menu itself should not be in the DOM tab order while closed. Either remove it from the DOM, or use `hidden`/`display:none` when closed, so Tab does not reach it.

### Dialog in detail

A dialog role tree:

```
div[role="dialog"][aria-modal="true"][aria-labelledby="dialog-title"]
  ├── h2[id="dialog-title"] — Confirm deletion
  ├── p — This action cannot be undone.
  ├── button — Cancel
  └── button — Delete
```

`aria-modal="true"` is a hint to AT that this is a modal dialog and content outside should be treated as inert. Note that `aria-modal` alone is not a complete substitute for actually making the background inert — not all AT responds to it reliably. Use both `aria-modal="true"` and background `inert`/`aria-hidden`.

`aria-labelledby` points to the heading inside the dialog. When the dialog opens and focus moves inside, most screen readers announce the dialog role and its label immediately, orienting the user. Without a label, the user hears only "dialog" and has no idea what it's for.

Focus on open should go to the first focusable control (Cancel button in this case) unless the dialog's purpose requires reading the description first — in that case, move focus to the dialog container itself (`role="dialog"` element with `tabindex="-1"`), which causes AT to read the dialog label and the first content.

### The combobox: the hard case

The combobox pattern — an editable text input paired with a popup list of suggestions — is the most notoriously fiddly composite widget in the ARIA specification. It has gone through multiple revisions, and there are meaningful differences between the ARIA 1.1 combobox pattern and the ARIA 1.2 pattern. Some screen reader / browser combinations behave differently with each version.

The rough shape: an `<input type="text">` with `role="combobox"`, `aria-expanded`, and `aria-activedescendant`; a `ul` or `div` with `role="listbox"` containing `li` elements with `role="option"`; Down Arrow opens the popup and moves the active descendant; Up Arrow moves up; Escape clears the input or closes the popup; Enter selects the highlighted option.

The reason it's hard: the input must retain DOM focus so the user can keep typing. That means roving tabindex won't work — you can't move DOM focus to the list items. So `aria-activedescendant` is the right technique here, which means you're betting on AT correctly announcing the referenced option. Some combinations do this poorly. The APG has a reference implementation; it's worth studying carefully rather than building from first principles. If you are building a combobox for production, use a well-tested library component as a base and verify it with multiple AT before shipping.

This lesson will not give you a full combobox implementation — that deserves its own deep study. The purpose here is to name it as the hard case, understand why it's hard, and know that `aria-activedescendant` is the technique that makes it possible at all.

---

## The workflow (copy this)

Building a composite widget correctly follows this sequence. Resist the temptation to jump to code before completing steps 1–3.

**Step 1: Identify the pattern.**
Look up your widget in the WAI-ARIA Authoring Practices Guide. Find the named pattern (dialog, menu, tabs, combobox, listbox, tree, toolbar, disclosure, accordion). If your widget doesn't cleanly map to a named pattern, find the closest one and note where you deviate.

**Step 2: Build the role tree.**
Draw (or write out) the hierarchy of elements with their ARIA roles. Identify which element carries the widget label (`aria-labelledby` or `aria-label`). Note which elements are owned by which container (`role="tablist"` owns `role="tab"` elements). Build this in HTML before adding any JavaScript.

**Step 3: Write the keystroke map.**
Write down every key the widget must handle and what each key does. Include: Tab, Shift+Tab, Enter, Space, Escape, arrow keys, Home, End, and any pattern-specific keys (e.g., character keys for type-ahead in menus). This is your behavior contract and your test checklist.

**Step 4: Identify the state table.**
List every ARIA state your widget uses and what conditions set each value. Example for a tablist:
- `aria-selected="true"` on the tab that is currently active
- `aria-selected="false"` on all other tabs
- Hidden panels use `hidden` attribute; visible panel removes `hidden`

**Step 5: Map the focus lifecycle.**
If your widget has an open/close lifecycle (dialog, menu, disclosure), write it explicitly:
- On open: save trigger reference, move focus to `___`
- While open: Tab/Shift+Tab behavior is `___`, Escape does `___`
- On close: remove inert/aria-hidden from background, return focus to saved trigger

**Step 6: Implement.**
Now write the JavaScript. Wire the role tree first. Then implement the keystroke handlers. Then implement focus lifecycle. Resist the urge to do these simultaneously — isolate each concern.

**Step 7: Test keyboard-only.**
Without any assistive technology, close your eyes and try to use the widget with only a keyboard. Can you open it? Navigate inside it? Activate items? Close it? Does focus return to where you expect? This catches most implementation bugs.

**Step 8: Test with AT (preview — Rung 8 goes deep).**
Turn on a screen reader (NVDA + Firefox or JAWS + Chrome on Windows, VoiceOver + Safari on macOS). Operate the widget as a screen reader user would. Listen for announcements on open, on navigation, on state changes. You are checking that what you built matches what is announced. Rung 8 covers this in full depth.

---

## Produce the artifact

The lesson handle is a **widget spec** in this format. Produce one for a dialog and one for a tablist (or menu). Here is the template:

```markdown
# Widget Spec: [Widget Name]
APG Pattern Reference: [URL or pattern name]

## Role Tree
[Container element] [role="___"] [aria-labelledby="___"] [aria-modal="___"]
  ├── [element] [role="___"] [id="___"]
  ├── [element] [role="___"] [aria-controls="___"]
  └── [element] [role="___"]
[Controlled element] [role="___"] [aria-labelledby="___"] [id="___"]

## Keystroke Map
| Key             | Action                                      |
|-----------------|---------------------------------------------|
| Tab             |                                             |
| Shift+Tab       |                                             |
| Enter / Space   |                                             |
| Escape          |                                             |
| Arrow Down/Right|                                             |
| Arrow Up/Left   |                                             |
| Home            |                                             |
| End             |                                             |

## State Table
| Attribute        | Element         | Condition                     | Value    |
|-----------------|-----------------|-------------------------------|----------|
| aria-expanded   | trigger button  | popup open                    | "true"   |
| aria-expanded   | trigger button  | popup closed                  | "false"  |
| aria-selected   | tab             | currently active              | "true"   |
| aria-selected   | tab             | not active                    | "false"  |
| tabindex        | active item     | has roving focus              | "0"      |
| tabindex        | other items     | not currently focused         | "-1"     |

## Focus Lifecycle
- On open:
  1. Save reference to document.activeElement (the trigger)
  2. Set background content to inert / aria-hidden="true"
  3. Call .focus() on [target element inside widget]
- While open (Tab trap if modal):
  - Tab from last focusable: redirect to first focusable
  - Shift+Tab from first focusable: redirect to last focusable
  - Escape: proceed to close
- On close:
  1. Remove inert / aria-hidden from background
  2. Call .focus() on saved trigger reference
  3. Update aria-expanded to "false" on trigger

## Implementation Notes
- [Any deviations from the APG pattern and why]
- [AT compatibility notes if relevant]
```

Fill this out for your dialog and then for your tablist or menu. The exercise of filling every cell — especially the state table and focus lifecycle — is what catches implementation bugs before you write a line of JavaScript.

---

## Pitfalls

**Pitfall 1: Focus not returned on close.**
The tell: after a dialog or menu closes, focus jumps to the top of the page or to some unexpected element — the user is lost.
Fix: Before opening any overlay, save a reference to `document.activeElement`. Store it in a variable scoped to the component. On every close path (Escape, Cancel button, confirm button, clicking the backdrop), call `.focus()` on the saved reference. There are multiple close paths — check all of them.

**Pitfall 2: No focus trap — Tab escapes the modal.**
The tell: pressing Tab from the last focusable element inside the dialog moves focus behind the modal to the page below. A screen reader user is now reading the background page without knowing it.
Fix: Query all focusable descendants of the dialog on open. On `keydown`, if Tab is pressed on the last item, redirect to the first. If Shift+Tab is pressed on the first, redirect to the last. Recalculate the focusable set if the dialog's contents can change dynamically.

**Pitfall 3: Escape not handled.**
The tell: pressing Escape has no effect on an open dialog or menu. The user is trapped.
Fix: Add a `keydown` listener that checks for `event.key === 'Escape'` and triggers the close path. This listener should be on the dialog/menu container or on the document. Make sure to `event.stopPropagation()` if there are nested closable components that might both respond to Escape.

**Pitfall 4: Every item in the composite widget is its own tab stop.**
The tell: pressing Tab while navigating a tablist, menu, or toolbar moves focus to each individual item rather than exiting the widget. Tabbing through a ten-item navigation takes ten Tab presses.
Fix: In a composite widget, only one item should have `tabindex="0"` at a time (roving tabindex). All others get `tabindex="-1"`. Arrow keys move the roving focus within the widget. Tab exits the widget entirely.

**Pitfall 5: `aria-expanded` not updated, or updated late.**
The tell: a screen reader user opens a menu, and the button still announces "collapsed" (or nothing). Or closes the menu, and the button announces "expanded." The state is wrong or lagging.
Fix: Update `aria-expanded` on the trigger synchronously when the open/close state changes — in the same event handler that toggles visibility. Don't rely on CSS transitions or animations finishing first. The ARIA state should reflect reality immediately.

**Pitfall 6: Building from scratch when a vetted pattern exists.**
The tell: a combobox or complex tree widget built from first principles that passes a quick keyboard check but fails on NVDA, or works on VoiceOver but breaks on JAWS.
Fix: The APG patterns, and libraries built on them (Radix UI, Headless UI, React Aria, and others), have been tested across AT combinations that you would have to spend weeks replicating. Use them as a base. Customize the styling. Only deviate from the underlying behavior when you have a specific, tested reason to. Your custom implementation of a combobox is almost certainly less robust than a well-maintained library component.

**Pitfall 7: `aria-activedescendant` without a visible highlight.**
The tell: `aria-activedescendant` points to a listbox option that has no visual indication it's the active item. Keyboard-only users get no feedback about which option is highlighted. Screen reader users get announcements, but sighted keyboard users see nothing.
Fix: When you update `aria-activedescendant`, simultaneously update a CSS class or inline style on the referenced element to provide a clear visual highlight. The visual state and the ARIA state must be in sync at all times.

---

## Terms used

- **Composite widget** — An interactive UI component that groups multiple items into a single interaction zone, where Tab moves focus into the group as a whole and arrow keys navigate within it. Examples: tablist, menu, listbox, tree, toolbar.

- **WAI-ARIA Authoring Practices (APG)** — The W3C document specifying named patterns for composite widgets, including role trees, keyboard contracts, and state requirements for each pattern type.

- **Modal dialog** — A dialog that overlays the page and requires user attention before they can return to the page; while open, the background content is inaccessible.

- **Focus trap** — The technique of constraining Tab and Shift+Tab navigation so that focus cannot leave a modal overlay while it is open.

- **Return focus** — The practice of saving a reference to the element that triggered an overlay, then restoring focus to that element when the overlay closes.

- **inert** — An HTML attribute that removes an element and all its descendants from the tab order, from event interactions, and from the accessibility tree simultaneously.

- **aria-activedescendant** — An ARIA property on a container element that identifies (by ID reference) the currently active descendant, allowing DOM focus to stay on the container while the screen reader announces the active child.

- **Roving tabindex** — An implementation technique for composite widgets where exactly one item has `tabindex="0"` and all others have `tabindex="-1"`; keyboard navigation physically moves DOM focus by updating `tabindex` values and calling `.focus()`.

- **aria-expanded** — An ARIA state property on a trigger element (button, disclosure header) indicating whether its controlled content is currently expanded (visible) or collapsed (hidden).

- **aria-selected** — An ARIA state on tab or option elements indicating whether that item is the currently selected/active member of its group.

- **aria-checked** — An ARIA state on elements with roles `checkbox`, `radio`, `menuitemcheckbox`, or `menuitemradio` indicating checked state; values are `"true"`, `"false"`, or `"mixed"` for tri-state checkboxes.

- **aria-current** — An ARIA state indicating the current item within a set of related elements (e.g., `aria-current="page"` on the active link in navigation).

- **aria-modal** — An ARIA property on a dialog element hinting to assistive technology that content outside the dialog is inert; used alongside actual inert/aria-hidden techniques for full coverage.

- **aria-haspopup** — An ARIA property on a trigger element indicating the type of popup it controls; `aria-haspopup="menu"` indicates the trigger opens a menu.

- **Role** — An ARIA attribute that communicates the semantic type of an element to assistive technology; overrides or supplements the element's native role.

- **State / value** — ARIA attributes (like `aria-expanded`, `aria-selected`, `aria-checked`) that communicate current interaction state to assistive technology and must be kept synchronized with visual state.

- **Assistive technology (AT)** — Software that helps users with disabilities interact with computers; includes screen readers, switch access systems, voice control software, and more.

- **Screen reader** — Assistive technology that converts on-screen content to speech or braille; navigates via the accessibility tree rather than the visual rendering.

- **aria-hidden** — An ARIA attribute that removes an element and its descendants from the accessibility tree without affecting visual rendering or tab order (unlike `inert`, which also removes interactivity).

- **Browse / virtual mode** — A screen reader navigation mode (used by NVDA, JAWS, and others on Windows) where arrow keys move through the accessibility tree reading content, rather than sending keystrokes to the page. Composite widgets need to pull the screen reader into forms/application mode to receive arrow key events.

- **tabindex** — An HTML attribute controlling an element's participation in keyboard focus; `tabindex="0"` adds it to the natural tab order, `tabindex="-1"` makes it programmatically focusable but not Tab-reachable, positive values (avoid these) set explicit order.

---

## Going deeper

**Read:**
- WAI-ARIA Authoring Practices Guide at w3.org/WAI/ARIA/apg — read the Dialog, Menu Button, Tabs, and Combobox pattern pages in full. Study the role trees and keystroke tables before looking at the example code.
- The ARIA specification section on `aria-activedescendant` — understanding its interaction with focus management modes in screen readers clarifies when to use it and when to avoid it.
- Heydon Pickering's "Inclusive Components" book and blog — pattern-by-pattern teardowns of common widgets with accessible implementations and rationale.

**Practice:**
- Build a tablist from scratch to the APG pattern without using any library. Complete the widget spec artifact first, then implement to spec. Test keyboard-only before touching AT.
- Take a menu button you've built and test it with NVDA + Firefox. Note every announcement that occurs when you open the menu, navigate items, and close. Compare what you hear to what you expected. The gap between expected and actual is Rung 8 territory.
- Audit an existing combobox implementation in your codebase: check `aria-expanded` updates, `aria-activedescendant` updates, and whether the listbox is hidden from AT when closed.

**Bridge to Rung 8:**
You have now built widgets to spec: roles are correct, keyboard contracts are implemented, states are truthful, focus lifecycle is wired. The next question is whether it actually works — not "passes a linter" works, but "a screen reader user can operate it without confusion" works. Those are different bars, and you can only clear the second one by putting on headphones and driving a real screen reader through your widget. Rung 8 is exactly that: systematic manual testing with NVDA, JAWS, and VoiceOver, understanding the difference between browse mode and forms mode and how your widget should handle the transition, and writing a repeatable AT test plan that you can run every time the widget changes.
