# Lesson 5: Judicious ARIA and the Five Rules

> **ARIA changes what's announced, nothing else**: slapping `role="button"` on a `<div>` makes a screen reader say "button" while the element stays completely dead to keyboard users — and that broken promise is worse than silence.

**Tier:** Intermediate  ·  **Lesson handle:** An ARIA disposition table for an over-ARIA'd component — each attribute tagged delete-for-native / keep+complete, with before/after announcement documented.

---

## Intuition

Imagine a theater where half the audience is blind. The director hires a narrator whose only job is to read the stage directions aloud — "a door opens," "the villain smirks," "the hero stands up." The narrator describes what's happening; they do not move any props or operate any machinery themselves.

ARIA is that narrator.

When the narrator says "a button appears," the audience reaches out expecting to be able to press it. If pressing it does nothing — because the prop department forgot to wire up the mechanism — the narrator has actively lied. The audience now trusts the show less than if the narrator had said nothing at all. A plain, unannounced wooden box that does nothing is neutral. A box announced as a button that does nothing is a broken contract.

This is the central truth of ARIA: it is a purely semantic layer. It edits the script the narrator reads. It does not attach event listeners, does not make elements focusable, does not implement keyboard behavior, and does not manage state on its own. Every time you add an ARIA attribute, you are making a promise to assistive technology users about what your component is and how it behaves. The rest of this lesson is about keeping those promises, and knowing when not to make them in the first place.

---

## What's actually happening

### The accessibility tree is a separate data structure

Your browser maintains two trees from a page's markup. The first is the DOM — the full document object model that JavaScript operates on and CSS styles. The second is the accessibility tree, often abbreviated AX tree, which the browser builds by filtering, annotating, and restructuring the DOM. This is the tree that screen readers, switch controls, voice navigation software, and other assistive technologies actually consume.

Native HTML elements come with built-in AX tree contributions. A `<button>` element automatically has role "button," is keyboard focusable by default, fires a click event on Enter and Space, and participates in tab order. A `<div>` contributes almost nothing to the AX tree — it has a generic role and no implicit behavior.

ARIA attributes are a mechanism for authors to override or supplement what elements contribute to the AX tree. `role="button"` on a `<div>` changes the generic role to "button" in the AX tree — that and nothing else. The screen reader will now say "button" when it encounters that div, but the div still has no tabindex, still doesn't respond to Enter or Space, and still doesn't announce state changes unless you wire them up yourself.

### The five rules of ARIA

The WAI-ARIA specification includes a set of usage rules. These rules are the distilled wisdom of years of watching developers misuse ARIA in ways that made experiences worse for AT users. They are worth internalizing as instincts, not just as a list.

**Rule 1: Prefer a native HTML element or attribute over ARIA.**

This is the most important rule, and it subsumes everything else. If there is a native HTML element that expresses the semantics you need, use it. A `<button>` is always better than `<div role="button">`. A `<nav>` is always better than `<div role="navigation">`. A `<input type="checkbox">` is always better than `<div role="checkbox">`. Native elements come pre-wired: keyboard behavior, focus management, state management, and correct AX tree contributions are all built in and browser-tested across decades. ARIA gives you only the announcement.

The practical question to ask at every turn is: "Does an HTML element already express this?" If yes, use it. Only reach for ARIA when the honest answer is no.

**Rule 2: Do not change the native semantics of an element unless you have no other choice.**

Adding `role="button"` to a `<button>` is redundant. Adding `role="heading"` to an `<h2>` is redundant. Worse, adding `role="presentation"` to a `<button>` strips its implicit semantics away — the element becomes invisible to AT even though it may still be focusable and functional. Changing native semantics is rarely necessary and frequently destructive. If you find yourself reaching for it, that is usually a signal to reconsider the HTML structure rather than override it.

**Rule 3: All interactive ARIA controls must be operable with the keyboard.**

