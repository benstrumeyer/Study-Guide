# L09 — Server Rendering with Declarative Shadow DOM
> **Closing the SSR gap**: produce components whose shadow trees are present and styled before any JavaScript runs, then hydrate them without a flash or a double-render.

**Tier:** Expert  ·  **Lesson handle:** Server-render (or hand-author) a component using `<template shadowrootmode="open">` so its shadow tree is present and styled before any JS runs, then hydrate it by defining the element and confirm no flash and no double-render.

---

## Intuition

Picture a theatre where the set designer has to build the entire stage in the dark, then flip the lights on when the actors arrive. For years that was the web-component story: the browser had to execute JavaScript before it could build a shadow root, so until that script ran, the component's shadow tree simply didn't exist. Users either saw a blank hole, or saw raw light-DOM children unstyled and un-encapsulated — the dreaded Flash of Unstyled Content (FOUC).

Declarative Shadow DOM flips that around. It lets the *HTML parser itself* build a shadow root while reading the document top-to-bottom, the same way it builds every other node. By the time the first pixel paints, the shadow tree is already there — styles applied, slots filled, DOM sealed. JavaScript shows up later, recognises the pre-existing shadow root, and attaches behaviour without rebuilding anything. The lights were on before the actors even walked in.

The analogy that makes the mechanism click: think of `<template>` as a blueprint envelope the browser usually ignores. Declarative Shadow DOM adds an instruction on the envelope — `shadowrootmode="open"` — that tells the parser "don't ignore this one; tear it open right here and attach everything inside as a shadow root on the element above me." The envelope disappears; the contents become live DOM.

---

## What's actually happening

### The historical problem

`attachShadow()` is an imperative call. It requires the JavaScript engine to be running. In a server-side rendered document the HTML arrives as a byte stream — no engine running yet — so the shadow root cannot be created until the JS bundle loads, parses, and executes. On a slow connection or a device with a throttled CPU this can be hundreds of milliseconds, long enough to paint unstyled content.

Workarounds existed — hiding unupgraded elements with CSS like `:not(:defined)`, inlining fallback styles into the light DOM — but they were hacks that leaked implementation details into markup.

### The parser hook

Declarative Shadow DOM (DSD) is specified in the HTML standard. When the parser encounters:

```html
<my-card>
  <template shadowrootmode="open">
    <style>:host { display: block; }</style>
    <slot></slot>
  </template>
  <p>Light DOM content</p>
</my-card>
```

it immediately:

1. Creates a shadow root on `<my-card>` with the requested mode.
2. Moves the template's children into that shadow root.
3. Removes the `<template>` element from the DOM entirely.

This happens synchronously during parsing, before layout, before paint, before any script. The `<my-card>` element has a fully-formed shadow root from the moment the parser closes its tag.

```mermaid
sequenceDiagram
  participant Parser as HTML parser
  participant DOM as DOM tree
  participant JS as script (deferred)
  participant CE as customElements registry

  Parser->>DOM: encounters template shadowrootmode=open
  Parser->>DOM: creates shadow root, moves template children in
  Parser->>DOM: removes template element
  Note over DOM: shadow tree is styled and painted before any JS runs
  JS->>CE: customElements.define executes
  CE->>DOM: finds existing user-card elements, upgrades them
  DOM->>DOM: constructor sees this.shadowRoot already set, skips attachShadow
  DOM->>DOM: connectedCallback fires, behavior attaches
```

*The parser builds and paints the shadow tree before JavaScript runs; hydration only attaches behavior, it never rebuilds the tree.*

### Why `innerHTML` ignores declarative roots

This trips up nearly everyone. If you set `element.innerHTML = '<template shadowrootmode="open">...</template>'`, nothing special happens — you just get an inert `<template>` element sitting in the DOM. The parser hook only fires during the main HTML parsing pipeline (including `document.write`, the streaming parser, and `DOMParser.parseFromString`). Dynamically injected markup goes through a different, non-streaming insertion path that deliberately skips the hook to avoid accidental security escalation. The same applies to `insertAdjacentHTML`.

The intended replacement for `innerHTML` in this world is `setHTMLUnsafe()` (on `Element` and `ShadowRoot`), which *does* trigger declarative shadow root processing. The "Unsafe" suffix is honest: it performs no sanitization. For untrusted input, pair it with sanitization before calling it, or wait for the Sanitizer API to stabilise. `Document.parseHTMLUnsafe()` is the static equivalent for parsing a full document string.

