# Shadow DOM and Web Components: The Complete Ten-Level Course

Shadow DOM and Web Components solve a problem that gets worse the longer you ignore it: HTML, CSS, and JavaScript are all global by default. A style rule in one file clobbers a class in another; a generic `id="title"` collides across components; a reusable widget bleeds its layout into the page around it. The Web Components platform gives you a native answer — three independent but composable specs: **Custom Elements** (new autonomous HTML tags with lifecycle hooks), **Shadow DOM** (encapsulated, private DOM subtrees), and **HTML Templates** (`<template>` and `<slot>`, inert markup and composition holes). You can use any one without the others, but the idiomatic component uses all three together.

By the end of Level 10 you will be able to: explain and demonstrate why the encapsulation boundary exists; attach and reason about open/closed shadow roots; know precisely what CSS crosses the boundary and what doesn't; compose components with slots; build a fully-lifecycle-correct custom element that survives upgrade timing; design a clean public event contract across the shadow boundary; design a deliberate CSS styling API instead of leaking internals; make a custom element a first-class form participant with accessible semantics; server-render components with zero flash using Declarative Shadow DOM; and make the senior-level call on when web components are the right architecture versus when a framework-native component wins.

**How to use this lesson:** Read it top to bottom once for the full arc, then use it as a live reference during voice Q&A — ask to go deeper on any rung, or ask "what's the difference between X and Y" for any two concepts. Everything you need is self-contained here; no other file is required.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain *why* Shadow DOM exists (leakage, ID collisions) and recognize you've used it already (native `<input>`, `<video>`) |
| 2 | Beginner | Attach a shadow root (`open`/`closed`), understand host/root/tree vocabulary |
| 3 | Novice | Know exactly what the boundary blocks vs. what leaks through (inheritance, custom properties, `:host`, `adoptedStyleSheets`) |
| 4 | Novice | Use slots (named/default/fallback) to compose light DOM into a shadow tree |
| 5 | Intermediate | Build a correct custom element: lifecycle callbacks, attribute/property reflection, upgrade timing |
| 6 | Intermediate | Understand event retargeting and the `composed` flag; design a clean event API |
| 7 | Advanced | Design a deliberate public styling contract: custom properties, `::part`, `exportparts`, `::slotted` |
| 8 | Advanced | Make elements form-associated and accessible via `ElementInternals` |
| 9 | Expert | Server-render components with Declarative Shadow DOM, no FOUC, no double-render |
| 10 | Master | Navigate framework interop (React/Vue/Angular) and make the architectural build-vs-buy call |

---

## Level 1 — Beginner: The Walled Garden — Why Shadow DOM Exists

**Concepts in this cluster:** global CSS leakage, DOM/ID collisions, light DOM vs. shadow DOM, native browser controls' hidden shadow trees, the three independent Web Components specs.

**Teaching**

CSS is global by design: every stylesheet loaded on a page — yours, a library's, a third-party embed's — competes in one cascade, evaluated against every element. This produces two everyday bug classes. **Leakage outward**: you scope a tooltip with `.tooltip`; six months later someone else adds an unrelated `.tooltip` rule, and now both rules fight over the same elements — nobody did anything wrong in isolation, the platform simply has no wall between them. **Leakage inward**: you embed a third-party widget whose buttons use class `.btn`; your app's `.btn` override reaches inside the widget and breaks it, even though the widget author never touched your code. Naming conventions like BEM or SMACSS are *social contracts* that reduce collisions — they are not enforced boundaries, and they can't fix inward leakage because the widget author has no way to know what convention any given adopter follows. **ID collisions** compound this: HTML requires document-unique IDs, but the browser does not enforce it — `document.getElementById` silently returns only the first match, a constant source of subtle bugs in large apps assembled from many components' worth of markup.

Shadow DOM is the platform's answer: a mechanism that seals a subtree of DOM so that (1) CSS selectors do not cross *inward* — outer rules cannot match inside; (2) CSS does not leak *outward* — inner `<style>` rules cannot match outside; (3) `document.querySelector` stops at the boundary — you need a reference to the shadow root itself to look inside; (4) IDs are locally scoped — an `id="header"` inside a shadow tree does not conflict with any other `id="header"` anywhere else on the page.

Here is the fact that makes this concrete rather than abstract: **you have already used Shadow DOM your entire career**, just as a passive observer. Every `<input>`, `<video>`, `<select>`, `<details>`, `<meter>`, `<progress>`, and `<audio>` is implemented internally as a **host element** with a **user-agent shadow tree** hanging off it. When you write `<input type="range">`, the track, thumb, and tooltip you see are not nodes in your document — they live in a browser-managed shadow tree. That is why a CSS rule targeting `.thumb` does nothing: the thumb doesn't exist in your DOM's query scope. Vendor-prefixed pseudo-elements like `::-webkit-slider-thumb` exist specifically as *deliberate, narrow holes* the browser punched through its own boundary — not a general escape mechanism, just a named opening for one property.

Three independent-but-composable specs make up "Web Components": **Custom Elements** (define new tag names in JS, e.g. `<my-button>`, with lifecycle hooks — says nothing about encapsulation on its own); **Shadow DOM** (the encapsulation mechanism itself — you can attach a shadow root to a plain `<div>` with no custom element involved); **HTML Templates** (`<template>`, inert markup you clone; `<slot>`, composition placeholders that only make sense inside a shadow tree). The idiomatic component uses all three, but each is independently useful and independently learnable.

**Common pitfalls:** confusing encapsulation with visibility (a shadow tree's rendered output is fully visible — encapsulation hides implementation from *code*, not from the *user's eyes*); treating shadow DOM as a security mechanism (it isn't — anything in the browser is inspectable by a sufficiently motivated party); equating "web components" with "must use custom elements" (they're independent); assuming total CSS isolation (inherited properties and custom properties cross the boundary by design — Level 3 maps this precisely); trying to `document.querySelector` into a shadow tree from outside (returns `null` — you need `host.shadowRoot.querySelector(...)`, and for closed/user-agent roots you genuinely cannot reach in at all).

**Prove it:** Open DevTools, enable "Show user agent shadow DOM," inspect a native `<input type="range">`, and narrate aloud: the host, the shadow boundary (`#shadow-root (user-agent)`), the shadow interior, and why your page CSS cannot reach the thumb except through the deliberate vendor pseudo-element hole.

---

## Level 2 — Beginner: Attaching a Shadow Root — Open vs. Closed

**Concepts in this cluster:** `element.attachShadow({ mode })`, the returned `ShadowRoot`, host/root/tree vocabulary, `open` vs `closed` mode and what each actually buys you.

**Teaching**

You attach a shadow root with `element.attachShadow({ mode: 'open' })`. Three vocabulary terms cover almost every Shadow DOM conversation: the **host** is the ordinary element you called `attachShadow` on (before the call it was just a `<div>`; after, it wears a private interior); the **shadow root** is the `ShadowRoot` object returned — a `DocumentFragment`-like node you append children to exactly like any DOM node; the **shadow tree** is everything hanging beneath that root. Everything else — the document and everything outside the shadow tree — is the **light DOM**.

Not every element can host a shadow tree. The spec permits a specific allowlist of built-ins (`div`, `span`, `article`, `section`, `header`, `p`, headings, and a handful more) plus any valid custom element. Elements like `<img>`, `<a>`, `<input>`, `<button>` are excluded because they have their own rendering logic; calling `attachShadow` on them throws a `DOMException`. You also cannot call `attachShadow` twice on the same element — the second call throws.

