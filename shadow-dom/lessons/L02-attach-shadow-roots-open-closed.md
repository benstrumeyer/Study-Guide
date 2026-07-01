# Attaching a Shadow Root: open vs closed
> **Your first shadow tree, no framework required**: attach a shadow root to a plain `<div>`, prove the boundary works both directions, then learn exactly what `closed` mode does and does not buy you.

**Tier:** Beginner  ·  **Lesson handle:** Hand-write a script that attaches an open shadow root to a plain `<div>`, injects a styled tree, proves encapsulation both directions, then flips to `closed` and shows `host.shadowRoot` is `null`.

---

## Intuition

Imagine a hotel room with one-way glass walls. From the hallway, guests see only an opaque surface — they cannot see your furniture, your mess, your choice of wallpaper. But you, inside the room, can see perfectly well out the window into the world. That is roughly what a shadow root does to a DOM node: it gives the node a private interior that outside styles and scripts cannot accidentally enter, while the node itself remains fully visible as an element on the page.

The rung-one lesson introduced the *why* — style and ID trampling, the browser's own use of shadow trees inside `<input>` and `<video>`. This lesson is the *how*: the moment you stop observing shadow DOM from the outside and start building it yourself. And the most important insight is that you do not need custom elements, build tools, or a framework. A single `<div>` and four lines of JavaScript are enough to prove every concept.

When you call `element.attachShadow({ mode: 'open' })`, you are not creating a new element. You are handing the existing element a private sub-tree. That element becomes the **host**. The object returned by `attachShadow` is the **shadow root** — a special `DocumentFragment`-like node that acts as the root of the **shadow tree**. Everything you append to the shadow root lives inside the shadow tree and is subject to the boundary.

The `mode` option is the one decision you make at attachment time that you cannot change later. It controls one thing precisely: whether `host.shadowRoot` (the public property on the element) returns the shadow root or `null`. That is the entire mechanical difference between `open` and `closed`. Everything else — style encapsulation, event retargeting, slot projection — is identical in both modes.

---

## What's actually happening

### The host, the root, and the tree

Three vocabulary words cover almost every Shadow DOM conversation:

**Host** — the regular DOM element to which a shadow tree is attached. Before `attachShadow` is called, it is just a `<div>` or `<section>` or a custom element. After the call, it wears its shadow tree wherever it renders.

**Shadow root** — the object returned by `attachShadow`. Its type is `ShadowRoot`, a subclass of `DocumentFragment`. You append children to it exactly as you would to any other DOM node.

**Shadow tree** — the full subtree hanging off the shadow root. Every element, text node, and style rule you put under the shadow root lives inside the shadow tree and is scoped to it.

The rest of the DOM — the document itself and everything outside the shadow tree — is called the **light DOM** (or sometimes the "document tree"). When a shadow host is rendered, the browser composites the light DOM and the shadow tree together, but keeps them logically separate.

### What attachShadow actually does

```js
const root = host.attachShadow({ mode: 'open' });
```

Under the hood the browser:

1. Creates a new `ShadowRoot` node.
2. Associates it with `host` as its shadow root.
3. Sets `root.host` to point back at `host` (always accessible, regardless of mode).
4. Either sets `host.shadowRoot = root` (open) or keeps `host.shadowRoot = null` (closed).
5. Returns the `ShadowRoot` so your script can work with it.

From this point forward, any CSS rules on the page that target elements by tag name, class, ID, or attribute will not penetrate the shadow boundary. Equally, any `<style>` blocks inside the shadow tree do not leak out. The boundary is symmetric.

### Which elements can host a shadow tree

Not every element accepts `attachShadow`. The spec permits a specific allowlist of built-in elements and any valid custom element (one whose tag name contains a hyphen). The permitted built-in elements include `article`, `aside`, `blockquote`, `body`, `div`, `footer`, `h1` through `h6`, `header`, `main`, `nav`, `p`, `section`, and `span`. Elements like `<img>`, `<a>`, `<input>`, and `<button>` are excluded because they have their own rendering logic or security considerations.

Attempting to call `attachShadow` on a disallowed element throws a `DOMException` with the message "This element does not support attachShadow". You will see this immediately in the console, so it is easy to detect.

### The open/closed distinction, precisely

