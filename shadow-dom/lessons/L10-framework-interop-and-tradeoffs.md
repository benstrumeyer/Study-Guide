# L10 — Interop and the Architect's Verdict: When Web Components Win or Lose

> **The boundary question**: Web components are a platform primitive — knowing how to use them is table stakes; knowing *when* to use them is architecture.

**Tier:** Master  ·  **Lesson handle:** Write a one-page decision memo for a concrete scenario (a design system shared across a React app and a legacy server-rendered app) that recommends web components or framework components, names the specific interop costs, and defends the call.

---

## Intuition

Imagine you are building a single set of LEGO bricks that must work equally well in an IKEA showroom, a Walmart toy aisle, and a Japanese convenience store. Each retailer has its own shelf dimensions, labeling rules, and inventory system. The bricks themselves are universal. The packaging and connectors are not.

Web components are the bricks. They run natively in every browser, carry no framework runtime, and outlive any build-tool fashion cycle. But every framework is a different retailer: React, Vue, and Angular each have their own opinions about how props flow, how events surface, how server rendering works, and how templates compile. "Universal" turns out to mean "needs a different adapter for each destination."

The previous nine lessons taught you how to build a correct web component — encapsulated shadow DOM, slots, lifecycle, events, styling contracts, ElementInternals, Declarative Shadow DOM. This lesson teaches you how to deploy that brick into a world that may not have read those same lessons, and how to decide, before writing a line of code, whether the platform primitive is actually the right tool for this job.

---

## What's actually happening

### The attribute/property/event impedance mismatch

Every framework communicates with DOM elements through the same three channels: attributes (strings serialized into HTML), properties (JavaScript values set directly on the DOM node), and events (DOM `CustomEvent`s dispatched up the tree). Web components require all three. Frameworks each handle the three differently.

**Attributes** are universally supported. Every framework can write an HTML attribute. The constraint is that attributes are always strings. If your component needs to receive a rich object — a configuration bag, an array of items, a callback — an attribute cannot carry it. You must use a property.

**Properties** require direct DOM access. A framework that generates HTML strings (classic server rendering, email templates, static site generators) cannot set properties at generation time — properties only exist after JavaScript has upgraded the element. On the client side, Vue 3, Angular, and React 19 can all set properties, but the mechanics differ, and pre-React-19 code cannot do it declaratively at all.

**Events** are where the most historical friction lived. Web components dispatch native `CustomEvent` objects that bubble through the real DOM. React, prior to version 19, ran its own synthetic event system: it normalized browser events and delegated them to the document root, but it did not listen for arbitrary custom events by name. To handle a `my-element:selected` event in React 18, you had to grab a ref to the element and call `addEventListener` imperatively in a `useEffect`. That is real boilerplate — and it breaks the declarative, component-tree mental model React developers expect.

### React 19: what actually changed

React 19 was released in December 2024 and contains what the React team called "full support for custom elements." It is worth being precise about what that means, because the marketing is slightly ahead of reality.

**Property assignment on the client.** When you pass a prop to a custom element in JSX, React 19 first checks whether that key exists as a property on the live DOM instance. If it does (because the custom element has been upgraded and defined that property), React assigns the value as a property. If the key is not present as a property, React falls back to setting it as an attribute. This means that objects, arrays, and functions can now flow into web components declaratively in JSX — as long as the element has been registered and upgraded before React renders it. If the element upgrades *after* React has already processed the props (an upgrade-ordering race), React will have written an attribute and the property setter will never be called.

**Event handling.** React 19 adds support for the `on`+EventName convention for custom events. Writing `onMyCustomEvent={handler}` in JSX will attach a real `addEventListener('myCustomEvent', handler)` to the DOM node — bypassing the synthetic event system entirely for custom-element events. There is a subtlety: the casing. React maps `onMyCustomEvent` to the event name `myCustomEvent` (camelCase dropped, first letter lower-cased). If your component dispatches `my-custom-event` (kebab-case), React will not match it to any `on` prop. You must dispatch with a camelCase name — or continue to use a ref.

