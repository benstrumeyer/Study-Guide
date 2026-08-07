# Module Federation: Debugging at Staff Level

> When a runtime-composed frontend breaks, the error is almost never where the symptom is — this is the discipline of chasing failures across a network boundary you can't see and a share scope you have to interrogate.

Debugging Module Federation is debugging a distributed system that happens to render pixels. The single hardest thing to internalize is that the stack trace lies about ownership: a "Invalid hook call" surfaces in the host's React, but the cause is a remote's build config; a white screen shows in your product, but the fault shipped in another team's Tuesday deploy. Everything in this playbook exists to fight that displacement — to move fast from *where it hurts* to *where it broke*. If the terms here are unfamiliar, read [the concepts ladder](./concepts.md) first; this page assumes you hold the host/remote/share-scope model and want to know how to work a live failure.

---

## How this layer fails

Federation has a characteristic failure taxonomy, and naming the family early is half the triage. These are not generic frontend bugs; they are the specific ways a runtime-composed, independently-deployed UI comes apart.

- **Singleton duplication.** The framework runtime ends up loaded twice because sharing didn't negotiate a single copy. Tell: "Invalid hook call," a context provider whose consumers see the default value, `instanceof` failing across the boundary. This is the flagship federation bug and it has nothing to do with the component that threw.
- **Deploy skew.** Host is on one version, remote on another, because they deploy independently — the *steady state* of a multi-team system, not an edge case. Manifests point at chunks that no longer exist; a contract the host expects has already changed on the remote.
- **Stale-entry-vs-fresh-chunk.** A subspecies of skew and a top production killer: the CDN serves a cached `remoteEntry` that references chunk filenames the newest deploy already rotated away, so the entry loads (200) and its chunks 404. Caused by wrong cache headers on the one mutable file in a content-addressed deploy.
- **Contract breaks.** A remote ships a breaking change to an exposed module's props, return shape, or key name, and every host silently breaks with no build error — because the boundary is resolved at runtime and, absent type distribution, is untyped.
- **Version-negotiation failures.** Shared ranges drift incompatible after a routine upgrade. Depending on config this fails loud (a `strictVersion` hard error) or degrades quiet (a fallback second copy plus a console warning that no one reads) — the quiet one is worse because it reintroduces singleton duplication invisibly.
- **Network and origin failures.** The remote is simply down, its entry 404s, CORS blocks the cross-origin fetch after an origin change, or an immutable-deploy assumption was violated and a hashed chunk vanished. These are ordinary distributed-system outages wearing a frontend costume.
- **Load-ordering hazards.** On dynamic remotes, sharing wasn't initialized before a remote that depends on shared packages loaded, or registration didn't complete before the import — so the remote finds no singleton and bundles or errors.
- **SSR/hydration mismatch.** Server and client resolved different remote versions across two different share scopes; the server rendered with the remote it had, the client hydrated with the remote it has, and they disagree.

---

## The triage sequence

The first fifteen minutes have an order, and the order is not arbitrary — it walks the request sequence from outside in, cheapest and most-common cause first, so you spend expensive tools only after the cheap ones cleared their suspects.

1. **Reproduce and locate the symptom family first.** Before any tool, classify: is this a *nothing renders* (network/load), a *renders wrong/hooks throw* (singleton), or a *worked yesterday, broken today* (skew)? The family selects the next move. Debugging federation without first naming the family is how people spend an hour in the wrong layer.

2. **Open the Network panel and read the load cascade.** For anything network-shaped, this is second because it is cheap and it eliminates or confirms the most common causes at once: did the `remoteEntry` load (status, origin, cache headers)? Did its chunks follow, or did they 404? An entry that 200s with 404ing chunks is stale-entry skew, full stop — you're done localizing. An entry that never fired sends you back into host logic. This one panel resolves a large fraction of incidents before you touch a debugger.

3. **If it loaded but behaves wrong, interrogate the share scope.** Third, because it targets the singleton family specifically and it's the tool people forget exists. Count copies of the framework runtime in the scope. Two Reacts is the answer to most "renders but broken" bugs, and the scope shows you which one the remote resolved to and therefore which config let the duplicate in.

4. **If the contract looks wrong, diff the manifest against expectation.** Fourth, because contract breaks masquerade as host bugs. Pull the live remote's manifest/entry and check the exposed key actually exists and the shared requirements match what the host offers. This is where "we didn't change anything" gets falsified with evidence.

