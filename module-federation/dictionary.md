# Module Federation — Runtime-Composed Frontends — Dictionary

Every term used across all ten lessons, defined in plain English. Use this as a reference while climbing the ladder — terms appear in roughly alphabetical order.

---

- **Async boundary**: The point in code where JavaScript execution must pause to wait for a dynamically-loaded chunk to arrive over the network. In Module Federation, any import that crosses a remote boundary is inherently asynchronous; the host cannot receive the module synchronously the way it can with a local bundled import.

- **Bidirectional federation**: A topology where two applications each declare the other as both a host and a remote simultaneously, so each can consume modules from the other. This is possible but increases coupling between teams and makes deployment ordering more complex.

- **Blast radius**: The scope of user-visible damage when a single failure occurs. In a federated system, blast radius is scoped to the host pages that consume the failing remote — other pages remain functional, which is one of federation's key resilience advantages over a monolith if error boundaries are in place.

- **Bootstrap split**: The pattern of moving the application's entry code into a `bootstrap.js` (or similar) file that is imported dynamically (`import('./bootstrap')`) from a thin `index.js`. This creates an async boundary at startup, which is required when using eager-shared dependencies so the share-scope negotiation can complete before the app code executes.

- **Breaking change**: A modification to a remote's exposed contract that causes consuming hosts to fail or behave incorrectly. Examples include removing or renaming an exported function, changing a prop's type, or altering a required shared dependency version in an incompatible way.

- **Build ID**: A unique identifier stamped into a build artifact at compile time, used to correlate a chunk, a sourcemap, and a remoteEntry to a specific deployment. Useful for error attribution — you can tell which exact build a stack trace came from.

- **Build-time composition**: Assembling multiple frontend modules into a single deployable artifact at compile/bundle time, so all pieces are present in one deployment. The opposite of runtime composition; it guarantees consistency but requires a coordinated rebuild and redeploy of the whole app when any part changes.

- **Cache invalidation**: The process by which a browser discards a stale cached file and fetches a fresh one. In federation, `remoteEntry.js` must not be cached long-term (or must use short TTLs) so that the host always gets the latest remote manifest; content-addressed chunks can be cached forever because their URL changes when their content changes.

- **Cached previous version**: A remoteEntry or chunk that a browser (or CDN) is still serving from a prior deploy. Because `remoteEntry.js` is typically not content-addressed, users may run the old remote code long after a new version has shipped, causing deploy skew.

- **Chunk 404**: An HTTP 404 error when the browser attempts to fetch a JavaScript chunk that no longer exists on the server. Happens when a deploy replaces hashed chunk filenames and an in-flight user session references old URLs from a stale remoteEntry; one of the most disruptive runtime failure modes in federated architectures.

- **Code splitting**: The bundler technique of splitting JavaScript output into multiple files (chunks) that are loaded on demand rather than all upfront. Module Federation's dynamic remote loading depends on code splitting to deliver remote modules as separate network-loadable units.

- **Connor's Law**: See **Conway's Law**.

- **Container**: The low-level Module Federation runtime object that wraps a remote application. It exposes methods like `init` (to receive the share scope) and `get` (to fetch an exposed module). The container is what `remoteEntry.js` registers, and what the host interacts with under the hood.

- **Content-addressed chunk**: A JavaScript chunk whose filename includes a hash of its content (e.g., `Button.abc123.js`). Because the filename changes whenever the content changes, these files can be cached indefinitely by CDNs and browsers — a cache hit is always correct by construction.

- **Contract versioning**: The practice of treating a remote's public API as a versioned contract and making promises about what will change in which version increments. Allows host teams to make informed decisions about when to upgrade without risking breakage.

- **Conway's Law**: The observation that organizations design systems that mirror their communication structures. In frontend architecture, it predicts that team boundaries will (and arguably should) map to remote boundaries in a federated system — federated frontends are as much an org-design decision as a technical one.

- **CORS (Cross-Origin Resource Sharing)**: The browser security mechanism that blocks cross-origin network requests unless the server explicitly permits them. Since remote JavaScript is fetched from a different origin than the host, the remote's CDN or server must set permissive CORS headers (`Access-Control-Allow-Origin`) or the browser will refuse to load the remoteEntry and its chunks.

- **Cross-origin fetch**: An HTTP request from a page at one origin (scheme + host + port) to a resource at a different origin. All remote fetches in Module Federation are cross-origin fetches, subject to CORS restrictions.

- **d.ts distribution**: The process of generating and publishing TypeScript declaration files (`.d.ts`) for a remote's exposed modules so that host applications receive compile-time type information about what the remote exports. Without this, the host treats all federated imports as `any`.

