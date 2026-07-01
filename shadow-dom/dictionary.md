# Shadow DOM and Web Components — Dictionary

> An exhaustive, alphabetically-sorted glossary of every term of art in the Shadow DOM and Web Components ecosystem. Each entry is defined plainly and precisely; brief examples or analogies are included where they aid understanding.

---

## A

**adoptedCallback**
A custom-element lifecycle callback invoked when the element is moved to a new `Document` — most commonly when an element is transferred into (or out of) an `<iframe>` via `document.adoptNode()`. It receives no arguments. Use it to update any document-scoped state (e.g., stylesheets or font registrations) that is document-specific.

**adoptedStyleSheets**
A writable array property on both `Document` and `ShadowRoot` that attaches one or more `CSSStyleSheet` objects constructed via the Constructable Stylesheets API. Because the sheet object is shared rather than cloned, the browser parses it once and applies the same parsed result to every shadow root or document that adopts it — an important performance benefit when many component instances share identical styles.

**ARIA reflection**
The ability to set ARIA roles, states, and properties on a custom element imperatively through JavaScript properties (e.g., `internals.role = "button"`) rather than exclusively through `aria-*` HTML attributes. Part of the Accessibility Object Model (AOM). Available via `ElementInternals` and, for non-shadow elements, directly on `Element`. ARIA reflection allows shadow-encapsulated internals to be accessible without exposing implementation-detail attributes in the light DOM.

**assignedElements()**
A method on `HTMLSlotElement` that returns the array of `Element` nodes (excluding text nodes and comments) currently assigned to that slot. Pass `{ flatten: true }` to recursively resolve nested slots. A narrower companion to `assignedNodes()` useful when you only care about elements.

**assignedNodes()**
A method on `HTMLSlotElement` that returns the ordered array of all nodes — elements, text nodes, and comments — currently assigned to that slot, whether through declarative (name-matching) or imperative (`slot.assign()`) assignment. Pass `{ flatten: true }` to include nodes assigned to any descendant slots as well; without the option, fallback content nodes are not included.

**attachInternals()**
A method on `HTMLElement` that returns an `ElementInternals` object bound to the element. Must be called once in the constructor (or before the element is upgraded). Grants access to form-participation APIs, ARIA reflection, and the element's shadow root (when the shadow root was created with `delegatesFocus` or with a closed mode). An element may call `attachInternals()` only once; calling it again throws.

**attachShadow()**
A method on `Element` that creates and attaches a shadow root to the element, returning the new `ShadowRoot`. Accepts an options object with at minimum `{ mode: "open" | "closed" }`, and optionally `slotAssignment`, `delegatesFocus`, and `serializable`. Only certain element types (e.g., `<div>`, `<span>`, custom elements) may host a shadow root; attempting to call it on others throws. If a Declarative Shadow Root already exists on the element, `attachShadow()` empties that root and returns it rather than throwing.

**attribute reflection**
The synchronization of an HTML attribute to a corresponding JavaScript property, or vice versa. For example, `id` and `hidden` on built-in elements are reflected: setting `el.id = "foo"` updates the `id` attribute and vice versa. Custom element authors implement two-way reflection manually — writing to the property updates the attribute and the `attributeChangedCallback` feeds changes back to the property. Failure to keep both in sync is the most common source of attribute-property mismatches.

**attribute-property mismatch**
A bug class in custom element authoring where the HTML attribute and the corresponding JavaScript property fall out of sync. Typically occurs when a developer sets the property but not the attribute (or vice versa), or when the `attributeChangedCallback` is not listed in `observedAttributes`. Results in broken serialization, server-side rendering hydration failures, and broken CSS attribute selectors.

**attributeChangedCallback()**
A custom-element lifecycle callback invoked whenever one of the element's observed attributes is added, removed, or changed. Receives three arguments: `name` (the attribute name), `oldValue`, and `newValue` (`null` when added or removed). Only attributes whose names appear in the static `observedAttributes` array trigger this callback; all others are silently ignored.

