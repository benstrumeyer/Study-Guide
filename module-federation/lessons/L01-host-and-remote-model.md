# L01: The Host and Remote Model

> **Federation is runtime code loading, not iframes and not npm packages**: a remote hands running code to a host over the network at the moment it is needed, and the host never rebuilds to receive it.

**Tier:** Beginner  ·  **Lesson handle:** A drawn host→remoteEntry→exposed-module request sequence for a single federated component, labeling host, remote, container, and share scope.

---

## Intuition

Picture a food court.

The building itself — the atrium, the seating, the plumbing, the Wi-Fi — is the **host**. It was constructed once, and it does not close or rebuild every time a vendor changes its menu. Each food stall is a **remote**: an independent business that leases space in the building, stocks its own ingredients, and decides what it serves. Crucially, a vendor can restock overnight, change the recipe, or swap out an entire menu item, and none of that requires the building to be demolished and poured again. The next morning, customers walk in, approach the stall, and get whatever the vendor is serving today.

Now compare this to two alternatives that sound similar but are fundamentally different.

An **iframe** is a sealed pop-up shop rolled in on a truck. It has its own walls, its own climate control, its own cash register. You can see it inside the food court, but you cannot pass a tray of food through the wall — you have to shout through a narrow slot (the postMessage API). The isolation is real and intentional, but the cost is that you are managing two separate environments at once. The host and the iframe do not share the same air.

An **npm package** is food baked into the building's walls at construction time. The recipe for the burger is compiled into the concrete. If the vendor wants to change the bun, the entire building gets torn down, rebuilt, and reopened. There is no network involved at runtime — the decision about what code runs was made when the artifact was built, not when the user loaded the page.

Module Federation is the food court model. The building ships. The vendors update independently. At the moment a customer walks up to the stall, the vendor's current code is what executes — inside the building, using the building's tables and forks, sharing the same air. That shared air is the source of both the power and every later hazard.

---

## What's Actually Happening

### The three roles

Every Module Federation setup involves exactly three actors. Learn to name them precisely, because the vocabulary is used identically whether you are using Webpack 5, Rspack, the Vite plugin, or the Module Federation 2.0 runtime.

**The host** is the application that consumes federated code. It is the application the user navigates to, the one that owns the HTML document and the browser tab. The host does not know at build time what version of a remote it will load — it only knows the URL where the remote will publish itself and the name of the module it wants. The host's build artifact is frozen, but what runs inside it is not.

**The remote** is an application that exposes modules for others to consume. A remote has its own build pipeline, its own deployment cadence, its own repository if the team chooses. What makes it a remote is that its build emits a special file — the remoteEntry — and a set of chunks that can be fetched independently. A remote does not know who will consume it. It just publishes.

**The share scope** is the runtime registry that sits between host and remote once both are active in the browser. When each side declares that it wants to share a dependency (say, React), it registers its available version into the share scope. Before either side initializes its own copy, they negotiate: which version do we both agree on? The share scope is what prevents two copies of React from existing simultaneously and breaking hooks and context. It is not a concept you see in your source code directly — it is an internal runtime data structure that the federation plumbing maintains.

There is a fourth actor worth naming: the **container**. The container is what the remoteEntry instantiates. It is the programmatic interface exposed by the remote that the host calls into to ask for a specific module. The remoteEntry is the file; the container is the live object in memory.

### The remoteEntry: a manifest and a doorway

When you build a remote application with Module Federation, the build emits a file conventionally called `remoteEntry.js`. Do not confuse this with the application's main bundle. The remoteEntry is intentionally small. Its job is to declare three things: the remote's name, the list of modules it exposes (each under an import specifier like `./Button` or `./Header`), and the dependencies it will attempt to share with whoever loads it.

Think of the remoteEntry as a shipping manifest on the outside of a warehouse. You do not need to open every crate to know what is inside — the manifest tells you the inventory. When the host fetches the remoteEntry, it is not loading the full remote application. It is loading just enough information to know what is available and to negotiate dependencies. The actual module code arrives in separate chunks only when the host actually requests a specific exposed module.

This two-phase structure — manifest first, chunks on demand — is what makes Module Federation efficient. A host that imports ten remotes does not pay the full bandwidth cost of all ten up front. It pays for a small remoteEntry per remote, then only pulls the chunks for the modules it actually uses, when it uses them.

