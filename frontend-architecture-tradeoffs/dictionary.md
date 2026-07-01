# Frontend Architecture Tradeoffs — Evaluating Before You Commit: Dictionary

An exhaustive, alphabetically-sorted glossary of terms used when evaluating and committing to frontend architectural decisions. Every entry is defined plainly and precisely; examples or analogies are included where they sharpen the meaning.

---

## A

**ADR** (Architecture Decision Record)
See *decision record*. The abbreviation is so widely used it has become the canonical term; tools like `adr-tools` and GitHub templates use "ADR" as the filename prefix (e.g., `0001-use-react.md`).

**Architecture decision**
A choice about the structure, technology, or constraints of a system that is difficult or costly to reverse and that shapes all subsequent work. Picking a component framework is an architecture decision; choosing a button label color is not. The distinguishing quality is that the decision creates path dependencies.

**Auth placement**
The layer of the stack responsible for enforcing authentication and authorization — options include the CDN/edge, a reverse proxy, the backend-for-frontend, or the client itself. Where auth lives determines latency, security surface, and which teams can change it; placing auth too far toward the client leaves protected routes exposed to determined users.

---

## B

**Backend for frontend (BFF)**
A server-side adapter layer purpose-built for a specific frontend client (or client type) rather than being a general-purpose API. The BFF aggregates, reshapes, and secures data from downstream services so the client receives exactly what it needs in one round-trip; the tradeoff is an additional service to deploy and maintain.

**Binding constraint**
A requirement that eliminates an entire class of solutions before evaluation begins — for example, "must render HTML in under 200 ms on a 3G connection" rules out a purely client-side SPA regardless of other scores. Binding constraints should be identified first; running a full decision matrix only to be vetoed by a binding constraint wastes effort.

**Blast radius**
The maximum scope of harm caused if a given decision turns out to be wrong — how many teams, users, or systems are affected. A shared global CSS file has a large blast radius (any change can break any page); a scoped component style has a small one. Blast radius is a key input when deciding how much rigor to apply to a decision.

**Build vs buy**
The decision whether to construct a capability in-house or adopt an existing library, SaaS, or open-source solution. "Buy" (including open source) trades customization and vendor independence for faster delivery; "build" trades time and maintenance cost for exact-fit control. Total cost of ownership analysis should cover ongoing maintenance, not just initial implementation.

**Bundle budget**
A hard upper limit on the JavaScript (or CSS) payload delivered to the client, expressed in kilobytes (often gzip-compressed). Exceeding the budget triggers a build failure or review gate. Budgets are a forcing function that keeps performance from degrading silently as features accumulate — analogous to a financial budget that requires explicit approval to exceed.

---

## C

**Cache invalidation**
The process of marking cached data as stale or removing it so fresh data is fetched. It is notoriously hard to get right because the system must know *when* data changes, *which* cached copies are affected, and *who* needs to be notified — all without over-invalidating (hurting performance) or under-invalidating (serving stale data). Phil Karlton's quip — "there are only two hard things in computer science: cache invalidation and naming things" — reflects genuine engineering pain.

**Client-side rendering (CSR)**
A rendering strategy where the server sends a mostly empty HTML shell and a JavaScript bundle; the browser executes the bundle and constructs the DOM entirely in the client. CSR simplifies deployment (static files on a CDN) but produces a slow Time to First Byte of meaningful content and poor SEO without additional tooling.

**Code splitting**
The practice of dividing a JavaScript bundle into smaller chunks that are loaded on demand rather than all at once. A route-based split ensures users only download code for the page they visit; a component-level split defers heavy widgets until they are needed. Code splitting is a prerequisite for respecting a bundle budget as an application grows.

**Context**
In UI frameworks (e.g., React Context), a mechanism for passing data through the component tree without explicit prop-drilling at every level. Context is appropriate for low-frequency, broadly-needed values (current user, theme, locale); using it for high-frequency state causes excessive re-renders and is a common misuse.

**Conway's Law**
The empirical observation, coined by Melvin Conway in 1968, that "organizations which design systems are constrained to produce designs which are copies of the communication structures of those organizations." In practice: if two teams have a hard boundary between them, the system will likely have a hard API boundary at the same point. Architecture decisions must account for — or deliberately reshape — team topology.

**CSS-in-JS**
A family of approaches that express component styles as JavaScript objects or tagged template literals colocated with component logic (e.g., styled-components, Emotion). CSS-in-JS enables dynamic, prop-driven styling and strong scoping but adds runtime overhead and a JavaScript dependency for styling, which has led many teams to shift toward zero-runtime alternatives.

---

## D

