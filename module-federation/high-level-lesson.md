# Module Federation — Runtime-Composed Frontends: A Standalone Mini-Course

Module Federation (MF) looks like a bundler feature and behaves like a distributed system. The demo — one app rendering a component from another app with no rebuild required — is genuinely magical and genuinely misleading, because everything that makes it hard is invisible until production: the shared React that must be exactly one copy, the remote that's mid-deploy when your host fetches it, the version that silently drifted after another team's Tuesday upgrade.

This lesson climbs from "I can wire two apps together" to "I can lead the decision of whether to wire them at all." Early levels build the mechanical model. Middle levels make it survive the network. Top levels give you the judgment to know when the whole approach is the wrong tool. By the end you will be able to: explain and diagram the runtime loading model; configure exposes/remotes/shared correctly; reason precisely about singleton sharing and version negotiation; load remotes dynamically at runtime; build resilient loading/error UX; catalog and mitigate the distributed-systems failure modes unique to federation; type and instrument the boundary; design deployment topology including SSR; and — the master skill — decide whether federation is worth adopting at all, and know when to unwind it.

We stay concrete to real tooling: Webpack 5's `ModuleFederationPlugin`, the Vite plugin, Rspack, and the Module Federation 2.0 (MF2) runtime/manifest. Where the source material hedges ("verify current docs," API names still evolving), that hedge is preserved here rather than invented away.

## How to use this lesson

Read it top to bottom once for the map, then use it as a voice-conversation anchor — ask "explain rung 3 again," "quiz me on rung 7's failure modes," or "help me write the rung 10 dossier for my own team." Each level ends with a "Prove it" — the hands-on artifact that would demonstrate real command of that level, useful as a discussion or self-test prompt.

## The 10-Level Map

| Level | Tier | Capability |
|---|---|---|
| 1 | Beginner | Explain the host/remote/share-scope model and the request sequence; know MF is runtime code loading, not iframes or npm |
| 2 | Beginner | Configure `name`/`exposes`/`remotes`, wire a cross-boundary import behind an async boundary |
| 3 | Novice | Diagnose and fix the duplicate-React singleton problem with `shared`/`singleton` |
| 4 | Novice | Choose eager vs. lazy sharing and reason about the three version-negotiation outcomes |
| 5 | Intermediate | Load remotes dynamically at runtime from config/API instead of build-time constants |
| 6 | Intermediate | Design loading states, fallbacks, and error boundaries around every federated import |
| 7 | Advanced | Catalog distributed-system failure modes (down remote, breaking contract, version drift, stale entry, CORS, vanished chunk) with tell/blast-radius/mitigation |
| 8 | Advanced | Set up type sharing and error attribution so the boundary is typed and debuggable |
| 9 | Expert | Design deployment topology, independent-deploy/rollback flow, and SSR with dual share scopes |
| 10 | Master | Judge when federation is (not) worth it; compare alternatives; set adopt/unwind triggers and governance |

---

## Level 1 — [Beginner] The Host and Remote Model

**Capability:** Explain in plain English that MF lets one independently built and deployed app (a *remote*) hand running code to another app (a *host*) over the network at runtime, without the host rebuilding — and draw the request sequence.

**Concept cluster:** host, remote, container, share scope, remoteEntry, async boundary, runtime vs. build-time composition, "no isolation boundary," the four tools (Webpack 5, Rspack, Vite plugin, MF2).

**Teaching**

Three roles, learned once, used everywhere. The **host** owns the HTML document and the browser tab; it doesn't know at build time what version of a remote it will get, only a URL and a module name. The **remote** exposes modules and has its own build/deploy pipeline; it doesn't know who consumes it, it just publishes. The **share scope** is the runtime registry (default name `"default"`) where both sides register available versions of shared dependencies (like React) and negotiate before either initializes its own copy — this is what prevents two React instances from existing simultaneously. A fourth actor, the **container**, is the live in-memory object that a fetched `remoteEntry` file instantiates; the host calls `init` and `get` on it.

The **remoteEntry** is a small manifest-and-bootstrap file — think a shipping manifest on a warehouse door, not the warehouse's contents. It declares the remote's name, what it exposes, and what shared deps it wants. This two-phase structure (manifest first, chunks on demand) is why federation is bandwidth-efficient: a host consuming ten remotes pays for ten small manifests up front, and only pays for actual module code when a specific exposed module is requested.

The request sequence: (1) host loads and runs its own code; (2) it hits an **async boundary** — a lazy import or federation call — because federated code cannot be present in the current bundle; (3) it fetches the remote's `remoteEntry`, which registers the container; (4) it initializes the share scope and calls the container's `init`, passing the scope, so both sides negotiate shared deps *before* either loads a duplicate; (5) it asks the container's `get` for a specific exposed key, fetching that module's chunk(s) if not already loaded; (6) the module executes **inside the host's realm** — same `window`, same DOM, same globals, same shared singletons.

That last point is the single most important idea in the whole ladder: **there is no isolation boundary**. Unlike an iframe (a genuinely separate JS realm reachable only via `postMessage`) and unlike an npm package (code baked in at build time, frozen until you rebuild), a federated remote runs live, uninstrumented, in your page. This is the entire source of federation's power — remote components can consume the host's context providers, global store, and router as if compiled in — and the entire source of every hazard from rung 3 onward. A remote writing to a global the host depends on, two copies of React silently coexisting, a breaking API change landing invisibly at 2 AM — none of that is possible in a monolith and all of it is possible here.

Build-time vs. runtime is the crux: an npm dependency's version is frozen the moment you build; a federated remote's code can change between page loads because the host artifact contains a URL, not the code. This is the microservice model applied to frontend code — and it means "tested yesterday" is not "will work tomorrow," because the thing you tested includes code you don't control.

Four tools share this vocabulary: **Webpack 5's `ModuleFederationPlugin`** is the reference implementation; **Rspack** offers a compatible, faster plugin; the community **Vite plugin** adapts the model to Vite's unbundled dev server and Rollup production build (with known dev-mode limitations); **MF2** extracts the runtime into a standalone package, adding first-class dynamic loading (`loadRemote`), a manifest format, and runtime plugins — covered at rung 9.

