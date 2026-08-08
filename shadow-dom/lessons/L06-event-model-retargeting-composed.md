# Events Across the Boundary: Retargeting and `composed`
> **The border patrol rewrites your passport**: targets are silently rewritten at the shadow boundary to protect internal structure, and `composed` decides whether your event gets through at all.

**Tier:** Intermediate  ·  **Lesson handle:** Add a `save-requested` CustomEvent to a component that fires with `bubbles: true, composed: true` so a listener on `document` catches it, then prove retargeting by logging `event.target` (the host) vs `event.composedPath()[0]` (the real internal node).

---

## Intuition

Imagine your component is a vending machine installed in a shopping mall. When a customer presses the internal "dispense" button deep inside the machine, what the mall's security camera sees is not "the button inside unit 42 was pressed." It sees "vending machine 42 reported an activity." The internal button is private. The machine's external face is the public identity.

That is precisely what Shadow DOM does with events. A click on a `<button>` inside your shadow tree bubbles up the DOM as usual — but the moment it crosses the shadow boundary and enters the outside world, the browser rewrites `event.target` to point at the host element (your custom element). External listeners never learn which internal node fired the event. The machine's internals stay private.

This is called **event retargeting**, and it is not a bug or an oversight. It is the event system's contribution to the same encapsulation contract that shadow trees provide for styles and IDs.

There is a second, related question: should the event cross the boundary at all? Some events — `load`, `unload`, `DOMContentLoaded` — are deliberately confined. Others cross freely. Your own `CustomEvent`s are trapped by default. The `composed` flag is the switch that lets an event escape.

Understanding retargeting and `composed` is what separates developers who are confused when an event listener on `document` suddenly sees the wrong target from developers who design their component's event contract with intention.

---

## What's actually happening

### The composed path vs. the retargeted target

When an event is dispatched, the browser computes two separate things:

1. **The composed path** — the full list of every node and shadow root the event will travel through, from the originating node up to the window. This list is fixed at the moment of dispatch and never changes.

2. **`event.target` (and `event.currentTarget`)** — these are *adjusted* per listener. Every time the event crosses a shadow boundary on its way up, the browser recalculates what `event.target` should look like from the perspective of the current listener's scope.

The API that exposes the full path is `event.composedPath()`. It returns an array of `EventTarget` objects from origin to root. The first element, `composedPath()[0]`, is the true originating node — the raw button inside your shadow tree.

```js
document.addEventListener('click', (e) => {
  console.log(e.target);            // <my-editor>  ← retargeted to host
  console.log(e.composedPath()[0]); // <button class="save-btn">  ← real origin
});
```

There is one important caveat: if the shadow root that contains the originating node was created with `{ mode: 'closed' }`, then `composedPath()` returns an empty array to any listener outside that root. Closed mode enforces strict encapsulation even at the path-inspection level. Open mode (the default in most codebases) leaves `composedPath()` fully readable.

```mermaid
sequenceDiagram
  participant Btn as internal button
  participant Root as shadow root boundary
  participant Host as host element
  participant Doc as document listener

  Btn->>Root: click fires, event.target = Btn
  Root->>Host: event crosses boundary, target retargeted to Host
  Host->>Doc: bubbling continues, composed true
  Doc->>Doc: reads event.target (Host) vs composedPath()[0] (Btn)
```

*The event's target is rewritten at each shadow boundary it crosses; composedPath() alone preserves the true origin.*

### The `composed` property

Every event carries a boolean `composed` property. When `composed` is `false`, the event stops at the shadow root — it never exits the shadow tree, so no listener outside the host element ever sees it. When `composed` is `true`, the event crosses all shadow boundaries it encounters on its way to the document root.

For **native browser events**, most high-level UI events are composed by default. A few are not. The practical breakdown (verify against current MDN for specifics, as the list has evolved):

| Category | Examples | Composed? |
|---|---|---|
| Mouse / pointer | `click`, `mousedown`, `mouseup`, `pointermove` | Yes |
| Keyboard | `keydown`, `keyup`, `keypress` | Yes |
| Focus (propagating) | `focusin`, `focusout` | Yes |
| Focus (non-propagating) | `focus`, `blur` | Yes (composed but do not bubble) |
| Input | `input`, `change` | Yes |
| Drag | `drag`, `dragstart`, `drop` | Yes |
| Resource lifecycle | `load`, `unload`, `abort`, `error` (on elements) | No |
| Hover shortcuts | `mouseenter`, `mouseleave` | No (also non-bubbling) |

The key insight is that `composed` and `bubbles` are independent. A `composed: true, bubbles: false` event (like native `focus`) crosses shadow boundaries but does not bubble through the DOM tree — it goes directly from target to root without firing on intermediate nodes. A `composed: false, bubbles: true` event bubbles freely within its tree but is swallowed at the shadow root boundary.

