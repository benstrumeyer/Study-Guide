# L05 — Consuming Design Tokens in Code

> **Stop hardcoding values**: a design token is a named constant for a design decision — consume the name everywhere and theming becomes a binding swap, not a rewrite.

**Tier:** Intermediate  ·  **Lesson handle:** Refactor the Rung-4 screen so every hardcoded value becomes a token (primitive layer + semantic alias layer), then prove the system by adding a dark mode or second brand by changing only token bindings, touching no component CSS.

---

## Intuition

Think about what happens in a large codebase when a programmer scatters magic numbers everywhere. `if (status === 3)` appears in twelve files. Nobody remembers what 3 means. One day the meaning of 3 changes, and someone has to grep the codebase, update half the occurrences, and miss two. The fix for magic numbers is named constants: `const STATUS_PENDING = 3`. Name the concept, use the name.

Design values have the exact same problem. A hex color `#1D4ED8` appears in forty stylesheets. When the brand refreshes, a developer does a find-and-replace, but the shade used for links turns out to be `#1D4ED8` in some files and `#1e50d9` in others because a designer once eyedropped something slightly off. The button border is `#1D4ED8` in one file and `blue` in another. Nobody is confident the replace was complete. The new brand ships, four weeks later a customer screenshots a forgotten modal that still shows the old blue.

A design token is the named constant for a design decision. Instead of `color: #1D4ED8`, you write `color: var(--color-action-primary)`. The hex lives in exactly one place — the token definition file — and every surface that wants "action primary" points at the name. When the value changes, you change one line. Everything consuming the name gets the new value for free, automatically, with certainty.

That is the core trade. You give up the convenience of typing a raw value in the moment; you gain a system where the value is owned by its name and the name is consumed everywhere. The inconvenience is small and one-time. The payoff compounds with every surface you build.

---

## What's actually happening

### What a token actually is

A design token is a named design decision stored as data. Three things are true of every token:

**Named.** The name carries meaning. It isn't `#1D4ED8`. It might be `blue-700` at the primitive level, or `color-action-primary` at the semantic level. The name communicates either the raw fact (the shade) or the role (the purpose).

**Platform-agnostic.** The canonical home of a token is a data file — commonly JSON, YAML, or a custom structured format. From that data file you generate whatever the platform needs: CSS custom properties for the web, a theme object for a component library, platform-specific constants for native. The same token vocabulary governs all surfaces because it lives upstream of any syntax.

**Consumed as a variable.** In the final CSS (or JS, or native), a token shows up as a reference, not a literal. On the web this is most commonly a CSS custom property: `var(--color-action-primary)`. In a JS-based styling system it might be a key in a theme object: `theme.colors.actionPrimary`. The implementation detail varies; the idea is invariant.

### The two tiers: primitives and semantics

This is the most important concept in token architecture, and it is also the most commonly skipped. Codebases that skip it end up with token systems that feel cumbersome and still require find-and-replace at theme time.

**Tier one: primitive tokens.** These are raw-value tokens. They have no role meaning. They simply name a value. `blue-500` is the fifth step of the blue ramp. `space-4` is four times the base unit. `font-size-base` is whatever the base font size is. `radius-md` is a medium corner radius. Primitives are the palette — every color in the ramp, every step of the spacing scale, every size on the type scale. They answer the question: "what values exist in this system?"

```
/* Primitive tokens — named values, no role */
--blue-100: #dbeafe;
--blue-200: #bfdbfe;
--blue-300: #93c5fd;
--blue-400: #60a5fa;
--blue-500: #3b82f6;
--blue-600: #2563eb;
--blue-700: #1d4ed8;
--blue-800: #1e40af;
--blue-900: #1e3a8a;

--gray-50:  #f9fafb;
--gray-100: #f3f4f6;
--gray-200: #e5e7eb;
--gray-300: #d1d5db;
--gray-400: #9ca3af;
--gray-500: #6b7280;
--gray-600: #4b5563;
--gray-700: #374151;
--gray-800: #1f2937;
--gray-900: #111827;

--space-1: 4px;
--space-2: 8px;
--space-3: 12px;
--space-4: 16px;
--space-5: 20px;
--space-6: 24px;
--space-8: 32px;
--space-10: 40px;
--space-12: 48px;
--space-16: 64px;
```