If you give an element an interactive role — `button`, `link`, `checkbox`, `menuitem`, `tab`, `combobox`, and so on — you are announcing to AT that the element is interactive. Interactive means keyboard users must be able to reach it and operate it. This requires, at minimum, that the element is focusable (via `tabindex="0"` if it is not natively focusable) and that it responds to the expected keystrokes for that role. A `role="button"` element must respond to both Enter and Space. A `role="checkbox"` must toggle on Space. Not handling these keystrokes is breaking the contract with keyboard-only users, which includes many screen reader users.

**Rule 4: Do not use `role="presentation"` or `aria-hidden="true"` on a focusable element.**

`role="presentation"` removes an element's semantic role from the AX tree. `aria-hidden="true"` removes the element and its subtree from the AX tree entirely. Both are valid tools for removing noise — layout tables, decorative icons, redundant wrappers — but they must never be applied to something that can receive focus. If a screen reader user tabs to an element that the AT tree says doesn't exist, the reader either says nothing or behaves unpredictably. The user is stranded at a ghost.

**Rule 5: All interactive elements must have an accessible name.**

A control without a name is announced as its role alone: "button." The user has no idea what the button does. An accessible name is the human-readable label that AT announces alongside the role and state. It comes from visible text content, `aria-label`, `aria-labelledby`, or — for form controls — a properly associated `<label>`. Every focusable, interactive element needs one.

### No ARIA beats bad ARIA

This corollary deserves its own heading because it is counterintuitive. Developers instinctively feel that adding semantic markup is always an improvement. It is not.

A plain `<div>` with no ARIA is ignored by screen readers. It contributes nothing and misleads no one. A `<div role="button">` with no keyboard handling tells a screen reader user "here is a button you can activate" — and then fails to be activatable. The user is told to expect behavior that does not exist. They waste time trying to press Enter and Space. They may assume their AT is broken. They lose trust in the interface.

Bad ARIA is actively harmful. Unsynced state is actively harmful. A `role="combobox"` without the required child roles is actively harmful. Before you add any ARIA attribute, ask whether you can maintain the full contract it implies. If you cannot, a plain element or no enhancement at all is genuinely better.

### Roles, states, and properties — what each layer does

ARIA attributes divide into three categories, and understanding the distinction helps you know which ones require what kind of ongoing maintenance.

**Roles** describe what kind of widget or landmark an element is. `role="button"`, `role="tab"`, `role="dialog"`, `role="navigation"`. Roles are mostly static — you set them once and they stay. Roles carry implicit requirements: a `role="tab"` element is expected to live inside a `role="tablist"`, and the combination implies a specific keyboard pattern. Choosing a role is choosing a contract.

The one important exception is that roles can change when state changes dramatically — but this is advanced territory and almost always a signal that the HTML structure or component design needs rethinking.

**States** describe the current condition of an interactive element. They are dynamic by definition and must be kept synchronized with visible UI reality at all times. The critical states are:

- `aria-expanded` — whether a disclosure, dropdown, or submenu is open or closed
- `aria-checked` — whether a checkbox or radio button is checked, unchecked, or mixed
- `aria-selected` — which option is currently selected in a listbox, tab panel set, or grid
- `aria-disabled` — whether a control is disabled and non-interactive
- `aria-pressed` — whether a toggle button is pressed

These are not set-and-forget. Every time the visible state of the UI changes, the corresponding ARIA state must update in the same JavaScript event handler. If a user clicks a disclosure button and the panel expands, `aria-expanded` must flip from `"false"` to `"true"` at the same moment. Lag, omission, or forgetting to update on close are the most common ARIA bugs in production code.

```mermaid
stateDiagram-v2
    [*] --> Collapsed
    Collapsed --> Expanded: user activates control
    Expanded --> Collapsed: user activates control again
    Expanded --> Collapsed: programmatic close
    note right of Collapsed: aria-expanded="false"
    note right of Expanded: aria-expanded="true"
```

*The ARIA state has exactly two values and must flip in the same handler that changes the visible UI, on every transition.*

**Properties** describe more static relationships and supplementary information. They tend not to change during interaction:

