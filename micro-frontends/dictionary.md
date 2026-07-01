# Micro-Frontends — Independently Deployed UIs — Dictionary

Every term used across the ten lessons, in plain English. If a word felt like jargon in a lesson, the definition is here.

---

**Anti-pattern**: A solution that looks reasonable on the surface but reliably causes pain over time. In micro-frontend work the canonical anti-patterns are the distributed monolith, slicing by technical layer instead of domain, and using coordination overhead to paper over what is really a monolith problem.

**Base path**: The URL prefix that a remote owns and is responsible for rendering, e.g. `/orders`. The shell mounts the correct remote when the current URL starts with a registered base path, and the remote handles everything under it.

**Blast radius**: How much of the system breaks if one piece fails or is deployed badly. A core goal of micro-frontends is to reduce blast radius so that a bad deploy of the checkout remote does not take down the product-catalog remote.

**Bounded context**: A term from Domain-Driven Design for the explicit boundary inside which a single model (vocabulary, rules, data shapes) is consistent and authoritative. A bounded context is often the right unit of ownership for one micro-frontend team.

**Breaking change**: A change to a published API — including a remote's mount interface, prop shape, or exported module — that forces callers to update their own code before the new version works. Breaking changes require a deprecation window or coordinated release in a micro-frontend system.

**Browser history**: The browser's built-in stack of visited URLs, manipulated via the History API (`pushState`, `replaceState`, `popstate`). In a micro-frontend shell, only the shell should write to browser history at the top level; remotes write only to their own sub-path slice.

**Build-time composition**: An integration model where remote code is consumed as a versioned npm (or equivalent) package and bundled together at build time. The seam is a package version; you get strong type-checking but lose independent deployability because shipping a change requires rebuilding and redeploying the consumer.

**Bundle duplication**: When two or more remotes each ship their own copy of the same library (React, lodash, a design-system) because they were bundled independently. Duplicate bundles increase page weight and can cause subtle runtime bugs when two React instances each manage their own state trees.

**Change-coupling**: The situation where changing one module or remote consistently requires a simultaneous change in another. High change-coupling between two remotes is a signal that the seam between them is in the wrong place.

**Client-side navigation**: Moving between views by having JavaScript update the URL and swap DOM content, without a full page reload. All remotes in a shell SPA share one browser tab, so client-side navigation must be coordinated at the shell level to avoid conflicts.

**Cognitive load**: The mental effort a developer must carry to understand, change, and operate a piece of the system. Team Topologies frames team health in terms of keeping cognitive load within a team's capacity; splitting to micro-frontends is justified only when the monolith's cognitive load exceeds that capacity.

**Cognitive load budget**: The practical ceiling of complexity a single team can sustainably own. When a frontend's surface area pushes a team past its cognitive load budget, splitting into separate owned remotes becomes worth the operational cost.

**Cohesion**: How closely related the things inside a module or service are. High cohesion means everything in a remote belongs together because it serves the same business capability; low cohesion means the remote is a grab-bag that changes for many unrelated reasons.

**Component library**: A shared set of reusable UI components (buttons, modals, form fields) typically distributed as a versioned package. In a micro-frontend system the component library is a design-system building block consumed by remotes, distinct from the remotes themselves.

**Composition model**: The strategy that determines where and how independent frontend pieces are stitched together into one coherent UI — at build time, in the browser at runtime, at the server, or at the network edge. Choosing a composition model is the central architectural decision in any micro-frontend design.

**Contract testing**: A testing technique where the consumer of an API records what it expects (the contract) and the provider verifies it satisfies that contract independently, without a full deployed integration. In micro-frontends this catches breaking changes to the shell-remote interface before they reach production.

**Conway's Law**: The observation (attributed to Melvin Conway) that organizations design systems that mirror their own communication structure. A monolithic codebase owned by tightly coupled teams and a micro-frontend architecture owned by siloed teams are both natural outcomes of Conway's Law operating in different org shapes.