**Tier two: semantic (alias) tokens.** These are tokens named by role, not by value. A semantic token points at a primitive. `color-text-primary` might point to `gray-900`. `color-text-muted` might point to `gray-500`. `color-action-primary` might point to `blue-600`. `color-surface-default` might point to `gray-50`. They answer the question: "what purpose does this value serve?"

```
/* Semantic tokens — role aliases pointing at primitives */
--color-text-primary:    var(--gray-900);
--color-text-secondary:  var(--gray-600);
--color-text-muted:      var(--gray-400);
--color-text-disabled:   var(--gray-300);
--color-text-inverse:    var(--gray-50);
--color-text-link:       var(--blue-600);
--color-text-danger:     var(--red-600);

--color-surface-default: var(--gray-50);
--color-surface-raised:  var(--white);
--color-surface-sunken:  var(--gray-100);
--color-surface-overlay: var(--white);

--color-border-default:  var(--gray-200);
--color-border-focus:    var(--blue-500);
--color-border-danger:   var(--red-500);

--color-action-primary:         var(--blue-600);
--color-action-primary-hover:   var(--blue-700);
--color-action-primary-text:    var(--white);
```

The critical rule: **components consume semantic tokens, not primitives.** A button's background is `var(--color-action-primary)`, not `var(--blue-600)`. A paragraph's color is `var(--color-text-primary)`, not `var(--gray-900)`.

Why? Because the semantic name is stable. The primitive it points to can change. When you build a dark mode, you do not touch the button. You repoint `--color-action-primary` from `blue-600` to `blue-400` (because dark surfaces need a lighter shade for the same visual weight). The button, every card, every modal that has an action button — they all update simultaneously because they all consumed the role name, not the value.

If components consumed `var(--blue-600)` directly, you would have to find every component that uses "action primary blue" and change it individually. You're back to the magic-number problem.

```mermaid
flowchart LR
  P["Primitive token<br/>--blue-600: #2563eb"] --> S["Semantic token<br/>--color-action-primary: var(--blue-600)"]
  S --> C["Component CSS<br/>background: var(--color-action-primary)"]
  T["Dark-mode override<br/>--color-action-primary: var(--blue-400)"] -.->|"repoints, component untouched"| S
```
*Components consume the semantic name; only the binding to a primitive changes per theme.*

### Token categories beyond color

Engineers new to tokens fixate on color. Color tokens are the most visible, but a complete system tokenizes every category of design decision:

**Spacing tokens.** Padding, margin, gap, and layout dimensions should come from the spacing scale, not from arbitrary pixel values. `padding: var(--space-4) var(--space-6)` is correct. `padding: 16px 24px` is a hardcoded value that belongs in a token.

**Typography tokens.** Font size, font weight, line height, and letter spacing. Rather than `font-size: 14px; line-height: 1.5; font-weight: 500`, a well-tokenized system exposes either individual tokens (`--font-size-sm`, `--line-height-normal`) or composite tokens that bundle a text style (`--text-style-body-sm`). The individual approach gives more granular control; the composite approach enforces that sizes, weights, and line-heights travel together as a set.

**Radius tokens.** Border radii for components. `--radius-sm`, `--radius-md`, `--radius-lg`, `--radius-full`. One source of truth for how rounded or sharp the system feels.

**Shadow tokens.** Elevation levels. `--shadow-sm`, `--shadow-md`, `--shadow-lg`. Components like cards, dropdowns, and modals use these to convey depth consistently.

**Z-index tokens.** Stacking layers. `--z-index-modal`, `--z-index-tooltip`, `--z-index-overlay`, `--z-index-sticky`. Without these, z-index values end up as arbitrary large integers scattered through stylesheets — the classic 9999 problem.