For **your own `CustomEvent`s**, the default for both `composed` and `bubbles` is `false`. That means a custom event dispatched inside a shadow tree is completely invisible to the outside world unless you explicitly opt into both.

### Retargeting in nested components

Retargeting happens at every shadow boundary, not just the outermost one. If component A contains component B, and B fires an event, a listener on A's shadow root sees B's host element as `event.target`. A listener on the document sees A's host element as `event.target`. The closer the listener is to the origin, the more specific the target it sees.

This is compositionally sound: each layer sees only what its scope owns.

### Dispatching from inside a shadow root

There is one subtle rule about where you call `dispatchEvent`. A `CustomEvent` with `composed: true` must be dispatched on a node that is **connected to the document** (i.e., in the actual DOM) for composed traversal to work. Dispatching on a detached node produces no propagation at all. In practice this means you dispatch from a node inside the shadow tree (typically `this` in the custom element class, or a shadow-root child), not from a bare JavaScript object.

---

## The workflow (copy this)

The goal: build a `<text-editor>` custom element. Inside the shadow DOM there is a `<button class="save-btn">`. When clicked, the component fires a public `save-requested` CustomEvent with `bubbles: true, composed: true`. A listener on `document` catches it. We then prove retargeting by comparing `event.target` and `event.composedPath()[0]`.

**Step 1 — Scaffold the file**

Create `text-editor.html` in a new folder. Everything lives in one file for the exercise.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>L06 — Events Across the Boundary</title>
</head>
<body>

  <h1>Text Editor demo</h1>
  <text-editor data-doc-id="42"></text-editor>

  <script>
    // Step 2: define the component
  </script>
</body>
</html>
```

**Step 2 — Define the custom element**

```html
<script>
class TextEditor extends HTMLElement {
  connectedCallback() {
    const shadow = this.attachShadow({ mode: 'open' });

    shadow.innerHTML = `
      <style>
        :host { display: block; border: 2px solid #ccc; padding: 1rem; }
        .save-btn { padding: .5rem 1rem; cursor: pointer; }
      </style>
      <textarea rows="4" cols="40" placeholder="Type something..."></textarea>
      <br>
      <button class="save-btn">Save</button>
    `;

    // Step 3: wire up the internal button
    const btn = shadow.querySelector('.save-btn');
    btn.addEventListener('click', (internalClick) => {
      // Prove composedPath sees the button; event.target here is the button
      // because we are *inside* the shadow root.
      console.log('[inside shadow] click event.target:', internalClick.target);

      const docId = this.getAttribute('data-doc-id');
      const content = shadow.querySelector('textarea').value;

      const saveEvent = new CustomEvent('save-requested', {
        bubbles: true,
        composed: true,          // must cross the boundary
        detail: { docId, content }
      });

      // Dispatch on the host element (this), not on btn,
      // so retargeting is observable from outside.
      this.dispatchEvent(saveEvent);
    });
  }
}

customElements.define('text-editor', TextEditor);
</script>
```

**Step 3 — Add the document-level listener**

```html
<script>
// Place this AFTER the custom element definition.
document.addEventListener('save-requested', (e) => {
  console.group('[document] save-requested received');
  console.log('event.target:', e.target);
  // Prints: <text-editor data-doc-id="42">
  // The host element — not the internal button.

  console.log('event.composedPath()[0]:', e.composedPath()[0]);
  // Also prints <text-editor data-doc-id="42"> here, because we dispatched
  // on `this` (the host). See the "dispatch point" note below.

  console.log('event.detail:', e.detail);
  // { docId: "42", content: "..." }
  console.groupEnd();
});
</script>
```

**Step 4 — Run it and inspect the output**

Open the file in a browser. Open the DevTools console. Type in the textarea, click Save. You will see:

```
[inside shadow] click event.target: <button class="save-btn">
[document] save-requested received
  event.target: <text-editor data-doc-id="42">
  event.composedPath()[0]: <text-editor data-doc-id="42">
  event.detail: { docId: "42", content: "hello world" }
```

**Step 5 — Make retargeting visible on the `composedPath`**

The exercise above dispatches `save-requested` on `this` (the host), so `composedPath()[0]` is already the host. To make the retargeting contrast visible, change the dispatch point to the internal button:

```js
// Inside the click handler, change:
this.dispatchEvent(saveEvent);
// to:
btn.dispatchEvent(saveEvent);
```

Now the document listener output becomes:

```
[document] save-requested received
  event.target: <text-editor data-doc-id="42">     ← retargeted to host
  event.composedPath()[0]: <button class="save-btn"> ← true origin revealed