- `aria-label` — an invisible name string, applied directly to the element
- `aria-labelledby` — points to the ID of another element whose text content becomes the name
- `aria-describedby` — points to the ID of an element whose text becomes supplementary description, announced after the name and role
- `aria-controls` — points to the ID of an element that this control governs (common with disclosure buttons and tabs)
- `aria-owns` — declares a parent-child relationship in the AX tree that differs from the DOM structure

Properties set at render time typically need no updating. Their main failure mode is referencing IDs that do not exist, or referencing the wrong element.

### The naming trio in brief

Rung 4 covers accessible name computation in depth. At this rung, the key mental model is the priority order. The browser's accessible name computation algorithm resolves a name from several possible sources. For most elements, the order of precedence is roughly: `aria-labelledby` wins if present, then `aria-label`, then the element's content or associated `<label>`, then title or placeholder as fallbacks.

The practical guidance is:

- **`aria-labelledby`** is the most powerful and most accessible choice when visible text already exists on screen. It connects the control to text the sighted user can also see, so everyone is looking at the same label.
- **`aria-label`** is for when you need an invisible name — icon buttons with no visible text, controls where the visual label isn't markup you can reference. Use it sparingly; it creates a label that only AT users hear, which can diverge from visible UI over time.
- **`aria-describedby`** is for supplementary information — instructions, format hints, error messages — that comes after the primary name and role are announced. It is not a replacement for a label; it adds to one.

### Live regions: announcing changes without focus movement

All the naming and role machinery so far concerns static elements or elements the user directly interacts with. But modern UIs constantly update content dynamically: notification banners appear, status messages update, shopping cart counts change, search results load asynchronously. When these changes happen outside the user's focus, keyboard and screen reader users don't hear them unless something tells the browser to announce them.

That mechanism is the live region.

**`aria-live="polite"`** tells the browser: "When this region's content changes, queue an announcement and deliver it when the user pauses or finishes their current interaction." This is the right choice for the vast majority of dynamic updates — status messages, search-result counts, toast notifications that are informative but not urgent.

**`aria-live="assertive"`** says: "Interrupt whatever the user and their AT are currently doing and announce this immediately." This is a strong intervention. It should be reserved for genuinely urgent, time-sensitive information — a session timeout warning, a critical error preventing task completion. Overusing assertive is the audio equivalent of an alert dialog that can't be dismissed; it becomes noise, and AT users learn to ignore it.

**`aria-atomic="true"`** tells the browser to announce the entire region's content when any part of it changes, rather than announcing only the changed fragment. This matters for regions where partial announcements would be confusing — a "3 items in cart" counter where announcing just "3" without context is meaningless.

The single most common live region bug is adding the region to the DOM at the same time as the content change. Live regions must exist in the DOM — already present and already marked up with `aria-live` — before content is injected into them. If you create the region, inject content into it, and append it all in one operation, many screen readers will not announce it because they haven't had time to register the region as live. The pattern is: render the live region container (empty or with placeholder text) on page load, then update its content later when announcements are needed.

```mermaid
sequenceDiagram
    participant JS as JavaScript
    participant DOM as DOM
    participant AT as Screen Reader

    Note over JS,AT: Broken - created and populated together
    JS->>DOM: Create div with aria-live, fill content, append
    DOM-->>AT: Region appears already populated
    AT--xAT: Never registered as live, no announcement

    Note over JS,AT: Correct - region exists before content
    JS->>DOM: Render empty live region on page load
    DOM-->>AT: Region registered as live
    JS->>DOM: Update text content later
    DOM-->>AT: Change detected, announcement queued
```

*Same end state, different order — the screen reader only hears the update if the region existed first.*

### `aria-hidden`: removing noise from the tree

`aria-hidden="true"` removes an element and its entire subtree from the accessibility tree. AT users will not encounter it at all.

It is genuinely useful in several situations:

- Decorative icons (SVG icons next to labeled buttons, for instance) that would otherwise cause the name to be announced twice or with noise
- Repeated boilerplate (a "read more" link where the article title is already announced by context)
- Purely presentational elements like dividers or background shapes