**Data fetching**
The pattern by which a frontend retrieves data from an API or data source — options include fetch-on-render (waterfall-prone), fetch-then-render (suspense/loader), render-as-you-fetch (parallel), and server-side fetching (no client round-trip). The chosen pattern determines perceived latency, loading state complexity, and cache management strategy.

**Decision matrix**
A table that scores each candidate option against a set of weighted criteria, producing a numeric ranking. The matrix makes implicit tradeoffs explicit and auditable; its weakness is that the weights themselves embed assumptions that should be stated and challenged separately. A decision matrix is a communication tool as much as an analysis tool.

**Decision record**
See *ADR*. A short, structured document capturing: the context, the options considered, the decision made, and the consequences accepted. The record is written at decision time and committed alongside the code, so future engineers understand *why* — not just *what* — was chosen.

**Deliberate debt**
Technical debt incurred knowingly and with a documented plan to repay it — for example, hard-coding a configuration value to ship faster with a ticket filed to externalize it next sprint. Deliberate debt is a rational tradeoff; it becomes problematic only when the repayment plan is ignored. Contrast with *accidental debt*, which accumulates through ignorance or haste.

**Design system**
A shared collection of reusable UI components, design tokens, interaction patterns, and documentation that allows multiple teams to build consistent interfaces without re-inventing common elements. A design system is a product in itself — it requires versioning, deprecation policies, and dedicated ownership; treating it as a side project is a common failure mode.

**Design tokens**
Named variables that encode the atomic visual decisions of a design system — colors, spacing scales, type scales, motion durations — in a platform-agnostic format (e.g., JSON or YAML). Tokens are compiled into CSS custom properties, Swift constants, or Android resources, ensuring a single source of truth across platforms. Changing `color.brand.primary` in one token propagates everywhere automatically.

---

## E

**Edge rendering**
Executing rendering logic at CDN edge nodes geographically close to the user rather than at a centralized origin server. Edge rendering reduces Time to First Byte for server-rendered content by eliminating trans-continental round-trips; the tradeoff is constrained runtime environments (no Node.js APIs, limited memory) and added complexity in cache invalidation across hundreds of edge locations.

---

## F

**Framework lock-in**
The degree to which adopting a particular framework makes migrating away from it prohibitively expensive — because patterns, tooling, hiring pipelines, and developer habits all align to that framework. Lock-in is not inherently bad (a stable framework delivers compounding returns) but must be acknowledged as a long-term commitment and a one-way door for most teams.

---

## H

**Hardening**
The work done after a feature is functionally complete to make it production-safe: adding error boundaries, rate limiting, input validation, accessibility compliance, monitoring hooks, and load testing. Hardening is routinely underestimated during planning because it is invisible until something breaks in production.

**Hydration**
The process of attaching JavaScript event listeners and framework state to server-rendered HTML that has already been delivered to the browser. Full hydration re-executes the entire component tree on the client even though the HTML already exists; this "double render" cost motivates partial hydration and islands architecture. Think of it as the difference between handing someone a printed form (SSR HTML) versus giving them a live, interactive one (after hydration).

---

## I

**Incremental static regeneration (ISR)**
A hybrid rendering strategy (pioneered by Next.js) that pre-renders pages as static HTML at build time but can re-generate individual pages in the background after a configurable time-to-live expires, without a full rebuild. ISR gives the performance of static delivery with the freshness of server rendering for content that changes infrequently.

**Independent deployability**
The property of an architecture where one team can build, test, and release their portion of the system without coordinating deployments with other teams. Independent deployability is the central promise of micro-frontends and micro-services; it requires strict interface contracts between parts and breaks down when teams share mutable global state or unversioned APIs.

**Islands architecture**
A rendering strategy that delivers a page as mostly static HTML with isolated, independently hydrated interactive components ("islands") embedded within it. Most of the page ships zero JavaScript; only the islands load and hydrate their own bundles. Astro popularized this pattern; the benefit is dramatically less JavaScript shipped to the client.

---

## L

**Lifted state**
State that has been moved from a child component up to a common ancestor so that sibling components can share it. Lifting is simple and correct for nearby siblings; when state must be lifted many levels, the resulting prop-drilling motivates a *store*, *context*, or *server state* solution instead.

---

## M

**Micro-frontends**
An architectural style that decomposes a frontend application into independently owned, developed, and deployed vertical slices — typically aligned to product domains (e.g., checkout, catalog, account). Each slice is owned by one team end-to-end. The benefit is team autonomy and independent deployability; the cost is shared-dependency management, consistent UX across seams, and runtime composition overhead.

**Module federation**
A Webpack (and now Vite/Rspack) feature that allows a JavaScript bundle to expose and consume modules from other independently deployed bundles at runtime, without build-time coupling. Module federation is the primary technical mechanism enabling micro-frontend composition; it handles version negotiation and shared dependency de-duplication.

