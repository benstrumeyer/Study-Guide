# The Public Styling Contract: ::part, ::slotted, and Custom Properties
> **Design through encapsulation, not around it**: treat custom properties and named parts as a versioned public API that consumers can theme without ever touching your internals.

**Tier:** Advanced  ·  **Lesson handle:** Take an existing component and produce a documented styling API — theme tokens via custom properties, two named `::part` hooks, `exportparts` forwarding for a nested child component, and `::slotted` styling — then write consumer CSS that themes it without piercing private internals.

---

## Intuition

Imagine you are designing a high-end espresso machine for a hotel chain. The hotel wants every machine to match their brand: copper accents, a specific display typeface, their logo colour on the steam knob. But you do not hand them the engineering schematics and say "modify the boiler directly." That would break the machine. Instead, you expose three knobs on the outside: a colour-swap panel on the front, a replaceable logo badge, and a custom font slot in the display. The hotel can theme the machine completely without knowing — or risking — anything about the internal pressure system.

Shadow DOM encapsulation is the sealed machine. **CSS custom properties** are the colour-swap panel: they inherit right through the shadow boundary from any ancestor, so the host document sets them and internal styles consume them. **`::part()`** is the replaceable badge: you stamp a `part="…"` attribute on specific internal elements, and the outside world can apply CSS to exactly those named pieces — no more, no less. **`::slotted()`** is the display font slot: it lets you style content the consumer has projected into your slots, with one hard constraint (more on that shortly).

The mental shift this lesson asks you to make is from "how do I stop my styles from leaking?" to "what is the public API my component exposes for styling?" That is an architectural question, not a technical one. The technical tools are straightforward; the discipline is in deciding what to expose and what to keep private.

---

## What's actually happening

### CSS custom properties: inheritance punches through the boundary

The Shadow DOM boundary blocks **author-origin CSS rules** from matching shadow-internal elements. It does not block inheritance. CSS custom properties (variables) travel with the cascade's inherited value mechanism, which is unaffected by shadow boundaries. When you write:

```css
/* Outside — in the document stylesheet */
my-card {
  --card-bg: #1a1a2e;
  --card-radius: 12px;
  --card-font: "Inter", sans-serif;
}
```

…those `--card-*` values are set on the host element and inherited by every descendant in the shadow tree — the same way `font-family` or `color` would be. Internal shadow styles consume them with `var()`:

```css
/* Inside the shadow root */
:host {
  background: var(--card-bg, #ffffff);
  border-radius: var(--card-radius, 8px);
  font-family: var(--card-font, system-ui);
}
```

The fallback (second argument to `var()`) is your component's default. **Always provide a fallback.** Without one, the property resolves to the initial value, which may be invisible or broken if the consumer does not set the token.

This mechanism is intentional in the CSS specification. Custom properties are defined to inherit by default, and shadow encapsulation was designed to let them through. They are the primary theming primitive for web components.

### `::part()` and the `part` attribute

`::part()` is a CSS pseudo-element introduced in the CSS Shadow Parts Level 1 specification. It lets document-level styles target named elements inside a shadow tree. You opt specific elements in by stamping a `part` attribute on them:

```html
<!-- Inside your component's shadow template -->
<div part="header">…</div>
<button part="action-btn">Submit</button>
```

A consumer can then style those elements from outside:

```css
my-card::part(header) {
  background: linear-gradient(135deg, #667eea, #764ba2);
  color: white;
}

my-card::part(action-btn) {
  border-radius: 999px;
  font-weight: 700;
}
```

**What `::part()` permits:** Any regular CSS property — layout, colour, typography, transitions, borders. The consumer gets real CSS power on that element.

**What `::part()` blocks:** Pseudo-elements and pseudo-classes that descend further into the shadow tree. You cannot write `my-card::part(header)::before` to inject content into the shadow, and you cannot write `my-card::part(header) span` to select children of the part. The pseudo-element matches the single element; it goes no deeper. This is deliberate — it prevents consumers from using parts as a backdoor to pierce the whole tree.

An element can carry multiple part names (space-separated), which lets you expose both a semantic name and a structural one:

```html
<div part="header hero-area">…</div>
```

### `exportparts`: forwarding parts through nested shadow trees

`::part()` is "visible only to the parent DOM." If `my-card` contains another custom element — say `<my-avatar>` — the parts inside `my-avatar`'s shadow are not reachable by the top-level document with `my-card::part(avatar-img)`. The boundary nesting blocks it.