The hard rule, per the five rules above: never apply `aria-hidden` to anything that can receive focus. If a user tabs to something marked `aria-hidden`, the AT announces nothing. The user is left wondering where their cursor went. This is a disorienting experience that breaks the navigation contract completely.

An important corollary: if you hide a container with `aria-hidden="true"`, check that no focusable elements live inside it. Children inherit the hidden state from the AX tree even if they remain focusable in the DOM.

### The promise model: roles commit you to a contract

Choosing an ARIA role is more than choosing a label. The WAI-ARIA spec defines required and optional states and properties for every role, and the WAI-ARIA Authoring Practices Guide (APG) defines the keyboard behavior patterns that AT users have been trained to expect from each widget type.

When you write `role="tab"`, you are committing to:
- The element is part of a `role="tablist"` parent
- Arrow keys navigate between tabs (not Tab key, which moves between tab panels)
- The selected tab has `aria-selected="true"`; others have `aria-selected="false"`
- The associated panel is referenced via `aria-controls`

If you provide only the role and none of the surrounding structure, state management, or keyboard handling, you have announced a widget type that behaves nothing like users expect. You have broken the contract.

Rung 7 covers the full keyboard patterns for composite widgets — menus, dialogs, comboboxes, tab lists. At this rung, the essential takeaway is: when you choose a role, look up its contract. If you cannot implement the full contract in your current component, either simplify the component to use a native element or use a less complex ARIA pattern. A disclosure widget (`<button>` with `aria-expanded` toggling a region) is simpler than a full menu, and correct disclosure beats a broken menu every time.

### Roles that warrant special caution

**`role="application"`** is historically one of the most misused roles. It tells AT to switch out of its normal browse/reading mode (where users navigate by reading content) and into a mode where all keystrokes are passed directly to the application. This is appropriate for a few genuinely app-like widgets — a full spreadsheet editor, a rich text editor — but almost never for normal page content. Most developers who add `role="application"` are trying to fix a different problem and end up making navigation much worse for AT users. Approach it with deep skepticism.

**`role="presentation"` and `role="none"`** (they are synonyms) neutralize an element's implicit semantics. They are legitimately useful for layout tables and list elements being used as style hooks rather than semantic lists. But they should never be applied to elements that are interactive, labeled, or that have meaningful semantic children.

---

## The workflow (copy this)

Use this process whenever you are reviewing or building a component that uses ARIA, or auditing existing markup.

1. **Enumerate every ARIA attribute in the component.** List every `role`, `aria-*` attribute, and any `tabindex` that isn't `tabindex="0"` or `tabindex="-1"`. Do this first, without judgment.

2. **For each attribute, ask: is there a native HTML element that provides this semantics?** If yes, the answer is almost always to delete the ARIA attribute and replace the element with the native one. A `<div role="button">` becomes a `<button>`. A `<div role="list">` becomes a `<ul>`. A `<div role="navigation">` becomes a `<nav>`. After the replacement, verify that the native element brings all the behavior the div was missing (focus, keyboard, default styling you may need to reset).

3. **For any ARIA you decide to keep, verify the full contract.** Ask:
   - Is this element keyboard reachable? (Does it have a native focusable role, or `tabindex="0"`?)
   - Does it respond to all required keystrokes for its role?
   - Is its state (`aria-expanded`, `aria-checked`, etc.) updated synchronously every time the visible state changes?
   - Does every interactive element have an accessible name?
   - Does no `aria-hidden` element contain or be a focusable element?

```mermaid
flowchart TD
    A["ARIA attribute in component"] --> B{"Native HTML element<br/>provides this semantics?"}
    B -->|Yes| C["Delete ARIA, use the native element"]
    B -->|No| D{"Can you implement<br/>the full contract?<br/>(keyboard, state sync, name)"}
    D -->|Yes| E["Keep + complete the ARIA"]
    D -->|No| F["Simplify the component,<br/>or use no ARIA at all"]
```

*Every attribute gets one of three fates: replaced, completed, or removed — never left half-implemented.*

4. **Check live regions separately.** Confirm that live region containers are present in the DOM on initial render, not inserted with content. Confirm polite vs assertive is appropriate for the urgency of each update. Confirm `aria-atomic` is set where partial announcements would be confusing.

