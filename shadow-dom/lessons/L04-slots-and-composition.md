# Slots: Projecting Light DOM Into the Shadow
> **The component author cuts the holes; the consumer fills them**: slots are the browser's built-in composition primitive for web components.

**Tier:** Novice  ·  **Lesson handle:** Build a `<fancy-dialog>` with a named header slot, a default body slot, and fallback text — then open DevTools and articulate which nodes live in light DOM vs shadow DOM, and wire a `slotchange` handler that logs `assignedElements()`.

---

## Intuition

Imagine a picture-frame store. The store (the component) makes frames in standard sizes and sells them as finished products. But the store does not pick the photo that goes inside — that is your job (the consumer). You bring your own photo, drop it into the frame, and the result looks like a unified object. The photo did not move into the store's workshop. You still own it. You can take it back out at any time and put it in a different frame. The store only defined where the hole is.

Shadow DOM slots work exactly like that. The component author declares `<slot>` elements inside the shadow tree — named holes in the frame. The page author writes children on the custom element in the ordinary document — those are the photos. The browser creates a **flattened tree** for rendering that looks like the photos are inside the frame, but in the actual DOM each node remains exactly where it was created. Light DOM children are owned by the outer document. Shadow DOM slots are owned by the component. The browser holds them together at paint time without actually moving anything.

This is the foundation of component composition. It is how a dialog, a card, a tab panel, or a data-table can let you plug in arbitrary content without surrendering encapsulation. And it is the source of the most common novice mistake: assuming that because slotted content *renders* inside the component, it can be *styled* by the component. It cannot — not without a dedicated styling API you will meet in L07.

---

## What's actually happening

### The two trees and the flattened tree

Every shadow host maintains two conceptually separate trees at once:

- **The shadow tree** — the internal structure you wrote in `attachShadow()`; owned by the component.
- **The light DOM** (also called the "light tree" or "composed children") — the element's actual children in the outer document; owned by the page.

Neither tree is visible to the other's CSS or JavaScript queries by default. But the browser needs to produce a single thing to render. It does this by computing the **flattened tree**: it walks the shadow tree, and wherever it finds a `<slot>`, it substitutes the slot's assigned nodes in place. The result is what you see in DevTools under "Computed" layout, and what the browser paints. No node moved; the flattened tree is a virtual view, not a structural change.

```mermaid
flowchart TD
  subgraph light["Light DOM - owned by the page"]
    H2["h2, slot=header"]
    P["p, default child"]
    BTN["button, slot=actions"]
  end
  subgraph shadow["Shadow Tree - owned by the component"]
    SH["slot name=header<br/>fallback: h2 Dialog"]
    SD["slot, unnamed"]
    SA["slot name=actions"]
  end
  subgraph flat["Flattened Tree - what the browser renders"]
    FH["header area shows H2"]
    FD["body area shows P"]
    FA["actions area shows BTN"]
  end
  H2 -. assigned .-> SH
  P -. assigned .-> SD
  BTN -. assigned .-> SA
  SH --> FH
  SD --> FD
  SA --> FA
```

*Light-DOM children are assigned to shadow slots; neither tree changes structurally — only the flattened tree, used for rendering, merges them.*

### Declarative (automatic) slot assignment

The default mode. You create a shadow root with `attachShadow({ mode: 'open' })` — the `slotAssignment` defaults to `"named"`. Assignment then follows two rules:

1. A light-DOM child with `slot="foo"` is assigned to the shadow slot with `name="foo"`.
2. A light-DOM child with **no** `slot` attribute is assigned to the **default slot** — the `<slot>` element that has no `name` attribute.

A node can be assigned to at most one slot. Text nodes and elements both qualify; comment nodes do not participate in slot assignment.

### Fallback content

If no light-DOM nodes are assigned to a slot, the slot renders its own children as **fallback content**. The moment at least one node is assigned, the fallback is suppressed entirely — it is all-or-nothing per slot.

```html
<!-- shadow tree -->
<slot name="header">
  <h2>Default Title</h2>   <!-- fallback — shown only when nothing is slotted -->
</slot>
```

Fallback content is part of the shadow tree and is therefore styled by the component's own styles. This is the one place you *can* fully style slot-related content.

### `slotchange` event

The `<slot>` element fires a `slotchange` event whenever its set of assigned nodes changes: when nodes are first slotted in, when they are removed, or when they are replaced. The event does *not* fire for mutations *inside* slotted nodes (e.g., changing text content of a slotted `<p>`). It fires on the slot element itself and bubbles within the shadow tree, but it does **not** cross the shadow boundary via normal bubbling — you add the listener to the slot element or to the shadow root.