- **Deploy skew**: The condition where a host and one or more remotes are running mismatched versions simultaneously — typically because they were deployed independently at different times. Skew is inherent in federated systems and must be managed explicitly through shared-version negotiation and error boundaries.

- **Dispatcher**: In React's internals, the object that routes hook calls (`useState`, `useEffect`, etc.) to the correct React instance. If two copies of React exist in the same page, calls may route to the wrong dispatcher, producing the "Invalid hook call" error.

- **Distributed system**: A system where components run in separate processes or on separate machines and communicate over a network. Module Federation turns what looks like a single-page app into a distributed system at the browser level — remote modules are fetched over HTTP, and all the failure modes of distributed systems (latency, partial failure, stale data) apply.

- **Dual share scope**: The SSR-specific complication where the server and browser each maintain their own share scope. A module registered as a singleton on the server does not automatically transfer that registration to the browser; hydration can fail if the browser initializes a different shared instance than the server used to render.

- **Dynamic remote**: A remote whose URL is not hardcoded in the build configuration but is resolved at runtime — from an environment variable, a configuration API, or a feature flag. Enables one host build artifact to target multiple environments (dev, staging, prod) without rebuilding.

- **Error attribution**: The ability to trace an error in production back to the specific remote, version, and build that produced it. Requires remote-name tagging in error payloads and properly distributed sourcemaps.

- **Error boundary**: A React component that catches JavaScript errors thrown during rendering of its subtree and displays a fallback UI instead of crashing the whole page. In Module Federation, every federated import must be wrapped in an error boundary so that one remote's failure does not white-screen the host.

- **Eager sharing**: A sharing mode where a shared dependency is included in the initial (synchronous) chunk and is immediately available without waiting for a dynamic import. Avoids the async boundary penalty at the cost of always paying the download cost upfront, even if the shared dependency is never actually used.

- **Exposed contract**: The public API surface that a remote guarantees to host consumers — the shape of its exported components, functions, and props. Changes to this surface constitute breaking changes and should be managed with the same discipline as a public npm package API.

- **Exposed module**: A specific JavaScript module that a remote application makes available to hosts via the `exposes` configuration. The remote controls which internal files become part of its public contract; everything else remains private to the remote's bundle.

- **exposes**: The Module Federation configuration key on the remote side that declares which internal modules are made available to hosts. Each entry maps a public name (e.g., `./Button`) to an internal file path. Only listed modules can be consumed by hosts.

- **Failure layer**: A deliberate architectural boundary — typically an error boundary plus a fallback UI — that prevents a failure in one part of the application from propagating to unrelated parts. Designing explicit failure layers is a prerequisite for operating a federated frontend safely in production.

- **Fallback**: The UI or content displayed when a federated module fails to load or throws during render. A fallback should be a real, functional degraded experience — not a spinner that lasts forever — so users can continue using the host application even when a remote is unavailable.

- **Feature flag**: A runtime configuration toggle that enables or disables a feature without deploying new code. In federated architectures, feature flags can also be used to switch between remote URLs, enabling gradual rollout or instant rollback of a specific remote.

- **Framework runtime**: The in-browser code of a UI framework (React, Vue, Angular) that handles rendering, reconciliation, and hooks. Shared dependencies like React must be singletons because the framework runtime maintains global mutable state (the dispatcher, the fiber tree) that breaks if duplicated.

- **Global store**: A client-side state container (e.g., Redux, Zustand, Jotai) that holds application state accessible across components. Like framework runtimes, global stores that use React context or singletons must be treated as shared dependencies to avoid multiple isolated instances.

- **Governance**: The organizational process for deciding who can publish remotes, what contract standards they must meet, how breaking changes are communicated, and what the unwind criteria are. Without governance, federated systems accumulate undocumented contracts and silent breaking changes.

- **Health check**: An automated probe that periodically verifies a remote's `remoteEntry.js` is reachable and returns a valid response. A health check can detect a remote going down before real users hit the failure, enabling faster incident response.

- **Host**: The application that loads and renders modules from one or more remotes at runtime. The host is what the user navigates to; it orchestrates the composition of the page from its own code and whatever remotes it pulls in. A host can also simultaneously be a remote for another application.

- **Hydration**: The process in SSR where the browser takes server-rendered HTML and attaches React event listeners and state to it. In federated SSR, hydration is error-prone because the server and browser must use identical component instances and shared-dependency versions; a mismatch causes a hydration mismatch.

