# L09 — Deployment Topology, Independent Deploys, and SSR

> **Federation's promise is each shop renovating on its own schedule without closing the mall**: but that promise only holds if the plumbing and signage behind the walls are designed correctly — artifact hosting, URL discovery, cache strategy, rollback paths, and, at the hardest end of the spectrum, server-side rendering with its dual share scopes and hydration hazards.

**Tier:** Expert  ·  **Lesson handle:** A deployment-topology design: artifact hosting, per-environment URL discovery, remote-entry/cache strategy, independent-deploy + single-remote-rollback flow, and either an SSR share-scope plan or a runtime plugin overriding remote URLs per environment.

---

## Intuition

Picture a large urban shopping mall built in the 1980s. The mall itself — atrium, escalators, common lighting grid, fire suppression — is maintained by a single facilities team. Each individual shop tenant is a separate business. When the bookstore wants to remodel, it does not ask the shoe store or the food court to shut down. It does not require the facilities team to demolish and re-pour the atrium floor. It closes its own shutters on a Tuesday night, contractors work through Wednesday, and by Thursday morning there is a new layout behind the same door with the same address.

Module Federation is the lease agreement that makes this possible in software. The host is the mall: it owns the shell, the routing, the navigation chrome, the global layout. Each remote is a shop tenant: it owns its own build pipeline, its own deploy cadence, its own artifact storage. The mall does not bundle the shop's inventory; it just knows the shop's door address, opens it at runtime, and trusts that what is behind it is correct.

But think about what makes the physical mall analogy actually safe. It is not just the lease agreement. It is a whole set of infrastructure decisions: each shop's address is stable and printed on the mall directory (URL discovery). The directory is updated atomically before the shop opens (deploy sequencing). If a shop's renovation goes badly, it can hang a "temporarily closed — back to previous layout" sign without affecting any other shop (rollback). The fire suppression system (the browser runtime) shares pipes with every shop, but the water pressure is regulated so one shop's sprinklers do not flood the neighbours (the share scope and its version negotiation). And if the mall also has a restaurant that pre-plates food for delivery (SSR), the kitchen needs to agree with the dining room about what is on the menu tonight — because a customer who ordered online based on the kitchen's menu but arrives at the dining room to find a different menu is going to be confused and angry (hydration mismatch).

This lesson is about all of that plumbing and signage. Not the lease agreement itself — you signed that in rungs 1 through 4. Not the emergency procedures — you drilled those in rungs 6 through 8. This is expert-level infrastructure design: where do the artifacts actually live, how does the host find them at runtime in every environment, what does an independent deploy actually look like as a sequence of operations, what is the rollback path for exactly one remote, and what does all of this become when you introduce SSR and the Module Federation 2.0 runtime with its manifest and plugin system.

---

## What's Actually Happening

### The topology problem stated plainly

When your team ships a federated frontend, you are not shipping one artifact. You are shipping a constellation of artifacts — one per remote, plus the host — each independently buildable, each independently deployable, each needing to be reachable by the others at the exact moment the browser (or Node.js server) tries to load them. The topology question is: where does each artifact live, and how does each consumer find it?

In a traditional SPA you have one CDN path, one S3 bucket, one Cloudflare distribution, one deploy pipeline. Done. With federation you might have five remotes each owned by a different team, each with its own CDN path, each needing to be discoverable by the host and by each other (in bidirectional federation scenarios). Getting that discovery right in every environment — local dev, CI preview, staging, production, possibly multi-region production — is the central engineering challenge of this rung.

### Artifact anatomy: entry vs. chunks

Every federated remote produces at minimum two categories of output files:

**The remoteEntry** (sometimes called the container entry, manifest entry in MF2, or just the entry) is the small bootstrap file. It declares what the remote exposes, which shared dependencies it carries, and where its async chunks live. It is the shop's door: stable address, small file, loaded first.

**The content-addressed chunks** are the actual code. In a typical Webpack 5 or Rspack build these are hashed by content: `checkout.abc123f.js`. A given hash is immutable — the same hash always means the same bytes. Because they are immutable, they can be cached essentially forever by the browser and the CDN.

The remoteEntry, however, is typically named without a hash (`remoteEntry.js`) so that the host can know its URL ahead of time. This is the mutable part of the artifact set. The entry is rewritten on every deploy to point at the new hashed chunks. This combination — mutable fixed-URL entry, immutable content-addressed chunks — is the dominant pattern in production federated systems, and it has important cache implications we will come back to.

