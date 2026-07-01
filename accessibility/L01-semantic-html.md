# Semantic HTML

> The browser builds a parallel tree — the **accessibility tree** — from your HTML, and that is the only world screen readers, keyboard users, and assistive tools live in; semantic elements build it correctly, divs largely do not.

## Intuition

Think of your HTML as a building. Sighted visitors see the interior design — colors, sizes, fonts. But the building also needs an **official floor plan** filed with the fire marshal: which room is the lobby, which is an exit, which button opens the lift. That floor plan is the accessibility tree.

When you write `<nav>`, `<main>`, `<h1>`, `<button>`, and `<label>`, you hand the browser a complete, accurate floor plan for free. When you write `<div>` for everything, you hand in a blank page and then wonder why the fire marshal can't route people to the exits.

Semantic HTML is not extra work — it *removes* work. The browser already knows what every semantic element means; you do not have to teach it.

## What's actually happening

Every browser maintains two trees in parallel:

1. **DOM tree** — every node, including all `<div>`s, `<span>`s, and scripts.
2. **Accessibility tree (AX tree)** — a filtered, role-enriched version the browser hands to platform accessibility APIs (MSAA/IA2 on Windows, NSAccessibility on macOS, AT-SPI on Linux). Screen readers, voice control, and switch-access software read *this* tree, not the DOM.

How an element enters the AX tree:

- **Semantic elements carry a native implicit ARIA role** — `<button>` maps to `role="button"`, `<nav>` to `role="navigation"`, `<h2>` to `role="heading" aria-level="2"`, `<a href>` to `role="link"`. The browser adds these automatically.
- **`<div>` and `<span>` have role `generic`** — they appear in the AX tree but carry no semantics. Screen readers cannot announce *what* they are, only *that* they contain text.
- **Interactive semantics require a role + focusability**. A `<div onclick>` is not in the tab order and has no role. Keyboard users skip it entirely. A `<button>` is in the tab order, activates on Enter/Space, and announces itself as a button.

Three specific rules matter most:

- **Landmarks** (`<nav>`, `<main>`, `<header>`, `<footer>`, `<aside>`, `<section>`) let screen-reader users jump between major page regions with a single keystroke. Without them, a user must Tab through every link to reach the content.
- **Heading hierarchy** (`<h1>` → `<h2>` → `<h3>`) gives the page a scannable outline. Screen readers have a "list all headings" shortcut (H key in NVDA/JAWS). A page without real headings forces linear reading.
- **Label association** — `<label for="id">` (or wrapping `<label>`) tells the browser which text describes which input. When a screen reader focuses the input, it announces the label. An unlabelled input announces "edit text" — no context.

## Walkthrough

The PoC presents two views of the same page: **Div soup** (bad) and **Semantic HTML** (good). Toggle between them with the mode buttons.

**Source panel** — shows the raw HTML. In div-soup mode it is red; in semantic mode it is green. Notice: every div-soup "button" uses `onclick`, whereas semantic mode uses `<button type="submit">`. Notice: the image in div-soup has no `alt`; semantic mode gives it a descriptive sentence.

**Accessibility tree panel** — a simplified replica of what DevTools Accessibility → tree would show. In div-soup mode:

- Top-level nodes are `generic (div)` — no landmark role. A screen reader user pressing the landmark shortcut finds nothing.
- The "title" div is `generic (div)` — the heading shortcut (H) finds no headings.
- The input node is `generic (div #email)` — there is no associated label, so the AT announces only "edit text."
- The image node reads back the literal filename `image.jpg` because no `alt` is present.
- Each problem is annotated in red directly on the node.

In semantic mode:

- `navigation (nav)` and `main` appear as landmarks — skip-to-main and landmark navigation work.
- `heading level 1` and `heading level 2` let AT users jump the outline.
- `label → input` and `textbox "Email"` appear as a linked pair — the input announces "Email, edit text."
- `button "Subscribe"` is natively in the tab order.
- `img "Team photo: five people smiling…"` announces the meaningful description.

**Collapse/expand** — click any tree node that has children to expand or collapse it, the same way DevTools lets you explore the AX tree interactively.

**The fix summary bar** at the bottom changes color and text as you switch modes, giving the net diagnosis at a glance.

## Tools

- **React (`useState`, `AnimatePresence`)** — drives the mode toggle and tree expansion; the animated transitions make the before/after difference visceral.
- **Chrome DevTools → Elements → Accessibility tab** — inspect the real AX tree for any element; use it to verify your own semantic HTML is producing the right role and name.
- **Chrome DevTools → Accessibility panel (full-page tree)** — the top-level landmark list; open it to check that your page exposes the expected navigation structure to AT.
- **axe DevTools browser extension** — automated scan that flags missing labels, wrong heading order, missing alt text, and low-contrast text; run it on every page before ship.
- **NVDA (Windows, free) / VoiceOver (macOS, built-in)** — actual screen readers; Tab through your page and press the heading shortcut (H in NVDA) and the landmark shortcut (D in NVDA) to feel what a keyboard-only user experiences.
- **Lighthouse (DevTools → Lighthouse tab)** — accessibility score surfaces the most common violations automatically; use it as a fast smoke-test in CI.
- **`aria-label` / `aria-labelledby`** — ARIA attributes that name elements when no visible label exists (e.g., an icon-only button needs `aria-label="Close"`); add them after exhausting native semantic options, not before.
- **`alt` attribute on `<img>`** — set to a meaningful description for informative images; set to `alt=""` for decorative images so screen readers skip them entirely.
