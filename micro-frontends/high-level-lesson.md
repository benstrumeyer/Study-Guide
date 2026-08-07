# Micro-Frontends — Independently Deployed UIs

Micro-frontends look like a purely technical pattern — Module Federation, an import map, a clever bundler config. They are actually an organizational pattern wearing a technical costume. The whole climb is built to keep that truth in front of you. Lower levels teach what the thing actually is and the menu of techniques; middle levels teach that the real driver is your org chart, not your bundler; upper levels teach the contracts, cross-cutting concerns, and operational tax; the top level teaches the hardest skill of all — saying no. The honest default, repeated throughout: the modular monolith. You earn the right to split only when a named organizational pressure makes the split pay for itself.

After level 10 you'll be able to: define what a micro-frontend actually is (and correctly reject the look-alikes), choose a composition model with eyes open about its tradeoffs, read your org chart as the real architecture diagram and apply the Inverse Conway Maneuver, find (or refuse to invent) natural seams, write a shell-remote contract as a published API, design routing/state/auth/design-system sharing across independent deploys, build a testing-and-observability plan for a system no one team fully sees, and — the master skill — make and defend the whole-system call, including the disciplined "no."

**How to use this lesson:** Read it top to bottom once for the full arc, then use it as a reference during voice Q&A — ask to go deeper on any level's concepts, or to pressure-test a real scenario against the workflow described. Every level ends with a "Prove it" prompt; use those as talking points to rehearse the judgment, not just recall the facts.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | State the actual definition of a micro-frontend and distinguish it from look-alikes (component library, lazy route, monorepo package, proxied SPA). |
| 2 | Beginner | Lay out the composition spectrum (monolith → route-split → build-time → runtime → iframe → edge/server → web components) and name where each seam sits and its sharpest tradeoff. |
| 3 | Novice | State Conway's Law and the Inverse Conway Maneuver; map Team Topologies onto a real org and predict the architecture it produces. |
| 4 | Novice | Identify candidate seams along domain/ownership lines vs. technical-layer lines; sketch a seam map with cut/don't-cut verdicts. |
| 5 | Intermediate | Treat the shell↔remote boundary as a published, versioned API — lifecycle, props, events, routing surface, shared-dependency policy. |
| 6 | Intermediate | Design navigation across remotes: shell owns top-level routes, remotes own sub-routes, cross-remote nav avoids direct coupling. |
| 7 | Advanced | Architect cross-remote state and identity — default to not sharing, and design one owner for auth (shell token / root-domain cookie / SSO). |
| 8 | Advanced | Keep visual coherence across independently deployed UIs without collapsing deploy independence; govern drift. |
| 9 | Expert | Build confidence (testing + observability) in a system no single team fully owns. |
| 10 | Master | Make and defend the whole-system call — adopt or not, seams, model, operational tax, named triggers — and refuse the anti-patterns from authority. |

---

## Level 1 — [Beginner] What a Micro-Frontend Is and Is Not

**Cluster:** The unit of independence.

**Teaching.** A micro-frontend is (1) a slice of UI a user actually sees, (2) owned end-to-end by one team, (3) independently deployable — shippable to production without coordinating a release with anyone else — and (4) composed into one seamless product from the user's point of view. All four must hold simultaneously. Miss any one and you don't have a micro-frontend, regardless of tooling.

The word doing all the work is *deployable*. Everything else — the runtime loading, the framework-agnostic ambitions, the bundler cleverness — is mechanism in service of that one organizational property: a team can ship at 2pm Thursday without a release-train meeting. Think of a shopping mall: one roof, one set of escalators, the shopper never notices crossing from the shoe store into electronics. But each store has its own staff, inventory, and remodel schedule; the shared rule (the "lease") is the contract — how a store faces the corridor, how it doesn't knock down load-bearing walls. That shared rule is exactly what a shell-remote contract will become at level 5.

"Micro" describes independence of *release*, never smallness of *code*. A checkout micro-frontend can be 40,000 lines. A five-line widget bundled into a larger app's build is not a micro-frontend no matter how small.

Clear away the look-alikes:
- **Component library** — shared code (buttons, tokens) imported by apps. Not deployed on its own as a user-facing slice; it's a dependency, not an application.
- **Lazy-loaded route** — a bundle-splitting performance technique. Ships in the same build/deploy as everything else; fixing a bug still means redeploying the whole app.
- **Monorepo package** — excellent code organization, but if the CI pipeline builds and deploys everything together, the deployment unit is still the whole monorepo.
- **Second SPA behind a reverse proxy** — the closest look-alike. If it's not composed into a shared shell (no shared nav, no product-wholeness), it's just two separate apps with a proxy in front, not a micro-frontend.

Why people adopt this pattern for the wrong reasons: resume-driven adoption, "microservices but for the frontend" cargo-culting, and adopting before the org-first case is made. The real driver, when it's the right choice, is *organizational*: release-coordination overhead, merge conflicts across team lines, inability to hold one team accountable for a journey, cognitive overload of a codebase everyone partially owns. If your org doesn't have that pain, the pattern has no value for you — full stop. The costs (contract maintenance, shared-dependency negotiation, cross-remote testing, multiplied pipelines) are real and land on your team regardless of whether the split was needed.

The four-question test for any candidate: Is it a UI slice? Owned by one team? Deployable alone? Composed into one product? All-yes = micro-frontend. Any no = not one.

**Prove it:** Write a one-paragraph definition of "micro-frontend" in your own words, then a five-row table classifying (component library, lazy route, monorepo package, proxied second SPA, independently-deployed checkout) as MFE or not, one-line reason each.

---

## Level 2 — [Beginner] The Composition Model Spectrum

**Cluster:** Where the integration seam sits.

**Teaching.** There is no single "micro-frontend technology" — there's a spectrum of composition models differing in *where and when* pieces get stitched together, and that seam location decides nearly every tradeoff. A **seam** is where two independently maintained pieces meet and make promises to each other. Internal seams (inside one build — a TypeScript interface, a function call) are cheap: the compiler screams if broken. External seams (a remote URL, a network fetch, a published package version) are expensive: nothing screams until runtime.

Walking the spectrum least-to-most independent:

- **Modular monolith** — one deploy, internal modules. Seam is internal/build-time. No independent deploy, zero shared-dependency cost, excellent SEO, lowest operational weight. The correct default for a long time.
- **Route-split SPA** — still one deploy; routes lazy-load. A performance optimization, not an independence boundary — the entire app still rebuilds/redeploys for any fix.
- **Build-time package composition** — each slice is an npm/monorepo package; the host bundles them at build time. Compile-time safe (TypeScript catches API mismatches), but the remote's change doesn't reach production until the *host* rebuilds and redeploys. This is the model that most often creates the "we're doing micro-frontends!" illusion — development is autonomous, deployment is not.
- **Runtime composition via Module Federation** — the host loads remote code over the network at runtime; genuine independent deployment appears for the first time. The cost: the host and remote must now agree at runtime on what the remote exports, on shared-dependency versions, and on mount/unmount lifecycle — the compile-time safety net is gone, replaced by contract discipline. **Shared-dependency negotiation** matters here: React (or your router) can't safely run as two instances in one browser tab — this is the **singleton dependency** problem, foreshadowing level 5's deep dive.
- **Iframe composition** — the oldest, most isolated model: separate document, JS context, CSS scope, storage. Genuinely extreme isolation (a crash doesn't take down the host) at the cost of terrible integration ergonomics (postMessage protocols, sizing, deep-link/history sync, accessibility, poor SEO). Right for hard isolation needs (third-party widgets, legacy apps); wrong default for first-party composition.
- **Edge/server-side composition (SSI/ESI, framework server composition)** — the seam moves to the server or CDN edge, assembling HTML fragments before the browser sees anything. Recovers SEO and first-paint (search crawlers and users get complete HTML) at the cost of running and operating an assembly layer.
- **Web Components** — each slice ships as a custom element (`<acme-checkout>`), framework-agnostic by design. Powerful for cross-framework distribution, but real friction: shadow DOM styling isolation, SSR needs Declarative Shadow DOM, complex-data-passing via properties not attributes, and the browser's custom-element registry doesn't allow re-registering a tag name — a different flavor of the singleton problem.

Three tradeoff axes underlie every model: **compile-time safety vs. runtime independence**, **isolation strength vs. integration ergonomics**, and **infrastructure cost vs. first-paint/SEO**. There's no free model — every position is a bet on which axis you're willing to lose ground on.

The workflow: identify the independence requirement (do teams need to ship on their own schedule?), the isolation requirement (hard failure containment needed?), the SEO/first-paint requirement, tech-stack homogeneity across teams, and the operational tax you're willing to own — then pick the *leftmost* model on the spectrum that satisfies all constraints. Moving right increases complexity; only move right when a real constraint forces it. Critically: choose the seam location (level 3/4 territory) *before* choosing the composition model, not after — picking Module Federation and then hunting for where to split recreates bad seams.

**Prove it:** Produce a one-page table of the composition models with seam location (build/server/edge/browser), whether remotes deploy independently, and the single sharpest tradeoff for each.

---

## Level 3 — [Novice] Conway's Law and the Inverse Maneuver

**Cluster:** The org chart is the architecture.

**Teaching.** Conway's Law (Melvin Conway, 1968): organizations that design systems are constrained to produce designs that mirror their own communication structure. Not a slogan — closer to a physical constraint. Two teams that talk constantly produce tightly coupled code even on different org-chart branches; two people who never talk produce loosely coupled code with a hardened interface at the handoff point, whether or not anyone planned it. It works in reverse too: reorganize the code without reorganizing the people, and the people will re-couple the code over time, because their conversations haven't changed.

This makes micro-frontends an *organizational* decision first. A team's deployment independence only exists if the team genuinely has decision-making autonomy — if two teams are still in each other's sprint reviews and require joint sign-off on shared data models, no runtime composition mechanism makes them independent deployers. The central thesis: **MFEs are valuable exactly when they let the UI's deploy structure match the team structure.** Every other claimed benefit is downstream of that match.

The **Inverse Conway Maneuver**: since Conway's Law says "you'll get the architecture that mirrors your org," deliberately shape the org to get the architecture you want — *before* splitting the UI, split the teams (or at minimum simultaneously). Most orgs get this backwards: an architect draws five remotes, teams are told to implement it, but standups/backlogs/deploys stay shared — the architecture never takes because the underlying communication structure didn't change. The maneuver doesn't require a full reorg; sometimes it's giving one team explicit veto power over an interface, or creating a separate planning cadence for a new capability area. What matters is genuine communication isolation and real autonomy — teams plan their own work, own their own incidents, decide when to ship.

**Team Topologies** vocabulary: a **stream-aligned team** owns a slice of value end-to-end (UI, backend, data, oncall) — the fundamental delivery unit, and in a healthy MFE architecture, one remote per stream-aligned team. A **platform team** provides internal products — the shell, the shell-remote contract, CI/CD, the design system, version policy — reducing cognitive load on stream-aligned teams. **Cognitive load** is the actual budget being managed: the mental effort a team must carry to understand, change, and operate what it owns. The right question isn't "how many remotes should we have" but "how many stream-aligned teams do we have, and what's each one's cognitive load."

The split pays off when it *reduces* cross-team coordination; it backfires when it's *imposed* on teams that still coordinate anyway — you pay the full technical tax and get none of the benefit (a **distributed monolith**). Concrete signs org pressure is real: merge-queue contention, release-train coupling (one team blocked by another's unrelated feature), cross-team bug blocking, fear-driven "do not touch" interface hardening already forming, separate roadmaps forced into synchronized releases. Three or more of these present = genuine pressure, pursue the maneuver. Fewer = fix process/tooling first; the modular monolith is the honest default.

Beware the **reverse-causation trap**: "we have a coordination problem, MFEs will fix it, therefore adopt MFEs" is backwards. MFEs crystallize existing team independence; they don't create it. Split before fixing team structure and the coordination problem simply migrates — from pull requests to shell-contract breaking changes, from stepping on commits to stepping on shared-dependency versions. You've moved the friction, not removed it.

**Prove it:** Take a real or realistic 3-5 team org and write a short analysis: what architecture Conway's Law predicts it produces today, and what team-boundary change (the Inverse Conway Maneuver) would make a clean split fall out naturally.

---

## Level 4 — [Novice] Finding the Natural Seams

**Cluster:** Cutting along domains, not layers.