**autonomous custom element**
A custom element that extends `HTMLElement` directly, creating a brand-new tag name (e.g., `<my-button>`). Autonomous custom elements carry no implicit semantics from a built-in element, so authors must add ARIA roles and behaviors explicitly. Contrast with *customized built-in*.

---

## C

**closed mode**
The `mode: "closed"` option passed to `attachShadow()`. In closed mode, `element.shadowRoot` returns `null` from outside the component, preventing external scripts from traversing or modifying the shadow tree. The shadow root is not truly inaccessible — a reference can still be captured at creation time — but it signals that the internals are private by convention and tool. Contrast with *open mode*.

**composedPath()**
A method on `Event` that returns the full list of objects (nodes and window) through which the event has propagated or will propagate, including nodes inside shadow trees. Even when event retargeting hides the true origin from `event.target`, `composedPath()` reveals the actual path. If the shadow root is closed, nodes within it are filtered out of the returned array for external listeners.

**composed flag**
The boolean `composed` option in the `EventInit` dictionary (e.g., `new CustomEvent("my-event", { composed: true, bubbles: true })`). When `true`, the event crosses shadow boundaries as it bubbles — propagating from inside a shadow tree up through the host element and into the outer document. When `false` (the default for custom events), the event stops at the shadow root and is invisible to outside listeners. Native events such as `click` and `focus` have `composed: true` by default.

**connectedCallback()**
A custom-element lifecycle callback invoked each time the element is connected (appended) to a document. This is the standard place to set up subscriptions, start timers, or perform imperative DOM work that requires the element to be live in the tree. Because it fires on every re-attachment (e.g., after a `removeChild` followed by `appendChild`), setup logic must be idempotent or explicitly guarded.

**Constructable Stylesheets**
The API for creating `CSSStyleSheet` objects entirely in JavaScript, without a `<style>` tag or `<link>` element — using `new CSSStyleSheet()` followed by `.replaceSync(cssText)` or the async `.replace(cssText)`. The resulting object can be shared across multiple shadow roots and documents via `adoptedStyleSheets`. The browser parses the stylesheet once per object, making this substantially more efficient than injecting duplicate `<style>` tags into every shadow root. Available across all major browsers since early 2023.

**CSS custom properties**
Variables defined with a double-hyphen prefix (e.g., `--primary-color: #005fcc`) and consumed via `var(--primary-color)`. Custom properties pierce shadow boundaries by inheritance — a property set on an ancestor in the light DOM is visible to descendants inside a shadow tree. This makes them the primary intentional styling hook for shadow-encapsulated components, allowing consumers to theme a component without breaking its encapsulation with `::part` or external overrides.

**custom element**
An element whose tag name is registered in the `CustomElementRegistry` and whose behavior is defined by a JavaScript class. Custom elements must contain a hyphen in their name (e.g., `my-card`) to distinguish them from current and future built-in elements. There are two varieties: *autonomous custom elements* and *customized built-ins*.

**Custom Elements Everywhere**
An initiative (and accompanying test suite at custom-elements-everywhere.com) that tracks how well major JavaScript frameworks — React, Angular, Vue, Svelte, etc. — interoperate with custom elements. It tests whether frameworks correctly pass data via properties (not just attributes), forward events, and handle refs. Historically, React scored poorly; React 19 improved its custom-element interoperability substantially.

**customElements.define()**
The method on the global `CustomElementRegistry` that registers a custom element. Takes the element name (a string containing a hyphen), the class definition, and an optional options object. For customized built-ins, pass `{ extends: "button" }` (or equivalent built-in name). After registration, any existing unregistered instances of that tag in the document are upgraded immediately.

**customElements.whenDefined()**
A method on `CustomElementRegistry` that returns a `Promise` resolving to the element's constructor class once the named custom element has been defined. Useful for code that must run after an element is registered but cannot control registration order. If the element is already defined, the promise resolves on the next microtask.

