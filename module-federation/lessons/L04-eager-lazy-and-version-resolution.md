# L04: Eager vs Lazy Sharing and Version Resolution

> **The negotiation no one told you about**: every shared dependency has a loading mode and a tolerance for version disagreement — get either wrong and you'll ship silent double-copies, hard crashes, or a bloated initial bundle.

**Tier:** Novice  ·  **Lesson handle:** One shared dependency configured three ways — lazy, eager, and strict-version — with the loading and failure behavior of each written down, including what the `import('./bootstrap')` split solves.

---

## Intuition

Imagine you're a contractor sent to a job site. You need a particular power drill — a shared, specialized tool that only one person should use at a time (otherwise the two copies interfere with each other, which is exactly what two copies of React do).

There are two ways this can work.

**Lazy sharing** is the on-demand delivery model. You leave for the site with a light backpack. At the moment you actually need the drill, you radio the warehouse and they drive it over. Light to carry, minimal weight up front — but there is an unavoidable gap between when you arrive and when you can start drilling. You cannot use the drill the instant you walk through the door, because it hasn't arrived yet. If someone asks you to drill a hole the second you step on site, you're stuck.

**Eager sharing** is the carry-it-yourself model. You load the drill into your backpack before you leave home. The moment you arrive, it's in your hands. But your backpack is heavier, you got slower on the way over, and if every contractor on every site did this, the roads would be clogged with trucks carrying identical drills.

Now imagine the warehouse has a catalogue entry that says "drill model 4.x". You show up with model 4.2. Another contractor shows up with model 4.8. Are those compatible? Who decides? What happens if someone shows up with model 3.9 and refuses to negotiate? That's version resolution — and it has three distinct outcomes, not two.

That's the entire lesson. Lazy vs eager is about when the tool arrives. Version negotiation is about what happens when multiple copies of different versions show up and the system has to decide which one to use.

---

## What's Actually Happening

### Shared dependencies and the share scope

When the `ModuleFederationPlugin` (or its equivalent in Rspack, Vite plugin, or Module Federation 2.0) processes a dependency listed in `shared`, it does something specific at runtime: it registers that dependency in a **share scope** — a runtime namespace (the default is called `"default"`) that acts as a negotiation table. Every container — host and remote alike — that loads into the same page reaches into this shared table and either contributes a version or consumes an existing one.

The goal is to end up with exactly one live copy of each singleton dependency. Without this mechanism, the host bundles React and so does every remote, and you end up with React version A running in the host, React version B running in Remote 1, and React version C running in Remote 2 — each with its own internal dispatcher, its own hook state, its own context tree. The `Invalid hook call` error you've probably encountered is the most common symptom of this: a component rendered in a remote tries to call `useState`, but the React instance it's calling is not the same one the host's renderer is using, and the hooks invariant fires.

The share scope solves this. But the share scope has to be initialized before any module tries to use it. That initialization is asynchronous. And that's where the loading mode matters.

### Lazy sharing: the default, and why it forces the async boundary

By default, every entry in `shared` is **lazy**. That means the shared dependency is not pulled into the initial chunk of the container. Instead, it lives behind an async boundary — it will be fetched (or found already available in the share scope) at the moment a consuming module is first imported.

This keeps initial chunks small. If your remote exposes a single widget and the host imports it dynamically, neither side needs to ship React in its critical path — the share scope negotiates and resolves React lazily as part of that dynamic import.

The cost is that you cannot synchronously import anything that depends on a lazily-shared module from the application's synchronous entry point. This is the single most common federation gotcha, and it trips up nearly everyone the first time.

Here is what goes wrong. You write `index.js` like this:

```js
// index.js — BROKEN with lazy sharing
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

ReactDOM.createRoot(document.getElementById('root')).render(<App />);
```

When Webpack processes this, it sees `import React from 'react'` as a synchronous import at the top level of the entry. But React is in `shared`. The share scope hasn't been initialized yet — that initialization is asynchronous. Webpack can't resolve the synchronous import against an uninitiated share scope. The result is either a build-time error, a runtime crash, or — worst of all — Webpack silently falls back to a local copy of React and the singleton is broken without any warning.

