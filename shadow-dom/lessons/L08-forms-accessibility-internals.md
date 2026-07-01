# Forms and Accessibility: ElementInternals and the a11y Gotchas
> **First-class citizens**: Make a custom element participate in forms and screen readers exactly like a native input — and know where the gaps still bite you.

**Tier:** Advanced  ·  **Lesson handle:** A form-associated `<rating-input>` that submits with its `<form>`, participates in constraint validation, restores on reset, exposes an ARIA role and label via `ElementInternals`, and is keyboard-focusable — verified by reading its value out of `FormData`.

---

## Intuition

Imagine a government office that only accepts paperwork from employees on its official payroll. A contractor — even a brilliant one — cannot hand in a report directly. Someone has to vouch for them, stamp their work, and enroll them in the internal system. Until that happens, the contractor is invisible to every downstream process that relies on "real" employee submissions.

A custom element that renders a star-picker is exactly that contractor. From the browser's perspective, `<rating-input>` is a generic `HTMLElement`. It does not appear in `FormData`, cannot trigger built-in validation UI, and is ignored by assistive technologies that ask "what role does this control play?" No matter how sophisticated its shadow DOM looks, it is a stranger at the gate.

`ElementInternals` is the enrollment paperwork. When you call `this.attachInternals()` inside a form-associated custom element, the browser hands you an `ElementInternals` object — a privileged back-channel between your element and the form machinery and accessibility tree. Through it you can say "my current value is 3 stars", "I am invalid because nothing is selected", "I expose a `slider` ARIA role", and "my focusable surface is the first radio inside my shadow". The browser then treats your element identically to a native `<input>`.

The catch: this back-channel has uneven support across the accessibility side. The form integration (value, validity, reset, restore) is broadly available in all modern engines. The ARIA reflection side — setting `role` and `aria-*` attributes via `internals.ariaRole` and friends — has shipped in Chromium and is gradually landing in Safari and Firefox, but specific properties still have gaps depending on the browser version. **Always verify against live MDN or caniuse before shipping.** This lesson will tell you the model; the browser compatibility tables will tell you the current reality.

---

## What's actually happening

### The two separate problems

Custom elements fall short of native inputs in two independent ways:

1. **Form integration** — `<input>`, `<select>`, and `<textarea>` are "listed", "submittable", "resettable", and "autocomplete-capable" elements under the HTML spec. A generic custom element is none of those things. The browser's form submission algorithm simply skips elements that are not on those lists.

2. **Accessibility tree membership** — The accessibility tree is a parallel representation of the DOM that assistive technologies (screen readers, voice control, switch access) consume. Every element gets an implicit ARIA role derived from its tag name. `<div>` and `<span>` have no role at all; custom elements inherit that same nothingness. You can set `role="slider"` as a content attribute on the host element, but that exposes your element's implementation detail to authors and creates the awkward situation where the author can accidentally override your default and break the widget.

`ElementInternals` is the spec's answer to both problems at once.

### Opting in: `static formAssociated = true`

Form association is opt-in. You signal it with a static class field:

```js
class RatingInput extends HTMLElement {
  static formAssociated = true;
  // ...
}
```

Without this flag, `attachInternals()` will still return an `ElementInternals` object, but the form-related properties (`form`, `name`, `type`, `validity`, `validationMessage`, `willValidate`) will not be present, and the form lifecycle callbacks will never fire.

### `attachInternals()` and the `ElementInternals` object

You call `this.attachInternals()` once, typically in the constructor. It returns an `ElementInternals` instance that is permanently bound to the element. Calling it a second time throws a `DOMException`. Store the result.

```js
constructor() {
  super();
  this._internals = this.attachInternals();
  this.attachShadow({ mode: 'open', delegatesFocus: true });
}
```

The `ElementInternals` object has two functional halves:

**Form half:**
- `internals.setFormValue(value, state?)` — Sets the submission value. This is what ends up in `FormData`. The optional `state` argument is a separate internal state used for `formStateRestoreCallback`; if omitted, the state mirrors the value.
- `internals.setValidity(flags, message?, anchor?)` — Sets the validity state. `flags` is a partial `ValidityState`-shaped object (e.g. `{ valueMissing: true }`). `message` is the validation message shown in native UI. `anchor` is a focusable element inside the shadow to scroll to on invalid submission.
- `internals.validity` — The current `ValidityState` (read-only, reflects what you set).
- `internals.validationMessage` — The current message (read-only).
- `internals.checkValidity()` / `internals.reportValidity()` — Same semantics as on a native input.
- `internals.form` — The associated `<form>` element (or `null`).
- `internals.labels` — A `NodeList` of `<label>` elements pointing at this element via `for`/`htmlFor`.

**Accessibility half:**
- `internals.role` — Sets the implicit ARIA role (e.g. `"slider"`, `"spinbutton"`). Equivalent to `setAttribute('role', ...)` on the host, but as a *default* that authors can override from outside.
- `internals.ariaLabel`, `internals.ariaValueNow`, `internals.ariaValueMin`, `internals.ariaValueMax`, `internals.ariaValueText`, and the full suite of `aria*` reflection properties — All set the corresponding implicit ARIA properties. Like `role`, these are defaults; explicit content attributes on the host win.

The distinction between "content attribute" and "implicit default" is meaningful: if an author sets `aria-label="User rating"` on the host, that wins over your `internals.ariaLabel = "Rating"`. If they don't set it, the internals default is used. This gives you a safe way to provide sensible defaults without preventing customization.

### Form lifecycle callbacks

When `formAssociated = true`, the browser calls four additional lifecycle callbacks on your class:

| Callback | When it fires |
|---|---|
| `formAssociatedCallback(form)` | Element is associated with (or dissociated from) a `<form>`. Receives the form element or `null`. |
| `formDisabledCallback(isDisabled)` | The element's disabled state changes — either directly or because a containing `<fieldset>` was disabled. |
| `formResetCallback()` | The associated form is reset (user clicks reset button or `form.reset()` is called). |
| `formStateRestoreCallback(state, reason)` | The browser wants to restore a previously saved state. `reason` is `"restore"` (navigation/page restore) or `"autocomplete"`. |

`formResetCallback` is where you reset your internal UI back to the default/empty state and call `this._internals.setFormValue(null)`.

`formStateRestoreCallback` is where you parse `state` (whatever you originally passed as the second argument to `setFormValue`) and re-apply it. The browser calls this during back-forward navigation in some engines. For a rating input, you might pass the numeric value as state, then restore it here.

### `delegatesFocus`

When you call `attachShadow({ mode: 'open', delegatesFocus: true })`, you instruct the browser to delegate focus from the host element to the first focusable element inside the shadow root whenever the host receives focus. This means:

- Clicking the host moves focus into the shadow automatically.
- Tab-navigation lands on the host but is then forwarded inward.
- The host element matches `:focus` and `:focus-within` in the outer document, which matters for styling focus rings.

Without `delegatesFocus`, a click on a non-focusable area of the host just drops focus, and you have to wire this manually.

### The labeling problem

`<label for="myInput">` works by looking up an element with `id="myInput"` in the same document. It cannot reach inside a shadow root. So:

```html
<!-- This does NOT work as expected -->
<label for="rating-widget">Rating</label>
<rating-input id="rating-widget"></rating-input>
```

The `<label>` correctly associates with the `<rating-input>` host element — which is good, and means `internals.labels` will include it. But the label's *click* behavior (clicking the label focuses the input) depends on `delegatesFocus` to actually land inside the shadow. And a screen reader computing the accessible name for the internal focusable element inside the shadow will see the shadow input, not the host, which breaks the name computation unless you've propagated the label relationship inward.

There are three patterns to handle this:

1. **Use `delegatesFocus` + `internals.ariaLabel`** — Let the browser forward focus, and explicitly set `internals.ariaLabel` from the element's observed `label` attribute or via inspection of `internals.labels`. This is the most portable current approach.