`exportparts` solves this. It is an HTML attribute placed on the inner host element (inside the outer component's shadow template) that explicitly re-exports part names upward:

```html
<!-- Inside my-card's shadow template -->
<my-avatar exportparts="img: avatar-img, ring: avatar-ring"></my-avatar>
```

The value is a comma-separated list of mappings: `inner-name: outer-name`. The document can now write:

```css
my-card::part(avatar-img) {
  border: 3px solid gold;
}
```

You can also pass a name through unchanged: `exportparts="img"` (no colon, no rename). Renaming is useful when you want to expose a stable external API name that is decoupled from whatever the inner component called its part internally.

`exportparts` has been supported across all major browsers since mid-2020 and is well-established.

### `::slotted()`: styling projected light DOM

When a consumer puts content into your slot, that content stays in the **light DOM** — it is owned by the outer document, styled by the outer document's rules. From inside the shadow, `::slotted()` gives you a limited reach outward to style slotted nodes.

```css
/* Inside the shadow root */
::slotted(p) {
  margin: 0 0 1em;
  line-height: 1.6;
}

::slotted([slot="icon"]) {
  width: 24px;
  height: 24px;
  vertical-align: middle;
}
```

**The hard limit:** `::slotted()` matches only **directly assigned nodes** — the immediate children of the host that have been distributed into that slot. It cannot reach descendants of those nodes. This is not a browser bug; it is specified behaviour. The following does not work:

```css
/* This selector is INVALID — no browser honours it */
::slotted(ul) li {
  color: red;
}

/* This also does not work */
::slotted(article p) {
  font-size: 0.9em;
}
```

If a consumer slots in a `<ul>` and you want to style its `<li>` children, the consumer must do that themselves with their own stylesheet, or you must use CSS custom properties to thread a value in that the slotted content's internal styles consume.

**Specificity note:** `::slotted()` rules have lower specificity than equivalent rules in the outer document. If the consumer writes `p { margin: 2em }` and you write `::slotted(p) { margin: 0 }` inside the shadow, the consumer wins. Document-level rules for light DOM content beat shadow-internal `::slotted()` rules. Design with this in mind — `::slotted()` sets defaults, the consumer overrides them.

### Why `::shadow` and `/deep/` are dead

Earlier drafts of the Shadow DOM spec included `::shadow` (pierce one boundary) and `/deep/` (pierce all boundaries). Both were removed from the specification and have been unsupported in browsers for years. They were eliminated because they made encapsulation meaningless — you could reach into any shadow tree from any stylesheet. The current model (custom properties + `::part()` + `::slotted()`) is intentionally more constrained. Do not reference them in new code, and do not rely on polyfills that emulate them.

---

## The workflow (copy this)

This is a step-by-step procedure for designing a styling API on an existing component. Work through it every time you are about to ship a component that consumers will theme.

**1. Audit your shadow template for themeable surfaces.**

List every element a consumer might reasonably want to style differently: backgrounds, borders, typography, icons, interactive states. Be honest but conservative — every exposed surface becomes a commitment.

**2. Categorise each surface as token, part, or private.**

- **Token (custom property):** The surface is about a value — a colour, a size, a duration. Tokens compose well and stay stable even if you restructure the template.
- **Part (named element):** The surface needs arbitrary CSS rules — layout, multiple properties, pseudo-states like `:hover`. The element itself needs to be reachable.
- **Private:** The surface is implementation detail. Exposing it would lock you into the current structure. Leave it unexposed.

**3. Define your custom properties with fallbacks inside the shadow.**

```css
:host {
  display: block;
  background: var(--my-card-bg, #fff);
  color: var(--my-card-color, #111);
  border-radius: var(--my-card-radius, 8px);
  box-shadow: var(--my-card-shadow, 0 2px 8px rgba(0,0,0,.12));
  font-family: var(--my-card-font, system-ui);
}
```

Use a component-specific prefix (`--my-card-*`) to avoid collisions with design-system tokens or other components.

**4. Stamp `part` attributes on opted-in elements.**

```html
<article class="card">
  <header part="header">
    <slot name="title"></slot>
  </header>
  <div class="body" part="body">
    <slot></slot>
  </div>
  <footer part="footer actions">
    <slot name="actions"></slot>
  </footer>
</article>
```

**5. Add `exportparts` on any nested custom element children.**

```html
<my-avatar
  part="avatar"
  exportparts="img: avatar-img, ring: avatar-ring"
></my-avatar>
```

**6. Write `::slotted()` rules for projected-content defaults.**

```css
::slotted(*) {
  box-sizing: border-box;
}
::slotted(p) {
  margin: 0 0 0.75em;
}
::slotted([slot="title"]) {
  font-size: 1.25em;
  font-weight: 600;
}
```

**7. Document the public API.**

Write a comment block (or a separate doc file) listing every custom property (name, type, default, what it controls) and every part name (what element it maps to, what properties are reasonable to set). This is your versioned contract.

**8. Write the consumer stylesheet that proves the API works.**

Theme the component using only your documented tokens and parts. If you find yourself wanting to pierce the shadow, that is a signal to either add a token/part or accept that the surface should stay private.

---

## Produce the artifact

Below is a complete worked example. The component is `<feature-card>` — a card with a header, a body slot, and a nested `<icon-badge>` component. Study each section.

### The `icon-badge` inner component

```js
// icon-badge.js
class IconBadge extends HTMLElement {
  connectedCallback() {
    if (this.shadowRoot) return;
    const root = this.attachShadow({ mode: 'open' });
    root.innerHTML = `
      <style>
        :host {
          display: inline-flex;
          align-items: center;
          justify-content: center;
          width: var(--icon-badge-size, 40px);
          height: var(--icon-badge-size, 40px);
          border-radius: var(--icon-badge-radius, 50%);
          background: var(--icon-badge-bg, #e0e0e0);
        }
        .img {
          width: 60%;
          height: 60%;
          object-fit: contain;
        }
      </style>
      <img class="img" part="img" src="${this.getAttribute('src') || ''}" alt="">
    `;
  }
}
customElements.define('icon-badge', IconBadge);
```

The inner component exposes one part: `img`.

### The `feature-card` outer component

```js
// feature-card.js
const template = document.createElement('template');
template.innerHTML = `
  <style>
    /* ─── Host layout ─── */
    :host {
      display: block;
      box-sizing: border-box;

      /* Theming tokens — all fallbacks supplied */
      background:      var(--fc-bg,         #ffffff);
      color:           var(--fc-color,       #1a1a1a);
      border-radius:   var(--fc-radius,      12px);
      box-shadow:      var(--fc-shadow,      0 2px 12px rgba(0,0,0,.1));
      font-family:     var(--fc-font,        system-ui, sans-serif);
      overflow:        hidden;
    }

    /* ─── Header ─── */
    .header {
      display: flex;
      align-items: center;
      gap: 12px;
      padding: 16px 20px;
      background: var(--fc-header-bg, #f5f5f5);
      border-bottom: 1px solid var(--fc-divider, #e0e0e0);
    }

    /* ─── Body ─── */
    .body {
      padding: var(--fc-body-padding, 20px);
    }

    /* ─── Slotted defaults ─── */
    ::slotted(p) {
      margin: 0 0 0.75em;
      line-height: 1.6;
    }
    ::slotted(p:last-child) {
      margin-bottom: 0;
    }
    ::slotted([slot="title"]) {
      font-size: 1.1em;
      font-weight: 600;
      margin: 0;
      flex: 1;
    }
  </style>

  <!--
    PUBLIC PARTS
    - "header"     : the header bar (background, border, layout tweaks)
    - "body"       : the content area (padding overrides)
    - "badge-img"  : forwarded from icon-badge's "img" part via exportparts
  -->
  <header class="header" part="header">
    <icon-badge
      part="badge"
      exportparts="img: badge-img"
    ></icon-badge>
    <slot name="title"></slot>
  </header>

  <div class="body" part="body">
    <slot></slot>
  </div>
`;

class FeatureCard extends HTMLElement {
  static get observedAttributes() { return ['src']; }

  connectedCallback() {
    if (this.shadowRoot) return;
    const root = this.attachShadow({ mode: 'open' });
    root.appendChild(template.content.cloneNode(true));
    this._syncBadge();
  }

  attributeChangedCallback() {
    this._syncBadge();
  }

  _syncBadge() {
    const badge = this.shadowRoot?.querySelector('icon-badge');
    if (badge) badge.setAttribute('src', this.getAttribute('src') || '');
  }
}

customElements.define('feature-card', FeatureCard);
```

### The consumer HTML

```html
<feature-card src="/icons/rocket.svg">
  <h2 slot="title">Launch Pipeline</h2>
  <p>Automates the full build-and-deploy cycle with zero manual steps.</p>
  <p>Integrates with your existing CI in under five minutes.</p>
</feature-card>
```

### The consumer CSS (the full styling contract, zero shadow-piercing)

```css
/*
  ╔══════════════════════════════════════════════════════╗
  ║  feature-card public styling API                     ║
  ║                                                      ║
  ║  TOKENS (CSS custom properties)                      ║
  ║  --fc-bg             card background          #fff   ║
  ║  --fc-color          card foreground text     #1a1a  ║
  ║  --fc-radius         card corner radius       12px   ║
  ║  --fc-shadow         card drop shadow         ...    ║
  ║  --fc-font           card typeface            system ║
  ║  --fc-header-bg      header background        #f5f5  ║
  ║  --fc-divider        header border colour     #e0e0  ║
  ║  --fc-body-padding   body padding             20px   ║
  ║                                                      ║
  ║  PARTS                                               ║
  ║  ::part(header)      header bar element              ║
  ║  ::part(body)        content area element            ║
  ║  ::part(badge-img)   icon image (via exportparts)    ║
  ╚══════════════════════════════════════════════════════╝
*/

/* ── Dark theme via tokens ── */
.theme-dark feature-card {
  --fc-bg:          #1e1e2e;
  --fc-color:       #cdd6f4;
  --fc-header-bg:   #181825;
  --fc-divider:     #313244;
  --fc-shadow:      0 4px 24px rgba(0,0,0,.4);
  --fc-font:        "Inter", sans-serif;
}

/* ── Structural overrides via ::part() ── */
.theme-dark feature-card::part(header) {
  border-bottom-width: 2px;
  /* layout, spacing, multi-property tweaks — all legal */
}

/* ── Highlight variant ── */
feature-card.highlight::part(header) {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
}

/* ── Deep-nested badge image via exportparts ── */
feature-card::part(badge-img) {
  filter: brightness(0) invert(1);   /* make icon white */
  width: 50%;
  height: 50%;
}

/*
  ── We cannot do this — ::slotted styles live in the shadow,
     but consumer styles on light-DOM elements win anyway:
*/
feature-card h2[slot="title"] {
  /* This is plain light-DOM CSS — it works and beats ::slotted() */
  color: #667eea;
  letter-spacing: -0.02em;
}
```

This consumer stylesheet themes the card completely. It never uses `/deep/`, `::shadow`, or any direct class targeting inside the shadow. Every lever it pulls is explicitly offered by the component's public API.

---

## Pitfalls

### 1. Forgetting `::slotted()` only matches direct children

**Mistake:**
```css
::slotted(ul) li { list-style: square; }   /* has no effect */
::slotted(div p) { color: blue; }          /* has no effect */
```

**Fix:** Style descendant elements from the outer document's own stylesheet (they are light DOM; your rules apply normally). Or inject a custom property that the slotted element's internal styles consume.

---

### 2. No fallback on `var()` inside the shadow

**Mistake:**
```css
:host { background: var(--fc-bg); }  /* blank if token not set */
```

**Fix:**
```css
:host { background: var(--fc-bg, #ffffff); }
```

Always supply the second argument. It is your component's default behaviour when no theme is applied.

---

### 3. Over-exposing parts — locking yourself into the DOM structure

**Mistake:** Stamping `part` on every `<div>`, `<span>`, and layout wrapper in the template. Now renaming a class or splitting a `<div>` into two elements is a breaking change.

**Fix:** Expose only semantically stable surfaces. A "header" is stable; a "layout-grid-row-2" is an implementation detail. Apply the same discipline you use for a public JavaScript API: the smaller the surface, the easier the maintenance.

---

### 4. Expecting `::part()` to reach pseudo-elements or descendants

**Mistake:**
```css
my-card::part(header)::before { content: "★ "; }   /* invalid */
my-card::part(header) span { color: red; }          /* invalid */
```

`::part()` terminates the selector. Nothing can come after it in the chain. This is by design.

**Fix:** If you need a pseudo-element or a child inside a part, consider whether the component itself should own that visual (add it to the shadow template with its own token), or expose a finer-grained part.

---

### 5. Forgetting `exportparts` when wrapping another component

**Mistake:** `my-outer` wraps `my-inner` which has `part="icon"`. You expect consumers to reach `my-outer::part(icon)`. They cannot — it is not exported.

**Fix:**
```html
<my-inner exportparts="icon"></my-inner>
<!-- or with a rename: -->
<my-inner exportparts="icon: badge-icon"></my-inner>
```

---

### 6. Relying on `::slotted()` specificity to override consumer styles

**Mistake:** Writing `::slotted(p) { font-size: 1rem !important }` expecting it to beat whatever the consumer wrote.

**Fix:** Do not fight this. `::slotted()` styles are intentionally weaker than equivalent light-DOM rules. Design your defaults conservatively and document them. The consumer owns their slotted content's styling.

---

### 7. Using the now-dead `::shadow` and `/deep/` combinators

**Mistake:**
```css
my-card /deep/ .internal-class { color: red; }
```

These were removed from the specification years ago and do not work in any current browser. Do not reference them, do not polyfill them.

---

### 8. Token naming collisions with design-system globals

**Mistake:** Using generic names like `--color-primary` inside your shadow styles. If the design system also defines `--color-primary`, every shadow tree that uses your component inherits that value — which may be intentional or may be a surprise.

**Fix:** Namespace component tokens tightly: `--my-component-header-bg`. Consume broader design-system tokens as defaults where appropriate:

```css
:host {
  background: var(--fc-bg, var(--ds-surface, #ffffff));
}
```

This way the design system token is honoured if set, the component token overrides it, and a hardcoded fallback catches everything else.

---

## Terms used

- **CSS custom property (CSS variable):** A property whose name begins with `--`, defined and consumed with `var()`. Custom properties inherit through the cascade including across shadow boundaries, making them the primary theming primitive.

- **`var(--name, fallback)`:** The function that reads a custom property value. The second argument is the fallback, used when the property is unset or invalid.

- **`::part(name)`:** A CSS pseudo-element that matches a shadow-internal element carrying a matching `part` attribute. Selectors cannot descend further past it; it targets one element only.

- **`part` attribute:** An HTML attribute (space-separated list of names) that opts a shadow-internal element into the component's public styling API. Elements without `part` are unreachable from outside.

- **`exportparts` attribute:** Placed on a shadow-host element inside a shadow tree, this attribute re-exports part names from nested components upward so ancestors can reach them with `::part()`.

- **`::slotted(selector)`:** A CSS pseudo-element used inside a shadow stylesheet to style projected light-DOM nodes that have been assigned to a slot. Matches only directly assigned nodes, not their descendants.

- **Directly assigned node:** A light-DOM element that is an immediate child of the shadow host and is placed into a slot. The slotted node's own children are not directly assigned; they are distributed along with their parent.

- **Theming token:** A CSS custom property treated as a named design value (colour, size, spacing) that the component exposes as a configuration lever for consumers.

- **Part governance:** The architectural decision-making process of choosing which shadow-internal elements to expose as named parts — balancing consumer flexibility against component stability.

- **`/deep/` and `::shadow`:** Deprecated, removed CSS combinators that formerly pierced shadow boundaries. No longer supported in any browser and should not be used.

- **`adoptedStyleSheets`:** A property on `ShadowRoot` (and `Document`) that lets you assign a shared `CSSStyleSheet` object — the performant way to reuse shadow styles across many instances. Covered in L03.

---

## Going deeper

**Read next:**

- [CSS Shadow Parts Module Level 1 — W3C Working Draft](https://www.w3.org/TR/css-shadow-parts-1/) — the authoritative specification for `::part()`, the `part` attribute, and `exportparts`.
- [MDN: `::part()`](https://developer.mozilla.org/en-US/docs/Web/CSS/::part) — concise reference with live browser-support data. Check here, not this guide, for the current support table.
- [MDN: `::slotted()`](https://developer.mozilla.org/en-US/docs/Web/CSS/::slotted) — includes the direct-child limitation clearly stated.
- [MDN: `exportparts`](https://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/exportparts) — the global attribute reference with mapping syntax examples.
- Open a design-system component you use (Shoelace, Lion, Spectrum Web Components) and read its `part` and custom-property documentation. Notice what they chose to expose and what they kept private — that is the governance lesson in practice.

**Practice:**

- Take any component you already own. Audit it against the workflow above. How many internal classes could become tokens instead? How many layout wrappers are stamped with `part` unnecessarily?
- Try nesting two custom elements three layers deep and threading a part name all the way to the surface with `exportparts`. Inspect it in DevTools' Elements panel — Chrome and Firefox both render the computed parts chain visually.

**Bridge to L08:** You now have a complete public styling contract. The next gap is form participation and accessibility. A beautifully themed `<fancy-input>` that does not report its value to a `<form>` or expose the right ARIA role to screen readers is unshippable. L08 — **Forms and Accessibility: ElementInternals and the a11y Gotchas** — closes that gap with the `ElementInternals` API for value/validity reporting and the cross-boundary labeling and focus pitfalls that ship broken in most component libraries.
