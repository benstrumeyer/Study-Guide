# L02: The Composition Model Spectrum

> **Follow the seam**: there is no single MFE technology — only a spectrum of composition models that differ in where and when the pieces get stitched together, and that seam location decides every tradeoff.

**Tier:** Beginner  ·  **Lesson handle:** A one-page comparison table of composition models (modular monolith, route-split SPA, build-time package, runtime Module Federation, iframe, edge/server composition, web components) with, for each, where the seam sits, whether remotes deploy independently, and the sharpest single tradeoff.

---

## Intuition

Picture a company that constructs large prefabricated buildings. They manufacture the sections — walls, floor plates, stairwells, utility cores — in a factory, and then the sections have to meet each other somewhere before the building is habitable. The question is: *where* does that meeting happen, and *who is on site* when it does?

One approach: join everything in the factory before it leaves. Weld the floor plates to the walls, pre-run all the pipes, test every junction in a controlled environment. The finished module arrives on a flatbed truck. It is extremely strong, extremely well-tested, and you cannot change one section without shipping a new version of the entire module.

A second approach: ship the major sections separately to a staging depot. At the depot, the sections are bolted together into a larger assembly — still on the ground, under cover, with workers who have full access. If you realize the bathroom fixtures are wrong you can swap them before the crane lifts the whole assembly up. You still need to re-lift the whole thing if you change your mind, but you caught the mistake earlier.

A third approach: ship sections directly to the building site and have the crew bolt them together *while the building is already standing*, with tenants watching through the windows. The crew can swap a section on a Tuesday afternoon without anyone touching any other section. They can also drop a section, bolt it on wrong, or discover that this section needs a pipe that the adjacent section doesn't provide — and the tenants feel every mishap.

A fourth approach: assemble the sections before they leave the city's edge distribution center, so that by the time a delivery truck pulls up, the apartment is already fully formed. The tenant barely notices the seam. But somebody had to run a distribution center, staff it, and figure out how to route every delivery through it.

A fifth approach: every room is a self-contained capsule — it has its own power supply, its own plumbing stub, its own fire suppression — and it speaks a universal electrical/plumbing standard. You snap capsules together and they just work, regardless of who manufactured them. The standard is wonderful in theory. In practice, the standard is three competing standards and the fire suppression from vendor A is subtly incompatible with the manifold from vendor B.

That spectrum — factory (build time) → depot (server) → city edge (edge/CDN) → on-site crew (browser runtime) → self-contained capsules (web components) — is the composition model spectrum. Every micro-frontend architecture lives somewhere on it. The right model is not the most advanced one; it is the one whose seam location aligns with the independence, isolation, and delivery constraints your product actually has.

The central question is not "should we do micro-frontends?" That question comes later, at rung 3, when you learn that the org chart is the thing that actually picks the seam. The question *this lesson* is asking is: **if we were going to stitch pieces together, where would we want that stitching to happen, and what does each location cost us?**

---

## What's Actually Happening

### The anatomy of a seam

A **seam** is the place where two independently maintained pieces of code meet and make promises to each other. Every non-trivial application has seams; the question is whether those seams are internal (contained inside a single deployable artifact) or external (expressed as a versioned contract across deploy boundaries).

Internal seams are cheap to cross: a TypeScript interface, a function call, a shared constant. If one side changes, the compiler screams and the CI build fails before anything ships. External seams are expensive to cross: a remote URL, a network fetch, a published npm package version, a custom-element tag name. Changes on one side may not be immediately visible to the other side, and nothing will scream until runtime.

The spectrum of composition models is really a spectrum of *where that seam becomes external*, and therefore how much of the system you can change independently.

### Station 1: Modular Monolith

The seam is entirely internal. There is one build, one deploy, one running process. The "modules" are just well-organized directories or packages inside a monorepo. Each team owns a directory or a monorepo package; the CI pipeline bundles everything into one artifact.

Nothing about this is wrong. In fact, for most products, this is the correct answer for a long time. The seams are explicit (TypeScript module boundaries, barrel files, internal package.json entries), but they are compile-time seams. A breaking change in one module is caught when the build fails.

The cost is that you cannot release one team's work without releasing everyone's work. Every deploy is a full-system deploy. For small to medium teams, this coordination overhead is modest. For large organizations where Team A is blocked waiting for Team B's release window, it becomes painful — but that pain is the signal that might justify moving right on the spectrum.