**Prove it:** Draw or type the labeled host→remoteEntry→container→exposed-module request sequence for one federated component, labeling host, remote, container, and share scope.

---

## Level 2 — [Beginner] Configuring exposes and remotes

**Capability:** Stand up a minimal host and remote using `name`/`exposes`/`remotes`, with a working cross-boundary import.

**Concept cluster:** `name`, `exposes` map, `remotes` map, import specifier, async boundary in practice (`React.lazy` + `Suspense`), tooling parity across bundlers, exposed-surface API design.

**Teaching**

On the remote side, `name` is the container's identity — the variable name it registers under, referenced in host import specifiers. Renaming it later breaks every host that references it. `exposes` maps a public key (e.g. `./Button`) to an internal file path — the public key is the API contract; the internal path is free to move as long as the key doesn't change. Building the remote code-splits every exposed module into independently fetchable chunks and emits the `remoteEntry`. On the host side, `remotes` maps a local alias to a string of the form `containerName@entryURL` (e.g. `buttonRemote: 'buttonRemote@http://localhost:3001/remoteEntry.js'`). The bundler recognizes any import whose specifier starts with a registered alias and defers it to runtime resolution instead of bundling it.

Because the module is a network fetch away, it cannot be imported synchronously — the async boundary is mandatory. The canonical React pattern:
```js
const RemoteButton = React.lazy(() => import('buttonRemote/Button'));
// wrapped in <Suspense fallback={...}>
```
Note the exposed key's leading `./` is dropped in the import specifier: `'./Button'` in `exposes` becomes `import('buttonRemote/Button')`.

