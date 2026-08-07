# Module Federation: Tools

> The instrument panel for a UI that is secretly a distributed system — what to look at when a remote refuses to load, drifts a version, or white-screens someone else's page.

Module Federation gives you almost no purpose-built "tools" in the CLI sense, and that is exactly the trap. The mechanism hides inside a bundler plugin, and the failures surface as ordinary-looking browser errors three layers away from the cause. A staff engineer's toolbox here is therefore a deliberate assembly of general-purpose instruments — the Network panel, the share-scope registry, the manifest, the runtime plugin hook — pointed at federation-specific questions. This page is about pointing them well. If the vocabulary here (host, remote, `remoteEntry`, share scope, singleton, manifest) is unfamiliar, climb [the concepts ladder](./concepts.md) first; the tools only make sense once you hold the host→remoteEntry→exposed-module request sequence in your head.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
|---|---|---|
| Browser Network panel | Did the `remoteEntry` and its chunks actually load, from where, with what cache headers and status? | First move for any "remote won't render" symptom |
| The share scope registry (`__webpack_share_scopes__.default`) | Which version of each shared dependency actually resolved at runtime, and is there more than one? | "Invalid hook call," dead context, singleton drift |
| The MF2 manifest / `remoteEntry` contents | What does this remote claim to expose, what does it require, what build is it? | Contract mismatch, "module not found across the boundary" |
| Runtime plugins (MF2 `init` hooks) | Instrumentation and interception at every remote load — timing, provenance, URL override, header injection | Setup-time observability; per-environment URL and auth control |
| Error boundary + error reporter (Sentry-class) | Which remote, which version, which sourcemapped line threw in production? | Any production remote failure you did not watch happen |
| Build-time config (`ModuleFederationPlugin` `shared`/`exposes`/`remotes`) | What sharing, exposure, and version discipline did we actually declare? | Version negotiation surprises; "why is React bundled twice" |
| Type distribution (MF2 type plugin / published `.d.ts`) | Is the exposed contract actually type-checked at the consumer? | Silent breaking changes that ship without a build error |
| Synthetic monitoring / health checks | Is every remote reachable and serving a valid entry right now, independent of user traffic? | Continuous; the tripwire before users find the outage |

---

## Core tools, deeply

### The browser Network panel

**What it is.** The single most load-bearing instrument in federation debugging, because every federated import is a network call and the Network panel is where network calls become visible. It shows you the `remoteEntry` request, its status, its response headers, and then the cascade of chunk requests the container triggers when the host asks for an exposed module.

**How a staff engineer actually uses it.** Not to confirm "the request happened" — to read the *shape* of the cascade against the mental model. You know the sequence must be: entry loads (200, correct origin, correct content-type), then the container's chunks load, then the shared-dependency chunks resolve. When a remote fails to render, you are looking for exactly where that cascade breaks and what the break *means*. An entry that 200s but whose chunks 404 is the signature of stale-entry-vs-fresh-chunk skew — the CDN served yesterday's entry pointing at filenames today's deploy already rotated away. An entry that never fires at all means the host code path never reached the load, which points you back into host logic, not the remote. You are also reading cache headers on the entry specifically, because the entry is the one mutable file in a content-addressed deploy and getting its caching wrong is a top-three production failure.

**One power move.** Filter to the remote's origin and reload with the cache disabled, then compare the entry's response body (or its referenced chunk names) against what the remote's *current* deploy actually serves. If they disagree, you have caught deploy skew red-handed without touching a debugger — the entry the browser got is not the entry the remote is publishing.

**Blind spot.** The Network panel cannot tell you *why* two Reacts ended up on the page. It shows you that two React chunks loaded; it cannot show you that the share scope failed to negotiate a singleton. For that you need the share scope registry. Network tells you what crossed the wire, never what the runtime did with it.

### The share scope registry

**What it is.** The runtime registry where every container offers its versions of shared packages and consumers resolve against what is present. On a Webpack build it is reachable in the console as `__webpack_share_scopes__.default` after sharing has initialized; the MF2 runtime exposes the same concept through its runtime API. This is the ground truth for the entire class of "why are there two copies" bugs.

