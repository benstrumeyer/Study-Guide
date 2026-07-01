# L07: Failure Modes of a Distributed System in the Browser

> **The city of bridges**: Federation's nodes deploy independently over the public internet — remote down, broken contract, shared drift, stale-entry-vs-fresh-chunk, CORS, vanished chunk — each with a tell, a blast radius, and a mitigation that local dev hides entirely.

**Tier:** Advanced  ·  **Lesson handle:** A failure-mode catalog covering at least six modes, each with the tell, blast radius, and concrete mitigation, plus a local deploy-skew reproduction recipe.

---

## Intuition

Picture a city made of bridges. The bridges connect neighborhoods — islands of functionality built by separate crews on separate schedules. The civil engineering department gave each crew a specification: the join point where your bridge meets your neighbor's must be exactly 4.2 meters wide, steel plate, bolt pattern A. Each crew builds their half independently, inspects it locally, signs off, and ships. Everything looks perfect in each crew's yard.

Then the city opens to traffic. Two bridges meet at a junction that only exists when actual cars drive across from one island to the next. Crew A quietly upgraded their bolting standard to pattern B last Tuesday because it was strictly better and their half worked fine in their yard. Crew B still runs pattern A. The bridge physically connects, but under load — when a real car crosses at runtime — the join vibrates differently, the bolts don't seat, and the junction fails. Neither crew's tests caught it. The failure only exists in the assembled city, at runtime, under real traffic.

Module Federation is that city. Your application is a collection of independently deployed artifacts — a host, one or more remotes, and a set of shared dependencies — woven together at runtime in a user's browser over the open internet. Each team deploys on their own schedule. Each team tests their piece locally, where everything is on the same machine, at the same version, served over the same localhost origin. Local tests are tests inside a single crew's yard. The junction only appears in production.

This lesson is a catalog of the junctions that break and exactly what happens when they do. Six failure modes, each with: the **tell** (what you see that tells you this specific thing is broken), the **blast radius** (how much of your app breaks and who notices), and the **mitigation** (what you do in architecture and operations to prevent it). We'll end with the single most important insight at this rung: deploy skew — one remote on a different version than the host — is not an edge case. It is the steady state of multi-team independent deployment. You must test it deliberately, because every local run hides it entirely.

---

## What's Actually Happening

### Reframing: you are running a distributed system in the browser

When developers first encounter Module Federation, they think of it as a build tool feature — a clever Webpack plugin that lets one bundle consume another bundle's exports. That framing is fine for rungs 1 and 2. By rung 7 it actively harms you, because it makes failure feel surprising.

The correct frame at rung 7: you are operating a distributed system. The nodes in this system are independently deployable artifacts hosted on different origins, potentially managed by different teams, deploying on different cadences. The network is the public internet — asynchronous, unreliable, subject to caching layers you do not fully control. The integration points are runtime, not build time. There is no compiler to catch a mismatch between what team A exports and what team B imports, because team A and team B are compiled separately, by different pipelines, possibly weeks apart.

Every failure mode that has ever plagued distributed systems — unavailable nodes, broken contracts, dependency drift, cache invalidation, CORS — appears in a federated frontend. The difference is that the distributed system lives inside a browser tab, which means failures surface to end users as blank sections, white screens, or silent wrong renders rather than HTTP 503s and server logs.

Let's work through each failure mode precisely.

---

### Failure Mode 1 — Remote Down / remoteEntry 404

**What happens mechanically.** The host resolves the remote URL — either from a static `remotes` config baked at build time or from a dynamic runtime resolution — and fires an HTTP request for the remoteEntry file. That request returns a 404 (remote is down), a 502/503 (server is unhealthy), or simply hangs until a timeout (network partition or misconfigured CDN). The host's async import for any module from that remote either throws or never resolves.

**The tell.** In the browser console you will see a network request for the remoteEntry URL that fails with a 4xx or 5xx, followed almost immediately by a JavaScript error along the lines of `Loading chunk X failed` or, at the module level, the error your error boundary catches. If no error boundary is in place (see rung 6), the component tree that needed the federated module simply does not render, and depending on where in the tree the failure occurs, you get either a blank section or a full white screen.