The `mode` option controls exactly one thing: whether `host.shadowRoot` (the public property) returns the `ShadowRoot` object or `null`. **`open`**: `host.shadowRoot` returns the root — any code with a reference to the host can reach in, and DevTools show the tree by default. **`closed`**: `host.shadowRoot` returns `null`. Critically, this is the *entire* mechanical difference — style encapsulation, event retargeting, and slot behavior are identical in both modes. If you're choosing `closed` "to make encapsulation stronger," you're solving the wrong problem.

Closed mode is honestly described as **security theater, not a real barrier**. The reference returned by `attachShadow` at creation time is always the live root regardless of mode — if you stash it in a variable (or a `WeakMap` keyed on the host, the standard pattern for library authors who need to retrieve it later), you can use it forever; there's no revocation API. DevTools use privileged access that bypasses the mode flag entirely and will show the tree either way. Browser extensions can bypass it via the `openOrClosedShadowRoot` API. And any earlier-loaded script can patch `Element.prototype.attachShadow`, intercept every call, and capture the reference before your code even runs. What closed mode *does* buy you: it discourages *casual*, accidental poking at `host.shadowRoot` by consumers of your component — useful for polished third-party widget libraries, often a bad idea in application code because it breaks debugging.

Style encapsulation itself is structural, not specificity-based: a `<style>` block inside the shadow root is parsed and scoped to that tree; even a selector with maximal specificity in the outer document (like `[id="foo"]`) simply never evaluates against shadow-tree nodes because they're a different tree. The reverse holds too — internal rules never leak out.

**Common pitfalls:** setting `host.innerHTML` when you meant `shadowRoot.innerHTML` (these are separate — the host's light-DOM children are untouched by writes to the shadow root); discarding the return value of `attachShadow({ mode: 'closed' })` and permanently losing access to your own tree (store it, e.g. in a `WeakMap`); expecting to change `mode` after attachment (it's fixed forever — `shadowRoot.mode` is read-only); calling `attachShadow` on a disallowed element and being surprised by the thrown exception.

**Prove it:** Hand-write a script that attaches an open shadow root to a plain `<div>`, injects a styled tree, and proves encapsulation both directions — page CSS fails to reach inside, and the inside `<style>` fails to leak out. Flip to `closed` and show `host.shadowRoot` is now `null` while your stashed reference still works.

---

## Level 3 — Novice: What the Boundary Blocks (and What Leaks Through)

**Concepts in this cluster:** scoped selectors, `:host` / `:host()` / `:host-context()`, inherited CSS properties, CSS custom properties, `<template>`, `adoptedStyleSheets`.

**Teaching**

The shadow boundary is a **selector firewall, not a value firewall**. Rules (selector + declaration pairs) cannot cross it from either direction. But CSS *inheritance* is a completely separate mechanism operating on the **composed tree** (the flattened merge of light DOM and shadow trees) — and the spec is explicit that top-level elements of a shadow tree inherit from their host exactly as if the shadow root weren't there. Roughly thirty properties are spec-defined as `Inherited: yes`: typography (`color`, `font-family`, `font-size`, `line-height`, `text-align`, etc.), list styles, table properties, `visibility`, `cursor`, `pointer-events`, `direction`. Non-inherited properties — `background`, `border`, `margin`, `padding`, `width`, `height`, `display`, `box-shadow` — do **not** cross; a global `* { box-sizing: border-box }` rule will not reach inside your shadow tree, which trips up nearly everyone at least once. If you need it inside, declare it inside.

**CSS custom properties always inherit**, by spec, regardless of where they're set. A `--card-accent` set on `:root` in the outer document is visible inside *any* shadow root on the page with zero configuration — the component just reads it with `var(--card-accent, fallback)`. This is the intentional, designed-in theming contract: the boundary blocks random outer selectors from touching internals, but custom properties tunnel through on purpose. **Always supply a fallback** in `var()` — without one, an unset property resolves to its initial value, which is often invisible or broken.