### Serialization: `getHTML()` and `shadowrootserializable`

Going the other direction — taking a live DOM tree and turning it back into an HTML string that includes shadow roots — requires two things:

**1. Mark the shadow root as serializable.**

Either at attachment time:
```js
element.attachShadow({ mode: 'open', serializable: true });
```
Or declaratively in the template:
```html
<template shadowrootmode="open" shadowrootserializable>
```

**2. Call `getHTML()` with the option set.**

```js
const html = document.body.getHTML({ serializableShadowRoots: true });
```

Without `serializable: true` on the root, `getHTML()` silently omits it even when `serializableShadowRoots` is set. This is intentional — components opt in to being serialized so they can control what internal structure they expose.

`ShadowRoot` itself also has a `getHTML()` method that serializes just that root's content. Both methods are available in Chrome/Edge 125+, Firefox 128+, and Safari 18+. Check MDN for current status — this area has been evolving.

### Hydration and upgrade ordering

When JavaScript eventually runs and `customElements.define('my-card', MyCard)` is called, the browser *upgrades* every already-parsed `<my-card>` in the document. The upgrade path detects that the element already has a shadow root and does not call `attachShadow()` again — it simply calls the constructor (which must not call `attachShadow()` if a root already exists, or it will throw). The `connectedCallback` fires, event listeners are attached, and the component is live.

Nothing is re-rendered. There is no double-render. The shadow tree from the server's HTML is adopted in place.

This is the key contract: **the component's constructor must be idempotent with respect to the shadow root**. Check `this.shadowRoot` before attaching:

```js
class MyCard extends HTMLElement {
  constructor() {
    super();
    // Only attach programmatically if no DSD root was provided
    if (!this.shadowRoot) {
      this.attachShadow({ mode: 'open' });
      // ... build shadow tree imperatively
    }
  }
}
```

Alternatively, many component authors move all imperative DOM work to `connectedCallback`, leaving the constructor to just the `attachShadow` guard.

### Streaming and FOUC avoidance

Because the parser processes `<template shadowrootmode>` inline, styles inside the shadow root are applied during the browser's first render pass — no extra round-trip required. As long as critical styles live inside the shadow template (not in an external sheet that requires a fetch), there is no FOUC.

For inline critical CSS this is straightforward. For adopted stylesheets or external `<link>` elements inside the shadow root, the same render-blocking rules apply as they do in the light DOM: `<link rel="stylesheet">` inside a shadow root will block rendering of that shadow tree until the sheet is fetched.

### Browser support as of mid-2026

The core feature (`shadowrootmode` parsing) reached Baseline Newly Available in August 2024, supported across Chrome 111+, Edge 111+, Firefox 123+, and Safari 16.4+. The serialization APIs (`getHTML`, `setHTMLUnsafe`, `parseHTMLUnsafe`) landed slightly later and have been stabilising through 2025–2026.