**CUSTOM_ELEMENTS_SCHEMA**
An Angular-specific schema token imported from `@angular/core` and added to a module's or standalone component's `schemas` array. It instructs Angular's template compiler to allow any unknown hyphenated element without throwing an "unknown element" error, enabling native custom elements to be used inside Angular templates. Because it disables template validation for all unrecognized elements, it should be scoped as narrowly as possible.

**customized built-in**
A custom element that extends a specific built-in element class (e.g., `class FancyButton extends HTMLButtonElement`) and is used in HTML via the `is` attribute: `<button is="fancy-button">`. Customized built-ins inherit the semantics, accessibility, and CSS of the base element. As of 2025, Safari does not support customized built-ins and has objected to the design; they are therefore not reliably cross-browser and should be approached with caution or replaced with autonomous custom elements plus explicit ARIA.

---

## D

**declarative shadow DOM**
A way to declare a shadow root directly in HTML markup rather than imperatively with JavaScript. A `<template shadowrootmode="open">` (or `"closed"`) placed as a direct child of the intended host element is recognized by the HTML parser and immediately promoted into the element's shadow root. This enables server-side rendering of web components without JavaScript execution and is supported in all major browsers as of 2024 (Chrome 124+ for the fully standardized form).

**default slot**
A `<slot>` element inside a shadow tree that has no `name` attribute. Any light-DOM child of the shadow host that does not have a `slot` attribute targeting a named slot falls into the default slot. There can be at most one default slot per shadow root.

**delegatesFocus**
An option passed to `attachShadow({ delegatesFocus: true })` that changes focus behavior: when the shadow host itself receives focus (e.g., via `.focus()` or a mouse click on a non-focusable part), the browser automatically redirects focus to the first focusable element inside the shadow tree. Also affects the `:focus-within` state on the host. Useful for composite controls like date pickers where the host should behave as a focusable unit.

**disconnectedCallback()**
A custom-element lifecycle callback invoked each time the element is disconnected from a document. The mirror of `connectedCallback()`. Use it to tear down subscriptions, cancel timers, or release resources. Because `connectedCallback` can fire again if the element is re-inserted, `disconnectedCallback` should clean up only what `connectedCallback` set up in the most recent connection.

**DOM encapsulation**
The aspect of shadow DOM that prevents JavaScript outside the shadow tree from traversing, querying, or modifying the tree's internal nodes with standard DOM APIs (e.g., `document.querySelector`, `getElementById`). Events that originate inside the shadow tree are retargeted at the boundary, and `element.children` / `element.childNodes` on the host expose only light-DOM children, not shadow-tree nodes.

---

## E

**element upgrade**
The process by which a custom element that was already in the DOM — parsed before its definition was registered — transitions from an `HTMLElement` (unknown element) to a fully defined custom element. During upgrade, the element's class constructor runs, lifecycle callbacks are retroactively called (in order: constructor, `attributeChangedCallback` for any current attributes, then `connectedCallback`), and the element receives its custom prototype.

**ElementInternals**
An object obtained by calling `el.attachInternals()` that gives a custom element access to APIs otherwise reserved for built-in elements: form-participation methods (`setFormValue`, `setValidity`, `reportValidity`), ARIA property reflection, and the `shadowRoot` property for closed shadow roots. It acts as a bridge between the custom element's class and the browser's internal element machinery.

**encapsulation**
The overall design goal of shadow DOM: isolating a component's structure, style, and behavior from the surrounding document and vice versa. Encapsulation has two dimensions — *DOM encapsulation* (internal nodes are hidden from external queries) and *style encapsulation* (internal styles do not leak out; external styles do not leak in, except via custom properties and `::part()`).

**event bubbling**
The propagation of an event from its target up through ancestor nodes to the document root. In shadow DOM, events that bubble are subject to *retargeting* as they cross shadow boundaries — the `event.target` is updated to the shadow host rather than the internal node. Whether an event exits the shadow tree at all depends on its `composed` flag.