The entirety of the `open` vs `closed` distinction lives in one place: the `host.shadowRoot` property.

- **Open**: `host.shadowRoot` returns the `ShadowRoot`. Any script that has a reference to `host` can reach the shadow root via `host.shadowRoot`. Browser DevTools show the shadow tree without any special configuration.
- **Closed**: `host.shadowRoot` returns `null`. Scripts cannot reach the shadow root through the host's public property.

However — and this is the critical caveat — the reference returned by `attachShadow` itself is always the live root, regardless of mode. If you store that reference in a variable at the time of attachment, you can use it forever. There is no API that invalidates or revokes it. This means `closed` mode only hides the root from *code that does not already have the reference*. It does not hide it from:

- Your own module (you called `attachShadow` and got the reference back).
- Browser DevTools (they use privileged APIs to inspect the tree regardless of mode).
- Browser extensions (the `openOrClosedShadowRoot` WebExtension API bypasses the mode flag).
- Any third-party script that patches `Element.prototype.attachShadow` before your code runs, captures the return value, and stores it.

That last point bears emphasis. A script included before yours on the page can intercept every `attachShadow` call by overriding the prototype method. Since `closed` mode offers no cryptographic or sandbox guarantee, it is not a security boundary in the same sense an `<iframe sandbox>` is.

The practical upshot: `closed` mode is useful for one narrow purpose — preventing *accidental* access to internals from consumers of your component who might otherwise poke at `host.shadowRoot` directly. It is appropriate for polished third-party widget libraries where you want to enforce that the public API is all users should touch. It is not appropriate as a security measure, and it is often a bad idea in application code because it breaks DevTools inspection and complicates debugging.

### Style encapsulation mechanics

When the browser evaluates CSS, it scopes each stylesheet to its containing tree. A `<style>` block inside the shadow root is scoped to the shadow tree. A `<style>` block in the outer document is scoped to the document tree. The two never mix by default.

This is not accomplished via specificity or `!important` gymnastics — it is a structural isolation at the parsing level. Even a selector with infinite specificity (like `[id="foo"]`) in the outer document cannot match an element inside a shadow tree, because the selector simply never evaluates against nodes in a different tree.

The reverse is equally true. A `p { color: red; }` rule inside a shadow tree does not color `<p>` elements in the outer document.

---

## The workflow (copy this)

Open a plain HTML file (no build tools, no imports) and follow each step. You will see the encapsulation proofs appear directly in the browser.

**Step 1 — Create the HTML scaffold**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Shadow Root: open vs closed</title>
  <style>
    /* Page-level styles — these should NOT reach inside the shadow tree */
    p { color: red; font-family: serif; }
    .page-paragraph { background: yellow; }
  </style>
</head>
<body>

  <!-- This paragraph is in light DOM — it WILL be styled red -->
  <p class="page-paragraph">I am a light-DOM paragraph. I am red and yellow.</p>

  <!-- This div will become the shadow host -->
  <div id="host"></div>

  <!-- A second div to prove the shadow style doesn't leak out -->
  <div id="outside">
    <p>I am outside the shadow. The shadow's internal style should not affect me.</p>
  </div>

  <script src="shadow-demo.js"></script>
</body>
</html>
```

**Step 2 — Attach the shadow root and build the tree**

Create `shadow-demo.js`:

```js
// 1. Grab the host element
const host = document.getElementById('host');

// 2. Attach an open shadow root
const shadowRoot = host.attachShadow({ mode: 'open' });

// 3. Give the shadow tree some markup
shadowRoot.innerHTML = `
  <style>
    /* This style is scoped to the shadow tree only */
    p {
      color: blue;
      font-family: monospace;
      border: 2px solid blue;
      padding: 8px;
    }
  </style>
  <p id="shadow-p">I am inside the shadow tree. I should be blue and monospaced.</p>
`;
```

**Step 3 — Open the file in a browser and observe**

You should see three paragraphs:

1. **"I am a light-DOM paragraph."** — red text, yellow background. The page CSS worked.
2. **"I am inside the shadow tree."** — blue text, monospace font, blue border. The shadow CSS worked, and the page's `p { color: red }` did not override it.
3. **"I am outside the shadow."** — red text (from page CSS), no blue border. The shadow's internal `p` rule did not leak out.

**Step 4 — Prove the boundary from JavaScript**

Add this to `shadow-demo.js`:

```js
// Query from the page — should find NOTHING inside the shadow tree
const fromPage = document.querySelector('#shadow-p');
console.log('From page querySelector:', fromPage);
// Expected: null

