# What the Boundary Blocks (and What Leaks Through)
> **The shadow wall has windows**: encapsulation stops selectors and IDs, but inherited CSS and custom properties flow straight through by design.

**Tier:** Novice  ·  **Lesson handle:** Build a card component whose internal styles are fully scoped, expose a `--card-accent` custom property for outside theming, inherit the page font naturally, and share the stylesheet via `adoptedStyleSheets`.

---

## Intuition

Picture a glass-walled office inside an open-plan building. The office has its own furniture and its own lighting rig — nobody from the floor can rearrange the chairs or fiddle with the lamps. That is what the shadow boundary does to CSS selectors and DOM queries: they bounce off the glass.

But the office is not a sealed vault. The temperature of the building flows in through the HVAC system. If the building is warm, the office is warm too — you cannot stop that without a separate climate-control unit. That is inherited CSS: `color`, `font-family`, `line-height`, and the rest of the ~30 or so properties that cascade by inheritance rather than by selector matching. They are set on an ancestor, they propagate downward through the composed tree, and the shadow boundary does not interrupt that propagation.

Now add a second metaphor: the building manager paints colored stripes on the floor to tell each office what accent color their signage should use. Every office picks up the stripe beneath it. That is a CSS custom property — a variable that inherits through the DOM tree, shadow boundaries included, because the spec says custom properties always inherit.

The key insight is that the shadow boundary is a **selector firewall**, not a **value firewall**. Rules (selectors + declarations) cannot cross it from outside. Values that propagate by inheritance, including every CSS custom property, can.

---

## What's actually happening

### The shadow tree as an inheritance participant

When the browser computes a style for a shadow-tree element, it resolves inherited values by walking up the **composed tree** — the flattened merge of the light DOM and all shadow trees. The host element (`<my-card>`) sits in the light DOM tree and has its own computed styles. Its direct shadow-tree children inherit from it, exactly as if the shadow root were a normal DOM node. There is no special exception for shadow roots in the cascade: inherited properties flow down, full stop.

The CSS specification is explicit: the top-level elements of a shadow tree inherit from their shadow host.

### Which properties inherit

CSS properties are categorized at specification level as either inherited (`Inherited: yes`) or non-inherited (`Inherited: no`). The inherited ones include:

- Typography: `color`, `font`, `font-family`, `font-size`, `font-weight`, `font-style`, `font-variant`, `line-height`, `letter-spacing`, `word-spacing`, `text-align`, `text-indent`, `text-transform`, `white-space`
- List: `list-style`, `list-style-type`, `list-style-position`, `list-style-image`
- Table: `border-collapse`, `border-spacing`, `caption-side`, `empty-cells`
- Visibility: `visibility`, `cursor`, `pointer-events`
- Others: `direction`, `quotes`, `speak` (speech), `word-break`, `overflow-wrap`

Non-inherited properties — `background`, `border`, `margin`, `padding`, `width`, `height`, `display`, `position`, `box-shadow`, `overflow`, and so on — do **not** cross the boundary. A `* { box-sizing: border-box }` rule in the outer document does not magically apply inside your shadow tree (this trips up nearly everyone at some point).

### Custom properties (CSS variables) always inherit

Custom properties — those beginning with `--` — are defined by the CSS Custom Properties spec to always be inherited, regardless of whether they appear on an element or its ancestors. That means:

```css
/* outer document */
:root {
  --card-accent: #6200ee;
}
```

...is available inside any shadow root on the page. No configuration required. The component author simply writes:

```css
/* inside shadow root */
.card-header {
  background-color: var(--card-accent, #333); /* fallback if not set */
}
```

This is the canonical theming contract for web components: the component author decides which custom properties to read, the consumer sets them from outside. The boundary blocks random outer selectors from overriding internals; the custom properties tunnel through intentionally.

### Scoped selectors and ID isolation

Rules written inside a shadow root match only against that shadow tree's descendants. A `.title` rule in the shadow does not match a `.title` element in the light DOM. Conversely, a `.title` rule in the outer document does not match `.title` elements inside any shadow tree.