### The request sequence, step by step

Walk through what happens the first time a user loads a host application that consumes a federated component.

**Step 1: Host initial load.** The user navigates to the host. The browser loads the host's HTML, which kicks off the host's initial JavaScript. The host's own code and framework start up. At this point, the remote is completely uninvolved.

**Step 2: Encounter the async boundary.** At some point — whether through React's lazy, a dynamic import, or the federation runtime's own loading mechanism — the host code reaches a point where it wants a module from a remote. This is the async boundary. Execution cannot continue synchronously from here because the required code is not in the current bundle. It has to be fetched.

**Step 3: Fetch the remoteEntry.** The host makes a network request to the remote's remoteEntry URL. This URL was declared in the host's build configuration (for static remotes) or resolved at runtime from config or an API (for dynamic remotes, which you will study in rung 5). The remoteEntry file loads and executes, registering the container object into a known location.

**Step 4: Initialize the share scope.** Before the host can ask the container for anything, both sides need to negotiate shared dependencies. The host initializes the share scope — registering its own available versions of shared libraries — and then calls the container's init method, passing that scope. The container registers its own versions. The share scope is now populated, and version negotiation has occurred. Neither side has loaded a duplicate yet.

**Step 5: Ask the container for an exposed key.** The host calls into the container, requesting a specific exposed module by its import specifier, for example `./ProductCard`. The container examines its own manifest to find which chunk(s) contain that module. If those chunks are not yet loaded, it fetches them now.

**Step 6: The module executes in the host's realm.** The exposed module's code runs. It is not sandboxed. It has access to the same `window`, the same DOM, the same global store, the same shared library singletons that the host itself uses. The component renders. The user sees it.

From the user's perspective, this happens invisibly — usually behind a loading state while steps 3 through 5 complete — and then the content appears. From the system's perspective, two independently built and deployed artifacts have just collaborated at runtime, coordinated only by a URL and a shared vocabulary.

```mermaid
sequenceDiagram
    participant Host
    participant Network as Network / CDN
    participant Container as Remote Container
    Host->>Host: reach async boundary
    Host->>Network: fetch catalog-remote/remoteEntry.js
    Network-->>Host: remoteEntry.js
    Host->>Container: init(shareScope)
    Container-->>Host: share scope negotiated
    Host->>Container: get("./ProductCard")
    Container->>Network: fetch chunk_abc.js
    Network-->>Container: chunk_abc.js
    Container-->>Host: ProductCard module
    Host->>Host: render ProductCard in host realm
```
*The six-step request sequence: manifest first, chunks only once a specific module is asked for.*

### "In your house" — no isolation boundary

This is the most important conceptual point of rung 1, and it will echo through every advanced rung.

The remote code runs in the host's JavaScript realm. There is no wall. No separate global scope. No message-passing interface like an iframe's postMessage. When the remote's React component calls `useState`, it is calling the same React dispatcher that the host's components are using — provided the share scope negotiation worked correctly and they ended up on the same singleton. When the remote mutates `window.myStore`, the host can see that mutation immediately, and vice versa.

This is the source of Module Federation's power. Remote components can participate in the host's context providers, read from the host's global state, and interact with the host's router as naturally as if they were compiled into the same bundle. The user cannot tell the difference.

This is also the source of every hazard you will study in rungs 3 through 7. Two copies of React in the same realm break hooks silently. A remote that writes to a global variable the host depends on causes strange action-at-a-distance bugs. A remote that ships a breaking API change causes the host to fail in ways that look like host bugs. The boundary is a deployment boundary and a team boundary, but it is not a runtime isolation boundary.

Understand this early, hold onto it, and every later lesson will make more sense.

### Build-time vs runtime decision

When you install React as an npm package and build your application, the version of React that ships is decided at build time. It is baked into the artifact. You can read the exact version by inspecting the bundle. It will not change between when you built it and when the user loads it six months later — unless you rebuild and redeploy.

Module Federation moves the decision to runtime. The host artifact does not contain the remote's code. It contains a URL. The code at that URL can change between page loads. If the remote team ships a new version of their `ProductCard` component at 2 AM, every user who loads the host after 2 AM gets the new version — without the host being rebuilt or redeployed.

