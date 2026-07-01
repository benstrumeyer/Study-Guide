# L02: Configuring exposes and remotes

> **The two-sided handshake**: The remote declares what it sells and posts a public menu; the host writes down the vendor's address and orders from it at runtime.

**Tier:** Beginner  ·  **Lesson handle:** A minimal host+remote where the host renders a component the remote exposes, with `name`, `exposes`, and `remotes` configured and the cross-boundary import working.

---

## Intuition

Picture a food-hall market. Each vendor stall is a remote. Every morning the vendor writes up a chalkboard menu — today we have tacos, guacamole, and horchata. That chalkboard is the `exposes` map: a small, intentional list of things the vendor is willing to sell to anyone who walks up. The vendor also picks a stall name — "Taqueria El Sol" — and nails a sign above the counter. That name is their `name` field. The chalkboard plus the sign together are the `remoteEntry`: a compact contract file the market building posts at a known address so shoppers can look it up.

Now imagine you are the market director — the host application. You keep an address book. It says: "Taqueria El Sol is at stall 7, booth B." That address book is the `remotes` map. When a shopper (a component in your app) wants tacos, they do not walk the entire market guessing. They look up "Taqueria El Sol / tacos" in the directory, find stall 7, and walk there. If the vendor hasn't opened yet they wait outside the door — that waiting is the async boundary. The shopper never assumes the tacos are already in their pocket before they even leave the house; that would be a synchronous import, and it would fail.

The market analogy carries the whole rung. The remote side is the vendor writing a menu and posting a sign. The host side is the director keeping an address book. The `remoteEntry` is the menu file pinned at a fixed URL. The async boundary is the act of walking to the stall rather than teleporting. Everything else in this lesson is a detail of how those four pieces fit together.

---

## What's actually happening

### The remote side: `name`, `exposes`, and the emitted entry

When you configure Module Federation on the remote application, you provide at minimum two things: a `name` and an `exposes` map.

**`name`** is the container's identity — a plain string that becomes the JavaScript variable name under which the container registers itself in the page. It is how the host will refer to this remote inside import specifiers. If two remotes end up on the same page with the same name, you get a collision. Pick names that are unique within your deployment topology and stable across releases; renaming a container later is a breaking change for every host that references it.

**`exposes`** is a map from public key to internal module path. The keys are the names consumers use when importing — think of them as the items on the menu. The values are the actual file paths inside the remote's source tree. For example, if the remote exposes `./Button` pointing at `./src/components/Button.jsx`, a host can import `remoteName/Button` and receive that component. The public key is a public API contract. The internal path is an implementation detail that can move freely without breaking consumers — as long as the key stays the same.

When the remote builds, the bundler does two things. First it code-splits: every exposed module and its dependency tree become one or more chunks that can be fetched independently. Second it emits a `remoteEntry` — a small manifest-plus-bootstrap file at a predictable path (typically something like `remoteEntry.js`). The `remoteEntry` contains the container's `name`, a registry of what it exposes, and the glue code that initializes the share scope and hands off chunks on demand. This file is the entire public contract of the remote. Without it the host cannot reach anything.

One important detail: the `remoteEntry` is the only file the host needs to know about up front. The actual component chunks are fetched lazily, only when a consumer asks for a specific exposed module. This is what keeps the initial load lean.

### The host side: `remotes` and the import specifier

The host configuration is the mirror image. You provide a `remotes` map: each entry says "I know a container called X, and it lives at this URL." The local alias you give (the left-hand side of the map entry) does not have to match the container's `name`, though keeping them consistent is good practice and avoids confusion. The right-hand side tells the bundler where to fetch the `remoteEntry` at runtime.

At build time the bundler sees any import whose specifier starts with a registered remote alias — like `import('buttonRemote/Button')` — and recognizes it cannot be resolved locally. It emits a placeholder that says "at runtime, initialize the container at the configured URL, look up `./Button` in its registry, and load the resulting chunk." The actual module is never bundled into the host artifact. This is the core of runtime composition: the host ships without the remote's code, and the two meet only when the page loads.

### The async boundary

Because the remote module is a network fetch away, it cannot be imported synchronously. The JavaScript module graph is resolved eagerly and synchronously at parse time; a federated module breaks that assumption. If you write a top-level `import Button from 'buttonRemote/Button'` in a file that is itself part of the synchronous initial chunk, the bundler either throws or silently produces broken output depending on the toolchain.

The correct pattern is a dynamic import behind an async boundary. In React the canonical form is:

```js
const RemoteButton = React.lazy(() => import('buttonRemote/Button'));
```