// Query through the shadow root — should find the element
const fromRoot = shadowRoot.querySelector('#shadow-p');
console.log('From shadowRoot.querySelector:', fromRoot);
// Expected: <p id="shadow-p">...

// Verify open mode: host.shadowRoot should return the root
console.log('host.shadowRoot:', host.shadowRoot);
// Expected: #shadow-root (open)

// Verify the host back-reference
console.log('shadowRoot.host === host:', shadowRoot.host === host);
// Expected: true
```

Open the browser console. Confirm `fromPage` is `null` and `fromRoot` is the paragraph element.

**Step 5 — Flip to closed mode and observe the difference**

Change one line in `shadow-demo.js`:

```js
// Change 'open' to 'closed'
const shadowRoot = host.attachShadow({ mode: 'closed' });
```

Now add this check:

```js
console.log('host.shadowRoot in closed mode:', host.shadowRoot);
// Expected: null

// But our local reference still works fine:
console.log('Direct reference still works:', shadowRoot.querySelector('#shadow-p'));
// Expected: <p id="shadow-p">...
```

The visual rendering is identical — the paragraph is still blue and still encapsulated. The only change is that `host.shadowRoot` is `null`. Your own `shadowRoot` variable still works because you hold the reference from the `attachShadow` return value.

**Step 6 — Confirm DevTools sees both modes**

Open the Elements panel in Chrome or Firefox DevTools. Look at `<div id="host">`. You will see a `#shadow-root` node in the tree regardless of whether mode is `open` or `closed`. DevTools uses privileged access that bypasses the mode flag. This is exactly why `closed` mode is not a security boundary.

---

## Produce the artifact

This is the complete, self-contained demo that proves all the concepts. Save it as two files and open `index.html` directly in a browser (no server needed).

**`index.html`**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>L02 — Shadow Root: open vs closed</title>
  <style>
    body { font-family: system-ui; padding: 2rem; }
    h2 { margin-top: 2rem; }
    p { color: crimson; }                /* page-level — should NOT enter shadow */
    .box { border: 1px solid #ccc; padding: 1rem; margin: 1rem 0; }
    #log { background: #1e1e1e; color: #d4d4d4; padding: 1rem;
           font-family: monospace; white-space: pre; border-radius: 4px; }
  </style>
</head>
<body>
  <h1>Shadow DOM: open vs closed</h1>

  <h2>Light DOM (no shadow)</h2>
  <div class="box">
    <p>I am in the light DOM. Page CSS colors me crimson.</p>
  </div>

  <h2>Shadow Host (open mode)</h2>
  <div id="open-host" class="box"></div>

  <h2>Shadow Host (closed mode)</h2>
  <div id="closed-host" class="box"></div>

  <h2>Outside the shadow (leak check)</h2>
  <div class="box">
    <p id="outside-p">I am outside both shadows. Shadow styles must not reach me.</p>
  </div>

  <h2>Console output</h2>
  <div id="log"></div>

  <script src="shadow-demo.js"></script>
</body>
</html>
```

**`shadow-demo.js`**

```js
// ─── Utility: log to page and console ───────────────────────────────────────
const logEl = document.getElementById('log');
function log(label, value) {
  const line = `${label}: ${String(value)}`;
  console.log(line);
  logEl.textContent += line + '\n';
}

// ─── OPEN MODE ──────────────────────────────────────────────────────────────
const openHost = document.getElementById('open-host');
const openRoot = openHost.attachShadow({ mode: 'open' });

openRoot.innerHTML = `
  <style>
    p {
      color: royalblue;
      font-family: monospace;
      border: 2px solid royalblue;
      padding: 6px;
    }
  </style>
  <p id="open-p">I live inside an OPEN shadow root. I am blue.</p>
`;

// ─── CLOSED MODE ────────────────────────────────────────────────────────────
const closedHost = document.getElementById('closed-host');
const closedRoot = closedHost.attachShadow({ mode: 'closed' });