This is the microservice model applied to frontend code. A backend microservice can be updated under its callers without redeploying those callers. Module Federation gives frontend teams the same capability. The host trusts that the remote will honor its published API contract. The remote can freely change its internals.

The implications are significant. Testing "it works" locally is no longer sufficient assurance that it will work tomorrow in production, because "it" includes code you did not build and do not control. The remote is a dependency with a network address instead of a version pin. This is simultaneously the entire value proposition and the entire operational burden of Module Federation.

### This is a distributed system from the first line

The moment you have two independently built artifacts that collaborate at runtime over a network, you have a distributed system — even if both artifacts are running in a single browser tab on a user's laptop.

Distributed systems have properties that in-process systems do not. The network can be slow. The remote's server can be down. The remoteEntry can return a 200 status but contain malformed JavaScript. The host can have cached a remoteEntry from yesterday while the remote's actual chunks have been replaced by today's build, meaning the chunk URLs in the cached entry now 404. The remote can ship a version of a shared library that is incompatible with the host's version.

None of these failure modes exist in an npm-based monolith. All of them are real and have happened in production Module Federation systems. Rungs 6 and 7 are dedicated to them. But you need to know from rung 1 that you are building a distributed system, so that you bring distributed-systems thinking from the start rather than being surprised by it later.

### The four tools in scope

The host/remote vocabulary is consistent across the major Module Federation implementations. The concepts you are learning right now — host, remote, container, remoteEntry, share scope, exposes, remotes — are the same regardless of which tool you use.

**Webpack 5 ModuleFederationPlugin** is the original implementation, introduced with Webpack 5. It is a plugin you add to your webpack configuration. The mental model of the entire guide is rooted here.

**Rspack** is a Rust-based Webpack-compatible bundler. Its Module Federation support follows the same plugin API and the same conceptual model. Builds are significantly faster for large projects.

**The Vite plugin** (commonly `@originjs/vite-plugin-federation` or similar community implementations) brings Module Federation semantics to Vite builds. The configuration shape differs but the host/remote/share vocabulary is the same.

**Module Federation 2.0** (MF2) is the next-generation runtime developed by the Module Federation team. It extracts the runtime into a standalone package, adds first-class dynamic remote loading via a `loadRemote` API, and introduces concepts like manifests and runtime plugins that you will study in depth at rung 9. The core vocabulary — host, remote, container, share scope — is identical.

When you read blog posts or documentation that use any of these tools, the conceptual framing is the same. The configuration syntax differs. The concepts do not.

---

## The Workflow (copy this)

Use this four-step workflow every time you encounter a Module Federation system you need to understand, debug, or design.

**Step 1: Identify who is the host and who is the remote.**

Ask: who owns the HTML document and the browser tab? That is the host. Ask: who emits a remoteEntry and publishes exposed modules? Those are the remotes. In bidirectional federation — where App A consumes from App B and App B also consumes from App A — each application is simultaneously a host and a remote. Name both roles explicitly. Ambiguity here causes communication failures and configuration bugs.

**Step 2: Locate the remoteEntry URL.**

Find where the host is told to look for each remote's remoteEntry. In a static remote, this is a string in the host's build configuration. In a dynamic remote, it is resolved at runtime from an environment variable, a config file fetched at startup, or an API call. Write down the full URL for each remote. This is the single most important operational fact about a federated system: where does the host think the remoteEntry lives, and does the remote actually publish it there?

**Step 3: Trace the request sequence.**

Starting from the host's initial page load, trace the path to the federated module: initial load → async boundary encountered → remoteEntry fetched → share scope initialized → exposed module requested → chunks fetched → module executes. Identify at which step each of the following questions gets answered: what is the remote's URL? what does the remote expose? what shared deps does the remote need? where is the actual component code?

**Step 4: Sketch the realm boundary.**

Draw a box labeled "JS Realm / browser tab." Put both the host's code and the remote's code inside it. Put the remoteEntry URL outside it, on a server. Draw arrows: host reaches out to fetch remoteEntry; container comes back in; container hands module code to host; module runs inside the realm box. This sketch is the artifact you produce in this lesson. It makes viscerally clear that there is no isolation once the remote code lands.