`React.lazy` expects a function that returns a Promise resolving to a module with a default export. `import('buttonRemote/Button')` is exactly that. Wrap the usage in `<Suspense>` with a fallback, and React handles the loading state gracefully. (Rung 6 covers adding an error boundary around this — you should always have one, because a network fetch can fail, but that detail belongs to an intermediate rung.)

The async boundary is not a React-specific concept. Any framework or vanilla JS code can consume a federated module — you just need to await the dynamic import before you touch the export. React's `lazy` is a convenience wrapper, not a requirement.

### Tooling parity and differences

The vocabulary — `name`, `exposes`, `remotes`, `shared` — originated in the Webpack 5 `ModuleFederationPlugin`, which is the reference implementation. If you learn the mental model here, it transfers across the ecosystem.

**Webpack 5** is where the pattern was designed. Configuration lives in `webpack.config.js`, and the plugin is imported from `webpack`. The dev server serves the `remoteEntry` over its own port, so local development typically runs the remote on one port and the host on another.

**Rspack** offers a compatible `ModuleFederationPlugin` that accepts largely the same configuration shape. Rspack's stated goal is drop-in compatibility at much faster build speeds due to its Rust-based architecture. Practically this means a team migrating from Webpack 5 to Rspack can keep their federation config nearly unchanged. Where behavior differs it tends to be in edge cases around eager sharing and dev-server HMR, not in the core `name`/`exposes`/`remotes` model.

**Vite** does not support Module Federation natively because its development model (native ES modules served unbundled) is architecturally different from Webpack's bundled output. The community plugin `@originjs/vite-plugin-federation` (and its successors) adapts the federation model to Vite's dev server and Rollup-based production build. The same conceptual keys — `name`, `exposes`, `remotes` — appear in the plugin config, but there are known limitations around dev-server HMR behavior and certain sharing edge cases. In production the output is standard bundled code and the model behaves consistently.

**Module Federation 2.0 (MF2)** is a runtime layer that sits on top of whichever bundler you are using. It adds a JavaScript runtime (`@module-federation/runtime`) that you can call directly for dynamic remote loading, a manifest format, and runtime plugins. For this rung — static configuration with known remote URLs — you do not need to reach for MF2 directly. It becomes important at rung 5 when remote URLs are not known at build time.

The key point: `name`, `exposes`, and `remotes` mean the same thing everywhere. The configuration syntax and file location differ, but the mental model does not. Learn the model, then look up the exact syntax for your toolchain.

### API design: what to expose

Every key in `exposes` is a public API contract. Once consumers are importing `remoteName/SomeKey`, changing or removing that key is a breaking change for those consumers. This makes the design of your `exposes` map an architectural decision, not just a config detail.

**Too granular:** Exposing every small utility, every icon, every sub-component creates a chatty surface. Hosts end up with many individual imports, tightly coupled to the remote's internal module structure. A refactor inside the remote — splitting a file, renaming an internal helper — can ripple into the exposed keys. You also make it easy for hosts to reach in and grab things that were never meant to be part of the contract.

**Too coarse:** Exposing one giant entry point that re-exports everything forces consumers to take a large bundle even if they only need one small piece. It also makes tree-shaking across the boundary harder.

**A practical middle ground:** Expose at the feature or route level. A remote that owns the "checkout" feature might expose `./CheckoutPage` (a full route component), `./CartSummary` (a widget another team uses in a sidebar), and `./useCartCount` (a hook the header needs for a badge). Three stable, intentional exports with clear ownership. Internals — helper utilities, sub-components, data-fetching logic — stay private and can evolve freely.

Think about it the same way you think about designing an npm package's public exports. The discipline is identical: minimize the surface, make it stable, and version breaking changes.

---

## The workflow (copy this)

Work through this sequence every time you wire up a new host-remote pair. The steps are the same regardless of bundler.

**Step 1 — Scaffold the remote project.**
Create or designate a separate application as the remote. It needs its own build configuration. Give it a meaningful `name` in the Module Federation config. At this stage, `exposes` can be empty.

**Step 2 — Write the component or module you want to expose.**
Create `src/components/Button.jsx` (or whatever you are exposing). Keep it simple for the first run — a component that renders a clearly identifiable string makes it obvious when federation is working.

**Step 3 — Add the component to `exposes`.**
In the remote's Module Federation config, add an entry like `'./Button': './src/components/Button'`. The key starts with `./` by convention. The value is the module path relative to the project root (without the file extension, or with — both work in most bundlers).

**Step 4 — Build the remote and verify the `remoteEntry` is emitted.**
Run the remote's build. Look in the output directory for `remoteEntry.js` (or the filename you configured). Open it — it should be a small file with the container's `name` as a recognizable string and references to the exposed module's chunk. If the file is missing, check the plugin configuration.