**Blast radius.** Every part of the host that needs any module from the downed remote fails. If the remote serves a navigation shell, the entire application may be unusable. If it serves a single widget on a dashboard, only that widget is gone. The blast radius is shaped by how many distinct surfaces import from the failed remote and where in the tree those imports live.

**Mitigation.** Three layers working together:

First, implement the error boundary and fallback pattern from rung 6 on every federated import. This is not optional. Without it, a single remote being down can white-screen the entire host. With it, the user sees a degraded but functional UI and your product decides what "degraded" looks like.

Second, add health checks and synthetic monitoring on the remoteEntry URL itself. The remoteEntry is a small, frequently fetched file. A synthetic monitor that pings it from multiple geographic regions every minute will surface a down remote before a user files a bug report. This is operationally identical to monitoring an API endpoint. Treat remoteEntry as one.

Third, consider whether your architecture allows for a cached fallback remoteEntry. Some teams version their remoteEntry such that the host can fall back to a known-good prior version when the current one is unavailable. This is an advanced pattern with its own tradeoffs (you may serve stale functionality), but for critical remotes it can be the difference between degraded and completely broken.

---

### Failure Mode 2 — Breaking Contract Change

**What happens mechanically.** A remote team updates an exposed module — a React component, a utility function, an object with methods. They change its interface: rename a required prop, change the shape of what a function returns, remove a method from an exported object. They test it against their own local integration, deploy it, and their CI passes. The host team has not changed their code. The host continues to call the old interface. At runtime, the host fetches the new remote and calls the contract that no longer exists.

**The tell.** This is the most treacherous failure mode because it has two distinct tells depending on how the change breaks. A hard breaking change — a required prop removed, a function signature incompatible at the call site — produces a JavaScript runtime error that your error boundary catches and surfaces. A soft breaking change — a prop whose name changed but the component renders without it (just incorrectly), or a function that now returns a different shape that the host doesn't explicitly validate — produces a **silent wrong render**: the UI displays but shows wrong data, missing elements, or incorrect behavior. Silent wrong renders are strictly worse than errors because they pass visual inspection and require end-user reports to detect.

**Blast radius.** Every host surface that uses the changed exposed module is broken. Unlike remote-down, the blast radius here is proportional to how widely that specific module is used, not how widely the remote itself is used. A remote might expose ten modules; only one changed; only the hosts using that one are affected. But those hosts may not even know they're affected until users complain.

**Mitigation.** Treat your exposed modules as public APIs. This is a cultural and architectural shift, not just a technical one. Concretely:

Version the exposed surface. When you must make a breaking change, expose the new version at a new key (`exposes: { './ButtonV2': './src/ButtonV2.tsx' }`) alongside the old one, give consumers a migration window, then remove the old one. This is exactly how a public npm package handles breaking changes, and the reason is the same: you do not control who is consuming you or when they can update.

Add a contract test. A lightweight integration test that imports the remote module and asserts the expected interface — prop types, function signatures, return shapes — can run in the host's CI pipeline against the remote's latest build artifact. This is a thin contract test, not a full integration suite, and it catches hard breaking changes before they reach production.

This failure mode ties directly to rung 8: once you have TypeScript type sharing across the boundary (distributing `.d.ts` files from the remote), the host's TypeScript compiler becomes a contract enforcer. A prop rename in the remote's exported types produces a type error in the host's compile step. That's a much earlier signal than a runtime error in a user's browser.

---

### Failure Mode 3 — Shared-Version Drift

**What happens mechanically.** Two teams share React through the `shared` config. Team A (host) is on React 18.2. Team B (remote) upgrades their app to React 18.3 as a routine maintenance bump. They add `requiredVersion: "^18"` to their shared config, which is lenient enough that version negotiation at runtime resolves to whichever version loaded first in the share scope. In most cases this works fine — minor versions are compatible. But now team C upgrades to React 19, a major version with breaking changes in the dispatcher internals. Team C's remote loads. Negotiation fails or picks the wrong instance. Hooks fire from different React copies. You get the infamous `Invalid hook call` error, or context values disappear, or effects run at the wrong time, because two separate React dispatchers are active in the same page.

**The tell.** For major-version drift: `Warning: Invalid hook call. Hooks can only be called inside of a function component.` This warning appears in the console even though your code is structurally correct. It is React's way of telling you that the hook is being called against a different React instance than the component was rendered by. For minor drift that didn't trigger a negotiation error: subtle behavioral differences, context values not propagating correctly across the federation boundary, or effects timing that differs from what you expect.