```

This is the retargeting contrast in its clearest form. `event.target` is what the boundary allows the outside world to see. `event.composedPath()[0]` is the raw truth.

**Step 6 — Verify containment with `composed: false`**

Change the CustomEvent to `composed: false`:

```js
const saveEvent = new CustomEvent('save-requested', {
  bubbles: true,
  composed: false,   // trapped
  detail: { docId, content }
});
```

The document listener fires nothing. Add a listener on the `text-editor` element itself:

```js
document.querySelector('text-editor').addEventListener('save-requested', (e) => {
  console.log('caught on host with composed:false, target:', e.target);
});
```

This fires — because the host element is outside the shadow root, and the event bubbled up to it from inside the root. Actually, this is the one nuance worth pausing on: the host element sits in the light DOM, so a listener placed directly on the host sees bubbling events from inside the shadow tree before they would cross to the broader document. `composed: false` stops the event from propagating *above* the shadow root's boundary, not from reaching the host through bubbling.

---

## Produce the artifact

This is the deliverable for rung 6. Your finished file should demonstrate all four observable behaviors:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>L06 proof — save-requested retargeting</title>
</head>
<body>

<text-editor data-doc-id="42"></text-editor>

<script>
class TextEditor extends HTMLElement {
  connectedCallback() {
    const shadow = this.attachShadow({ mode: 'open' });
    shadow.innerHTML = `
      <style>
        :host { display: block; border: 2px solid steelblue; padding: 1rem; font-family: sans-serif; }
        textarea { display: block; width: 100%; margin-bottom: .5rem; }
        .save-btn { padding: .4rem .8rem; }
      </style>
      <textarea rows="5" placeholder="Type here..."></textarea>
      <button class="save-btn">Save</button>
    `;

    const btn  = shadow.querySelector('.save-btn');
    const area = shadow.querySelector('textarea');

    btn.addEventListener('click', (e) => {
      // 1. Inside the shadow root, target is the real button.
      console.log('[shadow-internal click] target:', e.target.tagName);

      const evt = new CustomEvent('save-requested', {
        bubbles:  true,
        composed: true,
        detail: {
          docId:   this.getAttribute('data-doc-id'),
          content: area.value,
        },
      });

      // Dispatch from the internal button to make retargeting visible.
      btn.dispatchEvent(evt);
    });
  }
}
customElements.define('text-editor', TextEditor);
</script>

<script>
// 2. Listener on document — outside the shadow boundary.
document.addEventListener('save-requested', (e) => {
  console.group('save-requested @ document');
  console.log('event.target          :', e.target);
  // → <text-editor data-doc-id="42">  (retargeted to host)

  console.log('composedPath()[0]     :', e.composedPath()[0]);
  // → <button class="save-btn">        (true origin)

  console.log('composed path length  :', e.composedPath().length);
  // Full path: button → shadow-root → text-editor → body → html → document → window

  console.log('detail                :', e.detail);
  console.groupEnd();
});
</script>

</body>
</html>
```

Save this as `L06-proof.html` and open it in a browser. The console output proves:

- **Retargeting**: `event.target` is the host, not the internal button.
- **composedPath escape hatch**: `composedPath()[0]` reveals the true origin.
- **composed: true works**: the document listener fires at all.
- **detail carries the payload**: the component's public contract is documented in the event.

---

## Pitfalls

### Pitfall 1: firing a CustomEvent with default options and wondering why no one hears it

```js
// Wrong — both bubbles and composed default to false
this.dispatchEvent(new CustomEvent('save-requested'));

// Right
this.dispatchEvent(new CustomEvent('save-requested', {
  bubbles: true,
  composed: true,
  detail: { ... }
}));
```

The component fires the event, nothing outside hears it, and there is no error. This is the single most common event bug in web component code.

### Pitfall 2: reading event.target and getting the host when you expected an internal node

You added a listener to `document` and logged `event.target`, expecting to see the button you clicked. You got `<my-component>` instead. This is retargeting working correctly. If you need the originating node, use `event.composedPath()[0]`. If the shadow root is `closed`, `composedPath()` returns an empty array — that is intentional.

### Pitfall 3: dispatching from a detached node

```js
const ghost = document.createElement('button');
// NOT appended to the DOM
ghost.dispatchEvent(new CustomEvent('save-requested', { composed: true }));
// Event goes nowhere — no composed traversal without a connected tree.
```

Always dispatch from a node that is part of a live, connected shadow tree or light DOM.

### Pitfall 4: forgetting that `focus` and `blur` are composed but do not bubble

Native `focus` and `blur` cross shadow boundaries (`composed: true`) but they do not bubble through the DOM tree (`bubbles: false`). This means a capturing listener on an ancestor catches them; a bubbling listener does not. `focusin` and `focusout` are the bubbling equivalents. If you are trying to detect focus changes from an ancestor in the light DOM, use `focusin`/`focusout` or a capturing listener.

