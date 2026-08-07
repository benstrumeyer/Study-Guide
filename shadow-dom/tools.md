# Shadow DOM: Tools

> The staff engineer's instrument panel for encapsulated components — what to reach for when a shadow boundary is hiding the truth from you.

Shadow DOM is a domain where your normal instincts lie to you. The DOM you see in a `console.log` is not the DOM the renderer painted. The `event.target` you read is not the node that was clicked. The stylesheet you edited is not the stylesheet that applied. Every tool below exists to close one of those gaps between what you believe and what the browser actually did. Learn them before you need them, because the moment a component misbehaves in production is exactly the moment you have no patience left to learn a new inspector panel.

If any term here is unfamiliar, climb the [concepts ladder](./concepts.md) first — this doc assumes you already know what a shadow root, a slot, and a flattened tree are.

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| DevTools Elements panel (with user-agent shadow DOM shown) | "What does the real tree look like, and where are the shadow boundaries?" | First move on any "why doesn't this render / style / nest right" bug |
| `host.shadowRoot` from the console | "Can I reach inside this component, and is it open or closed?" | Confirming mode, poking at internal state during triage |
| `slot.assignedNodes()` / `assignedElements()` | "What light-DOM content is actually projected into this slot right now?" | Slot content appears empty, duplicated, or in the wrong slot |
| `event.composedPath()` | "What was the real originating node before retargeting rewrote `target`?" | Any event that fires on the wrong element or seems to vanish |
| DevTools Styles pane + Computed tab | "Which rule won, and did it inherit through the boundary or get blocked?" | Style leaks, missing styles, custom-property theming failures |
| `customElements.get()` / `whenDefined()` | "Is this element defined yet, and did it upgrade?" | Blank custom elements, timing/ordering bugs, race with script load |
| `adoptedStyleSheets` (read it in the console) | "Which constructed stylesheets are attached to this root?" | Style-sharing library bugs, styles present in one instance but not another |
| `getHTML({ serializableShadowRoots: true })` | "What does this component serialize to, shadow tree included?" | SSR / Declarative Shadow DOM output mismatches |
| Accessibility tree inspector | "What does a screen reader actually see across the boundary?" | Labeling, role, and focus bugs in form-associated elements |

## Core tools, deeply

### DevTools Elements panel

**What it is.** The rendered-tree inspector, but with one setting flipped: turn on "Show user agent shadow DOM" in DevTools settings. Now every `#shadow-root` marker becomes visible — both the browser's own (on native `<input>`, `<video>`, and friends) and yours.

**How a staff engineer actually uses it.** Not to "look at the HTML" — to reconcile three trees that beginners assume are one. The **light DOM** (what you authored), the **shadow tree** (what lives under the root), and the **flattened tree** (what the renderer composed for layout and paint, with slotted nodes shown in their projected position). When a slotted node renders in the wrong place, you are looking at a disagreement between the real tree and the flattened tree, and the Elements panel is the only place you can see both the `<slot>` placeholder and the light-DOM node it pulled in. You hover the `<slot>` and DevTools shows you what it reveals; you hover the slotted node and it shows where it truly lives.

**Power move.** Expand the user-agent shadow DOM of a native control that already does what you're building — a `<input type="range">`, a `<details>`, a `<select>`. The platform authors solved slotting, part-styling, and focus delegation years ago, and their internal structure is a free reference implementation sitting in your inspector.

**Blind spot.** It shows you structure, not timing. It cannot tell you that the tree was empty for 200ms before your `connectedCallback` populated it, or that an element upgraded late. For "it's right now but was wrong a moment ago," the Elements panel is useless — go to the console and the lifecycle callbacks.

### The console as a shadow probe

**What it is.** The live JavaScript prompt, used to interrogate roots, slots, and registration state directly.

