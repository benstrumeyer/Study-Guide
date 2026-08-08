# Module Federation — Runtime-Composed Frontends
## Concepts Ladder

Module Federation looks like a bundler feature and behaves like a distributed system. The demo — one app rendering a component from another app, no rebuild required — is genuinely magical and genuinely misleading, because everything that makes it hard is invisible until production: the shared React that must be exactly one copy, the remote that is mid-deploy when your host fetches it, the version that drifted after another team's Tuesday upgrade. This ladder climbs from "I can wire two apps together" to "I can lead the decision of whether to wire them at all." Each rung adds one sharper instrument; the early rungs build the mechanical model, the middle rungs make it survive the network, and the top rungs give you the judgment to know when the whole approach is the wrong tool. We stay concrete to the real tooling — Webpack 5's `ModuleFederationPlugin`, the Vite plugin, Rspack, and the Module Federation 2.0 runtime and manifest — and vendor-honest about what each does and does not buy you.

---

## Rung 1 — [Beginner] The Host and Remote Model

**Cluster: What runtime composition actually means**

Module Federation lets one independently built and deployed application — a *remote* — hand running JavaScript to another application — a *host* — over the network, at runtime, without the host being rebuilt. That last clause is the whole point and the whole danger. A normal dependency is decided at build time: you `npm install` it, the bundler stitches it in, and the version is frozen into your artifact. A federated dependency is decided when the user's browser is running: the host fetches a small manifest from the remote (the `remoteEntry`), discovers what modules that remote exposes, and pulls the one it needs into the live page. The remote can change underneath the host between page loads, the way a microservice can change underneath its callers.

The mental model that unlocks the rest of the ladder is the request sequence. The host loads and starts running. At the point it needs the remote, it fetches the remote's entry file, which is a tiny container describing the remote's name, its exposed modules, and the dependencies it is willing to share. The host then asks the container for a specific exposed module, the container returns it (fetching its chunks if needed), and the module executes inside the host's page — same DOM, same globals, same JavaScript realm. It is not an iframe (no isolation boundary) and it is not an npm package (no build-time stitching). It is code loaded over the network and run in your house.

```mermaid
sequenceDiagram
    participant Host
    participant Remote
    Host->>Remote: fetch remoteEntry
    Remote-->>Host: container (name, exposes, shared deps)
    Host->>Remote: init(shareScope)
    Remote-->>Host: shared deps negotiated
    Host->>Remote: get(exposedModule)
    Remote-->>Host: module (fetches its own chunks first)
    Host->>Host: execute module in host realm
```
*Manifest first, chunks only on request — the shape every later rung assumes.*

**Handle:** Draw the host→remoteEntry→exposed-module request sequence for a single federated component, labeling host, remote, container, and the share scope.

---

## Rung 2 — [Beginner] Configuring exposes and remotes

**Cluster: The two ends of the wire**

A remote declares what it offers; a host declares where to find it. On the remote side you give the build a `name` and an `exposes` map: keys are public names, values are the internal modules behind them — a button, a utility, an entire route subtree. The build emits a `remoteEntry` file that is the public contract. On the host side you declare a `remotes` map: keys are local aliases, values point at a remote's name and its entry URL. Once configured, the host imports across the boundary with a specifier like `remoteName/exposedKey`, and that import resolves *at runtime* against the fetched container — the bundler does not and cannot inline it. This is why every federated import must sit behind an async boundary: the code literally is not present until the network delivers it.

The tooling varies but the shape is constant. Webpack 5 ships `ModuleFederationPlugin`; Rspack offers a compatible plugin with the same mental model and faster builds; the Vite ecosystem has a community plugin that adapts the model to Vite's dev server and Rollup production builds. They differ in defaults and dev-mode ergonomics, not in the host/remote/exposes/remotes vocabulary. Learning the vocabulary once transfers across all of them. What you expose is an API-design decision in disguise: a too-granular expose surface is chatty, a too-coarse one couples consumers to internals.

```js
// remote's config
new ModuleFederationPlugin({
  name: 'checkout',
  exposes: { './CartSummary': './src/CartSummary' },
});

// host's config
new ModuleFederationPlugin({
  remotes: { checkout: 'checkout@https://cdn.example.com/remoteEntry.js' },
});

// host's usage — the async boundary is not optional
const CartSummary = React.lazy(() => import('checkout/CartSummary'));
```

