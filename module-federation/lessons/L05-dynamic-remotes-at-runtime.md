# L05: Dynamic Remotes Loaded at Runtime

> **The directory lookup unlock**: resolve a remote's URL from runtime config, environment, or an API — one host artifact, any environment, pointed at different remotes by changing data rather than rebuilding.

**Tier:** Intermediate  ·  **Lesson handle:** A statically-wired remote converted to a dynamic one whose URL comes from runtime config, with the share scope initialized before the load and the "URL not resolvable" case handled.

---

## Intuition

Imagine you work in a large office building. The building was constructed in 1985, and back then, every internal phone number was printed directly into the concrete walls — literally etched into plaques next to each office door during construction. If Finance moved to a different floor, the whole wall had to be torn down and rebuilt. If you hired a new department, you poured new concrete. The phone numbers were baked into the building's physical structure.

Now imagine the same building, but instead of etching phone numbers into concrete, you hang a digital directory screen near the elevator. Every morning it pulls the current extension list from a central server. When Finance moves, you update one record in the database. When a new department joins, you add a row. Nobody touches the walls. The building's physical structure — the floors, the elevator, the hallways — is completely unchanged. Only the data changes.

That is the difference between a static remote and a dynamic remote in Module Federation.

A **static remote** is the phone number in the concrete. You write the URL directly into your Webpack or Rspack config at build time:

```js
remotes: {
  cartApp: 'cartApp@https://cart.mycompany.com/remoteEntry.js',
}
```

That URL is now part of the host artifact. It is baked in. If your staging environment lives at a different subdomain, if your tenants each have their own deployed version of the cart, if you want to do a canary rollout to 10% of users by pointing at a different build — you need a different host artifact for each. You have just undermined one of the core promises of Module Federation: that a single host can consume remotes without knowing in advance where every remote lives.

A **dynamic remote** is the digital directory. The host artifact contains only the *mechanism* for loading a remote, not the actual URL. At runtime — after the page loads, after the user authenticates, after the environment config is fetched — the host looks up the correct URL and loads it then. Same binary, different data, different behavior per environment.

This is the lesson where Module Federation stops being a clever build trick and starts being a genuine runtime composition system.

---

## What's actually happening

### The static remote problem in depth

When you declare a remote in the traditional `ModuleFederationPlugin` config, Webpack writes the URL into a module that the runtime looks up at the moment you do `import('cartApp/Cart')`. That lookup is synchronous with respect to the federation runtime — by the time JavaScript executes, the URL is already resolved from the compiled manifest. There is no opportunity to go ask an API, read a cookie, or inspect a feature flag. The decision was made at build time.

This means:

- **Staging vs. production require separate builds.** Your CI pipeline must parameterize the remote URL and produce one artifact per target environment. If you have four environments (dev, staging, UAT, prod), you have four builds of the host. Any time you change a remote URL — for a canary, a hotfix, a tenant override — you rebuild and redeploy the host.
- **Multi-tenant architectures are impossible to express statically.** If TenantA and TenantB each have their own version of the cart remote, there is no way to make a single static host config that says "for TenantA load *this* cart, for TenantB load *that* cart." You would need one host build per tenant, which defeats the entire purpose.
- **Plugin-style architectures have no room to grow.** If your product lets customers install third-party micro-apps at runtime (think Figma plugins, Shopify app extensions, or an analytics dashboard that can embed partner widgets), you cannot know at build time which URLs to include.

The fix is to defer URL resolution from build time to runtime.

### Two ways to load a remote dynamically

There are two meaningful approaches to dynamic remote loading, and they represent different generations of the tooling. Understanding both matters because you will encounter codebases using either one.

#### Approach A: Module Federation 2.0 — `loadRemote` and `registerRemotes`

The Module Federation 2.0 runtime (available via `@module-federation/runtime` and the corresponding build plugin for Webpack, Rspack, or Vite) was designed with dynamic loading as a first-class concern. Instead of embedding remote declarations inside the build config, you interact with the MF2 runtime from JavaScript.