**How a staff engineer actually uses it.** You select an element in Elements, it becomes `$0` in the console, and now you interrogate it: `$0.shadowRoot` tells you instantly whether the root is open (you get the `ShadowRoot`) or closed (you get `null`). From an open root you read `$0.shadowRoot.adoptedStyleSheets` to see which constructed stylesheets are attached — the single most common cause of "styled here, unstyled there" is one instance missing a shared sheet. You grab a `<slot>` and call `assignedElements()` to see exactly what it projected, which settles every "the slot looks empty but I put content in it" argument (usually the `slot=` name doesn't match, or the content is a text node the named slot won't accept).

**Power move.** When an event is behaving strangely, add a listener that logs `event.composedPath()` and compare index `[0]` (the true originating node) against `event.target` (the retargeted host). That two-line diff makes retargeting visible instead of theoretical, and it instantly tells you whether an event even crossed the boundary — if the path stops at the host, the event wasn't `composed`.

**Blind spot.** A **closed** root refuses you: `shadowRoot` is `null` and you cannot reach the internals from outside. Closed mode is not real security, but it is a real inconvenience during debugging — you'll have to instrument from inside the component's own code, because the console can't pierce it.

### DevTools Styles and Computed panes

**What it is.** The cascade inspector — the Styles pane shows matched rules in priority order; the Computed tab shows the final resolved value and, crucially, where it came from.

**How a staff engineer actually uses it.** The whole mental model of Shadow DOM CSS is "selectors are blocked at the boundary, inheritance and custom properties pass through." The Computed tab is where you confirm which mechanism is in play. A property that appears with no matching selector but a real value got there by **inheritance** (think `color`, `font-family`, `line-height`) — that's expected and by design. A custom property like `--card-accent` resolving to a value set outside the component proves your theming contract is wired correctly. When a `::part()` rule from the outer page reaches an internal element, the Styles pane shows it matching against the `part=` attribute — that's your public styling API working.

**Power move.** When outer CSS "should" be styling a slotted node but isn't, remember slotted content lives in **light DOM** and is styled by the outer page, while `::slotted()` from inside reaches only the direct top-level projected nodes, never their descendants. Select the descendant, look at Computed, and you'll see the `::slotted()` rule simply isn't in the matched list — that's not a bug, that's the spec, and the Computed pane is how you prove it to a skeptical teammate in ten seconds.

**Blind spot.** It shows you the winning rule but not the historical race. If a stylesheet was adopted late — after first paint — you get a flash of unstyled content that the Styles pane, inspected after the fact, will never reveal. Reproduce those with a throttled reload and your eyes, or with the Performance panel, not the static Styles view.

### The custom-elements registry (`customElements`)