**event retargeting**
The browser mechanism that changes `event.target` as an event crosses a shadow boundary. From the perspective of a listener outside the shadow tree, the target appears to be the shadow host (the element that owns the shadow root), even if the event originated from a deeply nested element inside the shadow tree. This preserves DOM encapsulation by not leaking internal structure through event targets. The true origin is accessible via `event.composedPath()`.

**exportparts**
An HTML global attribute placed on a shadow host that re-exports named parts from its own shadow tree (or from nested shadow trees) so they can be selected by `::part()` in ancestor documents. The value is a comma-separated list of `inner-name:outer-name` mappings (or bare names when the export name is the same). Without `exportparts`, `::part()` can only reach one shadow level deep.

---

## F

**flattened tree**
The conceptual tree produced by combining the shadow tree and the light-DOM children of each slot, resolving slot assignments at every level. The flattened tree is what the CSS cascade, layout engine, and accessibility tree operate on — it reflects what the user actually sees. It is not a real DOM tree you can query directly; it is the browser's internal rendering model.

**FOUC (Flash of Unstyled Content)**
A visual artifact where content is briefly visible in an unstyled or partially styled state before styles are applied. In web components, FOUC typically occurs when a custom element's shadow root (and its styles) are constructed in JavaScript after the initial HTML parse, leaving the element rendered without its intended styles for a frame or two. Declarative Shadow DOM mitigates FOUC for server-rendered web components because the shadow root (and inline `<style>`) is available at parse time.

**form-associated custom element**
A custom element that can participate in HTML form submission and validation by setting the static property `static formAssociated = true` on its class and using the `ElementInternals` API. Form-associated custom elements have access to methods like `setFormValue()`, `setValidity()`, `reportValidity()`, and `checkValidity()`, and receive form lifecycle callbacks (`formAssociatedCallback`, `formResetCallback`, `formDisabledCallback`, `formStateRestoreCallback`). They appear in `form.elements`, support the `name` attribute for form submission, and integrate with native constraint validation UI.

**formAssociated**
A static boolean property on a custom element class (`static formAssociated = true`) that opts the element into form association. Without it, `attachInternals()` still works but form-participation APIs are unavailable. Setting it to `true` also causes the browser to deliver form-lifecycle callbacks to the element.

**formResetCallback()**
A lifecycle callback on form-associated custom elements invoked when the containing `<form>` is reset. The element should use it to revert its internal state and form value to the default. Analogous to how a native `<input>` reverts to its `defaultValue` or `defaultChecked` on reset.

**formStateRestoreCallback()**
A lifecycle callback on form-associated custom elements invoked by the browser to restore the element's state during session restore or back/forward navigation. Receives two arguments: `state` (the previously stored form state) and `reason` (either `"restore"` or `"autocomplete"`). The element should use the state to repopulate its UI.

---

## G

**getHTML()**
A method on `Element` (and `ShadowRoot`) that serializes the element (or shadow root) to an HTML string. When called with `{ serializableShadowRoots: true }`, it also serializes any shadow roots that were created with `serializable: true`, emitting them as `<template shadowrootmode="...">` markup. The complement of `setHTMLUnsafe()`. Enables round-tripping shadow DOM through serialization.

---

## H

**hydration**
The process of attaching JavaScript behavior to server-rendered HTML. For web components, hydration typically means executing `customElements.define()` (or loading the component bundle) so that elements already in the DOM are upgraded and made interactive. With Declarative Shadow DOM, the shadow tree is already in the HTML, so hydration is lighter — the JavaScript only needs to register the element class and run `connectedCallback`, without needing to reconstruct the shadow tree.

---

## I

**imperative slot assignment**
An opt-in slotting mode activated by creating a shadow root with `attachShadow({ slotAssignment: "manual" })`. In this mode, the browser does not automatically assign light-DOM children to slots based on the `slot` attribute. Instead, you imperatively call `slot.assign(...nodes)` to specify which nodes go into each slot. The two modes are mutually exclusive within a single shadow root.

---

## L