---

## Produce the Artifact

Below is the labeled sequence diagram you produce at rung 1. Draw or type this out for a concrete scenario — for example, a host shell application consuming a `ProductCard` component from a catalog remote.

```
╔══════════════════════════════════════════════════════════════════╗
║                     Browser Tab — JS Realm                       ║
║                                                                  ║
║  ┌─────────────────────────┐                                     ║
║  │          HOST           │                                     ║
║  │  (shell app, owns DOM)  │                                     ║
║  │                         │                                     ║
║  │  1. Initial load ──────▶│ host chunks execute                 ║
║  │                         │                                     ║
║  │  2. Async boundary ─────│─────────────────────────────────┐  ║
║  │     (lazy import or     │                                  │  ║
║  │      federation call)   │                                  ▼  ║
║  │                         │         ┌─────────────────────────┐ ║
║  │  3. Fetch remoteEntry ──┼────────▶│   NETWORK / CDN         │ ║
║  │     ◀── remoteEntry.js ─┼─────────│   catalog-remote/       │ ║
║  │                         │         │   remoteEntry.js        │ ║
║  │  4. Container init ─────┤         └─────────────────────────┘ ║
║  │     (share scope        │                                     ║
║  │      negotiation)       │                                     ║
║  │         │               │                                     ║
║  │         ▼               │                                     ║
║  │  ┌──────────────────┐   │                                     ║
║  │  │  SHARE SCOPE     │   │                                     ║
║  │  │  react @ 18.x ✓  │   │  ◀── both sides register;          ║
║  │  │  react-dom @ 18x │   │       one instance wins            ║
║  │  └──────────────────┘   │                                     ║
║  │         │               │                                     ║
║  │  5. Ask container for   │                                     ║
║  │     exposed module ─────┼──────┐                             ║
║  │     './ProductCard'     │      │                             ║
║  │                         │      ▼                             ║
║  │                         │  ┌──────────────────────────────┐  ║
║  │                         │  │  CONTAINER                   │  ║
║  │                         │  │  (remoteEntry instantiated)  │  ║
║  │                         │  │  exposes: { './ProductCard'  │  ║
║  │                         │  │             → chunk_abc.js } │  ║
║  │                         │  └─────────────┬────────────────┘  ║
║  │                         │                │                   ║
║  │                         │  6. Fetch chunk│                   ║
║  │                         │     ◀──────────┘                   ║
║  │  ┌──────────────────┐   │                                     ║
║  │  │  ProductCard     │   │  ◀── executes HERE, in host realm   ║
║  │  │  (remote code,   │   │       same globals, same React      ║
║  │  │   host realm)    │   │       instance, same DOM            ║
║  │  └──────────────────┘   │                                     ║
║  └─────────────────────────┘                                     ║
╚══════════════════════════════════════════════════════════════════╝

Labels:
  HOST          — the shell application that owns the browser tab
  REMOTE        — the catalog application that published its modules
  remoteEntry   — the manifest/container file emitted by the remote's build
  CONTAINER     — the live in-memory object that remoteEntry creates
  SHARE SCOPE   — the runtime dependency registry both sides negotiate through
  exposed module — ProductCard, the specific module the host requested
```

When you produce your own version of this diagram, fill in:
- The actual host application name
- The actual remote application name
- The actual remoteEntry URL (including environment — dev vs prod)
- The actual exposed module key (the import specifier the host uses)
- Any shared dependencies that will flow through the share scope

Keep this diagram somewhere visible when you are debugging. The question "which step failed?" maps directly to different classes of error.

---

## Pitfalls

**Pitfall 1: Thinking it works like an iframe**

The tell: a developer says "so the remote is sandboxed, right? It can't affect the host's state." They then spend three days debugging a global CSS leak or a corrupted shared store that they assumed was impossible.

Fix: internalize the realm boundary immediately. The remote code runs in the same JavaScript realm as the host. Same `window`. Same document. Same global variables. Same shared library instances (if sharing works correctly). Isolation is not a property of Module Federation — independence of build and deployment is the property. If you need true runtime isolation, you need an iframe or a web component with shadow DOM, and you give up seamless integration in exchange.

