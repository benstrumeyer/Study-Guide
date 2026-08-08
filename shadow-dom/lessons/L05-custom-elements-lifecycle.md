# Custom Elements and Their Lifecycle
> **The heart of the story**: Build a real, reusable element with a correct lifecycle — then watch it survive being defined after it already exists in the HTML.

**Tier:** Intermediate  ·  **Lesson handle:** A self-contained `<user-avatar name size>` element that reflects attributes to properties and back, reacts to `attributeChangedCallback`, cleans up listeners in `disconnectedCallback`, and survives being defined *after* it already appears in the HTML (upgrade).

---

## Intuition

Think of a custom element class the way you think of a blueprint for a contractor. The blueprint says: "This room needs a load-bearing wall here, two windows, and a skylight." The blueprint is the class. Every house built from that blueprint is an instance — a DOM element.

The lifecycle callbacks are the contractor's checklist items that fire at specific moments: when the room is first framed (`constructor`), when it is attached to the building (`connectedCallback`), when it is torn out (`disconnectedCallback`), when it moves to a different building (`adoptedCallback`), and when a specification on the blueprint changes — "make the skylight bigger" — (`attributeChangedCallback`).

The critical twist: the blueprint might be delivered *after* some houses are already half-built. The city inspector (the browser) has been holding those unfinished rooms in a neutral "unknown element" state, waiting for the blueprint to arrive. The moment it does, every existing instance is upgraded in place. This is not a special mode — it is the normal path for any page that parses HTML before JavaScript finishes loading, which is almost every real page.

---

## What's actually happening

### Two kinds of custom elements

The spec defines two flavors:

1. **Autonomous custom elements** — extend `HTMLElement` directly, use a brand-new tag name. These are the workhorse and the only kind covered in depth here.
2. **Customized built-in elements** — extend a specific built-in like `HTMLButtonElement` and are used with `<button is="my-button">`. Safari has never implemented these and has no plan to do so. Until a polyfill or cross-browser support arrives, avoid them for any production work. Stick to autonomous elements.

### Valid names

The custom element name must:
- Contain at least one hyphen (`-`)
- Start with a lowercase ASCII letter
- Not be one of a short reserved list (`annotation-xml`, `color-profile`, `font-face`, `font-face-src`, `font-face-uri`, `font-face-format`, `font-face-name`, `missing-glyph`)

The hyphen rule is the important one. It lets the parser cheaply distinguish custom elements from current and future HTML elements (which the spec guarantees will never contain a hyphen in their tag name). `userAvatar` is illegal. `user-avatar` is fine.

### The registry

`customElements` is a global `CustomElementRegistry`. You call `customElements.define('user-avatar', UserAvatar)` to bind a tag name to a class. Each name can be defined only once — a second call for the same name throws.

### The constructor

The constructor runs when the element is created via `document.createElement('user-avatar')`, `new UserAvatar()`, or during an upgrade. It has hard rules baked into the spec:

- You **must** call `super()` as the first statement, with no arguments.
- You **must not** read or write any attributes. In the non-upgrade case, the element has no attributes yet. Relying on them here ties you to upgrade behavior only and breaks `createElement`.
- You **must not** add children. `appendChild` in the constructor throws from the parser's perspective.
- You **may** attach a shadow root (`this.attachShadow`).
- You **may** set up event listeners.
- You **may** set internal state / default values.

The rule of thumb: the constructor sets up the component's *structure*, not its *content*. Content comes from attributes and children, which arrive later.

### connectedCallback

Fires every time the element is inserted into a *connected* document (i.e., one that is reachable from `document`). "Every time" matters — if you move an element via `appendChild` from one parent to another it fires again. Conversely, inserting into a detached fragment does not fire it.

This is where you should:
- Fetch remote data
- Start timers or subscriptions
- Read initial attribute values and render

Always pair setup here with teardown in `disconnectedCallback`.

### disconnectedCallback

Fires every time the element is removed from a connected document. Use it to cancel subscriptions, remove global event listeners, and clear timers. A missing `disconnectedCallback` is a classic memory-leak vector — a `ResizeObserver` or `setInterval` keeps the element alive long after it left the DOM.

