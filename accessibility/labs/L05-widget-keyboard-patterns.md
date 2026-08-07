# Widget keyboard patterns

> Custom interactive widgets — tabs, menus, listboxes — must behave like native controls for keyboard users: one Tab stop into the group, arrow keys to move within it, and one Tab stop out.

## Intuition

Think of the controls on a car stereo. The whole stereo is one thing you reach with your hand (one Tab stop). Once your hand is there, you twist the knob or press buttons to cycle through stations — you don't take your hand off and re-reach for every single preset. The knob itself "remembers" the last position.

That is **roving tabindex**: the widget as a whole is one stop in the Tab order. Inside it, arrow keys move a virtual "cursor" from item to item. The item that has the cursor is the one with `tabIndex={0}`; everything else is `tabIndex={-1}` (reachable by script, invisible to Tab). Press Tab again and you leave the widget entirely — just like lifting your hand off the stereo.

## What's actually happening

Every focusable HTML element sits in the **Tab order** — the sequence Tab walks through a page. The two relevant values of `tabIndex` are:

- `tabIndex={0}` — element is in the natural Tab order; the browser will stop here.
- `tabIndex={-1}` — element is *programmatically* focusable (you can call `.focus()` on it) but the browser will skip it during Tab navigation.

The **roving tabindex pattern** (also called "managed focus") works like this:

1. Exactly one item in the widget holds `tabIndex={0}` at any moment — the "active" item.
2. All other items hold `tabIndex={-1}`.
3. When the user presses ArrowRight/Down, your `keydown` handler calls `.focus()` on the next item **and** updates which item gets `tabIndex={0}`.
4. Because focus and tabIndex move together, Tab always lands on — and exits from — the currently active item.

The WAI-ARIA Authoring Practices Guide (APG) codifies the exact key bindings per widget type:

| Widget | Move keys | Wrap? | Extra |
|---|---|---|---|
| Tabs (horizontal) | `←` `→` | optional | `Home` / `End` |
| Menu / menubar | `↑` `↓` | yes | `Esc` closes |
| Listbox | `↑` `↓` | no | `Space` selects |
| Toolbar | `←` `→` | no | `Home` / `End` |

All follow the same roving-tabindex mechanism — only the axis and edge behavior differ.

**ARIA roles and states** complete the contract:
- A `tablist` contains `tab` elements; the selected tab has `aria-selected="true"` and controls its `tabpanel` via `aria-controls`.
- A `menu` / `menubar` contains `menuitem` elements; a trigger button carries `aria-haspopup="menu"` and `aria-expanded`.

Screen readers use these roles to switch into their "forms mode" or "application mode", where they stop intercepting arrow keys and let the page handle them — which is exactly what roving tabindex requires.

## Walkthrough

The PoC shows two APG-correct widgets side by side, with a live key-event log so you can see every keystroke registered.

### Tabs widget

Three tabs — *Overview*, *Technique*, *Why it matters* — make up a `role="tablist"`. Tab into the tab strip: you land on the active tab (the only one with `tabIndex={0}`). Press `→` or `←` to move; `Home` jumps to the first tab, `End` to the last. The tab strip does **not** wrap at edges (by APG recommendation for tabs). The selected tab's panel is shown below; it is itself focusable (`tabIndex={0}`) and receives focus when you Tab past the tab strip.

### Menu widget

Click (or press `Enter` / `Space` / `↓`) on "Edit menu" to open a dropdown `role="menu"`. Focus immediately moves to the first item. Press `↓` / `↑` to navigate; `Home` / `End` jump to edges. Press `Enter` or `Space` to activate an item — the menu closes and focus returns to the trigger button. Press `Escape` to dismiss without activating. Clicking outside (the `onBlur` + `relatedTarget` check) also closes the menu and returns focus.

### Key-event log

Every navigation keystroke bubbles up to a listener on the root container and appears in the log with a timestamp. Watch it while you keyboard through both widgets — you can confirm `Home`, `End`, and `Escape` are all firing and being handled (note: `e.preventDefault()` stops scroll/browser behavior for arrow keys, but the event still shows in the log).

### Edge cases to notice

- Clicking a tab also updates the roving index, so the next Tab press lands correctly.
- The menu uses `onBlur` with `relatedTarget` containment — not a global `mousedown` listener — to detect outside clicks while keeping focus management sound.
- Both widgets use `focus-visible` rings, not plain `focus`, so mouse users don't see outlines while keyboard users always do.

## Tools

- **React `useRef` array** — holds references to every item DOM node so `moveTo(i)` can call `.focus()` directly; use this pattern any time you need imperative focus control in React.
- **`tabIndex` attribute** — set to `0` on the active item, `-1` on all others; the browser's Tab order is driven by this live attribute, so changing it immediately changes navigation behavior.
- **`e.preventDefault()` on arrow keys** — prevents the page from scrolling while you navigate a widget; always call it for `ArrowUp/Down/Left/Right` inside a managed widget.
- **`aria-selected` / `aria-expanded` / `aria-controls`** — ARIA state attributes that screen readers announce; without them, a sighted interaction pattern is invisible to AT users.
- **WAI-ARIA APG (aria.w3.org/apg)** — the canonical patterns reference; look up any widget type here before building it to get the correct key bindings and role/state requirements.
- **Chrome DevTools → Accessibility panel** — shows the full accessibility tree for any selected element; use it to verify roles, states, and `tabIndex` values match what you expect.
- **axe DevTools (browser extension)** — automated rule checker; catches missing `aria-controls`, incorrect role nesting, and missing labels in seconds; run it after every widget build.
- **VoiceOver (macOS: `⌘F5`) / NVDA (Windows, free)** — the real screen readers; turn one on and Tab through your widget to verify announcements; automated tools miss behavioral issues that only appear when AT is driving focus.
- **`document.activeElement`** — query it in the browser console to check which element actually has focus at any point; indispensable when focus seems to disappear during open/close transitions.