**Coupling**: The degree to which one module depends on the internals of another. Loose coupling means a remote can be changed or redeployed without requiring changes in the shell or other remotes; tight coupling undermines the core promise of micro-frontends.

**Cross-remote navigation**: A user action in one remote that needs to send the user to a URL owned by a different remote. The correct pattern is always to go through the shell (push to browser history or emit a navigation event) rather than one remote directly importing and calling another.

**Custom elements**: The part of the Web Components standard that lets you define new HTML tags with their own lifecycle callbacks (`connectedCallback`, `disconnectedCallback`, etc.). Custom elements are one way to expose a remote as a framework-agnostic mount point.

**Data-coupling**: A specific form of coupling where two remotes share a mutable data store or pass complex object shapes across their boundary. Data-coupling is the hardest form to untangle and is a strong warning sign that a seam is in the wrong place.

**Deep link**: A URL that points directly to a specific piece of content or state deep inside a remote's sub-route tree. Deep links must continue to work after any deployment; this constrains how remotes may structure their internal routing.

**Deprecation window**: A defined period during which both an old and a new version of an interface are simultaneously supported. This gives consumers time to migrate before the old version is removed, and is essential when managing breaking changes in a shell-remote contract.

**Design system**: The shared set of visual rules, interaction patterns, components, and tokens that make multiple independently owned UIs look and feel like one product. In a micro-frontend system, governing the design system is a platform-team responsibility.

**Design tokens**: Named variables (color, spacing, typography, elevation) that express a design decision once and are consumed everywhere. Tokens are the lowest-coupling layer of a shared design system; remotes can import a token file without taking a hard dependency on a full component library version.

**Distributed monolith**: An anti-pattern where the system is split into separate deployable units but they are so tightly coupled that all units must be deployed together for any change to work. A distributed monolith combines the operational cost of distribution with none of the autonomy benefits.

**Distributed tracing**: An observability technique that tracks a request or user action across multiple services or frontend fragments by passing a common trace identifier through every hop. In a micro-frontend system, trace context must be propagated across remote boundaries to reconstruct a full session picture.

**Drift**: The gradual divergence between the design-system version a remote uses and the canonical current version, or between two remotes' assumptions about a shared interface. Drift accumulates silently and surfaces as visual inconsistency or runtime incompatibility.

**End-to-end testing**: Tests that exercise the full assembled system from a real browser perspective, covering the shell, one or more remotes, and any backing services. End-to-end tests are the last safety net but are expensive to maintain; in a micro-frontend system they are kept to a small set of critical user journeys.

**Error attribution**: The ability to trace a runtime error in production back to the specific remote (and therefore team) that owns the code that failed. Without explicit attribution, errors from multiple remotes blur together in a shared error tracker.

**Error boundary**: A component-level mechanism (native in React, implemented manually in other frameworks) that catches rendering errors in a subtree and renders a fallback UI instead of crashing the whole page. Error boundaries are the primary tool for remote-level error isolation.

**Error isolation**: The property that a failure inside one remote does not crash or corrupt sibling remotes or the shell. Achieved through error boundaries, defensive mount logic, and explicit degradation states in the shell-remote contract.

**ESI (Edge-Side Includes)**: A markup language processed by an edge cache or CDN that lets a single HTML response be assembled from multiple fragment URLs at the network edge. ESI is an edge-side composition mechanism with wide CDN support but limited expressiveness.

**Event bus**: A shared publish-subscribe channel through which remotes and the shell communicate without direct references to each other. Remotes emit named events; the shell or other remotes subscribe. The event schema is part of the published API.

**Full document load**: A navigation that causes the browser to discard the current page and fetch a new HTML document from the server. In a multi-page or hybrid micro-frontend architecture, navigating between remotes may trigger a full document load; in a shell SPA it does not.

**Governance**: The policies, tooling, and social processes a platform team uses to ensure remotes stay within agreed constraints — on design-system versions, dependency ranges, performance budgets, and API contracts. Without governance, a micro-frontend system drifts into inconsistency.