### adoptedCallback

Fires when the element is moved from one `Document` to another — for example, from the main page into an `<iframe>`'s document via `document.adoptNode()`. Uncommon in practice, but the hook exists if you need to re-register document-scoped listeners after the move.

### attributeChangedCallback

This is the reactive heart of custom elements. Signature:

```js
attributeChangedCallback(name, oldValue, newValue)
```

It fires when a *watched* attribute is added, changed, or removed. The browser does not watch all attributes — only those you declare in the static `observedAttributes` getter. Unobserved attributes change silently.

```js
static get observedAttributes() {
  return ['name', 'size'];
}
```

`oldValue` is `null` when the attribute is first added; `newValue` is `null` when it is removed. Both are always strings — the DOM has no typed attributes.

### Attribute/property reflection

HTML attributes are strings in the DOM. JavaScript properties can be any type. Reflection is the pattern of keeping them in sync by wiring the attribute side to `attributeChangedCallback` and the property side to `get`/`set` accessors that call `this.setAttribute` / `this.removeAttribute`.

The canonical shape:

```js
get name() {
  return this.getAttribute('name') ?? '';
}
set name(val) {
  if (val == null) {
    this.removeAttribute('name');
  } else {
    this.setAttribute('name', String(val));
  }
}
```

With this in place a consumer can use either surface:

```js
el.name = 'Priya';           // property → setAttribute → attributeChangedCallback → render
el.setAttribute('name', 'Priya'); //          setAttribute → attributeChangedCallback → render
```

Both paths converge at `attributeChangedCallback`, giving you one canonical render site.

**Watch out for infinite loops.** If your setter calls `setAttribute` and your `attributeChangedCallback` calls the setter, you have a cycle. Guard it:

```js
set name(val) {
  const s = String(val ?? '');
  if (this.getAttribute('name') !== s) {
    this.setAttribute('name', s);
  }
}
```

### Upgrade timing and customElements.whenDefined

When the HTML parser encounters `<user-avatar name="Priya">` and the definition has not been registered yet, it creates an `HTMLElement` instance with the tag name stored but no custom behavior. This is an *upgrade candidate*. The moment `customElements.define('user-avatar', UserAvatar)` runs, the browser:

1. Finds every existing upgrade candidate for that name in all connected documents.
2. Runs the constructor on each (passing the existing element as `this` via a special internal path).
3. Fires `attributeChangedCallback` for each observed attribute that already has a value.
4. Fires `connectedCallback` if the element is currently connected.

Steps 3 and 4 happen *in order*, so by the time `connectedCallback` fires during an upgrade, `attributeChangedCallback` has already run for the element's initial attributes. This means you can safely read `this.name` inside `connectedCallback` rather than re-parsing attributes yourself.

`customElements.whenDefined('user-avatar')` returns a Promise that resolves with the constructor when the definition is registered (or immediately if it already is). Use it to safely wait before accessing custom-element-specific APIs from outside:

```js
await customElements.whenDefined('user-avatar');
document.querySelector('user-avatar').triggerAnimation();
```

You can also use `customElements.upgrade(root)` to imperatively upgrade all candidates in a subtree — useful when you've built a fragment of HTML in a string and appended it before the definition was ready.

```mermaid
stateDiagram-v2
  [*] --> UpgradeCandidate: parsed before define() runs
  [*] --> Constructed: createElement or already-defined tag
  UpgradeCandidate --> Constructed: customElements.define executes
  Constructed --> Connected: connectedCallback
  Connected --> Connected: attributeChangedCallback fires for observed attrs
  Connected --> Disconnected: disconnectedCallback
  Disconnected --> Connected: re-inserted into document
  Connected --> Connected: adoptedCallback fires when moved to new Document
```

*An element occupies exactly one lifecycle state at a time; attributeChangedCallback and adoptedCallback fire as self-transitions without ever leaving Connected.*

---

## The workflow (copy this)

Follow these steps to build and verify a correct custom element from scratch.