5. **Inspect the AX tree.** Every browser DevTools panel has an accessibility tree view. In Chrome, open DevTools, Elements panel, then the Accessibility pane. In Firefox, the Accessibility panel is a separate DevTools tab. Select your component and read what the tree says. Check role, name, state, and description for each node. This is the ground truth — what AT will receive, independent of the DOM.

6. **Spot-check with a screen reader.** Automated tools catch structural issues but cannot tell you how a screen reader narrates the experience of actually using the component. Tab into it, operate it, and listen. Does the name make sense? Does state change announcements fire? Does the widget behave as its role implies?

7. **Document before/after.** For each ARIA attribute you delete or modify, record what the announcement was before and what it is after. This becomes your ARIA disposition table artifact.

---

## Produce the artifact

The ARIA disposition table is a lightweight audit document. Create one for each component you review. The goal is a record of every decision — why each attribute was there, what you did with it, and what the resulting experience is.

```markdown
# ARIA Disposition Table — [Component Name]

Component: [e.g., "Dropdown navigation menu built with divs"]
Auditor: [name]
Date: [date]
Browser / AT used for verification: [e.g., Chrome + VoiceOver macOS]

---

| Attribute | Element | Why present | Decision | Action taken | Before announcement | After announcement |
|---|---|---|---|---|---|---|
| role="button" | `<div class="toggle">` | Treat div as interactive button | DELETE-FOR-NATIVE | Replace with `<button>` | "toggle button" (no keyboard handling) | "Open menu, button" (Enter/Space work) |
| role="navigation" | `<div class="nav">` | Mark nav region | DELETE-FOR-NATIVE | Replace with `<nav>` | "navigation" (works, redundant ARIA) | "navigation" (same, no ARIA needed) |
| aria-expanded="false" | `<button class="toggle">` | Indicate open/closed state | KEEP+COMPLETE | Already on `<button>`, add JS to toggle on click | "Open menu, button" (never updates) | "Open menu, button, collapsed" → "Open menu, button, expanded" |
| aria-label="Close" | `<button class="x-btn">` | Icon-only close button | KEEP+COMPLETE | Keep; verify icon SVG has aria-hidden | "button" (no name) | "Close, button" |
| aria-hidden="true" | `<button class="icon-btn">` | Remove button from tree | VIOLATION | Remove aria-hidden; add aria-label instead | Button missing from AT entirely | "Settings, button" |
| aria-live="polite" | `<div id="status">` | Announce status updates | KEEP+COMPLETE | Verify container renders on load; check JS update timing | Status changes silent | "3 results found" announced on update |
| role="list" | `<ul class="nav-items">` | Mark as list | DELETE-FOR-NATIVE | Remove role; `<ul>` already is a list | "list" (redundant) | "list" (same, native) |
| aria-describedby="hint" | `<input type="text">` | Link hint text | KEEP+COMPLETE | Verify #hint ID exists in DOM | Name only on focus | "Search, edit text. Press Enter to submit." |

---

## Summary

- Attributes reviewed: 8
- Delete-for-native: 3
- Keep+complete: 4
- Violations corrected: 1
- Remaining ARIA: 4 (all with complete contracts)
```

Adapt the table to your component. The key columns are the decision column (delete-for-native vs keep+complete), the action you took, and the before/after announcement. The before/after column forces you to actually verify the result with the AX tree or a screen reader rather than just reasoning about it.

---

## Pitfalls

**Pitfall 1: Role on a native element that already has that role.**

The tell: `<button role="button">`, `<nav role="navigation">`, `<ul role="list">`. These are harmless but noisy, and they signal that the developer doesn't fully understand what the native element provides. More dangerously, the same habit produces `<button role="link">` — which overrides the native role with a different one that breaks keyboard behavior (links activate on Enter, not Space; buttons on both).

Fix: Remove the redundant role. The native element's implicit role is already correct. Only add an explicit role when the native role differs from what you need.

**Pitfall 2: `aria-expanded` that never updates.**