The high-level flow looks like this:

1. At application startup, fetch your runtime config — a small JSON from a CDN, a config endpoint, or an environment variable — that maps remote names to their current URLs.
2. Call `registerRemotes` on the MF2 runtime with an array of `{ name, entry }` objects, where `entry` is the URL of the remote's `remoteEntry`.
3. Later, wherever you need the remote's module, call `loadRemote('remoteName/exposedModule')`.

The MF2 runtime handles share scope initialization internally as part of its own lifecycle. You do not manually invoke sharing primitives; the runtime takes care of negotiating the shared scope before it hands you the module. The `registerRemotes` call can happen at any point before the corresponding `loadRemote` — at app init, after authentication, lazily when a user navigates to a section that needs the remote.

This is the cleanest model. If you are starting a new project or upgrading to MF2, prefer this path.

#### Approach B: The Webpack manual dance

In Webpack 5's original Module Federation (MF1), there is no built-in API for dynamic loading. Instead, the community developed a pattern using the low-level globals that Webpack's federation runtime exposes. This pattern is sometimes called the "dynamic remote" or "script-tag injection" approach.

The sequence, carried out carefully:

**Step 1: Fetch and execute the remoteEntry script.**

The `remoteEntry.js` file, when executed, registers a *container* on a globally accessible variable. That container is the object with `init` and `get` methods that Module Federation uses internally. You can load this script by dynamically appending a `<script>` tag to the document and waiting for it to load, or by using a `fetch` + `Function` / `eval` approach. The script-tag approach is more common and more reliable with respect to CORS and CSP, but either way, you need to wait for the script to execute before the container is available.

**Step 2: Initialize sharing — `__webpack_init_sharing__('default')`.**

This is a Webpack-injected global that initializes the federation share scope named `'default'`. It must be called before you hand the share scope to the remote container, because it populates `__webpack_share_scopes__.default` with the modules the host is willing to share. This step is what makes the singleton negotiation possible — without it, the remote would not know what the host has available and would bundle its own copy of every shared dependency.

Calling `__webpack_init_sharing__` is safe to call multiple times; it is idempotent. You can await it.

**Step 3: Call `container.init(__webpack_share_scopes__.default)`.**

Every remote container exposes an `init` method. You pass it the host's share scope. The remote uses this to register what it provides and to discover what the host already has. After this call, the sharing negotiation is complete for this remote.

**Step 4: Call `container.get('./ExposedModule')`.**

The `get` method returns a factory function. You call the factory to get the actual module. The convention is `container.get('./ExposedModule')`, where the string corresponds to what the remote declared in its `exposes` config (the key starting with `./`).

The resulting value is the module — you can destructure the default export or named exports from it.

In code terms, the shape of this manual sequence is something like:

```js
// Pseudocode — structure only, not a production-ready copy-paste
async function loadRemoteModule(url, scope, module) {
  // Step 1: inject and execute the remote entry
  await injectScript(url);  // appends <script src={url}> and awaits onload

  // Step 2: init sharing from the host side
  await __webpack_init_sharing__('default');

  // Step 3: init the remote container with the host's share scope
  const container = window[scope];
  await container.init(__webpack_share_scopes__.default);

  // Step 4: get the module factory and invoke it
  const factory = await container.get(module);
  return factory();
}
```

The `scope` parameter is the global variable name the remote registers itself under — the `name` field from its `ModuleFederationPlugin` config. The `module` parameter is the `./ExposedKey` string.

This is more ceremony than the MF2 approach, and it requires knowing the container's global scope name ahead of time, which is another piece of data that must come from your runtime config rather than being hardcoded.

### The ordering hazard: why sequence is not optional

The sequence above is not arbitrary ceremony. Each step has a strict dependency on the previous one:

- You cannot call `container.init` before `__webpack_init_sharing__` has populated `__webpack_share_scopes__.default`. If you do, you pass an empty or undefined scope to the remote, and the remote will not be able to negotiate shared dependencies — it will silently bundle its own copies, breaking your singletons.
- You cannot call `container.get` before `container.init`. The remote container uses the `init` call to set up its own internal registry. Calling `get` before `init` either errors or returns an unshared copy of the module.
- You cannot do either of these steps before the remote entry script has executed. The script is what creates the `window[scope]` container in the first place.

With the MF2 runtime, you are handed a higher-level API that enforces this ordering for you. With the Webpack manual dance, you are responsible for the ordering yourself. One missed `await`, one out-of-order call, and you get the wrong behavior — often without an obvious error, just a subtle singleton violation or a mysterious "Invalid hook call" from React.

The ordering hazard is especially insidious in React applications because the symptom — multiple React instances — manifests as a confusing runtime error deep inside a component tree, seemingly unrelated to the federation loading code.

```mermaid
sequenceDiagram
    participant Host
    participant Script as remoteEntry script tag
    participant Container

    Host->>Script: inject and await onload
    Script-->>Host: window[scope] container registered
    Host->>Host: __webpack_init_sharing__("default")
    Host->>Container: init(__webpack_share_scopes__.default)
    Container-->>Host: sharing negotiated
    Host->>Container: get("./ExposedModule")
    Container-->>Host: module factory
    Host->>Host: factory() returns the module
```
*Each step depends on the one before it — skip or reorder any of these and the singleton negotiation fails silently.*

### The unlock: what dynamic remotes actually enable

Once the URL is data rather than build config, a set of architectural patterns becomes available:

**Multi-environment with a single artifact.** Your CI pipeline builds the host once and deploys it everywhere. At startup, the host reads a config file (injected per-environment by the deployment system) that maps remote names to URLs. Staging reads the staging config; production reads the production config. No host rebuild for environment differences.

**Per-tenant remote variants.** After a user authenticates, the host calls an API that returns the remote URLs that tenant is entitled to. TenantA with a premium subscription gets the full-featured cart remote at `cart-premium.mycompany.com`. TenantA on the free tier gets a stripped version at `cart-free.mycompany.com`. The host handles both without knowing at build time which it will encounter.

**Plugin-style architectures.** Third parties can publish their own remote entries. Your platform fetches a plugin manifest from an app registry at runtime and loads only the plugins the user has installed. This is how large platform products — analytics dashboards, no-code tools, design systems with customer-owned extensions — achieve extensibility without a monolithic build.

**Lazy loading of expensive remotes.** Remotes that are only needed in specific flows do not have to be registered at app startup. Register them when the user navigates to the section that needs them, keeping the initial load lean.

**Feature-flag-driven remote versions.** A feature flag service returns which version of a remote to load for a given user segment. Users in the canary cohort get `cart@v2.remoteEntry.js`; everyone else gets `cart@v1.remoteEntry.js`. The host is uninvolved in that decision — it just follows what the config says.

### URL is now data — new responsibilities

Shifting the URL from build config to runtime config is a power upgrade, and like any power upgrade, it introduces new failure modes.

**The URL must be validated.** A static URL is audited at code review time. A dynamic URL from an API response or a config file is not. You should validate that the URL is a recognized, expected format — ideally against an allowlist of known domains — before injecting it as a script or passing it to `loadRemote`. Loading an arbitrary URL from an API response without validation is a script injection risk.

**The lookup can fail.** The API that serves your remote registry might be down. The config file might be malformed. The feature flag service might return null. Every one of these is now a runtime error that needs handling. If the URL lookup fails, you need to decide: degrade gracefully (render a fallback), skip that remote entirely (not render the section), or hard-fail with a clear error message. That decision is the subject of rung 6, but you need to be aware of it now — the not-found case cannot be ignored.