**How a staff engineer actually uses it.** When you see "Invalid hook call," a context provider that renders but whose consumers get the default value, or an `instanceof` that fails across the boundary, you do not guess — you inspect the scope and count copies. You are asking: for `react`, how many versions are registered, which one resolved, and did the remote get the shared singleton or fall back to its own bundled copy? A single entry that both host and remote point at is the healthy state; two entries, or a remote resolving to a version the host never offered, is the disease. This is also where you confirm the *ordering* hazard on dynamic remotes: if sharing was not initialized before the remote loaded, the scope will show the remote never found the singleton and bundled its own.

**One power move.** Reproduce deploy skew locally by running the host against a remote built on a deliberately bumped shared version, then read the scope to watch negotiation resolve — or fail. This turns the abstract "what happens when versions drift" into a concrete, observable outcome you can point a team at, and it is the only honest way to test the steady state of a multi-team deployment before it hits production.

**Blind spot.** The scope tells you what resolved, not what *should* have. It cannot tell you the two teams disagree on intent — that one meant React 18 to be a strict singleton and the other treated it as tolerant. That intent lives in the `shared` config and the governance around it, not in the runtime registry.

### The MF2 manifest and the `remoteEntry`

**What it is.** The remote's public contract in file form. The bare `remoteEntry` is the minimal container descriptor — name, exposed modules, shared declarations. The Module Federation 2.0 manifest is a richer descriptor layered on top, carrying enough metadata for tooling (type generation, richer runtime resolution, provenance) to work against. Reading it is how you answer "what does this remote actually claim about itself."

**How a staff engineer actually uses it.** When a cross-boundary import fails with a module-not-found or a shape mismatch, you go to the source of truth rather than trusting the host's assumptions. Does the exposed map actually contain the key the host is importing? Did a remote deploy silently drop or rename an expose? What shared versions does this build require, and do they match what the host offers? You treat the manifest the way a backend engineer treats an OpenAPI spec — the declared contract you diff against the observed behavior. When a team swears "we didn't change anything," the manifest from the live deploy versus the manifest the host expected settles it.

**One power move.** Diff the live manifest against the last-known-good one across a suspected bad deploy. A vanished expose key, a widened requirement range, or a bumped shared version jumps out immediately and localizes a contract break to the exact remote and the exact field — no bisection required.

**Blind spot.** The manifest describes intent and declaration, not runtime reality. A remote can declare it exposes a component and still throw on evaluation because of a bug in that component's code. The manifest says "I offer this"; it cannot say "and it works."

### Runtime plugins (MF2 init hooks)

**What it is.** The Module Federation 2.0 runtime accepts plugins that hook the lifecycle of remote loading — you get injection points around resolution and load. This is the one genuinely federation-native instrument, and it is where the observability and control that federation otherwise lacks gets added deliberately.

**How a staff engineer actually uses it.** Not as an afterthought during an incident, but as installed plumbing. You use the hook points to tag every remote load with its name and build id so downstream errors carry provenance, to time each load so a slow remote shows up as a metric rather than a user complaint, to override remote URLs per environment so one host artifact serves staging and production, and to inject auth headers on remote fetches where the entry sits behind a gate. The staff insight is that federation gives you a *place* to inject cross-cutting behavior across every boundary at once — the equivalent of middleware for a distributed frontend — and that place should be populated before you need it.

**One power move.** Wire load-time attribution in a runtime plugin so that the moment a remote loads, its name and version are stamped onto the error reporter's scope. Then any exception that remote throws for the rest of that session is automatically attributed — you have pre-solved the "which remote broke" question for every future error, not just the one you are chasing.

**Blind spot.** A runtime plugin runs inside the host's realm, so it can only observe and shape what the host's runtime sees. It cannot reach into a remote's server-side render on a different runtime, and it cannot fix a contract that is wrong — it can pin, override, and instrument, but pinning a broken version to a working one is a mitigation, not a cure.

### The error boundary and a real error reporter

**What it is.** The pairing that converts a remote's failure from a page-wide catastrophe into a contained, attributed report. The error boundary (from [the fallbacks rung](./lessons/L06-loading-fallbacks-error-boundaries.md)) catches the throw and renders a fallback; the reporter (a Sentry-class tool) captures it with the sourcemapped stack and the provenance tags the runtime plugin attached.