**Seam location:** build time, internal  
**Independent deploy:** no  
**Shared-dependency cost:** zero — everyone uses the same copy  
**SEO posture:** excellent — the server renders a single app  
**Operational weight:** lowest possible

### Station 2: Route-Split SPA

Still one deploy, one build, but routes are lazy-loaded. When the user navigates to `/checkout`, the browser fetches a separate chunk for the checkout code. This is standard code-splitting in any modern bundler.

This is often called a micro-frontend pattern, but it is not: there is still one pipeline, one deploy, one team responsible for the whole artifact. The lazy load is an *optimization*, not an *independence boundary*. If the checkout team wants to ship a fix, the whole app still needs to rebuild and redeploy.

It is worth naming this station explicitly because many teams reach for Module Federation when they actually only needed lazy loading. Route-splitting is dramatically simpler, has zero runtime composition risk, and costs almost nothing to operate.

**Seam location:** browser, at route transition, but still from one build  
**Independent deploy:** no  
**Shared-dependency cost:** zero  
**SEO posture:** good with SSR; requires care with CSR  
**Operational weight:** minimal — one deploy pipeline

### Station 3: Build-Time Package Composition

Here the seam becomes genuinely external — but it is resolved at build time, not at runtime. Each team publishes their slice as an npm package (or a monorepo package with workspace linking). The host application lists each remote as a dependency, installs it, and the bundler weaves everything together into a single output artifact.

This is compile-time safe: if the checkout package changes its exported API, the host's TypeScript compiler will catch the mismatch before anything ships. It also means you get tree-shaking, a single bundle optimizer pass, shared dependencies at zero cost, and a completely ordinary deployment.

The critical limitation: the remote team's change does not reach production until the *host* rebuilds and redeploys. If the checkout team publishes `@acme/checkout@2.4.1` at 2pm, users will not see that version until the host app runs `npm install` and redeploys. That is not independent deployment — it is federated ownership with a coordinated release. For teams that want to ship autonomously on their own schedule, build-time composition is a dead end.

Build-time composition is the model that most frequently creates the "we're doing micro-frontends!" misunderstanding. Teams experience autonomous *development* (each team owns their package) but still experience coupled *deployment*. The mismatch between expectation and reality generates frustration.

**Seam location:** build time, external package boundary  
**Independent deploy:** no — remote changes require host rebuild  
**Shared-dependency cost:** zero at runtime (same bundle); version conflicts surface at install  
**SEO posture:** excellent — single artifact, SSR-friendly  
**Operational weight:** low — one deploy pipeline, multiple package publishes

### Station 4: Runtime Composition via Module Federation

Here is where genuine independent deployment first appears. In a Module Federation setup, the host application loads remote code *over the network at runtime*. The remote team deploys their bundle to a CDN or server. The host has a configuration that says, in effect: "when you need the checkout module, fetch it from this URL." No host rebuild required. The checkout team ships on Tuesday at 2pm and users get the new code on Tuesday at 2pm.

Module Federation is a capability built into webpack (and available in other bundlers as a plugin or native feature). The mechanism uses import maps or a federation runtime to resolve module identifiers to remote URLs at load time. Custom elements and other runtime-composed approaches can achieve similar effects.

This is the first model where the seams become truly runtime contracts. The host and remote must agree on:

- What the remote exports (the **published API / shell-remote contract**)
- What shared dependencies exist and at what versions (**shared dependency** negotiation)
- How the remote mounts and unmounts in the host's DOM (**mount/unmount lifecycle**)

If the remote team changes their export signature and the host still has the old expectation, nothing will catch that until the browser throws a runtime error. The compile-time safety that build-time composition gave you is gone; now you need contract tests, monitoring, and careful versioning discipline to replace it.

**Shared dependency negotiation** is a subtle operational cost that deserves its own paragraph. Both the host and the remote likely depend on React (or Vue, or another framework). Loading two copies of React is expensive and often broken — React's context API, for instance, requires a single instance. Module Federation's shared-dependency mechanism allows the host and remotes to negotiate a single shared instance at runtime, but the negotiation has rules: version ranges must be compatible, singletons must be declared, and a mismatch surfaces as a silent second-copy load or a loud runtime error. This is not hard to manage, but it requires explicit configuration and ongoing governance as versions drift.