2. **Internalize the label** — Put a `<slot name="label">` in your shadow and ask consumers to pass label text as slotted content or an attribute. You control the association entirely within your component.

3. **Cross-root ARIA** — There is an emerging proposal (`ariaLabelledByElements` and related id-ref reflection) that allows ARIA attributes to reference elements across shadow boundaries. As of mid-2026, this is landing in browsers but is not universally available. Verify against MDN before relying on it.

### ARIA reflection: the uneven terrain

You can set ARIA properties on `ElementInternals` using JavaScript properties mirroring the content attributes:

```js
this._internals.role = 'slider';
this._internals.ariaValueMin = '1';
this._internals.ariaValueMax = '5';
this._internals.ariaValueNow = '3';
this._internals.ariaValueText = '3 out of 5 stars';
```

The `role` and core `aria-value*` properties have solid cross-browser coverage. More esoteric properties — particularly id-ref attributes like `ariaActiveDescendantElement`, and some of the boolean reflection properties — are less uniformly supported. **Do not assume that because a property exists in the spec it works identically in all shipping browsers.** The MDN compatibility table for `ElementInternals` is your authoritative source. Check it at the time of shipping.

---

## The workflow (copy this)

This is the procedure for building any form-associated custom element. Follow these steps in order.

**1. Scaffold the class with the two required opt-ins.**

```js
class RatingInput extends HTMLElement {
  static formAssociated = true;          // opt in to form association
  static observedAttributes = ['value', 'required', 'disabled'];

  #internals;
  #value = 0;

  constructor() {
    super();
    this.#internals = this.attachInternals();
    const shadow = this.attachShadow({ mode: 'open', delegatesFocus: true });
    shadow.innerHTML = this.#template();
    shadow.addEventListener('click', e => this.#handleClick(e));
    shadow.addEventListener('keydown', e => this.#handleKey(e));
  }
  // ...
}
customElements.define('rating-input', RatingInput);
```

**2. Set the initial form value and ARIA defaults in the constructor (after `attachShadow`).**

```js
this.#internals.role = 'slider';
this.#internals.ariaValueMin = '1';
this.#internals.ariaValueMax = '5';
this.#internals.ariaValueNow = '0';
this.#internals.ariaValueText = 'No rating selected';
// Start with empty value; required validation fires if submitted without selection
this.#internals.setFormValue(null);
this.#validate();
```

**3. Write a `#setValue(n)` helper that updates both the UI and the form internals atomically.**

```js
#setValue(n) {
  this.#value = n;
  this.#internals.setFormValue(String(n), String(n)); // value, state
  this.#internals.ariaValueNow = String(n);
  this.#internals.ariaValueText = n === 0 ? 'No rating selected' : `${n} out of 5 stars`;
  this.#render();
  this.#validate();
}
```

**4. Wire constraint validation via `setValidity`.**

```js
#validate() {
  const required = this.hasAttribute('required');
  if (required && this.#value === 0) {
    this.#internals.setValidity(
      { valueMissing: true },
      'Please select a rating.',
      this.shadowRoot.querySelector('[data-star="1"]')
    );
  } else {
    this.#internals.setValidity({});  // clears all flags → element is valid
  }
}
```

The third argument to `setValidity` is an "anchor" element inside the shadow. The browser will scroll it into view and focus it when the form is submitted with invalid data.

**5. Implement the form lifecycle callbacks.**

```js
formResetCallback() {
  this.#setValue(0);
}

formStateRestoreCallback(state, reason) {
  // state is whatever you passed as the second arg to setFormValue
  const n = parseInt(state, 10);
  if (!isNaN(n)) this.#setValue(n);
}

formDisabledCallback(isDisabled) {
  this.shadowRoot.querySelectorAll('[data-star]').forEach(btn => {
    btn.disabled = isDisabled;
    btn.setAttribute('aria-disabled', String(isDisabled));
  });
}
```

**6. Handle the `label` attribute for accessible name propagation.**