**Step 5 — Serve the remote's output.**
The `remoteEntry` must be reachable over HTTP from wherever the host runs. In local development this typically means running the remote's dev server on a dedicated port. Note the full URL to `remoteEntry.js` — you will need it in the host config.

**Step 6 — Scaffold the host project.**
The host is a separate application. It needs its own Module Federation config.

**Step 7 — Add the remote to the host's `remotes` map.**
In the host's Module Federation config, declare the remote. The local alias (left-hand side) should match what you will use in import specifiers. The right-hand side is the `name` of the remote container concatenated with `@` and the URL to its `remoteEntry`. For example: `buttonRemote: 'buttonRemote@http://localhost:3001/remoteEntry.js'`.

**Step 8 — Import the exposed module in the host.**
In a host component, write:
```js
const RemoteButton = React.lazy(() => import('buttonRemote/Button'));
```
Wrap the usage in `<Suspense fallback={<span>Loading...</span>}>`.

**Step 9 — Run both apps and verify in the browser.**
Start the remote dev server, then the host dev server. Open the host in a browser. Open the Network tab. You should see a request to the remote's `remoteEntry.js`, followed by a request for the component chunk. The remote component should render inside the host page.

**Step 10 — Break one thing intentionally to build intuition.**
Typo the entry URL. See the network request fail and the Suspense fallback appear (or an error if you have no error boundary). Restore the URL. Then change the `name` in the remote config without updating the host's `remotes` entry and observe the failure mode. Understanding the failure modes now, in a minimal setup, pays dividends when debugging production issues later.

---

## Produce the artifact

Below is a minimal, bundler-agnostic config skeleton. The field names are drawn from the Module Federation vocabulary shared across Webpack 5, Rspack, and the community Vite plugin. Real projects add `shared` (covered in rung 3) and other fields; this is deliberately minimal.

```js
// ─── REMOTE: module-federation config ────────────────────────────────────────
// File: webpack.config.js (or rspack.config.js, or vite.config.js equivalent)

ModuleFederationPlugin({
  name: 'buttonRemote',          // container identity — used in import specifiers
  exposes: {
    './Button': './src/components/Button',   // public key → internal path
    // add more exposed modules here as needed
    // './utils/format': './src/utils/format',
  },
  // shared: { ... }  ← covered in rung 3
})


// ─── HOST: module-federation config ──────────────────────────────────────────

ModuleFederationPlugin({
  name: 'host',
  remotes: {
    // localAlias: 'containerName@http://where-the-remoteEntry-lives/remoteEntry.js'
    buttonRemote: 'buttonRemote@http://localhost:3001/remoteEntry.js',
  },
  // shared: { ... }  ← covered in rung 3
})


// ─── HOST: consuming a remote module ─────────────────────────────────────────
// File: src/App.jsx (or any host component)

import React, { Suspense } from 'react';

// Dynamic import across the async boundary — NEVER do this synchronously
const RemoteButton = React.lazy(() => import('buttonRemote/Button'));
//                                            ^localAlias  ^exposedKey

export function App() {
  return (
    <Suspense fallback={<span>Loading remote…</span>}>
      <RemoteButton label="Click me" />
    </Suspense>
  );
}
```

**Checklist before calling it done:**

- [ ] Remote `name` is set and matches the `containerName` in the host's `remotes` value (the part before the `@`)
- [ ] Every `exposes` key starts with `./`
- [ ] Every `exposes` value is a valid path to a real file in the remote's source tree
- [ ] The remote has been built and `remoteEntry.js` exists in the output directory
- [ ] The `remoteEntry.js` is being served over HTTP (not just sitting on disk)
- [ ] The host's `remotes` entry URL points to the correct live `remoteEntry.js`
- [ ] The host's import specifier uses the local alias (`buttonRemote`), a `/`, and the exposed key without the leading `./` (`Button`)
- [ ] The federated import is wrapped in `React.lazy()` or an equivalent async boundary — never a static top-level import
- [ ] The `React.lazy` usage is wrapped in `<Suspense>` with a fallback

---

## Pitfalls

**Pitfall 1: Synchronous import of a federated module**

The tell: You write `import Button from 'buttonRemote/Button'` as a static top-level import in a file that is part of the initial synchronous chunk. The app either throws a runtime error about the container not being initialized, produces a blank module, or silently renders nothing — depending on the bundler and the timing of container initialization.