**Always verify the current baseline at [caniuse.com/declarative-shadow-dom](https://caniuse.com/declarative-shadow-dom) and on MDN before shipping** — support tables for the newer serialization APIs in particular have been moving targets.

---

## The workflow (copy this)

The following procedure takes you from zero to a server-rendered component that hydrates cleanly. You need only a text editor and a browser.

**1. Write the static HTML (the "server output").**

Create `index.html`:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>DSD Demo</title>
  <!--
    Deliberately load the script AFTER the body so we can observe
    the component rendering before JS runs.
    Use 'defer' or place the script at the end of <body>.
  -->
</head>
<body>

  <user-card>
    <template shadowrootmode="open" shadowrootserializable>
      <style>
        :host {
          display: block;
          border: 2px solid #4a90d9;
          border-radius: 8px;
          padding: 1rem;
          font-family: system-ui, sans-serif;
          max-width: 320px;
        }
        .name {
          font-size: 1.2rem;
          font-weight: 700;
          color: #1a1a2e;
        }
        .role {
          font-size: 0.9rem;
          color: #555;
          margin-top: 0.25rem;
        }
        ::slotted([slot="avatar"]) {
          width: 64px;
          height: 64px;
          border-radius: 50%;
          object-fit: cover;
          display: block;
          margin-bottom: 0.75rem;
        }
      </style>
      <slot name="avatar"></slot>
      <div class="name"><slot name="name">Anonymous</slot></div>
      <div class="role"><slot name="role">Member</slot></div>
    </template>

    <!-- Light DOM: owned by the outer document, projected into slots -->
    <img slot="avatar" src="https://i.pravatar.cc/64?u=demo" alt="Avatar">
    <span slot="name">Priya Kapoor</span>
    <span slot="role">Senior Engineer</span>
  </user-card>

  <script src="user-card.js" defer></script>
</body>
</html>
```

**2. Open the file in a browser with JS disabled.**

In Chrome DevTools: open the Command Palette (Cmd/Ctrl+Shift+P), search "Disable JavaScript", enable it, then hard-refresh. The card should appear fully styled — border, layout, name, role — with no script running.

**3. Confirm the shadow root is pre-attached.**

With JS still disabled, inspect `<user-card>` in DevTools. You should see a `#shadow-root (open)` node already present, containing the `<style>` and `<slot>` elements. The `<template>` element is gone.

**4. Write the JavaScript upgrade.**

Create `user-card.js`:

```js
class UserCard extends HTMLElement {
  constructor() {
    super();
    // Guard: do NOT call attachShadow() if DSD already provided a root.
    if (!this.shadowRoot) {
      const root = this.attachShadow({ mode: 'open', serializable: true });
      // Programmatic fallback — only reached in environments that
      // don't support DSD (now very rare) or when JS runs first.
      root.innerHTML = `
        <style>
          :host { display: block; border: 2px solid #4a90d9;
                  border-radius: 8px; padding: 1rem; font-family: system-ui; max-width: 320px; }
          .name { font-size: 1.2rem; font-weight: 700; color: #1a1a2e; }
          .role { font-size: 0.9rem; color: #555; margin-top: .25rem; }
          ::slotted([slot="avatar"]) { width:64px; height:64px; border-radius:50%;
                                       object-fit:cover; display:block; margin-bottom:.75rem; }
        </style>
        <slot name="avatar"></slot>
        <div class="name"><slot name="name">Anonymous</slot></div>
        <div class="role"><slot name="role">Member</slot></div>
      `;
    }
  }

  connectedCallback() {
    // Safe to access this.shadowRoot here whether it came from DSD or JS.
    console.log('user-card connected, shadow root mode:', this.shadowRoot.mode);
    // Attach any imperative behaviour — event listeners, observers, etc.
  }
}

customElements.define('user-card', UserCard);
```

**5. Re-enable JS and reload.**

The card should look identical to the JS-disabled version. Open the console: you should see "user-card connected, shadow root mode: open". No visual flash, no layout shift.

**6. Verify upgrade was adoption, not re-render.**

Add a temporary `console.log` inside the `if (!this.shadowRoot)` branch. It should NOT fire when DSD is present — only the `connectedCallback` log should appear.

**7. Serialization round-trip (optional verification).**

Open the DevTools console and run:

```js
document.querySelector('user-card').getHTML({ serializableShadowRoots: true });
```

You should get back an HTML string that includes `<template shadowrootmode="open" shadowrootserializable>` wrapping the shadow contents — the exact format that could be sent over the wire from a server.

---

## Produce the artifact

Here is the full, self-contained, copy-paste-ready artifact for this rung. Save it as two files and open `index.html` in a browser.

### `index.html`

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>L09 — Declarative Shadow DOM</title>
  <style>
    body { font-family: system-ui, sans-serif; padding: 2rem; background: #f5f7fa; }
    h1 { font-size: 1.1rem; color: #666; margin-bottom: 1.5rem; }
  </style>
</head>
<body>
  <h1>user-card — server-rendered with Declarative Shadow DOM</h1>

  <user-card data-user-id="42">
    <template shadowrootmode="open" shadowrootserializable>
      <style>
        :host {
          display: block;
          border: 2px solid #4a90d9;
          border-radius: 10px;
          padding: 1.25rem 1.5rem;
          max-width: 340px;
          background: #fff;
          box-shadow: 0 2px 8px rgba(0,0,0,.08);
          font-family: system-ui, sans-serif;
        }
        :host([data-loading]) { opacity: 0.5; pointer-events: none; }
        .header { display: flex; align-items: center; gap: 1rem; }
        .meta { flex: 1; }
        .name { font-size: 1.1rem; font-weight: 700; color: #1a1a2e; }
        .role { font-size: 0.85rem; color: #666; margin-top: 2px; }
        ::slotted([slot="avatar"]) {
          width: 56px; height: 56px;
          border-radius: 50%; object-fit: cover; flex-shrink: 0;
        }
        .actions { margin-top: 1rem; display: flex; gap: .5rem; }
        ::slotted(button) {
          padding: .4rem .9rem; border: none; border-radius: 6px;
          background: #4a90d9; color: #fff; cursor: pointer; font-size: .85rem;
        }
      </style>
      <div class="header">
        <slot name="avatar"></slot>
        <div class="meta">
          <div class="name"><slot name="name">Anonymous</slot></div>
          <div class="role"><slot name="role">Member</slot></div>
        </div>
      </div>
      <div class="actions">
        <slot name="actions"></slot>
      </div>
    </template>

    <img slot="avatar" src="https://i.pravatar.cc/56?u=priya" alt="Priya's avatar">
    <span slot="name">Priya Kapoor</span>
    <span slot="role">Senior Engineer</span>
    <button slot="actions" type="button">Message</button>
    <button slot="actions" type="button">Follow</button>
  </user-card>

  <script src="user-card.js" defer></script>
</body>
</html>
```

### `user-card.js`

```js
/**
 * <user-card> — L09 artifact
 *
 * Hydrates a server-rendered DSD shadow root without rebuilding it.
 * Falls back to imperative attachShadow() if no DSD root is present.
 */
class UserCard extends HTMLElement {
  // --- Observed attributes for hydration / re-render triggers ---
  static get observedAttributes() { return ['data-user-id']; }

  constructor() {
    super();

    if (!this.shadowRoot) {
      // Fallback: JS-only environment or DSD not supported.
      // (In practice, DSD is Baseline Newly Available since Aug 2024.)
      this._buildShadowDOM();
    }
    // If this.shadowRoot already exists: DSD did the work. Do nothing here.
  }

  _buildShadowDOM() {
    const root = this.attachShadow({ mode: 'open', serializable: true });
    root.innerHTML = /* same CSS + structure as the <template> above */ `
      <style>
        :host { display:block; border:2px solid #4a90d9; border-radius:10px;
                padding:1.25rem 1.5rem; max-width:340px; background:#fff;
                box-shadow:0 2px 8px rgba(0,0,0,.08); font-family:system-ui,sans-serif; }
        :host([data-loading]) { opacity:.5; pointer-events:none; }
        .header { display:flex; align-items:center; gap:1rem; }
        .meta { flex:1; }
        .name { font-size:1.1rem; font-weight:700; color:#1a1a2e; }
        .role { font-size:.85rem; color:#666; margin-top:2px; }
        ::slotted([slot="avatar"]) { width:56px; height:56px; border-radius:50%; object-fit:cover; flex-shrink:0; }
        .actions { margin-top:1rem; display:flex; gap:.5rem; }
        ::slotted(button) { padding:.4rem .9rem; border:none; border-radius:6px;
                            background:#4a90d9; color:#fff; cursor:pointer; font-size:.85rem; }
      </style>
      <div class="header">
        <slot name="avatar"></slot>
        <div class="meta">
          <div class="name"><slot name="name">Anonymous</slot></div>
          <div class="role"><slot name="role">Member</slot></div>
        </div>
      </div>
      <div class="actions"><slot name="actions"></slot></div>
    `;
  }

  connectedCallback() {
    // Runs after upgrade, whether DSD or JS path was taken.
    // this.shadowRoot is guaranteed to exist here.
    this._bindEvents();
  }

  attributeChangedCallback(name, oldVal, newVal) {
    if (name === 'data-user-id' && oldVal !== null) {
      // Respond to attribute changes post-hydration.
      console.log(`user-card: user ID changed from ${oldVal} to ${newVal}`);
    }
  }

  _bindEvents() {
    // Delegate clicks on slotted action buttons — they live in light DOM
    // so we listen on the host, not the shadow root.
    this.addEventListener('click', (e) => {
      if (e.target.matches('button[slot="actions"]')) {
        this.dispatchEvent(new CustomEvent('user-action', {
          bubbles: true,
          composed: true,
          detail: { action: e.target.textContent.trim().toLowerCase(), userId: this.dataset.userId }
        }));
      }
    });
  }
}

customElements.define('user-card', UserCard);

// --- Serialization demo (run in console) ---
// document.querySelector('user-card').getHTML({ serializableShadowRoots: true })
// → returns HTML string with <template shadowrootmode="open" shadowrootserializable>
```

---

## Pitfalls

### 1. Calling `attachShadow()` unconditionally in the constructor

**Mistake:**
```js
constructor() {
  super();
  this.attachShadow({ mode: 'open' }); // throws if root already exists
}
```

When DSD has already created a shadow root, a second `attachShadow()` call throws `NotSupportedError`. Always guard with `if (!this.shadowRoot)`.

**Fix:** check `this.shadowRoot` before attaching, or move all shadow DOM construction to a method called conditionally.

---

### 2. Using `innerHTML` to inject declarative roots dynamically

**Mistake:**
```js
container.innerHTML = '<my-el><template shadowrootmode="open">...</template></my-el>';
```

The `<template>` is parsed as an inert template element. No shadow root is created.

**Fix:** use `setHTMLUnsafe()` which triggers DSD processing:
```js
container.setHTMLUnsafe('<my-el><template shadowrootmode="open">...</template></my-el>');
```
Or parse with `Document.parseHTMLUnsafe()` for full-document strings. Remember: both APIs skip sanitization. Only use with trusted content, or sanitize separately first.

---

### 3. Forgetting `shadowrootserializable` and wondering why `getHTML()` is empty

**Mistake:**
```html
<template shadowrootmode="open">...</template>
```
```js
element.getHTML({ serializableShadowRoots: true }); // → shadow contents are absent
```

Without opting the shadow root into serialization, `getHTML()` silently omits it.

**Fix:** add the `shadowrootserializable` attribute to the template, or pass `{ serializable: true }` to `attachShadow()`.

---

### 4. Duplicating styles between the `<template>` and the JS fallback

**Mistake:** keeping the two in sync by hand leads to drift. The server sends one set of styles; the JS fallback renders slightly differently.

**Fix:** store the shadow DOM template as a shared string or a `<template id>` element in the document, and reference it from both paths:

```js
// One source of truth
const SHADOW_TEMPLATE = document.getElementById('user-card-template');

class UserCard extends HTMLElement {
  constructor() {
    super();
    if (!this.shadowRoot) {
      this.attachShadow({ mode: 'open', serializable: true });
      this.shadowRoot.appendChild(SHADOW_TEMPLATE.content.cloneNode(true));
    }
  }
}
```

---

### 5. FOUC from external stylesheets inside the shadow root

**Mistake:**
```html
<template shadowrootmode="open">
  <link rel="stylesheet" href="/components/user-card.css">
  ...
</template>
```

The `<link>` triggers a separate fetch. If the stylesheet hasn't loaded by first paint, content renders unstyled.

**Fix for critical styles:** inline them directly in the `<style>` block. Reserve `<link>` for non-critical enhancements, or use `adoptedStyleSheets` post-hydration:

```js
connectedCallback() {
  const sheet = new CSSStyleSheet();
  sheet.replaceSync(/* CSS string */);
  this.shadowRoot.adoptedStyleSheets = [sheet];
}
```

---

### 6. Using the old `shadowroot` attribute name

Before the specification stabilised, the attribute was named `shadowroot` (no `mode`). Chrome shipped that early form before it was renamed to `shadowrootmode` in the standardised version. All modern browsers use `shadowrootmode`. Do not use the old name — it may not parse, or may parse in a mode you don't intend.

**Fix:** always use `shadowrootmode="open"` or `shadowrootmode="closed"`.

---

### 7. Trusting blog posts on support timelines

The DSD specification changed significantly between 2022 and 2024 (attribute rename, serialization additions, `setHTMLUnsafe`). Many tutorials online describe an earlier draft. Support for `getHTML`, `setHTMLUnsafe`, and `shadowrootserializable` arrived later than the initial parsing support.

**Fix:** always check [caniuse.com/declarative-shadow-dom](https://caniuse.com/declarative-shadow-dom) and the MDN pages for each API before shipping. Use the "Baseline" badge as a quick signal but drill into per-method support for the serialization APIs.

---

## Terms used

- **Declarative Shadow DOM (DSD)** — a mechanism allowing a shadow root to be declared directly in HTML markup, parsed by the HTML parser without JavaScript, using `<template shadowrootmode="...">`.

- **`shadowrootmode`** — the attribute on a `<template>` element that triggers DSD parsing; its value (`"open"` or `"closed"`) sets the shadow root's mode. Do not confuse with the obsolete `shadowroot` attribute from pre-standard drafts.

- **`shadowrootserializable`** — a boolean attribute on `<template shadowrootmode>` (or the `serializable` option on `attachShadow()`) that opts the resulting shadow root into serialization by `getHTML()`.

- **`getHTML({ serializableShadowRoots })`** — a method on `Element` and `ShadowRoot` that serializes the DOM to an HTML string, optionally including shadow roots that have been marked serializable. Unlike `innerHTML`, it can round-trip shadow DOM structure.

- **`setHTMLUnsafe(html)`** — a method on `Element` and `ShadowRoot` that parses an HTML string and sets it as the element's content, *with* DSD processing (unlike `innerHTML`). Performs no sanitization — hence "Unsafe".

- **`Document.parseHTMLUnsafe(html)`** — a static method that parses a full HTML document string with DSD processing and returns a `Document`, without evaluating scripts. Useful for server-side serialization round-trips and SSR tooling.

- **hydration** — the process of attaching JavaScript behaviour (event listeners, lifecycle callbacks, observers) to DOM nodes that were already rendered by the server. In the DSD world, hydration does *not* re-render the shadow tree — it upgrades the existing one.

- **upgrade** — the browser's act of instantiating a custom element's class and calling its constructor and `connectedCallback` for elements that were parsed before `customElements.define()` ran. Upgraded elements that already have a DSD shadow root must not call `attachShadow()` again.

- **FOUC (Flash of Unstyled Content)** — a rendering artifact where the browser paints content before its styles are applied, causing a brief visible jump. DSD eliminates FOUC for inline-styled components because styles are applied during the initial parse.

- **`serializable`** (shadow root property/option) — the boolean flag on a shadow root (set via `attachShadow({ serializable: true })` or `shadowrootserializable` attribute) that controls whether `getHTML()` will include it in serialized output.

- **Baseline Newly Available** — a signal from the web-platform-dx group indicating that a feature is available in all three major browser engines (Chromium, Firefox, WebKit) but may not yet be in all users' hands on older device update cycles. DSD reached this status in August 2024. "Baseline Widely Available" follows roughly 30 months later.

- **`DOMParser.parseFromString()`** — the older parsing API; *does* handle DSD when called with `'text/html'` as the MIME type (unlike `innerHTML`), though `parseHTMLUnsafe()` is now preferred for this use case.

---

## Going deeper

- **MDN — Declarative Shadow DOM**: the canonical reference for current attribute names, serialization API signatures, and per-browser support tables. Always preferred over blog posts for exact API shapes.  
  `https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_shadow_DOM`

- **MDN — `ShadowRoot.getHTML()`**: serialization options and support matrix.  
  `https://developer.mozilla.org/en-US/docs/Web/API/ShadowRoot/getHTML`

- **web.dev — Declarative Shadow DOM**: Google's explainer, useful for the design rationale.  
  `https://web.dev/articles/declarative-shadow-dom`

- **caniuse — Declarative Shadow DOM**: live support table.  
  `https://caniuse.com/declarative-shadow-dom`

- **WICG discussion thread**: the original proposal discussion, valuable for understanding what was explicitly ruled out and why.  
  `https://discourse.wicg.io/t/declarative-shadow-dom/1904/`

**Practice**: take the `user-card` artifact and build a second component — a `<skeleton-loader>` — that renders a placeholder shimmer purely from DSD markup (no JS). Confirm it works with the network throttled to "Slow 3G" and scripts disabled. Then add a JS `connectedCallback` that removes the shimmer and reveals real content once data is loaded.

**Bridge to L10**: you now know how to produce and hydrate web components on the server. The final rung asks: when should you? L10 — *Interop and the Architect's Verdict* — puts web components in the room with React, Vue, and Angular, maps exactly where the attribute/property/event impedance mismatches live, and gives you the framework for deciding whether the platform wins or a framework does.