**Motion tokens.** Transition duration and easing curves. `--duration-fast: 100ms`, `--duration-normal: 200ms`, `--easing-standard: cubic-bezier(0.4, 0, 0.2, 1)`. Consistent motion makes a UI feel considered rather than janky.

### Why the two-tier indirection pays off

It can feel like extra work to define primitives and then also define semantic aliases that point at them. Here is the clearest way to think about whether it is worth it.

Imagine you have fifty components. Each one has a background color, a text color, a border color, and a focus ring color. That is two hundred color references across the codebase. Now you need to support dark mode.

Without a semantic layer: you must evaluate all two hundred references, decide which primitive they should become in dark mode, and make changes across every component. Dark mode is a code change to every component.

With a semantic layer: you change the token bindings. `--color-surface-default` switches from `gray-50` to `gray-900`. `--color-text-primary` switches from `gray-900` to `gray-50`. Every component that consumed `color-surface-default` and `color-text-primary` now renders correctly in dark mode. Dark mode is a data change to the token file, not a code change to any component.

The math is stark. The indirection looks like extra abstraction. It is. It is the right abstraction because design decisions change in systematic ways, not component-by-component. A theme swap is a systematic change. Semantic tokens make systematic changes free.

### How tokens reach the browser

The canonical token definitions live in a data file (JSON, YAML, or a dedicated format). From there they reach the browser (or native platform) through one of three paths:

**Path 1: Hand-authored CSS custom properties.** For smaller systems or teams without a build step, you write the CSS custom properties directly in a `:root` block in a global stylesheet. This is the most direct path and perfectly adequate for many projects.

```css
:root {
  /* Primitives */
  --blue-600: #2563eb;
  --gray-900: #111827;
  /* ... */

  /* Semantics */
  --color-action-primary: var(--blue-600);
  --color-text-primary:   var(--gray-900);
  /* ... */
}
```

**Path 2: A theme object in a component system.** Many component libraries and styling solutions expect a theme object — a structured JavaScript/TypeScript object — that the library's runtime uses to resolve values. You construct this object from your token definitions. Components access it through the library's theming API (a context provider, a hook, a prop). The mechanism varies by library; the concept is the same.

**Path 3: A token build step.** For larger systems, a build tool reads your source token data and outputs platform-specific artifacts: a CSS custom properties file, a JS/TS constants file, a Swift file, a Kotlin file. This keeps the source of truth as plain data and generates whatever each platform needs. You never manually maintain multiple platform-specific files; you maintain the data and let the build step handle derivation.

The house format deliberately does not name specific tools or version numbers here, because the space changes and the concept is more durable than any implementation. What matters: wherever your tokens live, they flow into the codebase as variables, not literals.

### Theming: light/dark and brand variants as binding swaps

Once components consume semantic roles, theming is mechanical.

**Light/dark modes** work by providing a second set of semantic-to-primitive mappings. In light mode, `color-surface-default → gray-50`. In dark mode, `color-surface-default → gray-900`. You apply the dark-mode bindings by adding a class to the root element or by responding to `prefers-color-scheme`. The components are untouched.

```css
:root {
  --color-surface-default: var(--gray-50);
  --color-text-primary:    var(--gray-900);
  --color-action-primary:  var(--blue-600);
}

[data-theme="dark"],
@media (prefers-color-scheme: dark) {
  :root {
    --color-surface-default: var(--gray-900);
    --color-text-primary:    var(--gray-50);
    --color-action-primary:  var(--blue-400);
  }
}
```

**Brand variants** work the same way. If your product white-labels to multiple customers, you give each customer a different semantic binding file. Customer A's `color-action-primary` points to `blue-600`. Customer B's points to `green-600`. Swap the file; every component reflects the new brand. No component was touched.

This is not magic. It is the natural consequence of designing the token architecture correctly — specifically, ensuring that the semantic layer is the only layer components see.

