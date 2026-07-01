# L03: The Shared-Dependency Singleton Problem

> **The duplicate-React trap**: Two copies of React running side by side in one browser tab break hooks and context in ways that are invisible in local dev and bewildering in production — the shared singleton config is the only fix.

**Tier:** Novice  ·  **Lesson handle:** A host+remote that threw `Invalid hook call` fixed with a correct shared singleton config, plus a written explanation of why the duplicate broke and the singleton fixed it.

---

## Intuition

Imagine two clocks in the same house, both battery-powered, both showing slightly different times — maybe only a minute apart. Now imagine that every appointment in the house is tracked by whoever made it: your dentist appointment was set using the kitchen clock, your spouse's haircut was set using the bedroom clock. There is no single official time. When you try to coordinate ("let's leave at 2:15"), each person is consulting their own clock and neither is aware of the other's schedule. The house has two parallel realities for time, and they never reconcile.

React state and context are that official time. There is a single, module-level object inside React — the dispatcher — that keeps track of which component is rendering, which hooks have been called in what order, and what the current context values are. Every `useState`, `useEffect`, `useContext`, `useRef` call reaches into that dispatcher. There is only supposed to be one. The entire correctness guarantee of hooks is built on the premise that there is one authoritative registry of hook state, one React runtime, one version of that module-level dispatcher alive in the page.

Module Federation makes it trivially easy to violate that premise. The host application bundles React. The remote application also bundles React. Both get loaded into the same browser tab. Now you have two clocks. The host's components talk to one dispatcher; the remote's components talk to a different dispatcher. When a remote component tries to call `useContext` to read a value that was written by a host provider, it is consulting the wrong clock. The provider wrote into dispatcher A; the consumer is reading from dispatcher B. They never see each other.

This is not a subtle edge case. It is one of the most common first mistakes with Module Federation, and it produces one of React's most dramatic error messages: `Invalid hook call. Hooks can only be called inside of the body of a function component.` You did nothing wrong structurally — your component is a function component, your hook is at the top level, your component tree looks right — but React is screaming because something deep in its runtime is detecting an inconsistency. Two React instances are fighting over the page.

The fix is conceptually simple and mechanically precise: you tell Module Federation that React (and react-dom, and anything else that holds global state) must be treated as a shared singleton. One copy, negotiated at runtime, shared across every container that needs it. This lesson is about understanding exactly why the duplicate breaks things, what the shared singleton config does, and — crucially — which dependencies need this treatment and which ones do not.

---

## What's Actually Happening

### The module system in a federated page

When a browser loads a Webpack 5 or Rspack Module Federation setup, each federated container — host, remote A, remote B — is initially an isolated JavaScript scope with its own module registry. Each container's module registry is like a small private warehouse: it knows about every module that was bundled into that container, and it resolves `import` statements by looking in that warehouse first.

Without any sharing configuration, React is in every warehouse. Host has `react@18.2.0` in its warehouse. Remote has `react@18.2.0` in its warehouse too — same version, different instance. They are separate JavaScript objects in separate closures. When host code calls `React.useState`, it reaches into the host warehouse and finds the host React. When remote code calls `React.useState`, it reaches into the remote warehouse and finds the remote React. Same version, but two separate in-memory instances. The hooks dispatcher is a module-level variable inside React — it is not on the `React` export object itself, it is an internal closure variable. Two copies of the module means two completely separate copies of that variable.

### Why hooks break specifically

React hooks were designed with a strong invariant: all hook calls during a render flow through the same dispatcher object, which is stored in a module-level variable inside React's internals. This dispatcher is set before a component renders and cleared after. When React detects that a hook is being called outside this flow — or when it detects inconsistencies in the hook call count — it throws `Invalid hook call`.

With two React instances, the following scenario plays out silently and catastrophically:

1. Host renders a `<SomeProvider>`. Host's React sets up the context object in its own internal context registry.
2. Host renders a remote component (imported via federation). The remote component's code was bundled against the remote's copy of React. It calls `useContext(SomeContext)`.
3. `useContext` reaches into the remote React's context registry. That registry has never seen `SomeContext` — it was registered in the host React, not the remote React. The lookup returns `undefined` or the context's default value.
4. Worse: if the remote component calls any hook at all, it is calling into the remote React's dispatcher. But the render was initiated by the host's reconciler, which set up its dispatcher in the host React. The remote React's dispatcher may be in a completely unrelated state. React detects this mismatch and throws.

The error message is technically accurate — it is detecting hook calls in a context where its own dispatcher is not set up. But the root cause is not your component structure; it is that "its own dispatcher" is the wrong dispatcher.

### The instanceof check failure

There is a subtler failure mode that affects libraries built on top of React. Many libraries do identity checks: they check whether an object `instanceof SomeClass` or whether a value `=== someModuleExportedSingleton`. When two copies of a module exist, `instanceof` checks across that boundary always fail. An object created by remote's `ReactDOM` is not an `instanceof` host's `ReactDOM` internal classes. A context object created by host's `createContext` is not recognized by remote's `useContext` because the internal symbol tagging is done per-instance.

These failures are quieter than `Invalid hook call` but equally broken. You might see context always returning its default value, refs not behaving as expected across the boundary, or React Router failing to match routes because its internal history singleton is duplicated.

### The share scope: a runtime registry for negotiation

Module Federation solves this with the share scope. The share scope is a runtime data structure — essentially a registry — that lives in the global scope of the page (keyed under a name, `"default"` by default). Every federated container, when it initializes, registers the versions of shared modules it has available. A consumer, when it needs a shared module, looks at what is currently registered in the share scope and picks the best available version.

The initialization order matters. Containers initialize their contributions to the share scope when they first load. By the time a consumer actually needs React, all containers that have run should have registered their offers. The consumer's Module Federation runtime then runs version negotiation: given all the offered versions and the consumer's `requiredVersion` (a semver range), which version should be used?

For a stateless utility like `lodash`, this is merely an optimization question — you could run two copies without correctness problems, though you'd waste bandwidth. For React, it is a correctness question. Two copies cannot coexist. That is what `singleton: true` encodes.

### What `singleton: true` actually does

When you mark a shared dep with `singleton: true`, you are making two promises to the Module Federation runtime:

**Promise one**: even if version negotiation produces a version that does not match what I bundled, I will use the one that is already in the share scope rather than falling back to my own copy. With `singleton: true`, there is no fallback. If a version is already in the scope, all containers use it, period.

**Promise two**: if there is a version mismatch between what I need and what is in scope, I will log a warning (or in strict mode, throw) rather than silently loading a second copy.

Without `singleton: true`, the default behavior is to load your own copy if the version negotiation does not find a satisfying match. For a stateful module, that safety valve is actually the dangerous path — it is how you end up with two React instances even when you intended to share.

### `requiredVersion`: the range a consumer tolerates

Each `shared` entry can declare a `requiredVersion` as a semver range (e.g., `"^18.0.0"`). This tells the runtime: "I was built against this range; any version in this range should be compatible with me." The negotiator picks the highest version currently in the share scope that satisfies every consumer's required range.

If no single version satisfies all consumers, the behavior depends on `singleton`. Without `singleton`, each unsatisfied consumer loads its own copy — the duplicate-module scenario. With `singleton`, the runtime uses the single version that is present (the highest offered) and logs a version mismatch warning. You get one copy, but you get a warning that your version expectations were not perfectly met. The deeper mechanics of version negotiation — what happens when versions are incompatible, how `strictVersion` hard-fails instead of warning, and the eager vs. lazy loading distinction — are covered in Rung 4. For now, the key insight is: `singleton: true` ensures one copy no matter what.

### Which dependencies must be singletons

Not every dependency needs singleton treatment. The decision criterion is: **does this module maintain global mutable state that must be consistent across all code that uses it?**

Dependencies that must be singletons:

- **React** — hooks dispatcher, context registry, internal reconciler state.
- **react-dom** — pairs with React; a react-dom from one copy trying to reconcile a tree created by another copy's React will fail.
- **React Router** (or any router library) — the router maintains a history singleton and location state. Two copies means two separate routing contexts; navigation events from one are invisible to the other.
- **Global stores** (Redux, Zustand, Jotai, MobX) — the store object itself is a singleton. If host and remote each instantiate their own store, they have completely separate state trees. Changes in one are not reflected in the other.
- **Styling runtime registries** — libraries like styled-components, Emotion, and Stitches maintain a registry of injected styles and class name → style mappings. Two registries produce duplicate or conflicting style injections, class name collisions, or server/client hydration mismatches.

Dependencies that can safely duplicate (and often should, to avoid unnecessary coupling):

- **Stateless utilities** — `lodash`, `date-fns`, `ramda`. These are pure functions over inputs. Two copies produce the same output from the same input; there is no correctness problem, only a minor size cost.
- **Polyfills** — generally fine to duplicate; they operate on global platform APIs, not module-level state.
- **Small utility libraries** with no side effects — if the library does not maintain any global registry or singleton pattern internally, duplication is harmless.

The practical rule: if you would write a comment in your codebase saying "there should only ever be one instance of this per application," it needs `singleton: true` in your shared config.

### The danger of `shared` without `singleton`

There is a subtle middle ground that catches people: declaring a dep as `shared` but omitting `singleton: true`. This enables version negotiation — consumers will prefer to reuse a version already in the scope — but it does not prevent two copies if negotiation fails. If host offers `react@18.2.0` and remote requires `^17.0.0`, negotiation finds no match, and without `singleton`, the remote will load its own copy. You are back to two React instances, and the `shared` config gave you false confidence.

For React and react-dom specifically, always pair `shared` with `singleton: true`. The version negotiation is a nice-to-have; the singleton guarantee is the correctness requirement.

---

## The Workflow (copy this)

This is the exact sequence to reproduce the break, identify it, and fix it. Work through it in a real project or a minimal reproduction — the steps are the same either way.

**Step 1: Reproduce the break deliberately.**

Take a host and remote that are both configured with Module Federation but have no `shared` config for React. Both webpack configs (or rspack configs) simply let each container bundle React independently. Load the host page, import a remote component that uses a hook or reads from a context provided by the host. You should see `Invalid hook call` in the browser console, or context returning its default value when you expected a real value. If you do not see this, check that the remote component is actually calling a hook — a purely presentational remote component with no hooks will not trigger the dispatcher conflict.

**Step 2: Confirm two copies are loaded.**

Open the browser's network tab and search for requests matching `react`. You will likely see React being loaded twice — once from the host's chunk, once from the remote's chunk. Alternatively, in the browser console, run:

```js
// paste into console after the page loads
// if there are two React instances, you will see two different objects
// (this is illustrative — the actual internal variable is not directly accessible,
// but the network tab is definitive)
```

The network tab is the most reliable diagnostic: two separate JavaScript files both containing React's code confirms the duplicate.

**Step 3: Add the shared config to the remote.**

In the remote's Module Federation config, add a `shared` block:

```js
shared: {
  react: {
    singleton: true,
    requiredVersion: '^18.0.0',
  },
  'react-dom': {
    singleton: true,
    requiredVersion: '^18.0.0',
  },
},
```

**Step 4: Add the matching shared config to the host.**

The host must also declare these as shared. If only the remote declares them, the host still bundles its own copy and puts it in the share scope, but without `singleton: true` on both sides the negotiation behavior is less predictable. Mirror the config:

```js
shared: {
  react: {
    singleton: true,
    requiredVersion: '^18.0.0',
  },
  'react-dom': {
    singleton: true,
    requiredVersion: '^18.0.0',
  },
},
```

**Step 5: Rebuild both the remote and the host.**

Both containers need to be rebuilt with the new config. In a local dev setup this means restarting the dev server for each. In a production-like setup it means rebuilding the bundles and redeploying.

**Step 6: Reload the page and verify.**