**lifecycle callbacks**
The set of well-known methods that the browser calls on a custom element class at defined points in the element's life. The standard callbacks are: `constructor`, `connectedCallback`, `disconnectedCallback`, `adoptedCallback`, `attributeChangedCallback`, and (for form-associated elements) `formAssociatedCallback`, `formResetCallback`, `formDisabledCallback`, and `formStateRestoreCallback`. A newer `connectedMoveCallback` was added to handle `Element.moveBefore()` — called instead of the disconnect/reconnect pair when an element is moved without being removed from the document.

**light DOM**
The ordinary, author-supplied DOM children of a shadow host — the children you write between the element's opening and closing tags in your HTML. Light-DOM nodes are owned by the host element's parent document, not by the shadow tree, but they can be projected into the shadow tree via `<slot>` elements. Think of light DOM as the public content API of a component; the shadow DOM is the component's private implementation.

**Lit**
A lightweight (~5 KB gzipped) Google-maintained library for building web components on top of the Web Components standards. Lit adds a reactive property system (properties that trigger efficient partial DOM updates), a tagged-template-literal HTML templating engine, and lifecycle sugar. Every Lit component is a standards-compliant custom element and works in any framework or plain HTML. As of 2025, Lit 4.x is the current major version.

---

## N

**named slot**
A `<slot name="header">` element inside a shadow tree that accepts only light-DOM children whose `slot` attribute matches (e.g., `<h2 slot="header">`). Named slots enable a component to define multiple distinct insertion points with semantic meaning, analogous to Vue's named slots or React's children-as-props pattern.

---

## O

**observedAttributes**
A static getter on a custom element class that returns an array of attribute name strings the browser should watch. Only attributes in this list will trigger `attributeChangedCallback`. Returning an empty array (or omitting the getter) means the callback never fires. This opt-in design avoids performance overhead from observing every attribute.

**open mode**
The `mode: "open"` option passed to `attachShadow()`. In open mode, `element.shadowRoot` returns the shadow root from outside the element, allowing external scripts to traverse and modify the shadow tree. Open mode is the standard default for most web component use cases and is required when using some browser DevTools shadow-tree inspection features. Contrast with *closed mode*.

---

## P

**part attribute**
An HTML attribute (e.g., `part="thumb track"`) placed on elements inside a shadow tree to designate them as styling targets. The part names listed become accessible to external CSS via the `::part()` pseudo-element. An element can carry multiple part names (space-separated). Part names are the author's deliberate public styling API — only named parts are externally styleable.

**property reflection**
See *attribute reflection*. Often used specifically for the direction from JavaScript property to HTML attribute: when a property setter also calls `this.setAttribute(...)` so that the attribute stays in sync with the property. This is necessary for CSS attribute selectors (e.g., `[disabled]`), serialization, and server-side rendering to work correctly.

---

## S

**serializableShadowRoots**
An option on `getHTML({ serializableShadowRoots: true })` that causes the method to include shadow roots marked `serializable: true` in the output HTML as `<template shadowrootmode="...">` elements. Shadow roots are not serializable by default; authors must opt in both at creation time (`attachShadow({ serializable: true })` or `<template shadowrootmode="open" shadowrootserializable>`) and at serialization time via this option.

**setFormValue()**
A method on `ElementInternals` that sets the form-associated custom element's submission value — the value that will be included in form data under the element's `name` when the form is submitted. Accepts a string, `FormData`, `File`, or `null`. Passing `null` removes the element's value from the submission.

**setHTMLUnsafe()**
A method on `Element` and `ShadowRoot` that parses an HTML string and replaces the element's (or shadow root's) content, similar to `innerHTML` but with Declarative Shadow DOM support: any `<template shadowrootmode="...">` elements in the parsed string are immediately promoted into shadow roots. The "unsafe" suffix signals that — like `innerHTML` — it does not sanitize the input; callers are responsible for ensuring the HTML is trusted.