For the negotiation itself: when Module Federation's share scope resolves a version conflict it cannot satisfy, it will either log a warning (if `strictVersion` is not set) and load the best available match, or hard-fail (if `strictVersion: true`). The warning is easy to miss in a noisy console. The hard fail surfaces as an error boundary catch.

**Blast radius.** This depends entirely on which shared dependency drifted. React is the most catastrophic because it is the framework runtime: every component in the host and every federated component depends on the same React dispatcher being the one React. A framework runtime drift can break the entire page. A shared utility library drift might silently produce wrong calculations in only the components that use it.

**Mitigation.** Govern the shared dependency ranges across teams as a coordinated policy, not as each team's independent decision.

In practice this means: maintain a shared dependency manifest at the platform or infra level. Each team's `ModuleFederationPlugin` shared config references ranges from that manifest. When a team wants to upgrade a major version of a shared framework, they open a platform-level proposal, a migration window is agreed upon, and all teams coordinate the upgrade rather than each shipping independently.

For semver range configuration: use `requiredVersion` to express what your code actually needs, and be honest about it. If your component uses a React 18 hook that does not exist in React 17, set `requiredVersion: "^18.0.0"`, not `"*"`. The stricter the range, the earlier the negotiation failure, and early failure is infinitely better than a silent wrong render.

Pin major versions across the federation. Patch and minor bumps are generally safe to let float. Major version bumps of framework runtimes should be coordinated deploys, not a single team's routine maintenance commit.

---

### Failure Mode 4 — Stale remoteEntry vs. Fresh Chunks

**What happens mechanically.** A CDN caches the remoteEntry file. A remote team deploys a new version. The CDN serves the old remoteEntry to users who hit a cached edge node. That old remoteEntry contains references to chunk filenames from the previous build — say `button.abc123.js`. The new deploy has rotated chunk hashes — the button chunk is now `button.def456.js`. The old `abc123` chunk file no longer exists on the origin server (it was deleted or overwritten in the new deploy). The host loads the cached remoteEntry, follows the chunk filename it references, and gets a 404 on the chunk fetch.

**The tell.** A network request for a JavaScript chunk file (not the remoteEntry itself, but a downstream chunk it references) returns 404. The error surfaces as `Loading chunk X failed` in the console. Unlike remote-down, the remoteEntry fetch itself succeeds — the problem is one level deeper, in the chunks the entry references.

**Blast radius.** Any module that lives in the affected chunk is unavailable. If the remote uses aggressive code splitting, a single chunk failure might only break one federated module. If the remote bundles most of its exposed modules into a single chunk, the failure affects everything the remote exposes.

**Mitigation.** This failure mode has a clean, principled solution: separate caching strategies for mutable and immutable files.

Chunk files are content-addressed — their filename contains a hash of their content (`button.def456.js`). A given filename will always contain exactly that content, forever. These files should be served with long-lived immutable cache headers (`Cache-Control: public, max-age=31536000, immutable`). They should never be deleted or overwritten after deploy. When content changes, the hash changes, the filename changes, and the old file remains available for any clients that still reference it.

The remoteEntry file, on the other hand, is a mutable pointer — it changes on every deploy and always points to the current set of chunk filenames. It must be served with short or zero cache (`Cache-Control: no-cache` or `max-age=0, must-revalidate`). Every client fetch of the remoteEntry should hit the origin (or a very short-lived CDN cache), so clients always get the current pointer.

The invariant you're enforcing: a remoteEntry and the chunks it references must always be contemporaneous. If you let the CDN serve a stale remoteEntry, you must ensure the chunks it references are still available — which means keeping prior build chunks around indefinitely (or at least for the cache TTL of the entry). Immutable content-addressed chunks with infinite retention cost essentially nothing in storage and eliminate this entire failure mode.

---

### Failure Mode 5 — CORS Blocks the Cross-Origin Fetch

**What happens mechanically.** The remoteEntry and its chunks are served from a different origin than the host (a different domain, subdomain, or port). Browsers enforce the same-origin policy on script fetches initiated by Module Federation's dynamic import machinery. If the remote's server does not include the correct `Access-Control-Allow-Origin` header — either because it was never configured, or because the production origin wasn't added to an allowlist that was only tested with localhost — the browser blocks the response before JavaScript ever sees it.

