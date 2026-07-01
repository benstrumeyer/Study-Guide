# Token pipeline

> CSS custom properties are not just variables — structured in three tiers they become a contract: swap a brand file and every component re-themes without touching a single component stylesheet.

## Intuition

Picture an interior-design franchise. The **brand style guide** (Tier 1, *primitive tokens*) says "our orange is exactly Pantone 151 C." The **interior brief** (Tier 2, *semantic tokens*) says "use the brand orange for call-to-action surfaces." The **furniture spec** (Tier 3, *component tokens*) says "the sofa upholstery color = CTA surface color." When the franchise rebrands from orange to purple, you change exactly one number in the brand style guide — every sofa in every location updates automatically because the chain of references propagates the change.

That three-level chain is the token pipeline.

## What's actually happening

A **design token** is a named design decision stored as data, not hard-coded in a stylesheet. The pipeline has three tiers that form a strict reference hierarchy:

**Tier 1 — Primitives.** Raw, context-free values: `--primitive-primary500: #6366f1`. These are the only places an actual colour hex, pixel value, or font name appears. No component ever references a primitive directly.

**Tier 2 — Semantic aliases.** Intent-named aliases that reference primitives: `--color-brand: var(--primitive-primary500)`. Now a component can say "use the brand colour" without knowing what that colour is. Swapping a brand means only changing which primitive each semantic alias points to.

**Tier 3 — Component slots.** Per-component aliases that reference semantic tokens: `--btn-bg: var(--color-brand)`. This extra level lets you override one component's interpretation of the brand without changing the semantic intent for everything else. A "ghost button" variant can override `--btn-bg` to `transparent` locally without touching Tier 2.

The resulting chain looks like:

```
button { background: var(--btn-bg); }
:root  { --btn-bg: var(--color-brand); }
:root  { --color-brand: var(--primitive-primary500); }
:root  { --primitive-primary500: #6366f1; }
```

To re-theme, you only change the `:root` block for Tier 1. CSS resolves the rest at paint time — zero JavaScript involved in the themed component itself.

**Naming convention.** A consistent naming system prevents the "what does this token mean?" confusion that makes ad-hoc custom properties brittle. The pattern `--<tier>-<category>-<variant>` encodes meaning at a glance: `--color-brand-subtle`, `--radius-control`, `--font-base`. Token systems like Style Dictionary formalize this at build time.

## Walkthrough

The demo has two axes: **brand** (Acme / Nova / Forge) and **pipeline stage** (Tier 1 → Tier 2 → Tier 3 → Preview).

**Brand switcher.** Each brand defines a different set of raw primitive values — a different primary hue, border-radius personality (rounded pill for Nova, sharp for Forge), and font family. These map to the same semantic names so components are unaware which brand is active.

**Tier 1 — Primitive tokens.** Displays the raw `:root` custom properties generated for the active brand. Notice that the keys are the same across brands (`--primitive-primary500`, etc.) — only the values differ. This is the only block that changes per brand.

**Tier 2 — Semantic aliases.** Shows how intent names (`--color-brand`, `--color-surface`, `--radius-control`) alias the primitives. The values shown are real CSS `var()` references — nothing is resolved here. This tier is *brand-agnostic* in its declaration; it gets its meaning from whichever Tier 1 block is loaded.

**Tier 3 — Component tokens.** Shows slot names scoped to components (`--btn-bg`, `--card-border`, `--input-border`). All values are `var(--semantic-token)` references. A component developer writes selectors against these slots and never looks at Tier 1.

**Preview.** A live card containing a button, badge, and input field. All styles are applied via `el.style.setProperty(...)` mirroring what a build step would write into a `:root` block. Switch brands on the left — watch the colour, radius, and font family change across every element simultaneously. No component JSX changes. The "Active brand" readout confirms which raw values are in effect.

**Copy button.** Each token block has a Copy button to grab the raw CSS declarations — showing that the output of a real token build step is just a block of `:root { ... }` declarations you paste or inject.

## Tools

- **CSS custom properties (`var()`)** — the runtime mechanism that makes the chain work; the browser resolves the reference chain at computed-value time, which is why swapping a `:root` variable instantly re-themes every consuming rule. Use DevTools → Elements → Computed to inspect the final resolved value at any element.
- **Style Dictionary** — the industry-standard build tool for design tokens; takes a JSON/YAML token source and transforms it to CSS custom properties, JS constants, iOS strings, Android XML, etc. Use it when you need one source of truth distributable to multiple platforms.
- **CSS `@layer`** — pairs with the token pipeline to control cascade precedence; define a `tokens` layer below a `components` layer so component-level overrides win without needing higher specificity. Use it to prevent token defaults from fighting component overrides.
- **Chrome DevTools → Elements panel → Styles tab** — shows the full custom-property inheritance chain; hover a `var()` reference to see its resolved value. Essential for debugging a broken re-theme.
- **Chrome DevTools → Elements panel → Computed tab** — shows the final resolved value of every CSS property after the variable chain resolves. Use it when a component isn't picking up a token change to find exactly where the chain breaks.
- **Chrome DevTools → CSS Overview** — audits all custom properties declared on the page and highlights unused or overridden ones. Use it to find token sprawl in an aging design system.
- **`document.documentElement.style.setProperty(name, value)`** — the JS API for patching a single token at runtime (e.g. for live theming UIs or A/B tests). Avoid using it in production components — it belongs in the theme bootstrap script only.
- **Figma Tokens / Token Studio** — design-side counterpart; lets designers author tokens in Figma and sync them to the JSON source consumed by Style Dictionary, keeping design and code in lockstep.
- **Storybook** — renders component previews against each brand's token file, so QA can verify every brand permutation without a full app deploy. Use it as the first integration point for a new brand.