**Hydration gap.** As of early 2025, there is an open issue (React #35446) where React 19 does not attach custom-element event listeners during server-side hydration — they are added on client-render but missed on the hydration pass. Verify current React release notes before shipping SSR + web components together; this was an active bug at the time of writing.

**Declarative Shadow DOM and React.** React does not currently parse `<template shadowrootmode="open">` correctly. When React's server renderer emits such a template into the HTML stream, and the React client picks up that HTML for hydration, React treats the `<template>` as an opaque DOM node rather than triggering the browser's DSD parsing. This produces hydration mismatches. The Lit team documented a workaround (rendering a real `<template>` element on the server only, which the browser cannot parse as DSD in that context either), but as of mid-2025 there is no clean path for DSD inside React Server Components. Check React's changelog — this is an area of active development.

### Vue 3: near-native

Vue 3 is the most comfortable framework to pair with web components. The critical step is compiler configuration: by default, Vue tries to resolve any tag it does not recognize as a registered Vue component, and emits a warning if it fails. You must tell Vue which tags are custom elements so it skips component resolution:

```js
// vite.config.js
import vue from '@vitejs/plugin-vue'

export default {
  plugins: [
    vue({
      template: {
        compilerOptions: {
          isCustomElement: (tag) => tag.includes('-')
        }
      }
    })
  ]
}
```

With that configured, Vue passes through the element transparently. Vue's `v-bind` uses the JavaScript `in` operator to check whether a key exists as a property on the DOM node, and if so it sets it as a property rather than an attribute — the same heuristic React 19 uses, but Vue has had it since Vue 3.0. Event binding with `v-on:my-event` or `@my-event` works naturally because Vue attaches real DOM event listeners. Vue supports both camelCase and kebab-case event names out of the box.

Vue 3 also offers a first-class mode for *authoring* web components from Vue single-file components via `defineCustomElement`, which compiles a `.vue` file into a `CustomElementConstructor` you can register with `customElements.define`. This is useful for publishing a Vue-authored component as a platform primitive.

### Angular: explicit schema declaration

Angular's template compiler validates all element tags against its component registry. An unknown tag is an error unless you declare a schema that relaxes that check. For web components you add `CUSTOM_ELEMENTS_SCHEMA` to the schemas array of your `NgModule` or standalone component:

```ts
import { CUSTOM_ELEMENTS_SCHEMA, Component } from '@angular/core';

@Component({
  selector: 'app-root',
  template: `<my-button [label]="text" (myClicked)="handle($event)"></my-button>`,
  schemas: [CUSTOM_ELEMENTS_SCHEMA]
})
export class AppComponent { ... }
```

`CUSTOM_ELEMENTS_SCHEMA` tells the compiler: "any tag with a hyphen is a valid element; do not validate its inputs or outputs against the registry." The tradeoff is that this disables template type-checking for all custom elements in scope. A typo in a property name will not be caught at compile time. As of Angular 19 there is an open proposal (angular/angular #62484) to allow narrower per-element schema declarations; check current Angular release notes for progress.

Angular's property binding syntax `[propertyName]="value"` sets DOM properties directly. Angular's event binding `(eventName)="handler($event)"` attaches real DOM event listeners. Both work correctly with web components. Angular also ships Angular Elements (`@angular/elements`), which lets you export an Angular component as a web component — the symmetrical authoring path to Vue's `defineCustomElement`.

### The Custom Elements Everywhere benchmark

Rob Dodson's [Custom Elements Everywhere](https://custom-elements-everywhere.com/) project runs a standardized test suite against each major framework, measuring: can the framework pass primitives, pass objects, listen for custom events, and handle form integration. The scores are maintained against live framework versions. Before making an architectural decision, open that site and look at the current scores — they change as frameworks ship releases.

As of 2025: React 19 passes 100% (after the 19.0 release fixed the remaining tests). Vue 3 passes 100%. Angular passes 100%. Svelte, Solid, and most other modern frameworks also pass or come close. The era where "React does not support web components" was categorically true is over. The remaining friction is not in basic pass/fail — it is in the *ergonomics* and *edge cases* described above.

### Build vs. buy: Lit and Stencil

**Lit** (google.github.io/lit) is Google's production library for authoring web components. It wraps the raw APIs in a reactive property system, a tagged-template literal renderer, and a lifecycle that maps naturally onto `observedAttributes` and shadow DOM. Lit adds minimal runtime overhead (roughly 5 kB minified and compressed) and generates standard custom elements — not Lit-specific elements. Any framework can consume a Lit component the same way it consumes a hand-authored one. Production design systems built on Lit include Shoelace (now Web Awesome), Adobe Spectrum Web Components, and IBM Carbon Web Components.

**Stencil** (stenciljs.com, from the Ionic team) is a *compiler* rather than a runtime. You write components in a TSX-like syntax with decorators; Stencil compiles them to standard web components. Stencil's key differentiator for design-system authors is automatic **framework wrapper generation**: from a single component source, Stencil emits a raw web component *plus* React, Vue, and Angular wrapper packages that expose the component with idiomatic framework APIs — typed props, native event types, the works. If your primary consumers are framework teams who want a zero-friction DX, Stencil's wrapper generation is a meaningful advantage over rolling wrappers by hand.

Choosing between them:
- **Lit** if you want minimal abstraction, a close-to-the-platform programming model, and a large open-source ecosystem of existing components to draw from.
- **Stencil** if your team ships a design system consumed by multiple framework teams and you want the wrapper generation and the Ionic-hardened toolchain.
- **Vanilla** (no library) if your component count is small, you want zero runtime dependency, and you have already absorbed the raw API nuances from this curriculum.

---

## The workflow (copy this)

Use this procedure when you are evaluating whether to build a new component (or design system) with web components.

**Step 1 — Map your consumers.**
List every surface that will render this component: React SPA, Next.js SSR, Angular admin panel, legacy Rails ERB views, email templates, Storybook, documentation site. Write them down.

**Step 2 — Score each consumer against three axes.**

| Consumer | Properties needed? | Custom events needed? | SSR needed? |
|---|---|---|---|
| React 19 SPA | Yes (native) | Yes (camelCase events only) | Hydration bug risk |
| React 18 SPA | Ref workaround | Ref workaround | Not viable without wrapper |
| Vue 3 | Yes (native) | Yes (any case) | Nuxt DSD support — check docs |
| Angular 17+ | Yes (native) | Yes (native) | Angular Universal — check docs |
| Legacy server templates | No (attribute-only) | N/A (no JS framework) | Inherent (just HTML) |

**Step 3 — Identify your hard blockers.**
- Any consumer on React 17 or earlier? Web components require ref-based workarounds for every property and event. A thin React wrapper resolves this but adds maintenance.
- Any consumer requiring rich SSR + hydration with zero flash? DSD + React is currently risky. A framework-native solution (Next.js Server Components + React components) will be more reliable today.
- Any consumer that is a pure HTML email or a PDF renderer? Properties and shadow DOM do not exist there. Custom elements are not the right boundary.

**Step 4 — Evaluate the longevity argument.**
A web component outlives any framework. If this design system will be consumed by teams whose framework choices may diverge over five years, the platform-primitive approach gains long-term value. If every consumer is and will remain React, the longevity argument weakens considerably.

**Step 5 — Choose a build strategy.**
- Pure platform, low component count: vanilla custom elements.
- Platform + productivity: Lit.
- Platform + multi-framework DX: Stencil.
- Single-framework, deep integration needed: framework components (React, Vue, Angular) with a possible web-component export layer if cross-framework sharing is required later.

**Step 6 — Write the decision memo (the artifact below).**

---

## Produce the artifact

The deliverable for this rung is a **one-page decision memo**. Use the template below and fill in every bracketed section. A complete memo is your proof of mastery: it demonstrates that you can reason about tradeoffs at the architectural level, not just implement the API.

---

### Decision Memo Template

```
DECISION MEMO: Component Architecture for [System Name]
Date: [Date]
Author: [You]
Status: Proposed / Accepted / Superseded

─────────────────────────────────────────────────────────────
SCENARIO
─────────────────────────────────────────────────────────────
[One paragraph. Name the design system, the consumers, the
business driver. Example: "Acme Design System must serve a
React 19 SPA (the main product), a Next.js 14 marketing site
(SSR), and a Rails 7 ERB admin panel. The goal is one
component source of truth that each team consumes without
maintaining a separate copy."]

─────────────────────────────────────────────────────────────
RECOMMENDATION
─────────────────────────────────────────────────────────────
Build with: [Web components (Lit / Stencil / vanilla) OR
framework components (React / Vue / Angular)]

Rationale in one sentence: [...]

─────────────────────────────────────────────────────────────
SPECIFIC INTEROP COSTS (if web components)
─────────────────────────────────────────────────────────────
1. Property binding
   React 19: [native, with upgrade-race caveat OR ref wrapper required]
   Vue 3: [native after isCustomElement config]
   Rails ERB: [attribute-only; rich data must be JSON-encoded in attribute]

2. Event naming
   React 19: [camelCase event names required; kebab-case will not match onX props]
   Vue 3: [camelCase or kebab-case both work]
   Rails ERB: [vanilla addEventListener; no framework friction]

3. SSR / hydration
   Next.js (React): [DSD hydration bug risk — verify React version and open issues]
   Rails ERB: [DSD renders natively in modern browsers; no JS framework involved]
   Recommendation: [ship client-only components for Next.js pages; use DSD for Rails views]

4. Bundle / runtime
   [Lit adds ~5 kB; Stencil compiles to zero-runtime output; vanilla adds 0 kB.
   Compared to shipping React to the Rails ERB layer, any of these is a win.]

─────────────────────────────────────────────────────────────
SPECIFIC COSTS (if framework components, i.e., the rejected path)
─────────────────────────────────────────────────────────────
[If you are recommending web components, briefly document what
you rejected and why. E.g.: "A React-only component library
would require the Rails team to adopt React or maintain a
separate component set. That is two sources of truth — the
exact problem we are solving."]

─────────────────────────────────────────────────────────────
OPEN RISKS AND MITIGATIONS
─────────────────────────────────────────────────────────────
1. [Risk: React SSR hydration bug with web component events.
   Mitigation: Pin to client-only rendering for interactive
   components until React issue #35446 is resolved; track
   React changelog.]

2. [Risk: CUSTOM_ELEMENTS_SCHEMA disables Angular type-checking.
   Mitigation: Narrow schema scope to leaf components only;
   monitor angular/angular #62484 for per-element schema support.]

3. [Risk: Design system team unfamiliar with web component
   lifecycle rules (no DOM access in constructor, etc.).
   Mitigation: Internal onboarding based on curriculum L5.]

─────────────────────────────────────────────────────────────
DECISION
─────────────────────────────────────────────────────────────
[Restate the call in one sentence. "We will build Acme Design
System as Lit-based web components, distributed as an npm
package, with Stencil-generated React and Angular wrapper
packages for teams that want idiomatic framework DX."]
```

---

### Worked example (filled in for the "shared design system" scenario)

```
DECISION MEMO: Component Architecture for Acme Design System
Date: 2025-09-01
Author: Platform Engineering
Status: Proposed

─────────────────────────────────────────────────────────────
SCENARIO
─────────────────────────────────────────────────────────────
Acme's product suite spans three rendering environments:
(1) a React 19 SPA used by logged-in customers, built with
Vite and deployed as a CSR bundle; (2) a Next.js 15 marketing
site using React Server Components and client components for
interactive widgets; (3) a Rails 7 ERB admin panel that is
server-rendered with minimal JavaScript. All three teams
currently maintain separate component implementations of the
same Button, Input, Modal, and DataTable widgets. Visual
inconsistency and duplicated maintenance are the primary
drivers. A unified component library is required.

─────────────────────────────────────────────────────────────
RECOMMENDATION
─────────────────────────────────────────────────────────────
Build with: Lit-based web components, published as a scoped
npm package (@acme/ds), with Stencil-generated React and
Angular wrappers published as @acme/ds-react and @acme/ds-ng
for framework teams that want typed, idiomatic bindings.

Rationale: The Rails ERB layer cannot consume a React
component library without adopting React. A platform-native
component library can be imported as a script tag or npm
package with no framework runtime. This makes a single source
of truth structurally achievable rather than aspirationally
hoped for.

─────────────────────────────────────────────────────────────
SPECIFIC INTEROP COSTS
─────────────────────────────────────────────────────────────
1. Property binding
   React 19 SPA: Native — React 19 checks for DOM properties
     before falling back to attributes. Objects and arrays can
     flow in declaratively. Caveat: if a custom element
     upgrades after React's first render pass, React may have
     already written an attribute. Mitigation: ensure element
     definitions are imported before app bootstrap (a single
     import '@acme/ds' at the root is sufficient).
   Next.js RSC: Server components cannot set properties
     (no live DOM). Interactive widgets that require rich data
     must be wrapped in a client component ('use client') that
     uses the React 19 SPA path above.
   Rails ERB: Properties cannot be set from ERB templates.
     Any component that requires non-string input (e.g.,
     DataTable's rows array) must accept a JSON-encoded
     attribute (rows='[{"id":1,"name":"Alice"}]') and parse
     it internally. Lit's @property({ type: Array }) decorator
     handles this automatically.

2. Event naming
   React 19 SPA: React 19 maps onMyEvent JSX prop to
     addEventListener('myEvent'). All custom events must be
     dispatched with camelCase names. Establish a team
     convention: all events are camelCase (e.g., 'rowSelected',
     not 'row-selected'). Document this in the design system
     contribution guide.
   Vue (future consumer, flagged): Vue handles both camelCase
     and kebab-case natively. No constraint from Vue's side.
   Rails ERB: Plain addEventListener; no naming constraint.

3. SSR / hydration
   Next.js: React does not correctly parse DSD in hydration
     as of React 19.0. Interactive widgets are client-only
     ('use client') and rendered on the client; they appear
     after JS loads. For purely presentational web components
     (e.g., an <acme-badge> with no interactivity), DSD can
     be used in Rails ERB for instant render; avoid DSD in
     Next.js RSC output until React's DSD hydration support
     is confirmed stable.
   Rails ERB: DSD is native. Modern browsers (Chrome 90+,
     Firefox 123+, Safari 16.4+) parse <template
     shadowrootmode="open"> without JavaScript. Presentational
     components should use DSD in ERB views for correct
     server-rendered appearance before JS loads.

4. Bundle / runtime
   Lit runtime: ~5 kB minified + gzip added to each consuming
     app. Negligible compared to React's runtime. Rails ERB
     pages that currently ship no framework add this once as a
     shared script, not per-component.
   Stencil wrappers: Zero additional runtime; wrappers are
     thin TypeScript files that forward props/events to the
     underlying web component.

─────────────────────────────────────────────────────────────
REJECTED ALTERNATIVE: React-only component library
─────────────────────────────────────────────────────────────
A React component library (e.g., Radix + custom styling)
would offer the best DX for the SPA team and the best Next.js
SSR story. It is rejected because it cannot serve the Rails
ERB layer without either (a) adding a React runtime to the
admin panel — a significant architectural change — or (b)
the Rails team maintaining a separate set of components in
another technology. Either outcome recreates the fragmentation
we are solving.

─────────────────────────────────────────────────────────────
OPEN RISKS AND MITIGATIONS
─────────────────────────────────────────────────────────────
1. React SSR hydration gap with DSD.
   Mitigation: All interactive components are client-only in
   Next.js. Track React changelog; migrate to DSD-in-RSC when
   the hydration bug is confirmed fixed.

2. React 19 upgrade-ordering race (element upgraded after
   React render).
   Mitigation: Import @acme/ds at application entry point
   (main.tsx), before ReactDOM.createRoot. This guarantees
   all custom elements are defined before React's first render.

3. Angular CUSTOM_ELEMENTS_SCHEMA disables template checking.
   Mitigation: Evaluate per-component schema narrowing when
   angular/angular #62484 ships. Until then, supplement with
   runtime integration tests for Angular consumers.

4. Team unfamiliarity with custom element lifecycle rules.
   Mitigation: Internal workshop covering constructor
   constraints, observedAttributes, and ElementInternals
   before the first component ships.

─────────────────────────────────────────────────────────────
DECISION
─────────────────────────────────────────────────────────────
Acme Design System will be built as Lit-based web components
(@acme/ds), with Stencil-generated React and Angular wrappers
(@acme/ds-react, @acme/ds-ng). All events will be dispatched
with camelCase names. SSR use of DSD is enabled for Rails ERB
and deferred for Next.js until React's hydration support is
confirmed stable. The DataTable and any other component
requiring rich data input will accept JSON-encoded attributes
as a documented fallback for server-rendered contexts.
```

---

## Pitfalls

**Pitfall 1: Assuming React 19 "fully supports" web components — no caveats.**
The React 19 announcement claims full support and passes the Custom Elements Everywhere test suite. But "passing the test suite" is not the same as "zero friction in production." The upgrade-ordering race, the camelCase-only event convention, and the open DSD hydration bug are real. Verify current React release notes before relying on any of these in production.

**Pitfall 2: Setting `CUSTOM_ELEMENTS_SCHEMA` globally in Angular and forgetting about it.**
A global schema declaration disables template type-checking for all unknown elements across the entire module. A typo in a property binding will compile and fail silently at runtime. Scope it as narrowly as possible; add an integration test that verifies the binding actually reaches the component.

**Pitfall 3: Dispatching custom events with kebab-case names and expecting React to handle them declaratively.**
React maps `onMyEvent` to `myEvent` (camelCase). If you dispatch `my-event`, no React `on` prop will match it. You will get silent non-handling. Establish a team convention: all custom events use camelCase names. Document this in your component's API contract.

**Pitfall 4: Trying to use web components in a React Server Component context with rich properties.**
RSC runs on the server — there is no live DOM, no custom element registry, no property setters. An RSC cannot pass an array to a web component property because the property does not exist in that context. Either (a) wrap the component in a `'use client'` boundary, or (b) design the component to accept JSON-encoded attributes for all data that might come from a server-rendered context.

**Pitfall 5: Choosing web components because they are "the future" rather than because they solve a real problem.**
The longevity and framework-agnostic arguments are valid — but only when you actually have multiple frameworks or a genuinely multi-decade component lifetime. For a single-framework SPA team with a five-year horizon, framework components will be more productive, better typed, better integrated with framework DevTools, and easier to hire for. The architect's job is to match the tool to the constraint, not to chase the most principled abstraction.

**Pitfall 6: Forgetting that slotted light DOM is styled by the outer document.**
When a consumer uses a web component inside a React or Vue component, the slotted content is still owned by the outer document for styling purposes (as established in L4). Framework-scoped styles (Vue's `<style scoped>`, CSS Modules) will apply to slotted content; the component author cannot fully control the appearance of slotted nodes. This is not a bug — it is the specified behavior — but it surprises teams who expect the shadow root to be a total seal.

**Pitfall 7: Shipping Stencil-generated wrappers without testing them.**
Stencil's wrapper generation is powerful but not magic. Generated React wrappers have been known to lag behind breaking changes in Stencil or React itself. Always run your own integration tests (a React app that actually mounts the wrapper and exercises its props and events) rather than trusting the generated wrapper implicitly.

---

## Terms used

- **Attribute/property impedance mismatch** — The structural gap between HTML attributes (string-only, available server-side) and DOM properties (any JS value, available only after element upgrade), which forces consuming frameworks to choose one delivery path or the other.

- **Synthetic event system** — React's prior event delegation model, in which React attached a single listener at the root and normalized browser events. Custom DOM events were not handled by this system in React 18 and earlier, requiring ref-based `addEventListener` workarounds.

- **Upgrade-ordering race** — The situation in which a framework renders an element before `customElements.define` has run for that element's tag name. The element exists in the DOM as an `HTMLElement` with no custom properties or lifecycle, and any property assignments made before upgrade are silently dropped unless the custom element explicitly reads them at upgrade time.

- **Custom Elements Everywhere** — Rob Dodson's open test suite and results dashboard (custom-elements-everywhere.com) that measures how well each major framework supports the Custom Elements API, updated as frameworks ship new versions.

- **`isCustomElement`** — Vue 3 compiler option that accepts a predicate function; tags for which it returns `true` are treated as native custom elements and skipped during component resolution, suppressing "failed to resolve component" warnings.

- **`CUSTOM_ELEMENTS_SCHEMA`** — Angular schema token that, when added to a module's or component's `schemas` array, suppresses template validation errors for any hyphenated element tag, allowing Angular templates to reference custom elements without registering them in the Angular component registry.

- **Declarative Shadow DOM (DSD)** — The `<template shadowrootmode="open">` server-rendering mechanism from L9. Relevant here because React's hydration does not currently parse it correctly; it is safe to use in non-React server-rendered contexts (Rails ERB, plain HTML) but requires care or avoidance in React SSR pipelines.

- **Lit** — Google's web components authoring library. Adds a reactive property system and a declarative template engine over the raw Custom Elements and Shadow DOM APIs. Produces standard custom elements consumable by any framework.

- **Stencil** — Ionic's web component compiler. Accepts TSX-with-decorators source and emits standard web components plus optional framework-specific wrapper packages (React, Vue, Angular) that expose the component with idiomatic typed APIs.

- **Framework wrapper** — A thin framework-native component (a React function component, a Vue SFC, an Angular component) that wraps a web component and re-exports its API in framework-idiomatic form: typed props, framework event bindings, optional typing via TypeScript generics. Used to smooth over the attribute/property/event impedance mismatch for framework teams.

- **`defineCustomElement`** — Vue 3's API for compiling a Vue single-file component into a `CustomElementConstructor`, allowing a Vue-authored component to be exported as a standard web component.

- **Angular Elements** — The `@angular/elements` package that wraps an Angular component in a custom element, enabling Angular components to be deployed as web components outside the Angular application context.

---

## Going deeper

**Practice.** Fill in the decision memo template for a real or plausible scenario you are familiar with. Resist the urge to make the answer obviously "web components win" or obviously "framework wins" — find a genuinely hard case where the tradeoffs are in tension.

**Read.**
- React 19 release notes and the Web Components section of the React docs (react.dev). The docs are now explicit about the property/attribute heuristic and event naming.
- The Lit documentation (lit.dev), particularly the "Frameworks" section, which documents known integration patterns and workarounds for each major framework.
- Custom Elements Everywhere (custom-elements-everywhere.com). Open it with live scores, not a cached snapshot.
- The Stencil docs on output targets (stenciljs.com/docs/output-targets), specifically the React and Angular output targets, to understand what wrapper generation actually produces.
- Open issues in facebook/react and angular/angular tagged with "web components" — they are the most accurate signal of the current rough edges.

**Bridge to the full curriculum.** This lesson is the capstone. The deliberate arc of the guide was: understand the boundary (L1–L3), learn composition (L4), build real elements (L5), master the event contract (L6), design a public styling API (L7), handle forms and accessibility (L8), and solve the SSR problem (L9). This lesson asks you to take all of it and translate it into a decision a real team can act on. The architect's verdict is not "web components are good" or "web components are bad." It is: "given these specific consumers, this specific data shape, this specific timeline, and this specific team, here is the right boundary — and here is why."
