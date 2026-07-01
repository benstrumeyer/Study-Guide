# Micro-Frontends — Independently Deployed UIs
## Concepts Ladder

Micro-frontends are the most over-adopted idea in frontend architecture, and the reason is that they look like a purely technical pattern — Module Federation, an import map, a clever webpack config — when they are actually an organizational pattern that happens to have a build step. This ladder is built to keep that truth in front of you the entire climb. The lower rungs teach you what the thing actually is and what the menu of techniques looks like; the middle rungs teach you that the real driver is your org chart, not your bundler; the upper rungs teach you the contracts, the cross-cutting concerns, and the operational tax; and the top rung teaches you the hardest skill of all, which is saying no. The honest default, restated at nearly every rung, is the modular monolith. You earn the right to split only when a named organizational pressure makes the split pay for itself.

---

## Rung 1 — [Beginner] What a Micro-Frontend Is and Is Not

**Cluster: The unit of independence**

A micro-frontend is an independently *deployable* slice of a user interface, owned end-to-end by a single team, that composes with other slices into one product the user experiences as whole. The load-bearing word is *deployable*. The whole point — the only point that justifies the cost — is that one team can ship its part of the UI to production without coordinating a release with anyone else. Everything else people associate with the term (the bundler tricks, the runtime loading, the framework-agnostic ambitions) is mechanism in service of that one organizational property. If two slices cannot deploy independently, they are not micro-frontends no matter what tool stitched them together.

This rung's main work is clearing away the look-alikes. A component library is shared code, not an independently deployed UI. A lazy-loaded route is a performance technique inside one deployable app. A monorepo package is a code-organization choice that still ships as one deploy. A second SPA sitting behind a reverse proxy at a different path is closer, but only becomes a micro-frontend when it is genuinely composed into and owned as part of the same product surface. "Micro" describes the independence of the *release*, never the smallness of the *code* — a micro-frontend can be a large, complex application.

**Handle:** Write a one-paragraph definition of "micro-frontend" in your own words, then a short table classifying five real things (a component library, a lazy route, a monorepo package, a proxied second SPA, an independently deployed checkout UI) as MFE or not-MFE with a one-line reason each.

---

## Rung 2 — [Beginner] The Composition Model Spectrum

**Cluster: Where the integration seam sits**

There is no single "micro-frontend technology." There is a spectrum of composition models that differ mainly in *where and when the pieces get stitched together* — and that seam location decides almost every tradeoff that follows. Walk it from least to most independent: a modular monolith (one deploy, internal modules); a route-split SPA (one deploy, code-split by route); build-time package composition (each piece is an npm package, integrated when the host builds, so a remote change still requires a host rebuild and redeploy); runtime composition via Module Federation (the host loads remote code over the network at runtime, so remotes truly deploy independently); iframe composition (hard isolation, separate documents); edge or server-side composition (SSI/ESI fragments or framework server composition assembling HTML before it reaches the browser); and web-component composition (each slice ships as a custom element).

For each model the seam sits somewhere different — build time, server, edge, or browser — and that determines the rest. Build-time composition gives you compile-time safety but kills independent deployability. Runtime federation gives you true independence but moves a whole class of failures to runtime. Iframes give you the strongest isolation and the worst integration ergonomics. Server and edge composition recover SEO and first-paint at the cost of more infrastructure. Web components buy framework-agnostic distribution at the cost of styling and interop friction. The skill at this rung is to stop asking "should we do micro-frontends" and start asking "where do we want the seam, and what does that seam cost."

**Handle:** Produce a one-page table of the composition models with, for each, where the integration seam sits (build / server / edge / browser), whether remotes can deploy independently, and the single sharpest tradeoff.

---

## Rung 3 — [Novice] Conway's Law and the Inverse Maneuver

**Cluster: The org chart is the architecture**

Conway's Law says that any system's structure ends up mirroring the communication structure of the organization that built it. This is not a slogan; it is the single most important idea in this guide. Micro-frontends are valuable exactly when they let the *deployment* structure of the UI match the *team* structure of the org — when a team owns a slice end-to-end and ships it without cross-team coordination. The Inverse Conway Maneuver is the deliberate use of this law: instead of letting an accidental org chart produce an accidental architecture, you shape team boundaries so the architecture you want falls out of how teams are organized to communicate.

This is where Team Topologies becomes the working vocabulary: stream-aligned teams own a slice of value end-to-end, a platform team provides the shared shell, contracts, and design system as an internal product, and *cognitive load* is the budget you are actually managing — a team can only own what it can hold in its head. The micro-frontend split pays off when it *reduces* the coordination and cognitive load across teams. It backfires — every time — when it is imposed on an org that still has to coordinate a single deploy anyway, because then you have paid the full technical tax of independence and received none of the organizational benefit. The honest claim restated: until the org chart produces real cross-team coordination pain, the modular monolith is the right answer.

**Handle:** Take a real or realistic org (3-5 teams) and write a short analysis: what UI architecture Conway's Law predicts that org will produce, and what team-boundary change (the Inverse Conway Maneuver) would make a clean micro-frontend split fall out naturally.