**Pitfall 2: Treating it like a slightly more dynamic npm install**

The tell: a developer pins the remoteEntry URL to a specific CDN path that contains a version hash and says "now it's locked, just like a package version." They have accidentally eliminated the main reason to use federation (independent deployability) while keeping all the operational complexity.

Fix: understand that the whole point of a remote URL is that the remote team controls what is at that URL. If you want a frozen dependency, use an npm package. If you want an independently deployable dependency, use federation and accept that the contract between host and remote is a living interface that requires coordination and, eventually, versioning strategy.

**Pitfall 3: Assuming the remote version is frozen between page loads**

The tell: a user reports a bug that the developer cannot reproduce. "Works on my machine" is technically true because the developer loaded the page before the remote team's 2 AM deploy. The user loaded it after.

Fix: federation remotes behave like microservices — they can be updated under you at any time. Your host's observable behavior is a function of the remote's current deployment, not the remote's state when you tested. Monitoring, error attribution, and explicit API contracts (covered in rungs 7 and 8) are the answers. At this rung, just know that "tested yesterday" is not the same as "will work tomorrow."

**Pitfall 4: Ignoring that remote code runs with full access to host globals**

The tell: a developer trusts a third-party or partner remote implicitly and later discovers it is reading cookies, modifying a shared authentication store, or exfiltrating data to its own analytics endpoint.

Fix: federation is not a security boundary. Any code that runs in your realm has the access that your realm has. Treat remote code from vendors or partners with the same scrutiny you apply to any third-party JavaScript. For internal teams in a trusted monorepo context, this is less urgent — but it should still inform your review process. Full ramifications live in the security chapters, but the core fact is established here.

**Pitfall 5: Believing "it loaded locally" means it will load in production**

The tell: local development runs both apps on `localhost`. The developer never configures CORS, never thinks about CDN cache headers, never tests with a real production network. The feature ships and the remoteEntry silently fails to load in prod because of CORS restrictions or because the CDN is serving a stale entry.

Fix: the remoteEntry fetch is a cross-origin network request in every real deployment. Local development often masks this because both origin and remote are on `localhost`. The moment you deploy, you are dealing with a cross-origin fetch, which means CORS headers on the remote's server, cache control strategy for the remoteEntry, and the possibility of network failure. Test against staging URLs that mirror your production topology, not just `localhost:3001`.

**Pitfall 6: Conflating the remoteEntry file with the remote application bundle**

The tell: a developer checks the remoteEntry file size and concludes "the remote is only 4 KB, so it's cheap to add." They do not realize that loading the actual exposed module later will pull significantly larger chunks.

Fix: the remoteEntry is a manifest. It is cheap to fetch because it contains no application logic. The cost is deferred to when specific modules are requested. This is generally good (you pay only for what you use) but it means the first render of a remote component may trigger a visible loading state while the actual chunk is fetched. Understanding the two-phase structure — remoteEntry first, chunks on demand — lets you think clearly about loading performance and where to add suspense boundaries.

---

## Terms Used

**Module Federation**: A runtime code-sharing mechanism, pioneered in Webpack 5, that allows separately built and deployed JavaScript applications to share modules at runtime without redeployment of consuming applications.

**host**: The application that consumes modules from one or more remotes. The host owns the HTML document and the user's browser tab. It fetches remoteEntry files and calls into containers to obtain exposed modules.

**remote**: An application that exposes modules for consumption by hosts. A remote builds and deploys independently. Its build emits a remoteEntry and one or more chunks containing the exposed modules.

**container**: The live in-memory object that a remoteEntry file creates when it executes. The container exposes an interface the host calls to request a specific module. The remoteEntry is the file; the container is the runtime object.

**remoteEntry**: The small manifest/bootstrap file emitted by a remote's build. It declares the remote's name, its exposed modules, and its shared dependencies. The host fetches this file first, before requesting any actual module code.

**exposes**: The configuration key in a remote's Module Federation setup that declares which of its modules are available for host consumption, each under an import specifier.

**remotes**: The configuration key in a host's Module Federation setup that declares which remote applications it may consume and where their remoteEntry files are located.

**share scope**: A runtime data structure maintained by the Module Federation runtime in which both host and remotes register their available versions of shared dependencies. Version negotiation occurs here before any shared module is initialized.