- **Hydration mismatch**: A React error that occurs when the HTML the browser receives from the server does not match what the client-side React tree would produce. In federation, this can happen when the server and browser load different versions of a remote or resolve shared dependencies differently.

- **iframe**: An HTML element that embeds a separate browsing context (a fully isolated page) inside a parent page. Iframes provide hard isolation but prevent sharing of state, styles, and DOM; Module Federation is a lighter-weight integration mechanism that allows shared resources at the cost of requiring explicit coordination.

- **Immutable deploy**: A deployment strategy where assets are never mutated in place — each deploy produces new filenames for changed files and leaves old files in place. Combined with content-addressed chunks, immutable deploys make it safe for in-flight sessions to continue loading old chunks while new deployments go live.

- **Import specifier**: The string used in an `import` statement or dynamic `import()` call that identifies the module being loaded. In Module Federation, federated import specifiers follow the pattern `remoteName/exposedKey` and are resolved at runtime by the federation runtime rather than by the bundler at build time.

- **Independent deployability**: The ability to deploy one application (or remote) without coordinating a simultaneous deploy of any other application. This is the primary value proposition of Module Federation — teams can ship on their own schedule. It is also the source of deploy skew and all the failure modes that come with it.

- **Initial chunk**: The JavaScript file(s) that must be loaded and executed before the application renders anything. Keeping the initial chunk small is important for time-to-first-byte and perceived performance; lazy sharing and code splitting are the main tools for controlling initial chunk size.

- **init sharing**: The process by which the host initializes the share scope and then calls `init` on each remote's container, passing the share scope so the remote can register its own shared modules into it. This negotiation step must complete before any federated module is consumed.

- **Invalid hook call**: A React runtime error (`Hooks can only be called inside of a function component`) that occurs when more than one copy of React exists on the page. This is the most common symptom of a misconfigured or missing `shared: { react: { singleton: true } }` declaration in Module Federation.

- **Lazy sharing**: A sharing mode where a shared dependency is not included in the initial chunk but is loaded asynchronously on first use. Reduces initial bundle size but requires an async boundary (bootstrap split) and adds a network round-trip on first load if the dependency hasn't been fetched yet.

- **loadRemote**: An API provided by Module Federation 2.0's runtime for loading a federated module by name at runtime. It handles the fetch of the remoteEntry, initialization of the share scope, and resolution of the exposed module, abstracting the low-level `__webpack_share_scopes__` wiring.

- **Loading state**: The UI state displayed while a federated module is being fetched over the network. Typically implemented with React's `Suspense` — the component tree suspends while the dynamic import is pending, and a `fallback` prop is shown. Failing to handle loading states leaves users staring at blank space.

- **Manifest**: In Module Federation 2.0, a JSON file emitted by the remote build that describes all available exposed modules, their chunk dependencies, and their build metadata. The host fetches the manifest instead of (or in addition to) the remoteEntry, enabling richer runtime discovery and version introspection.

- **MF2 runtime**: The JavaScript runtime layer introduced in Module Federation 2.0 that handles remote registration, share-scope initialization, and module loading as a first-class runtime library rather than relying solely on Webpack's internal machinery. It exposes APIs like `loadRemote` and `registerRemotes` and supports runtime plugins.

- **Mitigation**: A concrete action or architectural pattern that reduces the likelihood or impact of a specific failure mode. In the context of this guide, mitigations are paired with tells — once you recognize the tell, you apply the mitigation.

- **Modular monolith**: An application that is structured as well-separated internal modules but deployed as a single artifact. A modular monolith retains the simplicity of a single deploy while capturing most of the maintainability benefits of modular design; it is the correct default before team scale justifies the distributed-systems overhead of federation.

- **Module Federation**: A Webpack 5 (and later multi-bundler) feature that allows JavaScript applications to dynamically load code from other independently-deployed applications at runtime, sharing dependencies across them. It is the primary mechanism for implementing micro-frontend architectures without iframes.

- **ModuleFederationPlugin**: The Webpack plugin class that configures Module Federation on both the host and remote side. It is instantiated in `webpack.config.js` and accepts `name`, `filename`, `exposes`, `remotes`, and `shared` options.

- **Monorepo**: A single version-control repository that houses multiple packages or applications. Monorepos make build-time composition easy (all code is co-located) but do not by themselves provide independent deployability; Module Federation is typically more relevant in polyrepo or partially-polyrepo setups.

- **npm package**: A versioned, publishable JavaScript package hosted on a registry. Build-time composition via npm packages is the simpler alternative to federation — a shared component is published, consumed as a dependency, and bundled into the host. The tradeoff is that updating the shared component requires rebuilding and redeploying all consumers.