```js
// host webpack.config.js
new ModuleFederationPlugin({
  name: 'shell',
  remotes: { catalog: 'catalog@https://cdn.example.com/catalog/remoteEntry.js' },
  shared: {
    react: { singleton: true, requiredVersion: '^18.0.0', strictVersion: true },
    'react-dom': { singleton: true, requiredVersion: '^18.0.0' },
  },
})
```

`singleton: true` tells the runtime to load exactly one copy across host and remotes; `strictVersion: true` makes a mismatch fail loudly instead of silently loading a second copy.

**Seam location:** browser, at runtime, via network fetch  
**Independent deploy:** yes — first model where this is genuinely true  
**Shared-dependency cost:** requires version negotiation; misconfiguration causes bundle duplication or runtime errors  
**SEO posture:** requires extra investment — server-side rendering across Module Federation boundaries is possible but significantly more complex  
**Operational weight:** moderate to high — each remote has its own pipeline, CDN, versioning, and monitoring

### Station 5: Iframe Composition

The iframe is the oldest and most isolated form of browser composition. The host page renders an `<iframe>` pointing at a URL. The remote runs as a completely separate document, with its own JavaScript context, its own CSS scope, its own storage. There is no shared dependency problem because there is no sharing at all.

The isolation is genuinely extreme. An iframe crash does not take down the host page. A style from the host cannot bleed into the iframe. A remote team can use any framework, any version, any global they like, with zero coordination.

The integration ergonomics are correspondingly terrible. Communication between the host and the iframe goes through `postMessage`, which is stringly-typed, asynchronous, and requires both sides to agree on a message protocol.

```js
// host page
iframe.contentWindow.postMessage({ type: 'mfe:navigate', path: '/checkout' }, 'https://remote.example.com')

// inside the iframe
window.addEventListener('message', (event) => {
  if (event.origin !== 'https://shell.example.com') return
  if (event.data.type === 'mfe:navigate') router.push(event.data.path)
})
```

Both sides must check `event.origin` — an unchecked listener accepts messages from any page on the internet. Sizing the iframe to fit its content is famously difficult (the iframe does not know its own rendered height without JavaScript measurement). Deep links inside the iframe do not update the host page's URL bar unless you build explicit history synchronization. Accessibility tooling, focus management, and keyboard navigation all require deliberate extra work to cross the frame boundary. Mobile browsers have historically had scroll and viewport bugs inside iframes.

None of these are insurmountable, but they each cost engineering time. Iframes are the right call when you genuinely need hard isolation — a third-party widget, a legacy application that cannot be refactored, an embedded tool from a vendor — but they are a poor default for first-party micro-frontend composition.

**Seam location:** browser, at the document boundary  
**Independent deploy:** yes  
**Shared-dependency cost:** zero — no sharing exists  
**SEO posture:** poor — search engines generally do not index iframe content as part of the host page  
**Operational weight:** low to moderate for the mechanism, high for integration ergonomics

### Station 6: Edge and Server-Side Composition

Instead of the browser stitching the page together, you move the seam to the server or the edge network before the HTML reaches the browser. The user's first request arrives at a server or CDN node that fetches fragments from several upstream services and assembles them into a complete HTML document before responding.

The classical mechanisms for this are **SSI (Server-Side Includes)** and **ESI (Edge-Side Includes)**. SSI is an Apache/Nginx directive that instructs the server to replace a comment-like tag with the output of another request. ESI works similarly but runs at CDN layer, allowing caches to assemble pages from individually-cached fragments. More modern frameworks have built first-class server composition features — composing server-rendered components from multiple origin services at the framework level rather than through raw includes.

Edge and server composition recovers the two things that browser-only runtime composition struggles with most: **SEO posture** (search crawlers see a fully-rendered HTML document) and **first-paint performance** (the browser receives complete HTML immediately, no client-side fetch required). For content-heavy products where search ranking and perceived load time are critical, these are significant advantages.

The cost is infrastructure. You are now running an assembly layer — something that knows about all the fragment origins, can call them in parallel or sequence, handles partial failures gracefully, and ideally caches aggressively. That layer needs to be built, operated, monitored, and scaled. For organizations already running an API gateway or reverse proxy, the overhead can be modest. For organizations without that infrastructure, it is a meaningful addition to the operational tax.