**shared**: The configuration key in both host and remote that declares which dependencies should be shared through the share scope rather than bundled separately by each party.

**async boundary**: The point in code where execution must pause to wait for a dynamically fetched module. In Module Federation, every remote module import crosses an async boundary because the code is not in the current bundle.

**runtime composition**: Assembling an application from independently deployed modules at the moment the application runs in the browser, as opposed to build-time composition where all modules are bundled together before deployment.

**build-time composition**: The traditional approach of bundling all dependencies into a single artifact at build time. npm packages are the canonical example. The composition decision is frozen when the build completes.

**independent deployability**: The property of a Module Federation remote that allows it to be updated and redeployed without requiring the host or other remotes to rebuild or redeploy.

**distributed system**: A system in which multiple independently deployed components collaborate over a network. Module Federation creates a distributed system even within a single browser tab: the host and remote(s) are independently built, independently deployed, and communicate over the network (to fetch the remoteEntry and chunks).

**import specifier**: The string key used in a remote's `exposes` configuration and in the host's dynamic import to identify a specific exposed module, for example `./ProductCard`.

**ModuleFederationPlugin**: The Webpack 5 plugin that implements Module Federation. Configuring it on the remote side causes the build to emit a remoteEntry; configuring it on the host side enables consumption of remotes.

**Webpack 5**: The version of Webpack that introduced native Module Federation support via the ModuleFederationPlugin.

**Rspack**: A Rust-based Webpack-compatible bundler that supports Module Federation with the same conceptual model and similar configuration API, offering faster build times.

**Vite plugin**: A community implementation of Module Federation semantics for Vite-based projects. The host/remote vocabulary is the same; the configuration syntax differs from the Webpack plugin.

**Module Federation 2.0**: A next-generation evolution of Module Federation that extracts the runtime into a standalone package, adds first-class dynamic remote loading, and introduces manifest and runtime plugin primitives.

**npm package**: A dependency distributed through the npm registry and frozen into a build artifact at build time. Contrasted with a federation remote, which is resolved and loaded at runtime.

**iframe**: An HTML element that embeds a separate browsing context with its own JS realm, document, and global scope. Communication requires postMessage. Contrasted with Module Federation, where remote code runs in the host's realm with no isolation boundary.

**JS realm**: The JavaScript execution environment within a browser tab — the single shared global scope, `window` object, and DOM that all scripts in that tab operate within. Module Federation remotes execute in the host's realm.

**cross-origin fetch**: A network request from one origin (host) to a different origin (remote server), which is subject to CORS restrictions. Every production remoteEntry fetch is a cross-origin fetch.

**CORS**: Cross-Origin Resource Sharing. A browser security mechanism that restricts cross-origin network requests. The remote's server must send appropriate CORS headers for the host to be able to fetch the remoteEntry and chunks.

---

## Going Deeper

**Read:**
- The official Webpack Module Federation documentation covers the `ModuleFederationPlugin` configuration shape — you will configure `exposes`, `remotes`, and `shared` in rung 2.
- The Module Federation 2.0 documentation (module-federation.io) explains how the concepts from this lesson map to the MF2 runtime API, including `loadRemote` and `registerRemotes`.
- Zack Jackson's original writing on Module Federation provides historical context for why it was designed the way it was — understanding the design intent makes the constraints feel intentional rather than arbitrary.

**Practice:**
- Take any simple two-app setup and draw the sequence diagram from this lesson before touching any code. Predict which step will produce a network request. Then use your browser's Network tab to verify.
- Deliberately break the remoteEntry URL and observe what error the host produces. Map it back to step 3 of the sequence. Then restore it. Now break just one exposed module key in the remote's config. Observe what error appears. Map it to step 5.

**Bridge to rung 2:**
Rung 2 is where the food court analogy gets specific: you will learn to write the actual `exposes` and `remotes` configuration that tells the remote what to publish and tells the host where to find it. The concepts from this lesson — remoteEntry as manifest, container as runtime object, async boundary as the gap between them — become concrete configuration once you see exactly how `exposes` drives what gets listed in the remoteEntry and how `remotes` tells the host which URL to fetch. Every concept in rung 1 maps to a specific key in the plugin configuration.