**Graceful degradation**: The ability of the overall UI to continue serving users in a reduced but functional state when one remote fails to load or renders an error. The shell must have explicit fallback behavior for every remote mount point.

**Host**: The runtime environment that loads and mounts one or more remotes. In Module Federation terminology the host is the application that consumes exposed modules from remote containers. Often used interchangeably with shell, though "host" emphasizes the runtime loading mechanism and "shell" emphasizes the layout and orchestration role.

**Identity federation**: An arrangement where multiple systems (or remotes owned by multiple teams) trust a common identity provider, so a user authenticated once is recognized everywhere without re-login. Federation is the scalable answer to the auth-sharing problem in large micro-frontend deployments.

**Identity issuer**: The authoritative system that mints and signs identity tokens (a JWT access token, an OIDC ID token). In a micro-frontend system there should be exactly one identity issuer; remotes validate tokens but never issue them.

**Iframe composition**: An integration model where each remote runs in a separate `<iframe>` element. Iframes provide the strongest isolation (separate DOM, separate JavaScript context, separate origin) at the cost of communication complexity, styling constraints, and accessibility challenges.

**Import map**: A browser-native JSON structure that maps bare module specifiers (like `"react"`) to URLs. Import maps enable runtime composition without a bundler: each remote can declare its own dependencies, and a shared import map can wire them to singleton URLs to prevent duplication.

**Independently deployable**: The property that a team can build, test, and ship their remote to production without coordinating a release with any other team or waiting for a combined build. Independent deployability is the defining property that distinguishes a true micro-frontend from a modular monolith or a distributed monolith.

**Integration seam**: The boundary point where two independently owned pieces of the system meet and exchange information. The choice of where to place integration seams — and therefore which mechanism governs them — is the central design question in micro-frontend architecture.

**Integration smoke test**: A minimal automated test that confirms a deployed remote can actually be loaded by the shell and renders its primary content without error. Smoke tests run against real deployed environments and catch wiring failures that unit tests cannot see.

**Integration testing**: Tests that verify two or more components or remotes work together correctly across their shared boundary, without necessarily exercising the full end-to-end stack. In micro-frontends, integration tests are most valuable at the shell-remote contract layer.

**Inverse Conway Maneuver**: The deliberate strategy of restructuring the organization's team boundaries to match the desired system architecture, using Conway's Law in reverse. Rather than letting communication patterns dictate the architecture, you reshape the teams to produce the architecture you want.

**Isolation testing**: Tests that verify a single remote in isolation from the shell and all other remotes — essentially unit and component tests scoped to one team's ownership boundary. Isolation tests are fast, easy to run in CI, and owned entirely by one team.

**Lazy-loaded route**: A route whose code is not included in the initial bundle but is fetched on demand when the user first navigates to it. Lazy loading is a prerequisite for many micro-frontend composition patterns; it is also available inside a monolith and does not by itself mean micro-frontend architecture.

**Least privilege**: The security principle that each component or remote should have access to only the data and capabilities it needs for its specific function, nothing more. In micro-frontends this applies especially to auth tokens: a remote should receive only the scopes it needs, not the full user token.

**Micro-frontend**: An independently deployable, team-owned slice of a user-facing application. The "micro" in the name refers to the release and ownership unit being scoped to a business-domain slice, not to small code size. A micro-frontend is independently deployable — that is the defining quality.

**Modular monolith**: An application structured into well-separated modules (with clear interfaces and ownership) that is nevertheless built and deployed as a single unit. A modular monolith is a legitimate architectural choice; it carries lower operational cost than micro-frontends and is often the right default until genuine org pressure justifies splitting.

**Module Federation**: A capability (first shipped in Webpack 5, later available in other bundlers) that allows a JavaScript build to expose modules that other builds can load at runtime, without bundling them together at build time. Module Federation is currently the most widely used mechanism for runtime micro-frontend composition in JavaScript ecosystems.