### URL discovery: how the host finds remotes per environment

Rung 5 covered dynamic remotes: the idea that you do not hardcode remote URLs at the host's build time but instead resolve them at runtime. Here we operationalize that.

There are three broad strategies:

**1. Environment-variable injection at build time.** The host build reads `REMOTE_CHECKOUT_URL`, `REMOTE_CATALOG_URL`, etc. from the CI environment and bakes those URLs into the host bundle. Simple. Fast. Terrible for independent deployability: every time a remote changes its URL, you must rebuild the host. Avoid this pattern for anything more than a prototype.

**2. Runtime configuration fetched before federation boots.** The host shell (the thin synchronous script that bootstraps everything) makes a fetch to a config endpoint — something like `GET /api/federation-manifest` or `GET /config/remotes.json` — before calling any federated import. The config endpoint returns a map of remote name to URL for the current environment. The host feeds this into the MF2 `registerRemotes` call or into the manual `__webpack_init_sharing__` / `__webpack_share_scopes__` wiring. The remote URL is determined at runtime, not at build time, so the host artifact never needs to change when a remote redeploys.

This is the pattern that truly unlocks independent deployability. The config endpoint is the mall directory. When a tenant (remote team) redeploys, they update the directory, not the atrium floor.

**3. The MF2 manifest.** Module Federation 2.0 introduces a richer descriptor file — the manifest — that goes beyond the bare `remoteEntry.js`. The manifest is a JSON document that describes the remote's exposed modules, their versioned contracts, metadata about the build, and potentially multiple entry points. A host consuming a manifest can make more informed decisions: does this version satisfy the contract my host was built against? The MF2 runtime's `loadRemote` can consume manifests, enabling richer version pinning and compatibility checking than the raw Webpack 5 plugin offers. Stay qualitative here: the manifest format and its exact fields evolve with the MF2 package versions; what matters architecturally is that the manifest is a richer, queryable descriptor, not just a JS bootstrap file.

### The independent-deploy flow

Here is what an independent deploy of one remote actually looks like as a sequence, given the mutable-entry + content-addressed-chunks pattern:

1. The remote team merges a change and triggers their CI pipeline.
2. CI builds the remote. New hashed chunks are emitted (`feature.d4e5f6.js`). The remoteEntry is rewritten to reference those chunks.
3. The new chunks are uploaded to the CDN / object storage. Because they are content-addressed, uploading them is safe at any time — old consumers requesting old hashes still get old bytes. No one is served a half-baked state.
4. The new remoteEntry is uploaded, overwriting the old one at the fixed URL. This is the atomic commit of the deploy. Before this step, consumers see the old remote. After this step, consumers see the new remote. The window is the time it takes to upload one small file.
5. (Optional but important) The remote team notifies the config endpoint / manifest registry that version N of `checkout-remote` is now live at the same fixed URL. This step is necessary if the host uses a manifest-based discovery system that tracks which version is current.
6. The host discovers the new remote on the next page load or navigation. No host rebuild. No host deploy. No coordination meeting.

Step 4 is where cache headers matter enormously. More on that in Pitfalls.

```mermaid
sequenceDiagram
    participant CI as Remote CI
    participant CDN
    participant Registry as Manifest/config registry
    participant Host

    CI->>CDN: upload new hashed chunks (content-addressed, safe anytime)
    CI->>CDN: overwrite remoteEntry.js at fixed URL (atomic hand-off)
    CI->>Registry: update current version identifier
    Host->>Registry: fetch remote URL on next page load
    Registry-->>Host: URL for the now-current remoteEntry
    Host->>CDN: fetch remoteEntry.js, then referenced chunks
```
*No host rebuild, no coordination meeting — the atomic entry overwrite is the moment consumers switch versions.*

### Single-remote rollback

The rollback story is symmetric with the deploy story, and this is the whole point of keeping previous artifacts around.

When a remote deploy goes badly — a bug is reported, a metric drops, an alert fires — the rollback procedure is:

1. Re-upload the previous remoteEntry (the version that was live before the deploy) to the fixed URL, overwriting the broken one.
2. The previous hashed chunks are already on the CDN; they were never deleted (content-addressed deploys are append-only on the chunk side).
3. Update the manifest registry to point back at the previous version.
4. New requests now get the previous remote. No host involvement. No coordinated rollback across teams.