**Handle:** Stand up a minimal host and remote where the host renders a component the remote exposes, with `name`, `exposes`, and `remotes` configured and the cross-boundary import working.

**Handle:** Stand up a minimal host and remote where the host renders a component the remote exposes, with `name`, `exposes`, and `remotes` configured and the cross-boundary import working.

---

## Rung 3 — [Novice] The shared-dependency singleton problem

**Cluster: Why two Reacts break everything**

The first thing that breaks past the hello-world demo is the framework runtime. If the host bundles React and the remote also bundles its own React, the page now has two copies of React running side by side. Hooks throw "Invalid hook call," context providers in one copy are invisible to consumers in the other, and `instanceof` checks fail across the divide. The fix is the `shared` configuration: you tell both builds that React (and React-DOM, and the router, and any other stateful singleton) must be a *single shared instance* negotiated at runtime rather than bundled twice. With `singleton: true`, the share scope holds exactly one resolved copy that both host and remote use.

This is where federation stops being a bundler trick and becomes a coordination problem. The share scope is a runtime registry: as each container initializes, it offers its versions of shared packages into the scope, and the consumers resolve against what is there. `requiredVersion` tells the scope what range a consumer can tolerate; the negotiator picks the highest available version that satisfies the constraints. Two apps that agree on "React 18.x" share cleanly; two that disagree are where the next rung's pain lives. The discipline is recognizing that any stateful or identity-sensitive dependency — the framework, the router, a global store, a styling runtime with a shared registry — must be shared as a singleton, while a stateless utility usually need not be.

**Handle:** Take a host+remote that throws "Invalid hook call," add a correct `shared` singleton config for the framework runtime, and document why the duplicate broke and the singleton fixed it.

---

## Rung 4 — [Novice] Eager vs lazy sharing and version resolution

**Cluster: When the shared module loads, and what happens when versions disagree**

A shared module can be *lazy* or *eager*, and the choice is a real tradeoff. Lazy is the default and the lighter option: the shared dependency lives behind the async boundary, so the host's initial chunk stays small and the dependency is fetched as part of resolving the remote. The cost is that you cannot synchronously import a lazily-shared module from your entry point — doing so throws, because the share scope is not initialized yet — which is exactly why the standard pattern splits the app into `index.js` that does `import('./bootstrap')` and `bootstrap.js` that holds the real top-level code. Eager sharing pulls the dependency into the initial chunk so it is available synchronously, at the cost of a larger initial download and losing the async-init safety; you reach for it when an entry must run shared code before any async boundary.

Version negotiation is the other half of this rung, and it has more than two outcomes. When host and remote both declare a `requiredVersion` range and a compatible version exists, the scope resolves to one shared singleton — the happy path. When the ranges are incompatible and `singleton` is not strict, federation can fall back to loading a second copy (warning in the console, and reintroducing the two-copies hazard for that package). When `strictVersion` is set, an unsatisfiable requirement becomes a hard runtime error instead of a silent fallback — you have chosen to fail loudly rather than degrade quietly. Knowing which behavior you want is a deliberate decision: strictness protects a fragile singleton like React; leniency keeps a non-critical utility from taking down the page.

**Handle:** Configure one shared dependency three ways — lazy, eager, and strict-version — and write down the loading behavior and failure behavior each produces, including what the `import('./bootstrap')` split is solving.

---

## Rung 5 — [Intermediate] Dynamic remotes loaded at runtime

**Cluster: Remote URLs as configuration, not constants**

A static `remotes` entry bakes the remote's URL into the host build, which means staging and production need different builds — defeating part of the promise. Dynamic remotes fix this: the host learns the remote's URL at runtime, from environment config, a tenant lookup, or an API response, and loads it then. With the Module Federation 2.0 runtime this is a first-class `loadRemote`/`registerRemotes` call; on older Webpack setups it is the lower-level dance of fetching the remote entry, calling `__webpack_init_sharing__('default')` to prime the share scope, calling the container's `init` with `__webpack_share_scopes__.default`, and then `get`-ting the exposed module. Either way the principle is identical: the remote is resolved from runtime state, so one host artifact can point at any environment by changing configuration.

This is the unlock for multi-environment, multi-tenant, and plugin-style architectures — a host that loads whichever remotes a given customer is entitled to, discovered at login. It also introduces ordering hazards that the static path hid. Sharing must be initialized before you pull a remote that depends on shared packages, or the remote will bundle or fail to find its singleton. Remote registration must complete before the import that uses it. And because the URL is now data, you have inherited the responsibility to validate it, handle the case where the lookup fails, and decide what the host does when a configured remote simply is not there. Treating remote URLs as runtime configuration is powerful and is the moment federation's distributed nature becomes unavoidable.