The tell: A disclosure button or dropdown toggle has `aria-expanded="false"` set in HTML, and it never changes. Screen reader users hear "collapsed" before and after clicking. The panel visibly opens, but the AT state is frozen.

Fix: Add a JavaScript handler on the control's click (and keydown for Enter/Space) that reads the current `aria-expanded` value and toggles it — `button.setAttribute('aria-expanded', isExpanded ? 'false' : 'true')`. The toggle must fire every time the state changes, including programmatic closes.

**Pitfall 3: `aria-hidden` on a focusable element.**

The tell: An icon button, a skip link, or a close button with `aria-hidden="true"`. It exists in the DOM, can receive focus via Tab, but AT announces nothing when it's focused. The user experiences a blank focus state.

Fix: Remove `aria-hidden` from any focusable element. If you want to hide a decorative icon inside a labeled button, apply `aria-hidden` to the icon element only, not the button. If you want the whole element hidden from AT, also make it non-focusable with `tabindex="-1"` and remove it from tab order.

**Pitfall 4: Live region added to the DOM at the same moment as its content.**

The tell: JavaScript creates a `<div aria-live="polite">Status: 3 results found</div>` and appends it to the page when results load. Many screen readers never announce it.

Fix: Render the live region container in the initial HTML with empty content — `<div aria-live="polite" id="status-region"></div>`. When the update fires, change only the text content of the existing element. The screen reader has already registered the region as live and will announce the change.

**Pitfall 5: Role without keyboard handling.**

The tell: A `<div role="button">` or `<span role="button">` that only has a click handler. Keyboard-only users and many screen reader users cannot activate it because it doesn't respond to Enter or Space, and it may not be in tab order.

Fix: For any element with an interactive role that is not natively focusable, add `tabindex="0"` and add keydown handlers for the expected keys. For `role="button"`, that means Enter and Space both trigger the action. Better still: replace with a `<button>` element and remove both the role and the manual event handling.

**Pitfall 6: Overusing `role="application"`.**

The tell: A relatively simple interactive section — an accordion, a tabbed navigation, a date picker — wrapped in `role="application"`. Screen reader users in application mode lose access to all their normal reading and navigation commands. They can only use keystrokes the application explicitly handles.

Fix: Reserve `role="application"` for genuinely application-like widgets where standard document navigation commands genuinely conflict with the widget's operation — full spreadsheet editors, rich text editors, drawing canvases. For most widgets, standard ARIA widget roles with proper keyboard patterns are correct without requiring application mode.

---

## Terms used

- **Accessibility tree (AX tree):** The parallel data structure the browser builds from the DOM and exposes to assistive technologies. ARIA attributes modify what elements contribute to this tree, not what they do in the DOM or visually.

- **ARIA (Accessible Rich Internet Applications):** A W3C specification defining a set of attributes — roles, states, and properties — that authors can add to HTML elements to supplement or override their AX tree contributions when native HTML falls short.

- **Five rules of ARIA:** Authoring rules from the WAI-ARIA spec: (1) prefer native HTML; (2) don't change native semantics unless necessary; (3) interactive ARIA controls must be keyboard operable; (4) don't put role=presentation or aria-hidden on focusable elements; (5) all interactive elements need an accessible name.

- **Role:** An ARIA attribute value or implicit HTML element property that describes what kind of widget or landmark an element is — button, tab, dialog, navigation. Mostly static; implies a keyboard contract.

- **State / value:** A dynamic ARIA attribute describing the current condition of a widget — `aria-expanded`, `aria-checked`, `aria-selected`, `aria-disabled`. Must be kept synchronized with visible UI changes at all times.

- **Accessible name:** The human-readable label announced by AT alongside a control's role and state. Comes from visible text content, a `<label>`, `aria-label`, or `aria-labelledby`.

- **aria-label:** An ARIA property that assigns an invisible name string directly to an element. Used when no visible text label exists — icon buttons, landmark regions needing differentiation. Creates a name AT users hear but sighted users do not see.