**Config freshness matters.** A remote URL served from a config endpoint can become stale if a deployment happens while a user's session is active. The user has a cached URL pointing at a `remoteEntry` for version N, but the backend has deployed version N+1. This is the **stale remoteEntry** problem. Strategies include: cache-busting the config endpoint, short TTLs on the config response, or checking a content hash. These concerns become acute at scale; for now, be aware they exist.

**CORS headers must match per environment.** The CDN or server serving `remoteEntry.js` must include the correct `Access-Control-Allow-Origin` header for the host's origin. Static remotes have the same CORS concern, but it tends to be caught during setup. Dynamic remotes loading from multiple domains — one per tenant, one per environment — multiply the surface area. A URL that works in staging might fail in prod due to a missing CORS header on a different domain. This is covered in depth in rung 7; the flag here is to test each dynamic origin separately, not just the happy path.

---

## The workflow (copy this)

This workflow starts from the rung-2 static setup and converts it to a dynamic remote. Follow these steps in order.

**Step 1: Identify your static remote configuration.**

Find the host's build config where the remote URL is declared. In Webpack / Rspack it looks like:

```js
// host webpack.config.js (before)
new ModuleFederationPlugin({
  name: 'host',
  remotes: {
    cartApp: 'cartApp@https://cart.mycompany.com/remoteEntry.js',
  },
  shared: { react: { singleton: true }, 'react-dom': { singleton: true } },
})
```

Note the remote name (`cartApp`), the container scope name (`cartApp`), and the hardcoded URL.

**Step 2: Remove the static remote declaration from the build config.**

Take the remote out of the `remotes` object in the plugin config, or leave `remotes: {}`. This step disconnects the URL from the build artifact.

```js
// host webpack.config.js (after)
new ModuleFederationPlugin({
  name: 'host',
  remotes: {},  // no static remotes
  shared: { react: { singleton: true }, 'react-dom': { singleton: true } },
})
```

**Step 3: Create a runtime config file.**

Add a small config file or environment variable lookup that maps remote names to URLs. In a real project this might be a `config.json` served from a CDN, an object injected by the server into the HTML, or an API response. For local development, start with a simple module:

```js
// src/remoteConfig.js
export function getRemoteUrl(remoteName) {
  const config = {
    cartApp: process.env.CART_APP_URL || 'https://cart.mycompany.com/remoteEntry.js',
  };
  return config[remoteName] ?? null;
}
```

In a production multi-environment setup, `CART_APP_URL` is injected by the deployment system per environment, not hardcoded.

**Step 4: Write (or adopt) a dynamic load helper.**

Create a utility that encapsulates the load sequence. See "Produce the artifact" below for the full template. The key responsibilities of this helper: look up the URL, bail gracefully if the URL is null, execute the remote entry script, initialize sharing, initialize the container, and return the requested module.

**Step 5: Replace the static import with the dynamic load.**

Where the host previously did:

```js
import CartWidget from 'cartApp/CartWidget';
```

It now calls the dynamic helper, typically inside a lazy component:

```js
const CartWidget = React.lazy(() =>
  loadRemoteModule('cartApp', './CartWidget')
    .then(mod => ({ default: mod.CartWidget ?? mod.default }))
);
```

Note: the `import('cartApp/CartWidget')` syntax relied on Webpack knowing the remote at build time. Once the remote is removed from the static config, that import specifier no longer resolves. The dynamic approach bypasses Webpack's static resolution entirely.

**Step 6: Wrap the consumer in a Suspense boundary (and, in anticipation of rung 6, an error boundary).**

```jsx
<ErrorBoundary fallback={<CartUnavailable />}>
  <Suspense fallback={<CartSkeleton />}>
    <CartWidget />
  </Suspense>
</ErrorBoundary>
```

The `ErrorBoundary` is not optional. A dynamic remote can fail — the URL might be wrong, the network might be down, the module might throw during init. Without an error boundary, that failure propagates up and takes down your whole page. You do not need to build a sophisticated error boundary right now; a minimal one that renders a fallback is enough.

**Step 7: Test the "URL not found" path.**