IDs work the same way. A shadow-tree element with `id="header"` does not conflict with a light-DOM element with `id="header"`. `document.getElementById("header")` will find the light-DOM one only. The shadow host's `shadowRoot.getElementById("header")` finds the shadow one. Each shadow root is its own ID namespace.

This scoping is why you can safely write plain `.card`, `.title`, `.body` inside a shadow root without prefixing or BEM — there is no global collision risk.

### :host and :host()

A shadow root's stylesheet cannot use the custom element's tag name to style the host from inside (the element does not know what tag it was registered under). The solution is the `:host` pseudo-class:

```css
:host {
  display: block;          /* shadow-tree styles the host */
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.15);
}
```

`:host` matches the shadow host — the `<my-card>` element itself — but only when evaluated from within that shadow root's stylesheet. Used in any other context it matches nothing.

`:host(selector)` is a conditional variant: it matches the host only if the host also matches `selector`. This lets you write state-dependent host styles:

```css
:host([disabled]) {
  opacity: 0.4;
  pointer-events: none;
}

:host(.elevated) {
  box-shadow: 0 8px 24px rgba(0,0,0,0.25);
}
```

There is also `:host-context(selector)`, which matches the host if any ancestor in the composed tree matches `selector`. It is useful for theme-switching (e.g. `:host-context(.dark-theme)`) but has had uneven implementation history — check browser support tables before relying on it.

### adoptedStyleSheets: sharing one parsed object

The conventional way to add styles to a shadow root is a `<style>` element inside the shadow tree. That is simple but has a cost: if you have 50 instances of `<my-card>` on a page, the browser parses the same CSS text 50 times and stores 50 separate `CSSStyleSheet` objects.

`adoptedStyleSheets` solves this. You create one `CSSStyleSheet` object in JavaScript and assign it to as many shadow roots (or the document itself) as you like. The browser parses it once and shares the single internal representation across every adopter. The API:

```js
// Create once, at module scope
const sheet = new CSSStyleSheet();
sheet.replaceSync(`
  :host {
    display: block;
    border-radius: 8px;
  }
  .card { padding: 1rem; }
`);

// Inside the component constructor:
this.shadowRoot.adoptedStyleSheets = [sheet];
```

`CSSStyleSheet()` constructor, `replaceSync()` (synchronous), and `replace()` (returns a Promise) are all part of the Constructable Stylesheets spec. As of early 2023, all three major engines (Chromium, Firefox, Safari) support this API. Check MDN's compatibility table for exact minimum versions before targeting older browsers.

Live mutation is free: calling `sheet.replaceSync(newCss)` after adoption immediately updates every shadow root that has adopted the sheet — no re-assign required.

You can also layer multiple sheets:

```js
this.shadowRoot.adoptedStyleSheets = [baseSheet, themeSheet];
```

The sheets compose in array order, with later sheets winning specificity ties. This maps cleanly onto a base/theme architecture.

### `<template>` as a parser-level building block

The `<template>` element is the HTML parser's way of holding inert markup. Its content is parsed but not rendered, not part of the live document tree, and not queryable by normal `document.querySelector`. You clone it when you need a stamp of its content:

```html
<template id="card-tmpl">
  <style>/* ... */</style>
  <div class="card">
    <div class="card-header"></div>
    <div class="card-body"><slot></slot></div>
  </div>
</template>
```

```js
const tmpl = document.getElementById('card-tmpl');
this.shadowRoot.appendChild(tmpl.content.cloneNode(true));
```

`cloneNode(true)` deep-clones the template content fragment. You get a fresh copy per instance while the parser work happens only once. This is why `<template>` pairs so naturally with shadow roots: one parse, many instances.

`<slot>` is covered in depth in L04, but its presence here is intentional: `<template>` and `<slot>` are the parser-level primitives that make shadow DOM composition ergonomic.

---

## The workflow (copy this)

