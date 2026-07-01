# Keyboard focus navigation

> A page that works by mouse but breaks on a keyboard is inaccessible to millions of users — fixing it is simple once you understand tab order, focus rings, and skip links.

## Intuition

Picture driving in an unfamiliar city. The **focus ring** is your GPS dot — you always know exactly where you are. If someone hid the dot, you'd have to guess. Now imagine the city has a highway on-ramp that lets you skip 20 traffic lights straight to downtown — that's the **skip link**. And **tab order** is the sequence the GPS routes you through intersections: normally it matches the street layout (the DOM), but if someone drew the map in a bizarre order you'd be going in circles.

Keyboard users navigate your entire page using only the Tab key (forward), Shift+Tab (backward), Enter (activate), and arrow keys (within components). Every design decision that affects focus is either helping or fighting them.

## What's actually happening

**Tab order** follows the DOM order of focusable elements — anchors with `href`, buttons, inputs, selects, and anything with a non-negative `tabindex`. The browser builds this sequence automatically. You can break it by:
- Using CSS `order` / `flex-direction: row-reverse` to visually reorder elements without touching the DOM (visual order ≠ tab order).
- Adding `tabindex` values above 0, which creates a separate sorted group that fires before the natural order — almost always a mistake.

**Visible focus ring** is CSS. Browsers draw a default outline on `:focus`, but many codebases add `outline: none` globally to "fix" ugly focus rings on mouse click. The modern fix is `:focus-visible` — browsers only show the ring when the user is navigating by keyboard, not when clicking. React + Tailwind's `focus:ring-*` utilities use `:focus-visible` under the hood.

**Skip links** solve a real problem: a page with 50 nav links means a keyboard user must press Tab 50 times before reaching the first content element. A skip link is an anchor at the very top of the DOM that is visually hidden (via negative translate or clip) but becomes visible when it receives focus. Clicking it programmatically moves focus to the main content region. The target needs `tabindex="-1"` so `element.focus()` works on a non-interactive element.

## Walkthrough

The PoC renders a minimal page — header, nav, main content area, buttons, and a search input — inside an interactive shell.

**Skip link:** The "Skip to main content" link sits at the very top of the DOM, so it is always the *first* Tab stop. It is off-screen until focused (Tailwind `-translate-y-16` → `focus:translate-y-0`). Activating it calls `mainRef.current.focus()` and logs the jump in the focus log. You will see the violet banner appear in the content area confirming the jump worked.

**Tab order:** Press Tab from anywhere on the page. The focus log shows each element in the order the browser delivers focus — this is DOM order. Every interactive element has an explicit `focus:ring-2 focus:ring-violet-400` rule so you can follow along visually.

**Toggle focus ring OFF:** Click "Focus ring OFF (bad)". Now press Tab again. You will see focus log entries keep appearing — focus is still moving — but you cannot tell which element is active. This is the exact experience of millions of keyboard-only and assistive-technology users on sites that do `* { outline: none }`.

**`tabIndex="-1"` on `<main>`:** The main element is not natively focusable (it is not a button or anchor), so we add `tabIndex="-1"`. This makes it programmatically focusable (so the skip link can land there) but keeps it out of the natural Tab sequence (a value of `-1` means "reachable by script, not by Tab").

**`aria-current="page"`:** The active nav link gets `aria-current="page"`. Screen readers announce "About, link, current page" — sighted users get this from visual styling; keyboard users navigating by screen reader get it from the ARIA attribute.

## Tools

- **React `useRef` + `element.focus()`** — the mechanism behind skip links; reach for it whenever you need to move focus programmatically (modal opens, route change, error summary).
- **CSS `:focus-visible`** — shows focus rings only during keyboard navigation; Tailwind's `focus:` utilities map to this; use it as a direct replacement for `outline: none` hacks.
- **`tabindex="-1"`** — makes any element programmatically focusable without inserting it into the Tab sequence; use on modal containers, landmark regions, and error summaries.
- **`tabindex="0"`** — adds a custom element to the natural Tab order; use for interactive widgets built from `<div>` or `<span>` that you've given full keyboard interaction.
- **Chrome DevTools → Accessibility panel** — shows the accessibility tree and the computed `tabIndex`; use it to verify that your Tab order matches the DOM order you intended.
- **DevTools → Elements → `:hov` (Force element state → `:focus`)** — freeze the focus ring on any element so you can inspect and style it without holding a key.
- **axe DevTools browser extension** — automated scan that flags missing focus indicators, skip-link issues, and `tabindex > 0` misuse; run it after every UI change.
- **Manual Tab-key test** — open your page, disconnect your mouse mentally, and Tab through the whole thing; if you lose track of where you are even once, you have a focus-ring problem.
- **VoiceOver (macOS) / NVDA (Windows)** — the real end-to-end test; Tab through the nav and listen for the `aria-current` announcement and the skip-link label.