**Seam location:** server or edge network, before the browser sees the response  
**Independent deploy:** yes — each fragment service deploys independently  
**Shared-dependency cost:** depends on client-side hydration strategy; can be significant if each fragment also hydrates independently  
**SEO posture:** excellent — the browser receives complete HTML  
**Operational weight:** high — requires an assembly/composition layer

### Station 7: Web Components

**Web Components** (specifically **custom elements**, the part of the spec most relevant here) allow each slice to be distributed as a self-contained HTML element — `<acme-checkout>`, `<acme-nav>` — that any host page can drop in regardless of what framework the host uses. The integration API is the custom element tag name and its attributes/properties/events, which are framework-agnostic by design.

The appeal is real. A design system built as custom elements can be consumed by a React host, a Vue host, a server-rendered Rails page, and a vanilla JavaScript prototype, all without the host caring about implementation details. For framework-agnostic distribution, web components are genuinely powerful.

The integration friction is also real. Styling custom elements requires either CSS custom properties (design tokens) and `::part()` selectors for external styling, or the `shadow DOM`, which isolates styles by design and makes global theme application non-trivial. Passing complex data (objects, arrays) into a custom element via attributes requires serialization or direct property assignment, bypassing the normal declarative template patterns of host frameworks. Server-side rendering of custom elements has improved but still requires either Declarative Shadow DOM (a relatively recent addition to the spec) or a polyfill/prerender step. And "framework-agnostic" often means "framework-adjacent friction" — a React host using a custom element still has to manage event listener wiring and ref-based property setting in a way that feels unnatural.

Web components are the right model when cross-framework distribution genuinely matters — a third-party widget ecosystem, a platform where customers embed your components in their own apps — and the wrong default when your entire product is a single-framework SPA and the appeal is just the idea of independence.

**Seam location:** browser, at the custom element instantiation boundary  
**Independent deploy:** yes, if loaded dynamically (via import map or script tag); no, if bundled  
**Shared-dependency cost:** framework instances are isolated per component, which avoids conflicts but costs bundle size; utility libraries may be duplicated  
**SEO posture:** possible with Declarative Shadow DOM; requires explicit attention  
**Operational weight:** low for the mechanism; moderate for the cross-framework interop discipline

---

### The Core Tradeoff Axes

Every model on the spectrum is making a bet on three fundamental axes. Understanding them lets you place any new model you encounter — including ones that don't exist yet.

**Compile-time safety vs. runtime independence.** The further left on the spectrum (closer to the monolith), the more the compiler and build system catch integration errors before they reach users. The further right (closer to runtime fetch), the more you gain deployment independence but lose the safety net. Build-time composition sits at the sweet spot for teams that want cross-team code ownership without risking runtime failures. Module Federation sits at the other end, gaining full independence at the cost of needing runtime contract discipline.

**Isolation strength vs. integration ergonomics.** Iframes offer the strongest isolation of any model. They are also the hardest to integrate with. Web components offer strong styling isolation via shadow DOM, at the cost of cross-framework ergonomics. Module Federation offers weaker isolation (shared JS context, shared DOM) but smooth integration. Server composition offers strong isolation at the network layer but requires careful thought about how client-side hydration works across fragments.

**Infrastructure cost vs. first-paint and SEO.** Browser runtime composition is cheap to operate (no server infrastructure) but struggles with SEO and first-paint unless you invest in SSR. Server and edge composition solve SEO and first-paint natively but require you to build and run an assembly layer. The two ends of the spectrum are not interchangeable; if your product lives or dies by search ranking, server composition is not optional.

---

## The Workflow (Copy This)

Use this process when a team asks "what composition model should we use?"

**Step 1: Identify the independence requirement.**

Ask: does each team need to ship to production on their own schedule without coordinating with any other team? If no — if teams are comfortable with a shared release cadence — models to the left of the spectrum (modular monolith, route-split SPA, build-time package) are far simpler and should be the default. If yes, note which teams specifically need that independence and for which parts of the product.

**Step 2: Identify the isolation requirement.**