**The tell.** The browser console shows a CORS error: `Access to script at 'https://remote.example.com/remoteEntry.js' from origin 'https://host.example.com' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource.` The network tab shows the request made but the response blocked. No JavaScript code you write can catch this error — it is enforced by the browser before the response body is exposed to your script context.

**Blast radius.** Complete: the remote is entirely unavailable to the host. Every federated module from that remote fails to load. Your error boundary can catch the downstream module-load failure, but the CORS block is not catchable by application code.

**Mitigation.** Configure CORS headers on every asset server that serves federation artifacts — remoteEntry files and chunk files. The configuration must be:

- Explicit about which origins are allowed. A wildcard (`Access-Control-Allow-Origin: *`) works for public, unauthenticated assets. For assets that require credentials, you must specify the exact origin.
- Validated in every environment, not just production. A common failure pattern: CORS is configured correctly in production but not in staging, so integration tests in staging don't catch a misconfiguration that was deployed but not yet manifesting.
- Applied to both the entry file and the chunks it references. A CORS header on remoteEntry but not on the chunk files produces a failure that surfaces one level deeper than the entry fetch, which can be confusing to diagnose.

The operational practice is to add CORS validation to your remote's deployment verification. After a deploy, verify from an external origin (a staging host, a synthetic monitor) that the remoteEntry and a representative chunk are fetchable with the correct headers present. This takes minutes to set up and eliminates a class of prod-only failures.

---

### Failure Mode 6 — Vanished Hashed Chunk on a Non-Immutable Deploy

**What happens mechanically.** This is a close sibling of Failure Mode 4, but the cause is different: not a stale cached entry pointing to old chunks, but a deploy strategy that actively deletes or replaces old chunk files. Some CI/CD pipelines upload the new build to the same S3 bucket prefix and delete files that are not in the new build. For a traditional SPA this is fine — once the new deploy is live, all clients are directed to the new HTML and new bundles. But federated remotes are different: the host may have fetched the current remoteEntry seconds before a new deploy rotated it, and is now mid-session trying to lazy-load a chunk from the previous build that was just deleted.

**The tell.** Indistinguishable from Failure Mode 4 in what the browser shows — a chunk 404 on a dynamically loaded module. The distinction lies in the root cause: here the entry itself may be fresh (or freshly fetched), but the chunk it references was deleted by the deploy pipeline rather than rotated by a hash change. If you notice the 404 occurs on chunk filenames that match the current remoteEntry's references rather than stale ones, the deploy pipeline is the culprit.

**Blast radius.** Same as Failure Mode 4: any module in the deleted chunk is unavailable to in-flight sessions during and immediately after a deploy.

**Mitigation.** Immutable deploys. The full principle: never delete a build artifact from your artifact store until you are certain no client is referencing it. For federated remotes this means:

Keep prior build artifacts around for at least the duration of the longest realistic user session (a pragmatic but team-specific number — often hours rather than days). Configure your deploy pipeline to upload new build artifacts without deleting old ones. Many storage backends support lifecycle policies that can automatically expire old artifacts after a retention window.

The deeper mitigation is the same as for Failure Mode 4: content-addressed chunks with long-lived immutable cache headers, stored indefinitely. Once you commit to this pattern, both failure modes become impossible. The chunk file `button.abc123.js` is a permanent artifact. It lives as long as your storage lives. You only serve it if a client requests it. Storage cost is negligible. The benefit is that in-flight sessions always complete successfully regardless of what deployed after the session started.

---

### The Core Insight: Deploy Skew Is the Steady State

All six failure modes share a property that makes them invisible in local development: they require **deploy skew** — a condition where the host and remote are running different versions at the same time. In local dev, every remote is served from a local build on the same machine, at the same version, simultaneously started. There is no CDN. There is no independent deployment pipeline. There is no cross-origin fetch. The only version negotiation that happens is the one you deliberately test.

In production, deploy skew is not an edge case. It is the steady state. At any given moment:

- The host may be running version N while a remote just deployed version N+1 (the window between when the remote deployed and when the host is next deployed, which could be days).
- A user's browser may be holding a cached copy of the host's HTML and JavaScript from version N-2, loading remotes from version N (they haven't hard-refreshed in a while).
- An in-flight session started before a remote deploy and is now lazy-loading modules from the post-deploy artifact store.

The multi-team deployment model that Module Federation enables — the independence that is the entire reason to use it — inherently creates a state space where every combination of host-and-remote versions that could co-exist in production will co-exist in production, for some users, at some time. Your local tests only ever cover the single point in that space where all versions are current and identical.

This means you must deliberately test deploy skew. You must build and run your host against a prior build of your remote and verify that degradation is graceful. You must build and run a remote with an incremented major version of a shared dependency and verify that the negotiation warning/error is caught and handled. These tests are not exotic — they are exactly the scenario your application will face continuously in production.

The workflow section covers how to construct a local skew reproduction.

---

## The Workflow (Copy This)

### Step 1: Enumerate your remotes and their exposed modules

List every remote your host consumes. For each remote, list the exposed module keys it imports. This is your catalog seed. If you don't have this in a document yet, it belongs in one.

```
Host: shell-app
  Remote: product-remote (https://products.example.com/remoteEntry.js)
    - ./ProductCard
    - ./ProductGrid
    - ./useProductStore
  Remote: checkout-remote (https://checkout.example.com/remoteEntry.js)
    - ./CheckoutForm
    - ./useCartState
```

### Step 2: For each remote, identify the shared dependencies it contributes

Check the `shared` config for each remote. Note which dependencies are shared as singletons, what requiredVersion ranges are declared, and whether `strictVersion` is set. This tells you the surface area for Failure Mode 3.

### Step 3: Build the failure-mode catalog (see artifact below)

For each of the six failure modes, fill in: Is this mode possible in your deployment topology? What would the tell look like in your app specifically? What is the blast radius given your component tree? What mitigations are already in place, and what is missing?

### Step 4: Set up a local deploy-skew reproduction

This is the most important step and the one most teams skip. Here is the recipe:

**Reproduce Failure Mode 1 (remote down):**
Start the host. Don't start the remote server. Observe the error boundary behavior. This takes thirty seconds.

**Reproduce Failure Mode 2 (breaking contract):**
In the remote, rename a required prop on an exposed component. Build the remote. Point the host at the built remote artifact (adjust the remotes URL to point at a local file server or a build output directory). Reload the host. Observe whether you get a hard error or a silent wrong render.

**Reproduce Failure Mode 3 (shared-version drift):**
In the remote's `shared` config, temporarily set a different major version requiredVersion for React (e.g., `requiredVersion: "^17.0.0"` while the host provides React 18). Build the remote. Load both. Observe the console for negotiation warnings. If you use `strictVersion: true`, observe the hard failure.

**Reproduce Failure Mode 4/6 (stale entry / vanished chunk):**
Build the remote once. Serve the build output from a local static file server. Note the chunk filenames in the built output. Delete one of the chunk files the remoteEntry references. Reload the host. Observe the chunk 404. This directly simulates a deploy pipeline that deletes old artifacts.

**Reproduce Failure Mode 5 (CORS):**
Serve the remote from a local static server on a different port than the host (e.g., host on port 3000, remote on port 4001, with no CORS headers on the static server). Observe the CORS block in the console.

### Step 5: Add mitigations and re-run each skew scenario

For each failure mode you reproduced, add the corresponding mitigation (error boundary, contract version, range governance, immutable deploy config, CORS headers). Re-run the scenario. Confirm graceful degradation or elimination of the failure.

### Step 6: Add remoteEntry health checks to your monitoring

Set up synthetic monitors on every remoteEntry URL across every environment. A basic HTTP GET returning 200 with the correct Content-Type. Alert on anything else. This is two hours of work and gives you faster detection than any user report will.

---

## Produce the Artifact

Below is the failure-mode catalog template. Fill one row per mode. Add rows for any additional modes specific to your deployment topology.

```markdown
# Module Federation — Failure Mode Catalog

**App:** <your app name>
**Date:** <date of last review>
**Reviewed by:** <team(s)>

---

## Failure Mode Catalog

| # | Mode | Tell | Blast Radius | Mitigation | Status |
|---|------|------|--------------|------------|--------|
| 1 | Remote down / remoteEntry 404 | Network request for remoteEntry returns 4xx/5xx; error boundary catches downstream import failure | All modules from that remote unavailable; potentially the whole federated section | Error boundary + fallback on every federated import; synthetic monitor on remoteEntry URL | [ ] done |
| 2 | Breaking contract change | Runtime JS error or silent wrong render when host calls the old interface against the new export | All host surfaces using the changed exposed module | Version exposed surface; treat as public API; contract test in host CI; type sharing (rung 8) | [ ] done |
| 3 | Shared-version drift | Console warning on share-scope negotiation; Invalid hook call for framework runtimes; silent behavioral diff for utilities | Full page if framework runtime (React); partial if utility; severity proportional to how stateful the shared dep is | Governed shared-dep manifest across teams; honest requiredVersion ranges; coordinate major upgrades | [ ] done |
| 4 | Stale remoteEntry → chunk 404 | Chunk network request 404 (not the entry itself); Loading chunk X failed | Modules in the affected chunk | Serve remoteEntry with no-cache; serve chunks with immutable long-lived cache; retain old chunks indefinitely | [ ] done |
| 5 | CORS blocks cross-origin fetch | Browser CORS error in console; request blocked before response body exposed | Complete: remote entirely unavailable | Correct Access-Control-Allow-Origin on all asset servers; validate in every environment; include chunks not just entry | [ ] done |
| 6 | Vanished hashed chunk (non-immutable deploy) | Chunk 404 matching current entry's references (not stale); occurs mid-session during/after deploy | Modules in the deleted chunk; in-flight sessions | Immutable deploys; do not delete prior build artifacts; retention window >= longest realistic session | [ ] done |

---

## Deploy-Skew Reproduction Recipe

**Goal:** Verify graceful degradation when host and remote are on different versions.

### Setup

1. Build remote at version N: `cd remote-app && npm run build && cp -r dist dist-v1`
2. Start a static file server on the v1 build: `npx serve dist-v1 -p 4001`
3. Configure host to point at `http://localhost:4001/remoteEntry.js`
4. Start host dev server: `npm run dev` (port 3000)

### Skew scenario A — remote down

1. Stop the static server (Ctrl-C)
2. Reload host
3. Expected: error boundary renders fallback UI; no white screen; console shows remoteEntry fetch failed

### Skew scenario B — breaking contract

1. In remote source, rename a required prop on an exposed component (e.g., `label` → `buttonLabel`)
2. Build remote at version N+1: `npm run build && cp -r dist dist-v2`
3. Switch static server to v2: stop v1 server, start `npx serve dist-v2 -p 4001`
4. Do NOT update host
5. Reload host
6. Expected: error boundary catches runtime error OR you observe a silent wrong render
7. Document which it was — hard error is better; silent wrong render means you need contract tests

### Skew scenario C — shared-version drift (major)

1. In remote's ModuleFederation shared config, set `react: { requiredVersion: "^17.0.0", singleton: true }`
2. Build remote: `npm run build && cp -r dist dist-v3`
3. Switch static server to v3
4. Reload host (host provides React 18)
5. Expected: negotiation warning or hard fail in console; observe behavior

### Pass criteria

- [ ] No white screen on remote down
- [ ] Error or degraded state (not silent wrong render) on breaking contract
- [ ] Negotiation warning surfaced; behavior documented
- [ ] All chunk 404 scenarios show error boundary fallback, not white screen
```

---

## Pitfalls

**Pitfall 1: Only testing all-same-version locally**

The tell: your CI suite runs every remote at the same version the host was built against, all served from localhost, all started simultaneously. Tests pass. Production breaks two days after a remote team deploys.

Fix: add a dedicated skew test run to your CI pipeline. Build the host against the prior version of each remote's artifact (version N-1 of the remote, current host). Assert that error boundaries render and no white screens occur. This is not a full integration test — it is a degradation test. It should be fast and it should be mandatory.

---

**Pitfall 2: No contract versioning on exposed modules**

The tell: a remote team renames a prop, deploys, and the first signal is a user bug report. The team didn't think of their exposed modules as a public API because they're "internal" to the company.

Fix: establish the rule before the first breaking change ships. Exposed modules are public APIs. They are versioned. Breaking changes go through a deprecation + migration window. This is a team agreement, not just a config change. Write it down and link it from the remote's README.

---

**Pitfall 3: Ungoverned shared dependency ranges**

The tell: teams independently bump the React major version in their own apps. Each team's app works fine. The federated integration produces `Invalid hook call` only when a user navigates from a page served by the host to a section served by a remote — or more confusingly, only for users who happen to lazy-load a remote after a certain point in their session.

Fix: treat shared framework runtimes as a platform-level concern. One place defines the allowed version range. Teams opt into upgrades together. Minor bumps are fine to float; major bumps require coordination. If you have a platform engineering team, this is their responsibility. If you don't, appoint a federation steward.

---

**Pitfall 4: Mutable / non-content-addressed deploys**

The tell: you deploy a new remote. In-flight user sessions start getting chunk 404 errors. Your deployment pipeline uploads new files to the same key names as the old files, overwriting them. Or it deletes files not present in the new build. Either way, a client holding a reference to an old filename gets a 404.

Fix: content-address your chunk outputs (Webpack and Rspack do this by default with `[contenthash]` in the filename template — verify this is enabled). Configure your deployment pipeline to add new artifacts without deleting old ones. Serve chunks with `Cache-Control: public, max-age=31536000, immutable`. This is a deploy pipeline configuration change, not a code change.

---

**Pitfall 5: Trusting the CDN cache for remoteEntry**

The tell: a remote team deploys a fix. Users continue to see the broken behavior for an unexpectedly long time. Investigation reveals the CDN is serving a cached copy of the old remoteEntry with a long max-age. The fix is deployed but unreachable.

Fix: remoteEntry must be served with `Cache-Control: no-cache` (or `max-age=0, must-revalidate`). It is a mutable pointer file, not an immutable artifact. It must be fresh on every load. The performance cost is one small HTTP request that either returns 304 Not Modified or the new entry. This is negligible. Never apply long-lived cache headers to the entry file.

---

**Pitfall 6: No monitoring on remote entries, no alerting on deploy failures**

The tell: a remote entry file starts returning 404 after a misconfigured deploy. No alert fires. The first signal is a user support ticket hours later. By then, many users have seen a broken experience.

Fix: add synthetic monitoring to every remoteEntry URL in every environment. A monitor that fires an HTTP GET every minute and alerts on non-200 responses costs effectively nothing and gives you a detection window measured in minutes rather than hours. Add this to your deploy runbook: a new remote's entry URL must be registered in monitoring before the remote is considered deployed. Treat remoteEntry availability as a service-level indicator.

---

## Terms Used

**blast radius**: The scope of breakage from a given failure — how many users are affected, how much of the UI is unavailable, and whether the failure is isolated to a section or cascades to the full page.

**breaking change**: A modification to an exposed module's public interface — prop names, function signatures, return shapes, exported object structure — that causes existing callers to fail or behave incorrectly without any change on their side.

**cache invalidation**: The process of ensuring that a caching layer (CDN, browser cache) serves fresh content after the underlying resource changes. For federation, this is the split between mutable entries (which must not be cached long) and immutable chunks (which should be cached indefinitely).

**chunk 404**: A network error where a dynamically loaded JavaScript chunk file referenced by a remoteEntry cannot be found at its expected URL, typically because the deploy pipeline deleted it or because a stale entry references a filename from a prior build.

**content-addressed chunk**: A JavaScript bundle file whose filename includes a hash of its content, ensuring that the filename uniquely identifies the content and that any change in content produces a new filename. Enables safe indefinite caching.

**contract versioning**: The practice of treating an exposed module's interface as a versioned public API, with explicit versions for breaking changes and migration windows for consumers.

**CORS (Cross-Origin Resource Sharing)**: A browser security mechanism that requires servers to explicitly permit script fetches from origins other than their own via `Access-Control-Allow-Origin` headers. Relevant to federation because remotes are typically served from different origins than the host.

**deploy skew**: The condition where a host application and one or more of its remotes are running different versions simultaneously. The steady state of multi-team independent deployment, not an edge case.

**exposed contract**: The public interface of an exposed module — its exported types, prop shapes, function signatures — that consuming hosts depend on and that must be treated as stable across independent deployments.

**exposed module**: A module that a remote declares in its `exposes` config, making it importable by hosts at runtime via the remote's share scope.

**failure layer**: The point in the federation stack at which a failure surfaces: network layer (CORS, 404), module-load layer (chunk missing, entry unreachable), or application layer (runtime error, silent wrong render).

**health check**: An automated, low-overhead request to a service endpoint — in this context, a periodic HTTP GET to the remoteEntry URL — used to verify availability before users report failures.

**immutable deploy**: A deployment strategy where build artifacts, once published, are never overwritten or deleted. New deploys add new artifacts; old artifacts remain available for clients that reference them.

**Invalid hook call**: A React error indicating that a hook was called using a different React instance than the component rendering it, the most common symptom of shared-version drift when React is duplicated in the share scope.

**mitigation**: An architectural, operational, or configuration practice that either prevents a failure mode from occurring or reduces its blast radius when it does occur.

**remoteEntry**: The primary artifact a remote exposes — a small JavaScript file that acts as a manifest and bootstrap for the remote's share scope and exposed modules. It is fetched by the host at runtime to initiate federation.

**share scope**: The runtime namespace in which federated applications negotiate and share singleton dependency instances. All participants (host and remotes) contribute to and consume from a named share scope, typically `"default"`.

**shared-version drift**: A condition where different remotes in a federation have declared or deployed incompatible versions of a shared singleton dependency, causing version negotiation in the share scope to fail or produce a degraded result.

**singleton**: A shared dependency configured with `singleton: true`, meaning only one instance of it is allowed in the share scope regardless of how many federation participants declared it.

**stale remoteEntry**: A cached copy of a remoteEntry file that references chunk filenames from a prior build, served to clients after a new deploy has rotated those chunk filenames. Causes chunk 404 errors for affected clients.

**synthetic monitoring**: Automated, scripted tests that continuously make real requests to production endpoints (such as remoteEntry URLs) to detect failures faster than user reports would.

**tell**: The observable symptom — in the browser console, network tab, or application UI — that identifies which specific failure mode is active, as distinct from other failure modes with similar surface-level symptoms.

**version negotiation**: The process by which Module Federation's runtime resolves which version of a shared dependency to use when multiple participants have contributed different versions to the share scope, governed by requiredVersion and strictVersion settings.

---

## Going Deeper

**Read:**

The failure modes in this lesson are best studied by reading distributed systems literature alongside federation documentation. The fallacies of distributed computing (L. Peter Deutsch et al.) enumerate eight assumptions that engineers make about networks that are always wrong. Every one of them applies to federation: the network is not reliable, latency is not zero, bandwidth is not infinite, the network is not secure, topology does not change, there is not one administrator, transport cost is not zero, and the network is not homogeneous. Reading these in the context of federation will sharpen your mental model considerably.

For the contract versioning mitigation (Failure Mode 2), read about semantic versioning and particularly about the distinction between a library's public API and its internal implementation. Your exposed modules are libraries. The SemVer specification's definition of a public API applies directly.

**Practice:**

Build a three-app federation: a host and two remotes. Deliberately introduce each failure mode one at a time using the skew reproduction recipe in the workflow. For each, confirm your error boundaries catch it gracefully. Then add: a synthetic monitor script that pings both remoteEntry URLs, a contract test in the host's test suite that imports the remote and asserts prop shapes, and a deploy script that retains old build artifacts instead of deleting them. You now have a federation setup that is genuinely production-ready in ways that most first implementations are not.

**Bridge to Rung 8 — Types, Observability, and Sourcemaps:**

Rung 7 identified that breaking contract changes (Failure Mode 2) are the hardest to detect because they can produce silent wrong renders rather than hard errors. Rung 8 addresses this directly with two complementary tools.

First: type sharing. When a remote distributes its exported TypeScript declaration files (`.d.ts`) alongside its remoteEntry, the host's TypeScript compiler can statically check that it is calling the correct interface. A prop rename in the remote becomes a compile-time type error in the host before either artifact is deployed. This eliminates the class of undetected breaking changes that only surface at runtime.

Second: observability. When a federated error does reach runtime — whether from a contract violation, a version negotiation failure, or a network problem — the stack trace in your error monitoring tool points at a minified chunk from an unknown remote at an unknown version. Rung 8 covers how to serve sourcemaps for federated chunks, how to tag errors with the remote's name and build ID at the error boundary, and how to make a stack trace from a federated error as readable and attributable as one from a monolith. The combination of types (catching contract breaks early) and observability (making runtime failures debuggable) is what separates a federation that a team can confidently operate from one that is a production mystery.