Change the config so the remote URL returns null (remove the key, or return null explicitly from your lookup). Verify the host renders the fallback rather than crashing. This is not optional — it is the most important test you can write for dynamic remote code.

**Step 8: If using MF2, prefer `registerRemotes` + `loadRemote`.**

With the MF2 runtime, steps 4 and 5 simplify. At app startup (in your bootstrap or root component):

```js
import { init, loadRemote } from '@module-federation/runtime';

init({
  name: 'host',
  remotes: [],  // start empty; register dynamically below
  shared: {
    react: { singleton: true },
    'react-dom': { singleton: true },
  },
});

// Later, after fetching config:
registerRemotes([
  { name: 'cartApp', entry: getRemoteUrl('cartApp') },
]);
```

Then load the module:

```js
const CartWidget = React.lazy(() =>
  loadRemote('cartApp/CartWidget')
    .then(mod => ({ default: mod.CartWidget ?? mod.default }))
);
```

The MF2 runtime manages share scope initialization internally. You do not call `__webpack_init_sharing__` manually.

---

## Produce the artifact

A generic dynamic-load helper for the Webpack MF1 manual approach, plus the MF2 equivalent. Store this in `src/federation/loadRemoteModule.js` (or `.ts`).

```js
// src/federation/loadRemoteModule.js
// MF1 Webpack manual dynamic remote loader

import { getRemoteUrl } from '../remoteConfig';

/**
 * Load a module from a dynamically resolved remote.
 *
 * @param {string} remoteName  - The remote's name (key in remoteConfig).
 * @param {string} exposedPath - The exposed module path, e.g. './CartWidget'.
 * @returns {Promise<unknown>} - The resolved module (call .default or destructure).
 */
export async function loadRemoteModule(remoteName, exposedPath) {
  // 1. Resolve the URL from runtime config. Bail if not found.
  const url = getRemoteUrl(remoteName);
  if (!url) {
    throw new Error(
      `[federation] Remote "${remoteName}" has no configured URL. ` +
      `Check your runtime config. The remote will not load.`
    );
  }

  // 2. Validate the URL is from a trusted origin (allowlist check).
  //    Adjust ALLOWED_ORIGINS to your actual domains.
  const ALLOWED_ORIGINS = [
    'https://cart.mycompany.com',
    'https://cart-staging.mycompany.com',
  ];
  const parsedOrigin = new URL(url).origin;
  if (!ALLOWED_ORIGINS.includes(parsedOrigin)) {
    throw new Error(
      `[federation] Remote URL origin "${parsedOrigin}" is not in the allowlist.`
    );
  }

  // 3. Inject the remote entry script and wait for it to execute.
  //    The script registers the container on window[remoteName].
  await injectScript(remoteName, url);

  // 4. Initialize sharing on the host side.
  //    This populates __webpack_share_scopes__.default with host-provided modules.
  //    Must happen before container.init().
  await __webpack_init_sharing__('default');

  // 5. Initialize the remote container with the host's share scope.
  //    This completes the sharing negotiation.
  const container = window[remoteName];
  if (!container) {
    throw new Error(
      `[federation] Remote container "${remoteName}" not found on window after script load.`
    );
  }
  await container.init(__webpack_share_scopes__.default);

  // 6. Get the module factory and invoke it.
  const factory = await container.get(exposedPath);
  return factory();
}

/**
 * Inject a <script> tag for the remoteEntry and resolve when loaded.
 * Skips injection if the script is already present (idempotent).
 */
function injectScript(id, url) {
  return new Promise((resolve, reject) => {
    const existing = document.getElementById(`mf-remote-${id}`);
    if (existing) {
      resolve();
      return;
    }
    const script = document.createElement('script');
    script.id = `mf-remote-${id}`;
    script.src = url;
    script.type = 'text/javascript';
    script.async = true;
    script.onload = resolve;
    script.onerror = () =>
      reject(new Error(`[federation] Failed to load remote entry from: ${url}`));
    document.head.appendChild(script);
  });
}
```

