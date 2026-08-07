# Accessible combobox

> A combobox is not an input with a dropdown — it is a contract between your markup, the browser's accessibility tree, and the assistive technology reading that tree aloud to a person who cannot see your UI.

## Intuition

Picture a telephone operator in an old hotel. You pick up the handset (focus the input) and say "Give me France" (type). The operator scans the directory (the listbox) and says "I found 1 match: France" (the live region announces the count). You say "Yes, that one" (press Enter). The operator says "Connected to France" (the selection is committed and announced).

Without the right protocol, the caller is deaf: the handset exists (the input renders), the directory exists (the dropdown renders), but the line is dead — the screen reader cannot see the connection. **ARIA roles and states are that protocol.** They don't change pixels; they change what the accessibility tree exposes to the AT.

## What's actually happening

Browsers build two trees from your HTML: the **DOM tree** (visual rendering) and the **accessibility tree** (semantic meaning). Screen readers — VoiceOver, NVDA, JAWS — navigate the accessibility tree. A `<div>` with a click handler is invisible to that tree. An `<input role="combobox">` with the right attributes wires the AT into everything happening in your widget.

### The ARIA combobox pattern (WAI-ARIA 1.2)

Three elements must be connected:

1. **`input[role="combobox"]`** — the text field. It carries:
   - `aria-expanded` (`"true"` / `"false"`) — announces whether the list is open.
   - `aria-controls="<listboxId>"` — points at the listbox, so the AT knows which element is the popup.
   - `aria-activedescendant="<optionId>"` — tells the AT which option is currently highlighted **without moving DOM focus** off the input. This is the trick that lets arrow keys work without visual focus jumping.
   - `aria-autocomplete="list"` — tells the AT the list is filtered by what you type.

2. **`ul[role="listbox"]`** with **`li[role="option"][aria-selected]`** children — the dropdown. Each option needs a stable `id` so `aria-activedescendant` can reference it.

3. **`div[role="status"][aria-live="polite"]`** — a live region. When the filter changes, updating its text content causes the AT to announce the new count at the next polite pause ("3 options available"). Without this, a screen reader user typing in the box hears nothing.

### Why DOM focus stays on the input

Naively you might try to move real focus to the list option on ArrowDown. This breaks: typing no longer updates the filter, and AT reads the option's text, not the input's value, which disorients the user. The WAI-ARIA combobox pattern keeps focus pinned to the input and uses `aria-activedescendant` as a *pointer* — the AT reads the referenced option without the browser moving focus. Visually you highlight the option with CSS; aurally the AT announces it via the pointer.

### The `onMouseDown` → `preventDefault` trick

When the user clicks a listbox option, the input fires `onBlur` first, which would close the dropdown before `onClick` fires on the option. `e.preventDefault()` on `mousedown` prevents the blur, so the click lands, then the selection commits, then the list closes cleanly.

## Walkthrough

**The combobox input (top left)** — type any country name to filter the 95-country list. The border turns purple-ish when focused; the `aria-expanded` attribute in the live inspector immediately flips to `"true"`.

**The dropdown listbox** — opens below the input. Each `<li>` carries `role="option"` and a unique id so `aria-activedescendant` can point at it. The currently highlighted option gets a purple highlight via CSS and has its id written into `aria-activedescendant` on the input — this is what the screen reader reads aloud.

**Keyboard navigation** — ArrowDown/Up moves the highlight through options; the audit log shows each `aria-activedescendant` update in real time. Enter commits the selection; Escape closes (or clears if already closed); Tab closes without selecting. These four keys are the entire keyboard contract AT users rely on.

**The toggle and clear buttons** — both have `tabIndex={-1}` so they don't steal tab focus from the input, and both have `aria-label` so they're announced correctly to AT. The toggle also carries its own `aria-expanded` + `aria-controls`.

**The live status region** — a `div[role="status"][aria-live="polite"]` with `aria-atomic="true"`. Its text is set to "N options available" on each filter change. The `sr-only` Tailwind class hides it visually; AT reads it at the next polite pause. A visible mirror sits below the input for sighted users.

**The live ARIA inspector (bottom left)** — shows the actual attribute values on the input element right now: `role`, `aria-expanded`, `aria-activedescendant`, `aria-autocomplete`, `aria-controls`. Watch `aria-activedescendant` fill in as you arrow through the list.

**The interaction audit log (right)** — every keyboard event, every ARIA state change, every selection, and every close is logged with its category (key / aria / select / close) so you can follow exactly which action produced which ARIA update. This is the instrumentation you'd use to verify a combobox works correctly before running axe.

**Edge cases covered:** filtering to zero results shows "No results" in the list (not an error state — just a message); clearing clears both the visual value and `selectedValue`; clicking outside closes via `onBlur` (with the `relatedTarget` guard); the dropdown scroll-into-view effect ensures the highlighted option is always visible even at position 90 in a long list.

## Tools

- **React (`useId`, `useRef`, `useCallback`, `useEffect`)** — `useId` generates stable unique ids for `aria-controls` / `aria-activedescendant` without collisions in a multi-instance page; `useRef` gives direct DOM access for scrollIntoView without a state round-trip.
- **`aria-activedescendant`** — the core technique for keyboard-navigable listboxes that keep focus on the input; use whenever you need arrow-key navigation without physically moving focus.
- **`role="status"` + `aria-live="polite"`** — the correct live region for non-critical, informational announcements (search result counts, status messages); use `aria-live="assertive"` only for urgent errors that must interrupt.
- **WAI-ARIA Authoring Practices Guide (APG)** — the combobox pattern at `aria.w3.org/apg/patterns/combobox/` is the authoritative keyboard contract; use it as a checklist before shipping any custom widget.
- **axe DevTools (browser extension)** — run on any page to surface ARIA violations, missing labels, and contrast failures; integrate `axe-core` into your test suite (`jest-axe` / `vitest`) to gate PRs.
- **Chrome DevTools → Accessibility panel** — inspect the accessibility tree for any element: see its computed role, name, description, and all ARIA properties as the AT sees them; use it when `aria-activedescendant` doesn't seem to be wiring up correctly.
- **VoiceOver (macOS/iOS)** — enable with Cmd+F5; use Safari for best results; navigate with VO+arrow keys to hear what the combobox announces at each step.
- **NVDA (Windows, free)** — pair with Firefox or Chrome; use Browse mode (arrow keys) and Forms mode (Tab/Enter) to verify the combobox switches modes correctly on focus.
- **JAWS** — the most common AT in enterprise/government; behavior can differ from NVDA on edge cases like `aria-activedescendant` across shadow DOM.
- **`prefers-reduced-motion` media query** — disable the dropdown open/close animation for users who request reduced motion; Framer Motion supports this via the `useReducedMotion` hook.