- **aria-labelledby:** An ARIA property pointing (by ID reference) to another element whose text content becomes the labeled element's accessible name. Preferred over aria-label when visible text exists, because it connects the control to text all users see.

- **aria-describedby:** An ARIA property pointing (by ID reference) to an element whose text becomes supplementary description, announced after name and role. Used for hints, instructions, and associated error messages.

- **aria-expanded:** An ARIA state indicating whether a collapsible widget (disclosure, dropdown, submenu, accordion panel) is currently expanded or collapsed. Must toggle synchronously with the UI.

- **aria-checked:** An ARIA state for checkbox-like widgets indicating checked, unchecked, or mixed state.

- **aria-selected:** An ARIA state indicating the currently selected item in a listbox, tablist, or grid.

- **aria-hidden:** An ARIA property that removes an element and its subtree from the accessibility tree entirely. Valid for decorative or redundant content; must never be applied to focusable elements.

- **Live region:** A DOM element marked with `aria-live` that, when its text content changes, triggers an announcement to AT users even if focus has not moved to it. Must exist in the DOM before content is injected.

- **aria-live (polite / assertive):** The attribute that designates a live region. `polite` queues the announcement until the user is idle; `assertive` interrupts immediately. Assertive should be reserved for urgent, time-critical messages.

- **aria-atomic:** An attribute on a live region specifying whether the entire region's content should be announced on any change (`true`) or only the changed fragment (`false`).

- **role=presentation / role=none:** ARIA role values that strip an element's implicit semantics from the AX tree without hiding it. Used for layout-only elements; must not be applied to focusable or meaningfully semantic elements.

- **Assistive technology (AT):** Software and hardware that people with disabilities use to interact with digital content — screen readers, switch controls, voice control software, braille displays.

- **Screen reader:** Assistive software that converts on-screen content to speech or braille output. Consumes the accessibility tree, not the visual rendering.

- **Accessible description:** Supplementary information announced by AT after the accessible name and role, typically sourced from `aria-describedby`. Adds context without replacing the name.

- **WAI-ARIA Authoring Practices Guide (APG):** A W3C resource defining recommended keyboard interaction patterns and ARIA role structures for common UI widgets — tabs, menus, dialogs, comboboxes, and more.

- **Roles, states, and properties:** The three categories of ARIA attributes. Roles define widget type (static), states define current condition (dynamic, must sync), properties define relationships and supplementary info (mostly static).

---

## Going deeper

**Read:**
- The WAI-ARIA specification section on the five rules of ARIA use is the authoritative source. Read the rules in their original language alongside the explanation here to sharpen your interpretation.
- The WAI-ARIA Authoring Practices Guide (APG) widget patterns list the required roles, states, and keyboard behavior for every common widget type. Bookmark the patterns for the widgets you build most.
- MDN's ARIA guides cover individual roles and attributes with browser compatibility notes and concrete examples.

**Practice:**
- Take any component in your current codebase that uses ARIA and produce a disposition table for it. The act of enumerating every attribute and making an explicit decision is more instructive than reading alone.
- In Chrome DevTools, open the Accessibility panel and walk the AX tree of a live region. Change the content via the console and watch whether an announcement fires. Try adding the region after the content change and observe the failure.
- Find a component where you suspect aria-expanded is unsynced. Verify by opening the AX tree, operating the toggle, and watching whether the state attribute changes. Then fix it.

**Bridge to Rung 6 — Accessible Forms and Error Messaging:**
Forms are the highest-stakes arena for combining everything you've learned through Rung 5. Every native HTML form element comes with implicit semantics, but form patterns quickly exceed what native elements cover on their own — inline error messages, grouped fields, live validation feedback, custom select widgets. In Rung 6 you will apply the naming trio (`aria-label`, `aria-labelledby`, `aria-describedby`) to real form fields, use `aria-invalid` and live regions to make error messages programmatically associated and announced, and learn why fieldset and legend are the correct grouping mechanism for related inputs. The discipline of completing ARIA contracts — the core skill of Rung 5 — becomes especially consequential when the stakes are a user being unable to submit a form because they never heard the error message.