This procedure builds the card component described in the lesson handle from scratch. Run each step in sequence in a plain `.html` file (no build tools needed).

**1. Create the HTML file scaffold:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L03 – Boundary Demo</title>
  <style>
    /* Outer document styles */
    body {
      font-family: 'Georgia', serif;   /* will inherit into shadow */
      color: #222;                     /* will inherit into shadow */
      background: #f5f5f5;
      padding: 2rem;
    }

    /* Set the custom property on the document root */
    :root {
      --card-accent: #6200ee;
    }

    /* This rule will NOT reach inside the shadow root */
    .card {
      background: hotpink !important;
    }
  </style>
</head>
<body>
  <h1>Boundary Demo</h1>

  <!-- The host element. Light DOM children go here. -->
  <my-card>
    <p>This paragraph lives in the <strong>light DOM</strong>, projected via slot.</p>
  </my-card>

  <script type="module" src="my-card.js"></script>
</body>
</html>
```

**2. Create `my-card.js` — define the component with a `<template>`:**

```js
// my-card.js

// --- Template (parsed once by the browser) ---
const template = document.createElement('template');
template.innerHTML = `
  <div class="card">
    <div class="card-header">Card Title</div>
    <div class="card-body">
      <slot></slot>
    </div>
  </div>
`;

// --- Constructable Stylesheet (parsed once, shared across all instances) ---
const sheet = new CSSStyleSheet();
sheet.replaceSync(`
  /*
   * :host styles the <my-card> element itself.
   * Note: display defaults to inline for custom elements,
   * so we must set block explicitly.
   */
  :host {
    display: block;
    max-width: 400px;
    border-radius: 8px;
    overflow: hidden;
    box-shadow: 0 2px 8px rgba(0,0,0,0.15);
    margin-block-end: 1.5rem;
    /* background is NOT inherited, so we set it here */
    background: white;
  }

  /*
   * .card inside the shadow root. The same class in the outer
   * document has "background: hotpink !important" — watch it
   * NOT affect this element.
   */
  .card {
    /* no styles needed here; structure only */
  }

  .card-header {
    padding: 0.75rem 1rem;
    font-weight: bold;
    font-size: 1rem;
    /*
     * var(--card-accent) comes from :root in the outer document.
     * It tunnels through the shadow boundary because custom
     * properties always inherit.
     */
    background-color: var(--card-accent, #333);
    color: white;
    /* color: white overrides the inherited #222 from the page */
  }

  .card-body {
    padding: 1rem;
    /*
     * No font-family set here — it will inherit 'Georgia, serif'
     * from the outer <body> through the shadow boundary.
     * No color set here — it inherits #222 from <body>.
     */
  }
`);

// --- Custom Element Definition ---
class MyCard extends HTMLElement {
  constructor() {
    super();
    // Attach shadow root in open mode
    const root = this.attachShadow({ mode: 'open' });

    // Share the single stylesheet object — no re-parsing
    root.adoptedStyleSheets = [sheet];

    // Clone the template content into the shadow root
    root.appendChild(template.content.cloneNode(true));
  }
}

customElements.define('my-card', MyCard);
```

**3. Open the file in a browser and observe:**

- The card's body text is in Georgia — inherited from `<body>` through the boundary.
- The card's body text is `#222` — also inherited.
- The card header uses the purple `#6200ee` — `--card-accent` tunneled through from `:root`.
- The `.card` rule with `background: hotpink !important` in the outer document did **not** affect the shadow `.card` div.
- Open DevTools → Elements → expand `<my-card>` → `#shadow-root` → inspect `.card-header`. Its computed background is purple, not hotpink.

**4. Verify the `adoptedStyleSheets` sharing:**

Add a second card to the HTML:

```html
<my-card>
  <p>Second card instance.</p>
</my-card>
```

Both cards share the exact same `CSSStyleSheet` object (you can verify: `document.querySelector('my-card').shadowRoot.adoptedStyleSheets[0] === document.querySelectorAll('my-card')[1].shadowRoot.adoptedStyleSheets[0]` returns `true`).