**Monorepo package**: A library or application maintained in the same version-control repository as other packages, typically managed with a workspace tool. A monorepo package can be published and consumed independently, but because it lives in one repo it is often change-coupled with siblings — a monorepo does not automatically mean micro-frontend.

**Mount/unmount lifecycle**: The explicit protocol by which the shell tells a remote to start rendering (`mount`) and to clean up and stop rendering (`unmount`). A well-defined mount/unmount lifecycle prevents memory leaks, event-listener accumulation, and style bleed when remotes are swapped in and out.

**OIDC (OpenID Connect)**: An identity layer on top of OAuth 2.0 that lets a client verify the identity of an end user based on authentication performed by an authorization server, and obtain basic profile information. OIDC is the standard mechanism for federated identity in web systems, including multi-remote micro-frontend applications.

**Operational tax**: The ongoing cost — in engineering time, tooling, coordination overhead, and incident complexity — of running a micro-frontend architecture versus a monolith. Every split adds to the operational tax; the only justification for paying it is genuine, sustained delivery benefit from team autonomy.

**Performance budget**: A defined ceiling on metrics like total page weight, time-to-interactive, or bundle size for a given route or experience. In a micro-frontend system, bundles from multiple remotes accumulate on the same page; enforcing per-remote performance budgets prevents individual teams from quietly degrading the overall experience.

**Platform team**: In Team Topologies, a team that provides internal services, tooling, and shared infrastructure to stream-aligned teams so those teams can move faster. In a micro-frontend context the platform team typically owns the shell, the design system, CI/CD scaffolding, the shared dependency policy, and observability tooling.

**Prop-shape drift**: The gradual divergence between the props a shell passes to a remote and the props the remote actually expects. Because prop shapes are often informally agreed rather than formally typed across the boundary, drift accumulates when either side evolves without updating the other.

**Props**: Named data values passed from a parent to a child at mount time — the inbound half of the shell-remote contract. Props flow one direction: shell pushes context and configuration into the remote. The remote should not mutate props or expect them to update after mount without an explicit refresh protocol.

**Published API (contract)**: The explicit, documented, versioned interface a remote exposes to the shell (and vice versa). It covers the mount/unmount lifecycle, the props the remote accepts, the events it emits, and the routes it owns. Anything not in the published API is an internal implementation detail that should not be relied upon.

**Remote**: A micro-frontend unit that is loaded and mounted by a shell or host at runtime. A remote owns a bounded slice of the UI, exposes a defined mount interface, and can be deployed independently. The term comes from Module Federation's vocabulary but is used broadly to mean any independently deployable UI fragment.

**Reverse proxy**: A server that sits in front of multiple upstream services and routes incoming requests to the correct one based on URL pattern, headers, or other rules. In edge-side or server-side composition, a reverse proxy (or CDN routing layer) can assemble responses from multiple remotes before delivering HTML to the browser.

**Root-domain cookie**: An HTTP cookie scoped to the top-level domain (e.g., `.example.com`) so that it is sent by the browser to every subdomain of that domain. Root-domain cookies are one mechanism for sharing an auth session across micro-frontends served from different subdomains without passing tokens through JavaScript.

**Route collision**: The situation where two remotes both claim ownership of the same URL path, causing the shell to behave ambiguously or incorrectly. Preventing route collisions requires a centrally maintained top-level route table.

**Route-split SPA**: A single-page application where different route groups are built into separate bundles and loaded lazily. Route-splitting is a performance optimization within a monolith; it does not provide independent deployability or team-ownership boundaries unless combined with a full micro-frontend architecture.

**Routing surface**: The set of URL paths and patterns a remote declares it owns. The routing surface is part of the published API between shell and remote; the shell uses it to decide which remote to mount for a given URL.

**Seam**: A point in the system where two independently changeable pieces meet. A good seam aligns with a team and domain boundary, has a stable interface, and changes rarely. A bad seam cuts across domains, is chatty, or must change whenever the business logic on either side changes.