MF2 equivalent (shorter — the runtime handles the internals):

```js
// src/federation/loadRemoteModule.mf2.js
// MF2 approach — assumes init() was called at app startup

import { loadRemote, registerRemotes } from '@module-federation/runtime';
import { getRemoteUrl } from '../remoteConfig';

/**
 * Register a remote from runtime config and load a module from it.
 * Safe to call multiple times for the same remote (registerRemotes is additive).
 */
export async function loadRemoteModule(remoteName, exposedPath) {
  const url = getRemoteUrl(remoteName);
  if (!url) {
    throw new Error(
      `[federation] Remote "${remoteName}" has no configured URL.`
    );
  }

  // Register (or re-register) with the current URL.
  registerRemotes([{ name: remoteName, entry: url }]);

  // MF2 runtime manages share scope init internally.
  return loadRemote(`${remoteName}/${exposedPath.replace('./', '')}`);
}
```

Usage in a React component (works with either helper):

```jsx
// src/components/CartSection.jsx
import React, { Suspense } from 'react';
import { loadRemoteModule } from '../federation/loadRemoteModule';
import { ErrorBoundary } from './ErrorBoundary';

const CartWidget = React.lazy(() =>
  loadRemoteModule('cartApp', './CartWidget')
    .then(mod => ({ default: mod.default ?? mod.CartWidget }))
);

export function CartSection() {
  return (
    <ErrorBoundary fallback={<p>Cart is temporarily unavailable.</p>}>
      <Suspense fallback={<p>Loading cart…</p>}>
        <CartWidget />
      </Suspense>
    </ErrorBoundary>
  );
}
```

The "URL not resolvable" branch:

```js
// remoteConfig.js — simulating a missing remote
export function getRemoteUrl(remoteName) {
  const config = {
    // cartApp intentionally absent — test the fallback path
  };
  return config[remoteName] ?? null;  // returns null for missing remotes
}
```

When `getRemoteUrl` returns `null`, the helper throws, React.lazy rejects, the Suspense boundary does not catch it (Suspense catches pending, not errors), and the `ErrorBoundary` catches the error and renders the fallback. This is the correct behavior.

---

## Pitfalls

**Pitfall 1: Loading the remote before initializing sharing**

*The tell:* React throws "Invalid hook call" or "You might have more than one copy of React" deep in the remote's component tree, even though you only see one `react` package in your `node_modules`. The singleton negotiation silently failed because the remote bundled its own React.

*Fix:* Ensure `__webpack_init_sharing__('default')` is awaited before `container.init(...)` is called. With MF2, ensure the `init()` call at app startup has completed before any `loadRemote` is invoked. Never fire `container.init` speculatively in a non-awaited branch.

**Pitfall 2: Treating the dynamic URL as trusted without validation**

*The tell:* Your runtime config is fetched from an API endpoint. An attacker or a misconfigured service returns a URL pointing to a foreign origin. That script executes with full access to your page's DOM and can exfiltrate user data or auth tokens.

*Fix:* Validate the URL against an explicit allowlist of known origins before injection. Fail loudly — throw an error — for any URL not on the list. Keep the allowlist conservative and review it at code review. A CSP `script-src` header is a defense-in-depth layer, not a substitute.

**Pitfall 3: No handling for a failed URL lookup**

*The tell:* `getRemoteUrl` returns `null`. The helper tries to call `injectScript(remoteName, null)`. The browser tries to load `<script src="null">`. Depending on the browser, this either silently does nothing or loads the literal path `/null` on the current domain, which probably 404s. Either way, the container is never registered, the next step throws a cryptic error about `window[remoteName]` being undefined, and the stack trace points nowhere useful.

*Fix:* Check the return value of the config lookup immediately and throw a descriptive error with the remote name included. Never pass an unvalidated value to `injectScript`.

**Pitfall 4: Race between registration and import**