```js
connectedCallback() {
  this.#syncLabel();
}

attributeChangedCallback(name, _, newVal) {
  if (name === 'label') this.#syncLabel();
  if (name === 'value') this.#setValue(parseInt(newVal) || 0);
  if (name === 'required' || name === 'disabled') this.#validate();
}

#syncLabel() {
  // Prefer an explicit `label` attribute; fall back to the first associated <label>
  const explicit = this.getAttribute('label');
  if (explicit) {
    this.#internals.ariaLabel = explicit;
  } else {
    const labels = this.#internals.labels;
    if (labels.length > 0) {
      this.#internals.ariaLabel = labels[0].textContent.trim();
    }
  }
}
```

**7. Verify with FormData.**

```html
<form id="feedback-form">
  <label for="rating">Your rating</label>
  <rating-input id="rating" name="rating" required label="Your rating"></rating-input>
  <button type="submit">Submit</button>
  <button type="reset">Reset</button>
</form>
<pre id="output"></pre>

<script>
  document.getElementById('feedback-form').addEventListener('submit', e => {
    e.preventDefault();
    const data = new FormData(e.target);
    document.getElementById('output').textContent =
      JSON.stringify(Object.fromEntries(data), null, 2);
  });
</script>
```

Submit without selecting a rating — you should see the browser's native validation popover pointing at your first star. Select a rating and submit — you should see `{ "rating": "3" }` in the output.

---

## Produce the artifact

Below is the complete, runnable `<rating-input>` element. Drop it in a single `.html` file and open it in a browser with no build step required.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>rating-input demo</title>
  <style>
    body { font-family: sans-serif; padding: 2rem; }
    #output { background: #f4f4f4; padding: 1rem; border-radius: 4px; min-height: 3rem; }
  </style>
</head>
<body>

<form id="feedback-form">
  <fieldset>
    <legend>Leave feedback</legend>

    <div>
      <label for="username">Name</label>
      <input id="username" name="username" required>
    </div>

    <div>
      <label for="rating">Rating (required)</label>
      <rating-input id="rating" name="rating" required label="Rating (required)"></rating-input>
    </div>

    <button type="submit">Submit</button>
    <button type="reset">Reset</button>
  </fieldset>
</form>

<pre id="output">Submitted FormData will appear here.</pre>

<script>
class RatingInput extends HTMLElement {
  static formAssociated = true;
  static observedAttributes = ['value', 'required', 'disabled', 'label'];

  #internals;
  #value = 0;
  static #MAX = 5;

  constructor() {
    super();
    this.#internals = this.attachInternals();
    const shadow = this.attachShadow({ mode: 'open', delegatesFocus: true });

    shadow.innerHTML = `
      <style>
        :host { display: inline-flex; gap: 4px; cursor: pointer; }
        :host([disabled]) { opacity: 0.5; pointer-events: none; }
        button {
          background: none; border: none; padding: 0;
          font-size: 1.8rem; cursor: pointer; line-height: 1;
          color: #ccc; transition: color 0.1s;
        }
        button.filled { color: gold; }
        button:focus-visible {
          outline: 2px solid royalblue; outline-offset: 2px; border-radius: 2px;
        }
      </style>
      ${Array.from({ length: RatingInput.#MAX }, (_, i) => `
        <button type="button" data-star="${i + 1}" aria-label="${i + 1} star${i === 0 ? '' : 's'}">★</button>
      `).join('')}
    `;

    shadow.addEventListener('click', e => {
      const btn = e.target.closest('[data-star]');
      if (btn) this.#setValue(parseInt(btn.dataset.star));
    });

    shadow.addEventListener('keydown', e => {
      if (e.key === 'ArrowRight' || e.key === 'ArrowUp') {
        e.preventDefault();
        this.#setValue(Math.min(this.#value + 1, RatingInput.#MAX));
        this.#focusStar(this.#value);
      } else if (e.key === 'ArrowLeft' || e.key === 'ArrowDown') {
        e.preventDefault();
        this.#setValue(Math.max(this.#value - 1, 0));
        this.#focusStar(this.#value || 1);
      }
    });

    // Set ARIA defaults
    this.#internals.role = 'slider';
    this.#internals.ariaValueMin = '1';
    this.#internals.ariaValueMax = String(RatingInput.#MAX);
    this.#internals.ariaValueNow = '0';
    this.#internals.ariaValueText = 'No rating selected';

    this.#internals.setFormValue(null);
    this.#validate();
  }