**setValidity()**
A method on `ElementInternals` that sets the validity state of a form-associated custom element. It accepts a `ValidityStateFlags` partial object (e.g., `{ valueMissing: true }`), an optional validation message string, and an optional anchor element for the validation UI. If all flags are `false` (or the object is empty), the element is considered valid. Mirrors the native constraint validation behavior of `<input>`.

**shadow DOM**
A browser-native mechanism for attaching a private, encapsulated DOM subtree (the *shadow tree*) to any qualifying element (the *shadow host*). The shadow tree has its own scoped styles, its own event handling context, and is hidden from regular DOM queries. Shadow DOM is one of three core Web Components standards, alongside Custom Elements and HTML Templates.

**shadow host**
The ordinary DOM element to which a shadow root is attached. From outside, the shadow host looks like a normal element; internally it owns a shadow tree. The host element serves as the boundary between the outer document and the component's private DOM. It can be styled from outside via `:host` selectors inside the shadow tree, or targeted with `::part()` from outside.

**shadow root**
The root node of a shadow tree, represented by a `ShadowRoot` object. It is created by calling `element.attachShadow()` or declared with `<template shadowrootmode="...">`. The shadow root is a `DocumentFragment`-like node; it is not part of the main document tree but is attached to its host element. It is the single point of entry into the shadow tree.

**shadow tree**
The entire subtree of DOM nodes that lives under a shadow root. Nodes in the shadow tree are encapsulated from the outer document: they are not reachable via `document.querySelector`, their styles do not bleed out, and external styles do not bleed in (except via CSS custom properties and `::part()`). The shadow tree is composed with the light DOM via slot projection to produce the *flattened tree* for rendering.

**slot**
A `<slot>` element placed inside a shadow tree that acts as a placeholder for light-DOM content. When the browser renders the component, it projects (distributes) the shadow host's light-DOM children into the appropriate slots based on their `slot` attribute values, producing the *flattened tree*. Slots do not move nodes in the DOM; they create a rendering-layer projection while the nodes remain in the light DOM.

**slot fallback content**
The child nodes placed directly inside a `<slot>` element. They are rendered only when no light-DOM nodes are assigned to that slot. For example, `<slot name="icon"><span>☆</span></slot>` displays the star span only if the consumer provides no `slot="icon"` child. Fallback content allows components to be usable out-of-the-box without requiring consumers to provide every slot.

**slot.assign()**
The `HTMLSlotElement.assign(...nodes)` method used in *imperative slot assignment* mode. Replaces the slot's current manual assignment with the provided ordered list of nodes. The slot must be in a shadow root created with `slotAssignment: "manual"`. Passing no arguments (or an empty list) clears the assignment, causing the slot to render its fallback content.

**slotAssignment**
An option in the `attachShadow()` options object: either `"named"` (the default, declarative, attribute-based assignment) or `"manual"` (imperative assignment via `slot.assign()`). The two modes cannot be mixed within the same shadow root.

**slotchange**
An event fired on an `HTMLSlotElement` when the set of nodes assigned to it changes — nodes are added, removed, or reordered. Listen via `slot.addEventListener("slotchange", handler)` or `onslotchange` to react to dynamic content changes. Does not fire for changes to the content *within* already-assigned nodes, only for changes to the assignment itself.

**Stencil**
A compile-time tool (originally created by the Ionic Framework team) that takes TypeScript + JSX source and compiles it to standards-compliant Web Components (custom elements). Unlike a runtime library, Stencil's output is plain custom elements with minimal runtime overhead. It includes a virtual DOM, lazy loading, and automatic framework wrapper generation (React, Angular, Vue), making it suited for cross-framework design systems.

**style encapsulation**
The property of shadow DOM whereby CSS rules defined inside a shadow tree do not affect elements outside it, and CSS rules from outside the shadow tree do not affect elements inside it (with the exception of inherited CSS custom properties and explicit `::part()` selectors). Style encapsulation eliminates the need for BEM naming, CSS Modules, or other selector-scoping strategies inside a component.

---

## T

