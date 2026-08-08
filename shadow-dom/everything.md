Shadow Dom. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/high-level-lesson.md)
5. [What And Why Encapsulation](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/lessons/L01-what-and-why-encapsulation.md)
6. [Attach Shadow Roots Open Closed](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/lessons/L02-attach-shadow-roots-open-closed.md)
7. [Style Dom Encapsulation](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/lessons/L03-style-dom-encapsulation.md)
8. [Slots And Composition](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/lessons/L04-slots-and-composition.md)
9. [Custom Elements Lifecycle](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/lessons/L05-custom-elements-lifecycle.md)
10. [Event Model Retargeting Composed](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/lessons/L06-event-model-retargeting-composed.md)
11. [Styling Contract Part Slotted Vars](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/lessons/L07-styling-contract-part-slotted-vars.md)
12. [Forms Accessibility Internals](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/lessons/L08-forms-accessibility-internals.md)
13. [Ssr Declarative Shadow Dom](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/lessons/L09-ssr-declarative-shadow-dom.md)
14. [Framework Interop And Tradeoffs](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/lessons/L10-framework-interop-and-tradeoffs.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/shadow-dom/dictionary.md)


Part 1. Index.

Shadow DOM, Encapsulated Components.
From "I attached a shadow root" to "I build and ship encapsulated web components."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what and why encapsulation
L02: attach shadow roots open closed
L03: style dom encapsulation
L04: slots and composition
L05: custom elements lifecycle
L06: event model retargeting composed
L07: styling contract part slotted vars
L08: forms accessibility internals
L09: ssr declarative shadow dom
L10: framework interop and tradeoffs


Part 2. Rubric.

Shadow DOM and Web Components, Self Assessment Rubric.

Rate yourself by what you can do on demand, without looking it up. Not what you've read once, not what you could figure out, what you can reach for and use today. Be honest: the rungs are narrow by design so a single confident rung is more useful than a fuzzy three rung range.

Verified against MDN Web Docs, web.dev, and caniuse as of June 2026. Browser support specifics (especially ElementInternals ARIA reflection and Declarative Shadow DOM baseline dates) shift, always confirm current figures in primary docs before making compatibility decisions.


Part 3. Concepts.

Shadow DOM and Web Components, Concepts Ladder.

Shadow DOM and Web Components solve a problem that grows more painful the longer you ignore it: the global nature of HTML, CSS, and JavaScript means any sufficiently large codebase is a collision waiting to happen. A style rule in one file clobbers a class in another; a generic appears in three places; a reusable widget bleeds its layout rules into the page around it. The Web Components suite, three independent but composable specs, gives you a platform native answer: encapsulated DOM trees, autonomous elements with lifecycle hooks, and declarative templates. This ladder climbs from the problem statement to the architect's decision memo.

Rung 1, Beginner The Walled Garden: Why Shadow DOM Exists.

Cluster: The problem space, global CSS leakage, DOM collisions, and the dream of reusable widgets.

You have already met the Shadow DOM without knowing it. Open Chrome DevTools, enable "Show user agent shadow DOM" in settings, then inspect a native. You will see a boundary marker, and inside it the track, fill, and thumb elements that your page CSS cannot touch. That is the fundamental promise: a subtree of DOM that is visually rendered in place but logically isolated. The browser has been using this trick for its own controls for years; Web Components give you the same mechanism for your own code. The broader Web Components umbrella comprises three independent specifications, Custom Elements (autonomous HTML elements), Shadow DOM (encapsulated subtrees), and HTML Templates, and you can use each one without the others, or compose all three.

Handle: Open any browser's DevTools, toggle "show user agent shadow DOM," and narrate out loud what's inside a native, naming the shadow boundary, the host element, and why your page CSS cannot reach the thumb.

Rung 2, Beginner Attaching a Shadow Root: open vs. closed.

Cluster, the returned ShadowRoot, and the host/root/tree vocabulary.

You attach a shadow root to any element by calling, which returns a ShadowRoot object. That root is the new parent for everything you place inside the shadow tree. The "host" is the element in the regular (light) DOM that owns the shadow root; the "shadow tree" is the isolated subtree hanging from it. The mode option has exactly two values: means external scripts can reach the root via host.shadowRoot; makes host.shadowRoot return null. Closed mode is widely described as "security theater" rather than a real barrier, determined code can still intercept the root before you close it, and DevTools will still show the tree, but it is useful for preventing accidental poking by unrelated scripts. Once you have the root, you write to it exactly like any DOM node: set innerHTML, append children, or attach a element, and you will immediately see that styles inside do not leak out and styles outside do not reach in.

Handle: Hand write a script that attaches an open shadow root to a plain, injects a styled tree, then proves encapsulation both directions: page CSS fails to reach inside, and the inside fails to leak out. Flip to and show host.shadowRoot is now null.

Rung 3, Novice What the Boundary Blocks (and What Leaks Through).

Cluster: Scoped selectors, inherited CSS properties, CSS custom properties, and adoptedStyleSheets.

The shadow boundary blocks CSS selectors from crossing in either direction, a class rule in the page cannot match an element inside, and a rule inside cannot match elements outside. But CSS inheritance still works: properties like color, and inherit straight through the boundary because they travel via the cascade's inheritance mechanism, not via selector matching. CSS custom properties (variables) also cross the boundary by inheritance, which makes them the standard contract for theming components from the outside. To style the host element itself from within the shadow tree, use (bare host) or (host matching a condition). The element is a parsing primitive: its content is parsed but not rendered or executed until you clone it into a live tree. adoptedStyleSheets (the Constructable Stylesheets API, widely available since early 2023) lets you create a single CSSStyleSheet object in JavaScript and assign the same parsed object to many shadow roots, so a component library with hundreds of instances pays the parsing cost once.

Handle: Build a card component whose internal styles are fully scoped, but which still inherits the page's font and a custom property from outside, demonstrating the difference between "blocked" and "inherited" across the boundary, and share its stylesheet via adoptedStyleSheets.

Rung 4, Novice Slots: Projecting Light DOM Into the Shadow.

Cluster: Default and named, fallback content, slot attribute, flattened vs. real tree, slotchange, assignedNodes, imperative slot assignment.

Slots are the mechanism by which a shadow component can display content supplied by its caller without that content actually moving into the shadow tree. A element inside the shadow acts as a placeholder; light DOM children of the host that carry the matching attribute are rendered there, but they remain in the light DOM. This distinction matters: the real DOM tree is unchanged; only the flattened tree (what the renderer uses for layout and paint) shows the slotted content in place. Unnamed slots receive any light DOM children without an explicit slot attribute. You can provide fallback content inside a tag that renders only when nothing is assigned. Listen for slotchange events to react when assigned content changes, and call or to introspect what is currently projected. Crucially, slotted nodes are styled by the outer page's CSS, not by the component's internal styles, because they still live in light DOM.

Handle: Build a with a named header slot, a default body slot, and fallback text, then open DevTools and articulate which nodes live in light DOM vs. shadow DOM, and wire a slotchange handler that logs assignedElements.

Rung 5, Intermediate Custom Elements and Their Lifecycle.

Cluster, customElements.define, lifecycle callbacks, attribute/property reflection, upgrade timing.

An autonomous custom element is a class that extends HTMLElement, registered with. The tag name must contain at least one hyphen, this is how the parser distinguishes custom elements from unknown HTML and from future built ins. There is also a "customized built in" variant  that piggybacks on existing elements, but Safari never implemented this form and the Chrome team later expressed doubts too, check current browser support before betting on it. The lifecycle callbacks are: constructor (run when the element is created, before it is connected; do minimal setup here, do not read attributes or children); connectedCallback (element inserted into document); disconnectedCallback (element removed; clean up event listeners and timers here); adoptedCallback (moved to a different document); and (called for attributes listed in the static observedAttributes array). Attributes are strings; the property/attribute reflection pattern involves writing getters/setters that call getAttribute/setAttribute so both interfaces stay in sync. If a custom element's tag appears in HTML before the script defining it loads, the element upgrades when define is called, returns a promise you can await.

Handle: Ship a self contained element that reflects attributes to properties and back, reacts to attributeChangedCallback, cleans up listeners in disconnectedCallback, and survives being defined after it already appears in the HTML (upgrade path).

Rung 6, Intermediate Events Across the Boundary: Retargeting and composed.

Cluster: Event bubbling through shadow trees, retargeting, composedPath, the composed flag, CustomEvent, focus quirks.

When a DOM event bubbles out of a shadow tree, the browser retargets it: event.target is rewritten to point at the host element so that listeners outside the component cannot see internal implementation details. If you need the real originating node, call, which returns the full path through shadow roots (only accessible from within the same scope as the root). Not all events cross the boundary by default, whether an event escapes depends on its composed property. Most user input events (click, keydown, focus, input) are composed and cross naturally; some events like load and change on certain elements are not. When you design a component's public event API, dispatch your own CustomEvent with so listeners on parent elements and on document receive it. Focus events have additional quirks: focus and blur are not composed, but focusin and focusout are; in the attachShadow options call can affect how focus moves into the shadow root.

Handle: Add a CustomEvent to a component that fires with bubbles and composed so a listener on document catches it, then prove retargeting by logging event.target (the host) vs. (the real internal node).

Rung 7, Advanced The Public Styling Contract, and Custom Properties.

Cluster: Designing a deliberate theming API, CSS custom properties as tokens, exportparts, limits, the death of.

Encapsulation means you control what external authors can restyle. The three tools for this are: CSS custom properties (inherited through the boundary, no special declaration needed, just use them and document them), which lets external CSS reach a named internal element if that element has a attribute; and, which lets internal CSS style projected children, but only their direct top level nodes, not any descendants. The exportparts HTML attribute on a nested component lets its parent re export those part names further up the tree  so consumers can style deeply nested parts without piercing internals. The older combinator and the (or ) combinator are removed from all major browsers and must not be used. The design decision is a real tradeoff: exposing many hooks gives consumers flexibility but commits you to their stability; few hooks keep the API surface tight but may frustrate theming needs. Custom properties are the lightest weight contract because any internal element can consume them without you declaring a specific hook for each consumer target.

Handle: Take an existing component and design a documented styling API: theme tokens via custom properties, two named hooks, exportparts forwarding for a nested child, and styling, then write the consumer CSS that themes it without ever piercing private internals.

Rung 8, Advanced Forms and Accessibility: ElementInternals and the a11y Gotchas.

Cluster: Form associated custom elements, attachInternals, setFormValue, validity, form callbacks, ARIA reflection, delegatesFocus, engine gaps.

A bare custom element is invisible to: it does not submit a value, does not participate in constraint validation, and does not appear in form.elements. Form associated custom elements fix this. Add to your class and call in the constructor to receive an ElementInternals object. That object provides to control what the form submits, to drive the browser's built in validation UI, and form lifecycle callbacks: formResetCallback, formStateRestoreCallback (for autofill). For accessibility, ElementInternals also exposes ARIA reflection: you can set and to define the element's semantic identity without polluting its reflected attributes. However, engine support is uneven, check current MDN compatibility tables before relying on specific ARIA reflection properties in all browsers. A separate problem is labeling: does not pierce shadow boundaries, so a shadow internal input is not labeled by an external label element. The recommended approaches are in attachShadow plus setting internals.ariaLabelledByElements, but verify the current baseline before shipping.

Handle: Build a form associated that submits with its form, participates in validation (setValidity), restores on reset, exposes an ARIA role and label via ElementInternals, and is keyboard focusable, verified by actually submitting a real and reading the value via FormData.

Rung 9, Expert Server Rendering with Declarative Shadow DOM.

Cluster: The SSR problem, hydration, setHTMLUnsafe/parseHTMLUnsafe, FOUC avoidance.

Shadow roots created by JavaScript cannot exist until JavaScript runs, which means server rendered components either shipped with no shadow content (and flashed unstyled on load) or shipped double HTML and swapped it on hydration. Declarative Shadow DOM solves this: a (or ) element inside a host is recognized by the HTML parser and immediately promoted into a real shadow root, no script needed. As of the research for this guide, shadowrootmode is supported in Chrome 111+, Edge 111+, Firefox 123+, and Safari 16.4+, with Baseline Widely Available status expected around August 2026, verify the current baseline before assuming universal support in production. To serialize a component tree that includes shadow roots (for SSR output), call, which requires the shadow root to have been created with in attachShadow. To parse server rendered HTML that contains as a string, use, note that innerHTML parsing does not upgrade declarative shadow root templates; only the main parser and parseHTMLUnsafe do. setHTMLUnsafe and parseHTMLUnsafe reached cross browser availability around September 2025; confirm the current state before shipping.

Handle: Server render (or hand author) a component using so its shadow tree is present and styled before any JS runs, then hydrate it by defining the element class and confirm there is no visual flash and no double rendered DOM.

Rung 10, Master Interop and the Architect's Verdict: When Web Components Win or Lose.

Cluster: React v19 property/event handling, Vue's near native support, Angular's schema config, the impedance mismatch, build vs buy (Lit/Stencil), design system longevity vs. ergonomics.

React v19 (shipped December 2024) added first class custom element support and now passes all tests on the Custom Elements Everywhere scorecard. Its runtime heuristic assigns a prop as a property if the property already exists on the element instance; otherwise it falls back to a string attribute. For events, React registers a native listener for any prop whose name starts with on, supporting lowercase, camelCase, and kebab case event names. Vue has long treated custom elements nearly like native HTML with explicit config to skip framework component resolution. Angular requires CUSTOM ELEMENTS SCHEMA or NO ERRORS SCHEMA in modules that use custom elements. The general impedance mismatch, frameworks communicate via JavaScript objects and closures, custom elements communicate via strings (attributes) and DOM events, is now largely managed, but not zero cost: SSR hydration requires Declarative Shadow DOM in the framework's render path, and synthetic event systems (older React patterns) will miss DOM dispatched events unless you are on React 19+. The real architectural question is not "can it work" but "should it": web components offer genuine framework agnostic reuse and design system longevity across teams with different stacks, at the cost of lost framework ergonomics, thinner tooling, and more manual work for SSR, testing, and DevTools integration. Libraries like Lit (Google) and Stencil (Ionic) absorb much of that friction. The honest verdict depends on whether the reuse surface actually spans multiple frameworks or tech generations, if it does, the interop cost is worth paying; if it does not, a framework native component library is almost always the lower friction choice.

Handle: Write a one page decision memo for a concrete scenario (for example, a design system shared across a React 19 app and a legacy server rendered PHP app) that recommends web components or framework components, names the specific interop costs, property binding, event naming, SSR/hydration, and defends the call with reference to the tradeoffs above.

Last verified: June 2026. APIs in rungs 8 and 9 (ARIA reflection on ElementInternals, Declarative Shadow DOM Baseline status, setHTMLUnsafe/parseHTMLUnsafe availability) are still moving, confirm against MDN and caniuse.com before shipping production code that depends on them.


Part 4. High Level Lesson.

Shadow DOM and Web Components: The Complete Ten Level Course.

Shadow DOM and Web Components solve a problem that gets worse the longer you ignore it: HTML, CSS, and JavaScript are all global by default. A style rule in one file clobbers a class in another; a generic collides across components; a reusable widget bleeds its layout into the page around it. The Web Components platform gives you a native answer, three independent but composable specs: Custom Elements (new autonomous HTML tags with lifecycle hooks), Shadow DOM (encapsulated, private DOM subtrees), and HTML Templates ( and, inert markup and composition holes). You can use any one without the others, but the idiomatic component uses all three together.

By the end of Level 10 you will be able to: explain and demonstrate why the encapsulation boundary exists; attach and reason about open/closed shadow roots; know precisely what CSS crosses the boundary and what doesn't; compose components with slots; build a fully lifecycle correct custom element that survives upgrade timing; design a clean public event contract across the shadow boundary; design a deliberate CSS styling API instead of leaking internals; make a custom element a first class form participant with accessible semantics; server render components with zero flash using Declarative Shadow DOM; and make the senior level call on when web components are the right architecture versus when a framework native component wins.

How to use this lesson: Read it top to bottom once for the full arc, then use it as a live reference during voice Q&A, ask to go deeper on any rung, or ask "what's the difference between X and Y" for any two concepts. Everything you need is self contained here; no other file is required.

The 10 Level Map.

Level 1, Beginner: The Walled Garden, Why Shadow DOM Exists.

Concepts in this cluster: global CSS leakage, DOM/ID collisions, light DOM vs. shadow DOM, native browser controls' hidden shadow trees, the three independent Web Components specs.

Teaching

CSS is global by design: every stylesheet loaded on a page, yours, a library's, a third party embed's, competes in one cascade, evaluated against every element. This produces two everyday bug classes. Leakage outward: you scope a tooltip with; six months later someone else adds an unrelated rule, and now both rules fight over the same elements, nobody did anything wrong in isolation, the platform simply has no wall between them. Leakage inward: you embed a third party widget whose buttons use class; your app's override reaches inside the widget and breaks it, even though the widget author never touched your code. Naming conventions like BEM or SMACSS are social contracts that reduce collisions, they are not enforced boundaries, and they can't fix inward leakage because the widget author has no way to know what convention any given adopter follows. ID collisions compound this: HTML requires document unique IDs, but the browser does not enforce it, document.getElementById silently returns only the first match, a constant source of subtle bugs in large apps assembled from many components' worth of markup.

Shadow DOM is the platform's answer: a mechanism that seals a subtree of DOM so that (1) CSS selectors do not cross inward, outer rules cannot match inside; (2) CSS does not leak outward, inner rules cannot match outside; (3) document.querySelector stops at the boundary, you need a reference to the shadow root itself to look inside; (4) IDs are locally scoped, an inside a shadow tree does not conflict with any other anywhere else on the page.

Here is the fact that makes this concrete rather than abstract: you have already used Shadow DOM your entire career, just as a passive observer. Every, and is implemented internally as a host element with a user agent shadow tree hanging off it. When you write, the track, thumb, and tooltip you see are not nodes in your document, they live in a browser managed shadow tree. That is why a CSS rule targeting does nothing: the thumb doesn't exist in your DOM's query scope. Vendor prefixed pseudo elements like exist specifically as deliberate, narrow holes the browser punched through its own boundary, not a general escape mechanism, just a named opening for one property.

Three independent but composable specs make up "Web Components": Custom Elements (define new tag names in JS, e.g., with lifecycle hooks, says nothing about encapsulation on its own); Shadow DOM (the encapsulation mechanism itself, you can attach a shadow root to a plain with no custom element involved); HTML Templates (, inert markup you clone, composition placeholders that only make sense inside a shadow tree). The idiomatic component uses all three, but each is independently useful and independently learnable.

Common pitfalls: confusing encapsulation with visibility (a shadow tree's rendered output is fully visible, encapsulation hides implementation from code, not from the user's eyes); treating shadow DOM as a security mechanism (it isn't, anything in the browser is inspectable by a sufficiently motivated party); equating "web components" with "must use custom elements" (they're independent); assuming total CSS isolation (inherited properties and custom properties cross the boundary by design, Level 3 maps this precisely); trying to document.querySelector into a shadow tree from outside (returns null, you need, and for closed/user agent roots you genuinely cannot reach in at all).

Prove it: Open DevTools, enable "Show user agent shadow DOM," inspect a native, and narrate aloud: the host, the shadow boundary, the shadow interior, and why your page CSS cannot reach the thumb except through the deliberate vendor pseudo element hole.

Level 2, Beginner: Attaching a Shadow Root, Open vs. Closed.

Concepts in this cluster, the returned ShadowRoot, host/root/tree vocabulary, open vs closed mode and what each actually buys you.

Teaching

You attach a shadow root with. Three vocabulary terms cover almost every Shadow DOM conversation: the host is the ordinary element you called attachShadow on (before the call it was just a; after, it wears a private interior); the shadow root is the ShadowRoot object returned, a DocumentFragment like node you append children to exactly like any DOM node; the shadow tree is everything hanging beneath that root. Everything else, the document and everything outside the shadow tree, is the light DOM.

Not every element can host a shadow tree. The spec permits a specific allowlist of built ins (div, span, article, section, header, p, headings, and a handful more) plus any valid custom element. Elements like, are excluded because they have their own rendering logic; calling attachShadow on them throws a DOMException. You also cannot call attachShadow twice on the same element, the second call throws.

The mode option controls exactly one thing: whether host.shadowRoot (the public property) returns the ShadowRoot object or null. open: host.shadowRoot returns the root, any code with a reference to the host can reach in, and DevTools show the tree by default. closed: host.shadowRoot returns null. Critically, this is the entire mechanical difference, style encapsulation, event retargeting, and slot behavior are identical in both modes. If you're choosing closed "to make encapsulation stronger," you're solving the wrong problem.

Closed mode is honestly described as security theater, not a real barrier. The reference returned by attachShadow at creation time is always the live root regardless of mode, if you stash it in a variable (or a WeakMap keyed on the host, the standard pattern for library authors who need to retrieve it later), you can use it forever; there's no revocation API. DevTools use privileged access that bypasses the mode flag entirely and will show the tree either way. Browser extensions can bypass it via the openOrClosedShadowRoot API. And any earlier loaded script can patch Element.prototype.attachShadow, intercept every call, and capture the reference before your code even runs. What closed mode does buy you: it discourages casual, accidental poking at host.shadowRoot by consumers of your component, useful for polished third party widget libraries, often a bad idea in application code because it breaks debugging.

Style encapsulation itself is structural, not specificity based: a block inside the shadow root is parsed and scoped to that tree; even a selector with maximal specificity in the outer document (like ) simply never evaluates against shadow tree nodes because they're a different tree. The reverse holds too, internal rules never leak out.

Common pitfalls: setting host.innerHTML when you meant shadowRoot.innerHTML (these are separate, the host's light DOM children are untouched by writes to the shadow root); discarding the return value of and permanently losing access to your own tree (store it, e.g. in a WeakMap); expecting to change mode after attachment (it's fixed forever, shadowRoot.mode is read only); calling attachShadow on a disallowed element and being surprised by the thrown exception.

Prove it: Hand write a script that attaches an open shadow root to a plain, injects a styled tree, and proves encapsulation both directions, page CSS fails to reach inside, and the inside fails to leak out. Flip to closed and show host.shadowRoot is now null while your stashed reference still works.

Level 3, Novice: What the Boundary Blocks (and What Leaks Through).

Concepts in this cluster: scoped selectors, / /, inherited CSS properties, CSS custom properties, adoptedStyleSheets.

Teaching

The shadow boundary is a selector firewall, not a value firewall. Rules (selector + declaration pairs) cannot cross it from either direction. But CSS inheritance is a completely separate mechanism operating on the composed tree (the flattened merge of light DOM and shadow trees), and the spec is explicit that top level elements of a shadow tree inherit from their host exactly as if the shadow root weren't there. Roughly thirty properties are spec defined as: typography (color, etc.), list styles, table properties, visibility, cursor, direction. Non inherited properties, background, border, margin, padding, width, height, display, do not cross; a global rule will not reach inside your shadow tree, which trips up nearly everyone at least once. If you need it inside, declare it inside.

CSS custom properties always inherit, by spec, regardless of where they're set. A set on in the outer document is visible inside any shadow root on the page with zero configuration, the component just reads it with. This is the intentional, designed in theming contract: the boundary blocks random outer selectors from touching internals, but custom properties tunnel through on purpose. Always supply a fallback in var, without one, an unset property resolves to its initial value, which is often invisible or broken.