**What it is.** The global registry that maps hyphenated tag names to classes. Your console handles are `customElements.get('my-el')` (returns the class or `undefined`) and `customElements.whenDefined('my-el')` (a promise that resolves when it's registered).

**How a staff engineer actually uses it.** A blank custom element on the page is almost always an upgrade problem, and the registry is where you diagnose it. `customElements.get('my-el')` returning `undefined` means the defining script never ran (or ran after a parse error) — the element is sitting in the DOM as an inert unknown tag. If it *is* defined but still blank, the bug moved into the element's own lifecycle. This tool cleanly splits "never registered" from "registered but broken," which is the single most useful fork in custom-element debugging.

**Power move.** Wrap risky init in `customElements.whenDefined('my-el').then(...)` during triage to prove an ordering hypothesis without touching the load sequence — if the code runs once you await definition, you've confirmed a race between markup and script.

**Blind spot.** The registry knows *whether* a class is defined; it knows nothing about whether `connectedCallback` threw, whether `observedAttributes` is missing the attribute you're changing, or whether the constructor illegally touched children. Registration is necessary, not sufficient — once it says "defined," move your attention into the lifecycle callbacks.

### The accessibility tree inspector

**What it is.** The DevTools view that renders the computed accessibility tree — roles, names, and states — as assistive tech would consume it, independent of the visual DOM.

**How a staff engineer actually uses it.** Shadow boundaries quietly break two a11y assumptions. First, `<label for="...">` does **not** pierce a shadow boundary, so a shadow-internal input can look labeled while the a11y tree shows no accessible name. Second, form-associated elements express their semantics through `ElementInternals` (role, ARIA properties) rather than reflected attributes, so the DOM inspector shows nothing while the a11y tree shows everything. You check the a11y tree precisely because the visual DOM is the wrong place to look for these.

**Power move.** For any component you ship, inspect its node in the a11y tree *before* you consider it done — confirm the role and accessible name are actually present, not merely intended. This catches the "looks fine, announces nothing" class of bug that visual testing structurally cannot.

**Blind spot.** Engine support for ARIA reflection on `ElementInternals` is uneven and still moving, so the a11y tree in one browser is not proof for another. Treat it as per-engine evidence and verify across engines before trusting it.

## Choosing under pressure

**"The component renders nothing / renders blank."** Start at the registry, not the styles. Console: `customElements.get('the-tag')`. `undefined` means a registration/ordering problem — chase the script load. Defined means the lifecycle is throwing — set a breakpoint in `connectedCallback` and the constructor. Only after the tree exists do you worry about CSS.

**"Slotted content is missing, doubled, or in the wrong place."** Open the Elements panel with user-agent shadow DOM shown so you can see the `<slot>` and the light-DOM nodes at once, then in the console call `assignedElements()` on the slot. Ninety percent of the time the `slot=` name doesn't match a `<slot name>` or you're feeding a bare text node to a named slot.

**"A style is leaking in, or my style won't apply."** Go straight to the Computed tab and ask which mechanism is at play. Blocked selector, or inheriting property, or custom property, or `::part`/`::slotted` — the Computed pane names it. Don't theorize about the boundary; read which rule actually matched.

**"An event fires on the wrong element or doesn't reach my listener."** One line: log `event.composedPath()` and compare `[0]` to `event.target`. If the path stops at the host, the event wasn't `composed` and never crossed — dispatch a `CustomEvent` with `{ bubbles: true, composed: true }` instead. If the path crosses but `target` is the host, that's normal retargeting, and you should read `composedPath()[0]` for the real source.

## Setup that pays rent

The incident is not the time to add instrumentation. Configure these before you ship, so the tools above have something to work with when you're under pressure.

- **Default to `open` shadow roots unless you have a concrete reason not to.** Closed mode buys you almost no real protection ("security theater," as the concepts guide puts it) and costs you every console-based debugging move on this page. Reach for `closed` only when you genuinely need to stop unrelated scripts from poking a root — and know you're trading away your own future triage speed.

- **Adopt shared stylesheets via `adoptedStyleSheets`, and adopt them the same way everywhere.** A library that constructs one `CSSStyleSheet` and assigns it to every root pays the parse cost once and, just as importantly, gives you a single place to inspect. The "styled here, unstyled there" bug becomes trivial when every instance is supposed to reference the identical sheet object.

- **Give every restylable internal a `part=` name from day one, and document them.** Parts are your public styling contract; adding one later is an API change consumers may already be working around with hacks. Decide the small, deliberate set of hooks up front and forward nested ones with `exportparts` so the contract survives composition.

- **Dispatch every public event as a `CustomEvent` with `bubbles` and `composed` set, carrying a `detail` payload.** Retrofitting composed-ness onto an event after listeners exist is a breaking change. Design the event API to cross the boundary deliberately, so `composedPath()` debugging later shows a clean, intentional path.

- **Wire ARIA identity through `ElementInternals` for anything form- or control-like, and check it in the a11y tree as part of "done."** The accessible name and role are invisible in the visual DOM; if you don't assert them at build time you will discover their absence from a bug report, which is the worst possible inspector.

- **If you server-render, decide your Declarative Shadow DOM story before the first component ships.** Whether roots are `serializable`, whether you emit `<template shadowrootmode>`, and how you hydrate are architecture decisions, not debugging decisions. Getting them wrong shows up as flash-of-unstyled-content and double-rendered DOM under load — symptoms that are miserable to diagnose after the fact and trivial to design around beforehand.

## See also

- [Concepts ladder](./concepts.md) — the ten-rung climb these tools operate on.
- [Debugging at staff level](./debug.md) — the playbook that puts these instruments into an ordered triage sequence.
- [Dictionary](./dictionary.md) — precise definitions for every term used here.