  connectedCallback() { this.#syncLabel(); }

  attributeChangedCallback(name, _, newVal) {
    if (name === 'value') this.#setValue(parseInt(newVal) || 0);
    if (name === 'required') this.#validate();
    if (name === 'disabled') this.#syncDisabled();
    if (name === 'label') this.#syncLabel();
  }

  // --- Form lifecycle callbacks ---

  formResetCallback() {
    this.#setValue(0);
  }

  formStateRestoreCallback(state, reason) {
    const n = parseInt(state, 10);
    if (!isNaN(n)) this.#setValue(n);
  }

  formDisabledCallback(isDisabled) {
    this.#syncDisabled(isDisabled);
  }

  // --- Private helpers ---

  #setValue(n) {
    this.#value = n;
    this.#internals.setFormValue(n > 0 ? String(n) : null, String(n));
    this.#internals.ariaValueNow = String(n);
    this.#internals.ariaValueText =
      n === 0 ? 'No rating selected' : `${n} out of ${RatingInput.#MAX} stars`;
    this.#render();
    this.#validate();
  }

  #render() {
    this.shadowRoot.querySelectorAll('[data-star]').forEach(btn => {
      const starVal = parseInt(btn.dataset.star);
      btn.classList.toggle('filled', starVal <= this.#value);
    });
  }

  #validate() {
    const required = this.hasAttribute('required');
    if (required && this.#value === 0) {
      this.#internals.setValidity(
        { valueMissing: true },
        'Please select a rating.',
        this.shadowRoot.querySelector('[data-star="1"]')
      );
    } else {
      this.#internals.setValidity({});
    }
  }

  #focusStar(n) {
    const btn = this.shadowRoot.querySelector(`[data-star="${n}"]`);
    if (btn) btn.focus();
  }

  #syncLabel() {
    const explicit = this.getAttribute('label');
    if (explicit) {
      this.#internals.ariaLabel = explicit;
      return;
    }
    const labels = this.#internals.labels;
    if (labels && labels.length > 0) {
      this.#internals.ariaLabel = labels[0].textContent.trim();
    }
  }

  #syncDisabled(isDisabled = this.hasAttribute('disabled')) {
    this.shadowRoot.querySelectorAll('[data-star]').forEach(btn => {
      btn.disabled = isDisabled;
    });
  }
}

customElements.define('rating-input', RatingInput);

document.getElementById('feedback-form').addEventListener('submit', e => {
  e.preventDefault();
  const data = new FormData(e.target);
  document.getElementById('output').textContent =
    JSON.stringify(Object.fromEntries(data.entries()), null, 2);
});
</script>
</body>
</html>
```

### Verification checklist

Run through each of these in the browser before calling it done:

- [ ] Submit the form without selecting a star. Native validation popover appears pointing at the first star.
- [ ] Select 3 stars, submit. `output` shows `{ "username": "...", "rating": "3" }`.
- [ ] Select a rating, click Reset. Stars clear. Submit again without re-selecting — validation fires again.
- [ ] Tab to the `rating-input` host. Focus delegates into the first star. Arrow keys move the selection.
- [ ] Disable the fieldset or add `disabled` to `<rating-input>`. Stars go dim; clicking does nothing.
- [ ] In a screen reader, tab to the widget and confirm it announces a role (slider or equivalent) and the current value text.

---

## Pitfalls

### Pitfall 1: Calling `attachInternals()` before `super()`

`attachInternals()` must be called after `super()` in the constructor — and you can only call it once per element instance. The most common mistake is calling it twice (once in the constructor, once in `connectedCallback`). Store the result in a private field.

**Fix:** Call it in the constructor, store in `this.#internals`, never call again.

### Pitfall 2: Forgetting `static formAssociated = true`