*The tell:* You register the remote asynchronously (say, after an API call to your permissions service), but the component that needs the remote mounts before registration completes. The `loadRemoteModule` call fires while the config fetch is still in flight. You get a null URL error or a "remote not registered" error intermittently — usually not reproducible locally because the API is fast, but visible in production under load.

*Fix:* Either (a) ensure remote registration always happens before rendering the section that needs it — gate the render on a "config loaded" state — or (b) build a small registration cache that queues `loadRemoteModule` calls until the config is available. Do not assume the config fetch is instantaneous.

**Pitfall 5: Hardcoding the URL "temporarily" and shipping it**

*The tell:* You are debugging a production issue and add `const url = 'https://cart.mycompany.com/remoteEntry.js'` directly in the load helper to rule out the config lookup. You fix the issue. You ship. Three months later, you wonder why staging always loads the production cart and the config lookup is never exercised.

*Fix:* Never put a URL literal in the load helper. The helper's only job is: look up the URL, validate it, load it. If you need to override for debugging, use an environment variable or a config file that the deploy system controls, not a code change.

**Pitfall 6: Forgetting that CORS requirements differ across environments**

*The tell:* Dynamic loading works fine in your local dev environment where both host and remote run on `localhost`. It fails in staging because the staging remote CDN does not include the staging host origin in its `Access-Control-Allow-Origin` header. The error in the console is a CORS error on the `remoteEntry.js` request, which looks unrelated to federation.

*Fix:* Explicitly test each environment's remote URL from the corresponding host origin — do not assume that because it works in one origin it works in all. Add CORS verification to your deployment checklist for each remote service. This is covered in depth in rung 7; for now, flag it as a cross-environment concern that cannot be tested purely in local dev.

---

## Terms used

- **static remote**: A remote whose URL is embedded in the host's build config and resolved at build time. Cannot vary per environment without a rebuild.
- **dynamic remote**: A remote whose URL is resolved at runtime from config, environment variables, or an API. Allows a single host artifact to consume different remotes depending on context.
- **runtime resolution**: The process of determining a remote's location (URL) during application execution rather than during the build.
- **loadRemote**: The MF2 runtime API that fetches and returns an exposed module from a registered remote. Handles the share scope lifecycle internally.
- **registerRemotes**: The MF2 runtime API for adding remote entries (name + URL) to the runtime's registry after app startup. Can be called at any time before the corresponding `loadRemote`.
- **`__webpack_init_sharing__`**: A Webpack-injected global function that initializes a named share scope (usually `'default'`) on the host side. Must be called before passing the scope to a remote container's `init` method.
- **`__webpack_share_scopes__`**: A Webpack-injected global object that holds the initialized share scopes by name. The `default` key is the one populated by `__webpack_init_sharing__('default')`.
- **container**: The object registered by a remote's `remoteEntry.js` on a global variable (in MF1) or managed internally by the MF2 runtime. Exposes `init` and `get` methods.
- **init sharing**: The step in which the host's share scope is initialized and then passed to a remote container, enabling the two sides to negotiate shared dependencies. Must happen before the remote's modules are accessed.
- **share scope**: The registry of modules available for sharing between a host and its remotes. Shared singletons like React are negotiated through the share scope.
- **singleton**: A shared dependency configured to have exactly one instance across the host and all remotes. Sharing must be initialized and negotiated correctly for the singleton guarantee to hold.
- **exposed module**: A module a remote declares in its `exposes` config and makes available to hosts. Addressed by a path like `./CartWidget`.
- **import specifier**: The string used in an `import()` call that Webpack resolves to a module. For static remotes, Webpack handles the resolution; for dynamic remotes, the resolution is done manually through the container API.
- **remoteEntry**: The entry file emitted by a remote's build that registers its container and exposes its module graph to hosts. The URL of this file is what changes per environment.
- **async boundary**: A point in the module graph where execution must pause for a Promise to resolve — the mechanism that makes dynamic imports and federated module loading possible.
- **bootstrap split**: The pattern of wrapping the application's main entry point in an `import('./bootstrap')` to create an async boundary, required when using eager shared modules.
- **CORS**: Cross-Origin Resource Sharing. The browser's mechanism for restricting cross-origin HTTP requests. Dynamic remotes loaded from different domains require the remote server to include appropriate CORS headers.
- **error boundary**: A React component that catches errors thrown during rendering or in lifecycle methods of its children, preventing the error from propagating up and crashing the whole tree.
- **suspense**: React's mechanism for rendering a fallback while waiting for an async operation (like a lazy-loaded component) to resolve.
- **fallback**: The UI rendered by a Suspense or error boundary while the primary content is loading or unavailable.
- **feature flag**: A runtime toggle that controls which variant of a feature (or, in federation, which version of a remote) a user receives.
- **stale remoteEntry**: A situation where the host has cached a `remoteEntry.js` URL that points to an outdated build, while the backend has deployed a newer version. Can cause version mismatches.
- **deploy skew**: The window of time between when one part of a distributed system has been updated and when the rest catches up. In Module Federation, skew between host and remote versions can cause contract mismatches.
- **runtime composition**: Assembling the final application from independently deployed parts at runtime, as opposed to build-time composition where all parts are bundled together.
- **Module Federation 2.0 (MF2 runtime)**: The second-generation Module Federation implementation, available via `@module-federation/runtime`, that treats dynamic loading, manifest-driven discovery, and plugin-based extensibility as first-class features.
- **host**: The application that consumes modules from remotes. Owns the shell, routing, and shared context.
- **remote**: An independently deployed application that exposes modules for a host to consume at runtime.
- **independent deployability**: The ability to deploy one part of a federated system without rebuilding or redeploying any other part. The primary architectural value proposition of Module Federation.