- **provenance**: Metadata attached to a built artifact or error that traces it back to its source: which remote emitted it, from which commit, at what time. Good provenance makes federated systems debuggable; poor provenance means stack traces are unattributable.

- **Public API contract**: The set of exports, prop shapes, function signatures, and behavioral guarantees that a remote promises to uphold for its consumers. Analogous to an npm package's public API; breaking it without a major version bump is a federation anti-pattern.

- **React context**: React's mechanism for passing values down a component tree without explicit prop drilling. Context providers and consumers must exist within the same React instance; if a remote loads its own copy of React, context values from the host's providers will not be visible to the remote's consumers.

- **registerRemotes**: An MF2 runtime API for registering one or more remote applications (by name and entry URL) into the runtime before loading them. Enables the dynamic remote pattern — the host can register remotes whose URLs it resolved at runtime from configuration or an API.

- **remoteEntry**: The entry point JavaScript file emitted by a remote's build. It bootstraps the remote's container, registers its exposed modules, and participates in share-scope negotiation. By convention named `remoteEntry.js`, though the filename is configurable. The host fetches this file first when loading a remote.

- **remotes**: The Module Federation configuration key on the host side that declares which remote applications the host can consume and where to find their remoteEntry files. Each entry maps a local alias (used in import specifiers) to a remote's entry URL.

- **requiredVersion**: A `shared` configuration option that specifies the semver range of a dependency the current application expects. During version negotiation, the share scope uses this to determine whether a loaded version satisfies the requirement; a mismatch can cause a warning, a fallback to a local copy, or a hard failure depending on `strictVersion`.

- **Rspack**: A Rust-based JavaScript bundler with a Webpack-compatible API that supports Module Federation. It offers faster build times than Webpack 5 while preserving configuration compatibility, including the `ModuleFederationPlugin`.

- **Runtime composition**: Assembling a frontend from multiple independently-deployed pieces at the time the user loads the page, by fetching remote modules over the network. Enables independent deployability but introduces network latency, failure modes, and version-negotiation complexity absent in build-time composition.

- **Runtime plugin**: In MF2, a plugin that hooks into the federation runtime lifecycle (e.g., before a remote is loaded, after the share scope is initialized). Runtime plugins enable cross-cutting concerns like logging, authentication header injection, and error telemetry without modifying application code.

- **Runtime resolution**: The process of determining which version of a module or dependency to use at the time the page runs, rather than at build time. Module Federation's share-scope negotiation is a runtime resolution mechanism — the highest compatible version wins among all loaded chunks.

- **semver range**: A version constraint expressed in the semantic versioning syntax (e.g., `^17.0.0`, `>=18.0.0 <19.0.0`). Module Federation uses semver ranges in `requiredVersion` to negotiate which shared dependency version to use when multiple remotes have registered different versions.

- **Server runtime**: The Node.js (or edge runtime) environment in which an SSR application renders HTML. In federated SSR, the server runtime must also initialize a share scope and load remote modules, using Node.js-compatible fetch semantics rather than browser fetch.

- **shared**: The Module Federation configuration key that declares which dependencies should be shared across host and remotes rather than each bundling their own copy. Each entry can include options like `singleton`, `requiredVersion`, `strictVersion`, and `eager`.

- **share scope**: The runtime registry (by default named `"default"`) where all loaded applications register their shared dependency instances. When a new chunk needs a shared module, it first checks the share scope for a compatible version before falling back to its own bundled copy. The share scope is the mechanism that prevents duplicate framework instances.

- **singleton**: A `shared` option that, when set to `true`, enforces that only one instance of a dependency is ever active in the share scope at a time. Essential for stateful dependencies like React, React DOM, and Redux stores, where multiple instances cause subtle or catastrophic runtime failures.

- **sourcemap**: A file that maps minified/bundled JavaScript back to the original source code, enabling readable stack traces in production. In federation, each remote must serve its own sourcemaps; the host cannot generate them for remote code.

- **SSR (Server-Side Rendering)**: The pattern of rendering a web application's HTML on the server before sending it to the browser, improving time-to-first-byte and SEO. SSR with Module Federation is significantly more complex than client-side-only federation because of dual share scopes, hydration hazards, and Node.js compatibility requirements.

- **Stale remoteEntry**: A `remoteEntry.js` file served from CDN or browser cache that does not reflect the remote's current deployed version. Because remoteEntry is not content-addressed, it is particularly vulnerable to staling; a stale remoteEntry points the host to chunk URLs that may no longer exist, causing chunk 404s.