**How a staff engineer actually uses it.** As the production truth channel for a system you cannot fully test locally. The boundary keeps one team's bad deploy from white-screening everyone; the reporter answers *which* remote, *which* version, *which* line — the three questions that make a multi-team bug ownable. Without sourcemaps served and uploaded per remote, a production stack trace resolves to minified frames in someone else's bundle and is nearly undebuggable, so the staff engineer treats per-remote sourcemap upload as non-negotiable infrastructure, not a nicety.

**One power move.** Instrument the boundary to report the *failure layer* alongside the error — manifest fetch failed, chunk fetch failed, module threw on evaluation, or version negotiation failed — because each layer implicates a different owner and a different fix, and an error that already knows its layer routes itself to the right team.

**Blind spot.** An error boundary only catches what renders through React's tree. A failure in the load machinery before the component mounts, or an async error outside the render path, can slip past it — which is why the Network panel and synthetic monitoring stay in the kit.

---

## Choosing under pressure

**"A remote won't render."** Network panel first, always. Confirm the entry loaded (status, origin, cache headers) and the chunk cascade completed. The break's location in the cascade tells you whether you are chasing the remote (entry/chunk 404), the host (load never fired), or negotiation (everything loaded, still broken → pivot to the share scope). Starting anywhere else is guessing.

**"Invalid hook call" / dead context / broken `instanceof`.** Skip the Network panel; this is a singleton problem by signature. Go straight to the share scope registry and count copies of the framework runtime. The answer is almost always two Reacts, and the scope shows you which config let the second one in.

**"It works locally but breaks in production."** This is deploy skew until proven otherwise. Diff the live manifest against expectations, check the entry's cache headers in the Network panel for stale-entry-vs-fresh-chunk, and reproduce locally by pointing your host at a remote built on a bumped shared version. Local success is not evidence here — local runs every remote on the same version, which is the one configuration production never has.

**"A remote is intermittently slow or flaky."** Reach for the runtime-plugin timings and synthetic monitoring, not a debugger. You need the pattern across loads, not one stack trace: is a specific remote's entry consistently slow, is it a specific region/CDN edge, is it correlated with that team's deploys? Single-request tools cannot see a distribution.

---

## Setup that pays rent

The staff move in federation is that the incident is not the time to add instrumentation — a distributed frontend that is unobservable at 2 a.m. is a design defect you shipped, not bad luck. Configure these before you need them:

- **Per-remote sourcemaps, served and uploaded.** The single highest-leverage investment. Without it, every production error from a remote is a minified stack in a foreign bundle. With it, errors resolve to real code and real lines. Do this first.
- **Load-time provenance in a runtime plugin.** Stamp remote name and build id onto every load so errors, traces, and slow-load metrics all carry which-remote-which-version automatically. You are pre-answering the only question that matters during a multi-team incident.
- **Error boundaries with layer-aware fallbacks around every remote subtree.** Non-negotiable. One remote's failure must never white-screen the host, and the fallback should distinguish unreachable-remote from broken-remote from version-mismatch because each is a different response and a different alert.
- **Synthetic monitoring / health checks on every `remoteEntry`.** A cheap continuous probe that fetches each entry and validates it, so you learn a remote is down before a user does — and so an entry that starts serving a stale reference trips an alert instead of a support ticket.
- **Type distribution for every exposed module.** The MF2 type plugin (or published `.d.ts`) turns the exposed contract from `any` into a checked interface, so a remote that widens a type or drops a prop produces a build error at the consumer instead of a runtime surprise. Types crossing the boundary *are* the contract; leave them untyped and you have no compile-time contract at all.
- **Governance for shared version ranges.** Not a tool but the substrate the tools report against: someone owns the shared ranges, exposed contracts are versioned like public APIs, and deploy skew is a tested scenario in CI. Without this, the share scope registry just shows you drift you have no authority to fix.

---

## See also

- [Debugging at staff level](./debug.md) — the playbook that puts these instruments in sequence
- [The concepts ladder](./concepts.md) — the mental model the tools point at
- [Micro-frontends](../micro-frontends/_index.md) — the architectural pattern federation most often implements
- [Webpack](../webpack/_index.md) — the bundler that carries `ModuleFederationPlugin`
- [Distributed systems](../distributed-systems/_index.md) — the failure-thinking federation demands, applied to the browser
