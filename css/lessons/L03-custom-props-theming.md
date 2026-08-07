# Custom properties & the cascade with @layer

> CSS custom properties let you name your design decisions once and change them everywhere at once; `@layer` gives you explicit control over which group of rules wins — regardless of specificity.

## Intuition

Think of custom properties like **variables on a whiteboard that every member of a team reads from**. When you erase `--color-accent` and write a new value, everyone who looked at that spot — buttons, badges, borders — instantly sees the new colour. You changed one thing; everything updated.

`@layer` is like **a rule book with numbered chapters**. Whoever wrote chapter 3 can't override chapter 5, even if their argument is more specific. The chapter number wins before specificity is even checked. If something isn't in *any* chapter (unlayered), it automatically outranks every chapter.

`:has()` is the first real **"parent selector"** CSS has ever had. Instead of writing JavaScript to add a class to a parent when a child changes state, you write CSS that says "if this element *contains* a checked checkbox, style it this way."

## What's actually happening

**Custom properties (CSS variables)**

A custom property is a name starting with `--` that you assign a value to and read back with `var()`. They cascade and inherit like any other property. Set them on `:root` and they're available everywhere. Set them on a component and you've overridden just that scope:

```css
:root { --color-accent: #6366f1; }          /* base token */
.card { --color-accent: #f43f5e; }          /* override for this card only */
button { background: var(--color-accent); } /* reads whichever is in scope */
```

The power: one `--color-accent: hotpink` on a theme-switching class changes every element that reads that token. This is how dark-mode CSS theming works without JavaScript rewriting a hundred individual properties.

**`@layer` and cascade layers**

Before layers, the cascade order was: origin (user-agent → user → author) → then specificity → then source order. Specificity meant that a single ID could override a sea of class selectors.

`@layer` adds a new level *above* source order but *below* the author-vs-user-agent distinction. You declare the layer order once:

```css
@layer base, theme;   /* base loses to theme */
```

Rules placed inside `@layer base { … }` will always lose to `@layer theme { … }`, and both will lose to any unlayered rule — even if the layered rule has higher specificity. This lets you write a component's base styles in one layer and know that any theme override placed in a higher-priority layer will always win, with no specificity hacks.

**Modern selectors**

- `:has(selector)` — true if the element contains any matching descendant. The first "parent selector" in CSS. Widely supported since Chrome 105 / Safari 15.4 / Firefox 121.
- `:is(a, b, c)` — matches any of the selectors inside; takes the specificity of the *highest-specificity* argument.
- `:where(a, b, c)` — same as `:is()` but always has zero specificity, making it safe for defaults.

**Logical properties**

Instead of `margin-left`, use `margin-inline-start`. Instead of `padding-top`, use `padding-block-start`. These adapt automatically to writing modes (RTL, vertical text) without extra rules.

## Walkthrough

The PoC has three panels, each isolating one idea.

**Custom properties panel**

Switch between Light, Dark, and Ocean themes. Each theme is a set of five `--color-*` tokens; the live card reads every colour via `var()`. Notice the "Override `--color-accent`" swatches: clicking one injects `--color-accent` at a smaller scope, and only the accent changes while the rest of the card is untouched. This is the single-token-override pattern you'd use in a real design system — a component can customize one part of itself without forking the whole theme.

The token table shows the resolved value of every token in real time, with an "overridden" badge when a local value is in effect.

**:has() panel**

Three cards each contain a checkbox. Check any card. Its border and background update immediately — driven entirely by:

```css
.card:has(input:checked) {
  border-color: #818cf8;
  background: rgba(99, 102, 241, 0.12);
}
```

No JavaScript. No `classList.toggle`. The parent reacts to child state via CSS alone. This pattern replaces the common pattern of wiring an `onChange` to add a class; it also survives framework re-renders without needing effect cleanup.

**@layer panel**

Three rules all target the same `p` element with the same `color` property. The table shows which layer each rule lives in:

- `@layer base` → "gray"
- `@layer theme` → "purple"
- unlayered → "cyan"

The unlayered rule wins, and "cyan" is applied — even though the layered rules came later in source order and might have higher specificity. The cascade order reveal shows the full stack from user-agent up through `!important`, making clear that `@layer` sits just above source order but below origin.

## Tools

- **React (useState)** — drives tab switching and the checkbox toggles; the `:has()` demo shows that in a real app you'd often *not* need React state for this particular interaction at all.
- **CSS custom properties (`var()`)** — the native token system; use in any project that needs theming, dark mode, or per-component token overrides without a CSS-in-JS runtime.
- **`@layer`** — reach for it when you're integrating a third-party stylesheet and need to ensure your overrides always win, or when building a design-system "base → theme → component" layer stack.
- **`:has()`** — use for parent-reacts-to-child patterns: highlighting a form row when its input is invalid, styling a list item when its checkbox is checked, or building accordion headers that respond to their open state.
- **DevTools → Elements → Computed tab** — shows the resolved value of every custom property on the selected element; essential for debugging `var()` chains.
- **DevTools → Elements → Styles tab** — shows which `@layer` a rule belongs to and whether it was overridden; look for the strikethrough and the layer badge next to each rule.
- **DevTools → Elements → Styles → Filter** — type a custom property name to see every rule that sets it and which scope wins.
- **`:root` inspection in DevTools** — select `<html>` and check the Computed tab to see all resolved `--*` tokens; useful when a token isn't inheriting as expected.
- **Browser support tables (MDN / caniuse)** — `:has()` landed in Firefox 121 (late 2023); `@layer` is universally supported from 2022; check before shipping to environments with older pinned browsers.