---

## The workflow (copy this)

This workflow assumes you have a screen built with hardcoded values (the Rung-4 output) and want to refactor it to a token-based system, then prove it works by adding a second mode.

**Step 1: Audit your hardcoded values.**
Go through every CSS file or style block for the screen. Collect every literal value: hex colors, pixel values for spacing, font sizes, font weights, line heights, border radii, box shadows. Write them down in a list. You are looking for every magic number.

**Step 2: Define your primitive tokens.**
For each category (color, space, type, radius, shadow), build a primitive scale. Colors become named ramp steps. Spacing values become scale steps from your base unit. Font sizes become named sizes. This does not need to be exhaustive on day one — cover the values you actually have. Name them by what they are: `blue-600`, `space-4`, `font-size-sm`.

Write these as CSS custom properties on `:root` (or as an equivalent data structure if your stack uses a theme object).

**Step 3: Define your semantic token layer.**
Look at each primitive you collected and ask: what is this used for? Group usages by role. Background colors, text colors, border colors, interactive action colors, semantic status colors. Give each role a name that describes its purpose: `color-surface-default`, `color-text-primary`, `color-border-focus`, `color-action-primary`.

Write semantic tokens as aliases pointing at primitives. Do not assign raw hex values to semantic tokens — they must point at named primitives. This keeps the two-tier chain intact.

**Step 4: Rewire components to semantic tokens only.**
Go through your CSS and replace every hardcoded literal with the appropriate semantic token reference. Use `var(--color-text-primary)`, not `var(--gray-900)`, not `#111827`. If you find yourself reaching for a primitive in a component, stop and ask whether a semantic alias for that role already exists. If not, create one.

This step often reveals that you are using a value for two different roles that happen to have the same primitive. For example, both "disabled text" and "placeholder text" might use `gray-400`, but they have different semantic meanings and should be separate tokens in case they diverge later.

**Step 5: Run the theme-swap test.**
Create a second set of semantic bindings — a dark mode, a brand override, even just a set where you swap two values experimentally. Apply the second set at the root level (via a class, a data attribute, or a media query). Confirm that every component on the screen updates correctly without any component-level CSS change. If you need to touch a component to get it to respond to the theme, that component is consuming a primitive or a hardcoded value, not a semantic token. Find it and fix it.

**Step 6: Document the token names in context.**
Add a brief comment or a README section that explains the two tiers, lists the semantic categories you have defined, and explains the naming convention. Future engineers will need to know which tokens exist and what they mean. Documentation at this stage costs minutes and saves hours of guessing later.

---

## Produce the artifact

A complete token file and a rewired component. Both sections together are the Rung-5 handle.