**Teaching.** A **seam** is a place where you *could* cut the product into independently owned, independently deployed pieces — not should, must, or will; potential independence you then decide whether to formalize. A natural seam requires three things simultaneously: high cohesion on one side, high cohesion on the other side, and loose coupling *across* the line (rare, stable-contract, few interactions). Miss any one and you're sawing through bone, not following a joint — like hacksawing a leg of lamb every few inches versus slipping a knife into the natural articulation points between muscle groups.

Good seams run along two axes at once: **business domain** (a bounded context — checkout's vocabulary of cart/line-item/payment-intent barely bleeds into search's vocabulary of query/ranking/facet) and **team ownership** (one team owns everything inside the seam, end-to-end, without needing anyone else's sign-off). This connects back to level 3: if your teams are already organized along domain lines, the natural seam probably runs exactly there, whether formalized yet or not.

Technical-layer seams fail because of the unit of work: slice by "header team / forms team / data-table team" and a single feature ("add a promo banner linking to checkout") now crosses four teams' critical path simultaneously. The coupling wasn't eliminated — it was externalized and slowed down. A team organized around checkout owns its own nav, forms, tables, and layout in service of the checkout domain; a feature stays inside that team.

Tells of a bad seam: **shared mutable state** straddling the boundary (a cart both header and product page mutate); **chatty cross-talk** (more than a handful of messages per interaction); **a contract that churns every sprint** (not aligned with a real domain boundary — aligned with an implementation detail); **two parts that always change together** in git history (**change-coupling** — they're functionally one thing); **no clear owning team** (an abandoned lot that becomes a source of unowned breakage).

Three heuristics reliably distinguish joints from bone: **change-coupling** (which files co-change in commit history — dense co-change across your proposed cut means you're cutting through bone), **data-coupling** (do both sides read/write the same entity — shared write access is strong coupling), and the **ubiquitous-language** test (can an engineer on each side explain their world without borrowing the other side's vocabulary — if yes, the bounded context, and thus the seam, is real).

The most valuable output can be a **null result**: "there is no seam worth cutting yet." This is a legitimate, often-correct architectural finding — it avoids the operational tax of a premature split (which produces the worst outcome, a distributed monolith: all the coordination cost of a monolith plus all the complexity of distribution). Also over-splitting into too many tiny remotes is its own failure — each additional remote adds operational tax; err toward fewer, larger domains, since merging remotes back together after teams form around them is expensive.

**Prove it:** Draw a seam map of a real app — candidate boundaries, the contract that would cross each, the owning team, and an explicit cut/don't-cut verdict with the cohesion-and-coupling reason.

---

## Level 5 — [Intermediate] The Shell and Remote Contract

**Cluster:** The boundary is a published API.

**Teaching.** Once you decide to split, the shell↔remote boundary becomes the most important artifact in the system — as consequential as a building's wall-socket spec: the appliance manufacturer never sees the wiring behind the drywall, and the electrician never sees the toaster's heating element, but both sides agree absolutely on plug shape, voltage, and amperage. That agreement must be versioned, documented, and changed with the rigor of any public interface. If it lives only in someone's head, you've paid the operational cost of splitting with none of the resilience benefit.

Five things cross the seam, and each must be explicit:

1. **Mount/unmount lifecycle** — the named mount function, the named unmount function, the DOM-node contract, and the unmount behavior contract (must remove event listeners, cancel pending async ops, not throw if unmount fires before mount resolves). Skipping this is how a silent rename (`mount` → `bootstrap`) breaks a remote in production with zero compile-time warning.
2. **Props in** — data/config the shell passes at mount (user context, feature flags, base path, locale). Typed, with required/optional marked and a defined behavior for missing-required. Common mistake: passing too little (remote makes its own duplicate auth call → token duplication) or the entire shell state (tight coupling — the distributed-monolith anti-pattern wearing a costume).
3. **Events out** — the remote's one-directional channel back to the shell (navigation requests, auth failures, errors). The remote never directly calls shell functions or mutates shell globals — the moment it reaches into `window.shellStore.dispatch(...)`, you have coupling disguised as integration.
4. **Routing surface** — which URL prefix the remote owns, whether it can navigate above its own namespace (it can't — it must emit an event and let the shell decide), and how deep links are communicated at mount.
5. **Shared dependencies and singletons** — the deepest source of real-world pain.

**The singleton problem:** a **singleton dependency** (React, your router, an i18n provider) must exist as exactly one instance in the browser tab, because correctness depends on shared internal state. Two React instances, two routers both subscribing to `popstate` — the result is silent failure, an inscrutable crash, or (worst) subtly wrong behavior. The contract must state, per singleton: who provides the canonical copy (almost always the shell), the acceptable **version range** (not a pinned version — patch/minor usually safe, major almost never), and the out-of-range policy (fail loudly at boot is far safer than a silent fallback to a duplicate copy, which recreates the exact problem you were avoiding).

**Version skew** — shell and remotes built against different dependency versions — produces three failure modes: duplicate copies (bundle bloat, no shared state), incompatible singleton versions (remote crashes calling a function that no longer exists), and silent behavioral drift (worst of all — wrong data, no error). All three trace back to an unstated or unenforced singleton policy.

Implicit-contract failure modes worth memorizing: **prop-shape drift** (a rename on the shell side silently breaks remotes with no compile-time signal, because the seam is crossed at runtime), two routers double-handling navigation, duplicate framework copies bloating the bundle, and silent unmount side effects (a timer that keeps firing after "unmount" because cleanup was never specified).

The contract itself must be **versioned** using semantic versioning discipline: backward-compatible additions are minor/patch bumps remotes can ignore; renaming a prop, removing an event, or narrowing a version range is a **breaking change** requiring a **deprecation window** — the shell supports old and new simultaneously until all remotes confirm migration. Without a deprecation window, a breaking change forces simultaneous shell+remote deployment, which is the coordination-paperover anti-pattern: independent deployments in name only.

The contract becomes fully real only once it's testable — every clause (does mount exist, does calling it not throw, does unmount leave no dangling listeners) becomes a **contract test**, foreshadowing level 9.

**Prove it:** Write an explicit shell↔remote contract for one boundary: mount/unmount interface, props in and events out, claimed routing surface, and the shared-dependency list with a version policy per singleton.

---

## Level 6 — [Intermediate] Routing and Navigation Across Remotes

**Cluster:** Who owns the URL.

**Teaching.** When multiple independently deployed UIs share one browser tab, navigation stops being a local implementation detail and becomes a contract problem. Think of an airport: the terminal (shell) reads your boarding pass (URL) and routes you to the right concourse (remote); once inside, that airline (remote) controls its own gates and layout (sub-routes); two airlines announcing conflicting gate changes over the same PA system is exactly what happens when two router instances both subscribe to browser history.

The clean division of labor, non-negotiable: **the shell owns the top-level route table** — it's the only party present across every page and the only one who knows every remote's claimed prefix. **Each remote owns its sub-routes** once mounted — but its internal router must not globally re-subscribe to `popstate`; it should use a `basename`/base-path config or a `MemoryRouter` so it only reacts within its own prefix. **`window.history` is a single mutable global object** — there is no sandboxed per-remote version. Every navigation intent, anywhere, must flow through the shell's navigation API before touching history; remotes never push to history directly.

The concrete hazard: two `BrowserRouter` instances (shell's and a remote's) both subscribe to history. A click inside the remote fires its own router *and* the shell's router, which may re-evaluate its top-level table and re-mount the remote, blowing away local state. Fix: the remote uses `MemoryRouter` or a base-path config; history has exactly one master.

**Deep-link resolution** (a cold URL like `/catalog/kitchen/blenders/12345` arriving via email, nothing loaded yet) must follow a strict order: shell boots → reads the URL → matches its top-level table → dynamically loads the matched remote → mounts it *passing the full path*, not just the prefix root → the remote's internal router resolves the sub-path. Skipping the "pass the full path" step is the most common silent failure: the remote renders its default view instead of the deep-linked page, with no error thrown.

**Cross-remote navigation** (checkout needs to send the user to `/account/order-history`, owned by a different team) must never happen via a direct import of another remote's route constants — that's hard coupling, recreating the exact dependency the split was meant to eliminate. The right patterns: **shell-mediated navigation** (remote calls a `navigate(path)` function the shell provided via the contract) or a **shared navigation event** (remote emits `mfe:navigate` with a path payload; the shell listens and acts). Either way, the remote knows a destination *URL string*, never a destination *remote* — URL strings are a stable, semantically meaningful contract requiring no shared code.

The model shifts by composition strategy: a **client-side Module Federation SPA** keeps the page alive across remotes and must solve all the routing hazards above; a **server- or edge-composed** page navigates by full document load, has no history-contention problem at all (each URL is a fresh server-composed response), and deep links/cross-remote nav work "for free" as plain hyperlinks — at the cost of losing client-side state continuity (scroll position, in-memory cart state) across navigations.

Two structural concerns round it out: **base path ownership** (a remote must know its own mount prefix to generate correct relative links — hardcoding `/catalog` breaks if later mounted at `/shop/catalog`) and **route collisions** (two remotes claiming the same prefix is a governance failure, not a technical one — prevent it by treating the route table as a reviewed registry, not a file anyone silently edits).

**Prove it:** Specify the routing design for a multi-remote app — which routes the shell owns vs. each remote, how a cold deep link resolves to the right remote, and the cross-remote navigation mechanism that avoids remote-to-remote coupling.

---

## Level 7 — [Advanced] Sharing State and Auth Across Remotes

**Cluster:** One owner for identity, minimal sharing for everything else.

**Teaching.** Picture roommates: each has their own bedroom (private remote state) — nobody shares a toothbrush, and nobody should. But the house has one front door with one lock (auth) — four independent deadbolts would be a security absurdity, and if one lock changes without the others knowing, half the house gets locked out.

**The default for cross-remote state is: don't share it.** A shared global store that felt safe in the monolith becomes dangerous once each remote has its own deploy cadence — Remote A changes the cart-item shape Monday, Remote B (not yet updated) still expects the old shape, and you get a runtime mismatch neither team can fix without coordinating. That's the textbook **distributed monolith**: full operational overhead of independent deploys plus full coordination overhead of a shared codebase. The rule: if more than one remote can observe and react to a state change, you must justify sharing it very carefully — usually the state can stay in the domain-owning remote, with others getting only a notification or URL parameter.

When sharing is genuinely required, **climb a coupling ladder deliberately, only as high as needed**:
- **Rung 1 — URL and browser storage.** The URL is the most decoupled coordination channel; prefer it for anything navigable. Storage (session/local) is shared key-value space with real caveats (no reactivity, cross-origin pitfalls, security risk) — prefer URL where possible.
- **Rung 2 — Published event bus (pub/sub).** The shell publishes an event bus as part of the contract; remotes emit named events (`cart:item-added`), others subscribe. Coupling is to the event schema, not the sender's internals — genuinely loose. Weakness: fire-and-forget — a late-mounting subscriber misses events that already fired.
- **Rung 3 — Shell-owned store exposed through the contract.** The shell owns a reactive store and exposes read/write through the mount contract. Meaningful coupling (a shape change requires every consuming remote to update) — reserve for state that's truly global (current user, feature flags), not merely convenient.

The decision to climb a rung is effectively irreversible in practice — document which rung and why.

**Auth is the one piece of shared state you almost always need**, and the rule is strict: **exactly one party owns identity** — not one per remote, one, period. That owner acquires credentials, refreshes them, and hands them out in a consistent form; remotes consume, never acquire independently. Three patterns:

- **Shell-owned token** — the shell runs the full auth flow, holds the token in memory (never localStorage), and passes it to remotes as a prop or reactive getter, owning the refresh loop. Strongest when the shell is a real persistent app with one identity provider. Weakness: if the shell itself becomes unavailable, every remote loses identity context.
- **Root-domain cookie** — for remotes on the same parent domain (`app.example.com`, `shop.example.com`), scope the session cookie to `.example.com` with `HttpOnly` (blocking JS-based theft entirely), `Secure`, `SameSite=Lax/Strict`. Simplest pattern when it fits; breaks the moment any remote is cross-origin, and `SameSite=None` (needed for some cross-site cases) requires `Secure` and opens CSRF surface.
- **SSO / identity federation** — when remotes are genuinely on separate domains (different teams, acquisitions, merged products), all parties trust a common identity issuer; tokens are cryptographically signed and independently verifiable without a callback to the provider on every request (the qualitative shape of OIDC). The shared dependency is the identity provider itself, a system purpose-built to be shared. Cost: operational complexity of running an IdP, key rotation, token lifetime tuning — overkill for a single-org product on one domain.

**Named failure modes to enumerate in any real design:** token duplication (each remote independently manages its own token — logout in one remote doesn't affect the others' still-valid tokens); inconsistent refresh (the shell refreshes but a remote cached the old token by *value* rather than a *getter* — fix: pass a getter function, not a string, so the window between "shell has new token" and "remote has new token" collapses to a function call); a remote silently reading another remote's storage (both an architectural bug — undocumented coupling — and a security hole); cross-origin cookie pitfalls; and treating the auth contract as casually changeable (it is the single most coordination-expensive contract in the system — version it, deprecate breaking changes, never surprise-ship a new required claim).

Security framing: the MFE boundary is *not* a security boundary the way a server-to-server boundary is — all remotes share one browser origin/DOM/JS scope absent iframe isolation. So: tokens live in memory, not storage; apply least privilege (a display-only remote doesn't need write-scoped claims); understand the blast radius of a compromised remote; and never trust one remote to police another's data — the shell mediates, full stop.

**Prove it:** Design the state-and-auth architecture for a multi-remote product — which state (if any) is shared and by what mechanism, plus a chosen auth model with refresh strategy and named failure modes.

---

## Level 8 — [Advanced] Sharing a Design System Without Drift

**Cluster:** Visual coherence versus deploy independence.

**Teaching.** A restaurant chain of forty independently-operated franchises still has to look like one brand everywhere. A brand book (specify the exact Pantone swatch, typeface, logo proportions — franchises source and render locally, on their own schedule) is low-coupling but lets a franchise lag or substitute "close enough" materials, and coherence slowly blurs. Mandatory shared fixtures (identical countertops shipped from a central warehouse, on the parent company's schedule) is high-coupling — guaranteed identical, but every franchise must accept a redesign on the company's timetable, whether convenient or not. This is your design system's exact tension in a micro-frontend product.

The central tension, stated cleanly: a **versioned package** (each remote pins a version, upgrades on its own schedule) gives compile-time safety and independence but lets teams drift onto different versions — none individually "wrong," but the cumulative visual/behavioral effect across a user's session is incoherence, and no single team's tests can catch it because no single team traverses the whole product. A **runtime-shared singleton** (loaded once at the shell, all remotes forced onto one instance via Module Federation's `shared`/`singleton` config) keeps everyone in visual lockstep, but a breaking design-system change is now a coordinated deploy event across every remote — a version-skew failure here looks exactly like the level-5 singleton hazard, just applied to buttons instead of routers.

Two tools sit between the extremes and shift *where* the seam lives:
- **Design tokens** (colors, spacing, type scale as data — CSS custom properties or a JSON/Sass file) are the lowest-coupling layer: each remote builds its *own* component implementations but draws the same token values, so brand data stays consistent even though component behavior/interaction (button shapes, focus rings, hover states) can still diverge, because nothing enforces identical implementation.
- **Web Components / custom elements** offer framework-agnostic distribution (a React remote, a Vue remote, and a plain-HTML remote can all consume `<ds-button>`), at the cost of shadow-DOM styling friction and the browser's custom-element registry not allowing re-registration of a tag name — a version-negotiation problem, not an escape from one.

**Drift** — the state where remotes run meaningfully different design-system versions and users perceive it — accumulates invisibly and incrementally: Team A upgrades for a needed component, Team B has no immediate need, Team C is blocked by an unrelated pipeline issue. Months later a user traversing the whole product notices what no single team's isolated tests ever could, because a full-product traversal is the only integration point where drift becomes observable — and nothing automated routinely exercises it unless you build for it. Drift isn't only visual: it includes interaction-behavior drift, accessibility drift, and documentation drift.

**Governance the platform team must run**, regardless of chosen strategy: **version windows** (how long old versions stay supported — without this, teams feel no urgency to upgrade and the oldest pinned version ages indefinitely); a **deprecation policy with a real removal date** (a deprecation mark with no follow-through teaches teams deprecations are cosmetic); **visual regression gates** (automated screenshot diffing, run both at the component-publish level and at the full-product-composition level, to catch unintentional visual change before it ships); **drift detection** (a dashboard inventorying each remote's deployed design-system version, so the platform team can proactively reach a lagging team instead of waiting for a user complaint); and an **owned upgrade path** (migration docs, codemods where practical — the platform team can't do the upgrade for teams, but can remove the friction that makes teams avoid it).

There is no free lunch: no configuration gives perfect coherence *and* perfect independence simultaneously. Decision guidance — **tokens-only** when frameworks are genuinely heterogeneous or it's early in a migration; **versioned package with active governance** (the "active" is load-bearing — without governance it's just tokens-only with extra bundle weight) for mature same-framework architectures; **runtime singleton** only when coherence is truly non-negotiable (regulated/luxury brand contexts) and the org has the discipline to run design-system releases as coordinated events; **Web Components** when framework heterogeneity is real and components map cleanly to custom elements.

**Prove it:** Choose and justify a design-system sharing strategy for a multi-remote product, naming the drift-vs-coupling tradeoff accepted and the governance the platform team must run to hold it.

---

## Level 9 — [Expert] Testing and Observability Across Boundaries

**Cluster:** Confidence in a system no one team fully owns.

**Teaching.** The defining hard problem: in a monolith, one test suite, one log stream, one trace covers the whole call path. In a multi-remote system, no single team sees the assembled whole except the user in a browser tab — an ephemeral, hard-to-reproduce vantage point. Picture a relay race run by four independent clubs: each athlete trains alone (**isolation testing** — fast, cheap, the bulk of your test mass, verifying internal correctness without any other piece present); the baton handoff is a two-athlete contract that no amount of solo training proves (**contract testing** — each side independently verifies its half of the exchange against a shared artifact, without running both sides together); you still run a few full relays before the real meet (**integration smoke tests** — deliberately thin, covering only the five-to-ten most critical user journeys against a real composed environment); and a broadcast commentator tracks one baton across all four zones (**session correlation and error attribution** — tying a user's full journey and every error to the right runner).

Three failure modes exist *only* at integration and don't appear in a monolith: **integration seam breakage** (a "backward-compatible" change on one side breaks an assumption the other side made; neither side's isolation tests could catch it because neither exercises the seam); **version skew** (a shared singleton can only load once — whichever remote's version loads first wins, and the others silently receive an API mismatch); and **cascading degradation** (one slow/failing remote blanks the whole page in a poorly-wired shell, and the error gets misattributed to "the site is down" rather than to the actual culprit).

The test pyramid: **isolation tests** (wide base — mount a remote into a stub harness providing a minimal contract surface: a DOM node, stub props, a stub event listener; fast, cheap, immediate feedback, but structurally blind to the seam). **Contract tests** (verify both sides of a published API independently against a shared contract artifact — a JSON schema or TypeScript interface both teams reference and update together; catches the single most common class of seam breakage, cheaply, before any deploy). **Integration smoke tests** (the thin top layer — run against a real assembled staging environment, covering only the critical paths; deliberately not comprehensive, because comprehensive E2E in a multi-remote system requires coordinating every team's deploy before every test run, which defeats independent deployability and reintroduces exactly the coordination cost the split paid for). A large E2E suite is the wrong default: expensive, slow, brittle, ambiguous in attributing failures, and it creates the perverse incentive of teams waiting for the shared suite to pass before deploying.

**Session correlation**: every log line, error, and event from every remote during one browser session must carry the same session identifier, generated once by the shell at page load and propagated to every remote at mount (as a prop or shared context). Without it, a support engineer manually cross-references four disconnected telemetry streams and hopes there's no clock skew.

**Trace context propagation**: server-side distributed tracing propagates via HTTP headers (the W3C Trace Context standard's `traceparent`); a browser-composed MFE's shell↔remote boundary is a JavaScript call, not an HTTP boundary, so trace context must be explicitly passed as a mount prop and adopted by each remote's telemetry SDK as the parent span. Skipping this produces disconnected "trace forests" instead of one coherent trace tree.

**Error attribution**: without deliberate tagging, every uncaught error from any remote looks like it came from the shell (since the shell is the outermost layer). Fix with (a) **source maps and a bundle-identity tag** per remote build, and (b) an **error boundary** wrapping each remote's mount point — catching errors, recording them with the remote's identity before they escape, and rendering a contained fallback so the rest of the page survives.

**Graceful degradation** covers three distinct scenarios that must each be designed for explicitly: **load failure** (bundle fetch fails — catch it, render a fallback, log with attribution), **runtime error** (caught by the error boundary), and **slow load/render** (a mount timeout, tuned to your performance budget, triggers a fallback rather than letting one slow remote delay the whole page's interactivity). **Per-remote performance budgets** (mount-time and bundle-size ceilings, enforced in CI) make one team's regression visible in their own pipeline instead of surfacing as a mysterious overall slowdown.

**Prove it:** Write the testing-and-observability plan for a multi-remote app — what's tested in isolation vs. by contract vs. by integration smoke test, plus session correlation, error attribution, and graceful degradation for a failed or slow remote.

---

## Level 10 — [Master] The Operational Tax and the Architect Call

**Cluster:** Saying no, and knowing the exact trigger that would change the answer.

**Teaching.** A household of four splits into separate apartments once shared friction (the thermostat fight, blocked entryway, thin-wall noise) becomes genuinely load-bearing. The freedom is real — but so is the second rent, the second electric bill, the coordinated delivery window when nobody's home. You only split when the friction of one roof durably exceeds the full recurring cost of two — not because splitting feels cleaner on a whiteboard. This is the master skill: not implementing Module Federation, but making and defending the whole-system call — adopt or not, where the seams go, which model, what the org pays over time — and being willing to say no, which is usually the right answer.

**The operational tax, itemized honestly and priced as recurring, not one-time:**
- **Version choreography** — someone must continuously ensure compatible remote and shell versions are live together; this compounds as remote count grows.
- **Bundle duplication** — the default outcome absent active singleton governance; shared libraries get downloaded multiple times, shrinking the performance budget with every new remote.
- **Integration-only failure modes** — the session-correlation, error-attribution, and graceful-degradation investment from level 9 isn't a one-time build, it's an ongoing operational commitment someone runs after every deploy.
- **The platform team** — a real, ongoing staffing cost that owns the shell, contracts, design-system singleton, observability harness, and CI/CD scaffolding. Not optional once live at scale; skipping it is how a distributed monolith forms, because each team solves shared concerns locally and inconsistently.
- **Onboarding and cognitive load** — a new engineer in a monolith learns one build system, one pipeline, one routing model. In an MFE ecosystem they must learn the contract model, the composition strategy, the version policy, the event/state protocol, the design-system governance, and who owns which slice.
- **The tax is paid regardless of whether the org still needs the split.** If the original two blocking teams later merge in a reorg, you still pay every line item above — the architecture doesn't auto-simplify when the pressure recedes. This is exactly why a **reverse trigger** matters as much as a forward one.

**Three anti-patterns to refuse from a position of authority, not tentatively:**
1. **The distributed monolith** — independently deployable in name, lockstep-deployed in practice, because the shell-remote contract is too tightly coupled (a rich, deeply-typed prop structure that every remote's internals bind to). Every cost of MFEs, none of the benefit. Fix: either make the contract genuinely stable and versioned (level 5), or admit the coupling is inherent and consolidate.
2. **MFEs as a coordination band-aid** — the split was motivated by team friction that was actually about unclear ownership, not release blocking. Post-split, the argument just moves from the merge queue to the contract negotiation table. The disease (unclear domain ownership) was never treated. MFEs are an organizational tool (level 3) — they crystallize clean seams that already exist; they cannot manufacture seams where none exist.
3. **Slicing by layer or by size** — remotes named "auth-ui," "nav-shell," "shared-widgets" (a technical role or size judgment, not a business-domain team-ownership boundary). A single user-visible feature now requires coordinating three remotes, recreating the coordination cost in a more expensive, less visible form.

**The defensible prior is the modular monolith** — cheaper to build, operate, debug, test, and onboard into; no distributed-monolith risk because there's no distribution; no platform team required because there are no independent deploys to coordinate. It loses only when a specific, named, persistent pressure appears: teams genuinely *blocked* (not just annoyed) waiting on each other's releases; meaningfully different release cadences or compliance boundaries that create a chronic ceiling; an acquisition merging incompatible tech stacks; or build/test cycle times that have exhausted every monolith-level optimization and still impair velocity. These are concrete, observable, org-level conditions — not "micro-frontends are industry best practice."

**State the trigger in advance, in both directions**, and write it down before the migration starts — not after, not "we'll know it when we see it." Architectural decisions made under acute pressure tend to feel permanent even after the pressure recedes, because nobody wants to be the one who dismantles a year of work. The **forward trigger** is the specific condition that would flip a "no" to "yes" (or extend a partial adoption). The **reverse trigger** is the specific condition that would justify consolidating a remote back into the monolith via **strangler migration in reverse** — merge the remote's code back in, remove the shell mounting point, let the build system own integration again. Migration is incremental and reversible in both directions; an MFE decision is not a one-way door, and treating it as one (pitfall: "we've already built all this, we can't go back") is itself a failure mode.

When defending a recommendation — especially a "no" — to skeptics who cite "but Company X does this," the correct response is not to argue against Company X. It's to price the operational tax for *your* org specifically, name the org pressure (or its absence), and show the alternatives considered and rejected. Lead with org evidence, not tooling — "we should use Module Federation because it solves bundle-splitting" is a solution looking for a problem; "two teams are blocked on each other's releases with a median N-day delay over the last quarter" is evidence that can carry an argument.

**Prove it:** Write and defend a complete architecture decision dossier — adopt-or-not recommendation, chosen composition model and seams (or the decision not to split), an itemized operational-tax estimate, the anti-patterns explicitly ruled out, and the named trigger conditions that would flip the decision in either direction.

---

## Glossary

**Anti-pattern** — A solution that looks reasonable but reliably causes pain over time; here, the distributed monolith, slicing by technical layer, and using a split to paper over a monolith-shaped org problem.

**Base path** — The URL prefix a remote owns and renders; the shell mounts the matching remote when the URL starts with a registered base path.

**Blast radius** — How much breaks if one piece fails or deploys badly; a core MFE goal is reducing it so one remote's bad deploy doesn't take down another.

**Bounded context** — A DDD term for the explicit boundary inside which one vocabulary and model is consistent; often the right unit for one micro-frontend team.

**Breaking change** — A contract change (mount interface, prop shape, exported module) forcing callers to update before it works; requires a deprecation window.

**Browser history** — The single global `window.history` object; only the shell should write to it at the top level.

**Build-time composition** — Remote code consumed as a versioned package and bundled at build time; compile-time safe, but not independently deployable.

**Bundle duplication** — Two or more remotes each shipping their own copy of the same library, inflating page weight and risking singleton bugs.

**Change-coupling** — When changing one module consistently requires a simultaneous change in another; a signal the seam is misplaced.

**Client-side navigation** — Moving between views via JS updating URL/DOM without a full reload; must be coordinated at the shell level across remotes.

**Cognitive load / budget** — The mental effort a team must carry to operate what it owns; the real resource being managed when deciding to split.

**Cohesion** — How closely related the things inside a module or cluster are; high cohesion is required inside a seam.

**Component library** — A shared, versioned set of reusable UI components; a dependency, not a micro-frontend.

**Composition model** — The strategy for where/how independent pieces stitch into one UI: build, server, edge, or browser.

**Contract testing** — A technique where the consumer records what it expects and the provider verifies it independently, without a full deployed integration; catches shell-remote breakage before production.

**Conway's Law** — Organizations design systems that mirror their own communication structure.

**Coupling** — The degree one module depends on another's internals; loose coupling is the goal across boundaries.

**Cross-remote navigation** — A user action in one remote needing to send the user to a URL owned by a different remote; always mediated through the shell, never remote-to-remote.

**Custom elements** — The Web Components API for defining new HTML tags with lifecycle callbacks; a framework-agnostic mount point.

**Data-coupling** — Two remotes sharing a mutable store or complex object shapes; the hardest coupling to untangle.

**Deep link** — A URL pointing directly into a remote's sub-route tree, arriving cold before the remote is loaded.

**Deprecation window** — A period where old and new interface versions are both supported, giving consumers time to migrate.

**Design system** — The shared visual rules plus component implementations that make independently owned UIs look like one product.

**Design tokens** — Named color/spacing/type variables; the lowest-coupling layer of a shared design system.

**Distributed monolith** — Split into deployable units that are so tightly coupled they must all deploy together; all the cost of distribution, none of the autonomy.

**Distributed tracing** — Tracking a request/action across services or fragments via a common trace identifier.

**Drift** — Gradual divergence between a remote's design-system version (or interface assumptions) and the canonical current one.

**End-to-end testing** — Full assembled-system tests from a browser perspective; expensive, kept to a small critical-journey set in MFE systems.

**Error attribution** — Tracing a production error back to the specific remote (and team) that owns the failing code.

**Error boundary** — A component-level mechanism catching rendering errors in a subtree and rendering a fallback instead of crashing the page.

**Error isolation** — The property that one remote's failure doesn't crash or corrupt siblings or the shell.

**ESI (Edge-Side Includes)** — A markup language letting an edge cache assemble one HTML response from multiple fragment URLs.

**Event bus** — A shared pub/sub channel through which remotes and shell communicate without direct references.

**Full document load** — A navigation causing the browser to discard the page and fetch a fresh HTML document; the default in server/edge composition.

**Governance** — The policies and tooling a platform team uses to keep remotes within agreed constraints on versions, dependencies, and contracts.

**Graceful degradation** — The UI continuing to serve users in a reduced but functional state when a remote fails or renders an error.

**Host** — The runtime environment loading and mounting remotes; often used interchangeably with shell.

**Identity federation** — Multiple systems trusting a common identity provider so a user authenticated once is recognized everywhere.

**Identity issuer** — The authoritative system that mints and signs identity tokens; there should be exactly one.

**Iframe composition** — Each remote runs in a separate `<iframe>`; strongest isolation, worst integration ergonomics.

**Import map** — A browser-native JSON structure mapping module specifiers to URLs, enabling runtime composition without a bundler.

**Independently deployable** — Shippable to production without coordinating a release with any other team; the defining property of a micro-frontend.

**Integration seam** — The boundary point where two independently owned pieces meet and exchange information.

**Integration smoke test** — A minimal automated test confirming a deployed remote loads and renders its primary content, run against real deployed environments.

**Integration testing** — Tests verifying two or more remotes work together across their shared boundary.

**Inverse Conway Maneuver** — Deliberately restructuring team boundaries to match the desired architecture, using Conway's Law in reverse.

**Isolation testing** — Tests verifying a single remote's behavior without any other deployed piece; fast, cheap, owned by one team.

**Lazy-loaded route** — Code fetched on demand at first navigation; a performance technique, not by itself a micro-frontend boundary.

**Least privilege** — Each component should access only what it needs; applied to auth tokens, a remote should get only the scopes it needs.

**Micro-frontend** — An independently deployable, team-owned slice of a user-facing application; "micro" refers to the release unit, not code size.

**Modular monolith** — An application with well-separated modules and clear ownership, deployed as one unit; often the right default.

**Module Federation** — A webpack (and other bundler) capability letting a build expose modules other builds load at runtime, without build-time bundling.

**Monorepo package** — A library/app in the same repo as siblings; can be change-coupled with them even if independently published.

**Mount/unmount lifecycle** — The explicit protocol by which the shell starts and stops a remote's rendering.

**OIDC (OpenID Connect)** — An identity layer on OAuth 2.0 letting a client verify user identity via an authorization server.

**Operational tax** — The ongoing cost — engineering time, tooling, coordination, incident complexity — of running an MFE architecture vs. a monolith.

**Performance budget** — A defined ceiling on page weight, time-to-interactive, or bundle size for a route or remote.

**Platform team** — The team providing shared infrastructure (shell, contracts, design system, CI/CD, observability) so stream-aligned teams move faster.

**Prop-shape drift** — Gradual divergence between the props a shell sends and the props a remote expects.

**Props** — Data passed from shell to remote at mount time; flows one direction, shell into remote.

**Published API (contract)** — The explicit, versioned interface a remote exposes to the shell and vice versa.

**Remote** — A micro-frontend unit loaded and mounted by a shell at runtime.

**Reverse proxy** — A server routing requests to different upstream services by URL/header; alone, doesn't make two SPAs a micro-frontend.

**Root-domain cookie** — A cookie scoped to the top-level domain so every subdomain receives it automatically; a mechanism for sharing sessions across same-domain remotes.

**Route collision** — Two remotes claiming the same URL path; prevented by a centrally maintained, reviewed route table.

**Route-split SPA** — An SPA with route groups built into separate lazily-loaded bundles; a performance optimization, not independent deployability.

**Routing surface** — The set of URL paths a remote declares it owns; part of the published contract.

**Seam** — A point where two independently changeable pieces meet; good seams align with team/domain boundaries and change rarely.

**Semantic versioning** — MAJOR.MINOR.PATCH convention communicating the impact of a change.

**Session** — The record associating requests with one authenticated user; must be centralized so all remotes see consistent auth state.

**Session correlation** — Tying all events/errors/traces from one user session across remotes into one timeline via a shared session ID.

**Shared dependency** — A library multiple remotes need; how it's managed determines whether remotes pay a bundle-duplication tax.

**Shared state** — State more than one remote reads or writes; the default should be not to share it.

**Shell** — The outer application owning page skeleton, top-level routing, global nav/auth context, and deciding which remotes mount where.

**Shell-mediated navigation** — Any cross-remote navigation that goes through the shell rather than one remote addressing another directly.

**Shell-owned store** — A state container the shell manages that remotes read (and sometimes write) through a defined API.

**Shell-owned token** — An auth token the shell holds and passes to remotes; one refresh path, one revocation point.

**Shell-remote contract** — The complete, versioned specification of shell-remote interaction: lifecycle, props, events, routes, shared-dependency policy.

**Singleton dependency** — A shared library that must exist as exactly one instance at runtime (React, a router); requires explicit version coordination.

**Single-page application (SPA)** — A web app loading one document and handling navigation via JS DOM updates.

**Slice by domain** — Dividing the frontend along business-capability boundaries; the recommended split strategy.

**Slice by technical layer** — Dividing by technical concern (forms, tables, nav) instead of domain; produces highly change-coupled remotes.

**SSI (Server-Side Includes)** — A server directive assembling HTML from fragment requests at delivery time.

**SSO (Single Sign-On)** — Authenticate once centrally, recognized by multiple applications without re-entering credentials.

**Stream-aligned team** — A team organized around continuous flow of work for a business domain, with end-to-end ownership.

**Strangler migration** — Incrementally replacing a legacy app by standing up a new micro-frontend alongside it and gradually shifting traffic; works in reverse too.

**Sub-route** — A URL path under a remote's base path, handled entirely by that remote's own router.

**Team Topologies** — A framework (Skelton & Pais) for designing team structures around flow and cognitive load.

**Token** — Signed data asserting identity/permission claims, issued by an identity provider and verified by consumers.

**Token duplication** — More than one remote independently fetching/refreshing its own token for the same identity.

**Token refresh** — Obtaining a new access token before expiry; in an MFE system, must happen in exactly one place.

**Top-level route table** — The shell's authoritative registry mapping URL prefix to remote.

**Trace context propagation** — Forwarding a distributed trace's identifying headers across a composition boundary so telemetry assembles into one tree.

**Trigger condition** — The specific org/technical circumstance justifying the operational tax of adopting (or reversing) micro-frontends.

**Ubiquitous language** — A shared, precise vocabulary within a bounded context.

**Version choreography** — The coordination effort keeping remotes, shell, and shared dependencies mutually compatible; grows superlinearly with remote count.

**Version negotiation** — The runtime process determining which version of a shared library to use when remotes have different requirements.

**Version range** — A version specifier (e.g. `^18.0.0`) accepting compatible versions within a window rather than pinning exactly.

**Version skew** — Different remotes in the same running page using different versions of the same shared library.

**Version window** — The range of a shared library's versions the platform team actively supports at a given time.

**Versioned package** — A library distributed via a package registry with a semantic version; strong guarantees, requires a publish-install cycle to ship changes.

**Visual regression testing** — Automated screenshot comparison against approved baselines, catching design-system drift.

**Web Components** — Browser-native standards (Custom Elements, Shadow DOM, HTML Templates) for self-contained, framework-agnostic reusable elements.