Tooling parity: the vocabulary (`name`, `exposes`, `remotes`, `shared`) is identical across Webpack 5 (reference impl), Rspack (compatible, faster), the Vite plugin (adapted to Vite's model, some HMR/edge-case limitations), and MF2 (adds a runtime layer on top). Learn the model once; look up exact syntax per tool.

What you expose is an architecture decision, not a config detail — every `exposes` key is a public API contract. Too granular (every icon, every helper) creates a chatty, tightly-coupled surface that ripples with every internal refactor. Too coarse (one giant barrel export) forces consumers to take bundle weight they don't need and breaks tree-shaking. The practical middle ground is exposing at the feature/route level — a `./CheckoutPage`, a `./CartSummary` widget, a `./useCartCount` hook — with internals staying private. Treat it exactly like designing an npm package's public exports.

**Prove it:** A minimal host and remote where the host renders a component the remote exposes, with `name`, `exposes`, `remotes` configured and the cross-boundary import working (verified in the Network tab: remoteEntry fetch, then chunk fetch, then render).

---

## Level 3 — [Novice] The shared-dependency singleton problem

**Capability:** Explain why two federated apps bundling their own React breaks hooks and context, and fix it with `shared`/`singleton: true`.

**Concept cluster:** dispatcher, `shared`, `singleton`, `requiredVersion`, version negotiation (introduced), which deps must be singletons vs. which can safely duplicate, `shared` without `singleton` as a false-security trap.

**Teaching**

React keeps a module-level internal variable — the **dispatcher** — that tracks which component is rendering, hook call order, and current context values. There's supposed to be exactly one, because hooks' correctness guarantee assumes one authoritative registry. Without any sharing config, each container (host, each remote) has its own private module registry, so each bundles its own copy of React — same version even, but two separate in-memory instances, two separate dispatchers. When a remote component calls a hook, it reaches into *its* React's dispatcher; if the render was initiated by the host's reconciler using the host's dispatcher, React detects the mismatch and throws `Invalid hook call`. A subtler failure hits libraries doing `instanceof` or identity checks across the boundary — those always fail with two module instances, producing quiet bugs like context always returning its default value.

The **share scope** is the fix: a runtime registry where every container, on load, registers its available shared-dependency versions; consumers resolve against what's there instead of bundling their own. `shared: { react: { singleton: true, requiredVersion: '^18.0.0' } }` in *both* host and remote configs makes two promises: (1) if a version is already in scope, use it — no fallback to a local copy even on mismatch; (2) on mismatch, warn (or hard-fail with `strictVersion`, rung 4) rather than silently loading a duplicate. Without `singleton: true`, the default behavior on a failed negotiation is exactly the dangerous path — falling back to your own bundled copy, silently recreating the two-instance problem even though `shared` was configured.

The decision criterion for what needs `singleton: true`: **does this module hold global mutable state that must be consistent across all code using it?** Must-be-singletons: React, react-dom (always paired — a mismatched React/react-dom pairing produces reconciler-internals-flavored errors), routers (history singleton), global stores (Redux/Zustand/Jotai — the store object itself is the singleton), CSS-in-JS styling runtimes (style registry). Safe to duplicate: stateless utilities (`lodash`, `date-fns`), polyfills, side-effect-free small libraries — sharing them without singleton is a bandwidth optimization only, and over-sharing everything creates unnecessary version-coupling between teams.

**Prove it:** Take a host+remote that throws `Invalid hook call`, add a correct singleton `shared` config for the framework runtime in both configs, and write down — in your own words — why the duplicate broke things and why the singleton fixed it.

---

## Level 4 — [Novice] Eager vs. lazy sharing and version resolution

**Capability:** Configure one shared dependency three ways (lazy, eager, strict-version) and articulate the loading and failure behavior of each.

**Concept cluster:** lazy sharing (default), eager sharing, bootstrap split (`import('./bootstrap')`), the three version-negotiation outcomes, `requiredVersion` vs. bundled version, `strictVersion`, calibrating strictness.

**Teaching**

**Lazy** is the default: a shared dependency lives behind the async boundary, fetched/resolved as part of the first dynamic import that needs it — keeps initial chunks small. The catch: you cannot synchronously `import` a lazily-shared module from your entry point, because the share scope isn't initialized yet; doing so either build-errors, runtime-crashes, or (worst case) silently falls back to a local copy, quietly breaking the singleton. The fix is the **bootstrap split**: `index.js` contains only `import('./bootstrap')`; all real entry code moves to `bootstrap.js`. That single dynamic import creates an async boundary giving `__webpack_init_sharing__` time to run and populate `__webpack_share_scopes__` before `bootstrap.js`'s synchronous `import React from 'react'` resolves against the now-ready scope. This pattern must be applied in *every* container (host and remotes) that uses lazy shared deps at its entry — forgetting it in the remote is a common miss.

**Eager** (`eager: true`) pulls the shared dep into the initial synchronous chunk — available instantly, no async boundary needed, but at real cost: bigger initial bundle (potentially doubling React-sized bytes if both host and remote go eager), and loss of the async-init forcing function that made negotiation safe. Reach for eager narrowly and deliberately — a genuinely un-splittable entry point, a crash-reporting SDK that must run first — never as a blanket "make federation just work" default.

Version negotiation has **three outcomes**, not two. (1) Compatible ranges — happy path: negotiation picks a version satisfying everyone, one singleton, silent success. (2) Incompatible ranges, non-strict singleton — the silent danger: negotiation can't find one version for everyone, so without `strictVersion` the unsatisfied consumer falls back to its own copy — you're back to two React instances, but only for the consumer(s) that lost negotiation, producing intermittent, hard-to-trace bugs (components from one remote share host state, components from another silently don't). (3) Incompatible ranges with `strictVersion: true` — the loud, fast failure: the unsatisfied container throws immediately at the point of import instead of silently duplicating. This turns a subtle production bug into an attributable, immediate one — the right tradeoff for React, not necessarily for a lenient utility whose worst-case duplication is mild inconsistency.

`requiredVersion` is the *acceptance range* a consumer declares ("I'll take any share-scope version in this range") — it is not automatically the bundled version, which is inferred from `package.json`/lockfile. Setting a generous `requiredVersion` does not upgrade what you actually bundled; these are reviewed together whenever a shared dep changes. Calibrate strictness: strict protects fragile singletons (React, stores, styling runtimes) where two copies mean catastrophic invisible breakage; lenient suits non-critical utilities where the worst case is mild inconsistency, not crash.

**Prove it:** Configure one shared dependency three ways — lazy, eager, strict-version — and write down the loading behavior and failure behavior of each, including what the bootstrap split solves.

---

## Level 5 — [Intermediate] Dynamic remotes loaded at runtime

**Capability:** Load a remote whose URL is resolved at runtime (config, environment, API) rather than baked into the build, using MF2's `loadRemote`/`registerRemotes` or the manual Webpack dance.

**Concept cluster:** static vs. dynamic remote, `loadRemote`/`registerRemotes` (MF2), the manual `__webpack_init_sharing__` → `container.init` → `container.get` sequence (MF1), the ordering hazard, what dynamic remotes unlock, URL-as-data responsibilities.

**Teaching**

A **static remote** bakes the URL into the host's build config — simple, but it means staging and production need separate builds, multi-tenant variants are inexpressible, and plugin-style extensibility is impossible (you can't know at build time which third-party URLs to include). A **dynamic remote** defers URL resolution to runtime: the host reads config/an API/a feature flag *after* the page has loaded, so one host artifact serves every environment.

Two approaches. **MF2's `loadRemote`/`registerRemotes`**: fetch runtime config, call `registerRemotes([{ name, entry }])` (can happen any time before the corresponding load — at startup, after auth, lazily on navigation), then `loadRemote('remoteName/exposedModule')`; the runtime handles share-scope initialization internally. This is the cleaner, recommended-for-new-projects path. **The manual Webpack (MF1) dance**: (1) inject a `<script>` tag for the remoteEntry and await its load, registering the container on `window[scope]`; (2) `await __webpack_init_sharing__('default')` to populate the host's offered shared modules; (3) `await container.init(__webpack_share_scopes__.default)` to complete negotiation; (4) `const factory = await container.get(exposedPath); return factory();`. This sequence is **strictly ordered** — skip or reorder a step and you get silent singleton violations (the classic symptom: `Invalid hook call` even though `node_modules` shows only one React) rather than an obvious error.

What this unlocks: one host binary serving multiple environments via a config fetch; per-tenant remote variants (premium vs. free feature sets resolved after login); plugin-style architectures where third parties publish their own remotes into a registry the platform reads at runtime; lazy-loading expensive remotes only when a user navigates to the section that needs them; feature-flag-driven remote versions (canary cohort gets v2, everyone else v1).

Making the URL data instead of a build-time constant creates new responsibilities you must own: **validate** the URL against an origin allowlist before injecting it as a script (an unvalidated URL from a compromised API response is a script-injection vector); **handle lookup failure** explicitly — a null/missing URL must produce a clear thrown error, not a silent `<script src="null">`; watch for the **registration/import race** — a component that mounts and calls `loadRemote` before an async config fetch has completed needs either a gate on render or a registration queue; and remember **CORS differs per environment** — working on `localhost` proves nothing about staging's CORS headers.

**Prove it:** Convert a statically-wired remote to a dynamic one whose URL comes from runtime config, correctly initializing the share scope before the load, and explicitly handle the "URL not resolvable" case (verify the fallback path fires, not a crash).

---

## Level 6 — [Intermediate] Loading states, fallbacks, and error boundaries

**Capability:** Treat every federated import as a network call that can be slow, fail, or succeed-but-broken, and design the UX (Suspense, error boundary, real fallback) around all three.

**Concept cluster:** the five-step anatomy of a federated import at runtime, why try/catch alone is insufficient, Suspense as the loading-state mechanism, error boundaries (what they catch and don't), boundary granularity, resetting a boundary for retry, the four failure layers, fallback craft.

**Teaching**

A federated import at runtime is really five sequential network-adjacent operations, each a distinct failure point: (1) resolve the remote's URL; (2) fetch the `remoteEntry` (cross-origin, can 404/timeout); (3) initialize the share scope and negotiate (can hard-fail with `strictVersion`); (4) fetch the actual module chunk (can 404 if a deploy rotated content-addressed filenames since the entry was fetched); (5) evaluate the module (can throw on a remote-side bug). Only after all five succeed do you have a working component — and every step happens *after* the host has already rendered, which is exactly why the async boundary exists.

`try/catch` around the dynamic import catches promise rejections, but a module that evaluates fine and then throws *during React's render* throws synchronously inside the render cycle — that propagates up the component tree, not through your catch block, and without a boundary reaches the root and unmounts the whole app. This is why **error boundaries are non-negotiable**, not optional defensive coding: they are the only mechanism catching render-time errors and containing them to a subtree. They catch errors in render, lifecycle methods, and constructors of descendants; they do **not** catch event-handler errors, async code outside the render cycle, or errors in the boundary component itself. `window.onerror`/`unhandledrejection` catch what escapes normal handling but cannot replace a crashed subtree with a fallback — use both, for different jobs (boundary for UX containment, global handler for alerting).

**Suspense** is the loading-state half: `React.lazy(() => import('remoteApp/Widget'))` throws a Promise while pending; the nearest `<Suspense fallback={...}>` renders the fallback and retries on resolution. Nest **error boundary outside, Suspense inside** — this ordering matters: an outer Suspense would let a later render-error also pass through Suspense's non-catching machinery before reaching the boundary, whereas outer-boundary/inner-Suspense correctly routes suspensions to the fallback and post-load errors to the boundary. Boundaries can be **reset** (change `key`, or a `resetErrorBoundary`/"Try again" button) so a recovered remote doesn't strand users on a stale fallback until a hard refresh.

Distinguish **four failure layers**, each meriting a different alert/owner: (1) remoteEntry fetch failed — remote unreachable, broadest impact; (2) chunk fetch failed (404) — usually stale-entry-vs-fresh-chunk deploy timing, an ops problem; (3) module threw on evaluation — a remote-side code bug; (4) version negotiation failed/degraded — a shared-dependency governance problem, and the hardest to detect because it may not throw at all, just misbehave. Lumping these into one "remote failed" bucket loses actionable routing signal.

Fallback craft is a UX/product decision, not just error handling: a blank div is the worst option (communicates nothing); "this section is temporarily unavailable" is the acceptable minimum; a cached previous version (via service worker or stable fallback bundle) is the ideal degraded-but-functional option; a feature flag hiding the region entirely suits known-unstable remotes, with the risk that "hidden" gets mistaken for "deleted" if unmonitored.

**Prove it:** Wrap a federated remote in a loading state plus an error boundary with a real fallback, and produce a table mapping each of the four failure layers to what the user sees and what gets alerted.

---

## Level 7 — [Advanced] Failure modes of a distributed system in the browser

**Capability:** Reason about federation as a distributed system with independently-deployed nodes over the public internet, and enumerate its failure catalog with tell/blast-radius/mitigation per mode.

**Concept cluster:** the six canonical failure modes (remote down, breaking contract, shared-version drift, stale-entry-vs-fresh-chunks, CORS, vanished hashed chunk), deploy skew as the steady state, local-dev blindness.

**Teaching**

The reframe: federation's nodes are independently deployable artifacts on different origins, on different teams' schedules, over the open, unreliable internet — every classic distributed-systems failure mode applies, it's just invisible in local dev where every remote is on the same version on the same machine.

**1. Remote down / remoteEntry 404.** Tell: remoteEntry request 4xx/5xx/timeout, followed by a chunk-load error or the error boundary catching it. Blast radius: everything needing that remote — could be one widget or the whole shell. Mitigation: error boundaries + fallbacks (rung 6) as baseline; synthetic monitoring/health checks pinging the remoteEntry URL like any API endpoint; optionally a cached fallback remoteEntry for critical remotes.

**2. Breaking contract change.** A remote renames a prop, changes a return shape, removes a method — its own CI passes, the host's code (unchanged) calls the old contract at runtime. Tell: either a hard JS error (caught by the boundary) or, worse, a **silent wrong render** — the UI displays but shows wrong/missing data, passing visual inspection. Blast radius scales with how widely that specific exposed module is used, not the whole remote. Mitigation: version the exposed surface (`./ButtonV2` alongside `./Button` during a migration window, exactly like a public npm package); add contract tests in host CI that assert the remote's actual interface shape; type sharing (rung 8) turns this into a compile-time check instead of a runtime surprise.

**3. Shared-version drift.** Team B bumps React from 18.2 to 18.3 (fine, minor) or 19 (breaking dispatcher internals) with a lenient `requiredVersion: "^18"`. Negotiation either resolves oddly or two dispatchers end up active. Tell: `Invalid hook call` for major drift; subtle behavioral differences (context not propagating, effect timing) for drift that didn't trigger a hard negotiation failure. Blast radius is proportional to how stateful the drifted dep is — React drift can break the whole page; a utility's drift might just miscalculate quietly. Mitigation: govern shared ranges as coordinated platform policy, not each team's independent call; be honest and specific in `requiredVersion` (don't use `"*"`); treat major-version bumps of framework runtimes as coordinated deploys.

**4. Stale remoteEntry vs. fresh chunks.** A CDN serves a cached old entry pointing at chunk filenames the newest deploy has already rotated away (content-addressed hashes changed). Tell: a *chunk* 404 (not the entry itself — the entry fetch succeeds). Mitigation, the clean principled fix: content-addressed chunks get long-lived immutable cache headers (`Cache-Control: public, max-age=31536000, immutable`) and are never deleted; the mutable remoteEntry gets short/no-cache headers (`no-cache` or `max-age=0, must-revalidate`) so it's always fresh. The invariant: an entry and the chunks it references must stay contemporaneous — keep old chunks around indefinitely (or at least past your cache TTL for the entry).

**5. CORS blocks the cross-origin fetch.** Every production remote fetch is cross-origin; if the remote server's `Access-Control-Allow-Origin` doesn't include the host's origin, the browser blocks the response before any JS can see it — **not catchable by application code**. Tell: an explicit CORS error in console, distinct from a network failure. Blast radius: complete — the remote is entirely unavailable. Mitigation: explicit origin allowlisting (not just wildcard for credentialed assets), validated in *every* environment (staging misconfiguration is the classic miss), applied to both the entry file and every chunk it references.

**6. Vanished hashed chunk on a non-immutable deploy.** A close sibling of #4 but with a different root cause: the deploy pipeline actively deletes/overwrites old chunk files (e.g., syncing to the same S3 prefix and pruning). An in-flight session that fetched the current entry seconds before the new deploy tries to load a chunk that's now gone. Tell: identical symptom to #4 (chunk 404) but the entry is fresh, not stale — diagnose by whether the 404'd filename matches the *current* entry's references. Mitigation: immutable deploys — never delete a build artifact until no client could plausibly still be referencing it (retain for at least the longest realistic session duration).

**The core insight:** all six require **deploy skew** — host and remote on different versions simultaneously — and deploy skew is not an edge case in multi-team independent deployment, it is the *steady state*. Local tests only ever cover the single point in that space where everything is current and identical. You must deliberately reproduce skew: build the host against a prior remote build, force a major shared-version mismatch, delete a chunk file, serve from a different unconfigured origin — and confirm graceful degradation, not just happy-path success.

**Prove it:** Produce a failure-mode catalog covering at least six modes, each with tell/blast-radius/mitigation, plus a written recipe for reproducing deploy skew locally (e.g., build remote v1 and v2, serve v1, break it, switch to v2 without updating the host, observe).

---

## Level 8 — [Advanced] Types, observability, and sourcemaps across the boundary

**Capability:** Make the boundary maintainable — distribute real TypeScript types for what a remote exposes, and ensure every federated error reports which remote, which version, and a readable stack.

**Concept cluster:** the type gap (`any` by default), two type-distribution strategies (npm package vs. MF2 automated `.d.ts` generation), types-as-contract discipline, the observability gap, sourcemaps across the boundary (public vs. private), error attribution/provenance, the operational standard.

**Teaching**

A federated import like `import('remoteName/Button')` is resolved at runtime; the bundler has no access to the remote's source at build time, so the import types as `any` unless you do something explicit. That means: prop changes are never checked (remove a required prop, host compiles clean, breaks in production); return-type drift goes undetected; autocomplete is gone. This is not cosmetic — it's the mechanism by which breaking contract changes (rung 7, failure mode 2) go undetected until runtime.

Two distribution strategies, not mutually exclusive. **Manual npm-package**: the remote team publishes a `.d.ts`-only package (e.g. `@company/remote-checkout-types`); the host adds a `declare module 'checkout/Button' { ... }` block (in a `.d.ts` the host's `tsconfig` includes) that imports the published types. Works with any bundler/MF version, but is manual — if the types package isn't republished when the remote changes, the host compiles clean against stale types with no warning. **MF2 automated type generation**: the remote emits `.d.ts` via a build-time plugin and the host-side plugin fetches them automatically, keeping sync automatic at the cost of tooling complexity; the exact plugin APIs are still evolving, so verify current docs rather than assuming a fixed shape. Many teams start manual and graduate to automated as remote count grows.

The core discipline: **the type crossing the boundary is the contract**, with the same versioning rigor as the runtime API. Removing a prop, making an optional prop required, narrowing a type — breaking changes, semver-major. Adding an optional prop, widening a type (documented) — non-breaking, semver-minor. A type that silently widens or a prop that silently disappears produces zero build error on a consumer with stale types and a runtime error at an arbitrary point later — potentially hours or days after deploy in low-traffic paths.

The observability gap is separate and equally necessary: type safety protects build time; sourcemaps and attribution protect runtime. Without deliberate work, a federated error's stack trace is minified frames from an unknown origin with no indication which remote or version produced it — "the serial number has been filed off." Two sourcemap-serving patterns: serve `.map` files publicly alongside chunks (no extra step, but exposes original source/comments/logic to anyone who fetches them — evaluate your threat model); or upload sourcemaps privately to your monitoring service (Sentry/Datadog/etc.) keyed to a release identifier, omitting the public `sourceMappingURL` reference — requires each remote team to run their own upload step in CI against the same monitoring org as the host.

**Error attribution** is distinct from sourcemaps: it's tagging every error event with provenance (remote name, version, build ID) so it routes to the right team and correlates with the right deploy. The mechanism, illustratively (exact hook names vary by MF2 version — verify current docs): MF2 runtime plugin lifecycle hooks fire when a remote loads/fails, and that's the insertion point to call `monitoring.setTag`/`setContext` with the remote's identity. Embed `__REMOTE_NAME__`/`__REMOTE_VERSION__`/`__REMOTE_BUILD_ID__` into the remote's build (e.g. via `DefinePlugin`) and optionally expose them as a lightweight `remoteMeta` module the host reads at load time.

**The standard to hold:** no federated error should ever reach a team without naming which remote, which version, and which line (via sourcemaps). Falling short of any one of those three is a debugging liability that compounds with every additional remote and team.

**Prove it:** Set up type sharing for one exposed module so the host gets real (non-`any`) types, and wire error attribution so a thrown error from that remote reports the remote name, version, and a readable sourcemapped stack.

---

## Level 9 — [Expert] Deployment topology, independent deploys, and SSR

**Capability:** Design where remotes' artifacts live, how the host discovers URLs per environment, how one remote deploys and rolls back alone, and — at the hardest end — how federation works under SSR.

**Concept cluster:** artifact anatomy (entry vs. chunks), three URL-discovery strategies, the independent-deploy sequence, single-remote rollback, remote-entry cache-strategy tradeoffs (mutable-fixed-URL vs. versioned-immutable), independent deployability requiring contract discipline, dual share scope (SSR), streaming/hydration hazard, MF2 runtime/manifest/runtime plugins.

**Teaching**

Every remote produces two artifact categories: the **remoteEntry** (small, mutable, fixed-URL bootstrap — "the shop's door, stable address") and **content-addressed chunks** (immutable, hash-named, cacheable forever because a given hash always means the same bytes). This pairing — mutable entry, immutable chunks — is the dominant production pattern, and getting the *cache headers* right on each is where a large fraction of federated production incidents originate: `no-cache` (or a very short `max-age`) on the entry so every load hits the origin for freshness; `public, max-age=31536000, immutable` on chunks so they never need revalidation.

Three URL-discovery strategies, worst to best for independent deployability: (1) **build-time env-var injection** — simple but requires a host rebuild every time a remote URL changes, defeating the point; (2) **runtime config fetch** — the host shell fetches `GET /api/federation-manifest` before any federated import, feeding the result into `registerRemotes` or the manual wiring; this is the pattern that genuinely unlocks independent deployability, because a remote team updates the registry, not the host; (3) **the MF2 manifest** — a richer structured JSON descriptor (beyond the bare executable `remoteEntry.js`) carrying exposed-module metadata, version info, and build provenance, letting the host make informed compatibility decisions before paying the cost of loading code (exact schema evolves with MF2 versions — stay qualitative, verify current docs).

The **independent-deploy sequence**: remote team merges → CI builds new hashed chunks + rewritten entry → chunks upload first (safe any time — content-addressed, old consumers still resolve old hashes correctly) → the new entry uploads last, overwriting the old at its fixed URL (this is the atomic hand-off moment) → optionally the manifest registry is updated → the host picks up the new remote on next load, with **no host rebuild, no host deploy, no coordination meeting**. **Rollback** is the mirror: re-upload the previous entry (never delete old chunks — this is why), update the registry pointer back, verify — again with zero host involvement.

The alternative entry strategy — **versioned immutable entries** (`remoteEntry.v42.js`) — trades the cache-header dance for a coordination requirement: something (the manifest registry) must now tell the host which version string to request. More infrastructure, cleaner cache semantics; the right call scales with traffic and deploy frequency.

Crucially: **independent deployability is an infrastructure property enabled by contract discipline, not a technical property alone.** A remote can deploy alone at the artifact level while still breaking the host at the contract level if its exposed interface changed without coordination (rungs 7–8 apply here directly). "Independent deploy" without versioned, type-checked contracts is a misleading claim.

**SSR raises the bar sharply.** Federating on the server means the Node.js process negotiates its own share scope, separate from the browser's — the **dual share scope** problem. If the server settles on React 18.2 and the browser's negotiation lands on 18.3 (say, because a remote's `requiredVersion` pulled it in), the HTML the server rendered and the tree the browser wants to hydrate are built against different instances — **hydration mismatch**. **Streaming SSR** compounds this: if a remote deploys mid-stream, the server may have started emitting HTML built against version N while the browser, loading moments later, resolves version N+1 — a real, deploy-frequency-correlated hazard, not a theoretical one. Mitigations: pin the server to a specific remote version at process startup (not re-resolved per-request) via the manifest registry; use MF2 runtime plugins to lock the server-side resolution independent of what the live CDN currently serves; accept a deliberate freshness-for-consistency tradeoff — the server holds its pin until its next restart.

**MF2 runtime plugins** are the extensibility layer for all of this: hooks around remote-loading lifecycle that can override a remote's URL per environment, inject auth headers on remote fetches, instrument every load for tracing/attribution, or refuse a load whose manifest doesn't match an expected contract version. Exact hook names and signatures evolve with MF2 releases — treat any specific API shown as illustrative of the *capability class*, and check current docs before shipping.

**Prove it:** Write a deployment-topology design covering artifact hosting, per-environment URL discovery, the remote-entry/cache strategy, the independent-deploy and single-remote-rollback flow, and either an SSR share-scope plan or a runtime plugin overriding remote URLs per environment.

---

## Level 10 — [Master] Architect-Level Judgment: When Federation Is NOT Worth It

**Capability:** Decide whether to use federation at all — and defend that decision, including against people who want it for the wrong reasons.

**Concept cluster:** the five-item tax, the one thing it buys, the honest default (modular monolith / build-time composition), alternatives compared on three axes (integration cost, runtime risk, deploy independence), trigger conditions, Conway's Law, unwind signals, governance, adoption/migration sequencing.

**Teaching**

Federation is a distributed-systems tax with five concrete line items: **shared-dependency coordination across teams** (a React major-version bump is now a multi-team negotiation, not a `package.json` bump); **integration testing against deploy skew** (the code tested in CI is never quite the code running in production, because skew is the steady state — rung 7); **observability plumbing for attribution** (rung 8's work doesn't build itself); **version-negotiation subtlety** (an engineer who doesn't fully grasp singleton/strictVersion/eager semantics writes configs that work locally and break in prod); and **the standing cost of a multi-team contract** (every exposed module needs deprecation cycles and cross-team communication forever, not just at launch).

What that tax buys is **exactly one thing**: independent deployability across organizational boundaries — Team A ships their remote whenever they want, without coordinating a shared branch or release train with Team B. This is genuinely valuable when the org friction it replaces is real. It buys *nothing* if the teams already coordinate happily (e.g., in a monorepo) — you'd be trading low-friction coordination for a distributed-systems tax with no payoff.

**The honest default**, absent a real trigger, is one of: a **modular monolith** (single deployable, disciplined internal module boundaries enforced by lint rules/Nx-style project boundaries — you get organizational clarity without runtime cost; one compiler catches every broken contract; the main risk is Conway's Law eroding the discipline into a ball of mud) or **build-time composition via a shared component package** (a monorepo publishing versioned internal packages consumed via normal imports — versioned contracts, independent schedules, zero runtime risk, but consuming a new version still requires the consumer's own build+deploy).

Compared on **integration cost / runtime risk / deploy independence**: build-time package composition scores low-medium / minimal / medium. Modular monolith scores lowest / near-zero / zero (all ship together). Iframes score high / low-for-host-but-real-UX-cost / complete (genuine isolation, but `postMessage` coordination and UX coherence — focus, scroll, modals — are hard). Web components score medium / low-if-well-encapsulated / medium (similar to npm-package model; no "host fetches latest at runtime" behavior without extra infra). Module Federation scores high / highest / highest — the payoff is real but so is everything paid for it.

**Trigger conditions** — state these in writing *before* starting, and don't federate absent at least one: (1) multiple teams are **genuinely blocked** (not "sometimes inconvenient") on a shared deploy cadence; (2) product surfaces must version independently — a partner-embedded checkout the partner can't redeploy, a widget marketplace with third-party remotes; (3) acquired/legacy apps that can't feasibly be merged in reasonable time; (4) rare compliance/security isolation requirements (where an iframe might actually be the better fit).

**Conway's Law** is the load-bearing check: the federation boundary must map to a *real* organizational boundary — separate deploy cadences, separate accountability — not a slide-deck aspiration ("we might split teams someday"). If the same manager owns both sides, or the teams share a daily standup, the boundary isn't real enough to justify the cost, and the infrastructure becomes paperwork wrapped around continued tight coupling.

**Unwind signals** — watch for these even after a legitimate adoption: chronic version-drift fire drills (a quarterly full-week coordination scramble to align shared deps); integration bugs that only ever appear in production, correlating with deploy skew that CI never catches; a shared-dependency upgrade that forces every team back into lockstep movement (the sharpest irony — the exact coupling federation was meant to remove has reappeared, with more infrastructure and more failure modes than before); or the organizational boundary that justified the remote has simply dissolved (teams merged, acquisition fully integrated) while the federation plumbing lingers, now paying cost for a reason that no longer exists.

**Governance**, if you do adopt: name an owner for shared version ranges (a platform team or steward, with a lightweight proposal process for range changes); version and deprecate exposed contracts like a public npm package (sunset dates, parallel old/new exposure during migration); build real deploy-skew testing (a staging environment running actual deployed remotes plus synthetic monitoring, ideally contract tests run on every deploy of either party); and hold a regular (quarterly is reasonable) retrospective explicitly re-asking whether the trigger conditions still hold and whether unwind signals are appearing.

**Sequencing**: adopt incrementally — start as a modular monolith with clean domain boundaries, and extract a domain into a remote only when a genuine new organizational boundary actually appears, validating governance with two parties before adding a third. To migrate off a premature or rotting federation: identify which remotes map to real boundaries and which don't, consolidate the lowest-value ones first (fold exposed modules back into the host, convert dynamic imports to static, delete the remote build), and if all remotes go, delete the plugin config entirely. The consolidation work is bounded and survivable — the hardest part is usually the cultural sense of lost autonomy, not the engineering.

**Prove it:** Write and defend a decision dossier recommending for-or-against Module Federation for a realistic product — team topology, trigger-condition check, three-axis comparison against modular-monolith and build-time-composition alternatives, explicit trigger conditions for adopting, and explicit unwind signals that would justify reversing course.

---

## Glossary

**Async boundary** — The point where JS execution must pause for a dynamically-loaded chunk. Every federated import crosses one.

**Bidirectional federation** — Two apps each declaring the other as host and remote simultaneously; increases coupling and deploy-ordering complexity.

**Blast radius** — Scope of user-visible damage from a single failure; error boundaries scope it to the subtree they wrap.

**Bootstrap split** — Moving entry code into `bootstrap.js`, dynamically imported from a thin `index.js`, to create the async boundary lazy/eager sharing needs.

**Breaking change** — A modification to an exposed contract (prop, return shape, required version) that breaks existing consumers without their own code changing.

**Build ID** — Unique identifier (commit SHA, CI run ID) stamped into a build, used to correlate chunks/sourcemaps/remoteEntry with a specific deploy.

**Build-time composition** — Assembling modules into one deployable at build time (the npm/monorepo alternative to federation); guarantees consistency, requires coordinated rebuilds.

**Cache invalidation** — Ensuring stale cached files get discarded; in federation, short-TTL entries vs. forever-cacheable content-addressed chunks.

**Chunk 404** — A 404 on a JS chunk fetch, typically from stale-entry/fresh-chunk skew or a non-immutable deploy deleting old artifacts.

**Code splitting** — Bundler technique of emitting on-demand-loadable chunks; federation's dynamic remote loading depends on it.

**Container** — The runtime object a `remoteEntry` instantiates; exposes `init` and `get`.

**Content-addressed chunk** — A chunk filename containing a content hash; immutable, cacheable forever.

**Contract versioning** — Treating a remote's exposed API as versioned, with deprecation windows for breaking changes.

**Conway's Law** — Systems mirror the communication structure of the orgs that build them; federation boundaries should map to real team boundaries.

**CORS** — Browser mechanism blocking cross-origin fetches without explicit `Access-Control-Allow-Origin`; every production remote fetch is cross-origin.

**Cross-origin fetch** — A request from one origin to a different one; subject to CORS.

**d.ts distribution** — Generating/publishing TypeScript declarations for a remote's exposed modules so the host isn't stuck with `any`.

**Deploy skew** — Host and remote(s) running mismatched versions simultaneously; the steady state of independently-deployed federation, not an edge case.

**Dispatcher** — React's internal module-level object routing hook calls; two React instances means two dispatchers, breaking hooks.

**Distributed system** — Components in separate processes/machines communicating over a network; federation makes this true even within one browser tab.

**Dual share scope** — SSR's complication: server and browser each independently negotiate their own share scope, which must agree for hydration to succeed.

**Dynamic remote** — A remote whose URL is resolved at runtime, not baked into the build.

**Eager sharing** — Pulling a shared dep into the initial synchronous chunk; available immediately, larger initial bundle.

**Error attribution** — Tagging an error with the remote name/version/build that produced it.

**Error boundary** — A React component catching descendant render errors and showing a fallback instead of crashing the page.

**Exposed contract / exposed module** — The public API surface (and the specific module) a remote commits to via `exposes`.

**exposes** — The remote-side config mapping public keys to internal module paths.

**Failure layer** — A distinct stage (entry fetch, chunk fetch, evaluation, version negotiation) at which a federated import can fail, each needing a distinct response.

**Fallback** — UI shown when a federated module fails or is loading; should be honest and, ideally, functional.

**Feature flag** — Runtime toggle; can also switch which remote version/URL loads.

**Framework runtime** — The core UI library (React etc.); always a stateful singleton candidate.

**Global store** — Client state container (Redux/Zustand/etc.); must be a singleton if shared across the boundary.

**Governance** — The org process for shared-version ownership, contract versioning, and unwind criteria in a federated system.

**Health check** — Automated probe verifying a remoteEntry is reachable, catching outages before users do.

**Host** — The app that consumes remotes, owns the page, orchestrates loading.

**Hydration / hydration mismatch** — Browser attaching React to server-rendered HTML; mismatches occur when server and client resolve different remote/dependency versions.

**iframe** — Isolated browsing context; strong isolation, no shared state, requires `postMessage`.

**Immutable deploy** — Never overwriting/deleting published artifacts; enables safe long-lived chunk caching and safe rollback.

**Import specifier** — The `remoteName/exposedKey` string resolved at runtime by the federation runtime.

**Independent deployability** — Deploying one remote without coordinating with others; federation's central value proposition, also the source of deploy skew.

**Initial chunk** — What must load before first render; eager-shared deps live here, lazy ones don't.

**init sharing** — Initializing the share scope and calling a remote container's `init` with it, before consuming any shared module.

**Invalid hook call** — React error from two React instances existing simultaneously; the signature symptom of missing/misconfigured singleton sharing.

**Lazy sharing** — Default sharing mode; dependency resolved behind the async boundary on first use.

**loadRemote** — MF2 runtime API loading a federated module by name, handling entry fetch/share-scope init/resolution internally.

**Manifest (MF2)** — A richer JSON descriptor (beyond bare remoteEntry.js) with exposed-module metadata, versions, and build provenance.

**MF2 runtime** — The Module Federation 2.0 standalone runtime layer; `loadRemote`/`registerRemotes`/runtime plugins.

**Mitigation** — A concrete action reducing a failure mode's likelihood or blast radius.

**Modular monolith** — Single deployable, internally well-separated; the correct default before team scale justifies federation.

**Module Federation** — The Webpack 5+ (and multi-bundler) feature enabling runtime-composed, independently-deployed JS applications sharing dependencies.

**ModuleFederationPlugin** — The Webpack plugin implementing MF; accepts `name`, `filename`, `exposes`, `remotes`, `shared`.

**Monorepo** — A single repo housing multiple packages/apps; enables build-time composition but not independent deployability by itself.

**npm package** — Versioned, build-time-frozen dependency; the simpler alternative to federation when independent runtime deployment isn't needed.

**Provenance** — Metadata tracing an artifact or error back to its originating remote/version/build.

**Public API contract** — The stable, versioned surface a remote promises to hosts; breaking it without a bump is the anti-pattern.

**React context** — Provider/consumer mechanism requiring a single React instance to work across the boundary.

**registerRemotes** — MF2 API for adding remote entries (name+URL) to the runtime registry, usable any time before the corresponding load.

**remoteEntry** — The small bootstrap/manifest file a remote's build emits; fetched first by any consuming host.

**remotes** — The host-side config mapping local aliases to remote entry locations.

**requiredVersion** — A semver range a consumer declares acceptable; used in negotiation against what's offered in the share scope.

**Rspack** — Rust-based, Webpack-compatible bundler with a matching Module Federation plugin, faster builds.

**Runtime composition** — Assembling an app from independently-deployed pieces at page-load time (vs. build-time composition).

**Runtime plugin (MF2)** — Hook-based extensibility for the loading lifecycle: URL overrides, auth injection, attribution, monitoring.

**Runtime resolution** — Determining a module/dependency's version or location at execution time rather than build time.

**semver range** — Version constraint syntax (`^18.0.0`) used in `requiredVersion`.

**Server runtime** — The Node/edge environment rendering SSR HTML; must also negotiate its own share scope.

**shared** — The config key declaring which deps are runtime-negotiated singletons/ranges rather than independently bundled.

**Share scope** — The runtime registry (default `"default"`) where containers register and negotiate shared dependency versions.

**Singleton** — `singleton: true`; enforces exactly one instance of a dependency across the share scope regardless of who requested it.

**Sourcemap** — Maps minified code back to original source; each remote must serve/upload its own for readable stack traces.

**SSR** — Server-side rendering; significantly harder with federation due to dual share scopes and hydration hazards.

**Stale remoteEntry** — A cached entry pointing to chunk filenames a newer deploy has already rotated away.

**Static remote** — A remote whose URL is fixed at the host's build time.

**strictVersion** — Config flag turning an unsatisfiable version requirement into a hard runtime error instead of a silent fallback.

**Streaming** — Sending SSR HTML incrementally; adds hydration-mismatch risk if a remote deploys mid-stream.

**Styling runtime** — CSS-in-JS libraries with global style registries; need singleton treatment like frameworks.

**Suspense** — React's mechanism for declaratively showing a fallback while an async (including federated) import resolves.

**Synthetic monitoring** — Scripted probes continuously exercising production endpoints (e.g., remoteEntry availability) ahead of user reports.

**Team topology** — How engineering teams are actually organized; the primary input to the federation adopt/don't-adopt decision.

**Tell** — The observable symptom that identifies which specific failure mode is occurring.

**Trigger condition** — A concrete, pre-agreed signal justifying federation adoption.

**TTFB** — Time to First Byte; federated remotes add to it, and dynamic remotes add a config-fetch round-trip on top.

**Type sharing** — Distributing a remote's `.d.ts` files to hosts so federated imports are statically typed instead of `any`.

**Unwind signal** — A concrete, observable condition indicating a federated system should be consolidated back toward a monolith.

**Version negotiation** — The share scope's runtime process for resolving which version of a shared dependency all consumers will use.

**Vite plugin** — Community MF plugin adapting the federation model to Vite's dev server/Rollup production build.

**Webpack 5** — The bundler that introduced Module Federation as a first-class, native feature.

**`__webpack_init_sharing__` / `__webpack_share_scopes__`** — Low-level Webpack runtime globals for initializing and holding the share scope; the manual-wiring primitives underneath dynamic remote loading.

**Web component** — Browser-native encapsulated custom element; a framework-agnostic alternative to federation for cross-team sharing, lacking built-in dependency sharing.