Ask: is there a hard requirement that a failure in one slice cannot affect other slices? Or a security requirement that one slice must not be able to read another's memory? If yes, iframes are the only model that provides hard isolation. If you need soft isolation (CSS scoping, independent error boundaries, failure containment that is mostly but not perfectly hard), Module Federation with error boundaries and web components with shadow DOM both provide reasonable approaches.

**Step 3: Identify the SEO and first-paint requirement.**

Ask: does this surface need to rank in search results, or does it need to load fully-formed HTML for performance? If yes to either, you need some form of server-side rendering. That means either a modular monolith/route-split SPA with SSR, or server/edge composition. Browser-only runtime models require significant extra investment to match the SEO and first-paint of server-rendered approaches.

**Step 4: Inventory the teams and tech stacks.**

Ask: are all teams using the same framework and roughly the same major version? If yes, shared-dependency management is tractable and Module Federation is viable. If no — if you have React teams and Vue teams and a legacy Backbone widget — web components or iframes become more attractive as the integration API.

**Step 5: Price the operational tax.**

Ask: who will own the composition infrastructure? Module Federation requires each remote to have its own CI pipeline, CDN distribution, and monitoring. Server/edge composition requires an assembly layer. Iframes require a `postMessage` protocol. Be honest about the total ownership cost, not just the initial setup.

**Step 6: Place your product on the spectrum.**

Based on your answers to steps 1–5, identify the *leftmost model on the spectrum* that satisfies all your constraints. That is almost always the right answer. Moving right on the spectrum increases complexity; only move right when a constraint forces you to.

**Step 7: Name the seam explicitly.**

Once you have chosen a model, write down: what is the contract at the seam? What does the host promise to provide? What does the remote promise to export? What happens when one side fails? That contract is your integration boundary and must be treated as a published API — even if it currently lives in a Slack message.

---

## Produce the Artifact

The deliverable for this lesson is a one-page comparison table. Fill in the right column cells for your specific product as you produce it; the cells below are the canonical characterizations for reference.

```markdown
# Composition Model Comparison

| Model                      | Seam Location            | Independent Deploy? | Sharpest Tradeoff                                                  |
|---------------------------|--------------------------|---------------------|--------------------------------------------------------------------|
| Modular monolith           | Internal (build time)    | No                  | Safest and simplest, but one deploy touches everything             |
| Route-split SPA            | Build time (code-split)  | No                  | Free performance win, but not a deploy-independence boundary       |
| Build-time package         | Build time (npm/package) | No                  | Compile-time safe, but remote changes require host redeploy        |
| Runtime Module Federation  | Browser (network fetch)  | Yes                 | True independence, but runtime contract replaces compile safety    |
| Iframe                     | Browser (document)       | Yes                 | Hardest isolation, worst integration ergonomics                    |
| Edge/server composition    | Server or CDN edge       | Yes                 | Best SEO + first-paint, but requires composition infrastructure    |
| Web components             | Browser (custom element) | Yes (if dynamic)    | Framework-agnostic API, but cross-framework interop friction       |

## Notes for [your product name]

- Independence requirement: [which teams, which surfaces]
- Isolation requirement: [hard / soft / none]
- SEO / first-paint requirement: [yes / no / partial]
- Tech stack homogeneity: [all same / mixed frameworks]
- Chosen model: [name]
- The seam contract: [what host provides, what remote exports, failure behavior]
```

Print this table or paste it into a Confluence/Notion page before any architectural discussion. The goal is to make the implicit explicit: when someone says "we should do micro-frontends," this table forces the conversation toward "with which composition model, and why?"

---

## Pitfalls

**Pitfall 1: Treating Module Federation as synonymous with micro-frontends**

*The tell:* The team says "we're going micro-frontends" and immediately asks "which version of webpack do we need?" or "should we use Vite Federation or webpack?" The technology discussion happens before the architecture discussion.

*Fix:* Reframe the question. Module Federation is one mechanism among seven on the spectrum. Ask first: do you actually need runtime independent deployment? If the answer is "well, we'd like it eventually," the correct next step is to start with build-time package composition or a modular monolith and move right on the spectrum only when independent deployment becomes a live requirement, not a theoretical one. The operational overhead of Module Federation is real and ongoing.

**Pitfall 2: Choosing build-time composition and expecting independent deploys**