```css
/* =============================================================
   DESIGN TOKENS — PRIMITIVE LAYER
   Raw values. Named by what they are, not what they do.
   Never reference these directly in components.
   ============================================================= */

:root {
  /* Color — Blues */
  --blue-50:  #eff6ff;
  --blue-100: #dbeafe;
  --blue-200: #bfdbfe;
  --blue-300: #93c5fd;
  --blue-400: #60a5fa;
  --blue-500: #3b82f6;
  --blue-600: #2563eb;
  --blue-700: #1d4ed8;
  --blue-800: #1e40af;
  --blue-900: #1e3a8a;

  /* Color — Grays (neutral ramp) */
  --gray-50:  #f9fafb;
  --gray-100: #f3f4f6;
  --gray-200: #e5e7eb;
  --gray-300: #d1d5db;
  --gray-400: #9ca3af;
  --gray-500: #6b7280;
  --gray-600: #4b5563;
  --gray-700: #374151;
  --gray-800: #1f2937;
  --gray-900: #111827;

  /* Color — Status (add red, green, yellow ramps as needed) */
  --red-500:   #ef4444;
  --red-600:   #dc2626;
  --green-500: #22c55e;
  --green-600: #16a34a;

  /* Color — Absolute */
  --white: #ffffff;
  --black: #000000;

  /* Spacing — base unit 4px */
  --space-0:  0;
  --space-1:  4px;
  --space-2:  8px;
  --space-3:  12px;
  --space-4:  16px;
  --space-5:  20px;
  --space-6:  24px;
  --space-8:  32px;
  --space-10: 40px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;

  /* Typography */
  --font-size-xs:   11px;
  --font-size-sm:   13px;
  --font-size-base: 15px;
  --font-size-md:   17px;
  --font-size-lg:   20px;
  --font-size-xl:   24px;
  --font-size-2xl:  30px;
  --font-size-3xl:  36px;

  --font-weight-regular: 400;
  --font-weight-medium:  500;
  --font-weight-semibold: 600;
  --font-weight-bold:    700;

  --line-height-tight:  1.2;
  --line-height-snug:   1.35;
  --line-height-normal: 1.5;
  --line-height-loose:  1.7;

  --letter-spacing-tight:  -0.02em;
  --letter-spacing-normal:  0em;
  --letter-spacing-wide:    0.04em;
  --letter-spacing-widest:  0.1em;

  /* Radius */
  --radius-none: 0;
  --radius-sm:   2px;
  --radius-md:   4px;
  --radius-lg:   8px;
  --radius-xl:   12px;
  --radius-full: 9999px;

  /* Shadow */
  --shadow-none: none;
  --shadow-sm:   0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md:   0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  --shadow-lg:   0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
  --shadow-xl:   0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);

  /* Z-index */
  --z-index-base:    0;
  --z-index-raised:  1;
  --z-index-sticky:  100;
  --z-index-overlay: 200;
  --z-index-modal:   300;
  --z-index-tooltip: 400;

  /* Motion */
  --duration-instant: 0ms;
  --duration-fast:    100ms;
  --duration-normal:  200ms;
  --duration-slow:    350ms;
  --easing-linear:    linear;
  --easing-standard:  cubic-bezier(0.4, 0, 0.2, 1);
  --easing-enter:     cubic-bezier(0, 0, 0.2, 1);
  --easing-exit:      cubic-bezier(0.4, 0, 1, 1);
}


/* =============================================================
   DESIGN TOKENS — SEMANTIC LAYER (light mode)
   Named by role. Components consume only this layer.
   Repoint these per theme/mode; never touch components.
   ============================================================= */

:root {
  /* Text */
  --color-text-primary:   var(--gray-900);
  --color-text-secondary: var(--gray-600);
  --color-text-muted:     var(--gray-400);
  --color-text-disabled:  var(--gray-300);
  --color-text-inverse:   var(--gray-50);
  --color-text-link:      var(--blue-600);
  --color-text-link-hover: var(--blue-700);
  --color-text-danger:    var(--red-600);
  --color-text-success:   var(--green-600);

  /* Surface */
  --color-surface-page:    var(--gray-50);
  --color-surface-default: var(--white);
  --color-surface-raised:  var(--white);
  --color-surface-sunken:  var(--gray-100);
  --color-surface-overlay: var(--white);

  /* Border */
  --color-border-default:  var(--gray-200);
  --color-border-strong:   var(--gray-300);
  --color-border-focus:    var(--blue-500);
  --color-border-danger:   var(--red-500);

  /* Action (primary interactive color — buttons, active states, etc.) */
  --color-action-primary:        var(--blue-600);
  --color-action-primary-hover:  var(--blue-700);
  --color-action-primary-active: var(--blue-800);
  --color-action-primary-text:   var(--white);
  --color-action-primary-muted:  var(--blue-50);

  /* Status */
  --color-status-danger-bg:   var(--red-50, #fef2f2);
  --color-status-success-bg:  var(--green-50, #f0fdf4);

  /* Spacing scale — semantic aliases for layout roles */
  --spacing-component-gap:   var(--space-4);
  --spacing-section-gap:     var(--space-8);
  --spacing-inset-sm:        var(--space-2) var(--space-3);
  --spacing-inset-md:        var(--space-3) var(--space-4);
  --spacing-inset-lg:        var(--space-4) var(--space-6);

  /* Typography — semantic text styles */
  --text-body-size:          var(--font-size-base);
  --text-body-weight:        var(--font-weight-regular);
  --text-body-line-height:   var(--line-height-normal);

  --text-label-size:         var(--font-size-sm);
  --text-label-weight:       var(--font-weight-medium);
  --text-label-line-height:  var(--line-height-snug);

  --text-heading-size:       var(--font-size-xl);
  --text-heading-weight:     var(--font-weight-semibold);
  --text-heading-line-height: var(--line-height-tight);

  /* Component conventions */
  --radius-component:   var(--radius-lg);
  --radius-control:     var(--radius-md);
  --radius-pill:        var(--radius-full);
  --elevation-card:     var(--shadow-sm);
  --elevation-dropdown: var(--shadow-md);
  --elevation-modal:    var(--shadow-lg);
}


/* =============================================================
   DARK MODE — override the semantic layer only
   Zero component CSS changes needed.
   ============================================================= */

@media (prefers-color-scheme: dark) {
  :root {
    --color-text-primary:   var(--gray-50);
    --color-text-secondary: var(--gray-400);
    --color-text-muted:     var(--gray-600);
    --color-text-disabled:  var(--gray-700);
    --color-text-inverse:   var(--gray-900);
    --color-text-link:      var(--blue-400);
    --color-text-link-hover: var(--blue-300);

    --color-surface-page:    var(--gray-900);
    --color-surface-default: var(--gray-800);
    --color-surface-raised:  var(--gray-800);
    --color-surface-sunken:  var(--gray-900);
    --color-surface-overlay: var(--gray-800);

    --color-border-default: var(--gray-700);
    --color-border-strong:  var(--gray-600);

    --color-action-primary:       var(--blue-400);
    --color-action-primary-hover: var(--blue-300);
    --color-action-primary-text:  var(--gray-900);
    --color-action-primary-muted: var(--gray-700);
  }
}

[data-theme="dark"] {
  /* Same overrides as above — for JS-controlled dark mode */
  --color-text-primary:   var(--gray-50);
  --color-text-secondary: var(--gray-400);
  --color-text-muted:     var(--gray-600);
  --color-surface-page:   var(--gray-900);
  --color-surface-default: var(--gray-800);
  --color-border-default: var(--gray-700);
  --color-action-primary: var(--blue-400);
  --color-action-primary-text: var(--gray-900);
}
```