- **Static remote**: A remote whose URL is fixed in the host's build configuration. Simple to set up but requires rebuilding and redeploying the host to point it at a different remote URL.

- **strictVersion**: A `shared` option that, when set to `true`, causes the application to throw a hard runtime error if no version of the shared dependency compatible with `requiredVersion` is found in the share scope, rather than falling back to the bundled copy. Prevents silent version mismatches at the cost of harder failures.

- **Streaming**: In SSR, the technique of sending HTML to the browser in chunks as it is rendered rather than waiting for the full page. React 18's streaming SSR adds complexity to federated SSR because remote modules must be resolved before or during the stream, and the share scope must be consistent across streaming boundaries.

- **Styling runtime**: CSS-in-JS libraries or style injection mechanisms that maintain global registries or inject style tags. Like React, these can break when duplicated; they should be declared as shared singletons if used across host and remote.

- **Suspense**: A React mechanism that allows components to declaratively wait for asynchronous operations (including dynamic imports) before rendering. Used in Module Federation to handle the loading state of remote modules — a `<Suspense fallback={...}>` wrapper around a lazily-loaded federated component shows the fallback while the remote chunk is fetched.

- **Synthetic monitoring**: Automated tests or scripts that continually simulate user interactions against a production environment to detect regressions before real users encounter them. In federated systems, synthetic monitoring of remoteEntry availability and exposed module behavior provides earlier warning than reactive alerting.

- **Team topology**: The deliberate design of team structures and their interactions, as studied by Matthew Skelton and Manuel Pais. Team topology is directly relevant to federation decisions — remote boundaries should reflect real team ownership boundaries, not arbitrary technical decompositions.

- **Tell**: A visible symptom that reliably indicates a specific failure mode. Knowing the tell lets you diagnose quickly without guessing; each failure mode in a federated system has a characteristic tell (e.g., "Invalid hook call" tells you singleton sharing is misconfigured).

- **Trigger condition**: A concrete, observable signal that justifies adopting Module Federation — for example, two or more independent teams that cannot coordinate deploys, or a page that must compose UI from services with different release cadences. Without a real trigger condition, the cost of federation is not justified.

- **TTFB (Time to First Byte)**: The time between a browser making an HTTP request and receiving the first byte of the response. Federated remotes add TTFB to the loading critical path; dynamic remotes add an additional round-trip for the configuration fetch before the remoteEntry is even requested.

- **Type sharing**: The practice of distributing TypeScript type information (`.d.ts` files) alongside a remote's JavaScript so host developers get autocompletion, type checking, and compile-time contract enforcement. Without type sharing, the host-remote boundary is effectively untyped.

- **Unwind signal**: A concrete observable condition that indicates it is time to remove Module Federation from a system — for example, teams merging, deploy coordination becoming trivial, or the operational overhead of federation exceeding its benefits. Having explicit unwind signals prevents federation from becoming permanent infrastructure nobody can remove.

- **Version negotiation**: The runtime process by which the share scope determines which version of a shared dependency to use when multiple chunks have registered different versions. The highest version that satisfies all `requiredVersion` constraints wins; if no single version satisfies all constraints, behavior depends on `singleton` and `strictVersion` settings.

- **Vite plugin**: A Module Federation plugin implemented for the Vite build tool (e.g., `@originjs/vite-plugin-federation` or the official `@module-federation/vite`). Brings federation capabilities to Vite-based projects; the plugin API differs from Webpack's `ModuleFederationPlugin` but the runtime concepts are equivalent.

- **Web component**: A browser-native custom element built with the Custom Elements and Shadow DOM APIs. Sometimes proposed as a framework-agnostic alternative to Module Federation for cross-team component sharing; provides strong style isolation but lacks built-in dependency sharing, making it harder to avoid duplicate framework instances.

- **Webpack 5**: The major release of Webpack that introduced Module Federation as a first-class built-in feature. Prior Webpack versions required third-party workarounds; Webpack 5's native support is what made federated frontends practically viable at scale.

- **__webpack_init_sharing__**: A low-level Webpack runtime function that initializes a named share scope on the host side. Must be called before any remote container's `init` method; part of the manual wiring required when implementing dynamic remotes without a higher-level abstraction like `loadRemote`.

- **__webpack_share_scopes__**: A Webpack runtime global object that holds all initialized share scopes by name. Containers receive a reference to this object during `init` and use it to register and look up shared modules. Direct manipulation of this object is the low-level mechanism underlying all dependency sharing.