**Semantic versioning**: A versioning convention where version numbers take the form `MAJOR.MINOR.PATCH` with defined rules: increment MAJOR for breaking changes, MINOR for new backward-compatible features, PATCH for backward-compatible bug fixes. Semantic versioning is the standard way to communicate the impact of a change in a published micro-frontend contract.

**Session**: The server- or client-side record that associates a series of requests with a single authenticated user. In a micro-frontend system, session management must be centralized — typically in the shell or an identity provider — so that all remotes see a consistent auth state.

**Session correlation**: The ability to tie all events, errors, and traces from a single user session across multiple remotes into one coherent timeline. Requires a shared session identifier that is propagated into every remote's telemetry.

**Shared dependency**: A library (React, a router, a utility package) that multiple remotes need and that ideally loads only once in the browser. How shared dependencies are managed — build-time deduplication, Module Federation shared config, import maps — determines whether remotes pay a bundle duplication tax.

**Shared state**: Application state that more than one remote needs to read or write. The default in micro-frontends should be not to share mutable state across remote boundaries; where sharing is unavoidable it should be mediated by the shell, not by remotes accessing each other directly.

**Shell**: The outer application that owns the page skeleton, top-level routing, global nav, auth context, and the logic that decides which remotes to mount where. The shell is the orchestrator; remotes are the performers. The shell-remote relationship is the central contract in any micro-frontend architecture.

**Shell-mediated navigation**: Any navigation across remote boundaries that goes through the shell rather than one remote directly addressing another. The shell is the single authority on which remote is visible at any given time; direct remote-to-remote navigation bypasses that authority and creates hidden coupling.

**Shell-owned store**: A state container managed by the shell that remotes may read from (and in limited cases write to) through a defined API. Shell-owned stores are the correct pattern for truly global state like the current user, feature flags, and theme settings.

**Shell-owned token**: An auth token that the shell holds in memory (or a secure cookie) and passes to remotes as a prop or injects into outgoing requests. Shell ownership of the token means there is one refresh path and one revocation point.

**Shell-remote contract**: The complete, versioned specification of how the shell and a given remote interact: mount/unmount signatures, accepted props, emitted events, owned routes, and shared dependency expectations. Treating this as a published API — not an informal agreement — is what makes independent deployability safe in practice.

**Singleton dependency**: A shared library that must exist as exactly one instance in the browser at runtime. React is the classic example: two React instances managing state in the same page produce bugs that are difficult to diagnose. Singletons require explicit coordination in a micro-frontend system.

**Single-page application (SPA)**: A web application that loads one HTML document and then handles all navigation by updating the DOM in place via JavaScript, without full page reloads. Most micro-frontend shells are SPAs; the shell SPA pattern is what makes client-side composition and lazy remote loading possible.

**Slice by domain**: The practice of dividing the frontend along business-capability boundaries (checkout, product catalog, user profile) so that each slice is cohesive and owned by one team. Domain slicing aligns seams with organizational and data-model boundaries and is the recommended split strategy.

**Slice by technical layer**: The anti-pattern of dividing the frontend by technical concern (all forms in one remote, all data tables in another, all navigation in a third) rather than by business domain. Technical-layer splits produce highly change-coupled remotes because any business feature spans all layers.

**SSI (Server-Side Includes)**: A simple server-side templating directive that instructs a web server to fetch a fragment URL and inline its response into the main HTML document at delivery time. SSI is a legacy server-side composition mechanism with wide server support and minimal expressiveness.

**SSO (Single Sign-On)**: An authentication arrangement where a user authenticates once to a central identity provider and is then recognized by multiple separate applications or remotes without re-entering credentials. SSO is the standard answer to the shared auth problem in enterprise micro-frontend deployments.

**Stream-aligned team**: In Team Topologies, a team organized around a continuous flow of work aligned to a business domain or user journey, with end-to-end ownership of that slice. Stream-aligned teams are the primary team type that micro-frontend architecture is designed to support.

**Strangler migration**: A technique for incrementally replacing a legacy application by standing up a new micro-frontend alongside it, routing increasing portions of traffic to the new system, and gradually strangling the old one until it can be removed. The strangler pattern lets teams migrate without a risky big-bang rewrite.