**Monolithic SPA (single-page application)**
A frontend architecture where the entire application is compiled into one JavaScript bundle (or a small set) and rendered client-side, with a single deployment unit. Monolithic SPAs are simple to develop initially but become difficult to scale across teams as the codebase grows, because deployment of any change requires re-deploying the whole application.

**MVP cut**
The decision about which features to exclude from a minimum viable product in order to ship sooner. An MVP cut is only safe if the excluded functionality does not require undoing architectural decisions made for the MVP; cutting a feature is easy, but cutting it in a way that doesn't paint you into a corner requires deliberate design.

---

## O

**Observability**
The degree to which the internal state of a running system can be inferred from its external outputs — logs, metrics, and traces. An observable frontend emits structured events for errors, interactions, and performance marks so that on-call engineers can diagnose issues without deploying new instrumentation. Observability is designed in, not bolted on.

**One-way door**
A decision that is effectively irreversible once made — where the cost of undoing it (migration effort, data loss, broken contracts) is so high that the team will almost certainly live with it indefinitely. Choosing a primary CSS methodology or a database schema for a live product are one-way doors. One-way doors demand proportionally more rigor: slower deliberation, broader stakeholder input, explicit documentation.

**Operability**
The ease with which a system can be deployed, monitored, scaled, and debugged by the team responsible for running it. An operable frontend has clear build pipelines, environment parity, feature flags for safe rollouts, and runbooks for common failure modes. Operability is a quality attribute that is easy to defer and expensive to retrofit.

---

## P

**Partial hydration**
A strategy that hydrates only the interactive components on a page rather than the entire component tree. Static parts of the page (header text, marketing copy) are never hydrated and ship no JavaScript runtime cost. Partial hydration is the mechanism underlying islands architecture and is supported natively in frameworks like Astro and Qwik.

**Performance budget**
See *bundle budget*, but generalized to encompass all measurable performance metrics: bundle size, Largest Contentful Paint, Time to Interactive, Total Blocking Time, and more. A performance budget is a contract with the user that the product will feel fast; it is enforced by CI gates that fail builds violating any metric.

**Proof of concept (PoC)**
A minimal, throwaway implementation built to validate that a proposed approach is technically feasible before committing to it. A PoC answers "can we?" — it is explicitly not production code and should not be promoted to production. Contrast with a *spike* (exploration) and an MVP (production-grade but minimal).

---

## Q

**Quality attributes**
Non-functional requirements that characterize how well a system performs its functions — performance, availability, security, maintainability, testability, accessibility, and scalability. Quality attributes compete with each other (security adds latency; testability adds abstraction) and must be explicitly prioritized for a given product context rather than treated as universally important.

---

## R

**Reversibility**
The ease with which an architecture decision can be undone or changed once made. Reversibility exists on a spectrum from trivially reversible (renaming a CSS class) to practically irreversible (migrating away from a framework with thousands of component usages). Explicitly assessing reversibility prevents teams from applying the same deliberation overhead to every decision regardless of stakes.

**Revisit trigger**
A pre-defined condition that, when met, signals that a previously made architecture decision should be re-evaluated — for example, "revisit the monolith-vs-micro-frontends split if the team grows beyond 20 engineers" or "revisit ISR if page count exceeds 50,000." Documenting revisit triggers in the ADR converts a point-in-time decision into a living, adaptive one.

---

## S

**Second-order effects**
Consequences that are not the direct result of a decision but arise from its interactions with the broader system over time. Choosing CSS-in-JS increases bundle size (first-order); that increased bundle size slows mobile load times, which decreases conversion, which reduces revenue (second-order chain). Good architecture evaluation traces at least one level beyond the immediate outcome.

**Server state**
Data that originates on the server, is fetched asynchronously by the client, and must be kept synchronized with the server's authoritative copy. Libraries like TanStack Query and SWR treat server state as a distinct category from local UI state, providing caching, background revalidation, and optimistic updates. Conflating server state with local state is a leading cause of stale-data bugs.

**Server-side rendering (SSR)**
A rendering strategy where the server generates a complete HTML document for each request, sends it to the browser, then hydrates it with JavaScript. SSR improves Time to First Byte, SEO, and perceived load time for content-heavy pages; the costs are server compute on every request, hydration overhead, and increased deployment complexity versus static delivery.

**Session management**
The strategy for creating, storing, validating, and expiring a user's authenticated session — options include stateful server sessions (session ID in a cookie, state in a database), stateless JWTs (signed token carries all claims), or a hybrid (short-lived JWT + refresh token). The choice affects scalability, revocability, and the surface area for common attacks (CSRF, session fixation, token theft).