**template element**
The `<template>` HTML element, which holds inert HTML markup that is parsed but not rendered or executed. Its content lives in a `DocumentFragment` accessible via `template.content`. Used as a blueprint for creating component shadow trees (cloned via `template.content.cloneNode(true)`), or as the container for Declarative Shadow DOM when given the `shadowrootmode` attribute. Template content is invisible to `querySelector` on the main document.

---

## ::

**::part()**
A CSS pseudo-element that targets shadow-tree elements exposed via the `part` attribute. Written as `my-component::part(thumb) { ... }` from outside the shadow host. Only elements carrying the named part in their `part` attribute are matched. `::part()` cannot match nested shadow trees unless those parts are re-exported with `exportparts`. Pseudo-classes (like `:hover`) can be chained — `my-component::part(thumb):hover { ... }`.

**::slotted()**
A CSS pseudo-element used *inside* a shadow tree to style light-DOM nodes that have been projected into a slot. For example, `::slotted(p) { color: red }` styles any `<p>` element that is a direct slotted child. Only direct (first-level) slotted children can be matched; deeply nested descendants of slotted content are not accessible to `::slotted()` selectors. It cannot match slot fallback content.

**:host**
A CSS pseudo-class used *inside* a shadow tree to target the shadow host element itself. Example: `:host { display: block; }` makes the host a block box. `:host` selectors have lower specificity than element selectors defined outside the shadow DOM, so external styles can still override them.

**:host()**
A functional form of `:host` that accepts a compound selector argument to apply styles only when the host matches. Example: `:host([disabled]) { opacity: 0.5 }` styles the host only when it has a `disabled` attribute. Useful for attribute- or class-driven theming that lives inside the component.

**:host-context()**
A CSS pseudo-class used *inside* a shadow tree to apply styles based on an ancestor of the shadow host in the outer document. Example: `:host-context(.dark-theme) { background: #111 }` styles the component's shadow tree when any ancestor has the `dark-theme` class. As of 2025, `:host-context()` has uneven browser support and is considered experimental in some engines; verify current compatibility before relying on it.

---

## A–Z: Additional Terms

**adoptedCallback** — *See above.*

**attribute-property mismatch** — *See above.*

---

## Supplemental Terms

**connectedMoveCallback()**
A newer custom-element lifecycle callback (proposed as part of the `moveBefore()` initiative) invoked when an element is moved within the document using `Element.moveBefore()` — an operation that repositions an element without removing and re-inserting it. This callback fires *instead of* the `disconnectedCallback`/`connectedCallback` pair, allowing components to avoid unnecessary teardown/setup when only the DOM position changes. Check current browser support before using.

**CustomEvent**
The DOM API for creating custom events with arbitrary detail data: `new CustomEvent("my-event", { detail: { value: 42 }, bubbles: true, composed: true })`. The `detail` property carries the payload. For a custom event to cross shadow boundaries, both `bubbles` and `composed` must be `true`. Without `composed: true`, the event stops at the shadow root.

**Declarative Shadow DOM** — *See shadowrootmode.*

**shadowrootmode**
The HTML attribute on a `<template>` element that activates Declarative Shadow DOM. When the HTML parser encounters `<template shadowrootmode="open">` (or `"closed"`) as a direct child of an element, it immediately attaches a shadow root of the specified mode to the parent element and populates it with the template's content. The attribute name changed from `shadowroot` (the original proposal) to `shadowrootmode` in the 2023 standardization; `shadowroot` is obsolete.

**shadowrootserializable** (also `serializable`)
An attribute (or `attachShadow` option) that opts a shadow root into HTML serialization. When present on a `<template shadowrootmode="...">` element, or when `attachShadow({ serializable: true })` is called, the shadow root will be included in the output of `element.getHTML({ serializableShadowRoots: true })`. Without this opt-in, shadow roots are omitted from serialization output.

---

*Sources verified against MDN Web Docs, the WHATWG HTML specification, web.dev, and browser release notes as of June 2026.*