5. **Only now, the debugger and the remote's source.** Last, because stepping through code is the most expensive move and the previous four steps have usually already localized the fault to a layer — often a layer the debugger can't even see (a CDN header, a negotiation outcome). You reach for the debugger to understand a *confirmed* bug in a *known* module, not to go fishing.

The why behind the order: federation failures cluster at the boundary, not in the business logic, and the boundary is observable with cheap network/registry inspection long before it's observable in a debugger. You go outside-in because the outside is both cheaper to check and more likely to be guilty.

---

## Localizing the fault

The core question in a federated system is always *whose code* — and the fastest way to halve the search space is to cut along the boundaries the architecture already gives you.

- **Cut host vs remote with a version pin.** Point the host at a known-good previous version of the suspect remote (dynamic remotes make this a config change; the runtime plugin can override the URL). If the symptom vanishes, the fault is in the remote's newer deploy and you've eliminated the host entirely. If it persists, the host or the negotiation owns it. One swap, half the system cleared.

- **Cut network vs runtime at the Network panel.** Everything loaded with 200s and correct chunk names → the fault is in runtime resolution or the code itself, not delivery; go to the share scope. Something 404'd or was blocked → the fault is delivery/deploy, and no amount of debugging the component will help. This split is free and it's the most common early fork.

- **Cut singleton vs contract with the share scope.** "Renders but wrong" forks two ways: duplicated framework runtime (scope shows two copies → singleton bug) or a shape mismatch (scope is clean, single copies → contract bug, go diff the manifest). Reading the scope decides which half you're in without touching either team's source.

- **Bisect deploy skew by version pair, not by commit.** The relevant axis in federation is the *(host version, remote version)* pair, not a single linear history. When something breaks across deploys, hold host constant and walk remote versions (or vice versa) until the pair flips from working to broken. The flip identifies which side's change is load-bearing — which no single-repo `git bisect` can tell you, because the break lives in the *combination*, not in either repo alone.

- **Reproduce skew locally to shrink the loop.** You cannot bisect a bug you can only see in production. Build the remote at the suspected version, run the host against it locally, and watch the share scope resolve. This converts a slow production-only investigation into a fast local one — and reproducing deploy skew locally is a skill you build deliberately, because local defaults hide it (every remote on the same version).

---

## The hard bugs

**The two-Reacts heisenbug.** The classic. It appears only when a specific remote loads, throws deep in React internals, and points its finger at code that is completely innocent. It's a heisenbug because whether the duplicate loads can depend on load order, negotiation timing, and which chunk won the race. A staff engineer corners it by refusing to read the stack trace as truth and going straight to the share scope to count copies, then walking back to *why* the second copy was allowed — a missing or non-singleton `shared` entry, a `requiredVersion` mismatch that triggered a lenient fallback, or a dynamic-remote ordering bug where sharing wasn't primed before the load. The trace tells you where it crashed; the scope tells you what actually happened.

**Stale-entry-vs-fresh-chunk.** Prod-only, intermittent, and maddening because it clears the moment the CDN cache expires — so it "fixes itself" right as you start looking, then returns on the next deploy. It's caused by the mutable `remoteEntry` being cached longer than the deploy cadence, so users get an old entry pointing at rotated-away chunk names. Corner it by reading the entry's cache headers and comparing the chunk names it references against what the remote's current deploy actually serves; if they disagree, you've caught it without a repro. The real fix is infrastructural — immutable content-addressed chunks plus correct, short cache headers on the entry — not application code.

**The silent contract break.** A remote widens a type, renames an expose, or changes a return shape, and because the boundary is untyped at runtime, nothing errors at build — the host just misbehaves in production for a subset of users. It's a nightmare because there's no crash to trace and the two teams each believe their side is correct. Corner it by diffing the live manifest against the host's expectation and by treating type distribution as the permanent fix: with the exposed `.d.ts` shared, the *next* such change becomes a consumer-side build error instead of a production incident.

**The SSR hydration mismatch.** Server and client resolve different remote versions across two different share scopes; the server-rendered markup and the client-hydrated tree disagree, producing hydration errors or subtly wrong UI that only shows under real SSR traffic. It's among the hardest because it spans two runtimes and two share scopes, and local dev often runs only one path cleanly. A staff engineer corners it by pinning the remote version identically across the server and client resolution paths (a runtime plugin is the natural place to enforce the pin) so both scopes resolve the same artifact, then verifying the server and client manifests agree.