**Handle:** Convert a statically-wired remote to a dynamic one whose URL comes from runtime config, correctly initializing the share scope before the load, and handle the "URL not resolvable" case.

---

## Rung 6 — [Intermediate] Loading states, fallbacks, and error boundaries

**Cluster: Every federated import is a network call**

Once a remote is loaded over the network, the import is no longer a guaranteed-instant operation — it is a request that can be slow, fail, or succeed-but-broken, and the host's UX has to account for all three. The baseline is a loading state: the federated component sits behind suspense or an explicit pending render so the user sees a skeleton, not a frozen frame, while the chunk arrives. The non-negotiable is an error boundary around every remote-loaded subtree, because a remote that 404s, throws during evaluation, or fails version negotiation will otherwise take down the entire host page — one team's bad deploy white-screening everyone. The error boundary converts that catastrophe into a contained, recoverable region.

The craft is in the fallback. "This section is temporarily unavailable" beats a blank page; a cached previous version beats nothing; a feature flag that hides the region entirely beats a broken one. Designing fallbacks forces you to distinguish the failure layers — the manifest fetch failed (remote unreachable), a chunk fetch failed (deploy rotated filenames mid-load), the module threw on evaluation (remote bug), or version negotiation failed (incompatible shared dep) — because each deserves a different response and a different alert. A host that treats remotes as if they cannot fail is a host that has not been to production. This rung is where you internalize that a federated UI is a composition of services, each of which is allowed to be down.

**Handle:** Wrap a federated remote in a loading state plus an error boundary with a real fallback, and write a short table mapping each failure layer to what the user sees and what gets alerted.

---

## Rung 7 — [Advanced] Failure modes of a distributed system in the browser

**Cluster: The network is the public internet and the nodes deploy independently**

At this rung you stop thinking of federation as a build configuration and start thinking of it as a distributed system whose nodes are deployed by different teams on different schedules and whose network is the open internet. From that framing the failure catalog writes itself: the remote is down or its `remoteEntry` returns a 404; a team ships a breaking change to an exposed module's props or return shape and every host silently breaks; a shared dependency drifts to an incompatible version after one team's routine upgrade and singleton negotiation starts failing; a CDN serves a stale `remoteEntry` that references chunk filenames the latest deploy already rotated away, so the entry loads but the chunks 404; CORS blocks the cross-origin fetch because someone changed an origin; a hashed chunk vanishes because a deploy is not immutable. Each of these is invisible in local development, where every remote is on the same version on the same host.

The advanced skill is, for each failure mode, naming the tell, the blast radius, and the mitigation. Breaking-contract failures are mitigated by versioning the exposed surface and treating it like a public API. Shared-drift is mitigated by pinning and governing shared version ranges across teams. Stale-entry-vs-fresh-chunk is mitigated by immutable, content-addressed chunk deploys and careful cache headers on the mutable entry. Unreachable remotes are mitigated by the fallbacks from rung 6 plus health checks and synthetic monitoring. The throughline is that you cannot test a federated system only by running it locally; you have to test the *deploy skew* — host on one version, remote on another — because that skew is the steady state of a real multi-team deployment.

**Handle:** Produce a failure-mode catalog for a federated app: for each of at least six failure modes, the tell, the blast radius, and the concrete mitigation, plus a description of how to reproduce deploy-skew locally.

---

## Rung 8 — [Advanced] Types, observability, and sourcemaps across the boundary

**Cluster: Making the boundary debuggable and the contract typed**

A federation boundary that works but cannot be debugged or type-checked is a liability that compounds. Type sharing closes the first gap: because the host imports the remote at runtime, the bundler has no types for it by default, so `remoteName/exposedKey` is effectively `any`. The fix is to distribute the remote's `.d.ts` declarations — the Module Federation 2.0 type plugin can generate and fetch them automatically, or you can publish them through a package — so the host gets real compile-time types for the exposed contract. The deeper point is that the types crossing the boundary *are the contract*, and they deserve the same versioning discipline as the runtime code: a type that silently widens or a prop that silently disappears is a breaking change shipped without a build error on the consumer.