Check the network tab again — React should now appear only once. The `Invalid hook call` error should be gone. Context values should flow correctly from host provider to remote consumer. If you have a test component that calls a hook (even just `useState`) inside the remote, it should work without errors.

**Step 7: Extend to other stateful deps.**

If you are using React Router, a global store, or a CSS-in-JS runtime, add them to the shared config with `singleton: true` as well. Do this one dep at a time and verify after each addition.

---

## Produce the Artifact

The deliverable for this lesson has two parts: the shared config block, and a short written explanation. Both are required.

### Part 1: The shared singleton config block

This is a generic template you can adapt to your specific framework and tooling (Webpack 5, Rspack, Vite plugin — the shape of the `shared` field is the same across all of them):

```js
// In BOTH host and remote ModuleFederationPlugin (or equivalent) configs:

shared: {
  // React runtime — must be a singleton; two copies break hooks and context
  react: {
    singleton: true,
    requiredVersion: '^18.0.0', // adjust to your actual range
  },
  // react-dom pairs with React; must share the same instance
  'react-dom': {
    singleton: true,
    requiredVersion: '^18.0.0',
  },

  // If using React Router v6:
  'react-router-dom': {
    singleton: true,
    requiredVersion: '^6.0.0',
  },

  // If using a global store (example: zustand):
  // zustand maintains store instances at module level; singleton prevents split state
  zustand: {
    singleton: true,
    requiredVersion: '^4.0.0',
  },

  // If using a CSS-in-JS library with a style registry (example: @emotion/react):
  '@emotion/react': {
    singleton: true,
    requiredVersion: '^11.0.0',
  },

  // Stateless utilities — safe to omit singleton (or even omit sharing entirely)
  // lodash: { requiredVersion: '^4.17.0' },  // no singleton needed
},
```

### Part 2: The written root-cause and fix explanation

Write this in your own words. Here is a template with the key points you must cover — replace the bracketed sections with your actual observations from the reproduction exercise:

---

**Root-cause explanation (fill this in after completing the workflow):**

The `Invalid hook call` error (or context failure) occurred because [host app name] and [remote app name] each bundled their own copy of React. React stores its hook dispatcher in a module-level internal variable. With two copies of React loaded in the same page, there were two separate dispatcher variables. When a remote component called a hook, it reached into the remote's dispatcher; when that render had been initiated by the host's reconciler, the host's dispatcher was the "active" one. The mismatch caused React to detect an invalid hook call.

The fix was declaring `react` and `react-dom` as `shared` with `singleton: true` in both the host and remote Module Federation configs. This caused the Module Federation runtime to register React in the share scope when the first container initialized, and all subsequent containers used that same registered instance rather than loading their own. With one React instance in the page, there is one dispatcher, and hook calls work correctly regardless of which container a component was defined in.

---

---

## Pitfalls

**Pitfall 1: Sharing nothing and assuming federation handles it**

The most basic mistake: you wire up `exposes` and `remotes` correctly, load the remote component, and it immediately breaks with `Invalid hook call`. You search for hours wondering what is wrong with your component. The tell is the network tab showing React loaded multiple times, or a console warning like `Warning: Invalid hook call`. The fix is adding a `shared` block with `singleton: true` for React and react-dom to both host and remote configs, then rebuilding.

**Pitfall 2: Sharing without `singleton: true` and getting a false sense of security**

You add `shared: ['react', 'react-dom']` (the shorthand array form), which enables version negotiation but does not set `singleton: true`. In your local dev environment, both containers happen to bundle the exact same version, negotiation succeeds, and everything works. You ship to production. A month later, the remote is rebuilt against a patch version the host does not have. Negotiation no longer finds a clean match, and without `singleton`, the remote falls back to its own copy. You see `Invalid hook call` in production but cannot reproduce it locally. The tell is that it breaks only after an out-of-sync deploy. The fix is always pairing `singleton: true` with React and react-dom — never rely on version coincidence to prevent the duplicate.

**Pitfall 3: Sharing React but forgetting react-dom**