**The negotiation-fallback ghost.** A shared range drifts incompatible, `singleton` isn't strict, and federation quietly loads a second copy with only a console warning — so you get intermittent singleton-duplication symptoms with *no error at all*, just wrongness. Corner it by reading the share scope for unexpected extra versions and by auditing whether the fragile singletons (framework, router, global store) are configured strict enough to fail loud rather than degrade quiet. The judgment call — strict for fragile singletons, lenient for disposable utilities — is the actual fix.

---

## False trails

Federation is unusually rich in symptoms that point confidently at the wrong cause. Knowing the misdirections saves the hour.

- **The stack trace's origin frame.** It names the host's framework code because that's where the crash surfaced, and it tempts you to debug the host. In singleton and contract bugs the host is innocent. Trust the failure *family*, not the frame.
- **"It works locally."** The most expensive false trail in the domain. Local runs every remote on the same version on the same origin — the one configuration production never has. Local success is not evidence the code is correct; it's evidence you haven't reproduced deploy skew. Never let it close an investigation.
- **Blaming the component that threw.** In a two-Reacts bug the throwing component is a bystander; it merely called a hook in a page that has two Reacts. Rewriting it changes nothing. The scope, not the component, holds the cause.
- **A recent host deploy.** When a federated app breaks, suspicion falls on whoever deployed last — usually the host team, because they're watching. But the remote deploys independently and invisibly; the actual change may be a remote another team shipped hours earlier with no notification to you. Check the version *pair*, not just your own history.
- **CORS as the root cause.** A CORS error in the console is real but is often downstream of a wrong URL, a failed origin config, or a remote that moved — the browser reports the cross-origin symptom, not the misconfiguration that caused the fetch to go somewhere it shouldn't. Confirm the URL and origin are what you intended before you go rewrite CORS policy.
- **"The remote is slow" for an intermittent failure.** Latency gets blamed for what is actually a flaky chunk 404 or an intermittent negotiation fallback. Slowness is a distribution you confirm with timings across many loads, not a conclusion you draw from one bad experience.

---

## When to stop debugging

The staff judgment in a federated system leans hard toward mitigate-first, because the blast radius is other teams' users and the mechanisms give you clean, surgical mitigations that a monolith doesn't. You stop root-causing and stabilize when the failure is user-facing and you hold a faster lever than the fix.

- **Roll back the one remote, not the system.** Federation's entire value — independent deploys — cuts both ways as a recovery tool: you can roll exactly one remote back to its last-known-good version without touching the host or the other remotes. If a bad remote deploy is white-screening a region, pin or roll that remote first and root-cause after. This is usually faster than diagnosing, and it contains the blast radius immediately.
- **Override the URL or version via runtime plugin as an in-flight tourniquet.** When you can't redeploy fast, the runtime plugin's URL/version override lets you point the host at a good remote build from the host side — a mitigation that ships at host cadence when the remote team is unavailable.
- **Let the error boundary hold the line.** If the fallback is doing its job, a broken remote is already contained to "this section is temporarily unavailable" rather than a page-wide outage. That containment buys you the room to root-cause calmly instead of under a full incident. If the boundary *isn't* holding, the first fix is the boundary, not the bug.
- **Preserve evidence while you stabilize.** The discipline that separates staff from panic: before you roll back and erase the broken state, capture what you'll need to root-cause later — the exact host/remote version pair that was live, the failing `remoteEntry` and its cache headers, the manifest of the bad deploy, a console snapshot of the share scope, and the error reports with their provenance tags. A rollback that destroys the only copy of the failing configuration trades a short outage for an unsolvable mystery. Snapshot first, then stabilize.

The line to hold: root-cause when the failure is contained and understanding is cheap; mitigate-first when users are hurting and you hold a one-remote rollback or a URL override that stops the bleeding now. In federation the mitigation is usually surgical and usually faster than the diagnosis — which is exactly why the evidence discipline matters, because the easy rollback is also the easy way to lose the case.

---

## See also

- [Tools](./tools.md) — the instruments this playbook puts in sequence
- [Concepts ladder](./concepts.md) — the model every move here assumes
- [L07: distributed-system failure modes](./lessons/L07-distributed-system-failure-modes.md) — the failure catalog in depth
- [L06: loading, fallbacks, and error boundaries](./lessons/L06-loading-fallbacks-error-boundaries.md) — the containment layer mitigate-first depends on
- [Distributed systems](../distributed-systems/_index.md) — the parent discipline, since a federated UI is a distributed system in the browser
- [Incident response](../incident-response/_index.md) — the mitigate-first, preserve-evidence discipline generalized