### The bootstrap split: what it buys and why it works

The fix is the **bootstrap split**. You create two files:

```js
// index.js — the real entry point
import('./bootstrap');
```

```js
// bootstrap.js — holds all the real top-level code
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

ReactDOM.createRoot(document.getElementById('root')).render(<App />);
```

`index.js` contains exactly one line: a dynamic import of `bootstrap.js`. That single `import()` call is enough to create an async boundary. Before that dynamic import resolves, Webpack (or Rspack, or the MF2 runtime) has time to initialize the share scope — to run `__webpack_init_sharing__`, populate `__webpack_share_scopes__`, and negotiate versions with any already-loaded containers. By the time `bootstrap.js` runs and hits `import React from 'react'`, the share scope is ready and the negotiation has already happened. React resolves to the singleton in the share scope instead of a local copy.

What the split buys is an async initialization window. It is not a workaround or a hack — it is the correct, intended pattern for any application using lazy sharing. The cost is negligible (one extra network round-trip of near-zero size for `index.js`). The benefit is that every shared singleton works correctly.

You will see this pattern in virtually every Module Federation example codebase. Now you know why it's there.

### Eager sharing: synchronous availability at a size cost

Sometimes the bootstrap split is inconvenient or genuinely impossible. Some frameworks have entry points that cannot easily be split. Some integrations require that shared code run before any async boundary can be established. For those cases, you can mark a dependency as **eager**.

```js
// webpack.config.js (conceptual shape)
shared: {
  react: { singleton: true, eager: true },
  'react-dom': { singleton: true, eager: true },
}
```

With `eager: true`, the shared dependency is pulled directly into the initial synchronous chunk of the container. No async boundary needed. The module is available the instant the container's script is parsed and executed.

The cost is real:

**Initial bundle size increases.** Every eager-shared dependency adds its weight to the initial download. React and ReactDOM together are not small. If you mark them eager in both host and remote, you've potentially doubled the amount of React-sized bytes that need to be parsed on first load.

**Loss of async-init safety.** With lazy sharing, the async boundary is a forcing function that ensures the share scope is initialized before any shared module runs. With eager sharing, you're bypassing that forcing function. The negotiation still happens — but it happens differently, as part of the synchronous module graph resolution. If something goes wrong with that negotiation, the failure mode can be harder to diagnose.

**Eager everywhere is almost always wrong.** A common beginner mistake is to mark every shared dependency as eager to make federation "just work" without understanding the bootstrap split. This trades a clear initialization contract for a bloated bundle and a more opaque failure surface. Use eager sharing deliberately, for specific dependencies where synchronous availability is genuinely required and where you understand the size tradeoff.

A reasonable rule of thumb: if the bootstrap split is feasible, use lazy. If a specific dependency absolutely must be synchronously available before the first async boundary — a global polyfill, a platform detection utility, a crash-reporting SDK — use eager for that specific dependency only.

### Version negotiation: three outcomes, not two

When the share scope is populated, every registered copy of a shared dependency declares its version and its requirements. The negotiation algorithm resolves these declarations to decide which copy to use. There are three meaningfully different outcomes.

**Outcome 1: Compatible ranges — the happy path.**
Remote A loads and says "I have React 18.2, and I require ^18.0.0." The host says "I have React 18.3, and I require ^18.0.0." Both ranges are compatible. The negotiation picks one (typically the higher version that satisfies all stated ranges) and registers it as the singleton. Every consumer gets the same instance. Nothing in the console, nothing in the network tab, everything works. This is the outcome you're designing toward.

**Outcome 2: Incompatible ranges, non-strict singleton — the silent danger.**
Remote A requires `^18.0.0`. Remote B requires `^17.0.0`. These ranges do not overlap. Without strict version enforcement, the federation runtime's default behavior is to fall back: it cannot negotiate a single shared instance, so it allows the incompatible consumer to load its own copy of the dependency instead. You get two copies of React in the page. The share scope has one React 18 instance (from the host), and Remote B is quietly running its own React 17. A console warning may appear — but it's easy to miss, especially in production where console output is suppressed.