*The tell:* Team A publishes a new version of their npm package, and then files a ticket asking the platform team to "deploy the new checkout." The platform team replies that they need to run the host app's CI pipeline first. Team A is confused about why their "micro-frontend" is not independent.

*Fix:* Be explicit about the distinction between *development* independence (each team owns a package) and *deployment* independence (each team ships to production without coordination). Build-time package composition provides the former, not the latter. If deployment independence is a genuine requirement, you need to move to runtime composition (Module Federation or server composition). If it is not a genuine requirement, build-time composition is the right and much simpler choice — but call it what it is.

**Pitfall 3: Reaching for iframes by reflex and eating the integration cost**

*The tell:* "Let's just use an iframe, it's the safest option." This is said early in the discussion, before the integration requirements are known. Later, the team spends weeks debugging `postMessage` protocols, scroll behavior, accessibility failures, and history synchronization.

*Fix:* Use iframes when you actually need hard document-level isolation — third-party untrusted code, a legacy application with uncontrollable globals, a vendor embed. For first-party composition where teams share a framework and a domain, the integration cost of iframes is almost never justified. Default to Module Federation or server composition for first-party work, and choose iframes only when you can articulate the specific isolation requirement they satisfy.

**Pitfall 4: Assuming web components are free framework-agnostic glue**

*The tell:* "We'll build everything as web components and then any team can use any framework." The team underestimates the styling, SSR, and property-passing friction and later discovers that the React wrapper components needed to make custom elements ergonomic in React have become their own maintenance burden.

*Fix:* Web components are a strong choice for cross-framework distribution where you are genuinely publishing to consumers you do not control — a component library distributed to multiple unrelated product teams, or a widget embedded in third-party pages. For an internal product where all teams are using the same framework, a well-versioned npm package with TypeScript types is almost always simpler. If you do choose web components, plan explicitly for: SSR strategy (Declarative Shadow DOM or prerender), complex data passing via properties not attributes, and CSS custom property theming via design tokens.

**Pitfall 5: Ignoring SEO until server composition becomes a rewrite**

*The tell:* The team builds a browser-only runtime-composed architecture (Module Federation with pure client-side rendering) and ships it. Six months later, the SEO team reports that search rankings have collapsed for key pages. The team investigates and realizes that dynamic content assembled in the browser is not being indexed. The fix requires adding server-side rendering across Module Federation boundaries, which turns out to be substantially more complex than adding SSR to a monolith.

*Fix:* SEO and first-paint requirements must be assessed in step 3 of the workflow, before choosing a composition model. If those requirements are present, server or edge composition should be on the shortlist from the start. If the team wants browser-only runtime composition for other reasons, they must invest in SSR from day one — retrofitting it is painful. A question worth asking explicitly: "If a Googlebot crawls this page tomorrow morning, will it see the content?" If the answer is no, you have an SEO debt.

**Pitfall 6: Picking a model before knowing where the seam should be**

*The tell:* "We've decided to use Module Federation. Now where should we split the app?" The technology decision precedes the architectural decision. The team then struggles to find a natural split point and ends up cutting across a technical layer (all the navigation in one remote, all the forms in another) rather than a domain boundary.