**Spike**
A time-boxed investigation — typically one to three days — into an unknown or risky aspect of a problem, without the expectation of shipping production code. A spike produces knowledge (a written finding, a throwaway prototype) that reduces uncertainty enough to estimate and plan real work. Named after an Extreme Programming practice.

**State colocation**
The principle of keeping state as close as possible to the components that use it — in local component state when only one component needs it, in a shared parent when siblings need it, in a store only when many distant components need it. Colocating state reduces complexity and unnecessary re-renders; violating it (storing everything globally) creates invisible coupling across the application.

**Static site generation (SSG)**
A rendering strategy where HTML pages are generated at build time, before any user request, and served as static files from a CDN. SSG delivers the fastest possible Time to First Byte and the simplest possible hosting; the limitation is that content is only as fresh as the last build, making it unsuitable for frequently changing or user-personalized pages.

**Store**
A dedicated, centralized container for application state that is shared across many components — examples include Redux, Zustand, Pinia, and NgRx. Stores excel at cross-cutting state (authentication status, shopping cart contents) that does not belong to any single component subtree. Overusing a store for local UI state is a common anti-pattern that adds indirection without benefit.

**Streaming SSR**
A server-side rendering technique where the server begins sending HTML to the browser as soon as the first chunks are ready, without waiting for the entire page to be rendered. The browser can start parsing and rendering above-the-fold content while the server continues generating the rest. React 18's Suspense-aware streaming is the canonical implementation.

---

## T

**Team topology**
The deliberate design of team structures and interaction modes to optimize for fast software delivery — drawing on Matthew Skelton and Manuel Pais's *Team Topologies* framework. The four fundamental team types (stream-aligned, enabling, complicated-subsystem, platform) and three interaction modes (collaboration, X-as-a-Service, facilitating) provide vocabulary for matching organizational structure to desired architecture. See also *Conway's Law*.

**Technical debt**
The accumulated cost of past shortcuts, expedient decisions, and deferred improvements that now make future changes slower and riskier. Like financial debt, it accrues interest — the longer it sits, the more it costs to service. Technical debt is inevitable; the goal is to make it visible, deliberate, and managed rather than invisible and compounding.

**Debt ledger**
A maintained list of known technical debt items, each with an estimate of its carrying cost and a proposed repayment approach. A ledger makes debt visible to leadership and prevents it from being perpetually deprioritized. Without a ledger, debt is hidden and its aggregate cost is systematically underestimated.

**Time to first byte (TTFB)**
The elapsed time between a browser making an HTTP request and receiving the first byte of the response. TTFB is a leading indicator of server performance and network latency; it is directly impacted by rendering strategy (SSG and edge rendering minimize it; origin-SSR maximizes it) and is a Core Web Vital input.

**Total cost of ownership (TCO)**
The full cost of a technology choice over its expected lifetime — including initial implementation, licensing, hosting, maintenance, upgrades, migration risk, and the opportunity cost of the engineers who must maintain it. TCO analysis counters the bias toward "free" open-source options that carry large maintenance burdens, and toward cheap SaaS options that become expensive at scale.

**Two-way door**
A decision that can be reversed cheaply if it turns out to be wrong — the team can walk back through the door. Most day-to-day engineering choices are two-way doors (a utility function's interface, a color token name). Two-way doors should be made quickly, with less deliberation, to preserve velocity. Jeff Bezos popularized this framing at Amazon.

---

## U

**Undifferentiated heavy lifting**
Infrastructure or operational work that every company must do but that provides no competitive advantage — authentication, logging pipelines, CI/CD, DNS management. Coined in Amazon's cloud strategy. The principle argues that teams should aggressively buy or use managed services for undifferentiated work so engineering effort concentrates on problems unique to the business.

**Utility-first CSS**
A CSS methodology (popularized by Tailwind CSS) where styles are composed from small, single-purpose utility classes applied directly in HTML markup rather than in separate CSS files with semantic class names. Utility-first eliminates dead CSS accumulation and removes the need for naming decisions, at the cost of verbose markup and a steeper initial learning curve for developers accustomed to semantic CSS.

---

## W

**Weighted criteria**
Evaluation criteria assigned numerical weights that reflect their relative importance to a specific decision. In a decision matrix, a criterion weighted 3× contributes three times as much to the final score as one weighted 1×. Weighting forces explicit prioritization; the act of arguing about weights is often more valuable than the final score itself.

---

## Z

**Zero-runtime CSS**
CSS-in-JS approaches (e.g., Linaria, vanilla-extract, StyleX) that extract styles to static CSS files at build time, producing no JavaScript overhead at runtime. Zero-runtime CSS combines the developer experience of colocation with the performance profile of plain CSS; the tradeoff is that dynamic styles (computed from runtime JavaScript values) must be expressed as CSS custom properties rather than arbitrary JS expressions.

---

*Last updated: 2026-06-13*