**5. Test live mutation:**

Open the browser console and run:

```js
// Grab the shared sheet from one of the shadow roots
const sheet = document.querySelector('my-card').shadowRoot.adoptedStyleSheets[0];

// Swap the entire stylesheet synchronously
sheet.replaceSync(`
  :host { display: block; max-width: 400px; border-radius: 8px;
          overflow: hidden; box-shadow: 0 2px 8px rgba(0,0,0,.15);
          margin-block-end: 1.5rem; background: white; }
  .card-header { padding: .75rem 1rem; font-weight: bold;
                 background-color: var(--card-accent, #333);
                 color: white; }
  .card-body { padding: 1rem; }
  /* New rule: */
  :host { outline: 3px dashed red; }
`);
```

Both cards immediately get the red dashed outline — one mutation, all instances updated.

**6. Test custom property override on a specific host:**

In the HTML, add an inline custom property override on one card:

```html
<my-card style="--card-accent: #e91e63;">
  <p>This card has a pink accent.</p>
</my-card>
```

The `--card-accent` custom property on that specific host element takes precedence over the `:root` value in the cascade. The other cards remain purple.

---

## Produce the artifact

Below is the complete, self-contained artifact for this rung. Save it as `l03-card.html` and open it directly in any modern browser.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>L03 – What the Boundary Blocks (and What Leaks Through)</title>
  <style>
    body {
      font-family: 'Georgia', serif;
      color: #222;
      background: #f0f0f0;
      padding: 2rem;
      max-width: 600px;
      margin: 0 auto;
    }

    :root {
      --card-accent: #6200ee;
    }

    /* Proof-of-blocking: this rule targets .card but will NOT
       reach inside any shadow root */
    .card {
      background: hotpink !important;
      border: 5px solid lime !important;
    }
  </style>
</head>
<body>
  <h1>Card Component Demo</h1>
  <p>The body uses Georgia and color #222. Both will inherit into the shadow.</p>
  <p>The <code>.card</code> rule below sets <code>background: hotpink</code>
     — watch it fail to reach inside the shadow.</p>

  <my-card>
    <p>Default accent (purple from <code>:root</code>).</p>
  </my-card>

  <my-card style="--card-accent: #e91e63;">
    <p>Pink accent — custom property overridden on the host element.</p>
  </my-card>

  <my-card style="--card-accent: #00897b;">
    <p>Teal accent — another override.</p>
  </my-card>

  <script>
    // ---- Template: parsed once ----
    const template = document.createElement('template');
    template.innerHTML = `
      <div class="card">
        <div class="card-header">Card Component</div>
        <div class="card-body"><slot></slot></div>
      </div>
    `;

    // ---- Constructable Stylesheet: parsed once, shared across all instances ----
    const sheet = new CSSStyleSheet();
    sheet.replaceSync(`
      :host {
        display: block;
        max-width: 100%;
        border-radius: 8px;
        overflow: hidden;
        box-shadow: 0 2px 8px rgba(0,0,0,0.15);
        margin-block-end: 1.5rem;
        background: white;
      }

      .card-header {
        padding: 0.75rem 1rem;
        font-weight: bold;
        background-color: var(--card-accent, #333);
        color: white;
        /* color: white wins over the inherited #222 */
      }

      .card-body {
        padding: 1rem;
        /* font-family and color inherited from outer <body> */
      }
    `);

    // ---- Custom Element ----
    class MyCard extends HTMLElement {
      constructor() {
        super();
        const root = this.attachShadow({ mode: 'open' });
        root.adoptedStyleSheets = [sheet];
        root.appendChild(template.content.cloneNode(true));
      }
    }

    customElements.define('my-card', MyCard);
  </script>
</body>
</html>
```

**What to look for when you open this in a browser:**

| Observation | What it proves |
|---|---|
| Card body text is Georgia serif | Inherited `font-family` crosses the boundary |
| Card body text is dark (`#222`) | Inherited `color` crosses the boundary |
| Card header is purple / pink / teal | `--card-accent` custom property tunnels through |
| Card background is white, not hotpink | The outer `.card` rule is blocked by the boundary |
| No lime border on the card | Same: the `border` rule is blocked |
| All three cards share the same parsed stylesheet | Verify in console: `document.querySelectorAll('my-card')[0].shadowRoot.adoptedStyleSheets[0] === document.querySelectorAll('my-card')[1].shadowRoot.adoptedStyleSheets[0]` |

---

## Pitfalls

### Pitfall 1: Expecting non-inherited properties to cross over

**Symptom:** You set `box-sizing: border-box` on `*` in your global CSS and wonder why elements inside your shadow root have wrong box model behavior.

**Cause:** `box-sizing` is non-inherited. The `*` selector does not reach into shadow roots, and `box-sizing` would not inherit anyway.

**Fix:** Set it explicitly inside the shadow root's stylesheet:

```css
/* inside shadow stylesheet */
*, *::before, *::after {
  box-sizing: border-box;
}
```

Or set it on `:host` and use `box-sizing: inherit` on children — but since inheritance for `box-sizing` is off by default, you need to declare both sides explicitly.

---

### Pitfall 2: Trying to style the host from the outer document using element internals

**Symptom:** You write `.card-header { color: red }` in the outer document hoping to change the header inside your component. Nothing happens.

**Cause:** `.card-header` is a shadow-internal class. The outer document's selectors cannot reach it.

**Fix (for component authors):** Expose a `--card-header-color` custom property and read it inside. Or expose a CSS part (covered in L07). Outer documents can style `:is(my-card)` or `my-card::part(header)` — they cannot reach internal class names.

---

### Pitfall 3: Forgetting that custom elements are `display: inline` by default

**Symptom:** Your custom element renders inline, squished, or wrapping unexpectedly.

**Cause:** Unknown/custom elements default to `display: inline`. The browser does not know to make your element a block until you tell it.

**Fix:** Always set `display: block` (or `flex`, `grid`, etc.) on `:host`:

```css
:host {
  display: block;
}
```

---

### Pitfall 4: Mutating `adoptedStyleSheets` by push vs reassignment

**Symptom:** You call `this.shadowRoot.adoptedStyleSheets.push(newSheet)` and it has no effect.

**Cause:** `adoptedStyleSheets` is a `FrozenArray` in the spec — its setter is what triggers the browser's internal update. Calling `.push()` on the returned array mutates a copy that the browser never sees.

**Fix:** Always assign a new array:

```js
// Wrong:
this.shadowRoot.adoptedStyleSheets.push(newSheet);

// Right:
this.shadowRoot.adoptedStyleSheets = [...this.shadowRoot.adoptedStyleSheets, newSheet];
```

---

### Pitfall 5: Confusing `:host` specificity with outer rules

**Symptom:** An outer rule like `my-card { color: blue }` beats your `:host { color: red }` in the shadow stylesheet and you cannot figure out why.

**Cause:** Outer rules that target the host element directly can win the cascade because they apply to the same element and outer rules have normal cascade priority over `:host` shadow rules of equal specificity. Per spec, a `:host` rule in the shadow stylesheet loses to an outer rule of the same or higher specificity.

**Fix:** Use `:host` for defaults. Accept that the host element's appearance is legitimately overridable from outside — that is a feature, not a bug. For properties that must not be overridden, avoid relying on `:host` alone; instead set them on internal elements (`.card-header`, `.card-body`) which are fully shielded.

---

### Pitfall 6: Using `<style>` tags inside templates for shared components

**Symptom:** Performance profiling shows repeated style parsing as the component mounts many times.

**Cause:** Each `<style>` element in a cloned template is re-parsed by the CSS engine for each shadow root instance.

**Fix:** Use `adoptedStyleSheets`. Create the `CSSStyleSheet` once at module scope (outside the class definition), call `replaceSync()` once, and assign the shared object in the constructor. The browser parses the CSS string exactly once regardless of how many instances you create.

---

## Terms used

- **Shadow boundary** — The barrier between a shadow tree and the rest of the document. Selector matching does not cross it from either direction; inherited CSS values and custom properties do.

- **Inherited property** — A CSS property defined by the specification as `Inherited: yes`. Its computed value propagates to child elements automatically through the composed tree, including across shadow roots. Examples: `color`, `font-family`, `line-height`.

- **Non-inherited property** — A CSS property that does not propagate downward by default (e.g., `background`, `border`, `margin`, `padding`). Must be explicitly set on each element that needs it.

- **CSS custom property** — A property whose name begins with `--`, defined using CSS Custom Properties (Level 1). Always inherited, always crosses shadow boundaries, and acts as the primary theming mechanism for web components. Also called a "CSS variable" (technically the variable is the `var()` function that reads the property).

- **:host** — A CSS pseudo-class valid only inside a shadow root's stylesheet. Selects the host element (the custom element itself).

- **:host(selector)** — A conditional form of `:host` that applies only when the host element also matches `selector`. Used for attribute-driven or class-driven state styling from inside the component.

- **:host-context(selector)** — Matches the host if any ancestor in the composed tree matches `selector`. Useful for dark-mode or theme-class detection. Check current browser support before using.

- **Composed tree** — The conceptual flattened tree the browser produces by merging the light DOM and all shadow trees. Inheritance and event bubbling operate on the composed tree.

- **`<template>`** — An HTML element whose content is parsed but kept inert (not rendered, not queryable from the live document). Cloned via `cloneNode(true)` when you need a stamped instance.

- **`<slot>`** — A placeholder inside a shadow tree that the browser fills with projected light-DOM children at render time. Covered fully in L04.

- **Constructable Stylesheet** — A `CSSStyleSheet` object created directly in JavaScript via `new CSSStyleSheet()`, without a `<style>` or `<link>` element. Populated via `replaceSync()` or `replace()`.

- **`adoptedStyleSheets`** — A property on `ShadowRoot` (and on `Document`) that accepts an array of `CSSStyleSheet` objects. All listed sheets are applied to the shadow root. Assigning the same sheet object to multiple shadow roots shares one parsed representation across all of them.

- **`replaceSync(cssText)`** — Synchronously replaces all rules in a `CSSStyleSheet` with those parsed from `cssText`. Triggers immediate re-rendering in all shadow roots that have adopted the sheet.

- **`replace(cssText)`** — Asynchronous version of `replaceSync()`; returns a Promise. Use when the CSS text might be large or fetched from a resource.

- **ID namespace** — Shadow roots form isolated ID namespaces. An `id="foo"` inside a shadow root does not conflict with an `id="foo"` in the light DOM or in another shadow root. `document.getElementById` only searches the light DOM.

---

## Going deeper

**What to practice next:**

1. Extend the card component to read a second custom property — try `--card-radius` for border-radius and `--card-font-size` for the body text size. Notice how the fallback value in `var(--card-font-size, 1rem)` keeps the component sensible when the property is not set.

2. Add a `:host([variant="outlined"])` rule that switches the card from a box-shadow to an `outline` style. Then add `variant="outlined"` to one of your HTML instances and watch it respond.

3. Create a second stylesheet (`const themeSheet = new CSSStyleSheet()`) and use `adoptedStyleSheets = [sheet, themeSheet]` to layer a dark-mode theme. Call `themeSheet.replaceSync()` from a toggle button to switch themes live.

4. Open the browser DevTools and select an internal shadow element. Expand the "Computed" panel and observe the inherited properties arriving from the outer document. This makes the inheritance model concrete and visible.

**Bridge to L04 — Slots: Projecting Light DOM Into the Shadow:**

You have now met `<slot>` as a placeholder. The next rung makes it the central subject: how named and default slots work, how the browser builds the flattened tree, and — crucially — who owns and can style slotted nodes (spoiler: the outer document retains ownership, and that creates a styling contract you need to understand before writing any serious component API).
