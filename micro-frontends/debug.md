# Micro-Frontends: Debugging at Staff Level

> Almost every bug here is a runtime failure that crosses a boundary the type checker cannot see — so debugging is the discipline of buying back visibility across a seam owned by another team.

The reason micro-frontend debugging feels uniquely awful is structural, and worth saying plainly before any technique: you split the UI to gain *independent deployment*, and the price of that gain is that failures move to *runtime*, at the *seam*, spanning *teams* — the three places your normal instincts are weakest. A compiler that would have caught a prop-shape mismatch inside one app can't see across a runtime federation boundary. A stack trace that would have pinpointed a bug in a monolith now stops at a boundary owned by someone else. And the one person who could reason about the whole failure — someone who sees the entire running product — does not exist, because no single team does. This playbook is about compensating for exactly that.

---

## How this layer fails

The characteristic failure modes of this domain are specific, and none of them are generic frontend bugs — they all live at or because of the boundary:

- **Remote fails to load at all.** The `remoteEntry` 404s after a deploy moved it, a CORS policy blocks it, a CDN serves a stale manifest, or the network simply drops it. The slice renders nothing or throws confusing downstream errors that lie about the cause — the real fault is transport, not logic.
- **Version skew between shell and remote (or across shared singletons).** A remote deployed against one version of a shared dependency; the shell now serves another. The classic signature of a system whose whole purpose is independent deployment — the versions live together in production are emergent, not designed, and this bug is the bill for that.
- **Duplicate singletons.** Two copies of the framework runtime, or two router instances both subscribed to browser history, loaded because sharing wasn't configured or version ranges didn't overlap. Manifests as bloat *and* as maddening runtime bugs — a back button that fires twice, state that resets, effects that run in a phantom second tree.
- **Contract drift with no compile-time warning.** A prop shape quietly changes on the shell side, an event stops firing, a returned value changes shape. Inside one app the type checker screams; across the runtime seam it says nothing, and the remote breaks in production silently.
- **Routing collisions.** Two routers double-handling one navigation, a deep link arriving before its responsible remote has loaded and resolving to nothing, the back button fought over by shell and remote. The [L06](./lessons/L06-routing-and-navigation-across-remotes.md) hazard: everyone trying to own the URL at once.
- **Cross-remote state and auth incoherence.** Token duplicated across remotes, inconsistent refresh so one remote's session expires while another's lives on, a remote silently reading another remote's storage (a bug *and* a security hole). The [L07](./lessons/L07-sharing-state-and-auth-across-remotes.md) failure set.
- **Design-system drift.** Remotes pinned different versions and slid apart; the product slowly stops looking like itself. A slow-motion failure users notice before your tests do.
- **One slow remote dragging down the shell.** No error, no crash — just a slice whose slow load or slow work degrades the whole assembled product, because you put independently deployed code in one shared tab and one of them is heavy.

The unifying theme: these are *integration* failures. Each remote can be individually correct and the assembled product still broken, which is why isolated debugging inside one slice so often comes up empty.

---

## The triage sequence — the first fifteen minutes

Order matters here because the domain's failures cascade — a failed load produces downstream errors that impersonate logic bugs, and version skew produces contract-drift symptoms that impersonate code bugs. Debug in the wrong order and you chase ghosts. So:

**First: did the code even arrive?** Open the Network tab and confirm every expected `remoteEntry` loaded — right origin, HTTP 200, expected version/hash. This is first because a failed load is both common and a champion liar: it throws errors deep in mount logic that look like application bugs. Rule out transport before you theorize about anything. Half of "the remote is broken" is "the remote never loaded."

**Second: what versions are actually live together?** Check the version/manifest inventory. Independent deployment makes production's version set emergent, so the very question "what is running right now, together?" has a non-obvious answer — and skew is the domain's signature bug. If a remote or a shared singleton moved recently, you have likely found your fault line before reading a single line of application code. This is second because it's cheap and it explains a huge fraction of "works in staging, broken in prod."

**Third: which side of the contract drifted?** Only now do you diff *reality against the written [shell↔remote contract](./lessons/L05-the-shell-and-remote-contract.md)* — the props actually passed, the events actually fired, the shapes actually returned. It's third because it's the most labor-intensive step and because the first two steps frequently make it unnecessary. If transport is fine and versions match, the fault is an agreement the two sides no longer share, and the contract is where you find which one moved.

