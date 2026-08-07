---
tags: [iis, windows, web-server, debugging]
---

# IIS: Debugging at Staff Level

> How IIS fails, the order you look in the first fifteen minutes, and how to corner the bugs that waste everyone else's afternoon.

Debugging IIS well is a layer discipline. A request crosses four boundaries — the kernel (HTTP.sys), the worker process (`w3wp.exe`), the module pipeline inside it, and the app code at the end — and every one of those boundaries fails in its own characteristic way. The engineers who flail are the ones who guess a layer and dig; the ones who are fast localize the layer *first* and only then dig. This playbook is about doing that reliably. It leans on the instruments in [./tools.md](./tools.md) and assumes the object model and pipeline vocabulary from [./concepts.md](./concepts.md).

---

## How this layer fails

IIS failures cluster into a handful of families. Naming the family is most of the diagnosis, because each family lives at a specific layer and each has a specific first tool.

- **Config-resolution failures.** The hierarchical config (`applicationHost.config` → per-app `web.config`) resolved to something you didn't intend. A **locked section** overridden in a child `web.config` yields `500.19`. A malformed `web.config` — one stray tag — takes the *whole app* down, not one page, because config is parsed before any request runs. Inheritance means a setting three levels up silently governs a child you're staring at.
- **Identity and permission failures.** The worker runs as one identity (the **pool identity**), anonymous requests read files as another (**IUSR** / the anonymous user), and the app may **impersonate** the caller for downstream access. A file "IIS can't read" is nearly always IIS reading it *as an identity you didn't account for*. Kerberos/delegation failures are this family wearing a network costume.
- **Binding and routing failures.** The request reached the wrong site, or no site. Overlapping bindings, a missing or wrong **host header**, a kernel URL reservation that doesn't match the user-mode binding, or a TLS binding pointing at a vanished cert. Symptom: the wrong app answers, or nothing does, while the GUI insists all is well.
- **Lifecycle / recycling failures.** The pool recycled, idle-timed-out, crash-looped, or overlapped-recycled at a bad moment. Symptoms: periodic latency spikes (cold starts after idle), vanished in-memory state (a recycle you didn't attribute), or a pool that won't stay up. The rhythm is the tell — regular intervals mean policy, irregular means crashes.
- **Pipeline / module-ordering failures.** A module ran in the wrong order, a native/managed module mismatch, a handler mapping selected the wrong code for a path/verb, or a third-party module swallowed or mangled the request. Symptom: correct-looking config, wrong behavior, and no application log because the app code never got clean control.
- **TLS / Schannel failures.** Handshake fails, cert not trusted, protocol/cipher mismatch. This family splits across three places — the cert store, the kernel SSL binding, and the Schannel registry — and the error messages are famously misleading.
- **Capacity / contention failures.** Queues grow, threads starve, memory climbs. The app "is slow" but the box isn't hot. This is the family most often misread as a code bug when it's a concurrency or downstream-dependency bug, and vice versa.

---

## The triage sequence

The first fifteen minutes are about *localizing the layer*, cheapest and most decisive checks first. Resist the urge to open the application code until the evidence sends you there.

**First — did the request even reach a worker?** This is the top of the funnel and it eliminates whole families instantly. Look for a live worker (`appcmd list wp` or the Worker Processes view) and check the access log for *any* line matching the request. A `503` with **no worker** and a stopped/crash-looping pool is a lifecycle problem — you're done narrowing, go to the event log for the stop reason. A request that produced **no log line at all** never completed through IIS: suspect the kernel (HTTP.sys queue, URL reservation) or a binding that routed it nowhere. *Why first:* it's one command and it cuts the search space in half — above the worker vs. below it.

**Second — read the status *and substatus* together.** The substatus is the highest-information, lowest-cost field you have. `403.14` (directory listing), `401.2` (logon type), `500.19` (config), `500.30/500.31` (ASP.NET Core startup) each name a *different layer*. *Why second:* it costs one glance at a log you already pulled and it routes the rest of your investigation — a `500.19` sends you to config, a `401.x` to identity, a `500.3x` to ANCM startup diagnostics. Getting the family right here saves you from digging in the wrong layer.

**Third — check what changed.** Config drift, a deploy, a cert that expired on a calendar boundary, a recycle schedule. Diff the current config against your text baseline (you staged one — see [./tools.md](./tools.md)); check cert expiry; check the deploy log. *Why third:* an enormous fraction of IIS incidents are "nothing changed" that turn out to be a change nobody logged, and finding the delta is faster than reasoning forward from symptoms. But it comes *after* substatus because you want to know which layer you're looking for a change *in*.

**Only then — go deep in the identified layer.** FRET for the pipeline, ProcMon for identity/file access, perfmon for capacity, the cert-store-plus-`netsh` pair for TLS. By now you're pointing a scalpel at a known layer instead of exploring.

---

## Localizing the fault

The core skill is cutting the search space in half with each move. IIS gives you natural cut points because it is layered.

**Cut by layer (the primary bisection).** Every request passes kernel → worker → pipeline → app. Establish presence at each boundary: a log line proves it reached the worker; a FRET trace proves it entered the pipeline and shows how far it got; an application log proves it reached your code. The *first boundary with no evidence* is where the fault is at or before. This one axis resolves most incidents — you're not guessing which of four layers, you're binary-searching them.

**Cut by scope (whole-app vs. one-request).** Does *everything* under the app fail, or one URL? Total failure points at config parse, pool/identity, or binding — things that gate the whole app before any request runs. A single URL failing points at a handler mapping, a specific file's permissions, or that route's code. This instantly tells you whether to look at app-wide config or request-specific plumbing.

**Cut by isolation (move the variable).** Create a minimal reproduction *inside IIS's own model*: a bare static file in the same app tests whether the site/pool/identity plumbing works independent of app code — if the static file serves and the app doesn't, the plumbing is fine and the app or its pipeline is the problem. A new pool with a known-good identity tests whether the identity is the variable. Copying the binding to a fresh site tests whether the binding config is poisoned. Each isolates one layer by holding the others constant.

**Cut by identity.** When it smells like permissions, don't reason about ACLs — *observe* them. ProcMon filtered to the worker PID and `Result` is not `SUCCESS` shows you the exact path and the exact identity that got denied. That collapses "which of three identities and which of ten paths" into a single observed fact.

---

## The hard bugs

These are the ones that eat afternoons. Each has a signature and a way to corner it.

**The phantom recycle (state vanishes for no reason).** In-memory caches, sessions, or singletons periodically evaporate and users get logged out or see cold caches — but there's no crash and no error. The cause is a **recycle** you didn't attribute: a scheduled recycle, a memory-limit recycle, an idle timeout, or an overlapped recycle triggered by a `web.config` touch. *How to corner it:* stop reasoning about your code and correlate the state-loss timestamps against the pool's recycle schedule, its memory-limit events in the Application log, and its idle-timeout setting. If the loss aligns with any of them, it's policy, not a bug — the fix is externalizing state or changing the recycle config. The tell that it's *this* class: the loss is periodic or coincides with quiet traffic (idle timeout) rather than with any user action.

**The impersonation/double-hop Kerberos failure (works locally, 401 to the backend).** The app authenticates the user fine, then tries to reach a second service (SQL, a file share) *as that user* and gets denied — but only when the app and the backend are on different machines. This is the classic **double hop**: NTLM can't delegate, and Kerberos only delegates with **constrained delegation** configured in Active Directory, which IIS alone cannot grant. *How to corner it:* confirm the auth actually landed as Kerberos (not NTLM fallback) and that the failure appears only across the machine boundary — a single-hop test succeeding while double-hop fails is the fingerprint. Then it's an AD delegation and SPN problem, not an IIS config problem, and you escalate to whoever owns AD. Recognizing the shape stops you from endlessly re-checking IIS settings that were never the cause.

**The kernel/user-mode binding disagreement (the GUI lies).** Everything in IIS Manager looks correct, the binding is right there, and yet HTTPS won't serve or the wrong cert is presented. The kernel (HTTP.sys SSL bindings, URL reservations) has drifted out of sync with user-mode config — often a cert was deleted or re-imported with a new thumbprint while the kernel binding still references the old hash. *How to corner it:* `netsh http show sslcert` and `netsh http show servicestate` to see the *kernel's* truth, and compare it to the user-mode binding. The disagreement is the bug. This is unfindable from `inetmgr` because `inetmgr` only shows you the user-mode half.

**The config-inheritance surprise (a setting from three levels up).** An app behaves in a way its own `web.config` doesn't explain — a header you didn't set, a module that's active, a limit you didn't impose. The value is inherited from `applicationHost.config` or a parent app, or blocked by a **locked section** you can't see from the child. *How to corner it:* use Configuration Editor in IIS Manager, which shows *which file* each effective value comes from, or diff the resolved `appcmd list config` output against the child's own `web.config`. The gap between "effective config" and "this app's config" is the inherited surprise. Reasoning about the child file alone will never reveal it.

**The prod-only heisenbug that dies at startup (ASP.NET Core, 500.30/500.31).** The Core app runs perfectly under the debugger and dies the instant IIS hosts it — often before Kestrel is healthy, leaving no application log at all. The cause is usually environment: a missing runtime/hosting-bundle version, a config value read at boot that only exists in dev, a file the pool identity can't read, or an in-process/out-of-process mismatch. *How to corner it:* this is exactly what **ANCM startup diagnostics** exist for — the ANCM stdout log and enhanced diagnostics capture the boot failure the app couldn't log itself, and the Application event log carries the ANCM startup event. The move is to enable those (temporarily) and read the actual boot exception instead of theorizing. Nine times in ten it names a missing dependency or an unreadable file.

---

## False trails

Some IIS symptoms reliably point people at the wrong layer. Knowing them keeps you from confidently debugging the wrong thing.

- **"It's a 404, the route is broken."** A `404` with `win32-status 2` or substatus pointing at a missing file is a *physical path / permissions* story, not a routing story. Read the substatus before you touch route config — the file genuinely isn't where IIS looked, or the identity can't see it.
- **"The certificate is expired / wrong."** A TLS handshake failure sends everyone to check cert dates. But an in-date, correct cert whose **private key the pool identity can't read**, or a **Schannel protocol mismatch**, produces the same broken padlock. Check key ACLs and protocol negotiation before concluding the cert itself is the problem.
- **"The app is slow, we need a bigger box."** A growing request queue with **idle CPU** is not a capacity problem — scaling out adds workers that will *also* block on the same downstream dependency or lock. perfmon's queue-vs-CPU shape tells you whether more hardware helps or just costs money.
- **"The 503 means the app crashed."** A `503` often means the *pool* is stopped or the HTTP.sys queue is full — the app may never have run at all. Confirm a worker exists before you go reading application stack traces that don't exist.
- **"It only happens sometimes, must be a race in the code."** Intermittent failures that land on a clock — every N hours, or after quiet periods — are usually **recycles and idle timeouts**, not code races. Check the lifecycle policy before you go hunting for a threading bug.
- **"The GUI shows it's configured correctly."** IIS Manager shows *merged, user-mode* config. It cannot show kernel state, and it hides which file a value came from. "The GUI looks right" is not evidence the kernel agrees or that inheritance isn't overriding you.

---

## When to stop debugging

Root cause is a goal, not a duty. A staff engineer knows the moment when continuing to root-cause is costing availability that stabilizing would restore — and stabilizes first.

**Mitigate-first triggers.** Stop root-causing and stabilize when: the app is *down or degraded for users* and you have a known-safe reversion; the failure started right after a deploy or config change and you can roll that change back; or you're more than a few minutes in with no layer localized and the blast radius is growing. The reflex "I almost have it" is exactly when a long investigation costs the most uptime.

**What stabilizing looks like here.** Roll back to the last known-good config *snapshot* (you kept one as text — that's what it's for). Recycle or restart the pool to clear a wedged worker or exhausted queue and buy a working window. Fail over to a healthy farm node and pull the sick one out of rotation. Disable the specific site or feature that's failing rather than letting it drag the whole worker down. Each of these restores service without requiring you to understand the fault yet.

**Preserve evidence *while* you stabilize — this is the discipline that separates staff from senior.** A recycle or rollback destroys the live state that holds your answer, so capture before you clear:
- Take a **memory dump** of the wedged `w3wp` *before* recycling it — the call stacks that reveal the hang live only in that process, and a restart erases them forever.
- **Copy the current W3C logs and any FRET traces** off the box before rotation or cleanup overwrites them.
- **Snapshot the current config** (`appcmd list config`) before you roll back, so you can diff the broken state against the good one afterward and actually learn the cause.
- Note the **exact timestamps** of the incident window so you can align the preserved logs, event-log entries, and perfmon baseline later.

Then stabilize, restore service, and root-cause from the captured evidence on your own schedule — not with the site down and everyone watching. The mark of doing this well: users are served again within minutes, *and* you still have everything you need to find the real answer.

---

## See also
- [Tools — the instrument panel for this domain](./tools.md)
- [Concepts ladder — the object model, pipeline, and config system](./concepts.md)
- [Dictionary — every IIS term defined](./dictionary.md)
- [L09: Logging, diagnostics, and Failed Request Tracing](./lessons/L09-logging-diagnostics-and-failed-request-tracing.md)
- [L03: Application pools, identity, and recycling](./lessons/L03-application-pools-identity-and-recycling.md)
- [L07: TLS, certificates, SNI, and HTTPS hardening](./lessons/L07-tls-certificates-sni-and-https-hardening.md)