### `assignedNodes()` and `assignedElements()`

Two methods on `HTMLSlotElement` let you inspect the current assignment programmatically:

```js
slot.assignedNodes()          // NodeList — includes text nodes
slot.assignedNodes({ flatten: true })  // also resolves nested slots

slot.assignedElements()       // Element[] — elements only, no text nodes
slot.assignedElements({ flatten: true })
```

`assignedElements()` is the one you will reach for most often: if you are building a tab-panel and need to know how many `<tab-item>` children were slotted in, text nodes between tags are noise.

The `{ flatten: true }` option matters in nested-component scenarios: if a slot inside your component is itself filled by another slot from an even-outer document, `flatten: true` resolves through all layers and gives you the ultimately-rendered nodes.

### The reverse lookup: `element.assignedSlot`

Any light-DOM node can ask which slot it is currently in:

```js
headerEl.assignedSlot   // returns the <slot name="header"> element, or null
```

Returns `null` if the node is not currently assigned to any slot.

### Imperative (manual) slot assignment

The declarative system covers most cases, but there are situations where you want to programmatically decide which shadow slot a node goes into — for instance, assigning by element `id` rather than by a `slot` attribute, or dynamically reordering content.

For this you create the shadow root with `slotAssignment: "manual"`:

```js
this.attachShadow({ mode: 'open', slotAssignment: 'manual' });
```

Then you call `slot.assign()` with the nodes you want:

```js
const slot = this.shadowRoot.querySelector('slot');
slot.assign(nodeA, nodeB);   // variadic — pass any number of nodes
```

The `assign()` method **replaces** the slot's entire assignment on each call (it is not additive). To clear a slot, call `slot.assign()` with no arguments.

Important constraint: **you cannot mix modes**. A shadow root with `slotAssignment: "manual"` ignores `slot` attributes entirely. A shadow root with the default `"named"` mode ignores `slot.assign()` calls. They are mutually exclusive per shadow root.