This is the silent-double-copy hazard. It is worse than having no federation at all, because the behavior is inconsistent: components from Remote A share state with the host, but components from Remote B do not. Hooks from Remote B will fail if they try to interact with a context created in the host. The symptom is intermittent, environment-specific bugs that are extremely difficult to trace.

**Outcome 3: Incompatible ranges, strictVersion set — the loud, fast failure.**
When you set `strictVersion: true` for a dependency, you're telling the federation runtime: "If my version requirement cannot be satisfied, do not fall back to a second copy — throw a hard error instead." The container that cannot satisfy its requirement will fail loudly at the point of import, rather than silently loading a duplicate.

```js
// conceptual shape
shared: {
  react: {
    singleton: true,
    strictVersion: true,
    requiredVersion: '^18.0.0',
  },
}
```

This turns a silent, hard-to-diagnose bug into an immediate, attributable failure. For dependencies like React — where two copies produce broken behavior, but the breakage may only surface in specific user flows — a loud failure at load time is far preferable to a silent one that causes a `Invalid hook call` in production on the second Tuesday of every month.

The tradeoff is that `strictVersion` can take the whole page down. If a version mismatch occurs and `strictVersion` is set, the remote that can't satisfy the requirement fails its module initialization. If that remote's content is critical — or if there's no error boundary containing the failure — the user sees a broken page instead of a slightly degraded one. This is the right tradeoff for React. It is not always the right tradeoff for a logging utility or a date formatting library.

```mermaid
flowchart TD
    A["Consumer requires a version range<br/>(requiredVersion)"] --> B{"Compatible version<br/>already in share scope?"}
    B -->|Yes| C["Use the shared singleton<br/>(happy path, no warning)"]
    B -->|No| D{"strictVersion set?"}
    D -->|No| E["Silent fallback: consumer loads<br/>its own copy, console warning only"]
    D -->|Yes| F["Hard runtime error at import —<br/>fails loud, no duplicate loaded"]
```
*Version negotiation has three outcomes, not two — only `strictVersion` turns a silent double-copy into an attributable failure.*

### requiredVersion: what it is and what it isn't

`requiredVersion` is a **semver-style range that a consumer declares it needs from the share scope**. It is not the version of the dependency in your lockfile — that's automatically inferred from `package.json` and used as the "offered" version. `requiredVersion` is the acceptance range: "I will accept any version from the share scope that falls within this range."

The most important thing to understand conceptually: `requiredVersion` is checked at runtime, against whatever the share scope already contains. If the scope already has a version that satisfies your requirement, you get that version. If not, the fallback behavior depends on whether `singleton` and `strictVersion` are set.

Setting `requiredVersion` to a range that's broader than you need is permissive — it reduces the chance of a negotiation failure but increases the chance of running against a version that differs from what you tested against. Setting it narrower is safer for correctness but raises the probability of a negotiation failure triggering the fallback or the hard error. The correct calibration depends on how sensitive the dependency is to minor version differences.

A common mistake is to omit `requiredVersion` entirely and assume the bundler-inferred version handles everything. For non-singleton utilities this is often fine. For stateful singletons like React, explicitly declaring your requirement makes the contract visible and auditable — a future developer can read the config and understand what version range the team considers safe.

### Choosing strictness deliberately

The practical heuristic is: **strict protects fragile singletons; lenient keeps non-critical utilities from crashing the page**.

React, React-DOM, any global store library, any styling runtime that uses a singleton (like a CSS-in-JS library that maintains a style sheet registry) — these should generally be `strictVersion: true`. The consequences of running two copies are severe and often invisible until they blow up at the worst moment.

A date formatting library, a small utility for array manipulation, a non-stateful helper — these don't need strict version enforcement. If two different versions end up in the page simultaneously, the worst case is some inconsistency in output format, not a broken UI.

The mental model: ask "what happens if two copies of this library are running simultaneously in the same page?" If the answer is "catastrophic invisible breakage," use `strictVersion`. If the answer is "mild inconsistency," stay lenient.

---