**1. Create the HTML file first — with the element used before the script.**

This forces you to think about and verify the upgrade path immediately rather than discovering it months later:

```html
<!DOCTYPE html>
<html lang="en">
<head><meta charset="UTF-8"><title>user-avatar demo</title></head>
<body>

  <!-- Used BEFORE the definition is loaded -->
  <user-avatar name="Priya Sharma" size="48"></user-avatar>
  <user-avatar name="Leon Müller" size="64"></user-avatar>

  <script type="module" src="user-avatar.js"></script>
</body>
</html>
```

**2. Scaffold the class with a minimal constructor.**

```js
class UserAvatar extends HTMLElement {
  constructor() {
    super();
    this.attachShadow({ mode: 'open' });
  }
}
customElements.define('user-avatar', UserAvatar);
```

Open the page. In DevTools, inspect the elements — they now have shadow roots. The upgrade happened.

**3. Add `observedAttributes` and `attributeChangedCallback`.**

```js
static get observedAttributes() {
  return ['name', 'size'];
}

attributeChangedCallback(attr, oldVal, newVal) {
  this._render();
}
```

**4. Add a `_render` method that uses the current attribute values.**

Keep render idempotent — calling it twice should produce the same output as calling it once.

```js
_render() {
  const name = this.getAttribute('name') ?? '';
  const size = Number(this.getAttribute('size')) || 40;
  // ... build the shadow DOM content
}
```

**5. Add `connectedCallback` and `disconnectedCallback`.**

```js
connectedCallback() {
  this._render();
  window.addEventListener('resize', this._onResize);
}

disconnectedCallback() {
  window.removeEventListener('resize', this._onResize);
}
```

**6. Add the property accessors.**

```js
get name() { return this.getAttribute('name') ?? ''; }
set name(val) {
  if (val == null) this.removeAttribute('name');
  else if (this.getAttribute('name') !== String(val)) this.setAttribute('name', String(val));
}

get size() { return Number(this.getAttribute('size')) || 40; }
set size(val) {
  const n = Number(val) || 40;
  if (this.getAttribute('size') !== String(n)) this.setAttribute('size', String(n));
}
```

**7. Verify the upgrade path.**

In the console on the already-loaded page:

```js
// Element existed before definition — verify it upgraded correctly
const el = document.querySelector('user-avatar');
console.assert(el instanceof UserAvatar, 'not upgraded');
console.assert(el.name === 'Priya Sharma', 'name wrong');

// Mutate via property
el.name = 'Alex Chen';
// Mutate via attribute
el.setAttribute('size', '80');
// Both should trigger attributeChangedCallback and re-render visually
```

**8. Verify cleanup.**

```js
const el = document.querySelector('user-avatar');
document.body.removeChild(el);
// disconnectedCallback fired — listener removed
document.body.appendChild(el);
// connectedCallback fired again — listener re-added
```

---

## Produce the artifact

Below is the complete, self-contained `user-avatar.js`. Copy it verbatim, then open the companion HTML above in a browser to see the upgrade path in action.

```js
// user-avatar.js
// A self-contained autonomous custom element.
// Demonstrates: constructor rules, lifecycle callbacks,
// attribute/property reflection, and upgrade survival.

const TEMPLATE = document.createElement('template');
TEMPLATE.innerHTML = `
  <style>
    :host {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-family: system-ui, sans-serif;
    }
    .avatar {
      border-radius: 50%;
      background: #6366f1;
      color: #fff;
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: 700;
      flex-shrink: 0;
      /* size is set via inline style from JS */
    }
    .label {
      font-size: 0.875rem;
      color: #1e293b;
    }
  </style>
  <div class="avatar" part="avatar"></div>
  <span class="label" part="label"></span>