```css
/* =============================================================
   REWIRED COMPONENT — consuming semantic tokens only
   No hex, no px literals that belong in the token file.
   ============================================================= */

.card {
  background:    var(--color-surface-default);
  border:        1px solid var(--color-border-default);
  border-radius: var(--radius-component);
  box-shadow:    var(--elevation-card);
  padding:       var(--space-6);
}

.card__heading {
  font-size:   var(--text-heading-size);
  font-weight: var(--text-heading-weight);
  line-height: var(--text-heading-line-height);
  color:       var(--color-text-primary);
  margin-bottom: var(--space-2);
}

.card__body {
  font-size:   var(--text-body-size);
  font-weight: var(--text-body-weight);
  line-height: var(--text-body-line-height);
  color:       var(--color-text-secondary);
}

.button--primary {
  display:          inline-flex;
  align-items:      center;
  gap:              var(--space-2);
  padding:          var(--spacing-inset-md);
  background:       var(--color-action-primary);
  color:            var(--color-action-primary-text);
  font-size:        var(--text-label-size);
  font-weight:      var(--text-label-weight);
  border-radius:    var(--radius-control);
  border:           none;
  cursor:           pointer;
  transition:       background var(--duration-fast) var(--easing-standard),
                    box-shadow var(--duration-fast) var(--easing-standard);
}

.button--primary:hover {
  background: var(--color-action-primary-hover);
}

.button--primary:focus-visible {
  outline:        2px solid var(--color-border-focus);
  outline-offset: 2px;
}

.button--primary:active {
  background: var(--color-action-primary-active);
}

.button--primary:disabled {
  background: var(--color-surface-sunken);
  color:      var(--color-text-disabled);
  cursor:     not-allowed;
}

.form-label {
  display:     block;
  font-size:   var(--text-label-size);
  font-weight: var(--text-label-weight);
  color:       var(--color-text-primary);
  margin-bottom: var(--space-1);
}

.form-input {
  width:         100%;
  padding:       var(--spacing-inset-md);
  font-size:     var(--text-body-size);
  color:         var(--color-text-primary);
  background:    var(--color-surface-default);
  border:        1px solid var(--color-border-default);
  border-radius: var(--radius-control);
  transition:    border-color var(--duration-fast) var(--easing-standard);
}

.form-input:focus {
  outline:       none;
  border-color:  var(--color-border-focus);
  box-shadow:    0 0 0 3px var(--color-action-primary-muted);
}

.form-input--error {
  border-color: var(--color-border-danger);
}

.help-text {
  font-size:  var(--font-size-xs);
  color:      var(--color-text-muted);
  margin-top: var(--space-1);
}

.help-text--error {
  color: var(--color-text-danger);
}
```