closedRoot.innerHTML = `
  <style>
    p {
      color: darkorchid;
      font-family: monospace;
      border: 2px dashed darkorchid;
      padding: 6px;
    }
  </style>
  <p id="closed-p">I live inside a CLOSED shadow root. I am purple.</p>
`;

// ─── PROOF 1: page CSS does not enter shadows ────────────────────────────────
// The page has p { color: crimson } — shadow paragraphs should not be crimson.
// Visual inspection confirms this. We can also check computed styles:
const openPara = openRoot.querySelector('#open-p');
const openColor = getComputedStyle(openPara).color;
log('Open shadow <p> computed color (should be royalblue, not crimson)', openColor);

// ─── PROOF 2: shadow CSS does not leak out ───────────────────────────────────
const outsidePara = document.getElementById('outside-p');
const outsideColor = getComputedStyle(outsidePara).color;
log('Outside <p> computed color (should be crimson, not royalblue/purple)', outsideColor);

// ─── PROOF 3: document.querySelector cannot pierce the boundary ──────────────
const fromDoc = document.querySelector('#open-p');
log('document.querySelector("#open-p") (should be null)', fromDoc);

const fromRoot = openRoot.querySelector('#open-p');
log('openRoot.querySelector("#open-p") (should be the element)', fromRoot?.tagName);

// ─── PROOF 4: open mode — host.shadowRoot returns the root ──────────────────
log('openHost.shadowRoot (should be ShadowRoot, not null)', openHost.shadowRoot?.toString());

// ─── PROOF 5: closed mode — host.shadowRoot returns null ────────────────────
log('closedHost.shadowRoot (should be null)', closedHost.shadowRoot);

// ─── PROOF 6: closed direct reference still works ────────────────────────────
const fromClosed = closedRoot.querySelector('#closed-p');
log('closedRoot.querySelector via direct ref (should be the element)', fromClosed?.tagName);

// ─── PROOF 7: host back-reference ───────────────────────────────────────────
log('openRoot.host === openHost', openRoot.host === openHost);
log('closedRoot.host === closedHost', closedRoot.host === closedHost);
```

When you open `index.html`, the page shows:
- Light DOM paragraph in crimson (page CSS works).
- Open shadow paragraph in royal blue (shadow CSS works; page CSS blocked).
- Closed shadow paragraph in dark orchid (same encapsulation, different color to distinguish).
- Outside paragraph in crimson (shadow styles did not leak).

The log panel prints the JavaScript proofs verbatim. All assertions should match the expected values in the comments.

---

## Pitfalls

**Pitfall 1 — Calling `attachShadow` on a disallowed element**

```js
// Throws: "This element does not support attachShadow"
document.querySelector('img').attachShadow({ mode: 'open' });
```

The fix: use `div`, `section`, `span`, or any other permitted element. If you are building a custom element (a tag with a hyphen), it is always permitted.

---

**Pitfall 2 — Calling `attachShadow` twice on the same element**

```js
const root1 = host.attachShadow({ mode: 'open' });
const root2 = host.attachShadow({ mode: 'open' }); // Throws!
```

You cannot attach more than one shadow root to a single element. The call throws a `DOMException`. If you need to update content, use `root1.innerHTML = ...` or manipulate `root1`'s children — do not try to re-attach.

---

**Pitfall 3 — Expecting `closed` to hide the tree from DevTools**

Many developers discover `closed` mode, assume it provides privacy from end users, then realize DevTools shows the tree anyway. This is intentional. DevTools has privileged access that does not go through `host.shadowRoot`. Do not use `closed` mode to hide anything you genuinely need to keep secret from the user's own browser.

---

**Pitfall 4 — Thinking `closed` mode is a different encapsulation tier**

Style encapsulation works identically in open and closed modes. Both modes block page CSS from entering and shadow CSS from leaving. The mode flag affects only one thing: whether `host.shadowRoot` returns the root or `null`. If you are choosing `closed` "to make encapsulation stronger," you are solving the wrong problem.

---

**Pitfall 5 — Losing the closed root reference**

```js
function buildWidget(host) {
  host.attachShadow({ mode: 'closed' });
  // Return value discarded! Now nobody can reach the root.
}
```

If you use `closed` mode, you must store the returned root somewhere your own component code can reach it — typically in a `WeakMap` keyed on the host, or in a closure. Discarding the return value of `attachShadow` in closed mode means you have permanently locked yourself out of your own tree.

A common pattern for library authors:

```js
const roots = new WeakMap();