**Sub-route**: Any URL path that falls under a remote's registered base path and is handled internally by that remote's own router. The shell does not need to know the sub-route structure; the remote owns it entirely.

**Team Topologies**: A framework (described in the book by Skelton and Pais) for designing team structures to minimize cognitive load and optimize for fast flow. The core team types — stream-aligned, platform, enabling, complicated-subsystem — map directly onto the roles teams play in a mature micro-frontend system.

**Token**: A piece of data (commonly a signed JSON Web Token) that asserts claims about a user's identity and permissions, issued by an identity provider and verified by consuming services. Tokens are the standard medium of auth information passed from the shell to remotes or to backend APIs.

**Token duplication**: The situation where more than one remote independently fetches, stores, or refreshes an auth token rather than consuming a single shell-owned token. Duplication creates multiple refresh race conditions, multiple revocation surfaces, and inconsistent auth state.

**Token refresh**: The process of obtaining a new access token before the current one expires, using a refresh token or silent re-authentication flow. In a micro-frontend system, token refresh must happen in exactly one place — the shell — so that all remotes simultaneously see the new token.

**Top-level route table**: The shell's registry of which base path maps to which remote. The top-level route table is the shell's authoritative source of truth for navigation; it must be managed to prevent route collisions and to ensure every URL in the application is owned by exactly one remote.

**Trace context propagation**: The practice of forwarding a distributed trace's identifying headers (such as `traceparent` from the W3C Trace Context standard) from the shell through remote mount calls and into any outgoing API requests, so that backend tracing systems can correlate frontend-initiated requests with their server-side handling.

**Trigger condition**: The specific organizational or technical circumstance that justifies paying the operational tax of adopting micro-frontends. Common triggers include: multiple teams blocked by the same deployment pipeline, unacceptable time-to-production caused by coordination overhead, or a bounded context with a significantly different release cadence than the rest of the product.

**Ubiquitous language**: A shared, precise vocabulary agreed upon by developers and domain experts within a bounded context. When two remotes use different names for the same concept (or the same name for different concepts), integration bugs and miscommunication follow.

**Version choreography**: The coordination effort required to keep all remotes, the shell, and shared dependencies on compatible versions simultaneously. Version choreography grows superlinearly with the number of remotes and is a major component of the operational tax.

**Version negotiation**: The runtime process by which a module system (such as Module Federation's shared config) determines which version of a shared library to use when multiple remotes have declared potentially different version requirements. Negotiation outcome depends on how version ranges are specified and whether strict singleton mode is enforced.

**Version range**: A version specifier (such as `^18.0.0`) that accepts any compatible version within a defined window rather than pinning to a single exact version. Version ranges give remotes flexibility to update independently while still satisfying a shared dependency contract — but ranges that are too wide can allow incompatible versions to coexist.

**Version skew**: The condition where different remotes in the same running page are using different versions of the same library or design-system component, producing inconsistent behavior or visual differences. Version skew is the risk that makes shared-dependency policy necessary.

**Version window**: The range of a shared library's versions that the platform team officially supports at any given time. Remotes must stay within the version window; versions outside it lose support and may be removed from the shell's shared dependency configuration.

**Versioned package**: A library distributed through a package registry (npm or equivalent) with an explicit semantic version number. Consuming a remote's interface as a versioned package (build-time composition) gives strong guarantees about compatibility but requires a new publish-and-install cycle to ship a change.

**Visual regression testing**: Automated tests that capture screenshots of UI components or pages and compare them pixel-by-pixel (or via perceptual diff) against approved baselines. Visual regression testing is the primary mechanism for catching unintended design-system drift across independently deployed remotes.

**Web Components**: A browser-native set of standards — Custom Elements, Shadow DOM, and HTML Templates — that allow developers to define self-contained, reusable UI elements as standard HTML tags. Web components are framework-agnostic, making them a low-coupling option for exposing a remote's UI in a heterogeneous micro-frontend system.