---

## Rung 4 — [Novice] Finding the Natural Seams

**Cluster: Cutting along domains, not layers**

A seam is a place where you could cut the product into independently owned pieces. Good seams run along *business domain* and *team ownership* lines — checkout, search, account, dashboard — because those slices have high internal cohesion and loose coupling to each other, a contract that changes slowly, and a single team that can own each one. Bad seams run along *technical layers* — a "header team," a "forms team," a "shared-table team" — because every feature now cuts across several of them and you have recreated the exact coordination cost a split was supposed to remove. The tell of a bad seam is shared mutable state straddling the boundary, chatty back-and-forth across the cut, or a contract that churns every sprint.

Finding seams is mostly an act of honesty about coupling. You look for the joints where two parts of the product already barely talk to each other and rarely change together; those are candidate micro-frontend boundaries. Where two parts share data, share state, and change in lockstep, there is no seam — forcing one there just smears one feature across two deploys. The most valuable output of this rung is often the conclusion that there is *no seam worth cutting yet*, which is a perfectly good architectural finding and usually the correct one.

**Handle:** Draw a seam map of a real app: the candidate boundaries, the contract that would cross each one, the owning team, and an explicit verdict per seam (cut / don't cut) with the cohesion-and-coupling reason.

---

## Rung 5 — [Intermediate] The Shell and Remote Contract

**Cluster: The boundary is a published API**

Once you decide to split, the boundary between the host (the shell that composes everything) and each remote (the independently deployed slice) becomes the most important artifact in the system, and it must be treated as a *published API* — versioned, documented, and changed with the same care as any public interface. Everything that crosses the boundary belongs in that contract: the mount and unmount lifecycle the shell uses to load and tear down a remote, the props the shell passes in, the events the remote emits out, the routing surface it claims, and — most dangerously — the set of *shared dependencies* (the framework runtime, the router, the design system) along with the version policy for each.

The reason shared dependencies are dangerous is that some of them must be *singletons*: you cannot run two copies of a framework runtime or two router instances managing one browser history without breakage. So the contract has to negotiate version ranges for shared singletons, and that negotiation is where most micro-frontend pain lives. When the contract is implicit instead of written down, the failure modes are nasty and runtime-only: duplicate framework copies bloating the bundle, two routers double-handling a single navigation, or a prop shape quietly drifting on the shell side and breaking a remote in production with no compile-time warning, because the seam is crossed at runtime where the type checker cannot see it.

**Handle:** Write an explicit shell↔remote contract for one boundary: the mount/unmount interface, the props in and events out, the claimed routing surface, and the shared-dependency list with a version policy for each singleton.

---

## Rung 6 — [Intermediate] Routing and Navigation Across Remotes

**Cluster: Who owns the URL**

When more than one independently deployed UI shares a single browser tab, navigation becomes a contract problem. The clean division of labor is hierarchical: the shell owns the top-level route table and decides *which* remote is mounted for a given URL, and each remote owns its own internal sub-routes once it is mounted. The hazard is everyone trying to own the URL at once — two router instances both subscribed to the browser history, double-handling a single navigation event, fighting over the back button, or a deep link arriving before the responsible remote has loaded so it resolves to nothing.

Cross-remote navigation — when one slice needs to send the user into another — must happen without hard-coupling the slices to each other, because hard coupling is exactly the independence you were trying to buy back. The usual answers are shell-mediated navigation (the remote asks the shell to navigate, via the contract) or a shared navigation event that the shell translates into a route change. The shape of all of this changes with the composition model: a Module-Federation shell navigates client-side and keeps the page alive across remotes, while a server- or edge-composed page navigates by full document load and re-composes server-side, which is simpler to reason about but loses client-side continuity. Choosing how navigation works is choosing how tightly the user experience is stitched together.

**Handle:** Specify the routing design for a multi-remote app: which routes the shell owns versus each remote, how a cold deep link resolves to the right remote, and the mechanism for cross-remote navigation that avoids remote-to-remote coupling.

---

## Rung 7 — [Advanced] Sharing State and Auth Across Remotes

**Cluster: One owner for identity, minimal sharing for everything else**

The default for cross-remote state should be *don't share it*, because shared mutable state across teams that deploy on different cadences is the fastest route back to a distributed monolith. When state genuinely must cross the boundary, you reach deliberately for the least-coupled mechanism that works: a shell-owned store exposed through the contract, a published event bus that remotes publish to and subscribe from, or plain URL and storage as a coordination channel. Each rung up that ladder of coupling should be justified, not defaulted into.

Authentication is the one piece of shared state you almost always *do* need, and the rule is that exactly one party owns identity. The common, sound patterns: a shell-owned token that the shell obtains and hands to each remote through the contract; root-domain cookies scoped so that every remote served on the same parent domain can read the same session; or full SSO / identity federation, where independently deployed UIs (possibly on different domains) all trust a common identity issuer. The failure modes are specific and worth memorizing — token duplication across remotes, inconsistent refresh logic so one remote's session expires while another's lives on, and a remote silently reading another remote's storage, which is both a bug and a security hole. Auth is also where the consistency hazard of independent deploys bites hardest: if the session contract changes, every remote must agree on the change, which is a coordination event in a system whose whole purpose was to avoid coordination events.

**Handle:** Design the state-and-auth architecture for a multi-remote product: which state (if any) is shared and by which mechanism, and a chosen auth model (shell-owned token / root-domain cookie / SSO) with its refresh strategy and named failure modes.

---

## Rung 8 — [Advanced] Sharing a Design System Without Drift

**Cluster: Visual coherence versus deploy independence**

A product made of independently deployed UIs still has to look and behave like one product, and that requirement runs directly against the independence you split to get. The central tension: a *versioned* design-system package gives each remote compile-time safety and the freedom to upgrade on its own schedule — but that same freedom lets remotes pin different versions and drift apart, so the product slowly stops looking like itself. A *runtime-shared singleton* design system keeps every remote in visual lockstep because they all use the same loaded instance — but now a design-system change couples everyone's deploys and demands strict version negotiation, which is the very coordination you were avoiding.

The tools that ease this tension live at different coupling levels. Design tokens (the colors, spacing, type scale as data) are the lowest-coupling sharing layer — share the tokens, let each remote render them. Web Components / custom elements offer a framework-agnostic distribution format so a design system can be consumed by remotes built in different frameworks. And none of it holds without governance: the platform team has to run a real deprecation policy, supported version windows, and visual-regression gates, and has to be able to *detect drift before users do*. The skill at this rung is choosing a sharing strategy with eyes open about which coordination cost you are accepting, because there is no option that gives you both perfect coherence and perfect independence.

**Handle:** Choose and justify a design-system sharing strategy (versioned package / runtime singleton / tokens-only / web components) for a multi-remote product, naming the drift-versus-coupling tradeoff you are accepting and the governance the platform team must run to hold it.

---

## Rung 9 — [Expert] Testing and Observability Across Boundaries

**Cluster: Confidence in a system no one team fully owns**

The defining hard problem of micro-frontends is that no single team sees the whole running product, so the usual testing and monitoring instincts break. On testing, the key move is to separate testing a remote *in isolation* from testing the *integrated whole*, and to lean on contract testing so the shell and each remote can independently verify their side of the boundary — the shell asserts what it sends and expects, each remote asserts what it accepts and returns — without requiring a brittle full-stack end-to-end suite to re-run for every change in any team. A small number of integration smoke tests guards the assembled product; contract tests guard the seams; isolated tests guard the insides.

On observability, the boundary actively works against you: a single user session now spans remotes deployed by different teams, so you must correlate that session across slices, attribute each error to the remote that actually produced it, and propagate trace context across the composition seam so a slow backend call in one remote is still visible in the whole-session picture. And you must design for the failure modes that *only exist at integration*: a remote that fails to load at all, a version-skew mismatch where a shared singleton no longer matches what a remote expects, or a slow remote dragging down the whole shell. Error isolation and graceful degradation — one remote failing renders a contained fallback, not a blank page — are not nice-to-haves here; they are the price of admission for putting independently deployed code in one tab.

**Handle:** Write the testing-and-observability plan for a multi-remote app: what is tested in isolation versus by contract versus by integration smoke test, plus how a session is correlated across remotes, how errors are attributed, and how a failed or slow remote degrades gracefully.

---

## Rung 10 — [Master] The Operational Tax and the Architect Call

**Cluster: Saying no, and knowing the exact trigger that would change the answer**

The master-level skill is making and defending the whole-system call — whether to adopt micro-frontends at all, where the seams go, which composition model, and what the organization will pay over time — and being willing to say no, which is the right answer most of the time. That requires pricing the operational tax honestly: the version choreography of independent deploys (someone must ensure compatible versions are live together), the duplicated bundle weight when remotes ship overlapping dependencies, the new failure modes that only appear at integration, the platform team you must fund to own the shell and contracts, and the onboarding and cognitive-load cost of a system with many moving parts. None of this is hypothetical; all of it is recurring, and it is paid whether or not the org actually needed the split.

This rung is also where you name and refuse the anti-patterns from a position of authority. The distributed monolith — independently deployable in name, but in practice all the remotes must deploy in lockstep because the contracts are too coupled — gives you every cost of micro-frontends and none of the benefits. Splitting the UI to paper over a coordination problem that better team boundaries would have solved attacks the symptom and worsens the disease. Slicing by size or by technical layer instead of by team-owned domain recreates coordination cost while pretending to remove it. The defensible posture is a strong prior for the modular monolith, held until a *specific, named* organizational pressure flips it — and the discipline to state that trigger condition in advance, along with the conditions under which you would migrate *back* if the pressure recedes.

**Handle:** Write and defend a complete architecture decision dossier for a real or realistic product: the adopt-or-not recommendation, the chosen composition model and seams (or the decision not to split), an itemized operational-tax estimate, the anti-patterns explicitly ruled out, and the named trigger conditions that would flip the decision in either direction.
