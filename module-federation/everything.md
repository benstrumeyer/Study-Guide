Module Federation. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/high-level-lesson.md)
5. [Host And Remote Model](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/lessons/L01-host-and-remote-model.md)
6. [Exposes And Remotes Config](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/lessons/L02-exposes-and-remotes-config.md)
7. [Shared Dependency Singleton](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/lessons/L03-shared-dependency-singleton.md)
8. [Eager Lazy And Version Resolution](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/lessons/L04-eager-lazy-and-version-resolution.md)
9. [Dynamic Remotes At Runtime](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/lessons/L05-dynamic-remotes-at-runtime.md)
10. [Loading Fallbacks Error Boundaries](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/lessons/L06-loading-fallbacks-error-boundaries.md)
11. [Distributed System Failure Modes](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/lessons/L07-distributed-system-failure-modes.md)
12. [Types Observability Sourcemaps](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/lessons/L08-types-observability-sourcemaps.md)
13. [Ssr And Mf2 Runtime](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/lessons/L09-ssr-and-mf2-runtime.md)
14. [When Federation Is Not Worth It](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/lessons/L10-when-federation-is-not-worth-it.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/module-federation/dictionary.md)


Part 1. Index.

Module Federation, Runtime Composed Frontends.
Wire independently built apps together at runtime, and know the distributed systems bill before you sign for it.

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: the host and remote model
L02: configuring exposes and remotes
L03: the shared dependency singleton problem
L04: eager vs lazy sharing and version resolution
L05: dynamic remotes loaded at runtime
L06: loading states, fallbacks, and error boundaries
L07: failure modes of a distributed system in the browser
L08: types, observability, and sourcemaps across the boundary
L09: deployment topology, independent deploys, and ssr
L10: when federation is not worth it


Part 2. Rubric.

Module Federation, Runtime Composed Frontends.

Self Assessment Rubric (1, 10).

How to rate yourself honestly: Pick the highest level where you can perform the described behavior on demand, under real constraints, without prompting or looking it up. Not "I've read the README", "I have shipped this, debugged it at 2am, and explained the tradeoff to a skeptical staff engineer." Module Federation rewards people who treat it as a distributed system, not a bundler feature; rate yourself against that bar. If you can wire two apps together but cannot explain what happens when the remote is down or on the wrong React version, you are lower on this ladder than the demo makes you feel.


Part 3. Concepts.

Module Federation, Runtime Composed Frontends.

Concepts Ladder.

Module Federation looks like a bundler feature and behaves like a distributed system. The demo, one app rendering a component from another app, no rebuild required, is genuinely magical and genuinely misleading, because everything that makes it hard is invisible until production: the shared React that must be exactly one copy, the remote that is mid deploy when your host fetches it, the version that drifted after another team's Tuesday upgrade. This ladder climbs from "I can wire two apps together" to "I can lead the decision of whether to wire them at all." Each rung adds one sharper instrument; the early rungs build the mechanical model, the middle rungs make it survive the network, and the top rungs give you the judgment to know when the whole approach is the wrong tool. We stay concrete to the real tooling, Webpack 5's ModuleFederationPlugin, the Vite plugin, Rspack, and the Module Federation 2.0 runtime and manifest, and vendor honest about what each does and does not buy you.

Rung 1, Beginner The Host and Remote Model.

Cluster: What runtime composition actually means

Module Federation lets one independently built and deployed application, a remote, hand running JavaScript to another application, a host, over the network, at runtime, without the host being rebuilt. That last clause is the whole point and the whole danger. A normal dependency is decided at build time: you it, the bundler stitches it in, and the version is frozen into your artifact. A federated dependency is decided when the user's browser is running: the host fetches a small manifest from the remote (the remoteEntry), discovers what modules that remote exposes, and pulls the one it needs into the live page. The remote can change underneath the host between page loads, the way a microservice can change underneath its callers.

The mental model that unlocks the rest of the ladder is the request sequence. The host loads and starts running. At the point it needs the remote, it fetches the remote's entry file, which is a tiny container describing the remote's name, its exposed modules, and the dependencies it is willing to share. The host then asks the container for a specific exposed module, the container returns it (fetching its chunks if needed), and the module executes inside the host's page, same DOM, same globals, same JavaScript realm. It is not an iframe (no isolation boundary) and it is not an npm package (no build time stitching). It is code loaded over the network and run in your house.

Manifest first, chunks only on request, the shape every later rung assumes.

Handle: Draw the host becomes remoteEntry becomes exposed module request sequence for a single federated component, labeling host, remote, container, and the share scope.

Rung 2, Beginner Configuring exposes and remotes.

Cluster: The two ends of the wire

A remote declares what it offers; a host declares where to find it. On the remote side you give the build a name and an exposes map: keys are public names, values are the internal modules behind them, a button, a utility, an entire route subtree. The build emits a remoteEntry file that is the public contract. On the host side you declare a remotes map: keys are local aliases, values point at a remote's name and its entry URL. Once configured, the host imports across the boundary with a specifier like, and that import resolves at runtime against the fetched container, the bundler does not and cannot inline it. This is why every federated import must sit behind an async boundary: the code literally is not present until the network delivers it.

The tooling varies but the shape is constant. Webpack 5 ships ModuleFederationPlugin; Rspack offers a compatible plugin with the same mental model and faster builds; the Vite ecosystem has a community plugin that adapts the model to Vite's dev server and Rollup production builds. They differ in defaults and dev mode ergonomics, not in the host/remote/exposes/remotes vocabulary. Learning the vocabulary once transfers across all of them. What you expose is an API design decision in disguise: a too granular expose surface is chatty, a too coarse one couples consumers to internals.

Handle: Stand up a minimal host and remote where the host renders a component the remote exposes, with name, exposes, and remotes configured and the cross boundary import working.

Handle: Stand up a minimal host and remote where the host renders a component the remote exposes, with name, exposes, and remotes configured and the cross boundary import working.

Rung 3, Novice The shared dependency singleton problem.

Cluster: Why two Reacts break everything

The first thing that breaks past the hello world demo is the framework runtime. If the host bundles React and the remote also bundles its own React, the page now has two copies of React running side by side. Hooks throw "Invalid hook call," context providers in one copy are invisible to consumers in the other, and instanceof checks fail across the divide. The fix is the shared configuration: you tell both builds that React (and React DOM, and the router, and any other stateful singleton) must be a single shared instance negotiated at runtime rather than bundled twice. With, the share scope holds exactly one resolved copy that both host and remote use.

This is where federation stops being a bundler trick and becomes a coordination problem. The share scope is a runtime registry: as each container initializes, it offers its versions of shared packages into the scope, and the consumers resolve against what is there. requiredVersion tells the scope what range a consumer can tolerate; the negotiator picks the highest available version that satisfies the constraints. Two apps that agree on "React 18.x" share cleanly; two that disagree are where the next rung's pain lives. The discipline is recognizing that any stateful or identity sensitive dependency, the framework, the router, a global store, a styling runtime with a shared registry, must be shared as a singleton, while a stateless utility usually need not be.

Handle: Take a host+remote that throws "Invalid hook call," add a correct shared singleton config for the framework runtime, and document why the duplicate broke and the singleton fixed it.

Rung 4, Novice Eager vs lazy sharing and version resolution.

Cluster: When the shared module loads, and what happens when versions disagree

A shared module can be lazy or eager, and the choice is a real tradeoff. Lazy is the default and the lighter option: the shared dependency lives behind the async boundary, so the host's initial chunk stays small and the dependency is fetched as part of resolving the remote. The cost is that you cannot synchronously import a lazily shared module from your entry point, doing so throws, because the share scope is not initialized yet, which is exactly why the standard pattern splits the app into index.js that does and bootstrap.js that holds the real top level code. Eager sharing pulls the dependency into the initial chunk so it is available synchronously, at the cost of a larger initial download and losing the async init safety; you reach for it when an entry must run shared code before any async boundary.

Version negotiation is the other half of this rung, and it has more than two outcomes. When host and remote both declare a requiredVersion range and a compatible version exists, the scope resolves to one shared singleton, the happy path. When the ranges are incompatible and singleton is not strict, federation can fall back to loading a second copy (warning in the console, and reintroducing the two copies hazard for that package). When strictVersion is set, an unsatisfiable requirement becomes a hard runtime error instead of a silent fallback, you have chosen to fail loudly rather than degrade quietly. Knowing which behavior you want is a deliberate decision: strictness protects a fragile singleton like React; leniency keeps a non critical utility from taking down the page.

Handle: Configure one shared dependency three ways, lazy, eager, and strict version, and write down the loading behavior and failure behavior each produces, including what the split is solving.

Rung 5, Intermediate Dynamic remotes loaded at runtime.

Cluster: Remote URLs as configuration, not constants

A static remotes entry bakes the remote's URL into the host build, which means staging and production need different builds, defeating part of the promise. Dynamic remotes fix this: the host learns the remote's URL at runtime, from environment config, a tenant lookup, or an API response, and loads it then. With the Module Federation 2.0 runtime this is a first class loadRemote/registerRemotes call; on older Webpack setups it is the lower level dance of fetching the remote entry, calling to prime the share scope, calling the container's init with webpack share scopes.default, and then get ting the exposed module. Either way the principle is identical: the remote is resolved from runtime state, so one host artifact can point at any environment by changing configuration.

This is the unlock for multi environment, multi tenant, and plugin style architectures, a host that loads whichever remotes a given customer is entitled to, discovered at login. It also introduces ordering hazards that the static path hid. Sharing must be initialized before you pull a remote that depends on shared packages, or the remote will bundle or fail to find its singleton. Remote registration must complete before the import that uses it. And because the URL is now data, you have inherited the responsibility to validate it, handle the case where the lookup fails, and decide what the host does when a configured remote simply is not there. Treating remote URLs as runtime configuration is powerful and is the moment federation's distributed nature becomes unavoidable.

Handle: Convert a statically wired remote to a dynamic one whose URL comes from runtime config, correctly initializing the share scope before the load, and handle the "URL not resolvable" case.

Rung 6, Intermediate Loading states, fallbacks, and error boundaries.

Cluster: Every federated import is a network call

Once a remote is loaded over the network, the import is no longer a guaranteed instant operation, it is a request that can be slow, fail, or succeed but broken, and the host's UX has to account for all three. The baseline is a loading state: the federated component sits behind suspense or an explicit pending render so the user sees a skeleton, not a frozen frame, while the chunk arrives. The non negotiable is an error boundary around every remote loaded subtree, because a remote that 404s, throws during evaluation, or fails version negotiation will otherwise take down the entire host page, one team's bad deploy white screening everyone. The error boundary converts that catastrophe into a contained, recoverable region.

The craft is in the fallback. "This section is temporarily unavailable" beats a blank page; a cached previous version beats nothing; a feature flag that hides the region entirely beats a broken one. Designing fallbacks forces you to distinguish the failure layers, the manifest fetch failed (remote unreachable), a chunk fetch failed (deploy rotated filenames mid load), the module threw on evaluation (remote bug), or version negotiation failed (incompatible shared dep), because each deserves a different response and a different alert. A host that treats remotes as if they cannot fail is a host that has not been to production. This rung is where you internalize that a federated UI is a composition of services, each of which is allowed to be down.

Handle: Wrap a federated remote in a loading state plus an error boundary with a real fallback, and write a short table mapping each failure layer to what the user sees and what gets alerted.

Rung 7, Advanced Failure modes of a distributed system in the browser.

Cluster: The network is the public internet and the nodes deploy independently

At this rung you stop thinking of federation as a build configuration and start thinking of it as a distributed system whose nodes are deployed by different teams on different schedules and whose network is the open internet. From that framing the failure catalog writes itself: the remote is down or its remoteEntry returns a 404; a team ships a breaking change to an exposed module's props or return shape and every host silently breaks; a shared dependency drifts to an incompatible version after one team's routine upgrade and singleton negotiation starts failing; a CDN serves a stale remoteEntry that references chunk filenames the latest deploy already rotated away, so the entry loads but the chunks 404; CORS blocks the cross origin fetch because someone changed an origin; a hashed chunk vanishes because a deploy is not immutable. Each of these is invisible in local development, where every remote is on the same version on the same host.

The advanced skill is, for each failure mode, naming the tell, the blast radius, and the mitigation. Breaking contract failures are mitigated by versioning the exposed surface and treating it like a public API. Shared drift is mitigated by pinning and governing shared version ranges across teams. Stale entry vs fresh chunk is mitigated by immutable, content addressed chunk deploys and careful cache headers on the mutable entry. Unreachable remotes are mitigated by the fallbacks from rung 6 plus health checks and synthetic monitoring. The throughline is that you cannot test a federated system only by running it locally; you have to test the deploy skew, host on one version, remote on another, because that skew is the steady state of a real multi team deployment.

Handle: Produce a failure mode catalog for a federated app: for each of at least six failure modes, the tell, the blast radius, and the concrete mitigation, plus a description of how to reproduce deploy skew locally.

Rung 8, Advanced Types, observability, and sourcemaps across the boundary.

Cluster: Making the boundary debuggable and the contract typed

A federation boundary that works but cannot be debugged or type checked is a liability that compounds. Type sharing closes the first gap: because the host imports the remote at runtime, the bundler has no types for it by default, so is effectively any. The fix is to distribute the remote's declarations, the Module Federation 2.0 type plugin can generate and fetch them automatically, or you can publish them through a package, so the host gets real compile time types for the exposed contract. The deeper point is that the types crossing the boundary are the contract, and they deserve the same versioning discipline as the runtime code: a type that silently widens or a prop that silently disappears is a breaking change shipped without a build error on the consumer.

Observability closes the second gap. When a federated remote throws in production, the host's error reporter must be able to answer which remote and which version produced it, a stack trace attributed only to the host is nearly undebuggable. That means serving and uploading sourcemaps for each remote so minified frames resolve to real code, and tagging errors and traces with the remote name and a build id at load time so every report carries provenance. The runtime plugins of MF2 give you a hook point to inject this attribution as remotes load. The standard you hold is: no federated error should ever reach you without telling you which remote, which version, and which line, because in a multi team system, the team that owns the bug is not the team that saw it.

Handle: Set up type sharing for one exposed module so the host gets real types, and wire error attribution so a thrown error from that remote reports the remote name, version, and a readable (sourcemapped) stack.

Rung 9, Expert Deployment topology, independent deploys, and SSR.

Cluster: Where artifacts live, how teams deploy alone, and federation on the server

The expert designs the topology, not just the wiring. That means deciding where each remote's entry and chunks are hosted, how the host discovers remote URLs per environment (the dynamic remote machinery from rung 5, now operationalized), how a team deploys a new version of its remote without coordinating with the host team, and how you roll back exactly one remote without touching the rest. A central decision is the remote entry strategy: a mutable, fixed URL entry pointing at content addressed chunks gives you independent deploys with clean cache invalidation but requires the entry's cache headers to be exactly right; a versioned/immutable entry trades a coordination step for cache safety. Independent deployability is the entire business case for federation, and it is bought with contract discipline, the freedom for a team to deploy alone is only safe if the exposed contract is stable.

Server side rendering raises the difficulty another level. Federating on the server means sharing modules across the server runtime and the browser runtime, which are two different share scopes, so a naively shared singleton can end up duplicated or mismatched across the boundary. Streaming a federated remote into an SSR response and then hydrating it on the client introduces a hydration mismatch hazard if the server and client resolve different remote versions, the server rendered with the remote it had, the client loaded the remote it has, and they disagree. The Module Federation 2.0 runtime, its manifest (a richer descriptor than the bare remote entry), and its runtime plugins are the tools that make this tractable: plugins can hook resolution to pin versions, override remote URLs per environment, inject auth headers on remote fetches, and instrument every load. This rung is where you wield those deliberately.

Handle: Write a deployment topology design for a multi remote app: artifact hosting, per environment URL discovery, the remote entry/cache strategy, the independent deploy and single remote rollback flow, and either an SSR share scope plan or a runtime plugin that overrides remote URLs per environment.

Rung 10, Master Architect Level Judgment: When Federation Is NOT Worth It.

Cluster: Choosing the boundary, and choosing against it

The master level skill is not configuring federation well, it is deciding whether to use it at all, and defending that decision to people who want it for the wrong reasons. Module Federation is a distributed systems tax: you pay it in shared dependency coordination across teams, in integration testing against deploy skew, in observability plumbing to attribute errors, in version negotiation subtlety, and in the standing cost of a contract that multiple teams must honor. That tax buys exactly one thing of real value, independent deployability across organizational boundaries, and it is only worth paying when team topology genuinely demands it: multiple teams blocked on a shared deploy cadence, product surfaces that must version independently, or acquired apps that cannot be feasibly merged. Absent that pressure, the honest default is a modular monolith or build time composition (a shared component package consumed through a monorepo), which gives most of the modularity with none of the runtime risk.

Leading the decision means being able to lay federation beside its alternatives, build time package composition, an npm/monorepo shared library model, iframes, and web components, and compare them on integration cost, runtime risk, and deploy independence without flinching toward the trendy answer. It means naming the trigger conditions that would flip a monolith to federation in advance, so the decision is principled rather than reactive, and naming the signals that say a federation that was adopted prematurely should be unwound, chronic version drift fire drills, integration bugs that only appear in prod, a shared dependency upgrade that requires every team to move in lockstep (the very coupling federation was supposed to remove). The architect also owns the governance that keeps an adopted federation from rotting: who owns the shared version ranges, how exposed contracts are versioned and deprecated, and how deploy skew is tested. Mastery is holding the whole tradeoff and being willing to say "we should stay a monolith" to a room that came in excited about federation.

Handle: Write and defend a decision dossier that recommends for or against Module Federation for a realistic product, comparing it against modular monolith and build time composition alternatives on integration cost, runtime risk, and deploy independence, with explicit trigger conditions for adopting it and explicit signals that would justify unwinding it.


Part 4. High Level Lesson.

Module Federation, Runtime Composed Frontends: A Standalone Mini Course.

Module Federation (MF) looks like a bundler feature and behaves like a distributed system. The demo, one app rendering a component from another app with no rebuild required, is genuinely magical and genuinely misleading, because everything that makes it hard is invisible until production: the shared React that must be exactly one copy, the remote that's mid deploy when your host fetches it, the version that silently drifted after another team's Tuesday upgrade.

This lesson climbs from "I can wire two apps together" to "I can lead the decision of whether to wire them at all." Early levels build the mechanical model. Middle levels make it survive the network. Top levels give you the judgment to know when the whole approach is the wrong tool. By the end you will be able to: explain and diagram the runtime loading model; configure exposes/remotes/shared correctly; reason precisely about singleton sharing and version negotiation; load remotes dynamically at runtime; build resilient loading/error UX; catalog and mitigate the distributed systems failure modes unique to federation; type and instrument the boundary; design deployment topology including SSR; and, the master skill, decide whether federation is worth adopting at all, and know when to unwind it.

We stay concrete to real tooling: Webpack 5's ModuleFederationPlugin, the Vite plugin, Rspack, and the Module Federation 2.0 (MF2) runtime/manifest. Where the source material hedges ("verify current docs," API names still evolving), that hedge is preserved here rather than invented away.

How to use this lesson.

Read it top to bottom once for the map, then use it as a voice conversation anchor, ask "explain rung 3 again," "quiz me on rung 7's failure modes," or "help me write the rung 10 dossier for my own team." Each level ends with a "Prove it", the hands on artifact that would demonstrate real command of that level, useful as a discussion or self test prompt.

The 10 Level Map.

Level 1, Beginner The Host and Remote Model.

Capability: Explain in plain English that MF lets one independently built and deployed app (a remote) hand running code to another app (a host) over the network at runtime, without the host rebuilding, and draw the request sequence.

Concept cluster: host, remote, container, share scope, remoteEntry, async boundary, runtime vs. build time composition, "no isolation boundary," the four tools (Webpack 5, Rspack, Vite plugin, MF2).

Teaching

Three roles, learned once, used everywhere. The host owns the HTML document and the browser tab; it doesn't know at build time what version of a remote it will get, only a URL and a module name. The remote exposes modules and has its own build/deploy pipeline; it doesn't know who consumes it, it just publishes. The share scope is the runtime registry (default name ) where both sides register available versions of shared dependencies (like React) and negotiate before either initializes its own copy, this is what prevents two React instances from existing simultaneously. A fourth actor, the container, is the live in memory object that a fetched remoteEntry file instantiates; the host calls init and get on it.

The remoteEntry is a small manifest and bootstrap file, think a shipping manifest on a warehouse door, not the warehouse's contents. It declares the remote's name, what it exposes, and what shared deps it wants. This two phase structure (manifest first, chunks on demand) is why federation is bandwidth efficient: a host consuming ten remotes pays for ten small manifests up front, and only pays for actual module code when a specific exposed module is requested.

The request sequence: (1) host loads and runs its own code; (2) it hits an async boundary, a lazy import or federation call, because federated code cannot be present in the current bundle; (3) it fetches the remote's remoteEntry, which registers the container; (4) it initializes the share scope and calls the container's init, passing the scope, so both sides negotiate shared deps before either loads a duplicate; (5) it asks the container's get for a specific exposed key, fetching that module's chunk(s) if not already loaded; (6) the module executes inside the host's realm, same window, same DOM, same globals, same shared singletons.

That last point is the single most important idea in the whole ladder: there is no isolation boundary. Unlike an iframe (a genuinely separate JS realm reachable only via postMessage) and unlike an npm package (code baked in at build time, frozen until you rebuild), a federated remote runs live, uninstrumented, in your page. This is the entire source of federation's power, remote components can consume the host's context providers, global store, and router as if compiled in, and the entire source of every hazard from rung 3 onward. A remote writing to a global the host depends on, two copies of React silently coexisting, a breaking API change landing invisibly at 2 AM, none of that is possible in a monolith and all of it is possible here.

Build time vs. runtime is the crux: an npm dependency's version is frozen the moment you build; a federated remote's code can change between page loads because the host artifact contains a URL, not the code. This is the microservice model applied to frontend code, and it means "tested yesterday" is not "will work tomorrow," because the thing you tested includes code you don't control.

Four tools share this vocabulary: Webpack 5's ModuleFederationPlugin is the reference implementation; Rspack offers a compatible, faster plugin; the community Vite plugin adapts the model to Vite's unbundled dev server and Rollup production build (with known dev mode limitations); MF2 extracts the runtime into a standalone package, adding first class dynamic loading (loadRemote), a manifest format, and runtime plugins, covered at rung 9.

Prove it: Draw or type the labeled host becomes remoteEntry becomes container becomes exposed module request sequence for one federated component, labeling host, remote, container, and share scope.

Level 2, Beginner Configuring exposes and remotes.

Capability: Stand up a minimal host and remote using name/exposes/remotes, with a working cross boundary import.

Concept cluster: name, exposes map, remotes map, import specifier, async boundary in practice (React.lazy + Suspense), tooling parity across bundlers, exposed surface API design.

Teaching

On the remote side, name is the container's identity, the variable name it registers under, referenced in host import specifiers. Renaming it later breaks every host that references it. exposes maps a public key (e.g. ) to an internal file path, the public key is the API contract; the internal path is free to move as long as the key doesn't change. Building the remote code splits every exposed module into independently fetchable chunks and emits the remoteEntry. On the host side, remotes maps a local alias to a string of the form (e.g. ). The bundler recognizes any import whose specifier starts with a registered alias and defers it to runtime resolution instead of bundling it.

Because the module is a network fetch away, it cannot be imported synchronously, the async boundary is mandatory. The canonical React pattern:

Note the exposed key's leading is dropped in the import specifier: in exposes becomes.

Tooling parity: the vocabulary (name, exposes, remotes, shared) is identical across Webpack 5 (reference impl), Rspack (compatible, faster), the Vite plugin (adapted to Vite's model, some HMR/edge case limitations), and MF2 (adds a runtime layer on top). Learn the model once; look up exact syntax per tool.

What you expose is an architecture decision, not a config detail, every exposes key is a public API contract. Too granular (every icon, every helper) creates a chatty, tightly coupled surface that ripples with every internal refactor. Too coarse (one giant barrel export) forces consumers to take bundle weight they don't need and breaks tree shaking. The practical middle ground is exposing at the feature/route level, a, a widget, a hook, with internals staying private. Treat it exactly like designing an npm package's public exports.

Prove it: A minimal host and remote where the host renders a component the remote exposes, with name, exposes, remotes configured and the cross boundary import working (verified in the Network tab: remoteEntry fetch, then chunk fetch, then render).

Level 3, Novice The shared dependency singleton problem.

Capability: Explain why two federated apps bundling their own React breaks hooks and context, and fix it with shared/.

Concept cluster: dispatcher, shared, singleton, requiredVersion, version negotiation (introduced), which deps must be singletons vs. which can safely duplicate, shared without singleton as a false security trap.

Teaching

React keeps a module level internal variable, the dispatcher, that tracks which component is rendering, hook call order, and current context values. There's supposed to be exactly one, because hooks' correctness guarantee assumes one authoritative registry. Without any sharing config, each container (host, each remote) has its own private module registry, so each bundles its own copy of React, same version even, but two separate in memory instances, two separate dispatchers. When a remote component calls a hook, it reaches into its React's dispatcher; if the render was initiated by the host's reconciler using the host's dispatcher, React detects the mismatch and throws. A subtler failure hits libraries doing instanceof or identity checks across the boundary, those always fail with two module instances, producing quiet bugs like context always returning its default value.

The share scope is the fix: a runtime registry where every container, on load, registers its available shared dependency versions; consumers resolve against what's there instead of bundling their own. in both host and remote configs makes two promises: (1) if a version is already in scope, use it, no fallback to a local copy even on mismatch; (2) on mismatch, warn (or hard fail with strictVersion, rung 4) rather than silently loading a duplicate. Without, the default behavior on a failed negotiation is exactly the dangerous path, falling back to your own bundled copy, silently recreating the two instance problem even though shared was configured.

The decision criterion for what needs: does this module hold global mutable state that must be consistent across all code using it? Must be singletons: React, react dom (always paired, a mismatched React/react dom pairing produces reconciler internals flavored errors), routers (history singleton), global stores (Redux/Zustand/Jotai, the store object itself is the singleton), CSS in JS styling runtimes (style registry). Safe to duplicate: stateless utilities (lodash, ), polyfills, side effect free small libraries, sharing them without singleton is a bandwidth optimization only, and over sharing everything creates unnecessary version coupling between teams.

Prove it: Take a host+remote that throws, add a correct singleton shared config for the framework runtime in both configs, and write down, in your own words, why the duplicate broke things and why the singleton fixed it.

Level 4, Novice Eager vs. lazy sharing and version resolution.

Capability: Configure one shared dependency three ways (lazy, eager, strict version) and articulate the loading and failure behavior of each.

Concept cluster: lazy sharing (default), eager sharing, bootstrap split, the three version negotiation outcomes, requiredVersion vs. bundled version, strictVersion, calibrating strictness.

Teaching

Lazy is the default: a shared dependency lives behind the async boundary, fetched/resolved as part of the first dynamic import that needs it, keeps initial chunks small. The catch: you cannot synchronously import a lazily shared module from your entry point, because the share scope isn't initialized yet; doing so either build errors, runtime crashes, or (worst case) silently falls back to a local copy, quietly breaking the singleton. The fix is the bootstrap split: index.js contains only; all real entry code moves to bootstrap.js. That single dynamic import creates an async boundary giving webpack init sharing time to run and populate webpack share scopes before bootstrap.js's synchronous resolves against the now ready scope. This pattern must be applied in every container (host and remotes) that uses lazy shared deps at its entry, forgetting it in the remote is a common miss.

Eager  pulls the shared dep into the initial synchronous chunk, available instantly, no async boundary needed, but at real cost: bigger initial bundle (potentially doubling React sized bytes if both host and remote go eager), and loss of the async init forcing function that made negotiation safe. Reach for eager narrowly and deliberately, a genuinely un splittable entry point, a crash reporting SDK that must run first, never as a blanket "make federation just work" default.

Version negotiation has three outcomes, not two. (1) Compatible ranges, happy path: negotiation picks a version satisfying everyone, one singleton, silent success. (2) Incompatible ranges, non strict singleton, the silent danger: negotiation can't find one version for everyone, so without strictVersion the unsatisfied consumer falls back to its own copy, you're back to two React instances, but only for the consumer(s) that lost negotiation, producing intermittent, hard to trace bugs (components from one remote share host state, components from another silently don't). (3) Incompatible ranges with, the loud, fast failure: the unsatisfied container throws immediately at the point of import instead of silently duplicating. This turns a subtle production bug into an attributable, immediate one, the right tradeoff for React, not necessarily for a lenient utility whose worst case duplication is mild inconsistency.

requiredVersion is the acceptance range a consumer declares ("I'll take any share scope version in this range"), it is not automatically the bundled version, which is inferred from package.json/lockfile. Setting a generous requiredVersion does not upgrade what you actually bundled; these are reviewed together whenever a shared dep changes. Calibrate strictness: strict protects fragile singletons (React, stores, styling runtimes) where two copies mean catastrophic invisible breakage; lenient suits non critical utilities where the worst case is mild inconsistency, not crash.

Prove it: Configure one shared dependency three ways, lazy, eager, strict version, and write down the loading behavior and failure behavior of each, including what the bootstrap split solves.

Level 5, Intermediate Dynamic remotes loaded at runtime.

Capability: Load a remote whose URL is resolved at runtime (config, environment, API) rather than baked into the build, using MF2's loadRemote/registerRemotes or the manual Webpack dance.

Concept cluster: static vs. dynamic remote, loadRemote/registerRemotes (MF2), the manual webpack init sharing becomes container.init becomes container.get sequence (MF1), the ordering hazard, what dynamic remotes unlock, URL as data responsibilities.

Teaching

A static remote bakes the URL into the host's build config, simple, but it means staging and production need separate builds, multi tenant variants are inexpressible, and plugin style extensibility is impossible (you can't know at build time which third party URLs to include). A dynamic remote defers URL resolution to runtime: the host reads config/an API/a feature flag after the page has loaded, so one host artifact serves every environment.

Two approaches. MF2's loadRemote/registerRemotes: fetch runtime config, call (can happen any time before the corresponding load, at startup, after auth, lazily on navigation), then; the runtime handles share scope initialization internally. This is the cleaner, recommended for new projects path. The manual Webpack (MF1) dance: (1) inject a tag for the remoteEntry and await its load, registering the container on; (2) to populate the host's offered shared modules; (3) to complete negotiation; (4). This sequence is strictly ordered, skip or reorder a step and you get silent singleton violations (the classic symptom: even though node modules shows only one React) rather than an obvious error.

What this unlocks: one host binary serving multiple environments via a config fetch; per tenant remote variants (premium vs. free feature sets resolved after login); plugin style architectures where third parties publish their own remotes into a registry the platform reads at runtime; lazy loading expensive remotes only when a user navigates to the section that needs them; feature flag driven remote versions (canary cohort gets v2, everyone else v1).

Making the URL data instead of a build time constant creates new responsibilities you must own: validate the URL against an origin allowlist before injecting it as a script (an unvalidated URL from a compromised API response is a script injection vector); handle lookup failure explicitly, a null/missing URL must produce a clear thrown error, not a silent; watch for the registration/import race, a component that mounts and calls loadRemote before an async config fetch has completed needs either a gate on render or a registration queue; and remember CORS differs per environment, working on localhost proves nothing about staging's CORS headers.

Prove it: Convert a statically wired remote to a dynamic one whose URL comes from runtime config, correctly initializing the share scope before the load, and explicitly handle the "URL not resolvable" case (verify the fallback path fires, not a crash).

Level 6, Intermediate Loading states, fallbacks, and error boundaries.

Capability: Treat every federated import as a network call that can be slow, fail, or succeed but broken, and design the UX (Suspense, error boundary, real fallback) around all three.

Concept cluster: the five step anatomy of a federated import at runtime, why try/catch alone is insufficient, Suspense as the loading state mechanism, error boundaries (what they catch and don't), boundary granularity, resetting a boundary for retry, the four failure layers, fallback craft.

Teaching

A federated import at runtime is really five sequential network adjacent operations, each a distinct failure point: (1) resolve the remote's URL; (2) fetch the remoteEntry (cross origin, can 404/timeout); (3) initialize the share scope and negotiate (can hard fail with strictVersion); (4) fetch the actual module chunk (can 404 if a deploy rotated content addressed filenames since the entry was fetched); (5) evaluate the module (can throw on a remote side bug). Only after all five succeed do you have a working component, and every step happens after the host has already rendered, which is exactly why the async boundary exists.

around the dynamic import catches promise rejections, but a module that evaluates fine and then throws during React's render throws synchronously inside the render cycle, that propagates up the component tree, not through your catch block, and without a boundary reaches the root and unmounts the whole app. This is why error boundaries are non negotiable, not optional defensive coding: they are the only mechanism catching render time errors and containing them to a subtree. They catch errors in render, lifecycle methods, and constructors of descendants; they do not catch event handler errors, async code outside the render cycle, or errors in the boundary component itself. window.onerror/unhandledrejection catch what escapes normal handling but cannot replace a crashed subtree with a fallback, use both, for different jobs (boundary for UX containment, global handler for alerting).

Suspense is the loading state half: throws a Promise while pending; the nearest renders the fallback and retries on resolution. Nest error boundary outside, Suspense inside, this ordering matters: an outer Suspense would let a later render error also pass through Suspense's non catching machinery before reaching the boundary, whereas outer boundary/inner Suspense correctly routes suspensions to the fallback and post load errors to the boundary. Boundaries can be reset (change key, or a resetErrorBoundary/"Try again" button) so a recovered remote doesn't strand users on a stale fallback until a hard refresh.

Distinguish four failure layers, each meriting a different alert/owner: (1) remoteEntry fetch failed, remote unreachable, broadest impact; (2) chunk fetch failed (404), usually stale entry vs fresh chunk deploy timing, an ops problem; (3) module threw on evaluation, a remote side code bug; (4) version negotiation failed/degraded, a shared dependency governance problem, and the hardest to detect because it may not throw at all, just misbehave. Lumping these into one "remote failed" bucket loses actionable routing signal.

Fallback craft is a UX/product decision, not just error handling: a blank div is the worst option (communicates nothing); "this section is temporarily unavailable" is the acceptable minimum; a cached previous version (via service worker or stable fallback bundle) is the ideal degraded but functional option; a feature flag hiding the region entirely suits known unstable remotes, with the risk that "hidden" gets mistaken for "deleted" if unmonitored.

Prove it: Wrap a federated remote in a loading state plus an error boundary with a real fallback, and produce a table mapping each of the four failure layers to what the user sees and what gets alerted.

Level 7, Advanced Failure modes of a distributed system in the browser.

Capability: Reason about federation as a distributed system with independently deployed nodes over the public internet, and enumerate its failure catalog with tell/blast radius/mitigation per mode.

Concept cluster: the six canonical failure modes (remote down, breaking contract, shared version drift, stale entry vs fresh chunks, CORS, vanished hashed chunk), deploy skew as the steady state, local dev blindness.

Teaching

The reframe: federation's nodes are independently deployable artifacts on different origins, on different teams' schedules, over the open, unreliable internet, every classic distributed systems failure mode applies, it's just invisible in local dev where every remote is on the same version on the same machine.

1. Remote down / remoteEntry 404. Tell: remoteEntry request 4xx/5xx/timeout, followed by a chunk load error or the error boundary catching it. Blast radius: everything needing that remote, could be one widget or the whole shell. Mitigation: error boundaries + fallbacks (rung 6) as baseline; synthetic monitoring/health checks pinging the remoteEntry URL like any API endpoint; optionally a cached fallback remoteEntry for critical remotes.

2. Breaking contract change. A remote renames a prop, changes a return shape, removes a method, its own CI passes, the host's code (unchanged) calls the old contract at runtime. Tell: either a hard JS error (caught by the boundary) or, worse, a silent wrong render, the UI displays but shows wrong/missing data, passing visual inspection. Blast radius scales with how widely that specific exposed module is used, not the whole remote. Mitigation: version the exposed surface ( alongside during a migration window, exactly like a public npm package); add contract tests in host CI that assert the remote's actual interface shape; type sharing (rung 8) turns this into a compile time check instead of a runtime surprise.

3. Shared version drift. Team B bumps React from 18.2 to 18.3 (fine, minor) or 19 (breaking dispatcher internals) with a lenient. Negotiation either resolves oddly or two dispatchers end up active. Tell: for major drift; subtle behavioral differences (context not propagating, effect timing) for drift that didn't trigger a hard negotiation failure. Blast radius is proportional to how stateful the drifted dep is, React drift can break the whole page; a utility's drift might just miscalculate quietly. Mitigation: govern shared ranges as coordinated platform policy, not each team's independent call; be honest and specific in requiredVersion (don't use ); treat major version bumps of framework runtimes as coordinated deploys.

4. Stale remoteEntry vs. fresh chunks. A CDN serves a cached old entry pointing at chunk filenames the newest deploy has already rotated away (content addressed hashes changed). Tell: a chunk 404 (not the entry itself, the entry fetch succeeds). Mitigation, the clean principled fix: content addressed chunks get long lived immutable cache headers  and are never deleted; the mutable remoteEntry gets short/no cache headers ( or ) so it's always fresh. The invariant: an entry and the chunks it references must stay contemporaneous, keep old chunks around indefinitely (or at least past your cache TTL for the entry).

5. CORS blocks the cross origin fetch. Every production remote fetch is cross origin; if the remote server's doesn't include the host's origin, the browser blocks the response before any JS can see it, not catchable by application code. Tell: an explicit CORS error in console, distinct from a network failure. Blast radius: complete, the remote is entirely unavailable. Mitigation: explicit origin allowlisting (not just wildcard for credentialed assets), validated in every environment (staging misconfiguration is the classic miss), applied to both the entry file and every chunk it references.

6. Vanished hashed chunk on a non immutable deploy. A close sibling of number 4 but with a different root cause: the deploy pipeline actively deletes/overwrites old chunk files (e.g., syncing to the same S3 prefix and pruning). An in flight session that fetched the current entry seconds before the new deploy tries to load a chunk that's now gone. Tell: identical symptom to number 4 (chunk 404) but the entry is fresh, not stale, diagnose by whether the 404'd filename matches the current entry's references. Mitigation: immutable deploys, never delete a build artifact until no client could plausibly still be referencing it (retain for at least the longest realistic session duration).

The core insight: all six require deploy skew, host and remote on different versions simultaneously, and deploy skew is not an edge case in multi team independent deployment, it is the steady state. Local tests only ever cover the single point in that space where everything is current and identical. You must deliberately reproduce skew: build the host against a prior remote build, force a major shared version mismatch, delete a chunk file, serve from a different unconfigured origin, and confirm graceful degradation, not just happy path success.

Prove it: Produce a failure mode catalog covering at least six modes, each with tell/blast radius/mitigation, plus a written recipe for reproducing deploy skew locally (e.g., build remote v1 and v2, serve v1, break it, switch to v2 without updating the host, observe).

Level 8, Advanced Types, observability, and sourcemaps across the boundary.

Capability: Make the boundary maintainable, distribute real TypeScript types for what a remote exposes, and ensure every federated error reports which remote, which version, and a readable stack.

Concept cluster: the type gap (any by default), two type distribution strategies (npm package vs. MF2 automated generation), types as contract discipline, the observability gap, sourcemaps across the boundary (public vs. private), error attribution/provenance, the operational standard.

Teaching

A federated import like is resolved at runtime; the bundler has no access to the remote's source at build time, so the import types as any unless you do something explicit. That means: prop changes are never checked (remove a required prop, host compiles clean, breaks in production); return type drift goes undetected; autocomplete is gone. This is not cosmetic, it's the mechanism by which breaking contract changes (rung 7, failure mode 2) go undetected until runtime.

Two distribution strategies, not mutually exclusive. Manual npm package: the remote team publishes a only package (e.g. ); the host adds a block (in a the host's tsconfig includes) that imports the published types. Works with any bundler/MF version, but is manual, if the types package isn't republished when the remote changes, the host compiles clean against stale types with no warning. MF2 automated type generation: the remote emits via a build time plugin and the host side plugin fetches them automatically, keeping sync automatic at the cost of tooling complexity; the exact plugin APIs are still evolving, so verify current docs rather than assuming a fixed shape. Many teams start manual and graduate to automated as remote count grows.

The core discipline: the type crossing the boundary is the contract, with the same versioning rigor as the runtime API. Removing a prop, making an optional prop required, narrowing a type, breaking changes, semver major. Adding an optional prop, widening a type (documented), non breaking, semver minor. A type that silently widens or a prop that silently disappears produces zero build error on a consumer with stale types and a runtime error at an arbitrary point later, potentially hours or days after deploy in low traffic paths.

The observability gap is separate and equally necessary: type safety protects build time; sourcemaps and attribution protect runtime. Without deliberate work, a federated error's stack trace is minified frames from an unknown origin with no indication which remote or version produced it, "the serial number has been filed off." Two sourcemap serving patterns: serve files publicly alongside chunks (no extra step, but exposes original source/comments/logic to anyone who fetches them, evaluate your threat model); or upload sourcemaps privately to your monitoring service (Sentry/Datadog/etc.) keyed to a release identifier, omitting the public sourceMappingURL reference, requires each remote team to run their own upload step in CI against the same monitoring org as the host.

Error attribution is distinct from sourcemaps: it's tagging every error event with provenance (remote name, version, build ID) so it routes to the right team and correlates with the right deploy. The mechanism, illustratively (exact hook names vary by MF2 version, verify current docs): MF2 runtime plugin lifecycle hooks fire when a remote loads/fails, and that's the insertion point to call monitoring.setTag/setContext with the remote's identity. Embed REMOTE NAME / REMOTE VERSION / REMOTE BUILD ID into the remote's build (e.g. via DefinePlugin) and optionally expose them as a lightweight remoteMeta module the host reads at load time.

The standard to hold: no federated error should ever reach a team without naming which remote, which version, and which line (via sourcemaps). Falling short of any one of those three is a debugging liability that compounds with every additional remote and team.

Prove it: Set up type sharing for one exposed module so the host gets real (non any) types, and wire error attribution so a thrown error from that remote reports the remote name, version, and a readable sourcemapped stack.

Level 9, Expert Deployment topology, independent deploys, and SSR.

Capability: Design where remotes' artifacts live, how the host discovers URLs per environment, how one remote deploys and rolls back alone, and, at the hardest end, how federation works under SSR.

Concept cluster: artifact anatomy (entry vs. chunks), three URL discovery strategies, the independent deploy sequence, single remote rollback, remote entry cache strategy tradeoffs (mutable fixed URL vs. versioned immutable), independent deployability requiring contract discipline, dual share scope (SSR), streaming/hydration hazard, MF2 runtime/manifest/runtime plugins.

Teaching

Every remote produces two artifact categories: the remoteEntry (small, mutable, fixed URL bootstrap, "the shop's door, stable address") and content addressed chunks (immutable, hash named, cacheable forever because a given hash always means the same bytes). This pairing, mutable entry, immutable chunks, is the dominant production pattern, and getting the cache headers right on each is where a large fraction of federated production incidents originate: (or a very short ) on the entry so every load hits the origin for freshness; on chunks so they never need revalidation.

Three URL discovery strategies, worst to best for independent deployability: (1) build time env var injection, simple but requires a host rebuild every time a remote URL changes, defeating the point; (2) runtime config fetch, the host shell fetches before any federated import, feeding the result into registerRemotes or the manual wiring; this is the pattern that genuinely unlocks independent deployability, because a remote team updates the registry, not the host; (3) the MF2 manifest, a richer structured JSON descriptor (beyond the bare executable remoteEntry.js) carrying exposed module metadata, version info, and build provenance, letting the host make informed compatibility decisions before paying the cost of loading code (exact schema evolves with MF2 versions, stay qualitative, verify current docs).

The independent deploy sequence: remote team merges becomes CI builds new hashed chunks + rewritten entry becomes chunks upload first (safe any time, content addressed, old consumers still resolve old hashes correctly) becomes the new entry uploads last, overwriting the old at its fixed URL (this is the atomic hand off moment) becomes optionally the manifest registry is updated becomes the host picks up the new remote on next load, with no host rebuild, no host deploy, no coordination meeting. Rollback is the mirror: re upload the previous entry (never delete old chunks, this is why), update the registry pointer back, verify, again with zero host involvement.

The alternative entry strategy, versioned immutable entries (remoteEntry.v42.js), trades the cache header dance for a coordination requirement: something (the manifest registry) must now tell the host which version string to request. More infrastructure, cleaner cache semantics; the right call scales with traffic and deploy frequency.

Crucially: independent deployability is an infrastructure property enabled by contract discipline, not a technical property alone. A remote can deploy alone at the artifact level while still breaking the host at the contract level if its exposed interface changed without coordination (rungs 7, 8 apply here directly). "Independent deploy" without versioned, type checked contracts is a misleading claim.

SSR raises the bar sharply. Federating on the server means the Node.js process negotiates its own share scope, separate from the browser's, the dual share scope problem. If the server settles on React 18.2 and the browser's negotiation lands on 18.3 (say, because a remote's requiredVersion pulled it in), the HTML the server rendered and the tree the browser wants to hydrate are built against different instances, hydration mismatch. Streaming SSR compounds this: if a remote deploys mid stream, the server may have started emitting HTML built against version N while the browser, loading moments later, resolves version N+1, a real, deploy frequency correlated hazard, not a theoretical one. Mitigations: pin the server to a specific remote version at process startup (not re resolved per request) via the manifest registry; use MF2 runtime plugins to lock the server side resolution independent of what the live CDN currently serves; accept a deliberate freshness for consistency tradeoff, the server holds its pin until its next restart.

MF2 runtime plugins are the extensibility layer for all of this: hooks around remote loading lifecycle that can override a remote's URL per environment, inject auth headers on remote fetches, instrument every load for tracing/attribution, or refuse a load whose manifest doesn't match an expected contract version. Exact hook names and signatures evolve with MF2 releases, treat any specific API shown as illustrative of the capability class, and check current docs before shipping.

Prove it: Write a deployment topology design covering artifact hosting, per environment URL discovery, the remote entry/cache strategy, the independent deploy and single remote rollback flow, and either an SSR share scope plan or a runtime plugin overriding remote URLs per environment.

Level 10, Master Architect Level Judgment: When Federation Is NOT Worth It.

Capability: Decide whether to use federation at all, and defend that decision, including against people who want it for the wrong reasons.

Concept cluster: the five item tax, the one thing it buys, the honest default (modular monolith / build time composition), alternatives compared on three axes (integration cost, runtime risk, deploy independence), trigger conditions, Conway's Law, unwind signals, governance, adoption/migration sequencing.

Teaching

Federation is a distributed systems tax with five concrete line items: shared dependency coordination across teams (a React major version bump is now a multi team negotiation, not a package.json bump); integration testing against deploy skew (the code tested in CI is never quite the code running in production, because skew is the steady state, rung 7); observability plumbing for attribution (rung 8's work doesn't build itself); version negotiation subtlety (an engineer who doesn't fully grasp singleton/strictVersion/eager semantics writes configs that work locally and break in prod); and the standing cost of a multi team contract (every exposed module needs deprecation cycles and cross team communication forever, not just at launch).

What that tax buys is exactly one thing: independent deployability across organizational boundaries, Team A ships their remote whenever they want, without coordinating a shared branch or release train with Team B. This is genuinely valuable when the org friction it replaces is real. It buys nothing if the teams already coordinate happily (e.g., in a monorepo), you'd be trading low friction coordination for a distributed systems tax with no payoff.

The honest default, absent a real trigger, is one of: a modular monolith (single deployable, disciplined internal module boundaries enforced by lint rules/Nx style project boundaries, you get organizational clarity without runtime cost; one compiler catches every broken contract; the main risk is Conway's Law eroding the discipline into a ball of mud) or build time composition via a shared component package (a monorepo publishing versioned internal packages consumed via normal imports, versioned contracts, independent schedules, zero runtime risk, but consuming a new version still requires the consumer's own build+deploy).

Compared on integration cost / runtime risk / deploy independence: build time package composition scores low medium / minimal / medium. Modular monolith scores lowest / near zero / zero (all ship together). Iframes score high / low for host but real UX cost / complete (genuine isolation, but postMessage coordination and UX coherence, focus, scroll, modals, are hard). Web components score medium / low if well encapsulated / medium (similar to npm package model; no "host fetches latest at runtime" behavior without extra infra). Module Federation scores high / highest / highest, the payoff is real but so is everything paid for it.

Trigger conditions, state these in writing before starting, and don't federate absent at least one: (1) multiple teams are genuinely blocked (not "sometimes inconvenient") on a shared deploy cadence; (2) product surfaces must version independently, a partner embedded checkout the partner can't redeploy, a widget marketplace with third party remotes; (3) acquired/legacy apps that can't feasibly be merged in reasonable time; (4) rare compliance/security isolation requirements (where an iframe might actually be the better fit).

Conway's Law is the load bearing check: the federation boundary must map to a real organizational boundary, separate deploy cadences, separate accountability, not a slide deck aspiration ("we might split teams someday"). If the same manager owns both sides, or the teams share a daily standup, the boundary isn't real enough to justify the cost, and the infrastructure becomes paperwork wrapped around continued tight coupling.

Unwind signals, watch for these even after a legitimate adoption: chronic version drift fire drills (a quarterly full week coordination scramble to align shared deps); integration bugs that only ever appear in production, correlating with deploy skew that CI never catches; a shared dependency upgrade that forces every team back into lockstep movement (the sharpest irony, the exact coupling federation was meant to remove has reappeared, with more infrastructure and more failure modes than before); or the organizational boundary that justified the remote has simply dissolved (teams merged, acquisition fully integrated) while the federation plumbing lingers, now paying cost for a reason that no longer exists.

Governance, if you do adopt: name an owner for shared version ranges (a platform team or steward, with a lightweight proposal process for range changes); version and deprecate exposed contracts like a public npm package (sunset dates, parallel old/new exposure during migration); build real deploy skew testing (a staging environment running actual deployed remotes plus synthetic monitoring, ideally contract tests run on every deploy of either party); and hold a regular (quarterly is reasonable) retrospective explicitly re asking whether the trigger conditions still hold and whether unwind signals are appearing.

Sequencing: adopt incrementally, start as a modular monolith with clean domain boundaries, and extract a domain into a remote only when a genuine new organizational boundary actually appears, validating governance with two parties before adding a third. To migrate off a premature or rotting federation: identify which remotes map to real boundaries and which don't, consolidate the lowest value ones first (fold exposed modules back into the host, convert dynamic imports to static, delete the remote build), and if all remotes go, delete the plugin config entirely. The consolidation work is bounded and survivable, the hardest part is usually the cultural sense of lost autonomy, not the engineering.

Prove it: Write and defend a decision dossier recommending for or against Module Federation for a realistic product, team topology, trigger condition check, three axis comparison against modular monolith and build time composition alternatives, explicit trigger conditions for adopting, and explicit unwind signals that would justify reversing course.

Glossary.

Async boundary, The point where JS execution must pause for a dynamically loaded chunk. Every federated import crosses one.

Bidirectional federation, Two apps each declaring the other as host and remote simultaneously; increases coupling and deploy ordering complexity.

Blast radius, Scope of user visible damage from a single failure; error boundaries scope it to the subtree they wrap.

Bootstrap split, Moving entry code into bootstrap.js, dynamically imported from a thin index.js, to create the async boundary lazy/eager sharing needs.

Breaking change, A modification to an exposed contract (prop, return shape, required version) that breaks existing consumers without their own code changing.

Build ID, Unique identifier (commit SHA, CI run ID) stamped into a build, used to correlate chunks/sourcemaps/remoteEntry with a specific deploy.

Build time composition, Assembling modules into one deployable at build time (the npm/monorepo alternative to federation); guarantees consistency, requires coordinated rebuilds.

Cache invalidation, Ensuring stale cached files get discarded; in federation, short TTL entries vs. forever cacheable content addressed chunks.

Chunk 404, A 404 on a JS chunk fetch, typically from stale entry/fresh chunk skew or a non immutable deploy deleting old artifacts.

Code splitting, Bundler technique of emitting on demand loadable chunks; federation's dynamic remote loading depends on it.

Container, The runtime object a remoteEntry instantiates; exposes init and get.

Content addressed chunk, A chunk filename containing a content hash; immutable, cacheable forever.

Contract versioning, Treating a remote's exposed API as versioned, with deprecation windows for breaking changes.

Conway's Law, Systems mirror the communication structure of the orgs that build them; federation boundaries should map to real team boundaries.

CORS, Browser mechanism blocking cross origin fetches without explicit; every production remote fetch is cross origin.

Cross origin fetch, A request from one origin to a different one; subject to CORS.

d.ts distribution, Generating/publishing TypeScript declarations for a remote's exposed modules so the host isn't stuck with any.

Deploy skew, Host and remote(s) running mismatched versions simultaneously; the steady state of independently deployed federation, not an edge case.

Dispatcher, React's internal module level object routing hook calls; two React instances means two dispatchers, breaking hooks.

Distributed system, Components in separate processes/machines communicating over a network; federation makes this true even within one browser tab.

Dual share scope, SSR's complication: server and browser each independently negotiate their own share scope, which must agree for hydration to succeed.

Dynamic remote, A remote whose URL is resolved at runtime, not baked into the build.

Eager sharing, Pulling a shared dep into the initial synchronous chunk; available immediately, larger initial bundle.

Error attribution, Tagging an error with the remote name/version/build that produced it.

Error boundary, A React component catching descendant render errors and showing a fallback instead of crashing the page.

Exposed contract / exposed module, The public API surface (and the specific module) a remote commits to via exposes.

exposes, The remote side config mapping public keys to internal module paths.

Failure layer, A distinct stage (entry fetch, chunk fetch, evaluation, version negotiation) at which a federated import can fail, each needing a distinct response.

Fallback, UI shown when a federated module fails or is loading; should be honest and, ideally, functional.

Feature flag, Runtime toggle; can also switch which remote version/URL loads.

Framework runtime, The core UI library (React etc.); always a stateful singleton candidate.

Global store, Client state container (Redux/Zustand/etc.); must be a singleton if shared across the boundary.

Governance, The org process for shared version ownership, contract versioning, and unwind criteria in a federated system.

Health check, Automated probe verifying a remoteEntry is reachable, catching outages before users do.

Host, The app that consumes remotes, owns the page, orchestrates loading.

Hydration / hydration mismatch, Browser attaching React to server rendered HTML; mismatches occur when server and client resolve different remote/dependency versions.

iframe, Isolated browsing context; strong isolation, no shared state, requires postMessage.

Immutable deploy, Never overwriting/deleting published artifacts; enables safe long lived chunk caching and safe rollback.

Import specifier, The string resolved at runtime by the federation runtime.

Independent deployability, Deploying one remote without coordinating with others; federation's central value proposition, also the source of deploy skew.

Initial chunk, What must load before first render; eager shared deps live here, lazy ones don't.

init sharing, Initializing the share scope and calling a remote container's init with it, before consuming any shared module.

Invalid hook call, React error from two React instances existing simultaneously; the signature symptom of missing/misconfigured singleton sharing.

Lazy sharing, Default sharing mode; dependency resolved behind the async boundary on first use.

loadRemote, MF2 runtime API loading a federated module by name, handling entry fetch/share scope init/resolution internally.

Manifest (MF2), A richer JSON descriptor (beyond bare remoteEntry.js) with exposed module metadata, versions, and build provenance.

MF2 runtime, The Module Federation 2.0 standalone runtime layer; loadRemote/registerRemotes/runtime plugins.

Mitigation, A concrete action reducing a failure mode's likelihood or blast radius.

Modular monolith, Single deployable, internally well separated; the correct default before team scale justifies federation.

Module Federation, The Webpack 5+ (and multi bundler) feature enabling runtime composed, independently deployed JS applications sharing dependencies.

ModuleFederationPlugin, The Webpack plugin implementing MF; accepts name, filename, exposes, remotes, shared.

Monorepo, A single repo housing multiple packages/apps; enables build time composition but not independent deployability by itself.

npm package, Versioned, build time frozen dependency; the simpler alternative to federation when independent runtime deployment isn't needed.

Provenance, Metadata tracing an artifact or error back to its originating remote/version/build.

Public API contract, The stable, versioned surface a remote promises to hosts; breaking it without a bump is the anti pattern.

React context, Provider/consumer mechanism requiring a single React instance to work across the boundary.

registerRemotes, MF2 API for adding remote entries (name+URL) to the runtime registry, usable any time before the corresponding load.

remoteEntry, The small bootstrap/manifest file a remote's build emits; fetched first by any consuming host.

remotes, The host side config mapping local aliases to remote entry locations.

requiredVersion, A semver range a consumer declares acceptable; used in negotiation against what's offered in the share scope.

Rspack, Rust based, Webpack compatible bundler with a matching Module Federation plugin, faster builds.

Runtime composition, Assembling an app from independently deployed pieces at page load time (vs. build time composition).

Runtime plugin (MF2), Hook based extensibility for the loading lifecycle: URL overrides, auth injection, attribution, monitoring.

Runtime resolution, Determining a module/dependency's version or location at execution time rather than build time.

semver range, Version constraint syntax  used in requiredVersion.

Server runtime, The Node/edge environment rendering SSR HTML; must also negotiate its own share scope.

shared, The config key declaring which deps are runtime negotiated singletons/ranges rather than independently bundled.

Share scope, The runtime registry (default ) where containers register and negotiate shared dependency versions.

Singleton; enforces exactly one instance of a dependency across the share scope regardless of who requested it.

Sourcemap, Maps minified code back to original source; each remote must serve/upload its own for readable stack traces.

SSR, Server side rendering; significantly harder with federation due to dual share scopes and hydration hazards.

Stale remoteEntry, A cached entry pointing to chunk filenames a newer deploy has already rotated away.

Static remote, A remote whose URL is fixed at the host's build time.

strictVersion, Config flag turning an unsatisfiable version requirement into a hard runtime error instead of a silent fallback.

Streaming, Sending SSR HTML incrementally; adds hydration mismatch risk if a remote deploys mid stream.

Styling runtime, CSS in JS libraries with global style registries; need singleton treatment like frameworks.

Suspense, React's mechanism for declaratively showing a fallback while an async (including federated) import resolves.

Synthetic monitoring, Scripted probes continuously exercising production endpoints (e.g., remoteEntry availability) ahead of user reports.

Team topology, How engineering teams are actually organized; the primary input to the federation adopt/don't adopt decision.

Tell, The observable symptom that identifies which specific failure mode is occurring.

Trigger condition, A concrete, pre agreed signal justifying federation adoption.

TTFB, Time to First Byte; federated remotes add to it, and dynamic remotes add a config fetch round trip on top.

Type sharing, Distributing a remote's files to hosts so federated imports are statically typed instead of any.

Unwind signal, A concrete, observable condition indicating a federated system should be consolidated back toward a monolith.

Version negotiation, The share scope's runtime process for resolving which version of a shared dependency all consumers will use.

Vite plugin, Community MF plugin adapting the federation model to Vite's dev server/Rollup production build.

Webpack 5, The bundler that introduced Module Federation as a first class, native feature.

webpack init sharing / webpack share scopes, Low level Webpack runtime globals for initializing and holding the share scope; the manual wiring primitives underneath dynamic remote loading.

Web component, Browser native encapsulated custom element; a framework agnostic alternative to federation for cross team sharing, lacking built in dependency sharing.


Part 5. Host And Remote Model.

L01: The Host and Remote Model.
Federation is runtime code loading, not iframes and not npm packages: a remote hands running code to a host over the network at the moment it is needed, and the host never rebuilds to receive it.

Tier: Beginner Lesson handle: A drawn host becomes remoteEntry becomes exposed module request sequence for a single federated component, labeling host, remote, container, and share scope.

Intuition.

Picture a food court.

The building itself, the atrium, the seating, the plumbing, the Wi Fi, is the host. It was constructed once, and it does not close or rebuild every time a vendor changes its menu. Each food stall is a remote: an independent business that leases space in the building, stocks its own ingredients, and decides what it serves. Crucially, a vendor can restock overnight, change the recipe, or swap out an entire menu item, and none of that requires the building to be demolished and poured again. The next morning, customers walk in, approach the stall, and get whatever the vendor is serving today.

Now compare this to two alternatives that sound similar but are fundamentally different.

An iframe is a sealed pop up shop rolled in on a truck. It has its own walls, its own climate control, its own cash register. You can see it inside the food court, but you cannot pass a tray of food through the wall, you have to shout through a narrow slot (the postMessage API). The isolation is real and intentional, but the cost is that you are managing two separate environments at once. The host and the iframe do not share the same air.

An npm package is food baked into the building's walls at construction time. The recipe for the burger is compiled into the concrete. If the vendor wants to change the bun, the entire building gets torn down, rebuilt, and reopened. There is no network involved at runtime, the decision about what code runs was made when the artifact was built, not when the user loaded the page.

Module Federation is the food court model. The building ships. The vendors update independently. At the moment a customer walks up to the stall, the vendor's current code is what executes, inside the building, using the building's tables and forks, sharing the same air. That shared air is the source of both the power and every later hazard.

What's Actually Happening.

The three roles.

Every Module Federation setup involves exactly three actors. Learn to name them precisely, because the vocabulary is used identically whether you are using Webpack 5, Rspack, the Vite plugin, or the Module Federation 2.0 runtime.

The host is the application that consumes federated code. It is the application the user navigates to, the one that owns the HTML document and the browser tab. The host does not know at build time what version of a remote it will load, it only knows the URL where the remote will publish itself and the name of the module it wants. The host's build artifact is frozen, but what runs inside it is not.

The remote is an application that exposes modules for others to consume. A remote has its own build pipeline, its own deployment cadence, its own repository if the team chooses. What makes it a remote is that its build emits a special file, the remoteEntry, and a set of chunks that can be fetched independently. A remote does not know who will consume it. It just publishes.

The share scope is the runtime registry that sits between host and remote once both are active in the browser. When each side declares that it wants to share a dependency (say, React), it registers its available version into the share scope. Before either side initializes its own copy, they negotiate: which version do we both agree on? The share scope is what prevents two copies of React from existing simultaneously and breaking hooks and context. It is not a concept you see in your source code directly, it is an internal runtime data structure that the federation plumbing maintains.

There is a fourth actor worth naming: the container. The container is what the remoteEntry instantiates. It is the programmatic interface exposed by the remote that the host calls into to ask for a specific module. The remoteEntry is the file; the container is the live object in memory.

The remoteEntry: a manifest and a doorway.

When you build a remote application with Module Federation, the build emits a file conventionally called remoteEntry.js. Do not confuse this with the application's main bundle. The remoteEntry is intentionally small. Its job is to declare three things: the remote's name, the list of modules it exposes (each under an import specifier like or ), and the dependencies it will attempt to share with whoever loads it.

Think of the remoteEntry as a shipping manifest on the outside of a warehouse. You do not need to open every crate to know what is inside, the manifest tells you the inventory. When the host fetches the remoteEntry, it is not loading the full remote application. It is loading just enough information to know what is available and to negotiate dependencies. The actual module code arrives in separate chunks only when the host actually requests a specific exposed module.

This two phase structure, manifest first, chunks on demand, is what makes Module Federation efficient. A host that imports ten remotes does not pay the full bandwidth cost of all ten up front. It pays for a small remoteEntry per remote, then only pulls the chunks for the modules it actually uses, when it uses them.

The request sequence, step by step.

Walk through what happens the first time a user loads a host application that consumes a federated component.

Step 1: Host initial load. The user navigates to the host. The browser loads the host's HTML, which kicks off the host's initial JavaScript. The host's own code and framework start up. At this point, the remote is completely uninvolved.

Step 2: Encounter the async boundary. At some point, whether through React's lazy, a dynamic import, or the federation runtime's own loading mechanism, the host code reaches a point where it wants a module from a remote. This is the async boundary. Execution cannot continue synchronously from here because the required code is not in the current bundle. It has to be fetched.

Step 3: Fetch the remoteEntry. The host makes a network request to the remote's remoteEntry URL. This URL was declared in the host's build configuration (for static remotes) or resolved at runtime from config or an API (for dynamic remotes, which you will study in rung 5). The remoteEntry file loads and executes, registering the container object into a known location.

Step 4: Initialize the share scope. Before the host can ask the container for anything, both sides need to negotiate shared dependencies. The host initializes the share scope, registering its own available versions of shared libraries, and then calls the container's init method, passing that scope. The container registers its own versions. The share scope is now populated, and version negotiation has occurred. Neither side has loaded a duplicate yet.

Step 5: Ask the container for an exposed key. The host calls into the container, requesting a specific exposed module by its import specifier, for example. The container examines its own manifest to find which chunk(s) contain that module. If those chunks are not yet loaded, it fetches them now.

Step 6: The module executes in the host's realm. The exposed module's code runs. It is not sandboxed. It has access to the same window, the same DOM, the same global store, the same shared library singletons that the host itself uses. The component renders. The user sees it.

From the user's perspective, this happens invisibly, usually behind a loading state while steps 3 through 5 complete, and then the content appears. From the system's perspective, two independently built and deployed artifacts have just collaborated at runtime, coordinated only by a URL and a shared vocabulary.

The six step request sequence: manifest first, chunks only once a specific module is asked for.

"In your house", no isolation boundary.

This is the most important conceptual point of rung 1, and it will echo through every advanced rung.

The remote code runs in the host's JavaScript realm. There is no wall. No separate global scope. No message passing interface like an iframe's postMessage. When the remote's React component calls useState, it is calling the same React dispatcher that the host's components are using, provided the share scope negotiation worked correctly and they ended up on the same singleton. When the remote mutates window.myStore, the host can see that mutation immediately, and vice versa.

This is the source of Module Federation's power. Remote components can participate in the host's context providers, read from the host's global state, and interact with the host's router as naturally as if they were compiled into the same bundle. The user cannot tell the difference.

This is also the source of every hazard you will study in rungs 3 through 7. Two copies of React in the same realm break hooks silently. A remote that writes to a global variable the host depends on causes strange action at a distance bugs. A remote that ships a breaking API change causes the host to fail in ways that look like host bugs. The boundary is a deployment boundary and a team boundary, but it is not a runtime isolation boundary.

Understand this early, hold onto it, and every later lesson will make more sense.

Build time vs runtime decision.

When you install React as an npm package and build your application, the version of React that ships is decided at build time. It is baked into the artifact. You can read the exact version by inspecting the bundle. It will not change between when you built it and when the user loads it six months later, unless you rebuild and redeploy.

Module Federation moves the decision to runtime. The host artifact does not contain the remote's code. It contains a URL. The code at that URL can change between page loads. If the remote team ships a new version of their ProductCard component at 2 AM, every user who loads the host after 2 AM gets the new version, without the host being rebuilt or redeployed.

This is the microservice model applied to frontend code. A backend microservice can be updated under its callers without redeploying those callers. Module Federation gives frontend teams the same capability. The host trusts that the remote will honor its published API contract. The remote can freely change its internals.

The implications are significant. Testing "it works" locally is no longer sufficient assurance that it will work tomorrow in production, because "it" includes code you did not build and do not control. The remote is a dependency with a network address instead of a version pin. This is simultaneously the entire value proposition and the entire operational burden of Module Federation.

This is a distributed system from the first line.

The moment you have two independently built artifacts that collaborate at runtime over a network, you have a distributed system, even if both artifacts are running in a single browser tab on a user's laptop.

Distributed systems have properties that in process systems do not. The network can be slow. The remote's server can be down. The remoteEntry can return a 200 status but contain malformed JavaScript. The host can have cached a remoteEntry from yesterday while the remote's actual chunks have been replaced by today's build, meaning the chunk URLs in the cached entry now 404. The remote can ship a version of a shared library that is incompatible with the host's version.

None of these failure modes exist in an npm based monolith. All of them are real and have happened in production Module Federation systems. Rungs 6 and 7 are dedicated to them. But you need to know from rung 1 that you are building a distributed system, so that you bring distributed systems thinking from the start rather than being surprised by it later.

The four tools in scope.

The host/remote vocabulary is consistent across the major Module Federation implementations. The concepts you are learning right now, host, remote, container, remoteEntry, share scope, exposes, remotes, are the same regardless of which tool you use.

Webpack 5 ModuleFederationPlugin is the original implementation, introduced with Webpack 5. It is a plugin you add to your webpack configuration. The mental model of the entire guide is rooted here.

Rspack is a Rust based Webpack compatible bundler. Its Module Federation support follows the same plugin API and the same conceptual model. Builds are significantly faster for large projects.

The Vite plugin (commonly or similar community implementations) brings Module Federation semantics to Vite builds. The configuration shape differs but the host/remote/share vocabulary is the same.

Module Federation 2.0 (MF2) is the next generation runtime developed by the Module Federation team. It extracts the runtime into a standalone package, adds first class dynamic remote loading via a loadRemote API, and introduces concepts like manifests and runtime plugins that you will study in depth at rung 9. The core vocabulary, host, remote, container, share scope, is identical.

When you read blog posts or documentation that use any of these tools, the conceptual framing is the same. The configuration syntax differs. The concepts do not.

The Workflow (copy this).

Use this four step workflow every time you encounter a Module Federation system you need to understand, debug, or design.

Step 1: Identify who is the host and who is the remote.

Ask: who owns the HTML document and the browser tab? That is the host. Ask: who emits a remoteEntry and publishes exposed modules? Those are the remotes. In bidirectional federation, where App A consumes from App B and App B also consumes from App A, each application is simultaneously a host and a remote. Name both roles explicitly. Ambiguity here causes communication failures and configuration bugs.

Step 2: Locate the remoteEntry URL.

Find where the host is told to look for each remote's remoteEntry. In a static remote, this is a string in the host's build configuration. In a dynamic remote, it is resolved at runtime from an environment variable, a config file fetched at startup, or an API call. Write down the full URL for each remote. This is the single most important operational fact about a federated system: where does the host think the remoteEntry lives, and does the remote actually publish it there?

Step 3: Trace the request sequence.

Starting from the host's initial page load, trace the path to the federated module: initial load becomes async boundary encountered becomes remoteEntry fetched becomes share scope initialized becomes exposed module requested becomes chunks fetched becomes module executes. Identify at which step each of the following questions gets answered: what is the remote's URL? what does the remote expose? what shared deps does the remote need? where is the actual component code?

Step 4: Sketch the realm boundary.

Draw a box labeled "JS Realm / browser tab." Put both the host's code and the remote's code inside it. Put the remoteEntry URL outside it, on a server. Draw arrows: host reaches out to fetch remoteEntry; container comes back in; container hands module code to host; module runs inside the realm box. This sketch is the artifact you produce in this lesson. It makes viscerally clear that there is no isolation once the remote code lands.

Produce the Artifact.

Below is the labeled sequence diagram you produce at rung 1. Draw or type this out for a concrete scenario, for example, a host shell application consuming a ProductCard component from a catalog remote.

When you produce your own version of this diagram, fill in:
The actual host application name
The actual remote application name
The actual remoteEntry URL (including environment, dev vs prod)
The actual exposed module key (the import specifier the host uses)
Any shared dependencies that will flow through the share scope

Keep this diagram somewhere visible when you are debugging. The question "which step failed?" maps directly to different classes of error.

Pitfalls.

Pitfall 1: Thinking it works like an iframe

The tell: a developer says "so the remote is sandboxed, right? It can't affect the host's state." They then spend three days debugging a global CSS leak or a corrupted shared store that they assumed was impossible.

Fix: internalize the realm boundary immediately. The remote code runs in the same JavaScript realm as the host. Same window. Same document. Same global variables. Same shared library instances (if sharing works correctly). Isolation is not a property of Module Federation, independence of build and deployment is the property. If you need true runtime isolation, you need an iframe or a web component with shadow DOM, and you give up seamless integration in exchange.

Pitfall 2: Treating it like a slightly more dynamic npm install

The tell: a developer pins the remoteEntry URL to a specific CDN path that contains a version hash and says "now it's locked, just like a package version." They have accidentally eliminated the main reason to use federation (independent deployability) while keeping all the operational complexity.

Fix: understand that the whole point of a remote URL is that the remote team controls what is at that URL. If you want a frozen dependency, use an npm package. If you want an independently deployable dependency, use federation and accept that the contract between host and remote is a living interface that requires coordination and, eventually, versioning strategy.

Pitfall 3: Assuming the remote version is frozen between page loads

The tell: a user reports a bug that the developer cannot reproduce. "Works on my machine" is technically true because the developer loaded the page before the remote team's 2 AM deploy. The user loaded it after.

Fix: federation remotes behave like microservices, they can be updated under you at any time. Your host's observable behavior is a function of the remote's current deployment, not the remote's state when you tested. Monitoring, error attribution, and explicit API contracts (covered in rungs 7 and 8) are the answers. At this rung, just know that "tested yesterday" is not the same as "will work tomorrow."

Pitfall 4: Ignoring that remote code runs with full access to host globals

The tell: a developer trusts a third party or partner remote implicitly and later discovers it is reading cookies, modifying a shared authentication store, or exfiltrating data to its own analytics endpoint.

Fix: federation is not a security boundary. Any code that runs in your realm has the access that your realm has. Treat remote code from vendors or partners with the same scrutiny you apply to any third party JavaScript. For internal teams in a trusted monorepo context, this is less urgent, but it should still inform your review process. Full ramifications live in the security chapters, but the core fact is established here.

Pitfall 5: Believing "it loaded locally" means it will load in production

The tell: local development runs both apps on localhost. The developer never configures CORS, never thinks about CDN cache headers, never tests with a real production network. The feature ships and the remoteEntry silently fails to load in prod because of CORS restrictions or because the CDN is serving a stale entry.

Fix: the remoteEntry fetch is a cross origin network request in every real deployment. Local development often masks this because both origin and remote are on localhost. The moment you deploy, you are dealing with a cross origin fetch, which means CORS headers on the remote's server, cache control strategy for the remoteEntry, and the possibility of network failure. Test against staging URLs that mirror your production topology, not just.

Pitfall 6: Conflating the remoteEntry file with the remote application bundle

The tell: a developer checks the remoteEntry file size and concludes "the remote is only 4 KB, so it's cheap to add." They do not realize that loading the actual exposed module later will pull significantly larger chunks.

Fix: the remoteEntry is a manifest. It is cheap to fetch because it contains no application logic. The cost is deferred to when specific modules are requested. This is generally good (you pay only for what you use) but it means the first render of a remote component may trigger a visible loading state while the actual chunk is fetched. Understanding the two phase structure, remoteEntry first, chunks on demand, lets you think clearly about loading performance and where to add suspense boundaries.

Terms Used.

Module Federation: A runtime code sharing mechanism, pioneered in Webpack 5, that allows separately built and deployed JavaScript applications to share modules at runtime without redeployment of consuming applications.

host: The application that consumes modules from one or more remotes. The host owns the HTML document and the user's browser tab. It fetches remoteEntry files and calls into containers to obtain exposed modules.

remote: An application that exposes modules for consumption by hosts. A remote builds and deploys independently. Its build emits a remoteEntry and one or more chunks containing the exposed modules.

container: The live in memory object that a remoteEntry file creates when it executes. The container exposes an interface the host calls to request a specific module. The remoteEntry is the file; the container is the runtime object.

remoteEntry: The small manifest/bootstrap file emitted by a remote's build. It declares the remote's name, its exposed modules, and its shared dependencies. The host fetches this file first, before requesting any actual module code.

exposes: The configuration key in a remote's Module Federation setup that declares which of its modules are available for host consumption, each under an import specifier.

remotes: The configuration key in a host's Module Federation setup that declares which remote applications it may consume and where their remoteEntry files are located.

share scope: A runtime data structure maintained by the Module Federation runtime in which both host and remotes register their available versions of shared dependencies. Version negotiation occurs here before any shared module is initialized.

shared: The configuration key in both host and remote that declares which dependencies should be shared through the share scope rather than bundled separately by each party.

async boundary: The point in code where execution must pause to wait for a dynamically fetched module. In Module Federation, every remote module import crosses an async boundary because the code is not in the current bundle.

runtime composition: Assembling an application from independently deployed modules at the moment the application runs in the browser, as opposed to build time composition where all modules are bundled together before deployment.

build time composition: The traditional approach of bundling all dependencies into a single artifact at build time. npm packages are the canonical example. The composition decision is frozen when the build completes.

independent deployability: The property of a Module Federation remote that allows it to be updated and redeployed without requiring the host or other remotes to rebuild or redeploy.

distributed system: A system in which multiple independently deployed components collaborate over a network. Module Federation creates a distributed system even within a single browser tab: the host and remote(s) are independently built, independently deployed, and communicate over the network (to fetch the remoteEntry and chunks).

import specifier: The string key used in a remote's exposes configuration and in the host's dynamic import to identify a specific exposed module, for example.

ModuleFederationPlugin: The Webpack 5 plugin that implements Module Federation. Configuring it on the remote side causes the build to emit a remoteEntry; configuring it on the host side enables consumption of remotes.

Webpack 5: The version of Webpack that introduced native Module Federation support via the ModuleFederationPlugin.

Rspack: A Rust based Webpack compatible bundler that supports Module Federation with the same conceptual model and similar configuration API, offering faster build times.

Vite plugin: A community implementation of Module Federation semantics for Vite based projects. The host/remote vocabulary is the same; the configuration syntax differs from the Webpack plugin.

Module Federation 2.0: A next generation evolution of Module Federation that extracts the runtime into a standalone package, adds first class dynamic remote loading, and introduces manifest and runtime plugin primitives.

npm package: A dependency distributed through the npm registry and frozen into a build artifact at build time. Contrasted with a federation remote, which is resolved and loaded at runtime.

iframe: An HTML element that embeds a separate browsing context with its own JS realm, document, and global scope. Communication requires postMessage. Contrasted with Module Federation, where remote code runs in the host's realm with no isolation boundary.

JS realm: The JavaScript execution environment within a browser tab, the single shared global scope, window object, and DOM that all scripts in that tab operate within. Module Federation remotes execute in the host's realm.

cross origin fetch: A network request from one origin (host) to a different origin (remote server), which is subject to CORS restrictions. Every production remoteEntry fetch is a cross origin fetch.

CORS: Cross Origin Resource Sharing. A browser security mechanism that restricts cross origin network requests. The remote's server must send appropriate CORS headers for the host to be able to fetch the remoteEntry and chunks.

Going Deeper.

Read:
The official Webpack Module Federation documentation covers the ModuleFederationPlugin configuration shape, you will configure exposes, remotes, and shared in rung 2.
The Module Federation 2.0 documentation (module federation.io) explains how the concepts from this lesson map to the MF2 runtime API, including loadRemote and registerRemotes.
Zack Jackson's original writing on Module Federation provides historical context for why it was designed the way it was, understanding the design intent makes the constraints feel intentional rather than arbitrary.

Practice:
Take any simple two app setup and draw the sequence diagram from this lesson before touching any code. Predict which step will produce a network request. Then use your browser's Network tab to verify.
Deliberately break the remoteEntry URL and observe what error the host produces. Map it back to step 3 of the sequence. Then restore it. Now break just one exposed module key in the remote's config. Observe what error appears. Map it to step 5.

Bridge to rung 2:
Rung 2 is where the food court analogy gets specific: you will learn to write the actual exposes and remotes configuration that tells the remote what to publish and tells the host where to find it. The concepts from this lesson, remoteEntry as manifest, container as runtime object, async boundary as the gap between them, become concrete configuration once you see exactly how exposes drives what gets listed in the remoteEntry and how remotes tells the host which URL to fetch. Every concept in rung 1 maps to a specific key in the plugin configuration.


Part 6. Exposes And Remotes Config.

L02: Configuring exposes and remotes.
The two sided handshake: The remote declares what it sells and posts a public menu; the host writes down the vendor's address and orders from it at runtime.

Tier: Beginner Lesson handle: A minimal host+remote where the host renders a component the remote exposes, with name, exposes, and remotes configured and the cross boundary import working.

Intuition.

Picture a food hall market. Each vendor stall is a remote. Every morning the vendor writes up a chalkboard menu, today we have tacos, guacamole, and horchata. That chalkboard is the exposes map: a small, intentional list of things the vendor is willing to sell to anyone who walks up. The vendor also picks a stall name, "Taqueria El Sol", and nails a sign above the counter. That name is their name field. The chalkboard plus the sign together are the remoteEntry: a compact contract file the market building posts at a known address so shoppers can look it up.

Now imagine you are the market director, the host application. You keep an address book. It says: "Taqueria El Sol is at stall 7, booth B." That address book is the remotes map. When a shopper (a component in your app) wants tacos, they do not walk the entire market guessing. They look up "Taqueria El Sol / tacos" in the directory, find stall 7, and walk there. If the vendor hasn't opened yet they wait outside the door, that waiting is the async boundary. The shopper never assumes the tacos are already in their pocket before they even leave the house; that would be a synchronous import, and it would fail.

The market analogy carries the whole rung. The remote side is the vendor writing a menu and posting a sign. The host side is the director keeping an address book. The remoteEntry is the menu file pinned at a fixed URL. The async boundary is the act of walking to the stall rather than teleporting. Everything else in this lesson is a detail of how those four pieces fit together.

What's actually happening.

The remote side: name, exposes, and the emitted entry.

When you configure Module Federation on the remote application, you provide at minimum two things: a name and an exposes map.

name is the container's identity, a plain string that becomes the JavaScript variable name under which the container registers itself in the page. It is how the host will refer to this remote inside import specifiers. If two remotes end up on the same page with the same name, you get a collision. Pick names that are unique within your deployment topology and stable across releases; renaming a container later is a breaking change for every host that references it.

exposes is a map from public key to internal module path. The keys are the names consumers use when importing, think of them as the items on the menu. The values are the actual file paths inside the remote's source tree. For example, if the remote exposes pointing at, a host can import and receive that component. The public key is a public API contract. The internal path is an implementation detail that can move freely without breaking consumers, as long as the key stays the same.

When the remote builds, the bundler does two things. First it code splits: every exposed module and its dependency tree become one or more chunks that can be fetched independently. Second it emits a remoteEntry, a small manifest plus bootstrap file at a predictable path (typically something like remoteEntry.js). The remoteEntry contains the container's name, a registry of what it exposes, and the glue code that initializes the share scope and hands off chunks on demand. This file is the entire public contract of the remote. Without it the host cannot reach anything.

One important detail: the remoteEntry is the only file the host needs to know about up front. The actual component chunks are fetched lazily, only when a consumer asks for a specific exposed module. This is what keeps the initial load lean.

The host side: remotes and the import specifier.

The host configuration is the mirror image. You provide a remotes map: each entry says "I know a container called X, and it lives at this URL." The local alias you give (the left hand side of the map entry) does not have to match the container's name, though keeping them consistent is good practice and avoids confusion. The right hand side tells the bundler where to fetch the remoteEntry at runtime.

At build time the bundler sees any import whose specifier starts with a registered remote alias, like, and recognizes it cannot be resolved locally. It emits a placeholder that says "at runtime, initialize the container at the configured URL, look up in its registry, and load the resulting chunk." The actual module is never bundled into the host artifact. This is the core of runtime composition: the host ships without the remote's code, and the two meet only when the page loads.

The async boundary.

Because the remote module is a network fetch away, it cannot be imported synchronously. The JavaScript module graph is resolved eagerly and synchronously at parse time; a federated module breaks that assumption. If you write a top level in a file that is itself part of the synchronous initial chunk, the bundler either throws or silently produces broken output depending on the toolchain.

The correct pattern is a dynamic import behind an async boundary. In React the canonical form is:

React.lazy expects a function that returns a Promise resolving to a module with a default export. is exactly that. Wrap the usage in with a fallback, and React handles the loading state gracefully. (Rung 6 covers adding an error boundary around this, you should always have one, because a network fetch can fail, but that detail belongs to an intermediate rung.)

The async boundary is not a React specific concept. Any framework or vanilla JS code can consume a federated module, you just need to await the dynamic import before you touch the export. React's lazy is a convenience wrapper, not a requirement.

Tooling parity and differences.

The vocabulary, name, exposes, remotes, shared, originated in the Webpack 5 ModuleFederationPlugin, which is the reference implementation. If you learn the mental model here, it transfers across the ecosystem.

Webpack 5 is where the pattern was designed. Configuration lives in webpack.config.js, and the plugin is imported from webpack. The dev server serves the remoteEntry over its own port, so local development typically runs the remote on one port and the host on another.

Rspack offers a compatible ModuleFederationPlugin that accepts largely the same configuration shape. Rspack's stated goal is drop in compatibility at much faster build speeds due to its Rust based architecture. Practically this means a team migrating from Webpack 5 to Rspack can keep their federation config nearly unchanged. Where behavior differs it tends to be in edge cases around eager sharing and dev server HMR, not in the core name/exposes/remotes model.

Vite does not support Module Federation natively because its development model (native ES modules served unbundled) is architecturally different from Webpack's bundled output. The community plugin (and its successors) adapts the federation model to Vite's dev server and Rollup based production build. The same conceptual keys, name, exposes, remotes, appear in the plugin config, but there are known limitations around dev server HMR behavior and certain sharing edge cases. In production the output is standard bundled code and the model behaves consistently.

Module Federation 2.0 (MF2) is a runtime layer that sits on top of whichever bundler you are using. It adds a JavaScript runtime  that you can call directly for dynamic remote loading, a manifest format, and runtime plugins. For this rung, static configuration with known remote URLs, you do not need to reach for MF2 directly. It becomes important at rung 5 when remote URLs are not known at build time.

The key point: name, exposes, and remotes mean the same thing everywhere. The configuration syntax and file location differ, but the mental model does not. Learn the model, then look up the exact syntax for your toolchain.

API design: what to expose.

Every key in exposes is a public API contract. Once consumers are importing, changing or removing that key is a breaking change for those consumers. This makes the design of your exposes map an architectural decision, not just a config detail.

Too granular: Exposing every small utility, every icon, every sub component creates a chatty surface. Hosts end up with many individual imports, tightly coupled to the remote's internal module structure. A refactor inside the remote, splitting a file, renaming an internal helper, can ripple into the exposed keys. You also make it easy for hosts to reach in and grab things that were never meant to be part of the contract.

Too coarse: Exposing one giant entry point that re exports everything forces consumers to take a large bundle even if they only need one small piece. It also makes tree shaking across the boundary harder.

A practical middle ground: Expose at the feature or route level. A remote that owns the "checkout" feature might expose (a full route component), (a widget another team uses in a sidebar), and (a hook the header needs for a badge). Three stable, intentional exports with clear ownership. Internals, helper utilities, sub components, data fetching logic, stay private and can evolve freely.

Think about it the same way you think about designing an npm package's public exports. The discipline is identical: minimize the surface, make it stable, and version breaking changes.

The workflow (copy this).

Work through this sequence every time you wire up a new host remote pair. The steps are the same regardless of bundler.

Step 1, Scaffold the remote project.
Create or designate a separate application as the remote. It needs its own build configuration. Give it a meaningful name in the Module Federation config. At this stage, exposes can be empty.

Step 2, Write the component or module you want to expose.
Create (or whatever you are exposing). Keep it simple for the first run, a component that renders a clearly identifiable string makes it obvious when federation is working.

Step 3, Add the component to exposes.
In the remote's Module Federation config, add an entry like. The key starts with by convention. The value is the module path relative to the project root (without the file extension, or with, both work in most bundlers).

Step 4, Build the remote and verify the remoteEntry is emitted.
Run the remote's build. Look in the output directory for remoteEntry.js (or the filename you configured). Open it, it should be a small file with the container's name as a recognizable string and references to the exposed module's chunk. If the file is missing, check the plugin configuration.

Step 5, Serve the remote's output.
The remoteEntry must be reachable over HTTP from wherever the host runs. In local development this typically means running the remote's dev server on a dedicated port. Note the full URL to remoteEntry.js, you will need it in the host config.

Step 6, Scaffold the host project.
The host is a separate application. It needs its own Module Federation config.

Step 7, Add the remote to the host's remotes map.
In the host's Module Federation config, declare the remote. The local alias (left hand side) should match what you will use in import specifiers. The right hand side is the name of the remote container concatenated with and the URL to its remoteEntry. For example.

Step 8, Import the exposed module in the host.
In a host component, write:

Wrap the usage in.

Step 9, Run both apps and verify in the browser.
Start the remote dev server, then the host dev server. Open the host in a browser. Open the Network tab. You should see a request to the remote's remoteEntry.js, followed by a request for the component chunk. The remote component should render inside the host page.

Step 10, Break one thing intentionally to build intuition.
Typo the entry URL. See the network request fail and the Suspense fallback appear (or an error if you have no error boundary). Restore the URL. Then change the name in the remote config without updating the host's remotes entry and observe the failure mode. Understanding the failure modes now, in a minimal setup, pays dividends when debugging production issues later.

Produce the artifact.

Below is a minimal, bundler agnostic config skeleton. The field names are drawn from the Module Federation vocabulary shared across Webpack 5, Rspack, and the community Vite plugin. Real projects add shared (covered in rung 3) and other fields; this is deliberately minimal.

Checklist before calling it done:
Remote name is set and matches the containerName in the host's remotes value (the part before the )
Every exposes key starts with
Every exposes value is a valid path to a real file in the remote's source tree
The remote has been built and remoteEntry.js exists in the output directory
The remoteEntry.js is being served over HTTP (not just sitting on disk)
The host's remotes entry URL points to the correct live remoteEntry.js
The host's import specifier uses the local alias (buttonRemote), a, and the exposed key without the leading (Button)
The federated import is wrapped in or an equivalent async boundary, never a static top level import
The React.lazy usage is wrapped in with a fallback

Pitfalls.

Pitfall 1: Synchronous import of a federated module

The tell: You write as a static top level import in a file that is part of the initial synchronous chunk. The app either throws a runtime error about the container not being initialized, produces a blank module, or silently renders nothing, depending on the bundler and the timing of container initialization.

Fix: Every federated import must go through an async boundary. Use, or await the dynamic import in an async function before using the export. If you have a file full of static federated imports that all need to become dynamic, the common pattern is to create a bootstrap.js that does the real work and is itself dynamically imported from a thin index.js entry point. This is the "bootstrap split" pattern, it comes up more explicitly in rung 4, but the rule applies here: async, always.

Pitfall 2: Mismatched name between remote config and host remotes entry

The tell: The host's remotes entry looks like. At runtime the host fetches the remoteEntry, tries to initialize the container using the name it expects, and finds a container that registered itself under a different name. You get a runtime error along the lines of "container is not defined" or "cannot read properties of undefined" when the import resolves.

Fix: The string before the in the host's remotes value must exactly match the name field in the remote's Module Federation config. They are case sensitive. The local alias (the key on the left of the host's remotes map) can differ from both, it is just the name you use inside your import specifiers, but keeping all three consistent  is the least confusing convention.

Pitfall 3: Wrong or stale entry URL

The tell: You see a network request to the remoteEntry.js URL return a 404 or a CORS error. The Suspense fallback renders indefinitely, or the error boundary (if you have one) catches a network failure. Sometimes it is a port number that changed, a typo in the path, or a production URL that was not updated when the remote moved.

Fix: Before debugging anything else, open the browser's Network tab and find the request for remoteEntry.js. Confirm the URL is correct and the response is 200 with the expected content. In local development this usually means the remote dev server is not running, or is on a different port than the host config expects. In production it usually means the URL in the build config was not updated for the environment. The remoteEntry must be served over HTTP with appropriate CORS headers if the host is on a different origin, the browser will block a cross origin fetch without them.

Pitfall 4: Exposing internals you will regret as a public contract

The tell: The exposes map contains keys for low level utility functions, internal helper components, constants, or type definitions that felt convenient to share at the time. Six months later, consumers are importing and the remote team cannot refactor freely without breaking those consumers. You are now maintaining an accidental public API.

Fix: Before adding a key to exposes, ask: "Am I prepared to treat this as a stable public API and communicate breaking changes to all consumers?" If the answer is no, do not expose it. Expose at the level of features, not internals. A route component, a self contained widget, or a clearly defined hook are good candidates. A barrel file that re exports twenty internal modules is not. Less surface area is almost always better. You can always expose more later; unexposing something requires coordinating with every consumer.

Pitfall 5: The remoteEntry exists but is not being served

The tell: You built the remote. remoteEntry.js is sitting in the dist folder on disk. The host config points at a URL for it. The host renders a network error because the file is never actually accessible over HTTP. This is especially common when someone builds the remote for the first time and forgets to start the server or deploy the output.

Fix: A built artifact on disk is not the same as a served artifact. The remoteEntry must be reachable over HTTP from the host's runtime environment. In local development, run the remote's dev server (not just build). In CI/CD, ensure the remote's output is deployed to its hosting location before the host is built or before the host's dev environment starts. If you are using the dev server and it does not serve the built remoteEntry (some Vite configurations skip this), check the plugin docs for how to enable it.

Pitfall 6: Forgetting that the exposed key's leading is dropped in the import specifier

The tell: You define the exposed key as in the remote config. In the host you write, which either fails to resolve or resolves incorrectly.

Fix: When you write the import specifier in consuming code, drop the from the exposed key. The convention is, so in exposes becomes. The is an artifact of the config format (it scopes the key to the container's namespace); it is not part of the import path you write in application code. Every bundler in the ecosystem follows this convention consistently.

Terms used.

Module Federation: An architecture pattern and bundler feature that allows separately built and deployed JavaScript applications to share code at runtime by fetching modules from each other over the network.

host: The application that consumes exposed modules from one or more remotes. The host controls its own initial load and pulls in remote code on demand.

remote: An application that exposes one or more of its modules for other applications (hosts) to consume. A remote has its own build pipeline and deployment lifecycle.

container: The runtime object that Module Federation creates for a remote. The container manages the registry of exposed modules and mediates initialization of the share scope. The term is used interchangeably with "remote" in many contexts, but technically a "container" is the runtime artifact a remote builds.

remoteEntry: The small manifest and bootstrap file emitted by the remote's build. It contains the container's name, the registry of exposed modules, and the initialization logic. It is the only file the host needs to know about at configuration time; all other chunks are fetched lazily.

exposes: The configuration map on the remote side. Keys are public API names (prefixed with ); values are internal module paths. Only what is listed here is accessible to hosts.

remotes: The configuration map on the host side. Keys are local aliases used in import specifiers; values are strings of the form that tell the runtime where to fetch each container.

exposed module: A specific module made available through the exposes map. Synonymous with "exposed contract", it is the unit of the remote's public API.

import specifier: The string passed to import that identifies a federated module. Takes the form, e.g.

async boundary: The point in code where execution becomes asynchronous to accommodate a network fetch. Every federated import must be behind one. In React this is typically with.

runtime composition: Combining modules from separately built applications at runtime in the browser (or server), as opposed to build time composition where everything is bundled together before deployment.

ModuleFederationPlugin: The Webpack 5 plugin that implements Module Federation. The reference implementation from which other toolchain plugins take their vocabulary.

Rspack: A Rust based JavaScript bundler with a Webpack compatible plugin API, including a ModuleFederationPlugin that closely mirrors the Webpack 5 version.

Vite plugin: A community plugin that adapts Module Federation's vocabulary and behavior to Vite's dev server and Rollup based production build model.

Module Federation 2.0 (MF2): A runtime layer  that extends Module Federation with explicit JavaScript APIs for dynamic remote loading, a manifest format, and runtime plugins. Builds on top of Webpack/Rspack/Vite.

public API contract: The set of exposed keys a remote commits to keeping stable. Removing or renaming an exposed key is a breaking change for all consumers.

bootstrap split: The pattern of placing real application logic in a bootstrap.js file that is dynamically imported from a thin index.js, ensuring the initial synchronous chunk does not attempt to statically import federated modules.

code splitting: The bundler technique of dividing output into multiple chunks that can be loaded independently. Module Federation relies on code splitting to serve each exposed module as a separate chunk.

cross origin fetch: An HTTP request from one origin (domain + port) to another. Serving a remoteEntry from a different origin than the host requires proper CORS headers on the remote's server.

Going deeper.

This lesson covered the mechanical handshake: remote declares name + exposes, emits remoteEntry; host declares remotes, imports across the async boundary. That is enough to get two apps talking. The next question you will hit almost immediately is: what happens when both the host and the remote bundle their own copy of React?

React is a stateful runtime. If two separate copies of React exist in the same page, one in the host's bundle, one in the remote's, React hooks and context stop working correctly. You get the cryptic "Invalid hook call" error, or context values from the host's React tree are invisible to components running under the remote's React instance. This is not a bug in Module Federation; it is a fundamental property of how React's internal state is keyed to the specific instance of the library.

Module Federation's answer is the shared configuration and the share scope. By declaring React as a shared singleton, both the host and remote negotiate at runtime to use exactly one copy, whichever was loaded first and satisfies the version constraint. Rung 3 unpacks this in full: how the negotiation works, what happens when version ranges do not overlap, and what singleton and requiredVersion actually mean under the hood. The share scope is the global registry that makes this negotiation possible, and understanding it is the single biggest conceptual unlock between beginner and novice usage of Module Federation.

Before moving to rung 3, make sure the rung 2 handle is solid: you have a real host and remote running locally, the remoteEntry is fetching successfully in the Network tab, and the remote component is visibly rendering inside the host page. The shared singleton problem is much easier to reason about once you have seen unshared behavior working correctly.

Read: The Webpack documentation on Module Federation, specifically the section on the ModuleFederationPlugin configuration options. Focus on name, exposes, and remotes before touching shared.

Practice: Add a second exposed module to your remote, a utility function, not a component, and import it in the host. Notice that the import specifier pattern is identical; only the value of the exported module changes. This builds intuition that exposes is just a registry, not a React specific mechanism.

Bridge to rung 3: Add React to both the host and remote as a dependency (if it is not already), but intentionally omit shared from both configs. Open the browser console and trigger the "Invalid hook call" error by having the remote component call useState. Observe it. Then add to both configs, restart, and watch the error disappear. You have just run the experiment that motivates the entire next rung.


Part 7. Shared Dependency Singleton.

L03: The Shared Dependency Singleton Problem.
The duplicate React trap: Two copies of React running side by side in one browser tab break hooks and context in ways that are invisible in local dev and bewildering in production, the shared singleton config is the only fix.

Tier: Novice Lesson handle: A host+remote that threw fixed with a correct shared singleton config, plus a written explanation of why the duplicate broke and the singleton fixed it.

Intuition.

Imagine two clocks in the same house, both battery powered, both showing slightly different times, maybe only a minute apart. Now imagine that every appointment in the house is tracked by whoever made it: your dentist appointment was set using the kitchen clock, your spouse's haircut was set using the bedroom clock. There is no single official time. When you try to coordinate ("let's leave at 2:15"), each person is consulting their own clock and neither is aware of the other's schedule. The house has two parallel realities for time, and they never reconcile.

React state and context are that official time. There is a single, module level object inside React, the dispatcher, that keeps track of which component is rendering, which hooks have been called in what order, and what the current context values are. Every useState, useEffect, useContext, useRef call reaches into that dispatcher. There is only supposed to be one. The entire correctness guarantee of hooks is built on the premise that there is one authoritative registry of hook state, one React runtime, one version of that module level dispatcher alive in the page.

Module Federation makes it trivially easy to violate that premise. The host application bundles React. The remote application also bundles React. Both get loaded into the same browser tab. Now you have two clocks. The host's components talk to one dispatcher; the remote's components talk to a different dispatcher. When a remote component tries to call useContext to read a value that was written by a host provider, it is consulting the wrong clock. The provider wrote into dispatcher A; the consumer is reading from dispatcher B. They never see each other.

This is not a subtle edge case. It is one of the most common first mistakes with Module Federation, and it produces one of React's most dramatic error messages: You did nothing wrong structurally, your component is a function component, your hook is at the top level, your component tree looks right, but React is screaming because something deep in its runtime is detecting an inconsistency. Two React instances are fighting over the page.

The fix is conceptually simple and mechanically precise: you tell Module Federation that React (and react dom, and anything else that holds global state) must be treated as a shared singleton. One copy, negotiated at runtime, shared across every container that needs it. This lesson is about understanding exactly why the duplicate breaks things, what the shared singleton config does, and, crucially, which dependencies need this treatment and which ones do not.

What's Actually Happening.

The module system in a federated page.

When a browser loads a Webpack 5 or Rspack Module Federation setup, each federated container, host, remote A, remote B, is initially an isolated JavaScript scope with its own module registry. Each container's module registry is like a small private warehouse: it knows about every module that was bundled into that container, and it resolves import statements by looking in that warehouse first.

Without any sharing configuration, React is in every warehouse. Host has in its warehouse. Remote has in its warehouse too, same version, different instance. They are separate JavaScript objects in separate closures. When host code calls React.useState, it reaches into the host warehouse and finds the host React. When remote code calls React.useState, it reaches into the remote warehouse and finds the remote React. Same version, but two separate in memory instances. The hooks dispatcher is a module level variable inside React, it is not on the React export object itself, it is an internal closure variable. Two copies of the module means two completely separate copies of that variable.

Why hooks break specifically.

React hooks were designed with a strong invariant: all hook calls during a render flow through the same dispatcher object, which is stored in a module level variable inside React's internals. This dispatcher is set before a component renders and cleared after. When React detects that a hook is being called outside this flow, or when it detects inconsistencies in the hook call count, it throws.

With two React instances, the following scenario plays out silently and catastrophically:
Host renders a. Host's React sets up the context object in its own internal context registry.
Host renders a remote component (imported via federation). The remote component's code was bundled against the remote's copy of React. It calls.
useContext reaches into the remote React's context registry. That registry has never seen SomeContext, it was registered in the host React, not the remote React. The lookup returns undefined or the context's default value.
Worse: if the remote component calls any hook at all, it is calling into the remote React's dispatcher. But the render was initiated by the host's reconciler, which set up its dispatcher in the host React. The remote React's dispatcher may be in a completely unrelated state. React detects this mismatch and throws.

The error message is technically accurate, it is detecting hook calls in a context where its own dispatcher is not set up. But the root cause is not your component structure; it is that "its own dispatcher" is the wrong dispatcher.

The instanceof check failure.

There is a subtler failure mode that affects libraries built on top of React. Many libraries do identity checks: they check whether an object or whether a value. When two copies of a module exist, instanceof checks across that boundary always fail. An object created by remote's ReactDOM is not an instanceof host's ReactDOM internal classes. A context object created by host's createContext is not recognized by remote's useContext because the internal symbol tagging is done per instance.

These failures are quieter than but equally broken. You might see context always returning its default value, refs not behaving as expected across the boundary, or React Router failing to match routes because its internal history singleton is duplicated.

The share scope: a runtime registry for negotiation.

Module Federation solves this with the share scope. The share scope is a runtime data structure, essentially a registry, that lives in the global scope of the page (keyed under a name, by default). Every federated container, when it initializes, registers the versions of shared modules it has available. A consumer, when it needs a shared module, looks at what is currently registered in the share scope and picks the best available version.

The initialization order matters. Containers initialize their contributions to the share scope when they first load. By the time a consumer actually needs React, all containers that have run should have registered their offers. The consumer's Module Federation runtime then runs version negotiation: given all the offered versions and the consumer's requiredVersion (a semver range), which version should be used?

For a stateless utility like lodash, this is merely an optimization question, you could run two copies without correctness problems, though you'd waste bandwidth. For React, it is a correctness question. Two copies cannot coexist. That is what encodes.

What actually does.

When you mark a shared dep with, you are making two promises to the Module Federation runtime:

Promise one: even if version negotiation produces a version that does not match what I bundled, I will use the one that is already in the share scope rather than falling back to my own copy. With, there is no fallback. If a version is already in the scope, all containers use it, period.

Promise two: if there is a version mismatch between what I need and what is in scope, I will log a warning (or in strict mode, throw) rather than silently loading a second copy.

Without, the default behavior is to load your own copy if the version negotiation does not find a satisfying match. For a stateful module, that safety valve is actually the dangerous path, it is how you end up with two React instances even when you intended to share.

requiredVersion: the range a consumer tolerates.

Each shared entry can declare a requiredVersion as a semver range (e.g., ). This tells the runtime: "I was built against this range; any version in this range should be compatible with me." The negotiator picks the highest version currently in the share scope that satisfies every consumer's required range.

If no single version satisfies all consumers, the behavior depends on singleton. Without singleton, each unsatisfied consumer loads its own copy, the duplicate module scenario. With singleton, the runtime uses the single version that is present (the highest offered) and logs a version mismatch warning. You get one copy, but you get a warning that your version expectations were not perfectly met. The deeper mechanics of version negotiation, what happens when versions are incompatible, how strictVersion hard fails instead of warning, and the eager vs. lazy loading distinction, are covered in Rung 4. For now, the key insight is: ensures one copy no matter what.

Which dependencies must be singletons.

Not every dependency needs singleton treatment. The decision criterion is: does this module maintain global mutable state that must be consistent across all code that uses it?

Dependencies that must be singletons:
React, hooks dispatcher, context registry, internal reconciler state.
react dom, pairs with React; a react dom from one copy trying to reconcile a tree created by another copy's React will fail.
React Router (or any router library), the router maintains a history singleton and location state. Two copies means two separate routing contexts; navigation events from one are invisible to the other.
Global stores (Redux, Zustand, Jotai, MobX), the store object itself is a singleton. If host and remote each instantiate their own store, they have completely separate state trees. Changes in one are not reflected in the other.
Styling runtime registries, libraries like styled components, Emotion, and Stitches maintain a registry of injected styles and class name becomes style mappings. Two registries produce duplicate or conflicting style injections, class name collisions, or server/client hydration mismatches.

Dependencies that can safely duplicate (and often should, to avoid unnecessary coupling):
Stateless utilities, lodash, ramda. These are pure functions over inputs. Two copies produce the same output from the same input; there is no correctness problem, only a minor size cost.
Polyfills, generally fine to duplicate; they operate on global platform APIs, not module level state.
Small utility libraries with no side effects, if the library does not maintain any global registry or singleton pattern internally, duplication is harmless.

The practical rule: if you would write a comment in your codebase saying "there should only ever be one instance of this per application," it needs in your shared config.

The danger of shared without singleton.

There is a subtle middle ground that catches people: declaring a dep as shared but omitting. This enables version negotiation, consumers will prefer to reuse a version already in the scope, but it does not prevent two copies if negotiation fails. If host offers and remote requires, negotiation finds no match, and without singleton, the remote will load its own copy. You are back to two React instances, and the shared config gave you false confidence.

For React and react dom specifically, always pair shared with. The version negotiation is a nice to have; the singleton guarantee is the correctness requirement.

The Workflow (copy this).

This is the exact sequence to reproduce the break, identify it, and fix it. Work through it in a real project or a minimal reproduction, the steps are the same either way.

Step 1: Reproduce the break deliberately.

Take a host and remote that are both configured with Module Federation but have no shared config for React. Both webpack configs (or rspack configs) simply let each container bundle React independently. Load the host page, import a remote component that uses a hook or reads from a context provided by the host. You should see in the browser console, or context returning its default value when you expected a real value. If you do not see this, check that the remote component is actually calling a hook, a purely presentational remote component with no hooks will not trigger the dispatcher conflict.

Step 2: Confirm two copies are loaded.

Open the browser's network tab and search for requests matching react. You will likely see React being loaded twice, once from the host's chunk, once from the remote's chunk. Alternatively, in the browser console, run:

The network tab is the most reliable diagnostic: two separate JavaScript files both containing React's code confirms the duplicate.

Step 3: Add the shared config to the remote.

In the remote's Module Federation config, add a shared block:

Step 4: Add the matching shared config to the host.

The host must also declare these as shared. If only the remote declares them, the host still bundles its own copy and puts it in the share scope, but without on both sides the negotiation behavior is less predictable. Mirror the config:

Step 5: Rebuild both the remote and the host.

Both containers need to be rebuilt with the new config. In a local dev setup this means restarting the dev server for each. In a production like setup it means rebuilding the bundles and redeploying.

Step 6: Reload the page and verify.

Check the network tab again, React should now appear only once. The error should be gone. Context values should flow correctly from host provider to remote consumer. If you have a test component that calls a hook (even just useState) inside the remote, it should work without errors.

Step 7: Extend to other stateful deps.

If you are using React Router, a global store, or a CSS in JS runtime, add them to the shared config with as well. Do this one dep at a time and verify after each addition.

Produce the Artifact.

The deliverable for this lesson has two parts: the shared config block, and a short written explanation. Both are required.

Part 1: The shared singleton config block.

This is a generic template you can adapt to your specific framework and tooling (Webpack 5, Rspack, Vite plugin, the shape of the shared field is the same across all of them):

Part 2: The written root cause and fix explanation.

Write this in your own words. Here is a template with the key points you must cover, replace the bracketed sections with your actual observations from the reproduction exercise:

Root cause explanation (fill this in after completing the workflow):

The error (or context failure) occurred because host app name and remote app name each bundled their own copy of React. React stores its hook dispatcher in a module level internal variable. With two copies of React loaded in the same page, there were two separate dispatcher variables. When a remote component called a hook, it reached into the remote's dispatcher; when that render had been initiated by the host's reconciler, the host's dispatcher was the "active" one. The mismatch caused React to detect an invalid hook call.

The fix was declaring react and as shared with in both the host and remote Module Federation configs. This caused the Module Federation runtime to register React in the share scope when the first container initialized, and all subsequent containers used that same registered instance rather than loading their own. With one React instance in the page, there is one dispatcher, and hook calls work correctly regardless of which container a component was defined in.

Pitfalls.

Pitfall 1: Sharing nothing and assuming federation handles it

The most basic mistake: you wire up exposes and remotes correctly, load the remote component, and it immediately breaks with. You search for hours wondering what is wrong with your component. The tell is the network tab showing React loaded multiple times, or a console warning like. The fix is adding a shared block with for React and react dom to both host and remote configs, then rebuilding.

Pitfall 2: Sharing without and getting a false sense of security

You add (the shorthand array form), which enables version negotiation but does not set. In your local dev environment, both containers happen to bundle the exact same version, negotiation succeeds, and everything works. You ship to production. A month later, the remote is rebuilt against a patch version the host does not have. Negotiation no longer finds a clean match, and without singleton, the remote falls back to its own copy. You see in production but cannot reproduce it locally. The tell is that it breaks only after an out of sync deploy. The fix is always pairing with React and react dom, never rely on version coincidence to prevent the duplicate.

Pitfall 3: Sharing React but forgetting react dom

React and react dom are two separate packages but they are deeply coupled at the identity level. If you mark react as a singleton but leave unshared, the remote will load its own react dom. React's internal reconciler and react dom's renderer need to agree on the React instance they are using. Mismatched React and react dom instances produce errors that look like React internal failures. The tell is errors mentioning reconciler internals or renderer mismatches even after you've solved the basic hook problem. The fix is always treating react and as a pair, both shared, both singleton.

Pitfall 4: Over sharing everything and creating tight coupling

After learning about the singleton problem, it is tempting to add every dependency to the shared block just to be safe. This creates its own set of problems. Every shared dep is a negotiation point at runtime: if host offers and remote requires, that is fine, but now you have coupled your host and remote on lodash's version range. If the remote wants to upgrade lodash to a new major version, it must coordinate with the host. Stateless utilities should only be shared if the size saving is worth the coupling. The tell is a shared block with 30 entries including utilities that have no global state. The fix is auditing which deps are genuinely stateful singletons versus which are just large; only the stateful ones need singleton treatment.

Pitfall 5: Thinking "it works locally" means the singleton is properly configured

Local development often masks the duplicate React problem because many local setups run both the host and remote in the same dev server process, or use a proxy, or happen to resolve module paths in a way that produces a single copy even without explicit sharing config. The tell is that your feature works perfectly in localhost but breaks in a staging environment where the host and remote are served from different origins. The fix is verifying your sharing config in an environment that mirrors production topology, separate origins, separate deployment artifacts, not just local dev.

Pitfall 6: Sharing a stateful library without because you want version flexibility

Sometimes developers want to share a dep like a global store or a styling runtime but also want flexibility to run different versions in host and remote. The intention is good, avoiding version lock in, but with a stateful singleton, running two versions is as bad as running two copies. Two versions of a global store still produce two separate state trees. Two versions of a styling runtime still produce two separate style registries. For stateful singletons, version flexibility and correctness are mutually exclusive: you must pin to one copy. If a dependency genuinely cannot share a version between host and remote, that is a strong signal either to keep it inside one container only (not shared across the boundary), or to reconsider whether Module Federation is the right architecture for this coupling.

Terms Used.

Module Federation, A Webpack 5 (and Rspack/Vite plugin) feature that lets separately built and deployed JavaScript bundles share code and dependencies at runtime in the browser, without a shared build step.

host, The application that consumes modules from one or more remotes. The host page is the one the user navigates to directly; it orchestrates loading remote containers.

remote, A separately deployed application that exposes one or more modules for consumption by a host (or by other remotes). It emits a remoteEntry that the host loads first.

container, The runtime artifact produced by Module Federation for each participating application. Both host and remote are containers; the container is the JavaScript object that knows how to expose its modules and participate in share scope negotiation.

shared, The Module Federation config key (inside ModuleFederationPlugin or equivalent) where you declare dependencies that should be negotiated at runtime rather than independently bundled by each container.

share scope, A runtime data structure (a JavaScript object in the page's global scope) that acts as a registry: each container registers the versions of shared modules it has available, and consumers resolve against this registry to pick one version.

singleton, The flag on a shared dependency that tells the Module Federation runtime to use exactly one copy of that module in the page, whichever version is already in the share scope, rather than falling back to a container's own bundled copy on version mismatch.

requiredVersion, A semver range string on a shared dependency entry (e.g., ) that declares what range of versions a consumer considers compatible. The runtime uses this during version negotiation.

version negotiation, The runtime process where the Module Federation share scope examines all registered offers for a shared dep and all consumers' requiredVersion ranges, and selects the single best version to use.

dispatcher, React's internal module level variable that tracks the currently active hooks context (which component is rendering, the hook call order, etc.). Requires exactly one instance per page; two React copies means two dispatchers, breaking hooks.

Invalid hook call, The React error thrown when hooks are called in a context where React's internal dispatcher invariants are violated. In a Module Federation context, the most common root cause is two React instances in the same page.

React context, React's mechanism for passing values down a component tree without prop drilling. Requires a single React instance: the provider writes into the context registry of one React copy, and consumers read from the same copy's registry. Breaks silently with two React instances.

framework runtime, The core library that manages component rendering, state, and lifecycle, React, Preact, Solid, Vue, etc. Always a stateful singleton in a Module Federation setup.

global store, A client side state management library that holds application state in a single, globally accessible store object (Redux, Zustand, MobX, Jotai). The store object is module level state; two copies produce two separate state trees.

styling runtime, A CSS in JS library that maintains a registry of injected styles and class name mappings (styled components, Emotion, Stitches). Requires singleton treatment to prevent duplicate injections and class name collisions.

semver range, A version constraint string following Semantic Versioning conventions, e.g., (any 18.x.x) or (any 18.2.x). Used in requiredVersion to express compatibility tolerance.

build time composition, An architecture where multiple application pieces are assembled into a single build artifact before deployment (contrast with runtime composition via Module Federation).

runtime composition, An architecture where application pieces are loaded and assembled in the browser at runtime, each deployed independently. Module Federation is a runtime composition system.

ModuleFederationPlugin, The Webpack 5 plugin (also available in analogous form for Rspack and Vite) that enables Module Federation. Accepts name, filename, exposes, remotes, and shared configuration.

Going Deeper.

Read:
The Webpack 5 Module Federation documentation section on shared configuration, particularly the full set of flags beyond singleton and requiredVersion. The official docs list strictVersion, eager, import, and version as additional knobs on each shared entry.
The Module Federation 2.0 documentation on the MF2 runtime's share scope initialization sequence, understanding the ordering of init sharing and share scopes wiring helps when debugging share scope registration issues.

Practice:
Build a minimal reproduction: two separate Webpack apps (no framework scaffolding, just two HTML pages and two webpack configs), one host and one remote, both using a simple counter hook. Confirm the break without sharing, then fix it. Keep this reproduction; it is a valuable debugging tool for the rest of the ladder.
Add a React context provider in the host, a consumer in the remote, and verify that context values flow correctly once React is a singleton. Then deliberately break it again by temporarily removing and observe the console warning that appears on a version mismatch.
Audit a real project's shared config (or a tutorial's example config) and categorize each dep: must be singleton, safe to share without singleton, or should not be shared at all.

Bridge to Rung 4, Eager vs. lazy sharing and version resolution:

Rung 3 answers "which deps need singleton treatment and why." Rung 4 answers a tightly related question: when does the share scope get populated, and what happens when versions do not align neatly?

The key concept you will encounter immediately is the bootstrap split (also called the async boundary or pattern). Because Module Federation share scope initialization is asynchronous, containers need to register their offerings before consumers resolve, your application's entry point cannot synchronously import from a shared module. If it does, the module resolves before the share scope is populated, and you get your own bundled copy regardless of what is in the scope. The fix is a thin synchronous entry point that does nothing but, deferring all real code to a dynamically imported chunk that runs after initialization.

Rung 4 also covers, which is the opt in flag that says "I want to load this shared dep synchronously in the initial chunk rather than lazily." Eager sharing is the right choice for a remote that acts as its own standalone application and needs its framework runtime available immediately, but it comes with the tradeoff of a larger initial bundle. You will learn exactly when eager makes sense and when lazy is preferred, and you will understand how strictVersion turns a version mismatch warning into a hard failure, useful for enforcing contracts in organizations where accidental version drift would cause silent bugs.


Part 8. Eager Lazy And Version Resolution.

L04: Eager vs Lazy Sharing and Version Resolution.
The negotiation no one told you about: every shared dependency has a loading mode and a tolerance for version disagreement, get either wrong and you'll ship silent double copies, hard crashes, or a bloated initial bundle.

Tier: Novice Lesson handle: One shared dependency configured three ways, lazy, eager, and strict version, with the loading and failure behavior of each written down, including what the split solves.

Intuition.

Imagine you're a contractor sent to a job site. You need a particular power drill, a shared, specialized tool that only one person should use at a time (otherwise the two copies interfere with each other, which is exactly what two copies of React do).

There are two ways this can work.

Lazy sharing is the on demand delivery model. You leave for the site with a light backpack. At the moment you actually need the drill, you radio the warehouse and they drive it over. Light to carry, minimal weight up front, but there is an unavoidable gap between when you arrive and when you can start drilling. You cannot use the drill the instant you walk through the door, because it hasn't arrived yet. If someone asks you to drill a hole the second you step on site, you're stuck.

Eager sharing is the carry it yourself model. You load the drill into your backpack before you leave home. The moment you arrive, it's in your hands. But your backpack is heavier, you got slower on the way over, and if every contractor on every site did this, the roads would be clogged with trucks carrying identical drills.

Now imagine the warehouse has a catalogue entry that says "drill model 4.x". You show up with model 4.2. Another contractor shows up with model 4.8. Are those compatible? Who decides? What happens if someone shows up with model 3.9 and refuses to negotiate? That's version resolution, and it has three distinct outcomes, not two.

That's the entire lesson. Lazy vs eager is about when the tool arrives. Version negotiation is about what happens when multiple copies of different versions show up and the system has to decide which one to use.

What's Actually Happening.

Shared dependencies and the share scope.

When the ModuleFederationPlugin (or its equivalent in Rspack, Vite plugin, or Module Federation 2.0) processes a dependency listed in shared, it does something specific at runtime: it registers that dependency in a share scope, a runtime namespace (the default is called ) that acts as a negotiation table. Every container, host and remote alike, that loads into the same page reaches into this shared table and either contributes a version or consumes an existing one.

The goal is to end up with exactly one live copy of each singleton dependency. Without this mechanism, the host bundles React and so does every remote, and you end up with React version A running in the host, React version B running in Remote 1, and React version C running in Remote 2, each with its own internal dispatcher, its own hook state, its own context tree. The error you've probably encountered is the most common symptom of this: a component rendered in a remote tries to call useState, but the React instance it's calling is not the same one the host's renderer is using, and the hooks invariant fires.

The share scope solves this. But the share scope has to be initialized before any module tries to use it. That initialization is asynchronous. And that's where the loading mode matters.

Lazy sharing: the default, and why it forces the async boundary.

By default, every entry in shared is lazy. That means the shared dependency is not pulled into the initial chunk of the container. Instead, it lives behind an async boundary, it will be fetched (or found already available in the share scope) at the moment a consuming module is first imported.

This keeps initial chunks small. If your remote exposes a single widget and the host imports it dynamically, neither side needs to ship React in its critical path, the share scope negotiates and resolves React lazily as part of that dynamic import.

The cost is that you cannot synchronously import anything that depends on a lazily shared module from the application's synchronous entry point. This is the single most common federation gotcha, and it trips up nearly everyone the first time.

Here is what goes wrong. You write index.js like this:

When Webpack processes this, it sees as a synchronous import at the top level of the entry. But React is in shared. The share scope hasn't been initialized yet, that initialization is asynchronous. Webpack can't resolve the synchronous import against an uninitiated share scope. The result is either a build time error, a runtime crash, or, worst of all, Webpack silently falls back to a local copy of React and the singleton is broken without any warning.

The bootstrap split: what it buys and why it works.

The fix is the bootstrap split. You create two files:

index.js contains exactly one line: a dynamic import of bootstrap.js. That single import call is enough to create an async boundary. Before that dynamic import resolves, Webpack (or Rspack, or the MF2 runtime) has time to initialize the share scope, to run webpack init sharing, populate webpack share scopes, and negotiate versions with any already loaded containers. By the time bootstrap.js runs and hits, the share scope is ready and the negotiation has already happened. React resolves to the singleton in the share scope instead of a local copy.

What the split buys is an async initialization window. It is not a workaround or a hack, it is the correct, intended pattern for any application using lazy sharing. The cost is negligible (one extra network round trip of near zero size for index.js). The benefit is that every shared singleton works correctly.

You will see this pattern in virtually every Module Federation example codebase. Now you know why it's there.

Eager sharing: synchronous availability at a size cost.

Sometimes the bootstrap split is inconvenient or genuinely impossible. Some frameworks have entry points that cannot easily be split. Some integrations require that shared code run before any async boundary can be established. For those cases, you can mark a dependency as eager.

With, the shared dependency is pulled directly into the initial synchronous chunk of the container. No async boundary needed. The module is available the instant the container's script is parsed and executed.

The cost is real:

Initial bundle size increases. Every eager shared dependency adds its weight to the initial download. React and ReactDOM together are not small. If you mark them eager in both host and remote, you've potentially doubled the amount of React sized bytes that need to be parsed on first load.

Loss of async init safety. With lazy sharing, the async boundary is a forcing function that ensures the share scope is initialized before any shared module runs. With eager sharing, you're bypassing that forcing function. The negotiation still happens, but it happens differently, as part of the synchronous module graph resolution. If something goes wrong with that negotiation, the failure mode can be harder to diagnose.

Eager everywhere is almost always wrong. A common beginner mistake is to mark every shared dependency as eager to make federation "just work" without understanding the bootstrap split. This trades a clear initialization contract for a bloated bundle and a more opaque failure surface. Use eager sharing deliberately, for specific dependencies where synchronous availability is genuinely required and where you understand the size tradeoff.

A reasonable rule of thumb: if the bootstrap split is feasible, use lazy. If a specific dependency absolutely must be synchronously available before the first async boundary, a global polyfill, a platform detection utility, a crash reporting SDK, use eager for that specific dependency only.

Version negotiation: three outcomes, not two.

When the share scope is populated, every registered copy of a shared dependency declares its version and its requirements. The negotiation algorithm resolves these declarations to decide which copy to use. There are three meaningfully different outcomes.

Outcome 1: Compatible ranges, the happy path.
Remote A loads and says "I have React 18.2, and I require 18.0.0." The host says "I have React 18.3, and I require 18.0.0." Both ranges are compatible. The negotiation picks one (typically the higher version that satisfies all stated ranges) and registers it as the singleton. Every consumer gets the same instance. Nothing in the console, nothing in the network tab, everything works. This is the outcome you're designing toward.

Outcome 2: Incompatible ranges, non strict singleton, the silent danger.
Remote A requires. Remote B requires. These ranges do not overlap. Without strict version enforcement, the federation runtime's default behavior is to fall back: it cannot negotiate a single shared instance, so it allows the incompatible consumer to load its own copy of the dependency instead. You get two copies of React in the page. The share scope has one React 18 instance (from the host), and Remote B is quietly running its own React 17. A console warning may appear, but it's easy to miss, especially in production where console output is suppressed.

This is the silent double copy hazard. It is worse than having no federation at all, because the behavior is inconsistent: components from Remote A share state with the host, but components from Remote B do not. Hooks from Remote B will fail if they try to interact with a context created in the host. The symptom is intermittent, environment specific bugs that are extremely difficult to trace.

Outcome 3: Incompatible ranges, strictVersion set, the loud, fast failure.
When you set for a dependency, you're telling the federation runtime: "If my version requirement cannot be satisfied, do not fall back to a second copy, throw a hard error instead." The container that cannot satisfy its requirement will fail loudly at the point of import, rather than silently loading a duplicate.

This turns a silent, hard to diagnose bug into an immediate, attributable failure. For dependencies like React, where two copies produce broken behavior, but the breakage may only surface in specific user flows, a loud failure at load time is far preferable to a silent one that causes a in production on the second Tuesday of every month.

The tradeoff is that strictVersion can take the whole page down. If a version mismatch occurs and strictVersion is set, the remote that can't satisfy the requirement fails its module initialization. If that remote's content is critical, or if there's no error boundary containing the failure, the user sees a broken page instead of a slightly degraded one. This is the right tradeoff for React. It is not always the right tradeoff for a logging utility or a date formatting library.

Version negotiation has three outcomes, not two, only strictVersion turns a silent double copy into an attributable failure.

requiredVersion: what it is and what it isn't.

requiredVersion is a semver style range that a consumer declares it needs from the share scope. It is not the version of the dependency in your lockfile, that's automatically inferred from package.json and used as the "offered" version. requiredVersion is the acceptance range: "I will accept any version from the share scope that falls within this range."

The most important thing to understand conceptually: requiredVersion is checked at runtime, against whatever the share scope already contains. If the scope already has a version that satisfies your requirement, you get that version. If not, the fallback behavior depends on whether singleton and strictVersion are set.

Setting requiredVersion to a range that's broader than you need is permissive, it reduces the chance of a negotiation failure but increases the chance of running against a version that differs from what you tested against. Setting it narrower is safer for correctness but raises the probability of a negotiation failure triggering the fallback or the hard error. The correct calibration depends on how sensitive the dependency is to minor version differences.

A common mistake is to omit requiredVersion entirely and assume the bundler inferred version handles everything. For non singleton utilities this is often fine. For stateful singletons like React, explicitly declaring your requirement makes the contract visible and auditable, a future developer can read the config and understand what version range the team considers safe.

Choosing strictness deliberately.

The practical heuristic is: strict protects fragile singletons; lenient keeps non critical utilities from crashing the page.

React, React DOM, any global store library, any styling runtime that uses a singleton (like a CSS in JS library that maintains a style sheet registry), these should generally be. The consequences of running two copies are severe and often invisible until they blow up at the worst moment.

A date formatting library, a small utility for array manipulation, a non stateful helper, these don't need strict version enforcement. If two different versions end up in the page simultaneously, the worst case is some inconsistency in output format, not a broken UI.

The mental model: ask "what happens if two copies of this library are running simultaneously in the same page?" If the answer is "catastrophic invisible breakage," use strictVersion. If the answer is "mild inconsistency," stay lenient.

The Workflow (copy this).

Follow these steps to see the three modes in action. You don't need a production setup, a minimal two container (host + remote) scaffold is sufficient.

Step 1: Start with lazy sharing, default config.

In both host and remote, add the shared dependency to the shared config without any extra flags:

Try to import and use React synchronously from your entry file (without the bootstrap split). Observe the failure, either a build error, a runtime crash, or a silent double copy warning in the console. Note the exact error message and which file triggered it.

Step 2: Apply the bootstrap split.

In both host and remote, create the two file structure:

Rebuild and load. Observe that the synchronous import error is gone. Open the network tab and notice that index.js (or its compiled output) is tiny, it's just the dynamic import, and bootstrap.js loads immediately after as a separate chunk. The share scope initialization happens in the gap between them.

Step 3: Switch one dependency to eager.

Change the host's config:

Rebuild the host only. Open the network tab and compare the size of the host's initial chunk before and after. Observe that you can now synchronously import React in index.js without the bootstrap split. Remove the split from the host and verify it still works. Then think about whether you'd want to do this in production, is the size cost worth the convenience?

Step 4: Force a version mismatch, without strictVersion.

Temporarily change the requiredVersion on the remote to require a different range than what the host provides (a range that doesn't overlap). For example, if the host has React 18, require in the remote's shared config. Rebuild. Load the page. Look at the browser console. You should see a warning about version mismatch and a fallback to a local copy. Note that the page may still appear to work, this is the dangerous silence.

Step 5: Add strictVersion and observe the hard failure.

Add to the remote's config alongside the mismatched requiredVersion. Rebuild. Load the page. Observe that the remote now fails loudly, an error is thrown instead of a silent fallback. Note that the failure is immediate and attributable: you know exactly which container failed, and why.

Step 6: Restore compatible versions.

Put the versions back to compatible ranges. Observe that with and compatible ranges, everything works exactly as it did in Step 2, but now any future version drift will surface loudly rather than silently.

Produce the Artifact.

Write down the following table (copy it into your notes or a project doc) and fill in the behavior column from your own observations in the workflow above. The last column is the critical one, make sure you've actually witnessed each failure mode, not just read about it.

And the bootstrap split snippet you should be able to reproduce from memory:

Why the split works, in one sentence: the import call in index.js creates an async boundary that gives the federation runtime time to run webpack init sharing and populate the share scope before any code in bootstrap.js tries to resolve a shared module.

Pitfalls.

Pitfall 1: Synchronous import of a lazy shared module from the entry

This is the single most common federation mistake and it surfaces in multiple forms: a blank page with no error, an, or a cryptic Webpack chunk error. The tell is that everything works in isolation but breaks when the host loads the remote. The fix is the bootstrap split, one line in index.js, everything else in bootstrap.js. If you ever find yourself wondering why federation "doesn't work" and you haven't applied the bootstrap split, check this first.

Pitfall 2: Going eager everywhere to avoid the bootstrap split

The tell is a shared config where every dependency is, usually added one by one as errors appeared during initial setup. The initial bundle is noticeably heavier than it should be, and the async loading benefits of federation are partially negated. The fix is to apply the bootstrap split correctly and revert to lazy sharing for all dependencies that don't genuinely require synchronous availability. Eager sharing should be a deliberate, narrow exception, not a default.

Pitfall 3: Leaving everything non strict and shipping silent double copies

The tell is a console warning during development that says something like "Shared module is not available for eager consumption" or a version mismatch warning, and it gets ignored because the page "mostly works." In production (where console output is often suppressed or unmonitored), the silent double copy runs indefinitely. Two copies of React produce in specific user flows that depend on context crossing the host/remote boundary. The fix is to add to all stateful singleton dependencies so that version drift surfaces as a loud failure during integration testing rather than a silent one in production.

Pitfall 4: Assuming strictVersion is always the right choice

The tell is that a non critical shared utility (a date library, a string helper, a logging adapter) has, and a routine upgrade of that utility in one remote causes the entire page to fail to load for users who got a slightly different version from cache. The blast radius of strictVersion on a non singleton utility is disproportionate: the failure is loud but the underlying incompatibility is benign. The fix is to reserve strictVersion for dependencies where two copies running simultaneously would produce broken, not just inconsistent, behavior. For everything else, rely on compatible version ranges and accept the possibility of minor version drift.

Pitfall 5: Confusing requiredVersion with the version actually bundled

The tell is a developer who sets but doesn't realize their package.json has, the version they're offering to the share scope is still 17, regardless of what range they claim to accept. Negotiation works on offered versions (what's in your bundle) and required versions (what range you'll accept from the scope) independently. Setting a generous requiredVersion does not upgrade your bundled copy. The fix is to ensure package.json versions, lockfile resolutions, and requiredVersion entries are reviewed together as a set whenever a shared dependency is updated.

Pitfall 6: Forgetting the bootstrap split in the remote as well as the host

The tell is that the host has the bootstrap split correctly applied, but the remote's entry file still does direct synchronous imports of shared dependencies. The remote builds fine and loads in isolation, but when the host loads the remote's container, the share scope initialization race condition fires in the remote's context and the singleton breaks. The fix is to apply the bootstrap split in every application container (host and remote alike) that uses lazy shared dependencies in its entry, not just the host.

Terms Used.

async boundary, A point in the module graph where execution must pause to wait for a dynamic import to resolve. The share scope initialization runs before the dynamically imported module executes, making this the safe zone for federation setup.

bootstrap split, The pattern of putting a single in index.js and moving all real entry code to bootstrap.js, creating an async boundary that allows the share scope to initialize before any shared modules are consumed.

eager sharing, A sharing mode where a dependency is pulled into the initial synchronous chunk of a container, making it available without an async boundary at the cost of a larger initial download.

lazy sharing, The default sharing mode where a dependency lives behind an async boundary and is fetched (or resolved from the share scope) only when a consuming module is first imported. Keeps initial chunks small.

requiredVersion, A semver style range declared by a consumer in the shared config, expressing what version range from the share scope it will accept. Distinct from the version actually bundled (the offered version), which is inferred from package.json.

share scope, A runtime namespace (default: ) that acts as a negotiation table for shared dependencies. Every container contributes its offered versions and reads from the scope to find existing singletons.

singleton, A shared dependency configuration flag  that tells the federation runtime only one copy of this dependency should exist in the share scope, regardless of how many containers offer versions.

strictVersion, A shared dependency configuration flag that causes a hard runtime error when a container's requiredVersion cannot be satisfied by what's in the share scope, instead of silently falling back to a local copy.

version negotiation, The runtime process by which the share scope resolves multiple offered versions of a shared dependency to a single instance (or decides that a compatible single instance is not possible).

webpack init sharing, The Webpack generated runtime function that initializes the share scope. It runs during the async initialization window created by the bootstrap split or by an explicit async boundary.

webpack share scopes, The Webpack generated runtime object that holds the populated share scope. Once webpack init sharing has run, this contains the negotiated singleton instances available for consumption.

Invalid hook call, The React error thrown when a component calls a hook but the React instance it's calling is different from the one the renderer is using. The most common symptom of two copies of React running simultaneously, which lazy sharing with is specifically designed to prevent.

initial chunk, The bundle that loads synchronously on page load. Eager shared dependencies are added to this chunk; lazy shared dependencies are not.

semver range, A version specification using semantic versioning syntax (e.g., means "18.x.x where x = 0") used to express compatibility between a dependency's offered version and a consumer's required version.

Going Deeper.

Read.
The Module Federation documentation sections on shared configuration cover the available flags (singleton, eager, requiredVersion, strictVersion, shareKey, shareScope) with their exact semantics. Read these after working through this lesson so the flags map to the mental models you've built here.
The Webpack 5 Module Federation RFC and the original Zack Jackson writeups explain the design intent behind the share scope model. Understanding the "why" makes the configuration choices obvious rather than arbitrary.
For Module Federation 2.0 (MF2), the and packages have their own documentation on how the share scope and runtime plugin system extend the base model. The vocabulary is consistent with what you've learned here.

Practice.
Build the three mode comparison from the workflow yourself. Don't just read the table, produce the observations. The moment you watch the console warning appear for a mismatched non strict singleton, and then watch it turn into a hard error when you add strictVersion, those outcomes become permanently anchored.
Try removing the bootstrap split from a working federation setup. Watch it break. Put it back. The visceral experience of the breakage is more memorable than any description of it.
Review a real open source Module Federation example repository (several exist in the official Webpack and MF2 GitHub organizations) and find every shared dependency config. For each one, ask: why is this lazy or eager? Why is this strict or lenient? Does the choice match the heuristics in this lesson?

Bridge to Rung 5.

Everything in this lesson assumes the remote URL is known at build time, it's hardcoded into the host's remotes config when Webpack runs. That's a static remote. In a real multi team, multi environment organization, you often don't know the remote's URL when the host is built. The URL depends on which environment you're deploying to, which version of the remote is currently live, or which feature flag a user has enabled.

Rung 5, Dynamic Remotes, covers how to resolve remote URLs at runtime rather than build time. You'll use the MF2 loadRemote API, or wire up the lower level webpack init sharing / webpack share scopes initialization manually, to load a remote whose URL comes from a runtime config, an API call, or an environment variable. The share scope concepts from this lesson carry forward unchanged: you still need the share scope initialized before you consume shared modules from a dynamic remote, and all the version negotiation rules still apply. The new challenge is that you must also initialize the remote container itself before you can import from it, and the order of operations matters.


Part 9. Dynamic Remotes At Runtime.

L05: Dynamic Remotes Loaded at Runtime.
The directory lookup unlock: resolve a remote's URL from runtime config, environment, or an API, one host artifact, any environment, pointed at different remotes by changing data rather than rebuilding.

Tier: Intermediate Lesson handle: A statically wired remote converted to a dynamic one whose URL comes from runtime config, with the share scope initialized before the load and the "URL not resolvable" case handled.

Intuition.

Imagine you work in a large office building. The building was constructed in 1985, and back then, every internal phone number was printed directly into the concrete walls, literally etched into plaques next to each office door during construction. If Finance moved to a different floor, the whole wall had to be torn down and rebuilt. If you hired a new department, you poured new concrete. The phone numbers were baked into the building's physical structure.

Now imagine the same building, but instead of etching phone numbers into concrete, you hang a digital directory screen near the elevator. Every morning it pulls the current extension list from a central server. When Finance moves, you update one record in the database. When a new department joins, you add a row. Nobody touches the walls. The building's physical structure, the floors, the elevator, the hallways, is completely unchanged. Only the data changes.

That is the difference between a static remote and a dynamic remote in Module Federation.

A static remote is the phone number in the concrete. You write the URL directly into your Webpack or Rspack config at build time:

That URL is now part of the host artifact. It is baked in. If your staging environment lives at a different subdomain, if your tenants each have their own deployed version of the cart, if you want to do a canary rollout to 10% of users by pointing at a different build, you need a different host artifact for each. You have just undermined one of the core promises of Module Federation: that a single host can consume remotes without knowing in advance where every remote lives.

A dynamic remote is the digital directory. The host artifact contains only the mechanism for loading a remote, not the actual URL. At runtime, after the page loads, after the user authenticates, after the environment config is fetched, the host looks up the correct URL and loads it then. Same binary, different data, different behavior per environment.

This is the lesson where Module Federation stops being a clever build trick and starts being a genuine runtime composition system.

What's actually happening.

The static remote problem in depth.

When you declare a remote in the traditional ModuleFederationPlugin config, Webpack writes the URL into a module that the runtime looks up at the moment you do. That lookup is synchronous with respect to the federation runtime, by the time JavaScript executes, the URL is already resolved from the compiled manifest. There is no opportunity to go ask an API, read a cookie, or inspect a feature flag. The decision was made at build time.

This means:
Staging vs. production require separate builds. Your CI pipeline must parameterize the remote URL and produce one artifact per target environment. If you have four environments (dev, staging, UAT, prod), you have four builds of the host. Any time you change a remote URL, for a canary, a hotfix, a tenant override, you rebuild and redeploy the host.
Multi tenant architectures are impossible to express statically. If TenantA and TenantB each have their own version of the cart remote, there is no way to make a single static host config that says "for TenantA load this cart, for TenantB load that cart." You would need one host build per tenant, which defeats the entire purpose.
Plugin style architectures have no room to grow. If your product lets customers install third party micro apps at runtime (think Figma plugins, Shopify app extensions, or an analytics dashboard that can embed partner widgets), you cannot know at build time which URLs to include.

The fix is to defer URL resolution from build time to runtime.

Two ways to load a remote dynamically.

There are two meaningful approaches to dynamic remote loading, and they represent different generations of the tooling. Understanding both matters because you will encounter codebases using either one.

Approach A: Module Federation 2.0, loadRemote and registerRemotes.

The Module Federation 2.0 runtime (available via and the corresponding build plugin for Webpack, Rspack, or Vite) was designed with dynamic loading as a first class concern. Instead of embedding remote declarations inside the build config, you interact with the MF2 runtime from JavaScript.

The high level flow looks like this:
At application startup, fetch your runtime config, a small JSON from a CDN, a config endpoint, or an environment variable, that maps remote names to their current URLs.
Call registerRemotes on the MF2 runtime with an array of objects, where entry is the URL of the remote's remoteEntry.
Later, wherever you need the remote's module, call.

The MF2 runtime handles share scope initialization internally as part of its own lifecycle. You do not manually invoke sharing primitives; the runtime takes care of negotiating the shared scope before it hands you the module. The registerRemotes call can happen at any point before the corresponding loadRemote, at app init, after authentication, lazily when a user navigates to a section that needs the remote.

This is the cleanest model. If you are starting a new project or upgrading to MF2, prefer this path.

Approach B: The Webpack manual dance.

In Webpack 5's original Module Federation (MF1), there is no built in API for dynamic loading. Instead, the community developed a pattern using the low level globals that Webpack's federation runtime exposes. This pattern is sometimes called the "dynamic remote" or "script tag injection" approach.

The sequence, carried out carefully:

Step 1: Fetch and execute the remoteEntry script.

The remoteEntry.js file, when executed, registers a container on a globally accessible variable. That container is the object with init and get methods that Module Federation uses internally. You can load this script by dynamically appending a tag to the document and waiting for it to load, or by using a fetch + Function / eval approach. The script tag approach is more common and more reliable with respect to CORS and CSP, but either way, you need to wait for the script to execute before the container is available.

Step 2: Initialize sharing.

This is a Webpack injected global that initializes the federation share scope named. It must be called before you hand the share scope to the remote container, because it populates webpack share scopes.default with the modules the host is willing to share. This step is what makes the singleton negotiation possible, without it, the remote would not know what the host has available and would bundle its own copy of every shared dependency.

Calling webpack init sharing is safe to call multiple times; it is idempotent. You can await it.

Step 3: Call.

Every remote container exposes an init method. You pass it the host's share scope. The remote uses this to register what it provides and to discover what the host already has. After this call, the sharing negotiation is complete for this remote.

Step 4: Call.

The get method returns a factory function. You call the factory to get the actual module. The convention is, where the string corresponds to what the remote declared in its exposes config (the key starting with ).

The resulting value is the module, you can destructure the default export or named exports from it.

In code terms, the shape of this manual sequence is something like:

The scope parameter is the global variable name the remote registers itself under, the name field from its ModuleFederationPlugin config. The module parameter is the string.

This is more ceremony than the MF2 approach, and it requires knowing the container's global scope name ahead of time, which is another piece of data that must come from your runtime config rather than being hardcoded.

The ordering hazard: why sequence is not optional.

The sequence above is not arbitrary ceremony. Each step has a strict dependency on the previous one:
You cannot call container.init before webpack init sharing has populated webpack share scopes.default. If you do, you pass an empty or undefined scope to the remote, and the remote will not be able to negotiate shared dependencies, it will silently bundle its own copies, breaking your singletons.
You cannot call container.get before container.init. The remote container uses the init call to set up its own internal registry. Calling get before init either errors or returns an unshared copy of the module.
You cannot do either of these steps before the remote entry script has executed. The script is what creates the container in the first place.

With the MF2 runtime, you are handed a higher level API that enforces this ordering for you. With the Webpack manual dance, you are responsible for the ordering yourself. One missed await, one out of order call, and you get the wrong behavior, often without an obvious error, just a subtle singleton violation or a mysterious "Invalid hook call" from React.

The ordering hazard is especially insidious in React applications because the symptom, multiple React instances, manifests as a confusing runtime error deep inside a component tree, seemingly unrelated to the federation loading code.

Each step depends on the one before it, skip or reorder any of these and the singleton negotiation fails silently.

The unlock: what dynamic remotes actually enable.

Once the URL is data rather than build config, a set of architectural patterns becomes available:

Multi environment with a single artifact. Your CI pipeline builds the host once and deploys it everywhere. At startup, the host reads a config file (injected per environment by the deployment system) that maps remote names to URLs. Staging reads the staging config; production reads the production config. No host rebuild for environment differences.

Per tenant remote variants. After a user authenticates, the host calls an API that returns the remote URLs that tenant is entitled to. TenantA with a premium subscription gets the full featured cart remote at. TenantA on the free tier gets a stripped version at. The host handles both without knowing at build time which it will encounter.

Plugin style architectures. Third parties can publish their own remote entries. Your platform fetches a plugin manifest from an app registry at runtime and loads only the plugins the user has installed. This is how large platform products, analytics dashboards, no code tools, design systems with customer owned extensions, achieve extensibility without a monolithic build.

Lazy loading of expensive remotes. Remotes that are only needed in specific flows do not have to be registered at app startup. Register them when the user navigates to the section that needs them, keeping the initial load lean.

Feature flag driven remote versions. A feature flag service returns which version of a remote to load for a given user segment. Users in the canary cohort get; everyone else gets. The host is uninvolved in that decision, it just follows what the config says.

URL is now data, new responsibilities.

Shifting the URL from build config to runtime config is a power upgrade, and like any power upgrade, it introduces new failure modes.

The URL must be validated. A static URL is audited at code review time. A dynamic URL from an API response or a config file is not. You should validate that the URL is a recognized, expected format, ideally against an allowlist of known domains, before injecting it as a script or passing it to loadRemote. Loading an arbitrary URL from an API response without validation is a script injection risk.

The lookup can fail. The API that serves your remote registry might be down. The config file might be malformed. The feature flag service might return null. Every one of these is now a runtime error that needs handling. If the URL lookup fails, you need to decide: degrade gracefully (render a fallback), skip that remote entirely (not render the section), or hard fail with a clear error message. That decision is the subject of rung 6, but you need to be aware of it now, the not found case cannot be ignored.

Config freshness matters. A remote URL served from a config endpoint can become stale if a deployment happens while a user's session is active. The user has a cached URL pointing at a remoteEntry for version N, but the backend has deployed version N+1. This is the stale remoteEntry problem. Strategies include: cache busting the config endpoint, short TTLs on the config response, or checking a content hash. These concerns become acute at scale; for now, be aware they exist.

CORS headers must match per environment. The CDN or server serving remoteEntry.js must include the correct header for the host's origin. Static remotes have the same CORS concern, but it tends to be caught during setup. Dynamic remotes loading from multiple domains, one per tenant, one per environment, multiply the surface area. A URL that works in staging might fail in prod due to a missing CORS header on a different domain. This is covered in depth in rung 7; the flag here is to test each dynamic origin separately, not just the happy path.

The workflow (copy this).

This workflow starts from the rung 2 static setup and converts it to a dynamic remote. Follow these steps in order.

Step 1: Identify your static remote configuration.

Find the host's build config where the remote URL is declared. In Webpack / Rspack it looks like:

Note the remote name (cartApp), the container scope name (cartApp), and the hardcoded URL.

Step 2: Remove the static remote declaration from the build config.

Take the remote out of the remotes object in the plugin config, or leave. This step disconnects the URL from the build artifact.

Step 3: Create a runtime config file.

Add a small config file or environment variable lookup that maps remote names to URLs. In a real project this might be a config.json served from a CDN, an object injected by the server into the HTML, or an API response. For local development, start with a simple module:

In a production multi environment setup, CART APP URL is injected by the deployment system per environment, not hardcoded.

Step 4: Write (or adopt) a dynamic load helper.

Create a utility that encapsulates the load sequence. See "Produce the artifact" below for the full template. The key responsibilities of this helper: look up the URL, bail gracefully if the URL is null, execute the remote entry script, initialize sharing, initialize the container, and return the requested module.

Step 5: Replace the static import with the dynamic load.

Where the host previously did:

It now calls the dynamic helper, typically inside a lazy component:

Note: the syntax relied on Webpack knowing the remote at build time. Once the remote is removed from the static config, that import specifier no longer resolves. The dynamic approach bypasses Webpack's static resolution entirely.

Step 6: Wrap the consumer in a Suspense boundary (and, in anticipation of rung 6, an error boundary).

The ErrorBoundary is not optional. A dynamic remote can fail, the URL might be wrong, the network might be down, the module might throw during init. Without an error boundary, that failure propagates up and takes down your whole page. You do not need to build a sophisticated error boundary right now; a minimal one that renders a fallback is enough.

Step 7: Test the "URL not found" path.

Change the config so the remote URL returns null (remove the key, or return null explicitly from your lookup). Verify the host renders the fallback rather than crashing. This is not optional, it is the most important test you can write for dynamic remote code.

Step 8: If using MF2, prefer registerRemotes + loadRemote.

With the MF2 runtime, steps 4 and 5 simplify. At app startup (in your bootstrap or root component):

Then load the module:

The MF2 runtime manages share scope initialization internally. You do not call webpack init sharing manually.

Produce the artifact.

A generic dynamic load helper for the Webpack MF1 manual approach, plus the MF2 equivalent. Store this in (or ).

MF2 equivalent (shorter, the runtime handles the internals):

Usage in a React component (works with either helper):

The "URL not resolvable" branch:

When getRemoteUrl returns null, the helper throws, React.lazy rejects, the Suspense boundary does not catch it (Suspense catches pending, not errors), and the ErrorBoundary catches the error and renders the fallback. This is the correct behavior.

Pitfalls.

Pitfall 1: Loading the remote before initializing sharing

The tell: React throws "Invalid hook call" or "You might have more than one copy of React" deep in the remote's component tree, even though you only see one react package in your node modules. The singleton negotiation silently failed because the remote bundled its own React.

Fix: Ensure is awaited before is called. With MF2, ensure the init call at app startup has completed before any loadRemote is invoked. Never fire container.init speculatively in a non awaited branch.

Pitfall 2: Treating the dynamic URL as trusted without validation

The tell: Your runtime config is fetched from an API endpoint. An attacker or a misconfigured service returns a URL pointing to a foreign origin. That script executes with full access to your page's DOM and can exfiltrate user data or auth tokens.

Fix: Validate the URL against an explicit allowlist of known origins before injection. Fail loudly, throw an error, for any URL not on the list. Keep the allowlist conservative and review it at code review. A CSP header is a defense in depth layer, not a substitute.

Pitfall 3: No handling for a failed URL lookup

The tell: getRemoteUrl returns null. The helper tries to call. The browser tries to load. Depending on the browser, this either silently does nothing or loads the literal path on the current domain, which probably 404s. Either way, the container is never registered, the next step throws a cryptic error about being undefined, and the stack trace points nowhere useful.

Fix: Check the return value of the config lookup immediately and throw a descriptive error with the remote name included. Never pass an unvalidated value to injectScript.

Pitfall 4: Race between registration and import

The tell: You register the remote asynchronously (say, after an API call to your permissions service), but the component that needs the remote mounts before registration completes. The loadRemoteModule call fires while the config fetch is still in flight. You get a null URL error or a "remote not registered" error intermittently, usually not reproducible locally because the API is fast, but visible in production under load.

Fix: Either (a) ensure remote registration always happens before rendering the section that needs it, gate the render on a "config loaded" state, or (b) build a small registration cache that queues loadRemoteModule calls until the config is available. Do not assume the config fetch is instantaneous.

Pitfall 5: Hardcoding the URL "temporarily" and shipping it

The tell: You are debugging a production issue and add directly in the load helper to rule out the config lookup. You fix the issue. You ship. Three months later, you wonder why staging always loads the production cart and the config lookup is never exercised.

Fix: Never put a URL literal in the load helper. The helper's only job is: look up the URL, validate it, load it. If you need to override for debugging, use an environment variable or a config file that the deploy system controls, not a code change.

Pitfall 6: Forgetting that CORS requirements differ across environments

The tell: Dynamic loading works fine in your local dev environment where both host and remote run on localhost. It fails in staging because the staging remote CDN does not include the staging host origin in its header. The error in the console is a CORS error on the remoteEntry.js request, which looks unrelated to federation.

Fix: Explicitly test each environment's remote URL from the corresponding host origin, do not assume that because it works in one origin it works in all. Add CORS verification to your deployment checklist for each remote service. This is covered in depth in rung 7; for now, flag it as a cross environment concern that cannot be tested purely in local dev.

Terms used.
static remote: A remote whose URL is embedded in the host's build config and resolved at build time. Cannot vary per environment without a rebuild.
dynamic remote: A remote whose URL is resolved at runtime from config, environment variables, or an API. Allows a single host artifact to consume different remotes depending on context.
runtime resolution: The process of determining a remote's location (URL) during application execution rather than during the build.
loadRemote: The MF2 runtime API that fetches and returns an exposed module from a registered remote. Handles the share scope lifecycle internally.
registerRemotes: The MF2 runtime API for adding remote entries (name + URL) to the runtime's registry after app startup. Can be called at any time before the corresponding loadRemote.
webpack init sharing: A Webpack injected global function that initializes a named share scope (usually ) on the host side. Must be called before passing the scope to a remote container's init method.
webpack share scopes: A Webpack injected global object that holds the initialized share scopes by name. The default key is the one populated by.
container: The object registered by a remote's remoteEntry.js on a global variable (in MF1) or managed internally by the MF2 runtime. Exposes init and get methods.
init sharing: The step in which the host's share scope is initialized and then passed to a remote container, enabling the two sides to negotiate shared dependencies. Must happen before the remote's modules are accessed.
share scope: The registry of modules available for sharing between a host and its remotes. Shared singletons like React are negotiated through the share scope.
singleton: A shared dependency configured to have exactly one instance across the host and all remotes. Sharing must be initialized and negotiated correctly for the singleton guarantee to hold.
exposed module: A module a remote declares in its exposes config and makes available to hosts. Addressed by a path like.
import specifier: The string used in an import call that Webpack resolves to a module. For static remotes, Webpack handles the resolution; for dynamic remotes, the resolution is done manually through the container API.
remoteEntry: The entry file emitted by a remote's build that registers its container and exposes its module graph to hosts. The URL of this file is what changes per environment.
async boundary: A point in the module graph where execution must pause for a Promise to resolve, the mechanism that makes dynamic imports and federated module loading possible.
bootstrap split: The pattern of wrapping the application's main entry point in an to create an async boundary, required when using eager shared modules.
CORS: Cross Origin Resource Sharing. The browser's mechanism for restricting cross origin HTTP requests. Dynamic remotes loaded from different domains require the remote server to include appropriate CORS headers.
error boundary: A React component that catches errors thrown during rendering or in lifecycle methods of its children, preventing the error from propagating up and crashing the whole tree.
suspense: React's mechanism for rendering a fallback while waiting for an async operation (like a lazy loaded component) to resolve.
fallback: The UI rendered by a Suspense or error boundary while the primary content is loading or unavailable.
feature flag: A runtime toggle that controls which variant of a feature (or, in federation, which version of a remote) a user receives.
stale remoteEntry: A situation where the host has cached a remoteEntry.js URL that points to an outdated build, while the backend has deployed a newer version. Can cause version mismatches.
deploy skew: The window of time between when one part of a distributed system has been updated and when the rest catches up. In Module Federation, skew between host and remote versions can cause contract mismatches.
runtime composition: Assembling the final application from independently deployed parts at runtime, as opposed to build time composition where all parts are bundled together.
Module Federation 2.0 (MF2 runtime): The second generation Module Federation implementation, available via, that treats dynamic loading, manifest driven discovery, and plugin based extensibility as first class features.
host: The application that consumes modules from remotes. Owns the shell, routing, and shared context.
remote: An independently deployed application that exposes modules for a host to consume at runtime.
independent deployability: The ability to deploy one part of a federated system without rebuilding or redeploying any other part. The primary architectural value proposition of Module Federation.

Going deeper.

Read:
The Module Federation 2.0 documentation on, specifically the init, registerRemotes, and loadRemote APIs. The MF2 docs are the authoritative source for the first class dynamic loading path.
The original Webpack Module Federation documentation on "Dynamic Remote Containers", the section that covers the manual webpack init sharing / container.init / container.get pattern. Even if you use MF2 going forward, understanding the primitives helps you debug when the abstraction leaks.
Any resource on script injection security, specifically the OWASP guidance on script injection and CSP. The URL as data shift makes this a real concern, not a theoretical one.

Practice:
Take the static remote setup from rung 2 and walk through the entire conversion: remove it from the build config, write a getRemoteUrl function, write the load helper, wire it into a lazy component, wrap with Suspense and an error boundary, and test the null URL branch. The test of the null URL branch is the most important step, do not skip it.
Introduce a second remote registered after a simulated "authentication" step (a button click or a timeout). Confirm it loads correctly and that the share scope is still honored. Then try registering it in the wrong order (import before register) and observe the failure.
Point two different load calls at two different environment URLs (you can simulate this with two local dev servers on different ports) and confirm each one loads its own version of the remote. This demonstrates the single artifact / multi environment promise concretely.

Bridge to rung 6, Loading states, fallbacks, and error boundaries:

Everything in this lesson assumed the dynamic load succeeds. In the real world, it frequently does not. The network can drop, the remote server can go down mid session, the CDN can return a 404 for a renamed chunk, or the remote's JavaScript can throw during initialization. Right now you have a minimal ErrorBoundary that catches whatever the load helper throws. Rung 6 turns that sketch into a real strategy: designing the full failure layer, choosing the right granularity for error boundaries, making fallback UIs that are genuinely useful rather than blank grey boxes, and understanding how Suspense and error boundaries interact at each layer of a deeply nested federated tree. The question shifts from "how do I load a remote dynamically?" to "how do I ensure that one remote's failure can never white screen the host?"


Part 10. Loading Fallbacks Error Boundaries.

L06, Loading States, Fallbacks, and Error Boundaries.
Every federated import is a network call: treat it like one, suspense covers the wait, an error boundary contains the crash, and a real fallback keeps the user informed when a remote goes dark.

Tier: Intermediate Lesson handle: A federated remote wrapped in a loading state plus an error boundary with a real fallback, and a table mapping each failure layer to what the user sees and what gets alerted.

Intuition.

Picture a theater. Your host application is the stage, the show, the lighting, the seats, everything the audience came to see. Each federated remote is a guest performer booked to fill a segment of the show. Most nights they show up, hit their marks, and the audience never thinks about the mechanics. But theater directors plan for the night the guest is late, the night they cancel, and the night they walk on and collapse.

When the guest performer is running late, stuck in traffic, their cab is slow, you don't freeze the stage and stare at the audience in silence. You pull the curtain closed for that one segment and play some music. The audience sees an intentional pause, not a broken experience. That curtain is your loading state.

When the guest calls in sick an hour before showtime, you don't cancel the whole production. You either bring in the understudy (a cached previous version of the remote, or a simplified local fallback component), or you walk out front and tell the audience, "tonight, that segment will be performed differently." The audience is informed and the show continues. That is your fallback.

When the guest walks on stage and, halfway through their act, has a complete breakdown, falls over, and starts screaming incoherently, you do not let that stop the whole show. You have a stage manager waiting in the wings who immediately pulls the curtain on that one segment, escorts the performer off, and signals to the audience that the segment is paused. The rest of the show runs without interruption. The other acts are unaffected. That stage manager is your error boundary.

The thing that separates a resilient federated frontend from a fragile one is whether the director ever planned for these three scenarios. Most teams, when they first wire up Module Federation, plan only for the happy path, the performer shows up and nails it. Then production day arrives, one remote has a bad deploy, and the entire host white screens. Every user, for every team's product, goes down because one team pushed a broken build. That is the failure mode this lesson exists to prevent.

The deeper reframe: in a traditional single build application, an import that fails to resolve is a build error you catch before shipping. In a federated application, the import happens at runtime over the network. That changes the entire contract. The failure mode is no longer "your CI catches it", it is "your user sees it." You have to treat every with the same defensive posture you would give to. You wouldn't write a fetch call with no error handling. Don't write federated imports that way either.

What's actually happening.

The anatomy of a federated import at runtime.

When your host executes a dynamic import against a remote, several distinct network operations happen in sequence, and each one is a potential failure point. Understanding this sequence is what lets you build a rational defensive strategy.

First, the host needs to know where the remote lives. In a static remote configuration, that URL is baked into the host's webpack config at build time. In a dynamic remote (rung 5), it comes from a runtime config, an API call, or an environment variable. Either way, the host needs to construct or retrieve the URL of the remote's remoteEntry file before anything else can happen.

Second, the host fetches the remoteEntry. This is a small JavaScript file (or JSON manifest in MF2) that acts as the container's registration, it declares what the remote exposes and what shared dependencies it expects. This is a cross origin fetch. It can 404. It can time out. It can be served from a CDN that is temporarily unavailable.

Third, the host initializes the share scope. Both host and remote call into the federation runtime to negotiate shared dependencies, this is where version negotiation happens, where singleton enforcement happens, and where version mismatches surface. This step can fail or produce a degraded result if the versions are incompatible and strictVersion is set.

Fourth, the host fetches the actual module chunk, the JavaScript that implements the exposed component or function. In content addressed deployments, these filenames have hashes in them, and those hashes are computed at build time. If a deploy rotated the chunks between when the remoteEntry was fetched and when the chunk is requested, you get a chunk 404.

Fifth, the module evaluates. The JavaScript executes. If the remote has a bug that throws during module evaluation, a bad import, a runtime error at the top level, a failed initialization, this throws.

Only after all five steps succeed do you get a working module. Every one of these steps happens asynchronously, after your host has already rendered. This is why the async boundary matters: the host can't render synchronously with a federated import the way it can with a local one.

Five sequential steps, four distinct failure zones, each one needs its own fallback and its own alert.

Why alone is not enough.

A common first instinct is to wrap the dynamic import in a try/catch and handle the error that way. This works for some failure modes, specifically, anything that causes the promise to reject. But it leaves you exposed in a critical way: a module that evaluates and then throws during React rendering does not reject the promise. It throws synchronously inside the React render cycle, which propagates up the component tree as an unhandled error. Without an error boundary in the React tree, that propagation reaches the root and unmounts the entire application. Try/catch around the dynamic import does not catch errors that happen inside the component after the import resolves.

This is the non negotiable nature of error boundaries in federated React applications: they are not optional defensive coding, they are the only mechanism that can catch synchronous render errors and contain them to a subtree.

Suspense and the loading state.

React's Suspense component is the standard mechanism for showing a loading state while a lazy loaded or dynamically imported component is fetching. When you wrap a component in and that component hasn't loaded yet, it throws a Promise, a specific signal to React that says "I'm not ready yet, show the fallback." React catches that thrown Promise, renders the nearest Suspense boundary's fallback, and retries the suspended component when the Promise resolves.

Federated components work with exactly because they are, mechanically, lazy loaded modules. The pattern looks like:

And the usage:

The critical point is that only works with default exports. If your exposed module uses named exports, you need a wrapper:

While the remote is loading, during the remoteEntry fetch, version negotiation, and chunk fetch, React renders. The user sees intentional pending UI instead of a frozen frame or a blank space. This is the curtain.

The error boundary.

An error boundary in React is a class component that implements componentDidCatch and/or getDerivedStateFromError. When any descendant component throws during rendering, React walks up the tree and hands the error to the nearest error boundary. The boundary can then render a fallback UI instead of the crashed subtree. Everything outside the boundary is unaffected.

The most important behavioral property: an error boundary catches errors in:
The render method of any descendant component
Lifecycle methods of any descendant component
Constructors of any descendant component

It does not catch errors in:
Event handlers (those need their own try/catch)
Asynchronous code outside the render cycle (promises, setTimeout)
Server side rendering
The error boundary component itself

For federated imports, the render time coverage is exactly what you need. A remote that throws during its component render is caught by the nearest boundary.

A minimal error boundary looks like this:

Why a global window error handler is not enough.

window.onerror and are useful for catching JavaScript errors that escape the normal handling chain, a setTimeout callback that throws, a promise that was never given a catch. They are not a substitute for error boundaries because they have no ability to replace part of the React tree with a fallback. By the time a render error reaches window.onerror, React has already unmounted the subtree or entered an inconsistent state. You cannot recover the render from there. The window error handler can still alert your monitoring system (and should), but it cannot contain the blast radius the way an error boundary can. Use both; they do different jobs.

Resetting the boundary for retry.

Once an error boundary has caught an error, it stays in the error state. If the underlying remote recovers, the team deployed a fix, the network blip resolved, the user is still looking at the fallback, and a page refresh is the only escape. This is often acceptable but it can be improved.

Error boundaries can be reset by changing their key prop (which remounts the subtree) or by building a reset mechanism into the boundary itself. A retry button in the fallback UI that resets the boundary state is often a good pattern for federated remotes that may recover:

When the user clicks "Try again," the boundary resets and React re attempts to render the children, which re triggers the import. If the remote is now healthy, it loads normally. If it still fails, the boundary catches again.

Distinguishing the failure layers.

Not all remote failures are the same, and designing good fallbacks and alerts means understanding which layer failed. This is the conceptual setup for rung 7's full distributed system failure catalog, here is the first cut.

Layer 1: remoteEntry fetch failed. The host cannot reach the remote's container at all. The URL is wrong, the remote's CDN is down, there is a network partition, or the remote was never deployed to that environment. The dynamic import either throws a network error or hangs until timeout. The user sees the loading state indefinitely, or the error boundary catches the rejected promise. Alert: remote is unreachable. This is the broadest failure, no functionality from this remote is available.

Layer 2: chunk fetch failed. The remoteEntry loaded successfully, but when the host tries to fetch the actual module chunk, it gets a 404 or network error. This typically happens when a deploy rotated the chunk filenames (content addressed hashes) between when the remoteEntry was fetched and when the chunk was requested. The remoteEntry is stale relative to the chunks. The dynamic import throws. Alert: content addressed chunk is missing, likely a deploy timing issue.

Layer 3: module threw on evaluation. The chunk fetched successfully, but executing it threw an error, a bad import inside the remote, a top level runtime error, a missing global dependency. The dynamic import resolves to a module that then throws when React tries to use it, or throws synchronously during evaluation before React even gets it. The error boundary catches this. Alert: remote module evaluation error, this is a code bug in the remote.

Layer 4: version negotiation failed or degraded. The share scope negotiation produced a mismatch. If was set for a shared dependency, this throws a hard error. If it was not, you may get two copies of a library running simultaneously, which can produce subtle runtime errors, the classic Invalid hook call when two React instances exist. This is the hardest failure layer to detect, because it may not throw at all; it may just produce wrong behavior. Alert: share scope version mismatch, this is a configuration/dependency drift issue.

Each layer deserves a different alert label so your observability tooling can route to the right team. A chunk 404 is a deploy ops problem. An evaluation error is a remote team's code bug. A version mismatch is a shared dependency governance problem. Lumping them all into "remote failed" loses actionable signal.

Fallback craft: the spectrum of options.

The fallback you render inside the error boundary is not just a UX concern, it is a product decision about graceful degradation.

The blank div is the worst fallback. It communicates nothing, looks broken, and gives the user no path forward. Avoid it. If you find yourself writing, ask what the user is supposed to think is happening.

The "temporarily unavailable" message is the minimum acceptable fallback. "This section is temporarily unavailable. Please try again later." It is honest, it is user facing, it is not alarming. For most internal tooling or non critical widgets, this is appropriate.

A cached previous version is the ideal fallback when you can pull it off. If the remote was working an hour ago, and you cached its last successful render or kept a stale copy of its bundle, you can serve that stale version instead of an error message. The user gets degraded but functional instead of broken. This requires deliberate infrastructure (a service worker caching strategy, or a fallback bundle hosted at a stable URL) and is not free to implement, but the UX improvement is significant.

A feature flag hiding the region is the cleanest fallback when the remote is known to be unstable or undergoing a migration. If the host can detect (via the error boundary's onError callback or a health check) that a remote is down, it can toggle a feature flag that hides the remote's section entirely, replacing it with either nothing or a simplified alternative built locally. The user sees a simplified experience rather than an error. The risk is that "hidden" can be mistaken for "deleted" if not monitored.

The right choice depends on the criticality of the remote, the effort available, and whether you have the infrastructure for caching. The minimum you should ever ship is a real message, not a blank div.

The workflow (copy this).

This workflow assumes you have a dynamic remote set up from rung 5, a RemoteWidget loaded via a runtime URL. You will wrap it with Suspense, add an error boundary, build a real fallback, and then simulate each failure layer to confirm graceful degradation.

Step 1: Install or build an error boundary component.

If you are using React 18+, there is no built in ErrorBoundary export from React, you need to write it as a class component or use a library like. The package is a well maintained thin wrapper that adds reset functionality and hook based access. Install it if you don't want to write the class yourself:

If you prefer to own the code, use the RemoteErrorBoundary class shown earlier in this lesson.

Step 2: Build a real fallback component for the remote you're wrapping.

Give it honest copy and (optionally) a retry affordance. For a sidebar widget:

Step 3: Build a skeleton loading component.

This renders while the remote chunk is in flight. Match the approximate shape of the real component so the layout shift is minimal:

Step 4: Wrap the lazy remote import.

Notice the nesting: the error boundary is on the outside, suspense is on the inside. This order matters. If you put Suspense on the outside of ErrorBoundary, a suspension during load passes through the boundary without triggering it, which is correct for loading states. But an error after load also passes through the boundary first, you want the boundary to catch errors, not the Suspense. Outer boundary, inner Suspense, is the correct stacking.

Step 5: Build the reportRemoteError monitor stub.

For now, this can be a console logger. In production, this is where you call Sentry, Datadog, or whatever observability tooling you use. The important thing is that you do it, that you include the remote name, and that you differentiate failure layers when you can:

Step 6: Simulate Layer 1, remoteEntry unreachable.

Stop the remote's dev server (or point its URL at a non existent host). Load the page. Confirm:
You see briefly (or immediately if the fetch fails fast)
The error boundary catches the rejected import
You see with a retry button
The console (or monitoring stub) logs the error with the remote name

Step 7: Simulate Layer 2, chunk 404.

This is harder to simulate in local dev. One approach: after the remoteEntry loads but before the chunk is fetched, intercept the request in a service worker or proxy and return a 404 for the chunk URL. Alternatively, load the remoteEntry, then rename the chunk file on the remote server before the lazy import fires. Confirm the same graceful degradation as Layer 1, the error boundary catches the network error thrown by the failed chunk fetch.

Step 8: Simulate Layer 3, module throws on evaluation.

Add a top level throw to the exposed component in the remote:

Deploy this to the remote (or run it locally with the throw). Confirm the error boundary catches it, the fallback renders, and reportRemoteError fires.

Step 9: Simulate Layer 4, version mismatch.

In the remote's webpack config, change the shared React version to something incompatible with the host, and set. Alternatively, remove the singleton flag so two copies of React load. Confirm either a hard error (caught by the boundary) or an Invalid hook call (which will also propagate as a render error if the component uses hooks).

Step 10: Add the failure layer table (produce the artifact, next section).

Document what you observed during each simulation as the table in the artifact section. This becomes the team runbook for operating this remote.

Produce the artifact.

The wrapped remote component.

The failure layer table.

Fill this out per remote. The "user sees" and "alerted" columns are the runbook for whoever is on call.

Pitfalls.

Pitfall 1: No error boundary, the white screen guarantee

The tell: your host application occasionally goes entirely blank in production, and the error reports trace back to a remote import. The whole page unmounts. Users see a white screen with no explanation and the browser console has an unhandled React error.

Fix: Every federated import must have an error boundary above it in the React tree, scoped to as small a subtree as possible. "I'll add it later" is not a plan, in a federated system, the remote can break independently of the host at any deploy. The boundary must be in place before the remote ships.

Pitfall 2: A fallback that is just a blank div

The tell: the error boundary is present and containing the crash, but the fallback prop is or. Users see a region of the page that simply disappears when the remote fails. They have no idea if it is intentional, if the content is loading, or if something is broken. Support tickets arrive saying "the page is missing something."

Fix: Always write a fallback that communicates what happened and ideally gives the user a path forward. "This section is temporarily unavailable. Try again " is the minimum. Match the approximate layout of the real component where possible so the page doesn't visually collapse.

Pitfall 3: Swallowing the error with no alert

The tell: the error boundary is working perfectly, users see a graceful fallback, the page keeps running, but nobody on the engineering team knows the remote is broken. The remote has been failing for six hours. The on call team finds out from a user complaint.

Fix: The onError callback (or componentDidCatch) is not optional. Wire it to your error tracking service. Include enough context that the alert is actionable: which remote, which exposed module, the error message, the component stack. A contained failure that nobody knows about is still a production incident waiting to compound.

Pitfall 4: One giant error boundary wrapping the entire host

The tell: you have one top level wrapping the whole application. When any remote fails, the entire application is replaced with the fallback. This is marginally better than no boundary (at least it doesn't white screen), but from a user perspective the difference is small, the whole app disappears over one remote's failure.

Fix: Scope each error boundary to the smallest meaningful region it protects. Each independently deployed remote gets its own boundary. A sidebar widget failing should show a fallback for the sidebar widget, not replace the entire page. Think of it as firewall zones: each remote is its own isolated zone.

Pitfall 5: No loading state, the frozen UI

The tell: while the remote chunk is loading, the area of the page where the remote will appear is blank or the surrounding layout jumps unexpectedly when the remote finally loads. On slow connections, users see a visually incomplete page with a sudden appearance of content.

Fix: Always provide a Suspense fallback that approximates the shape of the real component. A skeleton UI, placeholder lines matching the rough size and layout of the content, prevents layout shift and communicates that content is incoming. Even a simple spinner is better than nothing. The Suspense boundary must wrap the lazy loaded component tightly enough that only the loading region shows the skeleton, not the entire page.

Pitfall 6: Not resetting the boundary after recovery

The tell: the remote goes down, the error boundary triggers, users see the fallback. The remote team deploys a fix within minutes. But users who are still on the page continue to see the fallback indefinitely, the boundary is stuck in its error state. The only way out is a full page refresh. Support gets tickets saying "it's still broken" even after the fix is confirmed deployed.

Fix: Build a reset mechanism into the fallback. A "Try again" button that calls resetErrorBoundary  or toggles the boundary's internal hasError state causes React to re attempt rendering the children, which re fires the dynamic import. If the remote is healthy, the component loads. If not, the boundary catches again. For remotes that recover quickly (transient network issues, rolling deploys), this dramatically reduces the time users are stuck on a degraded experience.

Terms used.

async boundary: The point in a module graph where synchronous module resolution ends and a dynamic import (returning a Promise) begins. In federated applications, every cross remote import crosses an async boundary, the module is not available synchronously.

blast radius: The scope of user impact when a component or system fails. An error boundary limits the blast radius of a remote failure to the subtree it wraps, rather than the whole host application.

cached previous version: A fallback strategy where the last known good build artifacts for a remote are preserved and served when the current remote is unavailable. Requires deliberate caching infrastructure (service worker, stable fallback URL, or CDN rule).

chunk 404: A network error that occurs when the host requests a content addressed JavaScript chunk from the remote and receives a 404, typically because the remote re deployed and the chunk hashes changed while a stale remoteEntry was still in use.

content addressed chunk: A JavaScript bundle file whose filename includes a hash of its content, so the filename changes whenever the content changes. Enables long lived CDN caching but creates the stale entry/fresh chunk skew failure mode.

error boundary: A React class component that catches JavaScript errors thrown during rendering in its descendant tree and renders a fallback UI instead of the crashed subtree. The only mechanism that can contain synchronous React render errors.

exposed module: A module declared in a remote's exposes configuration, making it importable by hosts at runtime.

failure layer: A distinct stage in the federated import lifecycle (remoteEntry fetch, chunk fetch, module evaluation, version negotiation) at which a distinct class of failure can occur, each with different causes and appropriate mitigations.

feature flag: A runtime configuration mechanism that hides or shows functionality without a code deploy. Can be used as a fallback strategy: when a remote is detected as unhealthy, the flag hides the remote's region entirely.

fallback: The UI rendered by a Suspense boundary while content is loading, or by an error boundary when a descendant has thrown. In federated applications, the fallback is what the user sees when a remote is unavailable.

host: The application that consumes federated modules from one or more remotes. Owns the page shell and coordinates loading of remote components at runtime.

Invalid hook call: A React runtime error that occurs when hooks are called from a different React instance than the one that rendered the component. In federated applications, this is the signature failure mode of missing on the shared React dependency, two copies of React are running simultaneously.

loading state: The UI rendered while an asynchronous operation (like a federated chunk fetch) is in progress. In React, typically implemented via a Suspense boundary's fallback prop.

Module Federation: A webpack (and now multi bundler) feature that enables runtime composition of separately built and deployed JavaScript modules across host and remote applications.

React.lazy: A React API that wraps a dynamic import and returns a component that can be rendered inside a Suspense boundary. Works with federated imports because they are mechanically dynamic imports.

remoteEntry: The bootstrap file emitted by a remote build that registers the remote's exposed modules and shared dependency requirements. The first thing a host fetches when loading a remote.

remote: An application that exposes one or more modules for consumption by a host at runtime via Module Federation.

share scope: The negotiated registry of shared module instances maintained by the federation runtime. Holds the resolved singleton instances of shared dependencies and is the site of version negotiation.

singleton: A shared dependency configured to have exactly one instance in the page, regardless of how many remotes requested it. Required for stateful libraries like React, React DOM, and global stores.

stale remoteEntry: A remoteEntry that was fetched at one point in time and cached, while the remote's actual deployed chunks have since been replaced by a new deploy. Creates the chunk 404 failure mode.

Suspense: A React component that renders a fallback while one or more lazy loaded children are resolving. Used to display loading states during federated chunk fetches.

version negotiation: The process by which the federation runtime determines which version of a shared dependency to use when multiple versions have been registered in the share scope by different remotes. Governed by requiredVersion, singleton, and strictVersion configuration.

strictVersion: A Module Federation shared dependency configuration option that causes the runtime to throw a hard error when the negotiated version does not satisfy the requesting remote's requiredVersion, rather than silently using a mismatched version.

Going deeper.

Read:
The React documentation on Error Boundaries covers the class component API, what errors are and are not caught, and the mental model for containment. The section on "Granularity" is directly applicable to how you scope boundaries around individual remotes.
The library README covers the FallbackComponent prop API, resetErrorBoundary, onError, and the useErrorBoundary hook, which lets components throw errors into the nearest boundary imperatively.
The Module Federation documentation (both webpack 5 and MF2 / ) covers what the container initialization sequence looks like and where promises are returned vs. thrown, which helps you reason about which failure layers produce rejected promises vs. synchronous throws.

Practice:
Build a wrapper component that accepts remote, module, and fallback props and internally manages the call, Suspense boundary, error boundary, and monitoring call. This generalizes the pattern so you're not copy pasting it for every remote.
Write an integration test that mounts the wrapped remote with a mocked dynamic import that rejects, and asserts that the fallback renders without unmounting the rest of the tree.
Add a service worker to the host that caches the last successful remoteEntry and chunks for a given remote. Test that when the remote goes down, the service worker serves the cached version and the user sees a working (slightly stale) component instead of the error fallback.

Bridge to Rung 7:

Rung 6 gives you the survival skills: you know how to contain a remote failure and show something useful. But "contain and show fallback" is reactive, you're responding to failures as they hit your users. Rung 7 zooms out and asks: what is the full catalog of ways a federated system fails in production, and how do you build infrastructure to detect and mitigate each one before it hits users? You will go deeper on the chunk 404 / stale entry skew (immutable deploys, atomic chunk rotation), CORS failures (a separate failure class from network partitions), the full surface area of shared version drift (not just hard fails but subtle behavioral corruption), and synthetic monitoring strategies that let you detect a remote going dark before real users do. Everything in this lesson was reactive tooling. Rung 7 is the shift to proactive operations.


Part 11. Distributed System Failure Modes.

L07: Failure Modes of a Distributed System in the Browser.
The city of bridges: Federation's nodes deploy independently over the public internet, remote down, broken contract, shared drift, stale entry vs fresh chunk, CORS, vanished chunk, each with a tell, a blast radius, and a mitigation that local dev hides entirely.

Tier: Advanced Lesson handle: A failure mode catalog covering at least six modes, each with the tell, blast radius, and concrete mitigation, plus a local deploy skew reproduction recipe.

Intuition.

Picture a city made of bridges. The bridges connect neighborhoods, islands of functionality built by separate crews on separate schedules. The civil engineering department gave each crew a specification: the join point where your bridge meets your neighbor's must be exactly 4.2 meters wide, steel plate, bolt pattern A. Each crew builds their half independently, inspects it locally, signs off, and ships. Everything looks perfect in each crew's yard.

Then the city opens to traffic. Two bridges meet at a junction that only exists when actual cars drive across from one island to the next. Crew A quietly upgraded their bolting standard to pattern B last Tuesday because it was strictly better and their half worked fine in their yard. Crew B still runs pattern A. The bridge physically connects, but under load, when a real car crosses at runtime, the join vibrates differently, the bolts don't seat, and the junction fails. Neither crew's tests caught it. The failure only exists in the assembled city, at runtime, under real traffic.

Module Federation is that city. Your application is a collection of independently deployed artifacts, a host, one or more remotes, and a set of shared dependencies, woven together at runtime in a user's browser over the open internet. Each team deploys on their own schedule. Each team tests their piece locally, where everything is on the same machine, at the same version, served over the same localhost origin. Local tests are tests inside a single crew's yard. The junction only appears in production.

This lesson is a catalog of the junctions that break and exactly what happens when they do. Six failure modes, each with: the tell (what you see that tells you this specific thing is broken), the blast radius (how much of your app breaks and who notices), and the mitigation (what you do in architecture and operations to prevent it). We'll end with the single most important insight at this rung: deploy skew, one remote on a different version than the host, is not an edge case. It is the steady state of multi team independent deployment. You must test it deliberately, because every local run hides it entirely.

What's Actually Happening.

Reframing: you are running a distributed system in the browser.

When developers first encounter Module Federation, they think of it as a build tool feature, a clever Webpack plugin that lets one bundle consume another bundle's exports. That framing is fine for rungs 1 and 2. By rung 7 it actively harms you, because it makes failure feel surprising.

The correct frame at rung 7: you are operating a distributed system. The nodes in this system are independently deployable artifacts hosted on different origins, potentially managed by different teams, deploying on different cadences. The network is the public internet, asynchronous, unreliable, subject to caching layers you do not fully control. The integration points are runtime, not build time. There is no compiler to catch a mismatch between what team A exports and what team B imports, because team A and team B are compiled separately, by different pipelines, possibly weeks apart.

Every failure mode that has ever plagued distributed systems, unavailable nodes, broken contracts, dependency drift, cache invalidation, CORS, appears in a federated frontend. The difference is that the distributed system lives inside a browser tab, which means failures surface to end users as blank sections, white screens, or silent wrong renders rather than HTTP 503s and server logs.

Let's work through each failure mode precisely.

Failure Mode 1, Remote Down / remoteEntry 404.

What happens mechanically. The host resolves the remote URL, either from a static remotes config baked at build time or from a dynamic runtime resolution, and fires an HTTP request for the remoteEntry file. That request returns a 404 (remote is down), a 502/503 (server is unhealthy), or simply hangs until a timeout (network partition or misconfigured CDN). The host's async import for any module from that remote either throws or never resolves.

The tell. In the browser console you will see a network request for the remoteEntry URL that fails with a 4xx or 5xx, followed almost immediately by a JavaScript error along the lines of or, at the module level, the error your error boundary catches. If no error boundary is in place (see rung 6), the component tree that needed the federated module simply does not render, and depending on where in the tree the failure occurs, you get either a blank section or a full white screen.

Blast radius. Every part of the host that needs any module from the downed remote fails. If the remote serves a navigation shell, the entire application may be unusable. If it serves a single widget on a dashboard, only that widget is gone. The blast radius is shaped by how many distinct surfaces import from the failed remote and where in the tree those imports live.

Mitigation. Three layers working together:

First, implement the error boundary and fallback pattern from rung 6 on every federated import. This is not optional. Without it, a single remote being down can white screen the entire host. With it, the user sees a degraded but functional UI and your product decides what "degraded" looks like.

Second, add health checks and synthetic monitoring on the remoteEntry URL itself. The remoteEntry is a small, frequently fetched file. A synthetic monitor that pings it from multiple geographic regions every minute will surface a down remote before a user files a bug report. This is operationally identical to monitoring an API endpoint. Treat remoteEntry as one.

Third, consider whether your architecture allows for a cached fallback remoteEntry. Some teams version their remoteEntry such that the host can fall back to a known good prior version when the current one is unavailable. This is an advanced pattern with its own tradeoffs (you may serve stale functionality), but for critical remotes it can be the difference between degraded and completely broken.

Failure Mode 2, Breaking Contract Change.

What happens mechanically. A remote team updates an exposed module, a React component, a utility function, an object with methods. They change its interface: rename a required prop, change the shape of what a function returns, remove a method from an exported object. They test it against their own local integration, deploy it, and their CI passes. The host team has not changed their code. The host continues to call the old interface. At runtime, the host fetches the new remote and calls the contract that no longer exists.

The tell. This is the most treacherous failure mode because it has two distinct tells depending on how the change breaks. A hard breaking change, a required prop removed, a function signature incompatible at the call site, produces a JavaScript runtime error that your error boundary catches and surfaces. A soft breaking change, a prop whose name changed but the component renders without it (just incorrectly), or a function that now returns a different shape that the host doesn't explicitly validate, produces a silent wrong render: the UI displays but shows wrong data, missing elements, or incorrect behavior. Silent wrong renders are strictly worse than errors because they pass visual inspection and require end user reports to detect.

Blast radius. Every host surface that uses the changed exposed module is broken. Unlike remote down, the blast radius here is proportional to how widely that specific module is used, not how widely the remote itself is used. A remote might expose ten modules; only one changed; only the hosts using that one are affected. But those hosts may not even know they're affected until users complain.

Mitigation. Treat your exposed modules as public APIs. This is a cultural and architectural shift, not just a technical one. Concretely:

Version the exposed surface. When you must make a breaking change, expose the new version at a new key  alongside the old one, give consumers a migration window, then remove the old one. This is exactly how a public npm package handles breaking changes, and the reason is the same: you do not control who is consuming you or when they can update.

Add a contract test. A lightweight integration test that imports the remote module and asserts the expected interface, prop types, function signatures, return shapes, can run in the host's CI pipeline against the remote's latest build artifact. This is a thin contract test, not a full integration suite, and it catches hard breaking changes before they reach production.

This failure mode ties directly to rung 8: once you have TypeScript type sharing across the boundary (distributing files from the remote), the host's TypeScript compiler becomes a contract enforcer. A prop rename in the remote's exported types produces a type error in the host's compile step. That's a much earlier signal than a runtime error in a user's browser.

Failure Mode 3, Shared Version Drift.

What happens mechanically. Two teams share React through the shared config. Team A (host) is on React 18.2. Team B (remote) upgrades their app to React 18.3 as a routine maintenance bump. They add to their shared config, which is lenient enough that version negotiation at runtime resolves to whichever version loaded first in the share scope. In most cases this works fine, minor versions are compatible. But now team C upgrades to React 19, a major version with breaking changes in the dispatcher internals. Team C's remote loads. Negotiation fails or picks the wrong instance. Hooks fire from different React copies. You get the infamous error, or context values disappear, or effects run at the wrong time, because two separate React dispatchers are active in the same page.

The tell. For major version drift: This warning appears in the console even though your code is structurally correct. It is React's way of telling you that the hook is being called against a different React instance than the component was rendered by. For minor drift that didn't trigger a negotiation error: subtle behavioral differences, context values not propagating correctly across the federation boundary, or effects timing that differs from what you expect.

For the negotiation itself: when Module Federation's share scope resolves a version conflict it cannot satisfy, it will either log a warning (if strictVersion is not set) and load the best available match, or hard fail (if ). The warning is easy to miss in a noisy console. The hard fail surfaces as an error boundary catch.

Blast radius. This depends entirely on which shared dependency drifted. React is the most catastrophic because it is the framework runtime: every component in the host and every federated component depends on the same React dispatcher being the one React. A framework runtime drift can break the entire page. A shared utility library drift might silently produce wrong calculations in only the components that use it.

Mitigation. Govern the shared dependency ranges across teams as a coordinated policy, not as each team's independent decision.

In practice this means: maintain a shared dependency manifest at the platform or infra level. Each team's ModuleFederationPlugin shared config references ranges from that manifest. When a team wants to upgrade a major version of a shared framework, they open a platform level proposal, a migration window is agreed upon, and all teams coordinate the upgrade rather than each shipping independently.

For semver range configuration: use requiredVersion to express what your code actually needs, and be honest about it. If your component uses a React 18 hook that does not exist in React 17, set, not. The stricter the range, the earlier the negotiation failure, and early failure is infinitely better than a silent wrong render.

Pin major versions across the federation. Patch and minor bumps are generally safe to let float. Major version bumps of framework runtimes should be coordinated deploys, not a single team's routine maintenance commit.

Failure Mode 4, Stale remoteEntry vs. Fresh Chunks.

What happens mechanically. A CDN caches the remoteEntry file. A remote team deploys a new version. The CDN serves the old remoteEntry to users who hit a cached edge node. That old remoteEntry contains references to chunk filenames from the previous build, say button.abc123.js. The new deploy has rotated chunk hashes, the button chunk is now button.def456.js. The old abc123 chunk file no longer exists on the origin server (it was deleted or overwritten in the new deploy). The host loads the cached remoteEntry, follows the chunk filename it references, and gets a 404 on the chunk fetch.

The tell. A network request for a JavaScript chunk file (not the remoteEntry itself, but a downstream chunk it references) returns 404. The error surfaces as in the console. Unlike remote down, the remoteEntry fetch itself succeeds, the problem is one level deeper, in the chunks the entry references.

Blast radius. Any module that lives in the affected chunk is unavailable. If the remote uses aggressive code splitting, a single chunk failure might only break one federated module. If the remote bundles most of its exposed modules into a single chunk, the failure affects everything the remote exposes.

Mitigation. This failure mode has a clean, principled solution: separate caching strategies for mutable and immutable files.

Chunk files are content addressed, their filename contains a hash of their content (button.def456.js). A given filename will always contain exactly that content, forever. These files should be served with long lived immutable cache headers. They should never be deleted or overwritten after deploy. When content changes, the hash changes, the filename changes, and the old file remains available for any clients that still reference it.

The remoteEntry file, on the other hand, is a mutable pointer, it changes on every deploy and always points to the current set of chunk filenames. It must be served with short or zero cache ( or ). Every client fetch of the remoteEntry should hit the origin (or a very short lived CDN cache), so clients always get the current pointer.

The invariant you're enforcing: a remoteEntry and the chunks it references must always be contemporaneous. If you let the CDN serve a stale remoteEntry, you must ensure the chunks it references are still available, which means keeping prior build chunks around indefinitely (or at least for the cache TTL of the entry). Immutable content addressed chunks with infinite retention cost essentially nothing in storage and eliminate this entire failure mode.

Failure Mode 5, CORS Blocks the Cross Origin Fetch.

What happens mechanically. The remoteEntry and its chunks are served from a different origin than the host (a different domain, subdomain, or port). Browsers enforce the same origin policy on script fetches initiated by Module Federation's dynamic import machinery. If the remote's server does not include the correct header, either because it was never configured, or because the production origin wasn't added to an allowlist that was only tested with localhost, the browser blocks the response before JavaScript ever sees it.

The tell. The browser console shows a CORS error: The network tab shows the request made but the response blocked. No JavaScript code you write can catch this error, it is enforced by the browser before the response body is exposed to your script context.

Blast radius. Complete: the remote is entirely unavailable to the host. Every federated module from that remote fails to load. Your error boundary can catch the downstream module load failure, but the CORS block is not catchable by application code.

Mitigation. Configure CORS headers on every asset server that serves federation artifacts, remoteEntry files and chunk files. The configuration must be:
Explicit about which origins are allowed. A wildcard  works for public, unauthenticated assets. For assets that require credentials, you must specify the exact origin.
Validated in every environment, not just production. A common failure pattern: CORS is configured correctly in production but not in staging, so integration tests in staging don't catch a misconfiguration that was deployed but not yet manifesting.
Applied to both the entry file and the chunks it references. A CORS header on remoteEntry but not on the chunk files produces a failure that surfaces one level deeper than the entry fetch, which can be confusing to diagnose.

The operational practice is to add CORS validation to your remote's deployment verification. After a deploy, verify from an external origin (a staging host, a synthetic monitor) that the remoteEntry and a representative chunk are fetchable with the correct headers present. This takes minutes to set up and eliminates a class of prod only failures.

Failure Mode 6, Vanished Hashed Chunk on a Non Immutable Deploy.

What happens mechanically. This is a close sibling of Failure Mode 4, but the cause is different: not a stale cached entry pointing to old chunks, but a deploy strategy that actively deletes or replaces old chunk files. Some CI/CD pipelines upload the new build to the same S3 bucket prefix and delete files that are not in the new build. For a traditional SPA this is fine, once the new deploy is live, all clients are directed to the new HTML and new bundles. But federated remotes are different: the host may have fetched the current remoteEntry seconds before a new deploy rotated it, and is now mid session trying to lazy load a chunk from the previous build that was just deleted.

The tell. Indistinguishable from Failure Mode 4 in what the browser shows, a chunk 404 on a dynamically loaded module. The distinction lies in the root cause: here the entry itself may be fresh (or freshly fetched), but the chunk it references was deleted by the deploy pipeline rather than rotated by a hash change. If you notice the 404 occurs on chunk filenames that match the current remoteEntry's references rather than stale ones, the deploy pipeline is the culprit.

Blast radius. Same as Failure Mode 4: any module in the deleted chunk is unavailable to in flight sessions during and immediately after a deploy.

Mitigation. Immutable deploys. The full principle: never delete a build artifact from your artifact store until you are certain no client is referencing it. For federated remotes this means:

Keep prior build artifacts around for at least the duration of the longest realistic user session (a pragmatic but team specific number, often hours rather than days). Configure your deploy pipeline to upload new build artifacts without deleting old ones. Many storage backends support lifecycle policies that can automatically expire old artifacts after a retention window.

The deeper mitigation is the same as for Failure Mode 4: content addressed chunks with long lived immutable cache headers, stored indefinitely. Once you commit to this pattern, both failure modes become impossible. The chunk file button.abc123.js is a permanent artifact. It lives as long as your storage lives. You only serve it if a client requests it. Storage cost is negligible. The benefit is that in flight sessions always complete successfully regardless of what deployed after the session started.

The Core Insight: Deploy Skew Is the Steady State.

All six failure modes share a property that makes them invisible in local development: they require deploy skew, a condition where the host and remote are running different versions at the same time. In local dev, every remote is served from a local build on the same machine, at the same version, simultaneously started. There is no CDN. There is no independent deployment pipeline. There is no cross origin fetch. The only version negotiation that happens is the one you deliberately test.

In production, deploy skew is not an edge case. It is the steady state. At any given moment:
The host may be running version N while a remote just deployed version N+1 (the window between when the remote deployed and when the host is next deployed, which could be days).
A user's browser may be holding a cached copy of the host's HTML and JavaScript from version N 2, loading remotes from version N (they haven't hard refreshed in a while).
An in flight session started before a remote deploy and is now lazy loading modules from the post deploy artifact store.

The multi team deployment model that Module Federation enables, the independence that is the entire reason to use it, inherently creates a state space where every combination of host and remote versions that could co exist in production will co exist in production, for some users, at some time. Your local tests only ever cover the single point in that space where all versions are current and identical.

This means you must deliberately test deploy skew. You must build and run your host against a prior build of your remote and verify that degradation is graceful. You must build and run a remote with an incremented major version of a shared dependency and verify that the negotiation warning/error is caught and handled. These tests are not exotic, they are exactly the scenario your application will face continuously in production.

The workflow section covers how to construct a local skew reproduction.

The Workflow (Copy This).

Step 1: Enumerate your remotes and their exposed modules.

List every remote your host consumes. For each remote, list the exposed module keys it imports. This is your catalog seed. If you don't have this in a document yet, it belongs in one.

Step 2: For each remote, identify the shared dependencies it contributes.

Check the shared config for each remote. Note which dependencies are shared as singletons, what requiredVersion ranges are declared, and whether strictVersion is set. This tells you the surface area for Failure Mode 3.

Step 3: Build the failure mode catalog (see artifact below).

For each of the six failure modes, fill in: Is this mode possible in your deployment topology? What would the tell look like in your app specifically? What is the blast radius given your component tree? What mitigations are already in place, and what is missing?

Step 4: Set up a local deploy skew reproduction.

This is the most important step and the one most teams skip. Here is the recipe:

Reproduce Failure Mode 1 (remote down):
Start the host. Don't start the remote server. Observe the error boundary behavior. This takes thirty seconds.

Reproduce Failure Mode 2 (breaking contract):
In the remote, rename a required prop on an exposed component. Build the remote. Point the host at the built remote artifact (adjust the remotes URL to point at a local file server or a build output directory). Reload the host. Observe whether you get a hard error or a silent wrong render.

Reproduce Failure Mode 3 (shared version drift):
In the remote's shared config, temporarily set a different major version requiredVersion for React (e.g., while the host provides React 18). Build the remote. Load both. Observe the console for negotiation warnings. If you use, observe the hard failure.

Reproduce Failure Mode 4/6 (stale entry / vanished chunk):
Build the remote once. Serve the build output from a local static file server. Note the chunk filenames in the built output. Delete one of the chunk files the remoteEntry references. Reload the host. Observe the chunk 404. This directly simulates a deploy pipeline that deletes old artifacts.

Reproduce Failure Mode 5 (CORS):
Serve the remote from a local static server on a different port than the host (e.g., host on port 3000, remote on port 4001, with no CORS headers on the static server). Observe the CORS block in the console.

Step 5: Add mitigations and re run each skew scenario.

For each failure mode you reproduced, add the corresponding mitigation (error boundary, contract version, range governance, immutable deploy config, CORS headers). Re run the scenario. Confirm graceful degradation or elimination of the failure.

Step 6: Add remoteEntry health checks to your monitoring.

Set up synthetic monitors on every remoteEntry URL across every environment. A basic HTTP GET returning 200 with the correct Content Type. Alert on anything else. This is two hours of work and gives you faster detection than any user report will.

Produce the Artifact.

Below is the failure mode catalog template. Fill one row per mode. Add rows for any additional modes specific to your deployment topology.

Pitfalls.

Pitfall 1: Only testing all same version locally

The tell: your CI suite runs every remote at the same version the host was built against, all served from localhost, all started simultaneously. Tests pass. Production breaks two days after a remote team deploys.

Fix: add a dedicated skew test run to your CI pipeline. Build the host against the prior version of each remote's artifact (version N 1 of the remote, current host). Assert that error boundaries render and no white screens occur. This is not a full integration test, it is a degradation test. It should be fast and it should be mandatory.

Pitfall 2: No contract versioning on exposed modules

The tell: a remote team renames a prop, deploys, and the first signal is a user bug report. The team didn't think of their exposed modules as a public API because they're "internal" to the company.

Fix: establish the rule before the first breaking change ships. Exposed modules are public APIs. They are versioned. Breaking changes go through a deprecation + migration window. This is a team agreement, not just a config change. Write it down and link it from the remote's README.

Pitfall 3: Ungoverned shared dependency ranges

The tell: teams independently bump the React major version in their own apps. Each team's app works fine. The federated integration produces only when a user navigates from a page served by the host to a section served by a remote, or more confusingly, only for users who happen to lazy load a remote after a certain point in their session.

Fix: treat shared framework runtimes as a platform level concern. One place defines the allowed version range. Teams opt into upgrades together. Minor bumps are fine to float; major bumps require coordination. If you have a platform engineering team, this is their responsibility. If you don't, appoint a federation steward.

Pitfall 4: Mutable / non content addressed deploys

The tell: you deploy a new remote. In flight user sessions start getting chunk 404 errors. Your deployment pipeline uploads new files to the same key names as the old files, overwriting them. Or it deletes files not present in the new build. Either way, a client holding a reference to an old filename gets a 404.

Fix: content address your chunk outputs (Webpack and Rspack do this by default with in the filename template, verify this is enabled). Configure your deployment pipeline to add new artifacts without deleting old ones. Serve chunks with. This is a deploy pipeline configuration change, not a code change.

Pitfall 5: Trusting the CDN cache for remoteEntry

The tell: a remote team deploys a fix. Users continue to see the broken behavior for an unexpectedly long time. Investigation reveals the CDN is serving a cached copy of the old remoteEntry with a long max age. The fix is deployed but unreachable.

Fix: remoteEntry must be served with (or ). It is a mutable pointer file, not an immutable artifact. It must be fresh on every load. The performance cost is one small HTTP request that either returns 304 Not Modified or the new entry. This is negligible. Never apply long lived cache headers to the entry file.

Pitfall 6: No monitoring on remote entries, no alerting on deploy failures

The tell: a remote entry file starts returning 404 after a misconfigured deploy. No alert fires. The first signal is a user support ticket hours later. By then, many users have seen a broken experience.

Fix: add synthetic monitoring to every remoteEntry URL in every environment. A monitor that fires an HTTP GET every minute and alerts on non 200 responses costs effectively nothing and gives you a detection window measured in minutes rather than hours. Add this to your deploy runbook: a new remote's entry URL must be registered in monitoring before the remote is considered deployed. Treat remoteEntry availability as a service level indicator.

Terms Used.

blast radius: The scope of breakage from a given failure, how many users are affected, how much of the UI is unavailable, and whether the failure is isolated to a section or cascades to the full page.

breaking change: A modification to an exposed module's public interface, prop names, function signatures, return shapes, exported object structure, that causes existing callers to fail or behave incorrectly without any change on their side.

cache invalidation: The process of ensuring that a caching layer (CDN, browser cache) serves fresh content after the underlying resource changes. For federation, this is the split between mutable entries (which must not be cached long) and immutable chunks (which should be cached indefinitely).

chunk 404: A network error where a dynamically loaded JavaScript chunk file referenced by a remoteEntry cannot be found at its expected URL, typically because the deploy pipeline deleted it or because a stale entry references a filename from a prior build.

content addressed chunk: A JavaScript bundle file whose filename includes a hash of its content, ensuring that the filename uniquely identifies the content and that any change in content produces a new filename. Enables safe indefinite caching.

contract versioning: The practice of treating an exposed module's interface as a versioned public API, with explicit versions for breaking changes and migration windows for consumers.

CORS (Cross Origin Resource Sharing): A browser security mechanism that requires servers to explicitly permit script fetches from origins other than their own via headers. Relevant to federation because remotes are typically served from different origins than the host.

deploy skew: The condition where a host application and one or more of its remotes are running different versions simultaneously. The steady state of multi team independent deployment, not an edge case.

exposed contract: The public interface of an exposed module, its exported types, prop shapes, function signatures, that consuming hosts depend on and that must be treated as stable across independent deployments.

exposed module: A module that a remote declares in its exposes config, making it importable by hosts at runtime via the remote's share scope.

failure layer: The point in the federation stack at which a failure surfaces: network layer (CORS, 404), module load layer (chunk missing, entry unreachable), or application layer (runtime error, silent wrong render).

health check: An automated, low overhead request to a service endpoint, in this context, a periodic HTTP GET to the remoteEntry URL, used to verify availability before users report failures.

immutable deploy: A deployment strategy where build artifacts, once published, are never overwritten or deleted. New deploys add new artifacts; old artifacts remain available for clients that reference them.

Invalid hook call: A React error indicating that a hook was called using a different React instance than the component rendering it, the most common symptom of shared version drift when React is duplicated in the share scope.

mitigation: An architectural, operational, or configuration practice that either prevents a failure mode from occurring or reduces its blast radius when it does occur.

remoteEntry: The primary artifact a remote exposes, a small JavaScript file that acts as a manifest and bootstrap for the remote's share scope and exposed modules. It is fetched by the host at runtime to initiate federation.

share scope: The runtime namespace in which federated applications negotiate and share singleton dependency instances. All participants (host and remotes) contribute to and consume from a named share scope, typically.

shared version drift: A condition where different remotes in a federation have declared or deployed incompatible versions of a shared singleton dependency, causing version negotiation in the share scope to fail or produce a degraded result.

singleton: A shared dependency configured with, meaning only one instance of it is allowed in the share scope regardless of how many federation participants declared it.

stale remoteEntry: A cached copy of a remoteEntry file that references chunk filenames from a prior build, served to clients after a new deploy has rotated those chunk filenames. Causes chunk 404 errors for affected clients.

synthetic monitoring: Automated, scripted tests that continuously make real requests to production endpoints (such as remoteEntry URLs) to detect failures faster than user reports would.

tell: The observable symptom, in the browser console, network tab, or application UI, that identifies which specific failure mode is active, as distinct from other failure modes with similar surface level symptoms.

version negotiation: The process by which Module Federation's runtime resolves which version of a shared dependency to use when multiple participants have contributed different versions to the share scope, governed by requiredVersion and strictVersion settings.

Going Deeper.

Read:

The failure modes in this lesson are best studied by reading distributed systems literature alongside federation documentation. The fallacies of distributed computing (L. Peter Deutsch et al.) enumerate eight assumptions that engineers make about networks that are always wrong. Every one of them applies to federation: the network is not reliable, latency is not zero, bandwidth is not infinite, the network is not secure, topology does not change, there is not one administrator, transport cost is not zero, and the network is not homogeneous. Reading these in the context of federation will sharpen your mental model considerably.

For the contract versioning mitigation (Failure Mode 2), read about semantic versioning and particularly about the distinction between a library's public API and its internal implementation. Your exposed modules are libraries. The SemVer specification's definition of a public API applies directly.

Practice:

Build a three app federation: a host and two remotes. Deliberately introduce each failure mode one at a time using the skew reproduction recipe in the workflow. For each, confirm your error boundaries catch it gracefully. Then add: a synthetic monitor script that pings both remoteEntry URLs, a contract test in the host's test suite that imports the remote and asserts prop shapes, and a deploy script that retains old build artifacts instead of deleting them. You now have a federation setup that is genuinely production ready in ways that most first implementations are not.

Bridge to Rung 8, Types, Observability, and Sourcemaps:

Rung 7 identified that breaking contract changes (Failure Mode 2) are the hardest to detect because they can produce silent wrong renders rather than hard errors. Rung 8 addresses this directly with two complementary tools.

First: type sharing. When a remote distributes its exported TypeScript declaration files  alongside its remoteEntry, the host's TypeScript compiler can statically check that it is calling the correct interface. A prop rename in the remote becomes a compile time type error in the host before either artifact is deployed. This eliminates the class of undetected breaking changes that only surface at runtime.

Second: observability. When a federated error does reach runtime, whether from a contract violation, a version negotiation failure, or a network problem, the stack trace in your error monitoring tool points at a minified chunk from an unknown remote at an unknown version. Rung 8 covers how to serve sourcemaps for federated chunks, how to tag errors with the remote's name and build ID at the error boundary, and how to make a stack trace from a federated error as readable and attributable as one from a monolith. The combination of types (catching contract breaks early) and observability (making runtime failures debuggable) is what separates a federation that a team can confidently operate from one that is a production mystery.


Part 12. Types Observability Sourcemaps.

L08: Types, Observability, and Sourcemaps Across the Boundary.
A boundary that works but can't be typed or debugged is a liability: distribute remote as a versioned contract, serve sourcemaps, and tag every error with remote name and version so a federated stack trace is attributable and readable.

Tier: Advanced Lesson handle: Type sharing set up for one exposed module so the host gets real types, plus error attribution so a thrown error reports the remote name, version, and a readable sourcemapped stack.

Intuition.

Imagine a factory that assembles precision machinery. One of its suppliers ships a critical component every week, a custom actuator that slots into the main housing. Early in the relationship, the supplier also sent a detailed spec sheet: dimensions, tolerances, thread pitch, expected load ratings. The factory engineers could check the part against the spec before it ever touched the assembly line. If the supplier quietly changed the thread pitch between shipments, the spec sheet would flag the mismatch. The line would catch it in QA, not when the machine seized under load in a customer's plant.

Now imagine the supplier stops sending spec sheets. They still ship the part. It might fit. It might not. You find out on the line.

That is exactly what happens when a remote module has no TypeScript declarations. The host imports it at runtime, it arrives, and if the shape has drifted since the last time anyone manually checked, you find out in production. There is no build time verification because the bundler has no types to check against. The import specifier resolves to any, and any is the TypeScript equivalent of "trust me, it fits."

The second half of the analogy is about what happens when that part fails in the field. A field engineer gets a crash report. The serial number has been filed off the component. The report says the machine broke, but it doesn't say which supplier, which batch, which revision. The engineer has to disassemble the entire machine, identify every part by inspection, and guess. That is a federated stack trace without error attribution: a minified, anonymous explosion somewhere in a distributed system, with no provenance attached.

A boundary that works but cannot be typed or debugged is not a finished boundary, it is a liability deferred. This lesson is about closing both gaps: give the host a typed contract for what the remote exposes, and ensure that when anything goes wrong across that boundary, the error report tells you exactly which remote, which version, and which line of real source code was responsible.

What's actually happening.

The type gap and why it exists.

When you write a standard import in TypeScript, the TypeScript compiler resolves the path, reads the type declarations for that module, and gives you static analysis, autocomplete, and type checking. This works because the compiler has physical access to the source or its declarations at build time.

Module Federation breaks this assumption entirely. A federated import like is resolved at runtime, not at build time. The bundler emits a dynamic call that will, some time after the page loads, reach out over the network, fetch the remoteEntry, and pull in the module's chunk. The bundler has no idea what shape Button exports, because the remote's source lives in a completely different build artifact that was compiled separately and may not even exist yet when the host is built.

The result: is typed as any unless you do something explicit about it. TypeScript stops helping you the moment you cross the boundary.

This is not a theoretical annoyance. It means:
Props passed to a remote component are never checked. Remove a required prop from the remote and the host compiles clean, then breaks at runtime.
Return types from remote utility functions are unknown. A remote that once returned can silently start returning after a refactor, and the host's code will happily dereference into a runtime error.
Autocomplete disappears. Every interaction with a remote module is a leap of faith backed by nothing but a developer's memory.

The two approaches to distributing types.

There are two broad strategies for getting types from the remote to the host. They are not mutually exclusive; mature teams often use both together.

Strategy 1: Publish types as an npm package.

The remote team publishes a package, often scoped, like, that contains only files and an index.d.ts barrel. The host adds this package as a devDependency. TypeScript resolves the federated import through a module declaration in the host's type configuration that maps to the corresponding type from the package.

You write a declaration file in the host (or in the types package itself) that looks something like this:

The host's tsconfig.json includes this file in its include array or via typeRoots, and suddenly has a real type.

The advantage of this approach: it works with any version of Module Federation, any bundler, and requires no special tooling. The disadvantage: it is manual and creates a second artifact that must be published, versioned, and kept in sync with the runtime remote. If someone deploys a new remote but forgets to publish the types package, the host's types are stale. Worse, the host will compile fine, the old types don't error, but the runtime behavior and the type contract no longer match.

Strategy 2: Automatic type generation and distribution.

Module Federation 2.0 introduced a type sharing mechanism in its plugin ecosystem. The core idea: at build time, the remote runs tsc (or a similar mechanism) to emit files for its exposed modules, and makes those declarations available alongside the remoteEntry. The host side plugin fetches those declarations at build time (or when you run a type fetching command) and drops them into a local directory that TypeScript can pick up.

The tooling involved is evolving, and the exact plugin names and option shapes vary between the Webpack, Rspack, and Vite integrations. The important conceptual points, which you can verify against current documentation for whichever stack you're using, are:
The remote plugin takes responsibility for generating declaration files from its exposed modules as part of the build.
The host plugin takes responsibility for fetching those files and writing them somewhere TypeScript can see them.
This creates an automatic pipeline: when the remote ships a new version, the host can pull fresh types without anyone manually publishing an npm package.

The advantage of this approach: it removes the manual step and makes type sync automatic. The disadvantage: it adds tooling complexity, can slow builds, and is only available in the MF2 ecosystem. It is also worth being clear eyed that the types generated by automated tooling are only as good as the source. If the remote team writes loose types internally, the distributed declarations will reflect that looseness.

In practice, many teams start with the manual npm package approach because it is simple and predictable, then adopt automated distribution as the number of remotes grows and the manual approach becomes burdensome. Neither approach is universally correct.

Types are the contract.

This cannot be said strongly enough: in a federated system, the TypeScript type for an exposed module is not a developer convenience, it is the contract between two independently deployed codebases.

In a monorepo or single build, a breaking change to a component's props is caught immediately. TypeScript errors appear, the build fails, the developer fixes the callsites before anything ships. The type system acts as an automated contract enforcement layer, and it fires the moment the contract is violated.

In Module Federation, the remote and host are built separately. If the remote team removes a required prop, renames a function, or changes a return type, their build succeeds. If the host's type declarations are stale (or absent entirely), the host's build also succeeds. The break is invisible at build time and surfaces at runtime in production. This is the breaking contract failure mode discussed in rung 7, but now compounded by the absence of any static check.

The discipline this demands: treat type changes in exposed modules with the same rigor as runtime API versioning. Removing a prop from an exposed component is a breaking change. Making a previously optional prop required is a breaking change. Changing the shape of a return type is a breaking change. Widening or narrowing a union type in a way that breaks downstream assumptions is a breaking change.

This means:
Version your types in lockstep with your runtime versioning. A semantic version bump that accompanies a breaking type change is the signal the host team needs to know they must update their callsites before upgrading.
Document the contract explicitly. The file for an exposed module should be treated as public API documentation, not an implementation detail.
Consider making breaking changes in a backward compatible way: add the new prop alongside the old one, deprecate the old one, and only remove it in a subsequent major version. This buys the host team time to migrate without a hard cutover.

A type that silently widens, a string becomes, or a prop that silently disappears will not generate a build error on a consumer with stale types. It will generate a runtime error in production, potentially at an arbitrary point after the remote was deployed. The lag between deployment and discovery can be hours or days in low traffic paths.

The observability gap.

Type safety protects you at build time. Sourcemaps and error attribution protect you at runtime. These are separate concerns and both are necessary.

When a remote module throws an error in production, the error event handler in the host's monitoring infrastructure captures a stack trace. In an un federated monolith, that stack trace points to a specific file and line in a single codebase. The team responsible for that file owns the bug.

In a federated system, the stack trace crosses at least two codebases. The error might originate in code that was loaded from a remote, but the error handler lives in the host. The stack frames that came from the remote are frames from a chunk the host fetched at runtime, a file the host's error reporter may know nothing about. Unless you have done explicit work to solve this, what you get is:
A minified stack trace with frames from multiple unknown origins.
No indication of which remote emitted the offending frame.
No indication of which version of that remote was running at the time.

The team that saw the alert (typically the host team, because it's their monitoring dashboard) cannot attribute the error to the team that owns it (the remote team). The team that owns it doesn't get the alert. The serial number has been filed off.

Sourcemaps across the boundary.

Sourcemaps translate minified, bundled code back into readable source, original filenames, original line numbers, original variable names. Every serious production deployment generates sourcemaps. The question in a federated system is where those maps live and who can access them.

Each remote is an independently built artifact. Its chunks are minified separately from the host. The sourcemaps for those chunks are produced by the remote's build pipeline and, by default, live wherever the remote's build output lives, a different origin, a different deployment, potentially a different team's infrastructure.

For a minified frame from a remote chunk to resolve in your error monitoring tool, that tool needs to be able to fetch the sourcemap for that chunk. There are two common patterns:

Serve sourcemaps publicly alongside the chunks. The remote's chunks are hosted at, say. The sourcemap lives at, referenced by the comment at the end of the chunk. The monitoring tool follows that reference and resolves the frames.

The convenience of this approach is that it requires no extra upload step. The risk is that sourcemaps expose your original source code, including comments, variable names, and sometimes logic, to anyone who fetches the file. Whether this is acceptable depends on your threat model and how sensitive the code is.

Upload sourcemaps to your monitoring service and serve chunks without inline references. Most professional error monitoring services (Sentry, Datadog, Bugsnag, and others) have CLI tools and SDKs for uploading sourcemaps during the build pipeline. You upload the maps alongside a release identifier, and the monitoring service uses those internally to resolve frames, the maps never need to be publicly accessible. The chunks omit the comment (or point to a path that returns 404 for public requests) so the maps stay private.

For federated systems, this second approach requires each remote team to run their own sourcemap upload as part of their build and deploy pipeline, against the same monitoring organization as the host. This is an organizational coordination requirement, not just a technical one.

The practical point: if the remote team doesn't serve or upload sourcemaps, frames from remote chunks will be unresolvable minified noise to anyone debugging them. This is not a hypothetical, it is the default state for any remote that hasn't explicitly addressed sourcemaps.

Error attribution: tagging errors with provenance.

Sourcemaps tell you which line of source code failed. Error attribution tells you which remote and which version was running. These answer different questions and you need both.

Consider this scenario: your monitoring dashboard shows a spike in errors. The stack trace, even with sourcemaps resolved, shows a component that is used in three different remotes. Without attribution, you cannot tell which remote is the culprit. You might spend an hour looking at the wrong team's codebase.

Attribution means embedding provenance metadata, remote name, build identifier, version, into the error context so that every error event carries the information needed to route it to the right team and correlate it with the right deployment.

The mechanism varies by monitoring tool, but the pattern is consistent: when a remote loads, capture its identity and attach it to the error reporting context. In MF2's runtime plugin system, there are lifecycle hooks that fire when a remote is initialized. This is the right place to capture the remote's name and version and attach them to your monitoring SDK's scope or context.

A simplified, generic illustration of the pattern:

The exact API surface of MF2 runtime plugins has been evolving, check the current documentation for your specific version rather than copying hook names verbatim. The intent here is to illustrate the insertion point: runtime hooks around remote loading give you a clean place to capture identity and annotate errors.

Beyond the plugin hook, you should also embed provenance in the remote's remoteEntry itself. One common pattern: include a version and buildId field in the remote's exposed manifest or as a non executed export from the entry. The host can read these at load time and store them for later error attribution.

The standard to hold.

The operational bar for a federated system is: no error should reach you without telling you which remote, which version, and which line.

If an error report omits the remote name, you cannot route it to the right team.
If it omits the version, you cannot correlate it with a deployment and establish whether a recent rollout caused it.
If the stack trace is unresolved minified noise, you cannot identify the line and the fix will take substantially longer.

Any federated error that falls short of this standard is a debugging liability. The cost of that liability compounds with scale: more remotes, more teams, more independent deployments, and the probability of an ambiguous error that consumes hours of the wrong people's time grows rapidly.

The workflow (copy this).

Goal: Give the host real TypeScript types for one exposed module, and ensure that when that module throws in production, the error report names the remote, its version, and a readable line of source.

Step 1, Audit what the host currently sees.

Open your host project and write a test import:

Hover over MyComponent in your editor. If it says any, you have the type gap. If TypeScript errors on the import path entirely, you may also need a module declaration.

Step 2, Choose your type distribution strategy.

For a single remote in a smaller team: use the manual npm package approach. Create a package with files for each exposed module.

For multiple remotes in a larger organization, or if you are already on MF2: evaluate the automated type plugin available in your toolchain. Read the current documentation for whichever MF2 adapter you use (webpack, rspack, or vite) to understand the current plugin API and configuration.

Step 3, Author or generate the for the exposed module.

If going manual, run in the remote project to emit files, then package and publish them.

If going automated, configure the remote side plugin to emit type declarations as part of the build. The host side plugin should be configured to fetch them. Verify by checking that a types directory in the host project is populated after running the host's type fetch command or build.

Step 4, Wire the types into the host.

Add a declaration file to the host project (if manual):

If using automated distribution, the plugin may generate this file for you. Either way, ensure tsconfig.json picks it up.

Step 5, Verify the types are live.

Go back to your test import. Hover over MyComponent again, you should now see the real type, not any. Test autocomplete on the component's props. Intentionally pass a wrong prop type and confirm TypeScript errors at the callsite.

Step 6, Configure sourcemap output for the remote.

In the remote's bundler config, ensure devtool (webpack/rspack) or the equivalent sourcemap setting (vite) is set to an appropriate sourcemap mode for production, typically something that emits separate files rather than inlining them or omitting them.

Decide whether to serve publicly or upload to your monitoring service. If uploading, add the monitoring SDK's CLI to the remote's CI pipeline and run the upload step after the build, keyed to the same release identifier the host uses.

Step 7, Embed version and build ID in the remote.

In the remote's build configuration, inject the package version and a build identifier (commit SHA, CI run ID, or timestamp) into the bundle:

Expose these as a lightweight module if you want the host to read them at load time:

Step 8, Add the attribution hook in the host.

At host initialization, after loading each remote, read its meta and attach it to your monitoring context. The exact mechanism depends on whether you are using MF2 runtime plugins, a dynamic remote loader, or manual loadRemote calls. The pattern in all cases is the same: capture identity at load time and propagate it to the error reporting scope.

Step 9, Test the full attribution pipeline.

Add a deliberate throw in the remote module:

Deploy to a non production environment where sourcemaps are configured. Trigger the error. Check your monitoring dashboard:
Does the error show the remote name?
Does it show the version or build ID?
Does the stack trace resolve to a readable filename and line number?

If all three are yes, the pipeline is working. Remove the test throw.

Step 10, Document the checklist and enforce it for new remotes.

Add the checklist (see next section) to your federation onboarding documentation. Every new remote should meet this bar before its first production deployment.

Produce the artifact.

The artifact for this lesson is two things: a type sharing setup note for one exposed module, and an error attribution hook. They are captured in a template you can adapt for your specific stack.

Type sharing setup note (adapt per remote)

Error attribution hook (generic, adapt to your MF2 plugin API)

Checklist: what every federated error report must contain

Pitfalls.

Pitfall 1: Shipping remotes as any typed

The tell: resolves to any in the host. Props are not checked. Autocomplete does not work. TypeScript is silent when the remote's exported shape changes.

Fix: Add at minimum a hand authored declaration in the host for each consumed remote module. This takes less than five minutes per exposed module and immediately restores type safety. Treat this as a prerequisite for declaring a federated integration complete, not a nice to have.

Pitfall 2: Treating type changes as non breaking

The tell: a remote developer renames a prop, changes a function signature, or makes an optional field required, and treats it as a small internal change, not a breaking one. The types package is not bumped. The host compiles clean. Production errors appear after the remote deploys.

Fix: Enforce in code review and team norms that any change to an exposed module's public API, the type that the host observes, is a breaking change until proven otherwise. Add an explicit section to the remote's contributing guide. Consider using a tool that automatically detects breaking changes in diffs as part of CI.

Pitfall 3: No sourcemaps in production

The tell: an error in a remote chunk produces a stack trace with frames like. Nobody can read it. The team that owns the code cannot find the line. Debugging takes hours instead of minutes.

Fix: Make sourcemap generation non negotiable in the remote's build config. Decide once on the distribution strategy (serve publicly or upload privately) and automate it in CI. Treat a remote that ships without sourcemaps the same as a remote that ships without tests: not production ready.

Pitfall 4: Errors with no remote or version tag

The tell: your monitoring dashboard shows an error that originated in federated code, but the error event has no federation.remoteName tag. You see the error. You cannot tell which of your five remotes caused it. You Slack multiple teams.

Fix: Add the attribution hook before any remote goes to production. Even a simple manual approach, read the meta module from each remote after loading and call monitoring.setTag, is vastly better than nothing. If your MF2 setup has runtime plugins, this is a first class insertion point.

Pitfall 5: Serving sourcemaps publicly without considering exposure

The tell: sourcemaps are served as files alongside the chunks, accessible to any HTTP client. Anyone can fetch and read the original source of your checkout flow, business logic, comments, internal variable names.

Fix: Evaluate your threat model explicitly. For most B2C applications, the source of a frontend bundle is not a meaningful secret, a motivated attacker can reverse engineer minified code anyway, and your sensitive logic should live on the server. If your frontend does contain genuinely sensitive logic (cryptographic keys embedded in source, proprietary algorithms, etc.), use the private upload approach and configure your CDN to 403 on requests from outside your monitoring service's IP range.

Pitfall 6: Type version skew between host's cached types and the deployed remote

The tell: the host team updated their type declarations six weeks ago and hasn't pulled an update. The remote has deployed three new versions since then, including one that added a new required prop. The host's TypeScript is green. Production errors appear on paths that use the new prop without passing it.

Fix: Treat stale types as a deployment risk, not just a developer convenience issue. If using the manual npm package approach, automate a CI check that compares the installed types package version against the running remote version. If using the MF2 automated approach, confirm that the type fetch step runs in the host's CI pipeline against the actual deployed remote, not a local build. In either case: stale types are as dangerous as stale runtime code, and the engineering discipline around them should reflect that.

Terms used.
Module Federation: The webpack 5 / MF2 mechanism for loading JavaScript modules from separately built and deployed remotes at runtime in the host's page.
host: The application that consumes remote modules. It owns the shell, loads remotes, and provides the runtime environment.
remote: An independently built and deployed application that exposes modules for the host to load at runtime.
remoteEntry: The manifest file emitted by a remote build. The host fetches this first; it describes the remote's exposed modules, shared dependencies, and chunk graph.
exposes: The field in the remote's Module Federation plugin config that declares which modules are available to hosts.
exposed module: A specific module (component, function, data) that a remote has declared in its exposes config and made available for import by a host.
import specifier: The string used in the host's dynamic import, e.g., that the bundler resolves to a federated module at runtime.
async boundary: The mandatory dynamic import  that defers the host's entry point until the share scope is initialized and remote negotiation can occur.
type sharing: The practice of distributing TypeScript declaration files from a remote to its host consumers so that federated imports are statically typed.
d.ts distribution: The mechanism by which a remote's TypeScript declaration files are made available to the host, either via an npm package or via an automated MF2 plugin that generates and fetches them at build time.
Module Federation 2.0 (MF2): The second generation of the Module Federation runtime, developed as a framework agnostic package ( and friends), adding features like the typed runtime plugin system, manifest support, and first class type sharing.
runtime plugin: A plugin in the MF2 runtime that hooks into the remote loading lifecycle to add cross cutting behavior, attribution, logging, retry logic, etc.
build id: A unique identifier for a specific build artifact, typically a commit SHA or CI run ID, used to correlate a deployed remote with its sourcemaps and error reports.
provenance: The metadata that identifies the origin of a piece of code or error: which remote, which version, which build.
sourcemap: A file  that maps positions in minified/bundled JavaScript back to original source file names, line numbers, and variable names. Used by browsers and monitoring tools to produce readable stack traces.
error attribution: The practice of tagging error events with provenance metadata so that a monitoring report identifies which remote, which version, and which build was responsible.
contract versioning: Treating the public API of an exposed module, including its TypeScript type, as a versioned contract, with semver discipline applied to breaking changes.
breaking change: Any change to an exposed module's public API that would cause a correctly typed host consumer to break without a corresponding code change on the host side.
exposed contract: The combination of an exposed module's runtime behavior and its TypeScript type declaration. Both must be versioned and kept in sync.
shared version drift: The state where the host and one or more remotes are running different versions of a shared dependency, potentially causing subtle runtime failures.
deploy skew: The window of time between when a remote deploys and when the host picks up the change, during which old host code runs against a new remote (or vice versa).
error boundary: A React component that catches JavaScript errors in its child tree and renders a fallback UI instead of crashing the host page.
blast radius: The scope of impact when a federated module fails, how many users, features, or pages are affected by a single remote's failure.
tell: An observable symptom that indicates a specific failure mode is occurring.
mitigation: The corrective or preventive action taken to reduce the blast radius or prevent a failure mode from recurring.
CORS: Cross Origin Resource Sharing. The browser security mechanism that controls whether a page at one origin can fetch resources (including chunks and sourcemaps) from another origin. Remotes hosted on different domains must configure CORS correctly.
independent deployability: The property of a federated system where each remote can be built, tested, and deployed without requiring coordinated deploys with the host or other remotes.
Webpack 5: The bundler that introduced Module Federation as a first class feature via ModuleFederationPlugin.
Rspack: A high performance Rust based bundler compatible with webpack's plugin API, including Module Federation.

Going deeper.

Read:
The MF2 runtime plugin documentation for your specific adapter (webpack, rspack, vite). The plugin hook API is the authoritative source for what lifecycle events are available and what shape the arguments take, this lesson intentionally stays qualitative because the API surface is still evolving and exact option names vary.
The documentation for your monitoring service's sourcemap upload CLI. Most major services (Sentry, Datadog, Honeycomb) have dedicated guides for federated or micro frontend architectures.
TypeScript's own documentation on declaration files and module augmentation, understanding how works gives you the mental model for all type distribution approaches.

Practice:
Take an existing remote in your project that has no type declarations. Add a for one of its exposed components, giving it real prop types. Verify that passing a wrong prop now errors in the host.
Deliberately deploy a remote that exposes a module with a changed function signature, without updating the host's type declarations. Observe that the host compiles clean. This is the exact failure mode type skew creates, experiencing it once makes the discipline real.
Configure sourcemap upload for one remote in a staging environment. Throw a deliberate error. Confirm that the resolved stack trace shows real filenames.

Bridge to rung 9:
Everything in this lesson assumes a relatively simple topology: one host, some remotes, single environment deployments. Rung 9 asks harder questions. How do you structure the artifact hosting across multiple environments, development, staging, production, so that each environment loads the right remote URLs? How does the remoteEntry caching strategy interact with the deploy frequency of each remote, and how do you safely roll back a single remote without breaking the host? And what happens when you try to run Module Federation on the server, in an SSR context, where the share scope cannot be the browser's window, where hydration must match the server rendered HTML, and where two separate share scope initializations (server and browser) must negotiate the same dependencies without conflict? These are the deployment topology and SSR questions that rung 9 addresses.


Part 13. Ssr And Mf2 Runtime.

L09, Deployment Topology, Independent Deploys, and SSR.
Federation's promise is each shop renovating on its own schedule without closing the mall: but that promise only holds if the plumbing and signage behind the walls are designed correctly, artifact hosting, URL discovery, cache strategy, rollback paths, and, at the hardest end of the spectrum, server side rendering with its dual share scopes and hydration hazards.

Tier: Expert Lesson handle: A deployment topology design: artifact hosting, per environment URL discovery, remote entry/cache strategy, independent deploy + single remote rollback flow, and either an SSR share scope plan or a runtime plugin overriding remote URLs per environment.

Intuition.

Picture a large urban shopping mall built in the 1980s. The mall itself, atrium, escalators, common lighting grid, fire suppression, is maintained by a single facilities team. Each individual shop tenant is a separate business. When the bookstore wants to remodel, it does not ask the shoe store or the food court to shut down. It does not require the facilities team to demolish and re pour the atrium floor. It closes its own shutters on a Tuesday night, contractors work through Wednesday, and by Thursday morning there is a new layout behind the same door with the same address.

Module Federation is the lease agreement that makes this possible in software. The host is the mall: it owns the shell, the routing, the navigation chrome, the global layout. Each remote is a shop tenant: it owns its own build pipeline, its own deploy cadence, its own artifact storage. The mall does not bundle the shop's inventory; it just knows the shop's door address, opens it at runtime, and trusts that what is behind it is correct.

But think about what makes the physical mall analogy actually safe. It is not just the lease agreement. It is a whole set of infrastructure decisions: each shop's address is stable and printed on the mall directory (URL discovery). The directory is updated atomically before the shop opens (deploy sequencing). If a shop's renovation goes badly, it can hang a "temporarily closed, back to previous layout" sign without affecting any other shop (rollback). The fire suppression system (the browser runtime) shares pipes with every shop, but the water pressure is regulated so one shop's sprinklers do not flood the neighbours (the share scope and its version negotiation). And if the mall also has a restaurant that pre plates food for delivery (SSR), the kitchen needs to agree with the dining room about what is on the menu tonight, because a customer who ordered online based on the kitchen's menu but arrives at the dining room to find a different menu is going to be confused and angry (hydration mismatch).

This lesson is about all of that plumbing and signage. Not the lease agreement itself, you signed that in rungs 1 through 4. Not the emergency procedures, you drilled those in rungs 6 through 8. This is expert level infrastructure design: where do the artifacts actually live, how does the host find them at runtime in every environment, what does an independent deploy actually look like as a sequence of operations, what is the rollback path for exactly one remote, and what does all of this become when you introduce SSR and the Module Federation 2.0 runtime with its manifest and plugin system.

What's Actually Happening.

The topology problem stated plainly.

When your team ships a federated frontend, you are not shipping one artifact. You are shipping a constellation of artifacts, one per remote, plus the host, each independently buildable, each independently deployable, each needing to be reachable by the others at the exact moment the browser (or Node.js server) tries to load them. The topology question is: where does each artifact live, and how does each consumer find it?

In a traditional SPA you have one CDN path, one S3 bucket, one Cloudflare distribution, one deploy pipeline. Done. With federation you might have five remotes each owned by a different team, each with its own CDN path, each needing to be discoverable by the host and by each other (in bidirectional federation scenarios). Getting that discovery right in every environment, local dev, CI preview, staging, production, possibly multi region production, is the central engineering challenge of this rung.

Artifact anatomy: entry vs. chunks.

Every federated remote produces at minimum two categories of output files:

The remoteEntry (sometimes called the container entry, manifest entry in MF2, or just the entry) is the small bootstrap file. It declares what the remote exposes, which shared dependencies it carries, and where its async chunks live. It is the shop's door: stable address, small file, loaded first.

The content addressed chunks are the actual code. In a typical Webpack 5 or Rspack build these are hashed by content: checkout.abc123f.js. A given hash is immutable, the same hash always means the same bytes. Because they are immutable, they can be cached essentially forever by the browser and the CDN.

The remoteEntry, however, is typically named without a hash (remoteEntry.js) so that the host can know its URL ahead of time. This is the mutable part of the artifact set. The entry is rewritten on every deploy to point at the new hashed chunks. This combination, mutable fixed URL entry, immutable content addressed chunks, is the dominant pattern in production federated systems, and it has important cache implications we will come back to.

URL discovery: how the host finds remotes per environment.

Rung 5 covered dynamic remotes: the idea that you do not hardcode remote URLs at the host's build time but instead resolve them at runtime. Here we operationalize that.

There are three broad strategies:

1. Environment variable injection at build time. The host build reads REMOTE CHECKOUT URL, REMOTE CATALOG URL, etc. from the CI environment and bakes those URLs into the host bundle. Simple. Fast. Terrible for independent deployability: every time a remote changes its URL, you must rebuild the host. Avoid this pattern for anything more than a prototype.

2. Runtime configuration fetched before federation boots. The host shell (the thin synchronous script that bootstraps everything) makes a fetch to a config endpoint, something like or, before calling any federated import. The config endpoint returns a map of remote name to URL for the current environment. The host feeds this into the MF2 registerRemotes call or into the manual webpack init sharing / webpack share scopes wiring. The remote URL is determined at runtime, not at build time, so the host artifact never needs to change when a remote redeploys.

This is the pattern that truly unlocks independent deployability. The config endpoint is the mall directory. When a tenant (remote team) redeploys, they update the directory, not the atrium floor.

3. The MF2 manifest. Module Federation 2.0 introduces a richer descriptor file, the manifest, that goes beyond the bare remoteEntry.js. The manifest is a JSON document that describes the remote's exposed modules, their versioned contracts, metadata about the build, and potentially multiple entry points. A host consuming a manifest can make more informed decisions: does this version satisfy the contract my host was built against? The MF2 runtime's loadRemote can consume manifests, enabling richer version pinning and compatibility checking than the raw Webpack 5 plugin offers. Stay qualitative here: the manifest format and its exact fields evolve with the MF2 package versions; what matters architecturally is that the manifest is a richer, queryable descriptor, not just a JS bootstrap file.

The independent deploy flow.

Here is what an independent deploy of one remote actually looks like as a sequence, given the mutable entry + content addressed chunks pattern:
The remote team merges a change and triggers their CI pipeline.
CI builds the remote. New hashed chunks are emitted (feature.d4e5f6.js). The remoteEntry is rewritten to reference those chunks.
The new chunks are uploaded to the CDN / object storage. Because they are content addressed, uploading them is safe at any time, old consumers requesting old hashes still get old bytes. No one is served a half baked state.
The new remoteEntry is uploaded, overwriting the old one at the fixed URL. This is the atomic commit of the deploy. Before this step, consumers see the old remote. After this step, consumers see the new remote. The window is the time it takes to upload one small file.
(Optional but important) The remote team notifies the config endpoint / manifest registry that version N of is now live at the same fixed URL. This step is necessary if the host uses a manifest based discovery system that tracks which version is current.
The host discovers the new remote on the next page load or navigation. No host rebuild. No host deploy. No coordination meeting.

Step 4 is where cache headers matter enormously. More on that in Pitfalls.

No host rebuild, no coordination meeting, the atomic entry overwrite is the moment consumers switch versions.

Single remote rollback.

The rollback story is symmetric with the deploy story, and this is the whole point of keeping previous artifacts around.

When a remote deploy goes badly, a bug is reported, a metric drops, an alert fires, the rollback procedure is:
Re upload the previous remoteEntry (the version that was live before the deploy) to the fixed URL, overwriting the broken one.
The previous hashed chunks are already on the CDN; they were never deleted (content addressed deploys are append only on the chunk side).
Update the manifest registry to point back at the previous version.
New requests now get the previous remote. No host involvement. No coordinated rollback across teams.

This is why you must never delete old hashed chunks during or immediately after a deploy. A rollback that requires re uploading chunks is slower and more error prone than one that simply swaps the entry pointer. Keep old chunks around for at least the length of your rollback window (typically hours to days depending on your incident SLA).

Remote entry cache strategy: the tricky part.

The mutable fixed URL entry is fundamentally at war with aggressive caching. If a CDN or browser caches the old remoteEntry for an hour, a new deploy is invisible to anyone who loaded the old entry recently. They will request the new entry's chunks, which may not match what the old entry references, and get chunk 404s or stale entry vs fresh chunk corruption.

The canonical solution: serve the remoteEntry with short or no cache headers, while serving the content addressed chunks with long lived immutable cache headers. Something in the spirit of:
remoteEntry: (or a very short, perhaps a few seconds to a minute)
hashed chunks:

The no cache entry means every new page load fetches the freshest entry from the origin. The immutable chunks mean that once a chunk is cached, it is served from cache forever (until the cache is evicted), which is fine because the same hash always means the same bytes.

There is a tradeoff here. on the remoteEntry means an origin hit on every load. For a high traffic host with many remotes, this can add up. Teams sometimes use short values (thirty seconds, a minute) as a compromise, accepting a brief stale window in exchange for reduced origin load. The right value is a function of your deploy frequency and your tolerance for users briefly seeing an old version after a deploy.

The alternative entry strategy: versioned immutable entries. Instead of remoteEntry.js you publish remoteEntry.v42.js or. This entry is fully immutable and can be cached aggressively. But now the host (or the config endpoint) must know which version identifier to request. You have traded a cache concern for a coordination concern: something must tell the host which entry URL to use. The manifest registry pattern handles this, the registry maps remote name to the current versioned entry URL, and the host resolves the URL from the registry at runtime. Slightly more infrastructure, but cleaner cache semantics.

Independent deployability requires contract discipline.

A remote team can only deploy alone if the contract it exposes has not changed in a breaking way. This loops back to rungs 7 and 8. If the checkout remote exports a component that accepts, and the remote team changes it to require without a coordinated host update, the deploy is independent in artifact terms but broken in contract terms. The host will load the new remote successfully (no network errors) but the component will behave incorrectly or throw.

Independent deployability is therefore not just an infrastructure property. It is a contract discipline property. The infrastructure enables you to deploy the artifact without coordination. The contract discipline is what makes it safe to do so. Without type sharing (rung 8), without explicit versioning of exposed contracts, and without a defined policy for what constitutes a breaking change, "independent deploy" is a misleading claim.

In practice, expert teams treat their exposed modules like a public API. Additive changes (new optional props, new exports) are non breaking. Removing or renaming exports, changing required props, changing the behaviour of an existing export, these are breaking and require either a major version bump with a coordinated host upgrade, or a deprecation period where both old and new contracts are exposed simultaneously.

SSR: raising the bar significantly.

Everything above applies to client side rendering: the host shell loads in the browser, federation happens in the browser, the share scope is a browser global. SSR complicates every assumption.

When you federate on the server, your Node.js process is loading the same remote modules that the browser will eventually load. The server builds a share scope. The browser builds a separate share scope. These two share scopes need to agree on which version of every shared singleton was used, because the server's rendered HTML and the browser's hydration pass must be consistent.

Consider React, the prototypical singleton. On the server, your Node.js process negotiates a React version with the remote. Say it settles on React 18.2.0. The HTML is rendered with that version's behaviour. The browser loads, initializes its own share scope, and negotiates its own React version. If the browser ends up with a different React version, say a remote's requiredVersion pulls in 18.3.0, then the React instance used for hydration is not the same instance used for rendering. The DOM the server emitted and the virtual DOM the browser wants to produce are built against different instances. Hydration fails. You get mismatches in the console, and potentially subtler runtime bugs where the server rendered markup is patched over by the client rerender.

This is the dual share scope problem. Two share scopes, server runtime and browser runtime, must independently arrive at consistent negotiation outcomes. The only reliable way to guarantee this is version pinning: both environments must be configured to use the same version. The MF2 manifest and runtime plugin system provide hooks to enforce this, but the configuration responsibility sits with the architecture team.

Streaming and hydration hazard.

Streaming SSR (React 18's renderToPipeableStream and similar) adds a further wrinkle. With streaming, the server begins sending HTML to the browser before the full component tree has been rendered. If a federated remote is needed partway through the stream, the server must load that remote (network call to the remoteEntry on the server side) before it can continue streaming that part of the tree.

If the server fetches version N of a remote and begins streaming HTML built against version N, but by the time the browser loads and begins hydration the remote CDN has been updated to version N+1 (a deploy happened during the multi second stream), the browser will hydrate against version N+1's code while the server rendered HTML was produced by version N. If those versions have different component output, different DOM structure, different class names, different attributes, hydration mismatches and React's reconciler either patches them over (silent but potentially broken) or throws in strict mode.

This is a real operational hazard, not a theoretical edge case. Its probability increases with deploy frequency and with stream latency. Mitigations:
Pin the server to a specific remote version via the manifest registry, and only advance that pin as part of a coordinated server restart (not as part of an autonomous client only deploy).
Use the MF2 runtime plugin system to lock which remote entry the server side load resolves to, independent of what the CDN currently serves.
Accept a brief stale window: the server pins the remote version it resolved at startup and does not re resolve it on every request. This trades freshness for consistency, which is usually the right tradeoff for SSR.

The MF2 runtime, manifest, and runtime plugins.

Module Federation 2.0 is a rearchitected runtime that was designed with these exactly problems in mind. It ships as a separate package from the Webpack 5 ModuleFederationPlugin and also integrates with Rspack and various Vite plugin implementations.

The MF2 runtime is a JS runtime you can initialize programmatically. You call something like an init function, passing it the list of remotes and the shared dependencies. This gives you far more control than the static webpack.config.js declaration, because you can compute the remote list at runtime, from a fetched config, from a feature flag system, from an A/B test assignment.

The manifest is MF2's richer descriptor. Where the Webpack 5 remoteEntry.js is an executable JS file that imperatively declares the container, the MF2 manifest is a structured data document you can read, validate, compare, and process before deciding whether to load the remote. You can check the manifest's declared version against a contract version your host expects, before paying the cost of loading the actual module code.

Runtime plugins are the extensibility layer. A runtime plugin is an object with well defined hook methods that the MF2 runtime calls at specific points in the resolution and loading lifecycle. Using plugins you can:
Override the URL of a remote based on the current environment (resolve staging URLs in staging, production URLs in production, localhost URLs in development, all from the same built host artifact).
Inject authentication headers on remote fetches (useful when remoteEntries are served from authenticated origins, for internal enterprise federations).
Intercept every loadRemote call to add tracing, logging, or synthetic monitoring instrumentation.
Pin a remote to a specific manifest version and refuse to load a remote whose manifest does not match.
Redirect a remote load to a fallback origin if the primary origin returns an error.

Stay qualitative about the specific hook names and option shapes, these are evolving and fabricating an API that is wrong is worse than describing the capability class. What matters architecturally is that runtime plugins give you a structured place to put all the environment specific, security specific, and observability specific logic that would otherwise be scattered across the codebase or baked into build time configuration.

The Workflow (copy this).

This workflow has two tracks. Track A is for teams that already have CSR and want to add topology rigour and rollback. Track B adds SSR. Do Track A fully before adding Track B.

Step 1, Inventory your remotes and their current hosting.
List every remote: its name, its current CDN/bucket path, who owns it, what its remoteEntry URL is in each environment (local, preview, staging, production). If you cannot complete this table, the topology is already undocumented and therefore unmanageable.

Step 2, Choose your entry strategy: mutable or versioned immutable.
For most teams starting out, mutable fixed URL entries with headers are the right choice, simpler, fewer moving parts. If you have high traffic and want to cache the entry, invest in the manifest registry and versioned entry URLs. Document your decision and the rationale.

Step 3, Set the correct cache headers on every artifact.
Work with whoever owns your CDN or object storage. Verify with browser DevTools and that remoteEntries return (or your chosen short ) and that hashed chunks return. Do not skip this step; wrong cache headers are the root cause of a large fraction of federated frontend production incidents.

Step 4, Build your URL discovery mechanism.
Write the config endpoint (or adopt the MF2 manifest registry pattern). Define its schema: for each remote, it returns a URL and optionally a version identifier. Wire the host to fetch this config before any federated import executes, and to pass the resolved URLs to registerRemotes or equivalent. Deploy the config endpoint to each environment and verify it returns the right URLs.

Step 5, Write the independent deploy runbook.
Document, step by step, what a remote team does to deploy a new version. Include: where to upload chunks, where to upload the entry, how to update the config endpoint, how to verify the deploy succeeded (health check, smoke test), how long to wait before considering the deploy stable. This runbook should be runnable by any engineer on the remote team without coordination with any other team.

Step 6, Write the single remote rollback runbook.
Document, step by step, how to roll back exactly one remote to its previous version without touching any other remote or the host. Include: where the previous entry is stored (answer: it should still be in artifact storage, never deleted), the steps to re upload it, how to update the config endpoint, how to verify the rollback took effect. Test this runbook in staging before you need it in production.

Step 7 (Track B only), Map your SSR share scope.
List every shared singleton used in your application. For each one, determine: (a) which version the server runtime should use, (b) which version the browser runtime should use, and (c) whether these are guaranteed to be the same. If they are not guaranteed, plan the pinning mechanism, whether that is a version constraint in the shared config, a manifest check in a runtime plugin, or a server startup registry read.

Step 8 (Track B only), Address the streaming hydration hazard.
Decide your policy: does the server pin the remote version it resolved at startup, or does it re resolve on every request? Document the tradeoff (freshness vs. consistency). Implement the chosen policy, either via manifest pinning or via a runtime plugin that locks the server side remote URL for the lifetime of a server process.

Step 9, Validate with a controlled chaos exercise.
With the full topology in place, simulate: (a) a remote deploy mid session (does the next navigation load the new version cleanly?), (b) a remote entry returning 500 (does the error boundary catch it?), (c) a rollback (does the previous version appear without touching the host?), and (d) if SSR, a remote deploy during a streaming response (is there a hydration mismatch?). Fix any failures before declaring the topology production ready.

Produce the Artifact.

Below is a generic topology design document template. Fill it in for your system. Below it is a generic runtime plugin sketch showing the structural pattern for environment URL overriding and attribution logging.

Pitfalls.

Pitfall 1: Mutable entries with aggressive cache headers

The tell: after a remote deploy, some users continue to see the old behaviour for much longer than expected, or you see chunk 404 errors in your error monitoring shortly after a deploy.

Fix: Audit your CDN configuration for remoteEntry files specifically. Ensure they are served with or a very short. Content addressed chunks should have long lived immutable headers; entry files must not. Run from CI as a post deploy smoke test to assert the headers are what you expect.

Pitfall 2: No single remote rollback path

The tell: a broken remote deploy requires a host rebuild or a full multi team coordination call to revert. The incident resolution time is measured in hours rather than minutes.

Fix: Design the rollback path before the first production deploy, not after the first production incident. Artifact storage must retain previous remote entries. The config endpoint must support atomic version pointer updates. Practice the rollback in staging at least once per team per quarter.

Pitfall 3: Non content addressed chunks on a mutable path

The tell: after a rollback, some users get a mix of old and new chunk files, resulting in runtime errors or blank panels. The issue is inconsistent: it depends on what each user has in their browser cache.

Fix: Ensure your build tool emits content addressed filenames for all async chunks (this is the default in Webpack 5 with in the chunk filename template, but can be accidentally disabled). Never deploy new code at a path that previously held different code without a cache bust.

Pitfall 4: Sharing a singleton across server and client without handling the dual scope

The tell: in an SSR application, you see errors, React context consumers getting undefined, or hydration warnings despite the server and client rendering the same component.

Fix: Map every shared singleton used in SSR and enforce consistent version resolution on both server and client sides. Use in the shared config for singletons like React and ReactDOM to make version mismatches fail loudly during negotiation rather than silently during runtime. For the server side, initialize the share scope once at startup and treat it as immutable for the lifetime of the process.

Pitfall 5: Server/client version skew causing hydration mismatch

The tell: React hydration error events appear in your analytics shortly after a remote deploy. The errors correlate with deploys and disappear when the server is restarted (because restarting pins the server to the new version, making it consistent with the browser again).

Fix: Implement version pinning on the server side so that the server does not silently upgrade its view of a remote's version mid process. If you use streaming SSR, the server must commit to a specific remote version at stream start and not re negotiate mid stream. Consider the MF2 runtime plugin's resolution hook to lock the server side URL to whatever the manifest registry says is the stable pin for the current server generation.

Pitfall 6: Using runtime plugins to paper over a missing contract

The tell: a runtime plugin is growing in complexity, adding special case version overrides and compatibility shims for specific remote/host version pairs. The plugin is becoming a compatibility matrix in code.

Fix: This is a symptom of contract debt accumulating in the plugin instead of being addressed at the source. Runtime plugins are for infrastructure concerns, URL override, auth injection, observability. They are not the right home for business logic about which versions are compatible with which. If you find yourself writing in a plugin, stop: go fix the contract, add a deprecation period, coordinate the breaking change, and use the plugin for what it is designed for.

Terms Used.

remoteEntry: The small bootstrap file emitted by a remote build. It declares the remote's exposed modules, shared dependencies, and chunk locations. Served at a fixed URL; consumed first by any host that wants to use the remote.

content addressed chunk: A JS chunk whose filename includes a hash of its content (e.g. feature.abc123.js). Because the filename changes whenever the content changes, these chunks are fully immutable and can be cached indefinitely. They form the bulk of a remote's deployed output.

independent deployability: The property that a remote team can build, deploy, and roll back their remote without coordinating with the host team or any other remote team. The central business case for Module Federation.

manifest (MF2): A structured JSON descriptor produced by the Module Federation 2.0 build tooling. Richer than the bare remoteEntry.js, it includes metadata about exposed modules, version information, and build provenance. Enables the host to inspect a remote's contract before loading the module code.

MF2 runtime: The Module Federation 2.0 runtime library, initialized programmatically. Provides loadRemote, registerRemotes, and a plugin system for extending the resolution and loading lifecycle.

runtime plugin: An object with hook methods that the MF2 runtime calls at defined points (URL resolution, post load, error). Used to inject environment specific URL overrides, auth headers, observability instrumentation, or version pinning logic.

dual share scope: The situation in SSR where the server runtime and the browser runtime each independently initialize and negotiate their own share scope. The two scopes must arrive at consistent version choices for singletons or hydration will mismatch.

SSR (Server Side Rendering): Rendering the application's HTML on the server (a Node.js process) before sending it to the browser. When used with Module Federation, the server must load remote modules at request time or startup, creating a server side share scope distinct from the browser's.

hydration: The process by which the browser's React (or equivalent framework) attaches event handlers and reconstitutes component state against the HTML that the server rendered. If the server and client used different code to produce the markup, hydration mismatches occur.

hydration mismatch: A condition where the DOM structure or attributes the server rendered disagree with what the client's React wants to produce. Can cause React to throw errors, patch over differences silently (with potential runtime bugs), or degrade to a full client side rerender.

streaming: In SSR, sending the HTML response to the browser incrementally as the server renders the component tree, rather than waiting for the full render to complete before sending. Introduced by React 18's renderToPipeableStream and equivalent APIs.

version pinning: The practice of locking a dependency to a specific version rather than a range, to guarantee consistency across environments or across server/client share scopes.

loadRemote: The MF2 runtime API for loading a remote module by name at runtime. Handles discovery, fetch, share scope initialization, and returns the resolved module.

registerRemotes: The MF2 runtime API for telling the runtime about available remotes and their URLs. Called before any loadRemote invocations, typically with the result of a runtime config fetch.

stale remoteEntry: A cached copy of a remoteEntry file that no longer matches the chunks currently on the CDN. Occurs when the entry is cached too aggressively and a deploy lands while the old entry is still being served. Can cause chunk 404 errors.

immutable deploy: A deploy strategy where every artifact, including the entry file, is content addressed and therefore immutable. Requires an external registry or manifest to tell the host which entry URL is current.

cache invalidation: The process of making a CDN or browser cache serve fresh content instead of a previously cached version. With mutable entry files, this is controlled via cache headers. With immutable entry files, it is controlled by updating the URL registered in the discovery mechanism.

deploy skew: The period during a rolling deploy when different users or server instances are running different versions of the same remote. Normal and expected, but must be managed: the host must be able to tolerate the previous and next remote version simultaneously.

error attribution: The practice of tagging runtime errors with the name and version of the remote that produced them, so that a federated stack trace can be traced back to the specific team and build responsible.

build id: A unique identifier for a specific build artifact, distinct from the semantic version. Used in observability to correlate errors with the exact build that introduced them.

TTFB (Time to First Byte): The latency between the browser sending an HTTP request and receiving the first byte of the response. Relevant in SSR contexts: remote fetches on the server path add to TTFB if not handled carefully.

Conway's Law: The sociological observation that a system's architecture tends to mirror the communication structure of the organization that built it. In a federation context: independent remotes reflect and are sustained by independent teams. If the team topology does not support independent ownership, the technical independence will erode.

Going Deeper.

Read:
The Module Federation 2.0 documentation (the package repository) covers the runtime init API, the manifest format, and the plugin hook lifecycle qualitatively. Read the conceptual sections first; the API reference is dense and version sensitive.
The Webpack documentation on output filenames and, understanding content addressed outputs is prerequisite to understanding why the mutable entry/immutable chunks pattern is safe.
React's documentation on renderToPipeableStream and the Suspense SSR architecture, you cannot design a safe federated SSR system without understanding how the streaming pipeline works at the framework level.
Writing on CDN cache control semantics, particularly the distinction between (must revalidate with origin) and (never cache at all) and (expired immediately, may revalidate), these are meaningfully different and the wrong one can hurt performance or correctness.

Practice:
Set up a local federation with two remotes and a host. Deploy the remotes to two different local static servers. Write a tiny Node.js config endpoint that serves their URLs. Update the remote entry, re serve it, and watch the host pick up the change without rebuilding.
Simulate a stale entry scenario: serve the remoteEntry with a long, deploy new chunks, and observe the chunk 404. Fix the cache headers and observe the clean deploy. This muscle memory is worth more than any amount of reading.
Implement a minimal MF2 runtime plugin that logs every loadRemote call with the remote name and timestamp. Extend it to read from a window. remoteOverrides map so you can override URLs from the browser console without rebuilding. This is the skeleton of the environment override plugin pattern.
If you have an SSR setup: deliberately introduce a version skew between the server's share scope and the browser's. Observe the hydration mismatch. Then add to the shared config and observe the hard failure. Understand which failure mode is preferable for your system.

Bridge to Rung 10:
Rung 9 has been entirely about making federation work correctly and safely at production scale. You now know how to design the topology, execute independent deploys, roll back one remote without touching another, and manage the SSR complexity. You have the expert's operational picture.

Rung 10 asks a different question: given everything you now know about the complexity of this system, the cache strategy, the dual share scopes, the contract discipline, the rollback runbooks, the runtime plugins, the observability infrastructure, when is all of this actually worth it?

The answer is not "always." Federation is a distributed systems tax. You pay it in operational complexity, in coordination overhead at the contract boundary, in the cognitive load of understanding what is running where in any given environment. The tax is worth paying exactly when you need independent deployability across teams that genuinely cannot coordinate their deploy cadences, and not one rung sooner.

Rung 10 is the architect's judgment layer: the explicit decision framework for when to adopt federation, when to stay with a modular monolith or build time composition, and crucially, what the unwind signals look like if you adopted federation and the team topology changed such that it is no longer earning its keep. That is the master rung: not how to operate federation, but how to decide whether to.


Part 14. When Federation Is Not Worth It.

L10: Architect Level Judgment, When Federation Is NOT Worth It.
The toll bridge problem: Federation is a distributed systems tax that buys exactly one thing of real value, independent deployability across organizational boundaries. Default to a modular monolith or build time composition until your team topology makes that tax unavoidable, and know the exact signals that say it's time to unwind.

Tier: Master Lesson handle: A decision dossier recommending for or against federation for a realistic product, comparing it against modular monolith and build time composition on integration cost, runtime risk, and deploy independence, with explicit adopt and unwind triggers.

Intuition.

Picture two islands connected by a toll bridge. Each island is a sovereign territory: its own government, its own laws, its own schedule. The toll bridge makes sense, it is the only way for residents to cross, and neither island wants to be annexed by the other. You pay the toll because the alternative is no crossing at all.

Now picture a single island that someone has drawn a dotted line down the middle of. The residents on the left side and the right side share the same government, the same laws, the same water supply. Someone, maybe inspired by the architecture of the real bridge they admired, has decided to build a toll bridge across that dotted line. Residents now queue up and pay every time they walk to the other side of their own yard. The bridge required permits, engineers, ongoing maintenance. Every morning, someone from the left side has to negotiate with the bridge authority before they can deliver a package to the right side's porch. The bridge is magnificent. The bridge is a disaster.

Module Federation is the toll bridge. It is an extraordinary piece of engineering, a genuine solution to a genuine problem. But the problem it solves is specifically the problem of two independently governed islands that need a crossing. If you do not have two independently governed islands, you have built a toll bridge to your own backyard, and you will pay the toll every single day.

The architecture patterns that come before federation, a well organized monolith, a monorepo with shared packages, build time composition, are not inferior versions of federation. They are the right tool for the job when the job does not involve sovereign islands. They give you most of the modularity benefits at a fraction of the operational cost, with none of the runtime risk.

This lesson is about developing the judgment to tell the difference: when the org structure genuinely demands islands, and when it does not. It is also about what to do when you adopted federation prematurely and need to unwind it without setting everything on fire.

What's Actually Happening.

The Tax, Named Explicitly.

Federation is not free. Before you can decide whether it is worth it, you have to look the cost in the eye and refuse to blink. The tax has five line items.

Shared dependency coordination across teams. Every team that exposes or consumes a remote is party to a shared version range contract for every entry in the shared config. When Team A wants to upgrade React from 18.x to 19.x, they cannot just upgrade. They have to coordinate with every other team consuming or exposing remotes on that share scope, verify that version negotiation will land on a mutually acceptable instance (rung 3), and confirm that the new version does not break any existing consumer. In a monorepo with build time imports, you bump a package.json, run the tests, fix what breaks, ship. In a federated system, the same operation is a multi team negotiation that touches deployment schedules. The very thing federation was supposed to remove, release coupling, reasserts itself at the dependency layer.

Integration testing against deploy skew. In a normal application, the code you test is the code you ship. In a federated system, the code you test in CI is the host at version N consuming remotes also at version N. The code running in production tomorrow might be the host at version N+1 consuming a remote that is still at version N because that team's deploy is delayed, or the host at version N consuming a remote at version N+1 because that team deployed first. This is deploy skew (rung 9), and it creates a class of bugs that are invisible in CI and only appear in production. Testing for this requires contract testing infrastructure, either synthetic monitoring that probes the live deployed remotes, or a staging environment that genuinely mixes versions. That infrastructure takes time to build and time to maintain.

Observability plumbing for attribution. When something breaks in a federated system, a stack trace may cross three teams' code. Without deliberate instrumentation, tagging errors with the remote name and version (rung 8), shipping sourcemaps from each remote's build, propagating build IDs through the error reporter, you will stare at a minified stack trace with no idea whose code threw it or which deployed version is at fault. Setting up that plumbing correctly is not complex, but it is work that does not exist in a monolith.

Version negotiation subtlety. The share scope negotiation algorithm (rungs 3 and 4) is correct, but it is not obvious. with requiredVersion that is satisfied by two installed versions picks one. hard fails when the negotiated version does not match. Eager sharing changes the timing semantics. The bootstrap split pattern is mandatory for async boundaries but easy to omit. Each of these is a subtle footgun. An engineer who does not understand the full negotiation model (rung 4) will write a config that appears to work locally, because local dev runs a single version, and breaks in production when two teams ship different minor versions. The cost is not just debugging time; it is the standing cognitive load of every engineer who touches the shared config needing to understand the rules.

The standing cost of a multi team contract. Every exposed module is a public API contract. Changing a prop name, moving a file, renaming an export, any of these is a breaking change that must be versioned and communicated (rung 8). A monolith changes the same thing in one PR and the TypeScript compiler catches every consumer. A federated system requires a deprecation cycle, cross team communication, and a contract versioning policy. Without governance, the contract rots silently: teams change exports they think are internal and discover three months later that another team's remote was consuming them.

What the Tax Buys.

One thing. Exactly one thing of genuine value.

Independent deployability across organizational boundaries.

That is it. The ability for Team A to deploy their remote at any time, without coordinating with Team B, without merging to a shared branch, without waiting for a shared release train. Each team is the sole owner of their artifact's deploy lifecycle.

This is a real and valuable thing. In large organizations, shared deploy cadences are a genuine bottleneck. Teams waiting on each other to ship, engineers blocked because an unrelated team's change introduced a regression on a shared branch, product managers negotiating about which features can make the next release window, these are real costs that federation can genuinely eliminate.

But notice what the payoff requires: it requires that the teams actually need to deploy independently. It requires that the boundary between Team A and Team B is a real, durable organizational boundary, not a temporary project division, not a notional team split, not an aspirational "we might have separate teams someday." The payoff is proportional to the friction it replaces. If the teams already coordinate happily on a monorepo, federation replaces low friction coordination with a distributed systems tax and buys no meaningful independence in return.

The Honest Default.

Before federation, the honest default is one of two things, depending on your team size and codebase structure.

A modular monolith is a single deployable artifact that is internally organized with strict module boundaries, clear public API surfaces, enforced dependency rules (tools like or nx's project boundaries enforce this statically), and a domain structure that would make a future split possible without rewrites. It co deploys everything, but the internal structure is disciplined enough that teams can own their domains cleanly. You get the organizational clarity of boundaries without the runtime cost of crossing them over a network. The tests run against a single artifact. The TypeScript compiler catches every broken contract. Deploy is one step.

Build time composition via a shared component package, often a monorepo where application teams consume a shared UI library through npm style package imports, is another strong option for the case where teams genuinely own different surfaces but share design system components. Each team publishes a versioned artifact; consumers upgrade on their own schedule by bumping a dependency. The integration happens at build time, not at runtime in the browser. You get versioned contracts, independent schedules, and a clear public API, with zero runtime risk and no share scope negotiation.

Neither of these is a compromise. They are the correct architecture for the majority of frontend systems. Federation is the specialized tool for the minority of cases where the org structure genuinely creates islands.

The Alternatives Compared on Three Axes.

It helps to be explicit. The three axes that matter for this decision:
Integration cost: the effort to wire pieces together, keep contracts current, and test the integrated system
Runtime risk: the surface area for things to break in production that cannot be caught in CI
Deploy independence: how freely each team can ship without coordinating with other teams

Build time package composition (npm/monorepo shared library model)
Integration cost is low to medium. Bumping a package version is the integration point; the build catches breaks. Contract changes are TypeScript errors. The operational overhead is publishing packages (trivial with a monorepo + Nx or Turborepo). Runtime risk is minimal, the integrated artifact is tested as a whole before it ships. Deploy independence is medium, teams can ship their own applications independently, but consuming a new shared package version requires a build and deploy of the consuming app. If the goal is "ship a new button variant without rebuilding the host app," this model does not achieve it. If the goal is "teams own their own app surfaces and share a design system," this model works perfectly.

Modular monolith
Integration cost is the lowest of all, you are working in a single codebase with a single compiler and a single test run. Conway's Law is the primary risk: without discipline, the module boundaries erode and you end up with a big ball of mud rather than a modular monolith. Runtime risk is essentially zero; there is one artifact. Deploy independence is zero, all teams ship together. This is the right trade off when the teams are small, closely coordinating, or when the product is not yet mature enough to know where the real boundaries are.

Iframes
Iframes deliver genuine runtime isolation, the embedded document is a completely separate browsing context, immune to JavaScript errors and style conflicts in the host. The integration cost is high: communication requires postMessage, shared authentication is awkward, deep linking is painful, and UX polish across the frame boundary (focus management, scroll, modals that need to escape the frame) requires ongoing work. Runtime risk for the host is low (a crashed iframe does not crash the host), but the user experience risk is real, iframes are notoriously difficult to make feel native. Deploy independence is complete, each iframe target is its own deploy. Iframes are underrated for true third party widget embedding but are a poor fit for first party application composition where UX coherence matters.

Web components
Web components offer a browser native component model with strong encapsulation via the Shadow DOM. They can be consumed by any framework, which makes them appealing for truly cross framework sharing. Integration cost is medium, authoring good web components is not trivial, and interoperability with framework state management requires explicit bridging. Runtime risk is low if the components are well encapsulated, but styling leakage and the Shadow DOM's CSS isolation tradeoffs require care. Deploy independence is similar to the npm package model: you can publish a new version of a web component package, but consumers need to adopt it. They do not get the "host fetches the latest at runtime" behavior of federation without additional infrastructure.

Module Federation
Integration cost is high, the shared config, the async boundary, the contract versioning policy, the observability plumbing, the deploy skew testing all add up. Runtime risk is the highest of the group, a slow or failing network, a version negotiation miss, a stale remoteEntry, a CORS misconfiguration, all of these are live production failure modes that do not exist in build time models. Deploy independence is the highest of the group, a remote team can ship a new version of their remote to their CDN and it is live in the host without the host doing anything. This is the payoff, and it is real. The question is whether your org needs it badly enough to absorb the cost and risk.

Trigger Conditions: When Federation Earns Its Cost.

State these in advance, in writing, before you start the federation migration. If you cannot articulate a clear match to at least one of these conditions, do not federate.

Condition 1: Multiple teams are genuinely blocked on a shared deploy cadence. Not "sometimes inconvenient." Blocked. Teams miss release windows because they are waiting for other teams. Hotfixes are delayed because they require a shared build. Org leadership is escalating about velocity. This is the primary signal.

Condition 2: Product surfaces must version independently. A checkout flow embedded in a partner's host app that the partner cannot redeploy. A micro frontend shell that hosts remotes owned by business units with different release schedules. A widget marketplace where third party teams ship into a host they do not control. These are cases where the organizational boundary is not just real but externally imposed.

Condition 3: Acquired or legacy applications that cannot feasibly be merged. A company acquires a product team running a different stack. Rewriting it into the main monolith is a year of work. Federation lets both apps continue existing and share only the surfaces that genuinely need to be shared, as a bridge toward eventual consolidation or as a permanent integration point.

Condition 4: Compliance or security isolation requirements. Rare in practice, but real: a payment widget that must be isolated by contractual or regulatory requirement from the host's JavaScript environment. (In this case, an iframe may actually be more appropriate.)

If none of these conditions is true, the honest answer is: start with a modular monolith or build time composition, and set explicit trigger conditions that would prompt a revisit.

The trigger condition check and the Conway's Law check are both required, a real trigger with a fake boundary still says no.

Conway's Law: The Architecture Must Match the Org.

Conway's Law, the observation that systems tend to mirror the communication structures of the organizations that build them, is not a suggestion. It is an architectural force. If you federate a frontend but the teams still share a sprint, a deploy pipeline, a shared Slack channel for breaking change announcements, and a weekly cross team sync to coordinate releases, you have not created organizational independence. You have created the paperwork of organizational independence while the reality remains tightly coupled. The federation infrastructure adds cost and risk; it buys nothing, because the coordination overhead it was supposed to eliminate is still present.

The flip side is also true and often overlooked: if your organization genuinely has separate teams with separate roadmaps, separate deploy schedules, and separate product accountability, a monolith will be a constant source of friction even if it is technically well organized. Conway's Law will reassert itself through merge conflicts, slow code review queues, and release train negotiations. In that org structure, federation earns its cost.

This means the architecture decision is fundamentally downstream of the org decision. Decide how the teams are actually structured, not how you wish they were structured, not how they will be structured after "the reorg next quarter." Then pick the architecture that matches reality.

Unwind Signals: When to Migrate Off Federation.

Premature federation is not a one time mistake that you live with forever. It is a mistake you can correct, but only if you recognize it. Watch for these signals.

Chronic version drift fire drills. Every quarter, the React version gap between remotes has widened to the point where someone needs to spend a week coordinating upgrades across teams. The shared dependency coordination that was supposed to be a minor overhead has become a recurring major incident. This is not a sign that you need better governance, it is a sign that the teams are too tightly coupled for federation to be a net positive. The coupling that federation was supposed to dissolve has reasserted itself at the shared dependency layer.

Integration bugs that only appear in production. Your CI passes consistently. Your staging environment finds very little. But every few weeks, production users experience something that turns out to be a deploy skew interaction between a freshly shipped remote and a slightly stale host. The observability plumbing is not catching it early enough because the failure mode is too subtle or too environment specific. This is the runtime risk of federation materializing. At some point the expected cost of these incidents exceeds the value of independent deployability.

A shared dependency upgrade that forces lockstep movement. This is the sharpest irony: the very coupling that federation was supposed to remove has reappeared. A major version of a shared dependency, a router, a state management library, a component framework, cannot be upgraded in one remote without breaking the version negotiation for others. All teams must coordinate, must align on a timeline, must test together before anyone ships. You are back to a shared release train, but with more infrastructure and more failure modes. This is the clearest signal of premature federation: you have all the cost and none of the payoff.

The organizational boundary has dissolved. The two teams that needed independent deploy cadences have merged, or the acquired product has been fully integrated into the host team's codebase. The reason federation was adopted is no longer true. But the federation infrastructure remains, adding cost and complexity to a codebase that would be better served by a modular monolith.

When one or more of these signals is present, seriously evaluate consolidating remotes back into the host. The migration path is: make the remote's exposed modules into internal modules in the host, remove the remote entry from the remotes config, convert the dynamic imports to static imports, and delete the remote's build infrastructure. This is uncomfortable work, but it is bounded and survivable. Carrying premature federation forward indefinitely is neither.

Governance That Keeps an Adopted Federation From Rotting.

If you have assessed your situation honestly, matched a trigger condition, and decided that federation is genuinely the right call, the work is not done. Federation without governance decays. The shared ranges drift, the exposed contracts change without announcement, the deploy skew testing falls behind, and within a year you have a system that is worse than the monolith you started with.

The minimum viable governance for a federated system has four components.

Ownership of shared version ranges. Someone, a platform team, a tech lead council, a designated architect, is accountable for the shared config. When a team wants to change a version range in shared, there is a process: they propose it, the owner evaluates the impact across all consumers, a coordinated upgrade plan is produced. This does not need to be bureaucratic; it can be a single Slack channel with a lightweight RFC format. But the accountability must exist or the config will be edited by whoever needs to ship this week, with no consideration for anyone else.

Versioned and deprecated exposed contracts. Every entry in exposes is a public API. When the interface of an exposed module changes, there is a process: the old interface is deprecated with a sunset date, the new interface is shipped alongside it, consuming teams are notified, the old interface is removed after the sunset date. This mirrors the discipline you would apply to a published npm package, because an exposed module is functionally equivalent to one. Without this discipline, breaking changes will be shipped silently, and the consuming team will discover them in production.

Deploy skew testing in the integration environment. At minimum: a staging environment that runs the real deployed remotes (not build time copies), with synthetic monitoring that exercises the critical paths. Ideally: contract tests that verify the host's expected remote interface against the remote's actual exposed interface, run on every deploy of either party. The investment required here scales with the number of remotes and the criticality of the integration paths. Skimping on this is how deploy skew bugs reach production.

A regular retrospective on the federation decision itself. Quarterly is a good cadence. Ask: are the trigger conditions still true? Are the unwind signals present? Is the governance holding? Is the team still paying a federation tax that is producing a positive return? The decision to federate is not permanent. It should be revisited with the same rigor as any other architectural commitment.

Sequencing an Adoption (or a Migration Off).

Adopting federation incrementally. The safest path is: start with a modular monolith, organized with clear domain boundaries. When a genuine organizational boundary appears, a new team with a separate deploy cadence, an acquired product, an external partnership, extract that domain into a remote. Extract only that domain. Run the rest as a host that imports the new remote. Validate that the governance model works for two parties before expanding. Add remotes only when additional genuine organizational boundaries appear.

This approach means you are never more federated than your org structure requires. It also means you build the federation infrastructure incrementally, discovering the operational costs in small doses rather than all at once.

Migrating off federation. If you have inherited a premature or rotting federation, the consolidation sequence is: identify which remotes correspond to genuine organizational boundaries and which do not. For the ones that do not, consolidate first, move their exposed modules into the host, remove them from the remotes config, convert imports. Work from the lowest value remotes first. This preserves the highest value federation while reducing the overall tax. If all remotes are being consolidated, the final step is deleting the ModuleFederationPlugin config entirely and restoring a clean monolithic build.

The consolidation work is surprisingly survivable. The toughest part is usually cultural, teams that have become accustomed to owning their own remote artifact feel like they are losing autonomy. Having the data (the unwind signals) makes the conversation easier. The goal is not a monolith for its own sake; it is the right architecture for the current org structure.

The Workflow (Copy This).

This is the workflow for producing the decision dossier artifact. Run it for any product where federation is being considered or has already been adopted.

Step 1: Describe the product and team topology.
Write one paragraph on what the product is and who owns what. How many teams? Do they share a sprint and deploy pipeline, or operate on separate schedules? Are there external parties (partners, acquired teams, third party integrators) involved? Be honest about the current reality, not the aspirational org chart.

Step 2: State the trigger condition check.
Go through the four trigger conditions (blocked deploy cadence, independently versioned surfaces, acquired/legacy apps, compliance isolation) one by one. For each: is it currently true? Would it be true in the next six months with high confidence, or is it speculative? Mark each as TRUE / FALSE / SPECULATIVE.

Step 3: Score the alternatives on the three axes.
Fill out the comparison table (see artifact below) for your specific situation. The scores should reflect your team's actual operational capacity, a small team with no platform engineering experience scores federation's integration cost higher than a team with existing CDN infrastructure and contract testing tooling.

Step 4: Write the recommendation.
Based on Steps 1 3, state the recommended architecture clearly. If the recommendation is "not federation," name the alternative and state what would need to change for federation to become the right answer. If the recommendation is "federation," state which trigger condition justifies it.

Step 5: If recommending federation, list the adopt triggers.
Adopt triggers are the conditions that must be true before a new remote is extracted. Example: "A team with a separate deploy cadence exists AND the surface area is large enough to justify a separate build." These triggers exist so that future engineers do not add remotes for convenience and erode the governance model.

Step 6: List the unwind signals.
Unwind signals are the observable conditions that should prompt a re evaluation. Name them specifically for your product. Example: "Quarterly shared dep upgrade takes more than X person days of coordination across teams."

Step 7: If adopting federation, write the governance plan.
Name the owner of shared version ranges. Name the exposed contract versioning process. Name the deploy skew testing strategy. Name the retrospective cadence. Keep it short enough to fit on one page; if it does not fit on one page, it will not be followed.

Produce the Artifact.

The decision dossier. Copy this template, fill it in for your product, and share it with the team before any federation work begins (or continues).

Pitfalls.

Pitfall 1: Adopting federation for resume or trend reasons.
The tell: the justification for federation is "it's the modern approach" or "everyone is doing micro frontends" rather than a specific, named trigger condition. The team is more excited about the architecture than about the problem it solves. Federation blog posts are cited; the org chart is not.
Fix: require a written trigger condition check (as in the dossier above) before any federation work begins. If no trigger condition is met, the work does not start. If someone cannot articulate which specific organizational problem federation solves for this product, that is the answer.

Pitfall 2: Ignoring Conway's Law.
The tell: the federation boundary does not map to a real organizational boundary. Two engineers on the same team own the host and the remote. The teams that own different remotes still coordinate on every deploy. The "team separation" exists on a slide deck from a reorg six months ago that never materialized.
Fix: draw the proposed federation boundary on an org chart, not an architecture diagram. If the same manager owns both sides of the boundary, or if the teams sit in daily standups together, the boundary is not real enough to justify federation's cost. Match the architecture to the org reality, not the aspiration.

Pitfall 3: "We might split teams someday" as justification.
The tell: the decision is phrased as future proofing. "When we hire more engineers, we'll want independent deployability." "If we ever get acquired, we'll need this flexibility." These are speculative, unbounded hedges. The cost of federation is paid today and every day after. The speculative payoff may never arrive.
Fix: treat "we might split teams" the same way you treat "we might need to scale to a billion users", acknowledge it, document it as a trigger condition for a future decision, and do not pay the infrastructure cost until the condition is actually true. Build the modular monolith with clean domain boundaries, which makes a future federation extraction straightforward when the org change actually happens.

Pitfall 4: No governance, so shared ranges rot.
The tell: the shared config has accrued version ranges that nobody fully understands. Some entries have requiredVersion from three years ago that no longer reflects what any team is actually shipping. Two remotes specify different acceptable ranges for the same library and nobody knows which one wins. Engineers edit the shared config to unblock their own work without consulting anyone.
Fix: assign explicit ownership of the shared config on day one of federation adoption. Make changes to it a pull request with review operation, not a one engineer edit. The governance plan in the dossier should name this owner and this process. Without it, the shared config becomes a liability rather than a coordination mechanism.

Pitfall 5: Never revisiting a premature adoption.
The tell: the federation infrastructure is treated as permanent. Nobody asks whether the trigger conditions are still true. The unwind signals are accumulating, coordination overhead is high, deploy skew bugs are recurring, but the response is to add more tooling rather than to question the architecture. "We can't go back now" is the explanation, even though the consolidation path is actually bounded and survivable.
Fix: put the retrospective on the calendar at the time of adoption, not after problems appear. Make "is this still the right architecture?" a regular agenda item, not an emergency question. The decision to federate is not permanent. Architectural commitments that cannot be revisited are liabilities.

Pitfall 6: Conflating code modularity with deploy independence.
The tell: the argument for federation is that it "forces good module boundaries" or "makes teams think about their public API." These are real benefits, but they do not require runtime composition. A well organized monorepo with strict lint rules enforcing module boundaries achieves the same modularity benefit at build time, with no runtime risk and no share scope negotiation.
Fix: distinguish clearly between two separate goals. Code modularity is cheap, it is a matter of file structure, import discipline, and static analysis. Deploy independence is expensive, it requires runtime composition, shared dep coordination, contract versioning, and observability plumbing. If the goal is code modularity, use code modularity tools. Only reach for federation when the goal is deploy independence across a real organizational boundary.

Terms Used.

Module Federation: A Webpack 5 (and now Rspack/Vite) feature allowing one built JavaScript application (a remote) to expose modules that another built application (a host) can load and execute at runtime, without the host being rebuilt.

host: The application that consumes exposed modules from one or more remotes at runtime. The host declares a remotes config listing where to find each remote's container.

remote: The application that builds and publishes a remoteEntry and declares an exposes config listing which of its modules are available for other applications to consume.

remoteEntry: The manifest file emitted by a remote's build that the host fetches at runtime to discover available modules and their chunk URLs.

exposes: The ModuleFederationPlugin config key on a remote that lists which internal modules are made available for external consumption, mapped to public facing import keys.

remotes: The ModuleFederationPlugin config key on a host that lists the known remotes by name and URL, so the host knows where to fetch each remote's remoteEntry.

shared: The ModuleFederationPlugin config key on both host and remote that declares which npm dependencies should be negotiated at runtime to produce a single shared instance rather than loading duplicates.

share scope: The runtime registry where all loaded Module Federation containers register their available shared module versions and negotiate which version each consumer gets.

singleton: A shared config option  that instructs the share scope to use only one instance of a dependency across all consumers, rather than loading multiple versions.

requiredVersion: A shared config option specifying the semver range that a consumer declares as acceptable for a given shared dependency; used during version negotiation to determine compatibility.

strictVersion: A shared config option that causes a hard runtime error if the negotiated shared version does not satisfy the consumer's requiredVersion, rather than falling back silently.

version negotiation: The runtime process by which the share scope selects which installed version of a shared dependency to use, balancing requiredVersion constraints across all registered consumers.

eager sharing: A shared config mode where the shared dependency is included in the initial chunk rather than being loaded lazily, allowing synchronous access but increasing initial bundle size.

lazy sharing: The default shared config mode where shared dependencies are loaded on demand, requiring the async boundary (bootstrap split) pattern for entry points.

bootstrap split: The pattern of moving application startup code into a bootstrap.js file dynamically imported from index.js, required to allow Module Federation to perform lazy share scope initialization before any module code runs.

async boundary: The point in a federated application where a dynamic import call crosses from the host's synchronous execution context into a lazily loaded module, allowing the runtime to initialize sharing before code runs.

ModuleFederationPlugin: The Webpack 5 plugin that implements Module Federation, accepting the name, filename, exposes, remotes, and shared configuration.

MF2 runtime: The Module Federation 2.0 runtime API, introduced to provide programmatic control over remote registration (registerRemotes), loading (loadRemote), and lifecycle hooks (runtime plugins), decoupling the federation runtime from the Webpack build.

manifest: In MF2, a JSON file emitted alongside the remoteEntry that describes available modules, their versions, and chunk metadata, enabling richer runtime decisions about which remote version to load.

runtime plugin: In MF2, a lifecycle hook mechanism allowing custom logic to intercept and modify remote loading, sharing, and error handling at runtime.

loadRemote: The MF2 API for programmatically loading a module from a registered remote at runtime, returning a promise that resolves to the module's exports.

registerRemotes: The MF2 API for dynamically registering remote entries (name + URL) at runtime, enabling the host to defer remote discovery until runtime config or an API call provides the URLs.

dynamic remote: A remote whose URL is not known at host build time but is resolved at runtime from environment config, an API call, or a feature flag system.

static remote: A remote whose URL is hardcoded in the host's remotes config at build time.

build time composition: The pattern of assembling an application from its constituent parts at build time, via imports, npm packages, or monorepo workspace references, producing a single deployable artifact. Contrast with runtime composition.

runtime composition: The pattern of assembling application parts in the browser at runtime, where the host fetches and executes remote code after the initial page load. Module Federation implements this pattern.

modular monolith: A single deployable application organized internally with strict domain boundaries, enforced module interfaces, and clear ownership, achieving code modularity without runtime composition.

independent deployability: The ability for a team to ship a new version of their artifact to production without coordinating the timing with any other team's deploy. The primary value proposition of Module Federation.

deploy skew: The condition where the host and one or more remotes are running different versions in production simultaneously, because they were deployed at different times. A class of integration bugs unique to federated systems.

contract versioning: The practice of explicitly versioning the public interface of an exposed module, maintaining backwards compatibility or communicating breaking changes with deprecation cycles, analogous to versioning an npm package's public API.

exposed contract: The public API surface of a remote's exposed module, its exported function signatures, component props, and module structure, as consumed by host applications.

breaking change: A change to an exposed contract that makes it incompatible with existing consumers, removing an export, changing a prop type, renaming a module, requiring coordinated adoption across teams.

shared version drift: The gradual divergence of shared dependency version ranges across remotes over time, producing an increasingly complex version negotiation landscape and increasing the risk of negotiation failures.

stale remoteEntry: A cached remoteEntry file that no longer corresponds to the latest deployed version of a remote, causing the host to load outdated module references or request chunk URLs that no longer exist.

content addressed chunk: A JavaScript chunk whose filename includes a hash of its content, making it immutable and safely cacheable indefinitely. When content changes, the hash changes and a new URL is produced.

immutable deploy: A deployment strategy where each version of an artifact is published at a stable, permanent URL (typically content addressed), so that consumers loading a specific version always get the same code regardless of when they load it.

cache invalidation: The process of ensuring that clients stop serving a cached version of a resource and fetch an updated one. In federation, managing cache invalidation for the remoteEntry (which must be fresh) versus chunks (which can be immutable) requires different cache headers.

chunk 404: A runtime error where the host or remote attempts to load a JavaScript chunk whose URL no longer exists, typically because a new deploy replaced the content addressed chunks and the old remoteEntry references are now stale.

CORS: Cross Origin Resource Sharing, the browser security mechanism that restricts which origins can load resources from a given server. Remote assets served from a different origin than the host must include appropriate headers, or the host will fail to load them.

error boundary: A React component that catches JavaScript errors in its child tree and renders a fallback UI, preventing a single component failure from propagating and crashing the entire application.

suspense: A React mechanism for declaratively specifying loading states while asynchronous data or components are being resolved, typically used in federation to handle the async nature of remote imports.

fallback: The UI rendered by an error boundary or Suspense when the primary content has failed or is loading. A well designed fallback preserves as much host functionality as possible and clearly communicates the failure to the user.

blast radius: The scope of a failure, which parts of the application or user experience are affected. In federation, the blast radius of a remote failure can be contained to one surface by a well placed error boundary, or can expand to the entire host if boundaries are absent.

Conway's Law: The observation that organizations tend to design systems that mirror their own communication structures. Relevant to federation architecture: the federation topology should reflect the actual org topology, or the architecture will fight the org.

team topology: The structure of how engineering teams are organized, what they own, how they communicate, and what their deploy cadences are. The primary input to the federation architecture decision.

npm package: A versioned artifact published to an npm compatible registry, consumed by other projects via package.json dependencies. A build time composition primitive, in contrast to the runtime composition of Module Federation.

iframe: An HTML element that embeds a separate browsing context (a separate HTML document) inside a host page. Provides strong runtime isolation but high UX integration cost.

web component: A suite of browser native APIs (Custom Elements, Shadow DOM, HTML Templates) enabling encapsulated, reusable components consumable by any framework. A potential alternative to federation for cross framework sharing.

monorepo: A single version controlled repository containing multiple related packages or applications, enabling build time composition with shared tooling and unified versioning. Often the right alternative to federation for co owned codebases.

governance: The explicit policies, ownership assignments, and processes that maintain a federated system's health over time, including shared version range ownership, contract versioning, deploy skew testing, and regular architectural retrospectives.

trigger condition: A specific, observable, pre agreed organizational or technical condition that justifies adopting federation. Should be documented in advance and verified before adoption, not assumed.

unwind signal: A specific, observable condition that indicates a federated system is no longer producing a net positive return and should be evaluated for consolidation back into a modular monolith.

distributed system: A system whose components run on multiple independent processes or hosts, communicating over a network. Module Federation makes a frontend application a distributed system in miniature, with all the attendant failure modes of network latency, partial availability, and version skew.

public API contract: The explicit, versioned interface between a remote's exposed modules and their host consumers. Must be treated with the same discipline as an API between microservices.

Invalid hook call: A React runtime error thrown when React hooks are called from a component that is using a different React instance than the one that rendered its ancestors. The classic symptom of a missing on the react shared dependency in a federated system.

TTFB: Time to First Byte, the elapsed time from a navigation request to when the browser receives the first byte of the response. Used as a performance indicator in SSR and CDN discussions.

SSR: Server Side Rendering, the pattern of rendering a React (or other framework) application on the server and sending HTML to the client, improving TTFB and SEO. Creates additional complexity in federation due to the need for separate server and browser share scopes.

feature flag: A runtime configuration switch that enables or disables a feature for a subset of users. In dynamic federation, feature flags can be used to control which remote version is loaded for which users, enabling gradual rollouts.

Going Deeper.

This is the capstone rung. It does not point forward to a rung 11 because there is no rung 11, this is the architect's judgment seat, where everything from the ladder converges. The "going deeper" here is synthesis: returning to the earlier rungs with the perspective of this one.

Read (synthesis by rung):
Rung 3 (shared singletons) and Rung 4 (version negotiation): These are where the "shared dependency coordination across teams" line item of the tax lives in code. Understanding them deeply gives you the ability to evaluate whether your team has the operational discipline to manage the shared config over time.
Rung 5 (dynamic remotes) and Rung 9 (deployment topology): These are where independent deployability actually gets implemented. The complexity here is the practical face of the payoff. If implementing these feels like a disproportionate amount of infrastructure for your team size and product maturity, that is signal.
Rung 7 (failure modes) and Rung 8 (observability): These are where the runtime risk lives. Before adopting federation, read these rungs and honestly ask: do we have the operational capacity to instrument and recover from these failure modes? If the answer is no, the architecture is ahead of the team's operational maturity.

Practice:
Take a real product you work on or know well. Fill out the decision dossier template with honest scores. If you are already in a federated system, fill out the unwind signals section and assess whether any are currently true.
Find a federated open source codebase (many exist as reference implementations). Read its shared config and its error boundary structure. Would you score its governance as adequate? What would you change?
Write the governance plan for a hypothetical two team federation. Include: owner of shared config, contract versioning process, deploy skew testing strategy, retrospective cadence. Keep it to one page. If you cannot keep it to one page, simplify the governance model until you can, a governance model nobody can hold in their head will not be followed.

Bridge (capstone synthesis):
There is no rung 12 to bridge to. This rung is the bridge in the other direction, back down through the whole ladder, now with the question "was all of this necessary?" The engineer who can answer that question with honest analysis, backed by a decision dossier rather than a gut feeling or a trend following impulse, is the engineer whose architectural decisions age well. The ladder taught you how federation works. This rung teaches you when to build it, when to hold off, and when to take it apart. That judgment is the whole point.


Part 15. Debug.

Module Federation: Debugging at Staff Level.
When a runtime composed frontend breaks, the error is almost never where the symptom is, this is the discipline of chasing failures across a network boundary you can't see and a share scope you have to interrogate.

Debugging Module Federation is debugging a distributed system that happens to render pixels. The single hardest thing to internalize is that the stack trace lies about ownership: a "Invalid hook call" surfaces in the host's React, but the cause is a remote's build config; a white screen shows in your product, but the fault shipped in another team's Tuesday deploy. Everything in this playbook exists to fight that displacement, to move fast from where it hurts to where it broke. If the terms here are unfamiliar, read the concepts ladder first; this page assumes you hold the host/remote/share scope model and want to know how to work a live failure.

How this layer fails.

Federation has a characteristic failure taxonomy, and naming the family early is half the triage. These are not generic frontend bugs; they are the specific ways a runtime composed, independently deployed UI comes apart.
Singleton duplication. The framework runtime ends up loaded twice because sharing didn't negotiate a single copy. Tell: "Invalid hook call," a context provider whose consumers see the default value, instanceof failing across the boundary. This is the flagship federation bug and it has nothing to do with the component that threw.
Deploy skew. Host is on one version, remote on another, because they deploy independently, the steady state of a multi team system, not an edge case. Manifests point at chunks that no longer exist; a contract the host expects has already changed on the remote.
Stale entry vs fresh chunk. A subspecies of skew and a top production killer: the CDN serves a cached remoteEntry that references chunk filenames the newest deploy already rotated away, so the entry loads (200) and its chunks 404. Caused by wrong cache headers on the one mutable file in a content addressed deploy.
Contract breaks. A remote ships a breaking change to an exposed module's props, return shape, or key name, and every host silently breaks with no build error, because the boundary is resolved at runtime and, absent type distribution, is untyped.
Version negotiation failures. Shared ranges drift incompatible after a routine upgrade. Depending on config this fails loud (a strictVersion hard error) or degrades quiet (a fallback second copy plus a console warning that no one reads), the quiet one is worse because it reintroduces singleton duplication invisibly.
Network and origin failures. The remote is simply down, its entry 404s, CORS blocks the cross origin fetch after an origin change, or an immutable deploy assumption was violated and a hashed chunk vanished. These are ordinary distributed system outages wearing a frontend costume.
Load ordering hazards. On dynamic remotes, sharing wasn't initialized before a remote that depends on shared packages loaded, or registration didn't complete before the import, so the remote finds no singleton and bundles or errors.
SSR/hydration mismatch. Server and client resolved different remote versions across two different share scopes; the server rendered with the remote it had, the client hydrated with the remote it has, and they disagree.

The triage sequence.

The first fifteen minutes have an order, and the order is not arbitrary, it walks the request sequence from outside in, cheapest and most common cause first, so you spend expensive tools only after the cheap ones cleared their suspects.
Reproduce and locate the symptom family first. Before any tool, classify: is this a nothing renders (network/load), a renders wrong/hooks throw (singleton), or a worked yesterday, broken today (skew)? The family selects the next move. Debugging federation without first naming the family is how people spend an hour in the wrong layer.
Open the Network panel and read the load cascade. For anything network shaped, this is second because it is cheap and it eliminates or confirms the most common causes at once: did the remoteEntry load (status, origin, cache headers)? Did its chunks follow, or did they 404? An entry that 200s with 404ing chunks is stale entry skew, full stop, you're done localizing. An entry that never fired sends you back into host logic. This one panel resolves a large fraction of incidents before you touch a debugger.
If it loaded but behaves wrong, interrogate the share scope. Third, because it targets the singleton family specifically and it's the tool people forget exists. Count copies of the framework runtime in the scope. Two Reacts is the answer to most "renders but broken" bugs, and the scope shows you which one the remote resolved to and therefore which config let the duplicate in.
If the contract looks wrong, diff the manifest against expectation. Fourth, because contract breaks masquerade as host bugs. Pull the live remote's manifest/entry and check the exposed key actually exists and the shared requirements match what the host offers. This is where "we didn't change anything" gets falsified with evidence.
Only now, the debugger and the remote's source. Last, because stepping through code is the most expensive move and the previous four steps have usually already localized the fault to a layer, often a layer the debugger can't even see (a CDN header, a negotiation outcome). You reach for the debugger to understand a confirmed bug in a known module, not to go fishing.

The why behind the order: federation failures cluster at the boundary, not in the business logic, and the boundary is observable with cheap network/registry inspection long before it's observable in a debugger. You go outside in because the outside is both cheaper to check and more likely to be guilty.

Localizing the fault.

The core question in a federated system is always whose code, and the fastest way to halve the search space is to cut along the boundaries the architecture already gives you.
Cut host vs remote with a version pin. Point the host at a known good previous version of the suspect remote (dynamic remotes make this a config change; the runtime plugin can override the URL). If the symptom vanishes, the fault is in the remote's newer deploy and you've eliminated the host entirely. If it persists, the host or the negotiation owns it. One swap, half the system cleared.
Cut network vs runtime at the Network panel. Everything loaded with 200s and correct chunk names becomes the fault is in runtime resolution or the code itself, not delivery; go to the share scope. Something 404'd or was blocked becomes the fault is delivery/deploy, and no amount of debugging the component will help. This split is free and it's the most common early fork.
Cut singleton vs contract with the share scope. "Renders but wrong" forks two ways: duplicated framework runtime (scope shows two copies becomes singleton bug) or a shape mismatch (scope is clean, single copies becomes contract bug, go diff the manifest). Reading the scope decides which half you're in without touching either team's source.
Bisect deploy skew by version pair, not by commit. The relevant axis in federation is the (host version, remote version) pair, not a single linear history. When something breaks across deploys, hold host constant and walk remote versions (or vice versa) until the pair flips from working to broken. The flip identifies which side's change is load bearing, which no single repo can tell you, because the break lives in the combination, not in either repo alone.
Reproduce skew locally to shrink the loop. You cannot bisect a bug you can only see in production. Build the remote at the suspected version, run the host against it locally, and watch the share scope resolve. This converts a slow production only investigation into a fast local one, and reproducing deploy skew locally is a skill you build deliberately, because local defaults hide it (every remote on the same version).

The hard bugs.

The two Reacts heisenbug. The classic. It appears only when a specific remote loads, throws deep in React internals, and points its finger at code that is completely innocent. It's a heisenbug because whether the duplicate loads can depend on load order, negotiation timing, and which chunk won the race. A staff engineer corners it by refusing to read the stack trace as truth and going straight to the share scope to count copies, then walking back to why the second copy was allowed, a missing or non singleton shared entry, a requiredVersion mismatch that triggered a lenient fallback, or a dynamic remote ordering bug where sharing wasn't primed before the load. The trace tells you where it crashed; the scope tells you what actually happened.

Stale entry vs fresh chunk. Prod only, intermittent, and maddening because it clears the moment the CDN cache expires, so it "fixes itself" right as you start looking, then returns on the next deploy. It's caused by the mutable remoteEntry being cached longer than the deploy cadence, so users get an old entry pointing at rotated away chunk names. Corner it by reading the entry's cache headers and comparing the chunk names it references against what the remote's current deploy actually serves; if they disagree, you've caught it without a repro. The real fix is infrastructural, immutable content addressed chunks plus correct, short cache headers on the entry, not application code.

The silent contract break. A remote widens a type, renames an expose, or changes a return shape, and because the boundary is untyped at runtime, nothing errors at build, the host just misbehaves in production for a subset of users. It's a nightmare because there's no crash to trace and the two teams each believe their side is correct. Corner it by diffing the live manifest against the host's expectation and by treating type distribution as the permanent fix: with the exposed shared, the next such change becomes a consumer side build error instead of a production incident.

The SSR hydration mismatch. Server and client resolve different remote versions across two different share scopes; the server rendered markup and the client hydrated tree disagree, producing hydration errors or subtly wrong UI that only shows under real SSR traffic. It's among the hardest because it spans two runtimes and two share scopes, and local dev often runs only one path cleanly. A staff engineer corners it by pinning the remote version identically across the server and client resolution paths (a runtime plugin is the natural place to enforce the pin) so both scopes resolve the same artifact, then verifying the server and client manifests agree.

The negotiation fallback ghost. A shared range drifts incompatible, singleton isn't strict, and federation quietly loads a second copy with only a console warning, so you get intermittent singleton duplication symptoms with no error at all, just wrongness. Corner it by reading the share scope for unexpected extra versions and by auditing whether the fragile singletons (framework, router, global store) are configured strict enough to fail loud rather than degrade quiet. The judgment call, strict for fragile singletons, lenient for disposable utilities, is the actual fix.

False trails.

Federation is unusually rich in symptoms that point confidently at the wrong cause. Knowing the misdirections saves the hour.
The stack trace's origin frame. It names the host's framework code because that's where the crash surfaced, and it tempts you to debug the host. In singleton and contract bugs the host is innocent. Trust the failure family, not the frame.
"It works locally." The most expensive false trail in the domain. Local runs every remote on the same version on the same origin, the one configuration production never has. Local success is not evidence the code is correct; it's evidence you haven't reproduced deploy skew. Never let it close an investigation.
Blaming the component that threw. In a two Reacts bug the throwing component is a bystander; it merely called a hook in a page that has two Reacts. Rewriting it changes nothing. The scope, not the component, holds the cause.
A recent host deploy. When a federated app breaks, suspicion falls on whoever deployed last, usually the host team, because they're watching. But the remote deploys independently and invisibly; the actual change may be a remote another team shipped hours earlier with no notification to you. Check the version pair, not just your own history.
CORS as the root cause. A CORS error in the console is real but is often downstream of a wrong URL, a failed origin config, or a remote that moved, the browser reports the cross origin symptom, not the misconfiguration that caused the fetch to go somewhere it shouldn't. Confirm the URL and origin are what you intended before you go rewrite CORS policy.
"The remote is slow" for an intermittent failure. Latency gets blamed for what is actually a flaky chunk 404 or an intermittent negotiation fallback. Slowness is a distribution you confirm with timings across many loads, not a conclusion you draw from one bad experience.

When to stop debugging.

The staff judgment in a federated system leans hard toward mitigate first, because the blast radius is other teams' users and the mechanisms give you clean, surgical mitigations that a monolith doesn't. You stop root causing and stabilize when the failure is user facing and you hold a faster lever than the fix.
Roll back the one remote, not the system. Federation's entire value, independent deploys, cuts both ways as a recovery tool: you can roll exactly one remote back to its last known good version without touching the host or the other remotes. If a bad remote deploy is white screening a region, pin or roll that remote first and root cause after. This is usually faster than diagnosing, and it contains the blast radius immediately.
Override the URL or version via runtime plugin as an in flight tourniquet. When you can't redeploy fast, the runtime plugin's URL/version override lets you point the host at a good remote build from the host side, a mitigation that ships at host cadence when the remote team is unavailable.
Let the error boundary hold the line. If the fallback is doing its job, a broken remote is already contained to "this section is temporarily unavailable" rather than a page wide outage. That containment buys you the room to root cause calmly instead of under a full incident. If the boundary isn't holding, the first fix is the boundary, not the bug.
Preserve evidence while you stabilize. The discipline that separates staff from panic: before you roll back and erase the broken state, capture what you'll need to root cause later, the exact host/remote version pair that was live, the failing remoteEntry and its cache headers, the manifest of the bad deploy, a console snapshot of the share scope, and the error reports with their provenance tags. A rollback that destroys the only copy of the failing configuration trades a short outage for an unsolvable mystery. Snapshot first, then stabilize.

The line to hold: root cause when the failure is contained and understanding is cheap; mitigate first when users are hurting and you hold a one remote rollback or a URL override that stops the bleeding now. In federation the mitigation is usually surgical and usually faster than the diagnosis, which is exactly why the evidence discipline matters, because the easy rollback is also the easy way to lose the case.

See also.
Tools, the instruments this playbook puts in sequence
Concepts ladder, the model every move here assumes
L07: distributed system failure modes, the failure catalog in depth
L06: loading, fallbacks, and error boundaries, the containment layer mitigate first depends on
Distributed systems, the parent discipline, since a federated UI is a distributed system in the browser
Incident response, the mitigate first, preserve evidence discipline generalized


Part 16. Tools.

Module Federation: Tools.
The instrument panel for a UI that is secretly a distributed system, what to look at when a remote refuses to load, drifts a version, or white screens someone else's page.

Module Federation gives you almost no purpose built "tools" in the CLI sense, and that is exactly the trap. The mechanism hides inside a bundler plugin, and the failures surface as ordinary looking browser errors three layers away from the cause. A staff engineer's toolbox here is therefore a deliberate assembly of general purpose instruments, the Network panel, the share scope registry, the manifest, the runtime plugin hook, pointed at federation specific questions. This page is about pointing them well. If the vocabulary here (host, remote, remoteEntry, share scope, singleton, manifest) is unfamiliar, climb the concepts ladder first; the tools only make sense once you hold the host becomes remoteEntry becomes exposed module request sequence in your head.

The toolbox at a glance.

Core tools, deeply.

The browser Network panel.

What it is. The single most load bearing instrument in federation debugging, because every federated import is a network call and the Network panel is where network calls become visible. It shows you the remoteEntry request, its status, its response headers, and then the cascade of chunk requests the container triggers when the host asks for an exposed module.

How a staff engineer actually uses it. Not to confirm "the request happened", to read the shape of the cascade against the mental model. You know the sequence must be: entry loads (200, correct origin, correct content type), then the container's chunks load, then the shared dependency chunks resolve. When a remote fails to render, you are looking for exactly where that cascade breaks and what the break means. An entry that 200s but whose chunks 404 is the signature of stale entry vs fresh chunk skew, the CDN served yesterday's entry pointing at filenames today's deploy already rotated away. An entry that never fires at all means the host code path never reached the load, which points you back into host logic, not the remote. You are also reading cache headers on the entry specifically, because the entry is the one mutable file in a content addressed deploy and getting its caching wrong is a top three production failure.

One power move. Filter to the remote's origin and reload with the cache disabled, then compare the entry's response body (or its referenced chunk names) against what the remote's current deploy actually serves. If they disagree, you have caught deploy skew red handed without touching a debugger, the entry the browser got is not the entry the remote is publishing.

Blind spot. The Network panel cannot tell you why two Reacts ended up on the page. It shows you that two React chunks loaded; it cannot show you that the share scope failed to negotiate a singleton. For that you need the share scope registry. Network tells you what crossed the wire, never what the runtime did with it.

The share scope registry.

What it is. The runtime registry where every container offers its versions of shared packages and consumers resolve against what is present. On a Webpack build it is reachable in the console as webpack share scopes.default after sharing has initialized; the MF2 runtime exposes the same concept through its runtime API. This is the ground truth for the entire class of "why are there two copies" bugs.

How a staff engineer actually uses it. When you see "Invalid hook call," a context provider that renders but whose consumers get the default value, or an instanceof that fails across the boundary, you do not guess, you inspect the scope and count copies. You are asking: for react, how many versions are registered, which one resolved, and did the remote get the shared singleton or fall back to its own bundled copy? A single entry that both host and remote point at is the healthy state; two entries, or a remote resolving to a version the host never offered, is the disease. This is also where you confirm the ordering hazard on dynamic remotes: if sharing was not initialized before the remote loaded, the scope will show the remote never found the singleton and bundled its own.

One power move. Reproduce deploy skew locally by running the host against a remote built on a deliberately bumped shared version, then read the scope to watch negotiation resolve, or fail. This turns the abstract "what happens when versions drift" into a concrete, observable outcome you can point a team at, and it is the only honest way to test the steady state of a multi team deployment before it hits production.

Blind spot. The scope tells you what resolved, not what should have. It cannot tell you the two teams disagree on intent, that one meant React 18 to be a strict singleton and the other treated it as tolerant. That intent lives in the shared config and the governance around it, not in the runtime registry.

The MF2 manifest and the remoteEntry.

What it is. The remote's public contract in file form. The bare remoteEntry is the minimal container descriptor, name, exposed modules, shared declarations. The Module Federation 2.0 manifest is a richer descriptor layered on top, carrying enough metadata for tooling (type generation, richer runtime resolution, provenance) to work against. Reading it is how you answer "what does this remote actually claim about itself."

How a staff engineer actually uses it. When a cross boundary import fails with a module not found or a shape mismatch, you go to the source of truth rather than trusting the host's assumptions. Does the exposed map actually contain the key the host is importing? Did a remote deploy silently drop or rename an expose? What shared versions does this build require, and do they match what the host offers? You treat the manifest the way a backend engineer treats an OpenAPI spec, the declared contract you diff against the observed behavior. When a team swears "we didn't change anything," the manifest from the live deploy versus the manifest the host expected settles it.

One power move. Diff the live manifest against the last known good one across a suspected bad deploy. A vanished expose key, a widened requirement range, or a bumped shared version jumps out immediately and localizes a contract break to the exact remote and the exact field, no bisection required.

Blind spot. The manifest describes intent and declaration, not runtime reality. A remote can declare it exposes a component and still throw on evaluation because of a bug in that component's code. The manifest says "I offer this"; it cannot say "and it works."

Runtime plugins (MF2 init hooks).

What it is. The Module Federation 2.0 runtime accepts plugins that hook the lifecycle of remote loading, you get injection points around resolution and load. This is the one genuinely federation native instrument, and it is where the observability and control that federation otherwise lacks gets added deliberately.

How a staff engineer actually uses it. Not as an afterthought during an incident, but as installed plumbing. You use the hook points to tag every remote load with its name and build id so downstream errors carry provenance, to time each load so a slow remote shows up as a metric rather than a user complaint, to override remote URLs per environment so one host artifact serves staging and production, and to inject auth headers on remote fetches where the entry sits behind a gate. The staff insight is that federation gives you a place to inject cross cutting behavior across every boundary at once, the equivalent of middleware for a distributed frontend, and that place should be populated before you need it.

One power move. Wire load time attribution in a runtime plugin so that the moment a remote loads, its name and version are stamped onto the error reporter's scope. Then any exception that remote throws for the rest of that session is automatically attributed, you have pre solved the "which remote broke" question for every future error, not just the one you are chasing.

Blind spot. A runtime plugin runs inside the host's realm, so it can only observe and shape what the host's runtime sees. It cannot reach into a remote's server side render on a different runtime, and it cannot fix a contract that is wrong, it can pin, override, and instrument, but pinning a broken version to a working one is a mitigation, not a cure.

The error boundary and a real error reporter.

What it is. The pairing that converts a remote's failure from a page wide catastrophe into a contained, attributed report. The error boundary (from the fallbacks rung) catches the throw and renders a fallback; the reporter (a Sentry class tool) captures it with the sourcemapped stack and the provenance tags the runtime plugin attached.

How a staff engineer actually uses it. As the production truth channel for a system you cannot fully test locally. The boundary keeps one team's bad deploy from white screening everyone; the reporter answers which remote, which version, which line, the three questions that make a multi team bug ownable. Without sourcemaps served and uploaded per remote, a production stack trace resolves to minified frames in someone else's bundle and is nearly undebuggable, so the staff engineer treats per remote sourcemap upload as non negotiable infrastructure, not a nicety.

One power move. Instrument the boundary to report the failure layer alongside the error, manifest fetch failed, chunk fetch failed, module threw on evaluation, or version negotiation failed, because each layer implicates a different owner and a different fix, and an error that already knows its layer routes itself to the right team.

Blind spot. An error boundary only catches what renders through React's tree. A failure in the load machinery before the component mounts, or an async error outside the render path, can slip past it, which is why the Network panel and synthetic monitoring stay in the kit.

Choosing under pressure.

"A remote won't render." Network panel first, always. Confirm the entry loaded (status, origin, cache headers) and the chunk cascade completed. The break's location in the cascade tells you whether you are chasing the remote (entry/chunk 404), the host (load never fired), or negotiation (everything loaded, still broken becomes pivot to the share scope). Starting anywhere else is guessing.

"Invalid hook call" / dead context / broken instanceof. Skip the Network panel; this is a singleton problem by signature. Go straight to the share scope registry and count copies of the framework runtime. The answer is almost always two Reacts, and the scope shows you which config let the second one in.

"It works locally but breaks in production." This is deploy skew until proven otherwise. Diff the live manifest against expectations, check the entry's cache headers in the Network panel for stale entry vs fresh chunk, and reproduce locally by pointing your host at a remote built on a bumped shared version. Local success is not evidence here, local runs every remote on the same version, which is the one configuration production never has.

"A remote is intermittently slow or flaky." Reach for the runtime plugin timings and synthetic monitoring, not a debugger. You need the pattern across loads, not one stack trace: is a specific remote's entry consistently slow, is it a specific region/CDN edge, is it correlated with that team's deploys? Single request tools cannot see a distribution.

Setup that pays rent.

The staff move in federation is that the incident is not the time to add instrumentation, a distributed frontend that is unobservable at 2 a.m. is a design defect you shipped, not bad luck. Configure these before you need them:
Per remote sourcemaps, served and uploaded. The single highest leverage investment. Without it, every production error from a remote is a minified stack in a foreign bundle. With it, errors resolve to real code and real lines. Do this first.
Load time provenance in a runtime plugin. Stamp remote name and build id onto every load so errors, traces, and slow load metrics all carry which remote which version automatically. You are pre answering the only question that matters during a multi team incident.
Error boundaries with layer aware fallbacks around every remote subtree. Non negotiable. One remote's failure must never white screen the host, and the fallback should distinguish unreachable remote from broken remote from version mismatch because each is a different response and a different alert.
Synthetic monitoring / health checks on every remoteEntry. A cheap continuous probe that fetches each entry and validates it, so you learn a remote is down before a user does, and so an entry that starts serving a stale reference trips an alert instead of a support ticket.
Type distribution for every exposed module. The MF2 type plugin (or published ) turns the exposed contract from any into a checked interface, so a remote that widens a type or drops a prop produces a build error at the consumer instead of a runtime surprise. Types crossing the boundary are the contract; leave them untyped and you have no compile time contract at all.
Governance for shared version ranges. Not a tool but the substrate the tools report against: someone owns the shared ranges, exposed contracts are versioned like public APIs, and deploy skew is a tested scenario in CI. Without this, the share scope registry just shows you drift you have no authority to fix.

See also.
Debugging at staff level, the playbook that puts these instruments in sequence
The concepts ladder, the mental model the tools point at
Micro frontends, the architectural pattern federation most often implements
Webpack, the bundler that carries ModuleFederationPlugin
Distributed systems, the failure thinking federation demands, applied to the browser


Part 17. Dictionary.

Module Federation, Runtime Composed Frontends, Dictionary.

Every term used across all ten lessons, defined in plain English. Use this as a reference while climbing the ladder, terms appear in roughly alphabetical order.
Async boundary: The point in code where JavaScript execution must pause to wait for a dynamically loaded chunk to arrive over the network. In Module Federation, any import that crosses a remote boundary is inherently asynchronous; the host cannot receive the module synchronously the way it can with a local bundled import.
Bidirectional federation: A topology where two applications each declare the other as both a host and a remote simultaneously, so each can consume modules from the other. This is possible but increases coupling between teams and makes deployment ordering more complex.
Blast radius: The scope of user visible damage when a single failure occurs. In a federated system, blast radius is scoped to the host pages that consume the failing remote, other pages remain functional, which is one of federation's key resilience advantages over a monolith if error boundaries are in place.
Bootstrap split: The pattern of moving the application's entry code into a bootstrap.js (or similar) file that is imported dynamically  from a thin index.js. This creates an async boundary at startup, which is required when using eager shared dependencies so the share scope negotiation can complete before the app code executes.
Breaking change: A modification to a remote's exposed contract that causes consuming hosts to fail or behave incorrectly. Examples include removing or renaming an exported function, changing a prop's type, or altering a required shared dependency version in an incompatible way.
Build ID: A unique identifier stamped into a build artifact at compile time, used to correlate a chunk, a sourcemap, and a remoteEntry to a specific deployment. Useful for error attribution, you can tell which exact build a stack trace came from.
Build time composition: Assembling multiple frontend modules into a single deployable artifact at compile/bundle time, so all pieces are present in one deployment. The opposite of runtime composition; it guarantees consistency but requires a coordinated rebuild and redeploy of the whole app when any part changes.
Cache invalidation: The process by which a browser discards a stale cached file and fetches a fresh one. In federation, remoteEntry.js must not be cached long term (or must use short TTLs) so that the host always gets the latest remote manifest; content addressed chunks can be cached forever because their URL changes when their content changes.
Cached previous version: A remoteEntry or chunk that a browser (or CDN) is still serving from a prior deploy. Because remoteEntry.js is typically not content addressed, users may run the old remote code long after a new version has shipped, causing deploy skew.
Chunk 404: An HTTP 404 error when the browser attempts to fetch a JavaScript chunk that no longer exists on the server. Happens when a deploy replaces hashed chunk filenames and an in flight user session references old URLs from a stale remoteEntry; one of the most disruptive runtime failure modes in federated architectures.
Code splitting: The bundler technique of splitting JavaScript output into multiple files (chunks) that are loaded on demand rather than all upfront. Module Federation's dynamic remote loading depends on code splitting to deliver remote modules as separate network loadable units.
Connor's Law: See Conway's Law.
Container: The low level Module Federation runtime object that wraps a remote application. It exposes methods like init (to receive the share scope) and get (to fetch an exposed module). The container is what remoteEntry.js registers, and what the host interacts with under the hood.
Content addressed chunk: A JavaScript chunk whose filename includes a hash of its content (e.g., Button.abc123.js). Because the filename changes whenever the content changes, these files can be cached indefinitely by CDNs and browsers, a cache hit is always correct by construction.
Contract versioning: The practice of treating a remote's public API as a versioned contract and making promises about what will change in which version increments. Allows host teams to make informed decisions about when to upgrade without risking breakage.
Conway's Law: The observation that organizations design systems that mirror their communication structures. In frontend architecture, it predicts that team boundaries will (and arguably should) map to remote boundaries in a federated system, federated frontends are as much an org design decision as a technical one.
CORS (Cross Origin Resource Sharing): The browser security mechanism that blocks cross origin network requests unless the server explicitly permits them. Since remote JavaScript is fetched from a different origin than the host, the remote's CDN or server must set permissive CORS headers  or the browser will refuse to load the remoteEntry and its chunks.
Cross origin fetch: An HTTP request from a page at one origin (scheme + host + port) to a resource at a different origin. All remote fetches in Module Federation are cross origin fetches, subject to CORS restrictions.
d.ts distribution: The process of generating and publishing TypeScript declaration files  for a remote's exposed modules so that host applications receive compile time type information about what the remote exports. Without this, the host treats all federated imports as any.
Deploy skew: The condition where a host and one or more remotes are running mismatched versions simultaneously, typically because they were deployed independently at different times. Skew is inherent in federated systems and must be managed explicitly through shared version negotiation and error boundaries.
Dispatcher: In React's internals, the object that routes hook calls (useState, useEffect, etc.) to the correct React instance. If two copies of React exist in the same page, calls may route to the wrong dispatcher, producing the "Invalid hook call" error.
Distributed system: A system where components run in separate processes or on separate machines and communicate over a network. Module Federation turns what looks like a single page app into a distributed system at the browser level, remote modules are fetched over HTTP, and all the failure modes of distributed systems (latency, partial failure, stale data) apply.
Dual share scope: The SSR specific complication where the server and browser each maintain their own share scope. A module registered as a singleton on the server does not automatically transfer that registration to the browser; hydration can fail if the browser initializes a different shared instance than the server used to render.
Dynamic remote: A remote whose URL is not hardcoded in the build configuration but is resolved at runtime, from an environment variable, a configuration API, or a feature flag. Enables one host build artifact to target multiple environments (dev, staging, prod) without rebuilding.
Error attribution: The ability to trace an error in production back to the specific remote, version, and build that produced it. Requires remote name tagging in error payloads and properly distributed sourcemaps.
Error boundary: A React component that catches JavaScript errors thrown during rendering of its subtree and displays a fallback UI instead of crashing the whole page. In Module Federation, every federated import must be wrapped in an error boundary so that one remote's failure does not white screen the host.
Eager sharing: A sharing mode where a shared dependency is included in the initial (synchronous) chunk and is immediately available without waiting for a dynamic import. Avoids the async boundary penalty at the cost of always paying the download cost upfront, even if the shared dependency is never actually used.
Exposed contract: The public API surface that a remote guarantees to host consumers, the shape of its exported components, functions, and props. Changes to this surface constitute breaking changes and should be managed with the same discipline as a public npm package API.
Exposed module: A specific JavaScript module that a remote application makes available to hosts via the exposes configuration. The remote controls which internal files become part of its public contract; everything else remains private to the remote's bundle.
exposes: The Module Federation configuration key on the remote side that declares which internal modules are made available to hosts. Each entry maps a public name (e.g., ) to an internal file path. Only listed modules can be consumed by hosts.
Failure layer: A deliberate architectural boundary, typically an error boundary plus a fallback UI, that prevents a failure in one part of the application from propagating to unrelated parts. Designing explicit failure layers is a prerequisite for operating a federated frontend safely in production.
Fallback: The UI or content displayed when a federated module fails to load or throws during render. A fallback should be a real, functional degraded experience, not a spinner that lasts forever, so users can continue using the host application even when a remote is unavailable.
Feature flag: A runtime configuration toggle that enables or disables a feature without deploying new code. In federated architectures, feature flags can also be used to switch between remote URLs, enabling gradual rollout or instant rollback of a specific remote.
Framework runtime: The in browser code of a UI framework (React, Vue, Angular) that handles rendering, reconciliation, and hooks. Shared dependencies like React must be singletons because the framework runtime maintains global mutable state (the dispatcher, the fiber tree) that breaks if duplicated.
Global store: A client side state container (e.g., Redux, Zustand, Jotai) that holds application state accessible across components. Like framework runtimes, global stores that use React context or singletons must be treated as shared dependencies to avoid multiple isolated instances.
Governance: The organizational process for deciding who can publish remotes, what contract standards they must meet, how breaking changes are communicated, and what the unwind criteria are. Without governance, federated systems accumulate undocumented contracts and silent breaking changes.
Health check: An automated probe that periodically verifies a remote's remoteEntry.js is reachable and returns a valid response. A health check can detect a remote going down before real users hit the failure, enabling faster incident response.
Host: The application that loads and renders modules from one or more remotes at runtime. The host is what the user navigates to; it orchestrates the composition of the page from its own code and whatever remotes it pulls in. A host can also simultaneously be a remote for another application.
Hydration: The process in SSR where the browser takes server rendered HTML and attaches React event listeners and state to it. In federated SSR, hydration is error prone because the server and browser must use identical component instances and shared dependency versions; a mismatch causes a hydration mismatch.
Hydration mismatch: A React error that occurs when the HTML the browser receives from the server does not match what the client side React tree would produce. In federation, this can happen when the server and browser load different versions of a remote or resolve shared dependencies differently.
iframe: An HTML element that embeds a separate browsing context (a fully isolated page) inside a parent page. Iframes provide hard isolation but prevent sharing of state, styles, and DOM; Module Federation is a lighter weight integration mechanism that allows shared resources at the cost of requiring explicit coordination.
Immutable deploy: A deployment strategy where assets are never mutated in place, each deploy produces new filenames for changed files and leaves old files in place. Combined with content addressed chunks, immutable deploys make it safe for in flight sessions to continue loading old chunks while new deployments go live.
Import specifier: The string used in an import statement or dynamic import call that identifies the module being loaded. In Module Federation, federated import specifiers follow the pattern and are resolved at runtime by the federation runtime rather than by the bundler at build time.
Independent deployability: The ability to deploy one application (or remote) without coordinating a simultaneous deploy of any other application. This is the primary value proposition of Module Federation, teams can ship on their own schedule. It is also the source of deploy skew and all the failure modes that come with it.
Initial chunk: The JavaScript file(s) that must be loaded and executed before the application renders anything. Keeping the initial chunk small is important for time to first byte and perceived performance; lazy sharing and code splitting are the main tools for controlling initial chunk size.
init sharing: The process by which the host initializes the share scope and then calls init on each remote's container, passing the share scope so the remote can register its own shared modules into it. This negotiation step must complete before any federated module is consumed.
Invalid hook call: A React runtime error  that occurs when more than one copy of React exists on the page. This is the most common symptom of a misconfigured or missing declaration in Module Federation.
Lazy sharing: A sharing mode where a shared dependency is not included in the initial chunk but is loaded asynchronously on first use. Reduces initial bundle size but requires an async boundary (bootstrap split) and adds a network round trip on first load if the dependency hasn't been fetched yet.
loadRemote: An API provided by Module Federation 2.0's runtime for loading a federated module by name at runtime. It handles the fetch of the remoteEntry, initialization of the share scope, and resolution of the exposed module, abstracting the low level webpack share scopes wiring.
Loading state: The UI state displayed while a federated module is being fetched over the network. Typically implemented with React's Suspense, the component tree suspends while the dynamic import is pending, and a fallback prop is shown. Failing to handle loading states leaves users staring at blank space.
Manifest: In Module Federation 2.0, a JSON file emitted by the remote build that describes all available exposed modules, their chunk dependencies, and their build metadata. The host fetches the manifest instead of (or in addition to) the remoteEntry, enabling richer runtime discovery and version introspection.
MF2 runtime: The JavaScript runtime layer introduced in Module Federation 2.0 that handles remote registration, share scope initialization, and module loading as a first class runtime library rather than relying solely on Webpack's internal machinery. It exposes APIs like loadRemote and registerRemotes and supports runtime plugins.
Mitigation: A concrete action or architectural pattern that reduces the likelihood or impact of a specific failure mode. In the context of this guide, mitigations are paired with tells, once you recognize the tell, you apply the mitigation.
Modular monolith: An application that is structured as well separated internal modules but deployed as a single artifact. A modular monolith retains the simplicity of a single deploy while capturing most of the maintainability benefits of modular design; it is the correct default before team scale justifies the distributed systems overhead of federation.
Module Federation: A Webpack 5 (and later multi bundler) feature that allows JavaScript applications to dynamically load code from other independently deployed applications at runtime, sharing dependencies across them. It is the primary mechanism for implementing micro frontend architectures without iframes.
ModuleFederationPlugin: The Webpack plugin class that configures Module Federation on both the host and remote side. It is instantiated in webpack.config.js and accepts name, filename, exposes, remotes, and shared options.
Monorepo: A single version control repository that houses multiple packages or applications. Monorepos make build time composition easy (all code is co located) but do not by themselves provide independent deployability; Module Federation is typically more relevant in polyrepo or partially polyrepo setups.
npm package: A versioned, publishable JavaScript package hosted on a registry. Build time composition via npm packages is the simpler alternative to federation, a shared component is published, consumed as a dependency, and bundled into the host. The tradeoff is that updating the shared component requires rebuilding and redeploying all consumers.
provenance: Metadata attached to a built artifact or error that traces it back to its source: which remote emitted it, from which commit, at what time. Good provenance makes federated systems debuggable; poor provenance means stack traces are unattributable.
Public API contract: The set of exports, prop shapes, function signatures, and behavioral guarantees that a remote promises to uphold for its consumers. Analogous to an npm package's public API; breaking it without a major version bump is a federation anti pattern.
React context: React's mechanism for passing values down a component tree without explicit prop drilling. Context providers and consumers must exist within the same React instance; if a remote loads its own copy of React, context values from the host's providers will not be visible to the remote's consumers.
registerRemotes: An MF2 runtime API for registering one or more remote applications (by name and entry URL) into the runtime before loading them. Enables the dynamic remote pattern, the host can register remotes whose URLs it resolved at runtime from configuration or an API.
remoteEntry: The entry point JavaScript file emitted by a remote's build. It bootstraps the remote's container, registers its exposed modules, and participates in share scope negotiation. By convention named remoteEntry.js, though the filename is configurable. The host fetches this file first when loading a remote.
remotes: The Module Federation configuration key on the host side that declares which remote applications the host can consume and where to find their remoteEntry files. Each entry maps a local alias (used in import specifiers) to a remote's entry URL.
requiredVersion: A shared configuration option that specifies the semver range of a dependency the current application expects. During version negotiation, the share scope uses this to determine whether a loaded version satisfies the requirement; a mismatch can cause a warning, a fallback to a local copy, or a hard failure depending on strictVersion.
Rspack: A Rust based JavaScript bundler with a Webpack compatible API that supports Module Federation. It offers faster build times than Webpack 5 while preserving configuration compatibility, including the ModuleFederationPlugin.
Runtime composition: Assembling a frontend from multiple independently deployed pieces at the time the user loads the page, by fetching remote modules over the network. Enables independent deployability but introduces network latency, failure modes, and version negotiation complexity absent in build time composition.
Runtime plugin: In MF2, a plugin that hooks into the federation runtime lifecycle (e.g., before a remote is loaded, after the share scope is initialized). Runtime plugins enable cross cutting concerns like logging, authentication header injection, and error telemetry without modifying application code.
Runtime resolution: The process of determining which version of a module or dependency to use at the time the page runs, rather than at build time. Module Federation's share scope negotiation is a runtime resolution mechanism, the highest compatible version wins among all loaded chunks.
semver range: A version constraint expressed in the semantic versioning syntax (e.g., ). Module Federation uses semver ranges in requiredVersion to negotiate which shared dependency version to use when multiple remotes have registered different versions.
Server runtime: The Node.js (or edge runtime) environment in which an SSR application renders HTML. In federated SSR, the server runtime must also initialize a share scope and load remote modules, using Node.js compatible fetch semantics rather than browser fetch.
shared: The Module Federation configuration key that declares which dependencies should be shared across host and remotes rather than each bundling their own copy. Each entry can include options like singleton, requiredVersion, strictVersion, and eager.
share scope: The runtime registry (by default named ) where all loaded applications register their shared dependency instances. When a new chunk needs a shared module, it first checks the share scope for a compatible version before falling back to its own bundled copy. The share scope is the mechanism that prevents duplicate framework instances.
singleton: A shared option that, when set to true, enforces that only one instance of a dependency is ever active in the share scope at a time. Essential for stateful dependencies like React, React DOM, and Redux stores, where multiple instances cause subtle or catastrophic runtime failures.
sourcemap: A file that maps minified/bundled JavaScript back to the original source code, enabling readable stack traces in production. In federation, each remote must serve its own sourcemaps; the host cannot generate them for remote code.
SSR (Server Side Rendering): The pattern of rendering a web application's HTML on the server before sending it to the browser, improving time to first byte and SEO. SSR with Module Federation is significantly more complex than client side only federation because of dual share scopes, hydration hazards, and Node.js compatibility requirements.
Stale remoteEntry: A remoteEntry.js file served from CDN or browser cache that does not reflect the remote's current deployed version. Because remoteEntry is not content addressed, it is particularly vulnerable to staling; a stale remoteEntry points the host to chunk URLs that may no longer exist, causing chunk 404s.
Static remote: A remote whose URL is fixed in the host's build configuration. Simple to set up but requires rebuilding and redeploying the host to point it at a different remote URL.
strictVersion: A shared option that, when set to true, causes the application to throw a hard runtime error if no version of the shared dependency compatible with requiredVersion is found in the share scope, rather than falling back to the bundled copy. Prevents silent version mismatches at the cost of harder failures.
Streaming: In SSR, the technique of sending HTML to the browser in chunks as it is rendered rather than waiting for the full page. React 18's streaming SSR adds complexity to federated SSR because remote modules must be resolved before or during the stream, and the share scope must be consistent across streaming boundaries.
Styling runtime: CSS in JS libraries or style injection mechanisms that maintain global registries or inject style tags. Like React, these can break when duplicated; they should be declared as shared singletons if used across host and remote.
Suspense: A React mechanism that allows components to declaratively wait for asynchronous operations (including dynamic imports) before rendering. Used in Module Federation to handle the loading state of remote modules, a wrapper around a lazily loaded federated component shows the fallback while the remote chunk is fetched.
Synthetic monitoring: Automated tests or scripts that continually simulate user interactions against a production environment to detect regressions before real users encounter them. In federated systems, synthetic monitoring of remoteEntry availability and exposed module behavior provides earlier warning than reactive alerting.
Team topology: The deliberate design of team structures and their interactions, as studied by Matthew Skelton and Manuel Pais. Team topology is directly relevant to federation decisions, remote boundaries should reflect real team ownership boundaries, not arbitrary technical decompositions.
Tell: A visible symptom that reliably indicates a specific failure mode. Knowing the tell lets you diagnose quickly without guessing; each failure mode in a federated system has a characteristic tell (e.g., "Invalid hook call" tells you singleton sharing is misconfigured).
Trigger condition: A concrete, observable signal that justifies adopting Module Federation, for example, two or more independent teams that cannot coordinate deploys, or a page that must compose UI from services with different release cadences. Without a real trigger condition, the cost of federation is not justified.
TTFB (Time to First Byte): The time between a browser making an HTTP request and receiving the first byte of the response. Federated remotes add TTFB to the loading critical path; dynamic remotes add an additional round trip for the configuration fetch before the remoteEntry is even requested.
Type sharing: The practice of distributing TypeScript type information ( files) alongside a remote's JavaScript so host developers get autocompletion, type checking, and compile time contract enforcement. Without type sharing, the host remote boundary is effectively untyped.
Unwind signal: A concrete observable condition that indicates it is time to remove Module Federation from a system, for example, teams merging, deploy coordination becoming trivial, or the operational overhead of federation exceeding its benefits. Having explicit unwind signals prevents federation from becoming permanent infrastructure nobody can remove.
Version negotiation: The runtime process by which the share scope determines which version of a shared dependency to use when multiple chunks have registered different versions. The highest version that satisfies all requiredVersion constraints wins; if no single version satisfies all constraints, behavior depends on singleton and strictVersion settings.
Vite plugin: A Module Federation plugin implemented for the Vite build tool (e.g., or the official ). Brings federation capabilities to Vite based projects; the plugin API differs from Webpack's ModuleFederationPlugin but the runtime concepts are equivalent.
Web component: A browser native custom element built with the Custom Elements and Shadow DOM APIs. Sometimes proposed as a framework agnostic alternative to Module Federation for cross team component sharing; provides strong style isolation but lacks built in dependency sharing, making it harder to avoid duplicate framework instances.
Webpack 5: The major release of Webpack that introduced Module Federation as a first class built in feature. Prior Webpack versions required third party workarounds; Webpack 5's native support is what made federated frontends practically viable at scale.
webpack init sharing: A low level Webpack runtime function that initializes a named share scope on the host side. Must be called before any remote container's init method; part of the manual wiring required when implementing dynamic remotes without a higher level abstraction like loadRemote.
webpack share scopes: A Webpack runtime global object that holds all initialized share scopes by name. Containers receive a reference to this object during init and use it to register and look up shared modules. Direct manipulation of this object is the low level mechanism underlying all dependency sharing.