### Pitfall 5: mutating `event.detail` from the outside

The `detail` object is passed by reference. Any listener can mutate it:

```js
document.addEventListener('save-requested', (e) => {
  e.detail.content = 'tampered'; // this modifies the same object your component created
});
```

If your component reads `detail` after dispatch (unlikely but possible), it would see the mutation. The safe pattern is to shallow-copy the detail before dispatching:

```js
const evt = new CustomEvent('save-requested', {
  detail: { ...this._state }, // copy, not reference
  bubbles: true, composed: true,
});
```

### Pitfall 6: using `composed: true` indiscriminately

Every `composed: true` event becomes part of your component's public API whether you intend it or not. Any ancestor in the page — including third-party components — can listen for it. This couples your internals to the outside world. Design your custom event surface deliberately: fire composed events for things consumers genuinely need to react to (a save request, a selection change, a dialog close), and keep internal coordination events non-composed.

### Pitfall 7: confusing retargeting with event cancellation

Retargeting does not stop the event. `event.preventDefault()` still works across the boundary. If you fire a `composed: true` event and the receiving listener calls `preventDefault()`, your component's `event.defaultPrevented` will be `true` after `dispatchEvent` returns (because `dispatchEvent` is synchronous). You can check this to implement cancelable operations.

```js
const evt = new CustomEvent('save-requested', {
  bubbles: true, composed: true, cancelable: true,
  detail: { docId, content }
});
this.dispatchEvent(evt);
if (evt.defaultPrevented) {
  console.log('save was cancelled by a listener');
}
```

---

## Terms used

- **Event retargeting** — The browser's mechanism of rewriting `event.target` (and `event.currentTarget`) to the nearest ancestor in the current scope, so that shadow tree internals are never exposed to listeners outside the boundary.

- **`composed`** — A boolean property on `Event` that controls whether an event crosses shadow boundaries. `true` means the event travels through shadow roots into the light DOM. `false` (the default for `CustomEvent`) means the event is trapped within its originating shadow tree.

- **`bubbles`** — A boolean property on `Event` that controls whether the event travels upward through the DOM tree after firing on its target. Independent of `composed`.

- **`composedPath()`** — A method on `Event` that returns the full ordered list of nodes and shadow roots the event traverses, from origin to window. The first element is the real originating node. For closed shadow roots, this returns an empty array to external callers.

- **`CustomEvent`** — The standard Web API for creating application-defined events. Accepts an `init` object with `bubbles`, `composed`, `cancelable`, and `detail`.

- **`detail`** — The property of a `CustomEvent` that carries arbitrary data. It is set at construction time and readable by listeners via `event.detail`.

- **`cancelable`** — A boolean event init option that, when `true`, allows listeners to call `event.preventDefault()`. After `dispatchEvent` returns, `event.defaultPrevented` reflects whether any listener cancelled it.

- **`composed: false` containment** — The behavior where a non-composed event stops at the shadow root boundary and never propagates into the light DOM. Listeners on the host element (which is in the light DOM) can still receive the event if it bubbles up to the host from inside the shadow tree.

- **`delegatesFocus`** — An option on `attachShadow` (`{ mode: 'open', delegatesFocus: true }`) that automatically moves focus to the first focusable element inside the shadow root when the host receives focus, and causes the host to appear focused via `:focus` styling. Relevant to the focus/blur quirks mentioned in the concept cluster.

- **Event scope** — The tree context from which `event.target` is evaluated. Different listeners in different scopes see different (retargeted) values of `event.target` for the same event.

---

## Going deeper

**Lit's event guide** at [lit.dev/docs/components/events](https://lit.dev/docs/components/events/) covers the same territory with Lit-specific idioms and is worth reading to see how a production component library applies these rules.

**The pmdartus deep-dive** at [pm.dartus.fr/posts/2021/shadow-dom-and-event-propagation/](https://pm.dartus.fr/posts/2021/shadow-dom-and-event-propagation/) is the most rigorous independent analysis of composed path behavior across nested shadows, re-dispatching, and slotted-content edge cases. Bookmark it.

**For `focus` specifically**, the Frontend Masters article on `delegatesFocus` explains the focus/blur quirks across roots in practical detail — shadow DOM focus behavior has more edge cases than any other event category.

**Open-WC's events guide** at [open-wc.org/guides/knowledge/events/](https://open-wc.org/guides/knowledge/events/) gives the conservative community consensus: when in doubt about whether to use `composed: true`, think carefully about whether the event genuinely belongs to the component's public API.

**The next rung (L07)** turns the encapsulation lens around: instead of asking how events escape, you will ask how styles should enter. `::part`, `::slotted`, and custom properties form a versioned public styling API — the CSS counterpart to the deliberate event surface you just designed.