The logic of the ordering is: cheapest-and-most-common first, and rule out the failure classes that *manufacture misleading symptoms* (failed load, version skew) before you start reading code that those failures may be lying about.

---

## Localizing the fault — cutting the search space

The core bisection question in this domain is always the same: **is the fault in a slice, or in the seam between slices?** Everything localizes from that cut.

- **Isolate the remote from the shell.** Load the suspect remote *standalone*, on its own, outside the shell (most remotes can run in a dev harness alone). If it works alone and breaks composed, the fault is the seam or another slice — not this remote's insides. If it breaks alone too, you've halved the space to this remote's own code. This is the single most powerful bisection move you have: it cleanly separates "insides" from "integration."
- **Bisect the shared-dependency list.** When a runtime bug smells like a singleton problem (duplicated behavior, phantom second instances, state that resets on navigation), pull dependencies out of the shared map one at a time or check the bundle analyzer for duplication. The offending singleton reveals itself as the one whose de-duplication makes the bug vanish.
- **Bisect by deploy time.** Because failures are runtime and versions are emergent, "what deployed near when this started?" is a bisection axis unavailable in a monolith. Line the incident start against the deploy log; the remote or singleton that moved is your prime suspect. This is often faster than any code reading.
- **Bisect the composition seam by model.** Recall from [L02](./lessons/L02-the-composition-model-spectrum.md) that the seam sits somewhere specific — build, server, edge, or browser. Localize *to the seam's layer*: a browser-composed federation bug lives in runtime loading and shared state; a server/edge-composed bug lives in fragment assembly before the browser. Knowing where your seam is tells you which half of the stack to even look at.
- **Bisect one session with correlation.** Use the trace/session correlation to follow *one* failing user across all the remotes they touched. A single correlated session often localizes instantly what aggregate error counts obscure — you see the exact slice where the story went wrong.

---

## The hard bugs

**The duplicated-singleton heisenbug.** Two router instances, or two framework runtimes, quietly coexist. Symptoms are surreal — navigation fires twice, the back button skips, state resets on a route change, effects double-run — and they resist isolated debugging because each remote is individually fine. *How you corner it:* stop reading application code and go to the bundle analyzer and the shared config. Confirm the singleton is actually singular at runtime; a second copy in any remote's own bundle is your smoking gun. Then make the dependency a strict required singleton so the mismatch fails loudly at load instead of loading a phantom twin. The bug is invisible in code and obvious in the bundle — look where it lives.

**The prod-only version-skew bug.** Everything passes in CI, in staging, on every developer's machine, and breaks only in production — because production is the only place where *this* set of independently deployed versions is live together. *How you corner it:* don't try to reproduce it by reading code; reproduce it by *reconstructing the version set*. Pull the live manifest, pin your local shell and remotes to exactly those versions, and the bug appears. The fix is usually not in the code at all — it's in the version choreography that let an incompatible pair go live. This is the bug that teaches teams why the [operational tax](./lessons/L10-the-operational-tax-and-the-architect-call.md) includes "someone must ensure compatible versions are live together."

**The cold-deep-link race.** A user pastes a deep link straight into a remote's internal route. The shell must load that remote *before* the route can resolve, and if resolution races the load, the link lands on nothing. It's a heisenbug — fast networks and warm caches hide it, so it reproduces on a cold cache or a throttled connection and nowhere else. *How you corner it:* throttle the network hard and clear caches to force the slow path, then watch the ordering in the Network tab — does the route try to resolve before `remoteEntry` finishes? The fix is a loading contract: the shell holds or defers the route until the responsible remote is mounted.

**The silent auth-refresh divergence.** Two remotes each hold a notion of the session; one refreshes its token, the other doesn't, and now one slice thinks you're logged in while the other logs you out mid-session. *How you corner it:* trace *one* session across both remotes with correlation and watch the token lifecycle in each. The divergence is visible only in the cross-remote view — inside either slice alone, the behavior looks correct. The fix enforces the [L07](./lessons/L07-sharing-state-and-auth-across-remotes.md) rule: exactly one party owns identity and refresh, handed to remotes through the contract, never re-implemented per slice.

**The slow-remote drag.** No error anywhere — the product is just *slow*, and everyone blames the network or the backend. The real cause is one heavy remote whose load or work stalls the shared shell. *How you corner it:* use per-remote timing in your traces to attribute the latency to the slice that owns it, rather than reading the aggregate page-load number that averages the guilt across everyone. Once attributed, it's a normal performance problem — but attribution across the seam is the hard part, and it's impossible without correlation you set up in advance.