`;

class UserAvatar extends HTMLElement {
  // ─── Registration ────────────────────────────────────────────────────────
  static get observedAttributes() {
    return ['name', 'size'];
  }

  // ─── Constructor ─────────────────────────────────────────────────────────
  constructor() {
    super(); // Must be first, no arguments.

    // Attach shadow root — allowed here.
    const shadow = this.attachShadow({ mode: 'open' });
    shadow.appendChild(TEMPLATE.content.cloneNode(true));

    // Cache refs to shadow children — reading the shadow is fine;
    // reading *this element's* attributes is not allowed here.
    this._avatarEl = shadow.querySelector('.avatar');
    this._labelEl  = shadow.querySelector('.label');

    // Bind listener so we can add/remove the same reference.
    this._onResize = this._onResize.bind(this);
  }

  // ─── Lifecycle ───────────────────────────────────────────────────────────
  connectedCallback() {
    // Safe to read attributes here — they exist whether this is a fresh
    // creation or a post-upgrade connection.
    this._render();
    window.addEventListener('resize', this._onResize);
  }

  disconnectedCallback() {
    // Remove every listener we added in connectedCallback.
    window.removeEventListener('resize', this._onResize);
  }

  adoptedCallback() {
    // Moved to a new document. Re-render to pick up any document-level
    // style changes. (Uncommon — shown for completeness.)
    this._render();
  }

  attributeChangedCallback(attr, oldVal, newVal) {
    // Called for every observed attribute change, including during upgrade.
    // oldVal is null on first set; newVal is null on removal.
    if (oldVal !== newVal) {
      this._render();
    }
  }

  // ─── Public property API (reflected) ─────────────────────────────────────
  get name() {
    return this.getAttribute('name') ?? '';
  }
  set name(val) {
    if (val == null) {
      this.removeAttribute('name');
    } else {
      const s = String(val);
      // Guard prevents infinite setAttribute ↔ attributeChangedCallback loop.
      if (this.getAttribute('name') !== s) {
        this.setAttribute('name', s);
      }
    }
  }

  get size() {
    return Number(this.getAttribute('size')) || 40;
  }
  set size(val) {
    const n = Math.max(16, Number(val) || 40);
    if (this.getAttribute('size') !== String(n)) {
      this.setAttribute('size', String(n));
    }
  }

  // ─── Private ─────────────────────────────────────────────────────────────
  _render() {
    const name = this.name;
    const size = this.size;

    // Derive initials: first letter of first two words.
    const initials = name
      .split(/\s+/)
      .slice(0, 2)
      .map(w => w[0] ?? '')
      .join('')
      .toUpperCase();

    this._avatarEl.textContent   = initials || '?';
    this._avatarEl.style.width   = `${size}px`;
    this._avatarEl.style.height  = `${size}px`;
    this._avatarEl.style.fontSize = `${Math.round(size * 0.4)}px`;
    this._labelEl.textContent    = name;

    // Reflect size back to host so CSS :host queries can use it if desired.
    this.style.setProperty('--avatar-size', `${size}px`);
  }

  _onResize() {
    // Hypothetical: adapt layout on narrow viewports.
    // Included to demonstrate a listener that must be cleaned up.
    const narrow = window.innerWidth < 480;
    this._labelEl.hidden = narrow;
  }
}

// Register. Safe to call multiple times only if you guard it:
if (!customElements.get('user-avatar')) {
  customElements.define('user-avatar', UserAvatar);
}
```