## The Workflow (copy this)

Follow these steps to see the three modes in action. You don't need a production setup — a minimal two-container (host + remote) scaffold is sufficient.

**Step 1: Start with lazy sharing, default config.**

In both host and remote, add the shared dependency to the `shared` config without any extra flags:

```js
// In both host and remote webpack/rspack config
shared: {
  react: { singleton: true },
  'react-dom': { singleton: true },
}
```

Try to import and use React synchronously from your entry file (without the bootstrap split). Observe the failure — either a build error, a runtime crash, or a silent double-copy warning in the console. Note the exact error message and which file triggered it.

**Step 2: Apply the bootstrap split.**

In both host and remote, create the two-file structure:

```
src/
  index.js        ← one line only: import('./bootstrap')
  bootstrap.js    ← all the real entry code that was in index.js
```

Rebuild and load. Observe that the synchronous-import error is gone. Open the network tab and notice that `index.js` (or its compiled output) is tiny — it's just the dynamic import — and `bootstrap.js` loads immediately after as a separate chunk. The share scope initialization happens in the gap between them.

**Step 3: Switch one dependency to eager.**

Change the host's config:

```js
shared: {
  react: { singleton: true, eager: true },
  'react-dom': { singleton: true, eager: true },
}
```

Rebuild the host only. Open the network tab and compare the size of the host's initial chunk before and after. Observe that you can now synchronously import React in `index.js` without the bootstrap split. Remove the split from the host and verify it still works. Then think about whether you'd want to do this in production — is the size cost worth the convenience?

**Step 4: Force a version mismatch, without strictVersion.**