Without this static field, `attachInternals()` still works and the accessibility half of `ElementInternals` still functions, but the form half is absent. The element will never appear in `FormData`, and `internals.form` will be `null`. No browser error is thrown; the form submission just silently ignores the element.

**Fix:** Always pair `static formAssociated = true` with `attachInternals()` when building any kind of input control.

### Pitfall 3: Setting form value with the wrong type

`setFormValue` expects a `string`, a `File`, a `FormData`, or `null`. Passing a number (e.g., `setFormValue(3)`) technically works in most engines because the value is coerced, but it is non-standard and can cause subtle `FormData` comparison issues. Always stringify explicitly.

**Fix:** `this.#internals.setFormValue(String(n))` or `null` when empty.

### Pitfall 4: Calling `setValidity({})` with an empty object to clear — but missing the message

`setValidity({})` with no message and no flags clears all validity flags and marks the element as valid. However, if you call `setValidity({ valueMissing: true })` without a message string, browsers may throw or silently use an empty message. The message is required when any flag is `true`.

**Fix:** Always pass a non-empty validation message as the second argument when any flag is set.

### Pitfall 5: Assuming `label for` cross-shadow focus works without `delegatesFocus`

`<label for="rating">` associates with the `<rating-input>` host by ID, so clicking the label fires a `click` event on the host. But focus from a `click` lands on the host itself, which is a `<div>`-equivalent and not itself focusable. Without `delegatesFocus: true`, the focus disappears.

**Fix:** Always open the shadow with `{ mode: 'open', delegatesFocus: true }` on any element that hosts a focusable control.

### Pitfall 6: Assuming `internals.ariaLabel` is equivalent to `aria-label` on the host

`internals.ariaLabel` sets an *implicit* accessibility property on the host — a "default" semantic that the accessibility tree uses when no corresponding content attribute exists on the element. It does **not** set `aria-label` as a DOM attribute. Inspecting the element in DevTools will not show `aria-label="..."` in the attribute list. This is by design: it keeps the internal default out of the light DOM so authors can override it cleanly.

**Fix:** Accept this as correct behavior. Use it for defaults; let authors override via content attributes if they choose.

### Pitfall 7: Shipping ARIA reflection properties without checking support

Properties like `internals.ariaActiveDescendantElement` (which takes an element reference rather than an ID string) are part of the ARIA in HTML spec but lag behind core properties in browser implementation. Setting a property that doesn't exist on `ElementInternals` in a given browser silently does nothing; the property assignment is ignored.

**Fix:** For critical properties, check for existence before setting: `if ('ariaActiveDescendantElement' in ElementInternals.prototype)`. More importantly, check the MDN compatibility table at ship time rather than relying on the spec or any article written more than six months ago. The landscape is moving.

### Pitfall 8: Keyboard behavior inside the shadow

`delegatesFocus` only handles *delegation on focus entry*. Once inside the shadow, keyboard events propagate normally through the shadow DOM. If you have multiple stars as individual `<button>` elements, the Tab key will navigate between them, which is typically unwanted for a composite widget. The correct pattern is to make only one element tabbable at a time (the `roving tabindex` pattern: all buttons get `tabindex="-1"` except the active one which gets `tabindex="0"`), and handle Arrow keys yourself.

**Fix:** Implement roving tabindex. See the ARIA Authoring Practices Guide (APG) section on composite widgets for the canonical pattern.

### Pitfall 9: Not implementing `formStateRestoreCallback`

This callback is easy to overlook, but it is what makes your element behave correctly on back-forward navigation in browsers that implement session history restoration. If you skip it, a user navigates back to a page with a partially filled form and your widget resets to empty while all native inputs restore correctly. This inconsistency is jarring and erodes trust in custom components.

**Fix:** Always implement it. Even a trivial implementation (`parseInt(state)`) is far better than nothing.

---

## Terms used

- **Form-associated custom element** — A custom element that opts into the HTML form machinery by declaring `static formAssociated = true` and calling `attachInternals()`. It participates in form submission, validation, reset, and autofill just like native inputs.