function buildWidget(host) {
  const root = host.attachShadow({ mode: 'closed' });
  roots.set(host, root);
  // ... populate root ...
}

function updateWidget(host) {
  const root = roots.get(host); // retrieve it later
  // ... update root ...
}
```

---

**Pitfall 6 — `innerHTML` on the host, not the root**

```js
// Wrong: this replaces the host's light DOM children, not the shadow tree
host.innerHTML = '<p>Hello</p>';

// Right: put content into the shadow root
shadowRoot.innerHTML = '<p>Hello</p>';
```

The shadow root and the host element's light DOM children are separate. Setting `innerHTML` on the host element itself does not affect the shadow tree. (Those light DOM children can be projected via slots, covered in L04, but they are not the shadow tree.)

---

**Pitfall 7 — Trying to change mode after attachment**

`mode` is set at attachment time and is permanently fixed. `shadowRoot.mode` is a read-only property. There is no way to convert an open root to a closed one or vice versa after the fact. Plan your mode choice before you call `attachShadow`.

---

## Terms used

**Host element** — The regular DOM element to which a shadow tree is attached. It continues to exist in the outer document while carrying a private internal tree.

**Shadow root** — The `ShadowRoot` object returned by `attachShadow`. It is the root node of the shadow tree, analogous to `document` for the main document. All shadow content is appended here.

**Shadow tree** — The full subtree of nodes living under the shadow root. These nodes are encapsulated from the outer document.

**Light DOM** — The ordinary document tree. Nodes in the light DOM are not encapsulated by default. From the perspective of a shadow host, its own light DOM children (placed by consumers of the component) are also sometimes called "light DOM" to distinguish them from the shadow tree.

**`attachShadow({ mode })`** — The method that creates and attaches a shadow root to a host element. Returns the `ShadowRoot`. Takes a required `mode` option of `'open'` or `'closed'`.

**`mode: 'open'`** — Shadow root mode in which `host.shadowRoot` returns the `ShadowRoot`. The root is accessible to any script that has a reference to the host.

**`mode: 'closed'`** — Shadow root mode in which `host.shadowRoot` returns `null`. The only way to access the root is via the reference returned by `attachShadow` at creation time. Does not affect style encapsulation or DevTools visibility.

**`host.shadowRoot`** — The public read-only property on an element. Returns the attached `ShadowRoot` if mode is `open`, `null` if mode is `closed` or if no shadow root is attached.

**`shadowRoot.host`** — The back-reference from the shadow root to its host element. Always set, regardless of mode.

**Shadow boundary** — The conceptual line between the shadow tree and the outer document. CSS selectors and `document.querySelector` do not cross it by default. Events crossing it are subject to retargeting (covered in L06).

**Encapsulation** — The property that styles, IDs, and DOM queries are scoped to their tree and do not leak into or out of the shadow boundary.

---

## Going deeper

The natural experiment to run next is breaking encapsulation deliberately — not through a bug, but through the language features designed for it. CSS custom properties (`--my-color: blue`) and inherited CSS properties (`font-family`, `color` with `inherit`) pass through the shadow boundary by design. You can set a custom property on the host and read it inside the shadow tree.

Try adding this to your demo:

```css
/* in the page stylesheet */
#open-host {
  --accent: hotpink;
}
```

```css
/* inside the shadow root's <style> */
p {
  color: var(--accent, royalblue); /* falls back to royalblue if unset */
}
```

The paragraph will turn hotpink, even though the shadow boundary is intact. This is not a flaw — it is the designed communication channel for theming components from outside. L03 maps all of these boundary permeations precisely: what the boundary blocks, what always leaks through (inherited properties), what leaks through by convention (custom properties), and how `adoptedStyleSheets` lets you share style objects efficiently between a document and its shadow trees without duplicating CSS text.

---

*Next rung →* **L03: What the Boundary Blocks (and What Leaks Through)** — inherited properties, custom properties, and `adoptedStyleSheets` as the performant style-sharing mechanism.