React and react-dom are two separate packages but they are deeply coupled at the identity level. If you mark `react` as a singleton but leave `react-dom` unshared, the remote will load its own react-dom. React's internal reconciler and react-dom's renderer need to agree on the React instance they are using. Mismatched React and react-dom instances produce errors that look like React internal failures. The tell is errors mentioning reconciler internals or renderer mismatches even after you've solved the basic hook problem. The fix is always treating `react` and `react-dom` as a pair — both shared, both singleton.

**Pitfall 4: Over-sharing everything and creating tight coupling**

After learning about the singleton problem, it is tempting to add every dependency to the `shared` block just to be safe. This creates its own set of problems. Every shared dep is a negotiation point at runtime: if host offers `lodash@4.17.20` and remote requires `^4.17.15`, that is fine, but now you have coupled your host and remote on lodash's version range. If the remote wants to upgrade lodash to a new major version, it must coordinate with the host. Stateless utilities should only be shared if the size saving is worth the coupling. The tell is a `shared` block with 30 entries including utilities that have no global state. The fix is auditing which deps are genuinely stateful singletons versus which are just large; only the stateful ones need singleton treatment.

**Pitfall 5: Thinking "it works locally" means the singleton is properly configured**

Local development often masks the duplicate-React problem because many local setups run both the host and remote in the same dev server process, or use a proxy, or happen to resolve module paths in a way that produces a single copy even without explicit sharing config. The tell is that your feature works perfectly in `localhost` but breaks in a staging environment where the host and remote are served from different origins. The fix is verifying your sharing config in an environment that mirrors production topology — separate origins, separate deployment artifacts — not just local dev.

**Pitfall 6: Sharing a stateful library without `singleton: true` because you want version flexibility**

Sometimes developers want to share a dep like a global store or a styling runtime but also want flexibility to run different versions in host and remote. The intention is good — avoiding version lock-in — but with a stateful singleton, running two versions is as bad as running two copies. Two versions of a global store still produce two separate state trees. Two versions of a styling runtime still produce two separate style registries. For stateful singletons, version flexibility and correctness are mutually exclusive: you must pin to one copy. If a dependency genuinely cannot share a version between host and remote, that is a strong signal either to keep it inside one container only (not shared across the boundary), or to reconsider whether Module Federation is the right architecture for this coupling.

---

## Terms Used

**Module Federation** — A Webpack 5 (and Rspack/Vite plugin) feature that lets separately built and deployed JavaScript bundles share code and dependencies at runtime in the browser, without a shared build step.

**host** — The application that consumes modules from one or more remotes. The host page is the one the user navigates to directly; it orchestrates loading remote containers.

**remote** — A separately deployed application that exposes one or more modules for consumption by a host (or by other remotes). It emits a `remoteEntry` that the host loads first.

**container** — The runtime artifact produced by Module Federation for each participating application. Both host and remote are containers; the container is the JavaScript object that knows how to expose its modules and participate in share scope negotiation.

**shared** — The Module Federation config key (inside `ModuleFederationPlugin` or equivalent) where you declare dependencies that should be negotiated at runtime rather than independently bundled by each container.