As of mid-2025, `assign()` reached **Baseline Widely Available** status (Chrome/Edge 92+, Firefox 92+, Safari 16.4+). Check the [MDN compatibility table](https://developer.mozilla.org/en-US/docs/Web/API/HTMLSlotElement/assign#browser_compatibility) for the latest picture before shipping to production.

### Why slotted nodes are styled by the outer document

This is the single most important fact in this lesson. When the browser computes styles for a slotted node, it treats that node as if it were still in its original position in the outer document — because it *is*. The slotted node inherits from its outer-document ancestors. The component's `<style>` block does not apply to it (with the narrow exception of `::slotted()`, which you will cover in L07).

This means:

- A `color` or `font-family` set on the page's `body` *will* reach slotted content via inheritance.
- A component-internal `.title { color: red }` rule will *not* affect a slotted `<h2 slot="header">` — the selector lives in the wrong tree.
- Custom CSS properties (variables) set on the host *do* bleed through, because they are inherited properties — the same crack-in-the-wall from L03.

If you find yourself writing component styles that accidentally work on slotted content, you are almost certainly relying on inherited properties, not selector penetration.

---

## The workflow (copy this)

Here is the exact procedure to build and inspect `<fancy-dialog>`.

**1. Create the HTML harness**

Open a plain `.html` file (no build tools needed):

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>fancy-dialog demo</title>
  <style>
    /* Outer page styles — these CAN reach slotted content */
    body { font-family: sans-serif; background: #f5f5f5; }
    h2   { margin: 0; color: #1a1a2e; }   /* will affect the slotted <h2> */
    p    { line-height: 1.6; }
  </style>
</head>
<body>

  <fancy-dialog>
    <h2 slot="header">Confirm deletion</h2>
    <p>Are you sure you want to delete this record? This action cannot be undone.</p>
    <button slot="actions">Cancel</button>
    <button slot="actions">Delete</button>
  </fancy-dialog>

  <!-- A second instance with no header — will show fallback -->
  <fancy-dialog>
    <p>Loading…</p>
  </fancy-dialog>

  <script src="fancy-dialog.js"></script>
</body>
</html>
```

**2. Define the component**

Create `fancy-dialog.js`:

```js
class FancyDialog extends HTMLElement {
  connectedCallback() {
    const shadow = this.attachShadow({ mode: 'open' });

    shadow.innerHTML = `
      <style>
        :host {
          display: block;
          border: 1px solid #ccc;
          border-radius: 8px;
          padding: 1.5rem;
          margin: 1rem 0;
          background: white;
          box-shadow: 0 2px 8px rgba(0,0,0,0.1);
        }
        .header-area {
          border-bottom: 1px solid #eee;
          padding-bottom: 0.75rem;
          margin-bottom: 0.75rem;
        }
        .actions-area {
          display: flex;
          gap: 0.5rem;
          margin-top: 1rem;
          justify-content: flex-end;
        }
        /* This rule lives in the shadow tree — it will NOT style the slotted <h2> */
        h2 { color: hotpink; }
      </style>

      <div class="header-area">
        <slot name="header">
          <h2>Dialog</h2>
        </slot>
      </div>

      <div class="body-area">
        <slot></slot>
      </div>

      <div class="actions-area">
        <slot name="actions"></slot>
      </div>
    `;

    // Wire slotchange listeners on all three slots
    shadow.querySelectorAll('slot').forEach(slot => {
      slot.addEventListener('slotchange', (e) => {
        const name = slot.name || '(default)';
        const assigned = slot.assignedElements();
        console.log(`[fancy-dialog] slot "${name}" changed:`, assigned);
      });
    });
  }
}

customElements.define('fancy-dialog', FancyDialog);
```

**3. Open in browser and observe**

Open the HTML file in a browser. You should see:
- First dialog: custom header, body paragraph, two buttons.
- Second dialog: the fallback "Dialog" heading (from the shadow tree), plus the loading paragraph.

Notice that the `h2 { color: hotpink }` rule inside the component's `<style>` has **no effect** on the slotted `<h2>`. The outer page's `h2 { color: #1a1a2e }` *does* apply. The fallback `<h2>Dialog</h2>` in the second instance *will* be hotpink, because that `<h2>` actually lives in the shadow tree.

**4. Inspect in DevTools**

Open DevTools and find `<fancy-dialog>` in the Elements panel. Expand it. You will see the shadow root (marked `#shadow-root (open)`) and, separately, the light-DOM children listed as normal children of the element. The light-DOM `<h2>` and `<p>` are not inside the shadow root in the tree — they sit alongside it.

Look at the Styles panel with the slotted `<h2>` selected: you will see page-level rules applying. No shadow-tree rules appear.

**5. Verify slotchange in the console**

On page load, each slot fires `slotchange` once when its initial nodes are assigned. You should see three log entries from the first dialog (header, default, actions) and one from the second dialog (default only — header slot received no nodes so no event fires, but you do see it receive fallback). Inspect the `assigned` arrays in the console.

**6. Call `assignedNodes()` and `assignedElements()` manually**

In the DevTools console:

```js
const dialog = document.querySelector('fancy-dialog');
const headerSlot = dialog.shadowRoot.querySelector('slot[name="header"]');

headerSlot.assignedElements();
// -> [h2]  (the <h2 slot="header"> from the outer document)

headerSlot.assignedNodes();
// -> [h2]  (same here — no text nodes between the slot attribute and the element)

const defaultSlot = dialog.shadowRoot.querySelector('slot:not([name])');
defaultSlot.assignedElements();
// -> [p]

defaultSlot.assignedNodes();
// -> [text, p, text]  (whitespace text nodes around the <p>)
```

This difference — `assignedNodes` includes whitespace text nodes, `assignedElements` does not — is why you should default to `assignedElements()` for logic that counts or iterates children.

---

## Produce the artifact

Here is a complete, standalone `<fancy-dialog>` you can use as your submission for this rung. Fill in the `TODO` comments, then verify each checkpoint listed below.

```js
// fancy-dialog.js  — YOUR ARTIFACT FOR L04
class FancyDialog extends HTMLElement {
  connectedCallback() {
    const shadow = this.attachShadow({ mode: 'open' });

    shadow.innerHTML = `
      <style>
        :host { display: block; border: 1px solid #ccc; border-radius: 8px;
                padding: 1.5rem; margin: 1rem 0; background: white; }
        .header-area { border-bottom: 1px solid #eee; padding-bottom: 0.75rem; margin-bottom: 0.75rem; }
        .actions-area { display: flex; gap: 0.5rem; margin-top: 1rem; justify-content: flex-end; }
      </style>

      <div class="header-area">
        <!-- TODO: named slot "header" with fallback <h2>Dialog</h2> -->
      </div>

      <div class="body-area">
        <!-- TODO: default (unnamed) slot -->
      </div>

      <div class="actions-area">
        <!-- TODO: named slot "actions" with no fallback -->
      </div>
    `;

    // TODO: query all three slot elements and attach a slotchange listener
    // to each that calls console.log with the slot name and assignedElements()

    // TODO: demonstrate you understand ownership — in the browser console, run:
    //   document.querySelector('fancy-dialog').shadowRoot
    //     .querySelector('slot[name="header"]').assignedElements()
    // and confirm the returned <h2> is the same node as the one in light DOM
  }
}

customElements.define('fancy-dialog', FancyDialog);
```

**Completion checklist:**

- [ ] First instance shows slotted `<h2>`, slotted `<p>`, and slotted buttons.
- [ ] Second instance shows fallback "Dialog" heading and the loading paragraph.
- [ ] DevTools shows the `<h2>` is a light-DOM child of `<fancy-dialog>`, not inside `#shadow-root`.
- [ ] The outer-page `h2` color rule applies to the slotted heading; the component's `h2` rule does not.
- [ ] `slotchange` fires on page load and logs the assigned elements; you can read the output.
- [ ] `assignedElements()` and `assignedNodes()` return different lengths for the default slot (due to whitespace text nodes).
- [ ] You can articulate in one sentence why the component's `<style>` cannot style the slotted `<h2>`.

---

## Pitfalls

### 1. Expecting component styles to reach slotted content

**Mistake:** Writing a rule like `slot[name="header"] h2 { color: red }` inside the component's `<style>` block and wondering why it has no effect.

**Why it happens:** Selectors in the shadow tree can only match nodes that live in the shadow tree. The slotted `<h2>` lives in the outer document. The selector never matches.

**Fix:** Use inherited CSS custom properties (`--dialog-header-color`) or `::slotted(h2)` (L07). If you need unrestricted styling, that content belongs in the shadow tree, not in a slot.

---

### 2. Counting children too early

**Mistake:** In the constructor (or even in `connectedCallback` before `slotchange`), calling `defaultSlot.assignedElements()` and getting an empty array, then deciding no content was provided.

**Why it happens:** Slot assignment happens asynchronously relative to the constructor. By the time `connectedCallback` runs, light-DOM children may not yet be assigned to slots.

**Fix:** Wait for the `slotchange` event. Put your "what was slotted" logic in the `slotchange` handler, where you are guaranteed the assignment is current.

```js
slot.addEventListener('slotchange', () => {
  const nodes = slot.assignedElements();
  this._updateLayout(nodes);
});
```

---

### 3. Confusing the flattened tree with the real DOM

**Mistake:** Querying `this.querySelectorAll('p')` from inside the component and expecting to find slotted `<p>` elements.

**Why it happens:** `querySelectorAll` on a shadow host by default searches the light DOM — not the shadow tree, and not the flattened view. You get back the raw light-DOM children, which can surprise you when the shadow tree also has `<p>` elements.

**Fix:** To query the shadow tree, use `this.shadowRoot.querySelectorAll(...)`. To get slotted nodes, use `slot.assignedElements()`. These are different operations for different purposes.

---

### 4. Assuming `slotchange` fires for mutations inside slotted nodes

**Mistake:** Wiring a `slotchange` handler to detect when the user changes text inside a slotted `<input>` or modifies children of a slotted `<ul>`.

**Why it happens:** The event name sounds like "content changed", but it tracks only whether a node is added/removed from the slot's assigned set — not changes inside those nodes.

**Fix:** For mutation tracking inside slotted content, use `MutationObserver` on the light-DOM node itself, or use event delegation.

---

### 5. Leaving a `slot` attribute on a non-child element

**Mistake:**

```html
<fancy-dialog>
  <div>
    <h2 slot="header">Title</h2>   <!-- WRONG: not a direct child -->
  </div>
</fancy-dialog>
```

**Why it happens:** The `slot` attribute only works on **direct children** of the shadow host. A nested descendant with `slot="header"` will be ignored; the shadow host never sees it.

**Fix:** Only direct children of the custom element can carry a `slot` attribute. If you need to group things, wrap them in a container that is itself a direct child.

---

### 6. Trying to mix declarative and imperative assignment

**Mistake:** Creating a shadow root with the default `slotAssignment: "named"` and then calling `slot.assign(node)` expecting it to work alongside `slot` attribute-based assignment.

**Why it happens:** The two modes look orthogonal at first glance.

**Fix:** They are mutually exclusive. `slot.assign()` only works when `attachShadow` was called with `{ slotAssignment: 'manual' }`. Pick one model for a given component.

---

### 7. Expecting `slotchange` to cross the shadow boundary in normal event flow

**Mistake:** Adding the `slotchange` listener on the shadow host element from *outside* the component and expecting it to fire.

**Why it happens:** `slotchange` bubbles within the shadow tree but does not pierce the shadow boundary by default (it is not `composed: true`).

**Fix:** Add the listener on the slot element itself (inside the shadow tree), or on `this.shadowRoot`. External consumers who need to know about slot changes should be told via a custom event that you explicitly dispatch with `composed: true`.

---

## Terms used

- **Light DOM** — The ordinary children of a custom element, written by the page author in the outer document. They stay in the outer document's tree regardless of how they visually render.
- **Shadow tree** — The internal DOM tree attached to a shadow host via `attachShadow()`. Owned by the component, encapsulated from the outer document.
- **Slot** — A `<slot>` element inside the shadow tree that acts as a placeholder. The browser substitutes the slot's assigned nodes when rendering.
- **Named slot** — A slot with a `name` attribute (e.g., `<slot name="header">`). Accepts light-DOM children that carry the matching `slot="header"` attribute.
- **Default slot** — A `<slot>` element with no `name` attribute. Accepts all light-DOM direct children that do not carry a `slot` attribute.
- **Slot assignment** — The browser's act of pairing a light-DOM node to a specific slot element. Happens automatically in `"named"` mode based on the `slot` attribute; happens programmatically in `"manual"` mode via `slot.assign()`.
- **Fallback content** — The children of a `<slot>` element, rendered only when no nodes are currently assigned to that slot.
- **Flattened tree** — The virtual combined tree the browser produces by substituting assigned nodes into slot positions. Used for rendering, layout, and style inheritance. Not a structural change to either DOM tree.
- **`slotchange` event** — Fires on a `<slot>` element when its set of assigned nodes changes (nodes added, removed, or replaced). Does not fire for mutations inside assigned nodes.
- **`assignedNodes()`** — Method on `HTMLSlotElement`. Returns the nodes currently assigned to the slot, including text nodes. Accepts `{ flatten: true }` to resolve through nested slots.
- **`assignedElements()`** — Method on `HTMLSlotElement`. Like `assignedNodes()` but returns only Element nodes, filtering out text and comment nodes.
- **`assignedSlot`** — Property on any DOM node. Returns the `<slot>` element the node is currently assigned to, or `null`.
- **`slotAssignment: "manual"`** — Shadow root option that switches to imperative assignment, requiring `slot.assign()` to populate slots. Mutually exclusive with declarative `slot` attribute assignment.
- **`slot.assign()`** — Method on `HTMLSlotElement` (only in manual mode). Accepts a variadic list of nodes and sets them as the slot's assigned nodes, replacing any previous assignment.
- **`::slotted()`** — CSS pseudo-element that lets a component style its direct slotted children (covered in L07). Mentioned here for orientation; not used in this lesson.

---

## Going deeper

**Read:** [MDN — Using templates and slots](https://developer.mozilla.org/en-US/docs/Web/API/Web_components/Using_templates_and_slots) for the canonical reference. [javascript.info — Shadow DOM slots, composition](https://javascript.info/slots-composition) for a walkthrough that visualises the flattened tree step by step.

**Practice:** Add a fourth slot named `"footer"` to `<fancy-dialog>`. Wire its `slotchange` handler to toggle a CSS class on the `.actions-area` div (via `this.shadowRoot.querySelector`) depending on whether any nodes are assigned. This forces you to bridge between the slot introspection API and imperative DOM manipulation inside the shadow tree — the most common real-world pattern.

**Experiment with `slotAssignment: "manual"`:** Rewrite the component so the header slot is populated imperatively. Add a `header` attribute on the element, observe it via `attributeChangedCallback` (from L05 — a preview), and call `headerSlot.assign(someInternalNode)` when it changes. Notice how that completely decouples the consumer from the `slot` attribute convention.

**Bridge to L05:** Now that you can compose a component's content through slots, the next question is: when does the component *know* it has been connected to the document, and how does it react to its own attributes changing? That is the custom-element lifecycle — `connectedCallback`, `disconnectedCallback`, `attributeChangedCallback`, and the subtle rules about the constructor. L05 builds a full custom element that owns both its shadow tree and its slot-based API.