Fix: Every federated import must go through an async boundary. Use `React.lazy(() => import('buttonRemote/Button'))`, or await the dynamic import in an async function before using the export. If you have a file full of static federated imports that all need to become dynamic, the common pattern is to create a `bootstrap.js` that does the real work and is itself dynamically imported from a thin `index.js` entry point. This is the "bootstrap split" pattern — it comes up more explicitly in rung 4, but the rule applies here: async, always.

**Pitfall 2: Mismatched `name` between remote config and host `remotes` entry**

The tell: The host's `remotes` entry looks like `buttonRemote: 'WRONG_NAME@http://...'`. At runtime the host fetches the `remoteEntry`, tries to initialize the container using the name it expects, and finds a container that registered itself under a different name. You get a runtime error along the lines of "container is not defined" or "cannot read properties of undefined" when the import resolves.

Fix: The string before the `@` in the host's `remotes` value must exactly match the `name` field in the remote's Module Federation config. They are case-sensitive. The local alias (the key on the left of the host's `remotes` map) can differ from both — it is just the name you use inside your import specifiers — but keeping all three consistent (`localAlias === containerName === remoteConfigName`) is the least confusing convention.

**Pitfall 3: Wrong or stale entry URL**

The tell: You see a network request to the `remoteEntry.js` URL return a 404 or a CORS error. The Suspense fallback renders indefinitely, or the error boundary (if you have one) catches a network failure. Sometimes it is a port number that changed, a typo in the path, or a production URL that was not updated when the remote moved.

Fix: Before debugging anything else, open the browser's Network tab and find the request for `remoteEntry.js`. Confirm the URL is correct and the response is 200 with the expected content. In local development this usually means the remote dev server is not running, or is on a different port than the host config expects. In production it usually means the URL in the build config was not updated for the environment. The `remoteEntry` must be served over HTTP with appropriate CORS headers if the host is on a different origin — the browser will block a cross-origin fetch without them.

**Pitfall 4: Exposing internals you will regret as a public contract**

The tell: The `exposes` map contains keys for low-level utility functions, internal helper components, constants, or type definitions that felt convenient to share at the time. Six months later, consumers are importing `remoteName/internalUtils` and the remote team cannot refactor freely without breaking those consumers. You are now maintaining an accidental public API.

Fix: Before adding a key to `exposes`, ask: "Am I prepared to treat this as a stable public API and communicate breaking changes to all consumers?" If the answer is no, do not expose it. Expose at the level of features, not internals. A route component, a self-contained widget, or a clearly defined hook are good candidates. A barrel file that re-exports twenty internal modules is not. Less surface area is almost always better. You can always expose more later; unexposing something requires coordinating with every consumer.

**Pitfall 5: The `remoteEntry` exists but is not being served**

The tell: You built the remote. `remoteEntry.js` is sitting in the `dist` folder on disk. The host config points at a URL for it. The host renders a network error because the file is never actually accessible over HTTP. This is especially common when someone builds the remote for the first time and forgets to start the server or deploy the output.

Fix: A built artifact on disk is not the same as a served artifact. The `remoteEntry` must be reachable over HTTP from the host's runtime environment. In local development, run the remote's dev server (not just `build`). In CI/CD, ensure the remote's output is deployed to its hosting location before the host is built or before the host's dev environment starts. If you are using the dev server and it does not serve the built `remoteEntry` (some Vite configurations skip this), check the plugin docs for how to enable it.

**Pitfall 6: Forgetting that the exposed key's leading `./` is dropped in the import specifier**

The tell: You define the exposed key as `'./Button'` in the remote config. In the host you write `import('buttonRemote/./Button')`, which either fails to resolve or resolves incorrectly.

Fix: When you write the import specifier in consuming code, drop the `./` from the exposed key. The convention is `remoteName/ExposedKey` — so `'./Button'` in `exposes` becomes `import('buttonRemote/Button')`. The `./` is an artifact of the config format (it scopes the key to the container's namespace); it is not part of the import path you write in application code. Every bundler in the ecosystem follows this convention consistently.

---

## Terms used

**Module Federation**: An architecture pattern and bundler feature that allows separately built and deployed JavaScript applications to share code at runtime by fetching modules from each other over the network.

**host**: The application that consumes exposed modules from one or more remotes. The host controls its own initial load and pulls in remote code on demand.

**remote**: An application that exposes one or more of its modules for other applications (hosts) to consume. A remote has its own build pipeline and deployment lifecycle.

**container**: The runtime object that Module Federation creates for a remote. The container manages the registry of exposed modules and mediates initialization of the share scope. The term is used interchangeably with "remote" in many contexts, but technically a "container" is the runtime artifact a remote builds.

**remoteEntry**: The small manifest-and-bootstrap file emitted by the remote's build. It contains the container's `name`, the registry of exposed modules, and the initialization logic. It is the only file the host needs to know about at configuration time; all other chunks are fetched lazily.

**exposes**: The configuration map on the remote side. Keys are public API names (prefixed with `./`); values are internal module paths. Only what is listed here is accessible to hosts.

**remotes**: The configuration map on the host side. Keys are local aliases used in import specifiers; values are strings of the form `containerName@entryURL` that tell the runtime where to fetch each container.

**exposed module**: A specific module made available through the `exposes` map. Synonymous with "exposed contract" — it is the unit of the remote's public API.

**import specifier**: The string passed to `import()` that identifies a federated module. Takes the form `localAlias/ExposedKey`, e.g. `'buttonRemote/Button'`.

**async boundary**: The point in code where execution becomes asynchronous to accommodate a network fetch. Every federated import must be behind one. In React this is typically `React.lazy()` with `<Suspense>`.

**runtime composition**: Combining modules from separately built applications at runtime in the browser (or server), as opposed to build-time composition where everything is bundled together before deployment.

**ModuleFederationPlugin**: The Webpack 5 plugin that implements Module Federation. The reference implementation from which other toolchain plugins take their vocabulary.

**Rspack**: A Rust-based JavaScript bundler with a Webpack-compatible plugin API, including a `ModuleFederationPlugin` that closely mirrors the Webpack 5 version.

**Vite plugin**: A community plugin that adapts Module Federation's vocabulary and behavior to Vite's dev-server and Rollup-based production build model.

**Module Federation 2.0 (MF2)**: A runtime layer (`@module-federation/runtime`) that extends Module Federation with explicit JavaScript APIs for dynamic remote loading, a manifest format, and runtime plugins. Builds on top of Webpack/Rspack/Vite.

**public API contract**: The set of exposed keys a remote commits to keeping stable. Removing or renaming an exposed key is a breaking change for all consumers.

**bootstrap split**: The pattern of placing real application logic in a `bootstrap.js` file that is dynamically imported from a thin `index.js`, ensuring the initial synchronous chunk does not attempt to statically import federated modules.

**code splitting**: The bundler technique of dividing output into multiple chunks that can be loaded independently. Module Federation relies on code splitting to serve each exposed module as a separate chunk.

**cross-origin fetch**: An HTTP request from one origin (domain + port) to another. Serving a `remoteEntry` from a different origin than the host requires proper CORS headers on the remote's server.

---

## Going deeper

This lesson covered the mechanical handshake: remote declares `name` + `exposes`, emits `remoteEntry`; host declares `remotes`, imports across the async boundary. That is enough to get two apps talking. The next question you will hit almost immediately is: what happens when both the host and the remote bundle their own copy of React?

React is a stateful runtime. If two separate copies of React exist in the same page — one in the host's bundle, one in the remote's — React hooks and context stop working correctly. You get the cryptic "Invalid hook call" error, or context values from the host's React tree are invisible to components running under the remote's React instance. This is not a bug in Module Federation; it is a fundamental property of how React's internal state is keyed to the specific instance of the library.

Module Federation's answer is the `shared` configuration and the **share scope**. By declaring React as a shared singleton (`singleton: true`), both the host and remote negotiate at runtime to use exactly one copy — whichever was loaded first and satisfies the version constraint. Rung 3 unpacks this in full: how the negotiation works, what happens when version ranges do not overlap, and what `singleton` and `requiredVersion` actually mean under the hood. The share scope is the global registry that makes this negotiation possible, and understanding it is the single biggest conceptual unlock between beginner and novice usage of Module Federation.

Before moving to rung 3, make sure the rung 2 handle is solid: you have a real host and remote running locally, the `remoteEntry` is fetching successfully in the Network tab, and the remote component is visibly rendering inside the host page. The shared singleton problem is much easier to reason about once you have seen unshared behavior working correctly.

**Read:** The Webpack documentation on Module Federation, specifically the section on the `ModuleFederationPlugin` configuration options. Focus on `name`, `exposes`, and `remotes` before touching `shared`.

**Practice:** Add a second exposed module to your remote — a utility function, not a component — and import it in the host. Notice that the import specifier pattern is identical; only the value of the exported module changes. This builds intuition that `exposes` is just a registry, not a React-specific mechanism.

**Bridge to rung 3:** Add React to both the host and remote as a dependency (if it is not already), but intentionally omit `shared` from both configs. Open the browser console and trigger the "Invalid hook call" error by having the remote component call `useState`. Observe it. Then add `shared: { react: { singleton: true } }` to both configs, restart, and watch the error disappear. You have just run the experiment that motivates the entire next rung.