Because a shadow root's stylesheet can't reference its own host by tag name (the tree doesn't know what tag it was registered under), you style the host from inside using **`:host`** (bare — matches the host unconditionally) and **`:host(selector)`** (matches only when the host also matches the given compound selector, e.g. `:host([disabled]) { opacity: 0.4 }` or `:host(.elevated) { box-shadow: ... }`). Note that outer-document rules targeting the host element directly (`my-card { color: blue }`) can beat a `:host` rule of equal specificity in the shadow stylesheet — per spec, outer rules win ties against `:host`. This is a feature: the host's outward appearance is legitimately overridable; anything that must not be overridden belongs on fully-internal elements instead. There's also **`:host-context(selector)`**, matching the host if any ancestor in the composed tree matches (useful for dark-mode detection) — but it has had uneven implementation history, so verify current browser support before relying on it.

Selectors and IDs are also locally scoped: a `.title` rule inside a shadow root never matches outside it and vice versa; `id="header"` inside a shadow tree lives in its own namespace, independent of any other `id="header"` in the document or in any other shadow tree.

**`<template>`** is a parser-level primitive: its content is parsed but never rendered, executed, or queryable by `document.querySelector` until you explicitly clone it with `template.content.cloneNode(true)` and insert the clone. This pairs naturally with shadow roots — one parse, many stamped instances.

**`adoptedStyleSheets`** (Constructable Stylesheets — supported across all major engines since early 2023) solves a real performance problem: a plain `<style>` tag inside a cloned template gets re-parsed by the CSS engine on every single instance. Instead, create one `CSSStyleSheet` object at module scope, populate it once with `sheet.replaceSync(cssText)` (synchronous) or `sheet.replace(cssText)` (async, returns a Promise), and assign it to as many shadow roots (or `document`) as you like via `root.adoptedStyleSheets = [sheet]`. The browser parses it exactly once and shares the internal representation across every adopter. Calling `sheet.replaceSync(newCss)` later live-updates every adopting root simultaneously — no re-assignment needed. You can layer multiple sheets (`[baseSheet, themeSheet]`); later sheets win specificity ties, cleanly mapping to a base/theme architecture. One gotcha: `adoptedStyleSheets` is a frozen array in spec terms — calling `.push()` on the returned array does nothing because the setter (not the array mutation) is what triggers the update; you must always assign a new array.

**Common pitfalls:** expecting non-inherited properties (like `box-sizing`) to cross automatically; trying to style shadow-internal classes from the outer document (impossible without a dedicated API — see Level 7); forgetting custom elements default to `display: inline` (always set `display: block` or similar on `:host`); pushing onto `adoptedStyleSheets` instead of reassigning; being surprised that outer rules beat `:host` at equal specificity; repeatedly injecting `<style>` tags per-instance instead of sharing one `adoptedStyleSheets` object.

**Prove it:** Build a card component whose internal styles are fully scoped, but which still inherits the page's font and reads a `--card-accent` custom property set from outside — demonstrating "blocked" vs. "inherited" — and share its stylesheet across instances via `adoptedStyleSheets`.

---

## Level 4 — Novice: Slots — Projecting Light DOM Into the Shadow

**Concepts in this cluster:** default and named `<slot>`, fallback content, the `slot` attribute, flattened tree vs. real tree, `slotchange`, `assignedNodes()`/`assignedElements()`, imperative slot assignment.

**Teaching**

Slots let a shadow component display caller-supplied content without that content actually moving into the shadow tree — think of a picture-frame store: the store builds the frame (the shadow tree with `<slot>` placeholders), the customer brings their own photo (light-DOM children of the host), and the browser produces the **flattened tree** — a rendering-only, non-structural view where slotted nodes appear inside the frame. No node moves; the flattened tree is what layout, paint, and CSS inheritance use, but it isn't queryable directly and isn't a real DOM structure you can inspect with `querySelector`.

In the default declarative assignment mode (`slotAssignment: "named"`, the default), a light-DOM child carrying `slot="foo"` is assigned to the shadow's `<slot name="foo">`; a child with no `slot` attribute falls into the single **default slot** — the unnamed `<slot>` (at most one per shadow root). The `slot` attribute only works on **direct children** of the host — a nested descendant carrying `slot="header"` is silently ignored because the host never sees it.

**Fallback content** is whatever markup you place as children of the `<slot>` tag itself; it renders only when *nothing* is assigned to that slot, and it's all-or-nothing — the moment even one node is assigned, fallback disappears entirely. Crucially, fallback content lives in the *shadow* tree, so it's the one case where the component's own styles *can* fully style slot-related content — regular slotted content cannot be styled this way (see below).

The `<slot>` element fires **`slotchange`** whenever its assigned-node set changes (added/removed/reordered) — but *not* for mutations inside already-assigned nodes (changing text inside a slotted `<p>` does not fire it; use a `MutationObserver` for that). It fires on the slot itself and does not cross the shadow boundary via normal bubbling (it isn't `composed: true`), so listen on the slot element or the shadow root, not from outside. Importantly, slot assignment is not synchronous with the constructor — count assigned children only inside a `slotchange` handler, not in `connectedCallback` before the event fires.

`slot.assignedNodes()` returns *all* currently assigned nodes including whitespace text nodes; `slot.assignedElements()` filters to elements only — prefer the latter for counting/iterating logic. Both accept `{ flatten: true }` to resolve through nested slots in multi-layer composition scenarios. The reverse lookup, `element.assignedSlot`, tells any light-DOM node which slot (if any) currently holds it.

**Imperative slot assignment** is an opt-in alternative: create the shadow root with `attachShadow({ mode: 'open', slotAssignment: 'manual' })`, and then explicitly call `slot.assign(nodeA, nodeB, ...)` — variadic, and each call *replaces* the entire assignment (not additive; call with no arguments to clear). The two modes — `"named"` (declarative) and `"manual"` (imperative) — are mutually exclusive per shadow root; you cannot mix `slot` attributes with `slot.assign()` calls in the same tree. `assign()` reached Baseline Widely Available status by mid-2025 (Chrome/Edge 92+, Firefox 92+, Safari 16.4+) — verify current support before shipping.

The single most important fact in this lesson: **slotted content is styled by the outer page, not by the component.** A slotted node's computed style resolves as if it never left its original light-DOM position, because structurally it never did — it inherits from its outer-document ancestors, and the component's internal `<style>` block simply cannot select it (except through the narrow `::slotted()` mechanism covered in Level 7). If you find component styles accidentally "reaching" slotted content, you're almost certainly seeing inherited properties, not selector penetration.

**Common pitfalls:** writing a shadow-internal rule like `slot[name="header"] h2 { color: red }` and being confused when it does nothing (the slotted `<h2>` lives in light DOM, unreachable by that selector); calling `assignedElements()` too early (before `slotchange` fires) and getting an empty array; confusing the flattened tree with the real DOM (`this.querySelectorAll('p')` inside a component searches light DOM, not the shadow tree — use `this.shadowRoot.querySelectorAll` for shadow content, `slot.assignedElements()` for projected content); putting `slot="..."` on a non-direct-child descendant; trying to mix declarative and manual slot assignment in one root; expecting `slotchange` to fire for external listeners on the host without an explicit composed custom event.

**Prove it:** Build a `<fancy-dialog>` with a named `header` slot, a default body slot, and fallback text — then, in DevTools, articulate which nodes live in light DOM vs. shadow DOM, and wire a `slotchange` handler that logs `assignedElements()`.

---

## Level 5 — Intermediate: Custom Elements and Their Lifecycle

**Concepts in this cluster:** `class extends HTMLElement`, `customElements.define`, the five core lifecycle callbacks, attribute/property reflection, upgrade timing.

**Teaching**

An **autonomous custom element** extends `HTMLElement` directly and registers via `customElements.define('my-name', MyClass)`. The tag name must contain at least one hyphen, start with a lowercase ASCII letter, and avoid a short reserved list (`annotation-xml`, `font-face`, etc.) — the hyphen requirement lets the parser cheaply distinguish custom elements from current and future built-ins, which the spec guarantees will never contain a hyphen. `customElements` is a global `CustomElementRegistry`; each name can be defined exactly once (a second `define` call throws), so guard re-registration with `if (!customElements.get(name))` in hot-reload environments. There is also a **customized built-in** variant (`class extends HTMLButtonElement`, used via `<button is="fancy-button">`) — but Safari has never implemented this form and has objected to the design, so treat it as unreliable for production cross-browser work; stick to autonomous elements.

The **constructor** runs on creation (via `document.createElement`, `new MyClass()`, or during upgrade) and carries hard, spec-enforced rules: call `super()` first with no arguments; do **not** read or write attributes (they may not exist yet, and relying on them ties you to only the upgrade path, breaking plain `createElement`); do **not** append children (the parser will throw); you *may* attach a shadow root and wire up event listeners here. The rule of thumb: the constructor sets up *structure*, not *content* — content depends on attributes and children that arrive later.

**`connectedCallback`** fires every time the element is inserted into a connected document — including re-insertion after removal, so treat it as re-entrant (guard against creating duplicate timers/subscriptions on repeated calls). This is where you fetch data, start timers, and read initial attributes to render. **`disconnectedCallback`** is its mirror — tear down exactly what the most recent `connectedCallback` set up; a missing one is the classic memory-leak vector (a lingering `ResizeObserver` or `setInterval` keeps the element alive after removal). **`adoptedCallback`** fires when the element moves to a different `Document` (e.g., via `document.adoptNode`, typically for iframes) — uncommon but exists for re-registering document-scoped state. **`attributeChangedCallback(name, oldValue, newValue)`** fires only for attributes named in the static **`observedAttributes`** getter — an opt-in list, so unobserved attribute changes are silently ignored (a performance-motivated default). `oldValue` is `null` on first-add, `newValue` is `null` on removal, and both are always strings, because attributes have no type system.

**Attribute/property reflection** is the pattern of keeping a DOM attribute and a JS property in sync: a getter reads via `getAttribute`, a setter writes via `setAttribute` (guarding against no-op writes), and `attributeChangedCallback` becomes the single canonical re-render site regardless of which side triggered the change. Watch for the classic **infinite loop**: setter calls `setAttribute` → triggers `attributeChangedCallback` → callback calls the setter again → cycle. Guard it: `if (this.getAttribute('name') !== s) this.setAttribute('name', s)`.

**Upgrade timing**: if `<user-avatar>` appears in HTML before its class is registered, the parser creates a plain, behavior-less "upgrade candidate" element and holds it. The instant `customElements.define()` runs, the browser retroactively (1) runs the constructor on every existing candidate, (2) fires `attributeChangedCallback` for every observed attribute already present, then (3) fires `connectedCallback` if the element is currently connected — in that order, so by the time `connectedCallback` runs post-upgrade you can safely trust that observed attributes have already been processed. `customElements.whenDefined('name')` returns a Promise resolving once the definition registers (or immediately if already registered) — use it to safely defer code that needs the custom API to exist. `customElements.upgrade(root)` imperatively upgrades all candidates in a subtree, useful after appending HTML built from a string before the definition was ready.

**Common pitfalls:** reading attributes in the constructor (they may be null/absent); forgetting to guard `attributeChangedCallback` against no-op changes (`el.setAttribute(x, el.getAttribute(x))` still fires the callback with identical old/new values); the setter↔`attributeChangedCallback` infinite loop; adding global (`window`/`document`) listeners in the constructor instead of `connectedCallback` (leaks forever since there's no matching teardown point); failing to `.bind(this)` once so the same function reference can be added and later removed; omitting the required hyphen in the tag name (throws immediately); registering the same name twice; using customized built-ins without a polyfill (silently does nothing in Safari); treating `connectedCallback` as fire-once rather than re-entrant.

**Prove it:** Ship a self-contained `<user-avatar name size>` that reflects attributes to properties and back, reacts to `attributeChangedCallback`, cleans up listeners in `disconnectedCallback`, and survives being defined *after* it already appears in the HTML.

---

## Level 6 — Intermediate: Events Across the Boundary — Retargeting and `composed`

**Concepts in this cluster:** event bubbling through shadow trees, retargeting, `composedPath()`, the `composed` flag, `CustomEvent` design, focus quirks.

**Teaching**

Think of your component as a vending machine in a mall: when a customer presses an internal button, the mall's security system doesn't report "the button inside unit 42 fired" — it reports "vending machine 42 had activity." That's **event retargeting**: when a DOM event bubbles past a shadow boundary, the browser rewrites `event.target` (and `event.currentTarget`) to point at the shadow **host**, so outside listeners never learn which internal node actually fired. This is not a bug — it's the event system's contribution to the same encapsulation contract that shadow trees provide for CSS and DOM queries. Retargeting happens at *every* shadow boundary an event crosses, not just the outermost one — if component A contains component B and B fires an event, a listener on A's shadow root sees B's host as the target, while a listener on `document` sees A's host as the target. Each layer sees only what its own scope owns.

The browser separately computes a **composed path** at dispatch time: the full, fixed list of every node and shadow root the event travels through, from origin to `window`. `event.composedPath()` exposes it; `composedPath()[0]` is the true originating node, bypassing retargeting entirely. One caveat: if the originating shadow root is `closed`, `composedPath()` returns an **empty array** to any listener outside that root — closed mode enforces the encapsulation even at the path-inspection level.

Whether an event escapes a shadow boundary *at all* is controlled by the **`composed`** boolean. `composed: true` lets it cross every shadow boundary on the way up; `composed: false` traps it at the shadow root. Native UI events are mostly composed by default: `click`, `keydown`, `input`, `focusin`/`focusout`, drag events. A few are not: `load`, `unload`, resource errors, `mouseenter`/`mouseleave` (also non-bubbling). Focus is subtle: `focus`/`blur` are `composed: true` but `bubbles: false` — they travel straight to the root without firing on intermediate ancestors, so a *capturing* listener catches them but a normal bubbling listener does not; `focusin`/`focusout` are the bubbling equivalents. **`composed` and `bubbles` are independent axes** — don't conflate them.

For your own **`CustomEvent`s**, both `bubbles` and `composed` default to `false`. This means a custom event dispatched inside a shadow tree is completely invisible to the outside world unless you explicitly opt in to both: `new CustomEvent('save-requested', { bubbles: true, composed: true, detail: {...} })`. This is the single most common event bug in component code — the component fires, nobody hears it, and there's no error. Every `composed: true` event you dispatch becomes part of your component's *public API* whether you intend it or not, so design deliberately: fire composed events for things consumers genuinely need (a save request, a selection change) and keep purely internal coordination events non-composed.

One dispatch-mechanics detail: a `composed: true` event only propagates correctly when dispatched from a node that is **connected to the document** — dispatching from a detached node produces no traversal at all. `event.detail` carries arbitrary payload data by reference — any listener can mutate the same object, so if your component might read `detail` after dispatch, shallow-copy it into the event rather than passing a live reference. Retargeting does not disable cancellation: if you mark an event `cancelable: true`, a listener's `preventDefault()` still sets `event.defaultPrevented` visibly to the dispatching code once `dispatchEvent()` (synchronous) returns.

**Common pitfalls:** dispatching a `CustomEvent` with default options and wondering why nothing outside hears it; expecting `event.target` at an outer listener to be the internal node you clicked (it's retargeted to the host — use `composedPath()[0]` for the truth); dispatching from a detached/unattached node; forgetting `focus`/`blur` don't bubble even though they're composed; mutating a shared `detail` object across listeners; overusing `composed: true` and inadvertently expanding your public surface area; confusing retargeting (which hides identity) with event cancellation (which is unaffected by the boundary).

**Prove it:** Add a `save-requested` `CustomEvent` to a component that fires with `bubbles: true, composed: true` so a listener on `document` catches it, then prove retargeting by logging `event.target` (the host) versus `event.composedPath()[0]` (the real internal node).

---

## Level 7 — Advanced: The Public Styling Contract — `::part`, `::slotted`, and Custom Properties

**Concepts in this cluster:** designing a deliberate theming API, CSS custom properties as tokens, `::part()`, `exportparts`, the hard limits of `::slotted()`, the death of `::shadow`/`/deep/`.

**Teaching**

The mental shift at this level is from "how do I stop my styles from leaking?" to "what is the deliberate public API my component exposes for styling?" Encapsulation means *you* control what's externally themeable — three tools give you graduated levels of exposure.

**CSS custom properties** are the lightest-weight, most flexible tool: because they always inherit through the cascade (including across shadow boundaries), a consumer sets `--card-bg: #1a1a2e` on the host element in outer CSS, and any internal rule reads it via `var(--card-bg, fallback)` — no special declaration needed on your part beyond documenting the name. Always provide a fallback; namespace your tokens tightly (`--my-component-header-bg`, not a generic `--color-primary`) to avoid accidental collisions with design-system globals, optionally layering a broader token as a secondary fallback: `var(--fc-bg, var(--ds-surface, #fff))`.

**`::part()`** (CSS Shadow Parts Level 1) lets external CSS reach a *named* internal element: stamp `part="header"` on the element inside your shadow template, and consumers write `my-card::part(header) { ... }` from outside, with full CSS power — layout, color, pseudo-classes like `:hover` chained after the part. What it explicitly blocks: you cannot descend further past a part — `my-card::part(header)::before` and `my-card::part(header) span` are both invalid; the pseudo-element matches exactly one element and stops there, by design, to prevent parts from becoming a backdoor into the whole tree. An element can carry multiple space-separated part names for both a semantic and structural label.

**`exportparts`** solves the nesting problem: `::part()` only reaches one shadow level deep, so if `my-card` contains `<my-avatar part="avatar">` and `my-avatar` itself exposes `part="img"` internally, the outer document cannot write `my-card::part(img)` — it's invisible past the inner boundary. `exportparts="img: avatar-img"` on the `<my-avatar>` element (placed inside `my-card`'s shadow template) re-exports that inner name upward under a new outer name, letting the top-level document write `my-card::part(avatar-img)`. You can pass a name through unchanged with no colon (`exportparts="img"`), or rename it for a stable external API decoupled from internal naming.

**`::slotted()`** lets shadow-internal CSS reach outward to style *projected* light-DOM content — but only **directly assigned nodes**, never their descendants. `::slotted(ul) li { ... }` and `::slotted(div p) { ... }` are both invalid and silently do nothing; if a consumer slots in a `<ul>` and you need to style its `<li>`s, either the consumer must do it themselves in their own stylesheet, or you thread a custom property through for the slotted content's own internal styles to consume. `::slotted()` rules also carry deliberately lower specificity than equivalent outer-document rules on light-DOM elements — a consumer's own `p { margin: 2em }` beats your `::slotted(p) { margin: 0 }`. Design `::slotted()` rules as defaults the consumer is expected to be able to override, not as enforced constraints.

The now-removed **`::shadow`** (pierce one boundary) and **`/deep/`**/`>>>` (pierce all boundaries) combinators were eliminated from the spec and unsupported in browsers for years, precisely because they made encapsulation meaningless. Never reference them; never rely on a polyfill that emulates them.

The workflow for designing this API on a real component: (1) audit your template for every surface a consumer might reasonably want to theme; (2) categorize each as **token** (a value — color, size, duration; stable and composable), **part** (needs arbitrary multi-property CSS or pseudo-state access — the element itself must be reachable), or **private** (implementation detail — exposing it locks you into current structure, so don't); (3) define custom properties with fallbacks; (4) stamp `part` on opted-in elements only — over-exposing parts (stamping every wrapper `<div>`) turns a later refactor into a breaking change, exactly the discipline you'd apply to a public JS API; (5) add `exportparts` for nested custom-element children; (6) write `::slotted()` defaults; (7) document the whole contract (token names, defaults, part names, what's reasonable to set on each) as a versioned API; (8) prove it by writing consumer CSS that themes the component using only the documented surface, never piercing internals.

**Common pitfalls:** forgetting `::slotted()` only matches direct children; omitting a `var()` fallback (renders blank/broken when the token is unset); over-exposing parts on every layout wrapper; expecting `::part()` to reach pseudo-elements or descendants; forgetting `exportparts` when wrapping another custom element (parts simply aren't reachable without it); fighting `::slotted()`'s lower specificity with `!important` instead of accepting that the consumer owns their slotted content's final styling; using the dead `::shadow`/`/deep/` combinators; choosing generic token names that collide with a design system's own globals.

**Prove it:** Take an existing component and design a documented styling API — theme tokens via custom properties, two named `::part` hooks, `exportparts` forwarding for a nested child, and `::slotted` styling — then write the consumer CSS that themes it without ever piercing private internals.

---

## Level 8 — Advanced: Forms and Accessibility — `ElementInternals` and the A11y Gotchas

**Concepts in this cluster:** form-associated custom elements, `attachInternals()`, `setFormValue`, validity, form lifecycle callbacks, ARIA reflection, `delegatesFocus`, uneven engine support.

**Teaching**

A bare custom element is a stranger to `<form>`: it doesn't appear in `form.elements`, doesn't submit a value, doesn't participate in constraint validation — the browser's form-submission algorithm simply skips anything not on its "listed, submittable, resettable" allowlist, which a generic `HTMLElement` is not on. Separately, it's invisible to the accessibility tree: `<div>`/`<span>`-like elements carry no implicit ARIA role, and while you *could* set `role="slider"` as a raw content attribute, that exposes implementation detail in light DOM and lets any author accidentally override and break your widget's semantics. `ElementInternals` fixes both problems through one privileged object.

Opt in with the static field `static formAssociated = true`; without it, `attachInternals()` still returns an object, but the *form half* (`form`, `name`, `type`, `validity`, `validationMessage`, `willValidate`) is absent and form lifecycle callbacks never fire — no error is thrown, the element is just silently skipped by form submission. Call `this.attachInternals()` exactly once, typically in the constructor after `super()` — a second call throws. Store the result; it's permanently bound to the element instance.

**Form half of `ElementInternals`:** `setFormValue(value, state?)` sets what ends up in `FormData` under the element's `name` — accepts a string, `File`, `FormData`, or `null`; always stringify numbers explicitly rather than relying on coercion. The optional second `state` argument is separate internal state used later by `formStateRestoreCallback` (defaults to mirroring `value` if omitted). `setValidity(flags, message?, anchor?)` drives native constraint-validation UI: `flags` is a partial `ValidityState`-shaped object (e.g. `{ valueMissing: true }`); passing an empty object `{}` clears all flags and marks the element valid; a non-empty message is required whenever any flag is `true`. The optional third argument, `anchor`, is a focusable element *inside* the shadow root that the browser will scroll to and focus when the form is submitted invalid. `checkValidity()`/`reportValidity()` mirror native input semantics; `internals.form` gives the associated `<form>` or `null`; `internals.labels` is a read-only `NodeList` of associated `<label>` elements.

Four **form lifecycle callbacks** fire once `formAssociated = true`: `formAssociatedCallback(form)` when association changes; `formDisabledCallback(isDisabled)` when disabled state changes (directly or via a containing `<fieldset disabled>`); `formResetCallback()` on form reset — revert your internal UI and call `setFormValue(null)`; `formStateRestoreCallback(state, reason)` — `reason` is `"restore"` (back-forward navigation) or `"autocomplete"` — parse `state` (whatever you passed as the second arg to `setFormValue`) and re-apply it. Skipping this last one is easy to overlook but produces a jarring inconsistency: native inputs restore correctly on back-forward navigation while your widget silently resets to empty.

**Accessibility half:** `internals.role` sets an *implicit default* role (e.g. `'slider'`), and the full `aria*` reflection suite (`ariaLabel`, `ariaValueNow`, `ariaValueMin`, `ariaValueMax`, `ariaValueText`, etc.) sets corresponding implicit defaults. Critically, these are **defaults an author can override** — if a consumer sets an explicit `aria-label` content attribute on the host, that wins; if they don't, your internals value is used. And `internals.ariaLabel` does *not* appear as an `aria-label` attribute in DevTools — that's intentional, keeping the internal default out of light DOM. Core properties (`role`, `aria-value*`) have solid cross-browser coverage; more esoteric ones (id-ref properties like `ariaActiveDescendantElement`) lag in some engines and silently no-op if unsupported rather than erroring — **always check current MDN compatibility tables before shipping**, this area moves.

`delegatesFocus: true` (an `attachShadow` option) forwards focus automatically from the host to the first focusable element inside the shadow root whenever the host is focused — via click, `.focus()`, or Tab — and makes the host match `:focus`/`:focus-within` for styling. Without it, focus dropped on a non-focusable host area just... drops.

The **labeling gap**: `<label for="rating-widget">` associates correctly with the host by ID (and populates `internals.labels`), but the click-to-focus behavior and the accessible-name computation for whatever's actually focusable *inside* the shadow depend on `delegatesFocus` plus explicitly propagating the label text inward (e.g., via `internals.ariaLabel` read from `internals.labels[0].textContent`). Emerging cross-root ARIA id-ref proposals are landing unevenly as of 2026 — verify before relying on them. Composite widgets built from multiple internal focusable elements (like five star buttons) should implement the **roving tabindex** pattern — one element at a time gets `tabindex="0"`, the rest get `tabindex="-1"`, and Arrow keys move the designation — because `delegatesFocus` only handles focus *entry*, not internal keyboard navigation, and letting Tab visit every internal button individually is wrong for a composite control.

**Common pitfalls:** calling `attachInternals()` more than once (throws) or before `super()`; forgetting `static formAssociated = true` (silent — form half just doesn't exist, no error); passing non-string values to `setFormValue` without stringifying; calling `setValidity` with a flag set but no message; assuming label-click focus works without `delegatesFocus`; confusing `internals.ariaLabel` with a visible `aria-label` DOM attribute; shipping newer ARIA reflection properties without a support check; skipping roving tabindex on composite widgets, leaving Tab navigating every sub-element; skipping `formStateRestoreCallback` entirely.

**Prove it:** Build a form-associated `<rating-input>` that submits with its form, participates in validation (`setValidity`), restores on reset, exposes an ARIA role and label via `ElementInternals`, and is keyboard-focusable — verified by actually submitting a real `<form>` and reading the value via `FormData`.

---

## Level 9 — Expert: Server Rendering with Declarative Shadow DOM

**Concepts in this cluster:** the SSR problem, `<template shadowrootmode>`, hydration ordering, `getHTML({ serializableShadowRoots })`, `setHTMLUnsafe`/`parseHTMLUnsafe`, FOUC avoidance.

**Teaching**

`attachShadow()` is imperative — it requires the JS engine to already be running. In server-rendered HTML, the document arrives as a byte stream with no script executed yet, so historically a shadow root simply could not exist until the JS bundle loaded and ran, producing either a blank hole or a Flash of Unstyled Content (FOUC) — raw, un-encapsulated light-DOM children rendered for one or more frames before the "real" shadow tree appeared. Workarounds (`:not(:defined)` CSS hiding, inlined fallback styles) were hacks leaking implementation detail into markup.

**Declarative Shadow DOM (DSD)** fixes this at the parser level. When the HTML parser encounters a `<template shadowrootmode="open">` (or `"closed"`) as a direct child of an element, it *immediately* — synchronously, during parsing, before layout or paint or any script — (1) creates a shadow root on the parent with the requested mode, (2) moves the template's children into that root, and (3) removes the `<template>` element entirely. By the time the parser closes the host's tag, the shadow root is fully formed, styled, and ready to paint, with zero script execution required.

A trap nearly everyone falls into: **`innerHTML` silently ignores `<template shadowrootmode>`.** Setting `element.innerHTML = '<template shadowrootmode="open">...'` produces an inert `<template>` sitting in the DOM — no shadow root is created — because the DSD parser hook only fires in the main streaming HTML parsing pipeline (including `document.write` and `DOMParser.parseFromString`), deliberately skipped by the dynamic-insertion path (`innerHTML`, `insertAdjacentHTML`) to avoid an accidental security escalation vector. The intended replacement is **`setHTMLUnsafe()`** (on `Element` and `ShadowRoot`), which *does* trigger DSD processing — the "Unsafe" suffix is an honest warning that, like `innerHTML`, it performs zero sanitization; pair it with your own sanitization for untrusted input. `Document.parseHTMLUnsafe()` is the static, full-document equivalent, useful for SSR tooling round-trips.

Going the other direction — serializing a *live* tree that includes shadow roots back to an HTML string — requires two explicit opt-ins: the shadow root must be created `serializable: true` (via `attachShadow({ serializable: true })` or the `shadowrootserializable` attribute on the declarative template), *and* you call `element.getHTML({ serializableShadowRoots: true })`. Without the creation-time opt-in, `getHTML()` silently omits the shadow root even with the option set — components explicitly choose to be serializable, controlling what internal structure they expose.

**Hydration ordering** is the crux of the whole model: when `customElements.define('my-card', MyCard)` eventually runs, the browser upgrades every already-parsed `<my-card>` — but it detects the DSD-created shadow root already exists and does *not* call `attachShadow()` again; the upgrade path just runs your constructor and lifecycle callbacks against the pre-existing tree. **Your constructor must be idempotent with respect to the shadow root** — guard with `if (!this.shadowRoot) { this.attachShadow(...); ... }`, because calling `attachShadow()` unconditionally throws `NotSupportedError` when a DSD root already exists. Nothing is re-rendered and there's no double-render: the server's shadow tree is adopted in place, and `connectedCallback` is the correct place for imperative behavior (event listeners, observers) since `this.shadowRoot` is guaranteed to exist there regardless of which path (DSD or JS) built it.

FOUC avoidance follows directly: because the parser processes the template inline, any styles living *inside* the shadow template apply during the browser's very first render pass. Critical CSS must be inlined in the `<style>` block — a `<link rel="stylesheet">` inside a shadow root triggers a separate fetch and will block (or delay) that shadow tree's render exactly like it would in light DOM, reintroducing the flash you were trying to eliminate. Non-critical styling can move to `adoptedStyleSheets` applied post-hydration in `connectedCallback`.

As of the guide's verification (mid-2026), the core `shadowrootmode` parsing reached Baseline Newly Available in August 2024 (Chrome 111+, Edge 111+, Firefox 123+, Safari 16.4+), with Baseline Widely Available projected around August 2026. The serialization APIs (`getHTML`, `setHTMLUnsafe`, `parseHTMLUnsafe`) landed later and were still stabilizing through 2025–2026 — **always check caniuse.com/declarative-shadow-dom and current MDN pages before shipping**, and be wary of older tutorials describing the pre-standardization `shadowroot` attribute name (obsolete — the correct, standardized name is `shadowrootmode`).

**Common pitfalls:** calling `attachShadow()` unconditionally in the constructor without checking `this.shadowRoot` first (throws once DSD has already created one); using `innerHTML` to inject DSD markup dynamically (silently no-ops — use `setHTMLUnsafe()`); forgetting `shadowrootserializable`/`{ serializable: true }` and wondering why `getHTML()` comes back empty; letting the imperative JS-fallback template drift out of sync with the server-rendered template (keep one shared template/string as source of truth for both paths); including `<link rel="stylesheet">` inside the shadow template for critical styles (reintroduces FOUC via a blocking fetch); using the obsolete `shadowroot` attribute name instead of `shadowrootmode`; trusting outdated blog posts on exact support timelines for the newer serialization APIs specifically.

**Prove it:** Server-render (or hand-author) a component using `<template shadowrootmode="open">` so its shadow tree is present and styled before any JS runs, then hydrate it by defining the element class and confirm there is no visual flash and no double-rendered DOM.

---

## Level 10 — Master: Interop and the Architect's Verdict — When Web Components Win or Lose

**Concepts in this cluster:** the attribute/property/event impedance mismatch, React v19's property/event handling, Vue's near-native support, Angular's schema config, build-vs-buy (Lit/Stencil), design-system longevity vs. ergonomics.

**Teaching**

Every framework talks to DOM elements through the same three channels — attributes, properties, events — and web components require all three, but frameworks historically handled them very differently. **Attributes** are universal but string-only: a rich object, array, or callback cannot travel as an attribute value. **Properties** require live DOM access, meaning any server-string-generating pipeline (classic SSR, static site generators) simply cannot set them at generation time — they only exist post-upgrade, on the client. **Events** carried the deepest historical friction: web components dispatch real `CustomEvent`s that bubble through the actual DOM, while React's pre-19 synthetic event system delegated normalized browser events at the document root and did not natively listen for arbitrary custom event names, forcing a `ref` + manual `addEventListener` workaround in a `useEffect` — real boilerplate that broke React's declarative mental model.

**React 19** (shipped December 2024) is the headline interop change and now passes 100% on the Custom Elements Everywhere benchmark, but the details matter more than the marketing. For *properties*: React 19 checks whether a JSX prop's key already exists as a live property on the DOM instance — if so it assigns it as a property (letting objects/arrays/functions flow declaratively); otherwise it falls back to a string attribute. The catch is an **upgrade-ordering race**: if the custom element upgrades *after* React has already processed props for that render, React will have written a plain attribute and the property setter is never invoked — mitigated in practice by importing your component library at application entry point, before the framework's first render. For *events*: React 19 supports `onMyEvent={handler}` JSX props for custom events, mapping `onMyEvent` to a real `addEventListener('myEvent', handler)` — but the name-casing rule is strict: React maps camelCase JSX props to camelCase event names, dropping the "on" prefix and lower-casing the first letter. If your component dispatches a kebab-case event (`my-custom-event`), no `on` prop will ever match it — establish a team convention of camelCase event names for React compatibility. Two open gaps worth naming and re-verifying at ship time: an SSR hydration issue where custom-element event listeners attached on client-render were missed during hydration (an open React issue as of early 2025), and React's server/client pipeline not correctly parsing `<template shadowrootmode="open">` during hydration, causing mismatches — meaning DSD + React remains an actively-evolving, currently risky combination; check current release notes before depending on it.

**Vue 3** is the most comfortable native pairing. You configure the compiler once — `isCustomElement: (tag) => tag.includes('-')` — telling Vue to skip its own component-resolution attempt for hyphenated tags. From there, `v-bind` uses the JS `in` operator to detect whether a key exists as a DOM property and sets it accordingly (the same heuristic React 19 adopted, but Vue has had it since 3.0), and `v-on`/`@` event bindings attach real DOM listeners supporting both camelCase and kebab-case event names natively — no naming convention required. Vue also offers `defineCustomElement`, compiling a `.vue` single-file component directly into a `CustomElementConstructor` for publishing Vue-authored components as platform-native primitives.

**Angular** requires an explicit schema escape hatch: `CUSTOM_ELEMENTS_SCHEMA` added to a module's or standalone component's `schemas` array tells the template compiler "allow any hyphenated tag without validating it against the component registry." Property binding (`[propertyName]="value"`) and event binding (`(eventName)="handler($event)"`) both work correctly against custom elements once the schema is in place — but the schema disables template type-checking for *all* unknown elements in scope, so a typo in a bound property name compiles cleanly and fails silently at runtime; scope the schema as narrowly as possible and backstop it with integration tests. Angular Elements (`@angular/elements`) is the symmetric authoring path, exporting an Angular component as a standalone web component.

The **Custom Elements Everywhere** benchmark (custom-elements-everywhere.com) is the live, versioned source of truth for framework support — as of 2025, React 19, Vue 3, and Angular all score 100%, meaning the era of "React categorically doesn't support web components" is over. The remaining friction lives in ergonomics and edge cases (casing conventions, upgrade races, SSR/hydration gaps), not in basic pass/fail — always check the live scores, not a cached memory, since frameworks ship releases that change this.

For build-vs-buy: **Lit** (Google, ~5 kB gzipped) wraps the raw platform APIs in a reactive property system and a tagged-template-literal renderer, producing 100% standards-compliant custom elements consumable by any framework — the choice for close-to-the-platform authoring with a large existing ecosystem (Shoelace/Web Awesome, Adobe Spectrum, IBM Carbon are built on it). **Stencil** (Ionic, a compiler rather than a runtime) takes TSX-with-decorators source and compiles to zero-runtime standard web components *plus* automatically-generated framework wrapper packages (React, Vue, Angular) exposing typed, idiomatic APIs — the strongest choice when your primary consumers are multiple framework teams wanting zero-friction DX. Vanilla (no library) suits a small component count where you've already internalized the raw API nuances and want zero runtime dependency.

The actual architectural question is never "can it work" — interop has matured enough that it almost always can — it's **"should it."** Web components buy genuine framework-agnostic reuse and design-system longevity across teams on different stacks and across framework-generation churn, at a real cost: lost framework ergonomics (especially in JSX-heavy workflows), thinner tooling, more manual SSR/hydration/testing work, and a team-education cost around the lifecycle rules from Level 5. The honest verdict depends entirely on whether your reuse surface actually spans multiple frameworks or multi-year technology generations — if it genuinely does (e.g., a design system serving a React SPA, a Next.js marketing site, and a legacy server-rendered admin panel), the interop cost is worth paying, and a framework-only alternative would just recreate the fragmentation problem for the non-JS-framework consumer. If every consumer is and will remain a single framework for the component's realistic lifetime, a framework-native library will be more productive, better typed, and easier to hire for — reaching for web components there is chasing "the future" rather than solving a real constraint.

**Common pitfalls:** assuming React 19's "full support" claim means zero-friction in production (the upgrade race, camelCase-only event matching, and open DSD/hydration issues are real and must be verified against current release notes); setting `CUSTOM_ELEMENTS_SCHEMA` globally in Angular and forgetting it silently disables all unknown-element type-checking app-wide; dispatching kebab-case custom events and expecting React's `on`-prop convention to catch them; trying to pass rich object properties into a web component from a React Server Component context (no live DOM exists there — wrap in a `'use client'` boundary, or design the component to also accept a JSON-encoded attribute fallback); choosing web components purely because they feel more "principled" rather than because multiple real frameworks or a multi-decade lifetime are actually in play; forgetting that slotted light DOM inside a framework component is still styled by the outer document's framework-scoped styles (Vue `<style scoped>`, CSS Modules) — the shadow root was never a total seal over projected content; shipping Stencil-generated framework wrappers without your own integration tests, since generated wrappers can lag behind breaking changes in either Stencil or the target framework.

**Prove it:** Write a one-page decision memo for a concrete scenario (e.g., a design system shared across a React 19 app and a legacy server-rendered PHP/Rails app) that recommends web components or framework components, names the specific interop costs — property binding, event naming, SSR/hydration — and defends the call with reference to the tradeoffs above.

---

## Glossary

**adoptedCallback** — Custom-element lifecycle callback fired when the element moves to a new `Document` (e.g., via `document.adoptNode()`, commonly for iframes). Receives no arguments.

**adoptedStyleSheets** — A writable array property on `ShadowRoot` and `Document` that accepts `CSSStyleSheet` objects built via the Constructable Stylesheets API. The browser parses the sheet once and shares it across every adopter — the performant alternative to duplicating `<style>` tags per instance.

**ARIA reflection** — Setting ARIA roles/states/properties imperatively via JavaScript properties (e.g. `internals.role = "slider"`) rather than exclusively via `aria-*` attributes. Available via `ElementInternals`; lets shadow-encapsulated internals be accessible without exposing implementation detail in light DOM.

**assignedNodes() / assignedElements()** — Methods on `HTMLSlotElement`. `assignedNodes()` returns all currently-assigned nodes including text/comments; `assignedElements()` filters to elements only. Both accept `{ flatten: true }` to resolve through nested slots.

**attachInternals()** — Method on `HTMLElement` returning an `ElementInternals` object, callable once per element (constructor is the typical place). Grants form-participation APIs, ARIA reflection, and (for closed roots) shadow root access.

**attachShadow()** — Method on `Element` creating and attaching a shadow root; returns the `ShadowRoot`. Requires `{ mode: "open" | "closed" }`; optionally `slotAssignment`, `delegatesFocus`, `serializable`.

**attribute reflection / attribute-property mismatch** — The pattern (and its failure mode) of keeping an HTML attribute and a JS property synchronized via getter/setter plus `attributeChangedCallback`.

**attributeChangedCallback(name, oldValue, newValue)** — Fires for attributes listed in `observedAttributes` when added, changed, or removed. Both value args are strings or `null`.

**autonomous custom element** — A custom element extending `HTMLElement` directly with a brand-new hyphenated tag name. Contrast *customized built-in*.

**closed mode / open mode** — `attachShadow` mode options controlling whether `host.shadowRoot` returns the root (`open`) or `null` (`closed`). Style encapsulation, event retargeting, and slot behavior are identical in both — only this one property differs. Closed is not a security boundary.

**composed flag / composedPath()** — `composed` (boolean, default `false` on `CustomEvent`) controls whether an event crosses shadow boundaries as it bubbles. `composedPath()` returns the full traversal list from origin to `window`, revealing the true origin even when `event.target` has been retargeted; returns empty for closed-root origins viewed from outside.

**Constructable Stylesheets** — API for creating `CSSStyleSheet` objects in JS (`new CSSStyleSheet()`, `.replaceSync()`/`.replace()`) without a `<style>`/`<link>` tag; shareable across roots via `adoptedStyleSheets`.

**connectedCallback() / disconnectedCallback()** — Lifecycle callbacks firing on insertion into (and removal from) a connected document. Re-entrant — can fire multiple times per element; pair setup/teardown carefully.

**CSS custom properties (CSS variables)** — Properties prefixed `--`, always inherited per spec, crossing shadow boundaries by inheritance — the primary web-component theming mechanism.

**custom element / customElements.define() / customElements.whenDefined() / customElements.upgrade()** — The registration API (`CustomElementRegistry`) binding tag names to classes, the Promise-returning readiness check, and the imperative subtree-upgrade trigger.

**Custom Elements Everywhere** — Rob Dodson's live test-suite/dashboard tracking framework interop (property passing, event forwarding, refs) across React, Vue, Angular, etc.

**CUSTOM_ELEMENTS_SCHEMA** — Angular schema token suppressing "unknown element" template errors for hyphenated tags; disables type-checking for all such elements in scope.

**customized built-in** — A custom element extending a specific built-in class (e.g. `HTMLButtonElement`), used via `is="..."`. Not supported in Safari; avoid for production cross-browser work.

**declarative shadow DOM (DSD) / shadowrootmode** — Declaring a shadow root directly in HTML via `<template shadowrootmode="open|closed">`, parsed and promoted by the HTML parser with no script required. `shadowrootmode` is the standardized attribute name (the earlier `shadowroot` is obsolete).

**default slot / named slot** — An unnamed `<slot>` (at most one per root) receiving unslotted children; a `<slot name="x">` receiving children with matching `slot="x"`.

**delegatesFocus** — `attachShadow` option auto-forwarding focus from host to the first focusable shadow-internal element on host focus; also affects `:focus-within` on the host.

**DOM encapsulation / style encapsulation / encapsulation** — The umbrella property: internal nodes hidden from external DOM queries (DOM encapsulation) and internal/external styles mutually blocked from crossing (style encapsulation), together forming overall shadow DOM encapsulation.

**element upgrade / upgrade candidate** — The retroactive process by which a pre-existing, behavior-less DOM node matching an undefined custom element name gets its class applied once `customElements.define()` runs; order is constructor → `attributeChangedCallback` (for existing attrs) → `connectedCallback`.

**ElementInternals** — Object from `attachInternals()` bridging a custom element to form-participation APIs (`setFormValue`, `setValidity`) and ARIA reflection.

**event retargeting** — The mechanism rewriting `event.target` to the shadow host as an event crosses a boundary, hiding internal structure from external listeners.

**exportparts** — HTML attribute re-exporting nested-component part names upward as comma-separated `inner:outer` mappings so ancestors can reach them with `::part()`.

**flattened tree** — The browser's internal rendering-only merge of shadow tree + slotted light DOM content; not a real, queryable DOM structure.

**FOUC (Flash of Unstyled Content)** — Content briefly visible unstyled before shadow-tree styles apply; DSD eliminates it for server-rendered components with inline critical CSS.

**form-associated custom element / formAssociated** — A custom element opting into form participation via `static formAssociated = true` plus `attachInternals()`; gains `setFormValue`, `setValidity`, and form lifecycle callbacks.

**formResetCallback() / formStateRestoreCallback() / formDisabledCallback() / formAssociatedCallback()** — The four form lifecycle callbacks for association change, reset, state restoration (back-forward/autocomplete), and disabled-state change, respectively.

**getHTML({ serializableShadowRoots })** — Serializes an element/root to an HTML string, including shadow roots opted-in via `serializable: true` (or `shadowrootserializable`).

**hydration** — Attaching JS behavior to already-rendered (server or DSD) markup; with DSD, hydration adopts the existing shadow tree rather than rebuilding it.

**imperative slot assignment / slotAssignment: "manual" / slot.assign()** — The opt-in mode (mutually exclusive with declarative `slot`-attribute assignment) where you programmatically control slot contents via `slot.assign(...nodes)`.

**lifecycle callbacks** — The full named-method set the browser calls on a custom element class at defined life points, including the newer `connectedMoveCallback()` for `Element.moveBefore()`.

**light DOM** — The host element's ordinary, author-supplied children, owned by the outer document; a component's public content API, as opposed to its private shadow-DOM implementation.

**Lit** — Google's ~5 kB web-components authoring library adding reactive properties and templating over the raw platform APIs; output is standards-compliant custom elements.

**observedAttributes** — Static getter listing attribute names that trigger `attributeChangedCallback`; unlisted attribute changes are silently ignored.

**part attribute / ::part() / directly assigned node** — `part="name"` opts a shadow-internal element into the `::part(name)` external styling API; `::part()` cannot descend past the named element. A "directly assigned node" is an immediate host child placed into a slot (the only thing `::slotted()` can reach).

**property reflection** — The property-to-attribute-sync half of the attribute/property reflection pattern, essential for CSS attribute selectors, serialization, and SSR correctness.

**serializableShadowRoots / shadowrootserializable / serializable** — The opt-in flag (creation-time attribute/option and serialization-time `getHTML` option) controlling whether a shadow root is included in serialized HTML output.

**setFormValue() / setValidity()** — `ElementInternals` methods setting the form submission value and the constraint-validation state, respectively.

**setHTMLUnsafe() / Document.parseHTMLUnsafe()** — The DSD-aware replacements for `innerHTML`/string-parsing that *do* trigger declarative shadow root promotion; perform no sanitization ("Unsafe" is an honest label).

**shadow DOM / shadow host / shadow root / shadow tree / shadow boundary** — The overall mechanism; the element a shadow tree attaches to; the `ShadowRoot` object (root node of the tree); the encapsulated subtree itself; and the enforced line between the tree and the outer document, respectively.

**slot / slot fallback content / slotchange / assignedSlot** — The `<slot>` placeholder element; content rendered only when nothing is assigned; the event fired when a slot's assignment set changes; and the reverse lookup from a light-DOM node to its current slot.

**Stencil** — Ionic's TSX-based web-component *compiler* (not a runtime) that emits zero-runtime standard custom elements plus auto-generated React/Vue/Angular wrapper packages.

**style encapsulation** — See *encapsulation*; specifically the CSS-selector-blocking half, with inheritance and `::part()`/custom properties as the deliberate exceptions.

**template element** — `<template>`; inert, parsed-but-unrendered markup living in a `DocumentFragment`, cloned via `cloneNode(true)` for reuse; repurposed by DSD via the `shadowrootmode` attribute.

**:host / :host() / :host-context()** — Pseudo-classes for styling the shadow host from inside its own stylesheet: unconditionally, conditionally on the host matching a selector, and conditionally on an outer-document ancestor matching a selector (uneven support), respectively.

**::slotted()** — Pseudo-element for styling directly-assigned slotted light-DOM children from inside the shadow tree; cannot reach descendants; loses specificity ties to equivalent outer-document rules.

**/deep/ and ::shadow** — Removed, dead CSS combinators that once pierced shadow boundaries; unsupported in all current browsers, must not be used.

---

*Consolidated from a ten-lesson ladder last verified against MDN, web.dev, and caniuse.com in June 2026. Several APIs referenced here — Declarative Shadow DOM's exact Baseline status, `ElementInternals` ARIA reflection coverage, `setHTMLUnsafe`/`parseHTMLUnsafe` availability, and React/Angular's open web-component interop issues — are actively moving targets. Always confirm current support against MDN and caniuse before shipping production code that depends on them.*