Temporarily change the `requiredVersion` on the remote to require a different range than what the host provides (a range that doesn't overlap). For example, if the host has React 18, require `^17.0.0` in the remote's shared config. Rebuild. Load the page. Look at the browser console. You should see a warning about version mismatch and a fallback to a local copy. Note that the page may still appear to work — this is the dangerous silence.

**Step 5: Add strictVersion and observe the hard failure.**

Add `strictVersion: true` to the remote's config alongside the mismatched `requiredVersion`. Rebuild. Load the page. Observe that the remote now fails loudly — an error is thrown instead of a silent fallback. Note that the failure is immediate and attributable: you know exactly which container failed, and why.

**Step 6: Restore compatible versions.**

Put the versions back to compatible ranges. Observe that with `strictVersion: true` and compatible ranges, everything works exactly as it did in Step 2 — but now any future version drift will surface loudly rather than silently.

---

## Produce the Artifact

Write down the following table (copy it into your notes or a project doc) and fill in the behavior column from your own observations in the workflow above. The last column is the critical one — make sure you've actually witnessed each failure mode, not just read about it.

```
| Mode                         | Loading behavior                          | Failure behavior on version mismatch             |
|------------------------------|-------------------------------------------|--------------------------------------------------|
| Lazy (default)               | Dep lives behind async boundary; not in   | Without strictVersion: silent fallback to second |
|                              | initial chunk; resolved when first async  | copy, console warning only. With strictVersion:  |
|                              | import fires. Requires bootstrap split    | hard runtime error at the point of import.       |
|                              | for safe synchronous-looking code.        |                                                  |
| Eager                        | Dep pulled into initial synchronous       | Same negotiation logic as lazy; mismatch         |
|                              | chunk. No async boundary needed.          | behavior controlled by strictVersion flag.       |
|                              | Synchronous import from entry works.      | Eager does not change negotiation outcomes —     |
|                              | Initial bundle is larger.                 | only changes when the dep is available.          |
| Strict-version (lazy + strict| Lazy loading behavior (async boundary,    | Hard runtime error — no silent fallback.         |
| or eager + strict)           | bootstrap split required if lazy).        | Container that can't satisfy requiredVersion     |
|                              |                                           | throws immediately. Page fails fast and loud     |
|                              |                                           | rather than silently shipping two copies.        |
```

And the bootstrap split snippet you should be able to reproduce from memory:

```js
// src/index.js  — the ONLY content is this one line
import('./bootstrap');

// src/bootstrap.js  — the real entry code lives here
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

**Why the split works, in one sentence:** the `import()` call in `index.js` creates an async boundary that gives the federation runtime time to run `__webpack_init_sharing__` and populate the share scope before any code in `bootstrap.js` tries to resolve a shared module.

---

## Pitfalls

**Pitfall 1: Synchronous import of a lazy-shared module from the entry**

This is the single most common federation mistake and it surfaces in multiple forms: a blank page with no error, an `Invalid hook call`, or a cryptic Webpack chunk error. The tell is that everything works in isolation but breaks when the host loads the remote. The fix is the bootstrap split — one line in `index.js`, everything else in `bootstrap.js`. If you ever find yourself wondering why federation "doesn't work" and you haven't applied the bootstrap split, check this first.

**Pitfall 2: Going eager everywhere to avoid the bootstrap split**

The tell is a shared config where every dependency is `eager: true`, usually added one by one as errors appeared during initial setup. The initial bundle is noticeably heavier than it should be, and the async loading benefits of federation are partially negated. The fix is to apply the bootstrap split correctly and revert to lazy sharing for all dependencies that don't genuinely require synchronous availability. Eager sharing should be a deliberate, narrow exception — not a default.

**Pitfall 3: Leaving everything non-strict and shipping silent double-copies**

The tell is a console warning during development that says something like "Shared module is not available for eager consumption" or a version mismatch warning — and it gets ignored because the page "mostly works." In production (where console output is often suppressed or unmonitored), the silent double-copy runs indefinitely. Two copies of React produce `Invalid hook call` in specific user flows that depend on context crossing the host/remote boundary. The fix is to add `strictVersion: true` to all stateful singleton dependencies so that version drift surfaces as a loud failure during integration testing rather than a silent one in production.

**Pitfall 4: Assuming strictVersion is always the right choice**

The tell is that a non-critical shared utility (a date library, a string helper, a logging adapter) has `strictVersion: true`, and a routine upgrade of that utility in one remote causes the entire page to fail to load for users who got a slightly different version from cache. The blast radius of `strictVersion` on a non-singleton utility is disproportionate: the failure is loud but the underlying incompatibility is benign. The fix is to reserve `strictVersion` for dependencies where two copies running simultaneously would produce broken, not just inconsistent, behavior. For everything else, rely on compatible version ranges and accept the possibility of minor version drift.

**Pitfall 5: Confusing requiredVersion with the version actually bundled**

The tell is a developer who sets `requiredVersion: '^18.0.0'` but doesn't realize their `package.json` has `"react": "17.0.2"` — the version they're offering to the share scope is still 17, regardless of what range they claim to accept. Negotiation works on offered versions (what's in your bundle) and required versions (what range you'll accept from the scope) independently. Setting a generous `requiredVersion` does not upgrade your bundled copy. The fix is to ensure `package.json` versions, lockfile resolutions, and `requiredVersion` entries are reviewed together as a set whenever a shared dependency is updated.

**Pitfall 6: Forgetting the bootstrap split in the remote as well as the host**

The tell is that the host has the bootstrap split correctly applied, but the remote's entry file still does direct synchronous imports of shared dependencies. The remote builds fine and loads in isolation, but when the host loads the remote's container, the share scope initialization race condition fires in the remote's context and the singleton breaks. The fix is to apply the bootstrap split in every application container (host and remote alike) that uses lazy shared dependencies in its entry — not just the host.

---

## Terms Used

**async boundary** — A point in the module graph where execution must pause to wait for a dynamic `import()` to resolve. The share scope initialization runs before the dynamically imported module executes, making this the safe zone for federation setup.

**bootstrap split** — The pattern of putting a single `import('./bootstrap')` in `index.js` and moving all real entry code to `bootstrap.js`, creating an async boundary that allows the share scope to initialize before any shared modules are consumed.

**eager sharing** — A sharing mode where a dependency is pulled into the initial synchronous chunk of a container, making it available without an async boundary at the cost of a larger initial download.

**lazy sharing** — The default sharing mode where a dependency lives behind an async boundary and is fetched (or resolved from the share scope) only when a consuming module is first imported. Keeps initial chunks small.

**requiredVersion** — A semver-style range declared by a consumer in the shared config, expressing what version range from the share scope it will accept. Distinct from the version actually bundled (the offered version), which is inferred from `package.json`.

**share scope** — A runtime namespace (default: `"default"`) that acts as a negotiation table for shared dependencies. Every container contributes its offered versions and reads from the scope to find existing singletons.

**singleton** — A shared dependency configuration flag (`singleton: true`) that tells the federation runtime only one copy of this dependency should exist in the share scope, regardless of how many containers offer versions.

**strictVersion** — A shared dependency configuration flag that causes a hard runtime error when a container's `requiredVersion` cannot be satisfied by what's in the share scope, instead of silently falling back to a local copy.

**version negotiation** — The runtime process by which the share scope resolves multiple offered versions of a shared dependency to a single instance (or decides that a compatible single instance is not possible).

**`__webpack_init_sharing__`** — The Webpack-generated runtime function that initializes the share scope. It runs during the async initialization window created by the bootstrap split or by an explicit async boundary.

**`__webpack_share_scopes__`** — The Webpack-generated runtime object that holds the populated share scope. Once `__webpack_init_sharing__` has run, this contains the negotiated singleton instances available for consumption.

**Invalid hook call** — The React error thrown when a component calls a hook but the React instance it's calling is different from the one the renderer is using. The most common symptom of two copies of React running simultaneously, which lazy sharing with `singleton: true` is specifically designed to prevent.

**initial chunk** — The bundle that loads synchronously on page load. Eager-shared dependencies are added to this chunk; lazy-shared dependencies are not.

**semver range** — A version specification using semantic versioning syntax (e.g., `^18.0.0` means "18.x.x where x >= 0") used to express compatibility between a dependency's offered version and a consumer's required version.

---

## Going Deeper

### Read

- The Module Federation documentation sections on `shared` configuration cover the available flags (`singleton`, `eager`, `requiredVersion`, `strictVersion`, `shareKey`, `shareScope`) with their exact semantics. Read these after working through this lesson so the flags map to the mental models you've built here.
- The Webpack 5 Module Federation RFC and the original Zack Jackson writeups explain the design intent behind the share scope model. Understanding the "why" makes the configuration choices obvious rather than arbitrary.
- For Module Federation 2.0 (MF2), the `@module-federation/enhanced` and `@module-federation/runtime` packages have their own documentation on how the share scope and runtime plugin system extend the base model. The vocabulary is consistent with what you've learned here.

### Practice

- Build the three-mode comparison from the workflow yourself. Don't just read the table — produce the observations. The moment you watch the console warning appear for a mismatched non-strict singleton, and then watch it turn into a hard error when you add `strictVersion`, those outcomes become permanently anchored.
- Try removing the bootstrap split from a working federation setup. Watch it break. Put it back. The visceral experience of the breakage is more memorable than any description of it.
- Review a real open-source Module Federation example repository (several exist in the official Webpack and MF2 GitHub organizations) and find every shared dependency config. For each one, ask: why is this lazy or eager? Why is this strict or lenient? Does the choice match the heuristics in this lesson?

### Bridge to Rung 5

Everything in this lesson assumes the remote URL is known at build time — it's hardcoded into the host's `remotes` config when Webpack runs. That's a static remote. In a real multi-team, multi-environment organization, you often don't know the remote's URL when the host is built. The URL depends on which environment you're deploying to, which version of the remote is currently live, or which feature flag a user has enabled.

Rung 5 — Dynamic Remotes — covers how to resolve remote URLs at runtime rather than build time. You'll use the MF2 `loadRemote` API, or wire up the lower-level `__webpack_init_sharing__` / `__webpack_share_scopes__` initialization manually, to load a remote whose URL comes from a runtime config, an API call, or an environment variable. The share scope concepts from this lesson carry forward unchanged: you still need the share scope initialized before you consume shared modules from a dynamic remote, and all the version negotiation rules still apply. The new challenge is that you must also initialize the remote container itself before you can import from it — and the order of operations matters.
