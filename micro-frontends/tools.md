# Micro-Frontends: Tools

> The instrument panel for a system no single team fully sees — what to reach for when the seam between independently deployed UIs starts to hurt.

Micro-frontends are an organizational pattern with a build step, so the "tools" here are not one CLI. They are the instruments that let you *see across a boundary the type checker cannot see*: the bundler that federates code, the network tab that shows a remote failing to load, the analyzer that catches a duplicated framework runtime, the observability stack that stitches one user session back together across slices owned by different teams, and — just as much — the written contract and the drift-detection gate that are tools in the staff sense even though they never run in a terminal. The through-line is this: almost every failure in this domain is a *runtime, cross-team* failure, so your tooling job is to buy back the visibility that independent deployment took away.

---

## The toolbox at a glance

| Tool | What question it answers | When to reach for it |
| --- | --- | --- |
| Bundler federation config (Module Federation / equivalent) | "What does the host share, what does each remote expose, and which deps are singletons?" | Any time the shared-dependency list or expose surface changes; first stop when a remote won't load |
| Browser Network tab + `remoteEntry` inspection | "Did the remote's entry file actually load, from where, and at what version?" | The moment a slice renders blank or throws on mount |
| Bundle analyzer (per-remote + whole-product) | "Is a shared dependency duplicated across remotes instead of shared once?" | Before you ship; whenever total bundle weight creeps or a singleton misbehaves |
| The written shell↔remote contract | "What is *supposed* to cross this boundary, and at what version?" | Before building the boundary; first artifact you re-read when integration breaks |
| Contract tests (consumer/provider) | "Does each side still honor the seam without a full E2E run?" | In CI on every remote and shell change — the seam guard |
| Distributed tracing + session correlation (trace context across the seam) | "What did this one user experience across all the remotes they touched?" | Setup-ahead; indispensable during any cross-remote incident |
| Error attribution / boundary-scoped error reporting | "Which remote actually produced this error?" | Setup-ahead; the first question in any prod incident |
| Version/manifest inventory (what's live together) | "Which versions of which remotes and singletons are in production right now?" | During version-skew incidents; part of every deploy |
| Integration smoke tests | "Does the assembled product still boot and navigate?" | In CI post-deploy, as a thin guard over the whole |
| Visual-regression gate | "Has a remote drifted visually from the design system?" | Continuous, run by the platform team — detect drift before users do |

---

## Core tools, deeply

### Bundler federation config (Module Federation and its kin)

**What it is.** The build-time declaration that turns a plain app into a host or a remote: what a remote *exposes*, what a host *consumes*, and — the part that actually matters — the `shared` dependency map that says which packages must be singletons and what version range each side will tolerate. It is the executable form of a chunk of the [shell↔remote contract](./lessons/L05-the-shell-and-remote-contract.md).

**How a staff engineer actually uses it.** Not as a copy-paste webpack incantation. You treat the shared-dependency map as the most dangerous file in the repo, because it is where singleton negotiation lives, and singleton failures are the signature bug of this whole domain (see [debug.md](./debug.md)). You keep the shared list *small and deliberate* — the framework runtime, the router, maybe the design system — and you refuse to add to it casually, because every entry you mark shared is a coordination point you now have to keep versions compatible across. You review changes to this map the way you'd review a public API change, because that is exactly what it is.

**One power move.** Make the framework runtime, the router, and anything that owns browser history a *strict, required, eager singleton* so that a version mismatch fails loudly at load rather than silently loading a second copy that fights the first. A loud failure at deploy time is a gift; a quiet second router instance is a week of debugging the back button.

**Blind spot.** The federation config cannot tell you whether the *contract is honored at runtime*. It negotiates versions and wires up loading, but a prop shape that drifted, an event that stopped firing, a remote that returns the wrong thing — all of that crosses the seam at runtime, invisible to the bundler. The config gets the code into the same tab; it says nothing about whether the two sides still agree.

### The browser Network tab and `remoteEntry` inspection

**What it is.** The plainest, most underrated instrument you own. When a remote loads at runtime, it fetches an entry manifest over the network; the Network tab shows you whether that request happened, succeeded, came from the right origin, and returned the version you expected.

**How a staff engineer actually uses it.** As the *very first move* when a slice renders blank. Before you theorize about state, auth, or routing, you confirm the remote's entry actually loaded. Half of "the remote is broken" incidents are really "the remote never loaded" — a bad URL, a CORS failure, a cache serving a stale manifest, a CDN 404 after a deploy moved the file. You read the request, not the stack trace, first, because a failed load produces confusing downstream errors that lie about the real cause.

**One power move.** Compare the loaded `remoteEntry` hash/version against what the shell's manifest expected. A mismatch there instantly localizes the fault to version skew — the remote deployed, the shell is pointing at an old or new entry — and turns a vague "it's broken in prod" into a precise "these two versions are live together and shouldn't be."

**Blind spot.** It shows you *transport*, not *agreement*. A remote can load perfectly and still be wrong because its contract drifted. Network tab confirms the code arrived; it cannot confirm the code is compatible.

### Bundle analyzer (per-remote and whole-product)

**What it is.** The tool that visualizes what actually shipped in each bundle, and — used across remotes — reveals duplication: the same framework runtime or design-system copy shipped three times because sharing wasn't configured or version ranges didn't overlap.

**How a staff engineer actually uses it.** To police the central lie of a badly-run micro-frontend system: that you're "sharing" dependencies when you're actually shipping N copies. You run it per-remote to see each slice's weight, then reason across remotes about the overlap. Duplicated singletons aren't just a size problem — two copies of a framework runtime or router is often the *root cause* of a runtime bug, not merely bloat. The analyzer is how you catch the duplication before it manifests as a heisenbug.

**One power move.** Set a CI budget on the shared/vendor portion of each remote and fail the build when a supposedly-singleton dependency appears in a remote's own bundle. That converts "we accidentally stopped sharing React" from a production incident into a red build.

**Blind spot.** It's a static, post-build view. It tells you what *could* load, not what the browser resolved at runtime when several remotes negotiated versions live. Two remotes can each look clean in isolation and still collide at runtime — you need the Network tab and the version inventory for that.

### The written shell↔remote contract

**What it is.** Not code — the versioned, documented description of everything that crosses one boundary: the mount/unmount lifecycle, props in, events out, the claimed routing surface, and the shared-singleton list with a version policy per entry. In this domain the document *is* a tool, because the seam is crossed at runtime where no compiler guards it, so the written agreement is the only place the two sides' expectations are reconciled.

**How a staff engineer actually uses it.** As the first artifact re-read when integration breaks, and as the thing changed with deliberate ceremony when the boundary must move. When a remote breaks in prod with no compile error, you don't start in the code — you diff *reality against the contract* to find which side drifted. A team that treats this as living documentation debugs boundary failures in minutes; a team that left it implicit debugs them in days.

**One power move.** Encode the contract as machine-checkable expectations (shared types published as a package, plus contract tests) so that "the contract" isn't a stale wiki page but something CI enforces on both sides. The document states intent; the tests make drift fail loudly.

**Blind spot.** A contract only covers what you thought to write down. The failures that hurt most are the *implicit* dependencies nobody documented — a remote quietly reading another remote's storage, an assumed global, an ordering dependency in mount timing. The contract is only as good as your honesty about what actually crosses the seam.

### Contract tests

**What it is.** Tests that let the shell and each remote independently verify their side of the boundary — the shell asserts what it sends and expects back, each remote asserts what it accepts and returns — without standing up a full-stack end-to-end suite for every change. Directly the [L09](./lessons/L09-testing-and-observability-across-boundaries.md) discipline: contract tests guard the seams, isolated tests guard the insides, a thin smoke suite guards the assembled whole.

**How a staff engineer actually uses it.** As the escape from the E2E trap. Independent deployment means you *cannot* re-run one giant end-to-end suite across every team's change — that reintroduces the coordination you split to escape. So you push confidence to the seam: each team runs its half of the contract in its own pipeline, and a broken boundary shows up as a red build in the team that broke it, not as a 2 a.m. integration surprise.

**One power move.** Make the provider's contract test run in the *consumer's* CI as well (or publish contract results the consumer verifies against), so a shell change that would break a remote is caught by the shell's own pipeline before it ships — the seam is guarded from both sides, not just one.

**Blind spot.** Contract tests verify the seam you specified; they don't exercise real cross-remote user journeys or timing. A deep link arriving before its remote has loaded, two routers racing over one navigation — those are integration-timing bugs a contract test won't reproduce. You still need a small integration smoke suite.

### Distributed tracing with cross-seam session correlation

**What it is.** The observability layer that carries a correlation/trace identity *across the composition seam*, so a single user session that spanned three independently deployed remotes reads as one story instead of three disconnected fragments.

**How a staff engineer actually uses it.** As the answer to the defining hard problem of the domain: no one team sees the whole running product. You instrument the shell to establish a session/trace identity and propagate it into every remote through the contract, so that when a slow backend call in one remote drags down the shell, it's still visible in the whole-session picture and attributable to the slice that caused it. Without this, every cross-remote incident starts with three teams each insisting the problem is in someone else's slice.

**One power move.** Propagate trace context as part of the *mount contract* itself — the shell hands each remote the current trace/session id when it mounts it — so correlation is structural, not something each team remembers to bolt on. A remote can't forget to participate if participation is how it gets mounted.

**Blind spot.** Tracing tells you *where* and *when*, not *why the versions disagreed*. It'll show you the slow or failing remote; it won't tell you that the failure is because a shared singleton is one major version ahead of what that remote compiled against. Pair it with the version inventory.

### Version/manifest inventory (what's live together)

**What it is.** The record of which version of each remote and each shared singleton is actually in production *right now*, together. Independent deploys mean the set of versions live in production is emergent, not designed — this tool makes that emergent set visible.

**How a staff engineer actually uses it.** As the compatibility oracle during a skew incident. The whole premise of independent deployment is that someone must still ensure *compatible* versions are live together; this inventory is how you check. When a remote misbehaves only in production, your first structured question is "what else deployed near the same time, and did a shared singleton's version move?" The inventory answers it directly.

**One power move.** Keep a lightweight compatibility record — which remote versions are certified against which shared-singleton versions — so that "can these two ship independently right now?" is a lookup, not a gamble. This is the concrete mechanism behind the [operational tax](./lessons/L10-the-operational-tax-and-the-architect-call.md)'s "version choreography."

**Blind spot.** An inventory records *what* is live, not whether it's *correct together*. It's only as trustworthy as your compatibility metadata; if nobody recorded that remote v4 needs design-system v2+, the inventory will happily show you an incompatible pair with no warning.

---

## Choosing under pressure

**A slice renders blank / a remote appears "down."** Network tab first — did `remoteEntry` load, from the right origin, at the expected version? Only if it loaded cleanly do you move to the contract and the remote's own error reporting. Confirm transport before you theorize about logic; a failed load throws misleading downstream errors.

**"It works in staging, broken in prod."** Version inventory first. Independent deploys make production's version set unique and emergent — the thing true in prod but not staging is almost always *which versions are live together*. Diff the live manifest against staging before you touch code.

**The product looks subtly wrong / inconsistent across slices.** Visual-regression gate and the design-system version inventory. Drift is the [L08](./lessons/L08-sharing-a-design-system-without-drift.md) failure mode — remotes pinned different versions and slid apart. You want the tool that detects drift before users do, then the version data that says which remote is off.

**A cross-remote incident where teams are pointing fingers.** Distributed tracing with session correlation, first — it's the only instrument that sees the whole session across boundaries and attributes each error to the remote that produced it. It ends the "it's in your slice / no it's in yours" stalemate with evidence.

---

## Setup that pays rent

The staff move is that **the incident is not the time to add the instrumentation** — a cross-team runtime failure with no correlation is a debugging nightmare precisely because you can't reconstruct what happened, and you cannot retrofit that visibility while prod is on fire. Configure these *before* you need them:

- **Trace/session correlation across the seam, wired into the mount contract.** So that the first cross-remote incident already has a stitched-together session view. This is the single highest-leverage pre-investment in the domain; without it you are blind exactly where the domain is hardest.
- **Boundary-scoped error attribution.** Every error tagged with the remote that produced it and the versions in play, so "which slice broke?" is answered by a dashboard, not a war room. Pair it with error-isolation boundaries so one remote's failure renders a contained fallback, not a blank page.
- **A live version/manifest inventory of what's deployed together,** plus compatibility metadata. So skew incidents are a lookup, not an archaeology dig.
- **Contract tests in every pipeline, and shared types published as a package.** So the seam is guarded continuously and drift fails a build instead of a user session. This is the cheapest insurance against the domain's signature runtime failures.
- **A visual-regression gate owned by the platform team.** So design-system drift is caught by CI before it reaches users, which is the only sustainable way to hold visual coherence against deploy independence.
- **A bundle budget on shared/vendor chunks in CI.** So accidental de-duplication of a singleton shows up as a red build instead of a production heisenbug.

The pattern across all of these: independent deployment removes visibility across the boundary, and every item here buys a piece of that visibility back *ahead of time*, when you have the calm to instrument well. Teams that skip this setup don't save the work — they just pay for it during the incident, at the worst possible exchange rate.

---

## See also

- [Debugging playbook](./debug.md) — how to corner the runtime, cross-team failures these tools surface.
- [Concepts ladder](./concepts.md) — the route up, from what an MFE is to the architect call.
- [Module Federation](../module-federation/_index.md) — deep on the runtime-composition mechanism whose config is the central tool above.
- [Frontend architecture tradeoffs](../frontend-architecture-tradeoffs/_index.md) — the wider decision space this domain sits inside.
- [Design systems](../design-systems/_index.md) — the drift-versus-coupling tension the visual-regression gate polices.