---

## Pitfalls

**Pitfall 1: Raw hex or px sneaking back in.**
The tell: a component has `color: #2563eb` or `padding: 16px` directly in its stylesheet, bypassing the token system entirely. This happens most often when a developer is in a hurry, when a new developer joins who does not know the system exists, or when copy-pasting from a design spec without pausing to translate.
Fix: enforce the token system through linting rules if your tooling supports it. At minimum, code review every stylesheet change to verify no literals appear outside the token definition file. Make the token file easy to discover — a top-level `tokens.css` or a `tokens/` directory with a clear README.

**Pitfall 2: Consuming primitives directly in components.**
The tell: `color: var(--blue-600)` in a button stylesheet. This is half of the token system — named constants — but it skips the semantic layer and destroys theming. Dark mode now requires touching the button.
Fix: institute the rule that primitive tokens are import-only — they may only appear in the semantic layer file where aliases are defined. Everything else references semantic tokens. This is a social convention, not enforceable by CSS itself, so it needs to be documented and reinforced in review.

**Pitfall 3: Over-tokenizing one-off values.**
The tell: `--card-profile-image-border-radius-when-logged-in-on-mobile: 8px`. A token was created for a value that appears exactly once and has no semantic meaning worth naming.
Fix: tokens are for decisions that repeat or that participate in theming. If a value appears once and is not going to be swapped in a theme, it can live as a literal — ideally still pointing to a primitive (`var(--radius-lg)`) rather than a raw pixel value, but not every layout detail needs its own semantic alias.

**Pitfall 4: Naming tokens by value rather than role.**
The tell: `--color-blue-for-buttons: var(--blue-600)` or `--color-16px-spacing: var(--space-4)`. These are primitives with aliases that add no semantic meaning. They do not survive a brand change where buttons become green.
Fix: semantic token names must answer the question "what is this for?" not "what color/size is this?" `--color-action-primary` survives a color change. `--color-blue-for-buttons` does not. Audit every semantic token name and ask: if the value changed, would this name still make sense?

**Pitfall 5: Forgetting non-color categories.**
The tell: colors are fully tokenized and dark mode works beautifully, but spacing values are still hardcoded `px` literals, font sizes are literals, border radii are literals, and shadows are copy-pasted strings.
Fix: token adoption should cover all six categories. You often find the color tokens first because they are the most visible in a theme swap. After the first dark mode victory, do a second audit specifically for spacing, type, radius, shadow, z-index, and motion. A system that only tokenizes color is half a system.