**share scope** — A runtime data structure (a JavaScript object in the page's global scope) that acts as a registry: each container registers the versions of shared modules it has available, and consumers resolve against this registry to pick one version.

**singleton** — The `singleton: true` flag on a shared dependency that tells the Module Federation runtime to use exactly one copy of that module in the page — whichever version is already in the share scope — rather than falling back to a container's own bundled copy on version mismatch.

**requiredVersion** — A semver range string on a shared dependency entry (e.g., `"^18.0.0"`) that declares what range of versions a consumer considers compatible. The runtime uses this during version negotiation.

**version negotiation** — The runtime process where the Module Federation share scope examines all registered offers for a shared dep and all consumers' `requiredVersion` ranges, and selects the single best version to use.

**dispatcher** — React's internal module-level variable that tracks the currently active hooks context (which component is rendering, the hook call order, etc.). Requires exactly one instance per page; two React copies means two dispatchers, breaking hooks.

**Invalid hook call** — The React error thrown when hooks are called in a context where React's internal dispatcher invariants are violated. In a Module Federation context, the most common root cause is two React instances in the same page.

**React context** — React's mechanism for passing values down a component tree without prop-drilling. Requires a single React instance: the provider writes into the context registry of one React copy, and consumers read from the same copy's registry. Breaks silently with two React instances.

**framework runtime** — The core library that manages component rendering, state, and lifecycle — React, Preact, Solid, Vue, etc. Always a stateful singleton in a Module Federation setup.

**global store** — A client-side state management library that holds application state in a single, globally accessible store object (Redux, Zustand, MobX, Jotai). The store object is module-level state; two copies produce two separate state trees.

**styling runtime** — A CSS-in-JS library that maintains a registry of injected styles and class name mappings (styled-components, Emotion, Stitches). Requires singleton treatment to prevent duplicate injections and class name collisions.

**semver range** — A version constraint string following Semantic Versioning conventions, e.g., `^18.0.0` (any 18.x.x) or `~18.2.0` (any 18.2.x). Used in `requiredVersion` to express compatibility tolerance.

**build-time composition** — An architecture where multiple application pieces are assembled into a single build artifact before deployment (contrast with runtime composition via Module Federation).

**runtime composition** — An architecture where application pieces are loaded and assembled in the browser at runtime, each deployed independently. Module Federation is a runtime composition system.

**ModuleFederationPlugin** — The Webpack 5 plugin (also available in analogous form for Rspack and Vite) that enables Module Federation. Accepts `name`, `filename`, `exposes`, `remotes`, and `shared` configuration.

---

## Going Deeper

**Read:**
- The Webpack 5 Module Federation documentation section on `shared` configuration — particularly the full set of flags beyond `singleton` and `requiredVersion`. The official docs list `strictVersion`, `eager`, `import`, and `version` as additional knobs on each shared entry.
- The Module Federation 2.0 documentation on the MF2 runtime's share scope initialization sequence — understanding the ordering of `init_sharing` and `share_scopes` wiring helps when debugging share scope registration issues.

**Practice:**
- Build a minimal reproduction: two separate Webpack apps (no framework scaffolding, just two HTML pages and two webpack configs), one host and one remote, both using a simple counter hook. Confirm the `Invalid hook call` break without sharing, then fix it. Keep this reproduction; it is a valuable debugging tool for the rest of the ladder.
- Add a React context provider in the host, a consumer in the remote, and verify that context values flow correctly once React is a singleton. Then deliberately break it again by temporarily removing `singleton: true` and observe the console warning that appears on a version mismatch.
- Audit a real project's `shared` config (or a tutorial's example config) and categorize each dep: must be singleton, safe to share without singleton, or should not be shared at all.

**Bridge to Rung 4 — Eager vs. lazy sharing and version resolution:**

Rung 3 answers "which deps need singleton treatment and why." Rung 4 answers a tightly related question: when does the share scope get populated, and what happens when versions do not align neatly?

The key concept you will encounter immediately is the **bootstrap split** (also called the async boundary or `import('./bootstrap')` pattern). Because Module Federation share scope initialization is asynchronous — containers need to register their offerings before consumers resolve — your application's entry point cannot synchronously `import` from a shared module. If it does, the module resolves before the share scope is populated, and you get your own bundled copy regardless of what is in the scope. The fix is a thin synchronous entry point that does nothing but `import('./bootstrap')`, deferring all real code to a dynamically imported chunk that runs after initialization.

Rung 4 also covers `eager: true`, which is the opt-in flag that says "I want to load this shared dep synchronously in the initial chunk rather than lazily." Eager sharing is the right choice for a remote that acts as its own standalone application and needs its framework runtime available immediately — but it comes with the tradeoff of a larger initial bundle. You will learn exactly when eager makes sense and when lazy is preferred, and you will understand how `strictVersion` turns a version-mismatch warning into a hard failure — useful for enforcing contracts in organizations where accidental version drift would cause silent bugs.