Observability closes the second gap. When a federated remote throws in production, the host's error reporter must be able to answer *which remote* and *which version* produced it — a stack trace attributed only to the host is nearly undebuggable. That means serving and uploading sourcemaps for each remote so minified frames resolve to real code, and tagging errors and traces with the remote name and a build id at load time so every report carries provenance. The runtime plugins of MF2 give you a hook point to inject this attribution as remotes load. The standard you hold is: no federated error should ever reach you without telling you which remote, which version, and which line — because in a multi-team system, the team that owns the bug is not the team that saw it.

**Handle:** Set up type sharing for one exposed module so the host gets real types, and wire error attribution so a thrown error from that remote reports the remote name, version, and a readable (sourcemapped) stack.

---

## Rung 9 — [Expert] Deployment topology, independent deploys, and SSR

**Cluster: Where artifacts live, how teams deploy alone, and federation on the server**

The expert designs the topology, not just the wiring. That means deciding where each remote's entry and chunks are hosted, how the host discovers remote URLs per environment (the dynamic-remote machinery from rung 5, now operationalized), how a team deploys a new version of its remote without coordinating with the host team, and how you roll back exactly one remote without touching the rest. A central decision is the remote-entry strategy: a mutable, fixed-URL entry pointing at content-addressed chunks gives you independent deploys with clean cache invalidation but requires the entry's cache headers to be exactly right; a versioned/immutable entry trades a coordination step for cache safety. Independent deployability is the entire business case for federation, and it is bought with contract discipline — the freedom for a team to deploy alone is only safe if the exposed contract is stable.

Server-side rendering raises the difficulty another level. Federating on the server means sharing modules across the server runtime and the browser runtime, which are two different share scopes, so a naively-shared singleton can end up duplicated or mismatched across the boundary. Streaming a federated remote into an SSR response and then hydrating it on the client introduces a hydration-mismatch hazard if the server and client resolve different remote versions — the server rendered with the remote it had, the client loaded the remote it has, and they disagree. The Module Federation 2.0 runtime, its manifest (a richer descriptor than the bare remote entry), and its runtime plugins are the tools that make this tractable: plugins can hook resolution to pin versions, override remote URLs per environment, inject auth headers on remote fetches, and instrument every load. This rung is where you wield those deliberately.

**Handle:** Write a deployment-topology design for a multi-remote app: artifact hosting, per-environment URL discovery, the remote-entry/cache strategy, the independent-deploy and single-remote-rollback flow, and either an SSR share-scope plan or a runtime-plugin that overrides remote URLs per environment.

---

## Rung 10 — [Master] Architect-Level Judgment: When Federation Is NOT Worth It

**Cluster: Choosing the boundary, and choosing against it**

The master-level skill is not configuring federation well — it is deciding whether to use it at all, and defending that decision to people who want it for the wrong reasons. Module Federation is a distributed-systems tax: you pay it in shared-dependency coordination across teams, in integration testing against deploy skew, in observability plumbing to attribute errors, in version-negotiation subtlety, and in the standing cost of a contract that multiple teams must honor. That tax buys exactly one thing of real value — independent deployability across organizational boundaries — and it is only worth paying when team topology genuinely demands it: multiple teams blocked on a shared deploy cadence, product surfaces that must version independently, or acquired apps that cannot be feasibly merged. Absent that pressure, the honest default is a modular monolith or build-time composition (a shared component package consumed through a monorepo), which gives most of the modularity with none of the runtime risk.

Leading the decision means being able to lay federation beside its alternatives — build-time package composition, an npm/monorepo shared-library model, iframes, and web components — and compare them on integration cost, runtime risk, and deploy independence without flinching toward the trendy answer. It means naming the trigger conditions that would flip a monolith to federation in advance, so the decision is principled rather than reactive, and naming the signals that say a federation that was adopted prematurely should be unwound — chronic version-drift fire drills, integration bugs that only appear in prod, a shared-dependency upgrade that requires every team to move in lockstep (the very coupling federation was supposed to remove). The architect also owns the governance that keeps an adopted federation from rotting: who owns the shared version ranges, how exposed contracts are versioned and deprecated, and how deploy skew is tested. Mastery is holding the whole tradeoff and being willing to say "we should stay a monolith" to a room that came in excited about federation.

**Handle:** Write and defend a decision dossier that recommends for-or-against Module Federation for a realistic product, comparing it against modular-monolith and build-time-composition alternatives on integration cost, runtime risk, and deploy independence, with explicit trigger conditions for adopting it and explicit signals that would justify unwinding it.