- **`ElementInternals`** — An object returned by `element.attachInternals()` that provides a privileged back-channel between a custom element and the browser's form and accessibility subsystems. It is the single object that bridges both worlds.

- **`setFormValue(value, state?)`** — The `ElementInternals` method that sets the current submission value (what goes into `FormData`) and optionally a separate "state" used for form state restoration.

- **`setValidity(flags, message?, anchor?)`** — The `ElementInternals` method that sets the constraint validation state. An empty flags object `{}` marks the element valid.

- **`formResetCallback()`** — Lifecycle callback fired when the associated form is reset. Responsible for returning the element's UI and submission value to the default state.

- **`formStateRestoreCallback(state, reason)`** — Lifecycle callback fired when the browser wants to restore previously saved form state (e.g., on back-forward navigation or autofill). `reason` is `"restore"` or `"autocomplete"`.

- **`formDisabledCallback(isDisabled)`** — Lifecycle callback fired when the element's disabled state changes, including through a containing `<fieldset disabled>`.

- **`formAssociatedCallback(form)`** — Lifecycle callback fired when the element is associated with or dissociated from a form element.

- **`delegatesFocus`** — An option for `attachShadow()` that causes the browser to automatically forward focus from the shadow host to the first focusable element inside the shadow root whenever the host gains focus.

- **Implicit ARIA default** — An ARIA role or property set via `ElementInternals` (e.g., `internals.role = "slider"`) rather than as a content attribute on the element. It acts as a default that authors can override from outside the component.

- **ARIA reflection** — The JavaScript property interface for reading and writing ARIA attributes. Properties like `ariaLabel`, `ariaValueNow`, `ariaRole` mirror their content-attribute equivalents (`aria-label`, `aria-valuenow`, `role`). On `ElementInternals`, reflection sets *default* semantics rather than content attributes.

- **Roving tabindex** — An accessibility pattern for composite widgets (toolbars, radio groups, sliders with discrete steps) where only one child element has `tabindex="0"` at a time, and Arrow keys move that designation between items. Prevents the Tab key from traversing every child individually.

- **`internals.labels`** — A read-only `NodeList` of `<label>` elements associated with the custom element via the `for`/`htmlFor` attribute. Available on form-associated custom elements.

- **Cross-root ARIA** — An emerging capability (partially landing in browsers as of 2026) that allows ARIA id-ref attributes to reference elements across shadow root boundaries. Check current MDN documentation for exact support status.

- **Anchor element (in `setValidity`)** — The third argument to `setValidity()`. Must be a focusable element inside the shadow root. The browser uses it to scroll into view and focus when the form is submitted with the element in an invalid state.

---

## Going deeper

**Practice:** Extend `<rating-input>` to support a `name` attribute and confirm that two `<rating-input>` elements with different `name`s both appear in `FormData`. Then add a `<label>` dynamically after the element is connected and verify `internals.labels` updates correctly.

**Read:** The ARIA Authoring Practices Guide's [Slider Pattern](https://www.w3.org/WAI/ARIA/apg/patterns/slider/) for the full keyboard and ARIA contract a `role="slider"` must fulfill. Then read the `ElementInternals` page on MDN and spend five minutes on its browser compatibility table — specifically the ARIA reflection rows — to know exactly where you can and cannot rely on the API today.

**Explore the gap:** Alice Boxhall's article "How Shadow DOM and accessibility are in conflict" (igalia.com) is the best single piece on why cross-root ARIA has been so hard to solve. It explains the fundamental tension between encapsulation and accessibility tree relationships that no clean API has fully resolved yet.

**Next rung:** Lesson 9 closes the final major gap: *Server Rendering with Declarative Shadow DOM*. Everything you've built so far requires JavaScript to run before anything renders. Declarative Shadow DOM (the `<template shadowrootmode="open">` element) lets the browser parse and attach shadow roots directly from HTML — meaning your custom elements can appear correctly in the accessibility tree and paint on screen before a single byte of JavaScript executes. That changes the architecture of server-rendered applications entirely.