---

## False trails

These symptoms reliably point people at the *wrong* cause — know them so you don't burn an afternoon:

- **"The remote's code is buggy" when the remote never loaded.** A failed `remoteEntry` throws errors deep inside mount logic that look exactly like application bugs. People dive into the remote's source and find nothing wrong, because the fault was transport. *Always confirm the load first.*
- **"It's a code bug" when it's version skew.** The symptom is a code-level misbehavior — wrong shape, missing field, unexpected null — so the instinct is to debug the code. But the code is correct *for the version it was built against*; the fault is that an incompatible version is live alongside it. Reading the code harder will never reveal this. *Check what's live together before you read code.*
- **"The backend is slow" when one remote is dragging the shell.** The whole product feels sluggish, so suspicion falls on APIs and network. But the aggregate page metric is hiding a single heavy slice. *Attribute latency per-remote before blaming shared infrastructure.*
- **"Our tests are flaky" when it's a genuine integration-timing race.** The cold-deep-link race and its cousins reproduce only sometimes, so teams quarantine the test as flaky and move on — burying a real ordering bug that will hit a real user on a cold cache. *A test that fails only under throttling is often telling the truth about a race, not being flaky.*
- **"A remote is broken" when it's reading another remote's storage.** The failing remote looks at fault, but the actual bug is a *different* remote silently writing (or reading) shared storage it shouldn't touch. The victim gets blamed; the culprit is invisible. *When state is wrong and no owner wrote it, look for an unauthorized reader/writer across the seam.*
- **"The design system is broken" when one remote pinned an old version.** The product looks inconsistent, so the design system takes the blame — but the system is fine and *one remote drifted*. *Check per-remote versions before touching the shared package.*

---

## When to stop debugging

The staff judgment in this domain leans hard toward **mitigate first, root-cause second**, and the reason is baked into what a micro-frontend *is*: the slices deploy independently, which means you almost always have a fast, surgical stabilization lever that a monolith would not — you can roll back *one* remote without touching the rest.

Stop root-causing and stabilize when:

- **A single remote is the blast radius and you can roll it back independently.** This is the domain's superpower — use it. Roll the one bad remote to its last-good version, restore the product, then investigate at leisure. You bought independent deployment; independent *rollback* is the dividend, and the incident is when you cash it.
- **The fault is version skew and you can't identify the incompatible pair fast.** Don't debug the interaction live. Restore a known-compatible version set from your inventory — pin everything to the last combination known to work together — and root-cause the incompatibility offline against that frozen set.
- **A remote is failing to load and error isolation isn't containing it.** If a failed slice is blanking the whole product instead of degrading to a contained fallback, the immediate move is to make it degrade gracefully — disable or fallback the failing remote so the rest of the product survives — *then* find out why it wouldn't load. One remote failing should never be a full outage; if it is, fixing the isolation is the mitigation.

**Preserve evidence while you stabilize**, because rolling back destroys the reproduction. Before you roll: capture the *exact* live version manifest (which remotes and singletons were up together — this is often the entire root cause and it's gone the instant you roll back), grab the correlated traces for the failing sessions, and screenshot or export the Network tab showing the failed loads and versions. The manifest snapshot especially is irreplaceable — the whole reason the bug existed was *which versions were live together*, and rollback erases that fact. A staff engineer rolls back the product *and* freezes the crime scene in the same motion, so that stabilizing the users doesn't cost the ability to prevent the next occurrence.

The deeper principle, straight from [staff-level thinking](../staff-level-thinking/_index.md): your job during an incident is the *product working*, not the *bug understood*. Independent deployment gave you an unusually clean way to separate those two goals — take it, restore the users, and do the forensics with the pressure off.

---

## See also

- [Tools](./tools.md) — the instrument panel that surfaces every failure mode above.
- [Concepts ladder](./concepts.md) — why these failures are structural, not incidental.
- [Module Federation](../module-federation/_index.md) — the runtime-composition mechanism behind the singleton and skew bugs.
- [Staff-level thinking](../staff-level-thinking/_index.md) — the mitigate-first, evidence-preserving incident judgment.
- [Frontend architecture tradeoffs](../frontend-architecture-tradeoffs/_index.md) — where this domain sits in the larger decision space.