Because a shadow root's stylesheet can't reference its own host by tag name (the tree doesn't know what tag it was registered under), you style the host from inside using (bare, matches the host unconditionally) and (matches only when the host also matches the given compound selector, e.g. or ). Note that outer document rules targeting the host element directly  can beat a rule of equal specificity in the shadow stylesheet, per spec, outer rules win ties against. This is a feature: the host's outward appearance is legitimately overridable; anything that must not be overridden belongs on fully internal elements instead. There's also, matching the host if any ancestor in the composed tree matches (useful for dark mode detection), but it has had uneven implementation history, so verify current browser support before relying on it.

Selectors and IDs are also locally scoped: a rule inside a shadow root never matches outside it and vice versa; inside a shadow tree lives in its own namespace, independent of any other in the document or in any other shadow tree.

is a parser level primitive: its content is parsed but never rendered, executed, or queryable by document.querySelector until you explicitly clone it with and insert the clone. This pairs naturally with shadow roots, one parse, many stamped instances.

adoptedStyleSheets (Constructable Stylesheets, supported across all major engines since early 2023) solves a real performance problem: a plain tag inside a cloned template gets re parsed by the CSS engine on every single instance. Instead, create one CSSStyleSheet object at module scope, populate it once with (synchronous) or (async, returns a Promise), and assign it to as many shadow roots (or document) as you like via. The browser parses it exactly once and shares the internal representation across every adopter. Calling later live updates every adopting root simultaneously, no re assignment needed. You can layer multiple sheets; later sheets win specificity ties, cleanly mapping to a base/theme architecture. One gotcha: adoptedStyleSheets is a frozen array in spec terms, calling on the returned array does nothing because the setter (not the array mutation) is what triggers the update; you must always assign a new array.

Common pitfalls: expecting non inherited properties (like ) to cross automatically; trying to style shadow internal classes from the outer document (impossible without a dedicated API, see Level 7); forgetting custom elements default to (always set or similar on ); pushing onto adoptedStyleSheets instead of reassigning; being surprised that outer rules beat at equal specificity; repeatedly injecting tags per instance instead of sharing one adoptedStyleSheets object.

Prove it: Build a card component whose internal styles are fully scoped, but which still inherits the page's font and reads a custom property set from outside, demonstrating "blocked" vs. "inherited", and share its stylesheet across instances via adoptedStyleSheets.

Level 4, Novice: Slots, Projecting Light DOM Into the Shadow.

Concepts in this cluster: default and named, fallback content, the slot attribute, flattened tree vs. real tree, slotchange, assignedNodes/assignedElements, imperative slot assignment.

Teaching

Slots let a shadow component display caller supplied content without that content actually moving into the shadow tree, think of a picture frame store: the store builds the frame (the shadow tree with placeholders), the customer brings their own photo (light DOM children of the host), and the browser produces the flattened tree, a rendering only, non structural view where slotted nodes appear inside the frame. No node moves; the flattened tree is what layout, paint, and CSS inheritance use, but it isn't queryable directly and isn't a real DOM structure you can inspect with querySelector.

In the default declarative assignment mode (, the default), a light DOM child carrying is assigned to the shadow's; a child with no slot attribute falls into the single default slot, the unnamed (at most one per shadow root). The slot attribute only works on direct children of the host, a nested descendant carrying is silently ignored because the host never sees it.

Fallback content is whatever markup you place as children of the tag itself; it renders only when nothing is assigned to that slot, and it's all or nothing, the moment even one node is assigned, fallback disappears entirely. Crucially, fallback content lives in the shadow tree, so it's the one case where the component's own styles can fully style slot related content, regular slotted content cannot be styled this way (see below).

The element fires slotchange whenever its assigned node set changes (added/removed/reordered), but not for mutations inside already assigned nodes (changing text inside a slotted does not fire it; use a MutationObserver for that). It fires on the slot itself and does not cross the shadow boundary via normal bubbling (it isn't ), so listen on the slot element or the shadow root, not from outside. Importantly, slot assignment is not synchronous with the constructor, count assigned children only inside a slotchange handler, not in connectedCallback before the event fires.

returns all currently assigned nodes including whitespace text nodes; filters to elements only, prefer the latter for counting/iterating logic. Both accept to resolve through nested slots in multi layer composition scenarios. The reverse lookup, element.assignedSlot, tells any light DOM node which slot (if any) currently holds it.

Imperative slot assignment is an opt in alternative: create the shadow root with, and then explicitly call, variadic, and each call replaces the entire assignment (not additive; call with no arguments to clear). The two modes, (declarative) and (imperative), are mutually exclusive per shadow root; you cannot mix slot attributes with calls in the same tree. assign reached Baseline Widely Available status by mid 2025 (Chrome/Edge 92+, Firefox 92+, Safari 16.4+), verify current support before shipping.

The single most important fact in this lesson: slotted content is styled by the outer page, not by the component. A slotted node's computed style resolves as if it never left its original light DOM position, because structurally it never did, it inherits from its outer document ancestors, and the component's internal block simply cannot select it (except through the narrow mechanism covered in Level 7). If you find component styles accidentally "reaching" slotted content, you're almost certainly seeing inherited properties, not selector penetration.

Common pitfalls: writing a shadow internal rule like and being confused when it does nothing (the slotted lives in light DOM, unreachable by that selector); calling assignedElements too early (before slotchange fires) and getting an empty array; confusing the flattened tree with the real DOM ( inside a component searches light DOM, not the shadow tree, use this.shadowRoot.querySelectorAll for shadow content, for projected content); putting on a non direct child descendant; trying to mix declarative and manual slot assignment in one root; expecting slotchange to fire for external listeners on the host without an explicit composed custom event.

Prove it: Build a with a named header slot, a default body slot, and fallback text, then, in DevTools, articulate which nodes live in light DOM vs. shadow DOM, and wire a slotchange handler that logs assignedElements.

Level 5, Intermediate: Custom Elements and Their Lifecycle.

Concepts in this cluster, customElements.define, the five core lifecycle callbacks, attribute/property reflection, upgrade timing.

Teaching

An autonomous custom element extends HTMLElement directly and registers via. The tag name must contain at least one hyphen, start with a lowercase ASCII letter, and avoid a short reserved list (, etc.), the hyphen requirement lets the parser cheaply distinguish custom elements from current and future built ins, which the spec guarantees will never contain a hyphen. customElements is a global CustomElementRegistry; each name can be defined exactly once (a second define call throws), so guard re registration with in hot reload environments. There is also a customized built in variant (, used via ), but Safari has never implemented this form and has objected to the design, so treat it as unreliable for production cross browser work; stick to autonomous elements.

The constructor runs on creation (via document.createElement, or during upgrade) and carries hard, spec enforced rules: call super first with no arguments; do not read or write attributes (they may not exist yet, and relying on them ties you to only the upgrade path, breaking plain createElement); do not append children (the parser will throw); you may attach a shadow root and wire up event listeners here. The rule of thumb: the constructor sets up structure, not content, content depends on attributes and children that arrive later.

connectedCallback fires every time the element is inserted into a connected document, including re insertion after removal, so treat it as re entrant (guard against creating duplicate timers/subscriptions on repeated calls). This is where you fetch data, start timers, and read initial attributes to render. disconnectedCallback is its mirror, tear down exactly what the most recent connectedCallback set up; a missing one is the classic memory leak vector (a lingering ResizeObserver or setInterval keeps the element alive after removal). adoptedCallback fires when the element moves to a different Document (e.g., via document.adoptNode, typically for iframes), uncommon but exists for re registering document scoped state. fires only for attributes named in the static observedAttributes getter, an opt in list, so unobserved attribute changes are silently ignored (a performance motivated default). oldValue is null on first add, newValue is null on removal, and both are always strings, because attributes have no type system.

Attribute/property reflection is the pattern of keeping a DOM attribute and a JS property in sync: a getter reads via getAttribute, a setter writes via setAttribute (guarding against no op writes), and attributeChangedCallback becomes the single canonical re render site regardless of which side triggered the change. Watch for the classic infinite loop: setter calls setAttribute becomes triggers attributeChangedCallback becomes callback calls the setter again becomes cycle. Guard it.

Upgrade timing: if appears in HTML before its class is registered, the parser creates a plain, behavior less "upgrade candidate" element and holds it. The instant runs, the browser retroactively (1) runs the constructor on every existing candidate, (2) fires attributeChangedCallback for every observed attribute already present, then (3) fires connectedCallback if the element is currently connected, in that order, so by the time connectedCallback runs post upgrade you can safely trust that observed attributes have already been processed. returns a Promise resolving once the definition registers (or immediately if already registered), use it to safely defer code that needs the custom API to exist. imperatively upgrades all candidates in a subtree, useful after appending HTML built from a string before the definition was ready.

Common pitfalls: reading attributes in the constructor (they may be null/absent); forgetting to guard attributeChangedCallback against no op changes ( still fires the callback with identical old/new values); the setter and attributeChangedCallback infinite loop; adding global (window/document) listeners in the constructor instead of connectedCallback (leaks forever since there's no matching teardown point); failing to once so the same function reference can be added and later removed; omitting the required hyphen in the tag name (throws immediately); registering the same name twice; using customized built ins without a polyfill (silently does nothing in Safari); treating connectedCallback as fire once rather than re entrant.

Prove it: Ship a self contained that reflects attributes to properties and back, reacts to attributeChangedCallback, cleans up listeners in disconnectedCallback, and survives being defined after it already appears in the HTML.

Level 6, Intermediate: Events Across the Boundary, Retargeting and composed.

Concepts in this cluster: event bubbling through shadow trees, retargeting, composedPath, the composed flag, CustomEvent design, focus quirks.

Teaching

Think of your component as a vending machine in a mall: when a customer presses an internal button, the mall's security system doesn't report "the button inside unit 42 fired", it reports "vending machine 42 had activity." That's event retargeting: when a DOM event bubbles past a shadow boundary, the browser rewrites event.target (and event.currentTarget) to point at the shadow host, so outside listeners never learn which internal node actually fired. This is not a bug, it's the event system's contribution to the same encapsulation contract that shadow trees provide for CSS and DOM queries. Retargeting happens at every shadow boundary an event crosses, not just the outermost one, if component A contains component B and B fires an event, a listener on A's shadow root sees B's host as the target, while a listener on document sees A's host as the target. Each layer sees only what its own scope owns.

The browser separately computes a composed path at dispatch time: the full, fixed list of every node and shadow root the event travels through, from origin to window. exposes it; is the true originating node, bypassing retargeting entirely. One caveat: if the originating shadow root is closed, composedPath returns an empty array to any listener outside that root, closed mode enforces the encapsulation even at the path inspection level.

Whether an event escapes a shadow boundary at all is controlled by the composed boolean. lets it cross every shadow boundary on the way up; traps it at the shadow root. Native UI events are mostly composed by default: click, keydown, input, focusin/focusout, drag events. A few are not: load, unload, resource errors, mouseenter/mouseleave (also non bubbling). Focus is subtle: focus/blur are but, they travel straight to the root without firing on intermediate ancestors, so a capturing listener catches them but a normal bubbling listener does not; focusin/focusout are the bubbling equivalents. composed and bubbles are independent axes, don't conflate them.

For your own CustomEvents, both bubbles and composed default to false. This means a custom event dispatched inside a shadow tree is completely invisible to the outside world unless you explicitly opt in to both. This is the single most common event bug in component code, the component fires, nobody hears it, and there's no error. Every event you dispatch becomes part of your component's public API whether you intend it or not, so design deliberately: fire composed events for things consumers genuinely need (a save request, a selection change) and keep purely internal coordination events non composed.

One dispatch mechanics detail: a event only propagates correctly when dispatched from a node that is connected to the document, dispatching from a detached node produces no traversal at all. event.detail carries arbitrary payload data by reference, any listener can mutate the same object, so if your component might read detail after dispatch, shallow copy it into the event rather than passing a live reference. Retargeting does not disable cancellation: if you mark an event, a listener's preventDefault still sets event.defaultPrevented visibly to the dispatching code once dispatchEvent (synchronous) returns.

Common pitfalls: dispatching a CustomEvent with default options and wondering why nothing outside hears it; expecting event.target at an outer listener to be the internal node you clicked (it's retargeted to the host, use for the truth); dispatching from a detached/unattached node; forgetting focus/blur don't bubble even though they're composed; mutating a shared detail object across listeners; overusing and inadvertently expanding your public surface area; confusing retargeting (which hides identity) with event cancellation (which is unaffected by the boundary).

Prove it: Add a CustomEvent to a component that fires with so a listener on document catches it, then prove retargeting by logging event.target (the host) versus (the real internal node).

Level 7, Advanced: The Public Styling Contract, and Custom Properties.

Concepts in this cluster: designing a deliberate theming API, CSS custom properties as tokens, exportparts, the hard limits of, the death of /.

Teaching

The mental shift at this level is from "how do I stop my styles from leaking?" to "what is the deliberate public API my component exposes for styling?" Encapsulation means you control what's externally themeable, three tools give you graduated levels of exposure.

CSS custom properties are the lightest weight, most flexible tool: because they always inherit through the cascade (including across shadow boundaries), a consumer sets on the host element in outer CSS, and any internal rule reads it via, no special declaration needed on your part beyond documenting the name. Always provide a fallback; namespace your tokens tightly (, not a generic ) to avoid accidental collisions with design system globals, optionally layering a broader token as a secondary fallback.

(CSS Shadow Parts Level 1) lets external CSS reach a named internal element: stamp on the element inside your shadow template, and consumers write from outside, with full CSS power, layout, color, pseudo classes like chained after the part. What it explicitly blocks: you cannot descend further past a part, and are both invalid; the pseudo element matches exactly one element and stops there, by design, to prevent parts from becoming a backdoor into the whole tree. An element can carry multiple space separated part names for both a semantic and structural label.

exportparts solves the nesting problem: only reaches one shadow level deep, so if contains and itself exposes internally, the outer document cannot write, it's invisible past the inner boundary. on the element (placed inside 's shadow template) re exports that inner name upward under a new outer name, letting the top level document write. You can pass a name through unchanged with no colon, or rename it for a stable external API decoupled from internal naming.

lets shadow internal CSS reach outward to style projected light DOM content, but only directly assigned nodes, never their descendants. and are both invalid and silently do nothing; if a consumer slots in a and you need to style its s, either the consumer must do it themselves in their own stylesheet, or you thread a custom property through for the slotted content's own internal styles to consume. rules also carry deliberately lower specificity than equivalent outer document rules on light DOM elements, a consumer's own beats your. Design rules as defaults the consumer is expected to be able to override, not as enforced constraints.

The now removed (pierce one boundary) and / (pierce all boundaries) combinators were eliminated from the spec and unsupported in browsers for years, precisely because they made encapsulation meaningless. Never reference them; never rely on a polyfill that emulates them.

The workflow for designing this API on a real component: (1) audit your template for every surface a consumer might reasonably want to theme; (2) categorize each as token (a value, color, size, duration; stable and composable), part (needs arbitrary multi property CSS or pseudo state access, the element itself must be reachable), or private (implementation detail, exposing it locks you into current structure, so don't); (3) define custom properties with fallbacks; (4) stamp part on opted in elements only, over exposing parts (stamping every wrapper ) turns a later refactor into a breaking change, exactly the discipline you'd apply to a public JS API; (5) add exportparts for nested custom element children; (6) write defaults; (7) document the whole contract (token names, defaults, part names, what's reasonable to set on each) as a versioned API; (8) prove it by writing consumer CSS that themes the component using only the documented surface, never piercing internals.

Common pitfalls: forgetting only matches direct children; omitting a var fallback (renders blank/broken when the token is unset); over exposing parts on every layout wrapper; expecting to reach pseudo elements or descendants; forgetting exportparts when wrapping another custom element (parts simply aren't reachable without it); fighting 's lower specificity with instead of accepting that the consumer owns their slotted content's final styling; using the dead / combinators; choosing generic token names that collide with a design system's own globals.

Prove it: Take an existing component and design a documented styling API, theme tokens via custom properties, two named hooks, exportparts forwarding for a nested child, and styling, then write the consumer CSS that themes it without ever piercing private internals.

Level 8, Advanced: Forms and Accessibility, ElementInternals and the A11y Gotchas.

Concepts in this cluster: form associated custom elements, attachInternals, setFormValue, validity, form lifecycle callbacks, ARIA reflection, delegatesFocus, uneven engine support.

Teaching

A bare custom element is a stranger to: it doesn't appear in form.elements, doesn't submit a value, doesn't participate in constraint validation, the browser's form submission algorithm simply skips anything not on its "listed, submittable, resettable" allowlist, which a generic HTMLElement is not on. Separately, it's invisible to the accessibility tree: / like elements carry no implicit ARIA role, and while you could set as a raw content attribute, that exposes implementation detail in light DOM and lets any author accidentally override and break your widget's semantics. ElementInternals fixes both problems through one privileged object.

Opt in with the static field; without it, attachInternals still returns an object, but the form half (form, name, type, validity, validationMessage, willValidate) is absent and form lifecycle callbacks never fire, no error is thrown, the element is just silently skipped by form submission. Call exactly once, typically in the constructor after super, a second call throws. Store the result; it's permanently bound to the element instance.

Form half of ElementInternals: sets what ends up in FormData under the element's name, accepts a string, File, FormData, or null; always stringify numbers explicitly rather than relying on coercion. The optional second state argument is separate internal state used later by formStateRestoreCallback (defaults to mirroring value if omitted). drives native constraint validation UI: flags is a partial ValidityState shaped object (e.g. ); passing an empty object clears all flags and marks the element valid; a non empty message is required whenever any flag is true. The optional third argument, anchor, is a focusable element inside the shadow root that the browser will scroll to and focus when the form is submitted invalid. checkValidity/reportValidity mirror native input semantics; internals.form gives the associated or null; internals.labels is a read only NodeList of associated elements.

Four form lifecycle callbacks fire once: when association changes; when disabled state changes (directly or via a containing ); formResetCallback on form reset, revert your internal UI and call, reason is (back forward navigation) or, parse state (whatever you passed as the second arg to setFormValue) and re apply it. Skipping this last one is easy to overlook but produces a jarring inconsistency: native inputs restore correctly on back forward navigation while your widget silently resets to empty.

Accessibility half: internals.role sets an implicit default role (e.g. ), and the full reflection suite (ariaLabel, ariaValueNow, ariaValueMin, ariaValueMax, ariaValueText, etc.) sets corresponding implicit defaults. Critically, these are defaults an author can override, if a consumer sets an explicit content attribute on the host, that wins; if they don't, your internals value is used. And internals.ariaLabel does not appear as an attribute in DevTools, that's intentional, keeping the internal default out of light DOM. Core properties (role, ) have solid cross browser coverage; more esoteric ones (id ref properties like ariaActiveDescendantElement) lag in some engines and silently no op if unsupported rather than erroring, always check current MDN compatibility tables before shipping, this area moves.

(an attachShadow option) forwards focus automatically from the host to the first focusable element inside the shadow root whenever the host is focused, via click, or Tab, and makes the host match / for styling. Without it, focus dropped on a non focusable host area just. drops.

The labeling gap: associates correctly with the host by ID (and populates internals.labels), but the click to focus behavior and the accessible name computation for whatever's actually focusable inside the shadow depend on delegatesFocus plus explicitly propagating the label text inward (e.g., via internals.ariaLabel read from ). Emerging cross root ARIA id ref proposals are landing unevenly as of 2026, verify before relying on them. Composite widgets built from multiple internal focusable elements (like five star buttons) should implement the roving tabindex pattern, one element at a time gets, the rest get, and Arrow keys move the designation, because delegatesFocus only handles focus entry, not internal keyboard navigation, and letting Tab visit every internal button individually is wrong for a composite control.

Common pitfalls: calling attachInternals more than once (throws) or before super; forgetting (silent, form half just doesn't exist, no error); passing non string values to setFormValue without stringifying; calling setValidity with a flag set but no message; assuming label click focus works without delegatesFocus; confusing internals.ariaLabel with a visible DOM attribute; shipping newer ARIA reflection properties without a support check; skipping roving tabindex on composite widgets, leaving Tab navigating every sub element; skipping formStateRestoreCallback entirely.

Prove it: Build a form associated that submits with its form, participates in validation (setValidity), restores on reset, exposes an ARIA role and label via ElementInternals, and is keyboard focusable, verified by actually submitting a real and reading the value via FormData.

Level 9, Expert: Server Rendering with Declarative Shadow DOM.

Concepts in this cluster: the SSR problem, hydration ordering, setHTMLUnsafe/parseHTMLUnsafe, FOUC avoidance.

Teaching

attachShadow is imperative, it requires the JS engine to already be running. In server rendered HTML, the document arrives as a byte stream with no script executed yet, so historically a shadow root simply could not exist until the JS bundle loaded and ran, producing either a blank hole or a Flash of Unstyled Content (FOUC), raw, un encapsulated light DOM children rendered for one or more frames before the "real" shadow tree appeared. Workarounds ( CSS hiding, inlined fallback styles) were hacks leaking implementation detail into markup.

Declarative Shadow DOM (DSD) fixes this at the parser level. When the HTML parser encounters a (or ) as a direct child of an element, it immediately, synchronously, during parsing, before layout or paint or any script, (1) creates a shadow root on the parent with the requested mode, (2) moves the template's children into that root, and (3) removes the element entirely. By the time the parser closes the host's tag, the shadow root is fully formed, styled, and ready to paint, with zero script execution required.

A trap nearly everyone falls into: innerHTML silently ignores. Setting produces an inert sitting in the DOM, no shadow root is created, because the DSD parser hook only fires in the main streaming HTML parsing pipeline (including document.write and DOMParser.parseFromString), deliberately skipped by the dynamic insertion path (innerHTML, insertAdjacentHTML) to avoid an accidental security escalation vector. The intended replacement is setHTMLUnsafe (on Element and ShadowRoot), which does trigger DSD processing, the "Unsafe" suffix is an honest warning that, like innerHTML, it performs zero sanitization; pair it with your own sanitization for untrusted input. is the static, full document equivalent, useful for SSR tooling round trips.

Going the other direction, serializing a live tree that includes shadow roots back to an HTML string, requires two explicit opt ins: the shadow root must be created (via or the shadowrootserializable attribute on the declarative template), and you call. Without the creation time opt in, getHTML silently omits the shadow root even with the option set, components explicitly choose to be serializable, controlling what internal structure they expose.

Hydration ordering is the crux of the whole model: when eventually runs, the browser upgrades every already parsed, but it detects the DSD created shadow root already exists and does not call attachShadow again; the upgrade path just runs your constructor and lifecycle callbacks against the pre existing tree. Your constructor must be idempotent with respect to the shadow root, guard with, because calling attachShadow unconditionally throws NotSupportedError when a DSD root already exists. Nothing is re rendered and there's no double render: the server's shadow tree is adopted in place, and connectedCallback is the correct place for imperative behavior (event listeners, observers) since this.shadowRoot is guaranteed to exist there regardless of which path (DSD or JS) built it.

FOUC avoidance follows directly: because the parser processes the template inline, any styles living inside the shadow template apply during the browser's very first render pass. Critical CSS must be inlined in the block, a inside a shadow root triggers a separate fetch and will block (or delay) that shadow tree's render exactly like it would in light DOM, reintroducing the flash you were trying to eliminate. Non critical styling can move to adoptedStyleSheets applied post hydration in connectedCallback.

As of the guide's verification (mid 2026), the core shadowrootmode parsing reached Baseline Newly Available in August 2024 (Chrome 111+, Edge 111+, Firefox 123+, Safari 16.4+), with Baseline Widely Available projected around August 2026. The serialization APIs (getHTML, setHTMLUnsafe, parseHTMLUnsafe) landed later and were still stabilizing through 2025, 2026, always check caniuse.com/declarative shadow dom and current MDN pages before shipping, and be wary of older tutorials describing the pre standardization shadowroot attribute name (obsolete, the correct, standardized name is shadowrootmode).

Common pitfalls: calling attachShadow unconditionally in the constructor without checking this.shadowRoot first (throws once DSD has already created one); using innerHTML to inject DSD markup dynamically (silently no ops, use setHTMLUnsafe); forgetting shadowrootserializable/ and wondering why getHTML comes back empty; letting the imperative JS fallback template drift out of sync with the server rendered template (keep one shared template/string as source of truth for both paths); including inside the shadow template for critical styles (reintroduces FOUC via a blocking fetch); using the obsolete shadowroot attribute name instead of shadowrootmode; trusting outdated blog posts on exact support timelines for the newer serialization APIs specifically.

Prove it: Server render (or hand author) a component using so its shadow tree is present and styled before any JS runs, then hydrate it by defining the element class and confirm there is no visual flash and no double rendered DOM.

Level 10, Master: Interop and the Architect's Verdict, When Web Components Win or Lose.

Concepts in this cluster: the attribute/property/event impedance mismatch, React v19's property/event handling, Vue's near native support, Angular's schema config, build vs buy (Lit/Stencil), design system longevity vs. ergonomics.

Teaching

Every framework talks to DOM elements through the same three channels, attributes, properties, events, and web components require all three, but frameworks historically handled them very differently. Attributes are universal but string only: a rich object, array, or callback cannot travel as an attribute value. Properties require live DOM access, meaning any server string generating pipeline (classic SSR, static site generators) simply cannot set them at generation time, they only exist post upgrade, on the client. Events carried the deepest historical friction: web components dispatch real CustomEvents that bubble through the actual DOM, while React's pre 19 synthetic event system delegated normalized browser events at the document root and did not natively listen for arbitrary custom event names, forcing a ref + manual addEventListener workaround in a useEffect, real boilerplate that broke React's declarative mental model.

React 19 (shipped December 2024) is the headline interop change and now passes 100% on the Custom Elements Everywhere benchmark, but the details matter more than the marketing. For properties: React 19 checks whether a JSX prop's key already exists as a live property on the DOM instance, if so it assigns it as a property (letting objects/arrays/functions flow declaratively); otherwise it falls back to a string attribute. The catch is an upgrade ordering race: if the custom element upgrades after React has already processed props for that render, React will have written a plain attribute and the property setter is never invoked, mitigated in practice by importing your component library at application entry point, before the framework's first render. For events: React 19 supports JSX props for custom events, mapping onMyEvent to a real, but the name casing rule is strict: React maps camelCase JSX props to camelCase event names, dropping the "on" prefix and lower casing the first letter. If your component dispatches a kebab case event, no on prop will ever match it, establish a team convention of camelCase event names for React compatibility. Two open gaps worth naming and re verifying at ship time: an SSR hydration issue where custom element event listeners attached on client render were missed during hydration (an open React issue as of early 2025), and React's server/client pipeline not correctly parsing during hydration, causing mismatches, meaning DSD + React remains an actively evolving, currently risky combination; check current release notes before depending on it.

Vue 3 is the most comfortable native pairing. You configure the compiler once, telling Vue to skip its own component resolution attempt for hyphenated tags. From there, uses the JS in operator to detect whether a key exists as a DOM property and sets it accordingly (the same heuristic React 19 adopted, but Vue has had it since 3.0), and / event bindings attach real DOM listeners supporting both camelCase and kebab case event names natively, no naming convention required. Vue also offers defineCustomElement, compiling a single file component directly into a CustomElementConstructor for publishing Vue authored components as platform native primitives.

Angular requires an explicit schema escape hatch: CUSTOM ELEMENTS SCHEMA added to a module's or standalone component's schemas array tells the template compiler "allow any hyphenated tag without validating it against the component registry." Property binding  and event binding  both work correctly against custom elements once the schema is in place, but the schema disables template type checking for all unknown elements in scope, so a typo in a bound property name compiles cleanly and fails silently at runtime; scope the schema as narrowly as possible and backstop it with integration tests. Angular Elements  is the symmetric authoring path, exporting an Angular component as a standalone web component.

The Custom Elements Everywhere benchmark (custom elements everywhere.com) is the live, versioned source of truth for framework support, as of 2025, React 19, Vue 3, and Angular all score 100%, meaning the era of "React categorically doesn't support web components" is over. The remaining friction lives in ergonomics and edge cases (casing conventions, upgrade races, SSR/hydration gaps), not in basic pass/fail, always check the live scores, not a cached memory, since frameworks ship releases that change this.

For build vs buy: Lit (Google, 5 kB gzipped) wraps the raw platform APIs in a reactive property system and a tagged template literal renderer, producing 100% standards compliant custom elements consumable by any framework, the choice for close to the platform authoring with a large existing ecosystem (Shoelace/Web Awesome, Adobe Spectrum, IBM Carbon are built on it). Stencil (Ionic, a compiler rather than a runtime) takes TSX with decorators source and compiles to zero runtime standard web components plus automatically generated framework wrapper packages (React, Vue, Angular) exposing typed, idiomatic APIs, the strongest choice when your primary consumers are multiple framework teams wanting zero friction DX. Vanilla (no library) suits a small component count where you've already internalized the raw API nuances and want zero runtime dependency.

The actual architectural question is never "can it work", interop has matured enough that it almost always can, it's "should it." Web components buy genuine framework agnostic reuse and design system longevity across teams on different stacks and across framework generation churn, at a real cost: lost framework ergonomics (especially in JSX heavy workflows), thinner tooling, more manual SSR/hydration/testing work, and a team education cost around the lifecycle rules from Level 5. The honest verdict depends entirely on whether your reuse surface actually spans multiple frameworks or multi year technology generations, if it genuinely does (e.g., a design system serving a React SPA, a Next.js marketing site, and a legacy server rendered admin panel), the interop cost is worth paying, and a framework only alternative would just recreate the fragmentation problem for the non JS framework consumer. If every consumer is and will remain a single framework for the component's realistic lifetime, a framework native library will be more productive, better typed, and easier to hire for, reaching for web components there is chasing "the future" rather than solving a real constraint.

Common pitfalls: assuming React 19's "full support" claim means zero friction in production (the upgrade race, camelCase only event matching, and open DSD/hydration issues are real and must be verified against current release notes); setting CUSTOM ELEMENTS SCHEMA globally in Angular and forgetting it silently disables all unknown element type checking app wide; dispatching kebab case custom events and expecting React's on prop convention to catch them; trying to pass rich object properties into a web component from a React Server Component context (no live DOM exists there, wrap in a boundary, or design the component to also accept a JSON encoded attribute fallback); choosing web components purely because they feel more "principled" rather than because multiple real frameworks or a multi decade lifetime are actually in play; forgetting that slotted light DOM inside a framework component is still styled by the outer document's framework scoped styles (Vue, CSS Modules), the shadow root was never a total seal over projected content; shipping Stencil generated framework wrappers without your own integration tests, since generated wrappers can lag behind breaking changes in either Stencil or the target framework.

Prove it: Write a one page decision memo for a concrete scenario (e.g., a design system shared across a React 19 app and a legacy server rendered PHP/Rails app) that recommends web components or framework components, names the specific interop costs, property binding, event naming, SSR/hydration, and defends the call with reference to the tradeoffs above.

Glossary.

adoptedCallback, Custom element lifecycle callback fired when the element moves to a new Document (e.g., via, commonly for iframes). Receives no arguments.

adoptedStyleSheets, A writable array property on ShadowRoot and Document that accepts CSSStyleSheet objects built via the Constructable Stylesheets API. The browser parses the sheet once and shares it across every adopter, the performant alternative to duplicating tags per instance.

ARIA reflection, Setting ARIA roles/states/properties imperatively via JavaScript properties (e.g. ) rather than exclusively via attributes. Available via ElementInternals; lets shadow encapsulated internals be accessible without exposing implementation detail in light DOM.

assignedNodes / assignedElements, Methods on HTMLSlotElement. assignedNodes returns all currently assigned nodes including text/comments; assignedElements filters to elements only. Both accept to resolve through nested slots.

attachInternals, Method on HTMLElement returning an ElementInternals object, callable once per element (constructor is the typical place). Grants form participation APIs, ARIA reflection, and (for closed roots) shadow root access.

attachShadow, Method on Element creating and attaching a shadow root; returns the ShadowRoot. Requires; optionally slotAssignment, delegatesFocus, serializable.

attribute reflection / attribute property mismatch, The pattern (and its failure mode) of keeping an HTML attribute and a JS property synchronized via getter/setter plus attributeChangedCallback.

attributeChangedCallback(name, oldValue, newValue), Fires for attributes listed in observedAttributes when added, changed, or removed. Both value args are strings or null.

autonomous custom element, A custom element extending HTMLElement directly with a brand new hyphenated tag name. Contrast customized built in.

closed mode / open mode, attachShadow mode options controlling whether host.shadowRoot returns the root (open) or null (closed). Style encapsulation, event retargeting, and slot behavior are identical in both, only this one property differs. Closed is not a security boundary.

composed flag / composedPath, composed (boolean, default false on CustomEvent) controls whether an event crosses shadow boundaries as it bubbles. composedPath returns the full traversal list from origin to window, revealing the true origin even when event.target has been retargeted; returns empty for closed root origins viewed from outside.

Constructable Stylesheets, API for creating CSSStyleSheet objects in JS (, /) without a / tag; shareable across roots via adoptedStyleSheets.

connectedCallback / disconnectedCallback, Lifecycle callbacks firing on insertion into (and removal from) a connected document. Re entrant, can fire multiple times per element; pair setup/teardown carefully.

CSS custom properties (CSS variables), Properties prefixed, always inherited per spec, crossing shadow boundaries by inheritance, the primary web component theming mechanism.

custom element / customElements.define / customElements.whenDefined / customElements.upgrade, The registration API (CustomElementRegistry) binding tag names to classes, the Promise returning readiness check, and the imperative subtree upgrade trigger.

Custom Elements Everywhere, Rob Dodson's live test suite/dashboard tracking framework interop (property passing, event forwarding, refs) across React, Vue, Angular, etc.

CUSTOM ELEMENTS SCHEMA, Angular schema token suppressing "unknown element" template errors for hyphenated tags; disables type checking for all such elements in scope.

customized built in, A custom element extending a specific built in class (e.g. HTMLButtonElement), used via. Not supported in Safari; avoid for production cross browser work.

declarative shadow DOM (DSD) / shadowrootmode, Declaring a shadow root directly in HTML via, parsed and promoted by the HTML parser with no script required. shadowrootmode is the standardized attribute name (the earlier shadowroot is obsolete).

default slot / named slot, An unnamed (at most one per root) receiving unslotted children; a receiving children with matching.

delegatesFocus, attachShadow option auto forwarding focus from host to the first focusable shadow internal element on host focus; also affects on the host.

DOM encapsulation / style encapsulation / encapsulation, The umbrella property: internal nodes hidden from external DOM queries (DOM encapsulation) and internal/external styles mutually blocked from crossing (style encapsulation), together forming overall shadow DOM encapsulation.

element upgrade / upgrade candidate, The retroactive process by which a pre existing, behavior less DOM node matching an undefined custom element name gets its class applied once runs; order is constructor becomes attributeChangedCallback (for existing attrs) becomes connectedCallback.

ElementInternals, Object from attachInternals bridging a custom element to form participation APIs (setFormValue, setValidity) and ARIA reflection.

event retargeting, The mechanism rewriting event.target to the shadow host as an event crosses a boundary, hiding internal structure from external listeners.

exportparts, HTML attribute re exporting nested component part names upward as comma separated mappings so ancestors can reach them with.

flattened tree, The browser's internal rendering only merge of shadow tree + slotted light DOM content; not a real, queryable DOM structure.

FOUC (Flash of Unstyled Content), Content briefly visible unstyled before shadow tree styles apply; DSD eliminates it for server rendered components with inline critical CSS.

form associated custom element / formAssociated, A custom element opting into form participation via plus attachInternals; gains setFormValue, setValidity, and form lifecycle callbacks.

formResetCallback / formStateRestoreCallback / formDisabledCallback / formAssociatedCallback, The four form lifecycle callbacks for association change, reset, state restoration (back forward/autocomplete), and disabled state change, respectively.

getHTML( serializableShadowRoots ), Serializes an element/root to an HTML string, including shadow roots opted in via (or shadowrootserializable).

hydration, Attaching JS behavior to already rendered (server or DSD) markup; with DSD, hydration adopts the existing shadow tree rather than rebuilding it.

imperative slot assignment / slotAssignment: "manual" / slot.assign, The opt in mode (mutually exclusive with declarative slot attribute assignment) where you programmatically control slot contents via.

lifecycle callbacks, The full named method set the browser calls on a custom element class at defined life points, including the newer connectedMoveCallback for.

light DOM, The host element's ordinary, author supplied children, owned by the outer document; a component's public content API, as opposed to its private shadow DOM implementation.

Lit, Google's 5 kB web components authoring library adding reactive properties and templating over the raw platform APIs; output is standards compliant custom elements.

observedAttributes, Static getter listing attribute names that trigger attributeChangedCallback; unlisted attribute changes are silently ignored.

part attribute /:part / directly assigned node, opts a shadow internal element into the external styling API; cannot descend past the named element. A "directly assigned node" is an immediate host child placed into a slot (the only thing can reach).

property reflection, The property to attribute sync half of the attribute/property reflection pattern, essential for CSS attribute selectors, serialization, and SSR correctness.

serializableShadowRoots / shadowrootserializable / serializable, The opt in flag (creation time attribute/option and serialization time getHTML option) controlling whether a shadow root is included in serialized HTML output.

setFormValue / setValidity, ElementInternals methods setting the form submission value and the constraint validation state, respectively.

setHTMLUnsafe / Document.parseHTMLUnsafe, The DSD aware replacements for innerHTML/string parsing that do trigger declarative shadow root promotion; perform no sanitization ("Unsafe" is an honest label).

shadow DOM / shadow host / shadow root / shadow tree / shadow boundary, The overall mechanism; the element a shadow tree attaches to; the ShadowRoot object (root node of the tree); the encapsulated subtree itself; and the enforced line between the tree and the outer document, respectively.

slot / slot fallback content / slotchange / assignedSlot, The placeholder element; content rendered only when nothing is assigned; the event fired when a slot's assignment set changes; and the reverse lookup from a light DOM node to its current slot.

Stencil, Ionic's TSX based web component compiler (not a runtime) that emits zero runtime standard custom elements plus auto generated React/Vue/Angular wrapper packages.

style encapsulation, See encapsulation; specifically the CSS selector blocking half, with inheritance and /custom properties as the deliberate exceptions.

template element; inert, parsed but unrendered markup living in a DocumentFragment, cloned via for reuse; repurposed by DSD via the shadowrootmode attribute.:host /:host /:host context, Pseudo classes for styling the shadow host from inside its own stylesheet: unconditionally, conditionally on the host matching a selector, and conditionally on an outer document ancestor matching a selector (uneven support), respectively.:slotted, Pseudo element for styling directly assigned slotted light DOM children from inside the shadow tree; cannot reach descendants; loses specificity ties to equivalent outer document rules.

/deep/ and:shadow, Removed, dead CSS combinators that once pierced shadow boundaries; unsupported in all current browsers, must not be used.

Consolidated from a ten lesson ladder last verified against MDN, web.dev, and caniuse.com in June 2026. Several APIs referenced here, Declarative Shadow DOM's exact Baseline status, ElementInternals ARIA reflection coverage, setHTMLUnsafe/parseHTMLUnsafe availability, and React/Angular's open web component interop issues, are actively moving targets. Always confirm current support against MDN and caniuse before shipping production code that depends on them.


Part 5. What And Why Encapsulation.

The Walled Garden: Why Shadow DOM Exists.
The problem came first: styles and IDs in a big app trample each other, and there was never a built in way to seal a widget off, until the browser grew one.

Tier: Beginner Lesson handle: Open any browser's DevTools, toggle "Show user agent shadow DOM," and narrate out loud what's inside a native, naming the shadow boundary, the host, and why your page CSS can't reach the thumb.

Intuition.

Imagine a large city with no zoning laws. Every building can paint its exterior walls whatever color it wants, and every resident has a key to every door. That works fine when there are ten buildings. It becomes a nightmare when there are ten thousand, someone always paints a wall the wrong color, someone always walks into the wrong room, and there is no mechanism to stop them short of a city wide agreement that everyone must follow the same naming convention for their keys.

That is exactly the situation the web platform found itself in as applications grew from documents into software. CSS is global by design. HTML IDs are global by design. JavaScript can reach any node in the DOM with document.getElementById or document.querySelector. There is nothing in the browser that prevents a rule loaded from one vendor's widget library from silently overriding a rule you wrote for your own application. There is nothing that prevents a third party analytics snippet from calling and finding, or worse, mutating, the modal you're in the middle of building.

Shadow DOM is zoning law for the browser. It lets a piece of markup declare: "Everything inside this boundary is private. Styles written outside cannot see in. Scripts that don't hold a reference to the root cannot query in. The document's ID namespace does not extend here."

The analogy that makes this concrete: think of a shadow tree as a building that has gone condo. The building has an address (the host element, the element in the outer document that the shadow tree is attached to). Visitors see the building's front door. But the interior, the layout, the carpet color, the fuse box, is governed entirely by the condo association's internal rules. The city's general ordinances (your page's global CSS) apply to the sidewalk outside but stop at the lobby door.

What's actually happening.

The global scope problem, precisely.

The browser renders a single document. Every stylesheet you load, whether written by you, a UI library, a design system, a third party embed, or a browser extension, competes in the same CSS cascade. Every rule is evaluated against every element. If two rules match the same element with equal specificity, the one that appears later in the source wins. This is "the cascade," and it is both CSS's superpower and its original sin for component scale code.

This produces two categories of real, everyday bugs:

Leakage outward. You write a tooltip component and scope it with the selector. Six months later, a new team member adds a rule for something unrelated. Both rules now apply to the same elements, and the tooltip starts rendering differently in some views. Neither person did anything wrong in isolation, the system has no wall between them.

Leakage inward. You embed a third party chat widget. The widget renders buttons and uses a class named. Your app's CSS also targets with a font size override. The widget's buttons now inherit your override because the widget author had no way to tell the browser "leave my alone." The widget looks broken; you file a bug against a library whose source you cannot control.

Both of these bugs require discipline to avoid, not a platform mechanism. Developers invented naming conventions, BEM (Block Element Modifier), SMACSS, OOCSS, SUIT, specifically to reduce collisions through agreed upon naming schemas. These conventions help, but they are social contracts, not enforced boundaries. They also don't solve the inward leakage case: the widget author and the app author have to both follow the same convention, and the widget author can never know what conventions their adopters follow.

ID collisions are a special case. The HTML specification says IDs must be unique within a document. The browser does not enforce this; having two elements with the same ID is technically invalid but produces no error. document.getElementById returns the first match, so the second element is silently inaccessible. In a large SPA that renders dozens of components, each perhaps written by a different team member, this is a constant source of subtle bugs, particularly in forms where labels and inputs are linked by matching for/id pairs.

What a shadow tree actually is.

A shadow tree is a second DOM tree attached to a host element. The host element lives in the light DOM, the ordinary document tree you write in HTML. The shadow tree hangs off the host but is rendered as if it were the host's interior.

The key properties the browser enforces at the shadow boundary:
CSS does not cross inward. Style rules from the outer document do not match elements inside the shadow tree. (Certain inherited properties do propagate, color, font size, and others, but selectors from the outside cannot directly target shadow interior elements. This distinction matters and is covered in depth in L03.)
CSS does not cross outward by default. Styles declared inside a shadow tree's block (or associated stylesheet) do not match elements in the light DOM. Each shadow tree has its own style scope.
document.querySelector stops at the boundary. A call to from outside will not find elements inside a shadow tree, even if they carry the class. You would need a reference to the shadow root itself, then call on that.
IDs are local. An element with inside a shadow tree does not conflict with an element with in the outer document or in any other shadow tree. They live in separate namespaces.

These four properties together are what people mean when they say Shadow DOM provides encapsulation. The host element is publicly visible; its shadow interior is not.

You've been using shadow trees your whole career.

Here is the fact that makes this concrete rather than theoretical: browsers have been using shadow trees to render native HTML controls since long before the spec was public. Every, and element you have ever used is implemented as a host element with a user agent shadow tree hanging off it.

When you put in a page, the browser renders a track, a thumb, and a tooltip. None of those are nodes in your document. They live in a shadow tree the browser attaches to the host. That is why you cannot write or and target them, they do not exist in your DOM.

That is also why vendor prefixed pseudo elements like and exist: they are escape hatches the browser deliberately punched through its own shadow boundary so developers could style those particular internals. They are not general mechanisms; they are specific, intentional openings in the wall.

This is the key insight of this lesson: Shadow DOM is not a new abstraction the platform invented for web components. It is the same mechanism the browser has always used internally to implement controls, now exposed to web developers. When you attach a shadow root to an element, you are using the same kind of boundary that uses.

The three legs of the web components stool.

Shadow DOM is one of three related but independent browser specifications that together enable the "web components" pattern. Understanding that they are independent is important because it affects how you learn and use them.

Custom Elements is the API for defining new HTML tags in JavaScript. You register a class that extends HTMLElement, tell the browser what tag name it corresponds to, and the browser calls your lifecycle methods when instances are created, connected to the DOM, or removed. Custom Elements say nothing about encapsulation; a custom element can use Shadow DOM or not.

Shadow DOM is the encapsulation API. It lets any element, native or custom, attach a private subtree. You can use Shadow DOM without Custom Elements (attach a shadow root to a plain ) and you can define a Custom Element that never creates a shadow root. The two are independent.

HTML Templates  are a mechanism for inert, reusable HTML fragments. A element is parsed but not rendered; you clone it and insert the clone when needed. is the composition primitive that lets a shadow tree expose "holes" for callers to fill with their own content. You can use without Shadow DOM; slots only make sense within a shadow tree.

These three specs were designed to compose. The idiomatic web component uses all three: a Custom Element registers the tag name, its constructor attaches a shadow root, and the shadow tree is populated from a with placeholders. But they are not one spec, and they can be used in isolation, which means you can learn each boundary separately, exactly as this curriculum does.

The workflow (copy this).

The lesson handle for this rung is a hands on DevTools exercise. Do this now, in your browser, before reading further. It will make every concept in this lesson and every subsequent lesson more concrete.

Step 1, Enable user agent shadow DOM in DevTools.
Chrome / Edge: Open DevTools (F12). Press F1 to open Settings. Under the "Elements" section, find the checkbox labeled "Show user agent shadow DOM" and enable it. Close Settings.
Firefox: Open a new tab, type in the address bar, search for, and toggle it to true. Reopen DevTools.
Safari: Open the Develop menu, then Web Inspector. In the Inspector, look for the Elements panel settings, Safari exposes shadow roots automatically in recent versions without a hidden preference.

Step 2, Create a minimal test page.

Open the browser's DevTools console, or create an HTML file and open it locally. You need a page with a range input:

Step 3, Inspect the in the Elements panel.

Click on the node in the Elements tree. With user agent shadow DOM enabled, you should now see a disclosure triangle or a node nested beneath the. Expand it.

Step 4, Identify the three landmarks and narrate them.

You are looking for, and should be able to name:
The host. This is the element itself, the node that lives in your document's DOM tree. It is the publicly visible "front door" of the widget. Note that it has no children in the regular sense; its rendered interior comes entirely from the shadow tree.
The shadow boundary. This is the node, the delimiter between the outer document and the private interior. The browser enforces the CSS and query isolation at this line.
The shadow interior. Inside the shadow root you'll see the implementation: typically a or a set of pseudo elements representing the track and the thumb. The exact structure varies by browser, Chrome, Firefox, and Safari each implement it differently. This variance is intentional; it is implementation detail, not public API.

Step 5, Attempt to select the thumb from the console.

In the DevTools console, try:

Both return null. The thumb does not exist in your document's query scope, and the user agent shadow root is not accessible via JavaScript. This is intentional. Write down why: the browser uses a closed shadow root for native controls so that page scripts cannot reach in and corrupt the widget's state.

Step 6, Try (and fail) to style the thumb with a normal selector.

Add a style rule and observe it has no effect:

Observe the difference. The first rule is helpless; the second works because the browser intentionally punched a hole through its own shadow boundary for exactly this property.

Produce the artifact.

After completing the DevTools exercise, fill in this narration template. Speaking or writing this out forces you to use the vocabulary correctly:
"I'm looking at a native in the browser DevTools with user agent shadow DOM enabled.
The host is the element itself, this is the node that exists in my page's document. It's what I can select with and what I can style with normal CSS selectors.
Below the host, I can see a node. This is the shadow boundary, the line where the browser's encapsulation kicks in. The browser owns this boundary; I didn't create it, and I can't remove it.
Inside the shadow root I see describe what you actually see in your browser, track element, thumb element, any labels. These nodes are not in my document. If I call document.querySelector for any of them, I get null. If I write a CSS rule targeting them by class or tag name, it silently does nothing.
The vendor pseudo element works because the browser deliberately cut a hole through its own boundary for that specific property. It's not a general mechanism, it's a named opening.
My page CSS cannot reach the thumb because the browser enforces the shadow boundary: selectors from the outer document do not match elements in the shadow interior. This is exactly the same protection I get when I attach my own shadow root to a custom element."

Save this narration. Every concept in the remaining nine lessons is downstream of what you just described.

Pitfalls.

Pitfall 1: Thinking shadow DOM is invisible to the user.

Shadow DOM is an encapsulation boundary, not a visibility toggle. The rendered output of a shadow tree is fully visible on screen. Shadow DOM hides the implementation from other code, it does not hide the visual result from the user.

Fix: Keep "encapsulation" and "visibility" as distinct concepts. Shadow DOM is about code isolation, not display.

Pitfall 2: Thinking shadow DOM is a security mechanism.

Shadow DOM prevents accidental style collisions and DOM queries. It does not prevent a determined attacker from accessing shadow internals in open mode (where element.shadowRoot is accessible), and even closed mode does not stop someone with access to the element's construction code. The browser's own user agent shadow roots use closed mode to discourage casual access, not to prevent privilege escalation.

Fix: Use shadow DOM for encapsulation and component hygiene. Do not rely on it to protect sensitive data or logic that lives in a browser context, anything running in the browser is, by definition, accessible to the user.

Pitfall 3: Equating shadow DOM with Custom Elements.

"I want to use web components" often gets translated as "I need to use Custom Elements," which often gets translated as "I therefore have a shadow tree." These are not the same thing. You can attach a shadow root to any ordinary or without defining a custom element. You can define a custom element that never creates a shadow root.

Fix: Keep the three specs, Custom Elements, Shadow DOM, HTML Templates, mentally separate. This curriculum does, deliberately.

Pitfall 4: Expecting complete style isolation.

The shadow boundary blocks selectors. It does not block all CSS influence. Inherited properties, color, cursor, and others, propagate into shadow trees by default, because the most useful default for a text widget is that it inherits the document's font unless explicitly overridden. CSS custom properties (variables) also cross the boundary intentionally, as a designed in way for the outer document to theme components.

Fix: Understand that "encapsulation" here means "selector scope," not "total CSS isolation." L03 of this curriculum maps exactly what crosses the boundary and what doesn't.

Pitfall 5: Trying to query inside a shadow tree from outside.

Developers who are new to shadow DOM often spend time debugging selectors that correctly identify the class name but silently fail because the element lives inside a shadow root.

Fix: To query inside a shadow tree, you need a reference to the shadow root first:

For closed mode (or user agent shadow roots), host.shadowRoot returns null and you genuinely cannot query in, that is the point.

Pitfall 6: Treating user agent shadow DOM structure as stable API.

The internal implementation of, which elements it uses, what classes or pseudo attributes it puts on them, is not a public API. Browsers change it. A test that interrogates the shadow internals of a native control is brittle.

Fix: Use vendor pseudo elements (, etc.) only for intentional styling, and accept that their availability varies by browser. Never write logic that depends on the structure of a user agent shadow tree.

Terms used.
Shadow DOM, A browser mechanism that attaches a private DOM subtree (the shadow tree) to a host element, enforcing encapsulation: styles and queries from outside the tree cannot reach inside, and styles from inside do not leak outside.
Shadow tree, The private DOM subtree that hangs off a host element. It is rendered as the host's interior but is a separate tree from the main document.
Shadow root, The root node of a shadow tree; the point of attachment to the host. Obtained in JavaScript via or, for native controls, managed entirely by the browser.
Shadow boundary, The enforced line between the outer document and a shadow tree. CSS selectors do not cross it (selectors only); certain inherited CSS properties do; JavaScript queries stop at it unless you hold a reference to the shadow root.
Host element, The element in the outer document to which a shadow root is attached. It is the "front door", publicly visible, stylable from outside, but its shadow interior is encapsulated.
Light DOM, The ordinary document tree: the nodes you write in HTML, the nodes created by document.createElement, the DOM you are already familiar with. Counterpart to the shadow tree.
User agent shadow DOM, Shadow trees that the browser itself attaches to native HTML elements (, etc.) to implement their visual representation. Not directly accessible from JavaScript; the browser controls the boundary.
Encapsulation, The property of being sealed off from external interference. In the context of Shadow DOM, encapsulation means: CSS selectors from outside cannot match elements inside, and DOM queries from outside cannot find elements inside.
CSS cascade (global scope), The browser's default behavior of evaluating all loaded CSS rules against all elements in the document. Without Shadow DOM, every stylesheet competes in this single global scope.
Custom Elements, A separate browser spec (independent from Shadow DOM) that lets developers define new HTML tag names with JavaScript controlled behavior.
HTML Templates, A separate browser spec (independent from Shadow DOM) for inert, reusable HTML fragments. elements are used inside shadow trees to define composition points.
Vendor pseudo element, A browser specific CSS pseudo element like that allows styling specific parts of a user agent shadow tree. An intentional opening the browser cuts through its own boundary for particular properties.
Open / closed mode, The two modes for an author created shadow root. In open mode, external JavaScript can access the root via element.shadowRoot. In closed mode, element.shadowRoot returns null. User agent shadow roots for native controls always use closed mode.

Going deeper.

What to read / practice:
MDN: Using shadow DOM, the reference definition; read the introductory sections.
web.dev: Shadow DOM v1, Self Contained Web Components, a thorough practical guide with code examples.
MDN: Web Components overview, the three specs explained separately, which reinforces the independence point.
Try the DevTools exercise on, and, each has a different shadow tree structure, which illustrates how much variance there is in user agent implementations.
Try writing a CSS rule that targets on a range input and confirm it has no effect. Then use and confirm it does. Feel the difference in your hands.

Bridge to L02:

Now that you understand why the wall exists and have seen it from the outside, the next rung puts you on the construction side: you will attach your first shadow root by hand, without a custom element, without a framework, just, and you will learn the precise, narrow difference between open and closed mode, and why teams almost always choose open.


Part 6. Attach Shadow Roots Open Closed.

Attaching a Shadow Root: open vs closed.
Your first shadow tree, no framework required: attach a shadow root to a plain, prove the boundary works both directions, then learn exactly what closed mode does and does not buy you.

Tier: Beginner Lesson handle: Hand write a script that attaches an open shadow root to a plain, injects a styled tree, proves encapsulation both directions, then flips to closed and shows host.shadowRoot is null.

Intuition.

Imagine a hotel room with one way glass walls. From the hallway, guests see only an opaque surface, they cannot see your furniture, your mess, your choice of wallpaper. But you, inside the room, can see perfectly well out the window into the world. That is roughly what a shadow root does to a DOM node: it gives the node a private interior that outside styles and scripts cannot accidentally enter, while the node itself remains fully visible as an element on the page.

The rung one lesson introduced the why, style and ID trampling, the browser's own use of shadow trees inside and. This lesson is the how: the moment you stop observing shadow DOM from the outside and start building it yourself. And the most important insight is that you do not need custom elements, build tools, or a framework. A single and four lines of JavaScript are enough to prove every concept.

When you call, you are not creating a new element. You are handing the existing element a private sub tree. That element becomes the host. The object returned by attachShadow is the shadow root, a special DocumentFragment like node that acts as the root of the shadow tree. Everything you append to the shadow root lives inside the shadow tree and is subject to the boundary.

The mode option is the one decision you make at attachment time that you cannot change later. It controls one thing precisely: whether host.shadowRoot (the public property on the element) returns the shadow root or null. That is the entire mechanical difference between open and closed. Everything else, style encapsulation, event retargeting, slot projection, is identical in both modes.

What's actually happening.

The host, the root, and the tree.

Three vocabulary words cover almost every Shadow DOM conversation:

Host, the regular DOM element to which a shadow tree is attached. Before attachShadow is called, it is just a or or a custom element. After the call, it wears its shadow tree wherever it renders.

Shadow root, the object returned by attachShadow. Its type is ShadowRoot, a subclass of DocumentFragment. You append children to it exactly as you would to any other DOM node.

Shadow tree, the full subtree hanging off the shadow root. Every element, text node, and style rule you put under the shadow root lives inside the shadow tree and is scoped to it.

The rest of the DOM, the document itself and everything outside the shadow tree, is called the light DOM (or sometimes the "document tree"). When a shadow host is rendered, the browser composites the light DOM and the shadow tree together, but keeps them logically separate.

What attachShadow actually does.

Under the hood the browser:
Creates a new ShadowRoot node.
Associates it with host as its shadow root.
Sets root.host to point back at host (always accessible, regardless of mode).
Either sets (open) or keeps (closed).
Returns the ShadowRoot so your script can work with it.

From this point forward, any CSS rules on the page that target elements by tag name, class, ID, or attribute will not penetrate the shadow boundary. Equally, any blocks inside the shadow tree do not leak out. The boundary is symmetric.

Which elements can host a shadow tree.

Not every element accepts attachShadow. The spec permits a specific allowlist of built in elements and any valid custom element (one whose tag name contains a hyphen). The permitted built in elements include article, aside, blockquote, body, div, footer, h1 through h6, header, main, nav, p, section, and span. Elements like, and are excluded because they have their own rendering logic or security considerations.

Attempting to call attachShadow on a disallowed element throws a DOMException with the message "This element does not support attachShadow". You will see this immediately in the console, so it is easy to detect.

The open/closed distinction, precisely.

The entirety of the open vs closed distinction lives in one place: the host.shadowRoot property.
Open: host.shadowRoot returns the ShadowRoot. Any script that has a reference to host can reach the shadow root via host.shadowRoot. Browser DevTools show the shadow tree without any special configuration.
Closed: host.shadowRoot returns null. Scripts cannot reach the shadow root through the host's public property.

However, and this is the critical caveat, the reference returned by attachShadow itself is always the live root, regardless of mode. If you store that reference in a variable at the time of attachment, you can use it forever. There is no API that invalidates or revokes it. This means closed mode only hides the root from code that does not already have the reference. It does not hide it from:
Your own module (you called attachShadow and got the reference back).
Browser DevTools (they use privileged APIs to inspect the tree regardless of mode).
Browser extensions (the openOrClosedShadowRoot WebExtension API bypasses the mode flag).
Any third party script that patches Element.prototype.attachShadow before your code runs, captures the return value, and stores it.

That last point bears emphasis. A script included before yours on the page can intercept every attachShadow call by overriding the prototype method. Since closed mode offers no cryptographic or sandbox guarantee, it is not a security boundary in the same sense an is.

The practical upshot: closed mode is useful for one narrow purpose, preventing accidental access to internals from consumers of your component who might otherwise poke at host.shadowRoot directly. It is appropriate for polished third party widget libraries where you want to enforce that the public API is all users should touch. It is not appropriate as a security measure, and it is often a bad idea in application code because it breaks DevTools inspection and complicates debugging.

Style encapsulation mechanics.

When the browser evaluates CSS, it scopes each stylesheet to its containing tree. A block inside the shadow root is scoped to the shadow tree. A block in the outer document is scoped to the document tree. The two never mix by default.

This is not accomplished via specificity or gymnastics, it is a structural isolation at the parsing level. Even a selector with infinite specificity (like ) in the outer document cannot match an element inside a shadow tree, because the selector simply never evaluates against nodes in a different tree.

The reverse is equally true. A rule inside a shadow tree does not color elements in the outer document.

The workflow (copy this).

Open a plain HTML file (no build tools, no imports) and follow each step. You will see the encapsulation proofs appear directly in the browser.

Step 1, Create the HTML scaffold

Step 2, Attach the shadow root and build the tree

Create:

Step 3, Open the file in a browser and observe

You should see three paragraphs:
"I am a light DOM paragraph.", red text, yellow background. The page CSS worked.
"I am inside the shadow tree.", blue text, monospace font, blue border. The shadow CSS worked, and the page's did not override it.
"I am outside the shadow.", red text (from page CSS), no blue border. The shadow's internal p rule did not leak out.

Step 4, Prove the boundary from JavaScript

Add this to:

Open the browser console. Confirm fromPage is null and fromRoot is the paragraph element.

Step 5, Flip to closed mode and observe the difference

Change one line in:

Now add this check:

The visual rendering is identical, the paragraph is still blue and still encapsulated. The only change is that host.shadowRoot is null. Your own shadowRoot variable still works because you hold the reference from the attachShadow return value.

Step 6, Confirm DevTools sees both modes

Open the Elements panel in Chrome or Firefox DevTools. Look at. You will see a node in the tree regardless of whether mode is open or closed. DevTools uses privileged access that bypasses the mode flag. This is exactly why closed mode is not a security boundary.

Produce the artifact.

This is the complete, self contained demo that proves all the concepts. Save it as two files and open index.html directly in a browser (no server needed).

index.html

When you open index.html, the page shows:
Light DOM paragraph in crimson (page CSS works).
Open shadow paragraph in royal blue (shadow CSS works; page CSS blocked).
Closed shadow paragraph in dark orchid (same encapsulation, different color to distinguish).
Outside paragraph in crimson (shadow styles did not leak).

The log panel prints the JavaScript proofs verbatim. All assertions should match the expected values in the comments.

Pitfalls.

Pitfall 1, Calling attachShadow on a disallowed element

The fix: use div, section, span, or any other permitted element. If you are building a custom element (a tag with a hyphen), it is always permitted.

Pitfall 2, Calling attachShadow twice on the same element

You cannot attach more than one shadow root to a single element. The call throws a DOMException. If you need to update content, use or manipulate root1's children, do not try to re attach.

Pitfall 3, Expecting closed to hide the tree from DevTools

Many developers discover closed mode, assume it provides privacy from end users, then realize DevTools shows the tree anyway. This is intentional. DevTools has privileged access that does not go through host.shadowRoot. Do not use closed mode to hide anything you genuinely need to keep secret from the user's own browser.

Pitfall 4, Thinking closed mode is a different encapsulation tier

Style encapsulation works identically in open and closed modes. Both modes block page CSS from entering and shadow CSS from leaving. The mode flag affects only one thing: whether host.shadowRoot returns the root or null. If you are choosing closed "to make encapsulation stronger," you are solving the wrong problem.

Pitfall 5, Losing the closed root reference

If you use closed mode, you must store the returned root somewhere your own component code can reach it, typically in a WeakMap keyed on the host, or in a closure. Discarding the return value of attachShadow in closed mode means you have permanently locked yourself out of your own tree.

A common pattern for library authors:

Pitfall 6, innerHTML on the host, not the root

The shadow root and the host element's light DOM children are separate. Setting innerHTML on the host element itself does not affect the shadow tree. (Those light DOM children can be projected via slots, covered in L04, but they are not the shadow tree.)

Pitfall 7, Trying to change mode after attachment

mode is set at attachment time and is permanently fixed. shadowRoot.mode is a read only property. There is no way to convert an open root to a closed one or vice versa after the fact. Plan your mode choice before you call attachShadow.

Terms used.

Host element, The regular DOM element to which a shadow tree is attached. It continues to exist in the outer document while carrying a private internal tree.

Shadow root, The ShadowRoot object returned by attachShadow. It is the root node of the shadow tree, analogous to document for the main document. All shadow content is appended here.

Shadow tree, The full subtree of nodes living under the shadow root. These nodes are encapsulated from the outer document.

Light DOM, The ordinary document tree. Nodes in the light DOM are not encapsulated by default. From the perspective of a shadow host, its own light DOM children (placed by consumers of the component) are also sometimes called "light DOM" to distinguish them from the shadow tree., The method that creates and attaches a shadow root to a host element. Returns the ShadowRoot. Takes a required mode option of or., Shadow root mode in which host.shadowRoot returns the ShadowRoot. The root is accessible to any script that has a reference to the host., Shadow root mode in which host.shadowRoot returns null. The only way to access the root is via the reference returned by attachShadow at creation time. Does not affect style encapsulation or DevTools visibility.

host.shadowRoot, The public read only property on an element. Returns the attached ShadowRoot if mode is open, null if mode is closed or if no shadow root is attached.

shadowRoot.host, The back reference from the shadow root to its host element. Always set, regardless of mode.

Shadow boundary, The conceptual line between the shadow tree and the outer document. CSS selectors and document.querySelector do not cross it by default. Events crossing it are subject to retargeting (covered in L06).

Encapsulation, The property that styles, IDs, and DOM queries are scoped to their tree and do not leak into or out of the shadow boundary.

Going deeper.

The natural experiment to run next is breaking encapsulation deliberately, not through a bug, but through the language features designed for it. CSS custom properties  and inherited CSS properties (, color with inherit) pass through the shadow boundary by design. You can set a custom property on the host and read it inside the shadow tree.

Try adding this to your demo:

The paragraph will turn hotpink, even though the shadow boundary is intact. This is not a flaw, it is the designed communication channel for theming components from outside. L03 maps all of these boundary permeations precisely: what the boundary blocks, what always leaks through (inherited properties), what leaks through by convention (custom properties), and how adoptedStyleSheets lets you share style objects efficiently between a document and its shadow trees without duplicating CSS text.

Next rung becomes L03: What the Boundary Blocks (and What Leaks Through), inherited properties, custom properties, and adoptedStyleSheets as the performant style sharing mechanism.


Part 7. Style Dom Encapsulation.

What the Boundary Blocks (and What Leaks Through).
The shadow wall has windows: encapsulation stops selectors and IDs, but inherited CSS and custom properties flow straight through by design.

Tier: Novice Lesson handle: Build a card component whose internal styles are fully scoped, expose a custom property for outside theming, inherit the page font naturally, and share the stylesheet via adoptedStyleSheets.

Intuition.

Picture a glass walled office inside an open plan building. The office has its own furniture and its own lighting rig, nobody from the floor can rearrange the chairs or fiddle with the lamps. That is what the shadow boundary does to CSS selectors and DOM queries: they bounce off the glass.

But the office is not a sealed vault. The temperature of the building flows in through the HVAC system. If the building is warm, the office is warm too, you cannot stop that without a separate climate control unit. That is inherited CSS: color, and the rest of the 30 or so properties that cascade by inheritance rather than by selector matching. They are set on an ancestor, they propagate downward through the composed tree, and the shadow boundary does not interrupt that propagation.

Now add a second metaphor: the building manager paints colored stripes on the floor to tell each office what accent color their signage should use. Every office picks up the stripe beneath it. That is a CSS custom property, a variable that inherits through the DOM tree, shadow boundaries included, because the spec says custom properties always inherit.

The key insight is that the shadow boundary is a selector firewall, not a value firewall. Rules (selectors + declarations) cannot cross it from outside. Values that propagate by inheritance, including every CSS custom property, can.

What's actually happening.

The shadow tree as an inheritance participant.

When the browser computes a style for a shadow tree element, it resolves inherited values by walking up the composed tree, the flattened merge of the light DOM and all shadow trees. The host element  sits in the light DOM tree and has its own computed styles. Its direct shadow tree children inherit from it, exactly as if the shadow root were a normal DOM node. There is no special exception for shadow roots in the cascade: inherited properties flow down, full stop.

The CSS specification is explicit: the top level elements of a shadow tree inherit from their shadow host.

Which properties inherit.

CSS properties are categorized at specification level as either inherited  or non inherited. The inherited ones include:
Typography: color, font,
List,
Table,
Visibility: visibility, cursor,
Others: direction, quotes, speak (speech),

Non inherited properties, background, border, margin, padding, width, height, display, position, overflow, and so on, do not cross the boundary. A rule in the outer document does not magically apply inside your shadow tree (this trips up nearly everyone at some point).

Custom properties (CSS variables) always inherit.

Custom properties, those beginning with, are defined by the CSS Custom Properties spec to always be inherited, regardless of whether they appear on an element or its ancestors. That means.is available inside any shadow root on the page. No configuration required. The component author simply writes:

This is the canonical theming contract for web components: the component author decides which custom properties to read, the consumer sets them from outside. The boundary blocks random outer selectors from overriding internals; the custom properties tunnel through intentionally.

Scoped selectors and ID isolation.

Rules written inside a shadow root match only against that shadow tree's descendants. A rule in the shadow does not match a element in the light DOM. Conversely, a rule in the outer document does not match elements inside any shadow tree.

IDs work the same way. A shadow tree element with does not conflict with a light DOM element with. will find the light DOM one only. The shadow host's finds the shadow one. Each shadow root is its own ID namespace.

This scoping is why you can safely write plain, inside a shadow root without prefixing or BEM, there is no global collision risk.:host and:host.

A shadow root's stylesheet cannot use the custom element's tag name to style the host from inside (the element does not know what tag it was registered under). The solution is the pseudo class:

matches the shadow host, the element itself, but only when evaluated from within that shadow root's stylesheet. Used in any other context it matches nothing.

is a conditional variant: it matches the host only if the host also matches selector. This lets you write state dependent host styles:

There is also, which matches the host if any ancestor in the composed tree matches selector. It is useful for theme switching (e.g. ) but has had uneven implementation history, check browser support tables before relying on it.

adoptedStyleSheets: sharing one parsed object.

The conventional way to add styles to a shadow root is a element inside the shadow tree. That is simple but has a cost: if you have 50 instances of on a page, the browser parses the same CSS text 50 times and stores 50 separate CSSStyleSheet objects.

adoptedStyleSheets solves this. You create one CSSStyleSheet object in JavaScript and assign it to as many shadow roots (or the document itself) as you like. The browser parses it once and shares the single internal representation across every adopter. The API:

CSSStyleSheet constructor, replaceSync (synchronous), and replace (returns a Promise) are all part of the Constructable Stylesheets spec. As of early 2023, all three major engines (Chromium, Firefox, Safari) support this API. Check MDN's compatibility table for exact minimum versions before targeting older browsers.

Live mutation is free: calling after adoption immediately updates every shadow root that has adopted the sheet, no re assign required.

You can also layer multiple sheets:

The sheets compose in array order, with later sheets winning specificity ties. This maps cleanly onto a base/theme architecture.

as a parser level building block.

The element is the HTML parser's way of holding inert markup. Its content is parsed but not rendered, not part of the live document tree, and not queryable by normal document.querySelector. You clone it when you need a stamp of its content:

deep clones the template content fragment. You get a fresh copy per instance while the parser work happens only once. This is why pairs so naturally with shadow roots: one parse, many instances.

is covered in depth in L04, but its presence here is intentional: and are the parser level primitives that make shadow DOM composition ergonomic.

The workflow (copy this).

This procedure builds the card component described in the lesson handle from scratch. Run each step in sequence in a plain file (no build tools needed).

1. Create the HTML file scaffold:

2. Create, define the component with a:

3. Open the file in a browser and observe:
The card's body text is in Georgia, inherited from through the boundary.
The card's body text is, also inherited.
The card header uses the purple, tunneled through from.
The rule with in the outer document did not affect the shadow div.
Open DevTools becomes Elements becomes expand becomes becomes inspect. Its computed background is purple, not hotpink.

4. Verify the adoptedStyleSheets sharing:

Add a second card to the HTML:

Both cards share the exact same CSSStyleSheet object (you can verify: returns true).

5. Test live mutation:

Open the browser console and run:

Both cards immediately get the red dashed outline, one mutation, all instances updated.

6. Test custom property override on a specific host:

In the HTML, add an inline custom property override on one card:

The custom property on that specific host element takes precedence over the value in the cascade. The other cards remain purple.

Produce the artifact.

Below is the complete, self contained artifact for this rung. Save it as and open it directly in any modern browser.

What to look for when you open this in a browser:

Pitfalls.

Pitfall 1: Expecting non inherited properties to cross over.

Symptom: You set on in your global CSS and wonder why elements inside your shadow root have wrong box model behavior.

Cause: is non inherited. The selector does not reach into shadow roots, and would not inherit anyway.

Fix: Set it explicitly inside the shadow root's stylesheet:

Or set it on and use on children, but since inheritance for is off by default, you need to declare both sides explicitly.

Pitfall 2: Trying to style the host from the outer document using element internals.

Symptom: You write in the outer document hoping to change the header inside your component. Nothing happens.

Cause: is a shadow internal class. The outer document's selectors cannot reach it.

Fix (for component authors): Expose a custom property and read it inside. Or expose a CSS part (covered in L07). Outer documents can style or, they cannot reach internal class names.

Pitfall 3: Forgetting that custom elements are by default.

Symptom: Your custom element renders inline, squished, or wrapping unexpectedly.

Cause: Unknown/custom elements default to. The browser does not know to make your element a block until you tell it.

Fix: Always set (or flex, grid, etc.) on:

Pitfall 4: Mutating adoptedStyleSheets by push vs reassignment.

Symptom: You call and it has no effect.

Cause: adoptedStyleSheets is a FrozenArray in the spec, its setter is what triggers the browser's internal update. Calling on the returned array mutates a copy that the browser never sees.

Fix: Always assign a new array:

Pitfall 5: Confusing specificity with outer rules.

Symptom: An outer rule like beats your in the shadow stylesheet and you cannot figure out why.

Cause: Outer rules that target the host element directly can win the cascade because they apply to the same element and outer rules have normal cascade priority over shadow rules of equal specificity. Per spec, a rule in the shadow stylesheet loses to an outer rule of the same or higher specificity.

Fix: Use for defaults. Accept that the host element's appearance is legitimately overridable from outside, that is a feature, not a bug. For properties that must not be overridden, avoid relying on alone; instead set them on internal elements  which are fully shielded.

Pitfall 6: Using tags inside templates for shared components.

Symptom: Performance profiling shows repeated style parsing as the component mounts many times.

Cause: Each element in a cloned template is re parsed by the CSS engine for each shadow root instance.

Fix: Use adoptedStyleSheets. Create the CSSStyleSheet once at module scope (outside the class definition), call replaceSync once, and assign the shared object in the constructor. The browser parses the CSS string exactly once regardless of how many instances you create.

Terms used.
Shadow boundary, The barrier between a shadow tree and the rest of the document. Selector matching does not cross it from either direction; inherited CSS values and custom properties do.
Inherited property, A CSS property defined by the specification as. Its computed value propagates to child elements automatically through the composed tree, including across shadow roots. Examples: color.
Non inherited property, A CSS property that does not propagate downward by default (e.g., background, border, margin, padding). Must be explicitly set on each element that needs it.
CSS custom property, A property whose name begins with, defined using CSS Custom Properties (Level 1). Always inherited, always crosses shadow boundaries, and acts as the primary theming mechanism for web components. Also called a "CSS variable" (technically the variable is the var function that reads the property).:host, A CSS pseudo class valid only inside a shadow root's stylesheet. Selects the host element (the custom element itself).:host(selector), A conditional form of that applies only when the host element also matches selector. Used for attribute driven or class driven state styling from inside the component.:host context(selector), Matches the host if any ancestor in the composed tree matches selector. Useful for dark mode or theme class detection. Check current browser support before using.
Composed tree, The conceptual flattened tree the browser produces by merging the light DOM and all shadow trees. Inheritance and event bubbling operate on the composed tree., An HTML element whose content is parsed but kept inert (not rendered, not queryable from the live document). Cloned via when you need a stamped instance., A placeholder inside a shadow tree that the browser fills with projected light DOM children at render time. Covered fully in L04.
Constructable Stylesheet, A CSSStyleSheet object created directly in JavaScript via, without a or element. Populated via replaceSync or replace.
adoptedStyleSheets, A property on ShadowRoot (and on Document) that accepts an array of CSSStyleSheet objects. All listed sheets are applied to the shadow root. Assigning the same sheet object to multiple shadow roots shares one parsed representation across all of them., Synchronously replaces all rules in a CSSStyleSheet with those parsed from cssText. Triggers immediate re rendering in all shadow roots that have adopted the sheet., Asynchronous version of replaceSync; returns a Promise. Use when the CSS text might be large or fetched from a resource.
ID namespace, Shadow roots form isolated ID namespaces. An inside a shadow root does not conflict with an in the light DOM or in another shadow root. document.getElementById only searches the light DOM.

Going deeper.

What to practice next:
Extend the card component to read a second custom property, try for border radius and for the body text size. Notice how the fallback value in keeps the component sensible when the property is not set.
Add a rule that switches the card from a box shadow to an outline style. Then add to one of your HTML instances and watch it respond.
Create a second stylesheet  and use to layer a dark mode theme. Call from a toggle button to switch themes live.
Open the browser DevTools and select an internal shadow element. Expand the "Computed" panel and observe the inherited properties arriving from the outer document. This makes the inheritance model concrete and visible.

Bridge to L04, Slots: Projecting Light DOM Into the Shadow:

You have now met as a placeholder. The next rung makes it the central subject: how named and default slots work, how the browser builds the flattened tree, and, crucially, who owns and can style slotted nodes (spoiler: the outer document retains ownership, and that creates a styling contract you need to understand before writing any serious component API).


Part 8. Slots And Composition.

Slots: Projecting Light DOM Into the Shadow.
The component author cuts the holes; the consumer fills them: slots are the browser's built in composition primitive for web components.

Tier: Novice Lesson handle: Build a with a named header slot, a default body slot, and fallback text, then open DevTools and articulate which nodes live in light DOM vs shadow DOM, and wire a slotchange handler that logs assignedElements.

Intuition.

Imagine a picture frame store. The store (the component) makes frames in standard sizes and sells them as finished products. But the store does not pick the photo that goes inside, that is your job (the consumer). You bring your own photo, drop it into the frame, and the result looks like a unified object. The photo did not move into the store's workshop. You still own it. You can take it back out at any time and put it in a different frame. The store only defined where the hole is.

Shadow DOM slots work exactly like that. The component author declares elements inside the shadow tree, named holes in the frame. The page author writes children on the custom element in the ordinary document, those are the photos. The browser creates a flattened tree for rendering that looks like the photos are inside the frame, but in the actual DOM each node remains exactly where it was created. Light DOM children are owned by the outer document. Shadow DOM slots are owned by the component. The browser holds them together at paint time without actually moving anything.

This is the foundation of component composition. It is how a dialog, a card, a tab panel, or a data table can let you plug in arbitrary content without surrendering encapsulation. And it is the source of the most common novice mistake: assuming that because slotted content renders inside the component, it can be styled by the component. It cannot, not without a dedicated styling API you will meet in L07.

What's actually happening.

The two trees and the flattened tree.

Every shadow host maintains two conceptually separate trees at once:
The shadow tree, the internal structure you wrote in attachShadow; owned by the component.
The light DOM (also called the "light tree" or "composed children"), the element's actual children in the outer document; owned by the page.

Neither tree is visible to the other's CSS or JavaScript queries by default. But the browser needs to produce a single thing to render. It does this by computing the flattened tree: it walks the shadow tree, and wherever it finds a, it substitutes the slot's assigned nodes in place. The result is what you see in DevTools under "Computed" layout, and what the browser paints. No node moved; the flattened tree is a virtual view, not a structural change.

Light DOM children are assigned to shadow slots; neither tree changes structurally, only the flattened tree, used for rendering, merges them.

Declarative (automatic) slot assignment.

The default mode. You create a shadow root with, the slotAssignment defaults to. Assignment then follows two rules:
A light DOM child with is assigned to the shadow slot with.
A light DOM child with no slot attribute is assigned to the default slot, the element that has no name attribute.

A node can be assigned to at most one slot. Text nodes and elements both qualify; comment nodes do not participate in slot assignment.

Fallback content.

If no light DOM nodes are assigned to a slot, the slot renders its own children as fallback content. The moment at least one node is assigned, the fallback is suppressed entirely, it is all or nothing per slot.

Fallback content is part of the shadow tree and is therefore styled by the component's own styles. This is the one place you can fully style slot related content.

slotchange event.

The element fires a slotchange event whenever its set of assigned nodes changes: when nodes are first slotted in, when they are removed, or when they are replaced. The event does not fire for mutations inside slotted nodes (e.g., changing text content of a slotted ). It fires on the slot element itself and bubbles within the shadow tree, but it does not cross the shadow boundary via normal bubbling, you add the listener to the slot element or to the shadow root.

assignedNodes and assignedElements.

Two methods on HTMLSlotElement let you inspect the current assignment programmatically:

assignedElements is the one you will reach for most often: if you are building a tab panel and need to know how many children were slotted in, text nodes between tags are noise.

The option matters in nested component scenarios: if a slot inside your component is itself filled by another slot from an even outer document, resolves through all layers and gives you the ultimately rendered nodes.

The reverse lookup: element.assignedSlot.

Any light DOM node can ask which slot it is currently in:

Returns null if the node is not currently assigned to any slot.

Imperative (manual) slot assignment.

The declarative system covers most cases, but there are situations where you want to programmatically decide which shadow slot a node goes into, for instance, assigning by element id rather than by a slot attribute, or dynamically reordering content.

For this you create the shadow root with:

Then you call with the nodes you want:

The assign method replaces the slot's entire assignment on each call (it is not additive). To clear a slot, call with no arguments.

Important constraint: you cannot mix modes. A shadow root with ignores slot attributes entirely. A shadow root with the default mode ignores calls. They are mutually exclusive per shadow root.

As of mid 2025, assign reached Baseline Widely Available status (Chrome/Edge 92+, Firefox 92+, Safari 16.4+). Check the MDN compatibility table for the latest picture before shipping to production.

Why slotted nodes are styled by the outer document.

This is the single most important fact in this lesson. When the browser computes styles for a slotted node, it treats that node as if it were still in its original position in the outer document, because it is. The slotted node inherits from its outer document ancestors. The component's block does not apply to it (with the narrow exception of, which you will cover in L07).

This means:
A color or set on the page's body will reach slotted content via inheritance.
A component internal rule will not affect a slotted, the selector lives in the wrong tree.
Custom CSS properties (variables) set on the host do bleed through, because they are inherited properties, the same crack in the wall from L03.

If you find yourself writing component styles that accidentally work on slotted content, you are almost certainly relying on inherited properties, not selector penetration.

The workflow (copy this).

Here is the exact procedure to build and inspect.

1. Create the HTML harness

Open a plain file (no build tools needed):

2. Define the component

Create:

3. Open in browser and observe

Open the HTML file in a browser. You should see:
First dialog: custom header, body paragraph, two buttons.
Second dialog: the fallback "Dialog" heading (from the shadow tree), plus the loading paragraph.

Notice that the rule inside the component's has no effect on the slotted. The outer page's does apply. The fallback in the second instance will be hotpink, because that actually lives in the shadow tree.

4. Inspect in DevTools

Open DevTools and find in the Elements panel. Expand it. You will see the shadow root (marked ) and, separately, the light DOM children listed as normal children of the element. The light DOM and are not inside the shadow root in the tree, they sit alongside it.

Look at the Styles panel with the slotted selected: you will see page level rules applying. No shadow tree rules appear.

5. Verify slotchange in the console

On page load, each slot fires slotchange once when its initial nodes are assigned. You should see three log entries from the first dialog (header, default, actions) and one from the second dialog (default only, header slot received no nodes so no event fires, but you do see it receive fallback). Inspect the assigned arrays in the console.

6. Call assignedNodes and assignedElements manually

In the DevTools console:

This difference, assignedNodes includes whitespace text nodes, assignedElements does not, is why you should default to assignedElements for logic that counts or iterates children.

Produce the artifact.

Here is a complete, standalone you can use as your submission for this rung. Fill in the TODO comments, then verify each checkpoint listed below.

Completion checklist:
First instance shows slotted, slotted, and slotted buttons.
Second instance shows fallback "Dialog" heading and the loading paragraph.
DevTools shows the is a light DOM child of, not inside.
The outer page h2 color rule applies to the slotted heading; the component's h2 rule does not.
slotchange fires on page load and logs the assigned elements; you can read the output.
assignedElements and assignedNodes return different lengths for the default slot (due to whitespace text nodes).
You can articulate in one sentence why the component's cannot style the slotted.

Pitfalls.
Expecting component styles to reach slotted content.

Mistake: Writing a rule like inside the component's block and wondering why it has no effect.

Why it happens: Selectors in the shadow tree can only match nodes that live in the shadow tree. The slotted lives in the outer document. The selector never matches.

Fix: Use inherited CSS custom properties  or (L07). If you need unrestricted styling, that content belongs in the shadow tree, not in a slot.
Counting children too early.

Mistake: In the constructor (or even in connectedCallback before slotchange), calling and getting an empty array, then deciding no content was provided.

Why it happens: Slot assignment happens asynchronously relative to the constructor. By the time connectedCallback runs, light DOM children may not yet be assigned to slots.

Fix: Wait for the slotchange event. Put your "what was slotted" logic in the slotchange handler, where you are guaranteed the assignment is current.
Confusing the flattened tree with the real DOM.

Mistake: Querying from inside the component and expecting to find slotted elements.

Why it happens: querySelectorAll on a shadow host by default searches the light DOM, not the shadow tree, and not the flattened view. You get back the raw light DOM children, which can surprise you when the shadow tree also has elements.

Fix: To query the shadow tree, use. To get slotted nodes, use. These are different operations for different purposes.
Assuming slotchange fires for mutations inside slotted nodes.

Mistake: Wiring a slotchange handler to detect when the user changes text inside a slotted or modifies children of a slotted.

Why it happens: The event name sounds like "content changed", but it tracks only whether a node is added/removed from the slot's assigned set, not changes inside those nodes.

Fix: For mutation tracking inside slotted content, use MutationObserver on the light DOM node itself, or use event delegation.
Leaving a slot attribute on a non child element.

Mistake:

Why it happens: The slot attribute only works on direct children of the shadow host. A nested descendant with will be ignored; the shadow host never sees it.

Fix: Only direct children of the custom element can carry a slot attribute. If you need to group things, wrap them in a container that is itself a direct child.
Trying to mix declarative and imperative assignment.

Mistake: Creating a shadow root with the default and then calling expecting it to work alongside slot attribute based assignment.

Why it happens: The two modes look orthogonal at first glance.

Fix: They are mutually exclusive. only works when attachShadow was called with. Pick one model for a given component.
Expecting slotchange to cross the shadow boundary in normal event flow.

Mistake: Adding the slotchange listener on the shadow host element from outside the component and expecting it to fire.

Why it happens: slotchange bubbles within the shadow tree but does not pierce the shadow boundary by default (it is not ).

Fix: Add the listener on the slot element itself (inside the shadow tree), or on this.shadowRoot. External consumers who need to know about slot changes should be told via a custom event that you explicitly dispatch with.

Terms used.
Light DOM, The ordinary children of a custom element, written by the page author in the outer document. They stay in the outer document's tree regardless of how they visually render.
Shadow tree, The internal DOM tree attached to a shadow host via attachShadow. Owned by the component, encapsulated from the outer document.
Slot, A element inside the shadow tree that acts as a placeholder. The browser substitutes the slot's assigned nodes when rendering.
Named slot, A slot with a name attribute (e.g., ). Accepts light DOM children that carry the matching attribute.
Default slot, A element with no name attribute. Accepts all light DOM direct children that do not carry a slot attribute.
Slot assignment, The browser's act of pairing a light DOM node to a specific slot element. Happens automatically in mode based on the slot attribute; happens programmatically in mode via.
Fallback content, The children of a element, rendered only when no nodes are currently assigned to that slot.
Flattened tree, The virtual combined tree the browser produces by substituting assigned nodes into slot positions. Used for rendering, layout, and style inheritance. Not a structural change to either DOM tree.
slotchange event, Fires on a element when its set of assigned nodes changes (nodes added, removed, or replaced). Does not fire for mutations inside assigned nodes.
assignedNodes, Method on HTMLSlotElement. Returns the nodes currently assigned to the slot, including text nodes. Accepts to resolve through nested slots.
assignedElements, Method on HTMLSlotElement. Like assignedNodes but returns only Element nodes, filtering out text and comment nodes.
assignedSlot, Property on any DOM node. Returns the element the node is currently assigned to, or null., Shadow root option that switches to imperative assignment, requiring to populate slots. Mutually exclusive with declarative slot attribute assignment., Method on HTMLSlotElement (only in manual mode). Accepts a variadic list of nodes and sets them as the slot's assigned nodes, replacing any previous assignment., CSS pseudo element that lets a component style its direct slotted children (covered in L07). Mentioned here for orientation; not used in this lesson.

Going deeper.

Read: MDN, Using templates and slots for the canonical reference. javascript.info, Shadow DOM slots, composition for a walkthrough that visualises the flattened tree step by step.

Practice: Add a fourth slot named to. Wire its slotchange handler to toggle a CSS class on the div (via this.shadowRoot.querySelector) depending on whether any nodes are assigned. This forces you to bridge between the slot introspection API and imperative DOM manipulation inside the shadow tree, the most common real world pattern.

Experiment with: Rewrite the component so the header slot is populated imperatively. Add a header attribute on the element, observe it via attributeChangedCallback (from L05, a preview), and call when it changes. Notice how that completely decouples the consumer from the slot attribute convention.

Bridge to L05: Now that you can compose a component's content through slots, the next question is: when does the component know it has been connected to the document, and how does it react to its own attributes changing? That is the custom element lifecycle, connectedCallback, disconnectedCallback, attributeChangedCallback, and the subtle rules about the constructor. L05 builds a full custom element that owns both its shadow tree and its slot based API.


Part 9. Custom Elements Lifecycle.

Custom Elements and Their Lifecycle.
The heart of the story: Build a real, reusable element with a correct lifecycle, then watch it survive being defined after it already exists in the HTML.

Tier: Intermediate Lesson handle: A self contained element that reflects attributes to properties and back, reacts to attributeChangedCallback, cleans up listeners in disconnectedCallback, and survives being defined after it already appears in the HTML (upgrade).

Intuition.

Think of a custom element class the way you think of a blueprint for a contractor. The blueprint says: "This room needs a load bearing wall here, two windows, and a skylight." The blueprint is the class. Every house built from that blueprint is an instance, a DOM element.

The lifecycle callbacks are the contractor's checklist items that fire at specific moments: when the room is first framed (constructor), when it is attached to the building (connectedCallback), when it is torn out (disconnectedCallback), when it moves to a different building (adoptedCallback), and when a specification on the blueprint changes, "make the skylight bigger", (attributeChangedCallback).

The critical twist: the blueprint might be delivered after some houses are already half built. The city inspector (the browser) has been holding those unfinished rooms in a neutral "unknown element" state, waiting for the blueprint to arrive. The moment it does, every existing instance is upgraded in place. This is not a special mode, it is the normal path for any page that parses HTML before JavaScript finishes loading, which is almost every real page.

What's actually happening.

Two kinds of custom elements.

The spec defines two flavors:
Autonomous custom elements, extend HTMLElement directly, use a brand new tag name. These are the workhorse and the only kind covered in depth here.
Customized built in elements, extend a specific built in like HTMLButtonElement and are used with. Safari has never implemented these and has no plan to do so. Until a polyfill or cross browser support arrives, avoid them for any production work. Stick to autonomous elements.

Valid names.

The custom element name must:
Contain at least one hyphen
Start with a lowercase ASCII letter
Not be one of a short reserved list (, )

The hyphen rule is the important one. It lets the parser cheaply distinguish custom elements from current and future HTML elements (which the spec guarantees will never contain a hyphen in their tag name). userAvatar is illegal. is fine.

The registry.

customElements is a global CustomElementRegistry. You call to bind a tag name to a class. Each name can be defined only once, a second call for the same name throws.

The constructor.

The constructor runs when the element is created via, or during an upgrade. It has hard rules baked into the spec:
You must call super as the first statement, with no arguments.
You must not read or write any attributes. In the non upgrade case, the element has no attributes yet. Relying on them here ties you to upgrade behavior only and breaks createElement.
You must not add children. appendChild in the constructor throws from the parser's perspective.
You may attach a shadow root (this.attachShadow).
You may set up event listeners.
You may set internal state / default values.

The rule of thumb: the constructor sets up the component's structure, not its content. Content comes from attributes and children, which arrive later.

connectedCallback.

Fires every time the element is inserted into a connected document (i.e., one that is reachable from document). "Every time" matters, if you move an element via appendChild from one parent to another it fires again. Conversely, inserting into a detached fragment does not fire it.

This is where you should:
Fetch remote data
Start timers or subscriptions
Read initial attribute values and render

Always pair setup here with teardown in disconnectedCallback.

disconnectedCallback.

Fires every time the element is removed from a connected document. Use it to cancel subscriptions, remove global event listeners, and clear timers. A missing disconnectedCallback is a classic memory leak vector, a ResizeObserver or setInterval keeps the element alive long after it left the DOM.

adoptedCallback.

Fires when the element is moved from one Document to another, for example, from the main page into an 's document via. Uncommon in practice, but the hook exists if you need to re register document scoped listeners after the move.

attributeChangedCallback.

This is the reactive heart of custom elements. Signature:

It fires when a watched attribute is added, changed, or removed. The browser does not watch all attributes, only those you declare in the static observedAttributes getter. Unobserved attributes change silently.

oldValue is null when the attribute is first added; newValue is null when it is removed. Both are always strings, the DOM has no typed attributes.

Attribute/property reflection.

HTML attributes are strings in the DOM. JavaScript properties can be any type. Reflection is the pattern of keeping them in sync by wiring the attribute side to attributeChangedCallback and the property side to get/set accessors that call this.setAttribute / this.removeAttribute.

The canonical shape:

With this in place a consumer can use either surface:

Both paths converge at attributeChangedCallback, giving you one canonical render site.

Watch out for infinite loops. If your setter calls setAttribute and your attributeChangedCallback calls the setter, you have a cycle. Guard it:

Upgrade timing and customElements.whenDefined.

When the HTML parser encounters and the definition has not been registered yet, it creates an HTMLElement instance with the tag name stored but no custom behavior. This is an upgrade candidate. The moment runs, the browser:
Finds every existing upgrade candidate for that name in all connected documents.
Runs the constructor on each (passing the existing element as this via a special internal path).
Fires attributeChangedCallback for each observed attribute that already has a value.
Fires connectedCallback if the element is currently connected.

Steps 3 and 4 happen in order, so by the time connectedCallback fires during an upgrade, attributeChangedCallback has already run for the element's initial attributes. This means you can safely read this.name inside connectedCallback rather than re parsing attributes yourself.

returns a Promise that resolves with the constructor when the definition is registered (or immediately if it already is). Use it to safely wait before accessing custom element specific APIs from outside:

You can also use to imperatively upgrade all candidates in a subtree, useful when you've built a fragment of HTML in a string and appended it before the definition was ready.

An element occupies exactly one lifecycle state at a time; attributeChangedCallback and adoptedCallback fire as self transitions without ever leaving Connected.

The workflow (copy this).

Follow these steps to build and verify a correct custom element from scratch.

1. Create the HTML file first, with the element used before the script.

This forces you to think about and verify the upgrade path immediately rather than discovering it months later:

2. Scaffold the class with a minimal constructor.

Open the page. In DevTools, inspect the elements, they now have shadow roots. The upgrade happened.

3. Add observedAttributes and attributeChangedCallback.

4. Add a render method that uses the current attribute values.

Keep render idempotent, calling it twice should produce the same output as calling it once.

5. Add connectedCallback and disconnectedCallback.

6. Add the property accessors.

7. Verify the upgrade path.

In the console on the already loaded page:

8. Verify cleanup.

Produce the artifact.

Below is the complete, self contained. Copy it verbatim, then open the companion HTML above in a browser to see the upgrade path in action.

Companion HTML (index.html):

Pitfalls.
Reading attributes in the constructor.

Fix: Move all attribute reads to connectedCallback or attributeChangedCallback. The constructor may not even have attributes populated yet.
Forgetting to return from attributeChangedCallback when nothing changed.

An call will trigger attributeChangedCallback with identical old and new values. If render is expensive, guard it:
Setter becomes setAttribute infinite loop.

Fix: Either keep attributeChangedCallback as the single source of truth and never call the setter from it, or add the guard shown in the artifact.
Adding event listeners in the constructor without removing them.

Fix: Add global listeners in connectedCallback, remove in disconnectedCallback. Listeners on this or the shadow root are scoped to the element and do not need manual cleanup.
Not binding this for listener references.

this. onResize evaluated twice produces two different function objects unless you bind once in the constructor:
No hyphen in the element name.

The parser treats hyphen free names as unknown HTML elements, not upgrade candidates, so the spec rejects the registration outright. You will get a immediately.
Registering the same name twice.

In module systems with hot reload you can hit this easily. Guard the call:
Using customized built ins without a polyfill.

This works in Chrome and Firefox but silently does nothing in Safari, the element is just a plain. Unless you ship or equivalent, avoid customized built ins for user facing components.
connectedCallback fires for detached then reconnected elements, treat it as re entrant.

Fix: Clear any previous state before setting it up again:
Assuming upgrade has run before whenDefined resolves.

resolves when the definition is registered, but individual existing elements in deep document trees may still be queued for upgrade if the browser has not ticked yet. For most practical cases this is not an issue, but if you need to guarantee an element has been upgraded before accessing its custom API, call imperatively first, or query it after.

Terms used.
Autonomous custom element, A custom element that extends HTMLElement directly and introduces a new tag name containing a hyphen. Fully cross browser.
Customized built in element, A custom element that extends a specific built in like HTMLButtonElement, used via the attribute. Not supported in Safari as of 2025 without a polyfill.
CustomElementRegistry, The global singleton (window.customElements) that maps element names to class constructors and exposes define, get, whenDefined, and upgrade., Registers a class as the implementation for a given tag name. Triggers upgrade of all existing candidates in connected documents.
Valid custom element name, Must start with a lowercase ASCII letter, contain at least one hyphen, and not be one of a short reserved list.
Constructor rules, The element constructor must call super first, must not read or write attributes, and must not append children. Shadow root attachment and event listener wiring are allowed.
connectedCallback, Lifecycle method called each time the element is inserted into a connected document. The correct place to start side effects.
disconnectedCallback, Lifecycle method called each time the element is removed from a connected document. The correct place to tear down side effects.
adoptedCallback, Lifecycle method called when the element is moved to a different Document via document.adoptNode., Lifecycle method called when an observed attribute is added, changed, or removed. oldValue/newValue are strings or null., A static getter returning an array of attribute name strings. Only attributes in this list trigger attributeChangedCallback.
Upgrade, The process by which a pre existing "unknown element" DOM node gets its custom element class applied retroactively once customElements.define runs.
Upgrade candidate, A DOM element whose tag name matches a not yet defined custom element name; the browser holds it and upgrades it when the definition arrives., Returns a Promise that resolves with the constructor once the named element is defined (immediately if already defined)., Imperatively upgrades all upgrade candidates within a given subtree. Useful after building HTML strings and appending them.
Attribute/property reflection, The pattern of keeping a DOM attribute and a JavaScript property in sync using getAttribute/setAttribute in the getter/setter and routing changes through attributeChangedCallback.
Loop guard, A conditional in a property setter  that prevents the setter becomes setAttribute becomes attributeChangedCallback becomes setter infinite cycle.

Going deeper.

Practice: Add a loading boolean attribute to (present = loading, absent = not). Implement it as a reflected boolean property following the HTML convention: calls, and calls. Boolean attributes are the most common attribute type you will get wrong the first time.

Read:
WHATWG HTML spec §4.13, Custom elements, the authoritative source; the requirements section for the constructor is especially worth reading verbatim.
MDN, Using custom elements, the practical overview.
MDN, covers the Promise shape and the upgrade companion.

Bridge to L06: You now have a fully functioning element that manages its own internals. But the moment a user clicks inside that shadow root, something subtle happens to the event: the browser rewrites the target before the event crosses the boundary. The next lesson, Events Across the Boundary: Retargeting and composed, explains why that happens, how to control it with the composed flag, and how to design a clean custom event surface as your component's outward contract.


Part 10. Event Model Retargeting Composed.

Events Across the Boundary: Retargeting and composed.
The border patrol rewrites your passport: targets are silently rewritten at the shadow boundary to protect internal structure, and composed decides whether your event gets through at all.

Tier: Intermediate Lesson handle: Add a CustomEvent to a component that fires with so a listener on document catches it, then prove retargeting by logging event.target (the host) vs (the real internal node).

Intuition.

Imagine your component is a vending machine installed in a shopping mall. When a customer presses the internal "dispense" button deep inside the machine, what the mall's security camera sees is not "the button inside unit 42 was pressed." It sees "vending machine 42 reported an activity." The internal button is private. The machine's external face is the public identity.

That is precisely what Shadow DOM does with events. A click on a inside your shadow tree bubbles up the DOM as usual, but the moment it crosses the shadow boundary and enters the outside world, the browser rewrites event.target to point at the host element (your custom element). External listeners never learn which internal node fired the event. The machine's internals stay private.

This is called event retargeting, and it is not a bug or an oversight. It is the event system's contribution to the same encapsulation contract that shadow trees provide for styles and IDs.

There is a second, related question: should the event cross the boundary at all? Some events, load, unload, DOMContentLoaded, are deliberately confined. Others cross freely. Your own CustomEvents are trapped by default. The composed flag is the switch that lets an event escape.

Understanding retargeting and composed is what separates developers who are confused when an event listener on document suddenly sees the wrong target from developers who design their component's event contract with intention.

What's actually happening.

The composed path vs. the retargeted target.

When an event is dispatched, the browser computes two separate things:
The composed path, the full list of every node and shadow root the event will travel through, from the originating node up to the window. This list is fixed at the moment of dispatch and never changes.
event.target (and event.currentTarget), these are adjusted per listener. Every time the event crosses a shadow boundary on its way up, the browser recalculates what event.target should look like from the perspective of the current listener's scope.

The API that exposes the full path is. It returns an array of EventTarget objects from origin to root. The first element, is the true originating node, the raw button inside your shadow tree.

There is one important caveat: if the shadow root that contains the originating node was created with, then composedPath returns an empty array to any listener outside that root. Closed mode enforces strict encapsulation even at the path inspection level. Open mode (the default in most codebases) leaves composedPath fully readable.

The event's target is rewritten at each shadow boundary it crosses; composedPath alone preserves the true origin.

The composed property.

Every event carries a boolean composed property. When composed is false, the event stops at the shadow root, it never exits the shadow tree, so no listener outside the host element ever sees it. When composed is true, the event crosses all shadow boundaries it encounters on its way to the document root.

For native browser events, most high level UI events are composed by default. A few are not. The practical breakdown (verify against current MDN for specifics, as the list has evolved):

The key insight is that composed and bubbles are independent. A event (like native focus) crosses shadow boundaries but does not bubble through the DOM tree, it goes directly from target to root without firing on intermediate nodes. A event bubbles freely within its tree but is swallowed at the shadow root boundary.

For your own CustomEvents, the default for both composed and bubbles is false. That means a custom event dispatched inside a shadow tree is completely invisible to the outside world unless you explicitly opt into both.

Retargeting in nested components.

Retargeting happens at every shadow boundary, not just the outermost one. If component A contains component B, and B fires an event, a listener on A's shadow root sees B's host element as event.target. A listener on the document sees A's host element as event.target. The closer the listener is to the origin, the more specific the target it sees.

This is compositionally sound: each layer sees only what its scope owns.

Dispatching from inside a shadow root.

There is one subtle rule about where you call dispatchEvent. A CustomEvent with must be dispatched on a node that is connected to the document (i.e., in the actual DOM) for composed traversal to work. Dispatching on a detached node produces no propagation at all. In practice this means you dispatch from a node inside the shadow tree (typically this in the custom element class, or a shadow root child), not from a bare JavaScript object.

The workflow (copy this).

The goal: build a custom element. Inside the shadow DOM there is a. When clicked, the component fires a public CustomEvent with. A listener on document catches it. We then prove retargeting by comparing event.target and.

Step 1, Scaffold the file

Create in a new folder. Everything lives in one file for the exercise.

Step 2, Define the custom element

Step 3, Add the document level listener

Step 4, Run it and inspect the output

Open the file in a browser. Open the DevTools console. Type in the textarea, click Save. You will see:

Step 5, Make retargeting visible on the composedPath

The exercise above dispatches on this (the host), so is already the host. To make the retargeting contrast visible, change the dispatch point to the internal button:

Now the document listener output becomes:

This is the retargeting contrast in its clearest form. event.target is what the boundary allows the outside world to see. is the raw truth.

Step 6, Verify containment with

Change the CustomEvent to:

The document listener fires nothing. Add a listener on the element itself:

This fires, because the host element is outside the shadow root, and the event bubbled up to it from inside the root. Actually, this is the one nuance worth pausing on: the host element sits in the light DOM, so a listener placed directly on the host sees bubbling events from inside the shadow tree before they would cross to the broader document. stops the event from propagating above the shadow root's boundary, not from reaching the host through bubbling.

Produce the artifact.

This is the deliverable for rung 6. Your finished file should demonstrate all four observable behaviors:

Save this as and open it in a browser. The console output proves:
Retargeting: event.target is the host, not the internal button.
composedPath escape hatch: reveals the true origin.
composed: true works: the document listener fires at all.
detail carries the payload: the component's public contract is documented in the event.

Pitfalls.

Pitfall 1: firing a CustomEvent with default options and wondering why no one hears it.

The component fires the event, nothing outside hears it, and there is no error. This is the single most common event bug in web component code.

Pitfall 2: reading event.target and getting the host when you expected an internal node.

You added a listener to document and logged event.target, expecting to see the button you clicked. You got instead. This is retargeting working correctly. If you need the originating node, use. If the shadow root is closed, composedPath returns an empty array, that is intentional.

Pitfall 3: dispatching from a detached node.

Always dispatch from a node that is part of a live, connected shadow tree or light DOM.

Pitfall 4: forgetting that focus and blur are composed but do not bubble.

Native focus and blur cross shadow boundaries  but they do not bubble through the DOM tree. This means a capturing listener on an ancestor catches them; a bubbling listener does not. focusin and focusout are the bubbling equivalents. If you are trying to detect focus changes from an ancestor in the light DOM, use focusin/focusout or a capturing listener.

Pitfall 5: mutating event.detail from the outside.

The detail object is passed by reference. Any listener can mutate it:

If your component reads detail after dispatch (unlikely but possible), it would see the mutation. The safe pattern is to shallow copy the detail before dispatching:

Pitfall 6: using indiscriminately.

Every event becomes part of your component's public API whether you intend it or not. Any ancestor in the page, including third party components, can listen for it. This couples your internals to the outside world. Design your custom event surface deliberately: fire composed events for things consumers genuinely need to react to (a save request, a selection change, a dialog close), and keep internal coordination events non composed.

Pitfall 7: confusing retargeting with event cancellation.

Retargeting does not stop the event. still works across the boundary. If you fire a event and the receiving listener calls preventDefault, your component's event.defaultPrevented will be true after dispatchEvent returns (because dispatchEvent is synchronous). You can check this to implement cancelable operations.

Terms used.
Event retargeting, The browser's mechanism of rewriting event.target (and event.currentTarget) to the nearest ancestor in the current scope, so that shadow tree internals are never exposed to listeners outside the boundary.
composed, A boolean property on Event that controls whether an event crosses shadow boundaries. true means the event travels through shadow roots into the light DOM. false (the default for CustomEvent) means the event is trapped within its originating shadow tree.
bubbles, A boolean property on Event that controls whether the event travels upward through the DOM tree after firing on its target. Independent of composed.
composedPath, A method on Event that returns the full ordered list of nodes and shadow roots the event traverses, from origin to window. The first element is the real originating node. For closed shadow roots, this returns an empty array to external callers.
CustomEvent, The standard Web API for creating application defined events. Accepts an init object with bubbles, composed, cancelable, and detail.
detail, The property of a CustomEvent that carries arbitrary data. It is set at construction time and readable by listeners via event.detail.
cancelable, A boolean event init option that, when true, allows listeners to call. After dispatchEvent returns, event.defaultPrevented reflects whether any listener cancelled it.
containment, The behavior where a non composed event stops at the shadow root boundary and never propagates into the light DOM. Listeners on the host element (which is in the light DOM) can still receive the event if it bubbles up to the host from inside the shadow tree.
delegatesFocus, An option on attachShadow  that automatically moves focus to the first focusable element inside the shadow root when the host receives focus, and causes the host to appear focused via styling. Relevant to the focus/blur quirks mentioned in the concept cluster.
Event scope, The tree context from which event.target is evaluated. Different listeners in different scopes see different (retargeted) values of event.target for the same event.

Going deeper.

Lit's event guide at lit.dev/docs/components/events covers the same territory with Lit specific idioms and is worth reading to see how a production component library applies these rules.

The pmdartus deep dive at pm.dartus.fr/posts/2021/shadow dom and event propagation/ is the most rigorous independent analysis of composed path behavior across nested shadows, re dispatching, and slotted content edge cases. Bookmark it.

For focus specifically, the Frontend Masters article on delegatesFocus explains the focus/blur quirks across roots in practical detail, shadow DOM focus behavior has more edge cases than any other event category.

Open WC's events guide at open wc.org/guides/knowledge/events/ gives the conservative community consensus: when in doubt about whether to use, think carefully about whether the event genuinely belongs to the component's public API.

The next rung (L07) turns the encapsulation lens around: instead of asking how events escape, you will ask how styles should enter., and custom properties form a versioned public styling API, the CSS counterpart to the deliberate event surface you just designed.


Part 11. Styling Contract Part Slotted Vars.

The Public Styling Contract:part:slotted, and Custom Properties.
Design through encapsulation, not around it: treat custom properties and named parts as a versioned public API that consumers can theme without ever touching your internals.

Tier: Advanced Lesson handle: Take an existing component and produce a documented styling API, theme tokens via custom properties, two named hooks, exportparts forwarding for a nested child component, and styling, then write consumer CSS that themes it without piercing private internals.

Intuition.

Imagine you are designing a high end espresso machine for a hotel chain. The hotel wants every machine to match their brand: copper accents, a specific display typeface, their logo colour on the steam knob. But you do not hand them the engineering schematics and say "modify the boiler directly." That would break the machine. Instead, you expose three knobs on the outside: a colour swap panel on the front, a replaceable logo badge, and a custom font slot in the display. The hotel can theme the machine completely without knowing, or risking, anything about the internal pressure system.

Shadow DOM encapsulation is the sealed machine. CSS custom properties are the colour swap panel: they inherit right through the shadow boundary from any ancestor, so the host document sets them and internal styles consume them. is the replaceable badge: you stamp a attribute on specific internal elements, and the outside world can apply CSS to exactly those named pieces, no more, no less. is the display font slot: it lets you style content the consumer has projected into your slots, with one hard constraint (more on that shortly).

The mental shift this lesson asks you to make is from "how do I stop my styles from leaking?" to "what is the public API my component exposes for styling?" That is an architectural question, not a technical one. The technical tools are straightforward; the discipline is in deciding what to expose and what to keep private.

What's actually happening.

CSS custom properties: inheritance punches through the boundary.

The Shadow DOM boundary blocks author origin CSS rules from matching shadow internal elements. It does not block inheritance. CSS custom properties (variables) travel with the cascade's inherited value mechanism, which is unaffected by shadow boundaries. When you write.those values are set on the host element and inherited by every descendant in the shadow tree, the same way or color would be. Internal shadow styles consume them with var:

The fallback (second argument to var) is your component's default. Always provide a fallback. Without one, the property resolves to the initial value, which may be invisible or broken if the consumer does not set the token.

This mechanism is intentional in the CSS specification. Custom properties are defined to inherit by default, and shadow encapsulation was designed to let them through. They are the primary theming primitive for web components.

and the part attribute.

is a CSS pseudo element introduced in the CSS Shadow Parts Level 1 specification. It lets document level styles target named elements inside a shadow tree. You opt specific elements in by stamping a part attribute on them:

A consumer can then style those elements from outside:

What permits: Any regular CSS property, layout, colour, typography, transitions, borders. The consumer gets real CSS power on that element.

What blocks: Pseudo elements and pseudo classes that descend further into the shadow tree. You cannot write to inject content into the shadow, and you cannot write to select children of the part. The pseudo element matches the single element; it goes no deeper. This is deliberate, it prevents consumers from using parts as a backdoor to pierce the whole tree.

An element can carry multiple part names (space separated), which lets you expose both a semantic name and a structural one:

exportparts: forwarding parts through nested shadow trees.

is "visible only to the parent DOM." If contains another custom element, say, the parts inside 's shadow are not reachable by the top level document with. The boundary nesting blocks it.

exportparts solves this. It is an HTML attribute placed on the inner host element (inside the outer component's shadow template) that explicitly re exports part names upward:

The value is a comma separated list of mappings. The document can now write:

You can also pass a name through unchanged: (no colon, no rename). Renaming is useful when you want to expose a stable external API name that is decoupled from whatever the inner component called its part internally.

exportparts has been supported across all major browsers since mid 2020 and is well established.: styling projected light DOM.

When a consumer puts content into your slot, that content stays in the light DOM, it is owned by the outer document, styled by the outer document's rules. From inside the shadow, gives you a limited reach outward to style slotted nodes.

The hard limit: matches only directly assigned nodes, the immediate children of the host that have been distributed into that slot. It cannot reach descendants of those nodes. This is not a browser bug; it is specified behaviour. The following does not work:

If a consumer slots in a and you want to style its children, the consumer must do that themselves with their own stylesheet, or you must use CSS custom properties to thread a value in that the slotted content's internal styles consume.

Specificity note: rules have lower specificity than equivalent rules in the outer document. If the consumer writes and you write inside the shadow, the consumer wins. Document level rules for light DOM content beat shadow internal rules. Design with this in mind, sets defaults, the consumer overrides them.

Why and are dead.

Earlier drafts of the Shadow DOM spec included (pierce one boundary) and (pierce all boundaries). Both were removed from the specification and have been unsupported in browsers for years. They were eliminated because they made encapsulation meaningless, you could reach into any shadow tree from any stylesheet. The current model (custom properties + + ) is intentionally more constrained. Do not reference them in new code, and do not rely on polyfills that emulate them.

The workflow (copy this).

This is a step by step procedure for designing a styling API on an existing component. Work through it every time you are about to ship a component that consumers will theme.

1. Audit your shadow template for themeable surfaces.

List every element a consumer might reasonably want to style differently: backgrounds, borders, typography, icons, interactive states. Be honest but conservative, every exposed surface becomes a commitment.

2. Categorise each surface as token, part, or private.
Token (custom property): The surface is about a value, a colour, a size, a duration. Tokens compose well and stay stable even if you restructure the template.
Part (named element): The surface needs arbitrary CSS rules, layout, multiple properties, pseudo states like. The element itself needs to be reachable.
Private: The surface is implementation detail. Exposing it would lock you into the current structure. Leave it unexposed.

3. Define your custom properties with fallbacks inside the shadow.

Use a component specific prefix  to avoid collisions with design system tokens or other components.

4. Stamp part attributes on opted in elements.

5. Add exportparts on any nested custom element children.

6. Write rules for projected content defaults.

7. Document the public API.

Write a comment block (or a separate doc file) listing every custom property (name, type, default, what it controls) and every part name (what element it maps to, what properties are reasonable to set). This is your versioned contract.

8. Write the consumer stylesheet that proves the API works.

Theme the component using only your documented tokens and parts. If you find yourself wanting to pierce the shadow, that is a signal to either add a token/part or accept that the surface should stay private.

Produce the artifact.

Below is a complete worked example. The component is, a card with a header, a body slot, and a nested component. Study each section.

The inner component.

The inner component exposes one part: img.

The outer component.

The consumer HTML.

The consumer CSS (the full styling contract, zero shadow piercing).

This consumer stylesheet themes the card completely. It never uses, or any direct class targeting inside the shadow. Every lever it pulls is explicitly offered by the component's public API.

Pitfalls.
Forgetting only matches direct children.

Mistake:

Fix: Style descendant elements from the outer document's own stylesheet (they are light DOM; your rules apply normally). Or inject a custom property that the slotted element's internal styles consume.
No fallback on var inside the shadow.

Mistake:

Fix:

Always supply the second argument. It is your component's default behaviour when no theme is applied.
Over exposing parts, locking yourself into the DOM structure.

Mistake: Stamping part on every, and layout wrapper in the template. Now renaming a class or splitting a into two elements is a breaking change.

Fix: Expose only semantically stable surfaces. A "header" is stable; a "layout grid row 2" is an implementation detail. Apply the same discipline you use for a public JavaScript API: the smaller the surface, the easier the maintenance.
Expecting to reach pseudo elements or descendants.

Mistake:

terminates the selector. Nothing can come after it in the chain. This is by design.

Fix: If you need a pseudo element or a child inside a part, consider whether the component itself should own that visual (add it to the shadow template with its own token), or expose a finer grained part.
Forgetting exportparts when wrapping another component.

Mistake: wraps which has. You expect consumers to reach. They cannot, it is not exported.

Fix:
Relying on specificity to override consumer styles.

Mistake: Writing expecting it to beat whatever the consumer wrote.

Fix: Do not fight this. styles are intentionally weaker than equivalent light DOM rules. Design your defaults conservatively and document them. The consumer owns their slotted content's styling.
Using the now dead and combinators.

Mistake:

These were removed from the specification years ago and do not work in any current browser. Do not reference them, do not polyfill them.
Token naming collisions with design system globals.

Mistake: Using generic names like inside your shadow styles. If the design system also defines, every shadow tree that uses your component inherits that value, which may be intentional or may be a surprise.

Fix: Namespace component tokens tightly. Consume broader design system tokens as defaults where appropriate:

This way the design system token is honoured if set, the component token overrides it, and a hardcoded fallback catches everything else.

Terms used.
CSS custom property (CSS variable): A property whose name begins with, defined and consumed with var. Custom properties inherit through the cascade including across shadow boundaries, making them the primary theming primitive.: The function that reads a custom property value. The second argument is the fallback, used when the property is unset or invalid.: A CSS pseudo element that matches a shadow internal element carrying a matching part attribute. Selectors cannot descend further past it; it targets one element only.
part attribute: An HTML attribute (space separated list of names) that opts a shadow internal element into the component's public styling API. Elements without part are unreachable from outside.
exportparts attribute: Placed on a shadow host element inside a shadow tree, this attribute re exports part names from nested components upward so ancestors can reach them with.: A CSS pseudo element used inside a shadow stylesheet to style projected light DOM nodes that have been assigned to a slot. Matches only directly assigned nodes, not their descendants.
Directly assigned node: A light DOM element that is an immediate child of the shadow host and is placed into a slot. The slotted node's own children are not directly assigned; they are distributed along with their parent.
Theming token: A CSS custom property treated as a named design value (colour, size, spacing) that the component exposes as a configuration lever for consumers.
Part governance: The architectural decision making process of choosing which shadow internal elements to expose as named parts, balancing consumer flexibility against component stability.
and: Deprecated, removed CSS combinators that formerly pierced shadow boundaries. No longer supported in any browser and should not be used.
adoptedStyleSheets: A property on ShadowRoot (and Document) that lets you assign a shared CSSStyleSheet object, the performant way to reuse shadow styles across many instances. Covered in L03.

Going deeper.

Read next:
CSS Shadow Parts Module Level 1, W3C Working Draft, the authoritative specification for, the part attribute, and exportparts.
MDN, concise reference with live browser support data. Check here, not this guide, for the current support table.
MDN, includes the direct child limitation clearly stated.
MDN: exportparts, the global attribute reference with mapping syntax examples.
Open a design system component you use (Shoelace, Lion, Spectrum Web Components) and read its part and custom property documentation. Notice what they chose to expose and what they kept private, that is the governance lesson in practice.

Practice:
Take any component you already own. Audit it against the workflow above. How many internal classes could become tokens instead? How many layout wrappers are stamped with part unnecessarily?
Try nesting two custom elements three layers deep and threading a part name all the way to the surface with exportparts. Inspect it in DevTools' Elements panel, Chrome and Firefox both render the computed parts chain visually.

Bridge to L08: You now have a complete public styling contract. The next gap is form participation and accessibility. A beautifully themed that does not report its value to a or expose the right ARIA role to screen readers is unshippable. L08, Forms and Accessibility: ElementInternals and the a11y Gotchas, closes that gap with the ElementInternals API for value/validity reporting and the cross boundary labeling and focus pitfalls that ship broken in most component libraries.


Part 12. Forms Accessibility Internals.

Forms and Accessibility: ElementInternals and the a11y Gotchas.
First class citizens: Make a custom element participate in forms and screen readers exactly like a native input, and know where the gaps still bite you.

Tier: Advanced Lesson handle: A form associated that submits with its, participates in constraint validation, restores on reset, exposes an ARIA role and label via ElementInternals, and is keyboard focusable, verified by reading its value out of FormData.

Intuition.

Imagine a government office that only accepts paperwork from employees on its official payroll. A contractor, even a brilliant one, cannot hand in a report directly. Someone has to vouch for them, stamp their work, and enroll them in the internal system. Until that happens, the contractor is invisible to every downstream process that relies on "real" employee submissions.

A custom element that renders a star picker is exactly that contractor. From the browser's perspective, is a generic HTMLElement. It does not appear in FormData, cannot trigger built in validation UI, and is ignored by assistive technologies that ask "what role does this control play?" No matter how sophisticated its shadow DOM looks, it is a stranger at the gate.

ElementInternals is the enrollment paperwork. When you call inside a form associated custom element, the browser hands you an ElementInternals object, a privileged back channel between your element and the form machinery and accessibility tree. Through it you can say "my current value is 3 stars", "I am invalid because nothing is selected", "I expose a slider ARIA role", and "my focusable surface is the first radio inside my shadow". The browser then treats your element identically to a native.

The catch: this back channel has uneven support across the accessibility side. The form integration (value, validity, reset, restore) is broadly available in all modern engines. The ARIA reflection side, setting role and attributes via internals.ariaRole and friends, has shipped in Chromium and is gradually landing in Safari and Firefox, but specific properties still have gaps depending on the browser version. Always verify against live MDN or caniuse before shipping. This lesson will tell you the model; the browser compatibility tables will tell you the current reality.

What's actually happening.

The two separate problems.

Custom elements fall short of native inputs in two independent ways:
Form integration, and are "listed", "submittable", "resettable", and "autocomplete capable" elements under the HTML spec. A generic custom element is none of those things. The browser's form submission algorithm simply skips elements that are not on those lists.
Accessibility tree membership, The accessibility tree is a parallel representation of the DOM that assistive technologies (screen readers, voice control, switch access) consume. Every element gets an implicit ARIA role derived from its tag name. and have no role at all; custom elements inherit that same nothingness. You can set as a content attribute on the host element, but that exposes your element's implementation detail to authors and creates the awkward situation where the author can accidentally override your default and break the widget.

ElementInternals is the spec's answer to both problems at once.

Opting in.

Form association is opt in. You signal it with a static class field:

Without this flag, attachInternals will still return an ElementInternals object, but the form related properties (form, name, type, validity, validationMessage, willValidate) will not be present, and the form lifecycle callbacks will never fire.

attachInternals and the ElementInternals object.

You call once, typically in the constructor. It returns an ElementInternals instance that is permanently bound to the element. Calling it a second time throws a DOMException. Store the result.

The ElementInternals object has two functional halves:

Form half, Sets the submission value. This is what ends up in FormData. The optional state argument is a separate internal state used for formStateRestoreCallback; if omitted, the state mirrors the value., Sets the validity state. flags is a partial ValidityState shaped object (e.g. ). message is the validation message shown in native UI. anchor is a focusable element inside the shadow to scroll to on invalid submission.
internals.validity, The current ValidityState (read only, reflects what you set).
internals.validationMessage, The current message (read only).
/, Same semantics as on a native input.
internals.form, The associated element (or null).
internals.labels, A NodeList of elements pointing at this element via for/htmlFor.

Accessibility half:
internals.role, Sets the implicit ARIA role (e.g., ). Equivalent to on the host, but as a default that authors can override from outside.
internals.ariaLabel, internals.ariaValueNow, internals.ariaValueMin, internals.ariaValueMax, internals.ariaValueText, and the full suite of reflection properties, All set the corresponding implicit ARIA properties. Like role, these are defaults; explicit content attributes on the host win.

The distinction between "content attribute" and "implicit default" is meaningful: if an author sets on the host, that wins over your. If they don't set it, the internals default is used. This gives you a safe way to provide sensible defaults without preventing customization.

Form lifecycle callbacks.

When, the browser calls four additional lifecycle callbacks on your class:

formResetCallback is where you reset your internal UI back to the default/empty state and call.

formStateRestoreCallback is where you parse state (whatever you originally passed as the second argument to setFormValue) and re apply it. The browser calls this during back forward navigation in some engines. For a rating input, you might pass the numeric value as state, then restore it here.

delegatesFocus.

When you call, you instruct the browser to delegate focus from the host element to the first focusable element inside the shadow root whenever the host receives focus. This means:
Clicking the host moves focus into the shadow automatically.
Tab navigation lands on the host but is then forwarded inward.
The host element matches and in the outer document, which matters for styling focus rings.

Without delegatesFocus, a click on a non focusable area of the host just drops focus, and you have to wire this manually.

The labeling problem.

works by looking up an element with in the same document. It cannot reach inside a shadow root. So:

The correctly associates with the host element, which is good, and means internals.labels will include it. But the label's click behavior (clicking the label focuses the input) depends on delegatesFocus to actually land inside the shadow. And a screen reader computing the accessible name for the internal focusable element inside the shadow will see the shadow input, not the host, which breaks the name computation unless you've propagated the label relationship inward.

There are three patterns to handle this:
Use delegatesFocus + internals.ariaLabel, Let the browser forward focus, and explicitly set internals.ariaLabel from the element's observed label attribute or via inspection of internals.labels. This is the most portable current approach.
Internalize the label, Put a in your shadow and ask consumers to pass label text as slotted content or an attribute. You control the association entirely within your component.
Cross root ARIA, There is an emerging proposal (ariaLabelledByElements and related id ref reflection) that allows ARIA attributes to reference elements across shadow boundaries. As of mid 2026, this is landing in browsers but is not universally available. Verify against MDN before relying on it.

ARIA reflection: the uneven terrain.

You can set ARIA properties on ElementInternals using JavaScript properties mirroring the content attributes:

The role and core properties have solid cross browser coverage. More esoteric properties, particularly id ref attributes like ariaActiveDescendantElement, and some of the boolean reflection properties, are less uniformly supported. Do not assume that because a property exists in the spec it works identically in all shipping browsers. The MDN compatibility table for ElementInternals is your authoritative source. Check it at the time of shipping.

The workflow (copy this).

This is the procedure for building any form associated custom element. Follow these steps in order.

1. Scaffold the class with the two required opt ins.

2. Set the initial form value and ARIA defaults in the constructor (after attachShadow).

3. Write a helper that updates both the UI and the form internals atomically.

4. Wire constraint validation via setValidity.

The third argument to setValidity is an "anchor" element inside the shadow. The browser will scroll it into view and focus it when the form is submitted with invalid data.

5. Implement the form lifecycle callbacks.

6. Handle the label attribute for accessible name propagation.

7. Verify with FormData.

Submit without selecting a rating, you should see the browser's native validation popover pointing at your first star. Select a rating and submit, you should see in the output.

Produce the artifact.

Below is the complete, runnable element. Drop it in a single file and open it in a browser with no build step required.

Verification checklist.

Run through each of these in the browser before calling it done:
Submit the form without selecting a star. Native validation popover appears pointing at the first star.
Select 3 stars, submit. output shows.
Select a rating, click Reset. Stars clear. Submit again without re selecting, validation fires again.
Tab to the host. Focus delegates into the first star. Arrow keys move the selection.
Disable the fieldset or add disabled to. Stars go dim; clicking does nothing.
In a screen reader, tab to the widget and confirm it announces a role (slider or equivalent) and the current value text.

Pitfalls.

Pitfall 1: Calling attachInternals before super.

attachInternals must be called after super in the constructor, and you can only call it once per element instance. The most common mistake is calling it twice (once in the constructor, once in connectedCallback). Store the result in a private field.

Fix: Call it in the constructor, store in, never call again.

Pitfall 2: Forgetting.

Without this static field, attachInternals still works and the accessibility half of ElementInternals still functions, but the form half is absent. The element will never appear in FormData, and internals.form will be null. No browser error is thrown; the form submission just silently ignores the element.

Fix: Always pair with attachInternals when building any kind of input control.

Pitfall 3: Setting form value with the wrong type.

setFormValue expects a string, a File, a FormData, or null. Passing a number (e.g., ) technically works in most engines because the value is coerced, but it is non standard and can cause subtle FormData comparison issues. Always stringify explicitly.

Fix: or null when empty.

Pitfall 4: Calling with an empty object to clear, but missing the message.

with no message and no flags clears all validity flags and marks the element as valid. However, if you call without a message string, browsers may throw or silently use an empty message. The message is required when any flag is true.

Fix: Always pass a non empty validation message as the second argument when any flag is set.

Pitfall 5: Assuming cross shadow focus works without delegatesFocus.

associates with the host by ID, so clicking the label fires a click event on the host. But focus from a click lands on the host itself, which is a equivalent and not itself focusable. Without, the focus disappears.

Fix: Always open the shadow with on any element that hosts a focusable control.

Pitfall 6: Assuming internals.ariaLabel is equivalent to on the host.

internals.ariaLabel sets an implicit accessibility property on the host, a "default" semantic that the accessibility tree uses when no corresponding content attribute exists on the element. It does not set as a DOM attribute. Inspecting the element in DevTools will not show in the attribute list. This is by design: it keeps the internal default out of the light DOM so authors can override it cleanly.

Fix: Accept this as correct behavior. Use it for defaults; let authors override via content attributes if they choose.

Pitfall 7: Shipping ARIA reflection properties without checking support.

Properties like internals.ariaActiveDescendantElement (which takes an element reference rather than an ID string) are part of the ARIA in HTML spec but lag behind core properties in browser implementation. Setting a property that doesn't exist on ElementInternals in a given browser silently does nothing; the property assignment is ignored.

Fix: For critical properties, check for existence before setting. More importantly, check the MDN compatibility table at ship time rather than relying on the spec or any article written more than six months ago. The landscape is moving.

Pitfall 8: Keyboard behavior inside the shadow.

delegatesFocus only handles delegation on focus entry. Once inside the shadow, keyboard events propagate normally through the shadow DOM. If you have multiple stars as individual elements, the Tab key will navigate between them, which is typically unwanted for a composite widget. The correct pattern is to make only one element tabbable at a time (the pattern: all buttons get except the active one which gets ), and handle Arrow keys yourself.

Fix: Implement roving tabindex. See the ARIA Authoring Practices Guide (APG) section on composite widgets for the canonical pattern.

Pitfall 9: Not implementing formStateRestoreCallback.

This callback is easy to overlook, but it is what makes your element behave correctly on back forward navigation in browsers that implement session history restoration. If you skip it, a user navigates back to a page with a partially filled form and your widget resets to empty while all native inputs restore correctly. This inconsistency is jarring and erodes trust in custom components.

Fix: Always implement it. Even a trivial implementation  is far better than nothing.

Terms used.
Form associated custom element, A custom element that opts into the HTML form machinery by declaring and calling attachInternals. It participates in form submission, validation, reset, and autofill just like native inputs.
ElementInternals, An object returned by that provides a privileged back channel between a custom element and the browser's form and accessibility subsystems. It is the single object that bridges both worlds., The ElementInternals method that sets the current submission value (what goes into FormData) and optionally a separate "state" used for form state restoration., The ElementInternals method that sets the constraint validation state. An empty flags object marks the element valid.
formResetCallback, Lifecycle callback fired when the associated form is reset. Responsible for returning the element's UI and submission value to the default state., Lifecycle callback fired when the browser wants to restore previously saved form state (e.g., on back forward navigation or autofill). reason is or., Lifecycle callback fired when the element's disabled state changes, including through a containing., Lifecycle callback fired when the element is associated with or dissociated from a form element.
delegatesFocus, An option for attachShadow that causes the browser to automatically forward focus from the shadow host to the first focusable element inside the shadow root whenever the host gains focus.
Implicit ARIA default, An ARIA role or property set via ElementInternals (e.g., ) rather than as a content attribute on the element. It acts as a default that authors can override from outside the component.
ARIA reflection, The JavaScript property interface for reading and writing ARIA attributes. Properties like ariaLabel, ariaValueNow, ariaRole mirror their content attribute equivalents (, role). On ElementInternals, reflection sets default semantics rather than content attributes.
Roving tabindex, An accessibility pattern for composite widgets (toolbars, radio groups, sliders with discrete steps) where only one child element has at a time, and Arrow keys move that designation between items. Prevents the Tab key from traversing every child individually.
internals.labels, A read only NodeList of elements associated with the custom element via the for/htmlFor attribute. Available on form associated custom elements.
Cross root ARIA, An emerging capability (partially landing in browsers as of 2026) that allows ARIA id ref attributes to reference elements across shadow root boundaries. Check current MDN documentation for exact support status.
Anchor element (in setValidity), The third argument to setValidity. Must be a focusable element inside the shadow root. The browser uses it to scroll into view and focus when the form is submitted with the element in an invalid state.

Going deeper.

Practice: Extend to support a name attribute and confirm that two elements with different names both appear in FormData. Then add a dynamically after the element is connected and verify internals.labels updates correctly.

Read: The ARIA Authoring Practices Guide's Slider Pattern for the full keyboard and ARIA contract a must fulfill. Then read the ElementInternals page on MDN and spend five minutes on its browser compatibility table, specifically the ARIA reflection rows, to know exactly where you can and cannot rely on the API today.

Explore the gap: Alice Boxhall's article "How Shadow DOM and accessibility are in conflict" (igalia.com) is the best single piece on why cross root ARIA has been so hard to solve. It explains the fundamental tension between encapsulation and accessibility tree relationships that no clean API has fully resolved yet.

Next rung: Lesson 9 closes the final major gap: Server Rendering with Declarative Shadow DOM. Everything you've built so far requires JavaScript to run before anything renders. Declarative Shadow DOM (the element) lets the browser parse and attach shadow roots directly from HTML, meaning your custom elements can appear correctly in the accessibility tree and paint on screen before a single byte of JavaScript executes. That changes the architecture of server rendered applications entirely.


Part 13. Ssr Declarative Shadow Dom.

L09, Server Rendering with Declarative Shadow DOM.
Closing the SSR gap: produce components whose shadow trees are present and styled before any JavaScript runs, then hydrate them without a flash or a double render.

Tier: Expert Lesson handle: Server render (or hand author) a component using so its shadow tree is present and styled before any JS runs, then hydrate it by defining the element and confirm no flash and no double render.

Intuition.

Picture a theatre where the set designer has to build the entire stage in the dark, then flip the lights on when the actors arrive. For years that was the web component story: the browser had to execute JavaScript before it could build a shadow root, so until that script ran, the component's shadow tree simply didn't exist. Users either saw a blank hole, or saw raw light DOM children unstyled and un encapsulated, the dreaded Flash of Unstyled Content (FOUC).

Declarative Shadow DOM flips that around. It lets the HTML parser itself build a shadow root while reading the document top to bottom, the same way it builds every other node. By the time the first pixel paints, the shadow tree is already there, styles applied, slots filled, DOM sealed. JavaScript shows up later, recognises the pre existing shadow root, and attaches behaviour without rebuilding anything. The lights were on before the actors even walked in.

The analogy that makes the mechanism click: think of as a blueprint envelope the browser usually ignores. Declarative Shadow DOM adds an instruction on the envelope, that tells the parser "don't ignore this one; tear it open right here and attach everything inside as a shadow root on the element above me." The envelope disappears; the contents become live DOM.

What's actually happening.

The historical problem.

attachShadow is an imperative call. It requires the JavaScript engine to be running. In a server side rendered document the HTML arrives as a byte stream, no engine running yet, so the shadow root cannot be created until the JS bundle loads, parses, and executes. On a slow connection or a device with a throttled CPU this can be hundreds of milliseconds, long enough to paint unstyled content.

Workarounds existed, hiding unupgraded elements with CSS like, inlining fallback styles into the light DOM, but they were hacks that leaked implementation details into markup.

The parser hook.

Declarative Shadow DOM (DSD) is specified in the HTML standard. When the parser encounters:

it immediately:
Creates a shadow root on with the requested mode.
Moves the template's children into that shadow root.
Removes the element from the DOM entirely.

This happens synchronously during parsing, before layout, before paint, before any script. The element has a fully formed shadow root from the moment the parser closes its tag.

The parser builds and paints the shadow tree before JavaScript runs; hydration only attaches behavior, it never rebuilds the tree.

Why innerHTML ignores declarative roots.

This trips up nearly everyone. If you set, nothing special happens, you just get an inert element sitting in the DOM. The parser hook only fires during the main HTML parsing pipeline (including document.write, the streaming parser, and DOMParser.parseFromString). Dynamically injected markup goes through a different, non streaming insertion path that deliberately skips the hook to avoid accidental security escalation. The same applies to insertAdjacentHTML.

The intended replacement for innerHTML in this world is setHTMLUnsafe (on Element and ShadowRoot), which does trigger declarative shadow root processing. The "Unsafe" suffix is honest: it performs no sanitization. For untrusted input, pair it with sanitization before calling it, or wait for the Sanitizer API to stabilise. is the static equivalent for parsing a full document string.

Serialization: getHTML and shadowrootserializable.

Going the other direction, taking a live DOM tree and turning it back into an HTML string that includes shadow roots, requires two things:

1. Mark the shadow root as serializable.

Either at attachment time:

Or declaratively in the template:

2. Call getHTML with the option set.

Without on the root, getHTML silently omits it even when serializableShadowRoots is set. This is intentional, components opt in to being serialized so they can control what internal structure they expose.

ShadowRoot itself also has a getHTML method that serializes just that root's content. Both methods are available in Chrome/Edge 125+, Firefox 128+, and Safari 18+. Check MDN for current status, this area has been evolving.

Hydration and upgrade ordering.

When JavaScript eventually runs and is called, the browser upgrades every already parsed in the document. The upgrade path detects that the element already has a shadow root and does not call attachShadow again, it simply calls the constructor (which must not call attachShadow if a root already exists, or it will throw). The connectedCallback fires, event listeners are attached, and the component is live.

Nothing is re rendered. There is no double render. The shadow tree from the server's HTML is adopted in place.

This is the key contract: the component's constructor must be idempotent with respect to the shadow root. Check this.shadowRoot before attaching:

Alternatively, many component authors move all imperative DOM work to connectedCallback, leaving the constructor to just the attachShadow guard.

Streaming and FOUC avoidance.

Because the parser processes inline, styles inside the shadow root are applied during the browser's first render pass, no extra round trip required. As long as critical styles live inside the shadow template (not in an external sheet that requires a fetch), there is no FOUC.

For inline critical CSS this is straightforward. For adopted stylesheets or external elements inside the shadow root, the same render blocking rules apply as they do in the light DOM: inside a shadow root will block rendering of that shadow tree until the sheet is fetched.

Browser support as of mid 2026.

The core feature (shadowrootmode parsing) reached Baseline Newly Available in August 2024, supported across Chrome 111+, Edge 111+, Firefox 123+, and Safari 16.4+. The serialization APIs (getHTML, setHTMLUnsafe, parseHTMLUnsafe) landed slightly later and have been stabilising through 2025, 2026.

Always verify the current baseline at caniuse.com/declarative shadow dom and on MDN before shipping, support tables for the newer serialization APIs in particular have been moving targets.

The workflow (copy this).

The following procedure takes you from zero to a server rendered component that hydrates cleanly. You need only a text editor and a browser.

1. Write the static HTML (the "server output").

Create index.html:

2. Open the file in a browser with JS disabled.

In Chrome DevTools: open the Command Palette (Cmd/Ctrl+Shift+P), search "Disable JavaScript", enable it, then hard refresh. The card should appear fully styled, border, layout, name, role, with no script running.

3. Confirm the shadow root is pre attached.

With JS still disabled, inspect in DevTools. You should see a node already present, containing the and elements. The element is gone.

4. Write the JavaScript upgrade.

Create:

5. Re enable JS and reload.

The card should look identical to the JS disabled version. Open the console: you should see "user card connected, shadow root mode: open". No visual flash, no layout shift.

6. Verify upgrade was adoption, not re render.

Add a temporary console.log inside the branch. It should NOT fire when DSD is present, only the connectedCallback log should appear.

7. Serialization round trip (optional verification).

Open the DevTools console and run:

You should get back an HTML string that includes wrapping the shadow contents, the exact format that could be sent over the wire from a server.

Produce the artifact.

Here is the full, self contained, copy paste ready artifact for this rung. Save it as two files and open index.html in a browser.

index.html.

Pitfalls.
Calling attachShadow unconditionally in the constructor.

Mistake:

When DSD has already created a shadow root, a second attachShadow call throws NotSupportedError. Always guard with.

Fix: check this.shadowRoot before attaching, or move all shadow DOM construction to a method called conditionally.
Using innerHTML to inject declarative roots dynamically.

Mistake:

The is parsed as an inert template element. No shadow root is created.

Fix: use setHTMLUnsafe which triggers DSD processing:

Or parse with for full document strings. Remember: both APIs skip sanitization. Only use with trusted content, or sanitize separately first.
Forgetting shadowrootserializable and wondering why getHTML is empty.

Mistake:

Without opting the shadow root into serialization, getHTML silently omits it.

Fix: add the shadowrootserializable attribute to the template, or pass to attachShadow.
Duplicating styles between the and the JS fallback.

Mistake: keeping the two in sync by hand leads to drift. The server sends one set of styles; the JS fallback renders slightly differently.

Fix: store the shadow DOM template as a shared string or a element in the document, and reference it from both paths:
FOUC from external stylesheets inside the shadow root.

Mistake:

The triggers a separate fetch. If the stylesheet hasn't loaded by first paint, content renders unstyled.

Fix for critical styles: inline them directly in the block. Reserve for non critical enhancements, or use adoptedStyleSheets post hydration:
Using the old shadowroot attribute name.

Before the specification stabilised, the attribute was named shadowroot (no mode). Chrome shipped that early form before it was renamed to shadowrootmode in the standardised version. All modern browsers use shadowrootmode. Do not use the old name, it may not parse, or may parse in a mode you don't intend.

Fix: always use or.
Trusting blog posts on support timelines.

The DSD specification changed significantly between 2022 and 2024 (attribute rename, serialization additions, setHTMLUnsafe). Many tutorials online describe an earlier draft. Support for getHTML, setHTMLUnsafe, and shadowrootserializable arrived later than the initial parsing support.

Fix: always check caniuse.com/declarative shadow dom and the MDN pages for each API before shipping. Use the "Baseline" badge as a quick signal but drill into per method support for the serialization APIs.

Terms used.
Declarative Shadow DOM (DSD), a mechanism allowing a shadow root to be declared directly in HTML markup, parsed by the HTML parser without JavaScript, using.
shadowrootmode, the attribute on a element that triggers DSD parsing; its value ( or ) sets the shadow root's mode. Do not confuse with the obsolete shadowroot attribute from pre standard drafts.
shadowrootserializable, a boolean attribute on (or the serializable option on attachShadow) that opts the resulting shadow root into serialization by getHTML., a method on Element and ShadowRoot that serializes the DOM to an HTML string, optionally including shadow roots that have been marked serializable. Unlike innerHTML, it can round trip shadow DOM structure., a method on Element and ShadowRoot that parses an HTML string and sets it as the element's content, with DSD processing (unlike innerHTML). Performs no sanitization, hence "Unsafe"., a static method that parses a full HTML document string with DSD processing and returns a Document, without evaluating scripts. Useful for server side serialization round trips and SSR tooling.
hydration, the process of attaching JavaScript behaviour (event listeners, lifecycle callbacks, observers) to DOM nodes that were already rendered by the server. In the DSD world, hydration does not re render the shadow tree, it upgrades the existing one.
upgrade, the browser's act of instantiating a custom element's class and calling its constructor and connectedCallback for elements that were parsed before ran. Upgraded elements that already have a DSD shadow root must not call attachShadow again.
FOUC (Flash of Unstyled Content), a rendering artifact where the browser paints content before its styles are applied, causing a brief visible jump. DSD eliminates FOUC for inline styled components because styles are applied during the initial parse.
serializable (shadow root property/option), the boolean flag on a shadow root (set via or shadowrootserializable attribute) that controls whether getHTML will include it in serialized output.
Baseline Newly Available, a signal from the web platform dx group indicating that a feature is available in all three major browser engines (Chromium, Firefox, WebKit) but may not yet be in all users' hands on older device update cycles. DSD reached this status in August 2024. "Baseline Widely Available" follows roughly 30 months later., the older parsing API; does handle DSD when called with as the MIME type (unlike innerHTML), though parseHTMLUnsafe is now preferred for this use case.

Going deeper.
MDN, Declarative Shadow DOM: the canonical reference for current attribute names, serialization API signatures, and per browser support tables. Always preferred over blog posts for exact API shapes.
MDN: serialization options and support matrix.
web.dev, Declarative Shadow DOM: Google's explainer, useful for the design rationale.
caniuse, Declarative Shadow DOM: live support table.
WICG discussion thread: the original proposal discussion, valuable for understanding what was explicitly ruled out and why.

Practice: take the artifact and build a second component, a, that renders a placeholder shimmer purely from DSD markup (no JS). Confirm it works with the network throttled to "Slow 3G" and scripts disabled. Then add a JS connectedCallback that removes the shimmer and reveals real content once data is loaded.

Bridge to L10: you now know how to produce and hydrate web components on the server. The final rung asks: when should you? L10, Interop and the Architect's Verdict, puts web components in the room with React, Vue, and Angular, maps exactly where the attribute/property/event impedance mismatches live, and gives you the framework for deciding whether the platform wins or a framework does.


Part 14. Framework Interop And Tradeoffs.

L10, Interop and the Architect's Verdict: When Web Components Win or Lose.
The boundary question: Web components are a platform primitive, knowing how to use them is table stakes; knowing when to use them is architecture.

Tier: Master Lesson handle: Write a one page decision memo for a concrete scenario (a design system shared across a React app and a legacy server rendered app) that recommends web components or framework components, names the specific interop costs, and defends the call.

Intuition.

Imagine you are building a single set of LEGO bricks that must work equally well in an IKEA showroom, a Walmart toy aisle, and a Japanese convenience store. Each retailer has its own shelf dimensions, labeling rules, and inventory system. The bricks themselves are universal. The packaging and connectors are not.

Web components are the bricks. They run natively in every browser, carry no framework runtime, and outlive any build tool fashion cycle. But every framework is a different retailer: React, Vue, and Angular each have their own opinions about how props flow, how events surface, how server rendering works, and how templates compile. "Universal" turns out to mean "needs a different adapter for each destination."

The previous nine lessons taught you how to build a correct web component, encapsulated shadow DOM, slots, lifecycle, events, styling contracts, ElementInternals, Declarative Shadow DOM. This lesson teaches you how to deploy that brick into a world that may not have read those same lessons, and how to decide, before writing a line of code, whether the platform primitive is actually the right tool for this job.

What's actually happening.

The attribute/property/event impedance mismatch.

Every framework communicates with DOM elements through the same three channels: attributes (strings serialized into HTML), properties (JavaScript values set directly on the DOM node), and events (DOM CustomEvents dispatched up the tree). Web components require all three. Frameworks each handle the three differently.

Attributes are universally supported. Every framework can write an HTML attribute. The constraint is that attributes are always strings. If your component needs to receive a rich object, a configuration bag, an array of items, a callback, an attribute cannot carry it. You must use a property.

Properties require direct DOM access. A framework that generates HTML strings (classic server rendering, email templates, static site generators) cannot set properties at generation time, properties only exist after JavaScript has upgraded the element. On the client side, Vue 3, Angular, and React 19 can all set properties, but the mechanics differ, and pre React 19 code cannot do it declaratively at all.

Events are where the most historical friction lived. Web components dispatch native CustomEvent objects that bubble through the real DOM. React, prior to version 19, ran its own synthetic event system: it normalized browser events and delegated them to the document root, but it did not listen for arbitrary custom events by name. To handle a event in React 18, you had to grab a ref to the element and call addEventListener imperatively in a useEffect. That is real boilerplate, and it breaks the declarative, component tree mental model React developers expect.

React 19: what actually changed.

React 19 was released in December 2024 and contains what the React team called "full support for custom elements." It is worth being precise about what that means, because the marketing is slightly ahead of reality.

Property assignment on the client. When you pass a prop to a custom element in JSX, React 19 first checks whether that key exists as a property on the live DOM instance. If it does (because the custom element has been upgraded and defined that property), React assigns the value as a property. If the key is not present as a property, React falls back to setting it as an attribute. This means that objects, arrays, and functions can now flow into web components declaratively in JSX, as long as the element has been registered and upgraded before React renders it. If the element upgrades after React has already processed the props (an upgrade ordering race), React will have written an attribute and the property setter will never be called.

Event handling. React 19 adds support for the on+EventName convention for custom events. Writing in JSX will attach a real to the DOM node, bypassing the synthetic event system entirely for custom element events. There is a subtlety: the casing. React maps onMyCustomEvent to the event name myCustomEvent (camelCase dropped, first letter lower cased). If your component dispatches (kebab case), React will not match it to any on prop. You must dispatch with a camelCase name, or continue to use a ref.

Hydration gap. As of early 2025, there is an open issue (React number 35446) where React 19 does not attach custom element event listeners during server side hydration, they are added on client render but missed on the hydration pass. Verify current React release notes before shipping SSR + web components together; this was an active bug at the time of writing.

Declarative Shadow DOM and React. React does not currently parse correctly. When React's server renderer emits such a template into the HTML stream, and the React client picks up that HTML for hydration, React treats the as an opaque DOM node rather than triggering the browser's DSD parsing. This produces hydration mismatches. The Lit team documented a workaround (rendering a real element on the server only, which the browser cannot parse as DSD in that context either), but as of mid 2025 there is no clean path for DSD inside React Server Components. Check React's changelog, this is an area of active development.

Vue 3: near native.

Vue 3 is the most comfortable framework to pair with web components. The critical step is compiler configuration: by default, Vue tries to resolve any tag it does not recognize as a registered Vue component, and emits a warning if it fails. You must tell Vue which tags are custom elements so it skips component resolution:

With that configured, Vue passes through the element transparently. Vue's uses the JavaScript in operator to check whether a key exists as a property on the DOM node, and if so it sets it as a property rather than an attribute, the same heuristic React 19 uses, but Vue has had it since Vue 3.0. Event binding with or works naturally because Vue attaches real DOM event listeners. Vue supports both camelCase and kebab case event names out of the box.

Vue 3 also offers a first class mode for authoring web components from Vue single file components via defineCustomElement, which compiles a file into a CustomElementConstructor you can register with customElements.define. This is useful for publishing a Vue authored component as a platform primitive.

Angular: explicit schema declaration.

Angular's template compiler validates all element tags against its component registry. An unknown tag is an error unless you declare a schema that relaxes that check. For web components you add CUSTOM ELEMENTS SCHEMA to the schemas array of your NgModule or standalone component:

CUSTOM ELEMENTS SCHEMA tells the compiler: "any tag with a hyphen is a valid element; do not validate its inputs or outputs against the registry." The tradeoff is that this disables template type checking for all custom elements in scope. A typo in a property name will not be caught at compile time. As of Angular 19 there is an open proposal (angular/angular number 62484) to allow narrower per element schema declarations; check current Angular release notes for progress.

Angular's property binding syntax sets DOM properties directly. Angular's event binding attaches real DOM event listeners. Both work correctly with web components. Angular also ships Angular Elements, which lets you export an Angular component as a web component, the symmetrical authoring path to Vue's defineCustomElement.

The Custom Elements Everywhere benchmark.

Rob Dodson's Custom Elements Everywhere project runs a standardized test suite against each major framework, measuring: can the framework pass primitives, pass objects, listen for custom events, and handle form integration. The scores are maintained against live framework versions. Before making an architectural decision, open that site and look at the current scores, they change as frameworks ship releases.

As of 2025: React 19 passes 100% (after the 19.0 release fixed the remaining tests). Vue 3 passes 100%. Angular passes 100%. Svelte, Solid, and most other modern frameworks also pass or come close. The era where "React does not support web components" was categorically true is over. The remaining friction is not in basic pass/fail, it is in the ergonomics and edge cases described above.

Build vs. buy: Lit and Stencil.

Lit (google.github.io/lit) is Google's production library for authoring web components. It wraps the raw APIs in a reactive property system, a tagged template literal renderer, and a lifecycle that maps naturally onto observedAttributes and shadow DOM. Lit adds minimal runtime overhead (roughly 5 kB minified and compressed) and generates standard custom elements, not Lit specific elements. Any framework can consume a Lit component the same way it consumes a hand authored one. Production design systems built on Lit include Shoelace (now Web Awesome), Adobe Spectrum Web Components, and IBM Carbon Web Components.

Stencil (stenciljs.com, from the Ionic team) is a compiler rather than a runtime. You write components in a TSX like syntax with decorators; Stencil compiles them to standard web components. Stencil's key differentiator for design system authors is automatic framework wrapper generation: from a single component source, Stencil emits a raw web component plus React, Vue, and Angular wrapper packages that expose the component with idiomatic framework APIs, typed props, native event types, the works. If your primary consumers are framework teams who want a zero friction DX, Stencil's wrapper generation is a meaningful advantage over rolling wrappers by hand.

Choosing between them:
Lit if you want minimal abstraction, a close to the platform programming model, and a large open source ecosystem of existing components to draw from.
Stencil if your team ships a design system consumed by multiple framework teams and you want the wrapper generation and the Ionic hardened toolchain.
Vanilla (no library) if your component count is small, you want zero runtime dependency, and you have already absorbed the raw API nuances from this curriculum.

The workflow (copy this).

Use this procedure when you are evaluating whether to build a new component (or design system) with web components.

Step 1, Map your consumers.
List every surface that will render this component: React SPA, Next.js SSR, Angular admin panel, legacy Rails ERB views, email templates, Storybook, documentation site. Write them down.

Step 2, Score each consumer against three axes.

Step 3, Identify your hard blockers.
Any consumer on React 17 or earlier? Web components require ref based workarounds for every property and event. A thin React wrapper resolves this but adds maintenance.
Any consumer requiring rich SSR + hydration with zero flash? DSD + React is currently risky. A framework native solution (Next.js Server Components + React components) will be more reliable today.
Any consumer that is a pure HTML email or a PDF renderer? Properties and shadow DOM do not exist there. Custom elements are not the right boundary.

Step 4, Evaluate the longevity argument.
A web component outlives any framework. If this design system will be consumed by teams whose framework choices may diverge over five years, the platform primitive approach gains long term value. If every consumer is and will remain React, the longevity argument weakens considerably.

Step 5, Choose a build strategy.
Pure platform, low component count: vanilla custom elements.
Platform + productivity: Lit.
Platform + multi framework DX: Stencil.
Single framework, deep integration needed: framework components (React, Vue, Angular) with a possible web component export layer if cross framework sharing is required later.

Step 6, Write the decision memo (the artifact below).

Produce the artifact.

The deliverable for this rung is a one page decision memo. Use the template below and fill in every bracketed section. A complete memo is your proof of mastery: it demonstrates that you can reason about tradeoffs at the architectural level, not just implement the API.

Decision Memo Template.

Worked example (filled in for the "shared design system" scenario).

Pitfalls.

Pitfall 1: Assuming React 19 "fully supports" web components, no caveats.
The React 19 announcement claims full support and passes the Custom Elements Everywhere test suite. But "passing the test suite" is not the same as "zero friction in production." The upgrade ordering race, the camelCase only event convention, and the open DSD hydration bug are real. Verify current React release notes before relying on any of these in production.

Pitfall 2: Setting CUSTOM ELEMENTS SCHEMA globally in Angular and forgetting about it.
A global schema declaration disables template type checking for all unknown elements across the entire module. A typo in a property binding will compile and fail silently at runtime. Scope it as narrowly as possible; add an integration test that verifies the binding actually reaches the component.

Pitfall 3: Dispatching custom events with kebab case names and expecting React to handle them declaratively.
React maps onMyEvent to myEvent (camelCase). If you dispatch, no React on prop will match it. You will get silent non handling. Establish a team convention: all custom events use camelCase names. Document this in your component's API contract.

Pitfall 4: Trying to use web components in a React Server Component context with rich properties.
RSC runs on the server, there is no live DOM, no custom element registry, no property setters. An RSC cannot pass an array to a web component property because the property does not exist in that context. Either (a) wrap the component in a boundary, or (b) design the component to accept JSON encoded attributes for all data that might come from a server rendered context.

Pitfall 5: Choosing web components because they are "the future" rather than because they solve a real problem.
The longevity and framework agnostic arguments are valid, but only when you actually have multiple frameworks or a genuinely multi decade component lifetime. For a single framework SPA team with a five year horizon, framework components will be more productive, better typed, better integrated with framework DevTools, and easier to hire for. The architect's job is to match the tool to the constraint, not to chase the most principled abstraction.

Pitfall 6: Forgetting that slotted light DOM is styled by the outer document.
When a consumer uses a web component inside a React or Vue component, the slotted content is still owned by the outer document for styling purposes (as established in L4). Framework scoped styles (Vue's, CSS Modules) will apply to slotted content; the component author cannot fully control the appearance of slotted nodes. This is not a bug, it is the specified behavior, but it surprises teams who expect the shadow root to be a total seal.

Pitfall 7: Shipping Stencil generated wrappers without testing them.
Stencil's wrapper generation is powerful but not magic. Generated React wrappers have been known to lag behind breaking changes in Stencil or React itself. Always run your own integration tests (a React app that actually mounts the wrapper and exercises its props and events) rather than trusting the generated wrapper implicitly.

Terms used.
Attribute/property impedance mismatch, The structural gap between HTML attributes (string only, available server side) and DOM properties (any JS value, available only after element upgrade), which forces consuming frameworks to choose one delivery path or the other.
Synthetic event system, React's prior event delegation model, in which React attached a single listener at the root and normalized browser events. Custom DOM events were not handled by this system in React 18 and earlier, requiring ref based addEventListener workarounds.
Upgrade ordering race, The situation in which a framework renders an element before customElements.define has run for that element's tag name. The element exists in the DOM as an HTMLElement with no custom properties or lifecycle, and any property assignments made before upgrade are silently dropped unless the custom element explicitly reads them at upgrade time.
Custom Elements Everywhere, Rob Dodson's open test suite and results dashboard (custom elements everywhere.com) that measures how well each major framework supports the Custom Elements API, updated as frameworks ship new versions.
isCustomElement, Vue 3 compiler option that accepts a predicate function; tags for which it returns true are treated as native custom elements and skipped during component resolution, suppressing "failed to resolve component" warnings.
CUSTOM ELEMENTS SCHEMA, Angular schema token that, when added to a module's or component's schemas array, suppresses template validation errors for any hyphenated element tag, allowing Angular templates to reference custom elements without registering them in the Angular component registry.
Declarative Shadow DOM (DSD), The server rendering mechanism from L9. Relevant here because React's hydration does not currently parse it correctly; it is safe to use in non React server rendered contexts (Rails ERB, plain HTML) but requires care or avoidance in React SSR pipelines.
Lit, Google's web components authoring library. Adds a reactive property system and a declarative template engine over the raw Custom Elements and Shadow DOM APIs. Produces standard custom elements consumable by any framework.
Stencil, Ionic's web component compiler. Accepts TSX with decorators source and emits standard web components plus optional framework specific wrapper packages (React, Vue, Angular) that expose the component with idiomatic typed APIs.
Framework wrapper, A thin framework native component (a React function component, a Vue SFC, an Angular component) that wraps a web component and re exports its API in framework idiomatic form: typed props, framework event bindings, optional typing via TypeScript generics. Used to smooth over the attribute/property/event impedance mismatch for framework teams.
defineCustomElement, Vue 3's API for compiling a Vue single file component into a CustomElementConstructor, allowing a Vue authored component to be exported as a standard web component.
Angular Elements, The package that wraps an Angular component in a custom element, enabling Angular components to be deployed as web components outside the Angular application context.

Going deeper.

Practice. Fill in the decision memo template for a real or plausible scenario you are familiar with. Resist the urge to make the answer obviously "web components win" or obviously "framework wins", find a genuinely hard case where the tradeoffs are in tension.

Read.
React 19 release notes and the Web Components section of the React docs (react.dev). The docs are now explicit about the property/attribute heuristic and event naming.
The Lit documentation (lit.dev), particularly the "Frameworks" section, which documents known integration patterns and workarounds for each major framework.
Custom Elements Everywhere (custom elements everywhere.com). Open it with live scores, not a cached snapshot.
The Stencil docs on output targets (stenciljs.com/docs/output targets), specifically the React and Angular output targets, to understand what wrapper generation actually produces.
Open issues in facebook/react and angular/angular tagged with "web components", they are the most accurate signal of the current rough edges.

Bridge to the full curriculum. This lesson is the capstone. The deliberate arc of the guide was: understand the boundary (L1, L3), learn composition (L4), build real elements (L5), master the event contract (L6), design a public styling API (L7), handle forms and accessibility (L8), and solve the SSR problem (L9). This lesson asks you to take all of it and translate it into a decision a real team can act on. The architect's verdict is not "web components are good" or "web components are bad." It is: "given these specific consumers, this specific data shape, this specific timeline, and this specific team, here is the right boundary, and here is why."


Part 15. Debug.

Shadow DOM: Debugging at Staff Level.
How encapsulated components actually fail, and the ordered moves that corner each failure before it eats your afternoon.

The thing that makes Shadow DOM bugs distinctive is that encapsulation, the feature you wanted, is also the thing hiding the bug from you. The boundary that keeps the page from reaching in also keeps you from reaching in during triage. Retargeting that protects your internals also rewrites the evidence in your event logs. Inheritance that lets you theme components also lets a value sneak across a boundary you assumed was sealed. A staff engineer debugging this layer is not smarter about CSS or DOM than anyone else, they're just disciplined about the specific ways this boundary distorts what they observe. This playbook is that discipline.

If you need the instruments referenced below, they live in tools; the underlying model is in concepts.

How this layer fails.

The characteristic failures of Shadow DOM cluster into a handful of shapes. Learn the shapes and you'll recognize a bug from its symptom before you've opened DevTools.
Encapsulation false negatives (a style you expected to apply doesn't). You wrote a rule in the outer page targeting something inside a component, and the selector was silently blocked at the boundary. Nothing errors; the rule just never matches. The mirror image also happens: a rule that reaches only top level projected nodes fails to touch their descendants, exactly as specified, and looks like a bug.
Encapsulation false positives (a style crosses that you thought was sealed). An inherited property, color, or a CSS custom property flows through the boundary via inheritance, not selector matching, and restyles your "isolated" component from outside. You assumed the wall was total; inheritance walks right through it.
Slot projection mismatches. Content you placed in light DOM doesn't appear, appears in the wrong slot, or appears unstyled by the component's own CSS. The root causes: a name that doesn't match any, a bare text node fed to a named slot, or the fundamental fact that slotted nodes stay in light DOM and are styled by the outer page, not the shadow tree.
Upgrade / timing failures. A custom element sits in the DOM as an inert unknown tag because its defining script hasn't run yet, or ran after a parse error. Or the element upgraded but the constructor illegally read attributes/children that didn't exist yet, or observedAttributes omitted the attribute whose change you're waiting on, so attributeChangedCallback never fires.
Event boundary failures. An event you expected on a parent never arrives because it wasn't composed and died at the boundary. Or it arrives, but event.target points at the host instead of the real internal node, because retargeting rewrote it, and your handler makes the wrong decision on that wrong target.
Form and accessibility invisibility. A custom element submits nothing because it isn't form associated. A shadow internal input has no accessible name because doesn't pierce the boundary. These fail silently, the component looks and behaves fine until a real submit or a screen reader reveals the void.
SSR / hydration mismatches. A server rendered component flashes unstyled before JS runs, or double renders, because the Declarative Shadow DOM path wasn't set up, innerHTML parsing won't upgrade templates, only the main parser and the unsafe parse APIs will.

The triage sequence.

The first fifteen minutes decide whether you spend one hour or five on the bug. Do these in order, and the order is not arbitrary, each step rules out a whole class of cause so the next step's evidence isn't polluted.
Does the shadow tree exist at all? Open the Elements panel with user agent shadow DOM shown and look for the marker under your host. No root means the problem is upstream of everything else, the element never upgraded, or your code never called attachShadow. Confirm with in the console. You look here first because a missing tree makes every downstream symptom (no styles, no events, no slots) a red herring.
Is the tree populated and shaped the way you think? With the root confirmed, expand it. Is the internal structure there, or empty? Are the elements present, and does the flattened tree show light DOM content projected into them? You check structure before styling because CSS questions are meaningless against a tree that isn't built yet.
Did the right rule win, and by which mechanism? Now, and only now, open the Computed tab. For a missing style, confirm whether your selector was blocked at the boundary (expected) or your / hook simply didn't match. For a leaking style, confirm whether it crossed by inheritance or a custom property (expected) versus some genuine escape. Styling is third because it's the step most polluted by the first two, a "style bug" on an empty or mis projected tree is not a style bug.
Are events crossing and landing where you think? If behavior rather than appearance is wrong, log and compare against event.target. This is fourth because event logic usually rides on top of a correct tree and correct projection; debugging it against a broken tree wastes the evidence.

You look at existence, then structure, then style, then behavior, outermost cause to innermost, because the boundary makes each layer capable of faking the symptoms of the layer below it.

Localizing the fault.

The core question in any hard bug is "how do I cut the search space in half." Shadow DOM gives you specific, cheap cuts.
Bisect across the boundary itself. The single most powerful cut: is the fault in the light DOM or the shadow tree? Move a suspect node from a slot into the shadow tree directly (or vice versa) and watch which behaviors change. If a styling problem follows the node into the shadow tree, it was an outer page styling issue; if it stays with the slot, it's projection. Because the boundary is the domain's defining seam, bisecting on it is almost always your fastest halving.
Bisect open vs. closed to test reachability. If you can't tell whether internals are even accessible, the mode answers it: flip a copy to open and see if host.shadowRoot gives you the tree. This doesn't fix anything, but it instantly tells you whether "I can't see it" is a mode problem or a genuine absence.
Bisect the lifecycle in time. For timing bugs, split "before defined" from "after defined" using. Run your suspect code once inside the whenDefined promise; if it now works, the fault was ordering, and you've halved the search from "everything" to "the load sequence."
Bisect the event path. composedPath is itself a bisection: it hands you the ordered list of nodes the event traversed. Walk it from the true source outward and find the exact boundary where the event stopped or where target got rewritten. You don't guess which listener misfired, the path tells you where to look.
Bisect the stylesheet set. For "styled here, unstyled there," compare adoptedStyleSheets on the working root and the broken root. The difference is your bug, one root is missing a sheet, or holding a stale one. Two console reads halve a whole class of theming mysteries.

The hard bugs.

These are the ones that eat afternoons. Each has a signature and a way a staff engineer corners it rather than flailing at it.
The late upgrade heisenbug. The element works when you refresh with DevTools open (slower load lets the script win the race) and fails on a cold production load. The tree is empty for a beat, then populates, or a constructor reads children that weren't parsed yet. Corner it by moving all DOM touching work out of the constructor and into connectedCallback, gating dependent code behind customElements.whenDefined, and reproducing under network throttling so the race actually loses the way it does for users. The bug hides when observed because observing it changes the timing, so you must force the slow path deliberately.
The inheritance leak. A component looks perfectly isolated in your test page and picks up a wrong color or font only inside one particular consumer. It's not a selector escaping, it's an inherited property or custom property flowing through the boundary from a parent context you didn't control. Corner it in the Computed tab: an inherited value shows up with no matching selector, which is the fingerprint. Fix it by explicitly resetting the property at if you want isolation, or by embracing it as your theming contract, but decide, don't leave it accidental.
The retargeting misfire. A delegation handler on a parent reads event.target, gets the host element for every event out of the component, and routes them all identically, so clicking any internal part triggers the same wrong action. It's insidious because the code is correct for normal (non shadow) DOM. Corner it by switching the handler to for the true source, and remember that composedPath is only readable from within the same scope as the root.
The silent form no op. Everything looks right, the component takes input, and then the submits with the field simply absent from FormData. The element was never form associated. Corner it by reproducing against a real and reading FormData, never trust the visual, then add, call attachInternals, and drive the submitted value through setFormValue. This bug cannot be seen; it can only be reproduced with an actual submit.
The SSR flash and double render. In production the component flashes unstyled, then a second copy appears and the first vanishes on hydration. The server output didn't use Declarative Shadow DOM, or it was parsed via a path (innerHTML) that doesn't upgrade templates. Corner it by inspecting the raw server HTML (view source, not the live DOM) to confirm the is present, and by verifying the shadow root was created serializable if you're serializing with getHTML. The live inspector lies here because by the time you look, JS has already reconciled, you must read the pre hydration bytes.

False trails.

Some symptoms in this domain reliably point people at the wrong cause. Know them so you don't burn an hour chasing a ghost.
"My outer CSS selector is broken." It's usually not broken, it's blocked. A selector that can't reach into a shadow tree isn't a syntax error, it's encapsulation doing its job. People rewrite the selector five ways before realizing no selector will ever cross. The fix is, a custom property, or restructuring, not a better selector.
"The slot is empty." The almost never fails to project valid, matching content. The real cause is a name mismatch, or you handed a named slot a bare text node, or the content is there but styled by the outer page (which you forgot owns it) so it looks wrong rather than absent. Check assignedElements before you suspect the slot machinery.
"The event listener is buggy." When an event doesn't arrive, the listener is rarely at fault, the event just wasn't composed and died at the boundary, so no listener could ever have caught it. And when an event fires on the "wrong" element, the listener isn't misreading, retargeting genuinely rewrote target to the host. Both send people rewriting handler logic that was fine.
"It works in DevTools, so it's flaky/random." Timing bugs that vanish with DevTools open aren't random; the open inspector changed the load timing enough for the script to win the upgrade race. Calling it "flaky" is how the real ordering bug survives. Reproduce with throttling instead.
"Closed mode is protecting us, so the leak must be elsewhere." Closed mode is not a real barrier, determined code and DevTools both still reach the tree, and it blocks your debugging more than any attacker. Trusting it as a security boundary sends you looking for leaks anywhere except the wide open door.

When to stop debugging.

Root causing is a luxury that a live incident may not afford you. A staff engineer knows when to stop understanding and start stabilizing, and how to do it without destroying the evidence they'll need tomorrow.

Mitigate first when the boundary is the blast radius. If a component is breaking a critical flow, a form that won't submit, a control that swallows clicks, and you have a rollback to the last good build, take it. Web components are especially rollback friendly because the failure is usually contained to the one custom element; you rarely need to unwind unrelated state. Ship the rollback, restore the flow, then debug the removed version in a calm branch.

Reach for the cheap mitigation before the deep fix. If an inheritance leak is disfiguring a component, an explicit reset at stops the bleeding in one line while you investigate the real theming contract. If a race is intermittently blanking an element, gating the risky work behind whenDefined stabilizes users' experience even before you fully understand the ordering. These aren't the final fix, they're the tourniquet.

Preserve evidence while you stabilize. The failures that vanish under observation, late upgrades, hydration flashes, are exactly the ones you'll fail to reproduce later if you don't capture them now. Before you roll back, grab the raw server HTML (view source, not the reconciled live DOM), a Performance/network trace of the cold load that shows the race losing, and a console dump of composedPath or adoptedStyleSheets for the failing instance. The pre hydration bytes and the cold load timing are gone the instant you deploy the fix; the reconciled DOM you can always re derive. Capture the ephemeral, then stabilize.

Know that "can't reproduce" is a signal, not a dead end. In this domain, non reproducibility usually means the bug is timing or environment shaped, the upgrade race, the hydration path, an engine specific ARIA reflection gap. If it won't reproduce with DevTools open, that itself narrows it to a timing cause and tells you to throttle. Don't close it as unfixable; close it as timing until proven otherwise.

See also.
Tools, the instruments this playbook puts into an ordered sequence.
Concepts ladder, the model of the boundary that every failure here distorts.
Accessibility, the a11y tree and labeling failures that shadow boundaries introduce.
Design systems, where the styling contract and decisions become organizational, not just technical.
Browser rendering pipeline, how the flattened tree becomes paint, and where SSR/hydration timing lives.


Part 16. Tools.

Shadow DOM: Tools.
The staff engineer's instrument panel for encapsulated components, what to reach for when a shadow boundary is hiding the truth from you.

Shadow DOM is a domain where your normal instincts lie to you. The DOM you see in a console.log is not the DOM the renderer painted. The event.target you read is not the node that was clicked. The stylesheet you edited is not the stylesheet that applied. Every tool below exists to close one of those gaps between what you believe and what the browser actually did. Learn them before you need them, because the moment a component misbehaves in production is exactly the moment you have no patience left to learn a new inspector panel.

If any term here is unfamiliar, climb the concepts ladder first, this doc assumes you already know what a shadow root, a slot, and a flattened tree are.

The toolbox at a glance.

Core tools, deeply.

DevTools Elements panel.

What it is. The rendered tree inspector, but with one setting flipped: turn on "Show user agent shadow DOM" in DevTools settings. Now every marker becomes visible, both the browser's own (on native, and friends) and yours.

How a staff engineer actually uses it. Not to "look at the HTML", to reconcile three trees that beginners assume are one. The light DOM (what you authored), the shadow tree (what lives under the root), and the flattened tree (what the renderer composed for layout and paint, with slotted nodes shown in their projected position). When a slotted node renders in the wrong place, you are looking at a disagreement between the real tree and the flattened tree, and the Elements panel is the only place you can see both the placeholder and the light DOM node it pulled in. You hover the and DevTools shows you what it reveals; you hover the slotted node and it shows where it truly lives.

Power move. Expand the user agent shadow DOM of a native control that already does what you're building, a, a, a. The platform authors solved slotting, part styling, and focus delegation years ago, and their internal structure is a free reference implementation sitting in your inspector.

Blind spot. It shows you structure, not timing. It cannot tell you that the tree was empty for 200ms before your connectedCallback populated it, or that an element upgraded late. For "it's right now but was wrong a moment ago," the Elements panel is useless, go to the console and the lifecycle callbacks.

The console as a shadow probe.

What it is. The live JavaScript prompt, used to interrogate roots, slots, and registration state directly.

How a staff engineer actually uses it. You select an element in Elements, it becomes $0 in the console, and now you interrogate it: $0.shadowRoot tells you instantly whether the root is open (you get the ShadowRoot) or closed (you get null). From an open root you read $0.shadowRoot.adoptedStyleSheets to see which constructed stylesheets are attached, the single most common cause of "styled here, unstyled there" is one instance missing a shared sheet. You grab a and call assignedElements to see exactly what it projected, which settles every "the slot looks empty but I put content in it" argument (usually the name doesn't match, or the content is a text node the named slot won't accept).

Power move. When an event is behaving strangely, add a listener that logs and compare index (the true originating node) against event.target (the retargeted host). That two line diff makes retargeting visible instead of theoretical, and it instantly tells you whether an event even crossed the boundary, if the path stops at the host, the event wasn't composed.

Blind spot. A closed root refuses you: shadowRoot is null and you cannot reach the internals from outside. Closed mode is not real security, but it is a real inconvenience during debugging, you'll have to instrument from inside the component's own code, because the console can't pierce it.

DevTools Styles and Computed panes.

What it is. The cascade inspector, the Styles pane shows matched rules in priority order; the Computed tab shows the final resolved value and, crucially, where it came from.

How a staff engineer actually uses it. The whole mental model of Shadow DOM CSS is "selectors are blocked at the boundary, inheritance and custom properties pass through." The Computed tab is where you confirm which mechanism is in play. A property that appears with no matching selector but a real value got there by inheritance (think color, ), that's expected and by design. A custom property like resolving to a value set outside the component proves your theming contract is wired correctly. When a rule from the outer page reaches an internal element, the Styles pane shows it matching against the attribute, that's your public styling API working.

Power move. When outer CSS "should" be styling a slotted node but isn't, remember slotted content lives in light DOM and is styled by the outer page, while from inside reaches only the direct top level projected nodes, never their descendants. Select the descendant, look at Computed, and you'll see the rule simply isn't in the matched list, that's not a bug, that's the spec, and the Computed pane is how you prove it to a skeptical teammate in ten seconds.

Blind spot. It shows you the winning rule but not the historical race. If a stylesheet was adopted late, after first paint, you get a flash of unstyled content that the Styles pane, inspected after the fact, will never reveal. Reproduce those with a throttled reload and your eyes, or with the Performance panel, not the static Styles view.

The custom elements registry (customElements).

What it is. The global registry that maps hyphenated tag names to classes. Your console handles are (returns the class or undefined) and (a promise that resolves when it's registered).

How a staff engineer actually uses it. A blank custom element on the page is almost always an upgrade problem, and the registry is where you diagnose it. returning undefined means the defining script never ran (or ran after a parse error), the element is sitting in the DOM as an inert unknown tag. If it is defined but still blank, the bug moved into the element's own lifecycle. This tool cleanly splits "never registered" from "registered but broken," which is the single most useful fork in custom element debugging.

Power move. Wrap risky init in during triage to prove an ordering hypothesis without touching the load sequence, if the code runs once you await definition, you've confirmed a race between markup and script.

Blind spot. The registry knows whether a class is defined; it knows nothing about whether connectedCallback threw, whether observedAttributes is missing the attribute you're changing, or whether the constructor illegally touched children. Registration is necessary, not sufficient, once it says "defined," move your attention into the lifecycle callbacks.

The accessibility tree inspector.

What it is. The DevTools view that renders the computed accessibility tree, roles, names, and states, as assistive tech would consume it, independent of the visual DOM.

How a staff engineer actually uses it. Shadow boundaries quietly break two a11y assumptions. First, does not pierce a shadow boundary, so a shadow internal input can look labeled while the a11y tree shows no accessible name. Second, form associated elements express their semantics through ElementInternals (role, ARIA properties) rather than reflected attributes, so the DOM inspector shows nothing while the a11y tree shows everything. You check the a11y tree precisely because the visual DOM is the wrong place to look for these.

Power move. For any component you ship, inspect its node in the a11y tree before you consider it done, confirm the role and accessible name are actually present, not merely intended. This catches the "looks fine, announces nothing" class of bug that visual testing structurally cannot.

Blind spot. Engine support for ARIA reflection on ElementInternals is uneven and still moving, so the a11y tree in one browser is not proof for another. Treat it as per engine evidence and verify across engines before trusting it.

Choosing under pressure.

"The component renders nothing / renders blank." Start at the registry, not the styles. Console. undefined means a registration/ordering problem, chase the script load. Defined means the lifecycle is throwing, set a breakpoint in connectedCallback and the constructor. Only after the tree exists do you worry about CSS.

"Slotted content is missing, doubled, or in the wrong place." Open the Elements panel with user agent shadow DOM shown so you can see the and the light DOM nodes at once, then in the console call assignedElements on the slot. Ninety percent of the time the name doesn't match a or you're feeding a bare text node to a named slot.

"A style is leaking in, or my style won't apply." Go straight to the Computed tab and ask which mechanism is at play. Blocked selector, or inheriting property, or custom property, or /, the Computed pane names it. Don't theorize about the boundary; read which rule actually matched.

"An event fires on the wrong element or doesn't reach my listener." One line: log and compare to event.target. If the path stops at the host, the event wasn't composed and never crossed, dispatch a CustomEvent with instead. If the path crosses but target is the host, that's normal retargeting, and you should read for the real source.

Setup that pays rent.

The incident is not the time to add instrumentation. Configure these before you ship, so the tools above have something to work with when you're under pressure.
Default to open shadow roots unless you have a concrete reason not to. Closed mode buys you almost no real protection ("security theater," as the concepts guide puts it) and costs you every console based debugging move on this page. Reach for closed only when you genuinely need to stop unrelated scripts from poking a root, and know you're trading away your own future triage speed.
Adopt shared stylesheets via adoptedStyleSheets, and adopt them the same way everywhere. A library that constructs one CSSStyleSheet and assigns it to every root pays the parse cost once and, just as importantly, gives you a single place to inspect. The "styled here, unstyled there" bug becomes trivial when every instance is supposed to reference the identical sheet object.
Give every restylable internal a name from day one, and document them. Parts are your public styling contract; adding one later is an API change consumers may already be working around with hacks. Decide the small, deliberate set of hooks up front and forward nested ones with exportparts so the contract survives composition.
Dispatch every public event as a CustomEvent with bubbles and composed set, carrying a detail payload. Retrofitting composed ness onto an event after listeners exist is a breaking change. Design the event API to cross the boundary deliberately, so composedPath debugging later shows a clean, intentional path.
Wire ARIA identity through ElementInternals for anything form or control like, and check it in the a11y tree as part of "done." The accessible name and role are invisible in the visual DOM; if you don't assert them at build time you will discover their absence from a bug report, which is the worst possible inspector.
If you server render, decide your Declarative Shadow DOM story before the first component ships. Whether roots are serializable, whether you emit, and how you hydrate are architecture decisions, not debugging decisions. Getting them wrong shows up as flash of unstyled content and double rendered DOM under load, symptoms that are miserable to diagnose after the fact and trivial to design around beforehand.

See also.
Concepts ladder, the ten rung climb these tools operate on.
Debugging at staff level, the playbook that puts these instruments into an ordered triage sequence.
Dictionary, precise definitions for every term used here.


Part 17. Dictionary.

Shadow DOM and Web Components, Dictionary.
An exhaustive, alphabetically sorted glossary of every term of art in the Shadow DOM and Web Components ecosystem. Each entry is defined plainly and precisely; brief examples or analogies are included where they aid understanding.

A.

adoptedCallback
A custom element lifecycle callback invoked when the element is moved to a new Document, most commonly when an element is transferred into (or out of) an via. It receives no arguments. Use it to update any document scoped state (e.g., stylesheets or font registrations) that is document specific.

adoptedStyleSheets
A writable array property on both Document and ShadowRoot that attaches one or more CSSStyleSheet objects constructed via the Constructable Stylesheets API. Because the sheet object is shared rather than cloned, the browser parses it once and applies the same parsed result to every shadow root or document that adopts it, an important performance benefit when many component instances share identical styles.

ARIA reflection
The ability to set ARIA roles, states, and properties on a custom element imperatively through JavaScript properties (e.g., ) rather than exclusively through HTML attributes. Part of the Accessibility Object Model (AOM). Available via ElementInternals and, for non shadow elements, directly on Element. ARIA reflection allows shadow encapsulated internals to be accessible without exposing implementation detail attributes in the light DOM.

assignedElements
A method on HTMLSlotElement that returns the array of Element nodes (excluding text nodes and comments) currently assigned to that slot. Pass to recursively resolve nested slots. A narrower companion to assignedNodes useful when you only care about elements.

assignedNodes
A method on HTMLSlotElement that returns the ordered array of all nodes, elements, text nodes, and comments, currently assigned to that slot, whether through declarative (name matching) or imperative  assignment. Pass to include nodes assigned to any descendant slots as well; without the option, fallback content nodes are not included.

attachInternals
A method on HTMLElement that returns an ElementInternals object bound to the element. Must be called once in the constructor (or before the element is upgraded). Grants access to form participation APIs, ARIA reflection, and the element's shadow root (when the shadow root was created with delegatesFocus or with a closed mode). An element may call attachInternals only once; calling it again throws.

attachShadow
A method on Element that creates and attaches a shadow root to the element, returning the new ShadowRoot. Accepts an options object with at minimum, and optionally slotAssignment, delegatesFocus, and serializable. Only certain element types (e.g., custom elements) may host a shadow root; attempting to call it on others throws. If a Declarative Shadow Root already exists on the element, attachShadow empties that root and returns it rather than throwing.

attribute reflection
The synchronization of an HTML attribute to a corresponding JavaScript property, or vice versa. For example, id and hidden on built in elements are reflected: setting updates the id attribute and vice versa. Custom element authors implement two way reflection manually, writing to the property updates the attribute and the attributeChangedCallback feeds changes back to the property. Failure to keep both in sync is the most common source of attribute property mismatches.

attribute property mismatch
A bug class in custom element authoring where the HTML attribute and the corresponding JavaScript property fall out of sync. Typically occurs when a developer sets the property but not the attribute (or vice versa), or when the attributeChangedCallback is not listed in observedAttributes. Results in broken serialization, server side rendering hydration failures, and broken CSS attribute selectors.

attributeChangedCallback
A custom element lifecycle callback invoked whenever one of the element's observed attributes is added, removed, or changed. Receives three arguments: name (the attribute name), oldValue, and newValue (null when added or removed). Only attributes whose names appear in the static observedAttributes array trigger this callback; all others are silently ignored.

autonomous custom element
A custom element that extends HTMLElement directly, creating a brand new tag name (e.g., ). Autonomous custom elements carry no implicit semantics from a built in element, so authors must add ARIA roles and behaviors explicitly. Contrast with customized built in.

C.

closed mode
The option passed to attachShadow. In closed mode, element.shadowRoot returns null from outside the component, preventing external scripts from traversing or modifying the shadow tree. The shadow root is not truly inaccessible, a reference can still be captured at creation time, but it signals that the internals are private by convention and tool. Contrast with open mode.

composedPath
A method on Event that returns the full list of objects (nodes and window) through which the event has propagated or will propagate, including nodes inside shadow trees. Even when event retargeting hides the true origin from event.target, composedPath reveals the actual path. If the shadow root is closed, nodes within it are filtered out of the returned array for external listeners.

composed flag
The boolean composed option in the EventInit dictionary (e.g., ). When true, the event crosses shadow boundaries as it bubbles, propagating from inside a shadow tree up through the host element and into the outer document. When false (the default for custom events), the event stops at the shadow root and is invisible to outside listeners. Native events such as click and focus have by default.

connectedCallback
A custom element lifecycle callback invoked each time the element is connected (appended) to a document. This is the standard place to set up subscriptions, start timers, or perform imperative DOM work that requires the element to be live in the tree. Because it fires on every re attachment (e.g., after a removeChild followed by appendChild), setup logic must be idempotent or explicitly guarded.

Constructable Stylesheets
The API for creating CSSStyleSheet objects entirely in JavaScript, without a tag or element, using followed by or the async. The resulting object can be shared across multiple shadow roots and documents via adoptedStyleSheets. The browser parses the stylesheet once per object, making this substantially more efficient than injecting duplicate tags into every shadow root. Available across all major browsers since early 2023.

CSS custom properties
Variables defined with a double hyphen prefix (e.g., ) and consumed via. Custom properties pierce shadow boundaries by inheritance, a property set on an ancestor in the light DOM is visible to descendants inside a shadow tree. This makes them the primary intentional styling hook for shadow encapsulated components, allowing consumers to theme a component without breaking its encapsulation with or external overrides.

custom element
An element whose tag name is registered in the CustomElementRegistry and whose behavior is defined by a JavaScript class. Custom elements must contain a hyphen in their name (e.g., ) to distinguish them from current and future built in elements. There are two varieties: autonomous custom elements and customized built ins.

Custom Elements Everywhere
An initiative (and accompanying test suite at custom elements everywhere.com) that tracks how well major JavaScript frameworks, React, Angular, Vue, Svelte, etc., interoperate with custom elements. It tests whether frameworks correctly pass data via properties (not just attributes), forward events, and handle refs. Historically, React scored poorly; React 19 improved its custom element interoperability substantially.

customElements.define
The method on the global CustomElementRegistry that registers a custom element. Takes the element name (a string containing a hyphen), the class definition, and an optional options object. For customized built ins, pass (or equivalent built in name). After registration, any existing unregistered instances of that tag in the document are upgraded immediately.

customElements.whenDefined
A method on CustomElementRegistry that returns a Promise resolving to the element's constructor class once the named custom element has been defined. Useful for code that must run after an element is registered but cannot control registration order. If the element is already defined, the promise resolves on the next microtask.

CUSTOM ELEMENTS SCHEMA
An Angular specific schema token imported from and added to a module's or standalone component's schemas array. It instructs Angular's template compiler to allow any unknown hyphenated element without throwing an "unknown element" error, enabling native custom elements to be used inside Angular templates. Because it disables template validation for all unrecognized elements, it should be scoped as narrowly as possible.

customized built in
A custom element that extends a specific built in element class (e.g., ) and is used in HTML via the is attribute. Customized built ins inherit the semantics, accessibility, and CSS of the base element. As of 2025, Safari does not support customized built ins and has objected to the design; they are therefore not reliably cross browser and should be approached with caution or replaced with autonomous custom elements plus explicit ARIA.

D.

declarative shadow DOM
A way to declare a shadow root directly in HTML markup rather than imperatively with JavaScript. A (or ) placed as a direct child of the intended host element is recognized by the HTML parser and immediately promoted into the element's shadow root. This enables server side rendering of web components without JavaScript execution and is supported in all major browsers as of 2024 (Chrome 124+ for the fully standardized form).

default slot
A element inside a shadow tree that has no name attribute. Any light DOM child of the shadow host that does not have a slot attribute targeting a named slot falls into the default slot. There can be at most one default slot per shadow root.

delegatesFocus
An option passed to that changes focus behavior: when the shadow host itself receives focus (e.g., via or a mouse click on a non focusable part), the browser automatically redirects focus to the first focusable element inside the shadow tree. Also affects the state on the host. Useful for composite controls like date pickers where the host should behave as a focusable unit.

disconnectedCallback
A custom element lifecycle callback invoked each time the element is disconnected from a document. The mirror of connectedCallback. Use it to tear down subscriptions, cancel timers, or release resources. Because connectedCallback can fire again if the element is re inserted, disconnectedCallback should clean up only what connectedCallback set up in the most recent connection.

DOM encapsulation
The aspect of shadow DOM that prevents JavaScript outside the shadow tree from traversing, querying, or modifying the tree's internal nodes with standard DOM APIs (e.g., document.querySelector, getElementById). Events that originate inside the shadow tree are retargeted at the boundary, and element.children / element.childNodes on the host expose only light DOM children, not shadow tree nodes.

E.

element upgrade
The process by which a custom element that was already in the DOM, parsed before its definition was registered, transitions from an HTMLElement (unknown element) to a fully defined custom element. During upgrade, the element's class constructor runs, lifecycle callbacks are retroactively called (in order: constructor, attributeChangedCallback for any current attributes, then connectedCallback), and the element receives its custom prototype.

ElementInternals
An object obtained by calling that gives a custom element access to APIs otherwise reserved for built in elements: form participation methods (setFormValue, setValidity, reportValidity), ARIA property reflection, and the shadowRoot property for closed shadow roots. It acts as a bridge between the custom element's class and the browser's internal element machinery.

encapsulation
The overall design goal of shadow DOM: isolating a component's structure, style, and behavior from the surrounding document and vice versa. Encapsulation has two dimensions, DOM encapsulation (internal nodes are hidden from external queries) and style encapsulation (internal styles do not leak out; external styles do not leak in, except via custom properties and ).

event bubbling
The propagation of an event from its target up through ancestor nodes to the document root. In shadow DOM, events that bubble are subject to retargeting as they cross shadow boundaries, the event.target is updated to the shadow host rather than the internal node. Whether an event exits the shadow tree at all depends on its composed flag.

event retargeting
The browser mechanism that changes event.target as an event crosses a shadow boundary. From the perspective of a listener outside the shadow tree, the target appears to be the shadow host (the element that owns the shadow root), even if the event originated from a deeply nested element inside the shadow tree. This preserves DOM encapsulation by not leaking internal structure through event targets. The true origin is accessible via.

exportparts
An HTML global attribute placed on a shadow host that re exports named parts from its own shadow tree (or from nested shadow trees) so they can be selected by in ancestor documents. The value is a comma separated list of mappings (or bare names when the export name is the same). Without exportparts, can only reach one shadow level deep.

F.

flattened tree
The conceptual tree produced by combining the shadow tree and the light DOM children of each slot, resolving slot assignments at every level. The flattened tree is what the CSS cascade, layout engine, and accessibility tree operate on, it reflects what the user actually sees. It is not a real DOM tree you can query directly; it is the browser's internal rendering model.

FOUC (Flash of Unstyled Content)
A visual artifact where content is briefly visible in an unstyled or partially styled state before styles are applied. In web components, FOUC typically occurs when a custom element's shadow root (and its styles) are constructed in JavaScript after the initial HTML parse, leaving the element rendered without its intended styles for a frame or two. Declarative Shadow DOM mitigates FOUC for server rendered web components because the shadow root (and inline ) is available at parse time.

form associated custom element
A custom element that can participate in HTML form submission and validation by setting the static property on its class and using the ElementInternals API. Form associated custom elements have access to methods like setFormValue, setValidity, reportValidity, and checkValidity, and receive form lifecycle callbacks (formAssociatedCallback, formResetCallback, formDisabledCallback, formStateRestoreCallback). They appear in form.elements, support the name attribute for form submission, and integrate with native constraint validation UI.

formAssociated
A static boolean property on a custom element class  that opts the element into form association. Without it, attachInternals still works but form participation APIs are unavailable. Setting it to true also causes the browser to deliver form lifecycle callbacks to the element.

formResetCallback
A lifecycle callback on form associated custom elements invoked when the containing is reset. The element should use it to revert its internal state and form value to the default. Analogous to how a native reverts to its defaultValue or defaultChecked on reset.

formStateRestoreCallback
A lifecycle callback on form associated custom elements invoked by the browser to restore the element's state during session restore or back/forward navigation. Receives two arguments: state (the previously stored form state) and reason (either or ). The element should use the state to repopulate its UI.

G.

getHTML
A method on Element (and ShadowRoot) that serializes the element (or shadow root) to an HTML string. When called with, it also serializes any shadow roots that were created with, emitting them as markup. The complement of setHTMLUnsafe. Enables round tripping shadow DOM through serialization.

H.

hydration
The process of attaching JavaScript behavior to server rendered HTML. For web components, hydration typically means executing (or loading the component bundle) so that elements already in the DOM are upgraded and made interactive. With Declarative Shadow DOM, the shadow tree is already in the HTML, so hydration is lighter, the JavaScript only needs to register the element class and run connectedCallback, without needing to reconstruct the shadow tree.

I.

imperative slot assignment
An opt in slotting mode activated by creating a shadow root with. In this mode, the browser does not automatically assign light DOM children to slots based on the slot attribute. Instead, you imperatively call to specify which nodes go into each slot. The two modes are mutually exclusive within a single shadow root.

L.

lifecycle callbacks
The set of well known methods that the browser calls on a custom element class at defined points in the element's life. The standard callbacks are: constructor, connectedCallback, disconnectedCallback, adoptedCallback, attributeChangedCallback, and (for form associated elements) formAssociatedCallback, formResetCallback, formDisabledCallback, and formStateRestoreCallback. A newer connectedMoveCallback was added to handle, called instead of the disconnect/reconnect pair when an element is moved without being removed from the document.

light DOM
The ordinary, author supplied DOM children of a shadow host, the children you write between the element's opening and closing tags in your HTML. Light DOM nodes are owned by the host element's parent document, not by the shadow tree, but they can be projected into the shadow tree via elements. Think of light DOM as the public content API of a component; the shadow DOM is the component's private implementation.

Lit
A lightweight ( 5 KB gzipped) Google maintained library for building web components on top of the Web Components standards. Lit adds a reactive property system (properties that trigger efficient partial DOM updates), a tagged template literal HTML templating engine, and lifecycle sugar. Every Lit component is a standards compliant custom element and works in any framework or plain HTML. As of 2025, Lit 4.x is the current major version.

N.

named slot
A element inside a shadow tree that accepts only light DOM children whose slot attribute matches (e.g., ). Named slots enable a component to define multiple distinct insertion points with semantic meaning, analogous to Vue's named slots or React's children as props pattern.

O.

observedAttributes
A static getter on a custom element class that returns an array of attribute name strings the browser should watch. Only attributes in this list will trigger attributeChangedCallback. Returning an empty array (or omitting the getter) means the callback never fires. This opt in design avoids performance overhead from observing every attribute.

open mode
The option passed to attachShadow. In open mode, element.shadowRoot returns the shadow root from outside the element, allowing external scripts to traverse and modify the shadow tree. Open mode is the standard default for most web component use cases and is required when using some browser DevTools shadow tree inspection features. Contrast with closed mode.

P.

part attribute
An HTML attribute (e.g., ) placed on elements inside a shadow tree to designate them as styling targets. The part names listed become accessible to external CSS via the pseudo element. An element can carry multiple part names (space separated). Part names are the author's deliberate public styling API, only named parts are externally styleable.

property reflection
See attribute reflection. Often used specifically for the direction from JavaScript property to HTML attribute: when a property setter also calls so that the attribute stays in sync with the property. This is necessary for CSS attribute selectors (e.g., ), serialization, and server side rendering to work correctly.

S.

serializableShadowRoots
An option on that causes the method to include shadow roots marked in the output HTML as elements. Shadow roots are not serializable by default; authors must opt in both at creation time ( or ) and at serialization time via this option.

setFormValue
A method on ElementInternals that sets the form associated custom element's submission value, the value that will be included in form data under the element's name when the form is submitted. Accepts a string, FormData, File, or null. Passing null removes the element's value from the submission.

setHTMLUnsafe
A method on Element and ShadowRoot that parses an HTML string and replaces the element's (or shadow root's) content, similar to innerHTML but with Declarative Shadow DOM support: any elements in the parsed string are immediately promoted into shadow roots. The "unsafe" suffix signals that, like innerHTML, it does not sanitize the input; callers are responsible for ensuring the HTML is trusted.

setValidity
A method on ElementInternals that sets the validity state of a form associated custom element. It accepts a ValidityStateFlags partial object (e.g., ), an optional validation message string, and an optional anchor element for the validation UI. If all flags are false (or the object is empty), the element is considered valid. Mirrors the native constraint validation behavior of.

shadow DOM
A browser native mechanism for attaching a private, encapsulated DOM subtree (the shadow tree) to any qualifying element (the shadow host). The shadow tree has its own scoped styles, its own event handling context, and is hidden from regular DOM queries. Shadow DOM is one of three core Web Components standards, alongside Custom Elements and HTML Templates.

shadow host
The ordinary DOM element to which a shadow root is attached. From outside, the shadow host looks like a normal element; internally it owns a shadow tree. The host element serves as the boundary between the outer document and the component's private DOM. It can be styled from outside via selectors inside the shadow tree, or targeted with from outside.

shadow root
The root node of a shadow tree, represented by a ShadowRoot object. It is created by calling or declared with. The shadow root is a DocumentFragment like node; it is not part of the main document tree but is attached to its host element. It is the single point of entry into the shadow tree.

shadow tree
The entire subtree of DOM nodes that lives under a shadow root. Nodes in the shadow tree are encapsulated from the outer document: they are not reachable via document.querySelector, their styles do not bleed out, and external styles do not bleed in (except via CSS custom properties and ). The shadow tree is composed with the light DOM via slot projection to produce the flattened tree for rendering.

slot
A element placed inside a shadow tree that acts as a placeholder for light DOM content. When the browser renders the component, it projects (distributes) the shadow host's light DOM children into the appropriate slots based on their slot attribute values, producing the flattened tree. Slots do not move nodes in the DOM; they create a rendering layer projection while the nodes remain in the light DOM.

slot fallback content
The child nodes placed directly inside a element. They are rendered only when no light DOM nodes are assigned to that slot. For example, displays the star span only if the consumer provides no child. Fallback content allows components to be usable out of the box without requiring consumers to provide every slot.

slot.assign
The method used in imperative slot assignment mode. Replaces the slot's current manual assignment with the provided ordered list of nodes. The slot must be in a shadow root created with. Passing no arguments (or an empty list) clears the assignment, causing the slot to render its fallback content.

slotAssignment
An option in the attachShadow options object: either (the default, declarative, attribute based assignment) or (imperative assignment via ). The two modes cannot be mixed within the same shadow root.

slotchange
An event fired on an HTMLSlotElement when the set of nodes assigned to it changes, nodes are added, removed, or reordered. Listen via or onslotchange to react to dynamic content changes. Does not fire for changes to the content within already assigned nodes, only for changes to the assignment itself.

Stencil
A compile time tool (originally created by the Ionic Framework team) that takes TypeScript + JSX source and compiles it to standards compliant Web Components (custom elements). Unlike a runtime library, Stencil's output is plain custom elements with minimal runtime overhead. It includes a virtual DOM, lazy loading, and automatic framework wrapper generation (React, Angular, Vue), making it suited for cross framework design systems.

style encapsulation
The property of shadow DOM whereby CSS rules defined inside a shadow tree do not affect elements outside it, and CSS rules from outside the shadow tree do not affect elements inside it (with the exception of inherited CSS custom properties and explicit selectors). Style encapsulation eliminates the need for BEM naming, CSS Modules, or other selector scoping strategies inside a component.

T.

template element
The HTML element, which holds inert HTML markup that is parsed but not rendered or executed. Its content lives in a DocumentFragment accessible via template.content. Used as a blueprint for creating component shadow trees (cloned via ), or as the container for Declarative Shadow DOM when given the shadowrootmode attribute. Template content is invisible to querySelector on the main document.:part
A CSS pseudo element that targets shadow tree elements exposed via the part attribute. Written as from outside the shadow host. Only elements carrying the named part in their part attribute are matched. cannot match nested shadow trees unless those parts are re exported with exportparts. Pseudo classes (like ) can be chained.:slotted
A CSS pseudo element used inside a shadow tree to style light DOM nodes that have been projected into a slot. For example, styles any element that is a direct slotted child. Only direct (first level) slotted children can be matched; deeply nested descendants of slotted content are not accessible to selectors. It cannot match slot fallback content.:host
A CSS pseudo class used inside a shadow tree to target the shadow host element itself. Example: makes the host a block box. selectors have lower specificity than element selectors defined outside the shadow DOM, so external styles can still override them.:host
A functional form of that accepts a compound selector argument to apply styles only when the host matches. Example: styles the host only when it has a disabled attribute. Useful for attribute or class driven theming that lives inside the component.:host context
A CSS pseudo class used inside a shadow tree to apply styles based on an ancestor of the shadow host in the outer document. Example: styles the component's shadow tree when any ancestor has the class. As of 2025, has uneven browser support and is considered experimental in some engines; verify current compatibility before relying on it.

A, Z: Additional Terms.

adoptedCallback, See above.

attribute property mismatch, See above.

Supplemental Terms.

connectedMoveCallback
A newer custom element lifecycle callback (proposed as part of the moveBefore initiative) invoked when an element is moved within the document using, an operation that repositions an element without removing and re inserting it. This callback fires instead of the disconnectedCallback/connectedCallback pair, allowing components to avoid unnecessary teardown/setup when only the DOM position changes. Check current browser support before using.

CustomEvent
The DOM API for creating custom events with arbitrary detail data. The detail property carries the payload. For a custom event to cross shadow boundaries, both bubbles and composed must be true. Without, the event stops at the shadow root.

Declarative Shadow DOM, See shadowrootmode.

shadowrootmode
The HTML attribute on a element that activates Declarative Shadow DOM. When the HTML parser encounters (or ) as a direct child of an element, it immediately attaches a shadow root of the specified mode to the parent element and populates it with the template's content. The attribute name changed from shadowroot (the original proposal) to shadowrootmode in the 2023 standardization; shadowroot is obsolete.

shadowrootserializable (also serializable)
An attribute (or attachShadow option) that opts a shadow root into HTML serialization. When present on a element, or when is called, the shadow root will be included in the output of. Without this opt in, shadow roots are omitted from serialization output.

Sources verified against MDN Web Docs, the WHATWG HTML specification, web.dev, and browser release notes as of June 2026.