**Pitfall 6: No semantic tokens for spacing and type — only primitives.**
The tell: components use `var(--space-4)` and `var(--font-size-sm)` directly, without semantic aliases like `--spacing-component-gap` or `--text-label-size`. This is better than hardcoded values, but it couples components to specific scale positions rather than roles. If you want "component gap" to be tighter on a compact mode, you must touch every component.
Fix: for high-leverage spacing decisions (inset padding, gap between items, section gap) and for recurring type styles (body, label, heading), add semantic aliases. Not every spacing primitive needs a semantic alias, but the decisions that vary by mode or density do.

---

## Terms used

- **Design token** — a named, reusable design decision stored as data and consumed in code as a variable. The named constant for a visual value, not a hardcoded literal.

- **Primitive token** — a raw-value token (like `blue-500` or `space-4`) that names a value with no role meaning. The palette of what values exist in the system.

- **Semantic / alias token** — a token named by role that points at a primitive (`color-text-muted → gray-600`). The layer that components consume; survives theming because the name is stable even when the pointed-to primitive changes.

- **CSS custom property** — a CSS variable declared with a double-dash prefix (`--name: value`) and consumed via `var(--name)`. The most common mechanism for delivering tokens to the browser at runtime.

- **Theme object** — a structured object of token values consumed in code through a component library's theming API. The JS/TS equivalent of a CSS custom properties file.

- **Role (token)** — the purpose a semantic token serves — text, background, border, action — independent of what value it currently holds. Naming by role is what makes semantic tokens survive theme swaps.

- **Theming** — supporting multiple visual modes (light/dark, brand variants) by swapping token bindings rather than rewriting component styles. Made possible exclusively by the semantic token layer.

- **Mode** — a theme axis along which the system varies: light vs dark, default vs compact density, default vs high-contrast. Each mode is a second set of semantic-to-primitive bindings.

- **Magic number** — an unexplained, hardcoded value in code (`padding: 13px`) that carries no name and communicates no intent; the problem tokens exist to solve.

- **Source of truth** — the single authoritative place a decision lives, from which all derived artifacts are generated. For tokens, this is the token definition file; component CSS derives from it, not the reverse.

- **Neutral ramp** — the family of grays used for text, borders, and backgrounds. The largest color category in most UI systems.

- **Spacing scale** — the limited, defined set of allowed gaps, paddings, and margins drawn from the base unit as multiples. Tokenized as `--space-1` through `--space-N`.

- **Base unit** — the small number (commonly 4px or 8px) from which the spacing scale is built.

- **Type scale** — a limited set of font sizes (and often weights and line-heights) used throughout, each step named and tokenized.

- **Elevation** — the apparent depth of a surface conveyed through shadow tokens; a component convention applied consistently via `--elevation-card`, `--elevation-modal`, etc.

- **z-index** — the stacking-order token controlling which overlapping elements render on top. Tokenized to prevent the race to 9999.

---

## Going deeper

**Read:** If you have a design system or UI kit available to you, find its token documentation and map its semantic layer. Identify which categories are tokenized and which are not, and notice whether components consume primitives or semantic aliases.

**Practice:** Take the card and button you built in Rung 4. Run the full audit: list every literal. Build the two-tier token file. Rewire. Flip dark mode on and verify zero component changes were needed. If you had to touch a component, trace why — was it a primitive being consumed directly? A hardcoded value missed in the audit?

**Practice:** Add a second brand mode — just change the action color and one surface color in a `[data-theme="brand-b"]` block. Confirm the button, the focus ring, and the active state all shift without component edits.

**Bridge to Rung 6:** You have now built a screen that is visually faithful to the spec and backed by a real token system. The values are correct, the architecture is clean, and theming is mechanical. But the screen is still a static arrangement of divs and spans. It is not a real component.

A real component must be correct in states the mock never showed — hover, focus, active, disabled, loading, error. It must be operable without a mouse. It must announce itself to assistive technology. A beautifully tokenized button that is a `div` with a click handler is still broken. Rung 6 takes the tokenized work and builds the full component: right semantics, full keyboard operability, every interaction state, and the accessibility floor that makes the thing actually work for everyone.