*Fix:* The seam location is an architectural decision, not a technology decision. It should be driven by team ownership, domain boundaries, and delivery independence requirements — topics covered at rung 3 (Conway's Law and the Inverse Conway Maneuver) and rung 4 (finding natural seams). The composition model is then chosen to support the seam location you have already identified. The order is: (1) identify the seam, (2) identify the model that supports that seam, (3) identify the technology that implements that model.

---

## Terms Used

- **Seam**: The boundary between two separately maintained pieces of code; the point where a contract must be explicitly maintained. An internal seam is inside one build; an external seam crosses a deploy boundary.

- **Composition model**: The strategy for how independently authored UI pieces are stitched together into what the user experiences. Defined by where and when the stitching happens.

- **Integration seam**: Synonymous with seam, often used specifically for the boundary in a micro-frontend architecture where the host and remote meet.

- **Modular monolith**: A single-deploy application organized into well-bounded internal modules. Seams are internal and compile-time. Teams own modules, not deploys.

- **Route-split SPA**: A single-deploy SPA that lazy-loads route chunks. A performance optimization, not an independence boundary.

- **Build-time composition**: Composition where each slice is published as a package and the host integrates them at build time. Compile-time safe; not independently deployable.

- **Runtime composition**: Composition where slices are loaded at runtime (typically over a network fetch). Independently deployable; requires runtime contract discipline.

- **Module Federation**: A mechanism (available in webpack and other bundlers/runtimes) that allows a JavaScript application to consume modules from another application at runtime via a network fetch, with shared-dependency negotiation.

- **Import map**: A browser-native (or polyfilled) mechanism for mapping JavaScript module specifiers to URLs. Can be used for runtime composition as an alternative or complement to Module Federation.

- **Iframe composition**: Embedding a remote slice as a separate document via an HTML `<iframe>`. Provides hard document-level isolation at the cost of severe integration ergonomics.

- **Edge-side composition (ESI)**: A mechanism where a CDN or reverse proxy assembles HTML fragments from multiple origins before serving the response. ESI (Edge-Side Includes) is the protocol name.

- **Server-side composition (SSI)**: A mechanism where a web server assembles HTML fragments from multiple origins before serving the response. SSI (Server-Side Includes) is the classical form; modern frameworks implement similar capabilities at the component level.

- **Web components**: A set of browser standards (custom elements, shadow DOM, HTML templates) that allow self-contained, encapsulated UI elements to be defined and distributed independently of any framework.

- **Custom elements**: The specific web-components API that allows developers to define new HTML tags with custom behavior. The primary integration API for web-component composition.

- **Independently deployable**: A unit of code that can be shipped to production without requiring any other unit to rebuild or redeploy. The defining property of a micro-frontend remote (as distinct from a module in a monolith).

- **Host / Shell**: The application that orchestrates composition — it decides which remotes to load, when, and where in the DOM.

- **Remote**: A unit of UI that is loaded and mounted by the host at the composition seam.

- **Shared dependency**: A library that both the host and one or more remotes use. At runtime, a shared dependency should ideally be loaded once; multiple copies cause bundle duplication and can cause runtime errors in libraries that rely on a singleton instance.

- **Singleton dependency**: A shared dependency that cannot function correctly with more than one instance in the same runtime (React, for example, uses module-level state for context and hooks).

- **Operational tax**: The ongoing engineering and infrastructure cost of maintaining a given architecture. In the spectrum, this generally increases as you move toward runtime and edge composition.

- **Bundle duplication**: The condition where the same library code is loaded more than once because two different remotes each bundled their own copy. Increases parse time and memory usage.

- **Published API / shell-remote contract**: The explicit, versioned agreement between host and remote about what the remote exports, what props it accepts, what events it emits, and what lifecycle methods it implements.

---

## Going Deeper

**Read:**
- The original "Micro Frontends" article by Cam Jackson (Martin Fowler's blog) — he walks through several of these composition models with concrete examples and introduced the term to many practitioners.
- The webpack Module Federation documentation — particularly the shared-dependency configuration section — is the most direct source for understanding how runtime composition actually works technically.
- The web.dev articles on Declarative Shadow DOM explain the SSR story for web components better than most other sources.

**Practice:**
- Take a product you currently work on or know well. Apply the seven-step workflow from this lesson. Write the comparison table. What model are you currently using? What model does the table suggest? Are they the same?
- Find a team that uses Module Federation in production. Ask them: what broke first? What does their contract testing look like? How do they handle shared-dependency version mismatches? First-hand operational stories will teach you more than any documentation.

**Bridge to Rung 3 — The org chart actually picks the seam:**

This lesson treated the composition model as a technical choice driven by delivery, isolation, and SEO requirements. That framing is incomplete. The deeper truth is that the most important factor in where a seam lands is *who owns what* — which team is accountable for which part of the product. Conway's Law states that organizations ship systems that mirror their own communication structure. If your three teams own auth, checkout, and catalog, your architecture will eventually reflect that boundary whether you plan it or not.

Rung 3 introduces Conway's Law and the Inverse Conway Maneuver: instead of waiting for the org chart to accidentally shape your architecture, you deliberately design the team structure to produce the architecture you want. It also introduces Team Topologies — specifically stream-aligned teams and platform teams — as a vocabulary for talking about how teams should be shaped around the domain seams the spec wants to create. The punchline of rung 3 is that the composition model you just learned to choose is downstream of an organizational decision, and the most common mistake architects make is picking a composition model before the org structure supports it.