This is why you must never delete old hashed chunks during or immediately after a deploy. A rollback that requires re-uploading chunks is slower and more error-prone than one that simply swaps the entry pointer. Keep old chunks around for at least the length of your rollback window (typically hours to days depending on your incident SLA).

### Remote-entry cache strategy: the tricky part

The mutable fixed-URL entry is fundamentally at war with aggressive caching. If a CDN or browser caches the old remoteEntry for an hour, a new deploy is invisible to anyone who loaded the old entry recently. They will request the new entry's chunks — which may not match what the old entry references — and get chunk 404s or stale-entry-vs-fresh-chunk corruption.

The canonical solution: **serve the remoteEntry with short or no-cache headers**, while serving the content-addressed chunks with long-lived immutable cache headers. Something in the spirit of:

- remoteEntry: `Cache-Control: no-cache` (or a very short `max-age`, perhaps a few seconds to a minute)
- hashed chunks: `Cache-Control: public, max-age=31536000, immutable`

The no-cache entry means every new page load fetches the freshest entry from the origin. The immutable chunks mean that once a chunk is cached, it is served from cache forever (until the cache is evicted), which is fine because the same hash always means the same bytes.

There is a tradeoff here. `no-cache` on the remoteEntry means an origin hit on every load. For a high-traffic host with many remotes, this can add up. Teams sometimes use short `max-age` values (thirty seconds, a minute) as a compromise — accepting a brief stale window in exchange for reduced origin load. The right value is a function of your deploy frequency and your tolerance for users briefly seeing an old version after a deploy.

The alternative entry strategy: **versioned immutable entries**. Instead of `remoteEntry.js` you publish `remoteEntry.v42.js` or `remoteEntry.2024-06-15T143000.js`. This entry is fully immutable and can be cached aggressively. But now the host (or the config endpoint) must know which version identifier to request. You have traded a cache concern for a coordination concern: something must tell the host which entry URL to use. The manifest registry pattern handles this — the registry maps remote name to the current versioned entry URL, and the host resolves the URL from the registry at runtime. Slightly more infrastructure, but cleaner cache semantics.

### Independent deployability requires contract discipline

A remote team can only deploy alone if the contract it exposes has not changed in a breaking way. This loops back to rungs 7 and 8. If the checkout remote exports a `<CheckoutButton>` component that accepts `{ cartId: string }`, and the remote team changes it to require `{ cartId: string, userId: string }` without a coordinated host update, the deploy is independent in artifact terms but broken in contract terms. The host will load the new remote successfully (no network errors) but the component will behave incorrectly or throw.

Independent deployability is therefore not just an infrastructure property. It is a contract discipline property. The infrastructure enables you to deploy the artifact without coordination. The contract discipline is what makes it safe to do so. Without type sharing (rung 8), without explicit versioning of exposed contracts, and without a defined policy for what constitutes a breaking change, "independent deploy" is a misleading claim.

In practice, expert teams treat their exposed modules like a public API. Additive changes (new optional props, new exports) are non-breaking. Removing or renaming exports, changing required props, changing the behaviour of an existing export — these are breaking and require either a major version bump with a coordinated host upgrade, or a deprecation period where both old and new contracts are exposed simultaneously.

### SSR: raising the bar significantly

Everything above applies to client-side rendering: the host shell loads in the browser, federation happens in the browser, the share scope is a browser-global. SSR complicates every assumption.

When you federate on the server, your Node.js process is loading the same remote modules that the browser will eventually load. The server builds a share scope. The browser builds a separate share scope. These two share scopes need to agree on which version of every shared singleton was used, because the server's rendered HTML and the browser's hydration pass must be consistent.

Consider React, the prototypical singleton. On the server, your Node.js process negotiates a React version with the remote. Say it settles on React 18.2.0. The HTML is rendered with that version's behaviour. The browser loads, initializes its own share scope, and negotiates its own React version. If the browser ends up with a different React version — say a remote's `requiredVersion` pulls in 18.3.0 — then the React instance used for hydration is not the same instance used for rendering. The DOM the server emitted and the virtual DOM the browser wants to produce are built against different instances. Hydration fails. You get mismatches in the console, and potentially subtler runtime bugs where the server-rendered markup is patched over by the client rerender.

This is the dual share scope problem. Two share scopes — server runtime and browser runtime — must independently arrive at consistent negotiation outcomes. The only reliable way to guarantee this is version pinning: both environments must be configured to use the same version. The MF2 manifest and runtime plugin system provide hooks to enforce this, but the configuration responsibility sits with the architecture team.