**Companion HTML** (`index.html`):

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>user-avatar upgrade demo</title>
  <style>
    body { font-family: system-ui; padding: 2rem; display: flex; flex-direction: column; gap: 1rem; }
    h2 { margin: 0 0 0.5rem; font-size: 1rem; color: #64748b; }
  </style>
</head>
<body>

  <h2>These elements exist BEFORE the script loads — they will be upgraded:</h2>

  <user-avatar name="Priya Sharma" size="48"></user-avatar>
  <user-avatar name="Leon Müller"  size="64"></user-avatar>
  <user-avatar name="Sam Okafor"   size="56"></user-avatar>

  <!-- Definition loaded after the elements are in the DOM -->
  <script type="module" src="user-avatar.js"></script>

  <script type="module">
    // Wait for the definition, then confirm upgrade health.
    await customElements.whenDefined('user-avatar');

    const avatars = document.querySelectorAll('user-avatar');
    avatars.forEach(el => {
      console.assert(el instanceof customElements.get('user-avatar'), `${el.name} not upgraded`);
    });

    // Mutate via property — triggers attributeChangedCallback → _render.
    avatars[0].name = 'Priya S.';
    avatars[1].size = 80;

    // Mutate via attribute — same path.
    avatars[2].setAttribute('name', 'Samira O.');

    console.log('All checks passed.');
  </script>

</body>
</html>
```

---

## Pitfalls

### 1. Reading attributes in the constructor

```js
// WRONG — throws or returns null, depending on creation path
constructor() {
  super();
  this._color = this.getAttribute('color'); // null here!
  this._render(); // renders with wrong data
}
```

**Fix:** Move all attribute reads to `connectedCallback` or `attributeChangedCallback`. The constructor may not even have attributes populated yet.

### 2. Forgetting to return from `attributeChangedCallback` when nothing changed

```js
attributeChangedCallback(attr, oldVal, newVal) {
  this._render(); // runs even if oldVal === newVal (attribute "set" to same value)
}
```

An `el.setAttribute('name', el.getAttribute('name'))` call will trigger `attributeChangedCallback` with identical old and new values. If `_render` is expensive, guard it:

```js
if (oldVal === newVal) return;
```

### 3. Setter → setAttribute infinite loop

```js
set name(val) {
  this.setAttribute('name', val); // calls attributeChangedCallback
}
attributeChangedCallback(attr, old, next) {
  this.name = next; // calls the setter again → infinite loop
}
```

**Fix:** Either keep `attributeChangedCallback` as the single source of truth and never call the setter from it, or add the guard shown in the artifact (`if (this.getAttribute('name') !== s)`).

### 4. Adding event listeners in the constructor without removing them

```js
constructor() {
  super();
  window.addEventListener('scroll', this._handler); // leaks forever
}
```

**Fix:** Add global listeners in `connectedCallback`, remove in `disconnectedCallback`. Listeners on `this` or the shadow root are scoped to the element and do not need manual cleanup.

### 5. Not binding `this` for listener references

```js
connectedCallback() {
  window.addEventListener('resize', this._onResize);     // adds function A
}
disconnectedCallback() {
  window.removeEventListener('resize', this._onResize);  // tries to remove function B (unbound)
}
```

`this._onResize` evaluated twice produces two different function objects unless you bind once in the constructor:

```js
constructor() {
  super();
  this._onResize = this._onResize.bind(this); // now A === B
}
```

### 6. No hyphen in the element name

```js
customElements.define('useravatar', UserAvatar); // throws DOMException
```

The parser treats hyphen-free names as unknown HTML elements, not upgrade candidates, so the spec rejects the registration outright. You will get a `DOMException: "useravatar" is not a valid custom element name` immediately.

### 7. Registering the same name twice

```js
customElements.define('user-avatar', UserAvatar);
customElements.define('user-avatar', UserAvatar); // throws
```

In module systems with hot-reload you can hit this easily. Guard the call:

```js
if (!customElements.get('user-avatar')) {
  customElements.define('user-avatar', UserAvatar);
}
```

### 8. Using customized built-ins without a polyfill

```html
<button is="fancy-button">Click</button>
```

```js
class FancyButton extends HTMLButtonElement { ... }
customElements.define('fancy-button', FancyButton, { extends: 'button' });
```

This works in Chrome and Firefox but silently does nothing in Safari — the element is just a plain `<button>`. Unless you ship `@ungap/custom-elements` or equivalent, avoid customized built-ins for user-facing components.

### 9. `connectedCallback` fires for detached-then-reconnected elements — treat it as re-entrant

```js
connectedCallback() {
  this._interval = setInterval(...); // second call: creates a second timer!
}
```

**Fix:** Clear any previous state before setting it up again:

```js
connectedCallback() {
  clearInterval(this._interval);
  this._interval = setInterval(...);
}
```

### 10. Assuming upgrade has run before `whenDefined` resolves

`customElements.whenDefined('user-avatar')` resolves when the *definition* is registered, but individual existing elements in deep document trees may still be queued for upgrade if the browser has not ticked yet. For most practical cases this is not an issue, but if you need to guarantee an element has been upgraded before accessing its custom API, call `customElements.upgrade(element)` imperatively first, or query it after `await Promise.resolve()`.

---

## Terms used

- **Autonomous custom element** — A custom element that extends `HTMLElement` directly and introduces a new tag name containing a hyphen. Fully cross-browser.
- **Customized built-in element** — A custom element that extends a specific built-in like `HTMLButtonElement`, used via the `is=""` attribute. Not supported in Safari as of 2025 without a polyfill.
- **CustomElementRegistry** — The global singleton (`window.customElements`) that maps element names to class constructors and exposes `define`, `get`, `whenDefined`, and `upgrade`.
- **`customElements.define(name, constructor)`** — Registers a class as the implementation for a given tag name. Triggers upgrade of all existing candidates in connected documents.
- **Valid custom element name** — Must start with a lowercase ASCII letter, contain at least one hyphen, and not be one of a short reserved list.
- **Constructor rules** — The element constructor must call `super()` first, must not read or write attributes, and must not append children. Shadow root attachment and event listener wiring are allowed.
- **`connectedCallback`** — Lifecycle method called each time the element is inserted into a connected document. The correct place to start side effects.
- **`disconnectedCallback`** — Lifecycle method called each time the element is removed from a connected document. The correct place to tear down side effects.
- **`adoptedCallback`** — Lifecycle method called when the element is moved to a different `Document` via `document.adoptNode`.
- **`attributeChangedCallback(name, oldValue, newValue)`** — Lifecycle method called when an observed attribute is added, changed, or removed. `oldValue`/`newValue` are strings or `null`.
- **`static observedAttributes`** — A static getter returning an array of attribute name strings. Only attributes in this list trigger `attributeChangedCallback`.
- **Upgrade** — The process by which a pre-existing "unknown element" DOM node gets its custom-element class applied retroactively once `customElements.define` runs.
- **Upgrade candidate** — A DOM element whose tag name matches a not-yet-defined custom element name; the browser holds it and upgrades it when the definition arrives.
- **`customElements.whenDefined(name)`** — Returns a Promise that resolves with the constructor once the named element is defined (immediately if already defined).
- **`customElements.upgrade(root)`** — Imperatively upgrades all upgrade candidates within a given subtree. Useful after building HTML strings and appending them.
- **Attribute/property reflection** — The pattern of keeping a DOM attribute and a JavaScript property in sync using `getAttribute`/`setAttribute` in the getter/setter and routing changes through `attributeChangedCallback`.
- **Loop guard** — A conditional in a property setter (`if (this.getAttribute(name) !== val)`) that prevents the setter → `setAttribute` → `attributeChangedCallback` → setter infinite cycle.

---

## Going deeper

**Practice:** Add a `loading` boolean attribute to `<user-avatar>` (present = loading, absent = not). Implement it as a reflected boolean property following the HTML convention: `el.loading = true` calls `setAttribute('loading', '')`, and `el.loading = false` calls `removeAttribute('loading')`. Boolean attributes are the most common attribute type you will get wrong the first time.

**Read:**
- [WHATWG HTML spec §4.13 — Custom elements](https://html.spec.whatwg.org/multipage/custom-elements.html) — the authoritative source; the requirements section for the constructor is especially worth reading verbatim.
- [MDN — Using custom elements](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_custom_elements) — the practical overview.
- [MDN — `CustomElementRegistry.whenDefined()`](https://developer.mozilla.org/en-US/docs/Web/API/CustomElementRegistry/whenDefined) — covers the Promise shape and the `upgrade()` companion.

**Bridge to L06:** You now have a fully functioning element that manages its own internals. But the moment a user clicks inside that shadow root, something subtle happens to the event: the browser *rewrites the target* before the event crosses the boundary. The next lesson — **Events Across the Boundary: Retargeting and `composed`** — explains why that happens, how to control it with the `composed` flag, and how to design a clean custom-event surface as your component's outward contract.