---

## Going deeper

**Read:**
- The Module Federation 2.0 documentation on `@module-federation/runtime`, specifically the `init`, `registerRemotes`, and `loadRemote` APIs. The MF2 docs are the authoritative source for the first-class dynamic loading path.
- The original Webpack Module Federation documentation on "Dynamic Remote Containers" — the section that covers the manual `__webpack_init_sharing__` / `container.init` / `container.get` pattern. Even if you use MF2 going forward, understanding the primitives helps you debug when the abstraction leaks.
- Any resource on script injection security — specifically the OWASP guidance on script injection and CSP. The URL-as-data shift makes this a real concern, not a theoretical one.

**Practice:**
- Take the static remote setup from rung 2 and walk through the entire conversion: remove it from the build config, write a `getRemoteUrl` function, write the load helper, wire it into a lazy component, wrap with Suspense and an error boundary, and test the null-URL branch. The test of the null-URL branch is the most important step — do not skip it.
- Introduce a second remote registered after a simulated "authentication" step (a button click or a timeout). Confirm it loads correctly and that the share scope is still honored. Then try registering it in the wrong order (import before register) and observe the failure.
- Point two different load calls at two different environment URLs (you can simulate this with two local dev servers on different ports) and confirm each one loads its own version of the remote. This demonstrates the single-artifact / multi-environment promise concretely.

**Bridge to rung 6 — Loading states, fallbacks, and error boundaries:**

Everything in this lesson assumed the dynamic load succeeds. In the real world, it frequently does not. The network can drop, the remote server can go down mid-session, the CDN can return a 404 for a renamed chunk, or the remote's JavaScript can throw during initialization. Right now you have a minimal `ErrorBoundary` that catches whatever the load helper throws. Rung 6 turns that sketch into a real strategy: designing the full failure layer, choosing the right granularity for error boundaries, making fallback UIs that are genuinely useful rather than blank grey boxes, and understanding how Suspense and error boundaries interact at each layer of a deeply nested federated tree. The question shifts from "how do I load a remote dynamically?" to "how do I ensure that one remote's failure can never white-screen the host?"