### Streaming and hydration hazard

Streaming SSR (React 18's `renderToPipeableStream` and similar) adds a further wrinkle. With streaming, the server begins sending HTML to the browser before the full component tree has been rendered. If a federated remote is needed partway through the stream, the server must load that remote (network call to the remoteEntry on the server side) before it can continue streaming that part of the tree.

If the server fetches version N of a remote and begins streaming HTML built against version N, but by the time the browser loads and begins hydration the remote CDN has been updated to version N+1 (a deploy happened during the multi-second stream), the browser will hydrate against version N+1's code while the server-rendered HTML was produced by version N. If those versions have different component output — different DOM structure, different class names, different attributes — hydration mismatches and React's reconciler either patches them over (silent but potentially broken) or throws in strict mode.

This is a real operational hazard, not a theoretical edge case. Its probability increases with deploy frequency and with stream latency. Mitigations:

- Pin the server to a specific remote version via the manifest registry, and only advance that pin as part of a coordinated server restart (not as part of an autonomous client-only deploy).
- Use the MF2 runtime plugin system to lock which remote entry the server-side load resolves to, independent of what the CDN currently serves.
- Accept a brief stale window: the server pins the remote version it resolved at startup and does not re-resolve it on every request. This trades freshness for consistency, which is usually the right tradeoff for SSR.

### The MF2 runtime, manifest, and runtime plugins

Module Federation 2.0 is a rearchitected runtime that was designed with these exactly problems in mind. It ships as a separate package from the Webpack 5 `ModuleFederationPlugin` and also integrates with Rspack and various Vite plugin implementations.

The MF2 runtime is a JS runtime you can initialize programmatically. You call something like an `init` function, passing it the list of remotes and the shared dependencies. This gives you far more control than the static `webpack.config.js` declaration, because you can compute the remote list at runtime — from a fetched config, from a feature flag system, from an A/B test assignment.

The manifest is MF2's richer descriptor. Where the Webpack 5 `remoteEntry.js` is an executable JS file that imperatively declares the container, the MF2 manifest is a structured data document you can read, validate, compare, and process before deciding whether to load the remote. You can check the manifest's declared version against a contract version your host expects, before paying the cost of loading the actual module code.

Runtime plugins are the extensibility layer. A runtime plugin is an object with well-defined hook methods that the MF2 runtime calls at specific points in the resolution and loading lifecycle. Using plugins you can:

- Override the URL of a remote based on the current environment (resolve staging URLs in staging, production URLs in production, localhost URLs in development — all from the same built host artifact).
- Inject authentication headers on remote fetches (useful when remoteEntries are served from authenticated origins, for internal enterprise federations).
- Intercept every `loadRemote` call to add tracing, logging, or synthetic monitoring instrumentation.
- Pin a remote to a specific manifest version and refuse to load a remote whose manifest does not match.
- Redirect a remote load to a fallback origin if the primary origin returns an error.

Stay qualitative about the specific hook names and option shapes — these are evolving and fabricating an API that is wrong is worse than describing the capability class. What matters architecturally is that runtime plugins give you a structured place to put all the environment-specific, security-specific, and observability-specific logic that would otherwise be scattered across the codebase or baked into build-time configuration.

---

## The Workflow (copy this)

This workflow has two tracks. Track A is for teams that already have CSR and want to add topology rigour and rollback. Track B adds SSR. Do Track A fully before adding Track B.

**Step 1 — Inventory your remotes and their current hosting.**
List every remote: its name, its current CDN/bucket path, who owns it, what its remoteEntry URL is in each environment (local, preview, staging, production). If you cannot complete this table, the topology is already undocumented and therefore unmanageable.

**Step 2 — Choose your entry strategy: mutable or versioned immutable.**
For most teams starting out, mutable fixed-URL entries with `no-cache` headers are the right choice — simpler, fewer moving parts. If you have high traffic and want to cache the entry, invest in the manifest registry and versioned entry URLs. Document your decision and the rationale.

**Step 3 — Set the correct cache headers on every artifact.**
Work with whoever owns your CDN or object storage. Verify with browser DevTools and `curl -I` that remoteEntries return `Cache-Control: no-cache` (or your chosen short `max-age`) and that hashed chunks return `Cache-Control: immutable`. Do not skip this step; wrong cache headers are the root cause of a large fraction of federated frontend production incidents.

**Step 4 — Build your URL-discovery mechanism.**
Write the config endpoint (or adopt the MF2 manifest registry pattern). Define its schema: for each remote, it returns a URL and optionally a version identifier. Wire the host to fetch this config before any federated import executes, and to pass the resolved URLs to `registerRemotes` or equivalent. Deploy the config endpoint to each environment and verify it returns the right URLs.

**Step 5 — Write the independent-deploy runbook.**
Document, step by step, what a remote team does to deploy a new version. Include: where to upload chunks, where to upload the entry, how to update the config endpoint, how to verify the deploy succeeded (health check, smoke test), how long to wait before considering the deploy stable. This runbook should be runnable by any engineer on the remote team without coordination with any other team.

**Step 6 — Write the single-remote rollback runbook.**
Document, step by step, how to roll back exactly one remote to its previous version without touching any other remote or the host. Include: where the previous entry is stored (answer: it should still be in artifact storage, never deleted), the steps to re-upload it, how to update the config endpoint, how to verify the rollback took effect. Test this runbook in staging before you need it in production.

**Step 7 (Track B only) — Map your SSR share scope.**
List every shared singleton used in your application. For each one, determine: (a) which version the server runtime should use, (b) which version the browser runtime should use, and (c) whether these are guaranteed to be the same. If they are not guaranteed, plan the pinning mechanism — whether that is a version constraint in the shared config, a manifest check in a runtime plugin, or a server-startup registry read.

**Step 8 (Track B only) — Address the streaming hydration hazard.**
Decide your policy: does the server pin the remote version it resolved at startup, or does it re-resolve on every request? Document the tradeoff (freshness vs. consistency). Implement the chosen policy, either via manifest pinning or via a runtime plugin that locks the server-side remote URL for the lifetime of a server process.

**Step 9 — Validate with a controlled chaos exercise.**
With the full topology in place, simulate: (a) a remote deploy mid-session (does the next navigation load the new version cleanly?), (b) a remote entry returning 500 (does the error boundary catch it?), (c) a rollback (does the previous version appear without touching the host?), and (d) if SSR, a remote deploy during a streaming response (is there a hydration mismatch?). Fix any failures before declaring the topology production-ready.

---

## Produce the Artifact

Below is a generic topology design document template. Fill it in for your system. Below it is a generic runtime plugin sketch showing the structural pattern for environment URL overriding and attribution logging.

```markdown
# Federation Topology Design

## Remotes inventory

| Remote name | Owner team | CDN base URL (prod) | CDN base URL (staging) | Entry filename | Entry cache policy |
|-------------|------------|---------------------|------------------------|----------------|--------------------|
| checkout    | Payments   | https://cdn.example.com/checkout/ | https://cdn-staging.example.com/checkout/ | remoteEntry.js | no-cache |
| catalog     | Discovery  | https://cdn.example.com/catalog/  | https://cdn-staging.example.com/catalog/  | remoteEntry.js | no-cache |
| auth        | Platform   | https://cdn.example.com/auth/     | https://cdn-staging.example.com/auth/     | remoteEntry.js | no-cache |

## Entry strategy

Decision: [mutable fixed-URL | versioned immutable]
Rationale: [e.g. "low traffic, simplicity preferred; revisit if cache origin hits become a concern"]

## Chunk cache policy

All content-addressed chunks: Cache-Control: public, max-age=31536000, immutable
Verification command: curl -I <chunk URL> | grep Cache-Control

## URL discovery mechanism

Mechanism: [runtime config fetch | MF2 manifest registry | build-time env var injection]
Config endpoint: GET /api/federation-config
Response schema:
{
  "remotes": {
    "checkout": { "url": "https://...", "version": "1.4.2" },
    "catalog":  { "url": "https://...", "version": "3.1.0" }
  }
}
Environment resolution: config endpoint is environment-aware; same host artifact deploys everywhere.

## Independent-deploy runbook (per remote team)

1. Build the remote: outputs hashed chunks + new remoteEntry.js
2. Upload hashed chunks to CDN base URL (safe at any time — content-addressed)
3. Upload remoteEntry.js to CDN base URL (atomic hand-off point)
4. Update config endpoint to reflect new version identifier
5. Smoke test: load the host in a browser, navigate to a route that uses this remote, verify
6. Monitor error rate for [N] minutes; if clean, deploy is stable
7. Do NOT delete previous hashed chunks

## Single-remote rollback runbook

1. Retrieve previous remoteEntry.js from artifact storage (it is never deleted)
2. Upload previous remoteEntry.js to CDN base URL, overwriting current
3. Update config endpoint to reflect previous version identifier
4. Smoke test: verify host loads previous remote behaviour
5. File incident ticket; do not delete rollback artifacts until post-mortem

## SSR share scope plan (if applicable)

Shared singletons: [list: React, ReactDOM, react-router, global-state-lib, ...]
Server runtime version pins:
  React: 18.2.0 (pinned via manifest check)
  ReactDOM: 18.2.0 (same pin)
Browser runtime version pins:
  React: 18.2.0 (same, enforced via requiredVersion + strictVersion in shared config)

Streaming hydration policy:
  Server pins remote version at process startup via registry read.
  Remote version advances only on server restart, not on remote CDN update.
  Acceptable freshness lag: [e.g. up to one deploy cycle, ~N minutes]

Hydration mismatch monitoring:
  Track React hydration error events in analytics; alert if rate exceeds threshold.
```

```javascript
// runtime-plugin-sketch.js
// Generic MF2 runtime plugin pattern — structure only, not a copy-paste API reference.
// Actual hook names and signatures vary with MF2 version; consult the MF2 docs.

const environmentUrlPlugin = {
  // Called when the runtime resolves the URL for a remote entry.
  // Hook gives you: the remote name, the default URL, and the current resolution context.
  // Return a (possibly modified) URL string, or call the original resolver.
  resolveRemoteUrl({ remoteName, defaultUrl, env }) {
    const overrides = getRemoteConfig(); // your runtime config fetch result
    if (overrides[remoteName]) {
      return overrides[remoteName].url;
    }
    return defaultUrl;
  },

  // Called after a remote is successfully loaded.
  // Use for attribution: tag the load with the remote name and resolved version
  // so that downstream errors carry provenance.
  afterRemoteLoad({ remoteName, resolvedVersion, entry }) {
    window.__federationProvenance = window.__federationProvenance || {};
    window.__federationProvenance[remoteName] = {
      version: resolvedVersion,
      loadedAt: Date.now(),
    };
    // also push to your observability pipeline
    observability.trackRemoteLoad({ remoteName, resolvedVersion });
  },

  // Called when a remote load fails.
  // Use to trigger fallback logic, alerting, or synthetic monitoring pings.
  onRemoteLoadError({ remoteName, error }) {
    alerting.remoteLoadFailed({ remoteName, error: error.message });
    // Return a fallback module or re-throw to let the error boundary handle it
    throw error;
  },
};

// Registration pattern (qualitative — actual init API varies with MF2 version)
// mfRuntime.init({
//   remotes: [...],
//   shared: [...],
//   plugins: [environmentUrlPlugin],
// });
```

---

## Pitfalls

**Pitfall 1: Mutable entries with aggressive cache headers**

The tell: after a remote deploy, some users continue to see the old behaviour for much longer than expected, or you see chunk 404 errors in your error monitoring shortly after a deploy.

Fix: Audit your CDN configuration for remoteEntry files specifically. Ensure they are served with `Cache-Control: no-cache` or a very short `max-age`. Content-addressed chunks should have long-lived immutable headers; entry files must not. Run `curl -I <remoteEntryUrl>` from CI as a post-deploy smoke test to assert the headers are what you expect.

**Pitfall 2: No single-remote rollback path**

The tell: a broken remote deploy requires a host rebuild or a full multi-team coordination call to revert. The incident resolution time is measured in hours rather than minutes.

Fix: Design the rollback path before the first production deploy, not after the first production incident. Artifact storage must retain previous remote entries. The config endpoint must support atomic version pointer updates. Practice the rollback in staging at least once per team per quarter.

**Pitfall 3: Non-content-addressed chunks on a mutable path**

The tell: after a rollback, some users get a mix of old and new chunk files, resulting in runtime errors or blank panels. The issue is inconsistent: it depends on what each user has in their browser cache.

Fix: Ensure your build tool emits content-addressed filenames for all async chunks (this is the default in Webpack 5 with `[contenthash]` in the chunk filename template, but can be accidentally disabled). Never deploy new code at a path that previously held different code without a cache bust.

**Pitfall 4: Sharing a singleton across server and client without handling the dual scope**

The tell: in an SSR application, you see `Invalid hook call` errors, React context consumers getting `undefined`, or hydration warnings despite the server and client rendering the same component.

Fix: Map every shared singleton used in SSR and enforce consistent version resolution on both server and client sides. Use `strictVersion: true` in the `shared` config for singletons like React and ReactDOM to make version mismatches fail loudly during negotiation rather than silently during runtime. For the server side, initialize the share scope once at startup and treat it as immutable for the lifetime of the process.

**Pitfall 5: Server/client version skew causing hydration mismatch**

The tell: React hydration error events appear in your analytics shortly after a remote deploy. The errors correlate with deploys and disappear when the server is restarted (because restarting pins the server to the new version, making it consistent with the browser again).

Fix: Implement version pinning on the server side so that the server does not silently upgrade its view of a remote's version mid-process. If you use streaming SSR, the server must commit to a specific remote version at stream start and not re-negotiate mid-stream. Consider the MF2 runtime plugin's resolution hook to lock the server-side URL to whatever the manifest registry says is the stable pin for the current server generation.

**Pitfall 6: Using runtime plugins to paper over a missing contract**

The tell: a runtime plugin is growing in complexity, adding special-case version overrides and compatibility shims for specific remote/host version pairs. The plugin is becoming a compatibility matrix in code.

Fix: This is a symptom of contract debt accumulating in the plugin instead of being addressed at the source. Runtime plugins are for infrastructure concerns — URL override, auth injection, observability. They are not the right home for business logic about which versions are compatible with which. If you find yourself writing `if remoteName === 'checkout' && version === '2.x' then shim this prop` in a plugin, stop: go fix the contract, add a deprecation period, coordinate the breaking change, and use the plugin for what it is designed for.

---

## Terms Used

**remoteEntry**: The small bootstrap file emitted by a remote build. It declares the remote's exposed modules, shared dependencies, and chunk locations. Served at a fixed URL; consumed first by any host that wants to use the remote.

**content-addressed chunk**: A JS chunk whose filename includes a hash of its content (e.g. `feature.abc123.js`). Because the filename changes whenever the content changes, these chunks are fully immutable and can be cached indefinitely. They form the bulk of a remote's deployed output.

**independent deployability**: The property that a remote team can build, deploy, and roll back their remote without coordinating with the host team or any other remote team. The central business case for Module Federation.

**manifest (MF2)**: A structured JSON descriptor produced by the Module Federation 2.0 build tooling. Richer than the bare remoteEntry.js, it includes metadata about exposed modules, version information, and build provenance. Enables the host to inspect a remote's contract before loading the module code.

**MF2 runtime**: The Module Federation 2.0 runtime library, initialized programmatically. Provides `loadRemote`, `registerRemotes`, and a plugin system for extending the resolution and loading lifecycle.

**runtime plugin**: An object with hook methods that the MF2 runtime calls at defined points (URL resolution, post-load, error). Used to inject environment-specific URL overrides, auth headers, observability instrumentation, or version pinning logic.

**dual share scope**: The situation in SSR where the server runtime and the browser runtime each independently initialize and negotiate their own share scope. The two scopes must arrive at consistent version choices for singletons or hydration will mismatch.

**SSR (Server-Side Rendering)**: Rendering the application's HTML on the server (a Node.js process) before sending it to the browser. When used with Module Federation, the server must load remote modules at request time or startup, creating a server-side share scope distinct from the browser's.

**hydration**: The process by which the browser's React (or equivalent framework) attaches event handlers and reconstitutes component state against the HTML that the server rendered. If the server and client used different code to produce the markup, hydration mismatches occur.

**hydration mismatch**: A condition where the DOM structure or attributes the server rendered disagree with what the client's React wants to produce. Can cause React to throw errors, patch over differences silently (with potential runtime bugs), or degrade to a full client-side rerender.

**streaming**: In SSR, sending the HTML response to the browser incrementally as the server renders the component tree, rather than waiting for the full render to complete before sending. Introduced by React 18's `renderToPipeableStream` and equivalent APIs.

**version pinning**: The practice of locking a dependency to a specific version rather than a range, to guarantee consistency across environments or across server/client share scopes.

**loadRemote**: The MF2 runtime API for loading a remote module by name at runtime. Handles discovery, fetch, share scope initialization, and returns the resolved module.

**registerRemotes**: The MF2 runtime API for telling the runtime about available remotes and their URLs. Called before any `loadRemote` invocations, typically with the result of a runtime config fetch.

**stale remoteEntry**: A cached copy of a remoteEntry file that no longer matches the chunks currently on the CDN. Occurs when the entry is cached too aggressively and a deploy lands while the old entry is still being served. Can cause chunk 404 errors.

**immutable deploy**: A deploy strategy where every artifact, including the entry file, is content-addressed and therefore immutable. Requires an external registry or manifest to tell the host which entry URL is current.

**cache invalidation**: The process of making a CDN or browser cache serve fresh content instead of a previously cached version. With mutable entry files, this is controlled via cache headers. With immutable entry files, it is controlled by updating the URL registered in the discovery mechanism.

**deploy skew**: The period during a rolling deploy when different users or server instances are running different versions of the same remote. Normal and expected, but must be managed: the host must be able to tolerate the previous and next remote version simultaneously.

**error attribution**: The practice of tagging runtime errors with the name and version of the remote that produced them, so that a federated stack trace can be traced back to the specific team and build responsible.

**build id**: A unique identifier for a specific build artifact, distinct from the semantic version. Used in observability to correlate errors with the exact build that introduced them.

**TTFB (Time to First Byte)**: The latency between the browser sending an HTTP request and receiving the first byte of the response. Relevant in SSR contexts: remote fetches on the server path add to TTFB if not handled carefully.

**Conway's Law**: The sociological observation that a system's architecture tends to mirror the communication structure of the organization that built it. In a federation context: independent remotes reflect and are sustained by independent teams. If the team topology does not support independent ownership, the technical independence will erode.

---

## Going Deeper

**Read:**
- The Module Federation 2.0 documentation (the `@module-federation/core` package repository) covers the runtime init API, the manifest format, and the plugin hook lifecycle qualitatively. Read the conceptual sections first; the API reference is dense and version-sensitive.
- The Webpack documentation on output filenames and `[contenthash]` — understanding content-addressed outputs is prerequisite to understanding why the mutable-entry/immutable-chunks pattern is safe.
- React's documentation on `renderToPipeableStream` and the Suspense SSR architecture — you cannot design a safe federated SSR system without understanding how the streaming pipeline works at the framework level.
- Writing on CDN cache-control semantics, particularly the distinction between `no-cache` (must revalidate with origin) and `no-store` (never cache at all) and `max-age=0` (expired immediately, may revalidate) — these are meaningfully different and the wrong one can hurt performance or correctness.

**Practice:**
- Set up a local federation with two remotes and a host. Deploy the remotes to two different local static servers. Write a tiny Node.js config endpoint that serves their URLs. Update the remote entry, re-serve it, and watch the host pick up the change without rebuilding.
- Simulate a stale-entry scenario: serve the remoteEntry with a long `max-age`, deploy new chunks, and observe the chunk 404. Fix the cache headers and observe the clean deploy. This muscle memory is worth more than any amount of reading.
- Implement a minimal MF2 runtime plugin that logs every `loadRemote` call with the remote name and timestamp. Extend it to read from a `window.__remoteOverrides` map so you can override URLs from the browser console without rebuilding. This is the skeleton of the environment-override plugin pattern.
- If you have an SSR setup: deliberately introduce a version skew between the server's share scope and the browser's. Observe the hydration mismatch. Then add `strictVersion: true` to the shared config and observe the hard failure. Understand which failure mode is preferable for your system.

**Bridge to Rung 10:**
Rung 9 has been entirely about making federation work correctly and safely at production scale. You now know how to design the topology, execute independent deploys, roll back one remote without touching another, and manage the SSR complexity. You have the expert's operational picture.

Rung 10 asks a different question: given everything you now know about the complexity of this system — the cache strategy, the dual share scopes, the contract discipline, the rollback runbooks, the runtime plugins, the observability infrastructure — when is all of this actually worth it?

The answer is not "always." Federation is a distributed-systems tax. You pay it in operational complexity, in coordination overhead at the contract boundary, in the cognitive load of understanding what is running where in any given environment. The tax is worth paying exactly when you need independent deployability across teams that genuinely cannot coordinate their deploy cadences — and not one rung sooner.

Rung 10 is the architect's judgment layer: the explicit decision framework for when to adopt federation, when to stay with a modular monolith or build-time composition, and crucially — what the unwind signals look like if you adopted federation and the team topology changed such that it is no longer earning its keep. That is the master rung: not how to operate federation, but how to decide whether to.
